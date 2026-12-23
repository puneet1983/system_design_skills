# ADR-003: Role-Based Access Control (RBAC) via Unity Catalog

**Date**: 2026-12-23  
**Status**: Accepted  
**Authors**: Data Architecture Team, Security Team

---

## Decision

We will implement **Role-Based Access Control (RBAC) using Unity Catalog** with:
- Three-level namespace hierarchy (Catalog → Schema → Table)
- Data classification tagging (PII, Sensitive, Public)
- Workspace groups + external Identity Provider (IdP) integration
- Column-level masking for sensitive data
- Audit logging for all access attempts

---

## Context

### Problem Statement
How do we provide:
- **Secure data access**: Only authorized users can query sensitive data
- **Self-service governance**: Users understand what data they can access
- **Compliance**: Audit trail of who accessed what, when
- **Scalability**: Easy to onboard new users/teams without manual overhead
- **Data classification**: Users understand data sensitivity levels

### Regulatory Requirements
- GDPR: Right to audit data access and implement data retention
- HIPAA/PCI: Need for column-level masking of sensitive data
- SOX/Audit: Complete audit trail of data access
- Data Residency: Some data must stay in specific regions

---

## Alternatives Considered

### Alternative 1: Workspace-Level ACLs (Legacy)
**Description**: Use legacy Databricks workspace-level permissions.

**Pros**:
- Simpler setup initially
- Familiar to some teams

**Cons**:
- **Coarse-grained**: Only cluster/workspace level (not table level)
- **Limited auditability**: No query-level audit
- **Governance gaps**: Can't classify or mask data
- **Legacy**: Being deprecated by Databricks
- **Compliance risk**: Insufficient for regulatory requirements

**Verdict**: ❌ Rejected - Insufficient for enterprise compliance.

---

### Alternative 2: Row-Level Security (RLS) Only
**Description**: Implement row-level filters without catalog-level RBAC.

**Pros**:
- Fine-grained: Can restrict by user/region/department
- Dynamic: Rules can change without schema changes

**Cons**:
- **Incomplete**: Doesn't provide table-level access control
- **Performance**: Adds filter overhead to every query
- **Maintenance**: Complex business logic in security policies
- **User confusion**: Users don't see data they "shouldn't"
- **Governance**: Hard to audit who needs what access

**Verdict**: ❌ Rejected - Useful but not sufficient alone.

---

### Alternative 3: Identity & Access Management (IAM) + VPC Isolation
**Description**: Control access via cloud provider IAM (AWS IAM, Azure RBAC, GCP IAM) + network isolation.

**Pros**:
- Leverages enterprise IdP
- Strong authentication/authorization

**Cons**:
- **Coarse-grained**: IAM controls cluster access, not table access
- **Missing**: No column-level security
- **Governance**: IAM audit logs don't track table access
- **Management**: Complex, spread across multiple systems
- **Self-service**: Users can't discover accessible data easily

**Verdict**: ❌ Rejected - Works at infrastructure level, not data level.

---

### Alternative 4: Unity Catalog RBAC (Recommended)
**Description**: Use Databricks' native Unity Catalog for fine-grained data access control.

**Pros**:
- **Data-native**: Controls access at table/column level
- **Audit**: Query-level audit with system.access.audit_logs
- **Classification**: Built-in tagging and masking
- **Delegation**: Grant permissions to groups, not individuals
- **External IdP**: Integrates with Okta, AAD, Google Workspace
- **Self-service**: Users can explore accessible data
- **Standard**: Industry best practice

**Cons**:
- Requires Unity Catalog enabled (not legacy Hive metastore)
- Requires Databricks Premium or above
- Learning curve for team

**Verdict**: ✅ **Selected** - Native data governance solution.

---

## Decision Rationale

### Why Unity Catalog RBAC?

1. **Multi-Level Hierarchy**
   ```
   production_data (Catalog)
     ├─ customer (Schema)
     │   ├─ customers (Table)              [Gold, public read]
     │   ├─ customer_pii (Table)           [Sensitive, restricted]
     │   └─ customer_events (Table)        [Silver, analyst read]
     ├─ transaction (Schema)
     │   ├─ orders (Table)                 [Gold, public]
     │   ├─ payments (Table)               [Sensitive, restricted]
     │   └─ order_events (Table)           [Silver, analyst read]
     └─ product (Schema)
         └─ products (Table)               [Gold, public]
   ```
   
   Each level can have distinct permissions, enabling delegation:
   - Catalog owner: Chief Data Officer
   - Schema owner: Domain lead (Customer, Transaction, Product)
   - Table owner: Data engineer for specific table

2. **Data Classification via Tags**
   ```
   Tag Schema: `{domain}_{sensitivity}`
   
   Tags:
   - customer_pii (applies to customer_pii table)
   - customer_public (applies to customers table)
   - transaction_sensitive (applies to payments table)
   - product_public (applies to products table)
   
   Tags control:
   - What appears in discovery UI
   - What data is masked in queries
   - What audit alerts are triggered
   ```

3. **Role-Based Access Matrix**
   ```
   Role                Catalog  Schema  Table Access  Sensitive Columns  Audit
   
   Data Engineer       USE      USE     SELECT/INSERT ALL                Yes
   Data Analyst        USE      USE     SELECT         Masked            Yes
   ML Engineer         USE      USE     SELECT         Masked            Yes
   Finance Lead        USE      USE     SELECT on     Full access        Yes
                                        transaction
   External Partner    USE      -       SELECT on     Masked             Yes
                                        public views
   Data Steward        USE      CREATE  MANAGE         Manage tags        Yes
   Chief Data Officer  USE      ALL     ALL            ALL                Yes
   ```

4. **Column-Level Masking**
   ```python
   # Mask PII for analyst role
   spark.sql("""
     CREATE MASKING FUNCTION mask_ssn(input STRING)
     RETURNS STRING
     RETURN CONCAT(SUBSTRING(input, 1, 3), '-**-', SUBSTRING(input, 9, 4))
   """)
   
   # Apply to customer_ssn column
   spark.sql("""
     ALTER TABLE production_data.customer.customer_pii
     MODIFY COLUMN customer_ssn
     SET MASKING FUNCTION mask_ssn() GRANT SELECT ON COLUMN customer_ssn
     TO `analyst@company.com`
   """)
   ```

5. **External IdP Integration**
   ```
   User login → Okta/AAD/Google Workspace
       ↓
   Databricks receives SAML/OIDC token
       ↓
   Extract group memberships (data-engineers@company.com)
       ↓
   Map groups to Databricks permissions
       ↓
   Grant/deny access based on group membership
   ```

6. **Audit Trail**
   ```python
   # Query access logs
   spark.sql("""
     SELECT
       event_time,
       user_identity.email,
       request.object_name,
       request.action,
       response.status_code
     FROM system.access.audit_logs
     WHERE request.object_name = 'production_data.customer.customer_pii'
     AND event_time >= current_timestamp() - INTERVAL 30 DAY
     ORDER BY event_time DESC
   """)
   
   Results:
   - 2026-12-23 10:15:22 | alice@company.com    | customer_pii | SELECT | SUCCESS
   - 2026-12-23 10:15:45 | bob@company.com      | customer_pii | SELECT | DENIED
   - 2026-12-23 11:02:30 | finance-team@company.com | orders   | SELECT | SUCCESS
   ```

---

## Implementation Architecture

### RBAC Hierarchy

```
┌───────────────────────────────────────────────────────────┐
│                   IDENTITY LAYER                          │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  External IdP (Okta, Azure AD, Google Workspace)   │  │
│  │  - Single source of truth for user/group identity  │  │
│  │  - Regular sync to Databricks via SCIM             │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
                           ↓
┌───────────────────────────────────────────────────────────┐
│                   AUTHORIZATION LAYER                     │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Databricks Workspace Groups                        │  │
│  │  - data-engineers-prod                              │  │
│  │  - data-analysts-prod                               │  │
│  │  - finance-team                                     │  │
│  │  - compliance-team                                  │  │
│  │  - external-partners                                │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
                           ↓
┌───────────────────────────────────────────────────────────┐
│                 PRIVILEGE ASSIGNMENT                      │
│  ┌─────────────────────────────────────────────────────┐  │
│  │  Catalog: production_data                           │  │
│  │  ├─ USE_CATALOG → all data-* groups                │  │
│  │                                                      │  │
│  │  Schema: production_data.customer                   │  │
│  │  ├─ USE_SCHEMA → data-analysts-prod                │  │
│  │  ├─ CREATE_TABLE → data-engineers-prod             │  │
│  │  ├─ MANAGE → customer-domain-lead                  │  │
│  │                                                      │  │
│  │  Table: production_data.customer.customers (Gold)   │  │
│  │  ├─ SELECT → data-analysts, bi-tools               │  │
│  │  ├─ INSERT/UPDATE → data-engineers                 │  │
│  │  ├─ MANAGE → customer-owner                        │  │
│  │                                                      │  │
│  │  Table: production_data.customer.customer_pii       │  │
│  │  ├─ SELECT (masked) → finance-team                 │  │
│  │  ├─ SELECT (full) → data-engineers, compliance     │  │
│  │  ├─ INSERT/UPDATE → data-engineers                 │  │
│  │  ├─ MANAGE → customer-owner, ciso                  │  │
│  └─────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────┘
                           ↓
┌───────────────────────────────────────────────────────────┐
│                  DATA ACCESS LAYER                        │
│  User queries table → Unity Catalog checks permissions   │
│  ├─ Catalog level: Can user access this catalog?        │
│  ├─ Schema level: Can user access this schema?          │
│  ├─ Table level: Can user SELECT this table?            │
│  └─ Column level: Show full/masked/deny per column      │
└───────────────────────────────────────────────────────────┘
```

---

## Configuration Examples

### Setup External IdP (Okta)

```
Okta → Databricks:
1. Create SAML app in Okta
2. Configure attribute mappings:
   - email → user_identity.email
   - groups → groups (CSV format)
3. Add to Databricks Account Console → Authentication
4. Configure group mappings:
   - okta_data_engineers → data-engineers-prod
   - okta_data_analysts → data-analysts-prod
   - okta_finance → finance-team
```

### Grant Permissions via SQL

```sql
-- Grant USE_CATALOG to analysts
GRANT USE_CATALOG ON CATALOG production_data
TO `data-analysts-prod`;

-- Grant SELECT on Gold tables to analysts
GRANT SELECT ON TABLE production_data.customer.customers
TO `data-analysts-prod`;

GRANT SELECT ON TABLE production_data.transaction.orders
TO `data-analysts-prod`;

-- Grant INSERT/UPDATE to engineers
GRANT SELECT, INSERT, UPDATE ON TABLE production_data.customer.customers
TO `data-engineers-prod`;

-- Deny access to PII column for analysts
GRANT DENIED_SELECT ON COLUMN production_data.customer.customer_pii.customer_ssn
TO `data-analysts-prod`;

-- Allow PII access for finance team (with masking)
GRANT SELECT ON COLUMN production_data.customer.customer_pii.customer_ssn
TO `finance-team`
WITH MASKING FUNCTION mask_ssn();
```

### Tag-Based Governance

```python
# Create tags for classification
spark.sql("""
  CREATE TAG customer_pii COMMENT 'Personally Identifiable Information'
""")

spark.sql("""
  CREATE TAG transaction_sensitive COMMENT 'Payment and financial data'
""")

spark.sql("""
  CREATE TAG product_public COMMENT 'Non-sensitive product data'
""")

# Apply tags to tables
spark.sql("""
  ALTER TABLE production_data.customer.customer_pii
  SET TAGS (customer_pii = 'true', sensitivity = 'high')
""")

# Create access policy based on tags
spark.sql("""
  CREATE ACCESS CONTROL POLICY restricted_pii_access
  FILTER
    WHEN request.action IN ('SELECT', 'INSERT', 'UPDATE')
    AND request.object_tags.customer_pii = 'true'
    ALLOW
      WHEN principal.groups CONTAINS 'data-engineers-prod'
      OR principal.groups CONTAINS 'compliance-team'
    DENY
      ELSE
""")
```

---

## Audit & Compliance

### Audit Log Queries

```sql
-- Daily access summary
SELECT
  DATE(event_time) as access_date,
  request.object_name,
  COUNT(*) as access_count,
  COUNT(DISTINCT user_identity.email) as unique_users,
  SUM(CASE WHEN response.status_code = 'SUCCESS' THEN 1 ELSE 0 END) as successful
FROM system.access.audit_logs
WHERE request.object_name LIKE 'production_data.customer%'
  AND event_time >= current_timestamp() - INTERVAL 30 DAY
GROUP BY access_date, request.object_name
ORDER BY access_date DESC, access_count DESC

-- Failed access attempts (potential security concern)
SELECT
  event_time,
  user_identity.email,
  request.object_name,
  request.action,
  response.error_message
FROM system.access.audit_logs
WHERE response.status_code != 'SUCCESS'
  AND event_time >= current_timestamp() - INTERVAL 1 DAY
ORDER BY event_time DESC

-- User access inventory
SELECT
  user_identity.email,
  COLLECT_SET(request.object_name) as accessible_tables,
  MIN(event_time) as first_access,
  MAX(event_time) as last_access
FROM system.access.audit_logs
WHERE response.status_code = 'SUCCESS'
  AND event_time >= current_timestamp() - INTERVAL 90 DAY
GROUP BY user_identity.email
```

### Compliance Reports

| Report | Frequency | Purpose |
|--------|-----------|---------|
| Access Inventory | Weekly | Who has access to what |
| Sensitive Data Access | Daily | PII access tracking |
| Failed Access Attempts | Daily | Security monitoring |
| Permission Changes | Weekly | Audit trail of RBAC updates |
| Data Classification | Monthly | Ensure all tables tagged |
| Unused Access | Quarterly | Remove stale permissions |

---

## Role Definitions

### Data Engineer
- **Permissions**: USE_CATALOG, USE_SCHEMA, SELECT/INSERT/UPDATE/DELETE on Bronze/Silver
- **Responsibilities**: Build/maintain ingestion, transformation, QC pipelines
- **Access Control**: Full access to Bronze, broad Silver, no Gold access
- **Audit**: Track all transformation jobs

### Data Analyst
- **Permissions**: USE_CATALOG, USE_SCHEMA, SELECT on Gold (masked sensitive)
- **Responsibilities**: Query data, create reports, build dashboards
- **Access Control**: Gold layer only, PII masked, Silver on-demand
- **Audit**: Track all queries

### ML Engineer
- **Permissions**: USE_CATALOG, SELECT on Gold + Silver features
- **Responsibilities**: Build feature sets, train models
- **Access Control**: Gold + feature tables, sensitive data masked
- **Audit**: Track feature consumption

### Finance/Compliance
- **Permissions**: USE_CATALOG, SELECT on transaction domain (unmasked)
- **Responsibilities**: Financial audits, compliance reporting
- **Access Control**: Transaction tables only, full access (no masking)
- **Audit**: Enhanced logging for sensitive access

### Chief Data Officer
- **Permissions**: USE_CATALOG, MANAGE on all catalogs/schemas/tables
- **Responsibilities**: Overall data governance, policy setting
- **Access Control**: Complete access, audit override
- **Audit**: Elevated logging

---

## Impact Analysis

### Benefits
✅ **Security**: Fine-grained access control at table/column level  
✅ **Compliance**: Audit trail for regulatory requirements  
✅ **Self-Service**: Users discover accessible data via catalog  
✅ **Scalability**: Groups-based (not per-user), reduces overhead  
✅ **Auditability**: Query-level logs for all access  
✅ **Classification**: Data tagging enables policies  
✅ **Masking**: Sensitive data protected at column level  

### Trade-offs
⚠️ **Complexity**: Initial setup requires planning  
⚠️ **Performance**: Column masking adds minor query overhead  
⚠️ **Learning Curve**: Team needs RBAC training  
⚠️ **Cost**: Unity Catalog requires Premium tier  

---

## Implementation Roadmap

### Phase 1: Foundation (Week 1-2)
- Configure external IdP integration (Okta/AAD)
- Create Databricks workspace groups
- Define role hierarchy and permissions matrix

### Phase 2: Catalog Setup (Week 3-4)
- Create production_data catalog
- Organize schemas (customer, transaction, product)
- Apply initial permissions per role

### Phase 3: Data Classification (Week 5-6)
- Create tag schema (PII, Sensitive, Public)
- Tag existing tables
- Document classification rules

### Phase 4: Masking (Week 7-8)
- Create masking functions for sensitive columns
- Apply masking policies per role
- Test masking effectiveness

### Phase 5: Audit & Monitoring (Week 9-10)
- Set up audit log queries
- Create compliance dashboards
- Document runbooks for access management

---

## Related Decisions
- **ADR-001**: Medallion architecture (layer access control)
- **ADR-002**: CDF for auditable changes
- **ADR-004**: Data retention & compliance

---

## References
- Unity Catalog Docs: https://docs.databricks.com/en/data-governance/unity-catalog/index.html
- RBAC Configuration: https://docs.databricks.com/en/data-governance/unity-catalog/manage-privileges/index.html
- Audit Logging: https://docs.databricks.com/en/data-governance/audit-logs/index.html
- Masking Functions: https://docs.databricks.com/en/data-governance/unity-catalog/create-masking-functions.html
