# ADR-002: Change Data Feed (CDF) for Data Integration & Reconciliation

**Date**: 2026-12-23  
**Status**: Accepted  
**Authors**: Data Architecture Team

---

## Decision

We will **enable Change Data Feed (CDF)** on all Silver layer Delta tables to track INSERT, UPDATE, and DELETE operations. This enables:
- Downstream incremental consumption (instead of full table scans)
- Reconciliation framework validation
- Audit trail of all data mutations
- Exactly-once semantics for critical flows

---

## Context

### Problem Statement
How do we efficiently propagate Silver data changes to Gold layer without:
- Full table scans (expensive for large tables)
- Losing track of what changed (UPDATE vs INSERT detection)
- Inability to audit data mutations
- Failing to reconcile source ↔ target row counts

### Current Scenario
- Kafka and CDC produce changes in real-time
- Silver layer must track these changes for downstream
- Consumers need to know: What records were added/updated/deleted?
- Compliance requires audit trail of all mutations

---

## Alternatives Considered

### Alternative 1: Full Table Scans (No CDF)
**Description**: Gold jobs read entire Silver table every run, detect changes via row comparison.

**Pros**:
- Simple: No additional Databricks feature required
- Familiar pattern: Traditional batch ETL approach

**Cons**:
- **Performance**: O(n) complexity, full scan every time
- **Cost**: Expensive for multi-TB tables (bandwidth, compute)
- **Latency**: Can't do real-time incrementals
- **Data Loss**: Can't distinguish INSERT from UPDATE
- **No Audit**: Can't reconstruct "what changed when"

**Verdict**: ❌ Rejected - Doesn't scale for real-time platform.

---

### Alternative 2: Trigger-based Change Logging (Custom)
**Description**: Create custom triggers or hooks in Spark jobs to log changes to separate table.

**Pros**:
- Full control over what gets logged
- Can add business logic to logging

**Cons**:
- **Maintenance burden**: Custom code in every transformation job
- **Complexity**: Error-prone, hard to test
- **Latency**: Log writes add processing time
- **Consistency**: Must ensure logs always written (possible race conditions)
- **Reliability**: Not transactional with main table update

**Verdict**: ❌ Rejected - Databricks CDF is native solution.

---

### Alternative 3: Change Data Feed (CDF) - Native Feature
**Description**: Enable Databricks native CDF on Silver Delta tables.

**Pros**:
- **Built-in**: No custom code required
- **Atomic**: Changes logged transactionally with table updates
- **Efficient**: Optimized query syntax for change queries
- **Scalable**: Designed for high-volume changes
- **Queryable**: Query CHANGES in SQL naturally
- **Cost**: Only pay for data you consume (CDF storage cheap)

**Cons**:
- Minimal storage overhead (tracked separately)
- Requires Databricks with Unity Catalog

**Verdict**: ✅ **Selected** - Native, transactional, efficient solution.

---

## Decision Rationale

### Why Enable CDF on Silver?

1. **Incremental Consumption**
   ```sql
   -- Old way (inefficient)
   SELECT * FROM silver.orders AS OF TIMESTAMP '2026-12-23 10:00:00'
   UNION ALL
   SELECT * FROM silver.orders AS OF TIMESTAMP '2026-12-23 11:00:00'
   -- Requires comparing entire snapshots
   
   -- New way (CDF, efficient)
   SELECT * FROM table_changes('silver.orders', 1800)  -- last 30 min
   WHERE _change_type IN ('INSERT', 'UPDATE_INSERT')
   -- Only processes changed rows
   ```

2. **Reconciliation Validation**
   ```sql
   -- Count rows by operation type
   SELECT
     _change_type,
     COUNT(*) as change_count
   FROM table_changes('silver.orders', 1800)
   GROUP BY _change_type
   
   -- Result: 1000 INSERT, 50 UPDATE_INSERT, 25 UPDATE_POSTIMAGE, 0 DELETE
   -- Use for row-count reconciliation with source
   ```

3. **Audit Trail**
   - Every row mutation captured with timestamp
   - _change_type shows operation: INSERT, UPDATE_PREIMAGE, UPDATE_POSTIMAGE, DELETE
   - Enables point-in-time audit queries
   - Compliance: "Show all changes to this customer record"

4. **Exactly-Once Semantics**
   - CDF + idempotent keys → guarantee no duplicates downstream
   - Merge operations automatically deduplicate using CDF
   - Critical for financial transactions

5. **Data Contracts**
   - Silver table = contract to downstream: "Here are my changes"
   - Gold and consumers assume Silver changes are authoritative
   - Enables loosely-coupled pipeline architecture

---

## Implementation Details

### Enable CDF on Silver Tables

```python
# In transformation job that creates/updates Silver table
spark.sql("""
  CREATE TABLE IF NOT EXISTS silver.transaction.orders (
    order_id LONG,
    customer_id LONG,
    amount DECIMAL(12, 2),
    order_date DATE,
    created_at TIMESTAMP,
    updated_at TIMESTAMP,
    _change_type STRING
  )
  USING DELTA
  TBLPROPERTIES (
    'delta.enableChangeDataFeed' = 'true'
  )
""")

# Or enable on existing table
spark.sql("""
  ALTER TABLE silver.transaction.orders
  SET TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true')
""")
```

### Query CDF for Changes

```python
# Query last 60 minutes of changes
df_changes = spark.sql("""
  SELECT
    order_id,
    customer_id,
    amount,
    _change_type,
    _commit_timestamp
  FROM table_changes('silver.transaction.orders', 60)
  WHERE _commit_timestamp >= current_timestamp() - INTERVAL '60' MINUTE
  ORDER BY _commit_timestamp
""")

# _change_type values:
# - INSERT: New row
# - UPDATE_PREIMAGE: Old row before update
# - UPDATE_POSTIMAGE: New row after update
# - DELETE: Deleted row (preimage)
```

### Gold Job Using CDF

```python
# Incremental consumption for Gold layer
def upsert_gold_from_cdf(silver_table, gold_table, lookback_minutes=60):
  changes_df = spark.sql(f"""
    SELECT * FROM table_changes('{silver_table}', {lookback_minutes})
    WHERE _change_type IN ('INSERT', 'UPDATE_POSTIMAGE')
  """)
  
  # Merge into Gold (handles both INSERT and UPDATE)
  changes_df.write \
    .format("delta") \
    .mode("merge") \
    .option("mergeSchema", "true") \
    .save(gold_table)
  
  # For deletes
  deletes_df = spark.sql(f"""
    SELECT order_id FROM table_changes('{silver_table}', {lookback_minutes})
    WHERE _change_type = 'DELETE'
  """)
  
  spark.sql(f"""
    DELETE FROM {gold_table}
    WHERE order_id IN (SELECT order_id FROM deletes)
  """)
```

### Reconciliation Using CDF

```python
# Daily reconciliation job
def reconcile_silver_to_source(source_name, silver_table, lookback_hours=24):
  """
  Validate that source row count matches Silver row count
  using CDF to get only changed rows.
  """
  
  # Get changes in last 24 hours
  cdf_df = spark.sql(f"""
    SELECT
      _change_type,
      COUNT(*) as count
    FROM table_changes('{silver_table}', {lookback_hours * 60})
    GROUP BY _change_type
  """)
  
  inserts = cdf_df.filter("_change_type = 'INSERT'").collect()[0]['count']
  updates = cdf_df.filter("_change_type = 'UPDATE_POSTIMAGE'").collect()[0]['count']
  deletes = cdf_df.filter("_change_type = 'DELETE'").collect()[0]['count']
  
  # Compare with source (from reconciliation_source metadata table)
  source_stats = spark.sql(f"""
    SELECT inserts, updates, deletes FROM reconciliation_source
    WHERE source_name = '{source_name}'
    AND reconciliation_date = current_date()
  """).collect()[0]
  
  # Validate
  if inserts == source_stats['inserts'] and updates == source_stats['updates']:
    print("✓ Reconciliation PASSED")
    return True
  else:
    print(f"✗ Reconciliation FAILED: Expected {source_stats}, got {inserts}/{updates}/{deletes}")
    raise Exception("Reconciliation failure - manual review required")
```

---

## CDF Storage & Performance

### Storage Overhead
- CDF logs stored in `_change_data` directory within table location
- Typical overhead: 5-10% of table size (compressed, deduplicated)
- **Cost**: Minimal - often <$1/month for typical schemas

### Performance Impact
- **Write**: Negligible (tracked natively by Delta engine)
- **Read**: Only pay for data consumed via table_changes()
- **Query Optimization**: CDF queries automatically optimized by Catalyst

### Retention & Cleanup
```python
# CDF data retained based on table's data retention settings
# Default: 30 days (can be configured)

spark.sql("""
  ALTER TABLE silver.transaction.orders
  SET TBLPROPERTIES (
    'delta.enableChangeDataFeed' = 'true',
    'delta.changeDataFeedRetentionDays' = 30
  )
""")

# Manual cleanup (if needed)
spark.sql("VACUUM silver.transaction.orders RETAIN 30 DAYS")
```

---

## CDF Limitations & Workarounds

| Limitation | Workaround |
|-----------|-----------|
| CDF only on Delta tables | Ensure all Silver tables are Delta format (already done) |
| Cannot query CDF before first enable | Enable CDF early in development |
| CDF requires table history | Use VACUUM with appropriate retention |
| CDF works only for recent changes (≤30d default) | Configure longer retention for compliance |
| CDF doesn't track column-level changes | Use schema versioning + lineage metadata |

---

## Compliance & Governance

### Audit Trail
- CDF provides immutable record of all mutations
- _commit_timestamp shows exactly when change occurred
- Satisfies GDPR/compliance audit requirements

### RBAC on CDF
- Access to CDF changes follows table-level RBAC
- Cannot grant CDF access without table SELECT permission
- Sensitive data (PII) masked in CDF queries same as base table

### Data Contracts
- Document "CDF is part of contract" for each Silver table
- Downstream Gold jobs assume CDF = authoritative change log
- SLA: CDF available within 5 minutes of Silver update

---

## Impact Analysis

### Benefits
✅ **Incremental Consumption**: Gold jobs process only deltas  
✅ **Efficiency**: 10-100x faster than full table scans  
✅ **Auditability**: Complete mutation history  
✅ **Reconciliation**: Data integrity validation built-in  
✅ **Exactly-Once**: Atomic tracking prevents duplicates  
✅ **Low Cost**: Minimal storage overhead  

### Trade-offs
⚠️ **Storage Overhead**: 5-10% extra space for CDF logs  
⚠️ **Retention Complexity**: Must manage CDF retention policies  
⚠️ **Limited History**: Default 30-day retention (configurable)  

---

## Related Decisions
- **ADR-001**: Medallion architecture (Silver layer design)
- **ADR-005**: Reconciliation framework using CDF
- **ADR-006**: Exactly-once semantics implementation

---

## Implementation Checklist
- [ ] Enable CDF on all Silver tables
- [ ] Document CDF retention policy per data domain
- [ ] Develop Gold job template using table_changes()
- [ ] Implement reconciliation job using CDF
- [ ] Test CDF query performance at scale
- [ ] Configure alerting for reconciliation failures
- [ ] Document CDF in data contracts
- [ ] Add CDF queries to runbooks
- [ ] Train team on CDF operations

---

## References
- Databricks CDF Docs: https://docs.databricks.com/en/delta/change-data-feed.html
- CDF Use Cases: https://www.databricks.com/blog/2022/02/22/incremental-data-with-change-data-feed-cdf.html
- CDF Performance Tuning: https://docs.databricks.com/en/performance-tuning/index.html
