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
