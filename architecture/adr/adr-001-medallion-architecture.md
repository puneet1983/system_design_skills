# ADR-001: Medallion Architecture (Bronze → Silver → Gold)

**Date**: 2026-12-23  
**Status**: Accepted  
**Authors**: Data Architecture Team  
**Related HLD**: `streaming-data-platform-hld.md`

---

## Decision

We will adopt the **Medallion Architecture** (Bronze → Silver → Gold layering) for organizing data in Delta Lake, with:
- **Bronze**: Raw, unvalidated data as-received from sources
- **Silver**: Cleaned, deduplicated, validated data ready for analysis
- **Gold**: Aggregated, domain-specific data products exposed to consumers

---

## Context

### Problem Statement
How should we organize streaming data to balance:
- **Raw data preservation** for auditing and replay
- **Data quality & cleanliness** for reliable downstream use
- **Performance & cost** for large-scale analytics
- **Governance & traceability** for compliance

### Constraints
- Must support replay capability for audits
- Must enable Change Data Capture (CDF) tracking
- Must work at scale (100k+ events/sec)
- Must integrate with Unity Catalog for governance

---

## Alternatives Considered

### Alternative 1: Single Unified Layer
**Description**: Store all data (raw + cleaned) in one Delta table per source.

**Pros**:
- Simpler schema
- Fewer storage costs (no duplication)

**Cons**:
- **Tight coupling**: Changes to validation rules break downstream queries
- **Poor audit trail**: Raw data overwrites without history
- **Replay complexity**: Difficult to reprocess with different rules
- **Data quality issues**: Consumers can't distinguish good from bad data

**Verdict**: ❌ Rejected - Insufficient separation of concerns.

---

### Alternative 2: Data Vault 2.0
**Description**: Hubs, Links, Satellites architecture for extreme traceability.

**Pros**:
- Highly normalized, audit-friendly
- Excellent historical tracking

**Cons**:
- **High operational complexity**: Requires specialized expertise
- **Performance overhead**: Many JOINs for simple queries
- **Maintenance burden**: More tables and logic to manage
- **Steep learning curve**: Team onboarding takes longer

**Verdict**: ❌ Rejected - Over-engineered for current scope.

---

### Alternative 3: Medallion Architecture (Lambda Architecture variant)
**Description**: Separate layers with explicit transformation gates.

**Pros**:
- **Clear separation of concerns**: Each layer has distinct responsibility
- **Quality enforcement**: Validation at Bronze → Silver boundary
- **Replay-friendly**: Raw data preserved indefinitely
- **Standard industry practice**: Wide tool support and documentation
- **Cost-effective**: Store once, transform efficiently
- **Scalable**: Each layer independently optimized

**Cons**:
- Duplication: Some data redundancy between layers
- Maintenance: Multiple transformation pipelines to manage

**Verdict**: ✅ **Selected** - Best balance of simplicity, governance, and scalability.

---

## Decision Rationale

### Why Medallion?

1. **Audit & Replay**: Bronze preserves raw state indefinitely
   - Enables compliance audits: "What was the data on date X?"
   - Supports replay: Reprocess with new transformation logic
   - Root cause analysis: Investigate data quality issues at source

2. **Quality Control Gateway**: Silver layer enforces standards
   - QC rules applied consistently at Bronze → Silver
   - Invalid records → dead-letter, not silently dropped
   - Consumers trust Silver and Gold data quality

3. **Governance & Lineage**: Three layers = three governance checkpoints
   - Bronze: Raw source, ownership tracking
   - Silver: Transformation rules, QC policies
   - Gold: Business rules, access restrictions

4. **Performance Optimization**: Each layer tuned for its use case
   - Bronze: Optimized for write throughput (append-only)
   - Silver: Partitioned/Z-ordered for analysis
   - Gold: Heavily indexed for BI queries

5. **Cost Efficiency**: Avoid storing intermediate transformations
   - Bronze → Silver → Gold is a pipeline, not duplication
   - Delete old Bronze/Silver after retention (90 days / 2 years)
   - Only keep Gold long-term

---

## Implementation Details

### Bronze Layer Characteristics
```
Schema:
  - source_system (string): origin system identifier
  - ingest_timestamp (timestamp): when record entered platform
  - raw_payload (string/binary): original data as-received
  - _file_path (string): for Auto Loader tracking
  - _ingestion_time (timestamp): Spark ingestion timestamp

Partitioning: by ingest_date (YYYY-MM-DD)
Retention: 90 days (compliance + replay window)
TTL Policy: Auto-delete older partitions
Write Mode: Append-only
CDF: Not required (source of truth is raw)
Clustering: None (optimize for throughput)

Example Table:
  bronze.kafka_events.orders_raw
  bronze.cdc_changes.customers_snapshot
  bronze.files.application_logs
```

### Silver Layer Characteristics
```
Schema:
  - business_key (string): natural key
  - dimensions (string cols): parsed, typed, validated
  - measures (numeric cols): aggregates, counts
  - metadata_cols:
      - is_valid (boolean): passed QC
      - quality_flag (string): PASS/WARN/FAIL
      - _change_type (string): I/U/D for CDF
      - effective_date (date): SCD Type 2
      - end_date (date): SCD Type 2 marker

Partitioning: by partition_date (YYYY-MM-DD)
Retention: 2 years (business analytics history)
TTL Policy: Auto-delete older partitions
Write Mode: Merge (upsert for SCD2)
CDF: ENABLED (track all changes for reconciliation)
Clustering: Z-order by hot dimensions (customer_id, product_id)

Example Table:
  silver.transaction.orders
  silver.customer.customers
  silver.product.products
```

### Gold Layer Characteristics
```
Schema:
  - fact/dimension tables
  - business_key
  - business metrics
  - no technical metadata

Partitioning: by date_key or month (YYYY-MM-DD format)
Retention: Per business domain (1-7 years)
TTL Policy: Governed by business requirements
Write Mode: Merge or replace (domain-specific)
CDF: Optional (if downstream CDC needed)
Clustering: Z-order by frequently filtered columns

Example Tables:
  gold.orders.orders_daily_fact
  gold.customer.customer_dimensions
  gold.product.product_aggregates
```

---

## Transformation Pipeline

```
Bronze Job (Spark Structured Streaming)
  Input: Kafka topics, CDC streams, Auto Loader files
  Output: Append to Bronze tables
  Frequency: Continuous
  SLA: Sub-second

Silver Job (Micro-batch or Streaming)
  Input: Bronze tables
  Steps:
    1. Schema validation (types, nulls)
    2. Business rule enforcement
    3. Deduplication (24h window)
    4. SCD Type 2 tracking
    5. Route invalid → DLQ
  Output: Merge into Silver tables
  Frequency: Hourly
  SLA: 5 minutes latency

Gold Job (Daily/Batch)
  Input: Silver tables
  Steps:
    1. Dimension enrichment
    2. Fact aggregation
    3. Business calculation
    4. Consistency check
  Output: Replace Gold tables
  Frequency: Daily (or hourly for fast-moving)
  SLA: Next-business-day availability
```

---

## Impact Analysis

### Benefits
✅ **Clear Data Contracts**: Each layer has explicit responsibilities  
✅ **Auditability**: Raw data preserved for compliance  
✅ **Quality Assurance**: QC failures isolated to Silver layer  
✅ **Performance**: Each layer optimized independently  
✅ **Governance**: Easier access control at layer level  
✅ **Scalability**: Proven pattern used by Netflix, Databricks, others  

### Trade-offs
⚠️ **Storage**: 2-3x duplication between layers (mitigated by TTL)  
⚠️ **Complexity**: More pipelines to manage  
⚠️ **Latency**: Triple processing (Bronze → Silver → Gold)  
⚠️ **Maintenance**: Transformation logic scattered across pipelines  

### Mitigation
- TTL policies on Bronze/Silver to control storage costs
- Templated pipeline framework to reduce maintenance
- Monitoring/alerting to detect SLA violations early
- Documentation of data contracts per layer

---

## Compliance & Governance

### Data Lineage
- Unity Catalog tracks column-level lineage
- Bronze → Silver → Gold traceability explicit
- Consumer queries show upstream dependencies

### Audit Trail
- Bronze preserves raw state → immutable audit trail
- CDF on Silver tracks all transformations
- Metadata table records pipeline execution history

### RBAC
- Bronze access: Data engineers only
- Silver access: Data engineers + analysts
- Gold access: Analysts + BI tools + external partners

---

## Decision Outcomes

This decision enables:
1. ✅ Replay capability (preserve Bronze indefinitely or configurable TTL)
2. ✅ QC framework (validate at Silver entry point)
3. ✅ Reconciliation (CDF tracks changes, enables data comparison)
4. ✅ RBAC (access control per layer)
5. ✅ Governance (traceability, lineage, audit)

---

## Related Decisions
- **ADR-002**: Change Data Feed (CDF) enablement on Silver tables
- **ADR-003**: Data retention & TTL policies per layer
- **ADR-004**: Exactly-once semantics vs at-least-once trade-off

---

## Implementation Checklist
- [ ] Define Bronze/Silver/Gold schemas per data source
- [ ] Implement Bronze ingestion jobs
- [ ] Implement Silver transformation jobs
- [ ] Implement QC framework with dead-letter handling
- [ ] Configure TTL policies and storage lifecycle
- [ ] Set up data lineage in Unity Catalog
- [ ] Configure RBAC per layer
- [ ] Document data contracts for each layer
- [ ] Create runbooks for common operations (replay, reprocessing)

---

## References
- Databricks Medallion Architecture: https://www.databricks.com/blog/2022/06/24/partitioning-delta-lake-tables-guide.html
- Delta Lake Schema Evolution: https://docs.databricks.com/en/delta/data-quality.html
- Change Data Feed: https://docs.databricks.com/en/delta/change-data-feed.html
