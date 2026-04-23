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
