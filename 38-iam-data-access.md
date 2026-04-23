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
