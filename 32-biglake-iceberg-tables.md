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
