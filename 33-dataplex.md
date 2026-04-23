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
