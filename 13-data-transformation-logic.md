# 13. Defining Data Transformation Logic

## Executive Summary

Data transformation logic on GCP encompasses the tools, languages, and patterns used to convert raw data into analytics-ready formats. GCP offers multiple transformation engines -- SQL-based (BigQuery, Dataform), Python-based (BigQuery notebooks, Cloud Data Fusion), and Spark-based (Dataproc, Dataproc Serverless) -- each suited to different complexity levels, team skills, and latency requirements. The exam expects you to know when to choose each engine, how ELT vs ETL patterns apply, and how Dataform brings version control and testing to SQL transformations.

---

## Architecture

### Transformation Approaches

| Approach | Description | When to Use |
|----------|-------------|-------------|
| **ELT** (Extract-Load-Transform) | Load raw data into BigQuery first, then transform using SQL/Dataform | When BigQuery's compute can handle transformations; simpler pipelines |
| **ETL** (Extract-Transform-Load) | Transform data before loading into BigQuery | When you need to reduce data volume before loading; complex transformations |
| **Streaming transforms** | Transform data in-flight using Dataflow or BigQuery continuous queries | Real-time analytics, CDC pipelines |

### Transformation Engines

1. **BigQuery SQL / DML** -- Direct SQL transformations using INSERT, UPDATE, DELETE, MERGE statements in BigQuery. Supports scheduled queries for recurring transforms.

2. **Dataform (SQLX)** -- Declarative SQL framework extending SQL with SQLX and JavaScript. Manages dependencies, version control via Git, automated data quality testing (assertions), and documentation. Powers BigQuery pipelines.

3. **BigQuery Pipelines** -- Visual data transformation in BigQuery Studio. Powered by Dataform under the hood. Good for less-technical users.

4. **BigQuery Continuous Queries** -- SQL statements that run continuously for real-time transformation. Output to BigQuery tables, Pub/Sub topics, or Bigtable.

5. **BigQuery Materialized Views** -- Precomputed views that cache query results. Auto-refresh when base tables change. BigQuery intelligently uses MVs even when querying base tables.

6. **Dataflow (Apache Beam)** -- For complex ETL with Python/Java/Go. Best for streaming transforms and when the same transform logic must work in both batch and streaming.

7. **Dataproc / Dataproc Serverless (Spark)** -- PySpark, Spark SQL, SparkR for large-scale distributed transformations. Use when you have existing Spark workloads or need Spark ecosystem libraries.

8. **Cloud Data Fusion** -- Visual drag-and-drop ETL/ELT tool built on CDAP with Spark execution engine. Includes Transformation Pushdown to BigQuery for supported stages.

### Dataform Workflow Architecture

```
Git Repository (GitHub/GitLab/Bitbucket)
    |
    v
Dataform Repository --> Development Workspaces
    |
    v
SQL Workflow (DAG): source declarations --> tables --> views --> assertions
    |
    v
Release Configuration --> Workflow Configuration (scheduled execution)
    |
    v
BigQuery (tables, views, materialized views)
```

---

## Tradeoffs

| Engine | Strengths | Weaknesses |
|--------|-----------|------------|
| **BigQuery SQL** | No infra to manage, scales automatically, familiar SQL | Limited to SQL expressiveness, no streaming (except continuous queries) |
| **Dataform** | Version control, testing, dependency management, free | BigQuery-only, learning curve for SQLX |
| **Dataflow** | Unified batch/streaming, exactly-once semantics, autoscaling | Higher complexity, requires Beam SDK knowledge |
| **Dataproc Spark** | Mature ecosystem, ML libraries, existing Spark migrations | Cluster management overhead (unless serverless), higher cost for small jobs |
| **Cloud Data Fusion** | Visual GUI, 150+ connectors, code-free | Higher cost, overhead for simple pipelines |

### SQL vs Python vs Spark Decision Matrix

| Factor | SQL (BigQuery/Dataform) | Python (Dataflow/Notebooks) | Spark (Dataproc) |
|--------|------------------------|----------------------------|-------------------|
| **Team skills** | Data analysts, SQL developers | Data engineers, ML engineers | Spark developers, migrations |
| **Complexity** | Low-medium | Medium-high | Medium-high |
| **Data volume** | Any (BigQuery scales) | Any (Dataflow autoscales) | Large-scale batch |
| **Streaming** | Continuous queries (preview) | Dataflow streaming | Spark Structured Streaming |
| **Testing** | Dataform assertions | Unit tests, integration tests | Spark test frameworks |
| **Version control** | Dataform Git integration | Standard Git | Standard Git |

---

## Pricing & Cost Optimization

| Service | Pricing Model | Cost Optimization Tips |
|---------|---------------|----------------------|
| **BigQuery** | On-demand ($7.50/TB scanned) or slots (flat-rate) | Use partitioning, clustering; SELECT only needed columns; use materialized views |
| **Dataform** | Free (included with BigQuery) | Optimize underlying BigQuery queries |
| **Dataflow** | Per vCPU-hour, GB-memory-hour, shuffled data | Use Dataflow Prime for autoscaling; batch vs streaming pricing differs |
| **Dataproc** | Per VM-hour + Dataproc premium (~$0.01/vCPU-hr) | Use preemptible/spot VMs; autoscaling; Dataproc Serverless for intermittent jobs |
| **Dataproc Serverless** | Per DCU-hour + shuffle storage | No idle costs; good for intermittent workloads |
| **Cloud Data Fusion** | Per instance-hour (Basic, Enterprise, Developer) | Use Developer edition for development; shut down when not in use |

---

## Limitations & Quotas

- **BigQuery DML**: Concurrent DML limit per table; MERGE limited to 100 target table partitions modified
- **Dataform**: Max 1000 actions per workflow invocation; requires BigQuery as the only warehouse
- **Dataflow**: Max 25 concurrent streaming jobs per project (default); max 1000 job graph operations
- **Dataproc Serverless**: Max 12,000 concurrent executor cores per project region
- **Materialized Views**: Limited SQL subset (no JOINs in some cases, no UDFs); max 20 MVs per table
- **Continuous Queries**: Preview feature; limited to INSERT into BigQuery or EXPORT to Pub/Sub/Bigtable

---

## Security & Compliance

- **IAM Controls**: Fine-grained roles for each service (BigQuery Data Editor, Dataform Admin, Dataflow Worker, Dataproc Editor)
- **VPC Service Controls**: Supported by BigQuery, Dataflow, Dataproc, Cloud Data Fusion
- **CMEK**: Customer-managed encryption keys supported across all transformation services
- **Data Residency**: BigQuery regional datasets enforce data location; Dataflow and Dataproc run in specified regions
- **Column-Level Security**: BigQuery policy tags restrict access to sensitive columns during transformations
- **Row-Level Security**: BigQuery row-level access policies filter data for specific users/groups
- **Audit Logging**: Cloud Audit Logs track all transformation operations

---

## Operational Excellence & Reliability

- **Dataform**: Use release configurations for production deployments; workflow configurations for scheduling; assertions for data quality gates
- **BigQuery Scheduled Queries**: Built-in retry, email notifications, transfer run history
- **Dataflow**: Drain mode for graceful streaming job updates; snapshot for job state preservation
- **Dataproc**: Autoscaling policies, graceful decommission for worker nodes
- **Monitoring**: Cloud Monitoring dashboards for all services; BigQuery INFORMATION_SCHEMA for query history and slot usage
- **Idempotency**: Use MERGE instead of INSERT to make transformations idempotent; Dataform handles CREATE OR REPLACE automatically

---

## Best Practices

1. **Choose ELT when possible** -- Let BigQuery handle transformations to reduce pipeline complexity and leverage its compute power
2. **Use Dataform for SQL transformation pipelines** -- Version control, testing, documentation, and dependency management in one place
3. **Design incremental transformations** -- Use Dataform incremental tables or BigQuery MERGE to process only new/changed data
4. **Test transformations with assertions** -- Dataform assertions (uniqueness, not-null, custom SQL) catch data quality issues before downstream consumption
5. **Avoid training-serving skew** -- For ML pipelines, use the same transformation engine (e.g., Dataflow + TFT) for both training and serving
6. **Partition and cluster target tables** -- Reduces cost and improves performance for both transformations and downstream queries
7. **Use materialized views for repeated aggregations** -- Auto-refresh, smart rewriting, and BigQuery uses them transparently
8. **Document transformations** -- Dataform supports column-level and table-level descriptions within the code

---

## Alternatives & Comparison

| Scenario | Recommended Engine | Alternative |
|----------|-------------------|-------------|
| SQL-only transformations in BigQuery | Dataform | BigQuery Scheduled Queries, BigQuery Pipelines |
| Complex streaming ETL | Dataflow | Spark Structured Streaming on Dataproc |
| Spark migration from on-prem | Dataproc / Dataproc Serverless | Dataflow (requires rewrite) |
| Visual ETL for citizen data engineers | Cloud Data Fusion | BigQuery Pipelines, Dataflow Job Builder |
| ML preprocessing avoiding training-serving skew | Dataflow + TFT | BigQuery ML TRANSFORM |
| Real-time data transformation | Dataflow Streaming | BigQuery Continuous Queries (preview) |

---

## Exam Tips & Pitfalls

1. **Dataform is free** -- It is included with BigQuery at no additional cost. Exam may test this.
2. **Dataform vs Scheduled Queries** -- Dataform for complex multi-step SQL workflows with dependencies; Scheduled Queries for simple recurring queries.
3. **Cloud Data Fusion Transformation Pushdown** -- Know that Data Fusion can push transformations to BigQuery instead of running them in Spark, reducing data movement overhead.
4. **ELT vs ETL on the exam** -- ELT is preferred when BigQuery is the target warehouse. ETL is preferred when data needs transformation before reaching BigQuery (e.g., PII masking, format conversion).
5. **Materialized Views are NOT the same as tables** -- They have SQL restrictions but auto-refresh and are used transparently by the query optimizer.
6. **Continuous Queries are Preview** -- The exam may reference them but they are not GA. Know they exist for real-time BigQuery transforms.
7. **Dataform uses SQLX, not plain SQL** -- It extends SQL with JavaScript and dependency management. Know the `ref()` function for dependency declaration.
8. **Training-serving skew** -- BigQuery SQL transforms during training can cause skew if different tools are used at serving time. Dataflow + TFT avoids this.
9. **Spark on GCP** -- Know the difference between Dataproc (cluster-based), Dataproc Serverless (serverless batch), and the BigQuery Spark connector.

---

## References

- [Introduction to Data Transformations in BigQuery](https://docs.cloud.google.com/bigquery/docs/transform-intro)
- [Loading and Transforming Data in BigQuery](https://docs.cloud.google.com/bigquery/docs/load-transform-export-intro)
- [Dataform Overview](https://docs.cloud.google.com/dataform/docs/overview)
- [Dataform SQL Workflows](https://docs.cloud.google.com/dataform/docs/sql-workflows)
- [Dataform Quickstart](https://docs.cloud.google.com/dataform/docs/quickstart-create-workflow)
- [BigQuery Continuous Queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction)
- [BigQuery Materialized Views](https://docs.cloud.google.com/bigquery/docs/materialized-views-intro)
- [Cloud Data Fusion Transformation Pushdown](https://docs.cloud.google.com/data-fusion/docs/concepts/transformation-pushdown)
- [Data Preprocessing for ML](https://www.tensorflow.org/tfx/guide/tft_bestpractices)
- [Orchestrating BigQuery Workloads](https://docs.cloud.google.com/bigquery/docs/orchestrate-workloads)
- [Dataflow Overview](https://docs.cloud.google.com/dataflow/docs/overview)
- [Dataproc Serverless Overview](https://docs.cloud.google.com/dataproc-serverless/docs/overview)
