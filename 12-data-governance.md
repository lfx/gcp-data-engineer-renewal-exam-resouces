# Data Governance on Google Cloud Platform

## Executive Summary

Data governance on GCP encompasses the policies, processes, and technologies that ensure data is managed securely, meets quality standards, and complies with regulations throughout its lifecycle. GCP provides a comprehensive governance stack centered on **Dataplex Knowledge Catalog** for metadata governance, **BigQuery** for access control enforcement (column-level security via policy tags, row-level security via access policies, and dynamic data masking), **Sensitive Data Protection (DLP)** for classification, **Data Lineage API** for tracking data movement, and **IAM** for identity-based access control. Together, these services enable organizations to implement data stewardship, enforce least-privilege access, track lineage end-to-end, classify sensitive data, and maintain compliance. Understanding the interplay between these services -- particularly column-level security, row-level security, and data masking -- is critical for the Professional Data Engineer exam.

---

## Architecture

### GCP Data Governance Stack

```
+-----------------------------------------------------------------------+
|                        Data Governance Layer                           |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  | Knowledge Catalog |  | Sensitive Data    |  | Data Lineage API  |  |
|  | (Metadata Gov)    |  | Protection (DLP)  |  | (Lineage Tracking)|  |
|  +-------------------+  +-------------------+  +-------------------+  |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  | Policy Tags &     |  | Row-Level         |  | Dynamic Data      |  |
|  | Column-Level      |  | Security          |  | Masking           |  |
|  | Security          |  | (Access Policies) |  | (Masking Rules)   |  |
|  +-------------------+  +-------------------+  +-------------------+  |
|                                                                       |
|  +-------------------+  +-------------------+  +-------------------+  |
|  | IAM               |  | VPC Service       |  | Cloud Audit       |  |
|  | (Identity-Based)  |  | Controls          |  | Logs              |  |
|  +-------------------+  +-------------------+  +-------------------+  |
+-----------------------------------------------------------------------+
```

### Column-Level Security (Policy Tags)

Column-level security restricts access to specific columns using **policy tags** organized in **taxonomies**:

1. **Create a taxonomy** (e.g., "Business Criticality") with policy tags (e.g., "High", "Medium")
2. **Assign policy tags to columns** via schema annotations
3. **Enforce access control** on the taxonomy
4. **Grant `Fine-Grained Reader` role** on specific policy tags to authorized users

Key points:
- Only ONE policy tag per column
- Enforced at query time in addition to dataset-level ACLs
- Users need BOTH dataset permission AND policy tag permission
- Policy tags work with both Data Catalog API and Knowledge Catalog

### Row-Level Security (Row Access Policies)

Row-level security filters table rows based on user identity:

```sql
CREATE ROW ACCESS POLICY region_filter
ON project.dataset.table
GRANT TO ("user:analyst@example.com", "group:us-team@example.com")
FILTER USING (region = "US");
```

Key characteristics:
- One table can have **multiple** row access policies
- Works like a WHERE clause: matches data VISIBLE to grantees
- Users NOT in any grantee list see NO rows
- Supports **subquery-based policies** referencing lookup tables
- Coexists with column-level security and dataset/table/project-level access

### Dynamic Data Masking

Data masking obscures sensitive column data while allowing access to surrounding data:

**Two approaches**:
1. **Policy tag-based masking**: Create taxonomy > policy tags > data policies with masking rules > assign to columns
2. **Direct column masking** (Preview): Apply data policy directly to a column without taxonomies

**Masking options**:
- `NULL`: Replace with null
- `DEFAULT_VALUE`: Replace with type-specific default
- `SHA256`: Hash the value
- `ALWAYS_NULL`: Always return null
- `DATE_YEAR_MASK`: Mask date to year only
- `Custom masking routine`: User-defined function (UDF)

**Role interaction**:
- `Fine-Grained Reader` --> sees unmasked (original) data
- `Masked Reader` --> sees masked data
- Neither role --> access denied

### Data Lineage

Data Lineage tracks where data comes from, how it's transformed, and where it moves:

**Automatic lineage sources**:
| Service | Lineage Coverage |
|---------|-----------------|
| **BigQuery** | Copy jobs, load jobs, DDL (CREATE TABLE AS SELECT, CREATE VIEW, etc.), DML (INSERT, MERGE, UPDATE, DELETE) |
| **Cloud Composer** | Environment-level lineage integration |
| **Cloud Data Fusion** | Pipeline lineage |
| **Dataflow** | Job lineage events |
| **Dataproc** | Spark and Hive lineage |
| **Looker** (Preview) | BigQuery source lineage |
| **Vertex AI** | Artifacts, parameters, models, datasets, pipeline components |

**Custom lineage**: Use the Data Lineage API for unsupported sources, or import OpenLineage events.

**Lineage levels**: Table-level and column-level lineage supported.

### Sensitive Data Protection (DLP)

Sensitive Data Protection classifies and protects sensitive data:

- **Inspection**: Scan BigQuery, GCS, Datastore for 150+ built-in infoTypes (SSN, credit cards, emails, etc.)
- **De-identification**: Tokenize, mask, or encrypt sensitive values
- **Custom infoTypes**: Regular expressions, dictionaries, metadata labels
- **Inspection templates**: Reusable scan configurations
- **Data profiles**: Automated profiling of BigQuery tables at org/folder/project level with sensitivity and risk scoring

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Column-level security vs. authorized views** | Policy tags on columns | Authorized views filtering columns | Policy tags are more granular and reusable; Views are flexible but harder to manage at scale |
| **Row-level security vs. separate tables** | Row access policies | Store each audience's data in separate tables | RLS is more flexible and centralized; Separate tables provide strongest isolation but duplicate data |
| **Row-level security vs. authorized views** | Row access policies | Authorized views with WHERE clauses | RLS is enforced at the engine level; Views can be vulnerable to crafted queries and side-channel attacks |
| **Data masking vs. column-level security** | Masking (show obscured data) | Full column access denial | Masking lets users see structure/patterns; Full denial is more secure but reduces usability |
| **Automatic lineage vs. manual lineage** | Enable Data Lineage API (auto) | Use Data Lineage API manually | Auto covers integrated services; Manual needed for custom sources but requires code |
| **DLP inspection vs. Dataplex profiling** | Sensitive Data Protection | Dataplex data profiling | DLP for PII/sensitivity detection; Dataplex for statistical profiling. Use both together. |
| **Policy tag-based masking vs. direct column masking** | Taxonomy + policy tags + data policies | Data policy directly on column | Policy tag-based is GA and supports column-level security simultaneously; Direct is simpler but Preview |

---

## Pricing & Cost Optimization

### Cost Components

| Service | Pricing Model |
|---------|--------------|
| **Column-level security** | No additional cost (BigQuery feature) |
| **Row-level security** | No additional cost (BigQuery feature) |
| **Data masking** | No additional cost (BigQuery feature) |
| **Data lineage** | Per lineage events processed (Knowledge Catalog pricing) |
| **Sensitive Data Protection** | Per GB inspected (~$1-3/GB depending on method) |
| **Knowledge Catalog metadata** | Per metadata storage volume |
| **Policy tags/taxonomies** | No additional cost (Data Catalog feature) |

### Optimization Strategies

1. **Control lineage ingestion**: Disable lineage for development projects or high-volume workloads that don't need tracking
2. **Use SDP sampling**: For large tables, sample data for inspection instead of scanning 100%
3. **Reuse inspection templates**: Create templates once, reuse across jobs to avoid redundant configuration
4. **Limit lineage scope**: Enable Data Lineage API only on production projects to avoid unnecessary billing
5. **Use custom execution identity**: Route profiling/quality scan costs through BigQuery for unified billing
6. **Organize policy tags hierarchically**: Use taxonomy hierarchy to manage many columns with few tags

---

## Limitations & Quotas

### Column-Level Security
- Only ONE policy tag per column
- May not be available with certain BigQuery edition reservations
- Policy tags are regional resources

### Row-Level Security
- Not compatible with Legacy SQL (must use GoogleSQL)
- Cannot apply to JSON columns
- Wildcard table queries not supported
- Cannot reference tables that themselves have row-level security
- 100 MB limit on subquery results per policy
- Not compatible with table sampling or table previewing
- Subquery row access policies not compatible with BigQuery Storage Read API
- Cannot apply to temporary tables

### Data Masking
- Up to 9 data policies per policy tag (1 reserved for column-level security)
- Custom masking UDF must be pre-created
- Data masking only compatible with non-subquery row access policies

### Data Lineage
- BigQuery lineage appears within 24 hours after job completion
- Lineage not recorded for BigQuery Data Transfer Service recurring load jobs
- Enabled per-project (not per-service) -- enabling triggers lineage for ALL integrated services
- Column-level lineage in Preview for some sources

### Data Lineage API Quotas

| Quota | Default |
|-------|---------|
| Read requests per project per user per region per minute | 1,000 |
| Write requests per project per user per region per minute | 6,000 |
| OpenLineage requests per project per user per region per minute | 3,000 |

---

## Security & Compliance

### Defense-in-Depth Access Control

```
Project-level IAM (coarse)
  |
  v
Dataset-level ACLs
  |
  v
Table-level IAM
  |
  v
Column-level security (policy tags)
  |
  v
Row-level security (access policies)
  |
  v
Data masking (masked values)
```

Each layer is **additive**: a user needs permissions at ALL applicable levels.

### Compliance Capabilities

- **Data classification**: Use SDP to auto-classify data with sensitivity and risk scores
- **Data residency**: BigQuery datasets and GCS buckets are regional; choose locations for compliance
- **Encryption**: BigQuery encrypts all data at rest and in transit; CMEK supported
- **Audit logging**: Cloud Audit Logs record all data access and admin activities
- **VPC Service Controls**: Create security perimeters around data services
- **Data stewardship**: Use Knowledge Catalog business glossaries and aspects to document data ownership and responsibilities

### Key IAM Roles for Governance

| Role | Purpose |
|------|---------|
| `datacatalog.categoryAdmin` (Data Catalog Policy Tag Admin) | Create/manage taxonomies and policy tags, set IAM on tags |
| `datacatalog.categoryFineGrainedReader` (Fine-Grained Reader) | Access data in columns with policy tags |
| `bigquery.maskedReader` (Masked Reader) | Access masked data in columns |
| `bigquery.admin` / `bigquery.dataOwner` | Create data policies, manage access |
| `bigquerydatapolicy.admin` (Data Policy Admin) | Create/manage masking data policies |
| `datalineage.viewer` (Data Lineage Viewer) | View lineage graphs |
| `dataplex.catalogViewer` (Catalog Viewer) | View catalog entries and lineage details |

---

## Operational Excellence & Reliability

### Lineage Operations

- **Enable per-project**: `gcloud services enable datalineage.googleapis.com`
- **Control lineage ingestion**: Configure at organization, folder, or project level. First explicit configuration in the hierarchy takes effect.
- **OpenLineage integration**: Import lineage events from external tools via OpenLineage standard
- **SQL display**: Custom lineage processes can include a `sql` key in attributes for code visualization in lineage graphs

### Governance Monitoring

- **Audit logs**: Monitor data access patterns for compliance
- **Data quality scans**: Integrate with Dataplex auto data quality for continuous validation
- **Policy propagation**: Dataplex propagates lake-level security policies to all managed resources and monitors for external changes
- **Alert on policy changes**: Use Cloud Monitoring to alert on IAM policy modifications

### BigLake Integration

Upgrade Cloud Storage assets from external tables to **BigLake tables** to enable:
- Row-level security
- Column-level security
- Column data masking
- Fine-grained access control on data lake files

---

## Best Practices

1. **Implement defense-in-depth**: Layer project > dataset > table > column > row access controls for comprehensive security
2. **Use policy tags for sensitive columns**: Create a classification taxonomy (e.g., PII-High, PII-Medium, Public) and apply consistently
3. **Combine column security with masking**: Use Fine-Grained Reader for full access users and Masked Reader for users who need structure but not raw values
4. **Enable data lineage on production projects**: Auto-track data movement for compliance and troubleshooting
5. **Use row-level security for multi-tenant tables**: Instead of separate tables per tenant, use row access policies with subquery-based lookup tables
6. **Classify data with SDP before applying controls**: Run SDP inspection to identify sensitive columns, then apply policy tags based on findings
7. **Assign Masked Reader at data policy level**: Not at project level, to prevent over-permissioning
8. **Use TRUE filter for service accounts**: Grant service accounts the TRUE filter for operations requiring full table access (e.g., table copying, ETL)
9. **Document governance with Knowledge Catalog**: Use business glossaries, aspects, and entry links to document data ownership, classification, and usage policies
10. **Manage quality rules as code**: Use Dataplex auto data quality with YAML-based rule configuration and version control

---

## Alternatives & Comparison

| Feature | BigQuery Native (Policy Tags + RLS) | Authorized Views | Separate Tables | BigLake + Dataplex |
|---------|-------------------------------------|-----------------|-----------------|-------------------|
| **Column security** | Policy tags | Column selection in view | Different tables per audience | Policy tags on BigLake tables |
| **Row security** | Row access policies | WHERE clause in view | Separate tables | Row access policies |
| **Data masking** | Dynamic masking rules | Masking in view SQL | N/A | Dynamic masking |
| **Flexibility** | High | High | Low | Highest |
| **Security** | Strong | Moderate (side-channel risks) | Strongest (full isolation) | Strong |
| **Management overhead** | Low | Medium (many views) | High (data duplication) | Low |
| **Best for** | Most use cases | Ad-hoc sharing | External partners | Data lake governance |

### Sensitive Data Protection vs. Dataplex Profiling

| Capability | Sensitive Data Protection | Dataplex Data Profiling |
|-----------|--------------------------|------------------------|
| **PII detection** | 150+ infoTypes (SSN, CC, email, etc.) | Basic sensitivity detection |
| **Statistical profiling** | Risk and sensitivity scores | Full column statistics (min, max, distribution) |
| **De-identification** | Tokenization, masking, encryption | N/A |
| **Custom patterns** | Custom infoTypes (regex, dictionary) | N/A |
| **Scope** | BigQuery, GCS, Datastore | BigQuery, Iceberg |
| **Best for** | Compliance, PII protection | Data understanding, quality rules |

---

## Exam Tips & Pitfalls

1. **Column-level security uses policy tags; row-level security uses access policies**: These are two completely different mechanisms. Don't confuse them.
2. **Fine-Grained Reader sees raw data; Masked Reader sees masked data; No role = denied**: This three-tier interaction is heavily tested.
3. **Only ONE policy tag per column**: You cannot apply multiple policy tags to the same column. Use taxonomy hierarchy instead.
4. **Row access policies use GoogleSQL only**: Legacy SQL is NOT supported. Queries with Legacy SQL against RLS tables will fail.
5. **Data lineage is project-level, not service-level**: Enabling the Data Lineage API enables lineage for ALL integrated services in that project, not just one.
6. **BigQuery lineage has 24-hour delay**: Lineage information appears within 24 hours after the BigQuery job completes.
7. **TRUE filter for service accounts**: For ETL/service operations needing full table access, grant a row access policy with a TRUE filter. Otherwise, the service account sees no rows.
8. **Subquery RLS policies are NOT compatible with Storage Read API**: The BigQuery Storage Read API only supports simple filter predicates in row access policies.
9. **Authorized views vs. RLS tradeoff**: Both can be vulnerable to side-channel attacks. RLS provides better security for dashboards with mixed-permission users. Separate tables are best for complete isolation (e.g., external partners).
10. **Policy tags = Data Catalog API (unchanged)**: Policy tag and taxonomy APIs remain in Data Catalog and do NOT need migration to Knowledge Catalog.
11. **Data masking is additive to column-level security**: Masking is applied ON TOP of row-level security. A masked user sees filtered rows with masked values.
12. **SDP for PII, Dataplex for stats**: If the question asks "find SSNs or credit card numbers," the answer is Sensitive Data Protection. If it asks "understand data distribution," the answer is Dataplex profiling.
13. **Upgrade external tables to BigLake for governance**: External tables don't support column-level or row-level security. BigLake tables do.
14. **Up to 9 data policies per policy tag**: With 1 reserved for column-level access control, leaving 8 for masking rules.
15. **Data lineage supports OpenLineage**: If you already use OpenLineage, you can import events into Knowledge Catalog.

---

## References

- [Introduction to Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security-intro)
- [Restricting Access with Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security)
- [Introduction to Row-Level Security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Managing Row-Level Security](https://docs.cloud.google.com/bigquery/docs/managing-row-level-security)
- [Introduction to Data Masking](https://docs.cloud.google.com/bigquery/docs/column-data-masking-intro)
- [Mask Column Data](https://docs.cloud.google.com/bigquery/docs/column-data-masking)
- [Best Practices for Policy Tags](https://docs.cloud.google.com/bigquery/docs/best-practices-policy-tags)
- [About Data Lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [Data Lineage Considerations](https://docs.cloud.google.com/dataplex/docs/lineage-considerations)
- [Track Lineage Quickstart](https://docs.cloud.google.com/dataplex/docs/track-lineage-quickstart)
- [Use Data Lineage](https://docs.cloud.google.com/dataplex/docs/use-lineage)
- [Lake Security (Dataplex)](https://docs.cloud.google.com/dataplex/docs/lake-security)
- [BigQuery Data Governance Overview](https://docs.cloud.google.com/bigquery/docs/data-governance)
- [Sensitive Data Protection Overview](https://docs.cloud.google.com/sensitive-data-protection/docs/sensitive-data-protection-overview)
- [Creating Inspection Templates (SDP)](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-templates-inspect)
- [Data Profiles for BigQuery (SDP)](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles)
- [OpenLineage Integration](https://docs.cloud.google.com/dataplex/docs/open-lineage)
- [Best Practices for Row-Level Security](https://docs.cloud.google.com/bigquery/docs/best-practices-row-level-security)
