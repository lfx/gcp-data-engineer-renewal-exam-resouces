# Section 3: Storing the Data (~25%)

---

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

---

# 22. BigLake -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

BigLake is a unified storage engine from Google Cloud that bridges data warehouses and data lakes, enabling organizations to query data in open formats (Apache Iceberg, Parquet, ORC, Avro, CSV, JSON, Delta Lake) with fine-grained access control through a single copy of data -- without moving or duplicating it. BigLake provides **access delegation** via external connections and service accounts, allowing table-level (rather than file-level) governance including row-level security, column-level security, and dynamic data masking. BigLake tables can reside on Cloud Storage, Amazon S3 (via BigQuery Omni), or Azure Blob Storage, and are queryable from BigQuery, Apache Spark, Apache Flink, Trino, and other engines. The **BigLake Metastore** serves as a fully managed, serverless metadata catalog compatible with Apache Iceberg REST catalog, enabling multi-engine interoperability.

---

## Architecture

### Core Components

1. **Storage Layer**: Cloud Storage and BigQuery storage. Apache Iceberg is the recommended open table format for Cloud Storage.
2. **BigLake Metastore**: Fully managed, serverless metastore providing a single source of truth for metadata across engines. Supports the Apache Iceberg REST catalog interface.
3. **Query Engines**: BigQuery, Apache Spark, Apache Flink, Trino, and other open-source engines.
4. **Governance**: Knowledge Catalog provides centralized security and governance policies.
5. **Access Delegation**: An external connection associated with a service account retrieves data on behalf of users. Users only need access to the BigLake table, not the underlying files.

### Resource Hierarchy (Iceberg Model)
- **Metastore Service**: Top-level regional resource in Google Cloud.
- **Catalog**: Container for grouping databases (maps to projects).
- **Namespace**: Logical grouping of tables (maps to BigQuery datasets).
- **Table**: Entity pointing to data in Cloud Storage. Metadata includes schema, partitioning info, custom properties, and pointer to current state via `metadata.json`.

### Query Processing Sequence
1. User submits SQL query to an engine (e.g., Spark, BigQuery).
2. Engine sends metadata lookup request to BigLake Metastore.
3. Metastore authenticates the user and checks permissions (including row/column-level policies).
4. Metastore returns metadata and optionally a storage token (when credential vending is enabled).
5. Engine reads files directly from storage using the token.
6. Engine processes data and returns results.

### Access Delegation Model
- BigLake tables use an **external connection** with a service account.
- The service account has access to the underlying data store (e.g., GCS bucket).
- Users are granted access to the BigLake table (not the bucket).
- This decoupling enables fine-grained security at the table level.

---

## Key Features

### BigLake Tables on Object Stores (GCS, S3, Blob Storage)
- Create BigLake tables over data in Cloud Storage, Amazon S3 (via BigQuery Omni), or Azure Blob Storage.
- Support fine-grained access control: row-level security, column-level security, dynamic data masking.
- Can be created from multiple external data sources with the same schema.
- BigLake tables on Cloud Storage can be temporary or permanent; S3/Blob Storage tables must be permanent.

### BigLake Metastore
- Fully managed, serverless metadata service.
- Single source of truth for metadata from multiple sources.
- Accessible from BigQuery and open data processing engines (Spark, Flink, Trino).
- Eliminates need to synchronize metadata between different repositories.
- Integrated with Knowledge Catalog for unified access controls, lineage, data quality, and discoverability.
- Supports the Apache Iceberg REST catalog interface.

### BigLake Iceberg Tables
- Native support for Apache Iceberg table format.
- Write support through BigQuery and open-source engines (Spark, Flink).
- Time travel, schema evolution, partition evolution supported via Iceberg.
- No need for cached metadata (Iceberg captures its own metadata in manifest files).

### Metadata Caching
- Available for Cloud Storage and S3 BigLake tables (not Iceberg).
- Caches file names, partitioning info, row counts, column statistics.
- **Maximum staleness**: Configurable 30 minutes to 7 days.
- **Cache modes**: Automatic (30-60 min refresh) or Manual (on-demand via `BQ.REFRESH_EXTERNAL_METADATA_CACHE`).
- Dramatically improves query latency for tables with millions of files.
- Integrates with Cloud Storage object versioning.
- CMEK supported for cached metadata.
- Parquet-based tables get table statistics (row counts, cardinality) during cache refresh for query optimization.

### Multi-Cloud Support (BigQuery Omni)
- Query data in Amazon S3 and Azure Blob Storage using BigLake tables.
- Cross-cloud joins supported: remote query runs first, results materialized as temp table, then joined locally.
- Cross-cloud transfer limit: 1 TB/day.
- Omni max query result size: 20 GiB uncompressed.

### Connectors
- BigQuery Storage API enforces row/column-level policies across all data access.
- Connectors available for Apache Spark, Apache Hive, TensorFlow, Trino, Presto.
- Open-source engines can access BigLake tables while respecting governance policies.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| Unified governance | Single security model across warehouse and lake | Requires external connections and service accounts setup |
| Open formats | No vendor lock-in; Parquet/ORC/Iceberg | Query performance slower than native BigQuery storage |
| Access delegation | Fine-grained table-level security on files | Cannot use DML on BigLake tables (read-only for non-Iceberg) |
| Multi-engine | Query from BigQuery, Spark, Flink, Trino | BigQuery Storage API not available in AWS/Azure environments |
| Metadata caching | 10x+ improvement for large file counts | Staleness window means queries may not see latest data |
| BigLake Metastore | Eliminates metadata sync issues | Regional resource; must match query engine location |

---

## Pricing & Cost Optimization

### Pricing Components
- **BigQuery query costs**: Same as standard BigQuery (on-demand per TiB or slot-hours for editions). BigLake tables are queried through BigQuery.
- **Cloud Storage costs**: Standard GCS pricing for storing data files.
- **Metadata caching refresh jobs**: Consume BigQuery slots (INTERACTIVE priority). Recommend BACKGROUND reservation assignment.
- **BigQuery Omni**: Separate pricing for cross-cloud queries.
- **Networking**: Cross-region and cross-cloud data transfer charges apply.

### Cost Optimization Strategies
1. **Use Hive partitioning layout** for BigLake tables on GCS to enable partition pruning.
2. **Enable metadata caching** for large tables to avoid expensive file listing operations.
3. **Use columnar formats** (Parquet, ORC) instead of CSV/JSON for better query performance and lower bytes scanned.
4. **Convert hot-path data to native BigQuery storage** when BigLake query performance is insufficient.
5. **Use BACKGROUND reservation assignment** for metadata cache refresh jobs to avoid competing with user queries.
6. **Prefer BigLake Iceberg tables** for write scenarios -- no separate metadata caching needed.

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| Read-only | BigLake tables cannot be modified via DML (except Iceberg tables via supported engines) |
| Supported formats | Avro, CSV, Delta Lake, Iceberg, JSON, ORC, Parquet |
| Metadata caching formats | Avro, ORC, Parquet, JSON, CSV only (not Iceberg -- uses native Iceberg metadata) |
| External table limits | All BigQuery external table limitations apply |
| No BI Engine | External tables (including BigLake) not supported by BI Engine |
| No clustering | External tables do not support clustering |
| BigQuery Storage API | Not available in AWS/Azure environments |
| CMEK with metadata caching | Not supported for S3/Blob Storage BigLake tables |
| Staleness of cached metadata | If files change between refreshes, queries may return stale/incorrect results |
| Cross-cloud transfer | 1 TB/day per project |
| Omni result size | 20 GiB uncompressed per query |
| Flexible column names | Not supported in external tables |

---

## Security & Compliance

- **Access delegation**: Users access tables, not files. Service account handles data retrieval.
- **Row-level security**: Apply row access policies on BigLake tables, same as native BigQuery tables.
- **Column-level security**: Policy tags via Data Catalog control column access.
- **Dynamic data masking**: Supported for Cloud Storage BigLake tables.
- **Fine-grained access control (FGAC)**: Configurable on BigLake Metastore Iceberg tables via BigQuery connection override.
- **BigQuery Storage API enforcement**: Row/column policies enforced across all access paths (BigQuery, Spark, Trino connectors).
- **VPC Service Controls**: Compatible with BigLake. Restrict Data Catalog, BigQuery, and BigQuery Data Policy APIs in perimeter.
- **CMEK**: Supported for table-level encryption. Must also configure CMEK in Cloud Storage for end-to-end encryption.
- **Knowledge Catalog integration**: Unified governance with lineage, data quality, and discoverability.

---

## Operational Excellence & Reliability

- **Serverless**: No infrastructure to manage for BigLake Metastore or query execution.
- **Automatic metadata refresh**: System-defined interval (30-60 min) for cached metadata, or manual control.
- **Monitoring**: INFORMATION_SCHEMA.JOBS view for metadata cache refresh job status.
- **Multi-engine consistency**: BigLake Metastore provides single source of truth across engines.
- **Upgrade path**: Can upgrade basic external tables to BigLake tables (add connection for access delegation).
- **Fallback**: If BigLake table performance is insufficient, convert hot data to native BigQuery storage and redefine authorized views -- no disruption to consumers.

---

## Best Practices

1. **Use BigLake over basic external tables** when governance (row/column security, data masking) is required.
2. **Choose Iceberg format** for new data lake tables -- best compatibility, write support, time travel, schema evolution.
3. **Enable metadata caching** for tables with many files and Hive partitions. Set staleness interval based on data freshness requirements.
4. **Use Parquet or ORC** for analytical workloads -- columnar formats perform much better than CSV/JSON.
5. **Design Hive partitioned layouts** to enable partition pruning in queries.
6. **Set up BACKGROUND reservation** for metadata refresh jobs.
7. **Use BigLake Metastore** as the central catalog for multi-engine environments.
8. **Test query performance** and convert to native BigQuery storage if SLAs are not met.
9. **Apply FGAC policies** at the BigLake table level rather than managing bucket-level IAM.
10. **Use BigQuery connection override** for Iceberg tables to enable FGAC from Spark/Flink.

---

## Alternatives & Comparison

| Feature | BigLake | Native BigQuery Tables | External Tables (non-BigLake) | AWS Lake Formation |
|---------|---------|----------------------|------------------------------|-------------------|
| Security model | Fine-grained (row, column, masking) | Fine-grained (row, column, masking) | Bucket-level IAM only | Fine-grained (column, row, cell) |
| Format support | Open (Parquet, ORC, Iceberg, etc.) | Capacitor (proprietary) | Open formats | Open formats |
| Query performance | Good (with metadata caching) | Best | Slowest | Good |
| Write support | Via Iceberg (Spark/Flink) | Full DML | Read-only | Full |
| Multi-engine | BigQuery, Spark, Flink, Trino | BigQuery only | BigQuery only | Athena, Redshift, EMR |
| Governance | Knowledge Catalog | IAM + Data Catalog | Basic IAM | Lake Formation policies |
| Cost | GCS storage + BQ query | BQ storage + BQ query | GCS storage + BQ query | S3 storage + engine costs |

---

## Exam Tips & Pitfalls

1. **BigLake = external tables + access delegation + fine-grained security**. If an exam question mentions needing column-level or row-level security on data in GCS, BigLake is the answer.
2. **BigLake vs. basic external tables**: BigLake adds a connection with a service account. Basic external tables require users to have direct access to the storage bucket.
3. **BigLake tables are read-only for non-Iceberg formats**. For mutable data lake tables, use BigLake Iceberg tables.
4. **Metadata caching is not for Iceberg tables** -- Iceberg already has its own manifest-based metadata.
5. **BI Engine does NOT work with external/BigLake tables**. If a question requires BI Engine acceleration, the data must be in native BigQuery storage.
6. **Cross-cloud joins with BigQuery Omni**: Know that the remote query runs first, results are temp-tabled, then joined locally. LIMIT is NOT pushed down in UNION ALL cross-cloud queries.
7. **BigLake Metastore** is the recommended catalog for multi-engine data lakehouse architectures on GCP.
8. **Upgrading external tables**: You can upgrade an existing external table to BigLake by adding a connection. No data movement needed.
9. **Performance hierarchy**: Native BQ storage > BigLake with metadata caching > BigLake without caching > basic external tables.
10. **Know the staleness tradeoff**: Metadata caching means queries might not see the very latest files. Set staleness interval appropriately.

---

## References

- [Introduction to BigLake External Tables](https://docs.cloud.google.com/bigquery/docs/biglake-intro)
- [BigLake Documentation](https://docs.cloud.google.com/biglake/docs)
- [BigLake Overview](https://docs.cloud.google.com/biglake/docs/introduction)
- [How BigLake Works (Architecture)](https://docs.cloud.google.com/biglake/docs/biglake-basics)
- [BigLake Metastore](https://docs.cloud.google.com/biglake/docs/about-blms)
- [BigLake Metastore Features](https://docs.cloud.google.com/biglake/docs/blms-features)
- [BigLake Iceberg Tables](https://docs.cloud.google.com/biglake/docs/about-lakehouse-iceberg-rest-catalog-tables)
- [Metadata Caching for External Tables](https://docs.cloud.google.com/bigquery/docs/metadata-caching-external-tables)
- [External Tables Limitations](https://docs.cloud.google.com/bigquery/docs/external-tables)
- [Create Cloud Storage BigLake Tables](https://docs.cloud.google.com/bigquery/docs/create-cloud-storage-table-biglake)
- [BigQuery Omni Introduction](https://docs.cloud.google.com/bigquery/docs/omni-introduction)
- [Build Data Products with Data Mesh](https://docs.cloud.google.com/architecture/build-data-products-data-mesh)
- [Row-Level Security](https://docs.cloud.google.com/bigquery/docs/row-level-security-intro)
- [Column-Level Security](https://docs.cloud.google.com/bigquery/docs/column-level-security)

---

# 23. AlloyDB -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

AlloyDB for PostgreSQL is a fully managed, PostgreSQL-compatible relational database service from Google Cloud, designed for demanding enterprise workloads requiring high performance for both transactional (OLTP) and analytical (OLAP) processing. AlloyDB delivers up to **4x faster transactional workloads** and up to **100x faster analytical queries** compared to standard PostgreSQL through its custom-built storage layer, intelligent caching, and built-in **columnar engine**. It supports **cross-region replication** for disaster recovery, integrates deeply with AI/ML via **AlloyDB AI** (including vector search with Google's ScaNN algorithm), and offers **AlloyDB Omni** for running the same engine on-premises or in other clouds. AlloyDB is PostgreSQL wire-compatible, meaning existing PostgreSQL applications run unchanged.

---

## Architecture

### Disaggregated Storage and Compute
AlloyDB separates compute from storage, similar to other Google Cloud-native databases:

- **Compute layer**: Primary instance (read-write) and optional read pool instances (read-only). Compute can be independently scaled (2 to 128 vCPUs).
- **Storage layer**: Google's distributed, log-structured storage system. Data is automatically replicated across zones for durability. Storage auto-scales and does not require provisioning.
- **Intelligent caching**: Multi-layered caching architecture with an ultra-fast secondary cache, automatically tuned.

### Key Architectural Components

1. **Primary Instance**: Single read-write instance per cluster. Handles all writes and serves reads.
2. **Read Pool Instances**: Up to 20 read pool nodes per cluster for horizontal read scaling. Each node can serve analytical and reporting workloads.
3. **Columnar Engine**: Built-in, automatically managed in-memory columnar store:
   - Stores selected columns in column-oriented format for fast analytical scans.
   - Default: 30% of instance memory (configurable up to 70%).
   - Accelerates scans, joins, aggregates (SUM, MIN, MAX, AVG, COUNT).
   - Supports auto-columnarization: analyzes workload and automatically populates the column store with optimal columns.
   - ScaNN indexes can be loaded into the columnar engine for accelerated vector search.
4. **Adaptive Autovacuum**: Automatically adjusts vacuum frequency based on workload, database size, dead tuples, transaction rates, and resource utilization.
5. **Automatic Memory Management**: Continuously monitors and optimizes memory across the instance. Adjusts shared buffer cache based on memory pressure.

### High Availability
- **Regional HA**: Active-standby configuration across zones. Automatic failover with near-zero downtime.
- **Cross-region replication**: Asynchronous replication to secondary clusters in different regions for disaster recovery.

---

## Key Features

### Columnar Engine (HTAP)
- Provides up to 100x faster analytical queries compared to standard PostgreSQL.
- Minimal impact on transactional workloads.
- Works on primary instance, read pool instances, or both.
- Query types that benefit: table scans with selective filters, aggregations, ORDER BY/SORT, LIMIT, INNER HASH JOIN, selective joins, JSON filter expressions.
- Auto-columnarization: AlloyDB analyzes workload and automatically populates the column store.
- Memory allocation configurable via `google_columnar_engine.memory_size_in_mb` flag.

### AlloyDB AI
A suite of AI/ML features for building generative AI applications:

- **Vector search**: Store vector embeddings and perform similarity searches using `pgvector` extension (enhanced for AlloyDB) and `alloydb_scann` extension (Google's ScaNN algorithm).
  - ScaNN: Up to 10x faster vector queries, 3-4x smaller memory footprint, faster index builds than HNSW (especially at billion-vector scale).
  - ScaNN indexes can be loaded into the columnar engine.
- **Model endpoint integration**: Register AI models (Vertex AI, OpenAI, Anthropic) as model endpoints and call from SQL.
- **Embedding generation**: Generate text or multimodal embeddings using Vertex AI or registered model endpoints.
- **Natural language queries**: `alloydb_ai_nl` extension enables natural language questions translated to SQL automatically.
- **AI SQL operators**: Semantic ranking, AI-based filters, joins, text generation/summarization directly in SQL.

### Cross-Region Replication
- Create up to 5 secondary clusters in different regions from a single primary cluster.
- Secondary clusters are read-only; can be promoted to primary in case of regional failure.
- Secondary instances can be basic (zonal) or high-availability (regional).
- **Switchover with zero data loss** supported (for single secondary cluster setups).
- Each secondary cluster supports up to 20 read pool nodes.
- Replication is asynchronous.

### PostgreSQL Compatibility
- Fully compatible with PostgreSQL 14, 15, and 16.
- Existing PostgreSQL applications, tools, drivers, and extensions work unchanged.
- Supports standard PostgreSQL extensions plus AlloyDB-specific extensions.

### AlloyDB Omni
- Run the AlloyDB engine outside Google Cloud: on-premises, other clouds, or edge.
- Available as containers (Docker), Kubernetes operator, Linux packages, Red Hat RPM orchestrator.
- Same columnar engine, vector search, and performance enhancements.
- Up to 2x faster OLTP and 100x faster OLAP vs. standard PostgreSQL on same hardware.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| PostgreSQL compatibility | Drop-in replacement; no code changes | Not all PostgreSQL extensions may be supported |
| Columnar engine (HTAP) | Eliminates need for separate analytics DB | Consumes instance memory (30% default) |
| Managed service | Zero-downtime maintenance, auto-vacuum | Less control than self-managed PostgreSQL |
| Cross-region replication | DR with zero-data-loss switchover | Asynchronous; some replication lag |
| Vector search (ScaNN) | 10x faster than HNSW, smaller footprint | Requires AlloyDB-specific extensions |
| AlloyDB Omni | Same engine anywhere | Must manage infrastructure yourself |
| Pricing | Premium over Cloud SQL | Higher cost justified by performance gains |

---

## Pricing & Cost Optimization

### Pricing Components
- **vCPU and memory**: Per-hour pricing based on instance machine type (2-128 vCPUs).
- **Storage**: Per-GB/month for data stored. Auto-scales.
- **Networking**: Cross-region replication and data transfer charges.
- **Backups**: Continuous backups included; on-demand and PITR backups billed for storage.

### Cost Optimization Strategies
1. **Right-size instances**: Use the minimum vCPU/memory that meets performance requirements. AlloyDB is 2x faster per vCPU than standard PostgreSQL, potentially reducing compute by 50%.
2. **Use read pool instances** for analytical workloads to offload the primary.
3. **Allocate columnar engine memory wisely**: Reduce on primary if read pool handles analytics; increase on read pool.
4. **Free trial cluster**: 30-day free trial with 1 TB storage and 8 vCPU for evaluation.
5. **Committed use discounts**: Available for sustained workloads (check latest pricing page).
6. **Minimize cross-region data transfer**: Keep applications in the same region as the cluster.

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| Max vCPUs per instance | 128 |
| Read pool nodes per cluster | 20 |
| Secondary clusters per primary | 5 |
| Storage per cluster | Auto-scaling (check pricing for limits) |
| Free trial storage | 1 TB |
| Free trial vCPU | 8 |
| Free trial duration | 30 days |
| Free trial features excluded | Backups, cross-region replication, HA |
| PostgreSQL versions | 14, 15, 16 |

---

## Security & Compliance

- **Encryption at rest**: Google-managed keys by default; CMEK supported.
- **Encryption in transit**: TLS enforced for all connections.
- **IAM integration**: Control access to AlloyDB resources via IAM roles.
- **VPC-native**: AlloyDB instances reside in a VPC; use Private Service Connect or private IP.
- **Audit logging**: Cloud Audit Logs for admin and data access operations.
- **Data residency**: Data stored in the specified region.
- **Compliance**: SOC 1/2/3, ISO 27001/27017/27018, HIPAA, PCI DSS (check compliance page for latest).
- **Private connectivity**: No public IP option; access via VPC peering, Private Service Connect, or Auth Proxy.
- **Query Insights**: Monitor active/long-running queries for security and performance analysis.

---

## Operational Excellence & Reliability

- **99.99% SLA** for HA-configured instances (regional).
- **Automatic failover**: Near-zero downtime failover between zones for HA instances.
- **Continuous backups**: Point-in-time recovery (PITR) with configurable retention.
- **On-demand backups**: Manual snapshots for specific recovery points.
- **Maintenance windows**: Configurable; updates applied with minimal disruption.
- **Monitoring**: System Insights dashboard, Query Insights, active query monitoring, Cloud Monitoring integration.
- **Adaptive autovacuum**: No manual vacuum tuning needed.
- **Connection pooling**: Built-in PgBouncer support (Omni with Red Hat orchestrator).

---

## Best Practices

1. **Enable HA** for production clusters to achieve 99.99% SLA and automatic failover.
2. **Use read pool instances** for reporting, analytics, and AI/ML workloads to protect primary instance performance.
3. **Leverage the columnar engine** for analytical queries. Let auto-columnarization choose optimal columns, or manually configure for known workloads.
4. **Use ScaNN indexes** for vector search instead of HNSW -- faster builds, better performance, smaller footprint.
5. **Set up cross-region replication** for disaster recovery with zero-data-loss switchover.
6. **Use AlloyDB AI** for embedding generation and similarity search instead of external services to reduce latency.
7. **Monitor with Query Insights** to identify slow queries and optimize indexes.
8. **Right-size columnar engine memory**: 30% default is good for mixed workloads; increase for analytics-heavy, decrease if memory-constrained.
9. **Use Private Service Connect** for secure connectivity from applications.
10. **Test with free trial** before committing to production deployment.

---

## Alternatives & Comparison

| Feature | AlloyDB | Cloud SQL for PostgreSQL | Spanner | Amazon Aurora PostgreSQL |
|---------|---------|------------------------|---------|------------------------|
| Compatibility | PostgreSQL 14/15/16 | PostgreSQL 14/15/16/17 | GoogleSQL + PostgreSQL interface | PostgreSQL compatible |
| OLTP performance | 4x standard PG | Standard PG | Globally consistent | 3-5x standard PG |
| OLAP (columnar) | Yes (100x faster) | No | Limited | No |
| Vector search | ScaNN + pgvector | pgvector only | Vector search support | pgvector only |
| Global distribution | Cross-region replication | Cross-region read replicas | Multi-region native | Cross-region read replicas |
| Consistency | Strong (single region) | Strong (single region) | External consistency (global) | Strong (single region) |
| SLA | 99.99% (HA) | 99.95-99.99% | 99.999% (multi-region) | 99.99% |
| AI integration | AlloyDB AI (deep) | Basic ML extensions | Vertex AI integration | SageMaker integration |
| Serverless | No (provisioned) | Yes (serverless option) | Yes (autoscaler) | Yes (serverless v2) |
| On-premises | AlloyDB Omni | No | No | No |

### When to Choose AlloyDB
- PostgreSQL-compatible HTAP workloads (mixed OLTP + analytics).
- AI/ML applications needing vector search and model integration in the database.
- Replacing Amazon Aurora or self-managed PostgreSQL with better performance.
- Need for on-premises deployment (AlloyDB Omni).

### When NOT to Choose AlloyDB
- Need globally distributed strong consistency -> Choose **Spanner**.
- Simple, low-cost relational workloads -> Choose **Cloud SQL**.
- Massive-scale analytics only -> Choose **BigQuery**.
- Low-latency key-value lookups -> Choose **Bigtable**.

---

## Exam Tips & Pitfalls

1. **AlloyDB = PostgreSQL + columnar engine + AI**. If the exam mentions PostgreSQL workloads needing fast analytics, AlloyDB is the answer.
2. **HTAP**: AlloyDB is the GCP answer for HTAP (Hybrid Transactional/Analytical Processing). It handles both OLTP and OLAP without separate systems.
3. **Columnar engine is automatic**: Know that it auto-populates the column store based on workload analysis. Default 30% memory.
4. **ScaNN vs. HNSW**: ScaNN is Google's algorithm, 10x faster vector search, available only in AlloyDB. HNSW is standard pgvector.
5. **Cross-region replication**: Asynchronous, up to 5 secondary clusters, zero-data-loss switchover (single secondary).
6. **AlloyDB vs. Cloud SQL**: AlloyDB is faster (4x OLTP, 100x OLAP) but costs more. Cloud SQL is simpler and cheaper for basic workloads.
7. **AlloyDB vs. Spanner**: AlloyDB is regional (cross-region via replication); Spanner is natively globally distributed. AlloyDB is PostgreSQL-compatible; Spanner has its own GoogleSQL dialect (plus PostgreSQL interface with limitations).
8. **AlloyDB Omni**: If the question mentions on-premises or hybrid cloud PostgreSQL with columnar engine, AlloyDB Omni is the answer.
9. **No serverless option**: Unlike Cloud SQL, AlloyDB requires provisioned instances. Plan capacity accordingly.
10. **AI integration**: AlloyDB AI can call Vertex AI models directly from SQL. Useful for exam scenarios involving embedding generation or prediction within the database.
11. **Free trial**: 30 days, 8 vCPU, 1 TB -- no HA, no backups, no cross-region replication.

---

## References

- [AlloyDB for PostgreSQL Documentation](https://docs.cloud.google.com/alloydb/docs)
- [AlloyDB AI](https://docs.cloud.google.com/alloydb/docs/ai)
- [About the Columnar Engine](https://docs.cloud.google.com/alloydb/docs/columnar-engine/about)
- [Configure the Columnar Engine](https://docs.cloud.google.com/alloydb/docs/columnar-engine/configure)
- [Cross-Region Replication Overview](https://docs.cloud.google.com/alloydb/docs/cross-region-replication/about-cross-region-replication)
- [AlloyDB Omni Overview](https://docs.cloud.google.com/alloydb/omni/docs/overview)
- [AlloyDB vs PostgreSQL Comparison](https://docs.cloud.google.com/alloydb/omni/docs/additions-to-postgresql)
- [Vector Search with AlloyDB](https://docs.cloud.google.com/alloydb/docs/ai/run-vector-similarity-search)
- [Store and Index Vectors (ScaNN)](https://docs.cloud.google.com/alloydb/docs/ai/store-index-query-vectors)
- [Natural Language Queries](https://docs.cloud.google.com/alloydb/docs/ai/natural-language-overview)
- [Free Trial Cluster](https://docs.cloud.google.com/alloydb/docs/free-trial-cluster)
- [AlloyDB Quotas and Limits](https://docs.cloud.google.com/alloydb/quotas)
- [AlloyDB Pricing](https://cloud.google.com/alloydb/pricing)

---

# 24. Bigtable -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Cloud Bigtable is a fully managed, wide-column NoSQL database service designed for large analytical and operational workloads requiring consistent sub-10ms latency at massive scale. It can handle billions of rows, thousands of columns, and petabytes of data. Bigtable is the same database that powers many core Google services (Search, Maps, Gmail). It exposes an HBase-compatible API, making it accessible from the Apache big data ecosystem, and provides native client libraries for multiple languages. Key capabilities include **autoscaling**, **multi-cluster replication** (up to 99.999% SLA), **change streams** (CDC), and integration with Hadoop/Spark/Dataflow/BigQuery. Schema design is driven by query patterns, with the **row key** being the single most critical design decision.

---

## Architecture

### Core Concepts
- **Instance**: A container for clusters. An instance can contain 1-8 clusters across different zones/regions.
- **Cluster**: A group of nodes in a specific zone that processes requests. Each cluster has its own storage.
- **Node**: A compute resource that manages data. Nodes handle read/write requests and background tasks (compaction, replication).
- **Table**: Data is organized into tables. Each table has a single index: the **row key**.
- **Tablets**: Bigtable automatically splits tables into contiguous ranges of rows called tablets (splits). Tablets are distributed across nodes for load balancing.

### Data Model
- **Row key**: The single indexed value per row. Must be unique. Rows are sorted lexicographically by row key (big-endian byte order).
- **Column family**: A grouping of related columns. Must be created before use. Limit: 100 column families per table.
- **Column qualifier**: Identifies a specific column within a family. Created dynamically by application writes.
- **Cell**: The intersection of row + column qualifier + timestamp. Each cell contains a versioned value.
- **Timestamps**: Each cell value has a timestamp. Multiple versions can exist. Garbage collection policies control retention.
- **Sparse**: Columns that don't exist in a row consume no storage.

### Storage Architecture
- **SSD storage**: Low-latency reads/writes. 5 TB per node (configurable, 2.5 TB autoscaling target).
- **HDD storage**: Lower-cost, higher-latency. 16 TB per node. Suitable for batch/throughput workloads.
- **Tiered storage** (Preview): Separate lower-cost tier for infrequently accessed data. 32 TB per node limit.
- Data is automatically compressed, replicated for durability, and distributed across nodes.

---

## Key Features

### Row Key Design (Critical)
The row key is the ONLY index in Bigtable. All schema design revolves around it.

**Best practices**:
- Design row keys based on the queries you will execute (read patterns drive design).
- Store multiple delimited values in row keys (e.g., `device_type#device_id#timestamp`).
- Keep row keys short (max 4 KB; shorter is better for memory/performance).
- Use row key prefixes for range scans (most efficient read pattern).
- Pad numeric values with leading zeros for proper lexicographic sorting.

**Anti-patterns to avoid**:
- **Timestamps at the start**: Creates hotspots (sequential writes to one node).
- **Sequential numeric IDs**: New users/IDs push traffic to a few nodes.
- **Hashed row keys**: Destroys natural sort order, prevents range scans.
- **Single row for frequently updated values**: Overloads one tablet. Instead, use new rows with timestamps in the key.
- **Domain names in natural order**: Reverse them (e.g., `com.google.www`) for better distribution.

**Patterns for time-series data**:
- Prefix with high-cardinality value (user ID, device ID) before timestamp.
- Use reversed timestamps (`Long.MAX_VALUE - timestamp`) to get most-recent-first ordering.

### Column Families
- Group related columns that are accessed together.
- Max 100 column families per table.
- Each family has independent garbage collection policies.
- Column family names: `[_a-zA-Z0-9][-_.a-zA-Z0-9]*`.
- Not stored in any specific order (columns within a family ARE sorted lexicographically).

### HBase API Compatibility
- Bigtable provides a customized HBase client for Java.
- Enables migration from self-managed HBase to Bigtable.
- Key differences from HBase:
  - Cannot configure block size or compression per column family (Bigtable manages).
  - No row-level ACLs or cell-level visibility.
  - Tags not supported.
  - Deletes do NOT mask puts (unlike HBase).
  - Some Delete methods unsupported.
- For non-migration use cases, use native Cloud Bigtable client libraries instead.

### Autoscaling
- Bigtable continuously monitors CPU and storage utilization and adjusts node count automatically.
- Configuration parameters: CPU utilization target, storage utilization target, min nodes, max nodes.
- Scaling dimensions are evaluated independently; highest recommended node count is used.
- **Scale up**: Fast, triggered by increased load or storage.
- **Scale down**: Slower (to prevent latency impact).
- Recommended for most workloads.
- **Not ideal for**: Bursty traffic or sudden batch workloads (nodes need time to rebalance after scaling).
- For predictable spikes, pre-adjust autoscaling settings before the burst.

**Performance targets for autoscaling**:
| Optimization Goal | Max CPU Utilization | Max Storage Utilization |
|-------------------|--------------------|-----------------------|
| Throughput | 90% | 70% |
| Latency | 60% | 60% |

**Storage per node**:
| Storage Type | Capacity per Node |
|-------------|------------------|
| SSD | 5 TB (2.5 TB autoscaling target) |
| HDD | 16 TB (8 TB autoscaling target) |

### Replication
- Multi-cluster replication for high availability and geographic distribution.
- Up to 8 clusters per instance across different zones/regions.
- Replication is automatic, asynchronous, and eventual by default.
- **SLA**: 99.999% for multi-cluster instances with multi-cluster routing.

**Consistency models**:

| Routing Policy | Consistency Model |
|---------------|------------------|
| Single-cluster routing | Read-your-writes consistency |
| Multi-cluster routing (clusters in different regions) | Read-your-writes within source region |
| Multi-cluster routing + row-affinity | Higher rate of read-your-writes |
| Multi-cluster routing (same region, multiple clusters) | Eventually consistent |

**Replication impact on performance**:
- **Reads**: Improved throughput and reduced latency (data closer to users).
- **Writes**: Does NOT increase write throughput. Each cluster replicates all writes, consuming CPU. Write throughput may decrease.
- A 6-node single-cluster instance has 2x the write throughput of a 2x3-node replicated instance.

### Application Profiles (App Profiles)
- Configure how requests are routed to clusters.
- **Single-cluster routing**: All requests go to one cluster. Provides read-your-writes consistency. Supports single-row transactions.
- **Multi-cluster routing**: Requests routed to nearest healthy cluster. Provides automatic failover.
- **Row-affinity routing**: Sticky routing based on row key for higher read-your-writes consistency with multi-cluster routing.

### Change Streams (CDC)
- Captures data changes to a table as they happen.
- Stores data change records including: row key, entries (writes/deletions), commit timestamp, cluster ID, change type (user or GC), token, estimated low watermark.
- Retention: 1-7 days (configurable).
- Use cases: trigger downstream logic, integrate with analytics pipelines, audit/archival.
- **Reading change streams**: Requires single-cluster routing app profile with single-row transactions enabled.
- Options: Dataflow templates (to BigQuery, to Pub/Sub), Bigtable Beam connector, Java client library.
- Change stream storage shares cluster resources but does NOT count toward storage utilization %.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| Scale | Petabytes, billions of rows, consistent latency | Row key is the only index (no secondary indexes natively) |
| Performance | Sub-10ms reads/writes at scale | Schema design is critical; poor row keys cause hotspots |
| HBase compatibility | Easy migration from HBase | HBase API has limitations in Bigtable (no cell-level ACLs, etc.) |
| Replication | 99.999% SLA, automatic failover | Eventually consistent across clusters; no increased write throughput |
| Autoscaling | Cost optimization, automated | Rebalancing takes time after scale-up; not ideal for sudden bursts |
| Simplicity | No complex schemas to manage | Application must handle data modeling; no SQL joins/aggregations |
| Change streams | Native CDC | Requires single-cluster routing; 1-7 day retention only |

---

## Pricing & Cost Optimization

### Pricing Components
- **Nodes**: Per-hour pricing per node per cluster. SSD and HDD nodes priced differently.
- **Storage**: Per-GB/month. SSD more expensive than HDD. Change stream storage is billed separately.
- **Network**: Free for intra-region replication. Cross-region and cross-continent replication incur network costs. Multi-cluster routing failover to another region incurs network charges.

### Cost Optimization Strategies
1. **Use autoscaling** to avoid over-provisioning. Set appropriate min/max nodes.
2. **Choose HDD** for throughput-oriented batch workloads where latency > 10ms is acceptable.
3. **Right-size clusters**: Monitor CPU and storage utilization; don't let either exceed targets.
4. **Use SSD tiered storage** (Preview) for infrequently accessed data at lower cost.
5. **Minimize unnecessary clusters**: Each replication cluster adds full node and storage costs.
6. **Use single-cluster routing** when multi-cluster HA is not needed to avoid replication overhead.
7. **Design efficient row keys**: Poor key design causes hotspots, requiring more nodes.
8. **Set appropriate garbage collection policies** to avoid storing excessive cell versions.
9. **Free trial**: 10-day trial (extendable to 90 days) with 1 SSD node, 500 GB storage.

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| Max clusters per instance | 8 |
| Column families per table | 100 |
| Tables per instance | 1,000 |
| Row key size | 4 KB |
| Max cell size | 100 MB |
| Max row size | 256 MB |
| SSD storage per node | 5 TB |
| HDD storage per node | 16 TB |
| Change stream retention | 1-7 days |
| No secondary indexes | Must use row key design or continuous materialized views |
| No SQL | HBase API or native gRPC client; no SQL query language |
| No transactions across rows | Single-row transactions only (with single-cluster routing) |
| No joins | Application-level joins only |

---

## Security & Compliance

- **Encryption**: Data encrypted at rest (Google-managed or CMEK) and in transit (TLS).
- **IAM**: Instance-level and table-level access control via IAM roles.
- **No row-level or cell-level ACLs**: Unlike HBase, Bigtable does not support per-row or per-cell access control.
- **VPC Service Controls**: Restrict Bigtable API access to defined perimeters.
- **Audit logging**: Cloud Audit Logs for admin and data operations.
- **Private connectivity**: VPC-native; can use Private Google Access.
- **Key Visualizer**: Visual tool for identifying access patterns, hotspots, and data distribution issues.
- **Compliance**: SOC 1/2/3, ISO 27001/27017/27018, HIPAA, PCI DSS, FedRAMP.

---

## Operational Excellence & Reliability

- **SLA**: 99.9% for single-cluster; 99.99% for multi-cluster in same region; 99.999% for multi-cluster routing across zones.
- **Automatic rebalancing**: Bigtable continuously redistributes data (tablets) across nodes for optimal performance.
- **No downtime for scaling**: Add/remove nodes or clusters without downtime.
- **Monitoring**: Cloud Monitoring integration with dashboards for CPU, storage, latency, throughput, replication lag.
- **Key Visualizer**: Diagnose hotspots and access pattern issues.
- **Backups**: Table-level backups with configurable retention. Restore to new tables.
- **Change streams**: Enable CDC for downstream processing and audit.

---

## Best Practices

1. **Row key design is paramount**: Design based on read patterns. Use composite keys with delimiters. Distribute writes evenly.
2. **Avoid hotspots**: Never start row keys with timestamps or sequential IDs. Use high-cardinality prefixes.
3. **Store related data in one table**: Use row key prefixes to separate datasets within a single table (reduces backend connection overhead).
4. **Use tall, narrow tables**: Prefer many rows with few columns over few rows with many columns.
5. **Keep row keys short**: Save memory and improve performance.
6. **Use autoscaling**: Set CPU target (60% for latency, 90% for throughput), appropriate min/max.
7. **Choose the right storage type**: SSD for latency-sensitive; HDD for batch/throughput.
8. **Use multi-cluster replication** for HA and geographic distribution. Understand write throughput implications.
9. **Use app profiles** to separate workloads (e.g., one for real-time reads, one for batch processing).
10. **Set garbage collection policies** per column family to manage cell versions and storage.
11. **Monitor with Key Visualizer** to identify and resolve hotspots.
12. **Test with production-like data**: Bigtable performance improves over time as it learns access patterns and optimizes tablet distribution.

---

## Alternatives & Comparison

| Feature | Bigtable | Datastore/Firestore | Spanner | DynamoDB | Apache HBase |
|---------|----------|--------------------|---------|-----------|----|
| Data model | Wide-column NoSQL | Document | Relational | Key-value/Document | Wide-column |
| Consistency | Strong (single-cluster), Eventual (multi) | Strong | External consistency | Eventually consistent (global tables) | Strong |
| Latency | Sub-10ms | ~10ms | ~5-10ms | Single-digit ms | Sub-10ms |
| Scale | Petabytes | Terabytes | Petabytes | Petabytes | Petabytes (self-managed) |
| SQL support | No | GQL (Firestore) | Full SQL | PartiQL | No |
| Secondary indexes | No (use materialized views) | Yes | Yes | Yes (GSI/LSI) | No |
| Managed | Yes | Yes | Yes | Yes | No (self-managed) |
| Replication | Multi-cluster (automatic) | Multi-region | Multi-region (synchronous) | Global tables | Manual |
| SLA | Up to 99.999% | 99.999% | Up to 99.999% | 99.999% | N/A |
| Pricing | Per node-hour + storage | Per operation + storage | Per node-hour + storage | Per RCU/WCU + storage | Infrastructure cost |

### When to Choose Bigtable
- High-throughput, low-latency read/write workloads at scale (IoT, time-series, ad tech, finance).
- Migrating from HBase.
- MapReduce / Hadoop / Spark integration.
- Need for CDC (change streams) to feed analytics pipelines.

### When NOT to Choose Bigtable
- Need SQL, joins, or complex queries -> Choose **Spanner** or **BigQuery**.
- Need ACID transactions across rows -> Choose **Spanner**.
- Small datasets (< 1 TB) -> Choose **Firestore** or **Cloud SQL**.
- Need secondary indexes -> Choose **Spanner**, **Firestore**, or **DynamoDB**.

---

## Exam Tips & Pitfalls

1. **Row key design is the #1 exam topic for Bigtable**. Know hotspot anti-patterns (timestamp-first, sequential IDs, hashed keys). Know good patterns (composite keys with high-cardinality prefix).
2. **Bigtable is NOT a relational database**: No SQL, no joins, no secondary indexes (natively), single-row transactions only.
3. **Replication improves reads but NOT writes**. Adding clusters does not increase write throughput -- it may decrease it.
4. **Single-cluster routing = read-your-writes consistency**. Multi-cluster routing = eventual consistency (with caveats for row-affinity and different-region clusters).
5. **Change streams require single-cluster routing** with single-row transactions enabled.
6. **Autoscaling** is recommended for most workloads but NOT for sudden bursts (nodes need time to rebalance).
7. **SSD vs. HDD**: SSD for latency-sensitive workloads; HDD for batch/throughput. HDD nodes have 16 TB storage vs. 5 TB for SSD.
8. **Column families**: Max 100 per table. Group columns accessed together. Set GC policies per family.
9. **Tall, narrow tables**: Prefer many rows over wide rows. Each new row costs no more than a new cell.
10. **Integration**: Bigtable integrates with BigQuery (external tables), Dataflow (change streams), Dataproc (HBase connector), and Cloud Functions.
11. **No per-row ACLs**: Unlike HBase, Bigtable does not support cell-level or row-level security. Access control is at instance/table level via IAM.
12. **Garbage collection**: Old cell versions are not deleted immediately. GC runs periodically and uses cluster resources.

---

## References

- [Bigtable Overview](https://docs.cloud.google.com/bigtable/docs/overview)
- [Schema Design Best Practices](https://docs.cloud.google.com/bigtable/docs/schema-design)
- [Schema Design for Time Series](https://docs.cloud.google.com/bigtable/docs/schema-design-time-series)
- [Autoscaling](https://docs.cloud.google.com/bigtable/docs/autoscaling)
- [Performance](https://docs.cloud.google.com/bigtable/docs/performance)
- [Replication Overview](https://docs.cloud.google.com/bigtable/docs/replication-overview)
- [Replication and Performance](https://docs.cloud.google.com/bigtable/docs/replication-performance)
- [Replication Settings](https://docs.cloud.google.com/bigtable/docs/replication-settings)
- [Application Profiles](https://docs.cloud.google.com/bigtable/docs/app-profiles)
- [Change Streams Overview](https://docs.cloud.google.com/bigtable/docs/change-streams-overview)
- [Differences Between HBase and Bigtable](https://docs.cloud.google.com/bigtable/docs/hbase-differences)
- [Bigtable for Cassandra Users](https://docs.cloud.google.com/bigtable/docs/cloud-bigtable-for-cassandra-users)
- [Key Visualizer](https://docs.cloud.google.com/bigtable/docs/key-visualizer)
- [Quotas and Limits](https://docs.cloud.google.com/bigtable/quotas)
- [Bigtable Pricing](https://cloud.google.com/bigtable/pricing)

---

# 25. Cloud Spanner -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Cloud Spanner is Google Cloud's fully managed, globally distributed relational database service that combines the benefits of relational structure (schemas, SQL, ACID transactions) with horizontal scalability typically associated with NoSQL systems. Spanner is unique in providing **external consistency** -- the strongest possible consistency guarantee for distributed databases -- powered by **TrueTime**, Google's globally synchronized clock infrastructure. It supports **interleaved tables** for parent-child data co-location, **secondary indexes** (including interleaved indexes), a **PostgreSQL interface**, **Spanner Graph** for graph query capabilities, and features like full-text search, vector search, and geo-partitioning. Spanner offers three editions (Standard, Enterprise, Enterprise Plus) with compute capacity measured in **processing units** or **nodes** (1 node = 1,000 PUs).

---

## Architecture

### Distributed Architecture
- Spanner distributes data across multiple zones and regions based on the **instance configuration**.
- Data is divided into **splits** (analogous to tablets/shards). Splits are automatically created and merged based on data volume and access patterns.
- Each split is replicated across zones/regions according to the instance configuration.
- Spanner uses a **Paxos-based** replication protocol to maintain consistency across replicas.

### Instance Configurations

| Type | Description | SLA | Use Case |
|------|-------------|-----|----------|
| **Regional** | 3 read-write replicas in 3 zones within 1 region | 99.999% | Most workloads; lowest write latency |
| **Dual-region** | 2 regions in same country with read-write replicas | 99.999% | Higher availability, data sovereignty |
| **Multi-region** | 2+ read-write regions + witness + optional read-only regions | 99.999% | Global availability, disaster recovery |

### Replica Types
- **Read-write replicas**: Can vote in write quorums and serve reads. Located in read-write regions.
- **Read-only replicas**: Serve reads only. Do not vote. Placed in optional read-only regions for low-latency reads.
- **Witness replicas**: Vote in write quorums but do not store full data copies or serve reads. Used in multi-region configs.

### Compute Capacity
- Measured in **processing units (PUs)** or **nodes** (1 node = 1,000 PUs).
- Minimum: 100 PUs. Granular increments for small workloads.
- Each PU/node provides compute resources distributed across all zones in the configuration.
- Compute can be scaled up/down without downtime.
- Storage: 10 TiB per node.

### TrueTime
- A highly available, distributed clock provided to applications on all Google servers.
- Generates monotonically increasing timestamps with bounded uncertainty intervals.
- Enables Spanner to assign proper timestamps to transactions without global communication.
- Ensures **external consistency**: transactions are ordered consistent with their real-time order.

---

## Key Features

### External Consistency
- Strongest possible consistency for transaction-processing systems.
- Stricter than serializability, linearizability, and strong consistency.
- If transaction T1 commits before T2 starts, ALL observers see T1's effects before T2's.
- No anomalies from reordering: the system behaves as if transactions execute sequentially in real-time order.
- Enables strong reads across the entire database (all regions) without blocking writes.
- **Stale reads**: Read from an earlier timestamp for lower latency (similar performance to eventual consistency but with stronger guarantees -- data from a consistent snapshot).

### Multi-Version Concurrency Control (MVCC)
- Multiple immutable versions of data maintained with proper timestamps.
- Reads don't block writes; writes don't block reads.
- Snapshot reads at a specific timestamp return consistent data without locks.
- TrueTime ensures timestamp ordering matches transaction commit order.

### Interleaved Tables
- Parent-child table relationships where child rows are physically co-located with parent rows.
- Child table's primary key must start with parent's primary key columns.
- Dramatically improves performance for queries that join parent and child data.
- Supports `ON DELETE CASCADE` and `ON DELETE NO ACTION`.
- Example: `Singers` -> `Albums` -> `Songs` hierarchy.

```sql
CREATE TABLE Singers (
  SingerId INT64 NOT NULL,
  FirstName STRING(1024),
  LastName STRING(1024)
) PRIMARY KEY (SingerId);

CREATE TABLE Albums (
  SingerId INT64 NOT NULL,
  AlbumId INT64 NOT NULL,
  AlbumTitle STRING(MAX)
) PRIMARY KEY (SingerId, AlbumId),
  INTERLEAVE IN PARENT Singers ON DELETE CASCADE;
```

### Secondary Indexes
- Fully consistent (not eventually consistent like many NoSQL databases).
- Can be created at table creation time or added to existing tables (online, no downtime).
- Adding an index to an existing table triggers automatic **backfill** (background process at low priority).
- **Interleaved indexes**: Co-locate index data with a parent table for faster lookups.
- **STORING clause**: Include additional columns in the index to avoid back-joins to the base table.
- **NULL-filtered indexes**: Exclude rows with NULL values for sparse properties.
- Use `FORCE_INDEX` hint when the optimizer doesn't automatically choose the best index.

```sql
-- Regular secondary index
CREATE INDEX SingersByLastName ON Singers(LastName);

-- Interleaved index
CREATE INDEX SongsBySingerAlbumSongName 
  ON Songs(SingerId, AlbumId, SongName),
  INTERLEAVE IN Albums;

-- Index with STORING clause
CREATE INDEX AlbumsByTitle ON Albums(AlbumTitle) 
  STORING (MarketingBudget);
```

### Spanner Graph
- Graph database capabilities built into Spanner (Enterprise and Enterprise Plus editions).
- Uses **ISO GQL** (Graph Query Language) compatible interface.
- Define property graphs over existing Spanner tables using `CREATE PROPERTY GRAPH` (no data migration needed).
- **Nodes**: Mapped from table rows. Element key defaults to primary key.
- **Edges**: Directed relationships between nodes. Can interleave in parent table.
- **Properties**: Columns from input tables exposed as node/edge properties.
- **Labels**: Classify node and edge types (defaults to table name).
- Use cases: fraud detection, recommendations, social networks, supply chain, knowledge graphs.
- Graph-optimized storage and query enhancements.
- Supports interoperability between relational SQL and graph queries.
- Optimize reverse edge traversal with secondary indexes interleaved in destination node table.

### PostgreSQL Interface
- Spanner supports a PostgreSQL-compatible interface (dialect).
- Allows PostgreSQL syntax for DDL, DML, and queries.
- Applications can use standard PostgreSQL drivers and tools.
- Some limitations compared to GoogleSQL dialect (e.g., Spanner Graph does not support PostgreSQL interface).
- Useful for teams with PostgreSQL expertise or for migration scenarios.

### Additional Features
- **Full-text search**: Create search indexes for text search (Enterprise/Enterprise Plus).
- **Vector search**: KNN and ANN distance functions with vector indexes (Enterprise/Enterprise Plus).
- **Geo-partitioning**: Place data in specific regions for compliance (Enterprise Plus).
- **Tiered storage**: SSD + HDD tiers for cost optimization.
- **Throughput-optimized writes**: Increase write throughput for specific workloads.
- **Managed autoscaler**: Automatically adjust compute capacity based on utilization (Enterprise/Enterprise Plus).
- **Leader-aware routing**: Routes read-write transactions to the leader region to reduce latency.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| External consistency | Strongest guarantee; simplifies app development | Small write latency overhead from TrueTime coordination |
| Global distribution | Multi-region HA with 99.999% SLA | Multi-region writes have higher latency (quorum across regions) |
| Relational + scale | SQL with horizontal scaling | More expensive than NoSQL for simple key-value workloads |
| Interleaved tables | Excellent parent-child co-location | Schema must be designed upfront; changes are complex |
| Secondary indexes | Fully consistent, online creation | Backfill time depends on data size and instance load |
| PostgreSQL interface | Familiar syntax | Some Spanner features (Graph, GoogleSQL-specific) not available |
| Managed autoscaler | Automatic capacity management | May not react fast enough for sudden spikes |

---

## Pricing & Cost Optimization

### Editions

| Edition | Key Features | Availability |
|---------|-------------|--------------|
| **Standard** | Regional configs, basic features | Regional only |
| **Enterprise** | Spanner Graph, full-text search, vector search, managed autoscaler, custom read-only replicas | Regional + dual-region |
| **Enterprise Plus** | Multi-region configs, geo-partitioning, advanced compliance | All configurations |

### Pricing Components
- **Compute**: Per node-hour (or per 100 PU-hour). Price varies by edition and region.
- **Storage**: Per GB/month. SSD and HDD (tiered) priced separately.
- **Network**: Cross-region reads and multi-region replication included in multi-region pricing. Cross-region client traffic charged.
- **Backups**: Per GB/month for backup storage.

### Performance per Node (Regional)
| Metric | Value |
|--------|-------|
| Peak reads (SSD) | ~22,500 QPS per region |
| Peak writes (SSD) | ~3,500 QPS total |
| Peak writes with throughput-optimized | ~22,500 QPS total |
| Storage | 10 TiB per node |

### Cost Optimization Strategies
1. **Use processing units** for small workloads (minimum 100 PUs instead of 1 full node).
2. **Right-size compute**: Monitor CPU utilization; keep below 65% (regional) or 45% per region (multi-region).
3. **Use stale reads** (15+ seconds staleness in multi-region) to avoid routing to leader region.
4. **Use tiered storage** to store infrequently accessed data on HDD.
5. **Add indexes after data loading** (bulk load first, then create indexes for faster backfill).
6. **Use throughput-optimized writes** for batch ingestion scenarios.
7. **Use managed autoscaler** (Enterprise/Plus) to automatically scale compute up/down.
8. **Free trial**: 90-day regional instance, 10 GB storage, limited compute.

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| Databases per instance (>= 1 node) | 100 |
| Databases per instance (< 1 node) | 10 per 100 PUs |
| Roles per database | 100 |
| Storage per node | 10 TiB |
| Database ID length | 2-30 characters |
| Backup retention | Max 1 year |
| Concurrent backup operations per database | 1 (on-demand) |
| Concurrent restore operations per instance | 10 |
| Max transaction duration | 60 seconds (strong reads); configurable |
| Max columns per table | 1,024 |
| Max index count per database | Based on schema complexity |
| Interleaving depth | 7 levels |

---

## Security & Compliance

- **Encryption**: Data encrypted at rest (Google-managed, CMEK, or Cloud EKM). Encrypted in transit.
- **IAM**: Fine-grained database-level roles. Control access to databases, tables, and operations.
- **Fine-grained access control**: Database roles for table-level and column-level permissions.
- **VPC Service Controls**: Restrict Spanner API access within security perimeters.
- **Audit logging**: Cloud Audit Logs for admin and data access.
- **CMEK**: Customer-managed encryption keys for data at rest.
- **Assured Workloads**: Enterprise Plus supports compliance controls (FedRAMP, CJIS, IL4, ITAR) via Assured Workloads.
- **Data residency**: Instance configuration determines geographic placement.
- **Private connectivity**: Private Google Access, VPC peering.

---

## Operational Excellence & Reliability

- **SLA**: 99.999% for regional (with Enterprise), dual-region, and multi-region configurations.
- **Automatic sharding**: Spanner creates, splits, and merges data splits automatically based on load.
- **Zero-downtime maintenance**: Schema changes, node scaling, and software updates happen without downtime.
- **Online schema changes**: Add/drop tables, columns, indexes without taking the database offline.
- **Backup and restore**: Automated backup schedules, point-in-time recovery, on-demand backups.
- **Monitoring**: Cloud Monitoring, Query Insights, Query Plan Visualizer, Key Visualizer, introspection tools.
- **Leader-aware routing**: Dynamically routes transactions to reduce latency in multi-region configs.
- **Managed autoscaler**: Enterprise/Plus editions auto-adjust compute capacity.

---

## Best Practices

### Schema Design
1. **Avoid hotspots**: Do not use monotonically increasing values (timestamps, sequential IDs) as the first part of primary keys.
2. **Use UUIDs or bit-reversed sequences** for primary keys to distribute writes.
3. **Use interleaved tables** for parent-child relationships that are frequently joined.
4. **Design primary keys** for your most common access patterns.
5. **Add secondary indexes** for alternate query patterns. Use STORING clause to avoid back-joins.

### Performance
6. **Place compute near the leader region** for write-heavy workloads in multi-region configs.
7. **Use stale reads** (15+ seconds) outside the leader region for better read performance.
8. **Keep CPU utilization below 65%** (regional) or **45% per region** (multi-region).
9. **Use throughput-optimized writes** for large batch operations.
10. **Avoid large transactions**: Keep transactions short and small.

### Operations
11. **Load data before creating indexes**: Create indexes after bulk data load for faster backfill.
12. **Monitor with Key Visualizer** and Query Insights for hotspot detection and query optimization.
13. **Use the managed autoscaler** for automatic capacity management.
14. **Test schema design** with representative data before production deployment.

---

## Alternatives & Comparison

| Feature | Spanner | AlloyDB | Cloud SQL | CockroachDB | Amazon Aurora |
|---------|---------|---------|-----------|-------------|---------------|
| Distribution | Global (multi-region) | Regional (cross-region replication) | Regional (read replicas) | Global | Regional (global DB option) |
| Consistency | External consistency | Strong (regional) | Strong (regional) | Serializable | Strong (regional) |
| SQL dialect | GoogleSQL + PostgreSQL | PostgreSQL | MySQL/PostgreSQL | PostgreSQL | MySQL/PostgreSQL |
| Horizontal scaling | Yes (automatic sharding) | Read scaling only | Read replicas only | Yes | Read replicas |
| SLA | Up to 99.999% | 99.99% | 99.95-99.99% | Self-managed | 99.99% |
| Graph | Spanner Graph (GQL) | No | No | No | No |
| Vector search | Yes | Yes (ScaNN) | pgvector | No | pgvector |
| HTAP | Limited | Yes (columnar engine) | No | No | No |
| Min compute | 100 PUs | 2 vCPUs | 1 vCPU | Self-managed | 2 vCPUs |
| Pricing | Per node-hour + storage | Per vCPU-hour + storage | Per vCPU-hour + storage | Self-managed | Per ACU-hour + storage |

### When to Choose Spanner
- Need globally distributed, strongly consistent relational database.
- Mission-critical applications requiring 99.999% availability.
- Financial systems, inventory management, gaming leaderboards requiring external consistency.
- Graph workloads on relational data (Spanner Graph).
- Applications needing both SQL and horizontal write scaling.

### When NOT to Choose Spanner
- Simple, single-region relational workloads -> Choose **Cloud SQL** or **AlloyDB**.
- PostgreSQL compatibility with HTAP -> Choose **AlloyDB**.
- Massive-scale analytics -> Choose **BigQuery**.
- Low-latency key-value at extreme scale -> Choose **Bigtable**.
- Budget-constrained small applications -> Choose **Cloud SQL** or **Firestore**.

---

## Exam Tips & Pitfalls

1. **External consistency > serializability > linearizability > strong consistency**. Spanner provides external consistency by default. Know the hierarchy.
2. **TrueTime enables external consistency**. It assigns monotonically increasing timestamps to transactions, ensuring real-time ordering without global communication.
3. **Interleaved tables**: Used for parent-child co-location. Primary key of child must START with parent's primary key. Max 7 levels deep.
4. **Secondary indexes are fully consistent** (not eventually consistent). They are backfilled automatically when created on existing tables.
5. **Multi-region = higher write latency** because write quorum spans multiple regions. Place write-heavy compute in the leader region.
6. **Stale reads (15+ seconds)** in multi-region configs avoid routing to leader, improving read latency.
7. **Processing units vs. nodes**: 1 node = 1,000 PUs. Use PUs for small instances (100 PU minimum).
8. **Spanner Graph**: Available in Enterprise/Enterprise Plus. Uses GQL (not available in PostgreSQL interface). Created with `CREATE PROPERTY GRAPH` over existing tables.
9. **Hotspot prevention**: Never use monotonically increasing keys (timestamps, auto-increment). Use UUID, hash prefix, or bit-reversed sequence.
10. **CPU utilization targets**: 65% for regional, 45% per region for multi-region.
11. **Schema changes are online**: No downtime. But adding indexes to large tables can take hours (backfill at low priority).
12. **Spanner does NOT provide eventual consistency** as a default. Stale reads provide a controlled alternative with strong guarantees.
13. **PostgreSQL interface**: Useful for compatibility but does not support all Spanner features (e.g., no Spanner Graph, some GoogleSQL-specific functions).
14. **Editions matter**: Standard = regional only, basic features. Enterprise = Graph, search, vector, autoscaler. Enterprise Plus = multi-region, geo-partitioning.
15. **No serverless pricing model**: Spanner charges for provisioned compute (PUs/nodes) even when idle. Managed autoscaler helps but cannot scale to zero.

---

## References

- [Spanner Overview](https://docs.cloud.google.com/spanner/docs/overview)
- [TrueTime and External Consistency](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency)
- [Instance Configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations)
- [Compute Capacity, Nodes, and Processing Units](https://docs.cloud.google.com/spanner/docs/compute-capacity)
- [Schema Design Best Practices](https://docs.cloud.google.com/spanner/docs/schema-design)
- [Secondary Indexes](https://docs.cloud.google.com/spanner/docs/secondary-indexes)
- [Interleaved Tables](https://docs.cloud.google.com/spanner/docs/schema-and-data-model)
- [Spanner Graph Overview](https://docs.cloud.google.com/spanner/docs/graph/overview)
- [Spanner Graph Schema Design](https://docs.cloud.google.com/spanner/docs/graph/schema-overview)
- [Spanner Graph Queries](https://docs.cloud.google.com/spanner/docs/graph/queries-overview)
- [Spanner Graph Best Practices](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema)
- [ISO Standards Compliance](https://docs.cloud.google.com/spanner/docs/graph/iso-standards)
- [Spanner Editions Overview](https://docs.cloud.google.com/spanner/docs/editions-overview)
- [Performance](https://docs.cloud.google.com/spanner/docs/performance)
- [Replication](https://docs.cloud.google.com/spanner/docs/replication)
- [Quotas and Limits](https://docs.cloud.google.com/spanner/quotas)
- [Spanner Pricing](https://cloud.google.com/spanner/pricing)
- [Free Trial Instance](https://docs.cloud.google.com/spanner/docs/free-trial-instance)
- [Migrating from DynamoDB to Spanner](https://docs.cloud.google.com/spanner/docs/migrating-dynamodb-to-cloud-spanner)

---

# 26. Cloud SQL

## Executive Summary

Cloud SQL is Google Cloud's fully managed relational database service supporting **MySQL**, **PostgreSQL**, and **SQL Server**. It automates provisioning, patching, backups, and replication while providing high availability, read replicas, and secure connectivity options. Cloud SQL comes in two editions: **Enterprise** (standard) and **Enterprise Plus** (premium performance, availability, and observability). It is the go-to choice for lift-and-shift migrations of traditional RDBMS workloads to GCP and for applications that require ACID transactions, relational schemas, and SQL compatibility.

---

## Architecture

### Core Components

- **Primary Instance**: The main read/write database instance running in a single zone.
- **Standby Instance (HA)**: A synchronous replica in a different zone within the same region, used for automatic failover.
- **Read Replicas**: Asynchronous replicas that serve read traffic, can be in-region, cross-region, or cascading.
- **Cloud SQL Auth Proxy**: A client-side proxy that provides secure, authenticated, and encrypted connections to Cloud SQL instances.

### High Availability (HA) Configuration

- HA instances are also called **regional instances** -- they have a primary zone and a secondary zone within the same region.
- Uses **synchronous replication** to regional persistent disk: all writes are committed to both zones before being acknowledged.
- **Failover** is automatic. When the primary becomes unresponsive (heartbeat failure), the standby becomes the new primary. Typical failover time is approximately **60 seconds**.
- After failover, the original primary is destroyed and recreated as the new standby.
- **Failback** can be triggered manually to return the primary to the original zone.
- Automated backups and PITR must be enabled for HA instances.

### Read Replicas

- **Up to 10 read replicas** per primary (MySQL/PostgreSQL); up to 8 for SQL Server.
- **Cascading replicas**: up to 4 levels deep (including the primary).
- **Cross-region read replicas**: supported for disaster recovery and bringing reads closer to users.
- Replicas cannot be backed up independently; backups are on the primary only.
- **DR replicas**: can be promoted to primary during a disaster (advanced DR in Enterprise Plus).
- Replicas share maintenance windows with the primary; replicas are updated first, then the primary.
- No built-in load balancing between replicas -- you implement this yourself (e.g., connection pooling).

### Connectivity Options

| Method | Best For | Key Characteristics |
|--------|----------|---------------------|
| **Cloud SQL Auth Proxy** | Public IP connections | Automatic TLS 1.3 encryption, IAM-based auth, no authorized networks needed |
| **Cloud SQL Language Connectors** | Java, Python, Go, Node.js apps | Same benefits as Auth Proxy, embedded in application |
| **Direct Connection (Private IP)** | Low-latency internal access | Uses VPC peering, lowest latency, manage SSL/TLS yourself |
| **Direct Connection (Public IP)** | External clients | Requires authorized networks and SSL certificates |
| **Private Service Connect** | Advanced networking | Endpoint-based, no VPC peering required |

**Recommendation**: Use Private IP with direct connection for internal workloads. Use Cloud SQL Auth Proxy or Language Connectors for public IP connections.

### Editions

| Feature | Enterprise | Enterprise Plus |
|---------|-----------|-----------------|
| SLA | 99.95% (excludes maintenance) | 99.99% (includes maintenance) |
| Maintenance downtime | < 60 seconds | < 1 second (near-zero) |
| Data Cache | No | Yes (local SSD, up to 4x read improvement) |
| Machine Series | Shared core, Dedicated core, N4 | N2, C4A |
| Max vCPUs | 96 | 128 |
| Query Insights retention | 7 days | 30 days |
| Advanced DR | No | Yes |
| Managed Connection Pooling | No | Yes |
| AI-assisted troubleshooting | No | Yes |
| Index Advisor | No | Yes |

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Fully managed (patching, backups, HA) | No superuser/SUPER privileges |
| Supports 3 major RDBMS engines | Max storage ~64 TB (engine-dependent) |
| Easy HA with synchronous replication | HA doubles the cost |
| Cloud SQL Auth Proxy simplifies security | Higher latency than self-managed on Compute Engine |
| Enterprise Plus near-zero downtime maintenance | Enterprise Plus costs more |
| Cross-region replicas for DR | No multi-master / active-active writes |
| IAM database authentication (MySQL, PostgreSQL) | SQL Server does not support IAM DB auth |
| PITR for all engines | PITR log retention: 7 days (Enterprise), 35 days (Enterprise Plus) |

---

## Pricing & Cost Optimization

### Pricing Components

1. **Instance (vCPU + Memory)**: Charged per second (minimum 1 minute). Pricing varies by edition, machine series, and region.
2. **Storage**: SSD or HDD (Enterprise), Performance PD-SSD (Enterprise Plus N2), Hyperdisk Balanced (N4). Charged per GB/month.
3. **Network Egress**: Cross-region replication, internet egress.
4. **HA**: Doubles CPU, RAM, and storage costs.
5. **Backups**: Charged per GB stored.
6. **IP Address**: Static IP charges if not attached.

### Cost Optimization Strategies

- **Right-size instances**: Use Query Insights to identify over-provisioned instances.
- **Use shared-core instances** (db-f1-micro, db-g1-small) for dev/test.
- **Stop instances** when not in use (dev/test environments).
- **Use committed use discounts** (CUDs) for predictable workloads.
- **Enable automatic storage increase** but set a cap to prevent runaway costs.
- **Use read replicas** for read-heavy workloads instead of scaling up the primary.
- **Choose HDD** for non-performance-sensitive workloads.
- **Consider Autoclass or lifecycle policies** if Cloud SQL exports data to GCS for archival.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Max storage per instance | Up to 64 TB (varies by engine and machine type) |
| Max read replicas (MySQL/PostgreSQL) | 10 per primary |
| Max read replicas (SQL Server) | 8 per primary |
| Cascading replica depth | 4 levels (including primary) |
| Max concurrent connections | Depends on instance size and engine |
| Max databases per instance | Engine-dependent (e.g., 4096 for MySQL) |
| No superuser privileges | SUPER, FILE, SHUTDOWN not available |
| Backup retention | Configurable, up to 365 days for automated backups |
| Maintenance window | Can defer up to 90 days; deny maintenance period available |
| No cross-region HA | HA is intra-region only; use cross-region replicas for DR |

---

## Security & Compliance

### Authentication & Authorization

- **IAM database authentication**: Available for MySQL and PostgreSQL. Users authenticate with OAuth 2.0 tokens instead of passwords.
- **Cloud SQL Auth Proxy**: Provides IAM-based connection authorization and automatic TLS encryption.
- **Cloud SQL Language Connectors**: Embedded libraries for Java, Python, Go, Node.js with same security benefits.
- **Built-in database auth**: Standard username/password authentication.

### Encryption

- **Data at rest**: Encrypted by default with Google-managed keys. Supports **CMEK** (Customer-Managed Encryption Keys) and **Cloud EKM** (External Key Manager).
- **Data in transit**: TLS 1.3 via Auth Proxy or configured SSL certificates. Enforcing SSL is recommended.

### Network Security

- **Private IP**: Uses VPC peering for private, internal-only access.
- **Private Service Connect**: Endpoint-based connectivity without VPC peering.
- **VPC Service Controls**: Prevents data exfiltration.
- **Authorized Networks**: Whitelist IP ranges for public IP access.
- **Connection Organization Policies**: Restrict connection types at the org level.

### Compliance

- Cloud SQL is covered by SOC 1/2/3, ISO 27001, HIPAA, PCI DSS, FedRAMP.
- **Access Transparency** and **Key Access Justifications** supported.
- **Audit logging**: Cloud Audit Logs for admin and data access.

---

## Operational Excellence & Reliability

### Backups

- **Automated backups**: Configurable schedule, retention up to 365 days.
- **On-demand backups**: Manual backups that persist until deleted.
- **Point-in-time recovery (PITR)**: Restore to any second within the log retention window (7 or 35 days).
- Backups are stored in the same region as the instance (multi-region backup location configurable).

### Maintenance

- **Maintenance windows**: Specify day and hour for updates.
- **Deny maintenance periods**: Block maintenance for up to 90 days.
- **Self-service maintenance**: Trigger maintenance at your convenience.
- **Enterprise Plus**: Near-zero downtime maintenance (< 1 second).

### Monitoring & Observability

- **Query Insights**: Identify slow queries, analyze query plans, filter by database/user/tag.
- **Enterprise Plus Query Insights**: Wait event analysis, index advisor, AI-assisted troubleshooting, 30-day retention.
- **Cloud Monitoring**: CPU, memory, storage, connections, replication lag metrics.
- **Cloud Logging**: Database logs exported to Cloud Logging.

### Disaster Recovery

- Cross-region read replicas for DR.
- **Enterprise Plus Advanced DR**: Designated DR replicas, switchover with zero data loss, DR drills.
- Clone instances for testing without impacting production.

---

## Best Practices

1. **Always enable HA** for production workloads.
2. **Use Private IP** for internal applications to reduce latency and attack surface.
3. **Use Cloud SQL Auth Proxy** for any public IP connections.
4. **Enable automated backups and PITR** -- these are required for HA anyway.
5. **Set maintenance windows** during low-traffic periods.
6. **Use read replicas** to offload analytics and reporting queries.
7. **Monitor replication lag** on read replicas.
8. **Right-size instances** using Query Insights and Cloud Monitoring data.
9. **Enable IAM database authentication** for PostgreSQL/MySQL to integrate with GCP IAM.
10. **Use connection pooling** (e.g., PgBouncer, ProxySQL, or Enterprise Plus Managed Connection Pooling) to manage connection limits.
11. **Test failover regularly** by manually initiating failover.
12. **Use CMEK** if your compliance requirements mandate customer-controlled encryption keys.

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Cloud SQL** | Managed MySQL/PostgreSQL/SQL Server with HA, backups, and easy migration |
| **AlloyDB** | PostgreSQL-compatible, need highest performance (4x faster than standard PostgreSQL for transactional, 100x for analytical) |
| **Cloud Spanner** | Global distribution, horizontal scaling, 99.999% SLA, unlimited scale |
| **Bare Metal Solution** | Need Oracle or specialized RDBMS on dedicated hardware |
| **Self-managed on Compute Engine** | Need SUPER privileges, unsupported extensions, or full OS control |
| **Firestore / Bigtable** | NoSQL workloads, not relational |

### Cloud SQL vs. AlloyDB

- AlloyDB offers better performance for PostgreSQL workloads but costs more.
- AlloyDB provides columnar engine for analytical queries.
- Cloud SQL supports MySQL and SQL Server; AlloyDB is PostgreSQL-only.

### Cloud SQL vs. Cloud Spanner

- Cloud Spanner offers global consistency and horizontal scaling but at higher cost.
- Cloud SQL is better for traditional RDBMS lift-and-shift.
- Spanner uses GoogleSQL or PostgreSQL interface but is not a drop-in replacement.

---

## Exam Tips & Pitfalls

1. **HA costs 2x**: Know that an HA-configured instance costs double (CPU + RAM + storage).
2. **HA is intra-region only**: Cloud SQL HA uses synchronous replication within a region. For cross-region DR, use cross-region read replicas.
3. **Read replicas cannot serve as failover targets** unless they are specifically configured as DR replicas (Enterprise Plus).
4. **Cloud SQL Auth Proxy does NOT create a new network path** -- it uses existing IP connectivity (public or private).
5. **Failover takes ~60 seconds** for Enterprise edition; Enterprise Plus provides near-zero downtime.
6. **No SUPER privileges**: If a question mentions needing SUPER or full OS access, Cloud SQL is NOT the answer.
7. **Maintenance order**: Read replicas are updated FIRST, then the primary. This minimizes read disruption.
8. **IAM DB auth is NOT available for SQL Server**.
9. **Cannot stop a read replica** -- you can restart, delete, or disable replication, but not stop it.
10. **Before deleting a primary**, you must first promote or delete all read replicas.
11. **Before restoring from backup**, you must promote or delete all read replicas.
12. **Private IP uses VPC peering**; once assigned, Private IP cannot be removed.
13. **PITR requires binary logging (MySQL) or WAL (PostgreSQL)** to be enabled.
14. **Shared-core instances (f1-micro, g1-small) do NOT qualify for the SLA**.

---

## References

- [Cloud SQL Feature Support](https://docs.cloud.google.com/sql/docs/feature_support)
- [Cloud SQL High Availability](https://docs.cloud.google.com/sql/docs/mysql/high-availability)
- [Cloud SQL Read Replicas](https://docs.cloud.google.com/sql/docs/mysql/replication)
- [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/mysql/sql-proxy)
- [Cloud SQL Connection Options](https://docs.cloud.google.com/sql/docs/mysql/connection-options)
- [Cloud SQL Editions](https://docs.cloud.google.com/sql/docs/mysql/editions-intro)
- [Cloud SQL Machine Series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview)
- [Cloud SQL Pricing](https://cloud.google.com/sql/pricing)
- [Cloud SQL IAM Database Authentication](https://docs.cloud.google.com/sql/docs/postgres/authentication)
- [Cloud SQL Backups](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backups)
- [Cloud SQL Maintenance](https://docs.cloud.google.com/sql/docs/mysql/maintenance)
- [Cloud SQL Query Insights](https://docs.cloud.google.com/sql/docs/mysql/using-query-insights)
- [Cloud SQL Private IP](https://docs.cloud.google.com/sql/docs/mysql/configure-private-ip)
- [Cloud SQL Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect)

---

# 27. Cloud Storage (GCS)

## Executive Summary

Google Cloud Storage (GCS) is a globally available, highly durable (99.999999999% -- eleven 9s) object storage service. It provides unlimited storage with no minimum object size, supports multiple storage classes for cost optimization, and offers features like lifecycle management, versioning, retention policies, signed URLs, and transfer services. GCS serves as the foundational storage layer for data lakes, backups, static website hosting, ML training data, and virtually any unstructured data workload on GCP.

---

## Architecture

### Core Concepts

- **Buckets**: Top-level containers for objects. Each bucket has a globally unique name, a location (region, dual-region, multi-region, or zone), a default storage class, and access control settings.
- **Objects**: Individual files stored in buckets, identified by name (key) within the flat namespace. Each object has metadata, a generation number, and a metageneration number.
- **Flat Namespace**: GCS does not have true directories; the "/" in object names is a naming convention. Managed Folders provide folder-level IAM.

### Storage Classes

| Storage Class | API Name | Min Storage Duration | Retrieval Fees | Use Case |
|---------------|----------|---------------------|----------------|----------|
| **Rapid** | RAPID | None | None | AI/ML, analytics (zonal buckets only) |
| **Standard** | STANDARD | None | None | Frequently accessed ("hot") data |
| **Nearline** | NEARLINE | 30 days | Yes | Accessed ~once/month |
| **Coldline** | COLDLINE | 90 days | Yes | Accessed ~once/quarter |
| **Archive** | ARCHIVE | 365 days | Yes | Accessed <once/year, compliance archives |

**Key properties shared by all classes:**
- 99.999999999% (eleven 9s) annual durability.
- Low latency (milliseconds) -- even Archive class has no offline retrieval delay.
- Same APIs, tools, and security model across all classes.

### Availability SLAs

| Location Type | Standard | Nearline/Coldline/Archive |
|---------------|----------|--------------------------|
| Multi-region | 99.95% | 99.9% |
| Dual-region | 99.95% | 99.9% |
| Region | 99.9% | 99.0% |

### Autoclass

- Automatically transitions objects between storage classes based on access patterns.
- Eliminates manual lifecycle management for cost optimization.
- Objects start as Standard and move to cooler classes when not accessed; moves back to warmer classes when accessed again.
- Cannot use SetStorageClass lifecycle rules when Autoclass is enabled.

---

## Key Features

### Object Lifecycle Management

- **Rules** define automatic actions (Delete, SetStorageClass, AbortIncompleteMultipartUpload) based on conditions (age, storage class, creation date, etc.).
- **SetStorageClass transitions** follow a one-way hierarchy: Standard -> Nearline -> Coldline -> Archive.
- Lifecycle rules are evaluated daily (not real-time).
- Lifecycle Delete respects retention policies and object holds -- it will not delete objects until retention is satisfied.

### Object Versioning

- When enabled, replacing or deleting a live object creates a **noncurrent version**.
- Noncurrent versions are identified by generation number.
- Deleting a noncurrent version makes it soft-deleted (retained for soft-delete retention period, default 7 days).
- Versioning + lifecycle rules = powerful protection (e.g., delete noncurrent versions after N days).
- **Important**: After changing versioning config, wait 30 seconds before deleting/replacing objects.

### Retention Policies & Object Lock

- **Bucket-level retention policy**: Prevents deletion/replacement of objects until they reach a minimum age.
- **Locked retention policy**: Once locked, the retention period CANNOT be reduced or removed (compliance use case).
- **Object-level retention**: Individual objects can have their own retention configuration.
- **Object holds**: Temporary holds and event-based holds prevent deletion regardless of retention.
- An object can be subject to BOTH bucket-level and object-level retention -- both must be satisfied.

### Signed URLs

- Provide **time-limited access** to specific objects without requiring GCP credentials.
- Generated using a service account key or HMAC key.
- Support GET (download), PUT (upload), and other HTTP methods.
- **Maximum expiration**: 7 days (604,800 seconds) for V4 signing.
- Use `gcloud storage sign-url` or client libraries to create them.
- The service account needs `iam.serviceAccounts.signBlob` permission (Service Account Token Creator role).
- Signed URLs work with XML API endpoints only.

### Transfer Service

- **Storage Transfer Service**: For large-scale data movement from AWS S3, Azure Blob, other cloud providers, HTTP sources, or between GCS buckets.
- **Transfer Appliance**: Physical appliance for offline/bulk data transfer (petabyte-scale).
- **gcloud storage / gsutil**: CLI tools for smaller transfers, supports parallel uploads.
- **Max concurrent transfer operations**: 200 per project.
- Supports manifest-based transfers, bandwidth management, metadata preservation.

### Soft Delete

- Enabled by default with a 7-day retention period.
- Soft-deleted objects can be restored within the retention window.
- Provides protection against accidental deletion.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Eleven 9s durability | Object storage, not file system (no append, no partial update) |
| Unlimited storage, no minimum object size | Eventual consistency for some operations (listing after delete) |
| Low latency even for Archive class | Minimum storage duration charges for Nearline/Coldline/Archive |
| Global accessibility | Egress costs can be significant for large data transfers |
| Rich lifecycle management | Lifecycle rules evaluated daily, not in real-time |
| Autoclass simplifies cost management | Autoclass not compatible with SetStorageClass lifecycle rules |
| Strong consistency for object read-after-write | No native POSIX file system semantics (use Cloud Storage FUSE for that) |

---

## Pricing & Cost Optimization

### Pricing Components

1. **Storage**: Per GB/month, varies by class and location. Standard > Nearline > Coldline > Archive for storage cost; inverse for access cost.
2. **Operations**: Per 10,000 operations (Class A: mutations/writes, Class B: reads/metadata).
3. **Retrieval**: Per GB for Nearline, Coldline, Archive.
4. **Network Egress**: Free within same region to GCP services; charged for internet and cross-region.
5. **Early deletion**: If objects are deleted before min storage duration, you pay the remainder.
6. **Replication**: Turbo replication for dual-regions has additional cost.

### Cost Optimization Strategies

- **Use Autoclass** to automatically optimize storage class based on access patterns.
- **Lifecycle rules** to transition to cheaper classes and delete old data.
- **Choose appropriate location type**: Regional is cheapest; multi-region for global access.
- **Avoid early deletion** by understanding minimum storage durations.
- **Compress data** before storing to reduce storage and egress costs.
- **Use Requester Pays** for shared datasets to shift egress costs.
- **Monitor with Cloud Monitoring** and set budget alerts.
- **Use Storage Insights** inventory reports to understand data distribution.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Maximum object size | 5 TiB |
| Maximum bucket name length | 63 characters (222 with dots) |
| Maximum object name length | 1024 bytes (UTF-8) |
| Buckets per project | Soft limit, can be increased |
| Object listing glob pattern size | 1024 bytes |
| Resumable upload session duration | 7 days |
| XML API multipart upload parts | 10,000 parts, each 5 MiB-5 GiB |
| HMAC keys per service account | 10 |
| Managed folders nesting | 15 levels |
| Signed URL max expiration (V4) | 7 days |
| Bandwidth per region (Google egress) | 200 Gbps default quota |
| Batch request size | < 10 MiB, max 100 calls |
| Inventory report configs per bucket | 100 |

---

## Security & Compliance

### Access Control

- **Uniform bucket-level access**: Recommended. All access controlled by IAM only (no ACLs).
- **Fine-grained (ACLs)**: Legacy. Per-object ACLs alongside IAM.
- **Managed Folders**: Folder-level IAM within a bucket.
- **Signed URLs / Signed Policy Documents**: Temporary, scoped access without requiring GCP identity.

### Encryption

- **Default**: Google-managed encryption keys (automatic, no config needed).
- **CMEK**: Customer-Managed Encryption Keys via Cloud KMS.
- **CSEK**: Customer-Supplied Encryption Keys (you provide the key per request).
- **Client-side encryption**: Encrypt before uploading.

### Compliance & Data Protection

- **Bucket Lock** (locked retention policy): For regulatory compliance (SEC 17a-4, CFTC, FINRA).
- **Object holds**: Temporary and event-based holds for litigation holds.
- **VPC Service Controls**: Define security perimeters to prevent data exfiltration.
- **Organization Policy constraints**: Enforce retention policies, restrict public access.
- **Detailed audit logging mode**: Enhanced logging for compliance.
- **Soft delete**: Protection against accidental deletion.

---

## Operational Excellence & Reliability

### Durability & Availability

- **Eleven 9s durability** across all storage classes and locations.
- **Geo-redundancy**: Multi-region and dual-region buckets replicate across geographically separate data centers.
- **Turbo replication**: RPO of 15 minutes for dual-region buckets (additional cost).

### Monitoring

- **Cloud Monitoring**: Request counts, latency, bandwidth, storage usage.
- **Cloud Audit Logs**: Admin activity and data access logging.
- **Storage Insights**: Inventory reports for large-scale bucket analysis.
- **Pub/Sub notifications**: Trigger on object changes (create, delete, archive, metadata update).

### Performance

- **Parallel composite uploads**: Upload large files in parallel parts.
- **Resumable uploads**: Fault-tolerant uploads for large files.
- **gcloud storage**: Supports parallel operations, sliced downloads.
- **Cloud Storage FUSE**: Mount buckets as file systems for applications that need POSIX semantics.
- **Rapid storage class**: Optimized for AI/ML workloads in zonal buckets with higher throughput.

---

## Best Practices

1. **Use Uniform bucket-level access** for simplified and consistent access control.
2. **Enable Object Versioning** for critical data to protect against accidental overwrites.
3. **Set lifecycle rules** to automatically transition and delete objects.
4. **Use Autoclass** when access patterns are unpredictable.
5. **Enable soft delete** (default 7 days) as a safety net.
6. **Lock retention policies** only when required for compliance -- this is irreversible.
7. **Use signed URLs** for temporary external access instead of making buckets public.
8. **Choose the right location**: Co-locate with compute for performance; use multi-region for global availability.
9. **Use Transfer Service** for large-scale or recurring transfers from other clouds.
10. **Do not use parallel composite uploads** with retention policies (component parts cannot be deleted).
11. **Enable Pub/Sub notifications** for event-driven architectures.
12. **Use requester pays** for shared datasets.

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Cloud Storage (GCS)** | Object storage for data lakes, backups, static content, ML data |
| **Persistent Disk** | Block storage for VMs (attached disks) |
| **Filestore** | Managed NFS file system for workloads needing POSIX semantics |
| **Cloud Storage FUSE** | Mount GCS as a file system (less performant than Filestore) |
| **AWS S3** | Equivalent service on AWS |
| **Azure Blob Storage** | Equivalent service on Azure |

### GCS vs. Filestore

- GCS: Object storage, global, unlimited capacity, eleven 9s durability.
- Filestore: NFS file system, regional, capacity provisioned upfront, for apps needing file system semantics.

### GCS vs. Persistent Disk

- GCS: Object storage for unstructured data.
- Persistent Disk: Block storage for VM boot/data disks.

---

## Exam Tips & Pitfalls

1. **All storage classes have the same durability** (eleven 9s). They differ in availability, access cost, and minimum storage duration.
2. **Archive class is NOT offline** -- data is available in milliseconds, unlike AWS Glacier Deep Archive (which has hours-long retrieval).
3. **Lifecycle rules are evaluated once per day** -- not real-time. Do not expect immediate transitions.
4. **SetStorageClass can only go "colder"**: Standard -> Nearline -> Coldline -> Archive. Cannot go from Archive to Standard via lifecycle.
5. **Locked retention policies are irreversible** -- you cannot unlock, reduce, or remove them.
6. **Signed URLs max 7 days** (V4). If a question asks about access lasting longer, use IAM or ACLs.
7. **Minimum storage duration**: Nearline=30d, Coldline=90d, Archive=365d. If data is deleted early, you still pay for the full duration.
8. **Autoclass vs. Lifecycle**: Autoclass moves objects in both directions automatically; lifecycle SetStorageClass only moves colder.
9. **Object versioning** creates noncurrent versions on overwrite/delete. Combined with lifecycle rules, you can auto-clean old versions.
10. **Transfer Service** is for large-scale, scheduled, or cross-cloud transfers. For small ad-hoc transfers, use `gcloud storage cp`.
11. **Requester Pays**: The requester (not the bucket owner) pays for access and egress. Useful for sharing public datasets.
12. **CMEK vs. CSEK**: CMEK uses Cloud KMS-managed keys; CSEK requires you to supply the key with every request.
13. **Soft delete** is separate from Object Versioning -- it applies even without versioning enabled.
14. **Bucket names are globally unique** and visible in URLs -- never put sensitive information in bucket names.

---

## References

- [Cloud Storage Documentation](https://docs.cloud.google.com/storage/docs)
- [Storage Classes](https://docs.cloud.google.com/storage/docs/storage-classes)
- [Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [Object Versioning](https://docs.cloud.google.com/storage/docs/object-versioning)
- [Retention Policies & Bucket Lock](https://docs.cloud.google.com/storage/docs/bucket-lock)
- [Object Lock (Object-level Retention)](https://docs.cloud.google.com/storage/docs/object-lock)
- [Signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)
- [Signing URLs with Helpers](https://docs.cloud.google.com/storage/docs/access-control/signing-urls-with-helpers)
- [Cloud Storage Quotas](https://docs.cloud.google.com/storage/quotas)
- [Cloud Storage Pricing](https://cloud.google.com/storage/pricing)
- [Autoclass](https://docs.cloud.google.com/storage/docs/autoclass)
- [Storage Transfer Service](https://docs.cloud.google.com/storage-transfer/docs)
- [Storage Transfer Quotas](https://docs.cloud.google.com/storage-transfer/quotas)
- [Soft Delete](https://docs.cloud.google.com/storage/docs/soft-delete)
- [Rapid Bucket](https://docs.cloud.google.com/storage/docs/rapid/rapid-bucket)

---

# 28. Firestore

## Executive Summary

Firestore is Google Cloud's fully managed, serverless, NoSQL document database designed for automatic scaling, high performance, and ease of application development. It offers two modes: **Native mode** (full-featured with real-time listeners, mobile/web client libraries, and offline support) and **Datastore mode** (optimized for server-side workloads with Datastore API compatibility). Firestore provides strong consistency, ACID transactions, composite indexes, TTL (time-to-live), and security rules. It is available in **Standard** and **Enterprise** editions.

---

## Architecture

### Data Model

- **Documents**: JSON-like records containing fields with values (strings, numbers, booleans, timestamps, arrays, maps, references, geopoints).
- **Collections**: Groups of documents. Every document must belong to a collection.
- **Subcollections**: Collections nested within documents, enabling hierarchical data organization.
- **Maximum document size**: 1 MiB (1,048,576 bytes).
- **Maximum nesting depth**: 20 levels for nested entity values.

### Native Mode vs. Datastore Mode

| Feature | Native Mode | Datastore Mode |
|---------|-------------|----------------|
| **Data model** | Documents and collections | Entities organized into kinds and entity groups |
| **Consistency** | Strongly consistent everywhere | Strongly consistent (improved over legacy Datastore) |
| **Real-time updates** | Yes (listeners) | No |
| **Mobile/Web client libraries** | Yes (Android, iOS, Web, Unity, C++) | No |
| **Offline data persistence** | Yes | No |
| **Security Rules** | Yes (Firestore Security Rules) | No (IAM only) |
| **API** | Firestore v1 API | Datastore v1 API |
| **Console viewer** | Firestore Viewer + Firebase Console | Datastore Viewer |
| **Namespaces** | Not supported | Supported |
| **App Engine integration** | Limited | Full support (legacy runtimes) |

**Recommendation**: Use **Native mode** for all new applications. Use **Datastore mode** only if you have existing applications dependent on the Datastore API.

### Storage Layer

- Both modes share the **same underlying storage layer** with identical availability, consistency, and scaling capabilities.
- Firestore in Datastore mode removes legacy Datastore limitations:
  - All queries are strongly consistent (unless explicitly requesting eventual consistency).
  - Transactions no longer limited to 25 entity groups.
  - Writes to an entity group no longer limited to 1 per second.

### Multi-Database Support

- A single project can have **both Native mode and Datastore mode databases**, but each database is a single type.
- Maximum of **100 databases per project**.
- Free tier applies to only one database per project.

---

## Key Features

### Real-Time Listeners (Native Mode)

- Clients can **listen to documents or queries** and receive real-time notifications when data changes.
- Powered by a strongly consistent storage layer.
- Ideal for chat apps, collaborative editing, live dashboards, gaming leaderboards.

### Composite Indexes

- Required for queries with **multiple fields** or **range/inequality filters** on different fields.
- Automatically created for single-field queries.
- Custom composite indexes defined in `firestore.indexes.json` or via console.
- **Maximum 200 composite indexes** (without billing); **1000 with billing enabled**.

### Transactions & Batched Writes

- **Transactions**: Atomic read-modify-write operations. Reads must come before writes.
- **Batched writes**: Atomic write-only operations (set, update, delete) on up to 500 documents.
- **Maximum transaction size**: 10 MiB.
- **Transaction lock deadline**: 20 seconds.
- **Transaction timeout**: 270 seconds total, 60-second idle expiration.
- Failed transactions are automatically rolled back.

### Time-to-Live (TTL)

- Automatically deletes expired documents based on a timestamp field.
- Data is typically deleted within **24 hours** of the expiration time (not instantaneous).
- **One TTL index per collection**, maximum **500 TTL indexes** per database (Native mode) or **1000 TTL policies** (Datastore mode).
- TTL deletes are treated with lower priority to minimize impact on other operations.
- Cloud Firestore honors the latest TTL field value -- updating the field extends the document's life.

### Security Rules (Native Mode)

- Declarative rules controlling read/write access based on authentication, document data, and request context.
- Supports `get()`, `exists()`, and `getAfter()` for cross-document validation.
- **Limits**: 10 document access calls per single request; 20 for batched writes/transactions.
- Maximum ruleset size: 256 KB source, 250 KB compiled.

### Editions

| Feature | Standard | Enterprise |
|---------|----------|-----------|
| Pricing model | Per document read/write/delete | Per read/write unit |
| Real-time update pricing | Document reads | Dedicated real-time update units |
| Free tier writes | 20,000/day | 40,000/day |
| PITR | Not available | Available |
| Backups | Available | Available |

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Serverless, zero ops, auto-scaling | Not suitable for complex joins or relational queries |
| Strong consistency across all queries | Max document size 1 MiB |
| Real-time listeners (Native mode) | TTL deletion not instantaneous (up to 24 hours) |
| Offline support for mobile/web | Composite index limits |
| ACID transactions | Transactions limited to 10 MiB |
| Automatic scaling to zero | Can be expensive at very high throughput |
| Multiple databases per project | Cannot change mode after database creation |
| MongoDB API compatibility (new) | No SQL interface (use Datastore mode SQL-like GQL) |

---

## Pricing & Cost Optimization

### Pricing Components

1. **Document operations**: Reads, writes, deletes charged per operation.
2. **Index entry reads**: Charged per 1,000 entries for complex queries (queries with >1 range field).
3. **Storage**: Per GiB stored (includes document data, indexes, and metadata overhead).
4. **Network egress**: Charged per GiB for data leaving GCP.
5. **TTL deletes**: Charged as managed delete units.
6. **PITR/Backup storage**: Additional charges for point-in-time recovery data and backups.

### Free Tier

| Resource | Free Quota |
|----------|-----------|
| Storage | 1 GiB |
| Document reads | 50,000/day |
| Document writes | 20,000/day |
| Document deletes | 20,000/day |
| Egress | 10 GiB/month |

### Cost Optimization Strategies

- **Design efficient queries**: Minimize the number of documents read. Use specific queries instead of broad collection reads.
- **Use cursors/pagination** instead of large offsets.
- **Batch writes** to reduce per-write overhead.
- **Use TTL** to automatically clean up expired data and reduce storage costs.
- **Denormalize data** to reduce the number of reads (read one document instead of joining multiple).
- **Use aggregate queries** (count, sum, avg) instead of reading all documents to compute values.
- **Index management**: Remove unused indexes to save storage costs.
- **Choose the right edition**: Enterprise for advanced features; Standard for simpler use cases.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Maximum document size | 1 MiB (1,048,572 bytes) |
| Maximum databases per project | 100 |
| Maximum composite indexes (with billing) | 1,000 |
| Maximum TTL indexes | 500 (Native), 1,000 (Datastore) |
| Maximum transaction size | 10 MiB |
| Maximum entity key size | 6 KiB (Datastore mode) |
| Maximum indexed string property | 1,500 bytes UTF-8 |
| Maximum unindexed property size | ~1 MiB |
| Maximum composite index entry sum per entity | 2 MiB |
| Maximum indexed properties + index entries per entity | 20,000 |
| Maximum nested depth | 20 levels |
| Maximum export/import per minute | 20 |
| Maximum concurrent exports/imports | 50 |
| Maximum security rules document access calls | 10/request, 20/batch |
| Maximum property transformations per entity per commit | 500 |

### Write Rate Considerations

- Single document: Maximum 1 write per second (sustained).
- Collection/collection group: Virtually unlimited (writes distributed across keys).
- Design document IDs to avoid hotspots (no monotonically increasing IDs).

---

## Security & Compliance

### Authentication & Authorization

- **IAM**: Controls access at the database and project level (both modes).
- **Firestore Security Rules** (Native mode): Fine-grained, request-level access control for mobile/web clients.
- **Firebase Authentication**: Integrates with Security Rules for user-based access.

### Encryption

- Data encrypted at rest by default with Google-managed keys.
- **CMEK** support available (requires allowlist for Datastore mode).

### Compliance

- Firestore SLA covers both modes.
- SOC 1/2/3, ISO 27001, HIPAA eligible.
- Data residency: Choose from multiple regional and multi-regional locations.

---

## Operational Excellence & Reliability

### Backups & Recovery

- **Scheduled backups**: Configurable backup schedules.
- **Point-in-Time Recovery (PITR)**: Enterprise edition. Restore to any point within the retention window.
- **Export/Import**: Export data to GCS for cross-project migration or long-term archival.
- **Clone operations**: Create database copies for testing.

### Monitoring

- **Cloud Monitoring**: Read/write operations, storage, active connections, document count.
- **Firebase Console Usage tab**: Visual dashboard of daily operations.
- **Cloud Audit Logs**: Admin and data access logging.

### Scaling

- **Automatic**: Firestore scales horizontally with no configuration. Handles millions of concurrent connections.
- **500/50/5 rule**: Ramp up traffic gradually -- start at 500 ops/sec, increase by 50% every 5 minutes.

---

## Best Practices

1. **Use Native mode** for all new applications unless you have an existing Datastore dependency.
2. **Design document IDs** to avoid sequential patterns (no timestamps or auto-increment as IDs).
3. **Keep documents small** -- denormalize and distribute data across documents/subcollections.
4. **Use composite indexes judiciously** -- each index consumes storage and increases write costs.
5. **Enable TTL** for ephemeral data (sessions, caches, logs) to reduce storage costs.
6. **Use batched writes** for bulk operations (up to 500 documents per batch).
7. **Implement pagination with cursors** instead of offset-based pagination.
8. **Use aggregate queries** (count, sum, avg) instead of fetching all documents.
9. **Use Security Rules** for mobile/web clients -- never rely solely on client-side validation.
10. **Monitor the 500/50/5 ramp-up rule** for new collections to avoid throttling.
11. **Export data regularly** to GCS for backup and analytics.
12. **Use multiple databases** to isolate workloads (e.g., production vs. staging).

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Firestore (Native)** | Serverless NoSQL with real-time sync, mobile/web apps |
| **Firestore (Datastore)** | Server-side NoSQL with Datastore API compatibility |
| **Bigtable** | High-throughput, wide-column NoSQL for IoT, time-series, analytics (>1 TB) |
| **MongoDB Atlas** | Need MongoDB compatibility (though Firestore now offers MongoDB API compatibility) |
| **Cloud SQL** | Need relational model, ACID transactions with SQL, complex joins |
| **Spanner** | Global distribution, relational + horizontal scaling |
| **Firebase Realtime Database** | Legacy Firebase real-time database (Firestore is the successor) |

### Firestore vs. Bigtable

- Firestore: Document model, rich queries, real-time, serverless, mobile/web SDKs.
- Bigtable: Wide-column, single-row-key-based access, higher throughput, lower latency at scale, no real-time listeners.
- Bigtable is better for >1 TB time-series, IoT, or analytics data.

### Firestore vs. Firebase Realtime Database

- Firestore: Stronger queries, better scaling, offline support, more data types.
- Realtime DB: Simpler pricing, better for very simple key-value lookups.

---

## Exam Tips & Pitfalls

1. **Native mode vs. Datastore mode is a one-time choice per database** (but you can have both modes in the same project as separate databases).
2. **Datastore mode now has strong consistency** -- this is different from legacy Datastore which had eventual consistency for non-ancestor queries.
3. **TTL deletes are NOT immediate** -- up to 24 hours. If a question requires immediate deletion, use client-side delete.
4. **1 write per second per document** -- if a question describes high write rates to a single document, it will cause contention.
5. **Security Rules** are only available in Native mode. Datastore mode uses IAM only.
6. **Real-time listeners** are only available in Native mode.
7. **Offline persistence** is only available in Native mode mobile/web client libraries.
8. **Transaction reads must come before writes** -- transactions fail if you read after writing.
9. **Maximum document size is 1 MiB** -- if a question involves large documents, consider splitting data into subcollections.
10. **Index writes increase cost** -- each indexed field adds a write. Use `ExcludeFromIndexes` for fields you never query on.
11. **Firestore charges for index entry reads** on complex queries (multiple range/inequality fields).
12. **Free tier is per-project, one database only**.
13. **For App Engine workloads**, Datastore mode is recommended. For new mobile/web apps, Native mode.
14. **MongoDB API compatibility** is a new feature -- Firestore can now accept MongoDB protocol connections.

---

## References

- [Firestore Documentation](https://docs.cloud.google.com/firestore/native/docs)
- [Native Mode vs. Datastore Mode](https://docs.cloud.google.com/datastore/docs/firestore-or-datastore)
- [Firestore Pricing](https://docs.cloud.google.com/firestore/pricing)
- [Firestore Quotas and Limits](https://docs.cloud.google.com/firestore/quotas)
- [Firestore Transactions](https://docs.cloud.google.com/firestore/native/docs/manage-data/transactions)
- [Firestore TTL](https://firebase.google.com/docs/firestore/enterprise/ttl)
- [Firestore Security Rules](https://docs.cloud.google.com/firestore/native/docs/security/get-started)
- [Firestore Best Practices](https://docs.cloud.google.com/datastore/docs/best-practices)
- [Firestore Enterprise Pricing](https://cloud.google.com/firestore/enterprise/pricing)
- [Firestore in Datastore Mode Limits](https://docs.cloud.google.com/datastore/docs/concepts/limits)
- [Firestore MongoDB Compatibility](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs)

---

# 29. Memorystore

## Executive Summary

Memorystore is Google Cloud's fully managed in-memory data store service supporting **Redis** and **Memcached**. It is designed for sub-millisecond latency caching, session management, real-time analytics, and message brokering. Memorystore comes in three product variants: **Memorystore for Redis** (standalone instances), **Memorystore for Redis Cluster** (distributed Redis cluster), and **Memorystore for Memcached**. Each variant provides different scalability, HA, and feature characteristics to match various caching workloads.

---

## Architecture

### Memorystore for Redis (Standalone)

- **Basic Tier**: Single Redis node, ephemeral cache. No replication, no HA. Best for non-critical caching where data loss on restart is acceptable.
- **Standard Tier**: Primary node with a replica in a different zone. Provides automatic failover and cross-zone replication. Optional read replicas for distributed reads.
- **Maximum instance size**: 300 GB.
- **Maximum network bandwidth**: 16 Gbps.
- Supports Redis versions 5.x, 6.x, 7.x.

### Memorystore for Redis Cluster

- **Distributed architecture**: Data is sharded across multiple primary nodes. Clients connect directly to individual shard addresses (no single point of failure).
- **Node types**: From shared-core-nano (1.4 GB) to highmem-2xlarge (110 GB).
- **Shards**: 1 to 250 primary nodes per cluster.
- **Replicas**: 0 to 5 replicas per shard for HA and read scaling.
- **Horizontal scaling**: Add/remove shards (scale out/in).
- **Vertical scaling**: Change node types (scale up/down).
- **Maximum writable capacity**: Up to 27.5 TB (250 shards x 110 GB highmem-2xlarge).

### Memorystore for Memcached

- Distributed Memcached instances for simple key-value caching.
- No persistence, no replication (by design -- Memcached is an ephemeral cache).
- Supports the standard Memcached protocol.
- Good for simple caching where you do not need Redis features.

### Networking

- **VPC Peering**: Memorystore instances are provisioned within a VPC network using peering.
- **Connection Modes** (Redis standalone):
  - **Direct Peering**: Automatic VPC peering per instance. Default mode.
  - **Private Service Access**: Uses the shared private services access connection. Enables Shared VPC and centralized IP management.
- **Redis Cluster**: Uses its own networking model. Clients connect directly to shard endpoints.
- **Serverless VPC Access**: Required for App Engine and Cloud Functions to connect to Memorystore.
- All connections use **internal IP addresses only** -- no public IP option.

---

## Key Features

### High Availability

**Redis Standalone (Standard Tier)**:
- Cross-zone replication with automatic failover.
- Read replicas (up to 5) for distributed reads.

**Redis Cluster**:
- At least 1 replica per shard recommended for HA.
- Multi-zone distribution of primaries and replicas.
- **Automatic failover**: If a primary fails, a replica is promoted. Approximately seconds-level failover.
- **Impact of zone outage (multi-zone HA)**: Entire keyspace remains available for reads/writes, but read capacity is reduced.
- **Impact of zone outage (no replicas)**: Portion of keyspace in affected zone is flushed and unavailable.

### Persistence (Redis Cluster)

Two types, choose one (not both simultaneously):

| Feature | AOF Persistence | RDB Persistence |
|---------|----------------|-----------------|
| **Mechanism** | Append-only file, persists every second or every write | Periodic snapshots (hourly) |
| **Data durability** | Higher (up to every-second) | Lower (hourly snapshots) |
| **Performance impact** | Higher | Lower |
| **Best for** | Data durability priority | Performance priority |

**Recommendation**: Enable both persistence AND HA for best protection. HA handles node failures; persistence handles rare scenarios where all nodes in a shard fail.

### Caching Patterns

| Pattern | Description |
|---------|-------------|
| **Cache-aside (Lazy Loading)** | App checks cache first; on miss, reads from DB and populates cache. Most common. |
| **Write-through** | App writes to cache and DB simultaneously. Ensures cache is always current. |
| **Write-behind** | App writes to cache; cache asynchronously writes to DB. Lower latency writes. |
| **Read-through** | Cache automatically loads from DB on miss. |
| **Refresh-ahead** | Cache proactively refreshes entries before expiration. |

### Scaling

**Redis Standalone**:
- Scale instance size up/down (vertical).
- Scale read replica count (with Standard Tier read replicas enabled).
- Cannot upgrade from Basic to Standard Tier (must import/export data).

**Redis Cluster**:
- **Horizontal**: Add/remove shards.
- **Vertical**: Change node type.
- Online scaling without downtime.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Sub-millisecond latency | Data in memory -- more expensive per GB than disk storage |
| Fully managed (patching, monitoring, HA) | No public IP -- must be in same VPC or use VPC connector |
| Redis Cluster: massive scale (27.5 TB) | Redis standalone: max 300 GB |
| HA with automatic failover (Standard/Cluster) | Basic Tier: no HA, data lost on failure |
| Persistence options (Redis Cluster) | Memcached: no persistence at all |
| Compatible with OSS Redis clients | Cannot upgrade Basic to Standard Tier |
| No free tier | Requires Serverless VPC Access for serverless services |
| Direct shard connection (Cluster) avoids SPOF | Cluster requires Redis Cluster-aware client libraries |

---

## Pricing & Cost Optimization

### Pricing Model

- **Per node per hour**: Based on node type and capacity.
- **Network**: Internal VPC traffic is free. Cross-region or internet egress charged.
- **No free tier** for Memorystore.

### Node Types (Redis Cluster Examples)

| Node Type | Size | Use Case |
|-----------|------|----------|
| redis-shared-core-nano | 1.4 GB | Dev/test only (no SLA) |
| redis-standard-small | 6.5 GB | Small production workloads |
| redis-highmem-medium | 13 GB | Memory-intensive workloads |
| redis-highcpu-medium | 13 GB | CPU-intensive workloads |
| redis-standard-large | 26 GB | General purpose large |
| redis-highmem-xlarge | 58 GB | Large memory workloads |
| redis-highmem-2xlarge | 110 GB | Largest available node |

### Cost Optimization Strategies

- **Right-size instances**: Monitor memory usage and scale down if utilization is low.
- **Use shared-core-nano** for dev/test only (no SLA).
- **Set maxmemory-policy** to evict data when memory is full (e.g., `allkeys-lru`).
- **Use TTL on keys** to automatically expire stale data.
- **Scale out with smaller nodes** instead of scaling up with larger nodes -- better price-performance.
- **Consider Memcached** for simple caching if you do not need Redis features (persistence, pub/sub, data structures).
- **Avoid over-provisioning replicas** -- only use replicas for HA or read scaling when needed.
- **Keep maxmemory at 80%** of node capacity to leave room for operations like snapshotting.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Redis standalone max size | 300 GB |
| Redis standalone max read replicas | 5 |
| Redis Cluster max shards | 250 primary nodes |
| Redis Cluster max replicas per shard | 5 |
| Redis Cluster max writable capacity | 27.5 TB |
| Network | Internal (private) IP only |
| Connection mode upgrade | Cannot switch Basic to Standard |
| Redis Cluster SLA | Requires non-nano node types |
| Memcached persistence | None |
| In-transit encryption | Supported (Redis standalone and Cluster) |

---

## Security & Compliance

### Authentication

- **AUTH**: Redis AUTH command supported for password-based authentication.
- **IAM**: IAM controls who can create/manage instances (control plane). Not used for data plane authentication.
- **In-transit encryption**: TLS encryption supported for Redis standalone and Cluster.

### Network Security

- **VPC-only access**: All instances use internal IP. No public internet access.
- **VPC peering**: Isolates Memorystore traffic within your VPC.
- **Private Service Access**: For Shared VPC and centralized IP management.
- **Serverless VPC Access connector**: Required for App Engine, Cloud Functions, Cloud Run.
- **VPC Service Controls**: Supported for additional security perimeter.

### Compliance

- Memorystore instances operate within Google Cloud's compliance framework.
- CMEK support varies by product variant.
- Data is encrypted at rest by default.

---

## Operational Excellence & Reliability

### Monitoring

- **Cloud Monitoring**: Memory usage, CPU, connections, cache hit ratio, evictions, replication lag.
- **Redis INFO command**: Detailed runtime statistics.
- **Maintenance windows**: Schedule maintenance during low-traffic periods.

### Backup & Recovery

- **Redis Cluster RDB/AOF persistence**: Provides data durability across restarts.
- **Redis standalone**: Export (RDB) to GCS for backup. Import from GCS for restore.
- **No automated backup scheduling** for Redis standalone -- use manual export or scheduled jobs.

### Maintenance

- **Maintenance windows**: Configurable for all variants.
- Maintenance events may cause brief interruptions; HA instances minimize impact through failover.

---

## Best Practices

1. **Always use Standard Tier or Cluster with replicas** for production workloads.
2. **Keep maxmemory at 80%** of node capacity for operational headroom.
3. **Set appropriate eviction policies**: `allkeys-lru` is a good default for caching workloads.
4. **Use TTL on all cache keys** to prevent unbounded memory growth.
5. **Use Redis Cluster-aware client libraries** for Redis Cluster (e.g., redis-py with cluster mode, Jedis cluster, Lettuce).
6. **Enable in-transit encryption** for sensitive data.
7. **Monitor cache hit ratio** -- low hit ratio indicates ineffective caching.
8. **Use connection pooling** in your application to avoid excessive connection overhead.
9. **Co-locate Memorystore in the same region** as your application for lowest latency.
10. **Use Serverless VPC Access** connectors for Cloud Run, App Engine, and Cloud Functions.
11. **For Redis Cluster**, over-provision capacity to handle zone outages gracefully.
12. **Export Redis data regularly** to GCS for disaster recovery (standalone instances).

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Memorystore for Redis** | Managed Redis for caching, sessions, pub/sub, leaderboards, queues |
| **Memorystore for Redis Cluster** | Large-scale Redis with sharding, >300 GB, horizontal scaling |
| **Memorystore for Memcached** | Simple key-value caching without persistence needs |
| **Cloud CDN** | Edge caching for HTTP content (static files, API responses) |
| **Cloud NDB with Redis** | Built-in Redis caching for Cloud NDB (App Engine) |
| **Self-managed Redis on GCE** | Need full Redis control (modules, unsupported commands) |
| **Bigtable** | Need persistent, low-latency NoSQL with disk-based storage |

### Redis vs. Memcached on Memorystore

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | Rich (strings, lists, sets, hashes, sorted sets, streams) | Simple key-value |
| Persistence | AOF/RDB (Cluster), Export (standalone) | None |
| Replication/HA | Yes | No |
| Pub/Sub | Yes | No |
| Lua scripting | Yes | No |
| Max single instance size | 300 GB (standalone), 27.5 TB (Cluster) | Varies |

---

## Exam Tips & Pitfalls

1. **No public IP**: Memorystore is VPC-only. If a question mentions connecting from outside GCP, you need VPN, Interconnect, or a proxy.
2. **Cannot upgrade Basic to Standard Tier**: You must export and import data into a new Standard instance.
3. **Memorystore for Memcached has NO persistence** -- data is lost on restart. If the question requires data durability, choose Redis.
4. **Redis Cluster requires cluster-aware clients**: Standard Redis clients will not work correctly with Redis Cluster.
5. **Serverless VPC Access connector** is required for App Engine, Cloud Functions, and Cloud Run to reach Memorystore.
6. **HA for Redis Cluster requires at least 1 replica per shard**. Without replicas, a zone failure causes partial keyspace loss.
7. **Persistence and HA complement each other**: HA handles node failures; persistence handles scenarios where all nodes in a shard fail.
8. **AOF vs. RDB**: AOF = better durability (every second), higher performance impact. RDB = hourly snapshots, lower performance impact.
9. **shared-core-nano has no SLA** -- do not use for production.
10. **Redis standalone max 300 GB** -- if the question describes a dataset larger than 300 GB, use Redis Cluster.
11. **Connection modes**: Direct Peering is the default. Private Service Access is needed for Shared VPC and centralized IP management.
12. **Cache hit ratio** is the key metric for evaluating caching effectiveness. Low hit ratio = wasted money.

---

## References

- [Memorystore for Redis Overview](https://docs.cloud.google.com/memorystore/docs/redis/redis-overview)
- [Memorystore for Redis Tiers](https://docs.cloud.google.com/memorystore/docs/redis/redis-tiers)
- [Memorystore for Redis Networking](https://docs.cloud.google.com/memorystore/docs/redis/networking)
- [Memorystore for Redis Cluster Overview](https://docs.cloud.google.com/memorystore/docs/cluster/overview)
- [Redis Cluster HA and Replicas](https://docs.cloud.google.com/memorystore/docs/cluster/ha-and-replicas)
- [Redis Cluster Persistence](https://docs.cloud.google.com/memorystore/docs/cluster/persistence-overview)
- [Redis Cluster Node Specification](https://docs.cloud.google.com/memorystore/docs/cluster/cluster-node-specification)
- [Redis Cluster Scaling](https://docs.cloud.google.com/memorystore/docs/cluster/about-scaling-instance-capacity)
- [Memorystore Pricing](https://cloud.google.com/memorystore/pricing)
- [Memorystore for Redis Quotas](https://docs.cloud.google.com/memorystore/docs/redis/quotas)
- [Memorystore for Redis Cluster Best Practices](https://docs.cloud.google.com/memorystore/docs/cluster/general-best-practices)

---

# 30. Managing the Data Lake

## Executive Summary

Managing a data lake on Google Cloud involves organizing, governing, securing, and optimizing large volumes of raw and processed data stored primarily in Cloud Storage (GCS) and BigQuery. Google Cloud provides **Knowledge Catalog** (formerly Dataplex/Universal Catalog) as the central platform for data lake management, offering data discovery, access control, quality monitoring, and lifecycle management. Effective data lake management requires establishing clear zone structures, access policies, cost controls, and lifecycle rules to ensure data is discoverable, governed, and cost-efficient.

---

## Architecture

### Data Lake Components on GCP

```
Organization
  |
  +-- Project(s)
        |
        +-- Knowledge Catalog Lake (logical domain)
        |     |
        |     +-- Zone: Raw/Landing
        |     |     +-- Asset: GCS Bucket (raw data)
        |     |     +-- Asset: BigQuery Dataset (raw tables)
        |     |
        |     +-- Zone: Curated/Refined
        |     |     +-- Asset: GCS Bucket (processed data)
        |     |     +-- Asset: BigQuery Dataset (curated tables)
        |     |
        |     +-- Zone: Analytics/Consumption
        |           +-- Asset: BigQuery Dataset (analytics-ready)
        |           +-- Asset: GCS Bucket (ML features)
        |
        +-- Cloud Storage Buckets (physical storage)
        +-- BigQuery Datasets (physical storage)
```

### Knowledge Catalog (formerly Dataplex)

- **Lakes**: Top-level logical grouping representing a data domain (e.g., Sales, Product, Supply Chain).
- **Zones**: Subdivisions within a lake for organizing data by readiness, workload, or data product. Zones enable consistent access and governance policies.
- **Assets**: Physical storage resources (GCS buckets or BigQuery datasets) attached to zones.
- **Key insight**: Knowledge Catalog manages data **logically** without physically moving it. Assets can reside in different projects.

### Data Lake Zones Pattern

| Zone | Purpose | Data Characteristics |
|------|---------|---------------------|
| **Landing/Raw** | Ingest raw data as-is | Unprocessed, various formats, high volume |
| **Curated/Refined** | Cleaned, validated, standardized data | Schema-enforced, quality-checked, deduplicated |
| **Analytics/Consumption** | Business-ready aggregations and models | Optimized for query, dashboards, ML |
| **Sandbox** | Experimentation and ad-hoc analysis | Temporary, less governed |

---

## Data Discovery

### Automated Discovery

- Knowledge Catalog automatically scans structured and semi-structured data assets to extract **table entities** with schema metadata.
- Scans unstructured data (images, text) to extract **fileset entities**.
- Discovered metadata is available in BigQuery and Dataproc Metastore for querying.

### Data Catalog Integration

- Knowledge Catalog entries are searchable and taggable through the console.
- Tags enable business metadata (data owner, sensitivity level, data quality score).
- Custom metadata can be created through the Dataplex Metadata API.

### Metadata Management

- **Table entities**: Structured data with well-defined schemas (GCS objects, BigQuery tables).
- **Fileset entities**: Unstructured, schema-less data (images, documents).
- **Partitions**: Metadata for subsets of data within table/fileset entities.

---

## Access Controls

### IAM-Based Access

- **Lake-level IAM**: Policies set at the lake level propagate to all zones and assets within.
- **Zone-level IAM**: More granular policies for specific data products or zones.
- **Asset-level IAM**: Direct IAM on the underlying GCS bucket or BigQuery dataset.

### Knowledge Catalog Roles

| Role | Purpose |
|------|---------|
| **Dataplex Admin** (`roles/dataplex.admin`) | Full management of lakes, zones, assets |
| **Dataplex Editor** (`roles/dataplex.editor`) | Create and modify resources |
| **Dataplex Data Reader** | Read data connected to the lake |
| **Dataplex Data Writer** | Write data connected to the lake |
| **Dataplex Data Owner** | Full data access and management |

### Policy Propagation

- Security policies configured at the lake level are **automatically propagated** to managed resources.
- Knowledge Catalog continuously monitors managed resources for IAM changes made outside the platform.
- Existing permissions on resources are preserved when attached to a lake.

### Fine-Grained Access

- Upgrade GCS bucket assets from external tables to **BigLake tables** for:
  - Row-level security
  - Column-level security
  - Column data masking

---

## Cost Controls

### Storage Cost Management

1. **Lifecycle policies on GCS buckets**: Automatically transition data to cheaper storage classes or delete old data.
2. **Autoclass**: Automatically manage storage class transitions based on access patterns.
3. **BigQuery storage pricing**: Long-term storage discount for tables not modified for 90 days.
4. **Partitioning and clustering**: Reduce query costs by scanning less data.

### Compute Cost Management

1. **Slot reservations** in BigQuery for predictable costs.
2. **Dataproc auto-scaling** for Spark workloads.
3. **Serverless processing** (Dataproc Serverless, Dataflow) to pay only for what you use.

### Monitoring & Budgets

- **Cloud Billing budgets and alerts**: Set spending thresholds.
- **BigQuery INFORMATION_SCHEMA**: Monitor slot usage, bytes processed, and costs.
- **Cloud Monitoring**: Track GCS storage growth, access patterns, and bandwidth.

---

## Lifecycle Policies

### GCS Object Lifecycle Management

```json
{
  "rule": [
    {
      "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
      "condition": {"age": 30, "matchesStorageClass": ["STANDARD"]}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
      "condition": {"age": 90, "matchesStorageClass": ["NEARLINE"]}
    },
    {
      "action": {"type": "SetStorageClass", "storageClass": "ARCHIVE"},
      "condition": {"age": 365, "matchesStorageClass": ["COLDLINE"]}
    },
    {
      "action": {"type": "Delete"},
      "condition": {"age": 2555}
    }
  ]
}
```

### Data Retention Strategies

| Strategy | Implementation |
|----------|---------------|
| **Time-based retention** | GCS lifecycle rules, BigQuery partition expiration |
| **Compliance retention** | GCS Bucket Lock (locked retention policies) |
| **Automated cleanup** | GCS lifecycle Delete action, Firestore TTL |
| **Version management** | GCS Object Versioning + lifecycle rules for noncurrent versions |

---

## Organizing Data in GCS

### Bucket Naming Conventions

```
{org}-{project}-{environment}-{zone}-{region}
Example: acme-analytics-prod-raw-us-central1
```

### Object Path Conventions

```
gs://bucket/zone/source/entity/year=YYYY/month=MM/day=DD/file.parquet
gs://bucket/raw/salesforce/orders/year=2024/month=01/day=15/orders_001.parquet
gs://bucket/curated/sales/daily_summary/dt=2024-01-15/summary.parquet
```

### Best Practices for Organization

1. **One bucket per zone per domain** (or logical grouping).
2. **Use Hive-style partitioning** (`key=value/`) for compatibility with BigQuery, Spark, and Hive.
3. **Separate raw and processed data** into different buckets or prefixes.
4. **Use consistent naming conventions** across the organization.
5. **Avoid deeply nested paths** -- they are conventions only (GCS is flat).
6. **Use managed folders** for folder-level IAM when needed.
7. **Co-locate buckets** in the same region as compute resources.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Scalable, cost-effective storage on GCS | Requires governance discipline to avoid "data swamp" |
| Knowledge Catalog provides logical organization | Learning curve for Knowledge Catalog features |
| Fine-grained access via BigLake tables | Complexity increases with scale |
| Automated discovery and metadata management | Discovery may not capture all business context |
| Lifecycle policies reduce costs automatically | Misconfigured policies can delete important data |
| Multi-project asset management | Cross-project permissions must be managed carefully |

---

## Security & Compliance

### Defense in Depth

1. **Project-level**: IAM roles, organization policies, VPC Service Controls.
2. **Lake/Zone-level**: Knowledge Catalog IAM with policy propagation.
3. **Bucket/Dataset-level**: GCS IAM, BigQuery IAM.
4. **Object/Row/Column-level**: BigLake table policies, column-level security, data masking.

### Data Classification

- Use Knowledge Catalog tags to classify data by sensitivity (public, internal, confidential, restricted).
- Use DLP (Data Loss Prevention) to automatically discover and classify sensitive data.
- Apply appropriate access controls based on classification.

### Compliance

- **Bucket Lock**: Locked retention policies for regulatory compliance.
- **VPC Service Controls**: Prevent data exfiltration from the data lake perimeter.
- **Audit logging**: Cloud Audit Logs for all access and management activities.
- **Data residency**: Choose regional or multi-regional locations for compliance with data sovereignty laws.

---

## Operational Excellence & Reliability

### Data Quality

- **Knowledge Catalog Data Quality**: Define and run data quality rules on data lake assets.
- **Data profiling**: Automated profiling of data assets for statistics and anomalies.
- **Data lineage**: Track data origin and transformations through Knowledge Catalog.

### Monitoring

- **Knowledge Catalog monitoring**: Track lake health, discovery status, quality scores.
- **Cloud Monitoring**: GCS metrics (storage usage, request rates, error rates).
- **BigQuery INFORMATION_SCHEMA**: Query and job metadata for optimization.

### Disaster Recovery

- **Multi-region or dual-region GCS buckets** for geographic redundancy.
- **Turbo replication** for dual-region buckets (15-minute RPO).
- **Cross-region dataset copies** in BigQuery.
- **Regular exports** of critical data.

---

## Best Practices

1. **Establish clear zone definitions** (landing, curated, analytics) before building the lake.
2. **Use Knowledge Catalog** to logically organize and govern data assets.
3. **Apply IAM at the lake/zone level** for consistent access control.
4. **Upgrade to BigLake tables** for fine-grained row/column security.
5. **Implement lifecycle policies** on every GCS bucket from day one.
6. **Use Autoclass** for unpredictable access patterns.
7. **Enable Object Versioning** for critical data to protect against accidental deletion.
8. **Tag all assets** with business metadata (owner, classification, quality level).
9. **Automate data quality checks** as part of the ingestion pipeline.
10. **Use DLP** to discover and protect sensitive data.
11. **Set budget alerts** and monitor costs regularly.
12. **Document data contracts** between producers and consumers.

---

## Alternatives & Comparison

| Approach | When to Choose |
|----------|---------------|
| **GCS + Knowledge Catalog** | Standard GCP data lake with governance |
| **BigQuery as data warehouse** | Structured analytics with SQL |
| **Lakehouse on GCS + BigLake** | Open format data lake with warehouse features |
| **Databricks on GCP** | Need Databricks ecosystem, Delta Lake native |
| **AWS Lake Formation** | AWS-centric data lake governance |
| **Azure Purview + ADLS** | Azure-centric data lake governance |

---

## Exam Tips & Pitfalls

1. **Knowledge Catalog (Dataplex) is for logical organization** -- it does NOT move or copy data physically.
2. **Assets can span multiple projects** -- a single Knowledge Catalog lake can manage GCS buckets and BQ datasets from different projects.
3. **Lake-level IAM propagates** to all underlying resources. But existing permissions on resources are preserved.
4. **Lifecycle rules** are the primary mechanism for cost control in GCS-based data lakes.
5. **Bucket Lock** is irreversible once locked -- use only when regulatory compliance requires it.
6. **Data quality** is a Knowledge Catalog feature, not a BigQuery feature.
7. **For fine-grained security**, upgrade GCS external tables to BigLake tables (row-level, column-level, data masking).
8. **Zone types**: Raw zone = unprocessed data, Curated zone = validated data. This is a common exam pattern.
9. **Hive-style partitioning** in GCS paths enables efficient querying from BigQuery, Spark, and other engines.
10. **VPC Service Controls** protect the data lake perimeter -- ensure all assets are within the same perimeter.

---

## References

- [Knowledge Catalog (Dataplex) Documentation](https://docs.cloud.google.com/dataplex/docs)
- [Knowledge Catalog Metadata Management](https://docs.cloud.google.com/dataplex/docs/metadata)
- [Knowledge Catalog Lake Security](https://docs.cloud.google.com/dataplex/docs/lake-security)
- [Knowledge Catalog Manage Assets](https://docs.cloud.google.com/dataplex/docs/manage-assets)
- [Design a Self-Service Data Platform with Data Mesh](https://docs.cloud.google.com/architecture/design-self-service-data-platform-data-mesh)
- [GCS Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [GCS Bucket Lock](https://docs.cloud.google.com/storage/docs/bucket-lock)
- [BigLake Tables](https://docs.cloud.google.com/bigquery/docs/biglake-intro)
- [Cloud DLP](https://docs.cloud.google.com/dlp/docs)

---

# 31. Data Lake Architecture on GCS and BigLake

## Executive Summary

A modern data lake architecture on Google Cloud combines **Cloud Storage (GCS)** as the scalable storage layer with **BigLake** as the unified query and governance layer, enabling a **lakehouse** pattern. This architecture supports open table formats (Apache Iceberg, Delta Lake, Apache Hudi), allows multiple compute engines (BigQuery, Spark, Flink) to operate on a single copy of data, and provides enterprise-grade security with fine-grained access control. The **BigLake metastore** serves as the centralized, serverless metadata service that creates interoperability between engines.

---

## Architecture

### Lakehouse Architecture Pattern

```
                    ┌──────────────────────────────┐
                    │     Query / Compute Engines   │
                    │  BigQuery  Spark  Flink  Presto│
                    └──────────┬───────────────────┘
                               │
                    ┌──────────┴───────────────────┐
                    │     BigLake Metastore         │
                    │  (Iceberg REST Catalog)       │
                    │  - Table metadata             │
                    │  - Schema management          │
                    │  - Credential vending         │
                    │  - Access control             │
                    └──────────┬───────────────────┘
                               │
                    ┌──────────┴───────────────────┐
                    │     Cloud Storage (GCS)       │
                    │  - Parquet / ORC / Avro files │
                    │  - Iceberg metadata files     │
                    │  - Raw / curated / analytics  │
                    └──────────────────────────────┘
```

### Key Components

1. **Cloud Storage (GCS)**: The physical storage layer. Data is stored in open formats (Parquet, ORC, Avro) organized with open table formats (Iceberg, Delta Lake, Hudi).

2. **BigLake Metastore**: Centralized, serverless metadata service. Single source of truth for table metadata across all engines. Provides two catalog types:
   - **Iceberg REST Catalog**: Based on the Apache Iceberg REST specification. Recommended for new workflows. Supports credential vending and disaster recovery.
   - **Custom Iceberg Catalog for BigQuery**: Earlier integration using BigQuery as backing metastore.

3. **BigLake Tables**: Tables that use BigLake's access delegation layer, enabling BigQuery to query data in GCS with fine-grained security.

4. **BigQuery**: Serves as both a query engine and a management plane for BigLake Iceberg tables in BigQuery.

5. **Open Source Engines**: Spark, Flink, and other OSS engines connect via the Iceberg REST catalog.

### Data Flow

```
Raw Data Sources → Ingestion → GCS (Landing Zone)
                                    │
                        ┌───────────┴──────────────┐
                        │    ETL / Processing       │
                        │  Spark / Dataflow / BQ    │
                        └───────────┬──────────────┘
                                    │
                        GCS (Curated Zone - Iceberg Tables)
                                    │
                        ┌───────────┴──────────────┐
                        │   Analytics / ML / BI     │
                        │  BigQuery / Looker / AI   │
                        └──────────────────────────┘
```

---

## Table Formats on GCP

### Comparison of Table Formats

| Feature | External Tables | BigLake Iceberg Tables | BigLake Iceberg Tables in BigQuery | Standard BigQuery Tables |
|---------|----------------|----------------------|-----------------------------------|-------------------------|
| **Metastore** | External/self-hosted | BigLake metastore | BigLake metastore | BigQuery |
| **Storage** | GCS / S3 / Azure | Cloud Storage | Cloud Storage | BigQuery managed |
| **Storage optimization** | Customer-managed | Customer-managed | Google-managed | Google-managed |
| **Read** | OSS engines + BQ | OSS engines + BQ | OSS engines + BQ | OSS engines (via Storage API) + BQ |
| **Write** | OSS engines | OSS engines only | BigQuery only (direct), OSS via Storage Write API | BigQuery + OSS via Storage API |
| **Use cases** | Staging, legacy query-only | Open lakehouse (OSS-managed) | Open lakehouse (BQ-managed) | Enterprise analytics, AI |

### Open Table Formats

**Apache Iceberg** (Recommended on GCP):
- Full support through BigLake metastore (Iceberg REST Catalog).
- Schema evolution, time travel, partition evolution.
- Snapshot-based isolation for concurrent readers and writers.
- BigLake Iceberg tables in BigQuery support automatic storage optimization.

**Delta Lake**:
- Supported through external tables in BigQuery (read-only).
- Native support in Databricks on GCP.
- ACID transactions, time travel, schema evolution.

**Apache Hudi**:
- Supported through external tables in BigQuery (read-only).
- Upsert and incremental processing optimized.
- Common in CDC (Change Data Capture) pipelines.

---

## BigLake Integration

### BigLake Iceberg Tables (OSS-managed)

- Created from open source engines (Spark, Flink) and stored in GCS.
- BigLake metastore (Iceberg REST Catalog) serves as the central catalog.
- The creating engine is the primary write engine; BigQuery can read.
- Best for teams that want OSS-first ETL workflows.

### BigLake Iceberg Tables in BigQuery (BQ-managed)

- Created from BigQuery, stored in customer-owned GCS buckets.
- BigQuery manages data layout, optimization (adaptive file sizing, automatic clustering, garbage collection).
- Supports DML, streaming (Storage Write API), schema evolution, time travel.
- Iceberg V2 snapshot export for OSS engine interoperability.
- Best for teams that want BigQuery-managed ETL with open format portability.

### Key BigLake Features

- **Fine-grained access control**: Row-level security, column-level security, data masking.
- **Metadata caching**: Cache metadata in BigQuery storage for faster queries on external/BigLake tables.
- **Credential vending**: BigLake metastore administrators control storage access through BigLake roles, eliminating direct GCS permissions.
- **Open interoperability**: Single copy of data accessible by BigQuery, Spark, Flink, and other engines.

---

## GCS as Data Lake Storage

### Why GCS for Data Lakes

| Feature | Benefit |
|---------|---------|
| Eleven 9s durability | Data is virtually indestructible |
| Unlimited scalability | No capacity planning needed |
| Multi-region options | High availability and compliance |
| Storage classes | Cost optimization (Standard -> Archive) |
| Open format support | Parquet, ORC, Avro, JSON, CSV |
| Integration with all GCP services | BigQuery, Dataproc, Dataflow, AI Platform |
| Lifecycle management | Automated cost optimization |
| Versioning | Protection against accidental deletion |

### Organizing Data in GCS for Lakehouse

```
gs://my-lakehouse-bucket/
  ├── raw/                          # Landing zone
  │   ├── source_system_a/
  │   │   └── table_name/
  │   │       └── year=2024/month=01/day=15/
  │   └── source_system_b/
  ├── curated/                      # Iceberg tables (cleaned, validated)
  │   ├── domain_a/
  │   │   ├── table_1/              # Iceberg table directory
  │   │   │   ├── metadata/
  │   │   │   └── data/
  │   │   └── table_2/
  │   └── domain_b/
  ├── analytics/                    # Consumption layer
  │   └── materialized_views/
  └── sandbox/                      # Experimentation
```

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Open formats prevent vendor lock-in | More complex than pure BigQuery |
| Single copy of data, multiple engines | OSS engine management overhead (Dataproc) |
| BigQuery-managed optimization for BQ Iceberg tables | BQ Iceberg tables: BQ is only direct writer |
| Fine-grained security through BigLake | Requires Cloud resource connection setup |
| Credential vending simplifies access management | Learning curve for BigLake metastore concepts |
| Cost-effective at scale (GCS storage pricing) | Query performance may be lower than native BQ tables for some patterns |
| Time travel and schema evolution | Iceberg metadata can grow large and need compaction |

---

## Pricing & Cost Optimization

### Cost Components

1. **GCS Storage**: Per GB/month (varies by class and region).
2. **BigQuery Queries**: Per TB scanned (on-demand) or slot-hours (capacity pricing).
3. **BigLake Metastore**: API calls and metadata operations.
4. **Compute**: Dataproc/Spark jobs or BigQuery slots.
5. **Network**: Cross-region egress.

### Cost Optimization Strategies

- **Use Parquet format** with compression (Snappy, ZSTD) for efficient storage and query performance.
- **Partition data** by commonly filtered columns (date, region) to minimize data scanned.
- **Use Autoclass on GCS** to automatically manage storage classes for data lake buckets.
- **Leverage metadata caching** for BigLake tables to reduce query latency and costs.
- **Use BigQuery capacity pricing** (editions) for predictable, high-volume query workloads.
- **Automatic storage optimization** (BQ-managed Iceberg tables) reduces manual compaction costs.
- **Co-locate storage and compute** in the same region.

---

## Limitations & Quotas

| Limit | Detail |
|-------|--------|
| One catalog per GCS bucket | BigLake metastore Iceberg REST catalog |
| BigLake Iceberg tables in BQ: BQ is the only direct writer | OSS engines have read-only access (plus Storage Write API interop) |
| External tables: BQ can only read | No DML from BigQuery on external tables |
| Metadata caching staleness | Configurable refresh interval |
| Connection setup required | Cloud resource connection needed for BigLake tables |
| Region alignment | Catalog and bucket must be in compatible regions |

---

## Security & Compliance

### Access Control Layers

1. **IAM**: Project and resource-level access.
2. **BigLake credential vending**: Administrators control data access through BigLake roles without granting direct GCS permissions.
3. **Row-level security**: Filter data based on user attributes.
4. **Column-level security**: Restrict access to specific columns via policy tags.
5. **Data masking**: Mask sensitive data (e.g., PII) dynamically.
6. **VPC Service Controls**: Secure the lakehouse perimeter.

### Encryption

- GCS: Google-managed, CMEK, or CSEK encryption.
- BigQuery: Google-managed or CMEK encryption.
- End-to-end encryption requires configuring CMEK on both GCS and BigQuery.

---

## Operational Excellence & Reliability

### Table Maintenance

**BQ-managed Iceberg tables** (automatic):
- Adaptive file sizing
- Automatic clustering
- Garbage collection
- Metadata optimization

**OSS-managed Iceberg tables** (manual/scheduled):
- File compaction (small file problem)
- Snapshot expiration
- Orphan file cleanup
- Metadata table maintenance

### Monitoring

- **BigQuery INFORMATION_SCHEMA**: Monitor query performance, slot usage, metadata cache refresh jobs.
- **Cloud Monitoring**: GCS and BigQuery metrics.
- **Data lineage**: Knowledge Catalog tracks data flow through the lakehouse.

### Disaster Recovery

- **Multi-region GCS buckets**: Geographic redundancy for storage.
- **BigLake metastore**: Supports cross-region replication and disaster recovery for Iceberg REST catalogs.
- **BigQuery**: Cross-region dataset copies.

---

## Best Practices

1. **Choose your table format early**: Iceberg is the recommended format on GCP for the broadest interoperability.
2. **Use BigLake metastore (Iceberg REST Catalog)** as the single source of truth for metadata.
3. **Use BigLake Iceberg tables in BigQuery** if BigQuery is your primary analytics engine.
4. **Use BigLake Iceberg tables (OSS-managed)** if Spark is your primary ETL engine.
5. **Store data in Parquet format** with Snappy or ZSTD compression.
6. **Partition by date** and other commonly filtered dimensions.
7. **Enable metadata caching** for BigLake external tables to improve query performance.
8. **Enable credential vending** to centralize access control through BigLake metastore.
9. **Schedule regular table maintenance** for OSS-managed tables (compaction, snapshot expiration).
10. **Separate landing, curated, and analytics zones** with different GCS buckets.
11. **Apply lifecycle policies** to raw/landing zone data to control costs.
12. **Use Knowledge Catalog** for data governance, discovery, and quality monitoring.

---

## Alternatives & Comparison

| Architecture | When to Choose |
|-------------|---------------|
| **GCS + BigLake lakehouse** | Open format, multi-engine, GCP-native governance |
| **Pure BigQuery** | All analytics in BigQuery, no OSS engine requirement |
| **Databricks on GCP** | Need Databricks ecosystem, Delta Lake, Unity Catalog |
| **GCS + Dataproc (Spark)** | OSS-heavy stack, self-managed metadata |
| **AWS Lake Formation + S3** | AWS-centric data lake |
| **Azure Synapse + ADLS** | Azure-centric lakehouse |

### BigLake Lakehouse vs. Pure BigQuery

| Aspect | BigLake Lakehouse | Pure BigQuery |
|--------|-------------------|---------------|
| Data format | Open (Parquet/Iceberg) | Proprietary (Capacitor) |
| Storage | Customer-owned GCS | BigQuery-managed |
| Multi-engine | Yes (Spark, Flink, BQ) | BigQuery + Storage API |
| Vendor lock-in | Low (open formats) | Higher |
| Query performance | Good (may need tuning) | Excellent (optimized) |
| Cost at scale | Lower (GCS pricing) | Higher (BQ storage pricing) |

---

## Exam Tips & Pitfalls

1. **BigLake enables lakehouse** by combining GCS storage with BigQuery's query engine and fine-grained security.
2. **BigLake metastore** is the centralized metadata service -- it is NOT the same as Hive Metastore or Data Catalog.
3. **Iceberg REST Catalog** is the recommended way to use BigLake metastore for new workflows.
4. **Credential vending** eliminates the need for users to have direct GCS permissions.
5. **BigLake Iceberg tables in BigQuery**: BQ creates them, BQ manages them, BQ is the primary writer. OSS engines can read via Iceberg snapshots.
6. **BigLake Iceberg tables (OSS-managed)**: Created by Spark/Flink, these engines are the primary writers. BQ can read.
7. **External tables** in BigQuery are read-only from BQ -- no DML, no writes.
8. **Open formats prevent vendor lock-in** -- this is a key exam theme. If the question emphasizes portability, choose BigLake/Iceberg.
9. **Delta Lake and Hudi** are supported as external tables (read-only from BQ), but Iceberg has the deepest native support.
10. **Metadata caching** significantly improves query performance for BigLake external tables -- enable it for large tables.
11. **Knowledge Catalog** (Dataplex) provides the governance layer for the data lake; BigLake provides the query/access layer.
12. **Cost**: GCS storage is cheaper than BigQuery managed storage, making the lakehouse pattern attractive for large datasets.

---

## References

- [BigLake Overview](https://docs.cloud.google.com/biglake/docs/introduction)
- [BigLake Key Concepts](https://docs.cloud.google.com/biglake/docs/key-concepts)
- [BigLake Table Overview](https://docs.cloud.google.com/biglake/docs/biglake-tables)
- [BigLake Metastore](https://docs.cloud.google.com/biglake/docs/about-blms)
- [BigLake Iceberg REST Catalog](https://docs.cloud.google.com/biglake/docs/blms-rest-catalog)
- [Iceberg REST Catalog Overview](https://docs.cloud.google.com/biglake/docs/understand-catalog-types)
- [BigLake Iceberg Tables in BigQuery](https://docs.cloud.google.com/bigquery/docs/biglake-iceberg-tables-in-bigquery)
- [Analytics Lakehouse Solution](https://docs.cloud.google.com/architecture/big-data-analytics/analytics-lakehouse)
- [Create a Lakehouse with Spark and BigLake](https://docs.cloud.google.com/dataproc/docs/guides/create-lakehouse)
- [Knowledge Catalog Documentation](https://docs.cloud.google.com/dataplex/docs)
- [Cloud Storage Documentation](https://docs.cloud.google.com/storage/docs)

---

# 32. BigLake External Tables and Iceberg Tables

## Executive Summary

BigLake provides a unified framework for managing tables that span both BigQuery and external storage (primarily GCS). This topic covers **BigLake external tables** (with access delegation and metadata caching), **BigLake Iceberg tables** (OSS-managed via Iceberg REST Catalog), and **BigLake Iceberg tables in BigQuery** (BQ-managed, stored in customer GCS buckets). Together, these table types enable a comprehensive lakehouse architecture with open format interoperability, fine-grained security, metadata caching, schema evolution, time travel, and snapshot management.

---

## Architecture

### Table Type Hierarchy

```
BigLake Tables
├── BigLake External Tables (Cloud Storage, S3, Azure)
│   ├── With metadata caching
│   ├── With fine-grained access control
│   └── Read-only from BigQuery
│
├── BigLake Iceberg Tables (OSS-managed)
│   ├── Created by Spark/Flink via Iceberg REST Catalog
│   ├── Stored in GCS
│   ├── Writable by creating OSS engine
│   └── Readable by BigQuery and other engines
│
└── BigLake Iceberg Tables in BigQuery (BQ-managed)
    ├── Created and managed by BigQuery
    ├── Stored in customer-owned GCS buckets
    ├── Writable by BigQuery (DML, streaming)
    ├── Readable by OSS engines via Iceberg snapshots
    └── Automatic storage optimization
```

### BigLake External Tables

- **Definition**: Tables defined in BigQuery that reference data stored in Cloud Storage, Amazon S3, or Azure Blob Storage.
- **Access delegation**: BigQuery uses a Cloud resource connection to access the external data, enabling fine-grained access control (row-level, column-level, data masking).
- **Supported formats**: Parquet, ORC, Avro, CSV, JSON, Iceberg, Delta Lake, Hudi.
- **Read-only from BigQuery**: BigQuery can query but not write to external tables.
- **Metadata caching**: Optional feature to cache file metadata in BigQuery for faster queries.

### BigLake Iceberg Tables (OSS-Managed)

- Created by open source engines (Spark, Flink) and registered in **BigLake metastore (Iceberg REST Catalog)**.
- Data stored in GCS in Parquet format with Iceberg metadata.
- The engine that creates the table is the primary writer.
- BigQuery can read these tables via catalog federation or direct reference.
- Supports full Iceberg features: schema evolution, partition evolution, time travel, snapshots.

### BigLake Iceberg Tables in BigQuery (BQ-Managed)

- Created via BigQuery DDL with `file_format = 'PARQUET'` and `table_format = 'ICEBERG'`.
- Uses a **Cloud resource connection** (`WITH CONNECTION`) for GCS access.
- BigQuery manages all storage optimization (file sizing, clustering, garbage collection, metadata optimization).
- Supports: DML, streaming (Storage Write API), schema evolution, time travel.
- Exports Iceberg V2 snapshots for OSS engine access.
- Uses **BigLake metastore** as the runtime metastore.

---

## Creating BigLake Tables

### Creating a BigLake External Table (Cloud Storage)

```sql
CREATE EXTERNAL TABLE `project.dataset.my_biglake_table`
WITH CONNECTION `project.region.connection_name`
OPTIONS (
  format = 'PARQUET',
  uris = ['gs://my-bucket/data/*'],
  max_staleness = INTERVAL 1 HOUR,        -- metadata cache staleness
  metadata_cache_mode = 'AUTOMATIC'        -- enable automatic metadata caching
);
```

### Creating a BigLake Iceberg Table in BigQuery

```sql
CREATE TABLE `project.dataset.my_iceberg_table`
(
  id INT64,
  name STRING,
  created_at TIMESTAMP
)
WITH CONNECTION `project.region.connection_name`
OPTIONS (
  file_format = 'PARQUET',
  table_format = 'ICEBERG',
  storage_uri = 'gs://my-bucket/iceberg-tables/my_iceberg_table'
);
```

### Creating an OSS-Managed Iceberg Table (Spark)

```python
spark.sql("""
  CREATE TABLE my_catalog.my_namespace.my_table (
    id BIGINT,
    name STRING,
    created_at TIMESTAMP
  )
  USING iceberg
  PARTITIONED BY (days(created_at))
""")
```

---

## Iceberg Table Support

### Schema Evolution

- **Add columns**: New columns can be added without rewriting data.
- **Drop columns**: Columns can be removed.
- **Rename columns**: Column names can be changed.
- **Change data types**: Type widening supported (e.g., INT to BIGINT).
- **Change column mode**: REQUIRED to NULLABLE.
- Schema changes are recorded in Iceberg metadata; no data rewrite needed.

### Partition Evolution

- Partition spec can be changed over time without rewriting existing data.
- New data uses the updated partition spec; old data retains its original partitioning.
- Supported through BigLake metastore and OSS engines.

### Time Travel

**BigLake Iceberg Tables in BigQuery**:
- Query historical data as of a specific timestamp within the **time travel window** (default 7 days, configurable).
- Uses BigQuery's built-in time travel:
  ```sql
  SELECT * FROM `project.dataset.my_iceberg_table`
  FOR SYSTEM_TIME AS OF TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 1 HOUR);
  ```

**OSS-Managed Iceberg Tables**:
- Time travel using snapshot IDs or timestamps via the Iceberg API.
- Query a specific snapshot:
  ```sql
  -- In Spark
  SELECT * FROM my_catalog.my_namespace.my_table VERSION AS OF <snapshot_id>;
  SELECT * FROM my_catalog.my_namespace.my_table TIMESTAMP AS OF '2024-01-15 10:00:00';
  ```

### Table Snapshots / Metadata Export

- **BigLake Iceberg Tables in BigQuery** support **Iceberg V2 snapshot export**:
  ```sql
  EXPORT TABLE METADATA FROM `project.dataset.my_iceberg_table`;
  ```
- Snapshots are exported to GCS and can be read by any Iceberg-compatible engine.
- **Automatic refresh**: Can be enabled to update snapshots on each table mutation.
- **Scheduled refresh**: Use BigQuery scheduled queries for periodic snapshot updates.
- Snapshot export enables OSS engines to read BQ-managed tables.

---

## Metadata Caching

### Overview

- Metadata caching stores a copy of external table metadata (file names, partitioning info, row counts, column statistics) in BigQuery storage.
- Dramatically reduces query latency for tables with many files (listing millions of files can take minutes without caching).
- Supported for **Cloud Storage BigLake tables** and **Amazon S3 BigLake tables**.

### Configuration

| Parameter | Description |
|-----------|-------------|
| `metadata_cache_mode` | `AUTOMATIC` (BigQuery manages refresh) or `MANUAL` (user triggers refresh) |
| `max_staleness` | Maximum acceptable age of cached metadata (e.g., `INTERVAL 1 HOUR`) |

### Automatic Refresh

- When `metadata_cache_mode = 'AUTOMATIC'`, BigQuery refreshes the cache at an interval that respects `max_staleness`.
- Refresh jobs are visible in `INFORMATION_SCHEMA.JOBS`.

### Table Statistics

- For Parquet-based BigLake tables, metadata caching also collects **table statistics** (row counts, file sizes, column cardinality).
- These statistics feed the query optimizer for better query plans (e.g., dynamic constraint propagation in joins).
- Statistics improve performance for both BigQuery and Apache Spark queries.

### CMEK with Cached Metadata

- Cached metadata is protected by the CMEK used for the associated table.
- To apply a new CMEK to cached metadata, change the key on the table itself.
- End-to-end CMEK requires configuring CMEK on both BigQuery tables and GCS files.

---

## Tradeoffs

| Feature | BigLake External Tables | BigLake Iceberg (OSS) | BigLake Iceberg in BQ |
|---------|------------------------|----------------------|----------------------|
| **Write engine** | OSS only | OSS (creating engine) | BigQuery |
| **Read engines** | BQ + OSS | BQ + OSS | BQ + OSS (via snapshots) |
| **Storage optimization** | Manual | Manual (compaction, etc.) | Automatic (Google-managed) |
| **DML from BigQuery** | No | No | Yes |
| **Streaming** | No | Via OSS tools | Yes (Storage Write API) |
| **Fine-grained security** | Yes | Via BigLake metastore | Yes |
| **Metadata caching** | Yes | N/A (metadata in Iceberg) | N/A (metadata managed by BQ) |
| **Complexity** | Lower | Medium (OSS management) | Lower (BQ-managed) |
| **Vendor lock-in** | Low | Lowest | Low-medium |

---

## Pricing & Cost Optimization

### Cost Components

1. **GCS Storage**: Underlying data files (Parquet) charged at GCS rates.
2. **BigQuery Queries**: Bytes scanned (on-demand) or slot-hours (capacity pricing). Metadata caching can reduce bytes scanned.
3. **BigLake API calls**: Metadata operations through the Iceberg REST catalog.
4. **Metadata cache refresh**: Refresh jobs are charged as BigQuery jobs.
5. **EXPORT TABLE METADATA**: Charged as a BigQuery job (for snapshot export).

### Cost Optimization

- **Enable metadata caching** to reduce query costs and latency.
- **Use partitioning** (especially Hive-style for external tables) to minimize data scanned.
- **Use clustering** (BQ Iceberg tables) for efficient data pruning.
- **Choose on-demand vs. capacity pricing** based on query patterns.
- **Schedule metadata cache refresh** at appropriate intervals -- too frequent = higher costs, too infrequent = stale results.
- **Automatic storage optimization** (BQ Iceberg tables) eliminates manual compaction costs.
- **Use Autoclass on GCS** for data lake buckets with varying access patterns.

---

## Limitations & Quotas

| Limitation | Detail |
|-----------|--------|
| External tables: BQ read-only | Cannot write to external tables from BigQuery |
| One catalog per GCS bucket | BigLake metastore Iceberg REST catalog |
| BQ Iceberg tables: BQ is primary writer | OSS engines have read-only access (plus Storage Write API interop) |
| Metadata cache staleness | Data freshness depends on refresh frequency |
| Connection required | Cloud resource connection needed for all BigLake tables |
| Region alignment | Catalog, bucket, and BigQuery dataset must be in compatible regions |
| Multi-statement transactions | Preview for BQ Iceberg tables |
| Table partitioning | Preview for BQ Iceberg tables |
| Snapshot export | Triggers BQ job costs; not instantaneous |

---

## Security & Compliance

### Access Delegation

- BigLake tables use a **Cloud resource connection** service account to access GCS.
- Users do not need direct GCS permissions -- BigLake handles access.
- Enables centralized security management.

### Fine-Grained Access Control

| Control | Supported On |
|---------|-------------|
| **Row-level security** | BigLake tables, BQ Iceberg tables |
| **Column-level security** | BigLake tables, BQ Iceberg tables |
| **Data masking** | BigLake tables, BQ Iceberg tables |
| **Policy tags** | Via Data Catalog policy tags |

### Credential Vending (Iceberg REST Catalog)

- BigLake metastore administrators can enable **credential vending** on catalogs.
- Eliminates the need for OSS engine users to have direct GCS bucket permissions.
- Access is controlled through BigLake IAM roles:
  - `roles/biglake.viewer`: Read table data
  - `roles/biglake.editor`: Write table data
  - `roles/biglake.admin`: Manage catalog, users, storage access

### Encryption

- GCS files: Google-managed, CMEK, or CSEK encryption.
- BigQuery cached metadata: Protected by table-level CMEK.
- End-to-end CMEK requires separate configuration on GCS and BigQuery.

---

## Operational Excellence & Reliability

### Automatic Table Maintenance (BQ Iceberg Tables)

- **Adaptive file sizing**: Optimizes file sizes for query performance.
- **Automatic clustering**: Organizes data for efficient pruning.
- **Garbage collection**: Cleans up orphaned data files after time travel window expires.
- **Metadata optimization**: Compacts Iceberg metadata files.

### Manual Table Maintenance (OSS Iceberg Tables)

Tasks to perform periodically:
1. **File compaction**: Rewrite small files into larger ones.
2. **Snapshot expiration**: Remove old snapshots to free metadata.
3. **Orphan file cleanup**: Delete data files no longer referenced by any snapshot.
4. **Metadata table compaction**: Reduce metadata file count.

### Monitoring

- **INFORMATION_SCHEMA.JOBS**: Monitor metadata cache refresh jobs, query performance.
- **Cloud Monitoring**: GCS and BigQuery metrics.
- **BigLake metastore**: Catalog operations and health.

### Disaster Recovery

- **Multi-region GCS buckets** for storage redundancy.
- **BigLake metastore Iceberg REST catalog**: Supports cross-region replication and disaster recovery.
- **Iceberg V2 snapshots** can be used to reconstruct table state from metadata.

---

## Best Practices

1. **Choose the right table type**:
   - External tables for read-only querying of existing data in GCS/S3/Azure.
   - BQ Iceberg tables for BigQuery-managed lakehouse with automatic optimization.
   - OSS Iceberg tables for Spark/Flink-first ETL pipelines.

2. **Enable metadata caching** on all BigLake external tables with large file counts.

3. **Set appropriate `max_staleness`**: Balance freshness requirements against refresh costs.

4. **Use credential vending** for the Iceberg REST catalog to simplify access management.

5. **Enable automatic snapshot export** for BQ Iceberg tables to maintain OSS interoperability.

6. **Partition data by commonly filtered columns** (date, region) for all table types.

7. **Use Cloud resource connections** with least-privilege IAM (Storage Object User + Legacy Bucket Reader).

8. **Schedule regular maintenance** for OSS-managed Iceberg tables (compaction, snapshot expiration).

9. **Monitor metadata cache usage** via INFORMATION_SCHEMA to ensure caching is effective.

10. **Test time travel queries** to verify your retention window meets recovery requirements.

11. **Use fine-grained access control** (row-level, column-level security) for sensitive data in BigLake tables.

12. **Store Iceberg tables in dedicated GCS buckets** (one catalog per bucket).

---

## Alternatives & Comparison

| Approach | When to Choose |
|----------|---------------|
| **BigLake External Tables** | Query existing GCS/S3/Azure data from BigQuery with security delegation |
| **BigLake Iceberg in BQ** | BigQuery-first lakehouse with open format portability |
| **BigLake Iceberg (OSS)** | OSS-first lakehouse with Spark/Flink as primary engine |
| **Standard BQ Tables** | Maximum BQ performance, no open format requirement |
| **Hive Metastore + Dataproc** | Legacy OSS catalog, self-managed metadata |
| **Databricks Unity Catalog** | Databricks-first ecosystem with Delta Lake |

### BigLake Iceberg in BQ vs. Standard BQ Tables

| Aspect | BQ Iceberg | Standard BQ |
|--------|-----------|-------------|
| Storage | Customer-owned GCS | BQ-managed |
| Open format | Yes (Iceberg/Parquet) | No (Capacitor) |
| OSS interop | Yes (via snapshots) | Limited (Storage API) |
| Performance | Very good | Best-in-class |
| Cost | GCS pricing (often lower) | BQ storage pricing |
| Auto-optimization | Yes | Yes |

---

## Exam Tips & Pitfalls

1. **External tables are READ-ONLY from BigQuery**. If a question asks about writing to an external table from BQ, the answer is no.

2. **BigLake Iceberg tables in BigQuery are WRITABLE from BigQuery only** (direct DML). OSS engines can write via Storage Write API interop.

3. **BigLake Iceberg tables (OSS) are writable from the creating engine only**. BigQuery can read but not write.

4. **Metadata caching** is for BigLake external tables (Cloud Storage and S3). It caches file metadata, NOT the actual data.

5. **`max_staleness` controls freshness** of metadata cache. Setting it too high = stale results. Setting it too low = frequent refresh costs.

6. **EXPORT TABLE METADATA** creates Iceberg V2 snapshots. This is how OSS engines read BQ-managed Iceberg tables.

7. **Credential vending** eliminates the need for users to have direct GCS bucket permissions. Access is managed through BigLake IAM.

8. **Schema evolution** is supported on BigLake Iceberg tables (both types). No data rewrite needed.

9. **Time travel** on BQ Iceberg tables uses BigQuery's time travel mechanism (configurable up to 7 days by default). For longer history, use Iceberg snapshots.

10. **One catalog per GCS bucket** in BigLake metastore. Plan your bucket strategy accordingly.

11. **Cloud resource connection** is REQUIRED for BigLake tables. The connection's service account needs Storage Object User + Legacy Bucket Reader on the bucket.

12. **Automatic storage optimization** (file sizing, clustering, GC, metadata optimization) is only available for BQ-managed Iceberg tables, NOT for OSS-managed or external tables.

13. **Fine-grained access control** (row-level, column-level, data masking) is a key differentiator of BigLake tables vs. standard external tables.

14. **Delta Lake and Hudi** are supported as external tables only (read-only from BQ). Iceberg has the deepest BigLake integration.

---

## References

- [BigLake Table Overview](https://docs.cloud.google.com/biglake/docs/biglake-tables)
- [BigLake Key Concepts](https://docs.cloud.google.com/biglake/docs/key-concepts)
- [BigLake Iceberg Tables in BigQuery](https://docs.cloud.google.com/bigquery/docs/biglake-iceberg-tables-in-bigquery)
- [BigLake Iceberg REST Catalog](https://docs.cloud.google.com/biglake/docs/blms-rest-catalog)
- [Metadata Caching for External Tables](https://docs.cloud.google.com/bigquery/docs/metadata-caching-external-tables)
- [Manage Iceberg Table Snapshots](https://docs.cloud.google.com/bigquery/docs/manage-lakehouse-iceberg-rest-catalog-table-snapshots)
- [Create Cloud Storage BigLake Table](https://docs.cloud.google.com/bigquery/docs/create-cloud-storage-table-biglake)
- [Iceberg External Tables](https://docs.cloud.google.com/bigquery/docs/iceberg-external-tables)
- [BigLake Metastore](https://docs.cloud.google.com/biglake/docs/about-blms)
- [Iceberg REST Catalog Concepts](https://docs.cloud.google.com/biglake/docs/understand-catalog-types)
- [BigLake Additional Features](https://docs.cloud.google.com/biglake/docs/blms-features)
- [Create a Lakehouse with Spark](https://docs.cloud.google.com/dataproc/docs/guides/create-lakehouse)

---

# 33. Dataplex (Knowledge Catalog) -- Intelligent Data Fabric

## Executive Summary

Dataplex, now officially branded as **Knowledge Catalog** (formerly Dataplex Universal Catalog), is Google Cloud's intelligent data fabric service. It provides a unified platform for discovering, managing, monitoring, and governing distributed data at scale -- without requiring data movement. Dataplex abstracts the underlying storage systems (Cloud Storage and BigQuery) using logical constructs: **lakes, zones, assets, and entries**. It is the foundational service for implementing **data mesh architectures** on Google Cloud, enabling organizations to organize data by business domains while maintaining centralized governance.

Key capabilities include:
- Logical organization of data via lakes, zones, and assets
- Automatic metadata discovery and schema detection
- Data quality scanning (auto data quality and legacy DQ tasks)
- Data profiling
- Data lineage tracking
- Integration with BigQuery, Cloud Storage, Dataproc Metastore, and Spark
- Central security policy management and propagation to underlying resources

---

## Architecture

### Core Constructs

```
Organization
  |
  +-- Project
        |
        +-- Lake (= data domain / business unit)
              |
              +-- Zone (= subdomain / data stage)
              |     |
              |     +-- Raw Zone (landing, raw format, no type-checking)
              |     +-- Curated Zone (cleaned, columnar, Hive-partitioned)
              |
              +-- Asset (= Cloud Storage bucket or BigQuery dataset)
                    |
                    +-- Entity / Entry (= table, fileset metadata)
                          |
                          +-- Partition (= subset metadata)
```

### Lakes

A lake is a **logical construct representing a data domain or business unit**. For example, you can set up a lake for each department: retail, sales, finance. Lakes do not physically move data -- they provide a logical overlay.

### Zones

A zone is a **subdomain within a lake**. They categorize data by:
- **Stage**: landing, raw, curated analytics, curated data science
- **Usage**: data contracts
- **Restrictions**: security controls, user access levels

Two zone types:
| Zone Type | Description | Constraints |
|-----------|-------------|-------------|
| **Raw Zone** | Data in its raw format | No strict type-checking |
| **Curated Zone** | Cleaned, formatted, analytics-ready | Must be columnar, Hive-partitioned. Supports Parquet, Avro, ORC, or BigQuery tables. CSV files are prohibited. |

### Assets

An asset maps to data stored in **Cloud Storage** or **BigQuery**. Assets from separate Google Cloud projects can be mapped into a single zone.

### Auto-Discovery

Discovery scans data assets and:
1. Groups structured/semi-structured files into tables
2. Collects technical metadata (table name, schema, partition definitions)
3. Registers unstructured data (images, videos) as filesets
4. Publishes tables to BigQuery as external/BigLake tables
5. Registers metadata in Dataproc Metastore (Hive-style) and Knowledge Catalog

**Supported formats**: Parquet, Avro, ORC, newline-delimited JSON, CSV
**Supported compression**: gzip, lz4, Snappy, lzo (internal); gzip, bzip2 (external for JSON/CSV)
**Limit**: Up to 1,000 BigQuery tables per Cloud Storage bucket

### Data Quality

Two offerings:
1. **Auto Data Quality (recommended)**: Built-in serverless data quality scans. Define rules (built-in, custom SQL, or from data profiling). Runs as BigQuery jobs in a tenant project. Supports scheduling, incremental scans, row filtering, and sampling.
2. **Legacy Data Quality Tasks**: Uses open-source CloudDQ engine with YAML specification files. Converts YAML checks to SQL and pushes them down to BigQuery. Runs on serverless Spark.

### Data Lineage

Dataplex provides data lineage tracking that:
- Automatically records lineage for BigQuery jobs (copy, load, query, DML)
- Integrates with Cloud Composer, Cloud Data Fusion, Dataflow, Dataproc, Looker, Vertex AI
- Supports both table-level and column-level lineage (column-level for BigQuery only)
- Supports custom lineage via Data Lineage API and OpenLineage import
- Lineage appears within 24 hours after BigQuery job completion

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| No data movement required -- logical overlay | Adds another abstraction layer to manage |
| Unified governance across BQ and GCS | Discovery does not support Iceberg or Delta Lake table formats |
| Automatic metadata extraction and schema detection | IAM policy propagation can take up to 30 minutes |
| Serverless data quality with no infra setup | Curated zones enforce strict format requirements (no CSV) |
| Security policies cascade from lake down to assets | Policy reconciliation for external changes can take up to 3 hours |
| Native BigQuery integration | Lake/zone names become BigQuery dataset names (must be unique per project) |
| Supports data mesh natively | Discovery schema inference may be incorrect, requiring manual overrides |

---

## Pricing & Cost Optimization

### Pricing Components

| Component | Pricing Model |
|-----------|---------------|
| **Lake/Zone/Asset management** | No charge for organizing data |
| **Discovery** | Included -- no additional charge for metadata scanning |
| **Data Quality Scans (Auto DQ)** | BigQuery charges for the query job; no separate DQ processing charge when using custom execution identity |
| **Data Quality Scans (Premium)** | Charged via Knowledge Catalog Premium SKUs when using the default service agent |
| **Legacy DQ Tasks** | BigQuery charges + Dataproc Serverless (Spark) charges |
| **Metadata Storage** | Charged for custom aspects and rule templates |
| **Scheduling** | Free -- serverless scheduler included |

### Cost Optimization Tips

1. **Use custom execution identity** for DQ scans to unify billing under BigQuery (leverage existing slot commitments and enterprise discounts)
2. **Use row filters and sampling** in DQ scans to reduce BigQuery scan costs
3. **Use incremental scans** instead of full table scans for ongoing DQ monitoring
4. **Set metadata-managed-mode to user_managed** on BigLake tables if you manage schema yourself -- reduces discovery scan overhead
5. **Scope discovery** with include/exclude patterns to avoid scanning irrelevant files
6. Schedule DQ scans during off-peak hours if using on-demand BigQuery pricing

---

## Limitations & Quotas

### Key Quotas

| Quota | Default |
|-------|---------|
| Read requests for entries and aspects per project per region per minute | 6,000 |
| Write requests for entries and aspects per project per region per minute | 1,500 |
| Search requests per project per minute | 1,200 |
| Search requests per organization per minute | 2,400 |
| Search requests per organization per day | 345,600 |
| Metadata export per organization per day | 10 GB |
| Metadata scanned for export per organization per day | 100 GB |

### Key Limits

| Limit | Value |
|-------|-------|
| Size of request for entry and aspects | 2 MB |
| Total size of an entry | 5 MB |
| Maximum aspects per entry | 10,000 |
| Maximum required aspect types per entry type | 20 |
| Maximum search results | 500 (keyword) / 100 (semantic) |
| Maximum data products per project per region | 50 |
| Maximum data assets per data product | 10 |
| BigQuery tables per Cloud Storage bucket (Discovery) | 1,000 |

### Additional Limitations

- Discovery does NOT support Iceberg or Delta Lake table formats
- Each Dataproc Metastore can be attached to only one Dataplex lake
- IAM policy propagation to underlying resources: up to 30 minutes
- Policy reconciliation (detecting external changes): up to 3 hours
- Zone IDs must be unique per Google Cloud project (even across different lakes)

---

## Security & Compliance

### IAM Roles

| Role | Description |
|------|-------------|
| `roles/dataplex.dataReader` | Read data from storage attached to assets |
| `roles/dataplex.dataWriter` | Write to underlying resources pointed to by assets |
| `roles/dataplex.dataOwner` | Owner role on underlying resources, including managing child resources |
| `roles/dataplex.metadataReader` | Read discovered metadata |
| `roles/dataplex.metadataWriter` | Write/update metadata |
| `roles/dataplex.catalogViewer` | View catalog entries and search |
| `roles/dataplex.catalogEditor` | Edit catalog entries |
| `roles/dataplex.catalogAdmin` | Full admin on catalog resources |
| `roles/datalineage.viewer` | View data lineage graphs |

### Security Model

- **Data roles** (Reader/Writer/Owner) set at the **lake, zone, or asset level** propagate automatically to underlying Cloud Storage buckets and BigQuery datasets
- Data roles set at the **project level are NOT inherited** by lakes
- Dataplex translates its roles to the appropriate underlying storage roles
- **Fine-grained access**: Upgrade Cloud Storage external tables to BigLake tables for row-level, column-level, and column data masking controls

### VPC Service Controls

- Supported for: Lakes, Assets, Catalog metadata, DQ/DP scans, Data lineage, Search, Data products (Preview)
- Search results within a VPC-SC perimeter only return resources within the same perimeter
- DQ scans cannot access data outside the service perimeter
- Export destinations (BigQuery tables) must be within the perimeter

### Metadata Security

- BigQuery: Each zone creates an associated BigQuery dataset with external tables
- Dataproc Metastore: Secured via VPC-SC network configuration
- Discovery metadata entries are governed by the IAM policy of the associated Dataplex asset resource

---

## Operational Excellence & Reliability

### Monitoring & Observability

- Data quality scan results stored in BigQuery for analysis
- Cloud Logging integration for alerting on DQ failures
- Monitoring dashboards for data quality trends
- Discovery status tracking via Dataplex API
- AssetStatus and SecurityStatus fields for tracking IAM policy propagation

### High Availability

- Dataplex is a fully managed, regional service
- Data remains in its original storage (Cloud Storage / BigQuery) with their own HA guarantees
- No single point of failure -- Dataplex is an overlay, not a data store

### Operations

- Discovery scans are scheduled or on-demand
- DQ scans support cron-based scheduling via built-in scheduler
- External orchestration via Managed Airflow (Cloud Composer) or Dataplex API
- Schema overrides: Set `userManaged: true` on entities to prevent Discovery overwrites

---

## Best Practices

1. **Organize by business domain**: Create one lake per business domain (sales, finance, operations)
2. **Use raw + curated zones**: Each domain should have at least one raw zone and one curated zone
3. **Use zones for data contracts**: Additional zones can represent data contracts between teams
4. **Leverage auto-discovery**: Let Dataplex scan and register metadata automatically; override only when needed
5. **Upgrade to BigLake tables**: Convert Cloud Storage external tables to BigLake for fine-grained access control
6. **Implement DQ as code**: Use auto data quality rules and manage them as code in your CI/CD pipeline
7. **Use incremental DQ scans**: Validate only new data using a date/timestamp partitioning column
8. **Set security at the lake level**: Policies propagate down to zones and assets automatically
9. **Monitor policy propagation**: Check AssetStatus and SecurityStatus fields after IAM changes
10. **Use business glossary**: Attach business terms to assets and columns for better discoverability

---

## Alternatives & Comparison

| Feature | Dataplex (Knowledge Catalog) | AWS Lake Formation | Azure Purview (Microsoft Purview) |
|---------|-------|---|---|
| Data fabric approach | Yes -- logical overlay, no data movement | Yes -- centralized permissions | Yes -- unified governance |
| Data mesh support | Native -- lakes as domains, zones as subdomains | Limited | Partial |
| Auto-discovery | Yes (Parquet, Avro, ORC, JSON, CSV) | Yes | Yes |
| Data quality | Built-in auto DQ + legacy DQ tasks | Via Deequ / Glue DQ | Via Azure Data Quality |
| Data lineage | Automatic for BQ, Composer, Dataflow, etc. | Limited to Glue jobs | Cross-platform lineage |
| Catalog | Unified Knowledge Catalog | Glue Data Catalog | Microsoft Purview Catalog |
| Security model | IAM propagation from lake to underlying storage | Lake Formation permissions | RBAC + ABAC |
| Pricing | No charge for organization; DQ charged via BQ | Request-based + storage | Elastic vCore + operations |

### Dataplex vs. Data Catalog (Deprecated)

Data Catalog is deprecated in favor of Knowledge Catalog (Dataplex Catalog). Key differences:
- Knowledge Catalog supports entry links (Data Catalog does not)
- Knowledge Catalog uses aspects/aspect types (Data Catalog uses tags/tag templates)
- Knowledge Catalog has metadata change feeds via Pub/Sub (Data Catalog does not)
- Knowledge Catalog search includes both KC and DC content; DC search only includes DC content

---

## Exam Tips & Pitfalls

1. **Know the hierarchy**: Lake > Zone > Asset > Entity/Entry. Lakes = domains, Zones = subdomains or data stages.

2. **Raw vs. Curated zones**: Raw zones accept any format. Curated zones enforce columnar formats (Parquet, Avro, ORC) or BigQuery tables. CSV is NOT allowed in curated zones.

3. **Discovery limitations**: Does NOT support Iceberg or Delta Lake. Supports Parquet, Avro, ORC, JSON (newline-delimited), CSV.

4. **IAM propagation**: Data roles set at the project level do NOT flow down to lakes. Set them at the lake level or below. Propagation takes up to 30 minutes.

5. **Data mesh mapping**: If the exam describes "decentralized data ownership" or "domain-based data management," think Dataplex lakes as domains and zones as data products.

6. **DQ task types**: Know the difference between Auto Data Quality (recommended, serverless, runs as BQ jobs) and legacy DQ tasks (YAML-based, runs on Spark).

7. **Dataplex does NOT store data**: It is a governance and metadata overlay. Data stays in Cloud Storage and BigQuery.

8. **Zone naming**: Zone IDs become BigQuery dataset names. They must be unique within a project, even across different lakes.

9. **BigLake upgrade**: Converting external tables to BigLake tables enables row-level, column-level, and data masking security features.

10. **Data lineage**: Automatically captured for BigQuery. For other services (Dataflow, Dataproc, etc.), lineage is captured through integration. Custom lineage requires the Data Lineage API or OpenLineage.

11. **Scheduling**: Dataplex has a built-in serverless scheduler for DQ scans at no extra charge. For pipeline integration, use Cloud Composer or external orchestrators via the Dataplex API.

12. **When the exam says "data fabric"**: Think Dataplex/Knowledge Catalog. It is Google Cloud's data fabric solution.

---

## References

- [Dataplex Overview (Terminology)](https://docs.cloud.google.com/dataplex/docs/terminology)
- [Dataplex Metadata Management](https://docs.cloud.google.com/dataplex/docs/metadata)
- [Build a Data Mesh with Dataplex](https://docs.cloud.google.com/dataplex/docs/build-a-data-mesh-quickstart)
- [Discover Data](https://docs.cloud.google.com/dataplex/docs/discover-data)
- [Auto Data Quality Overview](https://docs.cloud.google.com/dataplex/docs/auto-data-quality-overview)
- [Data Quality Tasks Overview (Legacy)](https://docs.cloud.google.com/dataplex/docs/data-quality-tasks-overview)
- [Lake Security](https://docs.cloud.google.com/dataplex/docs/lake-security)
- [VPC Service Controls with Dataplex](https://docs.cloud.google.com/dataplex/docs/vpc-sc)
- [Dataplex Quotas](https://docs.cloud.google.com/dataplex/docs/quotas)
- [Dataplex Pricing](https://docs.cloud.google.com/dataplex/pricing)
- [Data Lineage Overview](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [Lineage Views](https://docs.cloud.google.com/dataplex/docs/lineage-views)
- [Track Lineage for BigQuery](https://docs.cloud.google.com/dataplex/docs/track-lineage-quickstart)
- [Automatic Discovery in BigQuery](https://docs.cloud.google.com/bigquery/docs/automatic-discovery)
- [Dataplex Best Practices](https://docs.cloud.google.com/dataplex/docs/best-practices)

---

# 34. Dataplex Catalog (Knowledge Catalog) -- Unified Metadata Management

## Executive Summary

**Dataplex Catalog**, now officially known as **Knowledge Catalog** (formerly Dataplex Universal Catalog, and the successor to Data Catalog), is Google Cloud's unified metadata management service. It serves as the central registry for all data assets across an organization, providing capabilities for metadata enrichment, search, lineage visualization, business glossaries, and custom source integration. Knowledge Catalog supersedes the deprecated Data Catalog and adds significant new features including entry links, aspect types, metadata change feeds (via Pub/Sub), and governed custom entry structures.

Key capabilities include:
- **Entries and Entry Groups**: Represent data assets and their containers
- **Aspect Types and Aspects**: Reusable metadata templates and their instances (replacing tags/tag templates)
- **Entry Types**: Templates that define required metadata for entry categories
- **Entry Links**: Relationships between entries (synonym, related, definition, schema-join)
- **Business Glossary**: Taxonomy of business terms linked to data assets and columns
- **Search**: Organization-wide metadata search with VPC-SC scoping
- **Data Lineage**: Visual tracking of data flow across services
- **Metadata Change Feeds**: Near real-time notifications via Pub/Sub

---

## Architecture

### Core Resource Hierarchy

```
Organization
  |
  +-- Project / Region
        |
        +-- Entry Group (container for entries and entry links)
        |     |
        |     +-- System Entry Groups (@bigquery, @cloud_storage, etc.)
        |     +-- Custom Entry Groups (user-created)
        |
        +-- Entry (represents a data asset)
        |     |
        |     +-- System Entries (auto-created for GCP resources)
        |     +-- Custom Entries (user-created for non-GCP sources)
        |     |
        |     +-- Aspects (metadata instances attached to entries or columns)
        |           |
        |           +-- Required Aspects (mandated by entry type)
        |           +-- Optional Aspects (user-added enrichment)
        |
        +-- Aspect Type (reusable metadata template)
        |     |
        |     +-- System Aspect Types (schema, etc.)
        |     +-- Custom Aspect Types (user-defined)
        |
        +-- Entry Type (template defining required aspects for entries)
        |
        +-- Entry Link (relationship between two entries)
        |     |
        |     +-- Symmetric: synonym, related, schema-join
        |     +-- Asymmetric: definition (source -> target)
        |
        +-- Entry Link Type (template for entry links)
        |
        +-- Business Glossary
              |
              +-- Category (hierarchical grouping)
              +-- Term (business definition)
                    |
                    +-- Synonym Links (term-to-term)
                    +-- Related Links (term-to-term)
                    +-- Definition Links (term-to-asset/column)
```

### Key Concepts Explained

#### Entries
An **entry** represents a data asset. Every entry is an instance of an entry type.
- **System entries**: Automatically created and kept up-to-date for Google Cloud resources (BigQuery datasets, tables, Cloud Storage objects, etc.)
- **Custom entries**: Created by users for non-Google resources (on-premises databases, third-party systems, etc.)

**Columns** (also called "paths") represent specific fields within an entry. Columns are created when a schema aspect is attached. You can attach aspects to individual columns (e.g., marking a column as PII).

#### Entry Groups
An entry group is a **container for entries and entry links** that serves as the unit of:
- IAM access control
- Project attribution
- Regional location

System entry groups (e.g., `@bigquery`) are created automatically per-project. Custom entry groups are user-created.

#### Aspects and Aspect Types
An **aspect type** is a reusable metadata template (analogous to Data Catalog's tag templates). An **aspect** is an instance of an aspect type, attached to an entry or column.

Example: An aspect type `ContactInfo` with fields `owner_name`, `email`, `support_team`. Instances of this aspect are attached to individual entries.

Categories:
- **Required aspects**: Mandated by the entry type; cannot be removed
- **Optional aspects**: User-added enrichment metadata

#### Entry Types
An **entry type** is a template that defines which aspect types are required for a category of entries. Example: `StandardOperationalTable` entry type that requires an `OwnerInfo` aspect.

#### Entry Links and Entry Link Types
**Entry links** establish relationships between two entries. Supported link types:
- `synonym` (symmetric) -- two terms mean the same thing
- `related` (symmetric) -- entries are related
- `schema-join` (symmetric) -- entries can be joined by schema
- `definition` (asymmetric) -- one entry defines another

You can attach aspects to entry links.

#### Business Glossary
The business glossary lets you build a **taxonomy of business terms** and associate them with data assets and columns:
- **Categories**: Hierarchical groupings of terms
- **Terms**: Business definitions with descriptions
- **Synonym links**: Connect terms with identical meanings
- **Related links**: Connect terms with related meanings
- **Definition links**: Associate terms with data entries/columns

#### Search
Knowledge Catalog search operates over:
- All supported Google Cloud sources
- Custom entries
- Aspects (except those on entry links)
- Migrated Data Catalog entries

Search requires: `Dataplex Catalog Admin`, `Dataplex Catalog Editor`, or `Dataplex Catalog Viewer` role on the search project. Results are scoped to the same organization and VPC-SC perimeter. Maximum results: 500 (keyword) or 100 (semantic).

#### Metadata Change Feeds
Near real-time metadata change notifications are streamed to **Pub/Sub**, enabling event-driven metadata workflows. This feature is NOT available in legacy Data Catalog.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Unified view across all Google Cloud data assets | Migration effort from Data Catalog (tags -> aspects, tag templates -> aspect types) |
| Entry links enable rich relationship modeling | Entry link aspects not included in search results |
| Business glossary with hierarchy, synonyms, and related terms | Glossary management requires multiple fine-grained permissions |
| Metadata change feeds via Pub/Sub | Only available in Knowledge Catalog (not legacy DC) |
| Custom source integration with governed structure | Custom entries require manual lifecycle management |
| IAM-based access control at entry group level | Entry group descriptions truncated to 1,024 characters from DC |
| Aspect-based metadata model is more flexible than tags | Learning curve for users migrating from Data Catalog |

---

## Pricing & Cost Optimization

### Pricing Components

| Component | Pricing Model |
|-----------|---------------|
| **Metadata storage** | Charged per GB stored (aspects, entries, custom metadata) |
| **API requests** | Included in quotas; no per-request charge |
| **Search** | Subject to quotas, no additional charge |
| **Data lineage** | Enabled per project; storage of lineage events may incur charges |
| **Business glossary** | Included in Knowledge Catalog; no separate charge |
| **Data quality scans** | BigQuery charges for the underlying query; optional Premium SKU for default service agent execution |

### Cost Optimization Tips

1. **Minimize aspect size**: Aspect JSON content is limited to 120 KB (1 MB for data profile aspects). Keep aspects lean to reduce metadata storage costs.
2. **Use required aspects judiciously**: Only make aspects required in entry types when truly mandatory.
3. **Scope search carefully**: Use specific filters (lake, zone, entry type) to reduce search overhead.
4. **Use custom execution identity** for DQ scans to bypass Premium SKU charges and leverage BigQuery commitments.
5. **Batch metadata updates**: Group writes to stay within quota limits and reduce API call overhead.

---

## Limitations & Quotas

### API Quotas

| Quota | Default |
|-------|---------|
| Read requests for entries and aspects per project per region per minute | 6,000 |
| Write requests for entries and aspects per project per region per minute | 1,500 |
| Read requests for aspect types / entry types / entry groups per project per minute | 200 |
| Write requests for aspect types / entry types / entry groups per project per minute | 20 |
| Search requests per project per minute | 1,200 |
| Search requests per organization per minute | 2,400 |
| Search requests per organization per day | 345,600 |
| Metadata export per organization per day | 10 GB |

### Resource Limits

| Limit | Value |
|-------|-------|
| Request size for entry and aspects (including schema) | 2 MB |
| Total size of an entry | 5 MB |
| Maximum aspects per entry | 10,000 |
| Maximum required aspect types per entry type | 20 |
| Maximum enum values in aspect type template | 1,024 |
| JSON content in an aspect (non-schema) | 120 KB |
| JSON content in a data profile aspect | 1 MB |
| Maximum search results | 500 (keyword) / 100 (semantic) |
| Entry ID length | 4,000 characters |
| Entry group description length | 1,024 characters |
| Aspect type field name length | 63 characters |
| Display name of entry type / aspect type / entry group | 256 characters |
| Maximum data products per project per region | 50 |

### Data Lineage API Quotas

| Quota | Default |
|-------|---------|
| Read requests per project per user per region per minute | 1,000 |
| Write requests per project per user per region per minute | 6,000 |
| Open Lineage requests per project per user per region per minute | 3,000 |

---

## Security & Compliance

### IAM Roles

| Role | Description |
|------|-------------|
| `roles/dataplex.catalogViewer` | View entries, search, view lineage |
| `roles/dataplex.catalogEditor` | Create/update entries, aspects, entry links |
| `roles/dataplex.catalogAdmin` | Full admin on catalog resources |
| `roles/datalineage.viewer` | View data lineage |
| `roles/datalineage.editor` | Create/modify lineage events |

### Business Glossary Permissions
Glossary operations require granular permissions:
- `dataplex.glossaries.create/get/update/delete`
- `dataplex.glossaryCategories.create/get/update/delete`
- `dataplex.glossaryTerms.create/get/update/delete`
- `dataplex.entryLinks.create/delete` (for term-to-term and term-to-asset links)
- `dataplex.entryGroups.useSynonymEntryLink` / `useRelatedEntryLink` / `useDefinitionEntryLink`
- `dataplex.glossaryTerms.use` (for linking terms to assets)
- `dataplex.entries.link` (for linking to entries in system entry groups)

### VPC Service Controls
- Search results scoped to the same organization and VPC-SC perimeter
- Data lineage trackable via restricted VIP
- Custom entries and metadata operations supported within perimeters
- Data products can be secured with VPC-SC (Preview)

### Access Control Model
- **Entry group** is the unit of IAM management
- System entry groups inherit permissions from the project
- Custom entry groups allow fine-grained access control
- Aspect permissions are governed by the entry group containing the entry

---

## Operational Excellence & Reliability

### Metadata Synchronization
- **System entries**: Continuously synchronized from supported Google Cloud systems (BigQuery, Cloud Storage, etc.)
- **Custom entries**: Require manual or automated lifecycle management via API
- **Metadata change feeds**: Pub/Sub notifications for near real-time change awareness

### Monitoring
- Audit logs for all catalog operations
- Cloud Logging integration
- Metadata export jobs for backup and analysis
- Lineage graph available in the Console and via API

### Data Lineage Reliability
- BigQuery lineage is automatic (appears within 24 hours)
- Integration with Cloud Composer, Cloud Data Fusion, Dataflow, Dataproc, Looker, Vertex AI
- Custom lineage via Data Lineage API or OpenLineage standard
- Column-level lineage supported only for BigQuery jobs

### Transition from Data Catalog
- Custom entries, glossaries, and entry groups from Data Catalog are available in Knowledge Catalog
- Tag templates and tags can be optionally migrated by administrators
- Knowledge Catalog search includes both KC and DC metadata
- Data Catalog search only includes DC metadata

---

## Best Practices

1. **Use entry types to enforce metadata standards**: Define required aspects for each category of data asset to ensure consistent metadata across the organization.

2. **Model relationships with entry links**: Use `synonym`, `related`, `definition`, and `schema-join` links to create a rich semantic layer over your data assets.

3. **Build a comprehensive business glossary**: Establish standard vocabulary early. Link terms to columns and assets to improve discoverability.

4. **Use entry groups for access control**: Group entries by team or security boundary. Use entry groups as the IAM boundary rather than individual entries.

5. **Leverage metadata change feeds**: Subscribe to Pub/Sub notifications for metadata changes to trigger downstream workflows (validation, notifications, compliance checks).

6. **Enrich system entries with optional aspects**: Add business context (owner, SLA, data classification, freshness) to auto-discovered system entries.

7. **Create custom entries for non-GCP sources**: Register on-premises databases, SaaS data, and third-party systems in Knowledge Catalog for unified discovery.

8. **Use aspect types consistently**: Create reusable aspect types for common metadata patterns (data classification, PII tagging, quality scores, SLAs).

9. **Enable data lineage per project**: Turn on the Data Lineage API in every project where you want lineage tracking. Lineage is per-project, not per-service.

10. **Plan glossary governance**: Assign data stewards per domain to maintain glossary terms. Use synonym and related links to reduce ambiguity.

---

## Alternatives & Comparison

### Knowledge Catalog vs. Data Catalog (Deprecated)

| Feature | Knowledge Catalog | Data Catalog |
|---------|-------------------|--------------|
| Custom source ingestion | Governed structure via entry types | Generic custom entries |
| Metadata enrichment | Aspects and aspect types | Tags and tag templates |
| Entry links | Yes (synonym, related, definition, schema-join) | Not available |
| Metadata change feeds | Yes (Pub/Sub) | Not available |
| Search scope | GCP sources + custom entries + aspects + DC entries | GCP sources + custom entries + tags |
| Data lineage | Entry details via Dataplex API with aspects | Entry details via Data Catalog API |
| Business glossary | Links to assets AND columns | Links to columns only |

### Knowledge Catalog vs. Competitors

| Feature | Knowledge Catalog | AWS Glue Data Catalog | Azure Purview / Microsoft Purview | Alation |
|---------|-------------------|-----------------------|-----------------------------------|---------|
| Unified metadata | Yes | Within AWS | Cross-cloud | Cross-platform |
| Business glossary | Yes, with hierarchy | Limited | Yes | Yes |
| Lineage | Automatic for BQ + integrations | Limited to Glue | Cross-platform | Via connectors |
| Entry links/relationships | Yes | No | Yes (classifications) | Yes |
| Custom sources | Entry types + entry groups | Crawlers | Connectors | Connectors |
| Metadata change feeds | Pub/Sub | EventBridge | Event Grid | Webhooks |
| Pricing | GCP-integrated | Per request + storage | vCore + operations | License-based |

---

## Exam Tips & Pitfalls

1. **Knowledge Catalog replaces Data Catalog**: Data Catalog is deprecated (discontinuation January 30, 2026). If the exam mentions "metadata catalog" or "data discovery," think Knowledge Catalog (Dataplex Catalog).

2. **Tags/Tag Templates vs. Aspects/Aspect Types**: Know the mapping:
   - Data Catalog `tag template` = Knowledge Catalog `aspect type` (global)
   - Data Catalog `public tag` = Knowledge Catalog `optional aspect`
   - Data Catalog `custom entry` = Knowledge Catalog `custom entry` with required aspects

3. **Entry links are unique to Knowledge Catalog**: If the scenario requires modeling relationships between data assets (joins, synonyms, definitions), the answer is Knowledge Catalog entry links.

4. **Metadata change feeds = Pub/Sub**: If the question asks about "real-time metadata change notifications" or "event-driven metadata workflows," the answer is Knowledge Catalog metadata change feeds via Pub/Sub.

5. **Search scoping**: Search results are limited to the same organization AND VPC-SC perimeter. You need at least `Dataplex Catalog Viewer` on the search project. Permissions on individual results are checked independently.

6. **Business glossary**: Can link terms to both assets AND columns. Categories provide hierarchical structure. Synonym and related links connect terms to each other.

7. **Lineage is per-project**: Enabling the Data Lineage API enables lineage for all supported services in that project. It is NOT per-service.

8. **Column-level lineage**: Only supported for BigQuery jobs (CREATE TABLE, INSERT, UPDATE, MERGE, DELETE, SELECT with destination). Other services provide table-level lineage only.

9. **Custom entries require three components**: Entry group (container), entry type (template), entry (the record itself).

10. **Entry groups are the IAM boundary**: Access control is managed at the entry group level, not at the individual entry level. System entry groups (like `@bigquery`) are per-project.

11. **Maximum search results**: 500 for keyword-only search, 100 for all other search modes. If the exam mentions large-scale metadata search, be aware of this limit.

12. **Glossary migration**: Business glossaries created in Data Catalog can be migrated to Knowledge Catalog. As an administrator, you must explicitly migrate them.

---

## References

- [Knowledge Catalog (Dataplex Catalog) Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
- [Ingest Custom Sources](https://docs.cloud.google.com/dataplex/docs/ingest-custom-sources)
- [Enrich Entry Metadata (Aspects)](https://docs.cloud.google.com/dataplex/docs/enrich-entries-metadata)
- [Manage Business Glossaries](https://docs.cloud.google.com/dataplex/docs/manage-glossaries)
- [Search Assets](https://docs.cloud.google.com/dataplex/docs/search-assets)
- [Data Lineage Overview](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [Lineage Views](https://docs.cloud.google.com/dataplex/docs/lineage-views)
- [Track Lineage Quickstart](https://docs.cloud.google.com/dataplex/docs/track-lineage-quickstart)
- [Transition from Data Catalog to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/transition-to-dataplex-catalog)
- [Migrate Glossaries to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/migrate-glossaries)
- [Dataplex IAM Roles](https://docs.cloud.google.com/dataplex/docs/iam-roles)
- [Dataplex Quotas](https://docs.cloud.google.com/dataplex/docs/quotas)
- [VPC Service Controls with Dataplex](https://docs.cloud.google.com/dataplex/docs/vpc-sc)
- [Dataplex Pricing](https://docs.cloud.google.com/dataplex/pricing)

---

# 35. Building a Data Platform with BigQuery and Cloud Storage

## Executive Summary

Building a modern data platform on Google Cloud centers on **BigQuery as the analytical hub** and **Cloud Storage as the scalable data lake**. Google Cloud provides multiple reference architectures -- from a pure **data warehouse** pattern (BigQuery-centric) to an **analytics lakehouse** pattern (BigQuery + Cloud Storage + BigLake + Dataplex) -- that can be combined to serve diverse analytical, ML, and operational use cases. The platform leverages BigLake as the unification layer between warehouse and lake, Dataplex (Knowledge Catalog) for governance, and services like Dataflow, Dataproc, Cloud Composer, and Dataform for ingestion, transformation, and orchestration.

Key architectural patterns:
- **Data Warehouse**: Cloud Storage -> BigQuery (BigLake tables) -> Looker Studio / Vertex AI
- **Analytics Lakehouse**: Cloud Storage -> Knowledge Catalog (Dataplex) -> BigLake tables in BigQuery -> Spark + BigQuery for transformation -> Looker Studio
- **Data Mesh on GCP**: Domain-oriented lakes via Dataplex -> BigQuery authorized views/datasets as consumption interfaces -> Knowledge Catalog for discovery

---

## Architecture

### Pattern 1: Data Warehouse with BigQuery

```
Data Sources
    |
    v
Cloud Storage (staging bucket)
    |
    v
Workflows / Cloud Composer (orchestration)
    |
    v
BigQuery (BigLake tables via stored procedures)
    |
    +---> SQL Transformations (stored procedures, Dataform)
    |
    +---> BigQuery ML (k-means, forecasting, etc.)
    |
    +---> Vertex AI (GenAI summaries via BigQuery)
    |
    +---> Looker Studio (dashboards)
```

**Key components**:
- **Cloud Storage**: Landing zone for raw data
- **Workflows / Cloud Composer**: Orchestrate data movement and transformations
- **BigQuery**: Central warehouse with BigLake tables for unified access
- **BigQuery ML**: In-warehouse machine learning
- **Vertex AI**: GenAI capabilities accessed from BigQuery
- **Looker Studio**: Self-service dashboards and visualization

### Pattern 2: Analytics Lakehouse

```
Data Sources
    |
    v
Cloud Storage (buckets)
    |
    v
Knowledge Catalog / Dataplex (data lake organization)
    |  - Creates lakes, zones, assets
    |  - Auto-discovery scans Cloud Storage
    |
    v
BigLake Tables (immediate availability in BigQuery)
    |
    +---> Transformations via Dataproc Spark or BigQuery SQL
    |
    +---> Open formats: Apache Iceberg
    |
    +---> Policy tags + Row access policies for security
    |
    +---> BigQuery ML (machine learning on tables)
    |
    +---> Looker Studio (dashboards)
```

**Key components**:
- **Cloud Storage**: Persistent data lake storage
- **Knowledge Catalog (Dataplex)**: Organizes data into lakes/zones/assets; auto-discovers metadata
- **BigLake**: Unifies warehouse and lake; enables BigQuery and Spark to access same data with fine-grained access control
- **Managed Service for Apache Spark (Dataproc)**: Spark-based transformations
- **BigQuery**: Analytics engine operating on BigLake tables

### Pattern 3: Unified Data Platform (Full Stack)

```
                        +--------------------+
                        |   Data Sources     |
                        |  (SaaS, DBs, IoT, |
                        |   streaming, files)|
                        +--------+-----------+
                                 |
              +------------------+------------------+
              |                  |                   |
         Streaming         Batch/ETL            CDC/Replication
      (Pub/Sub +          (Cloud Storage      (Datastream ->
       Dataflow)           + Dataflow/         BigQuery/GCS)
              |           Dataproc)                 |
              +------------------+------------------+
                                 |
                                 v
                    +------------------------+
                    |    Cloud Storage        |
                    |   (Data Lake Layer)     |
                    |   - Raw zone           |
                    |   - Staging zone       |
                    +----------+-------------+
                               |
                    +----------v-------------+
                    |     BigLake / BigQuery   |
                    |   (Unified Analytics)   |
                    |   - Native tables       |
                    |   - BigLake Iceberg      |
                    |   - External tables      |
                    +----------+-------------+
                               |
              +----------------+----------------+
              |                |                 |
       Transformation    ML/AI             Serving
       (Dataform/SQL,   (BigQuery ML,     (Looker Studio,
        Spark)           Vertex AI)        BigQuery Sharing,
                                           Pub/Sub)
```

### Table Format Options

| Format | Metastore | Storage | Read/Write | Use Case |
|--------|-----------|---------|------------|----------|
| **External tables** | External/self-hosted | GCS / S3 / Azure | OSS (R/W), BQ (R) | Staging, legacy query-only |
| **BigLake Iceberg tables** | BigLake metastore | GCS | OSS (R/W), BQ (R) | Open lakehouse with OSS ETL |
| **BigLake Iceberg tables in BigQuery** | BigLake metastore | GCS | OSS (R only w/ Iceberg libs), BQ (R/W) | Open lakehouse with BQ-managed ETL |
| **Standard BigQuery tables** | BigQuery | BigQuery | OSS (via Storage API), BQ (R/W) | Enterprise analytics, streaming, AI |

### Data Ingestion Options

| Method | Service | Best For |
|--------|---------|----------|
| Batch file loads | Cloud Storage + BigQuery load jobs | Periodic bulk data |
| Streaming | Pub/Sub + Dataflow -> BigQuery | Real-time event data |
| CDC (Change Data Capture) | Datastream -> BigQuery/GCS | Database replication |
| Scheduled transfers | BigQuery Data Transfer Service | SaaS data (Google Ads, etc.) |
| ETL pipelines | Cloud Data Fusion (code-free) | Visual ETL for citizen integrators |
| SQL transformations | Dataform | In-warehouse ELT |
| Spark transformations | Dataproc (Managed Spark) | Complex transformations, ML preprocessing |
| Orchestration | Cloud Composer (Managed Airflow) or Workflows | Pipeline coordination |

### Data Sharing

**BigQuery Sharing (formerly Analytics Hub)** enables data exchange across organizations:
- **Data exchanges**: Containers for shared listings
- **Listings**: References to shared datasets, views, models, or Pub/Sub topics
- **Linked datasets**: Read-only pointers created by subscribers (no data copy)
- **Shared topics**: Pub/Sub streaming data sharing
- Supports column-level and row-level security
- Data egress restrictions available for publishers
- Public and private exchange types

---

## Tradeoffs

| Approach | Pros | Cons |
|----------|------|------|
| **BigQuery-only warehouse** | Simplest architecture, fully managed, fast SQL analytics | Less flexibility for non-SQL workloads |
| **Analytics lakehouse (BQ + GCS + BigLake)** | Open formats, multi-engine (Spark + BQ), data stays in GCS | More components to manage, BigLake adds abstraction |
| **Full data mesh** | Domain ownership, scalable governance | Organizational complexity, requires mature data culture |
| **BigLake Iceberg tables** | Full OSS interoperability, open format | OSS engines manage writes; BQ read-only |
| **BigLake Iceberg in BigQuery** | BQ-managed Iceberg, full BQ features + OSS reads | OSS engines have limited write capability |
| **Standard BigQuery tables** | Best performance, most features | Vendor lock-in to BigQuery format |

### Cross-Region Considerations

- Cross-region BigQuery queries are NOT supported (unless global queries in Preview are enabled)
- BigQuery flat-rate commitments are regional
- Cloud Storage data for BigLake should be in regional buckets for performance
- Data replication across regions increases cost but reduces latency
- Pub/Sub cross-region consumption incurs egress charges

---

## Pricing & Cost Optimization

### Storage Costs

| Storage Type | Pricing Model |
|--------------|---------------|
| Cloud Storage (Standard) | ~$0.020/GB/month (US multi-region) |
| Cloud Storage (Nearline/Coldline/Archive) | Progressively lower storage, higher retrieval |
| BigQuery Active Storage | ~$0.020/GB/month |
| BigQuery Long-term Storage | ~$0.010/GB/month (after 90 days unmodified) |

### Compute Costs

| Compute Type | Pricing Model |
|--------------|---------------|
| BigQuery On-demand | ~$6.25/TB scanned |
| BigQuery Editions | Slot-based: Enterprise ($0.04/slot-hour), Standard, Enterprise Plus |
| Dataflow | Worker vCPU-hour + GB-hour |
| Dataproc Serverless (Spark) | vCPU-hour + GB-hour |
| Cloud Composer | Environment hours + worker hours |

### Cost Optimization Strategies

1. **Use BigQuery Editions with autoscaling** to match slot usage to demand
2. **Partition and cluster BigQuery tables** to minimize data scanned per query
3. **Use BigQuery long-term storage** (automatic after 90 days) for cold data
4. **Use Cloud Storage lifecycle policies** to tier data to Nearline/Coldline/Archive
5. **Use BigLake metadata caching** to reduce Cloud Storage read costs
6. **Use materialized views** in BigQuery for frequently executed aggregations
7. **Use Dataform for in-BigQuery ELT** instead of external Spark jobs when SQL suffices
8. **Leverage BigQuery BI Engine** for sub-second dashboard queries (reduces Looker Studio costs)
9. **Use BigQuery Sharing (Analytics Hub)** instead of copying data across organizations
10. **Monitor with BigQuery INFORMATION_SCHEMA** to identify expensive queries and optimize

---

## Limitations & Quotas

### BigQuery Limits

| Limit | Value |
|-------|-------|
| Maximum columns per table | 10,000 |
| Maximum row size | 100 MB |
| Concurrent query slots (on-demand) | 2,000 per project |
| Streaming inserts | 1 GB/s per table |
| Dataset locations | Cannot change after creation |
| Cross-region joins | Not supported (unless global queries Preview) |

### Cloud Storage Limits

| Limit | Value |
|-------|-------|
| Maximum object size | 5 TiB |
| Bucket operations | 1 request/second per bucket for create/delete |
| Object operations | ~5,000 write requests/second, ~8,000 read requests/second per prefix |

### BigLake Limits

| Limit | Value |
|-------|-------|
| Metadata cache refresh | Configurable (manual or automatic) |
| External table format support | Parquet, Avro, ORC, CSV, JSON, Iceberg, Delta Lake, Hudi |
| Fine-grained access | Only with BigLake tables (not plain external tables) |

### BigQuery Sharing (Analytics Hub)

| Limit | Value |
|-------|-------|
| Linked datasets | Read-only |
| Data egress restriction | Blocks copy, clone, export, CTAS, snapshot |
| VPC-SC | Avoid publishing shared data inside VPC-SC perimeters (complex ingress/egress rules required) |

---

## Security & Compliance

### Layered Security Model

1. **IAM**: Project, dataset, table, column-level permissions in BigQuery
2. **VPC Service Controls**: Protect BigQuery and Cloud Storage within service perimeters
3. **Column-level security**: Policy tags on sensitive columns
4. **Row-level security**: Row access policies filter data per user
5. **Data masking**: Dynamic column masking with BigQuery data policies
6. **BigLake**: Unified fine-grained access control for GCS data accessed via BigQuery or Spark
7. **Dataplex (Knowledge Catalog)**: Centralized governance, DQ policies, metadata security
8. **Sensitive Data Protection (Cloud DLP)**: Discover, classify, de-identify sensitive data
9. **CMEK**: Customer-managed encryption keys for BigQuery and Cloud Storage
10. **BigQuery Sharing**: Data egress restrictions, subscription-based access

### Compliance Features

- **Data residency**: Control dataset location at creation time
- **Audit logging**: All BigQuery operations logged in Cloud Audit Logs
- **Access Transparency**: Visibility into Google admin access
- **Assured Workloads**: Compliance guardrails for regulated industries
- **Org policies**: Restrict dataset locations, disable exports, etc.

---

## Operational Excellence & Reliability

### High Availability

- **BigQuery**: 99.99% SLA (multi-region), 99.9% SLA (single region)
- **Cloud Storage**: 99.95% SLA (Standard, multi-region), 99.9% (Standard, regional)
- **BigLake**: Inherits HA from underlying storage (GCS) and compute (BigQuery)

### Disaster Recovery

- BigQuery datasets can be copied across regions
- BigQuery table snapshots for point-in-time recovery
- Cloud Storage dual-region and multi-region buckets
- BigLake cross-region replication (Preview for managed DR)

### Monitoring

- **BigQuery INFORMATION_SCHEMA**: Query performance, slot utilization, job history
- **Cloud Monitoring**: Dashboards and alerts for BigQuery, GCS, Dataflow
- **Dataplex data quality scans**: Monitor data freshness, completeness, validity
- **BigQuery Admin Resource Charts**: Visual slot and query monitoring

### Automation

- **Terraform**: IaC for all platform components (BigQuery, GCS, BigLake, Dataplex)
- **Dataform**: Version-controlled SQL transformations with CI/CD
- **Cloud Composer**: Managed Airflow for pipeline orchestration
- **Workflows**: Lightweight serverless orchestration for simpler flows

---

## Best Practices

1. **Use BigQuery as the central analytical engine**: Route all analytical workloads through BigQuery for unified security, governance, and SQL interface.

2. **Use Cloud Storage as the landing zone**: Ingest all raw data to Cloud Storage first, then load into BigQuery. This provides a backup and enables multi-engine access.

3. **Adopt BigLake for lake-warehouse unification**: BigLake enables BigQuery SQL on GCS data with fine-grained access control. Upgrade external tables to BigLake tables.

4. **Implement a zone-based architecture**: Organize data into raw, staging, and curated layers using Dataplex zones or BigQuery datasets.

5. **Use Iceberg for open lakehouse workloads**: When multi-engine interoperability (Spark, Flink, BigQuery) is required, use BigLake Iceberg tables.

6. **Leverage BigQuery Sharing for data distribution**: Instead of copying data, use Analytics Hub to share datasets across teams and organizations.

7. **Implement ELT over ETL**: Use Dataform or BigQuery SQL for transformations inside BigQuery. Reserve Spark/Dataflow for complex preprocessing.

8. **Partition and cluster all large tables**: Use time-based partitioning and clustering on high-cardinality filter columns.

9. **Enable metadata caching for BigLake**: Reduce Cloud Storage API calls and improve query performance for external tables.

10. **Implement data quality checks**: Use Dataplex auto data quality scans as part of every data pipeline to validate data before serving.

11. **Use materialized views**: Pre-compute expensive aggregations for dashboards and frequently run queries.

12. **Separate compute from storage**: Use BigQuery Editions with autoscaling to decouple compute costs from storage growth.

---

## Alternatives & Comparison

| Approach | GCP Solution | AWS Equivalent | Azure Equivalent |
|----------|-------------|----------------|------------------|
| Data Warehouse | BigQuery | Redshift | Synapse Analytics |
| Data Lake Storage | Cloud Storage | S3 | ADLS Gen2 |
| Lake-Warehouse Unification | BigLake | Redshift Spectrum / Lake Formation | Synapse Serverless SQL |
| Open Table Format | BigLake Iceberg | Iceberg on Athena/EMR | Iceberg on Synapse/Databricks |
| Data Governance | Dataplex (Knowledge Catalog) | Lake Formation + Glue Catalog | Microsoft Purview |
| Data Sharing | BigQuery Sharing (Analytics Hub) | AWS Data Exchange | Azure Data Share |
| Orchestration | Cloud Composer / Workflows | Step Functions / MWAA | Azure Data Factory |
| SQL Transformations | Dataform | dbt on Redshift | dbt on Synapse / Fabric |
| Streaming Ingestion | Pub/Sub + Dataflow | Kinesis + Glue | Event Hubs + Stream Analytics |

### BigQuery-only vs. Lakehouse

| Criteria | BigQuery-only | Lakehouse (BQ + GCS + BigLake) |
|----------|---------------|-------------------------------|
| Simplicity | Simpler | More complex |
| Open formats | Limited | Full (Iceberg, Parquet, etc.) |
| Multi-engine | BigQuery only | BigQuery + Spark + Flink + others |
| Fine-grained security | Native BQ controls | BigLake unified controls |
| Cost at scale | Higher storage for BQ-native | Lower storage on GCS |
| Real-time streaming | BQ Storage Write API | Requires additional pipeline |

---

## Exam Tips & Pitfalls

1. **BigQuery as the hub**: When the exam describes an "analytics platform" or "data platform" on GCP, BigQuery is almost always the central component. Cloud Storage is the data lake.

2. **BigLake is the unifier**: If the question asks about "querying Cloud Storage data with BigQuery" or "fine-grained access control on GCS data," think BigLake.

3. **Analytics Hub (BigQuery Sharing) vs. Authorized Datasets**: Analytics Hub is for cross-organization sharing. Authorized views/datasets are for within-organization access control on base tables.

4. **Linked datasets are read-only**: Subscribers get a linked dataset (pointer), not a copy. They cannot modify the data.

5. **Dataset location is immutable**: You cannot change a BigQuery dataset's location after creation. Cross-region joins are not supported (unless global queries Preview).

6. **Lakehouse architecture**: The exam may describe a scenario needing both SQL analytics AND Spark processing on the same data. The answer is BigLake + Cloud Storage + BigQuery + Dataproc.

7. **Data ingestion patterns**: Know when to use each:
   - Batch files -> Cloud Storage + BQ load jobs
   - Real-time events -> Pub/Sub + Dataflow -> BigQuery
   - Database replication -> Datastream -> BigQuery
   - SaaS data -> BigQuery Data Transfer Service

8. **ELT vs. ETL**: GCP favors ELT (load then transform in BigQuery using Dataform/SQL). ETL (transform then load) is for scenarios requiring Spark or complex preprocessing.

9. **Materialized views**: Auto-refreshed, used for aggregation optimization. Cannot be used on external tables. Can be used with BigLake Iceberg tables in BigQuery.

10. **Cost optimization on exams**: Questions about reducing BigQuery costs almost always have answers involving partitioning, clustering, or switching from on-demand to Editions pricing.

11. **Data quality in the platform**: Dataplex auto data quality scans are the built-in answer for data validation in a GCP data platform. No external tools needed.

12. **Terraform for infrastructure**: If the exam mentions "reproducible data platform setup" or "infrastructure as code for data," think Terraform with BigQuery, GCS, and Dataplex modules.

---

## References

- [Data Warehouse with BigQuery (Jump Start Solution)](https://docs.cloud.google.com/architecture/big-data-analytics/data-warehouse)
- [Analytics Lakehouse (Jump Start Solution)](https://docs.cloud.google.com/architecture/big-data-analytics/analytics-lakehouse)
- [BigLake Introduction](https://docs.cloud.google.com/biglake/docs/introduction)
- [BigLake Table Formats](https://docs.cloud.google.com/biglake/docs/biglake-tables)
- [BigQuery Introduction](https://docs.cloud.google.com/bigquery/docs/introduction)
- [BigQuery Sharing (Analytics Hub) Introduction](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- [Knowledge Catalog (Dataplex) Overview](https://docs.cloud.google.com/dataplex/docs/terminology)
- [Automatic Discovery in BigQuery](https://docs.cloud.google.com/bigquery/docs/automatic-discovery)
- [Data and Analytics Resources](https://docs.cloud.google.com/architecture/big-data-analytics)
- [Build Data Products in a Data Mesh](https://docs.cloud.google.com/architecture/build-data-products-data-mesh)
- [Dataform Documentation](https://docs.cloud.google.com/dataform/docs)
- [Cloud Composer Documentation](https://docs.cloud.google.com/composer/docs)
- [Datastream Documentation](https://docs.cloud.google.com/datastream/docs)
- [Data and AI Platform Overview](https://docs.cloud.google.com/docs/data)

---

# 36. Federated Governance Model for Distributed Data Systems

## Executive Summary

A **federated governance model** is the organizational and technical framework that enables **data mesh** architectures, where data ownership is decentralized to domain teams while central teams provide shared governance policies, platform infrastructure, and discovery services. On Google Cloud, this model is primarily implemented using **Dataplex (Knowledge Catalog)** for governance, **BigQuery** for analytical data products, **Cloud Storage** for data lakes, and a suite of tools for self-serve infrastructure (Terraform, Cloud Composer, etc.).

The four pillars of a data mesh -- **domain ownership, data as a product, self-serve data platform, and federated computational governance** -- map directly to Google Cloud services:

| Data Mesh Pillar | GCP Implementation |
|------------------|-------------------|
| Domain Ownership | Dataplex lakes per domain, separate GCP projects per domain |
| Data as a Product | BigQuery authorized views/datasets, BigLake tables, Pub/Sub topics |
| Self-Serve Data Platform | Terraform IaC templates, Service Catalog, Dataplex, Cloud Composer |
| Federated Computational Governance | Dataplex (Knowledge Catalog) for central metadata, DQ, lineage; IAM + Org policies for guardrails |

---

## Architecture

### Data Mesh Reference Architecture on Google Cloud

```
                    +----------------------------------+
                    |       CENTRAL SERVICES           |
                    |                                  |
                    |  Knowledge Catalog (Dataplex)    |
                    |   - Metadata catalog             |
                    |   - Business glossary            |
                    |   - Data quality policies        |
                    |   - Data lineage                 |
                    |   - Search & discovery           |
                    |                                  |
                    |  Data Platform Team              |
                    |   - Terraform IaC templates      |
                    |   - CI/CD pipelines              |
                    |   - Shared services              |
                    |   - Observability & monitoring   |
                    |                                  |
                    |  Governance Team                 |
                    |   - Privacy policies             |
                    |   - Compliance guardrails        |
                    |   - Org policies / IAM           |
                    +--------+-------+---------+------+
                             |       |         |
              +--------------+   +---+---+   +-+-------------+
              |                  |       |   |               |
    +---------v--------+ +------v-----+ +---v-----------+   |
    | SALES DOMAIN     | | SUPPLY     | | PRODUCT       |   |
    | (Dataplex Lake)  | | CHAIN      | | DOMAIN        |   |
    |                  | | DOMAIN     | | (Dataplex     |   |
    | Zones:           | | (Dataplex  | |  Lake)        |   |
    |  - Raw (offline) | |  Lake)     | |               |   |
    |  - Raw (online)  | |            | | Zones:        |   |
    |  - Curated       | | Zones:     | |  - Raw        |   |
    |                  | |  - Raw     | |  - Curated    |   |
    | Assets:          | |  - Curated | |               |   |
    |  - GCS buckets   | |            | | Products:     |   |
    |  - BQ datasets   | | Products:  | |  - Authorized |   |
    |                  | |  - Auth.   | |    views      |   |
    | Products:        | |    views   | |  - BigLake    |   |
    |  - Auth. views   | |  - Pub/Sub | |    tables     |   |
    |  - BQ Sharing    | |    topics  | |               |   |
    +------------------+ +------------+ +---------------+   |
              |                  |               |          |
              v                  v               v          v
    +----------------------------------------------------------+
    |              DATA CONSUMERS                              |
    |  - BI teams (Looker Studio, BigQuery SQL)                |
    |  - Data scientists (Spark, Vertex AI)                    |
    |  - Operational systems (Pub/Sub consumers)               |
    +----------------------------------------------------------+
```

### Four Key Functions in a Data Mesh

#### 1. Data Producer Teams (Domain-Based)

Roles within each domain:
| Role | Key Responsibilities |
|------|---------------------|
| **Data Product Owner** | Business accountability, lifecycle management, coordination with governance team |
| **Data Product Technical Lead** | Implementation, publishing interfaces, technical standards |
| **Data Product Support** | Production support, SLA maintenance |
| **Subject Matter Expert (SME)** | Cross-domain data element definitions, product scope guidance |
| **Data Owner** | Accountability for a content area |

Domain teams:
- Create and maintain data products over their lifecycle
- Own the data quality of their domain
- Expose data through well-defined consumption interfaces
- Register products in the central catalog with appropriate metadata

#### 2. Data Consumer Teams (Domain-Based)

Consumer lifecycle:
1. **Discover**: Search Knowledge Catalog for data products via tags, glossary terms, metadata
2. **Explore**: Use BigQuery Studio, Jupyter Notebooks for interactive prototyping
3. **Consume**: Build BI reports, ML models, or operational applications using published interfaces

Consumer types:
- **BI/Analytics**: BigQuery authorized views (most common)
- **Data Science/ML**: Direct read APIs (Storage Read API, Cloud Storage API)
- **Operational**: Pub/Sub topics for streaming data

#### 3. Central Data Governance Team

| Role | Responsibilities |
|------|-----------------|
| **Data Governance Specialist** | Compliance oversight, privacy policies, internal audits |
| **Data Steward** (embedded in each domain) | Codify policies, define taxonomy, ensure metadata standards |
| **Data Governance Engineer** | Build tools for automated annotations, monitoring, compliance verification |

Key functions:
- Recommend mesh-wide privacy, protection, and retention policies
- Define and maintain the organizational taxonomy (aspect types, glossary terms)
- Automate policy verification and enforcement
- Perform internal audits and share compliance reports

#### 4. Central Self-Serve Data Platform Team

| Role | Responsibilities |
|------|-----------------|
| **Data Platform Product Owner** | Platform strategy, roadmap, ecosystem of data infrastructure |
| **Data Platform Engineer** | Terraform templates, pipeline templates, shared services, CI/CD |
| **Platform & Security Engineer** | Alignment with enterprise-wide technology frameworks |
| **Enterprise Architect** | Alignment with enterprise data strategy |

Key deliverables:
- **IaC templates** for workspace environments (IAM, networking, security guardrails, billing tags)
- **Terraform modules** for deploying Google Cloud resources (BigQuery datasets, GCS buckets, Dataplex lakes)
- **Application templates** for data pipelines (common libraries, logging integration, CI/CD)
- **Shared services** for observability (uptime checks, custom metrics, scorecards, alerting)

### Consumption Interfaces for Data Products

| Interface Type | Implementation | Best For |
|----------------|---------------|----------|
| **Authorized views** | BigQuery authorized views over base tables | SQL-based analytics, BI |
| **Authorized datasets** | Convenient authorization for multiple views | Grouping multiple products |
| **BigLake tables** | Cloud Storage data queryable via BigQuery SQL | Multi-engine data products |
| **Storage Read API** | Direct BigQuery table reads | ML, high-throughput reads |
| **Cloud Storage API** | Direct GCS bucket access | Non-SQL consumers, small datasets |
| **Pub/Sub topics** | Streaming data interface | Real-time operational processes |

### Versioning Strategies

| Strategy | Description | Best When |
|----------|-------------|-----------|
| **Dataset versioning** | Version the dataset name (e.g., `sales_v1`, `sales_v2`) | Major updates affecting most views |
| **View versioning** | Version view names within a dataset (e.g., `orders_v1`, `orders_v2`) | Incremental changes to individual views |
| **Hybrid** | Compatible changes within a dataset; incompatible changes create new dataset | Balance between the two approaches |

### Data Location Considerations

- Data should be processed in the **same region** it is stored in to avoid egress charges
- **Multi-regional BigQuery** locations are best for exposing data products
- **Regional GCS buckets** are best for performance when using BigLake tables or direct read APIs
- Cross-region queries are NOT supported in BigQuery (unless global queries Preview)
- BigQuery flat-rate commitments are regional
- Data can be replicated across regions, but only replicate subsets when needed
- Pub/Sub cross-region consumption incurs egress charges

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Domain autonomy enables faster data product delivery | Requires organizational change and data culture maturity |
| Central governance ensures compliance without bottlenecks | Balance between freedom and standardization is difficult |
| Self-serve platform reduces cognitive load for domain teams | Central platform team can become a bottleneck if too restrictive |
| Data products have clear ownership and SLAs | Cross-domain data products require coordination |
| Dataplex provides unified governance layer | Multiple GCP services to configure and manage |
| Terraform IaC enables reproducible, auditable infrastructure | Initial investment in template creation and maintenance |
| BigQuery authorized views prevent direct base table access | View management overhead at scale |
| Analytics Hub enables cross-org sharing without data copying | VPC-SC perimeters add complexity to sharing workflows |

### Centralization vs. Decentralization

- **Too centralized**: Platform team becomes bottleneck, domains can't innovate
- **Too decentralized**: Ungoverned technology landscape, compliance risks
- **Right balance**: Central team provides vetted templates and guardrails; domains have freedom to choose from provided options

---

## Pricing & Cost Optimization

### Cost Attribution in Data Mesh

| Concern | Solution |
|---------|----------|
| **Project-per-domain** | Separate GCP projects per domain for clear billing attribution |
| **Resource tagging** | Labels on all resources for cost allocation |
| **BigQuery slots** | Regional reservations assigned to domain projects; autoscaling within bounds |
| **Cross-domain queries** | Consumers incur compute costs; data producers bear storage costs |
| **Shared services** | Central platform team project for Dataplex, Terraform state, CI/CD |

### Cost Optimization Strategies

1. **Use BigQuery Editions with reservations per domain** for predictable costs
2. **Authorized views over data copying** to eliminate duplicate storage costs
3. **Analytics Hub over manual sharing** to prevent data replication across orgs
4. **Dataplex DQ scans with custom execution identity** to leverage BQ commitments
5. **Terraform modules with cost guardrails** (e.g., prevent oversized Dataproc clusters)
6. **Cloud Storage lifecycle policies** per domain for automatic tiering
7. **Policy validation tools** to catch cost anomalies before deployment
8. **FinOps reporting** as a shared service from the central platform team

---

## Limitations & Quotas

### Organizational Limits

| Limit | Consideration |
|-------|---------------|
| Domain proliferation | Too many domains leads to governance overhead; start with 3-5 domains |
| Data product discovery | Maximum 500 search results in Knowledge Catalog (keyword mode) |
| Cross-region queries | Not supported in BigQuery (blocks cross-domain analytics across regions) |
| Cross-project permissions | IAM propagation in Dataplex takes up to 30 minutes |
| Schema evolution | Versioning strategy must be decided upfront; breaking changes require consumer migration |

### Technical Limits

| Component | Key Limit |
|-----------|-----------|
| Dataplex lakes/zones/assets | Subject to per-project resource quotas |
| Dataplex search | 1,200 requests/project/minute; 2,400/org/minute |
| BigQuery authorized views | Performance depends on underlying table optimization |
| BigQuery datasets | Location is immutable after creation |
| BigQuery Sharing | VPC-SC complicates cross-perimeter sharing |
| Pub/Sub topics | 10,000 subscriptions per project |
| Terraform state | State file management becomes critical at scale |

---

## Security & Compliance

### Federated Security Model

```
Organization Level
  +-- Org Policies (restrict locations, disable exports, enforce encryption)
  +-- VPC Service Controls (perimeters around domains)
  +-- Centrally defined IAM roles and groups
  |
  v
Domain/Project Level
  +-- Dataplex lake-level data roles (Reader/Writer/Owner)
  +-- Zone-level fine-grained access
  +-- BigQuery dataset/table/column/row-level security
  +-- Policy tags for sensitive data classification
  +-- Data masking policies
  |
  v
Data Product Level
  +-- Authorized views (hide base table access)
  +-- BigLake fine-grained access control
  +-- Analytics Hub subscription-based access
  +-- Data egress restrictions on shared listings
```

### Governance Automation

- **Computational governance**: Policies defined as code, automatically applied via:
  - Terraform modules with embedded security guardrails
  - Policy validation tools for compliance checks
  - Automated metadata annotation tools
  - Dataplex DQ scans for data quality enforcement
  - Cloud Logging + alerting for policy violations

### Compliance in a Data Mesh

| Requirement | Implementation |
|-------------|---------------|
| Data residency | Org policies restricting BigQuery dataset locations |
| PII protection | Sensitive Data Protection (DLP) + policy tags + column-level security |
| Access auditing | Cloud Audit Logs + BigQuery INFORMATION_SCHEMA |
| Data retention | Cloud Storage lifecycle policies + BigQuery table expiration |
| Lineage tracking | Dataplex Data Lineage API (automatic for BigQuery) |
| Consent management | Row-level security based on consent attributes |

---

## Operational Excellence & Reliability

### Platform Operations

- **IaC-first approach**: All infrastructure deployed via Terraform
- **GitOps for data products**: Domain teams use Git + CI/CD to manage data product definitions
- **Automated compliance**: Policy validation in CI/CD pipelines before deployment
- **Centralized monitoring**: Cloud Monitoring dashboards for cross-domain observability
- **Data product scorecards**: Track freshness, quality, usage, and SLA adherence

### SLA Management

- Each data product should have a defined SLA covering:
  - Data freshness (how often is it updated)
  - Data quality (DQ scan pass rate)
  - Availability (uptime of the consumption interface)
  - Support response time
- SLAs are documented in the Knowledge Catalog as metadata (aspects)

### Incident Management

- Data product support role is accountable for production issues
- Central platform team provides shared tooling for alerting and monitoring
- Cross-domain incidents require coordination through the governance team
- Post-incident reviews should update data product metadata and documentation

---

## Best Practices

### Organizational

1. **Start with 3-5 domains**: Don't try to mesh the entire organization at once. Start with domains that have clear ownership and active data sharing needs.

2. **Embed data stewards in domains**: Data stewards bridge the governance team and domain teams. They codify central policies into domain-specific implementations.

3. **Define a data product specification template**: Standardize what metadata every data product must provide (owner, SLA, schema version, description, sample queries).

4. **Create a data marketplace**: Use Knowledge Catalog search and BigQuery Sharing as the discovery layer for data products.

5. **Invest in the platform team early**: The self-serve platform is what makes data mesh scalable. Without it, domains reinvent the wheel.

### Technical

6. **Use Dataplex lakes as domain boundaries**: One lake per domain. Zones for subdomains (teams) or data stages (raw, curated).

7. **Expose data products through authorized views**: Never give consumers direct access to base tables. Use authorized views for SQL interfaces, Pub/Sub topics for streaming.

8. **Version your interfaces**: Choose dataset versioning or view versioning upfront. Document the strategy.

9. **Automate data quality**: Every data product pipeline should include Dataplex auto data quality scans with pass/fail gates.

10. **Use IaC templates for everything**: Terraform modules for project setup, IAM, networking, storage, and data product registration. Use Service Catalog for self-service deployment.

11. **Implement metadata change feeds**: Subscribe to Knowledge Catalog Pub/Sub notifications to trigger downstream workflows when metadata changes.

12. **Tag resources for cost attribution**: Use GCP labels on all resources (project, dataset, bucket, lake) with domain and product identifiers.

### Governance

13. **Define computational policies as code**: Express governance policies as automated checks (Terraform policy validation, DQ rules, IAM guardrails).

14. **Use business glossary from day one**: Establish standard vocabulary before domains start publishing products. It is much harder to retrofit.

15. **Monitor data lineage**: Enable Data Lineage API in every project. Use lineage graphs for impact analysis before making schema changes.

---

## Alternatives & Comparison

### Data Mesh vs. Traditional Centralized Architecture

| Aspect | Data Mesh (Federated) | Traditional Centralized |
|--------|----------------------|------------------------|
| Data ownership | Domain teams | Central data team |
| Governance | Federated (central policies, local implementation) | Centralized |
| Scalability | Scales with number of domains | Bottleneck at central team |
| Time to value | Faster per-domain | Slower (central team queue) |
| Consistency | Requires careful governance | Easier to enforce uniformly |
| Skills required | Distributed data engineering | Centralized data engineering |
| GCP implementation | Dataplex + BQ + many projects | BQ + single project |

### Google Cloud vs. Competitors for Data Mesh

| Capability | Google Cloud | AWS | Azure |
|------------|-------------|-----|-------|
| Domain data management | Dataplex lakes/zones | Lake Formation | Purview domains |
| Data product catalog | Knowledge Catalog | Glue Data Catalog + custom | Microsoft Purview |
| Data sharing | BigQuery Sharing (Analytics Hub) | AWS Data Exchange | Azure Data Share |
| Self-serve platform | Terraform + Service Catalog | AWS Service Catalog + CDK | Azure DevOps + Bicep |
| Data quality | Dataplex auto DQ | Deequ / Glue DQ | Azure Data Quality |
| Lineage | Data Lineage API (automatic for BQ) | Limited (Glue/custom) | Purview lineage |
| Business glossary | Knowledge Catalog glossary | Custom / Collibra | Purview glossary |
| Computational governance | Org policies + Dataplex + Terraform | SCP + Lake Formation + CDK | Azure Policy + Purview |

### Data Mesh Implementation Maturity Levels

| Level | Description | GCP Implementation |
|-------|-------------|--------------------|
| **L1: Centralized** | Single team owns all data | Single project, central BQ datasets |
| **L2: Federated ingestion** | Domains own ingestion, central team owns transformation | Separate ingestion projects, central BQ |
| **L3: Domain data products** | Domains own end-to-end, central governance | Dataplex lakes per domain, authorized views |
| **L4: Full data mesh** | Self-serve platform, computational governance, marketplace | Full IaC templates, Knowledge Catalog, Analytics Hub |

---

## Exam Tips & Pitfalls

1. **When the exam says "data mesh"**: Think Dataplex lakes (domains), zones (subdomains), authorized views (data products), Knowledge Catalog (discovery), and a central governance team.

2. **Four functions to know**: Data producers, data consumers, central governance team, central platform team. The exam may describe scenarios requiring you to identify which function is responsible.

3. **Federated != ungoverned**: Federated governance means central policies with local implementation. The central governance team defines policies; data stewards in each domain enforce them.

4. **Self-serve platform**: If the scenario describes domain teams repeatedly requesting infrastructure from a central team (bottleneck), the answer is a self-serve data platform with IaC templates.

5. **Consumption interfaces**: Know the hierarchy of preference:
   - SQL analytics -> Authorized views (most common)
   - ML/data science -> Storage Read API or BigLake
   - Streaming/operational -> Pub/Sub topics
   - Direct file access -> Cloud Storage API (least preferred)

6. **Data product lifecycle**: If asked about managing data product versions, know dataset versioning vs. view versioning approaches.

7. **Dataplex is the governance backbone**: Knowledge Catalog for metadata, DQ scans for quality, Data Lineage for tracking, Business Glossary for vocabulary, Pub/Sub feeds for metadata change notifications.

8. **Domain = Dataplex lake**: This mapping is key for the exam. Each business domain gets its own Dataplex lake with raw and curated zones.

9. **Authorized views prevent direct access**: If the exam asks how to share data without exposing base tables, the answer is authorized views or authorized datasets in BigQuery.

10. **Cross-region gotcha**: Data products in different regions cannot be joined via BigQuery SQL. If the exam describes cross-region analytics, the answer involves data replication or global queries (Preview).

11. **Data steward vs. data governance specialist**: The steward is embedded in the domain and codifies policies. The governance specialist provides oversight and defines organization-wide policies.

12. **Platform team pitfall**: The central platform team should NOT own the data or the data products. They own the platform infrastructure and tooling. Domains own their data.

13. **IaC is essential**: If the exam asks about "reproducible domain environments" or "standardized data product deployment," the answer involves Terraform modules and CI/CD pipelines.

14. **Analytics Hub for cross-org sharing**: If the scenario involves sharing data between separate organizations or business units without data copying, think BigQuery Sharing (Analytics Hub) with linked datasets.

15. **Start small, scale up**: If asked about the recommended approach to implementing a data mesh, the answer is to start with a few domains and expand. Don't try to mesh everything at once.

---

## References

- [Data Mesh on Google Cloud (Architecture Series)](https://docs.cloud.google.com/architecture/data-mesh)
- [Build Data Products in a Data Mesh](https://docs.cloud.google.com/architecture/build-data-products-data-mesh)
- [Design a Self-Service Data Platform for a Data Mesh](https://docs.cloud.google.com/architecture/design-self-service-data-platform-data-mesh)
- [Discover and Consume Data Products in a Data Mesh](https://docs.cloud.google.com/architecture/discover-consume-data-products-data-mesh)
- [Deploy an Enterprise Data Mesh Blueprint](https://docs.cloud.google.com/architecture/blueprints/deploy_enterprise_data_mesh)
- [Build a Data Mesh Quickstart (Dataplex)](https://docs.cloud.google.com/dataplex/docs/build-a-data-mesh-quickstart)
- [Knowledge Catalog Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
- [BigQuery Sharing (Analytics Hub) Introduction](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- [BigQuery Authorized Views](https://docs.cloud.google.com/bigquery/docs/authorized-views)
- [BigLake Introduction](https://docs.cloud.google.com/biglake/docs/introduction)
- [Dataplex Best Practices](https://docs.cloud.google.com/dataplex/docs/best-practices)
- [Terraform Best Practices for Google Cloud](https://cloud.google.com/docs/terraform/best-practices-for-terraform)
- [Data Mesh Whitepaper (Google Cloud)](https://services.google.com/fh/files/misc/build-a-modern-distributed-datamesh-with-google-cloud-whitepaper.pdf)
- [Data Mesh Demo Repository](https://github.com/GoogleCloudPlatform/data-mesh-demo)

