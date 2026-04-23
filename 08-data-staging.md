# Data Staging on Google Cloud Platform

## Executive Summary

Data staging is the practice of organizing data through intermediate storage layers as it moves from source systems toward analytics-ready destinations. On GCP, data staging leverages **Cloud Storage (GCS)** as a data lake landing zone and **BigQuery** as both a staging and serving platform. The dominant architectural pattern is the **medallion architecture** (bronze/silver/gold), which maps directly to Dataplex Knowledge Catalog's native **raw zones** and **curated zones**. Proper data staging ensures data quality, enables reprocessing of pipelines, maintains complete data lineage, and provides a single source of truth for downstream consumers.

---

## Architecture

### Medallion Architecture (Bronze / Silver / Gold)

The medallion architecture organizes data into progressively refined quality tiers:

| Layer | Also Called | Purpose | GCP Storage | Format |
|-------|-----------|---------|-------------|--------|
| **Bronze** | Landing / Raw | Ingest raw data as-is from sources; immutable archive | GCS buckets (any format: CSV, JSON, Avro, Parquet) | Source-native |
| **Silver** | Curated / Cleaned | Cleaned, deduplicated, validated, schema-enforced | GCS (Parquet/Avro/ORC) or BigQuery staging datasets | Columnar |
| **Gold** | Refined / Serving | Business-level aggregations, star schemas, data marts | BigQuery tables, views, materialized views | Optimized for analytics |

### GCS Staging Patterns

- **Landing Zone Bucket**: Receives raw data from external systems (e.g., via `gsutil`, Transfer Service, Pub/Sub, Dataflow). Organized by date partitions: `gs://landing-zone/raw/<source>/<YYYY>/<MM>/<DD>/`
- **Processing Zone Bucket**: Intermediate transformations stored as Parquet/Avro
- **Curated Zone Bucket**: Schema-validated, Hive-partitioned data ready for BigQuery external tables

### BigQuery Staging Patterns

- **Staging Datasets**: Dedicated datasets (e.g., `project:staging_dataset`) for loading raw data before transformation into core tables
- **Temporary Tables**: Auto-deleted after 24 hours; created via `CREATE TEMP TABLE` in multi-statement queries for intermediate results
- **External Tables**: Reference GCS data without loading; useful during the staging-to-warehouse transition
- **Table Snapshots**: Point-in-time snapshots for safe staging-to-production promotion

### Dataplex Knowledge Catalog Zones

Knowledge Catalog (formerly Dataplex) provides logical constructs that formalize staging layers:

- **Lake**: Represents a data domain or business unit (e.g., sales, finance)
- **Raw Zone**: Stores data in any format from external sources. No strict type-checking. Useful for staging raw data before transformation
- **Curated Zone**: Stores structured data in columnar formats (Parquet, Avro, ORC). Enforces Hive-style partitions and schema conformance. Prohibits schema drift

### Typical Data Warehouse Staging Flow

```
Sources --> Landing Zone (GCS) --> Staging Dataset (BQ) --> Core Tables (BQ) --> Access Layer (Views)
                                        ^                        ^
                                   Transformations          Business Logic
                                   (Dataflow/Spark)        (SQL/dbt)
```

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **GCS vs. BigQuery staging** | GCS landing zone (flexible formats) | BigQuery staging dataset (SQL-native) | GCS is cheaper for raw storage and supports any format; BigQuery staging enables SQL transformations but costs more for storage |
| **ELT vs. ETL** | Load raw into BQ, transform in SQL (ELT) | Transform in Dataflow/Spark, load clean into BQ (ETL) | ELT simpler for SQL-skilled teams; ETL better for complex transformations or when source data is very messy |
| **Partitioned tables vs. separate tables** | One partitioned table per entity | Daily/hourly separate staging tables | Partitioned tables have higher daily operation quotas; separate tables are simpler but harder to manage at scale |
| **External tables vs. native tables** | Query GCS directly via external tables | Load into BigQuery native tables | External tables avoid data duplication but have slower query performance |
| **Immutable bronze vs. mutable** | Never modify raw data | Compact/clean raw data | Immutability enables full reprocessing; compaction reduces storage costs |

---

## Pricing & Cost Optimization

### GCS Costs
- **Standard Storage**: ~$0.020/GB/month (most regions)
- **Nearline**: ~$0.010/GB/month (30-day minimum)
- **Coldline**: ~$0.004/GB/month (90-day minimum)
- **Archive**: ~$0.0012/GB/month (365-day minimum)

### BigQuery Costs
- **Active Storage**: ~$0.020/GB/month
- **Long-term Storage** (>90 days untouched): ~$0.010/GB/month
- **Query (on-demand)**: ~$6.25/TB scanned
- **Streaming inserts**: ~$0.010/200 MB (legacy); free with Storage Write API (managed mode)

### Cost Optimization Strategies
1. **Use Object Lifecycle Management** on GCS to move raw data from Standard to Nearline/Coldline after processing
2. **Partition and cluster BigQuery tables** to minimize scan costs
3. **Use BigQuery long-term storage pricing** by keeping historical staging data untouched
4. **Prefer batch loading** (free) over streaming inserts into BigQuery
5. **Delete temporary staging tables** promptly after successful promotion to production
6. **Use GCS for long-term raw archival**, not BigQuery

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| BigQuery load jobs per table per day | 1,500 (standard tables) |
| BigQuery load jobs per partitioned table per day | 5,000 partition modifications |
| BigQuery batch load job size | 15 TB per job |
| Temporary table lifetime | 24 hours |
| GCS object size limit | 5 TiB per object |
| GCS bucket operations | 1 request/second for bucket creation |
| Dataplex discovery: BQ tables per GCS bucket | 1,000 |
| BigQuery dataset size | No hard limit |
| BigQuery columns per table | 10,000 |

---

## Security & Compliance

- **GCS**: IAM at bucket and object level; Uniform Bucket-Level Access (UBLA) recommended; CMEK/CSEK encryption; VPC Service Controls perimeter
- **BigQuery**: Dataset-level, table-level, column-level (policy tags), and row-level security; always encrypted at rest and in transit
- **Sensitive Data Protection (DLP)**: Use to scan staging data for PII before promotion; tokenize sensitive fields during the bronze-to-silver transformation
- **Data Residency**: Choose regional GCS buckets and BigQuery datasets to comply with data sovereignty requirements
- **Audit Logging**: Enable Cloud Audit Logs for all data access to staging buckets and datasets
- **Dataplex Security**: Lake-level IAM policies propagate automatically to all managed resources within the lake

---

## Operational Excellence & Reliability

- **Idempotent loading**: Use WRITE_TRUNCATE or partition-level overwrite to make staging loads repeatable
- **Exponential backoff**: BigQuery client libraries include built-in retry with exponential backoff for transient errors
- **Data validation gates**: Run Dataplex data quality scans between staging layers before promoting data
- **Monitoring**: Set up Cloud Monitoring alerts for failed load jobs and unexpected data volumes
- **Lineage tracking**: Enable Data Lineage API to automatically track data movement through BigQuery staging pipelines
- **Disaster recovery**: Use dual-region GCS buckets for critical landing zones; leverage BigQuery table snapshots for point-in-time recovery

---

## Best Practices

1. **Separate staging from serving**: Use distinct BigQuery datasets and GCS buckets for each layer (raw, curated, serving)
2. **Enforce schema on curated zones**: Use Dataplex curated zones to prevent schema drift in processed data
3. **Adopt medallion architecture**: Structure GCS paths and BigQuery datasets into bronze/silver/gold layers
4. **Use partitioned tables for staging**: BigQuery partition modifications have higher quotas than standard table operations
5. **Batch daily data into staging tables**: Gather a day's data in a temporary staging table, then load into the target partition in one job
6. **Implement data contracts**: Define expected schemas and quality rules at each staging boundary
7. **Automate lifecycle management**: Configure GCS lifecycle rules and BigQuery table expiration for staging data
8. **Version your raw data**: Use timestamped folders in GCS (e.g., `gs://raw/orders/2024-01-15T12:00:00/`) for full reprocessability
9. **Use Dataplex lakes and zones**: Formalize your staging architecture as logical constructs in Dataplex for governance and discoverability

---

## Alternatives & Comparison

| Feature | GCS + BigQuery Staging | Cloud Data Fusion | Dataflow | Dataproc (Spark) |
|---------|----------------------|-------------------|----------|-----------------|
| **Staging model** | Manual GCS/BQ datasets | Visual pipelines with staging | Programmatic beam pipelines | Spark DataFrames |
| **Best for** | SQL-centric ELT teams | No-code/low-code ETL | Streaming + batch at scale | Complex Spark workloads |
| **Cost** | Pay for storage + queries | Instance hours + storage | Per-vCPU/GB-hour | Cluster hours |
| **Learning curve** | Low (SQL) | Low (GUI) | High (Apache Beam) | High (Spark) |
| **Integration** | Native BigQuery | CDAP plugins | Apache Beam I/O | Hive Metastore, BigQuery connector |

### Comparison: Dataplex Raw Zone vs. Manual GCS Staging
- **Dataplex Raw Zone**: Automated discovery, metadata registration, security propagation, governance. Recommended for enterprise deployments.
- **Manual GCS Staging**: Full control, simpler setup, no Dataplex dependency. Suitable for small teams.

---

## Exam Tips & Pitfalls

1. **Know the medallion architecture terminology**: Bronze = raw/landing, Silver = curated/cleaned, Gold = refined/serving. GCP documentation uses both terminologies interchangeably.
2. **Dataplex zones map to staging layers**: Raw zones = bronze layer, Curated zones = silver/gold layers. Curated zones enforce columnar formats and schema conformance.
3. **BigQuery staging datasets are NOT the same as temporary tables**: Staging datasets persist until explicitly deleted; temporary tables auto-expire after 24 hours.
4. **Partition quotas are higher**: Partitioned tables allow 5,000 modifications/day vs. 1,500 for standard tables. Use partitioning for high-frequency staging loads.
5. **External tables vs. native tables**: External tables query GCS directly (no data movement) but have lower performance. Use for exploratory staging; load into native tables for production.
6. **ELT is the preferred pattern on GCP**: Load raw data into BigQuery first, then transform with SQL. This leverages BigQuery's processing power and simplifies architecture.
7. **Immutable raw layer is critical**: Never modify the bronze/raw layer. This enables full pipeline reprocessing and maintains data lineage.
8. **GCS batch loading into BigQuery is free**: Only query costs and storage costs apply. Streaming inserts have additional costs.
9. **Trick question: "Where should staging data land?"** -- For most GCP scenarios, the answer is GCS for raw data, BigQuery for structured staging.
10. **Dataplex discovery supports specific formats only**: Parquet, Avro, ORC, JSON (newline-delimited), CSV. No support for Iceberg or Delta Lake in Discovery.

---

## References

- [Knowledge Catalog Terminology (Lakes, Zones, Assets)](https://docs.cloud.google.com/dataplex/docs/terminology)
- [Add a Zone to a Lake](https://docs.cloud.google.com/dataplex/docs/add-zone)
- [Build a Data Mesh Quickstart](https://docs.cloud.google.com/dataplex/docs/build-a-data-mesh-quickstart)
- [Explore and Extract Data (Bronze Tier)](https://docs.cloud.google.com/dataproc/docs/guides/explore-data)
- [BigQuery: Optimize Load Jobs](https://docs.cloud.google.com/bigquery/docs/optimize-load-jobs)
- [BigQuery: Temporary Tables in Multi-Statement Queries](https://docs.cloud.google.com/bigquery/docs/multi-statement-queries)
- [BigQuery: Continuous Integration of Data](https://docs.cloud.google.com/bigquery/docs/continuous-integration-of-data-in-bigquery)
- [Datastream Best Practices for Streaming to BigQuery](https://docs.cloud.google.com/datastream/docs/best-practices-stream-data)
- [Landing Zone Design for Google Cloud](https://docs.cloud.google.com/architecture/landing-zones)
- [Analytics Hybrid and Multicloud Pattern](https://docs.cloud.google.com/architecture/hybrid-multicloud-patterns-and-practices/analytics-hybrid-multicloud-pattern)
- [Landing Zone Security Decisions](https://docs.cloud.google.com/architecture/landing-zones/decide-security)
