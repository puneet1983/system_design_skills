# Streaming Data Platform - Architecture Diagrams

**Date**: 2026-12-23  
**Version**: 1.0  
**Related HLD**: `streaming-data-platform-hld.md`

---

## 1. System Context Diagram

```mermaid
graph TB
    Kafka["Apache Kafka<br/>(Event Stream)"]
    DB["Operational DB<br/>(PostgreSQL/MySQL)"]
    S3["Cloud Storage<br/>(S3/ADLS/GCS)"]
    
    Databricks["Databricks Platform<br/>(Streaming + Processing)"]
    
    BI["BI Tools<br/>(Tableau, Power BI)"]
    ML["ML Models<br/>(Feature Store)"]
    Analytics["Analytics<br/>(SQL Notebooks)"]
    
    Kafka -->|Kafka Consumer| Databricks
    DB -->|CDC| Databricks
    S3 -->|Auto Loader| Databricks
    
    Databricks -->|Gold Layer| BI
    Databricks -->|Gold Layer| ML
    Databricks -->|Gold Layer| Analytics
    
    style Databricks fill:#0066cc,color:#fff
    style Kafka fill:#333,color:#fff
    style DB fill:#336633,color:#fff
    style S3 fill:#ff9900,color:#000
    style BI fill:#663399,color:#fff
    style ML fill:#663399,color:#fff
    style Analytics fill:#663399,color:#fff
```

---

## 2. Detailed Architecture Layers

```mermaid
graph TD
    subgraph Sources["SOURCE LAYER"]
        Kafka["Kafka Topics<br/>orders, payments, clicks"]
        CDC["Database CDC<br/>PostgreSQL, MySQL"]
        Files["Cloud Files<br/>S3/ADLS/GCS"]
    end
    
    subgraph Ingestion["INGESTION LAYER<br/>(Spark Structured Streaming)"]
        KafkaConsumer["Kafka Consumer<br/>Checkpoint Management"]
        CDCReader["CDC Reader<br/>Offset Tracking"]
        AutoLoader["Auto Loader<br/>File Detection"]
    end
    
    subgraph Bronze["BRONZE LAYER<br/>(Raw Data - 90 days TTL)"]
        BronzeKafka["bronze.kafka_events<br/>Raw events + metadata"]
        BronzeCDC["bronze.cdc_changes<br/>Change logs + snapshots"]
        BronzeFiles["bronze.files<br/>Ingested files"]
    end
    
    subgraph QC["QC & VALIDATION ENGINE"]
        SchemaVal["Schema Validation"]
        RuleEngine["Business Rules"]
        Dedup["Deduplication"]
        DLQ["Dead Letter Queue"]
    end
    
    subgraph Silver["SILVER LAYER<br/>(Cleaned Data - 2 years TTL)"]
        SilverCustomer["silver.customer<br/>SCD Type 2"]
        SilverOrder["silver.transaction<br/>Incremental"]
        SilverProduct["silver.product<br/>Snapshots"]
        CDF["Change Data Feed<br/>(ENABLED)"]
    end
    
    subgraph Recon["RECONCILIATION ENGINE"]
        RowCount["Row Count Validation"]
        Checksum["Checksum Checks"]
        Freshness["Freshness Validation"]
        CDFValidation["CDF-Based Tracking"]
    end
    
    subgraph Gold["GOLD LAYER<br/>(Business Data - Configured TTL)"]
        GoldFact["gold.orders<br/>Fact Tables"]
        GoldDim["gold.dimensions<br/>Dimension Tables"]
        GoldAgg["gold.aggregates<br/>Summary Tables"]
    end
    
    subgraph Governance["GOVERNANCE LAYER<br/>(Unity Catalog)"]
        Catalog["Catalog: production_data<br/>Schemas: customer, transaction, product"]
        Tags["Data Tags<br/>PII, Sensitive, Public"]
        RBAC["RBAC & Masking<br/>Column-level security"]
        Audit["Audit Logs<br/>All access tracked"]
    end
    
    Kafka --> KafkaConsumer
    CDC --> CDCReader
    Files --> AutoLoader
    
    KafkaConsumer --> BronzeKafka
    CDCReader --> BronzeCDC
    AutoLoader --> BronzeFiles
    
    BronzeKafka --> SchemaVal
    BronzeCDC --> SchemaVal
    BronzeFiles --> SchemaVal
    
    SchemaVal --> RuleEngine
    RuleEngine --> Dedup
    Dedup --> DLQ
    Dedup --> SilverCustomer
    Dedup --> SilverOrder
    Dedup --> SilverProduct
    
    SilverCustomer --> CDF
    SilverOrder --> CDF
    SilverProduct --> CDF
    
    CDF --> RowCount
    CDF --> Checksum
    CDF --> Freshness
    CDF --> CDFValidation
    
    CDF --> GoldFact
    CDF --> GoldDim
    CDF --> GoldAgg
    
    GoldFact --> Catalog
    GoldDim --> Catalog
    GoldAgg --> Catalog
    
    Catalog --> Tags
    Tags --> RBAC
    RBAC --> Audit
    
    style Sources fill:#ffe6cc
    style Ingestion fill:#99ccff
    style Bronze fill:#ff9999
    style QC fill:#ffcc99
    style Silver fill:#99ff99
    style Recon fill:#ffcc99
    style Gold fill:#cc99ff
    style Governance fill:#99ffcc
```

---

## 3. Kafka Integration Flow

```mermaid
sequenceDiagram
    participant Kafka as Kafka Broker
    participant Spark as Spark Consumer Job
    participant Checkpoint as Checkpoint Storage
    participant Bronze as Bronze Table
    
    loop Every 500ms (micro-batch)
        Spark->>Checkpoint: Read last offset
        Checkpoint-->>Spark: offset_123456
        Spark->>Kafka: Consume from offset_123456
        Kafka-->>Spark: 1000 events
        Spark->>Bronze: Append 1000 events
        Bronze-->>Spark: success
        Spark->>Checkpoint: Write new offset_123457
        Checkpoint-->>Spark: Committed
    end
    
    Note over Checkpoint: Checkpoint persisted<br/>in cloud storage<br/>for replay capability
```

---

## 4. CDC (Change Data Capture) Flow

```mermaid
graph LR
    PostgreSQL["PostgreSQL Source DB<br/>(Production)"]
    Debezium["Debezium CDC Connector"]
    KafkaTopic["Kafka Topic<br/>db.public.customers"]
    CDCReader["Databricks CDC Reader"]
    
    subgraph BronzeSnap["Bronze"]
        Snapshot["_snapshot<br/>(Initial Load)"]
        Changes["_changes<br/>(Incremental)"]
    end
    
    subgraph SilverMerge["Silver"]
        SCD2["Customer_SCD2<br/>(Versioned)"]
    end
    
    PostgreSQL -->|WAL Changes| Debezium
    Debezium -->|Publish| KafkaTopic
    KafkaTopic -->|Subscribe| CDCReader
    CDCReader -->|First run| Snapshot
    CDCReader -->|Ongoing| Changes
    Snapshot -->|APPEND| SCD2
    Changes -->|MERGE| SCD2
    
    style PostgreSQL fill:#336633,color:#fff
    style Debezium fill:#99ccff
    style KafkaTopic fill:#333,color:#fff
    style CDCReader fill:#0066cc,color:#fff
    style SCD2 fill:#99ff99
```

---

## 5. Data Quality Control Flow

```mermaid
graph TD
    Bronze["Bronze Table<br/>(Raw Data)"]
    
    QCStep["QC Validation Steps"]
    
    SchemaCheck["1. SCHEMA<br/>Validation<br/>- Type check<br/>- Null constraint"]
    BusinessRule["2. BUSINESS RULES<br/>- order_total > 0<br/>- age between 18-120"]
    Completeness["3. COMPLETENESS<br/>- Required fields<br/>- Threshold ≥95%"]
    Uniqueness["4. UNIQUENESS<br/>- Composite keys<br/>- 24h dedup window"]
    Freshness["5. FRESHNESS<br/>- Event timestamp<br/>- Max age: 24h"]
    
    Pass["✓ PASS<br/>(Route to Silver)"]
    Warn["⚠ WARN<br/>(Silver + Flag)"]
    Fail["✗ FAIL<br/>(Dead Letter Queue)"]
    
    Alert["Send Alert"]
    Manual["Manual Review<br/>Queue"]
    
    Bronze --> SchemaCheck
    SchemaCheck --> BusinessRule
    BusinessRule --> Completeness
    Completeness --> Uniqueness
    Uniqueness --> Freshness
    
    Freshness -->|All OK| Pass
    Freshness -->|Minor Issues| Warn
    Freshness -->|Critical| Fail
    
    Pass -->|Auto| Silver["Silver Table"]
    Warn -->|Auto| Silver
    Fail --> Alert
    Fail --> Manual
    Manual -->|After Review| Silver
    
    style Bronze fill:#ff9999
    style Pass fill:#99ff99
    style Warn fill:#ffcc99
    style Fail fill:#ff6666,color:#fff
    style Alert fill:#ff6666,color:#fff
    style Manual fill:#ffcc99
    style Silver fill:#99ff99
```

---

## 6. Reconciliation Framework

```mermaid
graph TD
    Silver["Silver Table<br/>(Source of Truth)"]
    
    CDFQuery["Query CDF:<br/>Last 24 hours"]
    
    RowCheck["1. ROW COUNT<br/>source_rows = target_rows"]
    ChecksumCheck["2. CHECKSUM<br/>MD5 matches"]
    FreshnessCheck["3. FRESHNESS<br/>SLA: ≤5 min"]
    CDFCheck["4. CDF TRACKING<br/>INSERT/UPDATE/DELETE"]
    
    Pass["✓ RECONCILED<br/>(Success)"]
    Fail["✗ FAILED<br/>(Anomaly)"]
    
    Dashboard["Reconciliation Report<br/>- Total records<br/>- Reconciled<br/>- Failed<br/>- Exceptions"]
    
    Alert["Escalate to<br/>Data Engineering"]
    
    Silver --> CDFQuery
    CDFQuery --> RowCheck
    RowCheck --> ChecksumCheck
    ChecksumCheck --> FreshnessCheck
    FreshnessCheck --> CDFCheck
    
    CDFCheck -->|All Pass| Pass
    CDFCheck -->|Any Fail| Fail
    
    Pass --> Dashboard
    Fail --> Dashboard
    Fail --> Alert
    
    Dashboard -.->|Email| Team["Data Engineering Team"]
    
    style Silver fill:#99ff99
    style Pass fill:#99ff99,stroke:#00aa00,stroke-width:3px
    style Fail fill:#ff6666,color:#fff,stroke:#aa0000,stroke-width:3px
    style Alert fill:#ff6666,color:#fff
```

---

## 7. Replay Capability Architecture

```mermaid
graph TD
    MetadataTable["Checkpoint Metadata Table<br/>source_id | checkpoint_ts | offset | status"]
    
    Bronze["Bronze Tables<br/>(Immutable Raw Data)"]
    
    ReplayModes["Replay Modes"]
    
    Full["Full Reprocess<br/>- Delete Silver<br/>- Restart from offset 0<br/>- Reprocess all Bronze"]
    
    PointInTime["Point-in-Time<br/>- Checkpoint to date X<br/>- Reprocess subset<br/>- Audit specific period"]
    
    Incremental["Incremental Fix<br/>- Rewind to prev checkpoint<br/>- Replay delta<br/>- CDC lag recovery"]
    
    Selective["Selective<br/>- Query Bronze for record ID<br/>- Rerun transformation<br/>- For specific records"]
    
    SilverTest["Test in Dev"]
    SilverProd["Deploy to Prod"]
    Success["Verification<br/>- Row counts<br/>- Checksums<br/>- Sampling"]
    
    MetadataTable --> Bronze
    Bronze --> ReplayModes
    
    ReplayModes --> Full
    ReplayModes --> PointInTime
    ReplayModes --> Incremental
    ReplayModes --> Selective
    
    Full --> SilverTest
    PointInTime --> SilverTest
    Incremental --> SilverTest
    Selective --> SilverTest
    
    SilverTest --> Success
    Success -->|Pass| SilverProd
    Success -->|Fail| Full
    
    style MetadataTable fill:#ffcc99
    style Bronze fill:#ff9999
    style SilverTest fill:#99ccff
    style SilverProd fill:#99ff99,stroke:#00aa00,stroke-width:3px
    style Success fill:#ffcc99
```

---

## 8. RBAC & Access Control Model

```mermaid
graph TD
    IdP["External IdP<br/>(Okta, AAD, Google)"]
    
    Groups["Databricks Groups"]
    DataEng["data-engineers-prod"]
    DataAnalyst["data-analysts-prod"]
    Finance["finance-team"]
    Compliance["compliance-team"]
    
    Catalog["Catalog: production_data<br/>(USE_CATALOG)"]
    
    Schemas["Schemas"]
    Customer["customer"]
    Transaction["transaction"]
    Product["product"]
    
    Tables["Tables"]
    CustomerTable["customers (Gold)"]
    CustomerPII["customer_pii (Sensitive)"]
    Orders["orders (Gold)"]
    Payments["payments (Gold)"]
    Products["products (Gold)"]
    
    Permissions["Permissions"]
    SelectFull["SELECT (Full)"]
    SelectMasked["SELECT (Masked)"]
    InsertUpdate["INSERT/UPDATE"]
    Manage["MANAGE"]
    
    IdP --> DataEng
    IdP --> DataAnalyst
    IdP --> Finance
    IdP --> Compliance
    
    DataEng --> Catalog
    DataAnalyst --> Catalog
    Finance --> Catalog
    Compliance --> Catalog
    
    Catalog --> Customer
    Catalog --> Transaction
    Catalog --> Product
    
    Customer --> CustomerTable
    Customer --> CustomerPII
    Transaction --> Orders
    Transaction --> Payments
    Product --> Products
    
    CustomerTable --> SelectFull
    CustomerPII --> SelectMasked
    CustomerPII --> SelectFull
    Orders --> SelectFull
    Payments --> SelectFull
    Orders --> InsertUpdate
    
    DataEng --> InsertUpdate
    DataAnalyst --> SelectMasked
    Finance --> SelectFull
    Compliance --> SelectFull
    
    CustomerTable -.->|dataEng| Manage
    
    style IdP fill:#0066cc,color:#fff
    style DataEng fill:#99ccff
    style DataAnalyst fill:#99ccff
    style Finance fill:#99ccff
    style Compliance fill:#99ccff
    style Catalog fill:#99ff99
    style CustomerPII fill:#ff9999,color:#fff
    style SelectMasked fill:#ffcc99
    style SelectFull fill:#99ff99
    style InsertUpdate fill:#99ff99
```

---

## 9. Data Flow: Kafka → Bronze → Silver → Gold

```mermaid
graph LR
    Event["Kafka Event<br/>{<br/>order_id: 123,<br/>amount: 99.99,<br/>currency: USD<br/>}"]
    
    Bronze_Write["Bronze Append<br/>- Timestamp: 2026-12-23 10:15:22<br/>- Offset: 456789<br/>- Payload: JSON"]
    
    QC_Process["QC Process<br/>1. Schema valid? ✓<br/>2. Business rules? ✓<br/>3. Duplicates? ✓"]
    
    Silver_Write["Silver Merge<br/>- order_id: 123<br/>- amount: 99.99<br/>- currency: USD<br/>- is_valid: true<br/>- _change_type: INSERT"]
    
    CDF_Track["CDF Tracks<br/>_change_type: INSERT<br/>_commit_timestamp: ..."]
    
    Gold_Agg["Gold Aggregation<br/>- Daily order total<br/>- By currency<br/>- By customer"]
    
    Consumer["Consumer Query<br/>SELECT SUM(amount)<br/>FROM gold.orders<br/>WHERE date = 2026-12-23"]
    
    Event -->|ingest| Bronze_Write
    Bronze_Write -->|transform| QC_Process
    QC_Process -->|merge| Silver_Write
    Silver_Write -->|cdf| CDF_Track
    CDF_Track -->|aggregate| Gold_Agg
    Gold_Agg -->|read| Consumer
    
    style Event fill:#ffe6cc
    style Bronze_Write fill:#ff9999
    style QC_Process fill:#ffcc99
    style Silver_Write fill:#99ff99
    style CDF_Track fill:#99ccff
    style Gold_Agg fill:#cc99ff
    style Consumer fill:#99ffcc
```

---

## 10. Cluster & Infrastructure Topology

```mermaid
graph TB
    subgraph Cloud["Cloud Infrastructure"]
        subgraph Workspace["Databricks Workspace"]
            subgraph Clusters["Compute Clusters"]
                Stream["Streaming Cluster<br/>- 2-10 nodes (auto-scale)<br/>- Memory-optimized<br/>- Always-on<br/>- Kafka/CDC/Auto Loader"]
                
                Process["Processing Cluster<br/>- 5-50 nodes (auto-scale)<br/>- Compute-optimized<br/>- Job cluster<br/>- QC/Recon/ETL"]
                
                Interactive["Interactive Cluster<br/>- 2-4 nodes<br/>- Standard<br/>- Dev/Debug<br/>- Notebook exploration"]
            end
            
            UC["Unity Catalog Metastore<br/>- Centralized metadata<br/>- Cross-workspace access<br/>- Lineage tracking<br/>- RBAC policies"]
        end
        
        subgraph Storage["Cloud Storage"]
            Bronze_Storage["s3://company/bronze/<br/>Raw events, CDC logs<br/>90-day TTL"]
            
            Silver_Storage["s3://company/silver/<br/>Cleaned data<br/>2-year TTL"]
            
            Gold_Storage["s3://company/gold/<br/>Business data<br/>Business TTL"]
            
            Checkpoint["s3://company/checkpoints/<br/>Kafka/CDC offsets<br/>Replay metadata"]
        end
    end
    
    Stream -->|Write| Bronze_Storage
    Process -->|Read| Bronze_Storage
    Process -->|Write| Silver_Storage
    Process -->|Write| Gold_Storage
    Stream -->|Checkpoint| Checkpoint
    
    Stream -.->|Metadata| UC
    Process -.->|Metadata| UC
    
    style Workspace fill:#0066cc,color:#fff
    style Clusters fill:#99ccff
    style UC fill:#99ff99
    style Storage fill:#ffe6cc
    style Stream fill:#ff9999
    style Process fill:#ffcc99
    style Interactive fill:#99ccff
```

---

## 11. Monitoring & Alerting Architecture

```mermaid
graph TD
    Jobs["Streaming Jobs<br/>Kafka, CDC, Auto Loader"]
    
    Metrics["Metrics Collection"]
    
    Cluster["Cluster Metrics<br/>- CPU, Memory, Disk<br/>- Node count"]
    
    Stream_Metrics["Streaming Metrics<br/>- Throughput (events/sec)<br/>- Latency (ms)<br/>- Error rate"]
    
    Data_Metrics["Data Quality Metrics<br/>- QC pass rate<br/>- Failed records<br/>- DLQ size"]
    
    Freshness_Metrics["Freshness Metrics<br/>- Max event timestamp<br/>- Current vs SLA<br/>- Lag detection"]
    
    Dashboard["Monitoring Dashboard<br/>- Real-time metrics<br/>- Historical trends<br/>- Anomaly detection"]
    
    AlertEngine["Alert Engine"]
    
    Critical["CRITICAL<br/>- Job failure<br/>- Data freshness SLA violated<br/>- Error rate >5%"]
    
    Warning["WARNING<br/>- High latency<br/>- Resource utilization >80%<br/>- QC pass rate <98%"]
    
    Notification["Notifications"]
    PagerDuty["PagerDuty<br/>(Critical)"]
    Slack["Slack Channel<br/>(All alerts)"]
    Email["Email<br/>(Daily summary)"]
    
    Jobs --> Metrics
    Metrics --> Cluster
    Metrics --> Stream_Metrics
    Metrics --> Data_Metrics
    Metrics --> Freshness_Metrics
    
    Cluster --> Dashboard
    Stream_Metrics --> Dashboard
    Data_Metrics --> Dashboard
    Freshness_Metrics --> Dashboard
    
    Dashboard --> AlertEngine
    
    AlertEngine --> Critical
    AlertEngine --> Warning
    
    Critical --> PagerDuty
    Critical --> Slack
    Warning --> Slack
    
    Slack --> Email
    
    style Jobs fill:#0066cc,color:#fff
    style Dashboard fill:#99ccff
    style AlertEngine fill:#ffcc99
    style Critical fill:#ff6666,color:#fff
    style Warning fill:#ffcc99
    style PagerDuty fill:#ff6666,color:#fff
```

---

## Summary

These diagrams illustrate the complete streaming data platform architecture:

1. **Context**: Data sources → Databricks → Consumers
2. **Layers**: Bronze/Silver/Gold medallion structure
3. **Kafka**: Event streaming with checkpoints
4. **CDC**: Database synchronization with SCD2 tracking
5. **Quality**: Validation framework with dead-letter handling
6. **Reconciliation**: Data integrity checks using CDF
7. **Replay**: Point-in-time recovery capability
8. **RBAC**: Fine-grained access control model
9. **Data Flow**: End-to-end transformation pipeline
10. **Infrastructure**: Cluster topology and storage organization
11. **Monitoring**: Metrics, dashboards, and alerting

**Key Takeaways**:
- ✅ Separation of concerns across layers
- ✅ Change Data Feed enables efficient downstream processing
- ✅ QC framework ensures data quality
- ✅ Reconciliation validates data integrity
- ✅ RBAC provides secure, governed access
- ✅ Replay capability supports auditing and recovery
