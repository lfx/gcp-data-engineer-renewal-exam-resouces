# Data Discovery on Google Cloud Platform

## Executive Summary

Data discovery on GCP is the automated process of scanning connected data sources to identify data assets, extract technical metadata (schemas, descriptions, locations), and register them in a searchable catalog. The primary service is **Dataplex Knowledge Catalog Discovery**, which scans Cloud Storage buckets, BigQuery datasets, and other GCP data sources to detect tables, filesets, schemas, and partitions automatically. Discovery publishes metadata to BigQuery (as external tables), Dataproc Metastore (as Hive tables), and Knowledge Catalog (as searchable entries). GCP also supports **BigQuery automatic discovery** (standalone discovery) for Cloud Storage data not attached to a Dataplex lake. The discovery process is the foundation for data cataloging, profiling, and governance, making data automatically available for search, analysis, and governance workflows.

---

## Architecture

### Dataplex Knowledge Catalog Discovery

For each asset with Discovery enabled, Knowledge Catalog performs:

1. **Scans data** associated with the asset
2. **Groups structured/semi-structured files** into tables based on format and schema compatibility
3. **Collects technical metadata**: table name, schema, partition definitions
4. **Detects unstructured data**: Automatically registers groups of files sharing media type as filesets (e.g., GIFs in one fileset, JPEGs in another)
5. **Publishes metadata** to:
   - **BigQuery**: As external tables in a zone-specific dataset
   - **Dataproc Metastore**: As Hive-style tables
   - **Knowledge Catalog**: As searchable entries

### Discovery Flow

```
Cloud Storage Bucket
  |
  v
Dataplex Discovery Scan
  |
  +--> Detect file format (Parquet, Avro, ORC, JSON, CSV)
  +--> Group files into tables/filesets
  +--> Extract schema and partition definitions
  |
  v
Publish Metadata
  +--> BigQuery (external tables in zone dataset)
  +--> Dataproc Metastore (Hive tables)
  +--> Knowledge Catalog (searchable entries)
```

### Supported Data Formats

| Format | Compression | Notes |
|--------|-------------|-------|
| **Parquet** | gzip, lz4, Snappy, lzo (internal) | Most common for analytics |
| **Avro** | Snappy (internal) | Good for schema evolution |
| **ORC** | Snappy, lzo (internal) | Hive-optimized |
| **JSON** | gzip, bzip2 (external) | Newline-delimited format only |
| **CSV** | gzip, bzip2 (external) | No comment rows supported |

**Not supported**: Iceberg and Delta Lake table formats.

### BigQuery Automatic Discovery (Standalone)

For Cloud Storage data not attached to a Dataplex lake:
- Extracts and catalogs Cloud Storage data directly
- Recommended for cataloging Cloud Storage buckets independently
- Publishes results to Knowledge Catalog as entries

### AlloyDB / Spanner / Other Source Discovery

Knowledge Catalog supports near real-time metadata discovery for:
- **AlloyDB**: Cluster, instance, database, schema, table, and view metadata. Enabled by default on new clusters (after Feb 2026). Supports keyword and natural language (AI-powered) search.
- **Spanner**: Instances, databases, tables. GA since December 2023.
- **Vertex AI**: Feature groups, features. Preview since March 2024.

### Search Capabilities

| Search Type | Description | Example |
|-------------|-------------|---------|
| **Keyword search** | Specific keywords, filters, defined syntax | `system=AlloyDB AND type=Database` |
| **Natural language search** (Preview) | AI-powered semantic queries | "List all AlloyDB tables related to sales" |
| **Knowledge Catalog filters** | Lake, zone, entry type, aspect type | Filter by zone name, data source |

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Dataplex Discovery vs. BigQuery automatic discovery** | Dataplex Discovery (lake-attached) | BigQuery automatic discovery (standalone) | Dataplex Discovery publishes to BQ + Metastore + Catalog; Standalone is simpler for Cloud Storage-only use cases |
| **Auto-discovery vs. manual registration** | Let Discovery scan and register | Manually create tables via API | Auto-discovery scales better; Manual gives full control over table names, schemas, and partition definitions |
| **Discovery on vs. off** | Enable Discovery on assets | Disable Discovery, register manually | Auto-discovery reduces toil but may create overly granular tables if data formats are mixed |
| **Zone-level vs. asset-level configuration** | Configure Discovery at zone level | Configure at individual asset level | Zone-level is simpler to manage; Asset-level allows per-bucket include/exclude patterns |
| **Schema override vs. auto-detection** | Let Discovery infer schema | Override schema via metadata API | Auto-detection handles most cases; Override needed when inference is incorrect (set `userManaged: true`) |

---

## Pricing & Cost Optimization

### Cost Components

| Component | Pricing |
|-----------|---------|
| **Dataplex Discovery scans** | Included with Dataplex (no additional charge for discovery itself) |
| **External tables in BigQuery** | Query costs when reading data (on-demand or reserved) |
| **Cloud Storage operations** | READ operations for scanning objects |
| **Dataproc Metastore** | Instance costs for metastore service |
| **Knowledge Catalog metadata storage** | Charged per metadata volume |

### Optimization Strategies

1. **Use exclude patterns**: Exclude directories/files that don't need discovery (e.g., temp files, logs)
2. **Limit discovery to production buckets**: Don't enable discovery on development/test buckets
3. **Use BigQuery automatic discovery** for simple Cloud Storage cataloging instead of full Dataplex lakes
4. **Consolidate file formats**: Avoid mixing formats within the same directory to prevent excessive table splitting
5. **Control metastore costs**: Only enable Dataproc Metastore if you need Hive-compatible table access

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| **BigQuery tables per GCS bucket** | Maximum 1,000 per bucket |
| **Table format support** | Iceberg and Delta Lake NOT supported by Discovery |
| **CSV limitations** | Comment rows not supported |
| **JSON format** | Only newline-delimited JSON (NDJSON) supported |
| **Discovery scope** | Applies per-asset (each GCS bucket or BQ dataset attached as an asset) |
| **Schema incompatibilities** | Mixed schemas in same directory cause table splitting (more granular than expected) |
| **Format mixing** | Mixed file formats in same directory cause table splitting |
| **Ingestion to Data Catalog** | Deprecated -- entity ingestion into Data Catalog stops September 30, 2025 |
| **Files excluded by default** | `_SUCCESS`, `_started`, `_committed`, `_metadata`, files starting with `README`, directories starting with `.` |

### Auto-excluded Files and Directories
- `_SUCCESS`, `_started`, `_committed`
- `_metadata`, `_METADATA`, `_Metadata`
- `_common_metadata`, `_COMMON_METADATA`
- Files starting with `README` or `readme`
- Directories starting with `base_`, `delta_`, `delete_delta_`, `bucket_` (followed by number)
- Directories starting with `.`

---

## Security & Compliance

- **IAM for Discovery**: Requires `Dataplex Administrator` role (`roles/dataplex.admin`) or equivalent permissions to configure discovery
- **Lake-level security propagation**: Security policies set at the lake level automatically propagate to all managed resources including discovered tables
- **VPC Service Controls**: Discovery operates within VPC-SC perimeters
- **Data access**: Discovery scans data to extract metadata but does not move or copy data content
- **External table security**: Discovered external tables inherit BigQuery dataset-level permissions; upgrade to BigLake tables for column-level and row-level security
- **Metadata access control**: Discovered entries in Knowledge Catalog follow entry group IAM policies

---

## Operational Excellence & Reliability

### Handling Discovery Issues

1. **Incorrect schema inference**: Override via metadata API with `userManaged: true` to prevent overwrite in subsequent scans
2. **Too-granular table grouping**: Fix format or schema differences in expected table root path, or use exclude patterns
3. **Custom table names**: Set via metadata API
4. **Manual table registration**: Create tables via metadata API while keeping Discovery enabled for schema/partition updates

### Discovery Configuration

- **Include/exclude patterns**: Specify at zone or asset level to control which files are scanned
- **Zone-level defaults**: Configure default discovery settings that apply to all assets in a zone
- **Asset-level overrides**: Override zone defaults for specific assets

### Monitoring

- **Discovery status**: Check Discovery scan status via Dataplex console or API
- **Metadata freshness**: Monitor when metadata was last updated
- **Search verification**: Use Knowledge Catalog Search to verify discovered assets appear correctly

---

## Best Practices

1. **Enable Discovery on production data zones**: Automatically register all production data assets for searchability
2. **Use consistent file formats within directories**: Avoid mixing Avro, Parquet, and CSV in the same directory to prevent table splitting
3. **Use Hive-style partitioning**: Structure directories as `key=value` for optimal partition discovery
4. **Set exclude patterns for temp files**: Exclude staging files, work-in-progress, and temporary outputs from discovery
5. **Upgrade external tables to BigLake**: After discovery creates external tables, upgrade to BigLake for fine-grained access control
6. **Use BigQuery automatic discovery for standalone GCS**: When you don't need full Dataplex lake management, use standalone discovery
7. **Enrich discovered metadata with aspects**: After discovery registers entries, attach business metadata via aspect types
8. **Monitor schema drift**: Use curated zones to detect when new data doesn't conform to expected schemas
9. **Combine Discovery with business glossary**: Link discovered technical assets to business terms for semantic searchability
10. **Override incorrect schemas immediately**: When Discovery infers wrong schemas, set `userManaged: true` to prevent re-inference

---

## Alternatives & Comparison

| Feature | Dataplex Discovery | BigQuery Automatic Discovery | Manual Registration | Apache Hive Metastore |
|---------|-------------------|----------------------------|--------------------|-----------------------|
| **Scope** | GCS + BQ in Dataplex lakes | GCS (standalone) | Any source | Hive-compatible data |
| **Automation** | Fully automated | Fully automated | Manual API calls | DDL statements |
| **Schema inference** | Automatic | Automatic | User-provided | User-provided |
| **Output** | BQ + Metastore + Catalog | Knowledge Catalog entries | Depends on target | Metastore only |
| **File format support** | Parquet, Avro, ORC, JSON, CSV | Similar | Any | Parquet, Avro, ORC, CSV |
| **Governance** | Integrated with Dataplex | Basic | Depends | Separate |
| **Best for** | Enterprise data lakes | Simple GCS cataloging | Custom sources | Spark/Hive workloads |

### AlloyDB / Spanner Discovery vs. Custom Cataloging
- **Built-in discovery**: Near real-time, no custom code, automatic schema sync. Available for AlloyDB, Spanner, Vertex AI.
- **Custom cataloging**: Required for non-GCP sources. Use Knowledge Catalog API to create custom entries with governed entry types.

---

## Exam Tips & Pitfalls

1. **Discovery is about metadata extraction, not data movement**: Discovery scans data to extract metadata (schema, partitions) but does NOT move or copy the data itself.
2. **Two types of discovery**: Dataplex Discovery (lake-attached, publishes to BQ + Metastore + Catalog) vs. BigQuery automatic discovery (standalone, GCS only, publishes to Catalog).
3. **Iceberg/Delta Lake NOT supported**: If a question mentions Iceberg or Delta Lake format discovery, the answer is NOT Dataplex Discovery. Consider Iceberg-specific tools.
4. **1,000 table limit per bucket**: Knowledge Catalog Discovery supports up to 1,000 BigQuery tables per Cloud Storage bucket.
5. **Discovery creates external tables, NOT native tables**: Discovered GCS data appears as external tables in BigQuery. For better performance, load into native tables or upgrade to BigLake.
6. **`userManaged: true` prevents schema overwrite**: If you manually correct a schema, set this flag to prevent the next Discovery scan from overwriting your corrections.
7. **Data Catalog ingestion is deprecated**: Entity ingestion into Data Catalog from Discovery stops September 2025. External tables in BigQuery continue to work via Knowledge Catalog.
8. **Natural language search is Preview**: AI-powered semantic search is available but in Preview. Keyword search with filters is GA.
9. **Zone configuration vs. asset configuration**: Discovery can be configured at both levels. Asset-level overrides zone-level settings.
10. **Format mixing causes table splitting**: If a question describes tables being split into too many small tables, the answer is likely mixed file formats or schema incompatibilities in the same directory.

---

## References

- [Discover Data (Knowledge Catalog Discovery)](https://docs.cloud.google.com/dataplex/docs/discover-data)
- [Knowledge Catalog Metadata Management](https://docs.cloud.google.com/dataplex/docs/metadata)
- [Discover and Catalog Cloud Storage Data (BigQuery Automatic Discovery)](https://docs.cloud.google.com/bigquery/docs/automatic-discovery)
- [AlloyDB Knowledge Catalog Integration](https://docs.cloud.google.com/alloydb/docs/knowledge-catalog-integration)
- [Search Syntax for Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/search-syntax)
- [Knowledge Catalog Terminology (Lakes, Zones, Assets)](https://docs.cloud.google.com/dataplex/docs/terminology)
- [Manage Aspects and Enrich Metadata](https://docs.cloud.google.com/dataplex/docs/enrich-entries-metadata)
- [Knowledge Catalog Deprecations](https://docs.cloud.google.com/dataplex/docs/deprecations)
- [BigLake Introduction](https://docs.cloud.google.com/bigquery/docs/biglake-intro)
- [Knowledge Catalog Best Practices](https://docs.cloud.google.com/dataplex/docs/best-practices)
