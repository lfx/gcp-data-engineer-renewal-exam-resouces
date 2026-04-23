# 21. BigQuery -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

BigQuery is Google Cloud's fully managed, serverless enterprise data warehouse designed for analytics at petabyte scale. It separates storage and compute, allowing each to scale independently. BigQuery uses a columnar storage format called **Capacitor** and a distributed query engine derived from Google's **Dremel** technology. It supports standard SQL (GoogleSQL), integrates with the broader GCP ecosystem, and offers features like partitioning, clustering, materialized views, BI Engine, scheduled queries, external/federated tables, and multiple pricing models (on-demand and capacity-based via editions).

BigQuery is the centerpiece of the GCP analytics stack and a heavily tested topic on the Professional Data Engineer exam.

---

## Architecture

### Separation of Storage and Compute
- **Storage layer**: Data is stored in Google's distributed file system (Colossus) using the **Capacitor** columnar format. Data is automatically compressed, encrypted, replicated, and distributed across availability zones. Designed for 99.999999999% (11 nines) annual durability.
- **Compute layer**: Query processing uses a Dremel-derived execution engine. Queries are converted into an execution plan with **stages** composed of **steps**. Stages run in parallel using a **distributed shuffle** architecture (Dremel/Jupiter network). BigQuery dynamically modifies query plans at runtime, can add stages, use speculative execution, and repartition for optimal parallelization.
- **Slots**: A slot is a virtual CPU used to execute queries. BigQuery automatically determines how many slots a query uses. On-demand projects get up to 2,000 slots per project / 20,000 per organization. Capacity-based pricing gives explicit control over slot allocation.

### Query Execution Flow
1. SQL statement is parsed and converted to an execution graph of stages.
2. Stages are composed of execution steps (scan, filter, aggregate, join, sort, etc.).
3. Stages communicate via a fast distributed memory shuffle layer.
4. BigQuery can run multiple stages concurrently and dynamically rebalance work.
5. Results are gathered and returned to the client.

### Key Components
- **Dremel Engine**: The query execution engine; massively parallel, tree-based architecture.
- **Capacitor Format**: Advanced columnar format with encoding statistics, dictionary encoding, run-length encoding, and compression used at query time for optimal plan generation.
- **Jupiter Network**: Petabit bisection bandwidth connecting compute and storage.
- **Borg**: Google's cluster management system scheduling query workers.

---

## Key Features

### Partitioning
Divides tables into segments to reduce data scanned and improve query performance.

| Type | Description |
|------|-------------|
| **Time-unit column** | Partition on DATE, TIMESTAMP, or DATETIME column. Supports hourly, daily, monthly, yearly granularity. |
| **Ingestion time** | Automatic partitioning based on when data is ingested. Uses `_PARTITIONTIME` / `_PARTITIONDATE` pseudo-columns. |
| **Integer range** | Partition on an INTEGER column with defined start, end, and interval. |

**Limitations**:
- Only one partitioning column per table.
- Cannot convert non-partitioned to partitioned tables directly (must CREATE TABLE ... AS SELECT).
- Partitioning column must be top-level (not nested in STRUCT).
- Legacy SQL does not support partitioned tables.
- Max 4,000 partitions per partitioned table.
- Special partitions: `__NULL__` and `__UNPARTITIONED__`.

### Clustering
- Sort data within partitions by up to 4 columns.
- BigQuery automatically re-clusters in the background.
- Reduces data scanned when filters match clustering columns.
- Benefits apply to tables > 1 GB.
- Can be combined with partitioning for fine-grained optimization.
- **Partitioning vs. Sharding**: Always prefer partitioning over date-sharded tables. Sharded tables have higher overhead (schema copies, permission checks per table).

### Materialized Views
- Precomputed results of a query cached for fast retrieval.
- Automatically refreshed (asynchronous full refresh) unless disabled.
- BigQuery rewrites queries to use materialized views when beneficial (automatic rewriting).
- Each base table limited to 100 materialized views per project, 500 per organization.
- Support column-level and row-level security (with caveats).
- When base table has row-level security, querying the materialized view has the same performance as querying the base table directly (no speedup).
- Can be combined with BI Engine for optimal dashboard performance.

### BI Engine
- In-memory analysis service that accelerates SQL queries by intelligently caching frequently used data.
- **Vectorized runtime**: Operates on batches of data, uses SIMD, dictionary/run-length encoding.
- Works with any tool that uses the BigQuery API (Looker, Tableau, Power BI, custom apps via REST/JDBC/ODBC).
- Integrates with authorized views, column-level security, data masking.
- **Reservations**: Memory allocation at project+location level. Supports preferred tables to prioritize specific tables.
- Available in Enterprise and Enterprise Plus editions (not Standard).
- **Best practices**: Pre-join/pre-aggregate data; minimize joins; use materialized views as input.
- **Limitations**: JSON columns not supported; all tables in a JOIN must be preferred; views cannot be added to preferred tables list directly.

### Scheduled Queries
- Automate recurring queries on a defined schedule (via BigQuery Data Transfer Service infrastructure).
- Can write results to destination tables (append or overwrite).
- Not subject to load job limits.
- Support parameterized queries with `@run_time` and `@run_date`.

### External Tables
- Query data stored outside BigQuery (GCS, Google Drive, Bigtable, Cloud SQL) without loading it.
- **Read-only**: Cannot modify via DML.
- No caching of results for non-Cloud Storage sources (charged per query).
- Performance is slower than native BigQuery storage.
- Do not support clustering; limited partitioning (Hive-style on GCS).
- Cannot use wildcard tables or export directly.
- BI Engine does not accelerate external tables.
- Max 16 concurrent queries against Bigtable external sources.
- For governance and fine-grained security, upgrade to **BigLake tables**.

### Federated Queries
- Query external data sources (Cloud SQL, AlloyDB, Spanner) directly from BigQuery using `EXTERNAL_QUERY()`.
- Read-only; DML/DDL not supported on the external source.
- Max 10 unique connections per query.
- Cross-region federated queries limited to 1 TB/day per project.
- Performance depends on external source optimization and proximity.
- Recommended to query read replicas for workload isolation.
- `maximum_bytes_billed` not supported for federated queries.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| Serverless | Zero infrastructure management | Less control over compute resources (no VM tuning) |
| Separation of storage/compute | Independent scaling, pay only for what you use | Slot contention possible in on-demand mode under heavy load |
| Columnar storage | Extremely fast analytics | Not optimized for OLTP / point lookups / frequent small updates |
| On-demand pricing | Simple, no commitment | Costs can be unpredictable for large/complex queries |
| Capacity pricing | Predictable costs, workload management | Requires capacity planning; unused slots still cost money (baseline) |
| Partitioning + Clustering | Dramatic cost/performance improvement | Must be designed upfront; only 1 partition column, max 4 cluster columns |
| External tables | Query without loading data | Slower performance; no caching; limited security features |

---

## Pricing & Cost Optimization

### Compute Pricing Models

| Model | How It Works | Best For |
|-------|-------------|----------|
| **On-demand** | $6.25/TiB scanned (first 1 TiB/month free) | Ad-hoc, unpredictable workloads |
| **Standard edition** | Autoscaling slots only; slot-hours billed (1 min minimum) | Simple, cost-conscious workloads |
| **Enterprise edition** | Baseline + autoscaling; 1yr (20% discount) or 3yr (40% discount) commitments | Production workloads needing BI Engine, advanced features |
| **Enterprise Plus** | Same as Enterprise + managed DR, Assured Workloads | Mission-critical, compliance-driven workloads |

### Storage Pricing
- **Active storage**: ~$0.02/GB/month (data modified in last 90 days).
- **Long-term storage**: ~$0.01/GB/month (data not modified for 90+ days) -- automatic, no action needed.
- Two billing models per dataset: **Logical** (uncompressed) or **Physical** (compressed + time travel + fail-safe overhead).

### Cost Optimization Strategies
1. **Partition and cluster tables** to reduce bytes scanned.
2. **Use `SELECT` only needed columns** -- avoid `SELECT *` in columnar storage.
3. **Preview data** with `LIMIT` on table preview, not `SELECT * ... LIMIT N` (still scans all data in on-demand).
4. **Set custom quotas** per project/user to cap daily TiB processed.
5. **Use materialized views** for repeated expensive queries.
6. **Use BI Engine** for dashboard acceleration.
7. **Monitor slot usage** via INFORMATION_SCHEMA and Cloud Monitoring.
8. **Leverage long-term storage** pricing by not touching old data.
9. **Use capacity-based pricing** for predictable, high-volume workloads.
10. **Avoid cross-region data movement** where possible.

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| On-demand slots per project | 2,000 (burst capable) |
| On-demand slots per organization | 20,000 |
| Query execution time | 6 hours (retried up to 3 times) |
| Queued interactive queries | 1,000 per project |
| Queued batch queries | 20,000 per project |
| Query usage per day (on-demand) | 200 TiB default (configurable) |
| Cross-region federated query bytes/day | 1 TB |
| Cross-cloud transferred bytes/day | 1 TB |
| Partitions per partitioned table | 4,000 |
| Materialized views per base table | 100/project, 500/organization |
| Multi-statement transaction table mutations | 100 tables |
| Multi-statement transaction partition mods | 100,000 |
| Concurrent Bigtable external queries | 16 |
| Concurrent remote function queries | 10 |

---

## Security & Compliance

- **Encryption**: Data encrypted at rest (Google-managed, CMEK, or Cloud KMS). Encryption in transit by default.
- **IAM**: Dataset-level, table-level, column-level, and row-level access control.
- **Column-level security**: Policy tags via Data Catalog; controls who can see specific columns.
- **Row-level security**: Filter policies that restrict which rows a user can see. Uses GoogleSQL predicates.
- **Dynamic data masking**: Mask column values for unauthorized users while still allowing query access.
- **Authorized views/datasets**: Share views without granting access to underlying tables.
- **VPC Service Controls**: Restrict BigQuery API access to defined perimeters; compatible with column-level security.
- **Audit logging**: All policy tag checks logged in Cloud Logging. Query logs available via INFORMATION_SCHEMA.
- **Assured Workloads**: Enterprise Plus supports FedRAMP, CJIS, IL4, ITAR compliance controls.
- **Data residency**: Choose dataset location; data stays in specified region/multi-region.

---

## Operational Excellence & Reliability

- **SLO**: 99.99% for Enterprise and Enterprise Plus editions; 99.9% for Standard edition.
- **Managed disaster recovery**: Enterprise Plus edition supports cross-region failover.
- **Automatic storage replication**: Data replicated across multiple availability zones.
- **Slot autoscaling**: Capacity-based reservations automatically scale compute up/down.
- **Workload management**: Reservations isolate workloads; idle slots shared automatically.
- **Query queues**: Interactive and batch queues with configurable concurrency targets.
- **Monitoring**: Cloud Monitoring integration, INFORMATION_SCHEMA views (JOBS, JOBS_BY_USER, SESSIONS, BI_CAPACITIES, etc.).
- **Time travel**: Query historical data up to 7 days (configurable 2-7 day window). Fail-safe provides additional 7 days (non-configurable).

---

## Best Practices

1. **Schema design**: Use partitioning + clustering for all large tables. Choose partition column based on most common filter (usually date/time).
2. **Query optimization**: Filter on partitioned and clustered columns early. Avoid `SELECT *`. Use approximate aggregation functions when exact precision is not needed.
3. **Cost control**: Set per-project and per-user daily quotas. Use `--dry_run` to estimate query costs before executing.
4. **Data loading**: Prefer bulk loads (GCS) over streaming for cost. Use Avro/Parquet/ORC for faster loads. Streaming inserts have additional per-row costs.
5. **Materialized views**: Use for frequently run dashboard queries, especially with BI Engine. Create on pre-joined/flattened data.
6. **External tables**: Use BigLake tables instead of basic external tables when governance is needed. Enable metadata caching for better performance.
7. **Federated queries**: Query read replicas to avoid impacting production. Be aware of cross-region limits.
8. **Avoid anti-patterns**: No DML-heavy OLTP workloads. Do not use BigQuery as a transactional database. Avoid excessive table sharding.

---

## Alternatives & Comparison

| Feature | BigQuery | Snowflake | Amazon Redshift | Azure Synapse |
|---------|----------|-----------|-----------------|---------------|
| Architecture | Serverless, separated storage/compute | Serverless option, separated | MPP with RA3 nodes | Serverless and dedicated pools |
| Storage | Capacitor columnar on Colossus | Micro-partitions on S3 | Columnar on managed storage | Columnar on ADLS |
| Pricing | On-demand (per TiB) or slot-hours | Credit-based | Per-node-hour or serverless | DWU-based |
| Scaling | Automatic (serverless) | Warehouse resizing | Cluster resize (minutes-hours) | Scale up/down |
| ML integration | BigQuery ML (in-warehouse) | Snowpark | Redshift ML | Synapse ML |
| Streaming | Native streaming API, CDC | Snowpipe | Kinesis integration | Event Hubs integration |

**Within GCP**:
- **Bigtable**: Use for low-latency key-value / wide-column NoSQL workloads.
- **Spanner**: Use for globally distributed relational OLTP.
- **AlloyDB**: Use for PostgreSQL-compatible HTAP workloads.
- **Cloud SQL**: Use for simple relational workloads with smaller data volumes.

---

## Exam Tips & Pitfalls

1. **Partitioning vs. Clustering**: Know when to use each. Partitioning reduces data scanned via pruning; clustering sorts within partitions. Use both for optimal performance. Only 1 partition column, up to 4 clustering columns.
2. **On-demand vs. Editions**: On-demand charges per TiB scanned. Editions charge per slot-hour. For predictable workloads with many queries, editions are cheaper. On-demand is simpler for ad-hoc.
3. **Slots are shared**: In on-demand mode, slots are shared across all queries in a project. If one query is slow, it may be competing for slots.
4. **External tables are read-only**: No DML, no export, no clustering, no BI Engine. Use BigLake for governance.
5. **Federated queries**: Know the 1 TB/day cross-region limit and 10 connections per query limit.
6. **Materialized views**: Auto-rewritten by the optimizer. Cannot be used with row-level security without performance penalty.
7. **BI Engine**: Not available in Standard edition. Preferred tables must include ALL tables in a JOIN.
8. **Streaming vs. batch**: Streaming inserts have a small per-row cost and a brief buffer period. Batch loads from GCS are free (compute only for on-demand).
9. **Time travel**: Default 7 days (configurable 2-7). Fail-safe adds 7 more days (not configurable, not queryable -- only for Google support recovery).
10. **Storage billing models**: Logical vs. Physical. Physical billing includes compressed data + time travel + fail-safe overhead but at a lower per-byte rate.
11. **Scheduled queries**: Use BigQuery Data Transfer Service infrastructure but are NOT load jobs. They count as query jobs.
12. **INFORMATION_SCHEMA**: Know key views -- JOBS, JOBS_BY_USER, TABLE_STORAGE, PARTITIONS, COLUMNS -- for monitoring and optimization.

---

## References

- [BigQuery Documentation](https://docs.cloud.google.com/bigquery/docs)
- [BigQuery Storage Overview](https://docs.cloud.google.com/bigquery/docs/storage_overview)
- [Understanding Slots](https://docs.cloud.google.com/bigquery/docs/slots)
- [Partitioned Tables](https://docs.cloud.google.com/bigquery/docs/partitioned-tables)
- [Clustered Tables](https://docs.cloud.google.com/bigquery/docs/clustered-tables)
- [Materialized Views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [BI Engine Introduction](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro)
- [External Tables](https://docs.cloud.google.com/bigquery/docs/external-tables)
- [Federated Queries](https://docs.cloud.google.com/bigquery/docs/federated-queries-intro)
- [BigQuery Editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)
- [Reservations and Workload Management](https://docs.cloud.google.com/bigquery/docs/reservations-intro)
- [Estimate and Control Costs](https://docs.cloud.google.com/bigquery/docs/best-practices-costs)
- [Quotas and Limits](https://docs.cloud.google.com/bigquery/quotas)
- [Row-Level Security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security)
- [Query Plan Explanation](https://docs.cloud.google.com/bigquery/docs/query-plan-explanation)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)
