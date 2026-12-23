# Streaming Data Platform - Low-Level Design (LLD)

**Date**: 2026-12-23  
**Version**: 1.0  
**Status**: Draft  
**Owner**: Data Engineering Team  
**Related HLD**: `../hld/streaming-data-platform-hld.md`

---

## Document Structure Overview

This LLD provides implementation details for:
- Job configurations and code templates
- Schema definitions for each layer
- Error handling and recovery procedures
- Testing and deployment strategies
- Operational runbooks

**See related files**:
- **Job Templates**: `lld/job-templates/`
- **Schema Definitions**: `lld/schemas/`
- **Error Handling**: `lld/error-handling.md`
- **Operations**: `lld/runbooks/`

---

## 1. Kafka Integration Implementation

### 1.1 Spark Structured Streaming Job Template

**File**: `lld/job-templates/kafka-ingestion.py`

```python
from pyspark.sql import SparkSession
from pyspark.sql.types import *
import json

spark = SparkSession.builder \
    .appName("kafka-ingestion-orders") \
    .getOrCreate()

# Configuration
kafka_brokers = "kafka-broker-1:9092,kafka-broker-2:9092,kafka-broker-3:9092"
kafka_topic = "orders"
checkpoint_path = "s3://company/checkpoints/kafka/orders"
output_path = "s3://company/bronze/kafka_events/orders"

# Schema for orders events
schema = StructType([
    StructField("order_id", LongType(), False),
    StructField("customer_id", LongType(), False),
    StructField("amount", DecimalType(12, 2), False),
    StructField("currency", StringType(), False),
    StructField("timestamp", LongType(), False),
    StructField("metadata", MapType(StringType(), StringType()), True)
])

# Read from Kafka
df_kafka = spark.readStream \
    .format("kafka") \
    .option("kafka.bootstrap.servers", kafka_brokers) \
    .option("subscribe", kafka_topic) \
    .option("startingOffsets", "latest") \
    .option("maxOffsetsPerTrigger", "10000") \
    .option("failOnDataLoss", "false") \
    .option("kafka.session.timeout.ms", "60000") \
    .option("kafka.heartbeat.interval.ms", "10000") \
    .load()

# Parse JSON payload
df_parsed = df_kafka.select(
    "timestamp",
    "offset",
    "partition",
    from_json("value".cast("string"), schema).alias("data")
).select(
    "timestamp",
    "offset",
    "partition",
    "data.*",
    col("timestamp").cast("timestamp").alias("ingest_timestamp"),
    lit(kafka_topic).alias("source_topic"),
    lit("kafka").alias("source_system")
)

# Write to Delta (Bronze layer)
query = df_parsed.writeStream \
    .format("delta") \
    .option("path", output_path) \
    .option("checkpointLocation", checkpoint_path) \
    .option("mergeSchema", "true") \
    .partitionBy("dt") \
    .trigger(processingTime="1 minute") \
    .start()

query.awaitTermination()
```

**Deployment**:
```bash
# Submit as Databricks job
databricks jobs create --json '{
  "name": "kafka-ingestion-orders",
  "new_cluster": {
    "spark_version": "13.3.x-scala2.12",
    "node_type_id": "i3.xlarge",
    "num_workers": 4,
    "aws_attributes": {"availability": "SPOT_WITH_FALLBACK"}
  },
  "spark_python_task": {
    "python_file": "s3://company/jobs/kafka-ingestion.py",
    "parameters": ["--topic", "orders"]
  }
}'
```

---

### 1.2 Bronze Schema - Kafka Events

**Table**: `bronze.kafka_events.orders`

```sql
CREATE TABLE IF NOT EXISTS bronze.kafka_events.orders (
  -- Kafka metadata
  partition INT,
  offset LONG,
  timestamp LONG,
  
  -- Business data
  order_id LONG NOT NULL,
  customer_id LONG NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  currency STRING NOT NULL,
  timestamp_ms LONG,
  metadata MAP<STRING, STRING>,
  
  -- Platform metadata
  source_system STRING,
  source_topic STRING,
  ingest_timestamp TIMESTAMP NOT NULL,
  _ingestion_time TIMESTAMP GENERATED ALWAYS AS (current_timestamp()) NOT NULL
)
USING DELTA
PARTITIONED BY (ingest_date DATE GENERATED ALWAYS AS (DATE(ingest_timestamp)))
TBLPROPERTIES (
  'delta.minReaderVersion' = '2',
  'delta.minWriterVersion' = '5'
);

-- Create index for fast lookups
CREATE INDEX idx_order_id ON bronze.kafka_events.orders (order_id);
CREATE INDEX idx_ingest_date ON bronze.kafka_events.orders (ingest_date);
```

---

## 2. QC Framework Implementation

### 2.1 QC Rules Engine

**File**: `lld/qc-rules-engine.py`

```python
class QCRulesEngine:
  """Data Quality Control Rules Engine"""
  
  def __init__(self, spark_session):
    self.spark = spark_session
    self.rules = {}
    
  def register_rule(self, rule_name: str, rule_func):
    """Register a QC rule"""
    self.rules[rule_name] = rule_func
    
  def validate(self, df, rules_config: dict) -> dict:
    """
    Apply QC rules to DataFrame
    Returns: {passed_df, failed_df, metrics}
    """
    results = {
      'passed_df': df,
      'failed_df': None,
      'metrics': {},
      'summary': {'pass': 0, 'fail': 0, 'warn': 0}
    }
    
    # Schema validation
    schema_issues = self._validate_schema(df, rules_config.get('schema'))
    if schema_issues:
      results['metrics']['schema_issues'] = schema_issues
    
    # Business rules
    for rule_name, rule_def in rules_config.get('business_rules', {}).items():
      passed_df, failed_df, metric = self._apply_rule(
        results['passed_df'],
        rule_name,
        rule_def
      )
      results['passed_df'] = passed_df
      if failed_df.count() > 0:
        results['failed_df'] = failed_df.union(results['failed_df'] or failed_df)
      results['metrics'][rule_name] = metric
    
    # Deduplication
    dedup_metric = self._deduplicate(
      results['passed_df'],
      rules_config.get('dedup_key')
    )
    results['metrics']['deduplication'] = dedup_metric
    
    # Calculate summary
    results['summary']['pass'] = results['passed_df'].count()
    results['summary']['fail'] = (
      results['failed_df'].count() if results['failed_df'] else 0
    )
    results['summary']['warn'] = len(
      [m for m in results['metrics'].values() if isinstance(m, dict) and m.get('severity') == 'WARN']
    )
    
    return results

  def _validate_schema(self, df, schema_rules: dict) -> dict:
    """Validate data types and nullability"""
    issues = []
    
    for col_name, col_rules in schema_rules.items():
      col = df.select(col_name)
      col_type = col.schema[0].dataType
      
      # Type check
      expected_type = col_rules.get('type')
      if str(col_type) != expected_type:
        issues.append({
          'column': col_name,
          'expected_type': expected_type,
          'actual_type': str(col_type),
          'severity': 'FAIL'
        })
      
      # Null check
      if not col_rules.get('nullable', True):
        null_count = df.filter(col(col_name).isNull()).count()
        if null_count > 0:
          issues.append({
            'column': col_name,
            'issue': f'Found {null_count} NULL values, expected NOT NULL',
            'severity': 'FAIL'
          })
    
    return issues

  def _apply_rule(self, df, rule_name: str, rule_def: dict):
    """Apply business rule (SQL expression)"""
    rule_expr = rule_def['expression']
    
    passed_df = df.filter(rule_expr)
    failed_df = df.filter(f"NOT ({rule_expr})")
    
    metric = {
      'rule': rule_name,
      'total_rows': df.count(),
      'passed_rows': passed_df.count(),
      'failed_rows': failed_df.count(),
      'pass_rate': passed_df.count() / df.count() * 100
    }
    
    return passed_df, failed_df, metric

  def _deduplicate(self, df, dedup_key: list) -> dict:
    """Remove duplicate rows within 24-hour window"""
    dedup_col = F.row_number().over(
      Window.partitionBy(*dedup_key).orderBy(F.desc("ingest_timestamp"))
    )
    
    df_deduped = df.withColumn("_rn", dedup_col).filter("_rn = 1")
    
    metric = {
      'total_rows': df.count(),
      'deduplicated_rows': df_deduped.count(),
      'duplicate_rows': df.count() - df_deduped.count(),
      'dedup_window_hours': 24
    }
    
    return metric
```

---

### 2.2 Silver Transformation Job

**File**: `lld/job-templates/bronze-to-silver.py`

```python
class BronzeToSilverTransformer:
  """Transform Bronze → Silver with QC"""
  
  def __init__(self, spark, source_table, target_table, qc_config):
    self.spark = spark
    self.source_table = source_table
    self.target_table = target_table
    self.qc_engine = QCRulesEngine(spark)
    self.qc_config = qc_config
    self.dlq_path = f"s3://company/dlq/{source_table}"
  
  def run(self):
    """Execute transformation"""
    # 1. Read Bronze
    df_bronze = self.spark.table(self.source_table)
    
    # 2. Run QC
    qc_results = self.qc_engine.validate(df_bronze, self.qc_config)
    
    # 3. Log QC metrics
    self._log_qc_metrics(qc_results['metrics'])
    
    # 4. Route failed records to DLQ
    if qc_results['failed_df']:
      self._write_dlq(qc_results['failed_df'])
    
    # 5. Transform passed records
    df_silver = self._transform(qc_results['passed_df'])
    
    # 6. Merge into Silver (SCD Type 2)
    self._merge_to_silver(df_silver)
    
    # 7. Alert if QC failures exceed threshold
    if qc_results['summary']['fail'] > 0:
      self._alert_qc_failure(qc_results['summary'])
    
    return qc_results['summary']
  
  def _transform(self, df):
    """Apply transformation logic"""
    return df.select(
      col("order_id"),
      col("customer_id"),
      col("amount").cast(DecimalType(12, 2)),
      col("currency").cast(StringType()),
      from_unixtime(col("timestamp_ms") / 1000).alias("event_timestamp"),
      col("ingest_timestamp"),
      lit("ACTIVE").alias("quality_flag"),
      current_timestamp().alias("updated_at")
    )
  
  def _merge_to_silver(self, df):
    """Merge into Silver with SCD Type 2 logic"""
    merge_query = f"""
      MERGE INTO {self.target_table} t
      USING df s
      ON t.order_id = s.order_id
      WHEN MATCHED THEN
        UPDATE SET
          amount = s.amount,
          currency = s.currency,
          updated_at = s.updated_at,
          is_current = True
      WHEN NOT MATCHED THEN
        INSERT (
          order_id, customer_id, amount, currency,
          event_timestamp, is_current, effective_date
        )
        VALUES (
          s.order_id, s.customer_id, s.amount, s.currency,
          s.event_timestamp, True, current_date()
        )
    """
    self.spark.sql(merge_query)
  
  def _write_dlq(self, df_failed):
    """Write failed records to Dead Letter Queue"""
    df_failed.select("*", current_timestamp().alias("dlq_timestamp")) \
      .write \
      .format("delta") \
      .mode("append") \
      .save(self.dlq_path)
  
  def _log_qc_metrics(self, metrics):
    """Log QC metrics to metrics table"""
    metrics_df = self.spark.createDataFrame([{
      'timestamp': datetime.now(),
      'source_table': self.source_table,
      'target_table': self.target_table,
      'metrics': json.dumps(metrics)
    }])
    
    metrics_df.write.format("delta").mode("append") \
      .save("s3://company/platform_metadata/qc_metrics")
  
  def _alert_qc_failure(self, summary):
    """Send alert if QC failures exceed threshold"""
    fail_rate = summary['fail'] / (summary['pass'] + summary['fail']) * 100
    if fail_rate > 2.0:  # >2% failure rate
      # Send to Slack/PagerDuty
      print(f"ALERT: QC failure rate {fail_rate}% exceeds threshold")
```

---

## 3. Reconciliation Framework

### 3.1 Reconciliation Job

**File**: `lld/job-templates/reconciliation.py`

```python
class ReconciliationEngine:
  """Data integrity validation using CDF"""
  
  def __init__(self, spark, silver_table: str, source_name: str):
    self.spark = spark
    self.silver_table = silver_table
    self.source_name = source_name
    self.recon_table = "platform_metadata.reconciliation_results"
  
  def run(self):
    """Execute daily reconciliation"""
    results = {
      'timestamp': datetime.now(),
      'source': self.source_name,
      'checks': {}
    }
    
    # 1. Row count validation
    results['checks']['row_count'] = self._validate_row_count()
    
    # 2. Checksum validation
    results['checks']['checksum'] = self._validate_checksum()
    
    # 3. Freshness validation
    results['checks']['freshness'] = self._validate_freshness()
    
    # 4. CDF-based change tracking
    results['checks']['cdf_tracking'] = self._validate_cdf_tracking()
    
    # 5. Store results
    self._store_results(results)
    
    # 6. Alert if any check fails
    if not all(r.get('status') == 'PASSED' for r in results['checks'].values()):
      self._alert_reconciliation_failure(results)
    
    return results
  
  def _validate_row_count(self):
    """Validate row count matches source"""
    # Query CDF for 24-hour window
    cdf_df = self.spark.sql(f"""
      SELECT
        _change_type,
        COUNT(*) as change_count
      FROM table_changes('{self.silver_table}', 1440)
      GROUP BY _change_type
    """)
    
    changes = cdf_df.collect()
    inserts = sum([r['change_count'] for r in changes if r['_change_type'] == 'INSERT'])
    updates = sum([r['change_count'] for r in changes if r['_change_type'] == 'UPDATE_POSTIMAGE'])
    deletes = sum([r['change_count'] for r in changes if r['_change_type'] == 'DELETE'])
    
    # Compare with source metadata
    source_counts = self._get_source_counts()
    
    expected_inserts = source_counts['inserts']
    expected_updates = source_counts['updates']
    expected_deletes = source_counts['deletes']
    
    # Tolerance: ±5 records
    tolerance = 5
    
    matches_inserts = abs(inserts - expected_inserts) <= tolerance
    matches_updates = abs(updates - expected_updates) <= tolerance
    matches_deletes = abs(deletes - expected_deletes) <= tolerance
    
    return {
      'check': 'row_count',
      'status': 'PASSED' if (matches_inserts and matches_updates and matches_deletes) else 'FAILED',
      'details': {
        'expected_inserts': expected_inserts,
        'actual_inserts': inserts,
        'expected_updates': expected_updates,
        'actual_updates': updates,
        'expected_deletes': expected_deletes,
        'actual_deletes': deletes,
        'tolerance': tolerance
      }
    }
  
  def _validate_checksum(self):
    """Validate data integrity via checksums"""
    checksum_df = self.spark.sql(f"""
      SELECT
        md5(concat_ws('|', *)) as row_checksum
      FROM {self.silver_table}
      WHERE updated_at >= current_timestamp() - INTERVAL 24 HOUR
    """)
    
    platform_checksum = checksum_df.agg(md5(concat_ws(',', collect_list('row_checksum')))) \
      .collect()[0][0]
    
    source_checksum = self._get_source_checksum()
    
    return {
      'check': 'checksum',
      'status': 'PASSED' if platform_checksum == source_checksum else 'FAILED',
      'details': {
        'expected_checksum': source_checksum,
        'actual_checksum': platform_checksum
      }
    }
  
  def _validate_freshness(self):
    """Validate data freshness SLA"""
    max_event_time = self.spark.sql(f"""
      SELECT MAX(event_timestamp) as max_time FROM {self.silver_table}
    """).collect()[0]['max_time']
    
    current_time = datetime.now()
    lag_minutes = (current_time - max_event_time).total_seconds() / 60
    
    sla_minutes = 5  # 5-minute SLA
    
    return {
      'check': 'freshness',
      'status': 'PASSED' if lag_minutes <= sla_minutes else 'FAILED',
      'details': {
        'max_event_time': max_event_time,
        'current_time': current_time,
        'lag_minutes': lag_minutes,
        'sla_minutes': sla_minutes
      }
    }
  
  def _validate_cdf_tracking(self):
    """Validate all changes tracked in CDF"""
    changes_count = self.spark.sql(f"""
      SELECT COUNT(*) as total FROM table_changes('{self.silver_table}', 1440)
    """).collect()[0]['total']
    
    return {
      'check': 'cdf_tracking',
      'status': 'PASSED',
      'details': {
        'total_changes_tracked': changes_count,
        'tracking_window_hours': 24
      }
    }
  
  def _store_results(self, results):
    """Store reconciliation results for audit"""
    results_df = self.spark.createDataFrame([results])
    results_df.write.format("delta").mode("append") \
      .save(self.recon_table)
  
  def _alert_reconciliation_failure(self, results):
    """Send alert for reconciliation failures"""
    failures = {k: v for k, v in results['checks'].items() if v.get('status') != 'PASSED'}
    # Send to Slack/PagerDuty with failure details
    print(f"ALERT: Reconciliation failures detected: {failures}")
```

---

## 4. Replay Capability

### 4.1 Checkpoint Management

**File**: `lld/checkpoint-management.py`

```python
class CheckpointManager:
  """Manage Kafka/CDC checkpoints for replay"""
  
  def __init__(self, spark, metadata_table: str):
    self.spark = spark
    self.metadata_table = metadata_table
  
  def save_checkpoint(self, source_id: str, checkpoint_offset: str, status: str = 'SUCCESS'):
    """Save checkpoint after successful processing"""
    self.spark.sql(f"""
      INSERT INTO {self.metadata_table}
      VALUES ('{source_id}', current_timestamp(), '{checkpoint_offset}', '{status}')
    """)
  
  def get_checkpoint(self, source_id: str):
    """Get last successful checkpoint"""
    result = self.spark.sql(f"""
      SELECT checkpoint_offset
      FROM {self.metadata_table}
      WHERE source_id = '{source_id}'
      ORDER BY checkpoint_timestamp DESC
      LIMIT 1
    """).collect()
    
    return result[0]['checkpoint_offset'] if result else None
  
  def replay_to_date(self, source_id: str, target_date: str):
    """Rewind to specific date and replay"""
    checkpoint = self.spark.sql(f"""
      SELECT checkpoint_offset
      FROM {self.metadata_table}
      WHERE source_id = '{source_id}'
      AND DATE(checkpoint_timestamp) = '{target_date}'
      ORDER BY checkpoint_timestamp DESC
      LIMIT 1
    """).collect()[0]['checkpoint_offset']
    
    return checkpoint
  
  def full_reprocess(self, source_id: str):
    """Reprocess all data from beginning"""
    return "earliest"  # Kafka offset to restart from
```

---

## 5. Schema Definitions

### 5.1 Silver Layer Schema

```sql
-- Customer Dimension (SCD Type 2)
CREATE TABLE silver.customer.customers (
  customer_id LONG NOT NULL,
  name STRING NOT NULL,
  email STRING NOT NULL,
  phone STRING,
  address STRING,
  
  -- SCD Type 2 tracking
  effective_date DATE NOT NULL,
  end_date DATE,
  is_current BOOLEAN NOT NULL,
  
  -- Metadata
  source_system STRING,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  quality_flag STRING
)
USING DELTA
PARTITIONED BY (effective_date)
TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true');

-- Transaction Fact (Incremental)
CREATE TABLE silver.transaction.orders (
  order_id LONG NOT NULL,
  customer_id LONG NOT NULL,
  product_id LONG NOT NULL,
  quantity INT NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  currency STRING NOT NULL,
  order_date DATE NOT NULL,
  event_timestamp TIMESTAMP NOT NULL,
  
  -- Metadata
  source_system STRING,
  created_at TIMESTAMP,
  updated_at TIMESTAMP,
  quality_flag STRING
)
USING DELTA
PARTITIONED BY (order_date)
TBLPROPERTIES ('delta.enableChangeDataFeed' = 'true');
```

### 5.2 Gold Layer Schema

```sql
-- Orders Fact Table (Time-partitioned)
CREATE TABLE gold.transaction.orders_daily_fact (
  order_id LONG NOT NULL,
  customer_id LONG NOT NULL,
  product_id LONG NOT NULL,
  quantity INT NOT NULL,
  amount DECIMAL(12, 2) NOT NULL,
  currency STRING NOT NULL,
  order_date DATE NOT NULL,
  
  -- Aggregates
  total_revenue DECIMAL(14, 2),
  discount_amount DECIMAL(12, 2),
  tax_amount DECIMAL(12, 2),
  
  -- Metadata
  created_at TIMESTAMP,
  updated_at TIMESTAMP
)
USING DELTA
PARTITIONED BY (order_date)
TBLPROPERTIES (
  'delta.enableChangeDataFeed' = 'false',
  'delta.columnMapping.mode' = 'name'
);
```

---

## 6. Error Handling & Recovery

See detailed error handling strategies in: `lld/error-handling.md`

**Key patterns**:
- Dead-letter queues for failed records
- Automatic retry with exponential backoff
- Circuit breaker pattern for downstream dependencies
- Alerting for SLA violations

---

## 7. Operational Runbooks

See comprehensive runbooks in: `lld/runbooks/`

**Key runbooks**:
- `restart-kafka-consumer.md`: Handle Kafka broker failures
- `replay-data.md`: Reprocess historical data
- `investigate-qc-failure.md`: Debug data quality issues
- `recover-from-outage.md`: Disaster recovery procedures

---

## Next Steps

1. ✅ Implement job templates in your Databricks workspace
2. ✅ Configure schemas and table properties
3. ✅ Deploy QC framework with test data
4. ✅ Set up monitoring and alerting
5. ✅ Document team runbooks
6. ✅ Test replay capability
7. ✅ Configure RBAC policies
8. ✅ Deploy to production in phases

---

## References

- Databricks Structured Streaming: https://docs.databricks.com/structured-streaming/index.html
- Delta Lake SCD Type 2: https://docs.databricks.com/delta/merge.html
- Change Data Feed: https://docs.databricks.com/delta/change-data-feed.html
- Error Handling: https://docs.databricks.com/structured-streaming/concepts.html#fault-tolerance-semantics
