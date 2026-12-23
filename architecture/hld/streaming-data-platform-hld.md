# Streaming Data Platform - High-Level Design (HLD)

**Date**: 2026-12-23  
**Version**: 1.0  
**Status**: Draft  
**Owner**: Data Architecture Team  
**Related Requirements**: `architecture/requirements/streaming-data-platform-requirements.md`

---

## Executive Summary

This HLD describes a scalable, production-grade streaming data platform built on Databricks and Unity Catalog. The architecture ingests real-time data from multiple sources (Kafka, CDC, Auto Loader), processes it through a medallion architecture (Bronze → Silver → Gold), and exposes governed data products via Unity Catalog with RBAC.

**Key Capabilities**:
- Multi-source streaming ingestion with schema validation
- Change Data Capture (CDC) for database synchronization
- Replay capability for auditing and reprocessing
- Quality Control (QC) framework for data validation
- Reconciliation framework for data integrity checks
- Role-based access control via Unity Catalog

---

## Architecture Context

### Scope
- **In Scope**: Data ingestion, processing, storage, governance, and access control
- **Out of Scope**: ML model training/serving, external API proxies, UI/dashboards

### Stakeholders
| Role | Concerns |
|------|----------|
| Data Engineers | Reliability, maintainability, monitoring |
| Data Analysts | Freshness, accessibility, schema documentation |
| Security/Compliance | Access control, audit trails, data classification |
| Finance/FinOps | Cost efficiency, resource utilization |
| Business Users | Data quality, SLA compliance, self-service access |

### Assumptions
1. Databricks workspace with Unity Catalog already provisioned
2. Cloud storage (S3/ADLS/GCS) available and accessible
3. Kafka cluster accessible with TLS/SASL authentication
4. Source databases support CDC or snapshot-based export
5. Team has intermediate-to-advanced Databricks skills
6. Compute budget available for streaming job autoscaling

---

## Logical Architecture

### Layered Data Model (Medallion Architecture)

```
SOURCE SYSTEMS
     ↓
┌────────────────────────────────────────────────┐
│          BRONZE LAYER (Raw Ingestion)          │
│  - Kafka streams → streaming jobs              │
│  - CDC/debezium → incremental tables           │
│  - Auto Loader → cloud file ingestion          │
│  - Schema: Exact source structure + metadata   │
│  - Format: Delta Lake                          │
└────────────────────────────────────────────────┘
     ↓ (Spark Structured Streaming)
┌────────────────────────────────────────────────┐
│     SILVER LAYER (Transformation & QC)         │
│  - Deduplication & schema validation           │
│  - Type casting & null handling                │
│  - Business rule enforcement                   │
│  - Quarantine invalid records → dead letter    │
│  - Incremental updates (SCD Type 2)            │
│  - Format: Delta Lake with CDF enabled         │
└────────────────────────────────────────────────┘
     ↓ (Batch + Streaming)
┌────────────────────────────────────────────────┐
│   GOLD LAYER (Aggregated Data Products)        │
│  - Dimensional tables (slow-changing dims)     │
│  - Fact tables (time-partitioned)              │
│  - Domain-specific aggregations                │
│  - Governed via Unity Catalog                  │
│  - Format: Delta Lake, optimized queries       │
└────────────────────────────────────────────────┘
     ↓
  CONSUMERS
  (BI, Analytics, ML, External APIs)
```

### Component Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     SOURCE LAYER                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │   Kafka      │  │  PostgreSQL  │  │  Cloud Files │           │
│  │  Cluster     │  │  (w/ CDC)    │  │   (S3/ADLS)  │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
  ↓                    ↓                    ↓

┌─────────────────────────────────────────────────────────────────┐
│                   INGESTION LAYER                               │
│  ┌──────────────────────────────────────────────────────────┐   │
│  │  Spark Structured Streaming Jobs (auto-scaling cluster)  │   │
│  │  - Kafka Consumer  - CDC Reader  - Auto Loader           │   │
│  │  - Schema Registry integration                           │   │
│  │  - Checkpoint management (for replay)                    │   │
│  └──────────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────────┘
  ↓

┌─────────────────────────────────────────────────────────────────┐
│                   PROCESSING LAYER                              │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  BRONZE TABLES (Raw Delta Lake tables)                 │     │
│  │  - Raw events, change logs, file imports               │     │
│  │  - Checkpoint offsets for replay capability            │     │
│  │  - TTL policy: 90 days                                 │     │
│  └────────────────────────────────────────────────────────┘     │
│            ↓                                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  QC & VALIDATION ENGINE                               │     │
│  │  - Row-level validation rules                          │     │
│  │  - Schema enforcement                                  │     │
│  │  - Duplicates detection                                │     │
│  │  - Null/type validation                                │     │
│  │  - Route to dead-letter on failure                     │     │
│  └────────────────────────────────────────────────────────┘     │
│            ↓                                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  SILVER TABLES (Cleaned & Deduplicated)                │     │
│  │  - Change Data Feed (CDF) enabled                       │     │
│  │  - SCD Type 2 for dimensions                            │     │
│  │  - TTL policy: 2 years                                 │     │
│  │  - CDF tracked changes available for reconciliation    │     │
│  └────────────────────────────────────────────────────────┘     │
│            ↓                                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  RECONCILIATION ENGINE                                │     │
│  │  - Row-count validation (source vs target)             │     │
│  │  - Data quality metrics (completeness, accuracy)       │     │
│  │  - CDF-based change tracking                           │     │
│  │  - Anomaly detection                                   │     │
│  └────────────────────────────────────────────────────────┘     │
│            ↓                                                     │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  GOLD TABLES (Aggregated Data Products)                │     │
│  │  - Domain-specific tables (Customer, Product, Order)   │     │
│  │  - Time-partitioned for performance                    │     │
│  │  - TTL policy: Per business domain                     │     │
│  └────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
  ↓

┌─────────────────────────────────────────────────────────────────┐
│                   GOVERNANCE LAYER                              │
│  ┌────────────────────────────────────────────────────────┐     │
│  │  UNITY CATALOG                                         │     │
│  │  - 3-level namespace (Catalog → Schema → Table)        │     │
│  │  - Data classification tags (PII, sensitive, public)   │     │
│  │  - Column-level lineage                                │     │
│  │  - RBAC via workspace groups / external IdP            │     │
│  │  - Audit logs for all access                           │     │
│  └────────────────────────────────────────────────────────┘     │
└─────────────────────────────────────────────────────────────────┘
  ↓

┌─────────────────────────────────────────────────────────────────┐
│                   CONSUMPTION LAYER                             │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐           │
│  │ BI Tools     │  │  ML Features │  │  Analytics   │           │
│  │ (Tableau,    │  │  Store       │  │  Notebooks   │           │
│  │  Power BI)   │  │              │  │              │           │
│  └──────────────┘  └──────────────┘  └──────────────┘           │
└─────────────────────────────────────────────────────────────────┘
```

---

## Key Subsystems

### 1. Kafka Integration Subsystem

**Purpose**: Ingest streaming events from Kafka topics in real-time.

**Components**:
- **Kafka Consumers** (Spark Structured Streaming)
  - Subscribe to multiple topics with consumer groups
  - Start offset strategy: Latest or earliest (per topic)
  - Checkpoint management in cloud storage for resumption
  
- **Schema Registry Integration**
  - Validate messages against Avro/Protobuf schemas
  - Handle schema evolution gracefully
  - Reject invalid messages → dead-letter queue

- **Exactly-Once Semantics**
  - Idempotent writes using unique keys
  - Kafka offset tracking in Bronze table checkpoints
  - Deduplication window: 24 hours

**Scaling Strategy**:
- Partitioned topics → parallel Spark tasks
- Auto-scaling Databricks cluster based on lag
- Alert if consumer lag exceeds 5 minutes

---

### 2. Database CDC Subsystem

**Purpose**: Synchronize operational database changes in near real-time.

**Components**:
- **CDC Sources**: PostgreSQL (native WAL), MySQL (Binlog), Oracle (LogMiner)
- **CDC Agents**: Debezium connectors or Databricks native CDC
- **Change Tracking**:
  - Capture INSERT, UPDATE, DELETE operations
  - Preserve operation sequence with timestamps
  - Track original row versions (SCD Type 2)

- **Incremental Strategy**:
  - Initial full snapshot → Bronze `_cdc_snapshot` table
  - Incremental changes → `_cdc_changes` stream
  - Merge into Silver with effective date tracking

**Replay Capability**:
- Store CDC checkpoint position in metadata table
- Rewind to previous checkpoint timestamp
- Reprocess changes for reconciliation

---

### 3. Auto Loader Subsystem

**Purpose**: Auto-detect and ingest cloud files (S3/ADLS) with schema evolution.

**Components**:
- **Cloud Storage Listeners**
  - S3 Event Notifications / EventGrid subscriptions
  - Trigger Spark job on file arrival
  - Support multiple file formats (CSV, JSON, Parquet, Avro)

- **Schema Detection**
  - Automatic schema inference on first run
  - Schema evolution handling (add/drop columns)
  - Backfill on schema change

- **Idempotency**
  - File tracking table to avoid reprocessing
  - Checkpoint offsets per source directory

---

### 4. Quality Control (QC) Framework

**Purpose**: Ensure data integrity at Bronze → Silver transition.

**Components**:

#### QC Rules Engine
```
Input: Bronze table row
  ↓
1. SCHEMA VALIDATION
   - Check data types match expected schema
   - Null constraint enforcement
   
2. BUSINESS RULES
   - Custom SQL expressions per domain
   - Example: order_total > 0, customer_age between 18-120
   
3. COMPLETENESS CHECK
   - Required fields populated
   - Percentage threshold (e.g., ≥95% non-null)
   
4. UNIQUENESS CHECK
   - Composite key deduplication
   - Within-window duplicates (24hr)
   
5. FRESHNESS CHECK
   - Event timestamp within acceptable range
   - Late arrivals detection (>24hr old events)

Output:
  ├─ PASS → Route to Silver
  ├─ WARN → Silver with quality_flag='WARN'
  └─ FAIL → Dead-letter table + Alert
```

#### QC Metrics Tracking
- **Record-level**: Valid/Invalid/Warnings per batch
- **Column-level**: Null %, distinct values, data type mismatches
- **Aggregate**: Pass rate, failure rate, trend analysis

#### Dead-Letter Queue (DLQ)
- Store failed records with error details
- Preserve original payload + error message + timestamp
- Reprocessing workflow for investigation

---

### 5. Reconciliation Framework

**Purpose**: Validate data integrity between source and target.

**Components**:

#### Reconciliation Checks
```
Daily/Hourly Batch Job:

1. ROW COUNT VALIDATION
   source_count = SELECT COUNT(*) FROM source_system
   target_count = SELECT COUNT(*) FROM silver_table
   
   IF ABS(source_count - target_count) > threshold
     THEN Alert('Row count mismatch')
   ENDIF

2. CHECKSUM VALIDATION
   source_checksum = MD5(CONCAT(col1, col2, ...))
   target_checksum = MD5(CONCAT(col1, col2, ...))
   
   Compare at record level for data integrity

3. FRESHNESS VALIDATION
   max_event_time = MAX(event_timestamp) FROM silver
   current_time = NOW()
   
   IF current_time - max_event_time > SLA_threshold
     THEN Alert('Data freshness SLA violated')
   ENDIF

4. CDF-BASED CHANGE TRACKING
   - Query silver_table CHANGES (using CDF)
   - Track all INSERT/UPDATE/DELETE operations
   - Validate against source changelog

5. COMPLETENESS VALIDATION
   - Column-level non-null %
   - Business rule compliance
   - Dimension reference integrity
```

#### Reconciliation Report
- Generated daily with aggregated metrics
- Tracking: Total records, reconciled, failed, exceptions
- Action items for manual review if needed

---

### 6. Replay Capability Subsystem

**Purpose**: Reprocess historical data for audits, corrections, or troubleshooting.

**Components**:

#### Checkpoint Management
- Store Kafka offsets, file positions, CDC bookmarks
- Metadata table: `platform_metadata.checkpoints`
  - Columns: source_id, checkpoint_timestamp, offset, file_path, status
  
#### Replay Modes

| Mode | Use Case | Process |
|------|----------|---------|
| **Full Reprocess** | Schema changes, bug fixes | Delete Silver table, restart from Bronze |
| **Point-in-Time** | Audit specific period | Replay from checkpoint to date range |
| **Incremental Reprocess** | CDC lag recovery | Rewind to previous checkpoint, re-ingest |
| **Selective Reprocess** | Specific records | Query Bronze, re-run transformation |

#### Implementation
- Store raw events in Bronze indefinitely (or configurable TTL)
- Versioned transformation logic in Git with rollback capability
- Test replay in dev environment before production

---

### 7. RBAC & Governance Layer

**Purpose**: Implement fine-grained access control via Unity Catalog.

#### Namespace Hierarchy
```
Catalog: 'production_data'
  ├─ Schema: 'customer'
  │   ├─ Table: 'customers' (Gold)
  │   ├─ Table: 'customer_events' (Silver)
  │   └─ Table: 'customer_pii' (Sensitive)
  │
  ├─ Schema: 'product'
  │   ├─ Table: 'products' (Gold)
  │   └─ Table: 'product_metrics' (Silver)
  │
  └─ Schema: 'transaction'
      ├─ Table: 'orders' (Gold)
      ├─ Table: 'payments' (Gold)
      └─ Table: 'transaction_events' (Silver)
```

#### Role-Based Access Control

| Role | Catalog Access | Schema Access | Table Permissions |
|------|---|---|---|
| **Data Engineers** | USE_CATALOG | USE_SCHEMA, CREATE | SELECT, INSERT, UPDATE, DELETE |
| **Data Analysts** | USE_CATALOG | USE_SCHEMA | SELECT on Gold layer |
| **ML Engineers** | USE_CATALOG | USE_SCHEMA | SELECT on Gold + Silver features |
| **Finance/Compliance** | USE_CATALOG | USE_SCHEMA | SELECT (read-only) on sensitive tables |
| **External Partners** | USE_CATALOG | - | SELECT on shared data only (view-based) |

#### Implementation in Databricks
```python
# Example: Grant access to analyst group
spark.sql("""
  GRANT SELECT ON SCHEMA production_data.customer 
  TO `analytics-team@company.com`
""")

# Column-level security
spark.sql("""
  GRANT DENIED_SELECT ON COLUMN production_data.customer.customer_ssn 
  TO `junior-analyst@company.com`
""")
```

#### Audit Logging
- Unity Catalog auto-logs all access attempts
- Track: User, timestamp, table, operation, success/failure
- Queryable via system tables: `system.access.audit_logs`

#### Data Tagging & Classification
- **Tag Schema**: `{domain}_{sensitivity}`
- Examples: `customer_pii`, `transaction_sensitive`, `product_public`
- Used in access policies and masking rules

---

## Data Flows

### 1. Kafka Streaming Flow

```
Kafka Topic (payment_events)
    ↓ (subscribed by Spark job)
Spark Structured Streaming Job
    ↓
Bronze table: bronze.kafka_events.payment_events
    ├─ Checkpoint: kafka://topic:partition:offset
    └─ Schema: source_system, event_id, timestamp, payload_json
    ↓
Transformation Job (hourly micro-batch or continuous)
    ├─ Parse JSON payload
    ├─ Type conversion
    ├─ Run QC rules
    ├─ Deduplication (last 24h)
    ↓
Silver table: silver.transaction.payment_events
    ├─ Schema: payment_id, customer_id, amount, currency, timestamp, ...
    ├─ CDF enabled → tracks all changes
    └─ Quality metrics stored
    ↓
Daily Reconciliation Job
    ├─ Row count match
    ├─ Checksum validation
    ↓
Consumers
    └─ Gold: gold.transaction.payments_daily_summary
```

### 2. CDC Flow (PostgreSQL Example)

```
PostgreSQL Source DB
    ↓ (WAL changes captured by Debezium)
Debezium Connector
    ↓ (publishes to Kafka topic: db.public.customers)
Kafka Topic (db.public.customers)
    ↓
Spark CDC Reader Job
    ├─ Initial snapshot → Bronze table (append-only)
    └─ Incremental changes → Bronze table with operation metadata
    ↓
Silver Merge Job
    ├─ Read Bronze changes
    ├─ Apply SCD Type 2 logic
    │   - New record: INSERT
    │   - Update: Close previous version, INSERT new version
    │   - Delete: Mark end_date
    ├─ Run QC rules
    ↓
Silver table: silver.customer.customers
    ├─ Schema: customer_id, name, email, address, effective_date, end_date, is_current, ...
    ├─ CDF tracks all changes
    └─ Enables point-in-time queries
    ↓
Consumers
    ├─ Gold: gold.customer.customer_dimensions
    └─ ML: Feature store with historical snapshots
```

### 3. Auto Loader Flow

```
S3/ADLS Cloud Storage
    ├─ Received file: s3://company-data/logs/app_logs_2026-12-23.json
    ↓ (Event notification triggered)
Auto Loader Spark Job
    ├─ Schema detection (infer from first file)
    ├─ Schema evolution handling
    ├─ File tracking table: bronze.file_tracker
    │   - file_path, ingestion_timestamp, row_count, status
    ↓
Bronze table: bronze.files.app_logs
    ├─ Checkpoint: file://path:line_number
    └─ Schema: inferred + _file_path, _file_size metadata
    ↓
Transformation Job
    ├─ Parse structured fields
    ├─ Run QC rules
    ├─ Route failed records → DLQ
    ↓
Silver table: silver.logs.app_logs
    ├─ Deduplicated by log_id
    ├─ Timestamp normalized to UTC
    ↓
Consumers
    └─ Logs analytics, debugging dashboards
```

---

## Deployment Topology

### Cluster Architecture

```
┌─────────────────────────────────────────┐
│   Databricks Workspace (single region)  │
│                                         │
│  ┌────────────────────────────────────┐ │
│  │ Streaming Cluster (always-on)      │ │
│  │  - 2-10 nodes (auto-scaling)       │ │
│  │  - Instance type: memory-optimized │ │
│  │  - Runs: Kafka, CDC, Auto Loader   │ │
│  └────────────────────────────────────┘ │
│                                         │
│  ┌────────────────────────────────────┐ │
│  │ Processing Cluster (job cluster)   │ │
│  │  - 5-50 nodes (auto-scaling)       │ │
│  │  - Instance type: compute-optimized│ │
│  │  - Runs: QC, reconciliation, ETL   │ │
│  └────────────────────────────────────┘ │
│                                         │
│  ┌────────────────────────────────────┐ │
│  │ Interactive Cluster (dev/debug)    │ │
│  │  - 2-4 nodes                       │ │
│  │  - Instance type: standard         │ │
│  │  - For exploration & troubleshooting│ │
│  └────────────────────────────────────┘ │
│                                         │
│  ┌────────────────────────────────────┐ │
│  │ Unity Catalog Metastore            │ │
│  │  - Centralized metadata            │ │
│  │  - Cross-workspace access          │ │
│  │  - Lineage, tagging, RBAC          │ │
│  └────────────────────────────────────┘ │
└─────────────────────────────────────────┘
         ↓ (Mounted Cloud Storage)
┌─────────────────────────────────────────┐
│  Cloud Storage (S3/ADLS/GCS)            │
│  ├─ bronze_delta_location               │
│  ├─ silver_delta_location               │
│  ├─ gold_delta_location                 │
│  ├─ checkpoint_location                 │
│  ├─ dlq_location                        │
│  └─ audit_logs_location                 │
└─────────────────────────────────────────┘
```

### Operational Excellence

**Monitoring & Alerting**:
- Cluster health: CPU, memory, disk utilization
- Streaming jobs: Processing latency, record throughput, error rate
- Data quality: Row count anomalies, schema drift, QC failures
- Freshness: Time since last successful run per pipeline
- Storage: Delta table size, checkpoint lag

**Logging**:
- Job logs → Cloud logging service (CloudWatch, Azure Monitor, GCP Logging)
- Transformation logic logs → Delta table for audit
- Access logs → Unity Catalog system tables

**Disaster Recovery**:
- Cloud storage with geo-replication
- Daily snapshots of critical tables
- Documented runbooks for failure scenarios
- RTO: 15 minutes, RPO: 5 minutes

---

## Security & Compliance

### Data Protection
- **Encryption at Rest**: Cloud provider native (S3 SSE, ADLS encryption)
- **Encryption in Transit**: TLS 1.2+ for all network communication
- **PII Handling**: Column masking in Unity Catalog for sensitive data
- **Data Retention**: Configurable per domain (default: 2 years)
- **Data Deletion**: GDPR right-to-be-forgotten via table delete + audit

### Access Control
- **Authentication**: Databricks workspace SCIM/OAuth2 integration
- **Authorization**: RBAC via Unity Catalog + external IdP (Okta, AAD)
- **Audit Trail**: All access logged with 1-year retention
- **Service Accounts**: For pipeline automation with least-privilege policies

### Compliance
- **Data Classification**: Tags for PII, sensitive, public
- **Data Lineage**: Column-level tracking in Unity Catalog
- **Audit Reports**: Generated daily/weekly for compliance teams
- **Regional Data Residency**: Workspace configured to specific cloud region

---

## Performance & Cost Optimization

### Performance
- **Partitioning**: Bronze/Silver tables partitioned by date
- **Z-ordering**: Gold tables Z-ordered by hot dimensions
- **Caching**: Frequently accessed Gold tables cached in memory
- **Query Optimization**: Pushdown filters, column pruning
- **SLA Targets**:
  - Kafka → Silver: ≤5 minutes (p95)
  - CDC → Silver: ≤10 minutes (p95)
  - Auto Loader → Silver: ≤15 minutes (p95)
  - Query latency on Gold: ≤10 seconds (p95)

### Cost Management
- **Spot Instances**: 70% of cluster nodes use spot pricing
- **Autoscaling**: Min/max nodes configured per workload
- **Storage Tiering**: Hot (Gold) vs Cold (Bronze archive)
- **Compute Sharing**: Shared cluster for non-critical jobs
- **Budget Monitoring**: Weekly cost reports per data domain

---

## Success Criteria

| Metric | Target | Owner | Measurement |
|--------|--------|-------|-------------|
| Data Freshness (p95) | ≤ 5 min | Data Eng | Query max(event_time) |
| QC Pass Rate | ≥ 98% | Data Quality | QC metrics table |
| Recon Success | 100% | Data Eng | Recon job exit code |
| Uptime | ≥ 99.5% | Data Eng | Cluster availability |
| PII Exposure | 0 incidents | Security | Audit log review |
| Cost per GB | On budget ±10% | FinOps | Cloud billing |
| Access Control Violations | 0 | Compliance | Audit log analysis |

---

## Risks & Mitigation

| Risk | Impact | Likelihood | Mitigation |
|------|--------|------------|-----------|
| Kafka broker failure | Loss of real-time events | Medium | Replication factor 3, monitoring, alerting |
| Schema drift | Pipeline failures | High | Schema registry, CI/CD validation, versioning |
| Resource exhaustion | Slow processing, cost overruns | Medium | Autoscaling limits, quota enforcement |
| Data quality degradation | Bad analytics decisions | Medium | QC framework with alerts, reconciliation checks |
| CDC lag increases | Stale data in Silver | Medium | Performance tuning, monitoring, replay capability |
| Unity Catalog permission errors | Access denied for users | Low | RBAC testing, documentation, support runbook |
| PII exposure in logs | Compliance breach | Low | Log redaction, encryption, audit |
| Checkpoint corruption | Unable to replay | Low | Versioned checkpoints, cloud backup |

---

## Migration Path (Phased Rollout)

### Phase 1: MVP (Week 1-2)
- Kafka integration for 1-2 high-priority topics
- Bronze → Silver pipeline with basic QC
- Manual monitoring

### Phase 2: Enhancement (Week 3-4)
- Add CDC for 1-2 operational databases
- Auto Loader for file ingestion
- Automated QC framework

### Phase 3: Advanced (Week 5-6)
- Reconciliation framework
- Replay capability testing
- RBAC setup with external IdP

### Phase 4: Hardening (Week 7-8)
- Production monitoring & alerting
- Disaster recovery testing
- Documentation & runbooks

---

## Next Steps

1. **Validate Requirements**: Review with stakeholders and confirm in-scope data sources
2. **Choose Cloud Provider**: AWS / Azure / GCP architecture details
3. **Develop Prototypes**: Build Kafka and Auto Loader POC
4. **Design Data Contracts**: Define schemas for each domain
5. **Plan Security**: Configure RBAC policies and data classification tags
6. **Detail Low-Level Design (LLD)**: Transformation logic, job scheduling, error handling
7. **Create ADRs**: Document key architectural decisions and trade-offs
