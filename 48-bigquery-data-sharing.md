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
