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
