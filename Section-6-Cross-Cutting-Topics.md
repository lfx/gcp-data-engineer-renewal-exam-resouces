# Cross-cutting Topics

---

# 59. VPC Service Controls

## Executive Summary

VPC Service Controls is a Google Cloud security feature that creates **service perimeters** around Google-managed resources to mitigate data exfiltration risks. It acts as a logical firewall for API-level access to GCP services such as BigQuery, Cloud Storage, Spanner, and 100+ other services. VPC Service Controls prevents data from leaving a defined perimeter even if an attacker has valid credentials, stolen OAuth tokens, or has misconfigured IAM permissions. It is one of the most critical security layers tested on the Professional Data Engineer exam.

## Architecture

### Core Components

1. **Access Policy**: A container object that holds service perimeters and access levels. An organization can have one organization-level access policy and up to 50 scoped (folder/project-level) policies.

2. **Service Perimeters**: Define a security boundary around GCP projects and services. Resources inside the perimeter can communicate freely; cross-perimeter communication is blocked by default.
   - **Enforced mode**: Actively blocks requests that violate the perimeter policy.
   - **Dry-run mode**: Logs violations without blocking -- used for testing and impact assessment.

3. **Access Levels**: Defined via Access Context Manager. Classify requests based on attributes such as:
   - Source IP ranges (CIDR blocks)
   - Device attributes (via Endpoint Verification)
   - Geographic location
   - Identity (service accounts, user groups)

4. **Ingress Rules**: Allow API clients **outside** the perimeter to access resources **inside** the perimeter. Supports fine-grained control over identity, source, project, and methods.

5. **Egress Rules**: Allow API clients or resources **inside** the perimeter to access Google Cloud resources **outside** the perimeter. The perimeter does not block access to third-party/internet services.

6. **Bridge Perimeters**: Enable bidirectional communication between projects in different service perimeters. Google now recommends using ingress/egress rules instead as they provide more granular controls.

### How It Works

```
Internet / External
        |
   [Access Level Check] --> Denied or Allowed
        |
   [Service Perimeter Boundary]
        |
   [Ingress Rules] --> Allowed into perimeter
        |
   [Protected GCP Services: BigQuery, GCS, Spanner, etc.]
        |
   [Egress Rules] --> Allowed out of perimeter
```

### VPC Accessible Services

When enabled, limits which Google services can be accessed from network endpoints inside the perimeter. This prevents compromised code from using unsecured services.

### Restricted VIP vs Private VIP

- **Restricted VIP** (`restricted.googleapis.com` -- 199.36.153.4/30): Routes to only VPC-SC-supported services. Recommended for maximum security.
- **Private VIP** (`private.googleapis.com`): Routes to all Google APIs, including those not supported by VPC-SC. Entities inside the network can access unsecured services, creating potential exfiltration paths.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Prevents data exfiltration even with valid credentials | Complex to configure, especially at scale |
| Works across 100+ GCP services | Some services have known limitations |
| Dry-run mode allows safe testing | Dry-run does not apply to VIP routing |
| Granular ingress/egress rules | Can break existing workflows if not planned |
| Integrates with Access Context Manager | Access levels do not have a dry-run equivalent |
| Scoped policies for folders/projects | Bridge perimeters are being deprecated in favor of rules |

## Pricing & Cost Optimization

- **VPC Service Controls itself is free** -- no additional charges for creating perimeters, access levels, or policies.
- Costs are indirect:
  - Cloud Logging for audit logs (if exported to sinks)
  - Access Context Manager API calls
  - Operational overhead of managing perimeters
- **Cost optimization tip**: Use dry-run mode extensively before enforcing to avoid costly operational disruptions.

## Limitations & Quotas

### Access Policy Limits

| Type | Limit |
|------|-------|
| Service perimeters per policy | 10,000 (includes bridges) |
| Protected resources per policy | 40,000 |
| Identity groups in ingress/egress | 1,000 |
| Agent identities (Preview) | 3,000 |
| VPC networks referenced | 500 |
| Total rule title character length | 240,000 |

### Service Perimeter Limits

| Type | Limit |
|------|-------|
| Attributes per perimeter (ingress + egress) | 6,000 |

### Organization Limits

| Type | Limit |
|------|-------|
| Organization-level access policy | 1 |
| Scoped access policies | 50 |

### Key Limitations

- A project can belong to only **one enforced perimeter** and **one dry-run perimeter**.
- Dry-run mode does not help understand the impact of restricting to restricted/private VIP.
- Access levels do not have a dry-run equivalent -- you must create new access levels to test changes.
- Some GCP services have **known service-specific limitations** (e.g., Cloud Run does not support IAM-based ingress rules).
- Shared VPC host projects must be included in the perimeter alongside service projects.
- Policy propagation can take up to 15 minutes.

## Security & Compliance

- **Defense in Depth**: VPC-SC complements IAM, VPC firewalls, and organization policies. It protects against scenarios where IAM alone is insufficient (stolen tokens, misconfigured permissions, malicious insiders).
- **Data Residency**: Helps enforce data boundaries for regulatory compliance (GDPR, HIPAA, etc.).
- **Audit Logging**: All perimeter violations are logged in Cloud Audit Logs. Dry-run violations include `metadata.dryRun = True`.
- **Organizational Policies**: Can enforce VPC-SC usage across the organization.
- **Works with CMEK and DLP**: Combine VPC-SC with Cloud KMS CMEK and DLP for comprehensive data protection.

## Operational Excellence & Reliability

- **Dry-run before enforcing**: Always test with dry-run mode. Create perimeters with only a dry-run configuration first, evaluate audit logs, then enforce.
- **Incremental rollout**: Add projects and services to perimeters incrementally.
- **Monitoring**: Set up Cloud Monitoring alerts on VPC-SC violation logs.
- **Emergency access**: Pre-configure emergency ingress rules with specific access levels for break-glass scenarios.
- **Automation**: Use Terraform or gcloud CLI to manage perimeters as code for reproducibility.

## Best Practices

1. **Start with dry-run mode** for every new or modified perimeter.
2. **Use ingress/egress rules instead of bridge perimeters** for more granular control.
3. **Use the restricted VIP** (`restricted.googleapis.com`) for maximum security.
4. **Include Shared VPC host projects** in the perimeter with service projects.
5. **Batch protected resource additions** in groups of 10,000 or fewer to avoid timeouts.
6. **Coordinate dry-run enforcement** across teams -- enforcing all dry-run configs applies to all modified perimeters.
7. **Use scoped policies** for multi-team organizations to delegate perimeter management.
8. **Test access levels independently** before applying them to perimeters.
9. **Document all ingress/egress rules** with meaningful titles (up to 240,000 total characters).
10. **Monitor quota utilization** via the Google Cloud console's VPC Service Controls quota page.

## Alternatives & Comparison

| Feature | VPC Service Controls | VPC Firewall Rules | IAM |
|---------|---------------------|-------------------|-----|
| Scope | API-level access to GCP services | Network-level (IP/port) | Identity-based permissions |
| Protects against | Data exfiltration, stolen credentials | Network intrusion | Unauthorized access |
| Granularity | Service + project + identity | IP + port + protocol | Resource + action + identity |
| Works with managed services | Yes (100+ services) | No (only VM-based) | Yes |
| Can prevent authorized user exfiltration | Yes | No | No |

**When to use VPC-SC**: Always use for production workloads handling sensitive data, especially in regulated industries. It is the primary tool for preventing data exfiltration from managed services.

## Exam Tips & Pitfalls

1. **Exam favorite**: Questions about preventing data exfiltration from BigQuery or GCS almost always point to VPC Service Controls.
2. **Dry-run mode**: Know that it logs but does not block. It only logs requests that would be denied by the dry-run config but are NOT already denied by the enforced config.
3. **Bridge perimeters vs ingress/egress rules**: Google recommends ingress/egress rules. Bridges are bidirectional and less granular.
4. **Restricted VIP**: If asked about maximum security for API access, choose restricted VIP.
5. **Access levels**: Based on request context (IP, device, location), NOT on identity alone.
6. **Project membership**: A project can only be in ONE enforced perimeter. Moving a project between perimeters requires careful sequencing.
7. **Shared VPC**: Host project MUST be in the same perimeter as service projects.
8. **Perimeter ≠ VPC**: VPC-SC perimeters are about API access, not network connectivity. They work at a different layer.
9. **Not free from IAM**: VPC-SC does not replace IAM. Both are needed. VPC-SC adds a perimeter check ON TOP of IAM.
10. **Propagation delay**: Policy changes can take up to 15 minutes to take effect.

## References

- [VPC Service Controls Overview](https://docs.cloud.google.com/vpc-service-controls/docs/overview)
- [Service Perimeters](https://docs.cloud.google.com/vpc-service-controls/docs/service-perimeters)
- [Ingress and Egress Rules](https://docs.cloud.google.com/vpc-service-controls/docs/ingress-egress-rules)
- [Dry-Run Mode](https://docs.cloud.google.com/vpc-service-controls/docs/dry-run-mode)
- [Supported Products](https://docs.cloud.google.com/vpc-service-controls/docs/supported-products)
- [Quotas and Limits](https://docs.cloud.google.com/vpc-service-controls/quotas)
- [Private Connectivity](https://docs.cloud.google.com/vpc-service-controls/docs/private-connectivity)
- [Access Context Manager](https://docs.cloud.google.com/access-context-manager/docs/overview)
- [Troubleshooting](https://docs.cloud.google.com/vpc-service-controls/docs/troubleshooting)

---

# 60. Customer-Managed Encryption Keys (CMEK)

## Executive Summary

Customer-Managed Encryption Keys (CMEK) allow you to control the encryption keys that protect your data at rest in Google Cloud services. By default, Google encrypts all data at rest using **Google-managed keys** (Google default encryption). With CMEK, you use **Cloud KMS** to create, manage, rotate, and control access to your own key encryption keys (KEKs), giving you auditability and administrative control over the encryption lifecycle. CMEK is a critical security control for regulated industries and is heavily tested on the Professional Data Engineer exam.

## Architecture

### Encryption Hierarchy (Envelope Encryption)

Google Cloud uses **envelope encryption** across all services:

```
Data at rest
    |
    v
[Data Encryption Key (DEK)] -- encrypts actual data
    |
    v
[Key Encryption Key (KEK)] -- encrypts the DEK
    |
    v
[CMEK key in Cloud KMS] -- you control this key
```

- **Without CMEK**: Google owns and manages both the DEK and KEK.
- **With CMEK**: You manage the KEK in Cloud KMS. Google still manages the DEK, but it is wrapped (encrypted) by your KEK.

### Encryption Options Comparison

| Option | Key Ownership | Key Management | Where Key Lives |
|--------|--------------|----------------|-----------------|
| Google default encryption | Google | Google | Google infrastructure |
| CMEK | Customer | Customer (via Cloud KMS) | Cloud KMS (software or HSM) |
| CSEK | Customer | Customer | Customer provides key per API call |
| EKM | Customer | Customer + External partner | External key manager |

### Cloud KMS Key Types

- **Software keys**: Keys stored in software (cheapest, FIPS 140-2 Level 1).
- **HSM keys**: Keys stored in Hardware Security Modules (FIPS 140-2 Level 3).
- **External keys (EKM)**: Keys managed outside Google Cloud via Cloud External Key Manager.
- **Key types**: Symmetric (AES-256) for encryption; Asymmetric for signing/encryption.

### CMEK per Service

| Service | CMEK Scope | Key Location Requirement | Notes |
|---------|-----------|-------------------------|-------|
| **BigQuery** | Dataset default or per-table | Same region as dataset | AES-256 KEK; one KMS call per table create/query |
| **Cloud Storage** | Per bucket or per object | Same region as bucket | Applied to new objects; existing objects unchanged |
| **Spanner** | Per database (at creation) | Same region as instance config; multi-region supported | Immutable after creation; must backup/restore to change |
| **Bigtable** | Per cluster | Same region as cluster | Immutable; non-CMEK cannot convert to CMEK |
| **Dataflow** | Per job | Same region | Protects pipeline state and shuffle data |
| **Pub/Sub** | Per topic | Same region | Protects message data at rest |
| **Dataproc** | Per cluster | Same region | Protects cluster and job data |

### Key Rotation

- **Automatic rotation**: Cloud KMS supports automatic key rotation with a configurable period (minimum 1 day).
- **Key versions**: Each rotation creates a new key version. The primary version is used for new encryption; older versions are used for decryption.
- **BigQuery specifics**: Rotating a KMS key does NOT automatically re-encrypt existing tables. You must update the table to use the latest key version. New tables in a dataset with a default key will use the latest version.
- **Spanner specifics**: When CMEK key is rotated, Spanner re-encrypts only the intermediate KEKs with the latest primary version.
- **Bigtable specifics**: Uses envelope encryption; only intermediate keys need re-encryption on rotation.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Full control over key lifecycle | Operational overhead of key management |
| Auditability via Cloud Audit Logs | Key unavailability = service disruption |
| Meet regulatory compliance requirements | Additional Cloud KMS costs |
| Can disable/destroy keys to make data inaccessible | Destroyed keys = permanent data loss |
| Works with organization policies | Some services have immutable encryption config |
| EKM provides key material outside Google | EKM adds latency and external dependency |

## Pricing & Cost Optimization

### Cloud KMS Pricing

- **Active key versions**: ~$0.06/month per key version (software); ~$1.00+/month (HSM).
- **Cryptographic operations**: ~$0.03 per 10,000 operations (encrypt/decrypt).
- **BigQuery**: One encrypt call per table creation/truncation; one decrypt call per table per query. Costs do NOT scale with table size.
- **Bigtable**: Encryption/decryption per table per cluster. Low cost given envelope encryption.
- **Spanner**: Minimal KMS operations based on KEK re-encryption, not per-row.

### Cost Optimization Tips

1. Use **software keys** unless HSM or EKM is required by compliance.
2. **Consolidate key usage** where possible (e.g., one key per dataset rather than per table).
3. Monitor key version count -- each active version incurs monthly charges.
4. Use **Cloud KMS Autokey** (available for some services) to automatically provision keys on demand.
5. Schedule key rotation appropriately (not too frequent, not too infrequent -- annually is common).

## Limitations & Quotas

### General Limitations

- CMEK must be configured **at resource creation** for most services (Spanner, Bigtable). Cannot be retrofitted.
- Destroying a key = **permanent data loss**. Cloud KMS has a 24-hour minimum destruction delay (configurable up to 120 days).
- Key must be in the **same region** as the protected resource.
- **CSEK is NOT supported** by BigQuery or BigLake tables.
- Spanner: Cannot change encryption config after database creation (must backup/restore or export/import).
- Bigtable: Non-CMEK instances cannot convert to CMEK; clusters cannot change keys.

### External Key (EKM) Specifics

- If an EKM key is unavailable, services continue on a **best-effort basis for up to 1 hour**, then go offline.
- Spanner: If a database remains disabled for more than **7 consecutive days**, it is automatically deleted.
- Bigtable: If a cluster remains disabled for more than **30 consecutive days**, it is automatically deleted.

### Cloud KMS Quotas

- Crypto requests: 60,000 per minute per project (default, can be increased).
- Key versions: No hard limit, but each incurs cost.

## Security & Compliance

- **Audit Logging**: All key operations (create, rotate, disable, destroy, encrypt, decrypt) are logged in Cloud Audit Logs.
- **Key Access Justification (KAJ)**: Available with Cloud EKM. Adds a justification field to all key requests; external partners can auto-approve/deny based on justification.
- **Organization Policies**:
  - `gcp.restrictCmekCryptoKeyProjects`: Restrict which KMS projects can be used.
  - `gcp.restrictNonCmekServices`: Require CMEK for specific services.
- **Separation of Duties**: Keep KMS keys in a separate project from data projects. Grant `cloudkms.cryptoKeyEncrypterDecrypter` role to service agents, not end users.
- **Compliance**: CMEK with HSM keys meets FIPS 140-2 Level 3. EKM keys support Assured Workloads and data sovereignty requirements.

## Operational Excellence & Reliability

1. **Key availability is critical**: If a CMEK key is disabled or destroyed, all protected resources become inaccessible.
2. **Monitor key state**: Set up Cloud Monitoring alerts on key state changes.
3. **Implement key rotation**: Enable automatic rotation with appropriate period (90 days to 1 year).
4. **Separate KMS project**: Use a dedicated project for Cloud KMS with tightly controlled IAM.
5. **Backup strategy**: For Spanner/Bigtable, backups are encrypted with the key version at backup time. The key version must remain available to restore.
6. **Test key disable/re-enable**: Understand the propagation time (up to 4 hours for some services).
7. **Use Autokey where available**: Reduces operational burden for key provisioning.

## Best Practices

1. **Use CMEK for all production data** handling sensitive or regulated information.
2. **Store keys in a separate GCP project** with restricted IAM access.
3. **Enable automatic key rotation** (e.g., every 365 days).
4. **Never destroy key versions** without confirming all dependent resources are decommissioned.
5. **Set destruction delay** to maximum (120 days) for production keys.
6. **Use organization policies** to enforce CMEK usage across the organization.
7. **Grant minimal permissions**: Only `cryptoKeyEncrypterDecrypter` to service agents.
8. **Monitor with Cloud Audit Logs**: Track all key usage and administrative actions.
9. **Test disaster recovery**: Verify that backups can be restored with available key versions.
10. **Document key-to-resource mappings**: Know which keys protect which resources.

## Alternatives & Comparison

| Feature | Google Default | CMEK | CSEK | EKM |
|---------|---------------|------|------|-----|
| Key management | Google | Customer (Cloud KMS) | Customer (self-managed) | Customer (external) |
| Service support | All | 50+ services | GCS, Compute Engine only | Select services |
| Key rotation | Automatic | Customer-controlled | Manual per-request | Customer-controlled |
| Auditability | Limited | Full (Cloud Audit Logs) | Limited | Full + KAJ |
| Key availability risk | None (Google manages) | Customer manages availability | Must provide key per call | External system dependency |
| Compliance | Basic | High (HSM = FIPS 140-2 L3) | High | Highest (data sovereignty) |
| Cost | Free | Cloud KMS fees | Free (no KMS) | EKM + partner fees |

## Exam Tips & Pitfalls

1. **CMEK vs CSEK**: CMEK uses Cloud KMS; CSEK means you supply the key with every API call. BigQuery does NOT support CSEK.
2. **Key rotation**: BigQuery does NOT auto-re-encrypt on key rotation. You must explicitly update tables.
3. **Spanner**: Encryption config is immutable after database creation. To change, you must backup and restore.
4. **Bigtable**: CMEK is per cluster, not per table. Non-CMEK instances cannot be converted.
5. **EKM unavailability**: Services continue for up to 1 hour, then go offline. Spanner auto-deletes after 7 days; Bigtable after 30 days.
6. **Envelope encryption**: Know the DEK -> KEK -> CMEK hierarchy. CMEK wraps the KEK, not the data directly.
7. **Service agent role**: The service agent needs `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the key.
8. **Same region requirement**: CMEK key must be in the same region as the protected resource.
9. **Organization policies**: `gcp.restrictNonCmekServices` forces CMEK usage; `gcp.restrictCmekCryptoKeyProjects` limits which KMS projects are allowed.
10. **Destroy key = lose data**: This is permanent. The 24-hour minimum scheduled destruction delay is a safety net.

## References

- [Cloud KMS Overview](https://docs.cloud.google.com/kms/docs)
- [Customer-Managed Encryption Keys (CMEK)](https://docs.cloud.google.com/kms/docs/cmek)
- [BigQuery CMEK](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption)
- [Cloud Storage CMEK](https://docs.cloud.google.com/storage/docs/encryption/customer-managed-keys)
- [Spanner CMEK](https://docs.cloud.google.com/spanner/docs/cmek)
- [Bigtable CMEK](https://docs.cloud.google.com/bigtable/docs/cmek)
- [Cloud EKM](https://docs.cloud.google.com/kms/docs/ekm)
- [Envelope Encryption](https://docs.cloud.google.com/kms/docs/envelope-encryption)
- [CMEK Organization Policies](https://docs.cloud.google.com/kms/docs/cmek-org-policy)
- [Key Rotation](https://docs.cloud.google.com/kms/docs/key-rotation)
- [Cloud KMS Pricing](https://cloud.google.com/kms/pricing)

---

# 61. Data Lineage

## Executive Summary

Data lineage in Google Cloud tracks how data flows through your systems -- where it originates, how it is transformed, and where it ends up. It is managed through the **Data Lineage API** within **Dataplex** (formerly part of Data Catalog, now part of Knowledge Catalog). When enabled, lineage information is automatically captured for supported GCP services including BigQuery, Dataflow, Cloud Data Fusion, Dataproc, Cloud Composer, Vertex AI, and Looker. You can also ingest lineage from custom sources via the API or OpenLineage standard. Data lineage is essential for data governance, impact analysis, regulatory compliance, and debugging data quality issues.

## Architecture

### Core Concepts (Hierarchical Model)

1. **Process**: Represents a data transformation or movement operation (e.g., a BigQuery job, a Dataflow pipeline, a Composer DAG task).
2. **Run**: A single execution of a process (e.g., one execution of a scheduled query).
3. **Event**: Records the actual data movement within a run -- specifies source and target entities (tables, datasets, etc.).

```
Process (e.g., "ETL Pipeline")
   |
   +-- Run (e.g., "2024-01-15 execution")
        |
        +-- Event (Source: staging.raw_data -> Target: analytics.clean_data)
```

### Data Lineage Workflow

1. **Data Sources & Ingestion**:
   - **Automatic**: Supported GCP services automatically report lineage when the Data Lineage API is enabled.
   - **Custom**: Use the Data Lineage API or import OpenLineage events for unsupported systems.

2. **Lineage Platform**:
   - Data Lineage API is the single entry point for all lineage information.
   - Processes, stores, and indexes lineage data for querying.

3. **User Experience**:
   - **Visual exploration**: Interactive graph or list view in the Google Cloud console (Knowledge Catalog, BigQuery, Vertex AI).
   - **Programmatic access**: REST API for automation, custom reports, and integration.

### Supported Services (Automatic Lineage Capture)

| Service | Lineage Level | Notes |
|---------|--------------|-------|
| **BigQuery** | Table-level and column-level | Copy, load, query (DDL/DML), views, materialized views |
| **Dataflow** | Table-level | Pipeline-level lineage |
| **Cloud Data Fusion** | Table-level | Pipeline lineage |
| **Cloud Composer (Airflow)** | Table-level | DAG-level lineage |
| **Dataproc (Spark)** | Table-level | Managed Spark lineage |
| **Dataproc (Hive)** | Table-level | Hive query lineage |
| **Dataproc Serverless** | Table-level | Serverless Spark lineage |
| **Looker (Google Cloud core)** | Table-level | Preview |
| **Vertex AI** | Pipeline artifacts | Models, datasets, Feature Store |
| **Lakehouse (Iceberg REST Catalog)** | Table and column level | BigLake Iceberg tables |

### BigQuery Lineage Details

Automatically captured for:
- **New tables**: CREATE TABLE, CREATE TABLE AS SELECT, CREATE TABLE COPY, CREATE TABLE CLONE, CREATE VIEW, CREATE MATERIALIZED VIEW, copy jobs, load jobs (from GCS)
- **Existing tables**: SELECT (views), INSERT SELECT, MERGE, UPDATE, DELETE
- **NOT captured**: BigQuery Data Transfer Service recurring load jobs
- **Timing**: Lineage appears within **24 hours** after the BigQuery job completes

### Lineage Views

- **Graph view**: Interactive visualization of relationships between data assets and columns. Nodes represent entities; edges represent processes.
- **List view**: Tabular format with customizable columns and export capability.
- **Column-level lineage**: Shows dependencies between specific columns, labeled as "Exact copy" or "Other".

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Automatic capture for many GCP services | BigQuery lineage may take up to 24 hours to appear |
| Column-level lineage for BigQuery | Not all services support column-level lineage |
| OpenLineage standard integration | Custom sources require manual API integration |
| Cross-service lineage visibility | Requires enabling API in both recording and viewing projects |
| Supports impact analysis and compliance | DTS recurring load jobs are not captured |
| Free for automatic lineage capture | Custom lineage writing may incur API costs |

## Pricing & Cost Optimization

- **Data Lineage API**: No separate charge for automatic lineage capture from supported GCP services.
- **Dataplex API costs**: Lineage data is stored in Dataplex; costs may apply for custom lineage writes and API calls.
- **Knowledge Catalog costs**: Viewing lineage in the console uses Knowledge Catalog; see [Dataplex pricing](https://cloud.google.com/dataplex/pricing).
- **Cost optimization**: Enable lineage only in projects where you need it. Disable for non-production projects to minimize API usage.

## Limitations & Quotas

- Lineage is enabled **per project**, not per service. Enabling the Data Lineage API activates lineage for ALL supported services in the project.
- BigQuery lineage appears within **24 hours** (not real-time).
- BigQuery Data Transfer Service recurring load jobs do NOT generate lineage.
- Column-level lineage is only available for BigQuery jobs.
- Custom lineage requires `fullyQualifiedName` matching existing Knowledge Catalog entries for graph visualization.
- SQL statements in custom lineage process attributes are displayed as-is -- you must filter sensitive information yourself.
- Lineage information is captured across projects, so you need permissions in **multiple projects**.

## Security & Compliance

### IAM Roles

| Role | Purpose |
|------|---------|
| `roles/datalineage.viewer` | View lineage (needed in both recording and viewing projects) |
| `roles/bigquery.dataViewer` | View BigQuery table details in lineage |
| `roles/bigquery.resourceViewer` | View BigQuery job details |
| `roles/dataplex.catalogViewer` | View other cataloged assets |

### Compliance Benefits

- **Regulatory compliance**: Track data provenance for GDPR, CCPA, HIPAA.
- **Impact analysis**: Before changing a source table, see all downstream dependencies.
- **Root cause analysis**: Trace data quality issues back to their source.
- **Audit trail**: All lineage data is queryable and exportable for audit purposes.

## Operational Excellence & Reliability

1. **Enable early**: Enable the Data Lineage API as early as possible in your project lifecycle to capture maximum lineage history.
2. **Enable in both projects**: Lineage must be enabled in both the project where data is processed and the project where you view lineage.
3. **Use OpenLineage for custom sources**: Standardized format ensures future compatibility.
4. **Monitor lineage completeness**: Periodically verify that expected lineage events are being captured.
5. **Integrate with governance workflows**: Use lineage data in data governance tools and processes.

## Best Practices

1. **Enable Data Lineage API in all data projects** to capture comprehensive lineage.
2. **Use column-level lineage** for BigQuery to understand exact data flow between columns.
3. **Integrate OpenLineage** for non-GCP or custom data sources to get end-to-end visibility.
4. **Leverage programmatic access** (API) for automated lineage reporting and compliance documentation.
5. **Combine with Knowledge Catalog** for a unified data governance experience.
6. **Document custom processes**: Add the `sql` attribute to custom lineage processes for query visibility in the graph.
7. **Control lineage ingestion**: For Dataproc, you can control lineage ingestion at the service level.
8. **Review lineage before schema changes**: Use impact analysis to understand downstream effects.
9. **Export lineage data** for external compliance and audit systems.
10. **Assign viewer roles broadly**: Lineage is most useful when all stakeholders can view it.

## Alternatives & Comparison

| Feature | GCP Data Lineage (Dataplex) | Apache Atlas | dbt lineage | OpenLineage |
|---------|---------------------------|-------------|-------------|-------------|
| Managed service | Yes | No (self-hosted) | Built into dbt | Standard/framework |
| Automatic capture | Yes (GCP services) | No | dbt models only | Depends on integration |
| Column-level | BigQuery only | Yes | Yes | Depends on collector |
| Cross-service | Yes (GCP ecosystem) | Yes (Hadoop ecosystem) | dbt + connected tools | Yes (any compliant tool) |
| API-based | Yes | Yes | Yes | Yes |
| Cost | Included with GCP | Open source | Free / dbt Cloud | Open source |

## Exam Tips & Pitfalls

1. **Data lineage is part of Dataplex/Knowledge Catalog** (not a standalone service). Enable the "Data Lineage API."
2. **Enabled per project, not per service**: When you enable it, ALL supported services in that project start reporting lineage.
3. **BigQuery lineage delay**: Up to 24 hours. Not real-time.
4. **Column-level lineage**: Only for BigQuery, available in both graph and list views.
5. **Cross-project lineage**: Requires `datalineage.viewer` role in BOTH the recording project and the viewing project.
6. **OpenLineage integration**: GCP supports importing OpenLineage events for third-party/custom sources.
7. **Vertex AI lineage**: Pipeline artifacts, models, datasets, and Feature Store views are tracked.
8. **Not captured**: BigQuery Data Transfer Service recurring load jobs.
9. **Custom lineage**: Use the Data Lineage API with `fullyQualifiedName` matching Knowledge Catalog entries.
10. **No admin role needed**: Lineage capture happens automatically; you only need viewer roles to see it.

## References

- [About Data Lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [View Data Lineage](https://docs.cloud.google.com/dataplex/docs/use-lineage)
- [Data Lineage API Reference](https://docs.cloud.google.com/dataplex/docs/reference/data-lineage/rest)
- [Lineage Considerations](https://docs.cloud.google.com/dataplex/docs/lineage-considerations)
- [Integrate with OpenLineage](https://docs.cloud.google.com/dataplex/docs/open-lineage)
- [BigQuery Lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage#bigquery)
- [Dataflow Lineage](https://docs.cloud.google.com/dataflow/docs/guides/lineage)
- [Composer Lineage](https://docs.cloud.google.com/composer/docs/composer-2/lineage-integration)
- [Vertex AI Pipeline Lineage](https://docs.cloud.google.com/vertex-ai/docs/pipelines/lineage)
- [Knowledge Catalog Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)

---

# 62. Apache Iceberg Tables in BigQuery

## Executive Summary

BigLake tables for Apache Iceberg in BigQuery (BigLake Iceberg tables) provide the foundation for building **open-format lakehouses** on Google Cloud. They combine the fully managed experience of standard BigQuery tables with the open Iceberg table format, storing data in customer-owned Cloud Storage buckets in Parquet format. This enables interoperability with open-source engines (Spark, Flink, Trino, Presto) on a single copy of data while retaining BigQuery's managed capabilities like DML, streaming, schema evolution, time travel, and automatic storage optimization.

## Architecture

### High-Level Architecture

```
                    BigQuery
                    (Query Engine)
                        |
                        v
              BigLake Metastore
           (Unified Runtime Metastore)
                   /          \
                  v              v
         [Iceberg Metadata]   [Data Files]
         /metadata/*.json     /data/*.parquet
                  \              /
                   v            v
             Cloud Storage Bucket
              (Customer-owned)
                        |
                        v
        Open-source Engines (Spark, Flink, etc.)
```

### Key Components

1. **Cloud Storage Bucket**: Customer-owned bucket stores both data (Parquet) and Iceberg metadata.
2. **Cloud Resource Connection**: Provides credentials for BigLake to access Cloud Storage.
3. **BigLake Metastore**: Unified runtime metastore for all Iceberg data. Provides a single source of truth for metadata from multiple engines.
4. **Iceberg V2 Metadata Snapshots**: Exported metadata in Iceberg V2 format enabling open-source engine access.

### Table Creation

Creating a BigLake Iceberg table requires:
- `WITH CONNECTION` clause for the Cloud Resource Connection
- `file_format = PARQUET` for data storage format
- `table_format = ICEBERG` for metadata format

```sql
CREATE TABLE my_dataset.my_iceberg_table (
  id INT64,
  name STRING,
  created_at TIMESTAMP
)
WITH CONNECTION `my-connection`
OPTIONS (
  file_format = 'PARQUET',
  table_format = 'ICEBERG',
  storage_uri = 'gs://my-bucket/my-table'
);
```

### Supported Features

| Feature | Status |
|---------|--------|
| DML (INSERT, UPDATE, DELETE, MERGE) | GA |
| Streaming (Storage Write API) | GA |
| Schema evolution (add, drop, rename, type change) | GA |
| Iceberg V2 snapshot export | GA |
| Automatic storage optimization | GA |
| Time travel | GA |
| Column-level security | GA |
| Data masking | GA |
| Table partitioning | Preview |
| Multi-statement transactions | Preview |
| Dataform workflow table creation | GA |

### Metadata Snapshots

- Export metadata using `EXPORT TABLE METADATA` SQL statement.
- Schedule automatic refresh using BigQuery scheduled queries.
- Optional: Enable metadata auto-refresh for automatic updates on each table mutation.
- Snapshot location: `/metadata` folder in the storage_uri bucket. Data lives in `/data` folder.
- **Iceberg metadata may lag up to 90 minutes** for data streamed via Storage Write API.

### Interoperability

- Export Iceberg V2 snapshots for direct query access from Apache Spark, Flink, Trino, Presto, and other Iceberg-compatible engines.
- Read with Spark using BigLake connectors.
- Load streaming data from Pub/Sub via BigQuery subscriptions.
- Load Hive-partitioned files from GCS.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Open format (no vendor lock-in) | More limitations than standard BQ tables |
| Data in customer-owned GCS buckets | Storage costs are separate (GCS pricing) |
| Interoperable with open-source engines | Iceberg metadata lags up to 90 min for streamed data |
| Schema evolution support | Some data types not supported (BIGNUMERIC, JSON, GEOGRAPHY, etc.) |
| Automatic storage optimization | No materialized views support |
| BigQuery managed experience | Only one concurrent mutating DML at a time |
| Time travel within BigQuery | No fail-safe window |
| Column-level security | No row-level security |

## Pricing & Cost Optimization

### Pricing Components

1. **BigQuery compute**: Standard BigQuery query pricing (on-demand or editions).
2. **Cloud Storage**: Standard GCS pricing for data and metadata storage.
3. **EXPORT TABLE METADATA**: Charged as BigQuery query jobs.
4. **Streaming (Storage Write API)**: Standard Storage Write API pricing.
5. **Cloud Resource Connection**: No additional charge.

### Cost Optimization Tips

1. **Schedule metadata snapshots wisely**: Only as frequently as needed (e.g., daily for batch, hourly for near-real-time).
2. **Use automatic clustering**: BigQuery automatically optimizes storage layout, reducing scan costs.
3. **Leverage partitioning** (Preview) for large tables to limit data scanned.
4. **Monitor GCS costs**: Data files and metadata accumulate; garbage collection is managed by BigQuery.
5. **Use BigQuery editions** for predictable workloads to control compute costs.

## Limitations & Quotas

### Unsupported Features

- Table rename operations or `ALTER TABLE RENAME TO`
- Table copies or `CREATE TABLE COPY`
- Table clones or `CREATE TABLE CLONE`
- Table snapshots or `CREATE SNAPSHOT TABLE`
- Materialized views
- Authorized views (column-level access control IS supported)
- Change data capture (CDC) updates
- Managed disaster recovery
- Row-level security
- Fail-safe windows
- Extract jobs
- `TRUNCATE TABLE` (use `DELETE FROM table WHERE true` instead)
- `APPENDS` table-valued function

### Schema Limitations

- No empty schema
- No BIGNUMERIC, INTERVAL, JSON, RANGE, or GEOGRAPHY data types
- No field collations or default value expressions
- No NUMERIC to FLOAT or INT to FLOAT type coercions
- Cannot add nested fields to existing RECORD columns via DDL

### Operational Limitations

- Only **one concurrent mutating DML** (UPDATE, DELETE, MERGE) per table; additional statements are queued.
- `CREATE OR REPLACE` cannot switch between standard and Iceberg tables.
- LOAD DATA and batch loading only support APPEND (no overwrite/schema update).
- Storage size displays as 0 bytes in console/APIs.
- `INFORMATION_SCHEMA.TABLE_STORAGE` does not include Iceberg tables.
- Not supported as query result destinations (use `CREATE TABLE ... AS` instead).
- `tabledata.list` paginated access not supported.

## Security & Compliance

- **Column-level security**: Supported via BigQuery column-level access control.
- **Data masking**: Supported via BigQuery data masking policies.
- **Cloud Resource Connection**: IAM roles control access to GCS bucket.
- **Required roles for connection service account**:
  - `roles/storage.objectUser` on the bucket
  - `roles/storage.legacyBucketReader` on the bucket
- **Encryption**: Data in GCS can be protected with CMEK (via GCS bucket-level CMEK).
- **Lineage**: Supported at table and column levels for Iceberg REST Catalog tables.
- **VPC Service Controls**: BigQuery perimeter applies.

## Operational Excellence & Reliability

1. **Set up scheduled metadata snapshots** for external engine access consistency.
2. **Monitor streaming lag**: Iceberg metadata may not reflect data streamed within the last 90 minutes.
3. **Use Cloud Resource Connection**: Ensure the connection service account has proper GCS permissions.
4. **Garbage collection**: BigQuery handles GC of data files after time travel period expiration when tables are deleted.
5. **Backup strategy**: Export data using EXPORT DATA statements; snapshots provide point-in-time recovery within BigQuery.

## Best Practices

1. **Choose Iceberg tables when** you need multi-engine access to the same data or want to avoid vendor lock-in.
2. **Use standard BigQuery tables when** you need all BigQuery features (materialized views, CDC, row-level security, etc.).
3. **Configure metadata auto-refresh** for tables that need near-real-time external engine access.
4. **Use schema evolution** carefully -- test type changes and column additions in dev first.
5. **Plan for single-writer DML**: Only one mutating DML runs at a time; design pipelines accordingly.
6. **Leverage automatic storage optimization**: BigQuery handles file sizing, clustering, and metadata optimization.
7. **Use Pub/Sub BigQuery subscriptions** for streaming into Iceberg tables.
8. **Set up Dataform workflows** for declarative Iceberg table management in ELT pipelines.
9. **Use `DELETE FROM table WHERE true`** instead of `TRUNCATE TABLE`.
10. **Monitor via INFORMATION_SCHEMA**: Use `INFORMATION_SCHEMA.TABLES` DDL extraction for storage_uri discovery.

## Alternatives & Comparison

| Feature | BigLake Iceberg Tables | Standard BigQuery Tables | External BigLake Tables | Delta Lake (Databricks) |
|---------|----------------------|------------------------|------------------------|------------------------|
| Data location | Customer GCS bucket | BigQuery managed | Customer GCS bucket | Customer storage |
| Format | Parquet/Iceberg | Capacitor (proprietary) | Various (Parquet, ORC, etc.) | Parquet/Delta |
| Multi-engine | Yes | No | Read-only from other engines | Yes |
| DML support | Full | Full | Read-only | Full |
| Streaming | Storage Write API | Storage Write API | No | Structured Streaming |
| Schema evolution | Yes | Yes | Limited | Yes |
| Time travel | Yes (BQ) | Yes (BQ) | No | Yes (Delta) |
| Materialized views | No | Yes | No | N/A |
| Row-level security | No | Yes | Yes | Yes (Unity Catalog) |
| Storage optimization | Automatic | Automatic | Manual | Manual/OPTIMIZE |

## Exam Tips & Pitfalls

1. **Open format lakehouse**: If the exam asks about open-format, multi-engine, or avoiding vendor lock-in with BigQuery, the answer is BigLake Iceberg tables.
2. **Data stays in your GCS bucket**: Unlike standard BigQuery tables where Google manages storage.
3. **Schema evolution**: Supported but with restrictions (no JSON, GEOGRAPHY, BIGNUMERIC types).
4. **Single concurrent mutating DML**: Critical limitation for pipeline design.
5. **Metadata snapshot lag**: Up to 90 minutes for streamed data.
6. **No materialized views, row-level security, or CDC**: Key limitations vs standard tables.
7. **TRUNCATE not supported**: Use `DELETE FROM table WHERE true` or `CREATE OR REPLACE TABLE`.
8. **BigLake Metastore**: The unified metastore for Iceberg -- single source of truth.
9. **Requires Cloud Resource Connection**: Must specify `WITH CONNECTION` at table creation.
10. **Time travel works within BigQuery**: But there is no fail-safe window (unlike standard tables).

## References

- [BigLake Iceberg Tables in BigQuery](https://docs.cloud.google.com/bigquery/docs/biglake-iceberg-tables-in-bigquery)
- [Manage Iceberg Metadata Snapshots](https://docs.cloud.google.com/bigquery/docs/manage-lakehouse-iceberg-rest-catalog-table-snapshots)
- [Read with Apache Spark](https://docs.cloud.google.com/bigquery/docs/read-lakehouse-iceberg-rest-catalog-tables-spark)
- [About Lakehouse Iceberg REST Catalog Tables](https://docs.cloud.google.com/biglake/docs/about-lakehouse-iceberg-rest-catalog-tables)
- [BigLake Tables Overview](https://docs.cloud.google.com/biglake/docs/biglake-tables)
- [BigLake Metastore](https://docs.cloud.google.com/bigquery/docs/about-blms)
- [Cloud Resource Connections](https://docs.cloud.google.com/bigquery/docs/create-cloud-resource-connection)
- [Time Travel](https://docs.cloud.google.com/bigquery/docs/time-travel)
- [Schema Evolution](https://docs.cloud.google.com/bigquery/docs/managing-table-schemas)

---

# 63. Dataproc

## Executive Summary

Dataproc is Google Cloud's fully managed service for running Apache Spark, Hadoop, Hive, Pig, and Presto workloads. It supports both **cluster-based** (Dataproc on Compute Engine) and **serverless** (Dataproc Serverless) execution models. Dataproc dramatically reduces the time and cost of managing big data infrastructure by provisioning clusters in seconds, supporting autoscaling, and integrating deeply with the GCP ecosystem (Cloud Storage, BigQuery, Bigtable, Pub/Sub). For the Professional Data Engineer exam, understanding when to use Dataproc vs. Dataflow vs. BigQuery and how to optimize cluster configurations is essential.

## Architecture

### Cluster Types

| Type | Configuration | Use Case |
|------|--------------|----------|
| **Standard** | 1 master + N workers (min 2 primary workers) | General-purpose Spark/Hadoop workloads |
| **High Availability (HA)** | 3 masters + N workers | Production workloads requiring master node failover |
| **Single Node** | 1 master, 0 workers | Development, testing, lightweight processing |

### Cluster Components

```
Master Node(s)
  - YARN ResourceManager
  - HDFS NameNode
  - Spark History Server
  - Hive Metastore (optional)
  - Component Gateway (optional)

Worker Nodes (Primary)
  - YARN NodeManager
  - HDFS DataNode
  - Spark Executors

Secondary Workers (Preemptible/Spot)
  - YARN NodeManager only
  - No HDFS DataNode
  - Can be removed at any time
```

### Dataproc Serverless

- **No cluster management**: Submit Spark jobs directly; infrastructure is auto-provisioned and auto-scaled.
- **Batch processing**: `gcloud dataproc batches submit spark ...`
- **Interactive**: Dataproc Serverless for Spark in Jupyter notebooks (via Vertex AI Workbench).
- **Pricing**: Per-second billing for resources consumed during job execution.
- **Auto-scaling**: Handled automatically by the service.

### Key Features

| Feature | Description |
|---------|-------------|
| **Autoscaling** | Policy-based scaling of worker nodes based on YARN metrics |
| **Initialization Actions** | Scripts executed on each node during cluster creation/scaling |
| **Component Gateway** | Secure HTTPS access to cluster web UIs (YARN, Spark History, etc.) via Apache Knox |
| **Dataproc Metastore** | Managed Hive Metastore (fully managed, SPANNER-backed) |
| **Optional Components** | Jupyter, Zeppelin, Hive, Presto, Ranger, Solr, Flink, etc. |
| **Custom Images** | Pre-configured VM images for faster cluster creation |
| **Workflow Templates** | Reusable multi-step job orchestration |
| **GPUs** | Attach accelerators (NVIDIA Tesla T4, V100, A100, etc.) for ML workloads |
| **Ephemeral Clusters** | Create clusters per job, delete after completion |
| **GCS Connector** | Native integration with Cloud Storage as HDFS replacement |

### Autoscaling

Autoscaling policies define how clusters scale based on YARN metrics:

- **Primary workers**: Can scale between min and max bounds.
- **Secondary workers**: Scale independently (typically use preemptible/Spot VMs).
- **Cooldown period**: Prevents rapid scaling oscillation.
- **Graceful decommissioning**: Ensures in-progress tasks complete before node removal.
- **Not available for single-node clusters** (cannot resize).
- **Available for HA clusters**.
- **Metrics**: Based on YARN pending memory, available memory, and container utilization.

### Initialization Actions

- Shell scripts stored in GCS, executed on every node during cluster creation and scaling.
- Run as root user.
- Default timeout: 10 minutes (configurable).
- **Best practice**: Copy scripts from public bucket to your own versioned GCS bucket. Never reference `gs://goog-dataproc-initialization-actions-*` directly in production.
- Node role detection via metadata: use `dataproc-role` metadata to run different logic on master vs workers.

### Dataproc Metastore

- Fully managed, serverless Hive Metastore service.
- Backed by Cloud Spanner for durability and availability.
- Compatible with Hive, Spark SQL, Presto/Trino, and other engines.
- Shared across multiple Dataproc clusters and Dataproc Serverless jobs.
- Supports Apache Iceberg tables.

### Component Gateway

- Provides secure HTTPS access to cluster web UIs (YARN, Spark History Server, HDFS NameNode, etc.).
- Uses Apache Knox as a proxy.
- Accessed via: `https://<cluster-uuid>-dot-<region>.dataproc.googleusercontent.com/`
- Authentication via OAuth 2.0 Bearer token in `Proxy-Authorization` header.
- Enable with `--enable-component-gateway` flag.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Fast cluster provisioning (~90 seconds) | Cluster management overhead (vs serverless) |
| Full Spark/Hadoop ecosystem | More complex than BigQuery for SQL workloads |
| Autoscaling support | Preemptible workers can be reclaimed |
| GCS integration replaces HDFS | HDFS-dependent workloads need adaptation |
| Serverless option available | Serverless has limited customization |
| Deep GCP integration | Requires Spark/Hadoop expertise |
| GPU support for ML | Higher cost than equivalent Dataflow for streaming |
| Ephemeral cluster pattern | Init actions add startup time |

### Dataproc vs Dataflow vs BigQuery

| Criteria | Dataproc | Dataflow | BigQuery |
|----------|----------|----------|----------|
| **Best for** | Existing Spark/Hadoop workloads, ML with Spark MLlib | Stream and batch ETL, new pipelines | SQL analytics, ad-hoc queries |
| **Programming model** | Spark (Python, Scala, Java, R) | Apache Beam (Java, Python, Go) | SQL |
| **Cluster management** | Customer (or Serverless) | Fully managed | Fully managed |
| **Streaming** | Spark Structured Streaming | First-class streaming | Streaming inserts, Pub/Sub subscriptions |
| **Auto-scaling** | Policy-based or Serverless | Automatic | Automatic |
| **ML support** | Spark MLlib, TensorFlow | TensorFlow (limited) | BigQuery ML |
| **Hadoop ecosystem** | Full | Partial (via connectors) | None |

## Pricing & Cost Optimization

### Pricing Model

- **Dataproc on Compute Engine**: Compute Engine VM costs + Dataproc cluster management fee (~$0.01/vCPU/hour premium).
- **Dataproc Serverless**: Per-second billing for vCPU, memory, and shuffle storage consumed.
- **Preemptible/Spot VMs**: Up to 60-91% discount for secondary workers.

### Cost Optimization Strategies

1. **Use ephemeral clusters**: Create per job, delete after completion.
2. **Use Dataproc Serverless** for intermittent or variable workloads.
3. **Configure autoscaling** to right-size clusters dynamically.
4. **Use preemptible/Spot VMs** for secondary workers (fault-tolerant workloads).
5. **Set `--delete-max-idle`** to auto-delete idle clusters (e.g., 30 minutes).
6. **Use GCS instead of HDFS** for persistent storage (ephemeral clusters + GCS = no data loss).
7. **Right-size VMs**: Use appropriate machine types for workload characteristics.
8. **Use local SSDs** for shuffle-heavy workloads instead of larger boot disks.
9. **Monitor with Cloud Monitoring**: Identify underutilized resources.
10. **Use committed use discounts** for sustained Dataproc usage.

## Limitations & Quotas

- **Cluster size**: Limited by Compute Engine quota for CPUs, disks, and IPs in the region.
- **Single-node clusters**: Cannot be resized or autoscaled.
- **Initialization action timeout**: Default 10 minutes (configurable per action).
- **Autoscaling**: Not available for single-node clusters. Clusters in ERROR state are not autoscaled.
- **Dataproc Serverless**: Limited customization (no init actions, no custom images, fewer optional components).
- **Component Gateway**: Only available on clusters with the flag enabled at creation.
- **Metastore**: One metastore service per Dataproc cluster. Metastore must be in the same region.
- **Image versions**: Must use supported image versions. EOL images cannot create new clusters.

## Security & Compliance

- **Kerberos**: Built-in support for Kerberos authentication on clusters.
- **CMEK**: Customer-managed encryption keys for cluster and job data.
- **VPC Service Controls**: Supported for Dataproc clusters.
- **Personal authentication**: OAuth-based user identity propagation to cluster.
- **IAM roles**: `dataproc.admin`, `dataproc.editor`, `dataproc.viewer`, `dataproc.worker`.
- **Confidential Computing**: Supported via `--confidential-compute` flag (SEV-compatible images).
- **Private IP clusters**: Clusters with internal-only IPs (no public internet access).
- **Ranger**: Optional component for fine-grained data access control.
- **Data lineage**: Automatic lineage capture for Spark and Hive via Dataplex integration.

## Operational Excellence & Reliability

1. **Use HA clusters** (3 masters) for production workloads.
2. **Store data in GCS**, not HDFS, for durability and ephemeral cluster support.
3. **Version initialization actions**: Always copy to your own versioned GCS bucket.
4. **Use custom images** for faster, more reliable cluster creation.
5. **Monitor cluster health**: Use Cloud Monitoring and Logging.
6. **Set up idle deletion**: `--delete-max-idle=30m` prevents forgotten clusters.
7. **Handle ERROR clusters**: Delete and recreate rather than attempting to fix.
8. **Test init actions**: Validate on dev clusters before production.
9. **Use workflow templates** for multi-step job orchestration.
10. **Consider Dataproc Serverless** to eliminate cluster management entirely.

## Best Practices

1. **Ephemeral clusters + GCS** is the recommended pattern: create cluster, run job, delete cluster.
2. **Decouple storage (GCS) from compute (Dataproc)** for flexibility and cost optimization.
3. **Use Dataproc Serverless** for Spark SQL/PySpark workloads that do not need custom cluster configs.
4. **Use autoscaling** for long-running clusters with variable workloads.
5. **Prefer preemptible/Spot VMs** for secondary workers in fault-tolerant workloads.
6. **Use Dataproc Metastore** for shared schema management across clusters.
7. **Enable Component Gateway** for secure web UI access without SSH tunneling.
8. **Use labels** for cost allocation and resource organization.
9. **Migrate from on-prem Hadoop** by moving data to GCS and using ephemeral Dataproc clusters.
10. **Use Dataproc Hub** or Vertex AI Workbench for interactive notebook access.

## Alternatives & Comparison

| Feature | Dataproc | Dataproc Serverless | Dataflow | Cloud Composer |
|---------|----------|-------------------|----------|----------------|
| Type | Managed clusters | Serverless Spark | Serverless Beam | Managed Airflow |
| Cluster management | Customer | None | None | Google-managed |
| Spark support | Full | PySpark, Spark SQL | Via SparkRunner (limited) | Via Dataproc operator |
| Hadoop support | Full | No | No | Via Dataproc operator |
| Streaming | Spark Streaming | No | Yes (native) | Orchestration only |
| Auto-scaling | Policy-based | Automatic | Automatic | Fixed infrastructure |
| GPUs | Yes | No | Yes (limited) | No |
| Best for | Existing Spark/Hadoop, ML | Ad-hoc Spark, SQL | New stream/batch ETL | Workflow orchestration |

## Exam Tips & Pitfalls

1. **Dataproc = existing Spark/Hadoop workloads**: If the question mentions existing Spark code, PySpark, Hadoop, or Hive, think Dataproc.
2. **Dataflow = new pipelines, streaming first**: If the question is about building new ETL, especially streaming, think Dataflow.
3. **Ephemeral clusters**: The recommended pattern for Dataproc. Create, run, delete.
4. **GCS replaces HDFS**: The #1 migration advice. Use `gs://` URIs instead of `hdfs://`.
5. **Autoscaling**: Based on YARN metrics. Not available for single-node clusters.
6. **Preemptible workers**: Secondary workers only, no HDFS DataNode. Good for cost savings in fault-tolerant jobs.
7. **Init actions**: Always copy to your own GCS bucket. Never reference public buckets in production.
8. **Dataproc Serverless**: No cluster management, auto-scaling, per-second billing. Best for variable/intermittent Spark workloads.
9. **Metastore**: Managed Hive Metastore backed by Spanner. Shared across clusters.
10. **Component Gateway**: Secure web UI access. Enable at cluster creation time.

## References

- [Dataproc Overview](https://docs.cloud.google.com/dataproc/docs/concepts/overview)
- [Dataproc Serverless](https://docs.cloud.google.com/dataproc-serverless/docs/overview)
- [Autoscaling](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/autoscaling)
- [Initialization Actions](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/init-actions)
- [Cluster Types](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/single-node-clusters)
- [Component Gateway](https://docs.cloud.google.com/dataproc/docs/concepts/accessing/dataproc-gateways)
- [Dataproc Metastore](https://docs.cloud.google.com/dataproc-metastore/docs/overview)
- [Custom Images](https://docs.cloud.google.com/dataproc/docs/guides/dataproc-images)
- [Dataproc Pricing](https://cloud.google.com/dataproc/pricing)
- [Workflow Templates](https://docs.cloud.google.com/dataproc/docs/concepts/workflows/overview)
- [High Availability Clusters](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/high-availability)

---

# 64. Pub/Sub

## Executive Summary

Cloud Pub/Sub is Google Cloud's fully managed, real-time messaging service that enables asynchronous communication between independent applications. It decouples senders (publishers) and receivers (subscribers) through a topic-subscription model. Pub/Sub guarantees **at-least-once delivery** by default and supports **exactly-once delivery** for pull subscriptions. It integrates deeply with GCP services including Dataflow, BigQuery, Cloud Storage, Cloud Run, and Cloud Functions. For the Professional Data Engineer exam, understanding Pub/Sub's delivery semantics, subscription types, ordering, dead letter topics, and when to use Pub/Sub vs. Pub/Sub Lite is critical.

## Architecture

### Core Components

```
Publisher --> [Topic] --> [Subscription 1] --> Subscriber A (Pull)
                    |
                    +--> [Subscription 2] --> Subscriber B (Push to Cloud Run)
                    |
                    +--> [Subscription 3] --> BigQuery Table (BigQuery subscription)
                    |
                    +--> [Subscription 4] --> GCS Bucket (Cloud Storage subscription)
```

1. **Topic**: Named resource to which publishers send messages. Messages are replicated across 3 zones within a region.
2. **Subscription**: Named resource representing a message stream delivered to subscribers. Each subscription receives a copy of every message published to the topic.
3. **Message**: Data (up to 10 MB) + optional attributes (key-value pairs, up to 100 attributes).

### Subscription Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Pull** | Subscriber actively polls for messages | Custom processing, Dataflow, long-running consumers |
| **Push** | Pub/Sub delivers to an HTTPS endpoint | Cloud Run, Cloud Functions, webhooks |
| **BigQuery** | Direct write to BigQuery table | Analytics ingestion without a subscriber |
| **Cloud Storage** | Write to GCS as files (Avro/text) | Data archival, batch processing |

### Delivery Semantics

#### At-Least-Once (Default)
- Every message is delivered at least once.
- Duplicates are possible. Subscribers should be idempotent.

#### Exactly-Once Delivery
- Available only for **pull subscriptions**.
- NOT available for push subscriptions (because push acknowledgment feedback loop is unreliable).
- Subscribers receive unique acknowledgment IDs; Cloud KMS ensures ack processing is exactly-once.
- **Performance impact**: Throughput is reduced. Ordered + exactly-once limits throughput to ~1,000 messages/sec per ordering key.

### Message Ordering

- Enabled per subscription with `enableMessageOrdering = true`.
- Messages with the **same ordering key** are delivered in order.
- Publisher must set ordering keys on messages.
- **Per-key ordering** (Pub/Sub) vs **per-partition ordering** (Pub/Sub Lite).
- **Throughput limit**: 1 MBps per ordering key.
- **Important**: Ordering is NOT preserved across different subscribers or across different ordering keys.

### Dead Letter Topics

- A subscription property (NOT a topic property).
- After configured max delivery attempts (5-100, default 5), undeliverable messages are forwarded to a dead letter topic.
- The original message is wrapped in a new message with source subscription attributes.
- Pub/Sub creates a new subscription on the dead letter topic for consuming forwarded messages.
- **Do NOT use with Dataflow** (Dataflow has its own retry mechanism; interaction is unpredictable).

### Message Filtering

- Subscription-level attribute-based filtering.
- Filter expressions on message attributes (NOT message body).
- Filtered-out messages are automatically acknowledged.
- Available for Pub/Sub only (NOT Pub/Sub Lite).

### Schema Validation

- Topics can enforce message schema (Avro or Protocol Buffer).
- Messages that don't match the schema are rejected at publish time.
- Schemas are versioned with revisions (up to 20 revisions per schema).
- Available for Pub/Sub only (NOT Pub/Sub Lite).

### BigQuery Subscriptions

- Direct delivery from Pub/Sub to BigQuery using the Storage Write API.
- Messages are batched and written to the table.
- Supports **use topic schema** or **use table schema** modes.
- Supports **write metadata** (adds Pub/Sub metadata columns).
- Supports **drop unknown fields** for schema flexibility.
- Does NOT support exactly-once (at-least-once only); use downstream deduplication in BigQuery.
- Lightweight alternative to Dataflow for simple Pub/Sub-to-BigQuery pipelines.

### Single Message Transforms (SMTs)

- Manipulate, validate, and filter messages inline as they stream through.
- Can be attached to subscriptions for lightweight modifications.
- Avoid using filter SMTs on subscriptions feeding Dataflow (interferes with autoscaling).

## Pub/Sub vs Pub/Sub Lite

| Feature | Pub/Sub | Pub/Sub Lite |
|---------|---------|-------------|
| Capacity | Auto-provisioned | Pre-provisioned |
| Pricing | Pay per use | Pay for provisioned capacity |
| Replication | 3 zones | 1-2 zones |
| Message routing | Global | Zonal or regional |
| Dead letter topics | Yes | No |
| Exactly-once | Yes | No |
| Message filtering | Yes | No |
| Schema validation | Yes | No |
| CMEK | Yes | No |
| Ordering | Per-key | Per-partition |
| Retention | Up to 31 days | Unlimited |
| Subscription types | Pull, Push, BigQuery, GCS | Standard, Export |
| Client libraries | 8+ languages | Java, Python, Go |

**When to use Pub/Sub Lite**: High-volume, cost-sensitive workloads where you can pre-estimate capacity and don't need global routing, filtering, or exactly-once delivery.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Fully managed, serverless | No guaranteed ordering without ordering keys |
| Auto-scales to any volume | Exactly-once only for pull subscriptions |
| Global message routing | 10 MB max message size |
| Multiple subscription types | Dead letter topics are approximate |
| Deep GCP integration | Push subscriptions need HTTPS endpoints |
| Schema validation | Message body filtering not supported (attributes only) |
| Exactly-once delivery option | Performance impact with exactly-once |

## Pricing & Cost Optimization

### Pub/Sub Pricing

- **Message delivery**: Per TB of data delivered (~$40/TB for first 10 TB, decreasing at scale).
- **Seek/snapshot storage**: Per GB-month of retained messages.
- **Topic message retention**: Per GB-month.
- **No charge**: First 10 GB per month is free tier.

### Cost Optimization Tips

1. **Use BigQuery subscriptions** instead of Dataflow for simple Pub/Sub-to-BigQuery without transformation.
2. **Use Cloud Storage subscriptions** for archival instead of custom subscribers.
3. **Filter at subscription level** to reduce downstream processing costs.
4. **Use Pub/Sub Lite** for high-volume, cost-sensitive workloads.
5. **Minimize message retention** to only what you need.
6. **Batch messages** where possible to reduce per-message overhead.
7. **Use compressed payloads** to reduce data volume charges.
8. **Monitor unacknowledged message backlog** to prevent storage cost spikes.

## Limitations & Quotas

### Resource Limits

| Resource | Limit |
|----------|-------|
| Topics per project | 10,000 |
| Subscriptions per project | 10,000 |
| Subscriptions per topic | 10,000 |
| Snapshots per project | 5,000 |
| Schemas per project | 10,000 |
| Revisions per schema | 20 |

### Message Limits

| Resource | Limit |
|----------|-------|
| Publish request size | 10 MB total |
| Messages per publish request | 1,000 |
| Message data size | 10 MB |
| Attributes per message | 100 |
| Attribute key size | 256 bytes |
| Attribute value size | 1,024 bytes |
| Ordering key throughput | 1 MBps per ordering key |

### Retention

- Topic message retention: Up to **31 days**.
- Subscription message retention (unacknowledged): **7 days** default.
- Subscription expiration: **31 days** of inactivity (default).

## Security & Compliance

- **IAM roles**: `pubsub.publisher`, `pubsub.subscriber`, `pubsub.editor`, `pubsub.admin`, `pubsub.viewer`.
- **CMEK**: Supported for Pub/Sub topics (NOT Pub/Sub Lite).
- **VPC Service Controls**: Supported.
- **Push authentication**: OIDC tokens for push subscription endpoints.
- **Message encryption**: All messages encrypted at rest and in transit by default. CMEK adds customer key control.
- **Access Transparency**: Supported for Pub/Sub (NOT Pub/Sub Lite).

## Operational Excellence & Reliability

1. **Monitor backlog**: Use `subscription/num_undelivered_messages` metric to detect processing lag.
2. **Set up dead letter topics** for all production subscriptions to capture unprocessable messages.
3. **Use exactly-once with caution**: Only when business logic requires it; impacts throughput.
4. **Configure retry policies**: Set appropriate minimum and maximum backoff.
5. **Set acknowledgment deadlines**: Match to your processing time (10 seconds to 600 seconds).
6. **Use message retention** for replay capability.
7. **Monitor exactly-once warning metrics**: Track `subscription/exactly_once_warning_count`.
8. **Use regional endpoints** for consistent routing when quota is region-specific.

## Best Practices

1. **Design idempotent subscribers**: Pub/Sub is at-least-once by default.
2. **Use ordering keys** only when ordering is truly required (reduces throughput).
3. **Use BigQuery subscriptions** for direct analytics ingestion without a processing pipeline.
4. **Use dead letter topics** for production subscriptions (but NOT with Dataflow).
5. **Set appropriate message retention** for replay scenarios.
6. **Use message filtering** to reduce subscriber processing load.
7. **Enable schema validation** for data quality at ingestion.
8. **Batch acknowledge messages** for better performance.
9. **Use StreamingPull** (not unary Pull) for low-latency message consumption.
10. **Monitor and alert on backlog growth** and acknowledgment rates.

## Alternatives & Comparison

| Feature | Pub/Sub | Kafka (Confluent on GCP) | Pub/Sub Lite | Amazon SNS/SQS |
|---------|---------|------------------------|-------------|----------------|
| Type | Managed messaging | Self/managed Kafka | Budget managed | AWS managed |
| Ordering | Per-key | Per-partition | Per-partition | FIFO queues |
| Exactly-once | Pull only | Transactions | No | SQS FIFO |
| Retention | 31 days | Configurable | Unlimited | 14 days (SQS) |
| Auto-scale | Yes | Manual/operator | No | Yes |
| BigQuery integration | Native | Via connectors | Via export | None |
| Pricing model | Pay per use | VM/cluster costs | Provisioned | Pay per use |

## Exam Tips & Pitfalls

1. **At-least-once is default**: Subscribers must be idempotent. Exactly-once is opt-in, pull-only.
2. **BigQuery subscription**: If the question says "stream messages directly to BigQuery without a processing pipeline," the answer is BigQuery subscription.
3. **Dead letter topics**: Set on the SUBSCRIPTION, not the topic. Min 5, max 100 delivery attempts.
4. **Ordering**: Requires ordering key on messages + `enableMessageOrdering` on subscription. Per-key, not global.
5. **Push vs Pull**: Push for serverless endpoints (Cloud Run, Functions). Pull for custom processors and Dataflow.
6. **Pub/Sub Lite**: Lower cost, pre-provisioned capacity, but fewer features (no filtering, no exactly-once, no dead letter).
7. **Do NOT use dead letter topics or exactly-once with Dataflow**: Dataflow has its own mechanisms.
8. **Do NOT use message ordering with Dataflow**: Ordering is not preserved through Beam transforms.
9. **Message filtering**: On ATTRIBUTES only, not message body.
10. **Schema validation**: Rejects non-conforming messages at PUBLISH time.

## References

- [Pub/Sub Overview](https://docs.cloud.google.com/pubsub/docs/overview)
- [Subscription Overview](https://docs.cloud.google.com/pubsub/docs/subscription-overview)
- [BigQuery Subscriptions](https://docs.cloud.google.com/pubsub/docs/bigquery)
- [Cloud Storage Subscriptions](https://docs.cloud.google.com/pubsub/docs/cloudstorage)
- [Exactly-Once Delivery](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)
- [Dead Letter Topics](https://docs.cloud.google.com/pubsub/docs/dead-letter-topics)
- [Message Ordering](https://docs.cloud.google.com/pubsub/docs/ordering)
- [Message Filtering](https://docs.cloud.google.com/pubsub/docs/filtering)
- [Choosing Pub/Sub or Pub/Sub Lite](https://docs.cloud.google.com/pubsub/docs/choosing-pubsub-or-lite)
- [Pub/Sub Quotas](https://docs.cloud.google.com/pubsub/quotas)
- [Pub/Sub Pricing](https://cloud.google.com/pubsub/pricing)
- [Streaming with Pub/Sub and Dataflow](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-with-cloud-pubsub)

---

# 65. Terraform / IaC for Data Infrastructure

## Executive Summary

Terraform is an open-source Infrastructure as Code (IaC) tool by HashiCorp that enables declarative provisioning and management of Google Cloud infrastructure. Using the **Google Cloud provider** (`hashicorp/google` and `hashicorp/google-beta`), you can manage BigQuery datasets/tables, Dataflow jobs, Cloud Composer environments, Pub/Sub topics, Cloud Storage buckets, Dataproc clusters, and virtually all GCP data services through version-controlled configuration files. For the Professional Data Engineer exam, understanding IaC principles, state management, and how Terraform fits into data infrastructure workflows is important for questions about automation, reproducibility, and operational best practices.

## Architecture

### How Terraform Works

```
1. Author Configuration (.tf files)
   |
   v
2. terraform init (download providers, initialize backend)
   |
   v
3. terraform plan (preview changes, generate execution plan)
   |
   v
4. terraform apply (provision resources via Google Cloud APIs)
   |
   v
5. State File (terraform.tfstate) -- maps config to real resources
   |
   v
6. Subsequent applies: compare config vs state, apply deltas
```

### Google Cloud Providers

| Provider | Description |
|----------|-------------|
| `hashicorp/google` | GA Google Cloud APIs |
| `hashicorp/google-beta` | Beta Google Cloud APIs |

Both are developed using **Magic Modules**, which generates provider code from a single codebase.

### State Management

- **Local state**: Default. `terraform.tfstate` stored on local filesystem. Not suitable for teams.
- **Remote state (GCS backend)**: Recommended for teams. Store state in a Cloud Storage bucket with versioning enabled.
- **State locking**: GCS backend supports state locking to prevent concurrent modifications.

```hcl
terraform {
  backend "gcs" {
    bucket = "my-project-tfstate"
    prefix = "env/prod"
  }
}
```

### Key Data Service Resources

| GCP Service | Terraform Resource | Key Configuration |
|-------------|-------------------|-------------------|
| BigQuery Dataset | `google_bigquery_dataset` | location, access, default_encryption, labels |
| BigQuery Table | `google_bigquery_table` | schema, time_partitioning, clustering, encryption |
| BigQuery Reservation | `google_bigquery_reservation` | slot_capacity, edition |
| Cloud Storage Bucket | `google_storage_bucket` | location, lifecycle_rule, versioning, encryption |
| Pub/Sub Topic | `google_pubsub_topic` | message_retention_duration, schema_settings |
| Pub/Sub Subscription | `google_pubsub_subscription` | ack_deadline, push_config, dead_letter_policy |
| Dataflow Job | `google_dataflow_job` | template_gcs_path, parameters, temp_gcs_location |
| Dataflow Flex Template | `google_dataflow_flex_template_job` | container_spec_gcs_path, parameters |
| Cloud Composer | `google_composer_environment` | node_config, software_config, pypi_packages |
| Dataproc Cluster | `google_dataproc_cluster` | cluster_config, autoscaling_config, init_actions |
| Dataproc Serverless Batch | `google_dataproc_batch` | pyspark_batch, runtime_config |
| Spanner Instance | `google_spanner_instance` | config, num_nodes, processing_units |
| Spanner Database | `google_spanner_database` | ddl, encryption_config |
| Bigtable Instance | `google_bigtable_instance` | cluster, display_name, instance_type |
| Cloud KMS Key | `google_kms_crypto_key` | rotation_period, purpose |
| VPC Service Controls | `google_access_context_manager_service_perimeter` | status, resources, restricted_services |

### Modules

Terraform modules encapsulate reusable infrastructure patterns:

- **Google-published modules**: [terraform-google-modules](https://github.com/terraform-google-modules) on GitHub.
- **Registry modules**: Available at [registry.terraform.io](https://registry.terraform.io/namespaces/terraform-google-modules).
- **Blueprints**: Google-provided opinionated deployable modules.

Key data-related modules:
- `terraform-google-modules/bigquery` -- BigQuery datasets and tables
- `terraform-google-modules/pubsub` -- Pub/Sub topics and subscriptions
- `terraform-google-modules/composer` -- Cloud Composer environments
- `terraform-google-modules/dataflow` -- Dataflow jobs
- `terraform-google-modules/project-factory` -- Project provisioning

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Declarative, reproducible infrastructure | Learning curve for HCL and Terraform concepts |
| Version-controlled infrastructure changes | State file management complexity |
| Multi-cloud support (not GCP-locked) | Some GCP features only available in beta provider |
| Plan before apply (preview changes) | Drift detection requires explicit `plan` |
| Module reuse reduces duplication | Module versioning needs discipline |
| Rich GCP provider coverage | Some resources have eventual consistency issues |
| Community and Google-supported modules | Import of existing resources can be complex |

### Terraform vs Alternatives

| Feature | Terraform | Cloud Deployment Manager | Pulumi | gcloud CLI scripts |
|---------|-----------|------------------------|--------|-------------------|
| Language | HCL | YAML/Jinja2/Python | Python/JS/Go/etc. | Shell |
| Multi-cloud | Yes | No (GCP only) | Yes | No |
| State management | Built-in | Google-managed | Built-in | None |
| Plan/preview | Yes | Yes | Yes | No |
| Community | Largest | Limited | Growing | N/A |
| Modules | Rich ecosystem | Templates | Component model | N/A |
| Google recommendation | Recommended | Being deprecated | Supported | Manual operations |

## Pricing & Cost Optimization

- **Terraform itself is free** (open source). Terraform Cloud/Enterprise has paid tiers.
- **GCS for state**: Minimal cost (storage + operations).
- **Cost optimization through IaC**:
  - Version-control infrastructure to prevent unauthorized resource creation.
  - Use Terraform to enforce lifecycle policies, auto-delete, and right-sizing.
  - Tag all resources with labels for cost allocation.
  - Use modules to standardize cost-efficient configurations.
  - Implement review processes for infrastructure changes (via PR reviews of .tf files).

## Limitations & Quotas

- **Provider API coverage**: Not all GCP features are immediately available in the Terraform provider. Beta features require the `google-beta` provider.
- **State file**: Single point of truth. Corruption or loss can be catastrophic. Always use remote state with versioning.
- **Import limitations**: Importing existing resources requires manual state mapping. Not all resource attributes are importable.
- **Eventual consistency**: Some GCP APIs have eventual consistency, causing Terraform to report errors on freshly created resources.
- **Large state files**: Very large deployments can have slow plan/apply times.
- **Destroy behavior**: `terraform destroy` deletes all managed resources. Protect critical resources with `lifecycle { prevent_destroy = true }`.

## Security & Compliance

- **Service account credentials**: Use Workload Identity Federation or service account keys for authentication. Never store keys in .tf files.
- **Sensitive values**: Use `sensitive = true` for variables. Store secrets in Secret Manager, not Terraform state.
- **State encryption**: GCS backend encrypts state at rest. Use CMEK for additional control.
- **Drift detection**: Regular `terraform plan` runs detect unauthorized changes.
- **Policy as Code**: Use Sentinel (Terraform Enterprise) or OPA/Conftest for policy enforcement.
- **Audit trail**: Git history of .tf files provides complete infrastructure change history.
- **Least privilege**: Terraform service account should have only required IAM roles.

## Operational Excellence & Reliability

1. **Use remote state (GCS)** with versioning and state locking.
2. **Pin provider versions** to minor versions (e.g., `~> 4.0.0`).
3. **Use separate state files** per environment (dev, staging, prod).
4. **Run `terraform plan`** in CI/CD before applying.
5. **Use environment directories**: Separate directories for dev/staging/prod, referencing shared modules.
6. **Expose outputs via remote state**: Allow other configurations to reference your resources.
7. **Never manually modify state**: Use `terraform state` commands if manipulation is needed.
8. **Use `lifecycle` blocks**: `prevent_destroy` for critical resources, `create_before_destroy` for zero-downtime updates.
9. **Implement CI/CD pipelines**: Use Cloud Build, GitHub Actions, or GitLab CI for automated plan/apply.
10. **Review plans before apply**: Mandatory human review for production changes.

## Best Practices

1. **One module per service**: Create reusable modules for BigQuery, Pub/Sub, Composer, etc.
2. **Environment separation**: Use directory-per-environment pattern, not workspaces for environment isolation.
3. **Pin versions**: Provider version, module version, and Terraform CLI version.
4. **Use `versions.tf`** file to declare required providers and versions.
5. **Use `variables.tf` and `outputs.tf`**: Clearly define inputs and outputs.
6. **Label all resources**: Use labels for cost allocation, environment, team, and application.
7. **Store state in GCS**: With versioning, encryption, and limited IAM access.
8. **Use data sources**: Reference existing resources without managing them.
9. **Avoid `terraform apply -auto-approve`** in production.
10. **Document modules**: Include README, examples, and variable descriptions.
11. **Use `terraform validate`** and `terraform fmt` in CI pipelines.
12. **Manage secrets outside Terraform**: Use Secret Manager, not variable files.

## Exam Tips & Pitfalls

1. **Terraform is Google's recommended IaC tool**: Cloud Deployment Manager is being deprecated. If the exam asks about IaC for GCP, think Terraform.
2. **State management**: Know that state should be stored in GCS with versioning. State file maps config to real resources.
3. **Declarative model**: You declare the desired end state; Terraform determines the operations needed.
4. **`plan` then `apply`**: Terraform previews changes before executing. This is a key advantage.
5. **Modules**: Encapsulate reusable patterns. Google provides many official modules.
6. **Provider versioning**: `google` for GA, `google-beta` for beta features.
7. **Lifecycle rules**: `prevent_destroy` protects against accidental deletion.
8. **Remote state**: Enables team collaboration and cross-configuration references.
9. **Import**: Existing resources can be imported into Terraform state, but it requires careful mapping.
10. **Not all resources are Terraform-friendly**: Some GCP resources (especially very new ones) may not be in the provider yet.

## References

- [Terraform on Google Cloud Overview](https://docs.cloud.google.com/docs/terraform/terraform-overview)
- [Terraform Best Practices](https://docs.cloud.google.com/docs/terraform/best-practices/root-modules)
- [Terraform FAQ](https://docs.cloud.google.com/docs/terraform/faq)
- [Store Terraform State in GCS](https://docs.cloud.google.com/docs/terraform/resource-management/store-state)
- [Managing Infrastructure as Code](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)
- [Terraform Modules and Blueprints](https://docs.cloud.google.com/docs/terraform/blueprints/terraform-blueprints)
- [Google Cloud Provider Registry](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [Terraform Google Modules GitHub](https://github.com/terraform-google-modules)
- [Terraform Samples](https://cloud.google.com/docs/samples?language=terraform)
- [Basic Commands](https://docs.cloud.google.com/docs/terraform/basic-commands)

---

# 66. Cost Optimization Across Data Services

## Executive Summary

Cost optimization in Google Cloud data services requires a multi-faceted approach spanning compute, storage, networking, and licensing. Key tools include BigQuery editions and pricing models, GCS lifecycle policies, committed use discounts (CUDs), billing export to BigQuery, budgets and alerts, and the FinOps hub. The Professional Data Engineer exam tests understanding of pricing models (on-demand vs. capacity-based), cost control mechanisms, and best practices for reducing costs without sacrificing performance or reliability.

## Architecture

### Cost Management Ecosystem

```
                    [FinOps Hub]
                    (Recommendations & Savings Tracking)
                         |
    +--------------------+--------------------+
    |                    |                    |
[Budgets &          [Billing Export      [CUD
 Alerts]             to BigQuery]       Recommendations]
    |                    |                    |
    v                    v                    v
[Programmatic       [Cost Analysis &     [Purchase
 Notifications]      Dashboards]          Commitments]
    |                    |                    |
    +--------------------+--------------------+
                         |
                [Resource Optimization]
                (Right-sizing, Lifecycle, Autoscaling)
```

### BigQuery Pricing Models

| Model | Description | Best For |
|-------|-------------|----------|
| **On-demand** | Pay per TB scanned (~$6.25/TB in US) | Variable/unpredictable workloads |
| **BigQuery Editions (PAYG)** | Pay-as-you-go slot pricing (Enterprise, Enterprise Plus, Standard) | Variable workloads needing more control |
| **Capacity Commitments** | Reserved slots for 1 or 3 years | Predictable, steady workloads |
| **Spend-based CUDs** | Commit to hourly spend across PAYG SKUs | Broad BigQuery usage across services |

#### BigQuery Editions

| Edition | Features | Use Case |
|---------|----------|----------|
| **Standard** | Basic features, auto-scaling | Cost-sensitive workloads |
| **Enterprise** | CMEK, streaming, BI Engine, data masking | Most production workloads |
| **Enterprise Plus** | All Enterprise + multi-region failover | Mission-critical workloads |

### Spend-Based CUDs for BigQuery

- **1-year commitment**: 10% discount on PAYG capacity.
- **3-year commitment**: 20% discount on PAYG capacity.
- Applies across ALL BigQuery PAYG SKUs in a region, including: BigQuery editions, Composer 3, Knowledge Catalog, Managed Spark.
- Purchased per region. Cannot be canceled after purchase.
- Measured in dollars per hourly discounted commitment.
- You pay the commitment even if actual usage is lower.

### Cloud Storage Cost Optimization

#### Storage Classes

| Class | Min Duration | Use Case | Price (US) |
|-------|-------------|----------|------------|
| Standard | None | Frequently accessed data | ~$0.020/GB/month |
| Nearline | 30 days | Once/month access | ~$0.010/GB/month |
| Coldline | 90 days | Once/quarter access | ~$0.004/GB/month |
| Archive | 365 days | Once/year access | ~$0.0012/GB/month |

#### Lifecycle Policies

Automate storage class transitions and object deletion:

```json
{
  "lifecycle": {
    "rule": [
      {
        "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
        "condition": {"age": 30}
      },
      {
        "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
        "condition": {"age": 90}
      },
      {
        "action": {"type": "Delete"},
        "condition": {"age": 365}
      }
    ]
  }
}
```

### Billing Export to BigQuery

- Export **standard usage**, **detailed usage**, and **pricing** data to BigQuery.
- Enables custom cost analysis, dashboards (via Looker Studio), and programmatic queries.
- Includes credits, labels, tags, and resource-level detail.
- **Enable as early as possible** -- data is only available from when export is enabled.
- Three export types:
  - **Standard usage cost**: Daily aggregated costs.
  - **Detailed usage cost**: Resource-level granular data.
  - **Pricing data**: SKU-level pricing information.

### Budgets and Alerts

- Set budgets at the billing account or project level.
- Default alert thresholds: 50%, 75%, 100%, 150% of budget.
- Can send email alerts to billing admins/users or custom Monitoring notification channels.
- **Programmatic notifications**: Use Pub/Sub to trigger Cloud Functions for automated responses (e.g., disable billing, restrict APIs).
- Budgets do NOT cap spending -- they are alerts only.

### FinOps Hub

- GA dashboard for monitoring savings, recommendations, and optimization goals.
- Shows CUD utilization and recommendations.
- Generates recommendations based on historical usage.
- Shows savings from CUDs, sustained use discounts, and other optimizations.

## Tradeoffs

| Optimization | Benefit | Risk |
|-------------|---------|------|
| On-demand pricing | No commitment, pay per use | Unpredictable costs at scale |
| Capacity commitments | Predictable, lower costs | Overcommitment if usage decreases |
| Spend-based CUDs | Broad discount across services | Must predict hourly spend accurately |
| GCS lifecycle policies | Automated storage cost reduction | Early deletion of needed data |
| BigQuery partitioning/clustering | Reduced scan costs | Schema design overhead |
| Preemptible/Spot VMs | Up to 91% discount | Instances can be preempted |
| Ephemeral clusters (Dataproc) | Pay only during job execution | Cluster startup overhead |
| Auto-scaling | Right-sized resources | May not scale fast enough for bursts |

## Pricing & Cost Optimization

### Cross-Service Optimization Strategies

#### BigQuery

1. **Use partitioned and clustered tables**: Reduces data scanned (and thus cost) for filtered queries.
2. **Set custom cost controls**: `maximum_bytes_billed` per query prevents expensive runaway queries.
3. **Use BigQuery BI Engine**: In-memory analysis for dashboards, reduces slot consumption.
4. **Prefer `SELECT specific_columns` over `SELECT *`**: Reduces bytes scanned.
5. **Use materialized views**: Pre-computed results reduce repeated computation costs.
6. **Consider editions**: For predictable workloads, editions + commitments are cheaper than on-demand.
7. **Use table expiration**: Auto-delete temporary and staging tables.
8. **Monitor with INFORMATION_SCHEMA**: Track query costs, slot usage, and storage.
9. **Use long-term storage pricing**: Tables not modified for 90+ days automatically get ~50% storage discount.

#### Cloud Storage

1. **Implement lifecycle policies**: Automate transitions to cheaper storage classes.
2. **Use Autoclass**: Automatic storage class management based on access patterns.
3. **Delete unnecessary versions**: Object versioning can multiply storage costs.
4. **Use requester-pays buckets**: For shared datasets, shift egress costs to consumers.
5. **Choose the right region**: Multi-region is more expensive than single-region.
6. **Compress data**: Reduce storage and egress costs.

#### Dataflow

1. **Use Streaming Engine**: Off-loads streaming state to a managed service, reducing worker costs.
2. **Right-size workers**: Use appropriate machine types and disk sizes.
3. **Use FlexRS** (Flexible Resource Scheduling) for batch jobs: Accepts delayed start for lower cost.
4. **Monitor autoscaling**: Ensure pipelines scale down when load decreases.

#### Dataproc

1. **Use ephemeral clusters**: Create per job, delete immediately after.
2. **Use preemptible/Spot VMs** for secondary workers.
3. **Set `--delete-max-idle`**: Auto-delete idle clusters.
4. **Use Dataproc Serverless** for intermittent Spark workloads.
5. **Use autoscaling policies**: Scale down during low-demand periods.

#### Pub/Sub

1. **Use BigQuery/GCS subscriptions**: Avoid running separate subscriber infrastructure.
2. **Filter at subscription level**: Avoid processing unnecessary messages.
3. **Use Pub/Sub Lite** for high-volume, cost-sensitive scenarios.
4. **Minimize message retention** to reduce storage costs.

#### Composer (Airflow)

1. **Right-size the environment**: Adjust node count and machine types.
2. **Use Composer 2/3**: More efficient resource utilization.
3. **Schedule environment shutdown** for dev environments outside business hours.

## Limitations & Quotas

- **Budgets are alerts only**: They do NOT automatically stop spending.
- **CUDs cannot be canceled**: Once purchased, you pay for the full term.
- **Billing export delay**: Standard cost data may have up to 24-hour delay.
- **GCS lifecycle policies**: Cannot transition to a higher storage class (e.g., Coldline to Standard).
- **BigQuery on-demand**: $6.25/TB first 1 TB free/month for analysis; no guaranteed capacity.
- **Organization policy propagation**: Up to 15 minutes for policy changes.

## Security & Compliance

- **Billing IAM roles**: Separate billing roles from resource management roles.
  - `roles/billing.admin`: Full billing management.
  - `roles/billing.viewer`: View-only access to billing data.
  - `roles/billing.user`: Associate projects with billing accounts.
- **Billing export**: Export to a separate analytics project with restricted access.
- **Tags for compliance**: Use resource tags/labels for cost attribution and compliance tracking.
- **Budget programmatic notifications**: Use Pub/Sub + Cloud Functions to automatically respond to budget alerts (e.g., disable APIs, notify stakeholders).

## Operational Excellence & Reliability

1. **Enable billing export to BigQuery immediately** when setting up any project.
2. **Set budgets for every project** with appropriate alert thresholds.
3. **Review FinOps hub monthly** for optimization recommendations.
4. **Conduct quarterly CUD reviews**: Assess commitment utilization and adjust.
5. **Implement cost anomaly detection**: Use the Anomalies dashboard or custom BigQuery queries.
6. **Automate cost controls**: Use programmatic budget notifications for automated responses.
7. **Use labels consistently**: Enforce labeling via organization policies for cost attribution.
8. **Review query costs in BigQuery**: Use `INFORMATION_SCHEMA.JOBS` to identify expensive queries.
9. **Monitor storage growth**: Set up alerts for rapid storage cost increases.
10. **Train teams on cost awareness**: Include cost impact in architecture reviews.

## Best Practices

1. **Start with on-demand, move to commitments** once usage patterns are established.
2. **Enable billing export to BigQuery on day one**.
3. **Set budgets with programmatic notifications** for automated cost control.
4. **Use GCS lifecycle policies** on every bucket with data retention requirements.
5. **Partition and cluster BigQuery tables** to minimize scan costs.
6. **Use `maximum_bytes_billed`** on BigQuery queries to prevent cost surprises.
7. **Label everything**: Projects, datasets, buckets, tables, clusters.
8. **Right-size compute resources**: Use autoscaling, serverless options, and preemptible VMs.
9. **Review CUD recommendations in FinOps hub** before purchasing.
10. **Use long-term storage pricing**: Don't modify old BigQuery tables unnecessarily.

## Alternatives & Comparison

| Approach | Scope | Automation | Impact |
|----------|-------|-----------|--------|
| Budgets & Alerts | Project/billing account | Alert-based | Awareness |
| Programmatic Notifications | Project/billing account | Fully automated | Cost control |
| CUDs | Service-specific | Manual purchase | Direct cost reduction |
| GCS Lifecycle | Per bucket | Fully automated | Storage cost reduction |
| BQ Partitioning/Clustering | Per table | Query-time | Compute cost reduction |
| Preemptible/Spot VMs | Per instance/cluster | Manual or autoscaling | Compute cost reduction |
| Serverless options | Per workload | Fully managed | Pay-per-use efficiency |
| FinOps Hub | Billing account | Recommendation-based | Strategic optimization |

## Exam Tips & Pitfalls

1. **Budgets do NOT stop spending**: They are alerts only. To stop spending, use programmatic notifications to disable billing.
2. **BigQuery on-demand vs editions**: On-demand charges per TB scanned. Editions charge for slots (compute capacity). Know when each is appropriate.
3. **Spend-based CUDs**: Apply across ALL BigQuery PAYG SKUs in a region (including Composer 3, Managed Spark).
4. **GCS Autoclass**: Automatically manages storage classes based on access patterns -- good answer for "minimize storage costs with minimal management."
5. **BigQuery long-term storage**: Tables not modified for 90+ days get automatic discount. Do NOT use INSERT to add data if it resets the modification timer unnecessarily.
6. **Partitioning + clustering**: The #1 answer for "reduce BigQuery query costs."
7. **`maximum_bytes_billed`**: Prevents individual queries from exceeding a cost threshold.
8. **Billing export to BigQuery**: Always enable. Used for detailed cost analysis and custom dashboards.
9. **Ephemeral Dataproc clusters**: The recommended pattern. Create, run job, delete.
10. **Labels**: Required for effective cost attribution across projects and teams.

## References

- [Cloud Billing Overview](https://docs.cloud.google.com/billing/docs/concepts)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)
- [BigQuery Committed Use Discounts](https://docs.cloud.google.com/bigquery/docs/bigquery-cud)
- [Cloud Storage Pricing](https://cloud.google.com/storage/pricing)
- [GCS Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [Budgets and Alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets)
- [Billing Export to BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery)
- [FinOps Hub](https://docs.cloud.google.com/billing/docs/how-to/finops-hub)
- [Programmatic Budget Notifications](https://docs.cloud.google.com/billing/docs/how-to/budgets-programmatic-notifications)
- [Committed Use Discounts Overview](https://docs.cloud.google.com/docs/cuds)
- [BigQuery Cost Controls](https://docs.cloud.google.com/bigquery/docs/custom-quotas)
- [Cost Anomalies](https://docs.cloud.google.com/billing/docs/how-to/manage-anomalies)

---

# 67. Vertex AI

## Executive Summary

Vertex AI is Google Cloud's unified, open platform for building, deploying, and scaling machine learning (ML) models and AI applications. It provides an end-to-end MLOps environment covering data preparation, model training (AutoML and custom), evaluation, deployment (online and batch inference), monitoring, and experiment tracking. Vertex AI also hosts the **Model Garden** with 200+ foundation models (including Gemini), supports **Vertex AI Pipelines** for workflow orchestration, **Vertex AI Workbench** for notebooks, **Model Registry** for lifecycle management, and **Feature Store** for feature serving. For the Professional Data Engineer exam, understanding Vertex AI's role in the ML workflow and its integration with BigQuery, Dataproc, and other data services is essential.

## Architecture

### ML Workflow on Vertex AI

```
Data Preparation --> Model Training --> Evaluation --> Deployment --> Monitoring
      |                   |                |              |              |
  Workbench          AutoML or         Model           Endpoints     Model
  Notebooks          Custom Training   Evaluation      (Online/Batch) Monitoring
      |                   |                |              |              |
  BigQuery +          Experiments +    Pipelines      Model          Drift &
  GCS + Dataproc      Hyperparameter                  Registry       Skew
                      Tuning (Vizier)                                Detection
```

### Core Components

#### Data Preparation
- **Vertex AI Workbench**: Managed JupyterLab notebooks for EDA and prototyping.
  - **Managed notebooks**: Fully managed, auto-scaling, integrated with GCS and BigQuery.
  - **User-managed notebooks**: More control, custom configurations.
- **Integrations**: Cloud Storage, BigQuery, Dataproc Serverless Spark for large-scale processing.

#### Model Training
| Option | Description | Use Case |
|--------|-------------|----------|
| **AutoML** | Code-free model training for tabular, image, text, video | Non-ML experts, rapid prototyping |
| **Custom Training** | Full control with your own code (TensorFlow, PyTorch, scikit-learn, XGBoost) | ML engineers, complex models |
| **Vertex AI Serverless Training** | On-demand compute for custom training | Variable workloads |
| **Vertex AI Training Clusters** | Reserved accelerator clusters for large-scale training | Large, predictable training jobs |
| **Ray on Vertex AI** | Managed Ray clusters for distributed Python/ML | Distributed training/processing |

#### Experiments & Hyperparameter Tuning
- **Vertex AI Experiments**: Track and compare different model architectures, hyperparameters, and training environments.
- **Vertex AI Vizier**: Black-box optimization service for hyperparameter tuning. Supports multi-objective optimization.
- **Vertex AI TensorBoard**: Track, visualize, and compare ML experiments.

#### Model Registry
- Central repository for managing ML model lifecycle.
- Supports versioning, aliases, and labels.
- Deploy models directly from registry to endpoints.
- Supports **AutoML models**, **custom models**, and **BigQuery ML models** (without export).
- Integration with Knowledge Catalog for cross-project model discovery.

#### Pipelines
- **Vertex AI Pipelines**: Orchestrate and automate ML workflows as reusable, reproducible pipelines.
- Built on **Kubeflow Pipelines** and **TFX (TensorFlow Extended)**.
- Supports **Google Cloud Pipeline Components** (pre-built components for GCP services).
- Pipeline metadata stored in **Vertex ML Metadata** for artifact lineage tracking.
- Can sync artifact lineage to Knowledge Catalog for global discovery.

#### Model Serving
| Mode | Description |
|------|-------------|
| **Online inference** | Real-time predictions via endpoints (prebuilt or custom containers) |
| **Batch inference** | Large-scale predictions on datasets |
| **Optimized TensorFlow Runtime** | Efficient TensorFlow model serving |
| **Vertex Explainable AI** | Understand model predictions with feature attributions |

#### Model Monitoring
- **Vertex AI Model Monitoring**: Detect training-serving skew and inference drift in deployed models.
- Automated alerts when data drift exceeds thresholds.
- Supports both tabular and unstructured data models.

#### Feature Store
- **Vertex AI Feature Store**: Centralized repository for organizing, storing, and serving ML features.
- Supports online (low-latency) and offline (batch) serving.
- Feature data backed by BigQuery.
- Integration with data lineage for feature provenance.

### Model Garden

- Curated catalog of **200+ models** including:
  - **Google foundation models**: Gemini, PaLM, Imagen, Codey.
  - **Partner models**: Anthropic Claude, Meta Llama, Mistral.
  - **Open models**: Community and open-source models.
- Models can be deployed to Vertex AI endpoints or fine-tuned.
- Access to underlying TPU/GPU infrastructure.

### Vertex AI Search

- Enterprise search powered by foundation models.
- Supports structured data (BigQuery), unstructured data (documents), and website data.
- Provides grounded answers with source citations.
- Use cases: internal knowledge bases, customer-facing search, document Q&A.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| End-to-end ML platform | Complex pricing model |
| AutoML for rapid prototyping | AutoML has limited customization |
| Unified model registry | Learning curve for full platform |
| Pipeline orchestration (Kubeflow) | Pipeline debugging can be challenging |
| Feature Store integration | Feature Store has additional costs |
| Model monitoring built-in | Monitoring setup requires configuration |
| BigQuery ML integration | Some model types not available in AutoML |
| Multi-framework support | Custom containers needed for non-standard frameworks |

## Pricing & Cost Optimization

### Pricing Components

| Component | Pricing Model |
|-----------|--------------|
| AutoML Training | Per node-hour |
| Custom Training | Per accelerator-hour (GPU/TPU) |
| Online Prediction | Per node-hour + per prediction |
| Batch Prediction | Per node-hour |
| Vertex AI Pipelines | Per pipeline run |
| Feature Store | Online serving: per GB-hour + per million reads; Offline: BigQuery costs |
| Workbench | Compute Engine VM pricing |
| Model Garden | Per-token or per-character for foundation models |
| Vertex AI Search | Per query + per document ingested |

### Cost Optimization Tips

1. **Use AutoML for prototyping** before investing in custom training.
2. **Right-size training VMs**: Use appropriate accelerator types and counts.
3. **Use preemptible/Spot VMs** for training when possible.
4. **Enable autoscaling** on prediction endpoints to match demand.
5. **Use batch prediction** instead of online prediction for non-real-time use cases.
6. **Leverage BigQuery ML** for SQL-based models to avoid separate training infrastructure.
7. **Use Vertex AI Workbench managed notebooks** with auto-shutdown for dev.
8. **Monitor endpoint utilization**: Scale down or delete underutilized endpoints.
9. **Use Model Garden's smaller models** when full-size foundation models are overkill.
10. **Use Vertex AI training clusters** for large-scale jobs to optimize GPU utilization.

## Limitations & Quotas

- **AutoML limitations**: Limited hyperparameter control, fixed architectures, supported data types only.
- **Pipeline complexity**: Kubeflow pipelines have a learning curve; component versioning can be tricky.
- **Feature Store**: Online serving has latency constraints; feature freshness depends on sync frequency.
- **Model size limits**: Deployment model size limits vary by prediction machine type.
- **Regional availability**: Not all features available in all regions.
- **Quota limits**: Training job quotas, endpoint quotas, and GPU/TPU quotas are per-project per-region.
- **BigQuery ML integration**: Not all model types supported for Vertex AI deployment.

## Security & Compliance

- **IAM roles**: `aiplatform.user`, `aiplatform.admin`, `aiplatform.viewer`, and many resource-specific roles.
- **CMEK**: Supported for training data, model artifacts, and pipeline metadata.
- **VPC Service Controls**: Supported for Vertex AI services.
- **Private endpoints**: Deploy models to VPC-peered endpoints for network isolation.
- **Data residency**: Training and prediction can be constrained to specific regions.
- **Model governance**: Model Registry provides versioning and lifecycle management.
- **Explainability**: Vertex Explainable AI provides feature attribution for model transparency.

## Operational Excellence & Reliability

1. **Use Vertex AI Pipelines** for reproducible ML workflows.
2. **Track experiments**: Use Vertex AI Experiments to compare model versions.
3. **Register all models**: Use Model Registry for version control and deployment tracking.
4. **Enable model monitoring**: Detect drift and skew before it impacts predictions.
5. **Use Feature Store**: Centralize features for consistency across training and serving.
6. **Automate retraining**: Trigger pipeline runs based on monitoring alerts or schedules.
7. **Use traffic splitting**: Gradually shift traffic between model versions for safe rollouts.
8. **Monitor prediction latency**: Set up alerts for endpoint performance degradation.
9. **Sync with Knowledge Catalog**: Enable lineage tracking for pipeline artifacts.
10. **Use managed notebooks**: Avoid notebook server management overhead.

## Best Practices

1. **Start with AutoML** for rapid baseline, then iterate with custom training.
2. **Use Vertex AI Pipelines** for all production ML workflows (not ad-hoc notebook runs).
3. **Separate training and serving concerns**: Different IAM roles, different endpoints.
4. **Version everything**: Models, datasets, features, and pipeline definitions.
5. **Monitor continuously**: Deploy model monitoring with every production endpoint.
6. **Use Feature Store** for features shared across multiple models or teams.
7. **Leverage BigQuery ML** for SQL-native model training when appropriate.
8. **Use training clusters** for large-scale distributed training.
9. **Implement A/B testing**: Use traffic splitting for model comparison in production.
10. **Document model lineage**: Use Vertex ML Metadata and Knowledge Catalog.

## Alternatives & Comparison

| Feature | Vertex AI | SageMaker (AWS) | Azure ML | BigQuery ML |
|---------|-----------|----------------|----------|-------------|
| Managed service | Fully managed | Fully managed | Fully managed | Fully managed |
| AutoML | Yes | Yes (Autopilot) | Yes (AutoML) | Yes (limited) |
| Custom training | Full framework support | Full framework support | Full framework support | SQL only |
| Model Garden | 200+ models | JumpStart | Model catalog | N/A |
| Pipelines | Kubeflow-based | SageMaker Pipelines | Azure ML Pipelines | Scheduled queries |
| Feature Store | Yes | Yes | Yes | BigQuery tables |
| Notebook | Workbench | Studio Notebooks | Compute Instances | BigQuery notebooks |
| Foundation models | Gemini, PaLM, etc. | Bedrock | Azure OpenAI | Gemini in BQ |
| ML on SQL data | BigQuery ML integration | Redshift ML | Synapse ML | Native |

## Exam Tips & Pitfalls

1. **Vertex AI = end-to-end ML**: If the question asks about a complete ML platform, model training, deployment, or monitoring, think Vertex AI.
2. **AutoML vs Custom Training**: AutoML for rapid prototyping, limited data, or non-ML users. Custom for full control.
3. **BigQuery ML vs Vertex AI**: BigQuery ML for SQL-native models (linear regression, logistic regression, matrix factorization). Vertex AI for custom deep learning, computer vision, NLP.
4. **Model Registry**: Central repository for all models. Supports BigQuery ML models without export.
5. **Pipelines**: Built on Kubeflow. Used for reproducible ML workflows. NOT Cloud Composer (which is general-purpose orchestration).
6. **Feature Store**: Centralized feature management for online and offline serving. Backed by BigQuery.
7. **Model Monitoring**: Detect training-serving skew and data drift. Separate from general Cloud Monitoring.
8. **Vertex AI Experiments**: Compare model versions and hyperparameters. Different from A/B testing on endpoints.
9. **Ray on Vertex AI**: For distributed Python/ML workloads using the Ray framework.
10. **Vertex AI Search**: Enterprise search with grounded answers. Different from Vertex AI for ML training.

## References

- [Vertex AI Overview](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-unified-platform)
- [Vertex AI MLOps](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-mlops)
- [AutoML](https://docs.cloud.google.com/vertex-ai/docs/training-overview#automl)
- [Custom Training](https://docs.cloud.google.com/vertex-ai/docs/training/overview)
- [Model Registry](https://docs.cloud.google.com/vertex-ai/docs/model-registry/introduction)
- [Vertex AI Pipelines](https://docs.cloud.google.com/vertex-ai/docs/pipelines/introduction)
- [Vertex AI Experiments](https://docs.cloud.google.com/vertex-ai/docs/experiments/intro-vertex-ai-experiments)
- [Model Garden](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-unified-platform#model-garden)
- [Feature Store](https://docs.cloud.google.com/vertex-ai/docs/featurestore/overview)
- [Model Monitoring](https://docs.cloud.google.com/vertex-ai/docs/model-monitoring/overview)
- [Vertex AI Workbench](https://docs.cloud.google.com/vertex-ai/docs/workbench/introduction)
- [Vertex Explainable AI](https://docs.cloud.google.com/vertex-ai/docs/explainable-ai/overview)
- [Ray on Vertex AI](https://docs.cloud.google.com/vertex-ai/docs/open-source/ray-on-vertex-ai/overview)
- [Vertex AI Search](https://docs.cloud.google.com/generative-ai-app-builder/docs/enterprise-search-introduction)

---

# 68. Document AI

## Executive Summary

Document AI is Google Cloud's document understanding platform that transforms unstructured data from documents (PDFs, images, scanned forms) into structured data using machine learning. It provides pre-built processors for common document types (invoices, receipts, tax forms, bank statements), customizable extractors for domain-specific documents, and OCR capabilities. Document AI processes documents through an API-based workflow: you create a processor, send documents for processing, and receive structured JSON output with extracted entities, text, tables, and form fields. For the Professional Data Engineer exam, understanding when and how to use Document AI for data extraction pipelines is important.

## Architecture

### Processing Pipeline

```
Input Document            Processor                    Structured Output
(PDF, Image, TIFF) -->  [Document AI API] -->  [Document Object (JSON)]
                              |                         |
                         Enterprise OCR              Entities
                         Form Parser                 Key-Value Pairs
                         Custom Extractor            Tables
                         Layout Parser               Text + Layout
                         Specialized Parsers         Confidence Scores
```

### Processor Categories

| Category | Purpose | Processors |
|----------|---------|-----------|
| **Digitize** | Extract text and layout | Enterprise Document OCR |
| **Extract** | Extract structured data | Form Parser, Layout Parser, Custom Extractor, Specialized Parsers |
| **Classify** | Classify and split documents | Custom Classifier, Custom Splitter |

### Processor Types

#### Enterprise Document OCR
- Extracts text and layout information from any document.
- Supports image quality analysis.
- Handles printed and handwritten text.
- Supports embedded text extraction from digital PDFs (native PDF parsing).
- Advanced versioning for consistent, frozen OCR outputs.

#### Form Parser
- Extracts key-value pairs (KVP), tables, selection marks (checkboxes).
- Detects up to 11 generic entities automatically.
- No schema specification needed -- model auto-detects form elements.
- Works on structured forms.

#### Layout Parser
- Transforms documents into structured representations.
- Extracts paragraphs, tables, lists, headings, page headers/footers.
- Creates **context-aware chunks** for GenAI and retrieval-augmented generation (RAG).
- Ideal for feeding document content into LLMs.

#### Custom Extractor
Three modeling options:

| Method | Description | Training Data Needed | Layout Variation |
|--------|-------------|---------------------|-----------------|
| **Foundation model (GenAI)** | Zero-to-few-shot prediction based on generative AI | 0-50+ documents | High to low |
| **Custom model** | Traditional ML model trained on your data | 10-100+ documents | Low to medium |
| **Template** | Fixed layout extraction | 3 documents minimum | None |

- Foundation model is recommended as the **first option** for all variable layouts.
- Supports document-level prompts (up to 500 characters) for extraction hints.
- Custom model supports HITL integration for quality assurance.

#### Custom Classifier
- Classifies documents by type.
- Useful for document routing in processing pipelines.

#### Custom Splitter
- Splits multi-document PDFs into individual documents.
- Identifies document boundaries within a single file.

#### Specialized (Pre-trained) Parsers
- **Invoice Parser**: Header and line-item extraction from invoices.
- **Expense Parser**: Receipt and expense report extraction.
- **Bank Statement Parser**: Bank statement data extraction.
- **Pay Stub Parser**: Payroll document extraction.
- **Tax form parsers**: 1040, W-2, 1099, and other US tax forms.
- **Contract parser**: Legal contract analysis.
- **Lending parsers**: Mortgage and lending document processing.
- Can be **uptrained** to improve quality or add support for unsupported languages.

### Processing Modes

| Mode | Description | Page Limits |
|------|-------------|------------|
| **Online (Synchronous)** | Immediate response, single document | 15 pages (30 with imageless mode) |
| **Batch (Asynchronous)** | Process multiple documents, results in GCS | 100-1,000 pages (varies by processor) |

### Human-in-the-Loop (HITL)

**Note: HITL is deprecated as of January 16, 2024, and will no longer be available after January 16, 2025.**

- Previously enabled human verification and correction of extracted data.
- Supported confidence threshold filters, labeler pool management, analytics.
- For new implementations, Google recommends working with certified partners (Devoteam, Searce, Quantiphi).
- Custom solutions can be built using Document AI API + human review workflows.

### Document AI Warehouse

**Note: Document AI Warehouse is deprecated as of January 16, 2024.**

- Previously provided document storage, search, and management capabilities.
- For new implementations, consider Knowledge Catalog or custom solutions.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Pre-built processors for common documents | HITL and Warehouse deprecated |
| Foundation model for custom extraction | Custom model training requires labeled data |
| Handles printed + handwritten text | Page limits for online processing |
| Schema-free form parsing | Complex document layouts may need custom extraction |
| Multi-language support | Not all languages supported for all processors |
| Uptraining for specialized parsers | Uptraining requires labeled examples |
| Layout Parser for GenAI/RAG | Public preview for Layout Parser |
| CMEK support | Custom extractor training has costs |

## Pricing & Cost Optimization

### Pricing Model

- Charged per page processed.
- Different rates for different processor types.
- Online and batch processing charged at different rates.
- First 1,000 pages/month free for most processors.

### Approximate Pricing (varies by processor)

| Processor | Price per 1,000 pages |
|-----------|----------------------|
| Enterprise OCR | ~$1.50 |
| Form Parser | ~$30 |
| Custom Extractor | ~$30-65 |
| Specialized Parsers | ~$10-65 |

### Cost Optimization Tips

1. **Use batch processing** for large volumes (lower per-page cost).
2. **Start with Form Parser** before custom extractor if the document is a standard form.
3. **Use foundation model** for custom extraction first (fewer training documents needed).
4. **Filter documents** before sending to Document AI (only process relevant pages).
5. **Use imageless mode** for digital PDFs (up to 30 pages online vs 15 standard).
6. **Upwork pre-trained parsers** instead of building custom from scratch.
7. **Monitor usage** to stay within free tier when possible.

## Limitations & Quotas

### Processing Limits

| Processor Type | Online (Sync) | Batch (Async) | Imageless Mode (Online) |
|---------------|---------------|---------------|------------------------|
| Enterprise OCR | 15 pages | 500 pages | 30 pages |
| Form Parser | 15 pages | 100 pages | 30 pages |
| Layout Parser | 15 pages | 500 pages | 30 pages |
| Custom Extractor | 15 pages | 200 pages | 30 pages |
| Custom Classifier | 15 pages | 200 pages | 30 pages |
| Custom Splitter | 15 pages | 1,000 pages | 30 pages |

### Other Limitations

- Custom Extractor with checkboxes: Max 10 pages (online and batch).
- Schema size (definition field): 300 KB max.
- Document-level prompt: 500 characters max.
- Supported file types: PDF, TIFF, GIF, JPEG, PNG, BMP, WebP.
- Maximum file size: 20 MB for online, varies for batch.
- Some processor versions are region-specific.

## Security & Compliance

- **IAM roles**:
  - `roles/documentai.admin`: Full management of processors.
  - `roles/documentai.viewer`: View processors and results.
  - `roles/storage.admin`: For managing input/output storage.
- **CMEK**: Supported for custom extractor processor data (Google-managed or customer-managed encryption).
- **VPC Service Controls**: Supported since June 2021 (GA).
- **Data residency**: Processors are regional; data is processed in the selected region.
- **Data processing**: Subject to Google Cloud Data Processing and Security Terms.
- **Cross-project access**: Supported with additional IAM configuration for the Document AI service agent.

## Operational Excellence & Reliability

1. **Version pin processors**: Use specific processor versions for production stability.
2. **Monitor processing errors**: Set up alerts on processing failure rates.
3. **Use batch processing for large volumes**: More efficient and cost-effective.
4. **Build custom review workflows**: Since HITL is deprecated, implement your own review pipeline.
5. **Test with diverse documents**: Validate processor accuracy with representative samples.
6. **Schedule batch jobs**: Use Cloud Workflows or Composer for automated processing pipelines.
7. **Handle rate limits gracefully**: Implement exponential backoff for API calls.
8. **Store results in BigQuery**: Parse Document AI JSON output into structured BigQuery tables.

## Best Practices

1. **Choose the right processor**: Use the decision flowchart -- OCR for text, Form Parser for forms, Custom Extractor for domain-specific documents.
2. **Start with foundation model** for custom extraction before investing in custom model training.
3. **Uptrain pre-trained parsers** rather than building custom from scratch when a close match exists.
4. **Use Layout Parser for GenAI/RAG pipelines**: Creates context-aware chunks for LLM consumption.
5. **Implement confidence threshold filtering**: Only send low-confidence extractions for human review.
6. **Build end-to-end pipelines**: Document AI + Cloud Functions + BigQuery for automated processing.
7. **Use batch processing** for document backlogs and high-volume processing.
8. **Monitor extraction quality**: Track accuracy metrics and retrain/uptrain when quality degrades.
9. **Handle multi-page documents**: Use Custom Splitter to identify document boundaries before extraction.
10. **Keep processor versions stable**: Don't auto-update processor versions in production.

## Alternatives & Comparison

| Feature | Document AI | Amazon Textract | Azure Form Recognizer | Tesseract OCR |
|---------|------------|----------------|----------------------|--------------|
| Managed service | Yes | Yes | Yes | No (open source) |
| Pre-built parsers | 25+ specialized | Limited | Pre-built models | OCR only |
| Custom extraction | Foundation model + custom | Custom queries | Custom models | No |
| GenAI integration | Layout Parser (RAG) | Queries API | GPT-based extraction | No |
| Form parsing | Yes (auto-detect) | Yes | Yes | No |
| Table extraction | Yes | Yes | Yes | No |
| Handwriting | Yes | Yes | Yes | Limited |
| Multi-language | 200+ languages (OCR) | Limited | Limited | 100+ |
| Batch processing | Yes | Yes | Yes | Manual |
| Pricing | Per page | Per page | Per page | Free |

## Exam Tips & Pitfalls

1. **Document AI = structured data extraction from documents**: If the question mentions extracting data from PDFs, invoices, receipts, or scanned documents, think Document AI.
2. **Processor selection**: Know the difference between OCR (text extraction), Form Parser (key-value pairs), and Custom Extractor (domain-specific entities).
3. **Foundation model is recommended first** for custom extraction: Requires fewer training documents.
4. **Layout Parser for GenAI**: Creates context-aware chunks for RAG and LLM pipelines.
5. **HITL is deprecated**: Do not select HITL as a current solution. Recommend partner-built review workflows.
6. **Document AI Warehouse is deprecated**: Do not select it. Use Knowledge Catalog or GCS + BigQuery.
7. **Batch vs Online**: Online for real-time, single-document processing. Batch for high-volume, asynchronous.
8. **Page limits**: 15 pages online (30 with imageless mode for digital PDFs). Much higher for batch.
9. **Uptraining**: Improve pre-trained parsers with your own labeled data rather than starting from scratch.
10. **Integration pattern**: Document AI -> Cloud Functions/Workflows -> BigQuery is a common pipeline.

## References

- [Document AI Overview](https://docs.cloud.google.com/document-ai/docs/overview)
- [Document AI Documentation](https://docs.cloud.google.com/document-ai/docs)
- [Full Processor and Detail List](https://docs.cloud.google.com/document-ai/docs/processors-list)
- [Extracting Data Overview](https://docs.cloud.google.com/document-ai/docs/extracting-overview)
- [Custom Extractor](https://docs.cloud.google.com/document-ai/docs/ce-mechanisms)
- [Layout Parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk)
- [Form Parser](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_form-parser)
- [Enterprise Document OCR](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_doc-ocr)
- [Quotas and Limits](https://docs.cloud.google.com/document-ai/limits)
- [Pricing](https://docs.cloud.google.com/document-ai/pricing)
- [Deprecations](https://docs.cloud.google.com/document-ai/docs/deprecation)
- [HITL Overview (Deprecated)](https://docs.cloud.google.com/document-ai/docs/hitl)
- [Supported File Types](https://docs.cloud.google.com/document-ai/docs/file-types)
- [Supported Languages](https://docs.cloud.google.com/document-ai/docs/languages)

