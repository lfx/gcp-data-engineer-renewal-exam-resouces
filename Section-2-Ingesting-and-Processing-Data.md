# Section 2: Ingesting and Processing the Data (~10%)

---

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

---

# 14. Orchestration Logic

## Executive Summary

Orchestration logic defines how data pipeline tasks are sequenced, scheduled, and coordinated. On GCP, the primary orchestration tools are Cloud Composer (managed Apache Airflow), Workflows (serverless), and Cloud Scheduler (cron). The exam focuses on understanding DAG design, dependency management, scheduling patterns (event-driven vs time-driven), retry logic, and idempotency. Choosing the right orchestrator depends on pipeline complexity, latency requirements, and whether you need data-processing-specific features like backfills.

---

## Architecture

### GCP Orchestration Landscape

```
                    +-----------------------+
                    |   Cloud Scheduler     |  (cron-based triggers)
                    +-----------+-----------+
                                |
              +-----------------+-----------------+
              |                                   |
   +----------v-----------+          +------------v-----------+
   |   Cloud Composer      |          |     Workflows          |
   |   (Managed Airflow)   |          |  (Serverless YAML/JSON)|
   +----------+------------+          +------------+-----------+
              |                                    |
    +---------+---------+              +-----------+-----------+
    |   150+ Operators  |              |   Connectors + HTTP   |
    |   - BigQuery      |              |   - BigQuery          |
    |   - Dataflow      |              |   - Dataflow          |
    |   - Dataproc      |              |   - Cloud Run         |
    |   - Cloud Storage |              |   - Cloud Functions   |
    +-------------------+              +-----------------------+
```

### DAG (Directed Acyclic Graph) Fundamentals

A DAG defines:
- **Tasks**: Individual units of work (operators in Airflow, steps in Workflows)
- **Dependencies**: Directed edges that define execution order
- **No cycles**: Execution flows forward only -- no circular dependencies
- **Parallelism**: Independent tasks execute concurrently

### Scheduling Patterns

| Pattern | Description | GCP Tools |
|---------|-------------|-----------|
| **Time-driven (cron)** | Execute on a fixed schedule | Cloud Scheduler, Composer schedule_interval, Dataform workflow configs |
| **Event-driven** | Execute in response to events | Eventarc, Pub/Sub triggers, Cloud Functions, Workflows Eventarc triggers |
| **Sensor-based** | Poll for a condition, then execute | Airflow Sensors, Workflows polling/callbacks |
| **Hybrid** | Scheduled with event-based sub-pipelines | Composer + Pub/Sub Sensors, Cloud Scheduler + Workflows |

### Dependency Patterns in Airflow

```python
# Sequential
task_a >> task_b >> task_c

# Parallel fan-out
task_a >> [task_b, task_c, task_d]

# Fan-in (join)
[task_b, task_c, task_d] >> task_e

# Conditional branching
branch = BranchPythonOperator(task_id='branch', python_callable=decide)
branch >> [task_success, task_failure]

# Cross-DAG dependencies
ExternalTaskSensor(external_dag_id='upstream_dag', external_task_id='final_task')
```

---

## Tradeoffs

### Orchestrator Comparison

| Feature | Cloud Composer | Workflows | Cloud Scheduler |
|---------|---------------|-----------|-----------------|
| **Syntax** | Python (DAGs) | YAML/JSON | Cron expression |
| **State model** | Declarative DAG with dependency resolution | Imperative flow control | Stateless trigger |
| **Latency** | Seconds between tasks | Milliseconds between steps | N/A (trigger only) |
| **Scaling** | Provisioned (auto-scaling workers) | Serverless (scales to zero) | Serverless |
| **Cost model** | Per provisioned capacity | Per step executed | Per job/month |
| **Data features** | Backfills, re-runs, XCom | None | None |
| **Connectors** | 150+ Airflow operators for GCP | HTTP + GCP connectors | Pub/Sub, HTTP targets |
| **Best for** | Complex ETL/ELT, data pipelines | Microservice orchestration, simple chains | Simple scheduling triggers |
| **Variable passing** | XCom (48 KB limit) | Variables (512 KB limit) | Message body only |

### Event-driven vs Time-driven

| Consideration | Event-driven | Time-driven |
|---------------|-------------|-------------|
| **Latency** | Low (near real-time) | Depends on schedule granularity |
| **Resource usage** | On-demand only | May run even when no data exists |
| **Complexity** | Higher (event routing, dedup) | Lower (simple cron) |
| **Backfill support** | Difficult | Native in Airflow |
| **Idempotency** | Critical (events may be duplicated) | Important but simpler |
| **Cost** | Pay per execution | Predictable fixed cost |

---

## Pricing & Cost Optimization

| Service | Pricing Model | Key Cost Drivers |
|---------|---------------|-----------------|
| **Cloud Composer 2** | Compute (GKE Autopilot), DB, web server, environment fee | Worker count, scheduler count, environment size |
| **Cloud Composer 3** | Compute (managed cluster), DB, environment fee | Worker count, scheduler count, environment size |
| **Workflows** | $0.01 per 1,000 internal steps; $0.025 per 1,000 external HTTP calls | Step count, HTTP calls |
| **Cloud Scheduler** | 3 free jobs/account; $0.10/job/month after | Number of jobs |
| **Eventarc** | Free for routing; underlying Pub/Sub charges | Message volume |

### Cost Optimization Tips

- **Right-size Composer environments** -- Start with the smallest environment size and scale up based on monitoring
- **Use Workflows for simple orchestration** -- Scales to zero; no cost when idle
- **Use deferrable operators in Composer** -- Triggerers free up worker slots while waiting for external tasks
- **Minimize Composer worker count** -- Use min-workers=1 for development environments
- **Schedule during off-peak hours** -- Reduce contention for BigQuery/Dataflow resources

---

## Limitations & Quotas

### Cloud Composer
- Max 300 DAGs per environment (recommended)
- Max 100 workers per environment
- Max 10 schedulers per environment
- Max 10 triggerers per environment
- XCom size limit: 48 KB per message
- DAG parsing timeout: configurable but impacts scheduler performance

### Workflows
- Max 100,000 steps per execution
- Max 512 KB per variable
- Max 20 concurrent parallel branches/iterations
- Max 10 branches per parallel step
- Max 2 levels of nested parallel steps
- Max call stack depth: 20
- Execution duration: up to 1 year
- Max 50 assignments per step

### Cloud Scheduler
- Max 500 jobs per project
- Minimum granularity: 1 minute
- Max message body: 10 MB (Pub/Sub), 1 MB (HTTP)

---

## Security & Compliance

- **IAM**: Composer uses environment-level IAM; Workflows uses workflow-level IAM; service accounts for execution
- **VPC Service Controls**: Both Composer and Workflows support VPC-SC perimeters
- **Private IP**: Composer 2 uses Private Service Connect; Composer 3 supports switching between public and private IP
- **CMEK**: Supported in Composer 2, Composer 3, and Workflows
- **Workload Identity**: Composer 2/3 use Workload Identity Federation for GKE; pods authenticate as GCP service accounts
- **Secret Management**: Use Secret Manager with Airflow Secrets Backend; Workflows can call Secret Manager API
- **Network Isolation**: Composer environments can run in private GKE clusters; Workflows can invoke private endpoints via Service Directory
- **Audit Logging**: All orchestration operations logged via Cloud Audit Logs

---

## Operational Excellence & Reliability

### Retry Logic

**Cloud Composer (Airflow)**:
```python
default_args = {
    'retries': 3,
    'retry_delay': timedelta(minutes=5),
    'retry_exponential_backoff': True,
    'max_retry_delay': timedelta(hours=1),
}
```

**Workflows**:
```yaml
- step:
    try:
      call: http.get
      args:
        url: https://example.com
    retry:
      predicate: ${http.default_retry_predicate}
      max_retries: 5
      backoff:
        initial_delay: 1
        max_delay: 60
        multiplier: 2
```

### Idempotency Patterns

1. **Use MERGE instead of INSERT** -- Prevents duplicate rows on re-execution
2. **Partition overwrite** -- Write to date-partitioned tables using `WRITE_TRUNCATE` for the partition
3. **Unique execution IDs** -- Pass DAG run ID / execution ID to downstream tasks for deduplication
4. **Check-before-write** -- Verify if output already exists before executing
5. **Exactly-once processing** -- Dataflow provides exactly-once semantics; use it for critical transforms

### High Availability

- **Composer**: Highly resilient mode (2 schedulers, 2+ workers, 2 web servers across zones; HA Cloud SQL)
- **Workflows**: Inherently HA (serverless, multi-zone)
- **Cloud Scheduler**: Managed, HA

### Monitoring

- Composer: Airflow UI, Cloud Monitoring metrics (DAG run count, duration, task queue length, worker count)
- Workflows: Execution logs, Cloud Monitoring metrics, execution history in console
- Cloud Scheduler: Job execution status, Cloud Logging

---

## Best Practices

1. **Design DAGs to be idempotent** -- Every task should produce the same result regardless of how many times it runs
2. **Keep DAGs lightweight** -- Move heavy logic to external services (BigQuery, Dataflow); DAGs should orchestrate, not process
3. **Use deferrable operators** -- In Composer 2/3, deferrable operators use triggerers to wait asynchronously, freeing worker slots
4. **Avoid top-level Python code in DAGs** -- Heavy imports or computations at the module level slow down DAG parsing
5. **Use task groups for organization** -- Group related tasks visually in the Airflow UI
6. **Set meaningful SLAs** -- Airflow SLA miss alerts catch delayed pipelines
7. **Use Workflows for simple HTTP chains** -- Do not over-engineer with Composer for linear service-to-service calls
8. **Implement circuit breakers** -- Use Airflow sensors with timeout and poke_interval to avoid infinite waits
9. **Version control DAGs** -- Store DAGs in Git; deploy to GCS DAG bucket via CI/CD pipeline
10. **Use ExternalTaskSensor sparingly** -- Cross-DAG dependencies increase coupling; prefer Pub/Sub or database flags

---

## Alternatives & Comparison

| Use Case | Recommended | Alternative |
|----------|-------------|-------------|
| Complex data pipeline with 50+ tasks | Cloud Composer | Vertex AI Pipelines (if ML-focused) |
| Simple 3-step workflow (load, transform, export) | Workflows | Cloud Scheduler + Cloud Functions |
| Trigger pipeline on file upload to GCS | Eventarc + Workflows | Cloud Functions + Composer |
| ML pipeline orchestration | Vertex AI Pipelines | Cloud Composer |
| Hybrid cloud data pipeline | Cloud Composer (supports on-prem) | Workflows (HTTP only) |
| Scheduling a BigQuery query daily | Dataform / BigQuery Scheduled Query | Cloud Scheduler + BigQuery API |
| Microservice orchestration | Workflows | Cloud Composer (overkill) |

---

## Exam Tips & Pitfalls

1. **Composer is for complex data pipelines; Workflows is for service orchestration** -- This is the most critical distinction on the exam.
2. **Workflows scales to zero; Composer does not** -- If cost-efficiency for intermittent workloads is mentioned, prefer Workflows.
3. **Backfill support** -- Only Composer/Airflow supports native backfilling. If the question mentions re-processing historical data, Composer is the answer.
4. **XCom vs Workflows variables** -- XCom has a 48 KB limit; Workflows variables have a 512 KB limit. Neither is suitable for passing large datasets between tasks.
5. **Deferrable operators require triggerers** -- In Composer 2/3, you must have at least one triggerer instance to use deferrable operators.
6. **Composer 3 vs Composer 2** -- Composer 3 has a separate DAG processor component, CeleryKubernetes executor, simplified networking, and the cluster is NOT in your project (it is in a tenant project).
7. **Idempotency is always the right answer** -- When asked about retry strategies, the correct answer almost always involves making tasks idempotent.
8. **Event-driven does NOT mean real-time** -- Eventarc triggers Workflows but execution is asynchronous. Events are delivered at-least-once.
9. **Cloud Scheduler is a trigger, not an orchestrator** -- It starts things; it does not manage dependencies or monitor execution.
10. **Workflow executions can last up to 1 year** -- Workflows supports long-running processes with callbacks and polling.

---

## References

- [Choose Between Workflows and Cloud Composer](https://docs.cloud.google.com/workflows/docs/choose-orchestration)
- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [Workflows Best Practices](https://docs.cloud.google.com/workflows/docs/best-practice)
- [Cloud Composer Versioning Overview](https://docs.cloud.google.com/composer/docs/composer-versioning-overview)
- [Scaling Cloud Composer Environments](https://docs.cloud.google.com/composer/docs/composer-2/scale-environments)
- [Orchestrate BigQuery Workloads](https://docs.cloud.google.com/bigquery/docs/orchestrate-workloads)
- [Workflows Quotas and Limits](https://docs.cloud.google.com/workflows/quotas)
- [Cloud Composer Quotas](https://docs.cloud.google.com/composer/quotas)
- [Trigger Workflows with Eventarc](https://docs.cloud.google.com/workflows/docs/trigger-workflow-eventarc)
- [Dataproc Workflow Schedule Solutions](https://docs.cloud.google.com/dataproc/docs/concepts/workflows/workflow-schedule-solutions)
- [Pipeline Orchestration with Cloud Data Fusion](https://docs.cloud.google.com/data-fusion/docs/concepts/orchestrate-pipelines)

---

# 15. Transformations -- Processing Logic

## Executive Summary

Processing logic covers how data transformations are actually executed on GCP. The three main engines are Dataflow (Apache Beam), Dataproc (Apache Spark), and BigQuery SQL. Each engine has distinct processing models, strengths, and use cases. The exam expects you to understand Beam's PCollection/PTransform model, Spark's RDD/DataFrame model, BigQuery's SQL execution model, and critically, when to use batch vs streaming processing for each.

---

## Architecture

### Dataflow (Apache Beam) Processing Model

```
Pipeline
  |
  +--> Read (Source) --> PCollection (bounded or unbounded)
  |
  +--> PTransform (ParDo, GroupByKey, CoGroupByKey, Combine, Flatten, Partition)
  |         |
  |         +--> PCollection
  |
  +--> Write (Sink) --> External System (BigQuery, GCS, Pub/Sub, Bigtable)
```

**Core Concepts:**

| Concept | Description |
|---------|-------------|
| **Pipeline** | Encapsulates the entire series of computations |
| **PCollection** | Distributed multi-element dataset; bounded (batch) or unbounded (streaming) |
| **PTransform** | Processing operation: Map, Filter, GroupByKey, Combine, ParDo |
| **ParDo** | Core parallel processing operation; applies a DoFn to each element |
| **DoFn** | User-defined function applied by ParDo |
| **Window** | Groups unbounded PCollection elements by timestamp for aggregation |
| **Watermark** | System's notion of when all data in a window has arrived |
| **Trigger** | Determines when to emit aggregated results |
| **I/O Connectors** | Read from/write to external systems (BigQueryIO, PubSubIO, FileIO) |

### Dataproc (Spark) Processing Model

```
SparkSession
  |
  +--> Read (DataFrame/Dataset/RDD) from GCS, BigQuery, Hive, HDFS
  |
  +--> Transformations (map, filter, groupBy, join, window functions)
  |
  +--> Actions (write, collect, count)
  |
  +--> Write to GCS, BigQuery, Hive, Bigtable
```

**Execution Modes:**

| Mode | Description | GCP Service |
|------|-------------|-------------|
| **Cluster-based** | Dedicated VMs you provision and manage | Dataproc Clusters |
| **Serverless** | No cluster management; auto-provisioned | Dataproc Serverless |
| **Interactive** | Jupyter notebooks with Spark sessions | Dataproc Sessions, BigQuery Studio |

**Supported Workload Types (Serverless):**
- PySpark
- Spark SQL
- SparkR
- Spark (Java/Scala)

### BigQuery SQL Processing Model

```
SQL Query / DML Statement
  |
  +--> Query Plan (stages, steps)
  |
  +--> Distributed Execution (Dremel engine)
  |
  +--> Results (table, view, materialized view, export)
```

**Transformation Methods in BigQuery:**

| Method | Description | Frequency |
|--------|-------------|-----------|
| **DML (INSERT, UPDATE, DELETE, MERGE)** | Manipulate table data in-place | User-initiated or scheduled |
| **Materialized Views** | Precomputed cached query results | Auto-refresh or manual |
| **Continuous Queries** | SQL that runs continuously | Continuous (streaming) |
| **Dataform** | Declarative SQLX workflows | Scheduled |
| **Scheduled Queries** | Recurring SQL queries | Cron-based schedule |

---

## Tradeoffs

### Batch vs Streaming Processing

| Factor | Batch | Streaming |
|--------|-------|-----------|
| **Latency** | Minutes to hours | Seconds to minutes |
| **Data completeness** | Complete dataset available | Data arrives incrementally |
| **Complexity** | Lower | Higher (windowing, watermarks, late data) |
| **Cost** | Generally lower | Higher (continuous resources) |
| **Exactly-once** | Easier to achieve | Requires careful design (Dataflow provides this) |
| **Error handling** | Reprocess entire batch | Dead-letter queues, error sinks |
| **Use cases** | Daily reports, bulk ETL, ML training | Real-time dashboards, fraud detection, IoT |

### Engine Comparison for Processing Logic

| Aspect | Dataflow | Dataproc | BigQuery |
|--------|----------|----------|----------|
| **Programming model** | Apache Beam (Java, Python, Go) | Apache Spark (Python, Java, Scala, R, SQL) | SQL (GoogleSQL) |
| **Batch processing** | Excellent | Excellent | Excellent |
| **Streaming processing** | Excellent (native) | Good (Structured Streaming) | Preview (Continuous Queries) |
| **Exactly-once semantics** | Built-in | Requires careful configuration | N/A (DML is atomic) |
| **Auto-scaling** | Horizontal autoscaling, Dataflow Prime | Autoscaling policies, Serverless | Automatic (serverless) |
| **Shuffle** | Dataflow Shuffle service | Local disk or remote shuffle | Dremel (internal) |
| **ML integration** | TFT, MLTransform, RunInference | MLlib, Spark ML | BigQuery ML |
| **Schema evolution** | Manual handling | Spark schema evolution | BigQuery schema auto-detection |

---

## Pricing & Cost Optimization

### Dataflow

| Resource | Pricing |
|----------|---------|
| vCPU | ~$0.056/vCPU-hour (batch), ~$0.069/vCPU-hour (streaming) |
| Memory | ~$0.003557/GB-hour (batch), ~$0.004380/GB-hour (streaming) |
| Shuffle (batch) | ~$0.011/GB processed |
| Streaming Engine | ~$0.018/GB processed |

**Optimization:**
- Use Dataflow Prime for intelligent autoscaling and right-sizing
- Use FlexRS (Flexible Resource Scheduling) for batch jobs -- up to 40% discount using preemptible VMs
- Minimize data shuffle by designing pipelines with early filtering
- Use Dataflow templates for reusable jobs

### Dataproc

| Resource | Pricing |
|----------|---------|
| Dataproc premium | ~$0.01/vCPU-hour on top of Compute Engine |
| Serverless | Per DCU-hour + shuffle storage |
| Compute Engine VMs | Standard pricing + Spot/Preemptible discounts |

**Optimization:**
- Use Spot/Preemptible VMs for worker nodes (up to 80% discount)
- Use autoscaling policies to match cluster size to workload
- Use ephemeral clusters (create, run job, delete) for batch workloads
- Use Dataproc Serverless for intermittent jobs (no idle cost)
- Store data in GCS instead of HDFS for separation of storage and compute

### BigQuery

| Resource | Pricing |
|----------|---------|
| On-demand | $7.50/TB scanned |
| Editions (Standard) | Starting at $0.04/slot-hour |
| Editions (Enterprise) | Starting at $0.06/slot-hour |
| Storage | $0.02/GB-month (active), $0.01/GB-month (long-term) |

**Optimization:**
- Use partitioned and clustered tables
- Avoid SELECT * -- select only needed columns
- Use materialized views for repeated aggregations
- Use BI Engine for sub-second query acceleration

---

## Limitations & Quotas

### Dataflow
- Max 25 concurrent streaming jobs per project (adjustable)
- Max 1,000 job graph operations per pipeline
- Max 10,000 workers per job
- Streaming: max 4,000 keys per GroupByKey (hot key limit)
- FlexRS: not available for streaming jobs

### Dataproc
- Cluster: Max 2,000 worker nodes (standard); adjustable
- Serverless: Max 12,000 concurrent executor cores per project-region
- Autoscaling: Min evaluation interval of 2 minutes
- Max 250 Spark properties per batch

### BigQuery
- Max 2,000 concurrent API requests per project
- DML: Max 20 concurrent DML statements per table
- Streaming inserts: Max 500,000 rows/second per project
- Query: Max 6 hours execution time
- Max 1,500 table operations per table per day

---

## Security & Compliance

- **Dataflow**: VPC-SC, CMEK, Private IPs, Workload Identity; runs in customer VPC subnets
- **Dataproc**: VPC-SC, CMEK, Kerberos, Ranger, Private IPs, Shielded VMs; component gateway for web UIs
- **BigQuery**: VPC-SC, CMEK, column-level security, row-level security, authorized views, Data Masking
- **All services**: Cloud Audit Logs, IAM fine-grained roles, regional data residency

---

## Operational Excellence & Reliability

### Dataflow
- **Update streaming jobs**: Use `--update` flag with drain to gracefully transition between pipeline versions
- **Snapshots**: Save pipeline state for migration or recovery
- **Monitoring**: Dataflow monitoring UI, Cloud Monitoring metrics (system lag, backlog, throughput)
- **Dead-letter pattern**: Route failed records to a separate PCollection/table for investigation
- **Autoscaling**: Horizontal autoscaling based on backlog and throughput; Dataflow Prime for vertical autoscaling

### Dataproc
- **Graceful decommission**: Workers complete running tasks before removal during scale-down
- **Workflow Templates**: Define reusable multi-job workflows with dependency ordering
- **Persistent History Server**: View Spark UI for completed serverless batch jobs
- **Init actions**: Scripts that run on cluster creation for custom setup
- **Monitoring**: Spark UI via Component Gateway, Cloud Monitoring, Cloud Logging

### BigQuery
- **Query plan analysis**: Use INFORMATION_SCHEMA or query plan explanation to identify bottlenecks
- **Slot monitoring**: Track slot utilization to right-size reservations
- **Materialized view auto-refresh**: Views refresh automatically when base tables change
- **Time travel**: Query data as it existed up to 7 days ago for debugging

---

## Best Practices

1. **Choose Dataflow for unified batch/streaming** -- Same Apache Beam code works for both; avoids maintaining two codebases
2. **Choose Dataproc for Spark migrations** -- Lift-and-shift existing Spark/Hadoop workloads with minimal code changes
3. **Choose BigQuery SQL for pure SQL transformations** -- No infrastructure to manage; fastest path for SQL-fluent teams
4. **Implement dead-letter queues** -- Route unparseable/invalid records to a separate sink for investigation
5. **Design for exactly-once processing** -- Dataflow provides this natively; in Spark, use idempotent writes and checkpointing
6. **Use windowing for streaming aggregations** -- Fixed windows for regular intervals; sliding windows for moving averages; session windows for user activity
7. **Minimize data skew** -- Use Combine instead of GroupByKey when possible; use fanout patterns for hot keys in Dataflow
8. **Separate storage from compute** -- Use GCS as the data lake; run Dataproc/Dataflow against it. Do NOT store data in HDFS on Dataproc clusters.
9. **Template reusable pipelines** -- Dataflow templates (Classic and Flex) enable reuse without recompilation
10. **Use Dataflow Job Builder for no-code pipelines** -- Visual UI supports common sources, sinks, and transforms including SQL

---

## Alternatives & Comparison

| Scenario | Recommended | Why |
|----------|-------------|-----|
| Streaming from Pub/Sub to BigQuery with transforms | Dataflow | Native streaming, exactly-once, BigQueryIO connector |
| Batch Spark SQL migration from on-prem | Dataproc Serverless | Spark SQL compatibility, no cluster management |
| Daily SQL aggregation and reporting | BigQuery Scheduled Query / Dataform | Simplest, no infrastructure |
| ML feature engineering (batch + serving) | Dataflow + TFT | Avoids training-serving skew |
| Complex multi-step Spark ML pipeline | Dataproc | Full Spark MLlib ecosystem |
| Near-real-time data enrichment | Dataflow Streaming | Sub-second latency possible |
| Simple file format conversion (CSV to Parquet) | Dataflow template or Dataproc Serverless | Pre-built templates available |

---

## Exam Tips & Pitfalls

1. **Dataflow = Apache Beam, NOT custom Google tech** -- Beam is open-source; Dataflow is the managed runner. Know this distinction.
2. **PCollection is immutable** -- Every transform creates a new PCollection. You cannot modify a PCollection in place.
3. **GroupByKey is expensive** -- Use CombinePerKey when doing aggregations. GroupByKey materializes all values per key in memory.
4. **Watermarks and late data** -- In streaming, watermarks define when a window is considered "complete." Triggers and allowed lateness handle late data.
5. **Dataflow Shuffle Service** -- Offloads shuffle to a managed service, reducing worker resource consumption. Enabled by default for batch.
6. **Streaming Engine** -- Offloads windowing and aggregation computations from workers. Always enable for streaming jobs.
7. **Dataproc Serverless vs Dataflow** -- Serverless Dataproc is for Spark jobs without cluster management. Dataflow is for Beam pipelines. They solve different problems.
8. **BigQuery MERGE for idempotent transforms** -- MERGE prevents duplicate inserts and is the correct pattern for retry-safe batch loading.
9. **Dataflow FlexRS is batch-only** -- Not available for streaming. It uses a mix of on-demand and preemptible VMs.
10. **Continuous Queries are Preview** -- Do not choose them as the answer for production streaming transforms. Prefer Dataflow for GA streaming.
11. **Side inputs in Beam** -- Use for enrichment (e.g., join streaming data with a slowly changing reference table). The side input PCollection is broadcast to all workers.

---

## References

- [Apache Beam Programming Model for Dataflow](https://docs.cloud.google.com/dataflow/docs/concepts/beam-programming-model)
- [Dataflow Overview](https://docs.cloud.google.com/dataflow/docs/overview)
- [Dataflow Job Builder](https://docs.cloud.google.com/dataflow/docs/guides/job-builder)
- [Dataflow Templates](https://docs.cloud.google.com/dataflow/docs/guides/templates/provided-templates)
- [Write from Dataflow to BigQuery](https://docs.cloud.google.com/dataflow/docs/guides/write-to-bigquery)
- [Dataproc Key Concepts](https://docs.cloud.google.com/dataproc/docs/overview/key-concepts)
- [Dataproc Serverless Overview](https://docs.cloud.google.com/dataproc-serverless/docs/overview)
- [Dataproc Serverless Spark Batch Quickstart](https://docs.cloud.google.com/dataproc-serverless/docs/quickstarts/spark-batch)
- [BigQuery Data Transformation Intro](https://docs.cloud.google.com/bigquery/docs/transform-intro)
- [BigQuery Continuous Queries](https://docs.cloud.google.com/bigquery/docs/continuous-queries-introduction)
- [Data Preprocessing for ML Best Practices](https://www.tensorflow.org/tfx/guide/tft_bestpractices)
- [Streaming from Pub/Sub to BigQuery with Dataflow](https://docs.cloud.google.com/dataflow/docs/tutorials/dataflow-stream-to-bigquery)
- [Dataflow ML Notebooks (Enrichment and Embeddings)](https://docs.cloud.google.com/dataflow/docs/machine-learning/notebooks)

---

# 16. AI Data Enrichment

## Executive Summary

AI data enrichment uses machine learning APIs and models to add intelligence, metadata, and structure to raw data. On GCP, key services include Document AI (document parsing and extraction), Vision AI (image analysis), Cloud Natural Language API (text analysis), and Gemini models via BigQuery ML or Vertex AI for generative enrichment. The exam focuses on knowing which API to use for which data type, how to integrate these into data pipelines (Dataflow, BigQuery), and the tradeoffs between pre-trained APIs, custom models, and generative AI approaches.

---

## Architecture

### AI Enrichment Services Landscape

```
Raw Data (documents, images, text, audio, video)
    |
    +-- Documents --> Document AI (OCR, entity extraction, classification)
    |
    +-- Images    --> Vision AI (labels, objects, text, faces, landmarks)
    |
    +-- Text      --> Natural Language API (entities, sentiment, syntax, classification)
    |                 Gemini via BigQuery ML (classification, extraction, summarization)
    |
    +-- Audio     --> Speech-to-Text API
    |
    +-- Video     --> Video Intelligence API (labels, shots, objects, text)
    |
    +-- Any       --> Vertex AI Custom Models / AutoML
    |
    +--> Enriched data --> BigQuery / GCS / Downstream systems
```

### Integration Patterns

**Pattern 1: Batch Enrichment via BigQuery ML**
```sql
SELECT uri, result
FROM ML.GENERATE_TEXT(
  MODEL `project.dataset.gemini_model`,
  TABLE `project.dataset.raw_data`,
  STRUCT('Classify this text: ' AS PROMPT, 0.2 AS TEMPERATURE)
);
```

**Pattern 2: Pipeline Enrichment via Dataflow**
```
Pub/Sub / GCS --> Dataflow Pipeline
    |
    +--> ParDo: Call Vision AI API per element
    |
    +--> ParDo: Call NL API per element
    |
    +--> Write enriched records to BigQuery
```

**Pattern 3: Event-driven Enrichment via Workflows**
```
GCS Upload Event --> Cloud Functions / Eventarc
    |
    +--> Workflows: Call Document AI
    |
    +--> Workflows: Write results to BigQuery/Firestore
```

**Pattern 4: Apache Beam Enrichment Transform**
- Dataflow provides a native `EnrichmentTransform` for BigQuery, Bigtable, and Vertex AI Feature Store lookups
- ML inference via `RunInference` PTransform for model predictions in-pipeline

---

## Core AI Services for Data Enrichment

### Document AI

| Capability | Description |
|-----------|-------------|
| **OCR** | Extract text from scanned documents, PDFs, images |
| **Entity Extraction** | Parse structured fields (names, dates, amounts) from forms, invoices, receipts |
| **Classification** | Classify document types (invoice vs receipt vs contract) |
| **Splitting** | Split multi-document PDFs into individual documents |
| **Enrichment & Normalization** | Standardize addresses, normalize dates/amounts using Enterprise Knowledge Graph |
| **Custom Processors** | Train custom extraction models via Document AI Workbench |

**Processor Categories:**
- General: OCR, Form Parser, Document Splitter
- Lending: Bank Statement Parser, W2 Parser, Pay Slip Parser
- Procurement: Invoice Parser, Expense Parser
- Identity: US Driver License, Passport Parser
- Custom: Custom Classifier, Custom Extractor

### Vision AI (Cloud Vision API)

| Feature | Enum | Description |
|---------|------|-------------|
| **Label Detection** | LABEL_DETECTION | Generalized labels for image content |
| **Text Detection (OCR)** | TEXT_DETECTION | Extract text from images (sparse text) |
| **Document Text Detection** | DOCUMENT_TEXT_DETECTION | Dense text and handwriting extraction |
| **Object Localization** | OBJECT_LOCALIZATION | Detect and locate multiple objects with bounding boxes |
| **Face Detection** | FACE_DETECTION | Detect faces and facial attributes |
| **Landmark Detection** | LANDMARK_DETECTION | Identify landmarks with coordinates |
| **Logo Detection** | LOGO_DETECTION | Detect brand logos |
| **Safe Search** | SAFE_SEARCH_DETECTION | Detect adult, violent, racy content |
| **Image Properties** | IMAGE_PROPERTIES | Dominant colors |
| **Web Detection** | WEB_DETECTION | Find similar images and web references |

### Cloud Natural Language API

| Method | Description |
|--------|-------------|
| **analyzeSentiment** | Determine positive/negative/neutral sentiment |
| **analyzeEntities** | Identify known entities (people, places, organizations) |
| **analyzeEntitySentiment** | Entity recognition + sentiment per entity |
| **analyzeSyntax** | Sentence extraction, tokenization, POS tagging, dependency trees |
| **classifyText** | Classify content into 700+ categories |
| **moderateText** | Detect harmful/sensitive content categories |
| **annotateText** | All features in one call |

### BigQuery ML + Gemini for Enrichment

| Function | Description |
|----------|-------------|
| **ML.GENERATE_TEXT / AI.GENERATE_TEXT** | Text generation, classification, summarization, extraction using Gemini |
| **ML.GENERATE_EMBEDDING / AI.GENERATE_EMBEDDING** | Generate vector embeddings for similarity search |
| **ML.UNDERSTAND_TEXT** | NLP tasks (sentiment, entities) via pre-trained models |
| **ML.ANNOTATE_IMAGE** | Vision API features via BigQuery SQL |
| **ML.PROCESS_DOCUMENT** | Document AI processing via BigQuery SQL |

**Example: Sentiment Analysis in BigQuery**
```sql
SELECT text,
       ML.UNDERSTAND_TEXT(MODEL `project.dataset.nl_model`,
                          text, 'CLASSIFY_TEXT') AS classification
FROM `project.dataset.reviews`;
```

**Example: Gemini Enrichment in BigQuery**
```sql
SELECT title, result
FROM AI.GENERATE_TEXT(
  MODEL `project.dataset.gemini_model`,
  (SELECT CONCAT('Extract 3 key words: ', review) AS prompt, *
   FROM `bigquery-public-data.imdb.reviews` LIMIT 5),
  STRUCT(0.2 AS temperature, 100 AS max_output_tokens)
);
```

---

## Tradeoffs

| Approach | Strengths | Weaknesses |
|----------|-----------|------------|
| **Pre-trained APIs** (Vision, NL, Document AI) | No training needed, immediate results, well-tested | Generic; may not fit domain-specific needs |
| **Custom models** (AutoML, Vertex AI) | Domain-specific accuracy, custom labels | Requires labeled training data, training time/cost |
| **Gemini via BigQuery ML** | Flexible, no training, SQL-accessible, multimodal | Higher per-query cost, quota limits, non-deterministic |
| **Dataflow Enrichment** | Scalable, streaming-capable, exactly-once | More complex setup, requires Beam knowledge |
| **Batch Document AI** | High throughput, async processing | Higher latency, async polling required |

### When to Use What

| Data Type | Quick Enrichment | Custom Enrichment | Generative Enrichment |
|-----------|-----------------|-------------------|----------------------|
| **Documents** | Document AI pre-trained | Document AI Workbench (custom) | Gemini via BigQuery ML |
| **Images** | Vision API | Vertex AI AutoML Vision | Gemini multimodal |
| **Text** | Natural Language API | Vertex AI AutoML Text | Gemini via BigQuery ML |
| **Structured data** | BigQuery ML built-in models | Vertex AI custom training | Gemini for classification/extraction |

---

## Pricing & Cost Optimization

| Service | Pricing Model | Free Tier |
|---------|---------------|-----------|
| **Document AI** | Per page processed (varies by processor: $0.01-$0.10+/page) | 1,000 pages/month (most processors) |
| **Vision API** | Per image per feature ($1.50-$3.50 per 1,000 images) | 1,000 units/month |
| **Natural Language API** | Per 1,000 characters ($1-$2 per 1,000 records) | 5,000 units/month |
| **BigQuery ML + Gemini** | Vertex AI per-token pricing + BigQuery compute | N/A |
| **Vertex AI AutoML** | Training (per node-hour) + prediction (per node-hour) | N/A |

### Cost Optimization

1. **Batch API calls** -- Use batch/async processing for Document AI and Vision API to reduce per-call overhead
2. **Pre-filter data** -- Only send relevant documents/images to AI APIs; filter by file type, size, or metadata first
3. **Use BigQuery ML for at-scale text enrichment** -- SQL-based approach processes entire tables; handles retries and quotas
4. **Cache enrichment results** -- Store API responses to avoid re-processing; use BigQuery tables as enrichment caches
5. **Use free tiers** -- Document AI, Vision, and NL API all have generous free tiers for development
6. **Right-size Gemini models** -- Use Flash models (cheaper, faster) for simple tasks; Pro models for complex reasoning

---

## Limitations & Quotas

### Document AI
- Online (sync) requests: 15-30 max pages per request (varies by processor)
- Batch (async) requests: 30-200 max pages per request
- API rate limits: project-level QPM limits
- Custom processors: limited training data formats and sizes

### Vision API
- Max 16 images per batch request
- Max 10 MB per image
- Max 2,000 pages for async PDF processing
- Rate limits: 1,800 requests/minute per project

### Natural Language API
- Max 1,000,000 characters per request
- Rate limits: 600 requests/minute per project
- classifyText requires minimum 20 characters

### BigQuery ML (AI Functions)
- Subject to Vertex AI quotas (tokens per minute, requests per minute)
- Resource exhausted errors when parallel queries exceed quota
- Use iterative SQL scripts or Dataform packages to handle quota retries

---

## Security & Compliance

- **Data Residency**: Document AI supports US and EU processing regions; Vision and NL API support regional endpoints (eu-vision.googleapis.com)
- **VPC Service Controls**: Supported by Document AI, Vision AI, Natural Language API
- **CMEK**: Document AI supports CMEK for stored processor data
- **IAM**: Fine-grained roles (Document AI Editor, Vision API User, etc.)
- **DLP Integration**: Use Cloud DLP before enrichment to redact PII from documents/text
- **Data in Transit**: All API calls use TLS encryption
- **BigQuery ML**: Connection service accounts need Vertex AI User role; data stays in BigQuery

---

## Operational Excellence & Reliability

### Pipeline Integration Best Practices

1. **Use async/batch processing for large volumes** -- Document AI batch processing, Vision API async annotation
2. **Implement retry logic** -- All AI APIs can return transient errors; use exponential backoff
3. **Handle quota exhaustion gracefully** -- BigQuery ML remote inference scripts retry iteratively until all rows succeed
4. **Monitor API usage** -- Cloud Monitoring for API call counts, error rates, latency
5. **Version control prompts** -- When using Gemini, store prompts in version control and test prompt changes

### Error Handling Patterns

- **Dead-letter queues** -- Route failed enrichment records to a separate table/topic for investigation
- **Fallback enrichment** -- If primary API fails, use a simpler fallback (e.g., regex extraction instead of NL API)
- **Partial enrichment** -- Enrich what you can; mark failed fields as NULL rather than failing the entire record
- **Quota-aware batching** -- Throttle API calls to stay within quota limits; use Dataflow rate limiting

---

## Best Practices

1. **Choose the right API for the data type** -- Document AI for documents, Vision for images, NL API for text, Gemini for flexible/generative tasks
2. **Pre-process before calling APIs** -- Resize images, extract text before NL API, split large PDFs before Document AI
3. **Use BigQuery ML for SQL-accessible enrichment** -- AI.GENERATE_TEXT, ML.ANNOTATE_IMAGE, ML.PROCESS_DOCUMENT bring AI into SQL workflows
4. **Enrich at ingestion when possible** -- Use Dataflow streaming to enrich data as it arrives, storing enriched results directly
5. **Cache enrichment results** -- Store API responses in BigQuery to avoid costly re-processing
6. **Use Document AI enrichment/normalization** -- Built-in Enterprise Knowledge Graph normalizes addresses, names, and dates automatically
7. **Design enrichment as a separate pipeline step** -- Decouple enrichment from core ETL for independent scaling and error handling
8. **Test with sample data first** -- AI API results can be unexpected; validate with representative samples before full-scale processing
9. **Use Dataflow EnrichmentTransform** -- Apache Beam's built-in enrichment handler for BigQuery, Bigtable, and Feature Store lookups

---

## Alternatives & Comparison

| Task | Pre-trained API | Custom Model | Generative AI |
|------|----------------|-------------|---------------|
| **Invoice parsing** | Document AI Invoice Parser | Document AI Workbench Custom Extractor | Gemini multimodal |
| **Image tagging** | Vision API Label Detection | Vertex AI AutoML Vision | Gemini Vision |
| **Sentiment analysis** | NL API analyzeSentiment | Vertex AI AutoML Text | Gemini classification |
| **Text classification** | NL API classifyText | Vertex AI AutoML Text | Gemini zero-shot classification |
| **Data extraction from forms** | Document AI Form Parser | Document AI Custom Extractor | Gemini structured output |
| **Content moderation** | Vision SafeSearch + NL moderateText | Custom model | Gemini with safety settings |
| **Vector embeddings** | BigQuery ML.GENERATE_EMBEDDING | Hugging Face via Dataflow | Vertex AI Embeddings API |

---

## Exam Tips & Pitfalls

1. **Document AI vs Vision API for OCR** -- Document AI is preferred for scanned documents, forms, and structured extraction. Vision API TEXT_DETECTION is for general image OCR (signs, photos). DOCUMENT_TEXT_DETECTION is for dense document text.
2. **BigQuery ML remote models require a connection** -- You must create a BigQuery connection, grant the service account Vertex AI User role, then create a remote model.
3. **AI.GENERATE_TEXT vs ML.GENERATE_TEXT** -- AI.GENERATE_TEXT is the newer, recommended function with simplified output columns. They use the same underlying mechanism.
4. **Document AI entity enrichment** -- Know that Document AI uses Enterprise Knowledge Graph to normalize and enrich extracted entities (e.g., standardizing addresses).
5. **NL API annotateText combines all features** -- A single call can do sentiment, entities, syntax, and classification. Use this when you need multiple analyses.
6. **Quota errors with BigQuery ML AI functions** -- Resource exhausted errors are common at scale. The solution is iterative processing scripts, NOT increasing table size per query.
7. **Vision API is NOT Document AI** -- They are separate products. Exam may try to confuse them. Vision API = image analysis. Document AI = document processing.
8. **Dataflow enrichment is for streaming** -- When the question mentions real-time enrichment of streaming data, the answer is Dataflow with API calls in ParDo transforms.
9. **Gemini for flexible enrichment** -- When the question describes a novel classification or extraction task without pre-trained support, Gemini via BigQuery ML is the answer.
10. **Cost: Pre-trained APIs are cheapest for standard tasks** -- Do not use Gemini for tasks that pre-trained APIs handle well (e.g., basic OCR, standard sentiment analysis).

---

## References

- [Document AI Overview](https://docs.cloud.google.com/document-ai/docs)
- [Document AI Enrichment & Normalization](https://docs.cloud.google.com/document-ai/docs/enrichment)
- [Document AI Processor List](https://docs.cloud.google.com/document-ai/docs/processors-list)
- [Cloud Vision API Features](https://docs.cloud.google.com/vision/docs/features-list)
- [Cloud Vision OCR](https://docs.cloud.google.com/vision/docs/ocr)
- [Natural Language API Basics](https://docs.cloud.google.com/natural-language/docs/basics)
- [Natural Language API Reference](https://docs.cloud.google.com/natural-language/docs/reference/rest)
- [BigQuery ML.GENERATE_TEXT Function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text)
- [Generate Text with Gemini in BigQuery](https://docs.cloud.google.com/bigquery/docs/generate-text)
- [Gemini Tutorial for BigQuery](https://docs.cloud.google.com/bigquery/docs/generate-text-tutorial-gemini)
- [Dataflow ML and Enrichment Notebooks](https://docs.cloud.google.com/dataflow/docs/machine-learning/notebooks)
- [Smarter Applications with Document AI and Workflows](https://docs.cloud.google.com/document-ai/docs)

---

# 17. Cloud Composer

## Executive Summary

Cloud Composer is Google Cloud's fully managed Apache Airflow service for workflow orchestration. It is the primary tool for orchestrating complex data pipelines that span multiple GCP services (BigQuery, Dataflow, Dataproc, etc.). Composer comes in three generations: Legacy Gen 1, Gen 2, and Gen 3. The exam focuses on Composer 2 and 3 -- their architecture, scaling models, DAG design, triggerers/deferrable operators, networking, and when to choose Composer over alternatives like Workflows.

---

## Architecture

### Composer 2 Architecture

```
Customer Project
  |
  +-- GKE Autopilot Cluster (VPC-native)
  |     +-- Airflow Scheduler (1-10 instances)
  |     +-- Airflow Worker (1-100 instances, auto-scaling)
  |     +-- Airflow Triggerer (0-10 instances)
  |     +-- Airflow Web Server
  |
  +-- Cloud SQL (Airflow metadata database)
  |
  +-- Cloud Storage (DAG bucket, logs, plugins, data)
  |
  +-- Cloud Monitoring / Cloud Logging
```

### Composer 3 Architecture

```
Customer Project                    Tenant Project (Google-managed)
  |                                      |
  +-- Cloud SQL (Airflow DB)             +-- Environment Cluster
  |                                      |     +-- Airflow Scheduler (1-10)
  +-- Cloud Storage (DAG bucket)         |     +-- Airflow Worker (1-100)
  |                                      |     +-- Airflow Triggerer (0-10)
  +-- Cloud Monitoring / Logging         |     +-- Airflow DAG Processor (1-3)
                                         |     +-- Airflow Web Server
                                         |
                                         +-- CeleryKubernetes Executor
```

**Key Difference: In Composer 3, the environment cluster is NOT in your project. It runs in a Google-managed tenant project.**

### Generation Comparison

| Feature | Composer 1 (Legacy) | Composer 2 | Composer 3 |
|---------|-------------------|------------|------------|
| **Airflow versions** | 1.10.x, Airflow 2 | Airflow 2 | Airflow 2, Airflow 3 |
| **Python** | 3.8.12 | 3.11.8 | 3.11.8 |
| **GKE cluster** | Standard mode (in your project) | Autopilot mode (in your project) | Tenant project (Google-managed) |
| **Horizontal scaling** | Manual node adjustment | Auto-scaling workers + adjustable schedulers/triggerers | Auto-scaling workers + adjustable schedulers/triggerers/DAG processors |
| **Executor** | Celery | Celery | CeleryKubernetes |
| **Triggerer** | Not supported | Supported (0-10) | Supported (0-10) |
| **DAG Processor** | Part of scheduler | Part of scheduler | Separate component (1-3) |
| **Private IP** | VPC peerings | Private Service Connect | Simplified; can switch between public/private on existing environments |
| **High Resilience** | Not supported | Supported (multi-zonal) | Supported (multi-zonal) |
| **Database retention** | N/A | N/A | Supported (configurable) |
| **CMEK** | Supported | Supported | Supported |
| **VPC-SC** | Supported | Supported | Supported |

---

## Core Components Deep Dive

### Airflow Scheduler
- Parses DAG files, schedules DAG runs, queues tasks
- Multiple schedulers (1-10) distribute load for better reliability
- Start with 2 schedulers; more does not always mean better performance
- In Composer 3, the scheduler no longer parses DAGs (separate DAG Processor handles this)

### Airflow Triggerer
- Asynchronously monitors deferred tasks
- Enables deferrable operators that release worker slots while waiting
- Must have at least 1 triggerer (2 for high resilience) to use deferrable operators
- CPU/memory configurable: 0.5-1 vCPU, 0.5-80 GB memory

### Airflow DAG Processor (Composer 3 Only)
- Separate component that processes DAG files into DAG objects
- Runs independently from the scheduler
- 1-3 instances (min 2 for high resilience)
- Reduces scheduler load and improves DAG parsing performance

### Airflow Workers
- Execute tasks queued by schedulers
- Auto-scale between min and max workers based on queue depth
- 1-100 workers; each configurable with 0.5-28 vCPU, 0.5-80 GB memory, 0.05-10 GB storage

### Airflow Web Server
- Serves the Airflow UI for monitoring and management
- Configurable CPU/memory resources
- Access controlled via IAM and optional web server access controls (IP allowlisting)

---

## Tradeoffs

### Composer vs Workflows

| Factor | Cloud Composer | Workflows |
|--------|---------------|-----------|
| **Best for** | Complex data pipelines, ETL/ELT | Service orchestration, simple chains |
| **Complexity** | High (Python DAGs, Airflow concepts) | Low (YAML/JSON) |
| **Cost** | $300-$1000+/month minimum | Pay per step (~$0.01/1000 steps) |
| **Idle cost** | Always running (provisioned) | Zero when idle |
| **Backfills** | Native support | Not supported |
| **Connectors** | 150+ Airflow operators for GCP | HTTP + GCP API connectors |
| **Latency** | Seconds between tasks | Milliseconds between steps |
| **Data passing** | XCom (48 KB) | Variables (512 KB) |
| **Open source** | Yes (Apache Airflow) | No |

### Composer 2 vs Composer 3

| Factor | Composer 2 | Composer 3 |
|--------|-----------|-----------|
| **Cluster location** | Your project (GKE Autopilot) | Tenant project (Google-managed) |
| **Executor** | Celery | CeleryKubernetes |
| **DAG processing** | Scheduler handles DAG parsing | Separate DAG Processor component |
| **KubernetesPodOperator custom SA** | Supported | Not supported |
| **Network switching** | Cannot change after creation | Can switch public/private IP on existing env |
| **Airflow 3 support** | No | Yes |
| **Database retention** | No | Configurable |

---

## Pricing & Cost Optimization

### Composer 2 Pricing Components
1. **Environment fee** (compute, environment size: small/medium/large)
2. **Database** (Cloud SQL instance)
3. **Web server**
4. **Worker compute** (per vCPU-hour and GB-hour)
5. **GKE Autopilot** (underlying cluster)
6. **Cloud Storage** (DAG bucket)

### Composer 3 Pricing Components
1. **Environment fee** (managed infrastructure)
2. **Worker/Scheduler/Triggerer/DAG Processor compute**
3. **Cloud SQL database**
4. **Cloud Storage**

### Cost Optimization Strategies

1. **Right-size the environment** -- Start with small environment size; increase only when monitoring shows contention
2. **Use min workers = 1 for dev** -- Production should use min=2 (especially for high resilience)
3. **Use deferrable operators** -- Free up worker slots while waiting for external operations (BigQuery jobs, Dataflow, etc.)
4. **Optimize DAG parsing** -- Avoid heavy imports, complex logic at module level; use lazy loading
5. **Reduce scheduler count** -- 2 schedulers is sufficient for most workloads; 1 for small environments
6. **Delete unused environments** -- Composer charges even when idle
7. **Use environment snapshots** -- Save/restore environments instead of keeping them running
8. **Consider Workflows for simple orchestration** -- Do not use Composer for 3-step linear pipelines

---

## Limitations & Quotas

### API Quotas
| Quota | Limit |
|-------|-------|
| Read requests per project | 1,000 units/min |
| Write requests per project | 25,000 units/day, 1,500 units/min |
| Save snapshot requests per env per day | 2,600 units |
| Load snapshot requests per project per day | 2,500 units |

### Resource Limits
| Component | Min Count | Max Count | Min vCPU | Max vCPU | Min Memory | Max Memory |
|-----------|-----------|-----------|----------|----------|------------|------------|
| Schedulers | 1 | 10 | 0.5 | 28 | 0.5 GB | 80 GB |
| Triggerers | 0 | 10 | 0.5 | 1 | 0.5 GB | 80 GB |
| Workers | 1 | 100 | 0.5 | 28 | 0.5 GB | 80 GB |
| Web Server | 1 | 1 | 0.5 | 28 | 1 GB | 80 GB |
| DAG Processors (Comp 3) | 1 | 3 | 0.5 | 28 | 0.5 GB | 80 GB |

### Other Limits
- Quotas for GKE, Compute Engine, Cloud SQL, and Cloud Storage all apply to underlying Composer resources
- Custom PyPI packages trigger Cloud Build (subject to Build quotas)
- DAG file sync from GCS has inherent latency (typically 30-60 seconds)

---

## Security & Compliance

- **IAM**: Composer Admin, Composer User, Composer Worker roles; environment-level access control
- **Service Accounts**: 
  - Composer 2: Environment's Kubernetes service account + Composer Service Agent (needs extra permissions)
  - Composer 3: Workload Identity Federation; extra permissions NOT required for Service Agent
- **Private IP**: 
  - Composer 2: Private Service Connect
  - Composer 3: Simplified; can toggle between public/private on existing environments
- **VPC Service Controls**: Supported in all versions
- **CMEK**: Supported in all versions for environment encryption
- **Web Server Access Controls**: IP-based allowlisting for Airflow UI
- **Workforce Identity Federation**: Supported in Composer 2 and 3
- **Secrets Backend**: Use GCP Secret Manager as Airflow Secrets Backend for secure credential storage
- **Audit Logging**: All environment operations logged; DAG execution history in Airflow metadata DB

---

## Operational Excellence & Reliability

### High Resilience Mode (Composer 2 & 3)

**Strongly recommended for production.**

Configuration:
- Exactly 2 Airflow schedulers
- At least 2 triggerers (or 0)
- At least 2 workers
- 2 web servers
- Multi-zonal Cloud SQL (primary + standby)
- At least 2 DAG processors (Composer 3)
- Private IP environment

Benefits:
- Survives single-zone failures
- HA database with automatic failover
- Workers rescheduled across zones

### Monitoring

| Metric | Description |
|--------|-------------|
| `workflow/run_count` | Number of DAG runs |
| `workflow/run_duration` | Duration of each DAG run |
| `workflow/task/run_count` | Number of task runs |
| `environment/task_queue_length` | Tasks waiting in queue |
| `environment/num_celery_workers` | Online worker count |
| `environment/workloads_cpu_quota_usage` | CPU quota utilization (Composer 3) |

### DAG Deployment Best Practices

1. **CI/CD for DAGs**: Use Cloud Build to lint, test, and deploy DAGs to the GCS bucket
2. **Use DAG serialization**: Reduces scheduler parsing load
3. **Test DAGs locally**: Use `airflow db init` and `airflow dags test` before deploying
4. **Use Airflow variables/connections from Secret Manager**: Avoid hardcoding credentials
5. **Monitor DAG parse times**: Slow parsing impacts scheduler performance

---

## Best Practices

1. **Use Composer 3 for new projects** -- Latest features, simplified networking, separate DAG processor
2. **Enable High Resilience for production** -- Multi-zonal, HA database, no single point of failure
3. **Use deferrable operators** -- BigQueryInsertJobDeferrableOperator, DataflowStartFlexTemplateAsyncOperator, etc.
4. **Keep DAGs lightweight** -- Orchestrate, do not process. Use operators to trigger BigQuery, Dataflow, Dataproc.
5. **Limit DAG count per environment** -- ~300 DAGs per environment is a practical limit; split into multiple environments if needed
6. **Use task groups** -- Organize related tasks visually; improve DAG readability
7. **Set retries and timeouts on every task** -- Prevent hung tasks from blocking the pipeline
8. **Avoid heavy top-level imports** -- Imports at the module level run during DAG parsing; use lazy imports
9. **Use KubernetesPodOperator for isolation** -- Run tasks in separate pods with custom images for dependency isolation
10. **Monitor and tune autoscaling** -- Watch task_queue_length and num_celery_workers; adjust min/max workers

---

## Alternatives & Comparison

| Scenario | Recommended Tool |
|----------|-----------------|
| Complex multi-service data pipeline (10+ tasks) | Cloud Composer |
| Simple 3-step workflow (trigger, process, notify) | Workflows |
| ML pipeline orchestration | Vertex AI Pipelines |
| SQL-only transformation scheduling | Dataform |
| Single recurring BigQuery query | BigQuery Scheduled Queries |
| Hybrid/multi-cloud orchestration | Cloud Composer (Airflow operators for AWS, Azure) |
| Event-driven microservice chain | Workflows + Eventarc |

---

## Exam Tips & Pitfalls

1. **Composer 3 cluster is NOT in your project** -- It runs in a Google-managed tenant project. This is a key architectural difference from Composer 2.
2. **Composer 3 uses CeleryKubernetes Executor** -- Composer 2 uses Celery Executor only. Know the difference.
3. **DAG Processor is Composer 3 only** -- In Composer 2, DAG parsing is done by the scheduler.
4. **High resilience = multi-zonal** -- Requires exactly 2 schedulers, min 2 workers, HA database, private IP.
5. **Deferrable operators require triggerers** -- If triggerer count is 0, deferrable operators will not work.
6. **XCom limit is 48 KB** -- Do NOT pass large datasets via XCom. Use GCS, BigQuery, or external storage.
7. **Composer has ongoing cost** -- Even when no DAGs run, you pay for the environment. This is a key cost disadvantage vs Workflows.
8. **KubernetesPodOperator custom SA not supported in Composer 3** -- If the question requires custom service accounts per pod, Composer 2 is needed.
9. **Private IP switching** -- Only Composer 3 allows switching between public and private IP on an existing environment.
10. **Airflow Sensors vs Deferrable Operators** -- Sensors block a worker slot while waiting. Deferrable operators use triggerers and release the worker. Always prefer deferrable when available.
11. **Cloud Composer supports 150+ GCP operators** -- This is a key advantage over Workflows (which has fewer connectors).
12. **Backfills are a Composer-only feature** -- No other GCP orchestrator supports native backfilling of historical DAG runs.

---

## References

- [Cloud Composer Versioning Overview](https://docs.cloud.google.com/composer/docs/composer-versioning-overview)
- [Composer 3 Create Environments](https://docs.cloud.google.com/composer/docs/composer-3/create-environments)
- [Composer 3 Scale Environments](https://docs.cloud.google.com/composer/docs/composer-3/scale-environments)
- [Composer 2 Scale Environments](https://docs.cloud.google.com/composer/docs/composer-2/scale-environments)
- [Set Up Highly Resilient Environments](https://docs.cloud.google.com/composer/docs/composer-3/set-up-highly-resilient-environments)
- [Composer Quotas](https://docs.cloud.google.com/composer/quotas)
- [Composer 3 Monitor Environments](https://docs.cloud.google.com/composer/docs/composer-3/monitor-environments)
- [Optimize Environment Performance and Costs](https://docs.cloud.google.com/composer/docs/composer-2/optimize-environments)
- [Use Deferrable Operators](https://docs.cloud.google.com/composer/docs/composer-2/use-deferrable-operators)
- [Choose Between Workflows and Composer](https://docs.cloud.google.com/workflows/docs/choose-orchestration)
- [Composer 3 Environment Architecture](https://docs.cloud.google.com/composer/docs/composer-3/environment-architecture)
- [Run Dataproc Workloads with Composer](https://docs.cloud.google.com/composer/docs/composer-2/run-dataproc-workloads)

---

# 18. Workflows

## Executive Summary

Google Cloud Workflows is a fully managed, serverless orchestration platform for executing services in a defined order. It uses YAML or JSON syntax to define workflows, supports HTTP-based service integration, provides built-in connectors for Google Cloud APIs, and scales from zero to handle high volumes of executions. Workflows is ideal for service orchestration, batch job automation, and simple data pipeline coordination. It complements Cloud Composer -- use Workflows for lightweight service chains and Composer for complex data-processing DAGs.

---

## Architecture

### Workflows Execution Model

```
Workflow Definition (YAML/JSON)
    |
    v
Deploy --> Workflows Service (managed)
    |
    v
Trigger (gcloud CLI / Console / API / Cloud Scheduler / Eventarc)
    |
    v
Execution
    +-- Step 1: assign variables
    +-- Step 2: call HTTP service
    +-- Step 3: switch/condition
    +-- Step 4: parallel branches
    |     +-- Branch A: call Cloud Run
    |     +-- Branch B: call BigQuery connector
    +-- Step 5: subworkflow call
    +-- Step 6: return result
    |
    v
Execution Complete (result stored)
```

### Key Architectural Properties

- **Serverless**: No infrastructure to provision; scales to zero when idle
- **Stateful**: Execution state is durably persisted; survives infrastructure failures
- **Long-running**: Executions can last up to 1 year
- **Low latency**: Millisecond-level step execution latency
- **HTTP-native**: All external calls are HTTP-based

---

## Core Concepts

### Workflow Syntax (YAML)

```yaml
main:
  params: [args]
  steps:
    - init:
        assign:
          - project: ${sys.get_env("GOOGLE_CLOUD_PROJECT_ID")}
    - callService:
        call: http.get
        args:
          url: https://example.com/api
          headers:
            Authorization: ${"Bearer " + args.token}
        result: response
    - checkResult:
        switch:
          - condition: ${response.body.status == "success"}
            next: processSuccess
          - condition: ${response.body.status == "failure"}
            next: processFailure
    - processSuccess:
        return: ${response.body.data}
    - processFailure:
        raise:
          code: 500
          message: "Service returned failure"
```

### Steps and Flow Control

| Construct | Description |
|-----------|-------------|
| **assign** | Set variable values (max 50 assignments per step) |
| **call** | Invoke HTTP endpoint, connector, or subworkflow |
| **switch** | Conditional branching (max 50 conditions) |
| **for** | Iterate over a list or range |
| **parallel** | Execute branches or iterations concurrently |
| **try/except** | Catch and handle errors |
| **try/retry** | Retry with configurable backoff |
| **raise** | Raise custom errors |
| **return** | Return a value from a workflow or subworkflow |
| **next** | Jump to a specific step |

### Connectors

Workflows provides built-in connectors that simplify Google Cloud API calls:

| Connector | Use Case |
|-----------|----------|
| **BigQuery** | Run queries, load data, manage tables |
| **Dataflow** | Launch Flex/Classic templates |
| **Dataproc** | Submit batch jobs |
| **Cloud Run** | Invoke services |
| **Cloud Functions** | Call functions |
| **Pub/Sub** | Publish messages |
| **Cloud Storage** | Manage objects/buckets |
| **Firestore** | Read/write documents |
| **Secret Manager** | Retrieve secrets |
| **Batch** | Submit batch compute jobs |
| **Workflows (self)** | Execute child workflows |
| **Compute Engine** | Start/stop VMs |

**Connector Benefits:**
- Handle request formatting automatically
- Built-in retry policies (idempotent for GET, non-idempotent for others)
- Automatic handling of long-running operations (LRO polling)
- Default 30-minute timeout per request

### Subworkflows

```yaml
main:
  steps:
    - callSub:
        call: processItem
        args:
          item: "data1"
        result: output

processItem:
  params: [item]
  steps:
    - process:
        return: ${"Processed: " + item}
```

- Local to the workflow definition (cannot be reused across workflows)
- Support parameters and return values
- Max call stack depth: 20 levels

### Parallel Execution

```yaml
- parallelStep:
    parallel:
      shared: [results]
      concurrency_limit: 5
      for:
        value: item
        in: ${items}
        steps:
          - process:
              call: http.post
              args:
                url: https://api.example.com/process
                body:
                  data: ${item}
              result: response
          - collect:
              assign:
                - results: ${list.concat(results, response.body)}
```

**Parallel Rules:**
- Max 10 branches per parallel step
- Max 20 concurrent branches/iterations (global limit)
- Max 2 levels of nested parallel steps
- Use `shared` variables for cross-branch data
- `concurrency_limit` controls per-step concurrency (does NOT cascade to nested parallels)

### Callbacks

```yaml
- createCallback:
    call: events.create_callback_endpoint
    args:
      http_callback_method: POST
    result: callback
- waitForApproval:
    call: events.await_callback
    args:
      callback: ${callback}
      timeout: 86400  # 24 hours
    result: approval
```

- Wait for external events without polling
- Callback endpoints are HTTPS URLs
- Can wait up to 1 year
- Useful for human-in-the-loop approvals, external system events

---

## Tradeoffs

| Advantage | Limitation |
|-----------|-----------|
| Serverless, scales to zero | No built-in UI for monitoring DAG dependencies |
| Millisecond step latency | Not designed for heavy data processing |
| Up to 1 year execution | Max 100,000 steps per execution |
| Built-in error handling and retries | Max 512 KB per variable |
| YAML/JSON -- no code deployment needed | No backfill support |
| Connectors handle LROs automatically | Limited to HTTP-based integrations |
| Event-driven via Eventarc | No task-level monitoring like Airflow UI |
| Pay per step (very cost-effective) | No data-processing-specific features |

---

## Pricing & Cost Optimization

### Pricing Model

| Step Type | Price |
|-----------|-------|
| Internal steps (assign, switch, etc.) | $0.01 per 1,000 steps |
| External HTTP calls | $0.025 per 1,000 calls |
| First 5,000 steps/month | Free |

### Cost Comparison Example

| Scenario | Workflows Cost | Composer Cost |
|----------|---------------|---------------|
| 10 steps, runs 100 times/day | ~$0.90/month | ~$300+/month (environment) |
| 50 steps, runs 10 times/day | ~$0.45/month | ~$300+/month |
| 1000 steps, runs 1000 times/day | ~$300/month | ~$500+/month |

### Optimization Tips

1. **Combine multiple assignments into one step** -- Each assign step with multiple variables counts as 1 step
2. **Use connectors instead of raw HTTP** -- Connectors handle retries and LRO polling efficiently
3. **Minimize unnecessary steps** -- Each step counts toward quota and billing
4. **Use parallel steps** -- Reduce total execution time (and potential timeout costs)
5. **Free memory by assigning null** -- Clear variables when no longer needed to avoid memory limits

---

## Limitations & Quotas

### Step Limits

| Limit | Value |
|-------|-------|
| Max steps per execution | 100,000 |
| Max assignments per step | 50 |
| Max conditions per switch | 50 |
| Max call stack depth | 20 |
| Minimum steps | 1 |

### Parallel Step Limits

| Limit | Value |
|-------|-------|
| Max branches per parallel step | 10 |
| Max parallel nesting depth | 2 |
| Max concurrent branches/iterations | 20 |
| Max uncaught exceptions per parallel step | 100 |

### Resource Limits

| Limit | Value |
|-------|-------|
| Max variable size | 512 KB |
| Max execution duration | 1 year |
| Max request timeout | 30 minutes (configurable via connector_params) |
| Max workflow definition size | 1 MB (YAML/JSON) |
| Max concurrent executions | Project-level quota (adjustable) |

---

## Security & Compliance

- **IAM**: Workflow-level IAM; service accounts for execution; Workflows Admin, Workflows Invoker, Workflows Viewer roles
- **Service Account Authentication**: Workflows authenticate to Google Cloud APIs using the workflow's service account
- **VPC Service Controls**: Supported; can set up service perimeters
- **Private Endpoints**: Invoke private endpoints via Service Directory's service registry (no public egress)
- **IAP Integration**: Invoke Identity-Aware Proxy-secured endpoints
- **Secret Manager**: Call Secret Manager connector to retrieve secrets at runtime
- **Environment Variables**: Both built-in (project, location, workflow ID) and user-defined environment variables
- **Audit Logging**: All workflow deployments and executions logged via Cloud Audit Logs
- **Compliance**: Certifications and standards compliant (listed in docs)

---

## Operational Excellence & Reliability

### Error Handling

**Try/Except:**
```yaml
- riskyStep:
    try:
      call: http.get
      args:
        url: https://unreliable-service.com
    except:
      as: e
      steps:
        - handleError:
            switch:
              - condition: ${e.code == 404}
                return: "Not found"
              - condition: true
                raise: ${e}
```

**Try/Retry with Exponential Backoff:**
```yaml
- retryStep:
    try:
      call: http.get
      args:
        url: https://flaky-service.com
    retry:
      predicate: ${http.default_retry_predicate}
      max_retries: 5
      backoff:
        initial_delay: 1
        max_delay: 60
        multiplier: 2
```

### Saga Pattern

For distributed transactions, implement compensating transactions:
```yaml
- step1:
    try:
      call: createOrder
    except:
      steps:
        - compensate:
            call: cancelOrder
```

### Monitoring

- **Execution history**: View in Cloud Console with status, duration, input/output
- **Cloud Logging**: Execution logs with step-level detail
- **Cloud Monitoring**: Execution count, duration, error rate metrics
- **Alerting**: Set up alerts on execution failures or duration thresholds

---

## Best Practices

1. **Use Workflows for service orchestration, not data processing** -- Workflows coordinates services; it does not process data itself
2. **Use connectors over raw HTTP calls** -- Built-in retry, LRO handling, and request formatting
3. **Implement the saga pattern for distributed transactions** -- Compensating transactions ensure consistency
4. **Use callbacks instead of polling** -- Wait for events efficiently without consuming steps
5. **Store only what you need** -- Clear variables by assigning null; respect the 512 KB limit
6. **Use subworkflows for reusable logic** -- Avoid duplicating step sequences
7. **Use parallel steps for independent operations** -- Reduce end-to-end execution time
8. **Call child workflows for modular design** -- Use Workflows connector to execute other workflows
9. **Set meaningful timeouts** -- Prevent indefinite waits on external services
10. **Use environment variables for configuration** -- Deploy the same workflow to different environments

---

## Common Use Cases

| Use Case | Pattern |
|----------|---------|
| **Schedule Dataform SQL workflow** | Cloud Scheduler --> Workflows --> Dataform compile + execute |
| **Process uploaded files** | Eventarc (GCS) --> Workflows --> Document AI --> BigQuery |
| **Daily BigQuery ETL** | Cloud Scheduler --> Workflows --> BigQuery connector (run query) |
| **Multi-service pipeline** | Workflows: Step 1 (Dataflow) --> Step 2 (BigQuery) --> Step 3 (notify) |
| **Human-in-the-loop approval** | Workflows: create callback --> send email --> await_callback |
| **Infrastructure automation** | Workflows: start VMs --> run batch --> stop VMs |
| **Batch file processing** | Workflows: list GCS files --> parallel for: process each file |

---

## Alternatives & Comparison

| Feature | Workflows | Composer | Cloud Functions | Eventarc |
|---------|-----------|----------|-----------------|----------|
| **Type** | Orchestrator | Orchestrator | Compute | Event router |
| **Serverless** | Yes | No (provisioned) | Yes | Yes |
| **State management** | Built-in | Airflow DB | Stateless | Stateless |
| **Max duration** | 1 year | Unlimited | 60 min (2nd gen) | N/A |
| **Backfills** | No | Yes | No | No |
| **Cost when idle** | $0 | $300+/month | $0 | $0 |
| **Best for** | Service chains | Complex DAGs | Event handlers | Event routing |

---

## Exam Tips & Pitfalls

1. **Workflows scales to zero; Composer does not** -- If the question mentions cost optimization for intermittent workloads, Workflows is the answer.
2. **Workflows is NOT a data processing engine** -- It orchestrates services. For heavy data processing, use Dataflow/Dataproc triggered BY Workflows.
3. **512 KB variable limit** -- Do NOT try to pass large datasets between steps. Use GCS or BigQuery for intermediate data.
4. **100,000 steps per execution** -- This is a hard limit. For very complex workflows, split into child workflows.
5. **Parallel step limits** -- Max 10 branches, max 20 concurrent, max 2 nesting levels. Know these numbers.
6. **Callbacks vs polling** -- Callbacks are preferred for waiting; they do not consume steps while waiting. Polling consumes steps.
7. **Connectors handle LROs** -- You do NOT need to write polling loops for long-running operations when using connectors.
8. **Eventarc integration** -- Workflows can be triggered by Eventarc (Pub/Sub, Cloud Audit Logs, GCS events). Events are at-least-once.
9. **Workflows for Dataform scheduling** -- A common exam pattern: Cloud Scheduler triggers Workflows, which compiles and executes a Dataform SQL workflow.
10. **Execution can wait up to 1 year** -- For long-running business processes, this is a key advantage over Cloud Functions (max 60 min).
11. **Workflows is compliant** -- Supports VPC-SC, private endpoints, IAP, and security certifications.
12. **No Airflow-like UI** -- Workflows has execution history but no DAG visualization or task-level monitoring comparable to Airflow.

---

## References

- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [Workflows Best Practices](https://docs.cloud.google.com/workflows/docs/best-practice)
- [Workflows Syntax Reference](https://docs.cloud.google.com/workflows/docs/reference/syntax)
- [Workflows Connectors](https://docs.cloud.google.com/workflows/docs/connectors)
- [Workflows Connectors Reference](https://docs.cloud.google.com/workflows/docs/reference/googleapis)
- [Parallel Steps](https://docs.cloud.google.com/workflows/docs/reference/syntax/parallel-steps)
- [Execute Parallel Steps](https://docs.cloud.google.com/workflows/docs/execute-parallel-steps)
- [Workflows Quotas and Limits](https://docs.cloud.google.com/workflows/quotas)
- [Callbacks in Workflows](https://docs.cloud.google.com/workflows/docs/creating-callback-endpoints)
- [Trigger Workflows with Eventarc](https://docs.cloud.google.com/workflows/docs/trigger-workflow-eventarc)
- [Schedule a Workflow](https://docs.cloud.google.com/workflows/docs/schedule-workflow)
- [Schedule Dataform with Workflows](https://docs.cloud.google.com/workflows/docs/schedule-execute-dataform-sql-workflow)
- [Choose Between Workflows and Composer](https://docs.cloud.google.com/workflows/docs/choose-orchestration)
- [Choose Between Workflows and Application Integration](https://docs.cloud.google.com/workflows/docs/choose-app-integ-or-workflows)

---

# 19. Job Automation and Orchestration Patterns

## Executive Summary

Job automation on GCP involves triggering, scheduling, and coordinating data processing jobs using services like Cloud Scheduler, Pub/Sub, Eventarc, Cloud Functions, and Workflows. The exam expects you to understand how to build event-driven automation pipelines, choose between time-driven and event-driven patterns, compare orchestration tools, and design reliable automation that handles failures gracefully. This topic ties together the individual orchestration tools (Composer, Workflows) with the triggering and eventing infrastructure.

---

## Architecture

### GCP Automation Ecosystem

```
                     Triggers
    +----------------+--------+------------------+
    |                |        |                  |
Cloud Scheduler  Eventarc   Pub/Sub         Manual/API
  (cron)        (events)   (messages)       (gcloud, REST)
    |                |        |                  |
    v                v        v                  v
    +--------+-------+--------+------------------+
    |           Orchestration Layer               |
    |                                             |
    |  Workflows    Cloud Composer    Direct Calls|
    |  (serverless)  (Airflow)       (Functions)  |
    +-----+----------+----------+----------------+
          |          |          |
          v          v          v
    +-----------+-----------+-----------+
    |           Execution Layer         |
    |                                   |
    | BigQuery  Dataflow  Dataproc     |
    | Cloud Run  Batch    Cloud Funcs  |
    +-----------------------------------+
```

### Core Automation Services

| Service | Type | Description |
|---------|------|-------------|
| **Cloud Scheduler** | Time-based trigger | Fully managed cron job scheduler |
| **Pub/Sub** | Message broker | Asynchronous message passing between services |
| **Eventarc** | Event router | Routes events from GCP services to targets |
| **Cloud Functions** | Event handler | Lightweight compute triggered by events |
| **Workflows** | Orchestrator | Serverless workflow execution |
| **Cloud Composer** | Orchestrator | Managed Apache Airflow |
| **Cloud Tasks** | Task queue | Distributed task execution with rate limiting |

---

## Automation Patterns

### Pattern 1: Time-Driven Automation (Cloud Scheduler)

```
Cloud Scheduler (cron: 0 2 * * *)
    |
    +--> Target: HTTP (Cloud Run / Cloud Functions / Workflows)
    |
    +--> Target: Pub/Sub (topic message)
    |
    +--> Target: App Engine HTTP
```

**Cloud Scheduler Features:**
- Unix-cron format scheduling (minimum granularity: 1 minute)
- Targets: HTTP/HTTPS, Pub/Sub, App Engine HTTP
- Retry configuration: max retry duration, min/max backoff
- OAuth/OIDC authentication for HTTP targets
- Time zone support
- Pause/resume jobs

**Example: Schedule a BigQuery query daily**
```bash
gcloud scheduler jobs create http daily-etl \
  --schedule="0 2 * * *" \
  --uri="https://REGION-PROJECT.cloudfunctions.net/run-bq-query" \
  --http-method=POST \
  --oidc-service-account-email=sa@project.iam.gserviceaccount.com
```

### Pattern 2: Event-Driven Automation (Eventarc)

```
Event Source                    Eventarc               Target
+-----------+                 +----------+          +----------+
| GCS       | -- object.create --> | Filter | --> | Workflows |
| BigQuery  | -- audit.log ------> |        | --> | Cloud Run |
| Pub/Sub   | -- message.publish ->|        | --> | Functions |
| Custom    | -- direct event ---> |        | --> | GKE       |
+-----------+                 +----------+          +----------+
```

**Eventarc Event Types:**
- **Cloud Audit Logs**: Trigger on API calls to any GCP service
- **Direct Events**: Native events from GCS, Firebase, Pub/Sub
- **Third-party Events**: Via Pub/Sub integration

**Example: Process files on upload**
```bash
gcloud eventarc triggers create process-upload \
  --destination-workflow=process-file-workflow \
  --event-filters="type=google.cloud.storage.object.v1.finalized" \
  --event-filters="bucket=my-data-bucket" \
  --service-account=sa@project.iam.gserviceaccount.com
```

### Pattern 3: Pub/Sub-Driven Pipeline

```
Data Source --> Pub/Sub Topic --> Subscription --> Consumer
                    |
                    +--> Push subscription --> Cloud Run / Functions
                    |
                    +--> Pull subscription --> Dataflow
                    |
                    +--> BigQuery subscription --> BigQuery table
                    |
                    +--> Export subscription --> GCS
```

**Pub/Sub as Orchestration Glue:**
- Decouple producers from consumers
- At-least-once delivery guarantee
- Fan-out: Multiple subscriptions per topic
- Dead-letter topics for failed messages
- Message ordering (with ordering keys)
- Exactly-once delivery (with Cloud Dataflow or exactly-once mode)

### Pattern 4: Chained Event Pipeline

```
Cloud Scheduler
    |
    v (Pub/Sub message)
Cloud Run: Query Runner
    |
    v (Pub/Sub message on completion)
Cloud Run: Chart Creator
    |
    v (GCS object.create event via Eventarc)
Cloud Run: Notifier
    |
    v (email notification)
```

### Pattern 5: Composer-Orchestrated Automation

```python
# DAG example: Daily ETL pipeline
with DAG('daily_etl', schedule_interval='0 2 * * *') as dag:
    
    extract = GCSToBigQueryOperator(
        task_id='extract',
        bucket='raw-data',
        source_objects=['data/*.csv'],
        destination_project_dataset_table='project.raw.table'
    )
    
    transform = BigQueryInsertJobOperator(
        task_id='transform',
        configuration={'query': {'query': 'SELECT ... FROM raw.table', ...}}
    )
    
    validate = BigQueryCheckOperator(
        task_id='validate',
        sql='SELECT COUNT(*) FROM transformed.table WHERE date = CURRENT_DATE()'
    )
    
    notify = SlackWebhookOperator(
        task_id='notify',
        message='ETL complete'
    )
    
    extract >> transform >> validate >> notify
```

---

## Orchestration Tool Comparison

### Comprehensive Comparison Matrix

| Feature | Cloud Scheduler | Eventarc | Workflows | Composer | Cloud Functions |
|---------|----------------|----------|-----------|----------|-----------------|
| **Type** | Trigger | Event Router | Orchestrator | Orchestrator | Compute |
| **Serverless** | Yes | Yes | Yes | No | Yes |
| **Scheduling** | Cron-based | Event-based | Via Scheduler | Built-in (cron) | Via triggers |
| **Dependencies** | None | None | Sequential/parallel steps | DAG-based | None |
| **Retry** | Configurable | At-least-once | Built-in (try/retry) | Task-level | Built-in |
| **State** | Stateless | Stateless | Stateful (1 year) | Stateful (DB) | Stateless |
| **Max duration** | N/A | N/A | 1 year | Unlimited | 60 min (2nd gen) |
| **Cost when idle** | $0.10/job/month | $0 | $0 | $300+/month | $0 |
| **Best for** | Cron triggers | Event routing | Service chains | Complex DAGs | Event handlers |

### Decision Framework

```
Is the pipeline complex (>5 tasks, dependencies, branching)?
  |
  YES --> Do you need Airflow-specific features (backfill, XCom, sensors)?
  |         |
  |         YES --> Cloud Composer
  |         NO  --> Workflows
  |
  NO --> Is it triggered by an event?
          |
          YES --> Is processing needed?
          |        |
          |        YES --> Cloud Functions / Cloud Run
          |        NO  --> Eventarc (route directly)
          |
          NO --> Is it on a schedule?
                  |
                  YES --> Cloud Scheduler --> target (Workflows/Functions/Pub/Sub)
                  NO  --> Manual trigger (API/gcloud)
```

---

## Tradeoffs

### Time-Driven vs Event-Driven

| Aspect | Time-Driven | Event-Driven |
|--------|-------------|-------------|
| **Trigger** | Clock/cron | System event |
| **Latency** | Minutes (schedule granularity) | Seconds (event delivery) |
| **Resource usage** | May run with no data | Only runs when events occur |
| **Predictability** | Highly predictable | Varies with event volume |
| **Backpressure** | N/A | Must handle burst events |
| **Idempotency** | Important (retry on failure) | Critical (events can duplicate) |
| **Monitoring** | Simple (cron success/failure) | Complex (event delivery, processing) |
| **Cost** | Fixed (predictable) | Variable (event-proportional) |

### Tight vs Loose Coupling

| Approach | Tight Coupling | Loose Coupling |
|----------|---------------|----------------|
| **Pattern** | Direct HTTP calls | Pub/Sub messages |
| **Reliability** | Single failure breaks chain | Services independent |
| **Scalability** | Limited by slowest service | Each service scales independently |
| **Debugging** | Easier (linear flow) | Harder (distributed tracing) |
| **Example** | Workflows direct HTTP | Pub/Sub + Cloud Functions |

---

## Pricing & Cost Optimization

| Service | Pricing | Free Tier |
|---------|---------|-----------|
| **Cloud Scheduler** | $0.10/job/month | 3 jobs free per account |
| **Eventarc** | Free (Pub/Sub charges apply for message delivery) | N/A |
| **Pub/Sub** | $40/TiB ingested; $0/TiB delivered (first 10 GiB) | 10 GiB/month |
| **Cloud Functions** | Per invocation + compute time | 2M invocations/month |
| **Workflows** | $0.01/1000 internal steps; $0.025/1000 external calls | 5,000 steps/month |
| **Cloud Composer** | Per environment (compute + DB + storage) | None |

### Cost Optimization Strategies

1. **Use Cloud Scheduler + Workflows instead of Composer for simple pipelines** -- Save $300+/month
2. **Use Pub/Sub dead-letter topics** -- Avoid infinite retries and associated costs
3. **Batch events** -- Process multiple events in a single Cloud Function invocation (batch triggers)
4. **Use event filters** -- Eventarc filters reduce unnecessary function invocations
5. **Right-size Cloud Functions** -- Match memory/CPU to actual usage
6. **Use Pub/Sub BigQuery subscription** -- Skip Dataflow for simple Pub/Sub to BigQuery ingestion

---

## Limitations & Quotas

### Cloud Scheduler
- Max 500 jobs per project
- Minimum schedule: 1 minute
- Max message body: 10 MB (Pub/Sub), 1 MB (HTTP)
- Retry: max 5 retries per attempt

### Eventarc
- Max 50 triggers per GCS bucket (Audit Log based)
- Event size: max Workflows argument size for Workflows targets
- Deduplication window: 24 hours for Workflows targets
- Delivery: at-least-once (no exactly-once guarantee)

### Pub/Sub
- Max message size: 10 MB
- Max throughput: 1 GiB/s per project per region (adjustable)
- Max subscriptions per topic: 10,000
- Message retention: max 31 days
- Acknowledgement deadline: max 600 seconds

### Cloud Functions
- Max execution time: 60 minutes (2nd gen)
- Max memory: 32 GiB
- Max concurrent instances: 3,000 per function
- Max deployment size: 100 MB (compressed), 500 MB (uncompressed)

---

## Security & Compliance

- **Cloud Scheduler**: OAuth/OIDC for HTTP targets; Pub/Sub IAM for Pub/Sub targets
- **Eventarc**: Service account for trigger; IAM permissions on target services
- **Pub/Sub**: IAM publisher/subscriber roles; VPC-SC support; CMEK for message encryption
- **Cloud Functions**: IAM invoker role; VPC connector for private resources; Secret Manager integration
- **Workflows**: Service account authentication; VPC-SC; private endpoints via Service Directory

### Best Practice: Least Privilege
- Create dedicated service accounts for each automation component
- Grant only the permissions needed (e.g., Pub/Sub Publisher for scheduler, BigQuery Job User for functions)
- Use Workload Identity for GKE-based consumers

---

## Operational Excellence & Reliability

### Reliability Patterns

1. **Dead-letter topics** -- Route unprocessable Pub/Sub messages to a dead-letter topic after max retries
2. **Idempotent consumers** -- Design all event handlers to handle duplicate events safely
3. **Exponential backoff** -- Configure retry with exponential backoff on all components
4. **Circuit breaker** -- Use Pub/Sub acknowledgement deadline and retry policies to avoid overwhelming downstream services
5. **Monitoring and alerting** -- Set up alerts for: Scheduler job failures, Pub/Sub undelivered message count, Function error rate, Workflow execution failures

### Idempotency Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **Deduplication table** | Store processed event IDs in BigQuery | Event-driven BigQuery loads |
| **MERGE instead of INSERT** | Upsert logic prevents duplicates | Batch processing with retries |
| **Conditional writes** | Check if output exists before writing | File processing |
| **Idempotent API calls** | Use client-supplied request IDs | API-based automation |
| **Partition overwrite** | WRITE_TRUNCATE a specific partition | Daily batch ETL |

### Monitoring Dashboard

| Metric | Service | Alert Threshold |
|--------|---------|-----------------|
| Job execution status | Cloud Scheduler | Any failure |
| Undelivered messages | Pub/Sub | > 0 for 5 minutes |
| Oldest unacked message age | Pub/Sub | > 10 minutes |
| Function execution errors | Cloud Functions | Error rate > 1% |
| Workflow execution failures | Workflows | Any failure |
| DAG run failures | Composer | Any failure |

---

## Best Practices

1. **Use event-driven when data freshness matters** -- File uploads, real-time streams, CDC
2. **Use time-driven for predictable batch workloads** -- Daily ETL, weekly reports, monthly aggregations
3. **Decouple with Pub/Sub** -- Place Pub/Sub between producers and consumers for reliability and scalability
4. **Implement dead-letter handling** -- Never silently drop failed messages
5. **Make all handlers idempotent** -- Events and schedules can trigger duplicate executions
6. **Use Eventarc for GCP-native events** -- Cleaner than manually creating Pub/Sub topics for GCS/BigQuery events
7. **Prefer Workflows over function chains** -- Explicit orchestration is more maintainable than implicit function-to-function chains
8. **Use Cloud Scheduler for the "when"; Workflows for the "what"** -- Scheduler triggers the workflow; the workflow defines the logic
9. **Monitor end-to-end pipeline latency** -- Track from event generation to final output, not just individual step duration
10. **Test automation with manual triggers** -- Cloud Scheduler supports "Force Run"; Workflows supports console/CLI execution

---

## Alternatives & Comparison

| Scenario | Recommended Pattern |
|----------|-------------------|
| Daily BigQuery ETL with 3 steps | Cloud Scheduler --> Workflows --> BigQuery |
| Process files on GCS upload | Eventarc --> Workflows --> Document AI/BigQuery |
| Complex multi-service pipeline with backfills | Cloud Composer |
| Real-time stream processing | Pub/Sub --> Dataflow --> BigQuery |
| Batch job automation (start VMs, run, stop) | Cloud Scheduler --> Workflows --> Compute Engine/Batch |
| ML model retraining weekly | Cloud Scheduler --> Vertex AI Pipelines |
| Cross-project data sync | Pub/Sub (cross-project topic) --> Cloud Functions |
| Alert on BigQuery table update | Eventarc (Audit Log) --> Cloud Functions --> notification |

---

## Exam Tips & Pitfalls

1. **Cloud Scheduler is a trigger, NOT an orchestrator** -- It fires at a schedule but does not manage dependencies or monitor execution.
2. **Eventarc delivers at-least-once** -- Design consumers for duplicate event handling. The deduplication window for Workflows is 24 hours.
3. **Pub/Sub vs Eventarc** -- Eventarc uses Pub/Sub under the hood but provides declarative event routing. Prefer Eventarc for GCP-native events; use Pub/Sub directly for custom events.
4. **Cloud Functions vs Cloud Run for event handling** -- Functions for simple event handlers; Cloud Run for complex processing, longer execution, or container-based workloads.
5. **Workflows + Cloud Scheduler is the "serverless Composer"** -- For simple pipelines, this combination replaces Composer at a fraction of the cost.
6. **Idempotency is always tested on the exam** -- If a question mentions retries, the correct answer involves idempotent design.
7. **Dead-letter topics are exam favorites** -- Know how to configure dead-letter topics on Pub/Sub subscriptions (max delivery attempts, dead-letter topic).
8. **Eventarc can trigger Workflows directly** -- No need for an intermediate Cloud Function to trigger a workflow on a GCS event.
9. **Cloud Scheduler free tier is 3 jobs per account** -- Not per project. Additional jobs cost $0.10/month each.
10. **Pub/Sub ordering is optional** -- Only messages with the same ordering key are delivered in order. Without ordering keys, delivery is unordered.
11. **Cloud Tasks vs Pub/Sub** -- Cloud Tasks for HTTP target tasks with rate limiting and deduplication. Pub/Sub for general messaging. Cloud Tasks is NOT typically used for data pipeline orchestration.

---

## References

- [Cloud Scheduler Overview](https://docs.cloud.google.com/scheduler/docs)
- [Cloud Scheduler + Cloud Functions Tutorial](https://docs.cloud.google.com/scheduler/docs/tut-gcf-pub-sub)
- [Eventarc Overview](https://docs.cloud.google.com/eventarc/docs/overview)
- [Trigger Workflows with Eventarc](https://docs.cloud.google.com/workflows/docs/trigger-workflow-eventarc)
- [Pub/Sub Event-Driven Cloud Run Functions](https://docs.cloud.google.com/run/docs/tutorials/pubsub-eventdriven)
- [Eventarc BigQuery Processing Pipeline](https://docs.cloud.google.com/eventarc/standard/docs/run/bigquery)
- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [Choose Between Workflows and Composer](https://docs.cloud.google.com/workflows/docs/choose-orchestration)
- [Dataproc Workflow Schedule Solutions](https://docs.cloud.google.com/dataproc/docs/concepts/workflows/workflow-schedule-solutions)
- [Pipeline Orchestration with Cloud Data Fusion](https://docs.cloud.google.com/data-fusion/docs/concepts/orchestrate-pipelines)
- [Orchestrate BigQuery Workloads](https://docs.cloud.google.com/bigquery/docs/orchestrate-workloads)

---

# 20. CI/CD for Data Pipelines

## Executive Summary

CI/CD (Continuous Integration / Continuous Deployment) for data pipelines applies software engineering practices to data workloads -- version controlling SQL, testing transformations, automating deployments, and managing environments. On GCP, the key tools are Cloud Build (CI/CD automation), Dataform (SQL version control and testing), Artifact Registry (storing build artifacts), Cloud Deploy (CD for GKE/Cloud Run), and standard Git workflows. The exam expects you to understand how to test data pipelines, deploy them safely, manage SQL as code, and implement GitOps patterns for data infrastructure.

---

## Architecture

### CI/CD Pipeline for Data Workloads

```
Developer
    |
    v
Git Repository (GitHub / GitLab / Bitbucket / Cloud Source Repos)
    |
    +--> Push to branch --> Cloud Build Trigger
                              |
                              v
                        CI Pipeline
                        +-- Step 1: Lint SQL / Python code
                        +-- Step 2: Run unit tests
                        +-- Step 3: Build container (if needed)
                        +-- Step 4: Push to Artifact Registry
                        +-- Step 5: Run integration tests
                              |
                              v
                        CD Pipeline
                        +-- Step 6: Deploy to staging
                        +-- Step 7: Run validation tests
                        +-- Step 8: Promote to production
                              |
                              v
                        Production Environment
                        (BigQuery, Dataflow, Dataproc, Composer)
```

### Data Pipeline-Specific CI/CD Concerns

| Concern | Software CI/CD | Data Pipeline CI/CD |
|---------|---------------|-------------------|
| **Artifacts** | Container images, binaries | SQL queries, DAGs, Beam pipelines, Spark jars |
| **Testing** | Unit, integration, E2E | Data quality, schema validation, business rule checks |
| **Deployment** | Rolling update, canary | Schema migration, query update, DAG deployment |
| **Rollback** | Revert container version | Revert query, restore table snapshot, time travel |
| **Environment parity** | Dev/staging/prod containers | Dev/staging/prod datasets, separate projects |

---

## Core CI/CD Tools on GCP

### Cloud Build

Cloud Build is GCP's serverless CI/CD platform that executes build steps defined in `cloudbuild.yaml`.

```yaml
# cloudbuild.yaml for a Dataflow pipeline
steps:
  # Step 1: Run unit tests
  - name: 'python:3.11-slim'
    id: 'test'
    entrypoint: /bin/sh
    args:
      - -c
      - 'pip install -r requirements.txt && python -m pytest tests/ -v'

  # Step 2: Build container image
  - name: 'gcr.io/cloud-builders/docker'
    id: 'build'
    args: ['build', '-t', 'us-central1-docker.pkg.dev/$PROJECT_ID/repo/pipeline:$SHORT_SHA', '.']

  # Step 3: Push to Artifact Registry
  - name: 'gcr.io/cloud-builders/docker'
    id: 'push'
    args: ['push', 'us-central1-docker.pkg.dev/$PROJECT_ID/repo/pipeline:$SHORT_SHA']

  # Step 4: Deploy Dataflow Flex Template
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    id: 'deploy'
    entrypoint: gcloud
    args:
      - dataflow
      - flex-template
      - run
      - pipeline-$SHORT_SHA
      - --template-file-gcs-location=gs://templates/pipeline.json
      - --region=us-central1
```

**Cloud Build Features:**
- Serverless -- no infrastructure to manage
- Build triggers on Git push, tag, PR
- Custom builders (custom Docker images for build steps)
- Private pools for VPC-SC compliance
- Build approval gates (manual approval before deployment)
- Substitution variables ($PROJECT_ID, $SHORT_SHA, $BRANCH_NAME)

### Dataform for SQL CI/CD

Dataform provides native version control, testing, and deployment for SQL transformations:

```
Git Repository (connected to Dataform)
    |
    +--> Development Workspace (per developer)
    |         |
    |         +--> Write SQLX files
    |         +--> Test locally (compiled graph)
    |         +--> Push to branch
    |
    +--> Release Configuration (e.g., production)
    |         |
    |         +--> Compilation result (snapshot of code)
    |         +--> Version pinning (Git commitish)
    |
    +--> Workflow Configuration (scheduling)
              |
              +--> Scheduled execution (cron)
              +--> OR triggered via Workflows / Composer
```

**Dataform CI/CD Features:**
- **Git integration**: GitHub, GitLab, Bitbucket, Azure DevOps
- **Development workspaces**: Isolated work environments per developer
- **Assertions**: Data quality tests that run with every execution
- **Release configurations**: Pin to specific Git commits for reproducibility
- **Workflow configurations**: Schedule executions with cron expressions
- **Compilation results**: Immutable snapshots of SQL workflows

### Artifact Registry

- Store container images for Dataflow Flex Templates
- Store Python packages (PyPI) for custom Composer dependencies
- Store Maven/Gradle artifacts for Java Beam pipelines
- Regional and multi-regional repositories
- IAM-based access control
- Vulnerability scanning for container images

---

## Testing Data Pipelines

### Test Pyramid for Data Pipelines

```
                    /\
                   /  \
                  / E2E \          End-to-end pipeline tests
                 /________\        (staging environment)
                /          \
               / Integration \     Integration tests
              /______________\     (mock services, test datasets)
             /                \
            /    Unit Tests     \   Unit tests
           /____________________\   (individual functions, transforms)
```

### Testing Strategies by Pipeline Type

| Pipeline Type | Unit Test | Integration Test | E2E Test |
|--------------|-----------|-----------------|----------|
| **BigQuery SQL** | Dataform assertions | Test against dev dataset | Run full workflow in staging |
| **Dataflow** | Test DoFns individually | TestPipeline with DirectRunner | Deploy to staging with sample data |
| **Dataproc Spark** | Test functions with pytest/ScalaTest | Local Spark with sample data | Submit to staging cluster |
| **Composer DAGs** | Parse DAGs, test Python logic | Test operators individually | Run DAG in staging environment |

### Dataform Assertions (SQL Tests)

```sql
-- definitions/assertions/assert_no_nulls.sqlx
config {
  type: "assertion",
  database: "project",
  schema: "dataset",
  tags: ["data-quality"]
}

SELECT * FROM ${ref("customers")}
WHERE customer_id IS NULL
   OR email IS NULL
-- Returns rows that violate the assertion (should return 0 rows)
```

**Built-in Assertion Types:**
- `uniqueKey`: Verify column uniqueness
- `nonNull`: Verify columns are not null
- `rowConditions`: Custom SQL conditions per row
- Manual assertions: Custom SQL queries

### Dataflow Testing

```python
# Unit test for a DoFn
def test_parse_json():
    with TestPipeline() as p:
        input = p | beam.Create(['{"name": "Alice", "age": 30}'])
        output = input | beam.ParDo(ParseJsonFn())
        assert_that(output, equal_to([{'name': 'Alice', 'age': 30}]))

# Integration test with DirectRunner
def test_pipeline():
    with TestPipeline() as p:
        input = p | beam.io.ReadFromText('test_data.csv')
        output = input | MyTransform()
        output | beam.io.WriteToText('output')
```

### BigQuery SQL Testing Patterns

1. **Test against dev dataset**: Run queries against a dev copy of production data
2. **Use table decorators for time travel**: Test against historical data snapshots
3. **Assert row counts**: Verify expected row counts after transformations
4. **Schema validation**: Check that output schema matches expected schema
5. **Data diff**: Compare output against a known-good baseline

---

## Deployment Strategies

### Strategy 1: Blue-Green for Data Pipelines

```
Blue (current production)          Green (new version)
+-------------------+              +-------------------+
| BigQuery dataset  |              | BigQuery dataset  |
| "prod"            |              | "prod_v2"         |
+-------------------+              +-------------------+
        |                                   |
Verify green is correct           Switch views/aliases
        |                                   |
        +-- Swap prod alias to green -------+
```

### Strategy 2: Canary for Streaming Pipelines

```
Production Dataflow Job (90% traffic)
    |
    +--> Pub/Sub subscription (main)
    |
Canary Dataflow Job (10% traffic)
    |
    +--> Pub/Sub subscription (canary)
    |
Compare output quality --> Promote or rollback
```

### Strategy 3: Shadow (Parallel) Deployment

```
Production Pipeline (writes to prod tables)
    |
Shadow Pipeline (writes to shadow tables, same input)
    |
Compare results --> If match, swap shadow to production
```

### Strategy 4: GitOps for DAG Deployment

```
Developer --> PR to main branch
    |
    v
Cloud Build Trigger
    |
    +--> Lint DAGs (airflow dags test)
    +--> Run unit tests
    +--> Deploy to staging GCS bucket
    +--> Run staging validation
    +--> Deploy to production GCS bucket
```

---

## Tradeoffs

| Approach | Strengths | Weaknesses |
|----------|-----------|------------|
| **Dataform for SQL CI/CD** | Built-in Git, assertions, scheduling | BigQuery-only; limited to SQL |
| **Cloud Build + custom scripts** | Flexible, any pipeline type | More setup required; custom test infrastructure |
| **Composer DAG CI/CD** | Test DAGs end-to-end | Complex; requires staging Composer environment |
| **Terraform for infra-as-code** | Reproducible infrastructure | Learning curve; state management |
| **GitOps** | Declarative, auditable, rollback-friendly | Requires Git discipline; merge conflicts |

### Environment Strategies

| Strategy | Description | Cost | Isolation |
|----------|-------------|------|-----------|
| **Separate projects** | Dev, staging, prod in different GCP projects | High | Complete |
| **Separate datasets** | Dev, staging, prod datasets in same project | Medium | Partial |
| **Dataset suffixes** | `table_dev`, `table_staging`, `table_prod` | Low | Minimal |
| **Dataform compilation variables** | Different configs per environment | Low | Good |

---

## Pricing & Cost Optimization

| Service | Pricing | Free Tier |
|---------|---------|-----------|
| **Cloud Build** | $0.003/build-minute (default pool) | 120 build-minutes/day |
| **Artifact Registry** | $0.10/GB storage + network egress | 500 MB storage |
| **Cloud Deploy** | Free for delivery pipeline; underlying resource costs | N/A |
| **Dataform** | Free (included with BigQuery) | N/A |
| **Cloud Source Repositories** | $1/project-user/month; $0.10/GB storage | 5 users, 50 GB free |

### Optimization Tips

1. **Use Cloud Build caching** -- Cache Docker layers and dependencies between builds
2. **Use Dataform for SQL testing** -- Free; no additional infrastructure needed
3. **Run tests in parallel** -- Cloud Build supports parallel steps to reduce build time
4. **Use staging datasets instead of staging projects** -- Reduce infrastructure duplication cost
5. **Limit E2E test scope** -- Use sampled data for integration tests to reduce BigQuery costs
6. **Clean up test resources** -- Delete test datasets, tables, and Dataflow jobs after CI runs

---

## Limitations & Quotas

### Cloud Build
- Max 10 concurrent builds (default pool, adjustable)
- Max build duration: 24 hours (default pool)
- Max 100 build triggers per project
- Private pools: VPC-SC compliant but additional cost

### Dataform
- Max 1,000 actions per workflow invocation
- Git providers: GitHub, GitLab, Bitbucket, Azure DevOps
- No support for non-BigQuery warehouses

### Artifact Registry
- Max 10,000 container images per repository
- Max 5 TB per repository
- Vulnerability scanning for OS packages (not application dependencies)

---

## Security & Compliance

### CI/CD Security Best Practices

1. **Principle of least privilege**: Each Cloud Build step runs with specific IAM permissions; use dedicated service accounts per pipeline stage
2. **Separate CI/CD service accounts**: Do not use the default Compute Engine service account
3. **Private pools**: Use Cloud Build private pools for VPC-SC compliance and private network access
4. **Secret management**: Store credentials in Secret Manager; reference in Cloud Build with `--secret`
5. **Deployment approval**: Use Cloud Build manual approval gates for production deployments
6. **Binary authorization**: For container-based pipelines, require signed attestations before deployment
7. **Vulnerability scanning**: Enable Artifact Registry vulnerability scanning for container images
8. **Audit trail**: Cloud Build history + Git history provides complete audit trail for all changes

### Terraform + Cloud Build for Infrastructure

```yaml
# cloudbuild-tf-plan.yaml
steps:
  - name: 'hashicorp/terraform'
    args: ['init']
  - name: 'hashicorp/terraform'
    args: ['plan', '-out=tfplan']
  - name: 'hashicorp/terraform'
    args: ['show', '-json', 'tfplan']
    # Policy validation with OPA
  - name: 'openpolicyagent/opa'
    args: ['eval', '--data', 'policies/', '--input', 'tfplan.json', 'data.terraform.deny']
```

---

## Operational Excellence & Reliability

### GitOps Workflow for Data Pipelines

```
Feature Branch --> PR --> Code Review --> Merge to main
    |                                         |
    v                                         v
CI: Lint + Test + Build              CD: Deploy to staging --> Validate --> Deploy to prod
```

### Rollback Strategies

| Component | Rollback Method |
|-----------|----------------|
| **BigQuery SQL** | Re-execute previous Dataform release; BigQuery time travel |
| **Dataflow** | Deploy previous Flex Template version; drain current job |
| **Composer DAGs** | Revert GCS DAG bucket to previous version (Git history) |
| **Dataproc jobs** | Resubmit with previous JAR/PySpark version from Artifact Registry |
| **Infrastructure** | Terraform rollback to previous state; revert Git commit |

### Version Control for SQL

**Dataform Approach:**
```
repository/
  definitions/
    sources/
      raw_events.sqlx          # Source declarations
    staging/
      stg_events.sqlx          # Staging transformations
    marts/
      dim_customers.sqlx       # Business-level tables
      fct_orders.sqlx
    assertions/
      assert_unique_orders.sqlx # Data quality tests
  includes/
    constants.js               # Reusable variables
  dataform.json                # Project configuration
```

**Scheduled Queries + Git:**
```
sql/
  daily/
    etl_customers.sql
    etl_orders.sql
  weekly/
    agg_weekly_metrics.sql
deploy/
  deploy_scheduled_queries.sh  # Script to update BigQuery scheduled queries
```

---

## Best Practices

1. **Treat SQL as code** -- Version control all SQL in Git; use Dataform for BigQuery transformations
2. **Automate everything** -- CI/CD pipeline should lint, test, build, and deploy without manual intervention
3. **Test at multiple levels** -- Unit tests for functions, integration tests for pipeline steps, E2E tests for full pipelines
4. **Use environment separation** -- Dev, staging, and production environments with appropriate data isolation
5. **Implement data quality checks in CI** -- Dataform assertions, BigQuery row/count checks, schema validation
6. **Version Dataflow templates** -- Use Flex Templates with container image tags for versioned deployments
7. **Implement approval gates for production** -- Cloud Build manual approval or PR-based deployment triggers
8. **Use GitOps for Composer DAGs** -- CI/CD pipeline syncs DAGs from Git to GCS bucket; never edit DAGs directly
9. **Maintain deployment history** -- Cloud Build history, Artifact Registry versions, Git tags for traceability
10. **Test DAG integrity** -- Parse DAGs during CI to catch syntax errors before deployment

---

## Alternatives & Comparison

| Scenario | Recommended Approach |
|----------|---------------------|
| SQL transformation CI/CD | Dataform (built-in Git, assertions, releases) |
| Dataflow pipeline CI/CD | Cloud Build + Flex Templates + Artifact Registry |
| Composer DAG deployment | Cloud Build + GCS bucket sync |
| Infrastructure-as-code | Terraform + Cloud Build |
| BigQuery schema management | Dataform or Terraform BigQuery provider |
| ML pipeline CI/CD | Vertex AI Pipelines + Cloud Build |
| Multi-cloud CI/CD | GitHub Actions / GitLab CI (external) + GCP deployment |

---

## Exam Tips & Pitfalls

1. **Dataform is the answer for SQL version control** -- When the question mentions versioning SQL transformations, Dataform is the primary answer.
2. **Cloud Build is not Cloud Deploy** -- Cloud Build handles CI (build and test). Cloud Deploy handles CD (progressive delivery to targets). For data pipelines, Cloud Build often does both.
3. **Flex Templates vs Classic Templates** -- Flex Templates package as container images (versioned via Artifact Registry). Classic Templates package as JSON specs in GCS. Flex Templates are preferred for CI/CD.
4. **DAG deployment to Composer** -- DAGs are deployed by copying Python files to the GCS DAGs folder. CI/CD automates this via `gsutil cp` or `gcloud storage cp`.
5. **Testing data pipelines requires test data** -- The exam may ask about maintaining test datasets. Use BigQuery dataset copies, sampled data, or synthetic data generators.
6. **Dataform assertions run during execution** -- They are NOT separate CI steps. They run alongside the SQL workflow and halt on failure.
7. **Cloud Build private pools for VPC-SC** -- If the question mentions VPC Service Controls and CI/CD, the answer likely involves private pools.
8. **Rollback for BigQuery** -- BigQuery time travel (up to 7 days) allows querying previous table states. This is a form of rollback.
9. **GitOps = declarative + Git as source of truth** -- If the question describes "environments as code" or "Git-based deployment," the answer is GitOps with Cloud Build.
10. **Approval gates** -- Cloud Build supports manual approval. This is important for production deployments where human review is required.
11. **Dataform release configurations** -- Pin releases to specific Git commits (commitish). This ensures reproducibility and enables rollback by deploying a previous release.

---

## References

- [GitOps-style CI/CD with Cloud Build](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/gitops-cloud-build)
- [Cloud Build Overview](https://docs.cloud.google.com/build/docs/overview)
- [Cloud Build Configuration File Schema](https://docs.cloud.google.com/build/docs/build-config-file-schema)
- [Cloud Build Triggers](https://docs.cloud.google.com/build/docs/triggers)
- [Cloud Build Private Pools](https://docs.cloud.google.com/build/docs/private-pools/private-pools-overview)
- [Cloud Build Approval Gates](https://docs.cloud.google.com/build/docs/securing-builds/gate-builds-on-approval)
- [Dataform Overview](https://docs.cloud.google.com/dataform/docs/overview)
- [Dataform SQL Workflows](https://docs.cloud.google.com/dataform/docs/sql-workflows)
- [Dataform Assertions](https://docs.cloud.google.com/dataform/docs/assertions)
- [Dataform Release Configurations](https://docs.cloud.google.com/dataform/docs/release-configurations)
- [Artifact Registry Overview](https://docs.cloud.google.com/artifact-registry/docs/overview)
- [Cloud Deploy Overview](https://docs.cloud.google.com/deploy/docs/overview)
- [Cloud Deploy Canary Deployment](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary)
- [Managing Infrastructure as Code with Terraform and Cloud Build](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)
- [Business Continuity with CI/CD on Google Cloud](https://docs.cloud.google.com/architecture/business-continuity-with-cicd-on-google-cloud)
- [Security Foundations Deployment Methodology](https://docs.cloud.google.com/architecture/blueprints/security-foundations/deployment-methodology)

