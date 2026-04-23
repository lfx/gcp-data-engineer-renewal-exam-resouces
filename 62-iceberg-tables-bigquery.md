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
