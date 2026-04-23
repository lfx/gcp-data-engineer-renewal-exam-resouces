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
