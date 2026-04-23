# Section 4: Preparing and Using Data for Analysis (~25%)

---

# 37. Data Masking in BigQuery

## Executive Summary

Data masking in BigQuery provides a mechanism to selectively obscure sensitive column data so that different groups of users see different levels of detail -- from fully unmasked original values to completely nullified outputs. BigQuery supports **dynamic data masking**, which applies masking rules at query time without altering the underlying stored data, and integrates tightly with **column-level security** via policy tags and the Data Catalog taxonomy system. This is a critical feature for organizations that must share analytical datasets across teams while protecting PII, financial data, or other regulated information.

Dynamic data masking is configured through **data policies** that map masking rules and principals to policy tags, which are then attached to BigQuery table columns. When a user queries a masked column, BigQuery evaluates their group memberships and roles to determine whether they see raw data, masked data, or receive an access-denied error.

## Architecture

### Core Components

1. **Taxonomy & Policy Tags** -- Hierarchical classification system managed through Data Catalog. A taxonomy is a tree of policy tags (up to 5 levels deep) that represent sensitivity classifications (e.g., `PII > SSN`, `PII > Email`).

2. **Data Policies** -- Map a masking rule + principals to a policy tag. Up to 9 data policies per policy tag (one reserved for column-level access control).

3. **Masking Rules** -- Define how data is transformed at query time. Can be predefined expressions or custom UDF-based routines.

4. **Column Annotations** -- Policy tags are attached to individual columns in BigQuery table schemas. Only one policy tag per column.

### Two Approaches to Data Masking

| Approach | Description |
|----------|-------------|
| **Policy Tag-Based** | Create taxonomy + policy tags, configure data policies on tags, then assign tags to columns. Best for enterprise-wide governance. |
| **Direct Column Policy** | Set a data policy directly on a column without managing taxonomies. Simpler but less governed. |

### How Masking Decisions Are Made at Query Time

```
User runs query on masked column
  --> BigQuery checks user's group memberships
  --> Evaluates all applicable data policies on the column's policy tag
  --> If user has Fine-Grained Reader role: returns UNMASKED data
  --> If user has Masked Reader role: applies masking rule
  --> If user has neither role: returns ACCESS DENIED
```

### Role Interaction Matrix

| Fine-Grained Reader | Masked Reader | Result |
|---------------------|---------------|--------|
| Yes | Yes or No | Unmasked (original) data |
| No | Yes | Masked data |
| No | No | Access denied |

### Masking Rule Priority Hierarchy

When a user belongs to multiple groups with different masking rules, BigQuery uses this priority (highest to lowest):

1. Custom masking routine
2. Random Hash
3. Hash (SHA-256)
4. Email mask
5. Last four characters
6. First four characters
7. Date year mask
8. Default masking value
9. Nullify

The **higher-priority** (less restrictive / more data-revealing) rule wins.

## Tradeoffs

### Dynamic vs. Static Masking

| Aspect | Dynamic Masking (BigQuery) | Static Masking |
|--------|---------------------------|----------------|
| **When applied** | Query time | ETL/pipeline time |
| **Original data** | Preserved in storage | Replaced permanently |
| **Flexibility** | Different users see different views | One masked copy for all |
| **Performance** | Slight query-time overhead | No query-time overhead |
| **Complexity** | Policy management overhead | Pipeline complexity |
| **Reversibility** | Always reversible (original data intact) | Irreversible |
| **Use case** | Multi-tenant analytics, shared datasets | Data export, test environments |

### Masking Rule Security vs. Joinability

| Masking Option | Joinability | Security Strength |
|----------------|-------------|-------------------|
| **Nullify** | No | Highest -- no information leakage |
| **Default masking value** | No | Highest -- replaces with type defaults (0, "", 1970-01-01, etc.) |
| **Email mask** | No | Moderate -- domain remains visible |
| **First/Last four characters** | No | Low to Moderate -- partial data exposed |
| **Date year mask** | No | Moderate -- only year visible |
| **Random Hash** | Yes (within same query only) | High -- per-query salt prevents rainbow tables |
| **SHA-256** | Yes (across queries) | Moderate -- deterministic, vulnerable to rainbow tables |
| **Custom routine (Salted SHA-256)** | Yes (across queries) | High (if salt is protected) |
| **Custom routine (AEAD Encryption)** | Yes | High (if keys managed properly) |

### Key Tradeoff: SHA-256 enables joins across queries but is susceptible to rainbow table attacks. Random Hash is more secure but only joinable within a single query execution.

## Pricing & Cost Optimization

- **Data masking itself** has no additional per-query charge beyond standard BigQuery query costs
- Column-level security and data masking are available in BigQuery **Enterprise** and **Enterprise Plus** editions
- May not be available with certain reservation-based editions -- check edition feature matrix
- **Cost optimization tips**:
  - Use policy tags efficiently (reuse across tables)
  - Combine with authorized views to reduce the number of individual column-level policies
  - Custom masking routines using UDFs may incur additional slot usage

## Limitations & Quotas

### Data Policy Management
- Maximum **9 data policies** per policy tag (1 reserved for column-level access control)
- Data policies, their associated policy tags, and any referenced UDFs must be in the **same project**
- Policy tag taxonomy must belong to an **organization** (not standalone projects)

### Policy Tag Constraints
- Hierarchy limited to **5 levels deep** from root to lowest subtag
- Only **one policy tag** per column
- Only leaf fields of STRUCT/RECORD types can have policy tags

### Query Constraints
- **Legacy SQL is not supported** -- must use GoogleSQL
- Masking on **partitioned or clustered columns** is not supported
- Materialized views on base tables with repeated record masking cause query failures
- Cross-region table copy jobs do **not** copy policy tags

### Custom Masking Routines
- All BigQuery data types supported **except STRUCT** (masking applies to leaf fields only)
- Deleting a custom masking UDF leaves associated data policies with empty masking rules
- Custom routine requires `bigquery.routines.get` and `bigquery.routines.list` permissions

### Copy Behavior
- Query results copied to new tables do **not** propagate policy tags
- Table copy jobs **do** propagate policy tags (except cross-region copies)
- Data exports to Cloud Storage do **not** retain policy tags

## Security & Compliance

### Access Control Layers
Data masking works as an additional layer on top of:
- Dataset-level ACLs
- Table/view-level IAM
- Row-level security (row access policies)

### Key Roles

| Role | Purpose |
|------|---------|
| `datacatalog.categoryAdmin` | Create/manage taxonomies and policy tags |
| `bigquerydatapolicy.admin` | Create/manage data policies |
| `bigquerydatapolicy.maskedReader` | View masked data |
| `datacatalog.fineGrainedReader` | View unmasked (original) data |
| `bigquery.dataOwner` | Attach policy tags to columns |

### VPC Service Controls Compatibility
Column-level access control and data masking are compatible with VPC-SC. To enforce VPC perimeter:
- Restrict Data Catalog API
- Restrict BigQuery API
- Restrict BigQuery Data Policy API

### Audit Logging
- All policy tag checks are logged in Cloud Audit Logs
- Tracks who accessed what data and which masking rule was applied

### Compliance Alignment
- Supports GDPR requirements for data minimization
- Supports HIPAA de-identification requirements
- Enables role-based data access for SOC 2 controls

## Operational Excellence & Reliability

### Deployment Best Practices
1. **Assign Masked Reader at data policy level** (not project level) to follow least-privilege principle
2. **Use Data Catalog taxonomies** consistently across the organization for standardization
3. **Test masking policies in development** before applying to production datasets
4. **Use Sensitive Data Protection (DLP)** to identify columns that need policy tags

### Monitoring & Alerting
- Monitor Cloud Audit Logs for `setIamPolicy` and `setCategory` calls
- Set up alerts for unauthorized access attempts to masked columns
- Review data policy configurations periodically

### Change Management
- When access control is enforced on a taxonomy (by having at least one data policy), it cannot be turned off without deleting all data policies first
- Taxonomy changes propagate to all associated columns

## Best Practices

1. **Use taxonomy-based approach** for enterprise governance rather than direct column policies
2. **Design taxonomy hierarchies** that mirror your data classification scheme (Public > Internal > Confidential > Restricted)
3. **Grant Masked Reader at the data policy level**, never at project level
4. **Use Random Hash** when you need joinability within a query but high security
5. **Use SHA-256** only when cross-query joinability is required and you accept the rainbow table risk
6. **Combine with Sensitive Data Protection** to automatically identify sensitive columns
7. **Use groups (not individual users)** as principals in data policies
8. **Document masking rules** and maintain a data masking registry
9. **Test with multiple user personas** to verify correct masking behavior
10. **Consider custom AEAD encryption** for the strongest security with joinability, but manage KMS keys carefully

## Alternatives & Comparison

| Feature | BigQuery Data Masking | Authorized Views | Row-Level Security | Cloud DLP |
|---------|----------------------|-----------------|-------------------|-----------|
| **Granularity** | Column-level | Column + Row | Row-level | Field-level |
| **Dynamic** | Yes | Yes | Yes | Can be static or dynamic |
| **Masking options** | 9 predefined + custom | SQL-based | Filter-based | 10+ transformations |
| **Management** | Policy tags + data policies | SQL view definitions | Row access policies | Templates + jobs |
| **Best for** | Regulated column data | Curated data products | Multi-tenant row filtering | PII discovery + transformation |

### When to Use What
- **Data masking**: When different users should see different representations of the same column
- **Authorized views**: When you need to expose specific columns/rows via SQL logic
- **Row-level security**: When different users should see different rows
- **Cloud DLP**: When you need to inspect, discover, and transform sensitive data at scale

## Exam Tips & Pitfalls

1. **Policy tag propagation**: Query results copied to new tables do NOT inherit policy tags. Only table copy jobs propagate them (and not cross-region).

2. **Role priority**: When a user has both Fine-Grained Reader AND Masked Reader, they see **unmasked** data. Fine-Grained Reader always wins.

3. **Masking rule hierarchy**: When multiple masking rules apply, the **higher priority** (more data-revealing) rule wins -- this is counterintuitive. Custom routines beat SHA-256, which beats Nullify.

4. **Legacy SQL**: If exam mentions column-level security with Legacy SQL, that is NOT supported.

5. **Partitioned columns**: Data masking on partitioned or clustered columns is NOT supported.

6. **9 data policies limit**: Remember the limit of 9 per policy tag (1 reserved for column-level security = 8 masking rules max).

7. **Organization requirement**: Policy tag taxonomies require an organization -- they cannot exist in standalone projects.

8. **SHA-256 joinability**: SHA-256 allows cross-query joins (same input = same hash). Random Hash does NOT (per-query salt).

9. **Dynamic vs. static**: BigQuery data masking is always DYNAMIC (query-time). For static masking, use Cloud DLP de-identification.

10. **VPC-SC**: Data masking is compatible with VPC Service Controls -- you need to restrict Data Catalog API, BigQuery API, and BigQuery Data Policy API in the perimeter.

## References

- [Introduction to Column-Level Access Control](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro)
- [Introduction to Data Masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro)
- [Mask Column Data](https://docs.cloud.google.com/bigquery/docs/column-data-masking)
- [Best Practices for Policy Tags](https://docs.cloud.google.com/bigquery/docs/best-practices-policy-tags)
- [BigQuery Data Policy API Reference](https://docs.cloud.google.com/bigquery/docs/reference/bigquerydatapolicy/rest/v2/projects.locations.dataPolicies)
- [BigQuery Access Control](https://docs.cloud.google.com/bigquery/docs/access-control)
- [Control Access to Resources with IAM](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam)
- [BigQuery Editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)

---

# 38. Identity and Access Management (IAM) for Data Access

## Executive Summary

Google Cloud IAM is the foundational access control system that governs who (identity) can do what (role/permissions) on which resource. For the Professional Data Engineer exam, understanding IAM is critical because every data service -- BigQuery, Cloud Storage, Spanner, Pub/Sub, Dataflow, and more -- relies on IAM for authorization. IAM uses a **resource hierarchy** model (Organization > Folder > Project > Resource) where policies inherit downward, supports **allow policies** and **deny policies**, enables fine-grained access through **conditions**, and provides both **predefined** and **custom** roles.

Key concepts include: the principle of least privilege, service account management, deny policies for guardrails, IAM Conditions for attribute-based access control, and the interaction between IAM and service-specific access controls (like BigQuery dataset ACLs or Cloud Storage bucket-level policies).

## Architecture

### Resource Hierarchy

```
Organization (domain.com)
  |
  +-- Folder (Engineering)
  |     |
  |     +-- Project (data-analytics-prod)
  |     |     |
  |     |     +-- BigQuery Dataset
  |     |     +-- Cloud Storage Bucket
  |     |     +-- Spanner Instance
  |     |
  |     +-- Project (data-analytics-dev)
  |
  +-- Folder (Finance)
        |
        +-- Project (finance-reporting)
```

**Allow policies inherit downward**: A role granted at the Organization level applies to all folders, projects, and resources beneath it. A role at the project level applies to all resources in that project.

**Deny policies also inherit downward** and **override allow policies**: If a deny policy at the organization level denies a permission, that permission is denied everywhere in the organization regardless of allow policies at lower levels.

### IAM Policy Evaluation Order

```
1. Check DENY policies (highest to lowest in hierarchy)
   --> If permission is denied: ACCESS DENIED (stop)
   --> If permission is exempt from denial: continue
   
2. Check ALLOW policies (any level in hierarchy)
   --> If permission is granted at ANY level: ACCESS GRANTED
   --> If permission is not granted anywhere: ACCESS DENIED
```

### Three Types of Roles

| Role Type | Description | Example |
|-----------|-------------|---------|
| **Basic (Primitive)** | Legacy roles with broad permissions: Owner, Editor, Viewer | `roles/editor` -- 5000+ permissions |
| **Predefined** | Google-managed roles for specific services with least-privilege scoping | `roles/bigquery.dataViewer` -- read-only BQ access |
| **Custom** | User-defined roles with specific permissions you select | Custom role with only `bigquery.tables.get` + `bigquery.tables.list` |

### Service Accounts

Service accounts are special identity types used by applications, VMs, and services:

- **Default service accounts**: Automatically created when APIs are enabled (e.g., Compute Engine default SA)
- **User-managed service accounts**: Created by users for specific workloads
- **Service agents**: Google-managed SAs for internal service operations

**Key security concept**: Service accounts can be both **identities** (they authenticate) and **resources** (you control who can use them).

## Key IAM Roles for Data Services

### BigQuery

| Role | ID | Key Permissions |
|------|----|-----------------|
| BigQuery Admin | `roles/bigquery.admin` | Full control of all BQ resources |
| BigQuery Data Owner | `roles/bigquery.dataOwner` | Full control of datasets, tables, views; set access controls |
| BigQuery Data Editor | `roles/bigquery.dataEditor` | Read/write data, create tables |
| BigQuery Data Viewer | `roles/bigquery.dataViewer` | Read-only access to data |
| BigQuery Job User | `roles/bigquery.jobUser` | Create and run jobs/queries |
| BigQuery User | `roles/bigquery.user` | Run queries, list datasets (combines jobUser + metadata access) |
| BigQuery Metadata Viewer | `roles/bigquery.metadataViewer` | View metadata only, not data |
| Masked Reader | `roles/bigquerydatapolicy.maskedReader` | View masked column data |

**Important**: To query BigQuery, a user needs BOTH a job-level role (e.g., `bigquery.jobUser`) AND a data-level role (e.g., `bigquery.dataViewer`) on the target dataset/table.

### Cloud Storage

| Role | ID | Key Permissions |
|------|----|-----------------|
| Storage Admin | `roles/storage.admin` | Full control of buckets and objects |
| Storage Object Admin | `roles/storage.objectAdmin` | Full control of objects (CRUD + IAM) |
| Storage Object Creator | `roles/storage.objectCreator` | Create objects only |
| Storage Object User | `roles/storage.objectUser` | CRUD on objects |
| Storage Object Viewer | `roles/storage.objectViewer` | Read objects + list |
| Storage HMAC Key Admin | `roles/storage.hmacKeyAdmin` | Manage HMAC keys for interop |

**Note**: Cloud Storage also supports **legacy ACLs** (per-object) and **uniform bucket-level access** (IAM only). Google recommends uniform bucket-level access.

### Cloud Spanner

| Role | ID | Key Permissions |
|------|----|-----------------|
| Spanner Admin | `roles/spanner.admin` | Full control of instances and databases |
| Spanner Database Admin | `roles/spanner.databaseAdmin` | Manage databases, schemas, IAM |
| Spanner Database Reader | `roles/spanner.databaseReader` | Read data from databases |
| Spanner Database User | `roles/spanner.databaseUser` | Read/write data |
| Spanner Viewer | `roles/spanner.viewer` | View instances and databases metadata |

### Cross-Service Roles

| Role | ID | Use Case |
|------|----|----------|
| Data Catalog Fine-Grained Reader | `roles/datacatalog.fineGrainedReader` | Access unmasked column data |
| Data Catalog Admin | `roles/datacatalog.admin` | Manage Data Catalog entries |
| DLP Admin | `roles/dlp.admin` | Manage DLP jobs and templates |
| Dataflow Developer | `roles/dataflow.developer` | Create and manage Dataflow jobs |
| Pub/Sub Publisher | `roles/pubsub.publisher` | Publish messages |
| Pub/Sub Subscriber | `roles/pubsub.subscriber` | Pull/consume messages |

## IAM Conditions (Attribute-Based Access Control)

IAM Conditions allow you to grant access only when specific conditions are met:

### Supported Condition Attributes

| Attribute Category | Examples | Use Case |
|-------------------|----------|----------|
| **Date/Time** | `request.time` | Expirable access, business-hours-only access |
| **Resource** | `resource.name`, `resource.type`, `resource.service` | Limit access to specific resources |
| **Resource Tags** | `resource.matchTag()` | Tag-based access (e.g., env:prod) |
| **IP/Network** | Destination IP/Port (IAP only) | Network-based restrictions |
| **API-specific** | Various per-service attributes | Service-specific conditions |

### Example: Time-Based Access
```json
{
  "expression": "request.time < timestamp('2025-12-31T00:00:00Z')",
  "title": "Temporary access until end of 2025"
}
```

### Example: Resource-Based Access
```json
{
  "expression": "resource.name.startsWith('projects/_/buckets/exampleco-site-assets/')",
  "title": "Access only to specific GCS bucket objects"
}
```

### BigQuery Condition Attributes
- `resource.type`: `bigquery.googleapis.com/Dataset`, `bigquery.googleapis.com/Table`
- `resource.name`: `projects/PROJECT/datasets/DATASET/tables/TABLE`
- `resource.service`: `bigquery.googleapis.com`
- `resource.tags`: Tag-based conditions on datasets, tables, views

## Deny Policies

Deny policies are a critical complement to allow policies:

### Key Properties
- Each resource can have up to **500 deny policies**
- Deny policies **override** allow policies
- Conditions in deny policies only support **resource tag functions** (not time, resource name, etc.)
- Deny policies inherit downward through the resource hierarchy
- Support **exception principals** (exempt specific users/groups from denial)
- Support **permission groups** using wildcards (e.g., `storage.googleapis.com/*.delete`)

### Example Use Case: Protect Production
```json
{
  "deniedPrincipals": ["principalSet://goog/public:all"],
  "exceptionPrincipals": ["principalSet://goog/group/project-admins@example.com"],
  "deniedPermissions": ["cloudresourcemanager.googleapis.com/projects.delete"],
  "denialCondition": {
    "expression": "resource.matchTag('12345678/env', 'prod')"
  }
}
```

## Tradeoffs

| Decision | Option A | Option B |
|----------|----------|----------|
| **Role granularity** | Predefined roles (simpler, Google-maintained) | Custom roles (precise, but maintenance burden) |
| **Grant level** | Project-level (broader, simpler) | Resource-level (precise, more policies to manage) |
| **Service accounts** | Default SA (convenient, over-privileged) | Dedicated SA (secure, more setup) |
| **Access control model** | Allow-only (simpler) | Allow + Deny (guardrails, more complex) |
| **GCS access** | Uniform bucket-level (IAM only, recommended) | Fine-grained ACLs (per-object, legacy) |
| **BigQuery access** | Dataset-level grants (simpler) | Table/view-level grants (precise) |

## Pricing & Cost Optimization

- **IAM itself is free** -- no charge for IAM policy evaluations
- **Deny policies**: No additional cost
- **IAM Conditions**: No additional cost
- **Custom roles**: No additional cost
- **Cost optimization through IAM**:
  - Use IAM to restrict who can run expensive BigQuery queries
  - Use `bigquery.jobUser` sparingly to control query costs
  - Limit `bigquery.admin` to prevent uncontrolled resource creation
  - Use service account restrictions to prevent unauthorized API usage

## Limitations & Quotas

### General IAM Limits
- **Allow policies**: Maximum 1,500 principals per allow policy
- **Deny policies**: Maximum 500 per resource; maximum 500 deny rules across all policies on a resource
- **Custom roles**: Maximum 300 per organization; maximum 300 per project
- **Conditions**: Not all services support all condition attributes
- **Policy propagation**: Changes typically take effect within 2 minutes, but can take up to 7 minutes

### BigQuery-Specific
- IAM Conditions supported on datasets, tables, views, routines, models
- Table-level grants require GoogleSQL (not Legacy SQL)
- `GRANT`/`REVOKE` DCL statements available for table/view/routine access

### Cloud Storage-Specific
- Uniform bucket-level access cannot be reversed after 90 days
- Legacy ACLs and IAM cannot be mixed when uniform access is enabled
- Object-level IAM requires uniform bucket-level access to be disabled

### Deny Policy Limitations
- Only **resource tag functions** supported in deny conditions
- Not all permissions can be denied -- check [supported permissions](https://docs.cloud.google.com/iam/docs/deny-permissions-support)
- Deny policies cannot be attached to individual resources (only org, folder, project)

## Security & Compliance

### Principle of Least Privilege
- Use predefined roles instead of basic roles (Owner/Editor/Viewer)
- Grant roles at the smallest scope needed
- Use IAM Recommender to identify unused permissions
- Review and revoke unnecessary access regularly

### Service Account Security
1. **Disable automatic role grants** for default service accounts (use `constraints/iam.automaticIamGrantsForDefaultServiceAccounts` org policy)
2. **Disable service account key creation** when possible (use `constraints/iam.disableServiceAccountKeyCreation`)
3. **Prefer workload identity federation** over service account keys
4. **Use short-lived credentials** via the IAM Credentials API for temporary privilege elevation
5. **Use Credential Access Boundaries** to downscope access tokens
6. **Avoid domain-wide delegation** unless absolutely necessary
7. **Enable data access logs** for IAM APIs to track impersonation

### Audit & Compliance
- All `setIamPolicy()` calls are recorded in Cloud Audit Logs
- Enable Data Access audit logs for IAM and STS APIs
- Use IAM lateral movement insights to detect privilege escalation paths
- Use Policy Analyzer to understand effective access

### Organization Policies (Security Guardrails)
- `constraints/iam.disableServiceAccountKeyCreation` -- block SA key creation
- `constraints/iam.disableServiceAccountKeyUpload` -- block SA key upload
- `constraints/iam.automaticIamGrantsForDefaultServiceAccounts` -- disable auto Editor grant
- `constraints/iam.allowServiceAccountCredentialLifetimeExtension` -- control token lifetimes
- `constraints/iam.serviceAccountKeyExpiryHours` -- set key expiry (1h to 90 days)

## Operational Excellence & Reliability

### IAM Governance Model
1. **Use groups** instead of individual users for role assignments
2. **Audit IAM policies** regularly using Policy Analyzer
3. **Use organization policies** to set guardrails
4. **Implement deny policies** for critical protections (prevent project deletion, prevent public access)
5. **Monitor IAM changes** via Cloud Audit Logs and set up alerts

### Resource Hierarchy Design
- Mirror organizational structure
- Use folders for departments/teams
- Use projects to group resources with the same trust boundary
- Grant cross-project roles at the folder level

### Service Account Lifecycle
- Create single-purpose service accounts
- Rotate service account keys (if keys are necessary)
- Disable unused service accounts before deleting
- Track service account usage with IAM activity insights

## Best Practices

1. **Never use basic roles (Owner/Editor/Viewer)** in production -- use predefined roles
2. **Grant roles to groups**, not individual users
3. **Grant at the smallest scope** -- table-level over dataset-level over project-level
4. **Two owners minimum** per project for continuity
5. **Use deny policies** for organization-wide guardrails
6. **Use IAM Conditions** for time-limited or resource-specific access
7. **Prefer workload identity federation** over service account keys
8. **Disable default SA auto-grants** via organization policy
9. **Separate duty** -- different SAs for different pipelines
10. **Use IAM Recommender** to identify and remove excess permissions
11. **Label resources** and use tags for condition-based access
12. **Enable VPC Service Controls** alongside IAM for defense in depth

## Alternatives & Comparison

| Feature | IAM Allow Policies | IAM Deny Policies | VPC Service Controls | IAM Conditions |
|---------|-------------------|-------------------|---------------------|----------------|
| **Purpose** | Grant access | Block access | Perimeter-based access | Conditional access |
| **Scope** | Any resource level | Org, Folder, Project | Project perimeter | Role binding |
| **Evaluation** | Additive (union) | Overrides allows | Network-level | Attribute-based |
| **Conditions** | Full attribute set | Tags only | IP-based | Time, resource, tags |
| **Best for** | Normal access grants | Guardrails, compliance | Data exfiltration prevention | Temporary/scoped access |

### IAM vs. BigQuery Dataset ACLs vs. Table-Level Grants

| Method | Scope | Management |
|--------|-------|------------|
| IAM at project level | All datasets in project | Google Cloud Console / gcloud |
| BigQuery dataset ACLs | Single dataset | BigQuery Console / API |
| Table/view-level IAM | Single table or view | SQL GRANT/REVOKE or Console |
| Column-level security | Single column | Policy tags + Data Catalog |
| Row-level security | Row subsets | Row access policies |

## Exam Tips & Pitfalls

1. **Allow + Deny evaluation**: Deny policies are evaluated FIRST and override allow policies. If a permission is denied, it does not matter if it is also allowed.

2. **Inheritance is additive for allows**: A user who has `bigquery.dataViewer` at the project level automatically has it on ALL datasets in that project. You cannot "subtract" access at a lower level -- only deny policies can do this.

3. **BigQuery needs two roles**: To query data, a user needs both a **job role** (e.g., `bigquery.jobUser` at the project level) AND a **data role** (e.g., `bigquery.dataViewer` at the dataset or table level).

4. **Default service accounts are dangerous**: The Compute Engine default SA is granted `roles/editor` by default (in orgs created before May 2024). Always disable this with organization policies.

5. **Custom roles maintenance**: Custom roles do NOT auto-update when Google adds new permissions. You must maintain them manually. Predefined roles are auto-updated.

6. **Deny policy conditions**: Only resource tag functions are supported in deny policy conditions. Time-based and resource-name conditions are NOT supported in deny rules.

7. **Service account key risks**: Anyone with a SA key can authenticate as that SA. Prefer workload identity, attached service accounts, or impersonation instead.

8. **Uniform bucket-level access**: When enabled on GCS, legacy ACLs are disabled. After 90 days, this is irreversible. The exam may test this.

9. **IAM Conditions on BigQuery**: Supported on datasets, tables, views, routines, and models. You can use `resource.type`, `resource.name`, `resource.service`, and `resource.tags`.

10. **Policy propagation delay**: IAM changes typically take 2 minutes but can take up to 7 minutes. Exam scenarios about "immediate" vs. "eventual" access changes may reference this.

11. **500 deny policies per resource**: Know this limit -- it is tested.

12. **Organization policy constraints**: Know the key constraints -- `disableServiceAccountKeyCreation`, `automaticIamGrantsForDefaultServiceAccounts`, and `allowServiceAccountCredentialLifetimeExtension`.

## References

- [IAM Overview](https://docs.cloud.google.com/iam/docs/overview)
- [Resource Hierarchy Access Control](https://docs.cloud.google.com/iam/docs/resource-hierarchy-access-control)
- [Deny Policies Overview](https://docs.cloud.google.com/iam/docs/deny-overview)
- [Create Deny Policies](https://docs.cloud.google.com/iam/docs/deny-access)
- [IAM Conditions Overview](https://docs.cloud.google.com/iam/docs/conditions-overview)
- [IAM Conditions Attribute Reference](https://docs.cloud.google.com/iam/docs/conditions-attribute-reference)
- [BigQuery Access Control](https://docs.cloud.google.com/bigquery/docs/access-control)
- [Control Access to BigQuery Resources with IAM](https://docs.cloud.google.com/bigquery/docs/control-access-to-resources-iam)
- [BigQuery IAM Conditions](https://docs.cloud.google.com/bigquery/docs/conditions)
- [Cloud Storage IAM Roles](https://docs.cloud.google.com/storage/docs/access-control/iam-roles)
- [Service Account Best Practices](https://docs.cloud.google.com/iam/docs/best-practices-service-accounts)
- [Best Practices for Using and Managing Service Accounts](https://docs.cloud.google.com/iam/docs/best-practices-for-using-and-managing-service-accounts)
- [Organization Policy Constraints for Service Accounts](https://docs.cloud.google.com/organization-policy/restrict-service-accounts)

---

# 39. Cloud Data Loss Prevention (Sensitive Data Protection)

## Executive Summary

**Cloud DLP** -- now officially branded as **Sensitive Data Protection** -- is Google Cloud's fully managed service for discovering, classifying, and protecting sensitive data across your cloud environment. It can inspect data in BigQuery, Cloud Storage, Datastore, and any external source via the hybrid inspection API. The service provides 150+ built-in **infoType detectors** (SSN, credit card, email, etc.), supports custom detectors, and offers a rich set of **de-identification transformations** including redaction, masking, tokenization (pseudonymization), bucketing, date shifting, and cryptographic encryption.

For the Professional Data Engineer exam, Sensitive Data Protection is essential for scenarios involving PII detection, data de-identification pipelines, regulatory compliance (GDPR, HIPAA, CCPA), and integration with other GCP services like Data Catalog, Security Command Center, and Dataflow.

## Architecture

### Core Components

```
+------------------+     +-------------------+     +------------------+
| Content API      |     | Storage API       |     | Discovery        |
| (Inline inspect/ |     | (Inspection Jobs/ |     | (Data Profiles   |
|  deidentify)     |     |  Job Triggers)    |     |  org/folder/     |
|                  |     |                   |     |  project scope)  |
+--------+---------+     +--------+----------+     +--------+---------+
         |                        |                          |
         +------------------------+--------------------------+
                                  |
                    +-------------+-------------+
                    | Sensitive Data Protection  |
                    | Engine                     |
                    |  - InfoType Detectors      |
                    |  - Custom Detectors        |
                    |  - Inspection Rules        |
                    |  - De-ID Transformations   |
                    +---------------------------+
                                  |
                    +-------------+-------------+
                    | Templates                  |
                    |  - Inspect Templates       |
                    |  - Deidentify Templates    |
                    +---------------------------+
```

### Three Service Models

| Model | Description | Use Case |
|-------|-------------|----------|
| **Content API** | Synchronous inline inspection/de-identification of text/images | Real-time PII detection in streaming pipelines |
| **Storage Inspection** | Asynchronous jobs scanning BigQuery, GCS, Datastore | Batch scanning of data lakes and warehouses |
| **Discovery (Data Profiling)** | Continuous automated profiling at org/folder/project scope | Shadow data discovery, compliance monitoring |

### InfoType Detectors

| Type | Description | Example |
|------|-------------|---------|
| **Built-in** | 150+ pre-trained detectors | `PHONE_NUMBER`, `EMAIL_ADDRESS`, `US_SOCIAL_SECURITY_NUMBER`, `CREDIT_CARD_NUMBER` |
| **Custom Dictionary** | Word/phrase list matching | Company-specific terms, internal project codes |
| **Large Custom Dictionary** | Generated from GCS/BigQuery source lists | Customer ID lists, employee names (millions of entries) |
| **Regular Expression** | Pattern matching | Custom ID formats (e.g., `CUST-\d{8}`) |
| **Metadata Label** | Key-value metadata matching | File metadata classification |
| **Surrogate** | Detect previously de-identified tokens | Re-identification of FPE/deterministic tokens |

### De-Identification Techniques

| Technique | Reversible? | Description |
|-----------|-------------|-------------|
| **Redaction** | No | Remove sensitive data entirely |
| **Character Masking** | No | Replace characters with fixed symbol (e.g., `***-**-1234`) |
| **InfoType Replacement** | No | Replace with infoType name (e.g., `[EMAIL_ADDRESS]`) |
| **Bucketing** | No | Replace values with ranges (e.g., age 25 -> "20-30") |
| **Date Shifting** | No | Shift dates by random interval within bounds |
| **Cryptographic Hashing** | No | One-way hash (SHA-256 with HMAC key) |
| **Format-Preserving Encryption (FPE-FFX)** | Yes | Encrypt preserving original format (e.g., 16-digit -> 16-digit) |
| **Deterministic Encryption (AES-SIV)** | Yes | Encrypt with consistent output; supports context tweaks |
| **Replace with Fixed Value** | No | Substitute specific value |

### Pseudonymization (Tokenization) Methods

| Method | Output | Reversible? | Format Preserved? |
|--------|--------|-------------|-------------------|
| **Cryptographic Hashing** | Base64-encoded hash | No (one-way) | No |
| **Format-Preserving Encryption (FPE-FFX)** | Same length/format as input | Yes (with key) | Yes |
| **Deterministic Encryption (AES-SIV)** | Base64-encoded ciphertext | Yes (with key) | No |

### Key Management for Tokenization

Cryptographic keys can be provided in three ways:
1. **Cloud KMS-wrapped key** (recommended) -- highest security
2. **Transient key** -- generated per API call, discarded after (no re-identification possible)
3. **Raw key** -- provided in plaintext (not recommended)

### Context Tweaks

For FPE and AES-SIV, you can specify a **context tweak** (a column reference) so the same input value generates different tokens based on context. Example: same email tokenized differently per campaign_id.

## Tradeoffs

| Decision | Option A | Option B |
|----------|----------|----------|
| **Inspection scope** | Inline Content API (real-time, small payloads) | Storage Jobs (batch, large datasets) |
| **Discovery vs. Inspection** | Discovery/Profiling (broad overview, lower cost) | Inspection Jobs (detailed findings, higher cost) |
| **De-identification method** | Redaction/Masking (irreversible, simplest) | Tokenization/Encryption (reversible, complex key management) |
| **Tokenization type** | FPE-FFX (format-preserving, limited alphabet) | AES-SIV (more flexible, not format-preserving) |
| **Key management** | Cloud KMS-wrapped (secure, managed) | Raw key (simple, risky) |
| **InfoType selection** | Default set (broad but expensive) | Specific infoTypes (targeted, cost-efficient) |
| **Template management** | Per-project templates (flexible) | Organization-level templates (consistent governance) |

### Discovery vs. Inspection -- Detailed Comparison

| Aspect | Discovery (Data Profiling) | Inspection Jobs |
|--------|---------------------------|-----------------|
| **Scope** | Org, folder, or project-wide | Single resource (table/bucket) |
| **Output** | High-level data profiles (sensitivity/risk scores) | Concrete findings with location details |
| **Cost** | ~$0.03/GB or $2,500/subscription unit | $1.00-$0.60/GB depending on volume |
| **Automation** | Continuous, automatic | On-demand or scheduled |
| **Best for** | Discovering unknown sensitive data | Detailed analysis of specific resources |

## Pricing & Cost Optimization

### Inspection Pricing (Storage Jobs)

| Volume | Price per GB |
|--------|-------------|
| Up to 1 GB | Free |
| 1 GB - 50 TB | $1.00 |
| 50 TB - 500 TB | $0.75 |
| Over 500 TB | $0.60 |

### Discovery (Data Profiling) Pricing

| Mode | Price |
|------|-------|
| Cost estimation | Free |
| Consumption mode | $0.03/GB (minimum $0.03 for 3 TB floor) |
| Subscription (reserved) | $2,500/subscription unit |

**10 TB example**:
- Discovery: ~$300/month
- Inspection: ~$10,000 per scan

### Content API Pricing
- Inspection: $1.00 - $3.00 per GB
- De-identification: $1.00 - $2.00 per GB

### Cost Optimization Strategies

1. **Always specify infoTypes** -- do not use defaults (scans for ALL_BASIC = expensive)
2. **Use sampling** -- inspect a percentage of rows/files instead of full datasets
3. **Use Discovery for initial classification**, then targeted inspection for specific resources
4. **Use job triggers with incremental scanning** (only scan new data since last run)
5. **Set minimum likelihood thresholds** to reduce false positives
6. **Limit max findings per request** to control output volume
7. **Use templates** to standardize and avoid redundant configuration
8. **Cancel unnecessary jobs** early -- you still pay for completed portions

## Limitations & Quotas

### General Limits
- **Content API**: Maximum 0.5 MB per request (text), 4 MB for images
- **Storage Jobs**: No size limit, but costs scale linearly
- **InfoTypes per request**: Up to 30 infoTypes recommended for performance
- **Custom dictionaries**: Up to hundreds of thousands of words (regular); tens of millions (large custom)
- **Job triggers**: Schedule interval 1 day to 60 days
- **Templates**: Stored per project or organization

### Supported Data Sources

| Service | Storage Inspection | Discovery |
|---------|-------------------|-----------|
| BigQuery | Yes | Yes |
| Cloud Storage | Yes | Yes |
| Datastore | Yes | No |
| Cloud SQL | No (via Discovery) | Yes |
| Vertex AI | No | Yes |
| Amazon S3 | No | Yes |
| Azure Blob Storage | No | Yes |
| Hybrid (any source) | Yes (via Hybrid API) | No |

### De-identification Limitations
- FPE-FFX has alphabet restrictions (must define character set)
- FPE-FFX requires input length of at least 2 characters
- AES-SIV output is longer than input (not format-preserving)
- Transient keys cannot be used for re-identification
- Custom infoTypes for surrogate detection required for re-identification

## Security & Compliance

### IAM Roles

| Role | ID | Purpose |
|------|----|---------|
| DLP Admin | `roles/dlp.admin` | Full control of DLP resources |
| DLP User | `roles/dlp.user` | Create and run jobs, use templates |
| DLP Reader | `roles/dlp.reader` | View jobs and results |
| DLP Jobs Editor | `roles/dlp.jobsEditor` | Manage jobs only |
| DLP De-identify Templates Editor | `roles/dlp.deidentifyTemplatesEditor` | Manage deidentify templates |
| DLP Inspect Templates Editor | `roles/dlp.inspectTemplatesEditor` | Manage inspect templates |

### Integration with Security Services

| Service | Integration |
|---------|-------------|
| **Security Command Center** | Publish DLP findings as SCC findings |
| **Data Catalog** | Tag BigQuery columns with detected infoTypes |
| **Cloud KMS** | Wrap cryptographic keys for tokenization |
| **Pub/Sub** | Receive notifications when jobs complete |
| **Dataflow** | Stream processing with inline DLP transforms |
| **Cloud Logging** | Audit logs for all DLP operations |

### Compliance Use Cases

| Regulation | DLP Capability |
|------------|----------------|
| **GDPR** | PII detection, pseudonymization, right-to-erasure support |
| **HIPAA** | PHI detection (medical record numbers, health info) |
| **PCI DSS** | Credit card number detection and masking |
| **CCPA** | Personal information discovery and de-identification |
| **Data residency** | Data profiles support data residency requirements |

### Data Security
- DLP processes data in-memory and does not store inspection content
- Supports VPC Service Controls perimeters
- All API calls are encrypted in transit
- Results can be stored in customer-controlled BigQuery tables

## Operational Excellence & Reliability

### Template Architecture

```
Organization-Level Templates
  |
  +-- Inspect Template (standard PII detection config)
  |     - infoTypes: [SSN, EMAIL, PHONE, CREDIT_CARD]
  |     - minLikelihood: LIKELY
  |     - maxFindings: 100
  |
  +-- Deidentify Template (standard de-id config)
        - SSN -> Character masking (###-##-XXXX)
        - EMAIL -> Redaction
        - CREDIT_CARD -> FPE-FFX with KMS key
```

### Pipeline Integration Pattern

```
Source Data (GCS/BigQuery)
  --> Dataflow Pipeline
      --> DLP Content API (inspect + deidentify per record)
      --> Write de-identified data to destination
      --> Store transformation metadata in BigQuery
  --> DLP Job Trigger (scheduled re-scan)
      --> Findings to Security Command Center
      --> Tags to Data Catalog
```

### Monitoring
- Monitor DLP job status via Cloud Console or API
- Set up Pub/Sub notifications for job completion
- Review transformation summaries in job results
- Track inspection costs in Billing Console

## Best Practices

1. **Always specify infoTypes** explicitly -- never rely on defaults
2. **Use templates** for consistent configuration across teams
3. **Start with Discovery** to identify sensitive data locations, then use targeted inspection
4. **Use Cloud KMS-wrapped keys** for all cryptographic operations
5. **Implement context tweaks** for tokenization to prevent cross-dataset correlation
6. **Set minimum likelihood to LIKELY or VERY_LIKELY** to reduce false positives
7. **Use sampling** for initial scans to estimate costs before full scans
8. **Schedule job triggers** for continuous monitoring of changing data
9. **Integrate with Data Catalog** to automatically tag sensitive columns
10. **Send findings to Security Command Center** for centralized security visibility
11. **Build automated remediation** pipelines using Pub/Sub notifications
12. **Separate inspection and de-identification templates** for reusability
13. **Use record transformations** for structured data and infoType transformations for unstructured
14. **Test de-identification** with small samples before running at scale
15. **Document your infoType selections** and de-identification rationale for compliance audits

## Alternatives & Comparison

| Feature | Sensitive Data Protection (DLP) | BigQuery Data Masking | Manual Regex/UDFs |
|---------|-------------------------------|----------------------|-------------------|
| **Scope** | Multi-service (BQ, GCS, etc.) | BigQuery only | Per-query |
| **Detection** | 150+ built-in + custom detectors | N/A (relies on policy tags) | Manual pattern matching |
| **De-identification** | 10+ transformation types | 9 predefined + custom | Custom code |
| **Automation** | Job triggers, Discovery | Policy-based at query time | Manual |
| **Cost** | Per-GB pricing | Included in BQ editions | Compute cost only |
| **Best for** | PII discovery + transformation pipelines | Query-time column masking | Simple, known patterns |

### When to Use What
- **Cloud DLP (Sensitive Data Protection)**: When you need to discover unknown PII, de-identify data in pipelines, or scan across multiple services
- **BigQuery Data Masking**: When you need query-time masking for known sensitive columns in BigQuery
- **Both together**: Use DLP to discover sensitive columns, then apply BigQuery data masking policies to them

## Exam Tips & Pitfalls

1. **Branding**: The service is now called "Sensitive Data Protection" but exam may still reference "Cloud DLP" or "Data Loss Prevention." They are the same thing.

2. **Content API vs. Storage Jobs**: Content API is synchronous and for small inline data (< 0.5 MB text). Storage Jobs are asynchronous for scanning BigQuery tables, GCS buckets, or Datastore kinds.

3. **Discovery vs. Inspection**: Discovery provides high-level data profiles (sensitivity scores) across org/folder/project. Inspection provides detailed findings per resource. Discovery is 30x cheaper per GB.

4. **Always specify infoTypes**: If you don't specify infoTypes, DLP uses a default set that can be expensive and slow. Exam scenarios about cost optimization should include this.

5. **Re-identification requires the same key**: FPE-FFX and AES-SIV de-identification can be reversed only with the same cryptographic key. Transient keys CANNOT be used for re-identification.

6. **FPE-FFX preserves format; AES-SIV does not**: If the exam asks about preserving the original data format (e.g., 16-digit credit card stays 16 digits), the answer is FPE-FFX.

7. **Job triggers scan on intervals**: 1 day to 60 days. They can be configured to scan only NEW data since last run.

8. **Templates are reusable**: Inspect and Deidentify templates can be shared across projects. Org-level templates provide consistency.

9. **Integration points**: Know that DLP integrates with Data Catalog (tagging), Security Command Center (findings), Pub/Sub (notifications), Dataflow (streaming), and Cloud KMS (key management).

10. **De-identification pipeline pattern**: The exam often presents a scenario where you need to create de-identified copies of data. The answer typically involves: Dataflow + DLP Content API + Cloud KMS + BigQuery.

11. **Pseudonymization vs. anonymization**: Pseudonymization (tokenization) is reversible with the key. Anonymization (redaction, masking, hashing) is irreversible. GDPR distinguishes between these.

12. **Sampling reduces cost**: If the exam describes a cost concern with DLP, the answer often involves sampling (scan a percentage of rows/files).

## References

- [Sensitive Data Protection Overview](https://docs.cloud.google.com/sensitive-data-protection/docs)
- [InfoTypes and InfoType Detectors](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-infotypes)
- [InfoType Detector Reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference)
- [Creating Custom InfoType Detectors](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes)
- [De-identifying Sensitive Data](https://docs.cloud.google.com/sensitive-data-protection/docs/deidentify-sensitive-data)
- [Pseudonymization (Tokenization)](https://docs.cloud.google.com/sensitive-data-protection/docs/pseudonymization)
- [Transformations Reference](https://docs.cloud.google.com/sensitive-data-protection/docs/transformations-reference)
- [Jobs and Job Triggers](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-job-triggers)
- [Creating Job Triggers](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-job-triggers)
- [Data Profiles](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles)
- [De-identification and Re-identification Pipeline Architecture](https://docs.cloud.google.com/architecture/de-identification-re-identification-pii-using-cloud-dlp)
- [DLP with BigQuery](https://docs.cloud.google.com/sensitive-data-protection/docs/dlp-bigquery)
- [DLP with Cloud Storage](https://docs.cloud.google.com/sensitive-data-protection/docs/dlp-gcs)
- [Sensitive Data Protection Pricing](https://cloud.google.com/sensitive-data-protection/pricing)

---

# 40. Looker and Visualization Patterns

## Executive Summary

Google Cloud offers a comprehensive visualization and business intelligence (BI) ecosystem centered around **Looker**, **Looker Studio** (formerly Data Studio), **Connected Sheets**, and **BigQuery BI Engine**. Each tool serves different audiences and use cases: Looker provides enterprise-grade governed analytics with a semantic modeling layer (LookML); Looker Studio offers self-service report building; Connected Sheets brings BigQuery data into Google Sheets for analysts; and BI Engine accelerates all of these with in-memory caching.

For the Professional Data Engineer exam, understanding when to use each tool, how they integrate with BigQuery, and how BI Engine accelerates performance is essential. The exam tests your ability to design end-to-end data platforms that include appropriate visualization and consumption layers.

## Architecture

### Google Cloud BI Ecosystem

```
+------------------+    +------------------+    +------------------+
| Looker           |    | Looker Studio    |    | Connected Sheets |
| (Enterprise BI)  |    | (Self-Service)   |    | (Spreadsheet BI) |
|                  |    |                  |    |                  |
| - LookML Model   |    | - Drag-and-drop  |    | - Google Sheets   |
| - Governed Data  |    | - 800+ connectors|    | - Pivot tables    |
| - Embedded       |    | - Embedding      |    | - Formulas        |
|   Analytics      |    | - Public sharing |    | - Scheduled       |
+--------+---------+    +--------+---------+    |   refresh        |
         |                       |               +--------+---------+
         |                       |                        |
         +---+-------------------+---+--------------------+
             |                       |
    +--------+--------+    +---------+--------+
    | BigQuery         |    | BigQuery BI      |
    | (Data Warehouse) |    | Engine           |
    |                  |    | (In-Memory       |
    |                  |    |  Acceleration)   |
    +------------------+    +------------------+
```

### Looker Architecture

```
+-------------------+
| Looker Instance   |
|                   |
| +---------------+ |     +-----------------+
| | LookML Project| |     | Database        |
| |               | |     | Connection      |
| | Models        +-------+ (BigQuery,      |
| | Views         | |     |  Snowflake,     |
| | Explores      | |     |  PostgreSQL...) |
| +---------------+ |     +-----------------+
|                   |
| +---------------+ |
| | Content       | |
| | - Looks       | |
| | - Dashboards  | |
| | - Reports     | |
| +---------------+ |
|                   |
| +---------------+ |
| | Access Control| |
| | - Folders     | |
| | - Permissions | |
| | - User Attrs  | |
| +---------------+ |
+-------------------+
```

### LookML Semantic Layer

LookML is Looker's modeling language that defines the semantic layer between the database and the user interface:

| Concept | Description | Example |
|---------|-------------|---------|
| **Model** | Defines database connection and includes explores | `model: ecommerce { connection: "bigquery_prod" }` |
| **View** | Maps to a database table or derived table | `view: orders { sql_table_name: schema.orders }` |
| **Explore** | Starting point for user queries; joins views together | `explore: orders { join: users { ... } }` |
| **Dimension** | Column/attribute for grouping and filtering | `dimension: customer_name { sql: ${TABLE}.name }` |
| **Measure** | Aggregate calculation | `measure: total_revenue { type: sum; sql: ${TABLE}.amount }` |
| **Derived Table** | Virtual table defined by SQL or LookML query | Native (LookML) or SQL-based |

### Derived Tables & PDTs

| Type | Definition | Persistence |
|------|-----------|-------------|
| **Ephemeral Derived Table** | Defined in LookML, generated as subquery | Not persisted -- runs every query |
| **Persistent Derived Table (PDT)** | Materialized in the database | Persisted with trigger-based refresh |
| **Native Derived Table** | Defined using LookML (explore_source) | Can be ephemeral or persistent |
| **SQL-based Derived Table** | Defined using raw SQL | Can be ephemeral or persistent |

**PDT Persistence Strategies**:
- `datagroup_trigger` -- Rebuild when a datagroup's SQL trigger returns a new value
- `sql_trigger_value` -- Rebuild when a SQL query returns a different result
- `interval_trigger` -- Rebuild on a fixed time interval
- `persist_for` -- Cache for a specified duration
- `materialized_view: yes` -- Delegate persistence to the database

### BigQuery BI Engine

BI Engine is an in-memory analysis service that accelerates BigQuery queries:

**How it works**:
1. You create a **reservation** in a specific region with a specified memory size (up to 250 GiB)
2. BI Engine caches frequently-queried column data in memory
3. You can designate **preferred tables** for guaranteed acceleration
4. Uses vectorized processing and dictionary run-length encoding for efficiency

**Key technical details**:
- Works with any BigQuery API consumer (Looker, Looker Studio, Tableau, custom apps, JDBC/ODBC)
- Only caches queried columns and partitions (not entire tables)
- Compatible with authorized views, column-level security, and data masking
- Separate memory allocation per project and region

### Looker Studio (formerly Data Studio)

| Feature | Description |
|---------|-------------|
| **Data Sources** | 800+ connectors; native BigQuery connector |
| **Report Types** | Dashboards, paginated reports, scorecards |
| **Sharing** | Link sharing, embed in websites/apps, schedule delivery |
| **Interactivity** | Filters, date ranges, drill-downs, calculated fields |
| **Data Blending** | Join data from multiple sources in a single chart |
| **Looker Studio Pro** | Enterprise features: IAM, team workspaces, mobile app, support |

### Connected Sheets

| Feature | Description |
|---------|-------------|
| **Data Access** | Query BigQuery or Looker Explores directly from Google Sheets |
| **Operations** | Pivot tables, charts, formulas on live BigQuery data |
| **Refresh** | Scheduled or manual data refresh |
| **Governance** | Uses BigQuery/Looker permissions (no data export) |
| **Limit** | Up to 10,000 rows per extract (or use pivot tables for larger) |

Connected Sheets for Looker exposes LookML-governed data through Sheets:
- Rows = Looker dimensions
- Columns = Looker pivoted dimensions
- Values = Looker measures
- Filters = Looker filters

## Tradeoffs

### Tool Selection Matrix

| Criteria | Looker | Looker Studio | Connected Sheets | Custom (API) |
|----------|--------|---------------|-----------------|--------------|
| **Audience** | Data teams, governed enterprise BI | Business users, self-service | Analysts comfortable with Sheets | Developers |
| **Governance** | Strong (LookML semantic layer) | Limited | Inherits from BQ/Looker | Custom |
| **Learning curve** | High (LookML required) | Low | Very low | High |
| **Embedding** | Public, private, signed (SSO) | iframe, oEmbed | N/A | Full control |
| **Data sources** | 50+ databases | 800+ connectors | BigQuery + Looker | Any API |
| **Cost** | License-based (expensive) | Free (Pro paid) | Included in Workspace | Dev cost |
| **Best for** | Enterprise BI, embedded analytics | Ad-hoc reporting, public dashboards | Spreadsheet-based analysis | Custom apps |

### BI Engine Tradeoffs

| Benefit | Limitation |
|---------|-----------|
| Significant query acceleration (sub-second) | Reservation-based cost (you pay even when idle) |
| Works with all BQ API consumers | Wildcard table queries NOT supported |
| No code changes needed | External tables NOT supported |
| Compatible with column-level security | Row-level security NOT supported |
| Intelligent caching | JSON type columns NOT supported |
| Preferred tables for priority | All tables in JOIN must be preferred for acceleration |

### Looker vs. Looker Studio

| Aspect | Looker | Looker Studio |
|--------|--------|---------------|
| **Pricing** | Per-user license ($$$$) | Free / Pro tier ($) |
| **Modeling** | LookML (code-based, version-controlled) | UI-based calculated fields |
| **Governance** | Centralized data model, row-level security | Per-report permissions |
| **Embedding** | Signed embed with SSO, API-driven | iframe embed, oEmbed |
| **Alerting** | Built-in alerts and scheduling | Scheduled email delivery |
| **Version control** | Git-integrated LookML IDE | No version control |
| **Multi-database** | 50+ database dialects | Primarily connectors |

## Pricing & Cost Optimization

### Looker
- License-based pricing (per user)
- Looker (Google Cloud core) -- integrated with GCP, managed by Google
- Looker (original) -- self-hosted or Looker-hosted
- Contact Google Cloud sales for pricing

### Looker Studio
- **Free tier**: Full report creation and sharing
- **Looker Studio Pro**: IAM integration, team workspaces, mobile app, technical support (per-user pricing)

### BigQuery BI Engine
- Reservation-based pricing per GiB per month
- Included in BigQuery editions (Enterprise/Enterprise Plus) as an administration feature
- Minimum 1 GiB reservation
- Maximum 250 GiB per project per region

### Connected Sheets
- Included with Google Workspace (no additional charge)
- Standard BigQuery query costs apply for data refreshes

### Cost Optimization Strategies
1. **Use BI Engine** to reduce BigQuery compute costs for repetitive dashboard queries
2. **Use materialized views** with BI Engine for pre-joined flat tables
3. **Partition and cluster** tables that back dashboards for efficient BI Engine caching
4. **Set preferred tables** in BI Engine to prioritize high-visibility dashboards
5. **Use Looker PDTs** with appropriate refresh triggers to avoid redundant queries
6. **Use Looker caching** (datagroups) to control when queries are re-executed
7. **Use Connected Sheets** instead of data exports for ad-hoc analysis (avoids data duplication)

## Limitations & Quotas

### BI Engine Limitations
- Maximum **250 GiB** reservation per project per region
- **Wildcard tables** not supported
- **External tables** not supported
- **Row-level security** not supported
- **Non-SQL UDFs** not supported
- **JSON columns** not supported and not accelerated
- Queries with JOINs: ALL tables must be in preferred tables list
- Views cannot be added to preferred tables list (only base tables)
- Public datasets not supported via Console (must use API/DDL)
- Materialized views require both MV and base tables in preferred list

### Looker Limitations
- LookML requires developer knowledge
- PDT rebuild can consume significant database resources
- Looker (original) reports preview deprecated (ending June 2026)
- Signed embed requires backend implementation

### Looker Studio Limitations
- Limited governance (no central semantic model)
- Bookmark links not supported in embedded reports
- Embedded reports always show Data Studio watermark and full-screen option
- Data blending limited to 5 data sources per chart
- No built-in version control

### Connected Sheets Limitations
- Connected Sheets for Looker only available for Looker-hosted instances
- User email must match between Looker and Google Workspace accounts
- Extract size limited to 10,000 rows for direct extracts
- Cannot edit data (read-only)

## Security & Compliance

### Looker Security Model

| Layer | Mechanism |
|-------|-----------|
| **Authentication** | SAML, OIDC, OAuth, Google Auth, LDAP |
| **Authorization** | Roles, permissions, model sets, permission sets |
| **Data Governance** | LookML access grants, row-level security, user attributes |
| **Content Security** | Folder access levels (View, Edit, Manage) |
| **Network** | IP allowlisting, private connectivity, VPC peering |

### Embedding Security

| Method | Authentication | Security Level |
|--------|---------------|----------------|
| **Public embed** | None (anyone with URL) | Lowest -- no filtering, no expiry |
| **Private embed** | Looker login required | Medium -- Looker permissions enforced |
| **Signed embed (SSO)** | JWT token from your app | Highest -- user-specific, session-based |

### Data Access Control
- **Looker**: Model-level access grants, user attributes for row-level filtering, folder permissions
- **Looker Studio**: Google account-based sharing, Pro adds IAM
- **Connected Sheets**: Inherits BigQuery and Looker permissions
- **BI Engine**: Works with BigQuery column-level security and data masking

### Audit
- Looker System Activity tracks all user queries and content access
- Looker API usage logs
- BigQuery audit logs capture all queries regardless of BI tool
- BI Engine metrics available via Cloud Monitoring and INFORMATION_SCHEMA

## Operational Excellence & Reliability

### Dashboard Performance Optimization

1. **Pre-join and flatten** data using materialized views or PDTs
2. **Partition tables** by the most common date filter
3. **Cluster tables** by commonly filtered dimensions
4. **Use BI Engine** with preferred tables for high-priority dashboards
5. **Minimize JOINs** in dashboard queries (BI Engine works best with pre-joined data)
6. **Use approximate aggregation** functions where exact counts are not needed
7. **Implement caching** via Looker datagroups or Looker Studio data freshness settings

### Looker Operational Best Practices
- Use **Git version control** for all LookML changes
- Implement **development mode** for testing before deploying to production
- Monitor **PDT build status** via Admin panel
- Use **datagroups** to synchronize cache invalidation and PDT rebuilds
- Set up **content validation** to catch broken references

### Monitoring
- **BI Engine**: Monitor via Cloud Monitoring metrics and `INFORMATION_SCHEMA.BI_CAPACITIES` / `BI_CAPACITY_CHANGES`
- **Looker**: System Activity explores for query performance, usage patterns
- **BigQuery**: `INFORMATION_SCHEMA.JOBS` for query costs and performance
- Disable "Use cached results" when benchmarking BI Engine impact

## Best Practices

### Visualization Design
1. **Choose the right chart type** for the data story (time series -> line chart, comparison -> bar chart, composition -> pie/stacked bar)
2. **Limit dashboard tiles** to 10-15 for readability
3. **Use filters and parameters** instead of creating multiple similar dashboards
4. **Set default date ranges** appropriate to business cadence
5. **Use drill-downs** for progressive disclosure of detail
6. **Include context** -- titles, descriptions, benchmarks, and trend indicators

### Architecture Design
1. **Use Looker as the semantic layer** for enterprise-governed analytics
2. **Use Looker Studio** for lightweight, self-service reporting
3. **Use Connected Sheets** for analyst ad-hoc exploration
4. **Use BI Engine** for performance-critical dashboards
5. **Design star schema** or flat tables for optimal dashboard performance
6. **Implement materialized views** for commonly-joined data
7. **Use Looker PDTs** for complex transformations that feed dashboards

### Embedding Analytics
1. **Use signed embed** for production applications (most secure)
2. **Use private embed** for internal portals
3. **Avoid public embed** for sensitive data
4. **Consider Looker Studio embedding** for public-facing dashboards
5. **Test embedded performance** under load

### Data Governance
1. **Centralize metrics definitions** in LookML to ensure consistency
2. **Use Looker user attributes** for row-level security
3. **Control content access** via Looker folder permissions
4. **Audit query patterns** to identify unauthorized data access
5. **Use BigQuery column-level security** for sensitive columns accessed via any BI tool

## Alternatives & Comparison

| Feature | Looker | Looker Studio | Tableau | Power BI |
|---------|--------|---------------|---------|----------|
| **GCP Integration** | Native (Google Cloud core) | Native | Connector-based | Connector-based |
| **Semantic Layer** | LookML (strong) | None | Prep/calculations | Power Query/DAX |
| **BigQuery Optimization** | BI Engine, PDTs | BI Engine | BI Engine (via connector) | DirectQuery |
| **Embedding** | Full API, signed embed | iframe, oEmbed | Embedded analytics | Power BI Embedded |
| **Cost** | $$$$  (enterprise license) | Free / $ (Pro) | $$$$ | $$ |
| **Best for** | Governed enterprise BI | Self-service, public dashboards | Advanced analytics | Microsoft ecosystem |

### When to Use Each Google Tool

| Scenario | Recommended Tool |
|----------|-----------------|
| Enterprise-wide governed analytics | Looker |
| Quick ad-hoc reports from BigQuery | Looker Studio |
| Analyst needs BigQuery data in spreadsheet | Connected Sheets |
| Customer-facing embedded dashboards | Looker (signed embed) |
| Public data visualization | Looker Studio (embed) |
| Executive scorecards with fast refresh | Looker Studio + BI Engine |
| Data exploration by business users | Looker Explores |
| Complex data modeling and metrics | Looker (LookML) |

## Exam Tips & Pitfalls

1. **BI Engine is project + region specific**: A BI Engine reservation in `us-east1` does NOT accelerate queries in `us-west1`. Match your reservation to your dataset location.

2. **BI Engine preferred tables**: ALL tables in a JOIN must be preferred tables. If even one is not preferred, the entire query does NOT use BI Engine.

3. **BI Engine does not support**: Wildcard tables, external tables, row-level security, non-SQL UDFs, JSON columns. These are common exam distractors.

4. **Looker vs. Looker Studio**: If the exam asks about "governed analytics" or "semantic layer" or "LookML", the answer is Looker. If it asks about "self-service" or "free" or "800+ connectors", the answer is Looker Studio.

5. **Connected Sheets governance**: Connected Sheets does NOT export data out of BigQuery. It runs queries and displays results. This makes it suitable for governed ad-hoc analysis.

6. **PDT rebuild strategies**: Know `datagroup_trigger` (most flexible), `sql_trigger_value` (SQL-based trigger), `interval_trigger` (time-based), and `persist_for` (TTL-based). The exam may ask which strategy to use for specific refresh requirements.

7. **BI Engine + materialized views**: This is a powerful combination. Materialized views pre-join data, BI Engine caches it. Know this pattern for "improve dashboard performance" scenarios.

8. **Embedding options**: Public embed (no auth, anyone can see), Private embed (Looker login), Signed embed (SSO via JWT). The exam typically wants signed embed for customer-facing applications.

9. **Looker Studio is free**: Basic Looker Studio is free. Looker Studio Pro adds IAM, workspaces, and support. Know the difference.

10. **BI Engine reservation sizing**: Must estimate capacity needs. Over-provisioning wastes money; under-provisioning results in eviction. If exam asks about "dashboard performance degradation over time", consider BI Engine capacity.

11. **Data Studio is now Looker Studio**: The exam may use either name. They are the same product.

12. **Looker hosting options**: Looker (Google Cloud core) is managed in GCP. Looker (original) can be self-hosted or Looker-hosted. Connected Sheets for Looker requires Looker-hosted instances.

## References

- [Analyze Data with BI Engine and Looker](https://docs.cloud.google.com/bigquery/docs/looker)
- [Introduction to BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro)
- [BI Engine Preferred Tables](https://docs.cloud.google.com/bigquery/docs/bi-engine-preferred-tables)
- [Reserve BI Engine Capacity](https://docs.cloud.google.com/bigquery/docs/bi-engine-reserve-capacity)
- [Analyze Data with Looker Studio](https://docs.cloud.google.com/bigquery/docs/visualize-looker-studio)
- [Accelerate Looker Studio with BI Engine](https://docs.cloud.google.com/data-studio/accelerate-bigquery-data-with-bi-engine)
- [Connected Sheets for Looker](https://docs.cloud.google.com/looker/docs/connected-sheets)
- [Looker Derived Tables](https://docs.cloud.google.com/looker/docs/derived-tables)
- [Looker Security Best Practices for Embedded Analytics](https://docs.cloud.google.com/looker/docs/security-best-practices-embedded-analytics)
- [Embed a Looker Studio Report](https://docs.cloud.google.com/data-studio/embed-a-report)
- [Looker Studio Embed Integration](https://developers.google.com/looker-studio/integrate/embed)
- [Embed Looker Reports](https://docs.cloud.google.com/looker/docs/embed-reports)
- [Connecting Looker to BigQuery](https://docs.cloud.google.com/looker/docs/db-config-google-bigquery)
- [Caching and Datagroups](https://docs.cloud.google.com/looker/docs/caching-and-datagroups)

---

# 41. Feature Engineering on GCP

## Executive Summary

Feature engineering on GCP spans two primary surfaces: **BigQuery** for SQL-based feature transforms and **Vertex AI Feature Store** for managed feature management and online serving. BigQuery provides built-in preprocessing functions (TRANSFORM clause, ML.FEATURE_CROSS, ML.QUANTILE_BUCKETIZE, ML.BUCKETIZE, ML.POLYNOMIAL_EXPAND, etc.) that are automatically applied during prediction. Vertex AI Feature Store acts as a metadata layer over BigQuery, enabling low-latency online serving via Bigtable while using BigQuery as the offline store. Together, they form a complete feature pipeline from raw data to online/offline serving, critical for production ML systems.

## Architecture

### BigQuery Feature Transforms

BigQuery ML provides the **TRANSFORM clause** in CREATE MODEL statements. Features defined in the TRANSFORM clause are automatically applied during ML.PREDICT and ML.EVALUATE -- no manual reprocessing needed.

**Key preprocessing functions:**

| Function | Purpose |
|---|---|
| `ML.FEATURE_CROSS(STRUCT(...))` | Creates categorical feature crosses (up to degree 4, max 10 features) |
| `ML.QUANTILE_BUCKETIZE(expr, n) OVER()` | Splits numerical features into quantile-based buckets |
| `ML.BUCKETIZE(expr, split_points)` | Splits numerical features into custom buckets |
| `ML.POLYNOMIAL_EXPAND(STRUCT(...))` | Generates polynomial combinations (up to degree 4, max 10 features) |
| `ML.MIN_MAX_SCALER(expr) OVER()` | Min-max normalization |
| `ML.STANDARD_SCALER(expr) OVER()` | Z-score standardization |
| `ML.MAX_ABS_SCALER(expr) OVER()` | Scales by maximum absolute value |
| `ML.LABEL_ENCODER(expr) OVER()` | Encodes categorical labels as integers |
| `ML.ONE_HOT_ENCODER(expr) OVER()` | One-hot encoding for categorical features |

**Automatic preprocessing:** BigQuery ML also performs automatic preprocessing for model types like linear/logistic regression, boosted tree, DNN, and Wide-and-Deep -- handling NULL imputation, one-hot encoding of strings, and standardization of numerics.

### Vertex AI Feature Store Architecture

```
BigQuery (Offline Store)
    |
    v
Feature Groups --> Feature Registry --> Feature Views
    |                                        |
    v                                        v
Offline Serving                    Online Store (Bigtable)
(BigQuery queries,                       |
 point-in-time joins,                    v
 batch export)                   Online Serving API
                                 (low-latency lookups)
```

**Core resources:**

- **Feature Group**: Corresponds to a BigQuery source table or view containing feature data
- **Feature**: Individual feature column within a feature group
- **Feature View**: Logical collection materialized from BigQuery to Bigtable online store
- **Online Store**: Bigtable-backed storage for latest feature values
- **Feature Registry**: Central interface for recording and discovering feature data sources

### Feature Pipelines

Typical pipeline flow:

1. **Raw data** ingested to BigQuery
2. **SQL transforms** create feature tables (scheduled queries, Dataflow, Dataform)
3. **Feature groups** registered in Feature Registry
4. **Feature views** configured for online serving sync
5. **Periodic refresh** from BigQuery to Bigtable online store
6. **Online serving** via Feature Store API for real-time predictions

## Tradeoffs

| Dimension | BigQuery Transforms | Vertex AI Feature Store |
|---|---|---|
| **Latency** | Seconds (batch SQL) | Milliseconds (online serving) |
| **Data freshness** | Real-time (via SQL) | Depends on sync schedule |
| **Complexity** | SQL-only, simple | Requires setup of online store, feature views |
| **Cost** | BigQuery compute only | BigQuery + Bigtable + Feature Store |
| **Reusability** | Per-model transforms | Cross-team, cross-model feature sharing |
| **Historical data** | Full BigQuery history | BigQuery (offline), latest only (online) |

### Online vs. Offline Features

| Aspect | Offline Features | Online Features |
|---|---|---|
| **Use case** | Model training, batch prediction | Real-time prediction |
| **Storage** | BigQuery | Bigtable via Feature Store |
| **Latency** | Seconds to minutes | Single-digit milliseconds |
| **Data volume** | Full history, terabytes | Latest values, key-value lookups |
| **Freshness** | Historical point-in-time | Periodically synced from BigQuery |

### Feature Freshness

- Feature views in Vertex AI Feature Store are periodically refreshed from BigQuery
- Sync schedule is configurable (e.g., hourly, daily)
- Stale features can degrade model performance -- freshness requirements depend on the use case
- For near-real-time features, consider streaming pipelines (Dataflow) writing to BigQuery + frequent syncs

## Pricing & Cost Optimization

| Component | Pricing Model |
|---|---|
| **BigQuery ML transforms** | BigQuery compute (on-demand or slots) |
| **Feature Store online serving** | Bigtable node-hours + storage |
| **Feature Store (Legacy)** | Per-node-hour for online serving + storage per GB |
| **BigQuery storage** | Active/long-term storage rates |

**Cost optimization tips:**

- Use BigQuery TRANSFORM clause to avoid redundant preprocessing pipelines
- Use materialized views for frequently used feature queries
- Right-size Bigtable clusters for online serving workload
- Use Feature Store only for features that truly need low-latency online serving
- Leverage BigQuery's automatic preprocessing for simple transforms instead of writing custom ones
- Partition and cluster feature tables for efficient scans

## Limitations & Quotas

### BigQuery ML TRANSFORM

- Input columns must be SIMPLE types or ARRAY of SIMPLE types (no STRUCT)
- No aggregation functions inside TRANSFORM
- No UDFs inside TRANSFORM
- No subqueries inside TRANSFORM
- Label, data_split_col, kmeans_init_col, instance_weight_col must appear untransformed
- ML.FEATURE_CROSS: max 10 input features, degree range [2,4]
- ML.POLYNOMIAL_EXPAND: max 10 input features, degree range [1,4]

### Vertex AI Feature Store

- Feature data must reside in BigQuery
- Online store backed by Bigtable (optimized online serving is deprecated)
- Concurrent operations on corpora not supported
- Feature view refresh is asynchronous -- not real-time
- Feature Store (Legacy) is deprecated; migrate to new Feature Store

## Security & Compliance

- **IAM**: Fine-grained access control on Feature Store resources (feature groups, feature views, online stores)
- **Service agents**: Feature view-level service agents can be enabled for per-feature-view BigQuery access control
- **VPC Service Controls**: Supported for Feature Store
- **CMEK**: Supported for Feature Store data encryption
- **Audit logging**: Cloud Audit Logs for Feature Store API calls
- **Data residency**: BigQuery regional/multi-regional storage applies to offline store
- **Knowledge Catalog integration**: Feature metadata tracked for governance and discovery

## Operational Excellence & Reliability

- Feature views handle automatic sync and refresh from BigQuery
- Bigtable online serving provides high availability and horizontal scaling
- Monitor feature freshness via sync status and timestamps
- Use INFORMATION_SCHEMA to track feature metadata and lineage
- Implement feature validation pipelines (data quality checks before serving)
- Version feature tables using time-partitioning for point-in-time correctness

## Best Practices

1. **Use TRANSFORM clause** in BigQuery ML to co-locate preprocessing with model definition -- ensures consistency between training and serving
2. **Register features** in Feature Registry for discoverability and reuse across teams
3. **Design features for both training and serving** -- avoid training-serving skew by using the same transformation logic
4. **Use point-in-time joins** for training data to prevent data leakage
5. **Monitor feature distributions** over time to detect drift
6. **Start simple**: Use BigQuery automatic preprocessing before building custom transform pipelines
7. **Partition feature tables** by time for efficient point-in-time queries
8. **Use Feature Store for online serving** only when you need sub-second latency; batch features can stay in BigQuery
9. **Establish feature ownership** -- each feature group should have a clear owner team
10. **Document features** with descriptions and metadata in the Feature Registry

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **BigQuery ML TRANSFORM** | SQL-native, automatic during predict, no infra | Batch only, no online serving |
| **Vertex AI Feature Store** | Online serving, feature sharing, registry | Requires Bigtable, sync delay |
| **Feature Store (Legacy)** | Established, separate offline store | Deprecated, higher management overhead |
| **Custom Dataflow pipelines** | Full control, streaming | Complex to build and maintain |
| **Feast (open source)** | Portable, multi-cloud | Self-managed, no GCP integration |
| **Tecton** | Advanced feature platform | Third-party cost, vendor lock-in |

## Exam Tips & Pitfalls

1. **TRANSFORM clause is key**: Know that transforms defined in TRANSFORM are automatically applied during ML.PREDICT -- you do NOT need to manually preprocess prediction data
2. **Online vs. Offline**: Feature Store uses BigQuery as the offline store and Bigtable for online serving -- expect questions on when to use each
3. **Feature Store is a metadata layer**: The new Feature Store does NOT copy data to a separate offline store; it reads directly from BigQuery
4. **Feature freshness**: Feature views sync periodically, not in real-time -- understand the latency implications
5. **Legacy vs. New**: Vertex AI Feature Store (Legacy) is deprecated; the exam may test which to choose for new projects
6. **ML.FEATURE_CROSS**: Creates combinations of categorical features -- commonly tested
7. **Automatic preprocessing**: BigQuery ML auto-handles NULLs, one-hot encoding, and standardization for certain model types
8. **Point-in-time correctness**: Critical for training data -- using future feature values causes data leakage
9. **Training-serving skew**: A major MLOps concern -- TRANSFORM clause and Feature Store both help prevent this
10. **Cost awareness**: Online serving (Bigtable) costs significantly more than BigQuery offline storage

## References

- [Vertex AI Feature Store overview](https://docs.cloud.google.com/vertex-ai/docs/featurestore/latest/overview)
- [Feature Store concepts](https://docs.cloud.google.com/vertex-ai/docs/featurestore)
- [Online serving types](https://docs.cloud.google.com/vertex-ai/docs/featurestore/latest/online-serving-types)
- [BigQuery ML feature preprocessing overview](https://docs.cloud.google.com/bigquery/docs/preprocess-overview)
- [BigQuery ML manual preprocessing](https://docs.cloud.google.com/bigquery/docs/manual-preprocessing)
- [BigQuery ML automatic preprocessing](https://docs.cloud.google.com/bigquery/docs/auto-preprocessing)
- [CREATE MODEL TRANSFORM clause](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create#transform)
- [ML.FEATURE_CROSS function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-feature-cross)
- [ML.QUANTILE_BUCKETIZE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-quantile-bucketize)
- [ML.BUCKETIZE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-bucketize)
- [ML.POLYNOMIAL_EXPAND function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-polynomial-expand)
- [BigQuery ML TRANSFORM tutorial](https://docs.cloud.google.com/bigquery/docs/bigqueryml-transform)

---

# 42. Training Machine Learning Models on GCP

## Executive Summary

GCP offers multiple training approaches across the ML expertise spectrum: **AutoML** (no-code), **BigQuery ML** (SQL-based), **Vertex AI Serverless Training** (custom code, managed infra), **Vertex AI Training Clusters** (reserved high-performance compute), and **Ray on Vertex AI** (distributed computing framework). Each approach differs in expertise required, control, scalability, and cost. The exam tests your ability to choose the right training method based on the scenario's constraints -- team expertise, data size, model complexity, and latency requirements.

## Architecture

### Training Methods Comparison

| Method | Expertise | Code Required | Control | Infra Management | Best For |
|---|---|---|---|---|---|
| **AutoML** | None | No (codeless) | Limited | Fully managed | Prototyping, teams without ML expertise |
| **BigQuery ML** | SQL | SQL only | Limited | Fully managed | SQL-centric teams, tabular data |
| **Serverless Training** | High | Python/custom | Full | Google-managed provisioning | Experimentation, custom models |
| **Training Clusters** | High | Python/custom | Maximum | Reserved resources | Large-scale, mission-critical training |
| **Ray on Vertex AI** | Moderate | Python/Ray | Significant | Managed Ray clusters | Distributed workloads, Ray ecosystem |

### BigQuery ML Training

```sql
CREATE OR REPLACE MODEL `project.dataset.model_name`
OPTIONS(
  model_type = 'BOOSTED_TREE_CLASSIFIER',
  input_label_cols = ['label'],
  data_split_method = 'AUTO_SPLIT',
  num_trials = 20,          -- hyperparameter tuning
  max_parallel_trials = 5
) AS
SELECT * FROM `project.dataset.training_data`
```

**Key characteristics:**
- Training happens inside BigQuery using BigQuery compute
- No data movement required -- data stays in BigQuery
- Fast iteration with SQL
- Supports hyperparameter tuning via `NUM_TRIALS`
- Automatic data splitting (train/eval/test)

### Vertex AI Custom Training Architecture

```
Training Code (Container)
    |
    v
CustomJob / TrainingPipeline / HyperparameterTuningJob
    |
    v
Worker Pool Specs:
  [0] Primary/Chief (required, replica_count=1)
  [1] Workers (optional)
  [2] Parameter Servers / Reduction Server (optional)
  [3] Evaluators (optional)
    |
    v
Compute Engine VMs (with optional GPUs/TPUs)
    |
    v
Model artifacts --> Cloud Storage --> Model Registry
```

### Distributed Training

Vertex AI supports distributed training via **worker pools**:

| Worker Pool | Position | Role |
|---|---|---|
| `workerPoolSpecs[0]` | Primary/Chief | Coordinates all replicas (required, count=1) |
| `workerPoolSpecs[1]` | Workers | Training replicas |
| `workerPoolSpecs[2]` | Parameter Servers / Reduction Server | Parameter distribution |
| `workerPoolSpecs[3]` | Evaluators | Model evaluation during training |

**TF_CONFIG environment variable** is automatically set by Vertex AI for distributed TensorFlow training, containing cluster topology and task assignments. Use `tf.distribute.Strategy` (e.g., `MultiWorkerMirroredStrategy`, `ParameterServerStrategy`) rather than parsing TF_CONFIG directly.

### Hyperparameter Tuning

```
StudySpec:
  metrics:
    - metricId: "accuracy"
      goal: MAXIMIZE
  parameters:
    - parameterId: "learning_rate"
      doubleValueSpec: {min: 0.001, max: 0.1}
      scaleType: UNIT_LOG_SCALE
    - parameterId: "batch_size"
      discreteValueSpec: {values: [32, 64, 128, 256]}

HyperparameterTuningJob:
  maxTrialCount: 50
  parallelTrialCount: 5
  searchAlgorithm: ALGORITHM_UNSPECIFIED (Bayesian default)
```

**Search algorithms:**
- **Bayesian optimization** (default): Smart search, learns from previous trials
- **Grid search**: Exhaustive, good for small parameter spaces
- **Random search**: Random sampling, good baseline

**Parameter types:**
- `doubleValueSpec`: Continuous floating-point
- `integerValueSpec`: Integer values
- `categoricalValueSpec`: Categorical choices
- `discreteValueSpec`: Discrete numeric values

**Scale types:** `UNIT_LINEAR_SCALE`, `UNIT_LOG_SCALE`, `UNIT_REVERSE_LOG_SCALE`

## Tradeoffs

| Dimension | AutoML | BigQuery ML | Custom Training |
|---|---|---|---|
| **Time to first model** | Hours | Minutes | Days/weeks |
| **Model quality ceiling** | Good | Moderate-Good | Best (unlimited) |
| **Data size limits** | Yes (varies) | Yes (quotas) | No |
| **Hyperparameter tuning** | Automatic | Supported (NUM_TRIALS) | Full control |
| **GPU/TPU support** | Managed | N/A | Full control |
| **Export/portability** | Limited | Export to GCS (TF, XGBoost) | Full control |
| **Cost** | Higher per hour | Cheapest (BigQuery slots) | Variable |
| **Distributed training** | Managed | N/A | Full control |

## Pricing & Cost Optimization

### BigQuery ML
- Uses BigQuery compute pricing (on-demand or editions/slots)
- No separate ML training charges
- Dry run available to estimate data processed

### AutoML
- Charged per node-hour of training
- Budget for training hours is configurable
- Early stopping available to reduce cost

### Vertex AI Custom Training
- Charged per machine-hour (VM type + accelerators)
- Serverless: pay only during job execution
- Training clusters: pay for reserved capacity (guaranteed availability)

**Cost optimization strategies:**
1. Start with AutoML/BQML for baseline, then invest in custom training
2. Use preemptible/spot VMs for training (70% cheaper, may be interrupted)
3. Right-size machine types -- start small, scale up as needed
4. Use early stopping to avoid wasted training epochs
5. Set parallel trial limits in hyperparameter tuning to control costs
6. Use Reduction Server for large distributed jobs (reduces network overhead)
7. Export BigQuery ML models instead of retraining in Vertex AI when possible

## Limitations & Quotas

### BigQuery ML
- Model types limited to built-in algorithms + imported models + remote models
- Data size quotas per project
- Limited control over training infrastructure
- No GPU/TPU support for built-in models

### AutoML
- Predefined objectives only (classification, regression, forecasting, etc.)
- Cannot modify hyperparameter values manually
- Data size limitations vary by data type
- Training budget specified in node-hours

### Vertex AI Custom Training
- Max 4 worker pools per job
- Primary replica count must be 1
- Region-specific GPU/TPU availability
- Serverless training subject to quota limits
- Training clusters require capacity reservation

### Hyperparameter Tuning
- Max trials and parallel trials configurable
- Each trial runs a full training job (cost multiplier)
- Bayesian optimization works best with sequential trials (fewer parallel)
- Use `cloudml-hypertune` Python package to report metrics

## Security & Compliance

- **VPC peering**: Custom training jobs can run within a VPC for network isolation
- **CMEK**: Training data and model artifacts encrypted with customer-managed keys
- **Service accounts**: Custom service accounts for training jobs
- **IAM roles**: `roles/aiplatform.user` for training job submission
- **Private endpoints**: Training within private network (no public IP)
- **Audit logging**: Cloud Audit Logs for all training operations
- **Data residency**: Training jobs run in specified regions

## Operational Excellence & Reliability

- **Training pipelines**: Use Vertex AI Pipelines (Kubeflow) for reproducible training workflows
- **Experiment tracking**: Vertex AI Experiments tracks metrics, parameters, and artifacts
- **Model Registry**: Automatically registers trained models with versioning
- **Checkpointing**: Save model checkpoints to GCS for fault tolerance
- **Tensorboard**: Vertex AI Tensorboard for training visualization
- **Monitoring**: Cloud Monitoring for training job metrics (GPU utilization, etc.)
- **Retry policy**: Configure retries for transient failures in training jobs

## Best Practices

1. **Choose the simplest approach that meets requirements** -- start with AutoML or BQML before custom training
2. **Always set a data split** -- use train/eval/test splits to avoid overfitting
3. **Use TRANSFORM clause in BigQuery ML** for reproducible feature engineering
4. **Leverage hyperparameter tuning** -- even a few trials can significantly improve model quality
5. **Use distributed training** for large datasets/models -- configure worker pools appropriately
6. **Store training artifacts in GCS** -- model checkpoints, logs, TensorBoard data
7. **Use prebuilt containers** when possible -- TensorFlow, PyTorch, XGBoost, scikit-learn
8. **Version everything** -- data, code, hyperparameters, model artifacts
9. **Set training budgets** -- use max_trial_count and training hour budgets to control costs
10. **Monitor GPU utilization** -- ensure you're actually using the GPU; otherwise, use CPU-only machines

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **AutoML** | Zero code, fast prototyping | Limited model types, higher cost |
| **BigQuery ML** | SQL-native, no data movement | Limited model types, no GPU |
| **Vertex AI Serverless** | Full control, pay-per-use | Provisioning time, no guaranteed capacity |
| **Vertex AI Training Clusters** | Reserved capacity, fastest start | Higher cost (reserved), requires planning |
| **Ray on Vertex AI** | Ray ecosystem, distributed | Learning curve for Ray |
| **Dataproc + Spark ML** | Spark ecosystem, large data | Cluster management overhead |
| **AI Platform Training (Legacy)** | Established | Migrating to Vertex AI |

## Exam Tips & Pitfalls

1. **Know when to choose each training method**: AutoML = no ML expertise; BQML = SQL teams; Custom = full control needed
2. **Distributed training worker pools**: memorize the 4 pool positions (Primary, Workers, Parameter Servers, Evaluators)
3. **TF_CONFIG**: Automatically set by Vertex AI for distributed TensorFlow -- do NOT parse it directly; use `tf.distribute.Strategy`
4. **Hyperparameter tuning is Bayesian by default**: Learns from previous trials; fewer parallel trials = better optimization
5. **BigQuery ML can do hyperparameter tuning**: Use `NUM_TRIALS` option in CREATE MODEL
6. **Training clusters vs. serverless**: Clusters = guaranteed capacity for critical jobs; Serverless = experimentation
7. **AutoML cannot be manually tuned**: If the exam says "tune hyperparameters manually," AutoML is NOT the answer
8. **Data splitting matters**: BigQuery ML uses DATA_SPLIT_METHOD (AUTO_SPLIT, RANDOM, CUSTOM, SEQ, NO_SPLIT)
9. **cloudml-hypertune package**: Required to report metrics from training code to hyperparameter tuning service
10. **Model export**: BigQuery ML models can be exported to GCS (TF SavedModel, XGBoost booster) for deployment elsewhere
11. **Reduction Server**: Optimizes gradient communication in distributed training -- reduces network bandwidth
12. **Training pipelines vs. training jobs**: Pipelines = full workflow (data prep + training + evaluation + deployment); Jobs = just training

## References

- [Training methods overview](https://docs.cloud.google.com/vertex-ai/docs/start/training-methods)
- [Vertex AI custom training overview](https://docs.cloud.google.com/vertex-ai/docs/training/overview)
- [Distributed training](https://docs.cloud.google.com/vertex-ai/docs/training/distributed-training)
- [Hyperparameter tuning overview](https://docs.cloud.google.com/vertex-ai/docs/training/hyperparameter-tuning-overview)
- [Using hyperparameter tuning](https://docs.cloud.google.com/vertex-ai/docs/training/using-hyperparameter-tuning)
- [Vertex AI training clusters](https://docs.cloud.google.com/vertex-ai/docs/training/training-clusters/overview)
- [Ray on Vertex AI](https://docs.cloud.google.com/vertex-ai/docs/open-source/ray-on-vertex-ai/overview)
- [BigQuery ML introduction](https://docs.cloud.google.com/bigquery/docs/bqml-introduction)
- [BigQuery ML hyperparameter tuning](https://docs.cloud.google.com/bigquery/docs/hp-tuning-overview)
- [Configure compute for training](https://docs.cloud.google.com/vertex-ai/docs/training/configure-compute)
- [End-to-end ML model journeys](https://docs.cloud.google.com/bigquery/docs/e2e-journey)

---

# 43. Serving Machine Learning Models on GCP

## Executive Summary

GCP provides multiple model serving options: **Vertex AI Endpoints** for online predictions (real-time, low-latency), **Vertex AI Batch Prediction** for asynchronous bulk inference, and **BigQuery ML PREDICT** for SQL-based inference on data already in BigQuery. Vertex AI supports traffic splitting for A/B testing, autoscaling, model versioning via Model Registry, private endpoints, and model co-hosting for cost efficiency. The serving strategy depends on latency requirements, data location, traffic patterns, and cost constraints.

## Architecture

### Vertex AI Online Prediction

```
Client Request
    |
    v
Vertex AI Endpoint (public, private, or PSC)
    |
    v
Traffic Split (e.g., 80% Model A, 20% Model B)
    |                           |
    v                           v
DeployedModel A            DeployedModel B
(n1-standard-4, GPU)       (n1-standard-8)
    |                           |
    v                           v
Autoscaler (min/max replicas)
    |
    v
Prediction Response
```

**Endpoint types:**
- **Shared public endpoint**: Default, shared IP address across models
- **Dedicated public endpoint**: Dedicated DNS, better isolation
- **Private Service Connect endpoint**: Private network, no public IP

### Vertex AI Batch Prediction

```
BatchPredictionJob
    |
    v
Model (from Model Registry, not deployed to endpoint)
    |
    v
Input Data (BigQuery table or GCS files)
    |
    v
Processing (managed compute, auto-scaled)
    |
    v
Output (BigQuery table or GCS files)
```

No endpoint deployment required -- requests go directly to the Model resource.

### BigQuery ML PREDICT

```sql
SELECT *
FROM ML.PREDICT(
  MODEL `project.dataset.model_name`,
  (SELECT * FROM `project.dataset.input_table`)
)
```

- Inference runs inside BigQuery compute
- No separate serving infrastructure
- Supports trained models, imported models (TF, ONNX, XGBoost, TFLite), and remote models (Vertex AI endpoints)

### Model Registry & Versioning

```
Model Registry
    |
    +-- Model "fraud_detector"
    |       +-- Version 1 (alias: "champion")
    |       +-- Version 2 (alias: "challenger")
    |       +-- Version 3
    |
    +-- Model "recommender"
            +-- Version 1
```

- Models are organized by name and version
- Aliases (e.g., "champion", "challenger") point to specific versions
- Deploy any version to any endpoint
- Compare versions using Vertex AI Model Evaluation

### A/B Testing via Traffic Splitting

```python
# Deploy model A with 80% traffic
endpoint.deploy(model_a, traffic_percentage=80, ...)

# Deploy model B with 20% traffic
endpoint.deploy(model_b, traffic_percentage=20, ...)
```

Traffic split is specified per DeployedModel on the endpoint. All percentages must sum to 100%. Use this pattern for:
- Canary deployments (90/10 split)
- A/B testing (50/50 split)
- Gradual rollouts (incrementally shift traffic)

### Rolling Deployments

Replace a deployed model with a new version while reusing compute resources. The new model replaces the old one in-place without changing the endpoint URL or traffic split configuration.

## Tradeoffs

| Dimension | Online Prediction | Batch Prediction | BigQuery ML PREDICT |
|---|---|---|---|
| **Latency** | Milliseconds | Minutes to hours | Seconds |
| **Throughput** | Per-request | Bulk processing | Full table scans |
| **Infrastructure** | Always-on endpoint | On-demand compute | BigQuery slots |
| **Cost model** | Per node-hour (always on) | Per job | BigQuery compute |
| **Data location** | Any (via API) | GCS or BigQuery | BigQuery only |
| **Scaling** | Autoscaling | Auto-managed | BigQuery auto-scaling |
| **Model types** | Any | Custom, AutoML | BQML, imported, remote |

### When to Use Each

- **Online prediction**: Real-time applications, user-facing features, sub-second latency requirements
- **Batch prediction**: Periodic scoring of large datasets, recommendations, reports
- **BigQuery ML PREDICT**: Data already in BigQuery, analyst-driven workflows, SQL-native teams

## Pricing & Cost Optimization

### Online Prediction (Vertex AI Endpoints)
- Charged per **node-hour** (machine type + accelerators)
- Minimum nodes are always running (minimum cost floor)
- Autoscaling adds/removes nodes based on traffic
- GPUs significantly increase cost

### Batch Prediction
- Charged per **machine-hour** during job execution
- No idle cost -- pay only when job runs
- Can use lower-cost machine types for batch workloads

### BigQuery ML PREDICT
- Standard BigQuery compute pricing
- On-demand: bytes scanned
- Editions: slot-hours consumed

**Cost optimization strategies:**

1. **Scale to Zero (Preview)**: Set `min_replica_count=0` to scale down when idle (dedicated endpoints only, single model)
2. **Model co-hosting**: Deploy multiple models to a shared `DeploymentResourcePool` to share VMs
3. **Right-size machines**: Start with smaller machine types; monitor GPU utilization
4. **Use batch prediction** instead of online when real-time is not needed
5. **Autoscaling**: Set appropriate min/max replica counts
6. **BigQuery ML PREDICT for SQL workloads**: No serving infrastructure cost
7. **Shared endpoints**: Use shared (not dedicated) endpoints when isolation is not required
8. **Idle timeout (Scale to Zero)**: Configure `idle_scaledown_period` for intermittent workloads

### Scale to Zero Details (Preview)
- Set `min_replica_count=0` in DedicatedResources
- `min_scaleup_period`: Buffer before scale-to-zero evaluation (default 1 hour, min 5 min, max 8 hours)
- `idle_scaledown_period`: Duration of no traffic before scaling to zero (default 1 hour)
- First request after scale-down returns HTTP 429 (client must retry)
- Models scaled to zero for >30 days are automatically undeployed
- Not compatible with shared public endpoints or multi-host GPU/TPU

## Limitations & Quotas

### Vertex AI Online Prediction
- Max models per endpoint varies by configuration
- Autoscaling has min and max replica bounds
- Scale to Zero: single model per endpoint only
- Private endpoints require VPC peering or PSC setup
- Co-hosted models share resources -- performance interference possible

### Vertex AI Batch Prediction
- Input must be in GCS or BigQuery
- Output to GCS or BigQuery
- Asynchronous -- no real-time response
- Job-level quotas per project per region

### BigQuery ML PREDICT
- TRANSFORM clause transformations are auto-applied (cannot be overridden)
- Remote models require CLOUD_RESOURCE connection with Vertex AI User role
- BigQuery ML quotas apply per project
- KEEP_ORIGINAL_COLUMNS only applies to PCA models
- TRIAL_ID can specify which hyperparameter tuning trial to use

## Security & Compliance

- **IAM**: `roles/aiplatform.user` for predictions; endpoint-level permissions
- **VPC Service Controls**: Supported for endpoints
- **Private endpoints**: No public IP; use PSC or VPC peering
- **CMEK**: Model artifacts and prediction data encrypted with customer keys
- **Authentication**: All prediction requests require IAM authentication (service account or user)
- **Network isolation**: Private Service Connect endpoints for most restrictive environments
- **Audit logging**: Prediction requests logged in Cloud Audit Logs
- **Custom service accounts**: Specify per-deployment for least-privilege access

## Operational Excellence & Reliability

- **Autoscaling**: Automatically scales based on CPU/GPU utilization or request rate
- **Health checks**: Vertex AI monitors model container health
- **Canary deployments**: Use traffic splits to test new models before full rollout
- **Model monitoring**: Detect prediction drift, training-serving skew, feature attribution
- **Logging**: Prediction request/response logging (configurable)
- **Local testing**: Use `LocalModel` and `LocalEndpoint` with Vertex AI SDK for Python
- **Rollback**: Change traffic split back to previous model version if issues detected
- **Multi-region**: Deploy endpoints in multiple regions for redundancy

## Best Practices

1. **Use Model Registry** for all models -- enables versioning, aliases, and centralized management
2. **Test locally first** using `LocalModel`/`LocalEndpoint` before deploying to cloud endpoint
3. **Implement gradual rollouts** -- never deploy 100% traffic to a new model immediately
4. **Set appropriate autoscaling** -- min replicas for baseline traffic, max for peak
5. **Monitor prediction latency and errors** -- set up alerts for degradation
6. **Use batch prediction for large-scale scoring** -- much cheaper than online for bulk data
7. **Use BigQuery ML PREDICT when data is in BigQuery** -- avoid unnecessary data movement
8. **Enable prediction logging** for debugging and compliance
9. **Use private endpoints** for sensitive workloads
10. **Co-host sparse-traffic models** in shared deployment resource pools to reduce cost

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **Vertex AI Online Prediction** | Low latency, autoscaling, A/B testing | Always-on cost |
| **Vertex AI Batch Prediction** | Cost-effective bulk scoring | No real-time |
| **BigQuery ML PREDICT** | SQL-native, no infra | Seconds latency, BigQuery only |
| **Cloud Run** | Serverless, container-based | Manual model management |
| **GKE + KServe** | Maximum control, Kubernetes-native | Operational complexity |
| **TensorFlow Serving on GKE** | Open-source, customizable | Self-managed infrastructure |
| **Remote models in BigQuery ML** | SQL interface to Vertex AI endpoints | Added latency, connection setup |

## Exam Tips & Pitfalls

1. **Online vs. Batch**: Online = endpoint deployment required; Batch = no endpoint needed (BatchPredictionJob goes directly to Model)
2. **Traffic splitting**: All percentages must sum to 100%; temporary ID "0" represents the model being deployed
3. **Model Registry versions**: Models have versions with IDs, aliases, and metadata -- know how to reference them
4. **BigQuery ML PREDICT auto-applies TRANSFORM**: If the model was created with TRANSFORM, you only pass raw input columns to ML.PREDICT
5. **Remote models**: BigQuery ML can reference Vertex AI endpoints as remote models -- the CREATE MODEL uses REMOTE WITH CONNECTION clause
6. **Scale to Zero**: Only works with dedicated endpoints, single model, and returns 429 on first request after idle
7. **Co-hosting**: Multiple models share VMs via DeploymentResourcePool -- saves cost but creates resource contention
8. **Prebuilt vs. custom containers**: Use prebuilt serving containers (TF Serving, NVIDIA Triton) when possible
9. **Private endpoints**: Required for compliance scenarios (HIPAA, FedRAMP) -- use PSC or VPC peering
10. **Rolling deployment**: Replaces a model in-place, reusing compute -- different from traffic-split gradual migration
11. **Prediction types matter**: know that THRESHOLD parameter in ML.PREDICT sets the binary classification cutoff (default 0.5)

## References

- [Vertex AI Prediction overview](https://docs.cloud.google.com/vertex-ai/docs/predictions/overview)
- [Get online predictions](https://docs.cloud.google.com/vertex-ai/docs/predictions/get-online-predictions)
- [Get batch predictions](https://docs.cloud.google.com/vertex-ai/docs/predictions/get-batch-predictions)
- [Deploy model to endpoint](https://docs.cloud.google.com/vertex-ai/docs/general/deployment)
- [Model Registry & versioning](https://docs.cloud.google.com/vertex-ai/docs/model-registry/introduction)
- [Model co-hosting](https://docs.cloud.google.com/vertex-ai/docs/predictions/model-co-hosting)
- [Rolling deployment](https://docs.cloud.google.com/vertex-ai/docs/predictions/rolling-deployment)
- [Autoscaling](https://docs.cloud.google.com/vertex-ai/docs/predictions/autoscaling)
- [Configure compute for prediction](https://docs.cloud.google.com/vertex-ai/docs/predictions/configure-compute)
- [BigQuery ML.PREDICT syntax](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
- [BigQuery ML inference overview](https://docs.cloud.google.com/bigquery/docs/inference-overview)
- [Private Service Connect endpoints](https://docs.cloud.google.com/vertex-ai/docs/predictions/private-service-connect)
- [Deploy model via console](https://docs.cloud.google.com/vertex-ai/docs/predictions/deploy-model-console)

---

# 44. BigQuery ML

## Executive Summary

BigQuery ML enables data analysts and data scientists to build, train, evaluate, and deploy machine learning models directly within BigQuery using SQL. It eliminates the need to move data to a separate ML framework, supports a wide range of model types (from linear regression to deep neural networks, time series, and remote LLMs), and integrates with Vertex AI for model registration and serving. The TRANSFORM clause ensures consistent feature engineering between training and prediction. BigQuery ML is a high-frequency topic on the Professional Data Engineer exam.

## Architecture

### BigQuery ML Workflow

```
1. CREATE MODEL (train)
    |
    v
2. ML.EVALUATE (evaluate)
    |
    v
3. ML.PREDICT (predict/infer)
    |
    v
4. EXPORT MODEL (optional: export to GCS)
    |
    v
5. Register in Vertex AI Model Registry (optional)
```

### Supported Model Types

#### Internally Trained Models (Built-in)

| Category | Model Type | model_type Value | Use Case |
|---|---|---|---|
| **Supervised** | Linear Regression | `LINEAR_REG` | Predict numerical values |
| | Logistic Regression | `LOGISTIC_REG` | Binary/multi-class classification (up to 50 classes) |
| | Boosted Trees (XGBoost) | `BOOSTED_TREE_CLASSIFIER` / `BOOSTED_TREE_REGRESSOR` | Classification/regression with tree ensembles |
| | Random Forest | `RANDOM_FOREST_CLASSIFIER` / `RANDOM_FOREST_REGRESSOR` | Classification/regression with random forests |
| | DNN | `DNN_CLASSIFIER` / `DNN_REGRESSOR` | Deep neural network classification/regression |
| | Wide & Deep | `WIDE_AND_DEEP_CLASSIFIER` / `WIDE_AND_DEEP_REGRESSOR` | Combines memorization (wide) and generalization (deep) |
| | AutoML Tables | `AUTOML_CLASSIFIER` / `AUTOML_REGRESSOR` | Automated ML (runs in Vertex AI) |
| **Unsupervised** | K-means | `KMEANS` | Clustering/segmentation |
| | Matrix Factorization | `MATRIX_FACTORIZATION` | Recommendations |
| | PCA | `PCA` | Dimensionality reduction |
| | Autoencoder | `AUTOENCODER` | Anomaly detection, embeddings |
| **Time Series** | ARIMA_PLUS | `ARIMA_PLUS` | Forecasting, anomaly detection |
| | ARIMA_PLUS_XREG | `ARIMA_PLUS_XREG` | Multivariate time series forecasting |
| **Other** | Contribution Analysis | `CONTRIBUTION_ANALYSIS` | Dimensional impact analysis |
| | Transform-only | `TRANSFORM_ONLY` | Feature transformation artifact |

#### Imported Models

| Format | Description |
|---|---|
| TensorFlow | TF SavedModel format |
| TensorFlow Lite | TFLite models |
| ONNX | Models from PyTorch, scikit-learn, etc. |
| XGBoost | XGBoost booster format |

#### Remote Models

Remote models reference external endpoints:
- **Google models in Vertex AI**: Gemini, text-embedding, PaLM, etc.
- **Hosted models in Vertex AI**: Custom models deployed to Vertex AI endpoints
- **Cloud AI services**: Cloud Vision, Cloud NLP, Cloud Translation, etc.

```sql
-- Remote model pointing to a Vertex AI endpoint
CREATE OR REPLACE MODEL `project.dataset.my_remote_model`
INPUT (text STRING)
OUTPUT (scores ARRAY<FLOAT64>)
REMOTE WITH CONNECTION `project.region.connection_name`
OPTIONS(
  ENDPOINT = 'https://us-central1-aiplatform.googleapis.com/v1/projects/PROJECT/locations/us-central1/endpoints/ENDPOINT_ID'
)
```

### CREATE MODEL Syntax

```sql
CREATE [OR REPLACE] MODEL [IF NOT EXISTS] `project.dataset.model_name`
[TRANSFORM (transform_clause)]
[INPUT (input_clause)]
[OUTPUT (output_clause)]
[REMOTE WITH CONNECTION `connection_name`]
OPTIONS(
  model_type = 'MODEL_TYPE',
  input_label_cols = ['label_column'],
  -- Training options
  data_split_method = 'AUTO_SPLIT',
  data_split_eval_fraction = 0.2,
  max_iterations = 20,
  learn_rate = 0.1,
  -- Hyperparameter tuning
  num_trials = 20,
  max_parallel_trials = 5,
  hparam_tuning_objectives = ['roc_auc'],
  -- ... many more options per model type
) AS
SELECT * FROM training_data
```

### TRANSFORM Clause (Critical for Exam)

```sql
CREATE OR REPLACE MODEL `project.dataset.mymodel`
TRANSFORM(
  ML.FEATURE_CROSS(STRUCT(f1, f2)) AS cross_f,
  ML.QUANTILE_BUCKETIZE(f3) OVER() AS buckets,
  ML.STANDARD_SCALER(f4) OVER() AS scaled_f4,
  label_col
)
OPTIONS(model_type='linear_reg', input_label_cols=['label_col'])
AS SELECT * FROM t
```

**Key TRANSFORM rules:**
- Only output columns from TRANSFORM are used in training
- During ML.PREDICT, only raw input columns are needed -- transforms are auto-applied
- Statistics (e.g., quantile boundaries, mean/stdev) are stored with the model
- Label column must appear untransformed
- data_split_col must appear untransformed
- No aggregation functions, UDFs, or subqueries allowed inside TRANSFORM

### ML.PREDICT Function

```sql
SELECT *
FROM ML.PREDICT(
  MODEL `project.dataset.model_name`,
  (SELECT f1, f2, f3 FROM input_data),
  STRUCT(
    0.7 AS threshold,              -- Binary classification cutoff
    FALSE AS keep_original_columns, -- PCA only
    2 AS trial_id                   -- Use specific HP tuning trial
  )
)
```

### ML.EVALUATE Function

```sql
-- Auto-evaluation (uses data split from training)
SELECT * FROM ML.EVALUATE(MODEL `project.dataset.model_name`)

-- Evaluate on custom dataset
SELECT * FROM ML.EVALUATE(
  MODEL `project.dataset.model_name`,
  (SELECT * FROM test_data),
  STRUCT(0.5 AS threshold)
)
```

### Automatic Evaluation During CREATE MODEL

| Model Type | Evaluation Data |
|---|---|
| K-means, PCA, Autoencoder, ARIMA_PLUS | Entire input dataset |
| Linear/logistic regression, boosted tree, DNN, etc. | Reserved eval dataset (DATA_SPLIT_METHOD) |
| AutoML Tables | Vertex AI managed split |

## Tradeoffs

| Advantage | Limitation |
|---|---|
| SQL-native -- no Python/Java needed | Limited to supported model types |
| Data stays in BigQuery -- no data movement | No GPU/TPU for built-in models |
| Fast iteration -- CREATE MODEL in minutes | Less control than custom training |
| Automatic preprocessing | Data size quotas per project |
| Integrated hyperparameter tuning | HP tuning less sophisticated than Vertex AI |
| TRANSFORM ensures training-serving consistency | No streaming inference |
| Can import TF/ONNX/XGBoost models | Imported models have format constraints |
| Remote models access Vertex AI LLMs via SQL | Remote models add latency + connection setup |

## Pricing & Cost Optimization

| Operation | Pricing |
|---|---|
| **CREATE MODEL (built-in)** | BigQuery compute pricing (on-demand or editions) |
| **CREATE MODEL (AutoML)** | Vertex AI training pricing |
| **ML.PREDICT / ML.EVALUATE** | BigQuery compute pricing |
| **Remote model inference** | BigQuery compute + Vertex AI inference |
| **EXPORT MODEL** | BigQuery compute + GCS storage |
| **Storage** | Standard BigQuery storage rates |

**Cost optimization:**
1. Use `dry_run` to estimate CREATE MODEL data processing
2. Use `DATA_SPLIT_METHOD = 'NO_SPLIT'` for production retraining (train on all data)
3. Limit `NUM_TRIALS` for hyperparameter tuning
4. Use `MAX_ITERATIONS` to cap training time
5. Use on-demand pricing for experimentation, editions for production
6. Clean up unused models to avoid storage costs

## Limitations & Quotas

- BigQuery ML enforces quotas on a per-project basis
- Model names must be unique per dataset (same naming rules as tables)
- Model name max 1,024 characters, alphanumeric and underscores
- Labels can have up to 50 unique values for logistic regression
- ARIMA is deprecated -- use ARIMA_PLUS
- No model weights function for Boosted Tree, Random Forest, DNN, Wide-and-Deep, AutoML
- AutoML models cannot be exported to see weights
- Standard editions do not support vector index with VECTOR_SEARCH

## Security & Compliance

- **IAM**: BigQuery dataset-level permissions control model access
- **CMEK**: Models encrypted with customer-managed keys
- **VPC Service Controls**: BigQuery supports VPC-SC perimeters
- **Audit logging**: All model operations logged
- **Data governance**: Models governed by same policies as BigQuery tables
- **Remote model connections**: CLOUD_RESOURCE connection requires Vertex AI User role on service account

## Operational Excellence & Reliability

- **ML.TRAINING_INFO**: View training loss curve and metrics per iteration
- **ML.FEATURE_INFO**: Inspect feature statistics and importance
- **ML.TRIAL_INFO**: Compare hyperparameter tuning trials
- **ML.WEIGHTS / ML.CENTROIDS**: Inspect model internals
- **EXPORT MODEL**: Export to GCS for deployment outside BigQuery
- **Model Registry integration**: Register BigQuery ML models in Vertex AI Model Registry
- **Scheduled queries**: Automate periodic model retraining

## Best Practices

1. **Always use TRANSFORM** for feature engineering -- ensures consistency between training and prediction
2. **Start with linear/logistic regression** as baselines before trying complex models
3. **Use AUTO_SPLIT** for initial experiments; switch to CUSTOM split for production
4. **Enable hyperparameter tuning** with NUM_TRIALS for better model quality
5. **Check ML.EVALUATE** before deploying any model
6. **Use ML.EXPLAIN_PREDICT** for model interpretability (supported for select model types)
7. **Export models** to Vertex AI Model Registry for production serving
8. **Use remote models** to access LLMs (Gemini) and embedding models via SQL
9. **Monitor ML.TRAINING_INFO** to detect convergence issues
10. **Version models** by including timestamps or version numbers in model names

## Alternatives & Comparison

| Feature | BigQuery ML | Vertex AI AutoML | Vertex AI Custom Training |
|---|---|---|---|
| **Language** | SQL | No-code (console) | Python/custom |
| **Data movement** | None | May require export | May require export |
| **Model types** | 15+ built-in | Preset objectives | Unlimited |
| **GPU/TPU** | No (built-in) | Managed | Full control |
| **HP tuning** | NUM_TRIALS | Automatic | Full control |
| **TRANSFORM** | Yes | N/A | Manual |
| **Cost** | BigQuery compute | Per node-hour | Per machine-hour |
| **Time to model** | Minutes | Hours | Days |

## Exam Tips & Pitfalls

1. **TRANSFORM is auto-applied**: During ML.PREDICT, you pass raw columns; transforms are automatically restored. This is heavily tested.
2. **ARIMA vs. ARIMA_PLUS**: ARIMA is deprecated; always choose ARIMA_PLUS for time series
3. **Remote models need connections**: CREATE MODEL with REMOTE WITH CONNECTION requires a CLOUD_RESOURCE connection and granting Vertex AI User role to the connection's service account
4. **Model types to memorize**: LINEAR_REG, LOGISTIC_REG, BOOSTED_TREE, RANDOM_FOREST, DNN, WIDE_AND_DEEP, KMEANS, MATRIX_FACTORIZATION, PCA, AUTOENCODER, ARIMA_PLUS, AUTOML
5. **ML.EVALUATE with no data**: Returns metrics from automatic evaluation during CREATE MODEL
6. **Data split matters**: AUTO_SPLIT is default; RANDOM splits randomly; SEQ splits sequentially; CUSTOM uses data_split_col
7. **Imported models**: TensorFlow, ONNX, XGBoost, TFLite can be imported -- inference runs in BigQuery
8. **Remote models**: Inference runs in Vertex AI (not BigQuery) -- SQL is just the interface
9. **ML.EXPLAIN_PREDICT**: Provides feature attributions (Shapley values) for interpretability
10. **ML.FORECAST**: Use with ARIMA_PLUS models for time series forecasting (not ML.PREDICT)
11. **input_label_cols**: Specify the label column(s) for supervised models
12. **50-class limit**: Logistic regression supports up to 50 unique label values
13. **AutoML in BigQuery ML**: Uses Vertex AI under the hood -- creates a Vertex AI training job

## References

- [BigQuery ML introduction](https://docs.cloud.google.com/bigquery/docs/bqml-introduction)
- [CREATE MODEL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create)
- [ML.PREDICT function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
- [ML.EVALUATE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-evaluate)
- [End-to-end ML model journeys](https://docs.cloud.google.com/bigquery/docs/e2e-journey)
- [BigQuery ML inference overview](https://docs.cloud.google.com/bigquery/docs/inference-overview)
- [BigQuery ML model weights overview](https://docs.cloud.google.com/bigquery/docs/weights-overview)
- [BigQuery ML evaluation overview](https://docs.cloud.google.com/bigquery/docs/evaluate-overview)
- [Hyperparameter tuning in BigQuery ML](https://docs.cloud.google.com/bigquery/docs/hp-tuning-overview)
- [Feature preprocessing overview](https://docs.cloud.google.com/bigquery/docs/preprocess-overview)
- [Remote models over Google models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model)
- [Remote models over custom endpoints](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-https)
- [BigQuery ML quotas](https://docs.cloud.google.com/bigquery-ml/quotas)
- [Export model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-export-model)

---

# 45. Preparing Unstructured Data for Embeddings

## Executive Summary

Embeddings are high-dimensional numerical vectors that encode the semantic meaning of entities (text, images, video, code). GCP offers multiple embedding models: **text-embedding-005** and **text-multilingual-embedding-002** for text, **multimodalembedding@001** for images/video/text, and **gemini-embedding-001** as the latest general-purpose model. Preparing unstructured data for embeddings involves chunking strategies, preprocessing, and choosing the right task type. Embeddings power downstream applications including vector search, RAG, classification, clustering, and recommendation systems.

## Architecture

### Embedding Generation Pipeline

```
Unstructured Data (text, images, video, code)
    |
    v
Preprocessing & Chunking
    |
    v
Embedding Model (Vertex AI)
    |
    v
Embedding Vectors (ARRAY<FLOAT64>)
    |
    v
Storage (BigQuery, Vertex AI Vector Search, Feature Store)
    |
    v
Downstream: Vector Search, RAG, Classification, Clustering
```

### Supported Embedding Models

| Model | Modalities | Dimensions | Notes |
|---|---|---|---|
| `gemini-embedding-001` | Text | 3072 (configurable) | Latest, best quality, supports task types |
| `text-embedding-005` | Text | 768 (configurable via outputDimensionality) | Production-grade text embeddings |
| `text-multilingual-embedding-002` | Text (multilingual) | 768 | 100+ languages |
| `multimodalembedding@001` | Text + Image + Video | 128, 256, 512, 1408 | Cross-modal search |

### Task Types for Text Embeddings

Task types optimize embeddings for specific downstream applications:

| Task Type | Format | Description |
|---|---|---|
| `RETRIEVAL_QUERY` | Asymmetric | Search queries (use with RETRIEVAL_DOCUMENT for corpus) |
| `RETRIEVAL_DOCUMENT` | Asymmetric | Documents in a search corpus |
| `QUESTION_ANSWERING` | Asymmetric | Questions (use with RETRIEVAL_DOCUMENT for answers) |
| `FACT_VERIFICATION` | Asymmetric | Statements to verify against documents |
| `CODE_RETRIEVAL_QUERY` | Asymmetric | Natural language queries for code search |
| `SEMANTIC_SIMILARITY` | Symmetric | Comparing text similarity (NOT for retrieval) |
| `CLASSIFICATION` | Symmetric | Text classification with preset labels |
| `CLUSTERING` | Symmetric | Grouping similar texts |

**Critical concept -- Asymmetric vs. Symmetric:**
- **Asymmetric**: Query and document use DIFFERENT task types (e.g., RETRIEVAL_QUERY for queries, RETRIEVAL_DOCUMENT for corpus)
- **Symmetric**: Both inputs use the SAME task type (e.g., both use SEMANTIC_SIMILARITY)

### Text Embedding API

```python
from vertexai.language_models import TextEmbeddingInput, TextEmbeddingModel

model = TextEmbeddingModel.from_pretrained("text-embedding-005")

inputs = [
    TextEmbeddingInput("What is machine learning?", task_type="RETRIEVAL_QUERY"),
]

embeddings = model.get_embeddings(inputs, output_dimensionality=256)
# Returns list of embedding vectors
```

**Parameters:**
- `content`: The text to embed
- `task_type`: Optimization hint for downstream use (default: RETRIEVAL_QUERY)
- `title`: Optional, only valid with RETRIEVAL_DOCUMENT
- `autoTruncate`: If true, long text is automatically truncated (default: true)
- `outputDimensionality`: Truncate embedding to specified dimensions

### Multimodal Embedding API

```python
from vertexai.vision_models import Image, MultiModalEmbeddingModel

model = MultiModalEmbeddingModel.from_pretrained("multimodalembedding@001")
image = Image.load_from_file("gs://bucket/image.png")

embeddings = model.get_embeddings(
    image=image,
    contextual_text="A description",
    dimension=1408
)
# embeddings.image_embedding, embeddings.text_embedding
```

**Key properties:**
- Image and text embeddings share the same semantic space
- Cross-modal search: search images by text or vice versa
- Video embeddings are segmented by time intervals
- Audio in video is NOT analyzed

## Tradeoffs

### Chunking Strategies

| Strategy | Pros | Cons |
|---|---|---|
| **Fixed-size chunks** (e.g., 1024 tokens) | Simple, predictable | May split mid-sentence/concept |
| **Overlapping chunks** (e.g., 256 token overlap) | Preserves context at boundaries | More chunks, higher cost |
| **Sentence-based** | Natural boundaries | Variable sizes |
| **Paragraph-based** | Preserves topic coherence | May be too large or too small |
| **Semantic chunking** | Best quality | Complex, slower |
| **Document AI Layout Parser** | Handles images, tables, charts | Additional API cost |

**Vertex AI RAG Engine defaults:**
- Chunk size: 1024 tokens
- Chunk overlap: 256 tokens

**Key insight:** A smaller chunk size produces more precise embeddings but may lose broader context. A larger chunk size captures more context but the embedding may be too general and miss specific details. The embedding model has a fixed capacity per chunk.

### Embedding Dimension Tradeoffs

| Dimension | Quality | Storage | Latency | Cost |
|---|---|---|---|---|
| Higher (e.g., 3072) | Better | More | Higher | Higher |
| Lower (e.g., 128) | Reduced | Less | Lower | Lower |

- Use `outputDimensionality` to truncate embeddings for cost/performance optimization
- Truncated embeddings retain most semantic information
- Start with full dimensions, reduce if performance/cost requires it

## Pricing & Cost Optimization

| Model | Pricing |
|---|---|
| **Text embeddings** | Per 1,000 characters processed |
| **Multimodal embeddings** | Per image/video processed |
| **Storage** | BigQuery storage for embedding vectors |
| **Vector search** | BigQuery compute or Vertex AI Vector Search |

**Cost optimization strategies:**

1. **Reduce dimensions**: Use `outputDimensionality` to reduce embedding size (saves storage and search cost)
2. **Batch requests**: Process multiple texts in a single API call
3. **Cache embeddings**: Store embeddings in BigQuery once; don't regenerate
4. **Right-size chunks**: Larger chunks = fewer embeddings = lower cost, but potentially lower quality
5. **Use text models for text-only**: multimodalembedding is more expensive; use text-embedding-005 for text-only use cases
6. **Pre-filter before embedding**: Only embed data that will actually be searched

## Limitations & Quotas

### Text Embedding Models
- Rate limits: Varies by model and region (check quotas page)
- Max input length: Model-specific (auto-truncated if `autoTruncate=true`)
- `title` parameter only valid with `task_type=RETRIEVAL_DOCUMENT`

### Multimodal Embedding (multimodalembedding@001)
- **Text**: Max 32 tokens (~32 words); auto-truncated beyond this
- **Language**: English only
- **Image formats**: BMP, GIF, JPG, PNG
- **Image size**: Max 20 MB (resized to 512x512 internally)
- **Video formats**: AVI, FLV, MKV, MOV, MP4, MPEG, MPG, WEBM, WMV
- **Video**: Max 2 minutes analyzed at a time
- **Audio**: Not analyzed in video embeddings
- **API rate**: 120-600 requests per minute per project (region-dependent)

### gemini-embedding-001
- One input at a time (batch via loop)
- Available in us-central1 only (preview limitations)
- No batch predictions or customization

## Security & Compliance

- **Authentication**: All embedding API calls require IAM authentication
- **VPC Service Controls**: Supported for Vertex AI APIs
- **Data residency**: Requests processed in specified region
- **CMEK**: Stored embeddings in BigQuery can be encrypted with customer-managed keys
- **No data retention**: Embedding API does not store input data
- **IAM roles**: `roles/aiplatform.user` for API access

## Operational Excellence & Reliability

- **Idempotent**: Same input produces same embedding (deterministic)
- **Error handling**: Enable `autoTruncate=true` to avoid errors on long inputs
- **Versioning**: Use specific model versions (e.g., `text-embedding-005` not generic names) for reproducibility
- **Monitoring**: Monitor API quotas and rate limits via Cloud Monitoring
- **Batch processing**: Use BigQuery ML remote models for batch embedding generation
- **Pre-compute**: Generate embeddings offline and store for online retrieval

## Best Practices

1. **Choose the right task type** -- RETRIEVAL_QUERY for queries, RETRIEVAL_DOCUMENT for corpus; mismatched types degrade search quality
2. **Use asymmetric task types for retrieval** -- different task types for queries vs. documents
3. **Chunk thoughtfully** -- 1024 tokens with 256 overlap is a good starting point; adjust based on document structure
4. **Use Document AI Layout Parser** for complex documents with tables, images, and charts
5. **Pre-process text** -- clean HTML, remove boilerplate, normalize whitespace before embedding
6. **Store embeddings once** -- compute is expensive; store in BigQuery and reuse
7. **Use text-embedding-005 for text search** and multimodalembedding@001 for cross-modal search
8. **Dot product is not a probability** -- use ranking, not fixed thresholds, for similarity scores
9. **Consider dimensionality reduction** -- lower dimensions trade quality for speed/cost
10. **Test with your data** -- embedding quality varies by domain; validate with your actual use case

## Alternatives & Comparison

| Model/Service | Strengths | Weaknesses |
|---|---|---|
| **text-embedding-005** | Best for text search, task types | Text only, English best |
| **text-multilingual-embedding-002** | 100+ languages | Slightly lower quality than monolingual |
| **gemini-embedding-001** | Latest, highest quality, 3072 dims | Preview, limited availability |
| **multimodalembedding@001** | Cross-modal (image+text+video) | 32-token text limit, English only |
| **OpenAI embeddings** | Good quality, widely used | External service, data leaves GCP |
| **Sentence-BERT (self-hosted)** | Open source, customizable | Self-managed, no GCP integration |
| **BigQuery ML.GENERATE_TEXT_EMBEDDING** | SQL-native embedding generation | Uses remote model connection |

## Exam Tips & Pitfalls

1. **Task types are critical**: RETRIEVAL_QUERY for search queries, RETRIEVAL_DOCUMENT for corpus documents -- wrong pairing degrades quality
2. **SEMANTIC_SIMILARITY is NOT for retrieval**: Do NOT use it for document search; use RETRIEVAL_QUERY/RETRIEVAL_DOCUMENT
3. **Multimodal = same embedding space**: Image and text embeddings from multimodalembedding@001 are in the same space -- enables cross-modal search
4. **32-token limit for multimodal text**: multimodalembedding@001 truncates text to ~32 words
5. **Audio is ignored in video**: Video embeddings do not consider audio content
6. **Chunk size matters**: Smaller chunks = more precise embeddings; larger chunks may lose details
7. **autoTruncate default is true**: Long inputs are silently truncated; set to false if you want errors on too-long inputs
8. **outputDimensionality**: Can reduce embedding dimensions for cost savings; quality degrades gradually
9. **Embedding generation in BigQuery**: Use remote models with ML.GENERATE_TEXT_EMBEDDING for SQL-based batch embedding
10. **CODE_RETRIEVAL_QUERY**: New task type for searching code with natural language queries (text-embedding-005)

## References

- [Get text embeddings](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings)
- [Get multimodal embeddings](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-multimodal-embeddings)
- [Choose an embeddings task type](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/task-types)
- [Text embeddings API reference](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/text-embeddings-api)
- [Multimodal embeddings API reference](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/multimodal-embeddings)
- [Embeddings overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings)
- [BigQuery vector search intro (embedding generation)](https://docs.cloud.google.com/bigquery/docs/vector-search-intro)
- [RAG data transformations (chunking)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/fine-tune-rag-transformations)

---

# 46. Retrieval-Augmented Generation (RAG) on GCP

## Executive Summary

Retrieval-Augmented Generation (RAG) is a methodology that enables Large Language Models (LLMs) to generate responses grounded in external data sources, reducing hallucinations and improving factual accuracy. GCP provides multiple RAG implementations: **Vertex AI RAG Engine** (fully managed RAG orchestration), **Vertex AI Search** (Google Search-quality retrieval), **Grounding with Google Search** (world knowledge), and component APIs for building custom RAG systems (embeddings, vector search, ranking, generation). The exam tests your understanding of when to use each approach and how the RAG lifecycle works.

## Architecture

### RAG Lifecycle

```
1. DATA INGESTION
   (GCS, Google Drive, Slack, Jira, BigQuery, SharePoint, local files)
       |
       v
2. DATA TRANSFORMATION
   (Chunking: default 1024 tokens, 256 overlap)
       |
       v
3. EMBEDDING GENERATION
   (text-embedding-005, gemini-embedding-001, etc.)
       |
       v
4. DATA INDEXING
   (Corpus / Vector Store: Weaviate, Pinecone, Vertex AI Vector Search,
    Spanner, Cloud SQL for PostgreSQL, or built-in managed)
       |
       v
5. RETRIEVAL
   (User query --> embed --> vector similarity search --> top-K results)
       |
       v
6. GENERATION
   (Retrieved context + user query --> Gemini/LLM --> grounded response)
```

### Vertex AI RAG Engine Architecture

```
User Query
    |
    v
RAG Engine API (retrieveContexts / generateContent)
    |
    +-- Embedding Model (configurable)
    |
    +-- Vector Store Backend:
    |     - Vertex AI Feature Store (Spanner-backed)
    |     - Weaviate
    |     - Pinecone
    |     - Vertex AI Vector Search
    |     - Cloud SQL for PostgreSQL
    |
    +-- Retrieval (similarity search, top-K)
    |
    +-- LLM Generation (Gemini, with grounded context)
    |
    v
Grounded Response (with citations)
```

**Core resources:**
- **RAG Corpus**: A collection/index of documents (knowledge base)
- **RAG File**: Individual document within a corpus
- **Feature Store**: Vector database backing for online retrieval

### Grounding Options on GCP

| Grounding Type | Description | Use Case |
|---|---|---|
| **Grounding with Google Search** | Connect LLM to Google's search engine | World knowledge, current events |
| **Grounding with Google Maps** | Geospatial context from Google Maps | Location-aware responses |
| **Grounding with Vertex AI Search** | RAG over your enterprise documents | Enterprise knowledge bases |
| **Grounding with RAG Engine** | Managed RAG with configurable vector store | Custom RAG applications |
| **Grounding with Elasticsearch** | Use existing Elasticsearch indexes | Existing search infrastructure |
| **Grounding with your search API** | Bring any external search API | Custom search backends |
| **Web Grounding for Enterprise** | Compliant web index for regulated industries | Healthcare, finance compliance |
| **Grounding with Parallel web search** | LLM-optimized web index | Most recent web information |
| **Inline text grounding** | Ground on text provided in the request | Ad-hoc fact checking |

### Vertex AI Search (Builder API)

Vertex AI Search provides Google Search-quality retrieval over enterprise data:

- **Data stores**: Ingest from BigQuery, GCS, websites, third-party connectors
- **Search types**: Semantic search, keyword search, hybrid search
- **Document types**: Unstructured (PDFs, HTML), structured (BigQuery, CSV), websites
- **Features**: Extractive answers, snippets, summarization, grounded generation

### Check Grounding API

Validates that LLM-generated responses are grounded in provided facts:

- Input: Answer candidate (text) + reference facts
- Output: Support score (0-1), citations per claim
- Latency: < 500ms (designed for real-time use)
- Use case: Filter out hallucinated responses before returning to users

```
Answer candidate: "Google was founded by Larry Page and Sergey Brin in 1975"
Result: Partially grounded -- names correct, date wrong
        Overall support score: 0.5
```

## Tradeoffs

| Solution | Ease of Use | Customization | Quality | Cost |
|---|---|---|---|---|
| **Vertex AI RAG Engine** | High (managed) | Moderate | High | Higher (Spanner/vector store) |
| **Vertex AI Search** | High (managed) | Moderate | Very High (Google Search-quality) | Based on queries + storage |
| **Grounding with Google Search** | Highest | Low | High for general knowledge | Per-query |
| **Custom RAG (component APIs)** | Low | Maximum | Depends on implementation | Variable |
| **Inline text grounding** | Very High | Low | Depends on provided facts | Per-query |

### When to Use Which

- **Vertex AI RAG Engine**: Custom RAG with specific vector store requirements, enterprise data
- **Vertex AI Search**: Enterprise search and RAG with minimal setup, diverse document types
- **Google Search grounding**: General knowledge, current events, no document management needed
- **Custom RAG**: Full control over every component (parsing, chunking, embedding, retrieval, generation)
- **Check Grounding API**: Post-generation validation, compliance requirements

## Pricing & Cost Optimization

| Component | Pricing |
|---|---|
| **RAG Engine** | Embedding generation + vector store (Spanner) + LLM inference |
| **Vertex AI Search** | Per query + data storage + processing |
| **Grounding with Google Search** | Per grounded generation request |
| **Embedding generation** | Per 1,000 characters |
| **LLM generation** | Per input/output token |
| **Vector store (Spanner)** | Node-hours + storage |

**Spanner cost note**: If RAG Engine uses a managed Spanner instance as vector DB in a GA location, you are billed for that Spanner instance.

**Cost optimization:**

1. **Right-size chunk sizes** -- larger chunks = fewer embeddings = lower embedding cost
2. **Limit top-K retrieval** -- fewer retrieved chunks = less LLM context = lower generation cost
3. **Pre-filter before retrieval** -- use metadata filters to narrow search
4. **Cache frequent queries** -- avoid re-generating responses for common questions
5. **Use Check Grounding API** to reject ungrounded responses early (cheaper than re-generation)
6. **Batch document ingestion** to amortize processing costs
7. **Choose appropriate vector store** -- Spanner for high-volume; Feature Store for existing setup

## Limitations & Quotas

### Vertex AI RAG Engine
- VPC-SC and CMEK supported; Data residency and AXT NOT supported
- Concurrent operations on corpora NOT supported
- Document AI Layout Parser: max 20 MB per file, max 500 pages per PDF
- Chunking defaults: 1024 tokens chunk size, 256 tokens overlap
- Must be on allowlist for certain regions (us-central1, us-east1, us-east4 for new projects)
- File operations: upload, import, list, get, delete (no update in place)

### Vertex AI Search
- Data store types: unstructured, structured, website
- Search quality depends on document quality and structure
- Grounded generation is available to select customers (contact sales)

### Check Grounding API
- Sentence-level granularity (one sentence = one claim)
- Checks entailment, not factual correctness of the facts themselves

## Security & Compliance

- **VPC Service Controls**: Supported for RAG Engine and Vertex AI Search
- **CMEK**: Supported for RAG Engine data encryption
- **IAM**: Fine-grained access control on corpora and files
- **Audit logging**: All RAG operations logged
- **Data residency**: Regional processing; data stays in specified region
- **Secret Manager**: API keys (e.g., Slack, Jira) stored securely
- **Service accounts**: RAG Engine uses service accounts for data source access
- **Web Grounding for Enterprise**: Compliant web index for regulated industries (HIPAA, FedRAMP)

## Operational Excellence & Reliability

- **Document AI Layout Parser**: Highest accuracy for documents with images, charts, tables
- **Chunking configuration**: Adjustable chunk_size and chunk_overlap per corpus
- **Multiple data sources**: GCS, Google Drive, Slack, Jira, SharePoint, BigQuery
- **Embedding model selection**: Configurable per corpus
- **Vector store flexibility**: Choose from multiple backends (Spanner, Pinecone, Weaviate, etc.)
- **Monitoring**: Track retrieval quality, generation quality, and grounding scores
- **Iterative improvement**: Adjust chunking, embedding models, and retrieval parameters based on quality metrics

## Best Practices

1. **Choose the right chunking strategy** -- start with 1024/256 defaults; adjust based on document type
2. **Use Document AI Layout Parser** for PDFs with complex formatting (tables, images, charts)
3. **Match embedding task types** -- use RETRIEVAL_DOCUMENT for corpus, RETRIEVAL_QUERY for queries
4. **Set appropriate top-K** -- too few results miss relevant context; too many add noise and cost
5. **Use the Check Grounding API** for critical applications to validate responses before returning to users
6. **Implement metadata filtering** -- filter by date, source, category before vector search
7. **Version your corpora** -- maintain separate corpora for different document versions
8. **Monitor retrieval quality** -- track if retrieved chunks are actually relevant to queries
9. **Use Vertex AI Search** for enterprise-grade retrieval when you need Google Search-quality results
10. **Combine retrieval methods** -- hybrid search (semantic + keyword) often outperforms either alone

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **Vertex AI RAG Engine** | Fully managed, multiple vector stores | Spanner cost, region limitations |
| **Vertex AI Search** | Google Search-quality, diverse data | Less customizable retrieval |
| **Google Search grounding** | Zero management, world knowledge | No custom data |
| **Custom RAG on GCP** | Full control | Complex to build and maintain |
| **LangChain + Vertex AI** | Flexible, open-source framework | Self-managed orchestration |
| **LlamaIndex + Vertex AI** | Rich indexing strategies | Self-managed |
| **AWS Bedrock Knowledge Bases** | AWS equivalent | Different ecosystem |
| **Azure AI Search + OpenAI** | Azure equivalent | Different ecosystem |

## Exam Tips & Pitfalls

1. **RAG = Retrieval + Generation**: Two distinct phases -- retrieval finds relevant context; generation uses it to create grounded responses
2. **Vertex AI RAG Engine vs. Vertex AI Search**: RAG Engine = managed RAG runtime; Vertex AI Search = managed retrieval engine (can be used as RAG retriever)
3. **Grounding reduces hallucinations**: Know this is the primary benefit of RAG
4. **Chunking impacts quality**: Smaller chunks = more precise embeddings; larger chunks = more context but potentially less precise
5. **Check Grounding API**: Validates if an answer is supported by facts -- does NOT check if facts are true
6. **Document AI Layout Parser**: Use for complex documents; default for best accuracy with images/charts
7. **Data sources for RAG Engine**: GCS, Google Drive, Slack, Jira, SharePoint, BigQuery, local upload
8. **Corpus = index**: In RAG Engine, a corpus IS the index that structures data for searching
9. **Grounding with Google Search**: Requires Google Search Suggestions compliance; subject to specific service terms
10. **Dynamic retrieval**: Google Search grounding can conditionally activate based on whether the query needs current information
11. **Cost trap**: Spanner-backed vector store in RAG Engine can be expensive -- consider alternatives for cost-sensitive workloads
12. **CMEK + VPC-SC supported; Data residency NOT supported** by RAG Engine

## References

- [Vertex AI RAG Engine overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-overview)
- [Manage RAG corpus](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/manage-your-rag-corpus)
- [RAG data transformations](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/fine-tune-rag-transformations)
- [Document AI Layout Parser integration](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/layout-parser-integration)
- [RAG data ingestion](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/use-data-ingestion)
- [Grounding overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/overview)
- [Ground responses using RAG](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/ground-responses-using-rag)
- [Grounded generation API](https://docs.cloud.google.com/generative-ai-app-builder/docs/grounded-gen)
- [Check Grounding API](https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding)
- [Vertex AI APIs for RAG](https://docs.cloud.google.com/generative-ai-app-builder/docs/builder-apis)
- [Vertex AI Search overview](https://docs.cloud.google.com/enterprise-search)
- [Grounding with Google Search](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search)
- [RAG API reference v1](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/rag-api-v1)

---

# 47. Vector Search in BigQuery

## Executive Summary

BigQuery provides native vector search capabilities through the **VECTOR_SEARCH** function, **vector indexes** (IVF and TREE_AH), and integration with Vertex AI embedding models. Vector search enables similarity search over high-dimensional embeddings stored in BigQuery tables, powering use cases like RAG, product recommendations, anomaly detection, and entity resolution. BigQuery supports both exact (brute force) and approximate nearest neighbor (ANN) search, with configurable distance metrics (COSINE, EUCLIDEAN, DOT_PRODUCT). The **AI.SEARCH** and **AI.SIMILARITY** functions extend vector search with higher-level abstractions. This is an increasingly important exam topic.

## Architecture

### Vector Search Workflow

```
1. GENERATE EMBEDDINGS
   (Vertex AI API, BigQuery ML remote models, or pre-computed)
       |
       v
2. STORE IN BIGQUERY
   (ARRAY<FLOAT64> or ARRAY<FLOAT32> column)
       |
       v
3. CREATE VECTOR INDEX (optional, for ANN search)
   (IVF or TREE_AH)
       |
       v
4. QUERY WITH VECTOR_SEARCH
   (Exact brute force or ANN with index)
       |
       v
5. RESULTS: Top-K nearest neighbors with distances
```

### VECTOR_SEARCH Function

```sql
SELECT
  query.id AS query_id,
  base.id AS base_id,
  base.title,
  distance
FROM VECTOR_SEARCH(
  -- Base table (the table to search in)
  TABLE my_dataset.my_table,
  -- Column containing embeddings
  'embedding_column',
  -- Query table or subquery (embeddings to search for)
  TABLE my_dataset.query_table,
  -- Options
  top_k => 10,
  distance_type => 'COSINE',
  options => '{"fraction_lists_to_search": 0.05}'  -- ANN tuning
)
```

**Key parameters:**
- **Base table**: The table containing embeddings to search over
- **Column name**: The embedding column (ARRAY<FLOAT64> or ARRAY<FLOAT32>)
- **Query**: Table or subquery containing query embeddings
- **top_k**: Number of nearest neighbors to return
- **distance_type**: COSINE, EUCLIDEAN, or DOT_PRODUCT
- **options**: JSON string with tuning parameters

### Search Options

| Option | Description |
|---|---|
| `fraction_lists_to_search` | For IVF: fraction of inverted lists to search (higher = better recall, slower) |
| `use_brute_force` | Force exact search even when index exists |

### Vector Index Types

```sql
-- IVF Index
CREATE VECTOR INDEX my_ivf_index
ON my_dataset.my_table(embedding)
OPTIONS(
  index_type = 'IVF',
  distance_type = 'COSINE',
  ivf_options = '{"num_lists": 100}'
);

-- TREE_AH Index (ScaNN algorithm)
CREATE VECTOR INDEX my_tree_ah_index
ON my_dataset.my_table(embedding)
OPTIONS(
  index_type = 'TREE_AH',
  distance_type = 'EUCLIDEAN',
  tree_ah_options = '{"leaf_node_embedding_count": 1000, "normalization_type": "L2"}'
);
```

| Index Type | Algorithm | Best For |
|---|---|---|
| **IVF** | Inverted File Index | General-purpose ANN search |
| **TREE_AH** | Tree + Asymmetric Hashing (ScaNN) | High-performance, large datasets |

### Distance Metrics

| Metric | Value | Description | Use Case |
|---|---|---|---|
| `COSINE` | 0 to 2 | 1 - cosine similarity | Text similarity, normalized embeddings |
| `EUCLIDEAN` | 0 to infinity | L2 distance | General distance measurement |
| `DOT_PRODUCT` | -infinity to infinity | Negative inner product | When magnitude matters |

**Note**: VECTOR_SEARCH returns **distance** (lower = more similar for COSINE and EUCLIDEAN).

### Additional Search Functions

| Function | Description | Use Case |
|---|---|---|
| **VECTOR_SEARCH** | SQL-based vector search with optional index | Large-scale similarity search |
| **AI.SEARCH** (Preview) | Higher-level search on tables with autonomous embedding generation | Tables with auto-generated embeddings |
| **AI.SIMILARITY** | Pairwise cosine similarity between two inputs | Small-scale comparisons, no pre-computed embeddings |

### Embedding Generation in BigQuery

```sql
-- Using remote model for batch embedding generation
SELECT *
FROM ML.GENERATE_TEXT_EMBEDDING(
  MODEL `project.dataset.embedding_model`,
  (SELECT text_column AS content FROM source_table),
  STRUCT(TRUE AS flatten_json_output)
)
```

**Autonomous embedding generation** (Preview): BigQuery can automatically generate and maintain embeddings for text columns, keeping them updated as data changes.

### Partitioned Vector Indexes (Preview)

```sql
-- Create partitioned vector index
CREATE VECTOR INDEX my_index
ON my_dataset.my_table(embeddings)
PARTITION BY date_column
OPTIONS(index_type='TREE_AH', distance_type='COSINE');
```

Benefits:
- Partition pruning applied to vector indexes
- Reduced I/O costs when filtering on partition column
- Better recall for pre-filtered queries

Limitations:
- Only TREE_AH indexes can be partitioned
- Cannot partition on autonomous embedding columns
- Partitioning column must match table's partition spec exactly

## Tradeoffs

### Brute Force vs. ANN Search

| Aspect | Brute Force | ANN (with Index) |
|---|---|---|
| **Accuracy** | Exact (100% recall) | Approximate (recall depends on config) |
| **Performance** | Slower on large datasets | Faster |
| **Cost** | Higher (scans all data) | Lower (uses index) |
| **Setup** | No index needed | Requires CREATE VECTOR INDEX |
| **Use case** | Small datasets, ground truth | Large datasets, production |

### Index Type Comparison

| Aspect | IVF | TREE_AH |
|---|---|---|
| **Algorithm** | Inverted file | ScaNN (asymmetric hashing) |
| **Partitioned indexes** | No | Yes |
| **Tuning parameter** | `num_lists` | `leaf_node_embedding_count`, `normalization_type` |
| **Best for** | General use | High-performance, large-scale |

### Recall vs. Performance

- **Higher `fraction_lists_to_search`** = better recall, slower query, higher cost
- **Lower `fraction_lists_to_search`** = lower recall, faster query, lower cost
- Evaluate recall by comparing ANN results with brute force results

## Pricing & Cost Optimization

| Component | Pricing |
|---|---|
| **VECTOR_SEARCH function** | BigQuery compute (on-demand: bytes scanned; editions: slots) |
| **CREATE VECTOR INDEX** | Free for indexing up to per-org limit; own reservation required beyond that |
| **Index storage** | Active storage costs |
| **Embedding storage** | BigQuery storage (active/long-term) |

**Important pricing notes:**
- Using an index is NOT supported in Standard editions (requires Enterprise or Enterprise Plus)
- On-demand: charged for bytes scanned in base table + index + search query
- Editions: charged for slots consumed

**Cost optimization:**

1. **Create vector indexes** for frequently queried tables -- reduces compute cost
2. **Use partitioned indexes** to leverage partition pruning
3. **Tune `fraction_lists_to_search`** -- lower values reduce cost at expense of recall
4. **Use appropriate embedding dimensions** -- smaller embeddings = less storage + faster search
5. **Store pre-computed embeddings** -- avoid regenerating on every query
6. **STORING clause** in index to avoid base table lookups for commonly needed columns
7. **Use editions pricing** for predictable workloads (avoid scanning cost spikes)

## Limitations & Quotas

### Vector Index Limits
- **Minimum table size**: 10 MB (index not populated for smaller tables)
- **Index coverage**: Asynchronous refresh; not immediately available after data changes
- **Per-organization limit**: Total indexed table size has an org-level limit (contact for increase)
- **Autonomous embedding generation**: Index training starts when 80% of rows have embeddings
- **Auto-deleted**: If indexed column is deleted or table is renamed, index is auto-deleted
- **Disabled**: If table shrinks below 10 MB, index is temporarily disabled (BASE_TABLE_TOO_SMALL)
- **Standard editions**: Do NOT support index-accelerated search

### VECTOR_SEARCH Function
- Not accelerated by BigQuery BI Engine
- Pre-filter subqueries may interfere with index usage
- Cannot use logical views in pre-filter

### Embedding Columns
- Must be ARRAY<FLOAT64> or ARRAY<FLOAT32>
- All embeddings in a column must have the same dimensionality

## Security & Compliance

- **IAM permissions required**:
  - `bigquery.tables.createIndex` for CREATE VECTOR INDEX
  - `bigquery.tables.deleteIndex` for DROP VECTOR INDEX
  - `bigquery.datasets.create`, `bigquery.tables.create`, `bigquery.jobs.create` for setup
- **Predefined roles**: BigQuery Data Owner or Data Editor include index permissions
- **CMEK**: Vector indexes encrypted with same keys as underlying tables
- **VPC Service Controls**: BigQuery supports VPC-SC for vector search workloads
- **Audit logging**: Index creation, deletion, and query operations logged

## Operational Excellence & Reliability

### Monitoring Vector Indexes

```sql
-- Check index status and coverage
SELECT table_name, index_name, ddl, coverage_percentage, last_refresh_time
FROM my_project.my_dataset.INFORMATION_SCHEMA.VECTOR_INDEXES
WHERE index_status = 'ACTIVE';

-- Check index columns
SELECT table_name, index_name, index_column_name
FROM my_project.my_dataset.INFORMATION_SCHEMA.VECTOR_INDEX_COLUMNS;

-- Check index options
SELECT table_name, index_name, option_name, option_value
FROM my_project.my_dataset.INFORMATION_SCHEMA.VECTOR_INDEX_OPTIONS;
```

### Verify Index Usage

Check job metadata for `VectorSearchStatistics`:
- `FULLY_USED`: Every search function used an index
- `PARTIALLY_USED`: Some functions used indexes
- `UNUSED`: No index used (check `indexUnusedReasons`)

Common unused reasons:
- `BASE_TABLE_TOO_SMALL`: Table < 10 MB
- `INDEX_SUPPRESSED_BY_FUNCTION_OPTION`: `use_brute_force` was specified
- Index not yet populated (check `coverage_percentage`)

### Index Lifecycle
- Indexes are **automatically refreshed** when base table changes
- Refresh is asynchronous -- there is a delay
- **Unindexed rows are still searched** (brute force for unindexed, index for indexed)
- No rows are missed even during index refresh

## Best Practices

1. **Create vector indexes on large tables** (>10 MB) for performance
2. **Use COSINE distance** for text embeddings (most common and effective)
3. **Tune recall vs. performance** -- start with default, increase `fraction_lists_to_search` if recall is low
4. **Evaluate recall** by comparing ANN results with brute force on a sample
5. **Use partitioned indexes** for time-series data with date-based pre-filters
6. **Pre-compute embeddings** and store in BigQuery rather than generating on-the-fly
7. **Monitor index coverage** -- ensure coverage_percentage is near 100% for production workloads
8. **Use STORING clause** for columns frequently needed in results to avoid base table lookups
9. **Start with IVF** for simplicity; move to TREE_AH for better performance on large datasets
10. **Combine with BigQuery ML** -- generate embeddings with remote models, store, index, and search all in BigQuery

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **BigQuery VECTOR_SEARCH** | SQL-native, no data movement, integrated | Batch latency (not real-time), editions required for index |
| **Vertex AI Vector Search** | High-performance, real-time, managed | Separate service, data movement |
| **Vertex AI Feature Store** | Online serving, feature management | Setup complexity |
| **AlloyDB AI** | PostgreSQL + vector search | Separate database |
| **Cloud SQL for PostgreSQL (pgvector)** | Open-source, familiar | Self-managed scaling |
| **Pinecone (via RAG Engine)** | Specialized vector DB | Third-party cost |
| **Weaviate (via RAG Engine)** | Open-source, full-featured | Operational overhead |
| **Elasticsearch** | Established, hybrid search | Separate infrastructure |

## Exam Tips & Pitfalls

1. **VECTOR_SEARCH without index = brute force (exact)**: This is important -- without an index, ALL rows are scanned for exact results
2. **10 MB minimum for index**: Tables smaller than 10 MB do NOT get populated indexes; search falls back to brute force
3. **ANN = approximate**: Vector indexes trade recall for performance -- results may differ from brute force
4. **Standard editions do NOT support index acceleration**: Must use Enterprise or Enterprise Plus for index benefits
5. **distance_type must match**: The distance type in VECTOR_SEARCH should match the index's distance_type for optimal performance
6. **COSINE distance range**: 0 (identical) to 2 (opposite) -- NOT -1 to 1 like cosine similarity
7. **Index refresh is async**: New rows are searchable immediately (brute force) but not yet indexed
8. **VECTOR_SEARCH returns distance, not similarity**: Lower distance = more similar
9. **CREATE VECTOR INDEX is free** up to the org limit; beyond that, provide your own reservation
10. **fraction_lists_to_search**: Only applies to IVF indexes; controls recall/speed tradeoff
11. **AI.SEARCH vs. VECTOR_SEARCH**: AI.SEARCH is for tables with autonomous embedding generation; VECTOR_SEARCH is the general-purpose function
12. **AI.SIMILARITY**: For small-scale pairwise comparisons; use VECTOR_SEARCH for large-scale search
13. **Embedding generation in BigQuery**: Use ML.GENERATE_TEXT_EMBEDDING with remote models for batch embedding generation within SQL
14. **IVF vs. TREE_AH**: IVF is general-purpose; TREE_AH (ScaNN) supports partitioned indexes and is better for large datasets

## References

- [Introduction to embeddings and vector search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro)
- [Search embeddings with vector search tutorial](https://docs.cloud.google.com/bigquery/docs/vector-search)
- [VECTOR_SEARCH function reference](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search)
- [CREATE VECTOR INDEX statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_vector_index_statement)
- [Vector index management](https://docs.cloud.google.com/bigquery/docs/vector-index)
- [INFORMATION_SCHEMA.VECTOR_INDEXES](https://docs.cloud.google.com/bigquery/docs/information-schema-vector-indexes)
- [AI.SEARCH function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
- [AI.SIMILARITY function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity)
- [Autonomous embedding generation](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation)
- [Vector index limits](https://docs.cloud.google.com/bigquery/quotas#vector_index_limits)
- [BigQuery pricing](https://cloud.google.com/bigquery/pricing)

---

# 48. BigQuery Data Sharing

## Executive Summary

BigQuery data sharing encompasses multiple mechanisms for securely sharing data across projects, datasets, and organizations without duplicating data. The core primitives include **authorized views**, **authorized datasets**, **authorized routines**, and **data clean rooms** -- each offering different granularity and security levels. BigQuery's separation of compute and storage enables zero-copy sharing, where subscribers query shared data in place. Data clean rooms add privacy-preserving analysis rules (aggregation threshold, differential privacy, list overlap) that enforce query restrictions on shared data.

---

## Architecture

### Sharing Hierarchy

```
Organization A (Data Owner)
  |
  +-- Project: analytics-prod
  |     +-- Dataset: raw_sales (source data)
  |     |     +-- Table: transactions
  |     |     +-- Table: customers (PII)
  |     |
  |     +-- Dataset: shared_views (authorized dataset)
  |           +-- View: safe_transactions (authorized view)
  |           +-- Routine: count_by_region (authorized routine)
  |
Organization B (Data Consumer)
  +-- Project: partner-analytics
        +-- Linked Dataset (read-only, via Analytics Hub)
        +-- Direct query access (via authorized view grants)
```

### Core Sharing Mechanisms

1. **Authorized Views**: A single view granted access to query source tables that the view's users cannot access directly. The view itself has read access; users see only what the view exposes.

2. **Authorized Datasets**: Instead of authorizing individual views, you authorize an entire dataset. All current and future views in the authorized dataset get access to the shared (source) dataset. Requires `bigquery.datasets.update` permission plus additional permissions to create/update views in the authorized dataset.

3. **Authorized Routines**: UDFs, table functions, or stored procedures authorized to query data the caller cannot access directly. Types supported: table functions, UDFs, stored procedures. Stored procedures authorized as routines have DDL/DML access -- use caution.

4. **Cross-Project Sharing**: Any of the above mechanisms work across projects within the same organization. IAM roles control who can query views/routines. Combined with Analytics Hub for cross-organization sharing.

5. **Data Clean Rooms**: A publish-subscribe model built on Analytics Hub with added privacy controls:
   - **Analysis Rules**: Aggregation threshold, differential privacy, list overlap
   - **Data Egress Controls**: Prevent copying/exporting raw data
   - **Query Templates**: Predefined TVF-based queries that restrict what subscribers can run
   - **Linked Datasets**: Read-only symbolic links created in subscriber projects

### Data Clean Room Architecture

```
Data Contributor (Publisher)           Data Subscriber
  |                                      |
  +-- Shared Resource (table/view)       +-- Linked Dataset (read-only)
  +-- Listing (metadata + samples)       +-- Query via analysis rules
  +-- Analysis Rules                     +-- No raw data access
  +-- Egress Controls                    +-- No view definition access
```

---

## Tradeoffs

| Approach | Granularity | Maintenance | Security | Cross-Org |
|----------|-------------|-------------|----------|-----------|
| Authorized View | Column/row level | Must manage each view individually | High -- users cannot see source | No (needs Analytics Hub) |
| Authorized Dataset | Dataset level | Lower -- future views auto-authorized | Medium -- all views get access | No (needs Analytics Hub) |
| Authorized Routine | Function level | Must re-authorize after CREATE OR REPLACE | High -- encapsulates logic | No (needs Analytics Hub) |
| Analytics Hub / Linked Datasets | Dataset level | Low -- publish once, subscribe many | High -- egress controls | Yes |
| Data Clean Rooms | Dataset level + analysis rules | Medium -- must configure rules | Very High -- privacy-preserving | Yes |

**Key tradeoff**: Authorized datasets are convenient but grant blanket access to all views in the dataset. Authorized views are more granular but require individual management.

---

## Pricing & Cost Optimization

- **No additional cost** for creating authorized views, datasets, or routines.
- **No additional cost** for attaching analysis rules to views.
- Standard BigQuery pricing for query compute applies to both publishers and subscribers.
- **Storage**: Zero-copy sharing -- no duplicate storage costs.
- **Analytics Hub listings**: No charge for creating listings or exchanges. Subscribers pay for their own query compute.
- **Cost optimization tips**:
  - Use materialized views where possible to reduce subscriber query costs.
  - Place analysis rules to limit expensive full-table scans.
  - Use column-level security and row-level security to reduce data exposed.

---

## Limitations & Quotas

- A shared dataset can have a **maximum of 1,000 linked datasets**.
- Authorized routines are subject to **dataset limits** (max 2,500 authorized resources per dataset).
- If you update a routine via `CREATE OR REPLACE`, its authorization **expires** and must be re-authorized (auto-cleaned within 24 hours).
- You **cannot** set IAM roles or IAM policies on individual tables within a linked dataset -- apply at the linked dataset level.
- You **cannot** attach IAM tags on tables within a linked dataset.
- Materialized views referencing tables in linked datasets are **not supported**.
- The query plan reveals shared view query definitions, project IDs, and dataset names -- never include sensitive data (e.g., encryption keys) in view definitions.
- If row-level security or data masking is set on shared tables, subscribers must be **Enterprise or Enterprise Plus** edition.
- Shared datasets within VPC Service Controls perimeters require ingress/egress rules for all subscriber projects.

### Analysis Rule Limitations

- Cannot switch between aggregation threshold and differential privacy rules once applied.
- Cannot add aggregation threshold rules to materialized views.
- Once a differential privacy budget is exhausted, the view cannot be used -- create a new view.
- Time travel is disabled on views with aggregation threshold rules.

---

## Security & Compliance

### Access Control

- **Authorized views**: Users need access to the view but NOT to source tables. The view queries source data on behalf of the user.
- **Column-level security**: Works with authorized views. Permissions are enforced independently of view authorization.
- **Row-level security**: Filters apply based on the querying user's identity, even through authorized views.
- **Dynamic data masking**: Can mask sensitive columns while allowing access to non-sensitive data.

### Data Clean Room Security

- **Analysis rules** prevent raw data access and enforce aggregation minimums.
- **Join restriction policies**: `JOIN_ALL`, `JOIN_ANY`, `JOIN_BLOCKED`, `JOIN_NOT_REQUIRED` control how subscribers can join data.
- **Egress controls**: Block CTAS, export, copy, clone, snapshot, Data Transfer Service.
- **Query templates** (Preview): Restrict subscribers to predefined TVF queries only.

### Compliance

- Data never leaves the publisher's project storage.
- Audit logging via Cloud Audit Logs tracks all queries against shared data.
- VPC Service Controls can protect shared datasets (with proper ingress/egress configuration).

---

## Operational Excellence & Reliability

- **Monitoring**: Use `INFORMATION_SCHEMA.JOBS` to monitor queries against shared datasets.
- **Usage metrics**: Publishers can track jobs, consumption, rows/bytes processed by subscribers.
- **Updates propagate immediately**: Changes to shared dataset tables/views are available to subscribers without delay (indexing in Data Catalog may take up to 18 hours for large setups).
- **No downtime sharing**: Adding/removing authorized views or datasets does not interrupt existing queries.
- **Routine re-authorization**: After `CREATE OR REPLACE`, stale entries are auto-removed within 24 hours. Manually remove and re-authorize for immediate effect.

---

## Best Practices

1. **Use authorized datasets over individual authorized views** when you have many views accessing the same source data -- reduces management overhead.
2. **Place views and routines in a separate dataset** from source data. Authorize the views dataset against the source dataset.
3. **Use data clean rooms for sensitive data sharing** -- analysis rules prevent raw data exfiltration.
4. **Always use query templates** in data clean rooms to prevent arbitrary query vulnerabilities.
5. **Combine row-level security with authorized views** for multi-tenant data sharing.
6. **Never include sensitive information** (keys, secrets) in view definitions -- query plans expose them.
7. **Use service accounts** for automated cross-project access patterns.
8. **Monitor shared dataset usage** via Analytics Hub metrics and `INFORMATION_SCHEMA`.
9. **For cross-organization sharing**, use Analytics Hub with private exchanges and explicit subscriber access.
10. **Test authorized routines carefully** -- stored procedures have DDL/DML access and can bypass IAM.

---

## Alternatives & Comparison

| Feature | BigQuery Sharing | Pub/Sub | Cloud Storage | Dataplex |
|---------|-----------------|---------|---------------|----------|
| Zero-copy | Yes | No (streaming) | No (file copy) | Metadata only |
| Real-time | Yes (live query) | Yes | No | No |
| Privacy controls | Analysis rules | No | IAM only | Metadata policies |
| Cross-org | Yes (Analytics Hub) | Yes | Yes (IAM) | Yes |
| Cost model | Query compute | Message volume | Storage + egress | Metadata |

### When to Use What

- **Authorized views/datasets**: Intra-org sharing with column/row filtering.
- **Analytics Hub**: Cross-org sharing at scale, commercial data exchanges.
- **Data clean rooms**: Privacy-sensitive collaborations (advertising, healthcare).
- **Direct IAM grants**: Simple same-project sharing where full table access is acceptable.

---

## Exam Tips & Pitfalls

1. **Authorized view vs. authorized dataset**: Know that authorized datasets give access to ALL current AND future views in that dataset. Authorized views are one-at-a-time.
2. **Re-authorization requirement**: After `CREATE OR REPLACE` on a routine, you must re-authorize it. This is a common exam trap.
3. **Linked datasets are read-only**: Subscribers cannot add, modify, or delete objects in linked datasets.
4. **Data clean rooms require analysis rules**: Without analysis rules, subscribers could run arbitrary queries. The exam may test whether you know query templates mitigate this risk.
5. **Differential privacy budget exhaustion**: Once exhausted, the view is unusable -- you must create a new view. The exam may ask what happens when the budget runs out.
6. **Row-level security + sharing**: Subscribers querying shared datasets with RLS/data masking need Enterprise or Enterprise Plus edition.
7. **VPC Service Controls**: Don't publish shared data inside VPC SC perimeters unless you configure ingress/egress rules for all subscribers.
8. **Stored procedures as authorized routines**: They have DDL/DML access -- the exam may test whether you understand the security implications.
9. **Cross-region sharing**: Reservations and linked datasets are regional. You cannot share data cross-region without copying it.
10. **On the exam**: If a question asks about sharing data with external partners without giving them access to source tables, the answer is usually authorized views + Analytics Hub.

---

## References

- [Authorized Datasets](https://docs.cloud.google.com/bigquery/docs/authorized-datasets)
- [Authorized Views](https://docs.cloud.google.com/bigquery/docs/authorized-views)
- [Authorized Routines](https://docs.cloud.google.com/bigquery/docs/authorized-routines)
- [Data Clean Rooms](https://docs.cloud.google.com/bigquery/docs/data-clean-rooms)
- [Analysis Rules](https://docs.cloud.google.com/bigquery/docs/analysis-rules)
- [Introduction to BigQuery Sharing (Analytics Hub)](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- [Row-Level Security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro)
- [Dynamic Data Masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro)

---

# 49. Analytics Hub (BigQuery Sharing)

## Executive Summary

Analytics Hub (now officially called **BigQuery Sharing**) is a data exchange platform that enables organizations to share data and insights at scale across organizational boundaries. It uses a publish-subscribe model where publishers create **listings** inside **data exchanges**, and subscribers create **linked datasets** (read-only pointers) in their own projects. BigQuery's separation of compute and storage means data is never copied -- subscribers query the publisher's data in place. Analytics Hub supports sharing BigQuery datasets, Pub/Sub topics (for streaming), and integrates with Google Cloud Marketplace for commercial data listings.

---

## Architecture

### Core Components

```
Analytics Hub Platform
  |
  +-- Data Exchanges (containers)
  |     +-- Private Exchange (org-internal)
  |     +-- Public Exchange (allAuthenticatedUsers)
  |
  +-- Listings (references to shared resources)
  |     +-- Public Listings (commercial or free)
  |     +-- Private Listings (targeted sharing)
  |
  +-- Shared Resources
  |     +-- Shared Datasets (BigQuery)
  |     +-- Shared Topics (Pub/Sub)
  |
  +-- Linked Resources (subscriber side)
        +-- Linked Datasets (read-only BigQuery datasets)
        +-- Linked Pub/Sub Subscriptions
```

### Publisher Workflow

1. **Create a Data Exchange** (or use an existing one)
2. **Create a Listing** referencing a shared dataset or Pub/Sub topic
3. Configure metadata: description, sample queries, documentation links, contact info
4. Set **data egress controls** (restrict export/copy of data and/or query results)
5. Grant subscriber access at exchange or listing level

### Subscriber Workflow

1. **Discover** listings via BigQuery Sharing UI, API, or Cloud Marketplace
2. **Subscribe** to a listing -- creates a linked dataset/subscription in the subscriber's project
3. **Query** data through the linked dataset -- data comes from the publisher's shared resource
4. Manage subscriptions via the Subscription resource API

### Supported Shared Objects in Datasets

- Tables, Views, Materialized Views
- Authorized Views, Authorized Datasets
- Authorized Routines (UDFs, Table Functions, Stored Procedures)
- BigQuery ML Models
- External Tables
- Table Snapshots

### IAM Roles

| Role | Key Capabilities |
|------|-----------------|
| `roles/analyticshub.admin` | Create/update/delete exchanges, manage admins/publishers/subscribers |
| `roles/analyticshub.publisher` | Create/update/delete listings in exchanges |
| `roles/analyticshub.listingAdmin` | Update/delete/share listings (cannot create) |
| `roles/analyticshub.subscriber` | Subscribe to listings, create linked datasets |
| `roles/analyticshub.viewer` | Browse exchanges and listings (cannot subscribe) |

---

## Tradeoffs

| Aspect | Advantage | Disadvantage |
|--------|-----------|-------------|
| Zero-copy sharing | No storage duplication, always fresh data | Subscriber queries consume publisher's slots if not carefully managed |
| Cross-org sharing | Seamless via exchanges | Requires proper IAM configuration at exchange/listing level |
| Data egress controls | Strong protection against data exfiltration | Can be overly restrictive for legitimate use cases |
| Linked datasets | Simple subscriber experience | Read-only, cannot add objects, limited IAM (dataset-level only) |
| Pub/Sub streaming | Real-time data sharing | Subject to Pub/Sub subscription limits (10,000 per topic) |
| Commercial listings | Monetization via Cloud Marketplace | Requires Marketplace integration setup |

---

## Pricing & Cost Optimization

- **No charge** for creating exchanges or listings.
- **No charge** for subscribing to free listings.
- **Subscribers pay** for their own query compute (slots or on-demand TiB scanned).
- **Publishers pay** for storage of the source data.
- **Commercial listings** can be monetized through Cloud Marketplace (pricing set by publisher).
- **Pub/Sub shared topics**: Standard Pub/Sub pricing applies for message delivery.

### Cost Optimization Tips

1. Publishers should use **partitioned and clustered tables** to reduce subscriber scan costs.
2. Subscribers should use **authorized materialized views** where possible for repeated queries.
3. Use **column-level security** to avoid exposing unnecessary columns (reduces scan volume).
4. Monitor usage via publisher metrics to identify high-cost subscribers.

---

## Limitations & Quotas

### Shared Dataset Limits

- Max **1,000 linked datasets** per shared dataset.
- Max **10,000 Pub/Sub subscriptions** per shared topic (includes both linked and direct subscriptions).
- Datasets with unsupported resources cannot be selected as shared datasets.
- Cannot set IAM roles or policies on individual tables within a linked dataset.
- Cannot attach IAM tags on tables within a linked dataset.

### Interoperability Limitations

- Publishers must grant subscribers explicit permissions to read the source dataset for views within linked datasets. Best practice: use authorized views.
- Query plans reveal shared view queries, project IDs, and dataset names.
- Shared datasets are indexed in Data Catalog / Knowledge Catalog. Updates may take up to **18 hours** to index when there are 100+ subscribers or tables.
- Row-level security and data masking on shared tables require subscribers to be **Enterprise or Enterprise Plus**.
- Materialized views referencing tables in linked datasets are **not supported**.

### VPC Service Controls

- Do NOT publish shared data in projects inside VPC SC perimeters (unless you configure ingress/egress rules for exchange project AND all subscriber projects).
- Do NOT put your exchange project in a VPC SC perimeter.

---

## Security & Compliance

### Data Protection

- **Zero-copy**: Data never leaves the publisher's project storage.
- **Data egress restrictions** on listings prevent:
  - Copy, clone, export, snapshot APIs
  - BigQuery Data Transfer Service on restricted datasets
  - CTAS (CREATE TABLE AS SELECT) and destination table writes
  - CREATE VIEW AS SELECT on restricted data
- **Analysis rules** (via data clean rooms) add privacy-preserving query restrictions.

### Access Control

- IAM roles at exchange level, listing level, and dataset level.
- Linked datasets are automatically authorized to access shared dataset tables/views.
- Subscribers with linked datasets access tables/views without additional IAM authorization.
- Private exchanges: only explicitly granted users/groups can view or subscribe.
- Public exchanges: discoverable by all authenticated Google Cloud users.

### Audit & Monitoring

- **Publisher usage metrics**: Jobs against shared datasets, consumption by subscriber projects/orgs, rows/bytes processed.
- **Cloud Audit Logs**: Track all access to shared resources.
- **Subscription management**: Track subscriber count, linked dataset creation, and access patterns.

---

## Operational Excellence & Reliability

- **Availability**: Analytics Hub inherits BigQuery's SLA (99.99% for Enterprise/Enterprise Plus).
- **Data freshness**: Subscribers always see current data -- no replication lag.
- **Update propagation**: Table/view changes in shared datasets are immediately available to subscribers.
- **Subscription lifecycle**: Managed via the Subscription resource API. Subscriptions created after July 25, 2023 support full API management.
- **Monitoring**: Publisher dashboard shows job counts, bytes processed, and subscriber activity.

---

## Best Practices

1. **Use authorized views in shared datasets** to control what data subscribers can see, rather than sharing raw tables.
2. **Enable data egress restrictions** on listings containing sensitive data to prevent data exfiltration.
3. **Use private exchanges** for internal organizational sharing; public exchanges for external/commercial sharing.
4. **Set primary contact email** on exchanges and listings so subscribers can reach out with questions.
5. **Use data clean rooms** when sharing sensitive data that requires privacy-preserving analysis.
6. **Monitor publisher usage metrics** regularly to track subscriber consumption and identify anomalies.
7. **Partition and cluster shared tables** to minimize subscriber query costs.
8. **Use Cloud Marketplace integration** for commercial data products to handle billing and access management.
9. **Avoid VPC SC perimeters** on exchange projects and shared data projects unless you can configure all necessary ingress/egress rules.
10. **Document shared datasets** with descriptions, sample queries, and documentation links in listings.

---

## Alternatives & Comparison

| Feature | Analytics Hub | Direct IAM Sharing | Cloud Storage Transfer | Pub/Sub Direct |
|---------|--------------|-------------------|----------------------|----------------|
| Zero-copy | Yes | Yes | No (file copy) | N/A (streaming) |
| Cross-org | Yes | Limited | Yes | Yes |
| Data governance | Exchanges + listings | Manual IAM | Manual | Manual |
| Privacy controls | Data clean rooms | No | No | No |
| Commercial monetization | Cloud Marketplace | No | No | No |
| Streaming support | Shared topics | N/A | No | Yes |
| Audit/monitoring | Built-in metrics | Audit Logs | Audit Logs | Audit Logs |

### When to Use Analytics Hub

- **Cross-organization data sharing** at scale (hundreds of subscribers).
- **Commercial data products** that need Marketplace monetization.
- **Internal data catalogs** where teams discover and self-serve data.
- **Privacy-sensitive collaborations** requiring data clean rooms.
- **Real-time streaming data sharing** via Pub/Sub topics.

### When NOT to Use Analytics Hub

- Simple same-project data access (direct IAM is simpler).
- Sharing non-BigQuery data (use Cloud Storage or other mechanisms).
- Use cases requiring data copies in subscriber projects (Analytics Hub is zero-copy only).

---

## Exam Tips & Pitfalls

1. **Linked datasets are read-only**: Subscribers cannot modify, add, or delete objects in linked datasets. This is a frequently tested concept.
2. **Zero-copy**: Analytics Hub does NOT create copies of data. Subscribers query the publisher's data in place.
3. **Data egress controls**: Know what they block -- CTAS, export, copy, clone, snapshot, Data Transfer Service. The exam may list these and ask which is prevented.
4. **Exchange types**: Private (default) vs. Public. Public exchanges are discoverable by `allAuthenticatedUsers`.
5. **Listing types**: Public listings (free or commercial) vs. Private listings (targeted sharing).
6. **IAM hierarchy**: `admin` > `publisher` > `listingAdmin` > `subscriber` > `viewer`. The exam may ask which role can create listings (publisher) vs. which can only subscribe (subscriber).
7. **Pub/Sub integration**: Analytics Hub supports shared Pub/Sub topics for streaming data sharing. This is a newer feature that may appear on the exam.
8. **Row-level security + editions**: If shared tables have RLS or data masking, subscribers need Enterprise or Enterprise Plus. This is a common exam trap.
9. **VPC Service Controls**: The exam may test whether you know NOT to put exchange projects inside VPC SC perimeters.
10. **Analytics Hub vs. authorized views**: The exam often asks about the best approach for cross-org sharing -- the answer is Analytics Hub (authorized views alone don't cross organizational boundaries).
11. **"Analytics Hub" is now "BigQuery Sharing"**: The exam may use either name. They are the same service.

---

## References

- [Introduction to BigQuery Sharing (Analytics Hub)](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- [Manage Data Exchanges](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-exchanges)
- [Manage Listings](https://docs.cloud.google.com/bigquery/docs/analytics-hub-manage-listings)
- [View and Subscribe to Listings](https://docs.cloud.google.com/bigquery/docs/analytics-hub-view-subscribe-listings)
- [Analytics Hub IAM Roles](https://docs.cloud.google.com/bigquery/docs/analytics-hub-grant-roles)
- [Data Clean Rooms](https://docs.cloud.google.com/bigquery/docs/data-clean-rooms)
- [Stream Sharing with Pub/Sub](https://docs.cloud.google.com/bigquery/docs/analytics-hub-stream-sharing)
- [Cloud Marketplace Integration](https://docs.cloud.google.com/bigquery/docs/analytics-hub-cloud-marketplace)
- [Monitor Listings](https://docs.cloud.google.com/bigquery/docs/analytics-hub-monitor-listings)

