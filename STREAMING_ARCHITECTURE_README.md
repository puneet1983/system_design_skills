# Streaming Data Architecture - Databricks & Unity Catalog

## 🎯 Project Overview

This project contains a **complete, production-ready streaming data architecture** designed for Databricks with Unity Catalog. It demonstrates best practices for ingesting, processing, and governing real-time data at enterprise scale.

**Start Date**: 2026-12-23  
**Status**: ✅ Complete & Ready for Review  
**Scope**: Kafka, Database CDC, Auto Loader, Quality Control, Reconciliation, RBAC

---

## 📚 Documentation Structure

### Quick Start (Read First)
1. **[STREAMING_DATA_PLATFORM_SUMMARY.md](./architecture/STREAMING_DATA_PLATFORM_SUMMARY.md)** ⭐
   - Executive overview of the entire architecture
   - Key design decisions
   - Implementation roadmap
   - Artifact location guide

### Core Architecture Documents

#### 1. Requirements
📄 **[streaming-data-platform-requirements.md](./architecture/requirements/streaming-data-platform-requirements.md)**
- Functional requirements (FR-1 to FR-4): Multi-source ingestion, real-time processing, data products, quality
- Non-functional requirements (NFR-1 to NFR-6): Performance, reliability, scalability, operability, cost, security
- Constraints and data domains
- Integration points with external systems
- Success metrics
- Risk analysis

#### 2. High-Level Design (HLD)
🏗️ **[streaming-data-platform-hld.md](./architecture/hld/streaming-data-platform-hld.md)**
- Medallion architecture overview (Bronze → Silver → Gold)
- Component architecture with detailed subsystems
- **7 Key Subsystems**:
  1. Kafka Integration (streaming events)
  2. Database CDC (change capture with SCD2)
  3. Auto Loader (cloud file ingestion)
  4. QC Framework (validation + dead-letter)
  5. Reconciliation Framework (data integrity checks)
  6. Replay Capability (point-in-time recovery)
  7. RBAC & Governance (access control)
- Data flows for all three integration patterns
- Deployment topology and clusters
- Security, compliance, performance strategies

#### 3. Architecture Decision Records (ADRs)
🎯 **Three comprehensive ADRs**:

- **[ADR-001: Medallion Architecture](./architecture/adr/adr-001-medallion-architecture.md)**
  - **Decision**: Three-layer medallion (Bronze-Silver-Gold)
  - **Rationale**: Separation of concerns, audit trails, quality enforcement
  - **Alternatives rejected**: Single layer (too loose), Data Vault 2.0 (too complex)
  - **Implementation**: Layer characteristics, transformation pipeline, compliance

- **[ADR-002: Change Data Feed (CDF)](./architecture/adr/adr-002-change-data-feed.md)**
  - **Decision**: Enable CDF on all Silver tables
  - **Rationale**: Incremental consumption, reconciliation tracking, exactly-once semantics
  - **Features**: Query syntax, storage overhead, limitations + workarounds
  - **Use cases**: Gold layer incremental updates, reconciliation validation

- **[ADR-003: RBAC & Governance](./architecture/adr/adr-003-rbac-governance.md)**
  - **Decision**: Unity Catalog RBAC with external IdP
  - **Rationale**: Fine-grained access, audit trails, compliance
  - **Features**: 3-level hierarchy, data classification, column masking
  - **Roles**: Data Engineers, Analysts, ML Engineers, Finance, Compliance

#### 4. Low-Level Design (LLD)
🛠️ **[streaming-data-platform-lld.md](./architecture/lld/streaming-data-platform-lld.md)**
- Kafka consumer job template (Python code with Spark Structured Streaming)
- Bronze layer schema definition (raw events)
- QC rules engine implementation (schema, business rules, deduplication)
- Silver transformation job (parse, validate, merge with SCD2)
- Reconciliation engine (row count, checksum, freshness, CDF tracking)
- Checkpoint management for replay
- Schema definitions (Bronze, Silver, Gold layers)
- Error handling patterns

#### 5. Architecture Diagrams
📊 **[streaming-architecture-diagrams.md](./architecture/diagrams/streaming-architecture-diagrams.md)**
- **11 Mermaid diagrams**:
  1. System context (sources → Databricks → consumers)
  2. Detailed architecture layers (medallion with all subsystems)
  3. Kafka integration flow (consumer job, checkpoints)
  4. CDC flow (Debezium → Kafka → SCD2)
  5. Data quality control flow (validation steps, DLQ routing)
  6. Reconciliation framework (validation checks)
  7. Replay capability (checkpoint modes)
  8. RBAC model (IdP → Catalog → Tables)
  9. Data flow pipeline (Kafka → Bronze → Silver → Gold)
  10. Cluster topology (streaming, processing, interactive clusters)
  11. Monitoring & alerting (metrics, dashboards, alerts)

---

## 🎯 Key Design Decisions

| Decision | Chosen | Why | Alternative |
|----------|--------|-----|-------------|
| **Layer Architecture** | Medallion (Bronze-Silver-Gold) | Separation of concerns, audit trails, quality gates | Single layer (too loose), Data Vault (too complex) |
| **Incremental Processing** | Change Data Feed (CDF) | Efficient downstream, reconciliation-friendly, exactly-once | Full table scans (expensive), custom logging (error-prone) |
| **Access Control** | Unity Catalog RBAC | Data-native, audit trails, column masking | Workspace ACLs (outdated), cloud IAM (not data-aware) |
| **Quality Control** | Validation framework with DLQ | Prevents bad data, enables investigation | Silent dropping (data loss), alerting only (no quarantine) |
| **Governance** | External IdP + data tags | Scalable, standards-based, compliance-ready | Per-user access (not scalable), manual RBAC (error-prone) |

---

## 🏗️ Architecture at a Glance

### Medallion Data Model
```
Bronze Layer (Raw)          → Silver Layer (Cleaned)       → Gold Layer (Aggregated)
━━━━━━━━━━━━━━━━━            ━━━━━━━━━━━━━━━━━━━━━━         ━━━━━━━━━━━━━━━━━━━━
• Raw events                • Validated data              • Fact tables
• Exact source schema       • Business keys normalized    • Dimensions
• Preserves raw state       • SCD Type 2 for dimensions   • Aggregations
• 90-day TTL                • CDF enabled                 • Business TTL
• Purpose: Audit source     • 2-year TTL                  • Purpose: Analytics/BI/ML
                            • Purpose: Trusted foundation
```

### Three Integration Patterns

#### 1. Kafka Streaming
```
Kafka Topic → Spark Consumer → Bronze (append-only) → Silver (merge/validate) → Gold
  (events)   (checkpoint)      (raw events)          (CDF tracks changes)       (BI)
```

#### 2. Database CDC
```
PostgreSQL → Debezium → Kafka → CDC Reader → Bronze (snapshot + changes)
 (users)      (WAL)      (topic)  (job)        ↓
                                  Silver (SCD Type 2 - track versions)
                                  ↓
                                  Gold (dimensions)
```

#### 3. Cloud File Ingestion
```
S3/ADLS Files → Auto Loader → Bronze (auto schema detection) → Silver (validate) → Gold
  (logs)       (listener)      (inferred schema)              (DLQ failures)
```

### Quality Control Pipeline
```
Bronze Data → Schema Validation → Business Rules → Deduplication → Freshness Check
                                                         ↓
                                      ✓ PASS → Silver (clean)
                                      ⚠ WARN → Silver (flagged)
                                      ✗ FAIL → Dead-Letter Queue + Alert
```

### Reconciliation Framework
```
Silver Layer (CDF Enabled)
    ↓
Daily Reconciliation Job:
    1. Row count validation (source vs platform)
    2. Checksum validation (data integrity)
    3. Freshness validation (SLA compliance)
    4. CDF tracking validation (all changes recorded)
    ↓
✓ PASSED → Continue processing
✗ FAILED → Alert → Manual review
```

---

## 🔐 Security & Governance

### RBAC Hierarchy
```
External IdP (Okta/AAD)
    ↓
Workspace Groups
    ├─ data-engineers-prod
    ├─ data-analysts-prod
    ├─ finance-team
    └─ compliance-team
    ↓
Unity Catalog Permissions
    ├─ Catalog: production_data
    ├─ Schema: customer, transaction, product
    ├─ Table: SELECT/INSERT/UPDATE/MANAGE
    └─ Column: Masking for PII
```

### Data Classification
- **customer_pii**: Personally identifiable data (restricted access)
- **transaction_sensitive**: Financial data (compliance tracked)
- **product_public**: Non-sensitive data (open access)

### Audit & Compliance
- Complete audit logs via system.access.audit_logs
- Column-level masking for sensitive data
- 1-year retention for compliance reporting
- Daily access summaries

---

## 📊 Performance Targets

| Metric | Target | Implementation |
|--------|--------|-----------------|
| Data Freshness (p95) | ≤ 5 minutes | Streaming with sub-minute triggers |
| QC Pass Rate | ≥ 98% | Validation framework + monitoring |
| Reconciliation Success | 100% | Daily validation jobs |
| Uptime | ≥ 99.5% | Auto-scaling, monitoring, alerting |
| Query Latency (Gold) | ≤ 10 seconds | Z-ordering, partitioning |
| Cost per GB | On budget ±10% | Spot instances, TTL policies |

---

## 🚀 Implementation Phases

### Phase 1: Foundation (Weeks 1-2)
- Databricks workspace setup with Unity Catalog
- Cloud storage and network configuration
- Catalog and schema structure

### Phase 2: MVP Ingestion (Weeks 3-4)
- Kafka consumer for 1-2 priority topics
- Bronze layer with checkpoints
- Basic schema validation

### Phase 3: Processing & Quality (Weeks 5-6)
- QC rules engine deployment
- Silver transformation jobs
- Change Data Feed enablement

### Phase 4: Governance (Weeks 7-8)
- External IdP integration
- RBAC setup per role
- Data classification and masking

### Phase 5: Reliability (Weeks 9-10)
- Reconciliation framework
- Monitoring and alerting
- Replay capability testing

### Phase 6: Hardening (Weeks 11-12)
- CDC for operational databases
- Auto Loader for file ingestion
- Production hardening

---

## 📋 Content Summary

| Document | Lines | Topics |
|----------|-------|--------|
| Requirements | 450+ | FR/NFR, constraints, risks, domains |
| HLD | 850+ | Architecture, subsystems, data flows |
| LLD | 650+ | Code, schemas, error handling |
| ADR-001 | 350+ | Medallion architecture alternatives |
| ADR-002 | 420+ | CDF implementation and usage |
| ADR-003 | 580+ | RBAC and IdP integration |
| Diagrams | 11 | Mermaid diagrams of all major flows |
| **Total** | **3,900+** | **Complete production architecture** |

---

## ✅ What's Included

### Architecture
✅ System context and boundaries  
✅ Medallion data model (Bronze-Silver-Gold)  
✅ 7 key subsystems with implementation details  
✅ Complete data flows (Kafka, CDC, Auto Loader)  
✅ Deployment topology  

### Design Decisions
✅ 3 comprehensive ADRs with alternatives analysis  
✅ Trade-off documentation  
✅ Rationale for each decision  
✅ Impact analysis  

### Implementation
✅ Spark job templates (Python code)  
✅ Schema definitions (DDL)  
✅ QC rules engine implementation  
✅ Reconciliation engine code  
✅ Error handling patterns  

### Governance
✅ RBAC configuration examples  
✅ Data classification strategy  
✅ Column-level masking  
✅ Audit logging queries  
✅ Compliance reports  

### Operations
✅ Monitoring and alerting strategy  
✅ Disaster recovery procedures  
✅ Replay capability guide  
✅ Operational runbook references  

### Visualizations
✅ 11 Mermaid diagrams  
✅ All major flows illustrated  
✅ Component interactions  
✅ Data transformations  

---

## 🎓 Learning Path

### For Executives/Decision Makers
1. Start: [STREAMING_DATA_PLATFORM_SUMMARY.md](./architecture/STREAMING_DATA_PLATFORM_SUMMARY.md)
2. Review: Key design decisions and benefits
3. Check: Implementation roadmap (4-6 weeks)

### For Architects
1. Start: [Requirements](./architecture/requirements/streaming-data-platform-requirements.md)
2. Study: [HLD](./architecture/hld/streaming-data-platform-hld.md)
3. Deep-dive: 3 ADRs (architecture decisions)
4. Review: [Diagrams](./architecture/diagrams/streaming-architecture-diagrams.md) for context

### For Data Engineers
1. Start: [LLD](./architecture/lld/streaming-data-platform-lld.md) for code
2. Study: Job templates and schema definitions
3. Reference: ADRs for design rationale
4. Implement: Based on code examples and patterns

### For Security/Compliance Teams
1. Focus: [ADR-003 (RBAC)](./architecture/adr/adr-003-rbac-governance.md)
2. Review: Audit logging and compliance queries
3. Check: Data classification and masking strategies

---

## 🔗 Key Files

**Start Here:**
- [STREAMING_DATA_PLATFORM_SUMMARY.md](./architecture/STREAMING_DATA_PLATFORM_SUMMARY.md) ⭐ **Executive overview**

**Core Architecture:**
- [streaming-data-platform-requirements.md](./architecture/requirements/streaming-data-platform-requirements.md)
- [streaming-data-platform-hld.md](./architecture/hld/streaming-data-platform-hld.md)
- [streaming-data-platform-lld.md](./architecture/lld/streaming-data-platform-lld.md)

**Design Decisions:**
- [adr-001-medallion-architecture.md](./architecture/adr/adr-001-medallion-architecture.md)
- [adr-002-change-data-feed.md](./architecture/adr/adr-002-change-data-feed.md)
- [adr-003-rbac-governance.md](./architecture/adr/adr-003-rbac-governance.md)

**Visualizations:**
- [streaming-architecture-diagrams.md](./architecture/diagrams/streaming-architecture-diagrams.md)

---

## ❓ Common Questions

**Q: How is this different from traditional data warehouses?**  
A: This is a **modern streaming architecture** optimized for real-time data with Medallion layers, Change Data Feed, and RBAC via Unity Catalog. Traditional warehouses are batch-oriented.

**Q: Can I use this for my use case?**  
A: Yes, if your requirements include:
- Real-time or near-real-time data processing
- Multiple data sources (Kafka, databases, files)
- Need for data quality governance
- Compliance/audit trail requirements
- Databricks as your platform

**Q: How long to implement?**  
A: 6-12 weeks depending on scope:
- MVP (Kafka only): 4 weeks
- Full platform: 12 weeks
- Hardening & production: Additional 4 weeks

**Q: What's the learning curve?**  
A: Moderate for teams familiar with:
- Databricks and Delta Lake
- Spark SQL and Python
- Data modeling concepts
- Cloud infrastructure

---

## 📞 Support & Next Steps

1. **Review**: Share with stakeholders (1-2 days)
2. **Validate**: Confirm requirements and constraints (1 day)
3. **Pilot**: Build POC with 1 Kafka topic (1-2 weeks)
4. **Iterate**: Gather feedback and adjust (1 week)
5. **Extend**: Roll out CDC and Auto Loader (2 weeks)
6. **Deploy**: Production rollout (2 weeks)

---

## 📄 Document Metadata

- **Created**: 2026-12-23
- **Status**: ✅ Complete & Ready for Review
- **Audience**: Data Engineers, Architects, Security Teams
- **Scope**: Databricks + Unity Catalog streaming architecture
- **Coverage**: Requirements through implementation patterns

---

**🎯 Ready to build? Start with [STREAMING_DATA_PLATFORM_SUMMARY.md](./architecture/STREAMING_DATA_PLATFORM_SUMMARY.md)**
