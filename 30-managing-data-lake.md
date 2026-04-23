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
