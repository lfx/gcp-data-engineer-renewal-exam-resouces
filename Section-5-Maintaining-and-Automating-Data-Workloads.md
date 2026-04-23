# Section 5: Maintaining and Automating Data Workloads (~15%)

---

# 50. Scheduling and Orchestrating Jobs

## Executive Summary

GCP offers multiple mechanisms for scheduling and orchestrating data pipeline jobs, each suited to different complexity levels. **Cloud Scheduler** provides simple cron-based triggers for HTTP endpoints, Pub/Sub topics, and App Engine apps. **Cloud Composer** (managed Apache Airflow) handles complex multi-step workflows with dependencies. **BigQuery scheduled queries** offer built-in recurring SQL execution via the Data Transfer Service. **Dataform workflow configurations** schedule SQL-based data transformations with release management. Understanding when to use each tool -- and how they integrate -- is essential for the Data Engineer exam.

---

## Architecture

### Scheduling Tools Comparison

```
Complexity / Features
  ^
  |  Cloud Composer (Airflow)
  |    - Full DAG orchestration
  |    - Cross-service dependencies
  |    - Retry/backfill/monitoring
  |
  |  Dataform Workflow Configs
  |    - SQL transformation pipelines
  |    - Release configurations
  |    - Tag-based execution
  |
  |  BigQuery Scheduled Queries
  |    - Recurring SQL (SELECT/DDL/DML)
  |    - Parameterized with @run_time/@run_date
  |    - Built on Data Transfer Service
  |
  |  Cloud Scheduler
  |    - Simple cron triggers
  |    - HTTP/Pub/Sub/App Engine targets
  |    - At-least-once delivery
  +-----------------------------------------> Simplicity
```

### 1. Cloud Scheduler

**Purpose**: Fully managed enterprise-grade cron job scheduler.

**Architecture**:
- Creates cron jobs that fire at defined times/intervals
- Targets: HTTP/S endpoints, Pub/Sub topics, App Engine HTTP apps
- Uses unix-cron format: `minute hour day-of-month month day-of-week`
- "At least once" delivery (targets must be idempotent)
- Automatic retry with exponential backoff

**Key Features**:
- Regional service (available in all supported GCP regions for HTTP/Pub/Sub targets)
- App Engine target must be in same project and region
- Retry policy configurable (max retries, backoff, deadline)
- No App Engine deployment required for HTTP/Pub/Sub targets

### 2. Cloud Composer (Managed Airflow)

**Purpose**: Complex workflow orchestration with dependencies across GCP services.

**Architecture**:
- Managed Apache Airflow environment (Composer 1, 2, or 3)
- DAGs (Directed Acyclic Graphs) define task dependencies
- Operators: BigQueryOperator, DataflowOperator, DataprocOperator, GCSOperator, etc.
- Scheduler evaluates DAGs and triggers tasks based on schedule and dependencies
- DAGs stored in GCS bucket (`/dags` folder)

**Key Features**:
- `schedule_interval` supports cron expressions, timedelta, or preset strings
- Sensors wait for external conditions (file arrival, Pub/Sub message)
- XComs for inter-task communication
- Task retries, SLAs, and alerting built-in
- Backfill support for historical runs

### 3. BigQuery Scheduled Queries

**Purpose**: Recurring SQL query execution without external orchestration.

**Architecture**:
- Built on BigQuery Data Transfer Service
- Supports GoogleSQL SELECT, DDL, and DML statements
- Parameterized with `@run_time` (TIMESTAMP) and `@run_date` (DATE)
- Destination table can use `{run_date}` and `{run_time}` templates
- Write disposition: APPEND or TRUNCATE

**Key Features**:
- Schedule formats: `every 24 hours`, `every monday 09:00`, `1st sunday of sep,oct,nov 00:00`
- Minimum interval: 5 minutes
- Can run as service account or user credentials
- On-demand execution supported (no schedule, run manually)
- CMEK support for encrypted destination tables

### 4. Dataform Schedules

**Purpose**: Schedule SQL-based data transformation workflows in BigQuery.

**Scheduling Methods**:

| Method | Goal | Trigger Type |
|--------|------|-------------|
| Workflow configurations | Standard, time-based production runs | Time-based (cron) |
| Workflows + Cloud Scheduler | Lightweight serverless orchestration alongside other APIs | Time-based or event-driven |
| Managed Airflow (Composer) | Complex pipelines with dependencies outside BigQuery | Time-based or event-driven |
| Cloud Build triggers | Automate releases after Git push | Event-driven |

**Workflow Configurations**:
- Select release configuration, workflow actions, and schedule
- Execute all actions, selected actions, or tag-based selection
- Options: include dependencies, include dependents, full refresh
- Job priority: interactive (default) or batch
- Minimum 1-hour gap recommended between compilation and execution
- Max 100 unique service accounts per repository's workflow configurations

---

## Cron Pattern Reference

### Unix-Cron Format (Cloud Scheduler, Dataform)

```
* * * * *
| | | | |
| | | | +-- Day of week (0-7, SUN-SAT)
| | | +---- Month (1-12, JAN-DEC)
| | +------ Day of month (1-31)
| +-------- Hour (0-23)
+---------- Minute (0-59)
```

**Examples**:
- `0 9 * * 1-5` = 9 AM weekdays
- `*/15 * * * *` = every 15 minutes
- `0 0 1 * *` = midnight on the 1st of each month
- `30 16 * * 7` = 4:30 PM every Sunday

### BigQuery Schedule Format

```
every N hours|minutes|days
every day HH:MM
every monday|tuesday|... HH:MM
Nth day_of_week of month_list HH:MM
```

**Examples**:
- `every 24 hours`
- `every 3 hours`
- `every monday 09:00`
- `1st sunday of sep,oct,nov 00:00`

---

## Tradeoffs

| Tool | Pros | Cons | Best For |
|------|------|------|----------|
| Cloud Scheduler | Simple, serverless, cheap | No dependency management, no monitoring UI | Simple triggers, event-driven patterns |
| Cloud Composer | Full orchestration, dependencies, retry | Expensive, complex setup, overhead | Multi-step pipelines, cross-service deps |
| BQ Scheduled Queries | Zero infrastructure, built-in | BQ-only, no complex dependencies | Recurring SQL analytics, ETL |
| Dataform Workflow Configs | Integrated with Dataform, release management | BQ-only, limited to Dataform workflows | SQL transformation pipelines |
| Workflows + Scheduler | Serverless orchestration, lightweight | Less feature-rich than Composer | Simple multi-step API workflows |

---

## Pricing & Cost Optimization

### Cloud Scheduler
- **3 free jobs per account** per month
- **$0.10/job/month** after free tier
- Each execution attempt counts toward billing

### Cloud Composer
- **Composer 2/3**: Pay for environment resources (compute, database, web server, storage)
- **Typical costs**: $300-$1,000+/month for a small environment
- Cost optimization: Use smaller machine types, reduce worker count, use Composer 3 (auto-scaling)

### BigQuery Scheduled Queries
- **No additional charge** for scheduling
- Standard BigQuery query pricing applies (on-demand or capacity)
- Requires Data Transfer Service API enabled

### Dataform
- **No additional charge** for Dataform itself
- Standard BigQuery pricing for executed queries
- Composer costs if using Composer for scheduling

### Cost Optimization Tips

1. Use **BQ scheduled queries** for simple recurring SQL instead of spinning up Composer.
2. Use **Cloud Scheduler + Cloud Functions/Cloud Run** for lightweight event-driven patterns instead of Composer.
3. Right-size **Composer environments** -- don't over-provision workers.
4. Schedule **BQ queries at off-peak hours** for better on-demand slot availability.
5. Use **batch priority** for Dataform scheduled queries to reduce costs.

---

## Limitations & Quotas

### Cloud Scheduler
- Max 500 jobs per project (can be increased)
- Minimum execution frequency: 1 minute
- At-least-once delivery (may execute multiple times)
- App Engine targets limited to same project/region

### Cloud Composer
- DAG parse time limits (slow parsing degrades scheduler)
- Max DAG file size recommendations
- Environment startup time: 15-25 minutes
- Network connectivity required for GCP service access

### BigQuery Scheduled Queries
- Minimum schedule interval: **5 minutes**
- Queries running exactly on the hour may trigger multiple times (use off-the-hour schedules like 08:58 or 09:03)
- Must use GoogleSQL (legacy SQL not supported)
- Cannot configure notifications via CLI (use console or API)
- Parameterized destination tables require proper write disposition

### Dataform Workflow Configurations
- If a scheduled run doesn't finish before the next run, the next run is skipped and marked with error
- Max 100 unique service accounts per repository's workflow configurations
- Cannot use default Dataform service agent for workflow execution (must use custom service account or user credentials)

---

## Security & Compliance

### Authentication & Authorization

**Cloud Scheduler**:
- Service account for Pub/Sub and App Engine targets
- OAuth or OIDC tokens for HTTP targets
- `cloudscheduler.jobs.create` and target-specific permissions required

**Cloud Composer**:
- Environment service account controls GCP access
- DAG-level access control in Composer 2+
- Secrets management via Secret Manager or Airflow Variables

**BigQuery Scheduled Queries**:
- Can run as user credentials or service account
- Requires `bigquery.transfers.update` or `bigquery.jobs.create`
- Service account needs `bigquery.datasets.get` on target dataset

**Dataform**:
- Custom service account or Google Account user credentials
- `roles/dataform.editor` for running workflows
- Strict act-as mode recommended for scheduling security

### Best Security Practices

1. Use **service accounts** (not user credentials) for scheduled jobs in production.
2. Apply **least-privilege** IAM roles to service accounts.
3. Use **Secret Manager** for credentials in Composer DAGs.
4. Enable **VPC SC** for Composer environments handling sensitive data.

---

## Operational Excellence & Reliability

### Monitoring

- **Cloud Scheduler**: Job execution status in console, Cloud Monitoring metrics
- **Cloud Composer**: Airflow UI, Cloud Monitoring, DAG run history, task logs
- **BQ Scheduled Queries**: Transfer run history in console, email notifications, Pub/Sub notifications
- **Dataform**: Workflow invocation history, compilation results

### Reliability Patterns

1. **Idempotency**: All scheduled targets should handle duplicate executions gracefully.
2. **Retry configuration**: Configure retries with exponential backoff.
3. **Alerting**: Set up alerts for failed scheduled runs.
4. **Backfill**: Use Composer or BQ scheduled queries' backfill capabilities for missed runs.
5. **Dead-letter handling**: Use Pub/Sub dead-letter topics for failed message delivery.

---

## Best Practices

1. **Choose the simplest tool** that meets your requirements -- don't use Composer for simple recurring queries.
2. **Use off-the-hour schedules** for BigQuery scheduled queries to avoid duplicate triggers.
3. **Implement idempotent targets** for Cloud Scheduler (it provides at-least-once delivery).
4. **Parameterize BQ scheduled queries** with `@run_time` and `@run_date` for time-partitioned results.
5. **Use Dataform workflow configurations** for SQL transformation pipelines instead of ad-hoc BQ scheduled queries.
6. **Keep Composer DAGs lightweight** -- move heavy logic to operators, not Python code in the DAG file.
7. **Test DAGs locally** before deploying to Composer environments.
8. **Use tags in Dataform** for selective execution of workflow actions.
9. **Schedule compilation and execution separately** in Dataform -- keep at least 1 hour between them.
10. **Set up monitoring and alerting** for all scheduled jobs regardless of tool.

---

## Alternatives & Comparison

| Requirement | Recommended Tool |
|-------------|-----------------|
| Simple recurring SQL query | BigQuery Scheduled Queries |
| SQL transformation pipeline with dependencies | Dataform Workflow Configurations |
| Multi-service orchestration (BQ + Dataflow + GCS) | Cloud Composer |
| Simple API trigger on a schedule | Cloud Scheduler + Cloud Functions |
| Lightweight multi-step API workflow | Workflows + Cloud Scheduler |
| Event-driven pipeline (file arrival) | Cloud Composer (sensor) or Eventarc |
| CI/CD-triggered data pipeline | Cloud Build + Dataform |

---

## Exam Tips & Pitfalls

1. **Cloud Scheduler delivers "at least once"**: Targets MUST be idempotent. This is frequently tested.
2. **BQ scheduled queries use Data Transfer Service**: You must enable the BigQuery Data Transfer Service API. The exam may ask about prerequisites.
3. **Composer vs. Cloud Scheduler**: If the question mentions "complex dependencies" or "multi-step pipeline," the answer is Composer. If it says "simple cron trigger," it is Cloud Scheduler.
4. **Off-the-hour BQ schedules**: The exam may describe duplicate data issues and ask for the fix -- schedule at 08:58 instead of 09:00.
5. **Dataform scheduling methods**: Know the four methods (workflow configs, Workflows + Scheduler, Composer, Cloud Build) and when each is appropriate.
6. **Cron format**: The exam may present a cron expression and ask what schedule it represents, or vice versa.
7. **BQ scheduled query parameters**: `@run_time` is TIMESTAMP, `@run_date` is DATE. Destination table supports `{run_date}` and `{run_time}` template variables.
8. **Service accounts for scheduling**: Both BQ scheduled queries and Dataform require explicit service account configuration. The default Dataform service agent CANNOT be used for scheduled executions.
9. **Cloud Scheduler targets**: HTTP/S, Pub/Sub, App Engine. The exam may ask which target type to use for a given scenario.
10. **Cost optimization**: If the question asks about the cheapest way to schedule a recurring BQ query, the answer is BQ scheduled queries (no infrastructure cost), not Composer.

---

## References

- [Cloud Scheduler Overview](https://docs.cloud.google.com/scheduler/docs/overview)
- [Create Cloud Scheduler Jobs](https://docs.cloud.google.com/scheduler/docs/creating)
- [Cron Job Schedules](https://docs.cloud.google.com/scheduler/docs/configuring/cron-job-schedules)
- [BigQuery Scheduling Queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries)
- [Dataform Schedule Runs](https://docs.cloud.google.com/dataform/docs/schedule-runs)
- [Cloud Composer Writing DAGs](https://docs.cloud.google.com/composer/docs/composer-3/write-dags)
- [Cloud Composer DAG Best Practices](https://docs.cloud.google.com/composer/docs/composer-3/write-dags)
- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [BigQuery Data Transfer Service](https://docs.cloud.google.com/bigquery/docs/dts-introduction)

---

# 51. Repeatable Pipeline Patterns

## Executive Summary

Repeatable pipeline patterns are design strategies that enable data engineers to build, parameterize, version, and reuse data pipelines across environments and use cases. Key patterns include **Dataflow templates** (Classic and Flex) for reusable beam pipelines, **parameterized BigQuery queries** for flexible SQL execution, **reusable Composer DAGs** with shared libraries, **idempotent pipeline design** for reliable re-execution, and **pipeline versioning** via Docker images, Git, and infrastructure-as-code. Mastering these patterns is critical for building production-grade, maintainable data platforms.

---

## Architecture

### Pattern Overview

```
Repeatable Pipeline Patterns
  |
  +-- Templated Dataflow Jobs
  |     +-- Flex Templates (Docker-based, dynamic graph)
  |     +-- Classic Templates (JSON serialization, static graph)
  |
  +-- Parameterized Queries
  |     +-- BigQuery runtime parameters (@run_date, @run_time)
  |     +-- Dataform variables and environments
  |     +-- Composer Airflow variables and macros
  |
  +-- Reusable Composer DAGs
  |     +-- Shared Python libraries
  |     +-- Factory patterns for DAG generation
  |     +-- TriggerDagRunOperator for inter-DAG dependencies
  |
  +-- Idempotent Pipelines
  |     +-- WRITE_TRUNCATE for full refreshes
  |     +-- MERGE for incremental upserts
  |     +-- Deterministic output for same input
  |
  +-- Pipeline Versioning
        +-- Docker image tags (Flex Templates)
        +-- Git branches (Dataform, Composer)
        +-- Artifact Registry management
```

---

## 1. Templated Dataflow Jobs

### Flex Templates (Recommended for New Pipelines)

**Architecture**:
- Pipeline code packaged as Docker image in Artifact Registry
- Template spec file (JSON) stored in Cloud Storage
- On launch: Dataflow starts launcher VM, pulls Docker image, runs pipeline
- Execution graph built dynamically based on runtime parameters

**Key Advantages Over Classic Templates**:
- No `ValueProvider` interface required
- Dynamic pipeline graph construction
- Preprocessing on launcher VM during pipeline construction
- Docker image management (versioning via tags, secure sharing via Artifact Registry)
- Cross-project launching supported

**Example Workflow**:
```
Developer -> Build Docker Image -> Push to Artifact Registry
          -> Generate Flex Template Spec -> Store in GCS
Operator  -> Launch Flex Template with parameters -> Dataflow Job
```

### Classic Templates

**Architecture**:
- JSON serialization of the Dataflow execution graph
- Pipeline code must use `ValueProvider` interface for all runtime parameters
- Template file + dependencies staged to Cloud Storage
- Static job graph (cannot change based on parameters)

**ValueProvider Types**:

| Type | Description | Use When |
|------|-------------|----------|
| `RuntimeValueProvider` | Default. Value only available at pipeline execution time | Value unknown at template creation |
| `StaticValueProvider` | Value available during pipeline construction | Value known ahead of time |
| `NestedValueProvider` | Computes value from another ValueProvider | Derived values at runtime |

**Limitations**:
- Pub/Sub topics/subscriptions not supported as `ValueProvider` parameters
- `numberOfWorkerHarnessThreads` not supported
- Static execution graph -- cannot conditionally add pipeline stages

### Template Best Practices

1. **Use Flex Templates** for all new pipelines.
2. **Version templates** with Docker image tags (`v1.0`, `v1.1`, `latest`).
3. **Use Artifact Registry** for secure template sharing across projects.
4. **Add metadata** (parameter descriptions, validation) to template specs.
5. **Test templates** with different parameter combinations before production deployment.
6. **Use Google-provided templates** as starting points -- they are open source (Apache 2.0).

---

## 2. Parameterized Queries

### BigQuery Parameterized Scheduled Queries

**Built-in Parameters**:
- `@run_time`: TIMESTAMP of the scheduled run time
- `@run_date`: DATE of the scheduled run date
- `{run_date}` and `{run_time}`: Template variables for destination table names

**Example**:
```sql
-- Parameterized destination table: my_table_{run_date}
SELECT 
  customer_id,
  SUM(revenue) as daily_revenue
FROM `project.dataset.transactions`
WHERE DATE(transaction_time) = @run_date
GROUP BY customer_id
```

### Dataform Parameterized Queries

- **Compilation variables**: Set different values per environment (dev/staging/prod)
- **Schema suffix**: Append `_dev`, `_staging` to all dataset names
- **Table prefix**: Prepend environment identifiers
- **Release configurations**: Define compilation settings per environment

### Composer Airflow Variables and Macros

**Airflow Variables**:
```python
from airflow.models import Variable
project_id = Variable.get("project_id")
bucket_path = Variable.get("bucket_path")
```

**Jinja Templating**:
```python
# Access execution context via macros
query = """
SELECT * FROM `{{ var.value.project_id }}.dataset.table`
WHERE date = '{{ ds }}'
"""
```

**Built-in Macros**: `{{ ds }}` (execution date), `{{ ts }}` (timestamp), `{{ run_id }}`, `{{ dag_run.conf }}`

---

## 3. Reusable Composer DAGs

### Shared Library Pattern

Place reusable utility functions in a local Python library and import across DAGs:

```python
# /dags/utils/bq_helpers.py
def build_query(project_id, dataset, table, date):
    return f"SELECT * FROM `{project_id}.{dataset}.{table}` WHERE date = '{date}'"
```

```python
# /dags/my_dag.py
from utils.bq_helpers import build_query
```

### Factory Pattern for DAG Generation

Generate multiple similar DAGs from a single Python module:

```python
# /dags/generated_dags.py
from airflow import DAG
from airflow.operators.bash import BashOperator
from datetime import datetime

tables = ["users", "orders", "products"]

for table in tables:
    dag_id = f"process_{table}"
    dag = DAG(dag_id, start_date=datetime(2024, 1, 1), schedule_interval="@daily")
    task = BashOperator(task_id=f"process_{table}", bash_command=f"echo {table}", dag=dag)
    globals()[dag_id] = dag
```

### Inter-DAG Dependencies

| Pattern | Mechanism | Best For |
|---------|-----------|----------|
| TriggerDagRunOperator | Explicit triggering | Tight coupling between DAGs |
| Pub/Sub Sensor | Event-driven waiting | Loose coupling, external events |
| ExternalTaskSensor | Wait for specific task completion | Cross-DAG task dependencies |
| Shared artifact | File/table-based signaling | Data-driven dependencies |

### DAG Best Practices

1. **Each task should be idempotent** -- safe to re-run without side effects.
2. **Don't use SubDAGs** -- use TaskGroups instead.
3. **Put heavy logic in operators**, not inline Python.
4. **Limit DAG file count** -- 100 files with 100 DAGs each is better than 10,000 files with 1 DAG each.
5. **Use ZIP archives** for packaging DAGs with dependencies.
6. **Enable task retries** (`default_task_retries > 0`).
7. **Use KubernetesPodOperator/GKEStartPodOperator** for resource-heavy tasks.

---

## 4. Idempotent Pipeline Design

### Why Idempotency Matters

- Cloud Scheduler delivers "at least once"
- Airflow retries failed tasks
- Dataflow may replay elements
- Network failures cause duplicate submissions

### Idempotency Patterns

| Pattern | Implementation | When to Use |
|---------|---------------|-------------|
| **WRITE_TRUNCATE** | Overwrite entire table/partition | Full refresh ETL |
| **MERGE / UPSERT** | INSERT ON CONFLICT or MERGE statement | Incremental loads with updates |
| **Partition overwrite** | Write to date partition, overwrite on re-run | Date-partitioned pipelines |
| **Deduplication** | Add unique IDs, deduplicate on write | Streaming pipelines |
| **Deterministic naming** | Use run date/ID in output paths | File-based pipelines |
| **Tombstone markers** | Mark processed records, skip on re-run | Complex stateful pipelines |

### BigQuery Idempotency

```sql
-- Idempotent MERGE pattern
MERGE `project.dataset.target` T
USING `project.dataset.staging` S
ON T.id = S.id
WHEN MATCHED THEN
  UPDATE SET T.value = S.value, T.updated_at = CURRENT_TIMESTAMP()
WHEN NOT MATCHED THEN
  INSERT (id, value, updated_at) VALUES (S.id, S.value, CURRENT_TIMESTAMP())
```

### Dataflow Idempotency

- Use `Reshuffle` after sources for exactly-once semantics
- Streaming: Built-in deduplication with Pub/Sub message IDs
- Batch: Deterministic output file naming based on job parameters

---

## 5. Pipeline Versioning

### Dataflow Template Versioning

| Mechanism | Description |
|-----------|-------------|
| Docker image tags | `gcr.io/project/template:v1.0`, `:v1.1`, `:latest` |
| Artifact Registry | Manage template images with access control |
| Cloud Storage paths | `gs://templates/v1/`, `gs://templates/v2/` |
| Phased rollout | Different projects use different template versions |

### Dataform Versioning

- Git-based: branches (`main`, `develop`, `feature/*`)
- Release configurations tie to Git branches
- Compilation results are immutable snapshots

### Composer DAG Versioning

- DAGs stored in GCS bucket -- use CI/CD to deploy
- Version control via Git repository
- Blue-green deployment: switch DAG folder atomically
- Airflow serialized DAGs enable rollback

### Infrastructure as Code

- **Terraform**: Manage BigQuery datasets, Dataflow templates, Composer environments
- **Cloud Build**: CI/CD for template building and deployment
- **Artifact Registry**: Centralized artifact management

---

## Tradeoffs

| Pattern | Flexibility | Complexity | Reusability | Maintainability |
|---------|------------|------------|-------------|-----------------|
| Flex Templates | High (dynamic graph) | Medium | High | Good (Docker) |
| Classic Templates | Low (static graph) | High (ValueProvider) | Medium | Fair |
| Parameterized BQ Queries | Medium | Low | Medium | Good |
| Composer Factory DAGs | High | Medium | High | Medium |
| Dataform Configs | Medium | Low | High | Good |

---

## Pricing & Cost Optimization

- **Flex Templates**: Docker image storage in Artifact Registry (minimal cost). Launcher VM charged for startup time.
- **Classic Templates**: GCS storage for template files (minimal cost).
- **Reusable DAGs**: Reduces Composer environment count needed.
- **Idempotent pipelines**: May increase compute costs (full table scans for MERGE) but reduces data quality issues.
- **Pipeline versioning**: Artifact Registry storage costs are minimal.

### Optimization Tips

1. **Reuse templates** instead of deploying new pipelines for each use case.
2. **Use parameterized queries** to avoid creating duplicate BigQuery jobs.
3. **Generate DAGs programmatically** to reduce Composer overhead from many individual DAGs.
4. **Version templates with tags** to enable rollback without rebuilding.

---

## Limitations & Quotas

### Dataflow Templates
- Classic Templates: Static graph, limited by `ValueProvider` support
- Flex Templates: Launcher VM startup time (5-7 minutes)
- Max `maxNumWorkers`: 1,000

### Composer DAGs
- DAG parsing time impacts scheduler performance
- Large number of DAG files slows down the scheduler
- XCom size limits (use GCS for large data transfer between tasks)

### BigQuery Scheduled Queries
- Minimum interval: 5 minutes
- On-the-hour schedules may trigger multiple times
- Only GoogleSQL supported

---

## Security & Compliance

### IAM for Templates
- **Dataflow Service Account**: Manipulates GCP resources (VMs, etc.)
- **Worker Service Account**: Accesses pipeline data (sources, sinks)
- **Template users**: Need Artifact Registry read access + Dataflow job creation permissions

### Secret Management
- **Composer**: Use Airflow connections backed by Secret Manager
- **Dataflow**: Pass secrets via runtime parameters, not hardcoded
- **BigQuery**: Use service accounts with least-privilege access

---

## Operational Excellence & Reliability

1. **CI/CD pipelines** for template building, DAG deployment, and Dataform releases.
2. **Automated testing**: Unit tests for DAGs, integration tests for templates.
3. **Canary deployments**: Test new template versions on non-critical workloads first.
4. **Monitoring**: Track pipeline success/failure rates, latency, and data freshness.
5. **Alerting**: Configure alerts for failed jobs, SLA breaches, and data quality issues.

---

## Best Practices

1. **Build Flex Templates** for all reusable Dataflow pipelines. Classic Templates are legacy.
2. **Design for idempotency** from the start -- every pipeline stage should be safely re-runnable.
3. **Use MERGE/UPSERT** instead of INSERT for incremental loads to handle duplicates.
4. **Parameterize everything** that varies between environments (project IDs, dataset names, dates).
5. **Share code via libraries**, not copy-paste between DAGs.
6. **Version all pipeline artifacts** (templates, DAGs, configurations) in Git.
7. **Use factory patterns** to generate multiple similar DAGs from a single source.
8. **Tag Docker images** with semantic versions and maintain a `latest` tag for production.
9. **Test pipelines** with `--dryRun` (BigQuery) or `DirectRunner` (Dataflow) before production.
10. **Document parameters** in template metadata so non-developers can launch jobs.

---

## Alternatives & Comparison

| Requirement | Recommended Pattern |
|-------------|-------------------|
| Reusable Dataflow pipeline for non-developers | Flex Template with documented parameters |
| Recurring BQ aggregation | Parameterized scheduled query |
| Multi-team shared transformations | Dataform with shared libraries |
| Complex cross-service pipeline | Composer DAG with operators |
| Environment-specific pipeline configs | Dataform release configurations or Terraform |
| Streaming pipeline with version management | Flex Template with Docker image tags |

---

## Exam Tips & Pitfalls

1. **Flex vs. Classic Templates**: The exam will test that you know Flex Templates are preferred. Key differentiators: dynamic graph, no ValueProvider needed, Docker-based versioning.
2. **ValueProvider**: If a question mentions `ValueProvider`, it is about Classic Templates. Know the three types: Runtime, Static, Nested.
3. **Idempotency**: The exam loves questions about handling duplicate executions. Answer: WRITE_TRUNCATE, MERGE, or deduplication.
4. **BigQuery @run_date vs @run_time**: `@run_date` is DATE type, `@run_time` is TIMESTAMP type. Destination table templates use `{run_date}` (curly braces, not @).
5. **Composer DAG reuse**: The exam may ask how to avoid code duplication across DAGs -- answer: shared Python libraries or factory patterns.
6. **Template versioning**: Flex Templates use Docker image tags for versioning. Classic Templates use GCS paths.
7. **Cross-project template launching**: Both Classic and Flex Templates support launching jobs in a different project than the one owning the template.
8. **Pipeline as code**: If the exam asks about pipeline reproducibility, think: Git + Terraform + Artifact Registry + CI/CD.
9. **Dataflow template types**: The exam may ask about the "Dataflow template file in GCS" (Classic) vs. "Docker image in Artifact Registry" (Flex).
10. **Merge vs. Truncate**: If the question mentions "incremental updates with deduplication," the answer is MERGE. If it says "full refresh," the answer is WRITE_TRUNCATE.

---

## References

- [Dataflow Templates Overview](https://docs.cloud.google.com/dataflow/docs/concepts/dataflow-templates)
- [Creating Flex Templates](https://docs.cloud.google.com/dataflow/docs/guides/templates/using-flex-templates)
- [Creating Classic Templates](https://docs.cloud.google.com/dataflow/docs/guides/templates/creating-templates)
- [Google-Provided Templates](https://docs.cloud.google.com/dataflow/docs/guides/templates/provided-templates)
- [BigQuery Scheduling Queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries)
- [Dataform Schedule Runs](https://docs.cloud.google.com/dataform/docs/schedule-runs)
- [Composer Writing DAGs](https://docs.cloud.google.com/composer/docs/composer-3/write-dags)
- [Composer Launch Dataflow Pipelines](https://docs.cloud.google.com/composer/docs/composer-3/launch-dataflow-pipelines)
- [Dataflow Pipeline Best Practices](https://docs.cloud.google.com/dataflow/docs/guides/pipeline-best-practices)

---

# 52. BigQuery Editions

## Executive Summary

BigQuery offers three capacity-based editions -- **Standard**, **Enterprise**, and **Enterprise Plus** -- plus a pay-per-query **on-demand** model. Editions are a property of compute (reservations), not storage -- you can query any dataset regardless of edition. Each edition provides different features, SLAs, pricing, and slot management capabilities. The Standard edition is the most affordable but has significant feature restrictions (no BigQuery ML, no CMEK, no fine-grained security). Enterprise is the workhorse for most production workloads. Enterprise Plus adds managed disaster recovery, compliance controls (Assured Workloads), and the highest SLA. Understanding which features require which edition is critical for the certification exam.

---

## Architecture

### Edition Model

```
BigQuery Compute Model
  |
  +-- On-Demand Pricing (pay per TiB scanned)
  |     - No reservations required
  |     - Per-project slot limits with burst
  |     - 99.99% SLA
  |
  +-- Capacity-Based Pricing (editions)
        |
        +-- Standard Edition
        |     - Autoscaling only (no baseline)
        |     - Max 1,600 slots per reservation
        |     - 99.9% SLA
        |
        +-- Enterprise Edition
        |     - Autoscaling + Baseline
        |     - Commitment discounts (1yr/3yr)
        |     - 99.99% SLA
        |
        +-- Enterprise Plus Edition
              - Autoscaling + Baseline
              - Commitment discounts (1yr/3yr)
              - Managed Disaster Recovery
              - 99.99% SLA
```

### Key Concept: Editions Are Compute Properties

- Editions are set on **reservations**, not on projects or datasets.
- A project can use different editions in different regions.
- A project can mix on-demand and capacity-based billing across regions.
- You can query datasets regardless of how they are stored -- the edition controls compute features.

---

## Feature Comparison

### Administration Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **Pricing model** | Slot-hours (1 min minimum) | Slot-hours (1 min minimum) | Slot-hours (1 min minimum) | Per TiB processed |
| **SLA** | 99.9% | 99.99% | 99.99% | 99.99% |
| **Compute model** | Autoscaling only | Autoscaling + Baseline | Autoscaling + Baseline | On-demand |
| **Max reservation size** | 1,600 slots | Quota-based | Quota-based | N/A |
| **Max reservations per admin project** | 10 (up to 16,000 slots/org) | 200 | 200 | N/A |
| **Commitment plans** | None | 1yr (20% off), 3yr (40% off) | 1yr (20% off), 3yr (40% off) | N/A |
| **Assignments** | Project only | Project, Folder, Organization | Project, Folder, Organization | N/A |
| **Assignment types** | QUERY, PIPELINE | QUERY, CONTINUOUS, PIPELINE, ML_EXTERNAL, BACKGROUND, + others | QUERY, CONTINUOUS, PIPELINE, ML_EXTERNAL, BACKGROUND, + others | N/A |
| **BI Engine** | No | Yes | Yes | Yes |
| **Workload management** | No concurrency target | Idle capacity sharing, target concurrency | Idle capacity sharing, target concurrency | No |
| **Managed disaster recovery** | No | No | Yes | No |
| **Compliance (Assured Workloads)** | No | No | Yes | Yes |

### Data & Query Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **BigQuery ML** | No | Yes | Yes | Yes |
| **Continuous queries** | No | Yes | Yes | No |
| **Materialized views** | Query only (cannot create) | Full support (create, refresh, smart tuning) | Full support | Full support |
| **Cached results** | Single-user | Cross-user | Cross-user | Single-user |
| **Search indexes** | No (SEARCH function only) | Yes | Yes | Yes |
| **Vector indexes** | No (VECTOR_SEARCH function only) | Yes | Yes | Yes |
| **BigQuery Omni** | No | Yes | No | Yes |
| **BigQuery Graph** | No | Yes | Yes | No |

### Security Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **Storage encryption** | Google-managed keys only | CMEK + Google-managed | CMEK + Google-managed | CMEK + Google-managed |
| **Fine-grained security** | No | Column-level, Row-level, Data masking | Column-level, Row-level, Data masking | Column-level, Row-level, Data masking |
| **VPC Service Controls** | No | Yes | Yes | Yes |
| **Data export to Bigtable/Spanner/AlloyDB** | No | Yes | Yes | No |

### Data Sharing Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **Analytics Hub / Data sharing** | Yes | Yes | Yes | Yes |
| **Data clean rooms** | Yes | Yes | Yes | Yes |
| **Egress controls** | Yes | Yes | Yes | Yes |

---

## When to Use Each Edition

### Standard Edition
- **Cost-sensitive** workloads with predictable, low-volume queries
- Ad-hoc analytics where advanced features are not needed
- Development and testing environments
- Workloads that do NOT need: BigQuery ML, CMEK, fine-grained security, BI Engine, continuous queries

### Enterprise Edition
- **Production workloads** requiring BigQuery ML, CMEK, or fine-grained security
- Workloads needing **BI Engine** for dashboard acceleration
- **Multi-cloud analytics** with BigQuery Omni (AWS/Azure)
- Workloads requiring **search/vector indexes** for performance
- Organizations needing **folder/org-level** reservation assignments

### Enterprise Plus Edition
- **Mission-critical workloads** requiring managed disaster recovery
- **Regulated industries** needing Assured Workloads compliance (FedRAMP, CJIS, IL4, ITAR)
- Workloads requiring the same features as Enterprise plus DR and compliance

### On-Demand
- **Unpredictable or sporadic** query patterns
- Small teams or projects with low query volume
- When you want to **avoid commitment** and pay only for what you use
- Can be combined with editions (different regions can use different pricing models)

---

## Tradeoffs

| Aspect | Standard | Enterprise | Enterprise Plus | On-Demand |
|--------|----------|------------|-----------------|-----------|
| Cost predictability | Medium (autoscaling) | High (baseline + commitments) | High (baseline + commitments) | Low (variable) |
| Feature access | Limited | Comprehensive | Maximum | Comprehensive |
| SLA | 99.9% | 99.99% | 99.99% | 99.99% |
| Capacity guarantees | No (autoscaling only) | Yes (baseline slots) | Yes (baseline + DR) | No |
| Management overhead | Low | Medium | Medium-High | Lowest |
| Scaling | Auto only | Auto + Baseline | Auto + Baseline | Automatic |

---

## Pricing & Cost Optimization

### Pricing Tiers (as of reference date -- verify current pricing)

| Edition | Pay-as-You-Go Rate | 1-Year Commitment | 3-Year Commitment |
|---------|-------------------|-------------------|-------------------|
| Standard | Lowest PAYG rate | N/A | N/A |
| Enterprise | Higher PAYG rate | 20% discount | 40% discount |
| Enterprise Plus | Highest PAYG rate | 20% discount | 40% discount |
| On-Demand | ~$6.25/TiB | N/A | N/A |

### Cost Optimization Tips

1. **Start with on-demand** and analyze usage patterns before committing to editions.
2. **Use the Slot Recommender** to identify optimal baseline and autoscaling settings.
3. **Buy commitments** for baseline workloads to save 20-40%.
4. **Use Standard edition** for dev/test environments that do not need advanced features.
5. **Mix on-demand and capacity** across regions -- use capacity in high-volume regions, on-demand elsewhere.
6. **Monitor idle slots** and redistribute capacity across reservations.
7. **Set autoscaling max** carefully -- 1-minute minimum billing means short queries at high slot counts waste money.
8. **Use batch priority** for non-urgent queries to reduce slot contention.

---

## Limitations & Quotas

### Standard Edition
- Max 1,600 slots per reservation
- Max 10 reservations per admin project (up to 16,000 slots/org)
- No baseline slots (autoscaling only)
- No commitment plans
- Project-level assignments only (no folder/org)

### All Editions
- Slots are subject to regional quotas (shared across all editions)
- Cannot change edition on a reservation -- must delete and recreate
- Reservations are regional -- cannot share slots across regions
- Cannot share idle slots between different editions

### On-Demand
- Per-project and per-organization slot limits with transient burst
- No reservation management
- No workload management features

---

## Security & Compliance

### Edition-Specific Security

- **Standard**: Google-managed encryption only. No column-level security, no row-level security, no data masking, no VPC SC.
- **Enterprise**: Full security suite -- CMEK, column-level access control, row-level security, dynamic data masking, VPC Service Controls.
- **Enterprise Plus**: All Enterprise features PLUS Assured Workloads for regulatory compliance (FedRAMP, CJIS, IL4, ITAR).
- **On-Demand**: Full security suite (same as Enterprise).

### Key Security Implication

If shared datasets have row-level security or data masking, subscribers querying via linked datasets MUST be on **Enterprise or Enterprise Plus** edition.

---

## Operational Excellence & Reliability

### SLA Differences

| Edition | Monthly SLO |
|---------|-------------|
| Standard | >= 99.9% |
| Enterprise | >= 99.99% |
| Enterprise Plus | >= 99.99% |
| On-Demand | >= 99.99% |

### Disaster Recovery

- Only **Enterprise Plus** supports managed disaster recovery with cross-region failover.
- Other editions must implement custom DR (e.g., cross-region dataset copies, scheduled backups).

### Monitoring

- All editions support `INFORMATION_SCHEMA` for job monitoring.
- Slot utilization monitoring via BigQuery Admin resource charts.
- Autoscaling monitoring available for all capacity-based editions.

---

## Best Practices

1. **Map workloads to editions**: Use Standard for dev, Enterprise for prod, Enterprise Plus for regulated/DR needs.
2. **Use the edition feature matrix** to determine the minimum edition required for your feature needs.
3. **Don't use editions for access control**: Feature availability per edition can change. Use IAM instead.
4. **Combine on-demand and editions**: Use on-demand for unpredictable workloads, editions for steady-state.
5. **Right-size commitments**: Analyze 30-90 days of usage before buying annual commitments.
6. **Monitor continuously**: Use Slot Recommender and admin charts to optimize edition selection.
7. **Plan for edition upgrades**: If you start on Standard and later need CMEK, you must recreate reservations on Enterprise.
8. **Understand cross-edition restrictions**: Idle slots cannot be shared between editions.

---

## Alternatives & Comparison

### BigQuery Editions vs. Other Data Warehouses

| Feature | BigQuery Standard | BigQuery Enterprise | Snowflake | Redshift |
|---------|------------------|--------------------| ----------|----------|
| Serverless | Yes | Yes | Yes (serverless) | Provisioned + Serverless |
| ML built-in | No | Yes (BQML) | Snowpark ML | Redshift ML |
| Encryption (CMEK) | No | Yes | Enterprise+ | Yes |
| Multi-cloud | No | Yes (Omni) | Yes | No |
| Disaster recovery | No | No (manual) | Built-in | Cross-AZ |

---

## Exam Tips & Pitfalls

1. **Standard edition cannot create materialized views**: It can only QUERY existing ones. The exam may test this distinction.
2. **Standard has no BigQuery ML**: If a question mentions training a model in BigQuery, the project must use Enterprise, Enterprise Plus, or on-demand.
3. **Standard has no CMEK**: If the question requires customer-managed encryption keys, Standard edition is excluded.
4. **Standard has no fine-grained security**: No column-level, row-level, or data masking. If these are required, Enterprise or higher (or on-demand) is needed.
5. **Enterprise Plus is the ONLY edition with managed disaster recovery**: This is a frequently tested fact.
6. **Assured Workloads requires Enterprise Plus**: For compliance regimes (FedRAMP, CJIS, IL4, ITAR), only Enterprise Plus is suitable.
7. **BigQuery Omni only on Enterprise and On-Demand**: Enterprise Plus does NOT support Omni. This is a common exam trap.
8. **On-demand has most features**: On-demand pricing actually provides access to many features (BQML, CMEK, fine-grained security) that Standard edition does not. The exam may test this.
9. **Editions are compute, not storage**: You can query any dataset from any edition. The edition controls what compute features are available.
10. **Cannot change edition on a reservation**: You must delete and recreate. The exam may present a scenario requiring an edition change.
11. **Idle slots cannot cross editions**: Enterprise slots cannot be shared as idle with Standard reservations (and vice versa).
12. **Commitment discounts**: 1-year = 20% off, 3-year = 40% off. Standard edition has NO commitments.
13. **Continuous queries**: Only available on Enterprise and Enterprise Plus (NOT Standard, NOT on-demand).

---

## References

- [Understand BigQuery Editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)
- [Introduction to Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro)
- [Introduction to Slots Autoscaling](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro)
- [Assured Workloads](https://docs.cloud.google.com/assured-workloads/docs/supported-products)
- [BigQuery Managed Disaster Recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery)
- [Slot Recommender](https://docs.cloud.google.com/bigquery/docs/slot-recommender)
- [BigQuery Quotas and Limits](https://docs.cloud.google.com/bigquery/quotas)

---

# 53. BigQuery Reservations and Slot Management

## Executive Summary

BigQuery reservations provide explicit control over compute capacity through **slots** -- virtual compute units that execute SQL queries and other job types. The capacity-based pricing model uses **reservations** (pools of slots), **assignments** (mapping projects/folders/orgs to reservations), and optional **commitments** (discounted long-term slot purchases). Each reservation has a **baseline** (guaranteed always-on slots) and an **autoscaling** component (slots allocated on demand up to a maximum). Understanding how slots, reservations, assignments, idle capacity sharing, and commitments interact is essential for cost optimization and workload management.

---

## Architecture

### Core Components

```
Administration Project
  |
  +-- Capacity Commitments (optional, for discounts)
  |     +-- Annual (1-year, 20% discount)
  |     +-- Three-Year (40% discount)
  |
  +-- Reservations (pools of slots)
  |     +-- etl_reservation
  |     |     +-- Baseline: 500 slots (guaranteed)
  |     |     +-- Max Autoscaling: 300 additional slots
  |     |
  |     +-- dashboard_reservation
  |     |     +-- Baseline: 300 slots (guaranteed)
  |     |     +-- Max Autoscaling: 200 additional slots
  |     |
  |     +-- default (auto-created)
  |
  +-- Assignments
        +-- etl_project -> etl_reservation (PIPELINE)
        +-- bi_project -> dashboard_reservation (QUERY)
        +-- org -> etl_reservation (QUERY, fallback)
```

### How Slots Work

1. **A slot** is a virtual compute unit. BigQuery automatically determines how many slots a query needs.
2. **Query execution**: SQL is converted into an execution plan with stages. Stages execute in parallel across slots.
3. **Dynamic execution**: BigQuery dynamically adjusts slot allocation, repartitions work, and uses speculative execution.
4. **You cannot manually control** slot allocation per query -- BigQuery manages this automatically.

### Reservation Hierarchy

```
Capacity Commitment (1000 slots, annual, Enterprise)
  |
  +-- Covers baseline slots across reservations
  |
  Reservation A (baseline: 700, autoscale max: 600)
  |   +-- Max possible: 700 + 300 idle + 600 autoscale = 1600
  |
  Reservation B (baseline: 300, autoscale max: 800)
      +-- Max possible: 300 + 700 idle + 800 autoscale = 1800
```

### Maximum Available Slots Formula

```
Max Slots = Baseline Slots
          + Idle Slots (from other reservations, same edition & admin project)
          + Autoscaling Slots (up to max)
```

---

## Slots Deep Dive

### On-Demand vs. Capacity-Based

| Aspect | On-Demand | Capacity-Based |
|--------|-----------|----------------|
| Billing | Per TiB processed | Per slot-hour (1 min minimum) |
| Slot limits | Per-project/org limits with burst | Explicit reservation size |
| Control | None | Full (baseline, autoscale, assignments) |
| Cost predictability | Low | High |
| Feature gating | N/A | Features depend on edition |

### Baseline Slots

- **Guaranteed capacity**: Always allocated and available, whether used or not.
- **Always charged**: You pay for baseline slots 24/7.
- **Best for**: Steady-state workloads that consistently need compute.
- **Commitments cover baselines**: Slot commitments provide discounted rates for baseline slots.
- **If commitment expires**: Baseline slots continue at pay-as-you-go rate -- manually reduce baselines to avoid unexpected charges.

### Autoscaling Slots

- **On-demand scaling**: BigQuery adds slots as workloads increase, up to the configured maximum.
- **Scaling behavior**: Scales up in multiples of 50. Can scale multiple increments at once.
- **Scale-down minimum**: 1 minute minimum before scaling down.
- **Billing**: Charged at capacity compute pricing for the number of SCALED slots (not used slots).
- **No commitment discounts**: Autoscaling slots are always at pay-as-you-go rates.
- **Subject to capacity availability**: Not guaranteed. Use baselines for guaranteed capacity.

### Idle Slots

- **Definition**: Uncommitted slots (from baselines not in use) available to other reservations.
- **Sharing rules**:
  - Shared within same region and administration project
  - Can ONLY share between same-edition reservations
  - Autoscaled slots are NOT shareable as idle (may scale down)
  - Immediately preempted when the owning reservation needs them
- **`ignore_idle_slots`**: Set to `true` to prevent a reservation from borrowing idle slots. The reservation can still SHARE its own idle slots.
- **Zero-baseline reservation**: Can have 0 baseline slots and still get idle slots (if `ignore_idle_slots` is false).

---

## Reservations

### Creating Reservations

- Specify edition (Standard, Enterprise, Enterprise Plus)
- Set baseline slots (0 or more)
- Set max reservation size (baseline + autoscaling)
- Autoscaling slots = max reservation size - baseline slots

### Reservation Properties

| Property | Description |
|----------|-------------|
| `name` | Unique reservation name |
| `edition` | Standard, Enterprise, or Enterprise Plus |
| `slot_capacity` (baseline) | Number of guaranteed slots |
| `autoscale.max_slots` | Maximum autoscaling slots |
| `ignore_idle_slots` | Whether to use idle slots from other reservations |
| `concurrency_target` | Target number of concurrent queries (Enterprise/Plus only) |

### Default Reservation

- If you purchase commitments before creating reservations, a `default` reservation is auto-created.
- No special behavior -- treat it like any other reservation.

### Edition Constraints

- To change edition: delete reservation, recreate with new edition.
- Cannot mix editions in a single reservation.
- Idle slots do not cross edition boundaries.

---

## Assignments

### How Assignments Work

- Map a **project, folder, or organization** to a **reservation** for a specific **job type**.
- Most specific assignment wins: project > folder > organization.
- If no assignment exists at any level: on-demand pricing.
- **None assignment**: Explicitly assigns a resource to on-demand (overrides inherited assignment).

### Job Types

| Job Type | Description |
|----------|-------------|
| `QUERY` | Interactive and batch queries |
| `PIPELINE` | Load, export, copy jobs |
| `CONTINUOUS` | Continuous queries (Enterprise/Plus) |
| `ML_EXTERNAL` | External ML model inference |
| `BACKGROUND` | Background tasks (search index, etc.) |
| `BACKGROUND_COLUMN_METADATA_INDEX` | Column metadata indexing |
| `BACKGROUND_CHANGE_DATA_CAPTURE` | CDC processing |
| `BACKGROUND_SEARCH_INDEX_REFRESH` | Search index refresh |

### Assignment Rules

- **Standard edition**: Project assignments ONLY (no folder/org).
- **Enterprise/Enterprise Plus**: Project, folder, or organization assignments.
- **Flexible assignments**: Override the default reservation at runtime for individual queries (all editions).
- A reservation must have non-zero baseline, non-zero autoscaling, or available idle slots to accept assignments.

### None Assignment Pattern

```
Organization -> Enterprise Reservation (all projects default to capacity billing)
  |
  +-- Project: sandbox -> None (uses on-demand billing)
  +-- Project: dev -> None (uses on-demand billing)
  +-- Project: prod-analytics -> (inherits org assignment -> capacity billing)
```

---

## Slot Commitments

### Commitment Types

| Type | Duration | Discount | Renewal |
|------|----------|----------|---------|
| Annual | 365 days | 20% | Configurable (renew, convert, or expire) |
| Three-Year | 1,095 days | 40% | Configurable |

### Commitment Properties

- Purchased in **50-slot increments** (up to regional quota).
- Billed monthly, but financial commitment is for the full period.
- **Cannot be canceled** during the commitment period.
- **Cover baseline slots**: Commitments provide discounted rates for baselines.
- **Do not cover autoscaling**: Autoscaled slots are always at PAYG rates.
- **Subject to capacity availability** at purchase time (once purchased, guaranteed for duration).

### Commitment vs. Baseline Interaction

```
Scenario: 1000-slot commitment + 800 baseline slots across reservations
  |
  +-- 800 baseline slots covered by commitment (discounted rate)
  +-- 200 committed slots unused -> shared as idle slots
  +-- Any autoscaling slots -> billed at PAYG rate

Scenario: 800-slot commitment + 1000 baseline slots across reservations
  |
  +-- 800 baseline slots covered by commitment (discounted rate)
  +-- 200 excess baseline slots -> billed at PAYG rate
  +-- Any autoscaling slots -> billed at PAYG rate
```

---

## Tradeoffs

| Strategy | Pros | Cons | Best For |
|----------|------|------|----------|
| On-demand only | No commitment, simple | Unpredictable costs, no workload isolation | Low/sporadic usage |
| Baseline only | Predictable, guaranteed | Pay for unused capacity | Steady workloads |
| Autoscaling only | Pay for what you use | No guaranteed capacity, 1-min minimum billing | Bursty workloads |
| Baseline + Autoscaling | Balance of guarantee and flexibility | More complex to manage | Production mixed workloads |
| Commitments + Baseline | Maximum savings | Long-term financial commitment | Sustained high-volume workloads |

---

## Pricing & Cost Optimization

### Cost Optimization Strategies

1. **Analyze before committing**: Use 30-90 days of usage data and Slot Recommender before buying commitments.
2. **Set baselines to steady-state usage**: Use autoscaling for peaks.
3. **Right-size autoscaling max**: Too high wastes money (1-min minimum); too low causes queuing.
4. **Batch workloads together**: Autoscaling is most efficient with concurrent queries (amortizes the 1-min minimum).
5. **Avoid single-query autoscaling**: Sending queries one at a time causes repeated 1-minute scaling charges.
6. **Monitor commitment expiration**: If a commitment expires and baselines remain, you pay PAYG rates for those baselines.
7. **Use idle slots wisely**: Keep `ignore_idle_slots` = false for most reservations to benefit from unused capacity.
8. **Separate workloads by priority**: Use different reservations for ETL (can wait) vs. dashboards (need fast response).

### Cost Monitoring

- `INFORMATION_SCHEMA.RESERVATIONS_TIMELINE` and `INFORMATION_SCHEMA.JOBS` for slot usage analysis.
- BigQuery Admin resource charts for visual monitoring.
- Slot Recommender for edition and sizing recommendations.

---

## Limitations & Quotas

### Slot Quotas

- Regional slot quota shared across all editions.
- Default quota varies by region -- request increases as needed.
- Sum of max reservation sizes (baseline + autoscaling) cannot exceed regional quota.

### Reservation Limits

| Edition | Max Reservations per Admin Project |
|---------|-----------------------------------|
| Standard | 10 |
| Enterprise | 200 |
| Enterprise Plus | 200 |

### Other Limits

- Slot commitments purchased in 50-slot increments.
- Cannot share capacity across organizations.
- Cannot share idle slots across editions.
- Cannot share idle slots across administration projects.
- Reservations are regional -- cannot use slots from another region.

---

## Security & Compliance

- **Administration project**: Central project that manages reservations and commitments. Must be secured with appropriate IAM.
- **IAM Roles**:
  - `roles/bigquery.resourceAdmin`: Create/manage reservations and commitments
  - `roles/bigquery.resourceEditor`: Manage existing reservations
  - `roles/bigquery.resourceViewer`: View reservations and workloads
- **Billing**: Changing the billing account on the admin project does not affect existing commitments.
- **Cross-org**: Cannot share capacity across organizations. Each org needs its own admin project.

---

## Operational Excellence & Reliability

### Monitoring

- **Admin resource charts**: Slot utilization, job performance, autoscaling behavior
- **INFORMATION_SCHEMA views**: `RESERVATIONS_TIMELINE`, `ASSIGNMENTS`, `CAPACITY_COMMITMENTS`
- **Autoscaling monitoring**: Track scaled slot count vs. baseline, identify waste

### Reliability Patterns

1. **Set non-zero baselines** for production reservations to ensure guaranteed capacity.
2. **Don't rely solely on autoscaling** for time-critical workloads -- capacity is not guaranteed.
3. **Contact BigQuery team** weeks in advance for large, inorganic demand spikes (e.g., Black Friday).
4. **Use multiple reservations** to isolate workloads and prevent one workload from starving another.
5. **Monitor query queues** -- if queries are queuing, increase baseline or autoscaling limits.

---

## Best Practices

1. **Start with autoscaling, add baselines gradually** as you understand usage patterns.
2. **Use Slot Recommender** to determine optimal baseline and autoscaling settings.
3. **Buy commitments for steady-state baselines** to save 20-40%.
4. **Create separate reservations** for different workload types (ETL, BI, ad-hoc, ML).
5. **Assign at the organization level** and use `None` assignments to opt out specific projects.
6. **Monitor commitment expiration dates** and plan renewals in advance.
7. **Keep `ignore_idle_slots` = false** for most reservations to maximize utilization.
8. **Set autoscaling max carefully**: Balance performance vs. cost. Use the 1-minute minimum billing rule when sizing.
9. **Use flexible assignments** for one-off queries that need specific reservation capacity.
10. **Review and adjust monthly**: Slot needs change with business patterns -- revisit reservations regularly.

---

## Exam Tips & Pitfalls

1. **Baseline vs. autoscaling billing**: Baseline slots are always charged. Autoscaling slots are charged per scaled slot-minute (1-min minimum). The exam loves this distinction.
2. **Commitments don't cover autoscaling**: Commitments only cover baseline slots. Autoscaled slots are always PAYG.
3. **Most specific assignment wins**: Project > Folder > Organization. If no assignment, on-demand.
4. **None assignment**: Explicitly opts a project out of capacity billing to on-demand. Critical for mixed billing scenarios.
5. **Idle slot sharing rules**: Same region, same admin project, same edition. Autoscaled slots are NOT shared as idle. Know these rules cold.
6. **Standard edition limitations**: No folder/org assignments, no commitments, max 1,600 slots, max 10 reservations.
7. **Commitment expiration trap**: If a commitment expires and baselines remain, you pay PAYG for those baselines. The exam may present this as a cost surprise scenario.
8. **50-slot increments**: Slots scale in multiples of 50 (both commitments and autoscaling).
9. **Cannot change edition on reservation**: Must delete and recreate. The exam may ask how to upgrade an edition.
10. **Cross-region**: Reservations are regional. A project can be on-demand in one region and capacity-based in another.
11. **Default reservation**: Auto-created when you buy commitments without creating reservations first. No special behavior.
12. **Job types for assignments**: Know QUERY vs. PIPELINE vs. CONTINUOUS. The exam may ask which job type to use for load jobs (PIPELINE) vs. interactive queries (QUERY).
13. **Autoscaling best practice**: Most efficient for heavy, long-running workloads with multiple concurrent queries. Avoid one-at-a-time queries.

---

## References

- [Understand Slots](https://docs.cloud.google.com/bigquery/docs/slots)
- [Introduction to Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro)
- [Workload Management with Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management)
- [Manage Workload Assignments](https://docs.cloud.google.com/bigquery/docs/reservations-assignments)
- [Slots Autoscaling Introduction](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro)
- [Capacity Commitments](https://docs.cloud.google.com/bigquery/docs/reservations-commitments)
- [Monitor Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring)
- [Slot Recommender](https://docs.cloud.google.com/bigquery/docs/slot-recommender)
- [BigQuery Quotas - Reservations](https://docs.cloud.google.com/bigquery/quotas#reservations)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)

---

# 54. Capacity Management and Autoscaling

## Executive Summary

Capacity management and autoscaling in GCP data services involves automatically adjusting compute resources to match workload demands while optimizing cost and performance. The key services with autoscaling capabilities are **BigQuery** (slot autoscaling), **Dataflow** (horizontal and vertical worker autoscaling), **Bigtable** (node autoscaling based on CPU/storage), and **Dataproc** (YARN-metrics-based worker autoscaling). Each service uses different autoscaling algorithms, metrics, and configuration parameters. Understanding these differences -- including how each scales up, scales down, and the billing implications -- is essential for the Professional Data Engineer exam.

---

## Architecture

### Autoscaling Landscape

```
GCP Data Services Autoscaling
  |
  +-- BigQuery (Slot Autoscaling)
  |     - Metric: Workload demand (queries/jobs)
  |     - Unit: Slots (50-slot increments)
  |     - Config: Baseline + Max autoscale slots
  |     - Billing: Per slot-minute (1-min minimum)
  |
  +-- Dataflow (Horizontal Autoscaling)
  |     - Metric: CPU utilization, backlog, parallelism
  |     - Unit: Workers (VMs)
  |     - Config: numWorkers, maxNumWorkers, minNumWorkers
  |     - Billing: Per worker-minute (VM charges)
  |
  +-- Bigtable (Node Autoscaling)
  |     - Metric: CPU utilization, storage per node
  |     - Unit: Nodes
  |     - Config: Min/max nodes, CPU target, storage target
  |     - Billing: Per node-hour
  |
  +-- Dataproc (YARN-Based Autoscaling)
        - Metric: YARN pending/available memory/cores
        - Unit: Workers (primary + secondary)
        - Config: Autoscaling policy (min/max instances, scale factors)
        - Billing: Per VM-minute
```

---

## 1. BigQuery Slot Autoscaling

### How It Works

- Reservations can be configured with **baseline slots** (guaranteed) and **autoscaling slots** (on-demand up to max).
- When workload demand exceeds baseline, BigQuery automatically scales up in **50-slot increments**.
- Can scale multiple increments in a single step (e.g., +450 at once).
- Scales down when jobs no longer need capacity, subject to **1-minute minimum**.
- Subject to capacity availability (not guaranteed unlike baselines).

### Configuration

| Parameter | Description |
|-----------|-------------|
| Baseline slots | Guaranteed, always-on slots (charged 24/7) |
| Max reservation size | Baseline + max autoscaling slots |
| Autoscaling slots | Max reservation size - Baseline |
| `ignore_idle_slots` | Whether to borrow idle slots from other reservations |

### Billing

- **Baseline**: Always charged, regardless of usage.
- **Autoscaled slots**: Charged per scaled slot at PAYG rate, with 1-minute minimum.
- **Charged for scaled (not used) slots**: Even if a query using autoscaled slots fails, you pay for the scaled slots.

### Best Practices

1. Set autoscaling max based on past usage and expected peaks.
2. Lower max if jobs complete in seconds -- you still pay for the full minute.
3. Batch concurrent queries for efficient autoscaling amortization.
4. Use baselines for steady-state; autoscaling for peaks.
5. Monitor via `INFORMATION_SCHEMA.RESERVATIONS_TIMELINE`.
6. Contact BigQuery team weeks in advance for anticipated demand spikes.

---

## 2. Dataflow Autoscaling

### Horizontal Autoscaling

Dynamically adjusts the **number of workers** based on workload.

#### Batch Autoscaling

- **Enabled by default** for all batch pipelines.
- Re-evaluates every **30 seconds** based on estimated total work.
- Scales sublinearly: 2x work does not mean 2x workers.
- Maintains or decreases workers when:
  - Average CPU < 5%
  - Work is unparallelizable (compressed files, fixed-degree operations)
  - Parallelism is fixed (e.g., writing to existing files)

#### Streaming Autoscaling

- **Enabled by default** for Streaming Engine jobs.
- For non-Streaming Engine: set `--autoscalingAlgorithm=THROUGHPUT_BASED` and `--maxNumWorkers`.
- Decision factors:
  - **Backlog**: Estimated time to process unprocessed data (target: < 15 seconds)
  - **CPU utilization**: Default target 0.8 (overridable)
  - **Available keys**: Fundamental unit of parallelism
  - **Key-based throttling**: Caps workers based on number of processing keys
  - **Downscale dampening**: Slows downscaling if unstable decisions detected

#### Scaling Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `--numWorkers` / `--num_workers` | Initial workers | Varies |
| `--maxNumWorkers` / `--max_num_workers` | Maximum workers | 2,000 (batch), 100 (streaming SE) |
| `--min_num_workers` | Minimum workers | 1 (streaming SE) |
| `--autoscalingAlgorithm` | `THROUGHPUT_BASED` or `NONE` | `THROUGHPUT_BASED` |

#### Streaming Without Streaming Engine

- Persistent Disks limit the scaling range.
- Min workers = maxNumWorkers / 15 (rounded up).
- Workers can be 1, 3, 5, or 15 PDs per worker (depending on count).
- maxNumWorkers capped at 1,000.

#### In-Flight Updates (Streaming Engine)

- Can update min/max workers without stopping the job.
- `gcloud dataflow jobs update-options --min-num-workers --max-num-workers`.

### Vertical Autoscaling (Dataflow Prime)

- Adjusts worker **memory and CPU** without changing worker count.
- **Temporarily deactivates** horizontal autoscaling during and up to 10 minutes after vertical scaling.

### Dataflow Autoscaling Best Practices

1. Use **Streaming Engine** for best autoscaling experience.
2. Set `maxNumWorkers` with headroom for peak load.
3. Implement custom source `getProgress()` / `getSplitBacklogBytes()` for accurate scaling decisions.
4. Use **Dataflow Shuffle** for batch to enable effective scale-down.
5. Add `Reshuffle` transforms after sources for exactly-once semantics and parallelism.
6. Avoid PeriodicImpulse with SDK < 2.60.0 (prevents scale-down).

---

## 3. Bigtable Autoscaling

### How It Works

- Adjusts the **number of nodes** per cluster based on CPU utilization and storage utilization.
- Each cluster in a replicated instance scales independently.
- Scaling based on two targets:
  1. **CPU utilization target**: Default 70%. Lower = more aggressive scaling for latency-sensitive apps.
  2. **Storage utilization target**: Expressed as bytes per node (e.g., 2.5 TB/node for SSD at 50%).

### Configuration Parameters

| Parameter | Description | Recommendation |
|-----------|-------------|---------------|
| `min_node_count` | Minimum nodes (floor) | Based on storage needs |
| `max_node_count` | Maximum nodes (ceiling) | Based on peak traffic + growth |
| `cpu_utilization_target` | Target CPU % (0-100) | 60-70% for latency-sensitive |
| `storage_utilization_target` | Bytes per node (SSD/HDD) | 2.5 TB/node (SSD, 50%) |

### Storage Utilization Targets

| Percentage | SSD | HDD |
|------------|-----|-----|
| 80% | 4 TB / 4,096 GiB per node | 12.8 TB / 13,107 GiB |
| 70% | 3.5 TB / 3,584 GiB per node | 11.2 TB / 11,468 GiB |
| 60% | 3 TB / 3,072 GiB per node | 9.6 TB / 9,830 GiB |
| 50% | 2.5 TB / 2,560 GiB per node | 8 TB / 8,192 GiB |

### Replication Considerations

- Each cluster in a replicated instance autoscales independently.
- Enable autoscaling for **every cluster** in a replicated instance.
- Choose **higher max node counts** for replicated clusters (replication adds overhead).
- Autoscaling configs may differ per cluster based on workload patterns.

### Tiered Storage Impact

- Even if SSD usage is within target, large infrequent-access tier data can trigger scaling (32 TB per node limit).
- Autoscaling accounts for combined SSD + infrequent access storage.

### Bigtable Autoscaling Best Practices

1. Start with observed peak node counts as maximum.
2. Set CPU target lower (60%) for latency-sensitive workloads.
3. Monitor `recommended_node_count_for_cpu` and `recommended_node_count_for_storage` metrics.
4. Account for replication overhead when setting maximums.
5. Set minimum nodes based on storage requirements (storage cannot be redistributed).
6. If 2x node scaling is enabled, max must be an even number.

---

## 4. Dataproc Autoscaling

### How It Works

- Uses an **autoscaling policy** that evaluates YARN metrics at each cooldown interval.
- Scales primary workers and secondary (preemptible/spot) workers based on pending, allocated, and available resources.
- Supports both YARN memory-based and cores-based autoscaling.
- From image 2.2+: defaults to monitoring both YARN memory AND cores (takes the larger recommendation).

### Autoscaling Algorithm

**If pending resource > 0** (work waiting):
```
estimated_workers = ceil(avg((Pending + Available + Allocated + Reserved) / Resource_per_worker))
```

**If pending resource = 0** (no waiting work):
```
estimated_workers = ceil(avg((Allocated + Reserved) / Resource_per_worker))
```

**Scale factor application**:
```
if estimated_delta > 0:
    actual_delta = ROUND_UP(estimated_delta * scaleUpFactor)
else:
    actual_delta = ROUND_DOWN(estimated_delta * scaleDownFactor)
```

**Threshold check**:
```
if delta > scaleUpMinWorkerFraction * current_workers -> scale up
if abs(delta) > scaleDownMinWorkerFraction * current_workers -> scale down
```

### Policy Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `cooldownPeriod` | Time between scaling evaluations | 2 minutes (minimum) |
| `scaleUpFactor` | Fraction of estimated delta to actually scale up | 1.0 |
| `scaleDownFactor` | Fraction of estimated delta to actually scale down | 1.0 |
| `scaleUpMinWorkerFraction` | Minimum relative change to trigger scale up | 0.0 |
| `scaleDownMinWorkerFraction` | Minimum relative change to trigger scale down | 0.0 |
| `minInstances` | Minimum workers per group | Varies |
| `maxInstances` | Maximum workers per group | Varies |
| `weight` | Target balance between primary and secondary workers | 1 |

### Key Behaviors

- **Graceful decommissioning**: Workers are decommissioned gracefully to avoid data loss.
- **Scaledown cancellation**: If demand increases during decommissioning, the scaledown can be cancelled.
- **Multi-cluster policy usage**: One policy can be shared across multiple clusters.
- **ERROR state**: Clusters in ERROR state are not autoscaled -- delete and recreate.
- **Single-node clusters**: Cannot be autoscaled.
- **High-availability clusters**: Can be autoscaled.

### Dataproc Autoscaling Best Practices

1. Use **Dominant Resource Calculator** (default in image 2.2+) for CPU-intensive workloads.
2. Start with `scaleUpFactor = 0.05-0.1` for MapReduce to avoid over-provisioning.
3. Set non-zero `scaleUpMinWorkerFraction` and `scaleDownMinWorkerFraction` with shorter cooldown periods.
4. Use **secondary (preemptible) workers** for scale-out to reduce costs.
5. Don't set `minInstances = maxInstances` (cluster will not scale).
6. For Spark Structured Streaming, ensure shuffle files are not stored locally to enable scale-down.
7. Set cooldown period based on workload characteristics (longer for batch, shorter for interactive).

---

## Cross-Service Comparison

| Aspect | BigQuery | Dataflow | Bigtable | Dataproc |
|--------|----------|----------|----------|----------|
| **Scale unit** | Slots (50 increments) | Workers (VMs) | Nodes | Workers (VMs) |
| **Primary metric** | Workload demand | CPU, backlog, parallelism | CPU, storage per node | YARN pending/available resources |
| **Scale-up speed** | Near-instant | Minutes | Minutes | Minutes |
| **Scale-down minimum** | 1 minute | Immediate (batch), gradual (streaming) | Gradual | Cooldown period based |
| **Billing minimum** | 1 minute per scaled slot | Per VM minute | Per node hour | Per VM minute |
| **Guaranteed capacity** | Baseline slots | No | Min nodes | Min instances |
| **Config complexity** | Low | Low-Medium | Low | Medium-High (policy) |
| **Supports preemptible** | N/A | Yes (workers) | No | Yes (secondary workers) |

---

## Capacity Planning Best Practices

### General Principles

1. **Start small, monitor, iterate**: Begin with conservative settings and adjust based on observed behavior.
2. **Use historical data**: Analyze past usage patterns (30-90 days) before setting capacity.
3. **Plan for peaks**: Set max autoscaling limits above expected peaks with headroom.
4. **Separate workloads**: Use different reservations/clusters for different workload priorities.
5. **Monitor continuously**: Set up dashboards and alerts for capacity metrics.
6. **Plan for growth**: Review and adjust capacity settings quarterly.
7. **Budget for autoscaling**: Include autoscaling costs in budget planning -- they are variable.
8. **Test autoscaling behavior**: Run load tests to validate scaling behavior before production.

### Service-Specific Planning

| Service | Planning Strategy |
|---------|------------------|
| **BigQuery** | Use Slot Recommender, analyze INFORMATION_SCHEMA, buy commitments for baselines |
| **Dataflow** | Set maxNumWorkers based on peak backlog, monitor with Dataflow metrics |
| **Bigtable** | Calculate min nodes from storage, max from peak traffic, use Cloud Monitoring |
| **Dataproc** | Profile YARN metrics, tune scale factors, use secondary workers for flexibility |

---

## Tradeoffs

| Strategy | Cost | Performance | Reliability | Complexity |
|----------|------|-------------|-------------|------------|
| Fixed capacity (no autoscaling) | Predictable, potentially wasteful | Consistent | Guaranteed | Low |
| Autoscaling only | Variable, pay for use | Variable | Depends on availability | Medium |
| Baseline + Autoscaling | Balanced | Good baseline, elastic peaks | Guaranteed baseline | Medium |
| Commitments + Baseline + Autoscaling | Lowest cost for steady + elastic | Optimal | Guaranteed baseline | High |

---

## Pricing & Cost Optimization

### BigQuery
- Baseline slots: Always charged (use commitments for 20-40% savings)
- Autoscaled slots: PAYG rate, 1-min minimum
- Tip: Batch concurrent queries to amortize autoscaling minimum

### Dataflow
- Worker VMs: Charged per minute
- Persistent Disks: Charged for allocated capacity
- Tip: Use Streaming Engine for efficient autoscaling; set appropriate maxNumWorkers

### Bigtable
- Nodes: Charged per node-hour
- Storage: Charged per GB-month
- Tip: Set appropriate CPU targets to avoid over-provisioning; use SSD storage targets

### Dataproc
- VMs: Charged per minute (primary + secondary)
- Preemptible VMs: ~60-80% cheaper than regular
- Tip: Use secondary (preemptible) workers for autoscaling; tune scale factors to avoid thrashing

---

## Limitations & Quotas

### BigQuery
- Regional slot quota applies across all editions
- Autoscaled slots not guaranteed (capacity dependent)
- Idle slots not shared across editions or admin projects

### Dataflow
- maxNumWorkers: 1,000
- Streaming without SE: min workers = maxNumWorkers/15
- Vertical autoscaling deactivates horizontal for 10 minutes

### Bigtable
- Min 1 node per cluster
- Max nodes per cluster varies by quota
- 2x node scaling: max must be even
- Storage capacity: 5 TB/node (SSD), 16 TB/node (HDD)

### Dataproc
- Single-node clusters cannot autoscale
- Clusters in ERROR state are not autoscaled
- minInstances = maxInstances disables scaling
- Cooldown period minimum: 2 minutes

---

## Security & Compliance

- All autoscaling respects existing IAM policies and network configurations.
- Dataflow: Worker VMs can be deployed in private VPCs with no public IPs.
- Bigtable: Autoscaling respects CMEK encryption configuration.
- Dataproc: Autoscaled workers inherit cluster security settings (Kerberos, VPC, CMEK).
- BigQuery: Autoscaled slots run within the same project security context.

---

## Exam Tips & Pitfalls

1. **BigQuery autoscaling minimum**: 1-minute billing minimum for autoscaled slots. If a query takes 10 seconds, you still pay for 1 minute of scaled slots. Common exam trap.
2. **Dataflow maxNumWorkers**: Required for streaming without Streaming Engine. Optional (default 100) with Streaming Engine. The exam may ask about required vs. optional parameters.
3. **Bigtable CPU target**: Lower target = more aggressive scaling = lower latency but higher cost. The exam may present a latency requirement and ask you to adjust the CPU target.
4. **Dataproc vs. Dataflow autoscaling**: The exam may compare the two. Dataproc uses YARN metrics; Dataflow uses CPU/backlog. Dataproc has cooldown periods; Dataflow scales continuously.
5. **BigQuery idle slots**: Cannot cross editions. The exam may describe a scenario where Standard reservation cannot use Enterprise idle slots.
6. **Bigtable storage-based scaling**: Even if CPU is low, Bigtable scales up based on storage per node. The exam may describe a scenario where nodes increase despite low CPU.
7. **Dataflow horizontal vs. vertical autoscaling**: Vertical (Dataflow Prime) deactivates horizontal for 10 minutes. The exam may ask about interaction.
8. **Dataproc graceful decommissioning**: Workers are not immediately removed -- they are decommissioned to complete running tasks. The exam may ask about data loss during scale-down.
9. **BigQuery capacity guarantees**: Only baseline slots are guaranteed. Autoscaled slots depend on available capacity. The exam may ask what happens when autoscaling cannot provide slots.
10. **Bigtable replication + autoscaling**: Each cluster scales independently. The exam may ask whether one cluster's scaling affects another (it does not).
11. **Dataflow Streaming Engine autoscaling**: Min workers defaults to 1. Without SE, it is maxNumWorkers/15. This is a common exam question.
12. **Dataproc scaleUpFactor**: A value of 1.0 means scale to eliminate all pending resources. A value of 0.1 means scale 10% of the way. The exam may test understanding of these factors.

---

## References

- [BigQuery: Understand Slots](https://docs.cloud.google.com/bigquery/docs/slots)
- [BigQuery: Slots Autoscaling Introduction](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro)
- [BigQuery: Monitor Autoscaling](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts#monitor-autoscaling)
- [Dataflow: Horizontal Autoscaling](https://docs.cloud.google.com/dataflow/docs/horizontal-autoscaling)
- [Dataflow: Tune Horizontal Autoscaling](https://docs.cloud.google.com/dataflow/docs/guides/tune-horizontal-autoscaling)
- [Dataflow: Troubleshoot Autoscaling](https://docs.cloud.google.com/dataflow/docs/guides/troubleshoot-autoscaling)
- [Dataflow: Vertical Autoscaling](https://docs.cloud.google.com/dataflow/docs/vertical-autoscaling)
- [Bigtable: Autoscaling](https://docs.cloud.google.com/bigtable/docs/autoscaling)
- [Bigtable: Plan Capacity](https://docs.cloud.google.com/bigtable/docs/performance#planning-your-capacity)
- [Dataproc: Autoscaling](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/autoscaling)
- [Dataproc: Autoscaling Policy Reference](https://docs.cloud.google.com/dataproc/docs/reference/rest/v1/projects.locations.autoscalingPolicies)
- [BigQuery: Slot Recommender](https://docs.cloud.google.com/bigquery/docs/slot-recommender)

---

# Cloud Monitoring - Deep Dive for Professional Data Engineer

## Executive Summary

Cloud Monitoring (formerly Stackdriver Monitoring) is the core observability pillar of Google Cloud Observability. It collects metrics, metadata, and events from GCP services, custom applications, and third-party sources. For the Data Engineer exam, it is critical to understand how Cloud Monitoring integrates with data services (BigQuery, Dataflow, Pub/Sub, Composer), how to create custom metrics for pipeline health, and how to set up alerting policies that protect SLAs on data freshness, throughput, and cost.

Key capabilities include:
- **Metrics collection** from 100+ GCP services automatically
- **Dashboards** for visualization (pre-built and custom)
- **Alerting policies** with PromQL, MQL (deprecated), and filters
- **Uptime checks** and **synthetic monitors** for endpoint testing
- **Custom/user-defined metrics** via OpenTelemetry, Prometheus, or Monitoring API
- **SLO monitoring** for defining and tracking service-level objectives
- **Metrics scopes** for cross-project monitoring

---

## Architecture

### Core Components

```
Applications/Services --> Metrics Data --> Cloud Monitoring API
                                              |
                                    +---------+---------+
                                    |                   |
                              Time-Series DB      Alerting Engine
                                    |                   |
                              Dashboards/          Notification
                              Metrics Explorer     Channels
```

### Metrics Model

- **Metric type**: Identifies what is being measured (e.g., `compute.googleapis.com/instance/cpu/utilization`)
- **Monitored resource**: The entity being monitored (e.g., `gce_instance`, `dataflow_job`, `bigquery_project`)
- **Time series**: A stream of timestamped data points for a metric type + resource combination
- **Labels**: Key-value pairs that further distinguish time series (e.g., `job_name`, `region`)
- **Metric kinds**: GAUGE (point-in-time), DELTA (change over interval), CUMULATIVE (running total)
- **Value types**: BOOL, INT64, DOUBLE, STRING, DISTRIBUTION

### Metrics Scopes

- A **metrics scope** defines the set of GCP projects whose metrics are visible in a single Monitoring workspace
- A **scoping project** hosts the metrics scope; up to 375 monitored projects are officially supported (up to 3,500 technically, but performance degrades)
- Cross-project monitoring requires adding projects to the metrics scope

### Query Languages

| Language | Status | Use Case |
|----------|--------|----------|
| **PromQL** | Recommended (GA) | Open-source standard; dashboards, alerting, recording rules |
| **MQL** | Deprecated (Oct 2024) | Legacy; console creation of new assets disabled post-July 2025 |
| **Filters** | GA | Simple metric selection in API and alerting |

**Important exam note**: MQL is being sunset. PromQL is now the recommended query language. Existing MQL dashboards and alerting policies continue to work, but new creation via console is blocked.

---

## Metrics for Data Services

### BigQuery Metrics
- `bigquery.googleapis.com/slots/total_available` - Total slots available
- `bigquery.googleapis.com/slots/allocated_for_project` - Slots allocated per project
- `bigquery.googleapis.com/query/count` - Query count
- `bigquery.googleapis.com/storage/stored_bytes` - Stored bytes
- Use Cloud Monitoring dashboards to view slot usage for reservations across projects

### Dataflow Metrics
- `dataflow.googleapis.com/job/system_lag` - Max lag across pipeline (streaming)
- `dataflow.googleapis.com/job/data_watermark_age` - Data freshness
- `dataflow.googleapis.com/job/element_count` - Elements per PCollection
- `dataflow.googleapis.com/job/elapsed_time` - Job elapsed time
- `dataflow.googleapis.com/job/current_num_vcpus` - Current vCPU count
- Custom Apache Beam Counter/Distribution metrics reported as `dataflow.googleapis.com/job/user_counter`

### Pub/Sub Metrics
- `pubsub.googleapis.com/subscription/num_undelivered_messages` - Backlog size
- `pubsub.googleapis.com/subscription/oldest_unacked_message_age` - Message age
- `pubsub.googleapis.com/topic/send_message_operation_count` - Publish rate

### Cloud Composer Metrics
- `composer.googleapis.com/environment/healthy` - Environment health
- `composer.googleapis.com/workflow/run_count` - DAG run count
- `composer.googleapis.com/workflow/run_duration` - DAG run duration
- `composer.googleapis.com/environment/database/cpu/utilization` - Database CPU

---

## Custom Metrics

### Creation Methods

| Method | Best For | Prefix |
|--------|----------|--------|
| **Cloud Monitoring API** | Direct writes from applications | `custom.googleapis.com/` |
| **OpenTelemetry (OTLP)** | Modern instrumented applications | `workload.googleapis.com/` |
| **Google Managed Prometheus** | GKE/Kubernetes workloads | `prometheus.googleapis.com/` |
| **Ops Agent** | Compute Engine VMs | `agent.googleapis.com/` |
| **Log-based metrics** | Metrics derived from log entries | `logging.googleapis.com/user/` |

### Naming Conventions
- Prefixes: `custom.googleapis.com/`, `workload.googleapis.com/`, `external.googleapis.com/prometheus`
- Hierarchical naming recommended: `custom.googleapis.com/pipeline/records_processed`
- Resource name format: `projects/PROJECT_ID/metricDescriptors/METRIC_TYPE`

### Key Constraints
- Write rate: One data point per time series every 5 seconds
- Batch writes: Up to 200 time series per API request
- Custom metric descriptors: 10,000 per project
- Labels per metric: 30 (custom/external/workload), 200 (Prometheus)
- Active time series per monitored resource: 200,000 (custom), 1,000,000 (Prometheus)

---

## Alerting Policies

### Components
1. **Condition**: What triggers the alert (metric threshold, absence, forecast, log match)
2. **Notification channels**: Email, SMS, PagerDuty, Slack, Pub/Sub, webhooks, mobile
3. **Documentation**: Runbook links, context for responders

### Condition Types
- **Metric threshold**: Alert when metric crosses a value
- **Metric absence**: Alert when expected metric data stops arriving
- **Forecast**: Alert when metric is predicted to cross a threshold (1h to 2.5 days forecast window)
- **Log-based alerts**: Alert on log entry content
- **PromQL-based**: Complex expressions, dynamic thresholds, conditional logic

### Alerting Limits
| Category | Limit |
|----------|-------|
| Alerting policies per metrics scope | 2,000 (can request up to 10,000) |
| Conditions per metric-based policy | 6 |
| Notification channels per policy | 16 |
| Notification channels per metrics scope | 4,000 |
| Simultaneously open incidents per policy | 1,000 |
| SMS alert messages per 24h | 2,500 |
| Closed incident retention | 13 months |

### Snoozes
- Temporarily disable alerting policies during maintenance windows
- Maximum 16 alerting policies per snooze
- Snooze retention: 13 months

---

## Uptime Checks and Synthetic Monitors

### Uptime Checks
- **Public**: Test publicly accessible URLs/resources from multiple global regions
- **Private**: Test internal IP addresses via VPC (VMs, internal load balancers)
- Protocols: HTTP, HTTPS, TCP
- Response validation: status codes, content matching
- Frequency: configurable (default 1 minute)
- Limit: 100 uptime checks per metrics scope

### Synthetic Monitors
- Deploy custom test suites as 2nd-gen Cloud Run functions (Node.js)
- **Custom/Mocha-based**: Fully configurable test functions
- **Broken-link checkers**: Pre-configured link validation
- Limit: 100 synthetic monitors per metrics scope
- Execution: scheduled by Cloud Monitoring, can originate from any supported region

### Data Regionality Warning
- Uptime checks and synthetic monitors do NOT guarantee data residency
- Not suitable for Assured Workloads or IL4 requirements

---

## Dashboards

### Types
- **Pre-built dashboards**: Auto-created for GCP services (VM Instances, GKE, etc.)
- **Custom dashboards**: User-created with widgets (charts, tables, logs panels, alert charts)
- **Dashboard version history**: Retained for 90 days

### Limits
| Category | Limit |
|----------|-------|
| Dashboards per metrics scope | 1,000 |
| Charts per dashboard | 100 |
| Lines per chart | 50 |
| Rows per table | 300 |

---

## Pricing & Cost Optimization

### Pricing Model
- **Free tier**: First 150 MB of metrics ingestion per billing account per month; all GCP system metrics are free
- **Chargeable**: User-defined metrics (custom, Prometheus, external) beyond free tier
- **Monitoring API reads**: Free
- **Uptime checks**: First 1 million execution checks free; charges for synthetic monitors include Cloud Run function costs

### Cost Optimization Strategies
1. **Use Metrics Management page** to identify unused or high-cardinality metrics
2. **Exclude unneeded metrics** to eliminate ingestion costs
3. **Reduce label cardinality** to limit time series explosion
4. **Use metric aggregation** to downsample before alerting
5. **Consolidate metrics scopes** to avoid duplication
6. **Monitor ingestion volumes** using the Metrics Management page

---

## Limitations & Quotas

### Data Retention
| Metric Type | Retention |
|-------------|-----------|
| Custom, Prometheus, agent, external metrics | 24 months (downsampled to 10-min intervals after 6 weeks) |
| Most Google Cloud metrics (Compute, GKE, BigQuery, etc.) | 24 months |
| All other metric types (log-based, Istio, AWS) | 6 weeks |
| Prometheus/OTLP metrics | 1 week at original frequency, then 1-min for 5 weeks, then 10-min |

### Key Limits
- Monitored projects per metrics scope: 375 (officially supported)
- SLOs per service: 500
- Resource groups per metrics scope: 500
- API page token lifetime: 24 hours

---

## Security & Compliance

### IAM Roles
| Role | Description |
|------|-------------|
| `roles/monitoring.viewer` | Read-only access to metrics, dashboards |
| `roles/monitoring.editor` | Create/edit dashboards, alerting policies |
| `roles/monitoring.admin` | Full access including service monitoring |
| `roles/monitoring.metricWriter` | Write custom metrics (required for service accounts) |
| `roles/monitoring.alertPolicyEditor` | Manage alerting policies |

### VPC Service Controls
- Cloud Monitoring API can be protected with VPC Service Controls perimeters
- Some metrics from workers outside the perimeter may be unavailable
- Dataflow worker VMs outside a perimeter cannot send metrics to a Monitoring API inside the perimeter

### Audit Logging
- Admin Activity logs for Monitoring configuration changes
- Data Access logs (if enabled) for metric read operations

---

## Operational Excellence & Reliability

### Best Practices for Data Pipeline Monitoring

1. **Define SLOs for data pipelines**:
   - Data freshness: "99% of data processed within 5 minutes"
   - Throughput: "Pipeline processes minimum 10K records/second"
   - Error rate: "Less than 0.1% of records result in errors"

2. **Set up multi-signal alerting**:
   - Combine system lag, data freshness, and error rate alerts
   - Use PromQL for ratio-based alerts (error/total)
   - Set appropriate evaluation windows (e.g., `every 30s` for MQL)

3. **Create pipeline-specific dashboards**:
   - Source metrics (Pub/Sub backlog, GCS object count)
   - Processing metrics (Dataflow element count, system lag)
   - Sink metrics (BigQuery streaming insert rate, errors)

4. **Monitor resource utilization**:
   - CPU, memory, disk for Dataflow workers
   - Slot utilization for BigQuery
   - Database health for Composer

5. **Use SLO monitoring** to define error budgets and burn-rate alerts

### SLO Monitoring
- Define SLIs using request-based or windows-based metrics
- Correctness SLI: ratio of successful to total elements
- Freshness SLI: data processing latency within threshold
- Use `TimeSeriesRatio` for request-based SLIs
- Use `WindowsBasedSli` for time-window-based SLIs
- Set burn-rate alerts to catch SLO violations early

---

## Best Practices

1. **Use PromQL** instead of MQL for all new alerting and dashboard work
2. **Batch custom metric writes** (10+ time series per request) to reduce API calls
3. **Use hierarchical metric names** for organization: `custom.googleapis.com/pipeline/stage/metric`
4. **Set explicit `monitored_resource` labels** in PromQL when metrics map to multiple resource types
5. **Avoid high-cardinality labels** (e.g., user IDs, request IDs) in custom metrics
6. **Use Managed Prometheus** for GKE workloads instead of self-managed Prometheus
7. **Create resource groups** for related Dataflow pipelines to simplify alerting
8. **Use OpenTelemetry** for new application instrumentation (preferred over direct API)
9. **Monitor your monitoring**: Set alerts on metric ingestion volume and API quota usage
10. **Use forecast conditions** to proactively alert before thresholds are breached

---

## Alternatives & Comparison

| Feature | Cloud Monitoring | Datadog | Prometheus (Self-managed) | Grafana Cloud |
|---------|-----------------|---------|---------------------------|---------------|
| GCP Integration | Native, automatic | Agent-based | Manual configuration | Via Prometheus |
| Pricing | Per-metric ingestion | Per-host + metrics | Free (infra costs) | Per-metric series |
| Custom Metrics | API, OTel, Prometheus | DogStatsD, API | Native | Via Prometheus |
| Query Language | PromQL, MQL | DQL | PromQL | PromQL, LogQL |
| Managed | Fully managed | SaaS | Self-managed | SaaS |
| Data Retention | Up to 24 months | 15 months | Configurable | Configurable |
| Alerting | Native | Native | Alertmanager | Grafana Alerting |

### When to Use Cloud Monitoring
- GCP-native workloads requiring deep integration
- Organizations standardizing on GCP Observability suite
- Need for managed SLO monitoring with error budgets
- Teams migrating from Prometheus wanting compatibility (PromQL support)

### When to Consider Alternatives
- Multi-cloud monitoring with equal depth across providers
- Need for advanced APM features (Datadog, Dynatrace)
- Existing Grafana/Prometheus investment in hybrid environments

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **MQL vs PromQL**: Know that MQL is deprecated; PromQL is recommended. Existing MQL assets continue to work.

2. **Metrics scope**: Understand that you monitor projects by adding them to a metrics scope. The scoping project hosts the monitoring configuration.

3. **Custom metrics write rate**: One data point per time series every 5 seconds. This is a hard limit.

4. **Alerting policy evaluation**: Conditions are evaluated every 30 seconds. For MQL, use `every 30s` explicitly.

5. **Data retention**: System metrics = 24 months; log-based metrics = 6 weeks. This is a common exam trap.

6. **Uptime checks vs synthetic monitors**: Uptime checks test simple HTTP/HTTPS/TCP endpoints. Synthetic monitors run custom test code via Cloud Run functions.

7. **Dataflow monitoring**: Know the key metrics - system lag, data freshness, element count. Data freshness = current time minus output watermark.

8. **BigQuery slot monitoring**: Use Cloud Monitoring to create dashboards for reservation slot usage. Add consuming projects to the metrics scope.

9. **SLO monitoring**: Understand SLIs (indicators), SLOs (objectives), and error budgets. Know how to express freshness SLIs using `DistributionCut` or `WindowsBasedSli`.

10. **Notification channels**: Up to 16 per alerting policy. Types include email, SMS, PagerDuty, Slack, Pub/Sub, webhooks.

### Common Pitfalls

- **Confusing metrics scope with project**: The metrics scope is a monitoring concept, not a project hierarchy concept
- **Assuming MQL still works in console for new assets**: Post-July 2025, new MQL dashboards/alerts cannot be created via console (only via API)
- **Forgetting `monitored_resource` label in PromQL**: Required when a metric maps to multiple resource types (especially log-based metrics)
- **Not accounting for downsampling**: After 6 weeks, data is downsampled to 10-minute intervals. Fine-grained historical analysis is not possible beyond 6 weeks
- **Overlooking the `roles/monitoring.metricWriter` role**: Service accounts (Dataflow workers, Cloud Run) need this role to write custom metrics

---

## References

- [Cloud Monitoring Overview](https://docs.cloud.google.com/monitoring/docs)
- [PromQL in Cloud Monitoring](https://docs.cloud.google.com/monitoring/promql)
- [MQL Deprecation Notice](https://docs.cloud.google.com/stackdriver/docs/deprecations/mql)
- [Alerting Policies](https://docs.cloud.google.com/monitoring/alerts)
- [Custom Metrics Overview](https://docs.cloud.google.com/monitoring/custom-metrics)
- [Uptime Checks and Synthetic Monitors](https://docs.cloud.google.com/monitoring/uptime-checks/introduction)
- [Monitoring Quotas and Limits](https://docs.cloud.google.com/monitoring/quotas)
- [SLO Monitoring](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring)
- [Dataflow Monitoring with Cloud Monitoring](https://docs.cloud.google.com/dataflow/docs/guides/using-cloud-monitoring)
- [BigQuery Monitoring Dashboard](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard)
- [Composer Monitoring](https://docs.cloud.google.com/composer/docs/composer-3/monitor-environments)
- [Google Cloud Observability Pricing](https://cloud.google.com/products/observability/pricing)
- [OpenTelemetry Custom Instrumentation](https://docs.cloud.google.com/monitoring/custom-metrics/open-telemetry)

---

# Cloud Logging - Deep Dive for Professional Data Engineer

## Executive Summary

Cloud Logging (formerly Stackdriver Logging) is the centralized logging service in Google Cloud Observability. It ingests, stores, routes, and analyzes log data from GCP services, on-premises systems, and other clouds. For the Data Engineer exam, the critical areas are: understanding log routing architecture (Log Router, sinks, buckets), audit log types and their retention, log-based metrics for pipeline monitoring, and cost-optimized log management strategies. Cloud Logging is tightly integrated with Cloud Monitoring, BigQuery, Cloud Storage, and Pub/Sub, making it fundamental to data pipeline observability.

Key capabilities include:
- **Log ingestion** from 150+ GCP services automatically
- **Log Router** with sinks for routing logs to multiple destinations
- **Log buckets** for storage with configurable retention (1-3,650 days)
- **Audit logs** for security and compliance (Admin Activity, Data Access, System Event, Policy Denied)
- **Log-based metrics** for creating Cloud Monitoring metrics from log content
- **Log Analytics** with BigQuery-compatible SQL queries
- **Logs Explorer** for interactive search and analysis

---

## Architecture

### Log Routing Architecture

```
Log Sources (GCP Services, Apps, VMs)
         |
         v
    Cloud Logging API (entries.write)
         |
         v
    ┌─────────────────────┐
    │     LOG ROUTER      │
    │                     │
    │  ┌───────────────┐  │
    │  │ _Required Sink│──│──> _Required Bucket (400 days, immutable)
    │  └───────────────┘  │
    │                     │
    │  ┌───────────────┐  │
    │  │ _Default Sink │──│──> _Default Bucket (30 days, configurable)
    │  └───────────────┘  │
    │                     │
    │  ┌───────────────┐  │
    │  │ User-Defined  │──│──> Cloud Storage / BigQuery / Pub/Sub /
    │  │    Sinks      │  │    Another Logging Bucket / Splunk /
    │  └───────────────┘  │    Another Project
    │                     │
    │  ┌───────────────┐  │
    │  │ Aggregated    │──│──> (Org/Folder-level routing)
    │  │    Sinks      │  │
    │  └───────────────┘  │
    └─────────────────────┘
```

### Key Architecture Concepts

1. **Log Router**: Processes every log entry received by the Logging API. Evaluates sink filters to determine routing.

2. **Sinks**: Define where log entries are routed. Each sink has:
   - **Inclusion filter**: Matches log entries to route (empty = match all)
   - **Exclusion filters**: Exclude matching entries (up to 50 per sink)
   - **Destination**: Where matched entries go

3. **Log Buckets**: Regional storage containers for logs
   - `_Required`: Admin Activity, System Event, Access Transparency logs (400-day retention, not configurable)
   - `_Default`: All other logs (30-day default, configurable 1-3,650 days)
   - **User-defined buckets**: Custom storage with configurable retention and CMEK

4. **Log Views**: Subset views on buckets for access control (up to 30 per bucket)

5. **Log Scopes**: Group multiple log views and projects for unified querying (up to 100 per resource)

### System-Created Sinks

| Sink | Filter | Destination | Modifiable? |
|------|--------|-------------|-------------|
| `_Required` | Admin Activity, System Event, Access Transparency audit logs | `_Required` bucket | No |
| `_Default` | All logs NOT matched by `_Required` | `_Default` bucket | Yes (can add exclusions, change destination) |

### Routing Rules
- A log entry matches a sink if it matches the inclusion filter AND does not match any exclusion filter
- Exclusion filters are applied AFTER log entries are received (they do not reduce API quota consumption)
- Log entries can be routed to multiple sinks simultaneously

---

## Audit Logs

### Four Types of Audit Logs

| Type | Auto-enabled | Cost | Stored In | Size Limit |
|------|-------------|------|-----------|------------|
| **Admin Activity** | Always on, cannot disable | Free | `_Required` bucket | 512 KiB |
| **System Event** | Always on, cannot disable | Free | `_Required` bucket | 512 KiB |
| **Data Access** | Off by default (except BigQuery) | Charged | `_Default` bucket | 512 KiB |
| **Policy Denied** | Always on | Charged | `_Default` bucket | 512 KiB |

### Audit Log Details

- **Admin Activity**: Records API calls that modify resources (create, delete, update). Always written, always free, 400-day retention in `_Required`.
- **Data Access**: Records API calls that read resource data or metadata. Must be explicitly enabled per service (BigQuery Data Access is enabled by default). Can generate very large volumes.
- **System Event**: Generated by Google systems (not direct user action). Examples: live migration, automatic scaling.
- **Policy Denied**: Generated when a GCP service denies access due to a security policy violation.

### Routing Audit Logs

- Admin Activity and System Event logs are ALWAYS stored in the `_Required` bucket of the project where they originate
- When routed to a different project, they do NOT pass through the destination project's `_Required` or `_Default` sinks
- Aggregated sinks (org/folder level) can centralize audit logs across many projects
- **Intercepting aggregated sinks** prevent logs from reaching project-level sinks (except `_Required`)
- **Non-intercepting aggregated sinks** route copies while still allowing project-level sink processing

---

## Log Sinks and Destinations

### Sink Destinations

| Destination | Use Case | Format |
|-------------|----------|--------|
| **Cloud Logging bucket** | Default storage, Log Analytics | Structured LogEntry |
| **BigQuery dataset** | SQL analysis, long-term analytics | Partitioned tables, schema auto-generated |
| **Cloud Storage bucket** | Archival, compliance, cost-effective long-term | JSON files in hourly shards |
| **Pub/Sub topic** | Real-time streaming to external systems (Splunk, SIEM) | Serialized LogEntry |
| **Another GCP project** | Centralized logging across projects | Re-routed through destination project's sinks |

### Sink Configuration
- Up to 200 sinks per project (also applies to billing accounts, folders, organizations)
- Filter length: up to 20,000 characters
- Sink names cannot be renamed after creation (must delete and recreate)
- BigQuery destination: supports partitioned tables for cost-efficient queries
- Cloud Storage: files organized by log type and date; batch delivery (not real-time)

### Aggregated Sinks
- Created at **organization** or **folder** level
- Route logs from all child resources (projects, folders)
- **Intercepting**: Prevents logs from reaching child project sinks (except `_Required`)
- **Non-intercepting**: Routes copies of logs without affecting child project routing
- Use cases: centralized SIEM integration, compliance archival

---

## Log-Based Metrics

### Types
| Type | Description | Scope |
|------|-------------|-------|
| **System-defined** | Pre-built by Google (e.g., log byte count, entry count) | Global |
| **User-defined counter** | Counts log entries matching a filter | Project or bucket-scoped |
| **User-defined distribution** | Extracts numeric values (e.g., latency) into histograms | Project or bucket-scoped |

### Counter Metrics
- Count log entries matching a filter
- Support labels extracted via regex from log entry fields
- Example: Count error logs from a specific service

### Distribution Metrics
- Extract numeric values from log entries
- Collect into histogram buckets
- Use for latency tracking, size monitoring, etc.
- Require specifying a field name and optional regex extraction

### Key Characteristics
- Data is NOT retroactive -- metrics only capture data from log entries received after metric creation
- System log-based metrics calculate from included logs only
- User-defined log-based metrics calculate from BOTH included and excluded logs
- Values written to Cloud Monitoring every minute
- Time series can have gaps if no matching log entries arrive

### Limits
| Category | Limit |
|----------|-------|
| Metric descriptors per project | 500 |
| Labels per metric | 10 |
| Label value length | 1,024 bytes |
| Filter length | 20,000 characters |
| Active time series per metric | 30,000 |
| Histogram buckets per distribution | 200 |
| Data retention | Same as Cloud Monitoring (6 weeks for log-based metrics) |

---

## Log Analytics (Observability Analytics)

### Overview
- Upgrade log buckets to use **Observability Analytics**
- Query log data using **BigQuery-standard SQL**
- Create **linked datasets** in BigQuery for cross-analysis with other BigQuery data
- No data movement required -- queries run directly on log bucket data

### Key Features
- SQL-based querying of logs (as opposed to Logging query language)
- Join log data with BigQuery tables
- Use BigQuery ML on log data
- Create views and scheduled queries

### Limits
| Category | Limit |
|----------|-------|
| Analytics views per project | 100 |
| Analytics views per region per project | 50 |
| Regions with analytics views per project | 10 |

---

## Pricing & Cost Optimization

### Pricing Model

| Component | Pricing |
|-----------|---------|
| **Ingestion** | First 50 GiB/project/month free; then charged per GiB |
| **Admin Activity & System Event logs** | Always free (both ingestion and storage) |
| **Data Access logs** | Charged for ingestion |
| **Storage beyond default retention** | Charged per GiB/month (after 30-day default) |
| **Routing to destinations** | No charge for routing itself; destination costs apply |

### Cost Optimization Strategies

1. **Exclude unnecessary logs** using sink exclusion filters
   - Exclude verbose debug/info logs from `_Default` sink
   - Example: `severity < WARNING` to exclude low-severity logs

2. **Control Data Access audit logs**
   - Only enable for services where needed
   - These can be extremely high-volume and expensive

3. **Use appropriate retention periods**
   - Set custom retention on `_Default` bucket (1-3,650 days)
   - Don't over-retain -- 30 days is often sufficient for operational logs

4. **Route to cheaper storage for archival**
   - Route to Cloud Storage for long-term compliance (much cheaper)
   - Route to BigQuery only when you need SQL analytics

5. **Use bucket-scoped log-based metrics**
   - More efficient than project-scoped metrics when only specific logs matter

6. **Monitor ingestion volume**
   - Set up alerting on monthly log ingestion
   - Use the Logs Storage page to review billable storage

7. **Use exclusion filters wisely**
   - Exclusion filters prevent storage but do NOT reduce API quota usage
   - Logs are still received by the API before being excluded

---

## Limitations & Quotas

### Log Retention Periods

| Bucket Type | Default Retention | Custom Retention |
|-------------|-------------------|------------------|
| `_Required` | 400 days | Not configurable |
| `_Default` | 30 days | 1 to 3,650 days |
| User-defined | 30 days | 1 to 3,650 days |

### Ingestion Quotas

| Region Category | Default Quota |
|-----------------|---------------|
| Major regions (us-central1, europe-west1, etc.) | 4.8 GB/min per project |
| Other regions | 300 MB/min per project |

### Key Limits

| Category | Limit |
|----------|-------|
| LogEntry size | 256 KiB |
| Audit log entry size | 512 KiB |
| Labels per LogEntry | 64 |
| Sinks per project | 200 |
| Exclusion filters per sink | 50 |
| Log buckets per project | 100 |
| Log views per bucket | 30 |
| Query language query length | 20,000 characters |
| Query fanout | 200 buckets |
| Custom indexed fields per bucket | 20 |

---

## Security & Compliance

### IAM Roles

| Role | Description |
|------|-------------|
| `roles/logging.viewer` | Read logs in `_Default` and user-defined buckets |
| `roles/logging.privateLogViewer` | Read logs including Data Access audit logs |
| `roles/logging.admin` | Full logging access |
| `roles/logging.logWriter` | Write log entries |
| `roles/logging.configWriter` | Create/manage sinks, buckets, exclusions |
| `roles/logging.bucketWriter` | Write to specific log buckets |

### Data Protection

- **CMEK (Customer-Managed Encryption Keys)**: Encrypt log buckets with your own keys managed in Cloud KMS
- **Default encryption**: Logs encrypted at rest with Google-managed keys
- **Regional storage**: Log buckets are regional resources; data stays in the specified region
- **Default resource location**: Organization-level setting to auto-assign regions for new `_Default` and `_Required` buckets

### Compliance Features

- **Immutable `_Required` bucket**: Cannot be deleted or modified, ensuring Admin Activity logs are always preserved
- **Organization-level sinks**: Centralize audit logs for compliance requirements
- **Log copy operations**: Manually copy stored logs to Cloud Storage for auditor access
- **Data Access logs**: Track who accessed what data and when (critical for HIPAA, SOX, PCI)

### Access Control with Log Views

- Create log views on buckets to restrict access to specific log types
- Grant `roles/logging.viewAccessor` for read access to specific views
- Useful for giving teams access to their logs without exposing other teams' data

---

## Operational Excellence & Reliability

### Best Practices for Data Pipeline Logging

1. **Structured logging**: Use structured `jsonPayload` instead of plain text for easier parsing and filtering
2. **Consistent severity levels**: Map application log levels to Cloud Logging severity (DEBUG, INFO, WARNING, ERROR, CRITICAL)
3. **Correlation IDs**: Include trace IDs and request IDs in log entries for end-to-end tracing
4. **Resource labels**: Ensure proper `resource.type` and `resource.labels` for accurate attribution

### Log-Based Alerting for Pipelines

1. **Error rate alerts**: Create log-based metrics counting error-level logs per pipeline, then alert on thresholds
2. **Pattern detection**: Alert on specific log patterns (e.g., "quota exceeded", "permission denied", "deadline exceeded")
3. **Data Access monitoring**: Enable and alert on Data Access logs for sensitive datasets

### Centralized Logging Strategy

1. **Organization-level aggregated sinks** for security logs to a central project
2. **Folder-level sinks** for department-specific log centralization
3. **Project-level sinks** for application-specific routing
4. Route all logs through a central project for unified analysis
5. Use intercepting sinks cautiously -- they prevent project-level `_Default` routing

---

## Best Practices

1. **Enable Data Access audit logs selectively** -- they can be very large; enable only where compliance requires
2. **Use organization-level default resource location** to ensure logs are stored in compliant regions
3. **Create log sinks BEFORE your organization receives log data** for complete capture
4. **Test sink filters** using "Preview logs" before deploying
5. **Route to BigQuery** for analytical workloads; use partitioned tables for cost efficiency
6. **Route to Cloud Storage** for archival/compliance (cheaper than log bucket retention beyond 30 days)
7. **Use Pub/Sub sinks** for real-time integration with SIEM tools (Splunk, Elastic, etc.)
8. **Monitor quota usage** -- set alerts on regional ingestion quotas to prevent log loss
9. **Use Log Analytics** (Observability Analytics) instead of exporting to BigQuery when you only need SQL queries on logs
10. **Index custom fields** (up to 20 per bucket) for faster queries on frequently filtered fields

---

## Alternatives & Comparison

| Feature | Cloud Logging | Elastic/ELK | Splunk | Datadog Logs |
|---------|--------------|-------------|--------|-------------|
| GCP Integration | Native | Agent-based | Agent + Pub/Sub | Agent-based |
| Query Language | Logging QL, SQL | KQL, Lucene | SPL | Log search syntax |
| Retention | 1-3,650 days | Configurable | Configurable | Configurable |
| Log Routing | Built-in Log Router | Logstash/Beats | Forwarders | Pipelines |
| Analytics | SQL via Log Analytics | Kibana | Splunk Search | Log Analytics |
| Cost Model | Per-GiB ingestion + retention | Self-managed or SaaS | Per-GiB ingestion | Per-GiB ingestion |
| Alert on Logs | Log-based alerts | Watcher/Rules | Alerts | Log Monitors |

### When to Use Cloud Logging
- GCP-native workloads for seamless integration
- Compliance requiring audit log immutability
- Cost-effective logging with free tier and selective retention
- Need for SQL analytics on logs (Log Analytics)

### When to Consider Alternatives
- Multi-cloud or hybrid environments needing unified logging
- Advanced log analytics with complex correlation (Splunk, Elastic)
- Existing investment in third-party SIEM tools

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **Audit log types**: Know which are always enabled (Admin Activity, System Event), which require enabling (Data Access), and which are free vs charged.

2. **`_Required` vs `_Default` bucket**: `_Required` has 400-day retention, is immutable, stores Admin Activity and System Event logs. `_Default` has configurable retention, stores everything else.

3. **Sink routing logic**: Inclusion filter + no exclusion filter match = route. Empty inclusion filter = match all. Exclusion filters do NOT reduce API quota.

4. **Log-based metrics data retention**: Only 6 weeks (not 24 months like some other metrics). This is a common exam trap.

5. **Aggregated sinks**: Know intercepting vs non-intercepting. Intercepting sinks prevent child project `_Default` sink processing.

6. **Data Access logs**: Disabled by default except for BigQuery. Must be explicitly enabled. Can generate massive volumes and costs.

7. **Sink destinations**: Know all five -- Logging bucket, BigQuery, Cloud Storage, Pub/Sub, another project. Cloud Storage delivery is batch (not real-time).

8. **Log-based metrics vs log-based alerts**: Log-based metrics create time-series in Cloud Monitoring. Log-based alerts fire directly on log entry content without creating a metric.

9. **CMEK for log buckets**: Customer-managed encryption keys can be applied to log buckets for compliance. Default encryption uses Google-managed keys.

10. **Regional storage**: Log buckets are regional. Choose regions to comply with data sovereignty requirements. Use organization-level default resource location.

### Common Pitfalls

- **Thinking exclusion filters reduce API quota**: They don't -- log entries are received first, then excluded from storage
- **Confusing log-based metrics retention with log retention**: Log-based metrics are stored in Cloud Monitoring (6 weeks retention), not in Logging
- **Forgetting that Admin Activity logs cannot be disabled or excluded**: They always flow to `_Required`
- **Not understanding sink service account permissions**: Sinks use a Google-managed service account that needs appropriate permissions on the destination
- **Assuming Cloud Storage sink delivery is real-time**: It is batch-oriented with hourly file organization
- **Overlooking that routed logs to another project don't pass through that project's `_Required`/`_Default` sinks**: They need a dedicated sink in the destination project

---

## References

- [Cloud Logging Overview](https://docs.cloud.google.com/logging/docs)
- [Audit Logs Overview](https://docs.cloud.google.com/logging/docs/audit)
- [Audit Logs Best Practices](https://docs.cloud.google.com/logging/docs/audit/best-practices)
- [Log Router Overview](https://docs.cloud.google.com/logging/docs/routing/overview)
- [Route Logs to Supported Destinations](https://docs.cloud.google.com/logging/docs/export/configure_export_v2)
- [Aggregated Sinks Overview](https://docs.cloud.google.com/logging/docs/export/aggregated_sinks_overview)
- [Log-Based Metrics Overview](https://docs.cloud.google.com/logging/docs/logs-based-metrics)
- [Counter Metrics](https://docs.cloud.google.com/logging/docs/logs-based-metrics/counter-metrics)
- [Distribution Metrics](https://docs.cloud.google.com/logging/docs/logs-based-metrics/distribution-metrics)
- [Logging Quotas and Limits](https://docs.cloud.google.com/logging/quotas)
- [Configure Custom Retention](https://docs.cloud.google.com/logging/docs/buckets#custom-retention)
- [CMEK for Log Storage](https://docs.cloud.google.com/logging/docs/routing/managed-encryption-storage)
- [Google Cloud Observability Pricing](https://cloud.google.com/products/observability/pricing)

---

# BigQuery Admin Panel and INFORMATION_SCHEMA - Deep Dive for Professional Data Engineer

## Executive Summary

BigQuery INFORMATION_SCHEMA views are system-defined metadata views that expose real-time and historical information about BigQuery resources, jobs, and configurations. Combined with the BigQuery Admin panel (Monitoring page in the Console), they provide a comprehensive observability layer for BigQuery administrators and data engineers. For the exam, you must understand which INFORMATION_SCHEMA views exist, how to query them for slot utilization, job optimization, and cost analysis, and how the Admin resource charts visualize this data. This is one of the most practically tested areas on the Data Engineer exam.

Key capabilities include:
- **INFORMATION_SCHEMA views** for metadata on jobs, tables, datasets, reservations, streaming, and more
- **Admin resource charts** for visual monitoring of slot usage, job concurrency, and bytes processed
- **Operational health dashboard** for organization-wide reservation monitoring
- **Jobs Explorer** for interactive job analysis
- **Audit logs** for tracking BigQuery operations
- **180-day job history** for deep retrospective analysis

---

## Architecture

### INFORMATION_SCHEMA View Categories

```
INFORMATION_SCHEMA Views
├── Dataset-scoped views (require dataset qualifier)
│   ├── TABLES / TABLE_OPTIONS
│   ├── COLUMNS / COLUMN_FIELD_PATHS
│   ├── TABLE_CONSTRAINTS / KEY_COLUMN_USAGE
│   ├── PARTITIONS
│   └── VIEWS / MATERIALIZED_VIEWS
│
├── Project-scoped views (require region qualifier)
│   ├── JOBS / JOBS_BY_PROJECT
│   ├── JOBS_TIMELINE / JOBS_TIMELINE_BY_PROJECT
│   ├── TABLE_STORAGE / TABLE_STORAGE_BY_PROJECT
│   ├── STREAMING_TIMELINE / STREAMING_TIMELINE_BY_PROJECT
│   ├── ASSIGNMENTS / ASSIGNMENTS_BY_PROJECT
│   ├── CAPACITY_COMMITMENTS / CAPACITY_COMMITMENTS_BY_PROJECT
│   ├── RESERVATIONS / RESERVATIONS_BY_PROJECT
│   └── RESERVATION_CHANGES / RESERVATION_CHANGES_BY_PROJECT
│
└── Organization-scoped views (require region qualifier)
    ├── JOBS_BY_ORGANIZATION
    ├── TABLE_STORAGE_BY_ORGANIZATION
    └── STREAMING_TIMELINE_BY_ORGANIZATION
```

### Admin Console Components

```
BigQuery Console > Monitoring Page
├── Operational Health Tab
│   ├── Summary View (all locations, last 30 minutes)
│   └── Detailed View (specific location/reservation)
│       ├── Slot usage
│       ├── Shuffle usage
│       ├── Job concurrency
│       ├── Errors
│       ├── Job duration
│       ├── Bytes processed
│       └── Total storage
│
├── Resource Utilization Tab
│   ├── Reservation Slot Usage
│   ├── Edition Utilization Overview
│   ├── On-Demand Slot Usage
│   └── Custom Metric Views
│
└── Jobs Explorer
    ├── Filter by project, user, reservation
    ├── Job type analysis
    └── Performance details
```

---

## INFORMATION_SCHEMA Views - Detailed Reference

### JOBS and JOBS_BY_PROJECT

The most important view for Data Engineer exam questions. Contains running jobs plus job history for the **past 180 days**.

**Key Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `job_id` | STRING | Unique job identifier |
| `user_email` | STRING | User or service account that ran the job (clustering column) |
| `job_type` | STRING | QUERY, LOAD, EXTRACT, COPY |
| `statement_type` | STRING | SELECT, INSERT, UPDATE, DELETE, MERGE, CREATE_TABLE, SCRIPT, etc. |
| `priority` | STRING | INTERACTIVE or BATCH |
| `state` | STRING | RUNNING, DONE, PENDING |
| `creation_time` | TIMESTAMP | When the job was created (partitioning column) |
| `start_time` | TIMESTAMP | When the job started executing |
| `end_time` | TIMESTAMP | When the job completed |
| `total_bytes_processed` | INTEGER | Bytes scanned by the job |
| `total_bytes_billed` | INTEGER | Bytes billed (on-demand pricing) |
| `total_slot_ms` | INTEGER | Slot milliseconds consumed |
| `cache_hit` | BOOLEAN | Whether results came from cache |
| `reservation_id` | STRING | Reservation used by the job |
| `error_result` | RECORD | Error details if job failed |
| `query_info.performance_insights` | RECORD | Performance recommendations |
| `query_info.query_hashes.normalized_literals` | STRING | Hash for identifying equivalent queries |
| `bi_engine_statistics` | RECORD | BI Engine acceleration details |

**Critical Scoping Rules:**
- `JOBS_BY_PROJECT`: Shows jobs in the current project
- `JOBS_BY_ORGANIZATION`: Shows jobs across the entire organization
- Always requires a region qualifier: `` `region-us`.INFORMATION_SCHEMA.JOBS ``
- Data retention: **180 days**
- Partitioned by `creation_time`, clustered by `user_email`

### JOBS_TIMELINE and JOBS_TIMELINE_BY_PROJECT

Provides per-second slot utilization data for jobs. Each row represents one second of a job's execution.

**Key Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `job_id` | STRING | Job identifier |
| `period_start` | TIMESTAMP | Start of the 1-second period |
| `period_slot_ms` | INTEGER | Slot milliseconds used in this period |
| `period_shuffle_ram_usage_ratio` | FLOAT | Shuffle RAM usage ratio |
| `period_estimated_runnable_units` | INTEGER | Units of schedulable work |

**Use Cases:**
- Real-time slot usage analysis
- Identify peak usage periods
- Match slot usage behavior from Admin resource charts

### TABLE_STORAGE

Current snapshot of storage usage per table/materialized view.

**Key Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `total_rows` | INT64 | Total rows in the table |
| `total_logical_bytes` | INT64 | Uncompressed logical bytes |
| `active_logical_bytes` | INT64 | Logical bytes younger than 90 days |
| `long_term_logical_bytes` | INT64 | Logical bytes older than 90 days |
| `total_physical_bytes` | INT64 | Compressed physical bytes (active + long-term + time-travel) |
| `active_physical_bytes` | INT64 | Physical bytes younger than 90 days |
| `time_travel_physical_bytes` | INT64 | Physical bytes for time-travel storage |
| `fail_safe_physical_bytes` | INT64 | Physical bytes for fail-safe storage |
| `storage_last_modified_time` | TIMESTAMP | Last data write time |

**Billing Model Estimation:**
- **Logical billing**: Use `active_logical_bytes` + `long_term_logical_bytes`
- **Physical billing**: Use `active_physical_bytes` + `fail_safe_physical_bytes` + `long_term_physical_bytes`

### PARTITIONS

Per-partition metadata for tables.

| Column | Type | Description |
|--------|------|-------------|
| `partition_id` | STRING | Partition identifier (NULL for unpartitioned) |
| `total_rows` | INTEGER | Rows in partition |
| `total_logical_bytes` | INTEGER | Logical bytes |
| `total_billable_bytes` | INTEGER | Billable bytes |
| `last_modified_time` | TIMESTAMP | Last data write to partition |
| `storage_tier` | STRING | ACTIVE or LONG_TERM |

### STREAMING_TIMELINE

Per-minute aggregated streaming statistics for legacy `tabledata.insertAll` (NOT Storage Write API).

| Column | Type | Description |
|--------|------|-------------|
| `start_timestamp` | TIMESTAMP | 1-minute interval start (partitioning column) |
| `table_id` | STRING | Table receiving streaming inserts |
| `error_code` | STRING | Error code (NULL for success) |
| `total_requests` | INTEGER | Request count in interval |
| `total_rows` | INTEGER | Row count in interval |
| `total_input_bytes` | INTEGER | Byte count in interval |

Data retention: **180 days**

### Reservation-Related Views

| View | Description |
|------|-------------|
| `RESERVATIONS` | Current reservations (name, slot capacity, edition) |
| `RESERVATION_CHANGES` | History of reservation modifications |
| `CAPACITY_COMMITMENTS` | Current capacity commitments (slot count, plan, state) |
| `ASSIGNMENTS` | Current reservation assignments (job type, assignee) |

---

## Common Query Patterns

### Calculate Average Slot Utilization (7 Days)

```sql
SELECT
  SUM(total_slot_ms) / (1000 * 60 * 60 * 24 * 7) AS avg_slots
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  creation_time BETWEEN
    TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 8 DAY)
    AND CURRENT_TIMESTAMP()
  AND job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
  AND end_time BETWEEN
    TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
    AND CURRENT_TIMESTAMP();
```

**Key notes:**
- Filter `creation_time` first (it's the partition column) for efficient scanning
- Exclude `SCRIPT` statement_type to avoid double-counting (parent SCRIPT job includes child job totals)
- SCRIPT jobs have `reservation_id = NULL`

### Bytes Processed per User

```sql
SELECT
  user_email,
  SUM(total_bytes_billed) AS bytes_billed
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
GROUP BY user_email
ORDER BY bytes_billed DESC;
```

### Top 10 Most Expensive Queries

```sql
SELECT
  job_id,
  user_email,
  total_bytes_billed,
  total_slot_ms,
  TIMESTAMP_DIFF(end_time, start_time, SECOND) AS duration_seconds,
  query_info.query_hashes.normalized_literals AS query_hash
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
  AND state = 'DONE'
ORDER BY total_bytes_billed DESC
LIMIT 10;
```

### Identify Reservation Slot Usage

```sql
SELECT
  reservation_id,
  AVG(TIMESTAMP_DIFF(end_time, creation_time, MILLISECOND)) AS avg_latency_ms,
  SUM(total_bytes_processed) AS total_bytes,
  COUNT(*) AS query_count
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION
WHERE
  creation_time >= '2024-06-25 00:00:00'
  AND creation_time < '2024-06-30 00:00:00'
  AND (statement_type != 'SCRIPT' OR statement_type IS NULL)
  AND reservation_id = 'my_reservation'
GROUP BY reservation_id;
```

### Storage Cost Analysis

```sql
SELECT
  project_id,
  table_schema AS dataset_id,
  table_name,
  total_logical_bytes / POW(1024, 3) AS total_gb,
  active_logical_bytes / POW(1024, 3) AS active_gb,
  long_term_logical_bytes / POW(1024, 3) AS long_term_gb,
  time_travel_physical_bytes / POW(1024, 3) AS time_travel_gb
FROM `region-us`.INFORMATION_SCHEMA.TABLE_STORAGE
ORDER BY total_logical_bytes DESC
LIMIT 20;
```

### Streaming Error Analysis

```sql
SELECT
  TIMESTAMP_TRUNC(start_timestamp, DAY) AS day,
  table_id,
  error_code,
  SUM(total_requests) AS num_requests,
  SUM(total_rows) AS num_rows
FROM `region-us`.INFORMATION_SCHEMA.STREAMING_TIMELINE
WHERE table_id = 'my_table'
GROUP BY day, table_id, error_code
ORDER BY day DESC;
```

---

## Admin Resource Charts

### Operational Health Dashboard

- Displays organization-wide metrics across all locations and reservations
- Metrics: slot usage, shuffle usage, job concurrency, errors, job duration, bytes processed, total storage
- **Does NOT monitor on-demand workloads** (only capacity-based)
- Data sources: `INFORMATION_SCHEMA.JOBS`, `JOBS_TIMELINE`, `RESERVATIONS`, `TABLE_STORAGE`
- Live data toggle: queries fresh data every 5 minutes (default: data may be up to 1 hour stale)
- Maximum lookback: 30 days

### Resource Utilization Charts

- Track past resource use for capacity planning and troubleshooting
- Configurable metric views:
  - **Reservation slot usage**: Total slots, idle slots, baseline/autoscaled slots
  - **Edition utilization overview**: Slot utilization across editions
  - **On-demand slot usage**: For non-reservation workloads
- Grouping: by reservation, project, user, job type
- Filtering: by project, reservation, user, statement type
- Data can be updated in real time with Live Data toggle

### Jobs Explorer

- Interactive tool for analyzing individual jobs
- Filter by: project, user, reservation, job type, time range
- View: job details, slot usage timeline, performance insights
- Link to query plan and execution details

---

## Tradeoffs

| Consideration | Tradeoff |
|---------------|----------|
| **INFORMATION_SCHEMA queries cost** | Queries against INFORMATION_SCHEMA consume slots/bytes like regular queries. Large organization-scoped queries can be expensive. |
| **Real-time vs cost** | Live Data mode in admin charts queries fresh data every 5 minutes but consumes more resources. Default staleness of ~1 hour is more efficient. |
| **180-day retention** | Job history beyond 180 days is lost. For longer retention, export to BigQuery tables or Cloud Storage. |
| **Organization vs project scope** | `_BY_ORGANIZATION` views show all jobs across the org but require higher permissions and can be expensive to query. |
| **SELECT * vs explicit columns** | Always list explicit columns in INFORMATION_SCHEMA queries. Schema changes can break `SELECT *` queries. |
| **Partitioning awareness** | Always filter on `creation_time` first (partition column) to minimize scanned data and cost. |

---

## Pricing & Cost Optimization

### Cost of INFORMATION_SCHEMA Queries

- INFORMATION_SCHEMA queries are treated as regular BigQuery queries
- On-demand: charged per bytes scanned
- Capacity-based: consume slots from your reservation
- `JOBS_BY_ORGANIZATION` queries can scan very large volumes across the entire org

### Cost Optimization Strategies

1. **Always filter by `creation_time`** (partition column) to minimize scans
2. **Use `_BY_PROJECT` views** when org-wide visibility is not needed
3. **Avoid `SELECT *`** -- explicitly list needed columns
4. **Exclude `SCRIPT` statement types** to avoid double-counting in aggregations
5. **Schedule regular exports** of INFORMATION_SCHEMA data to a dedicated table for cheaper retrospective analysis
6. **Use materialized views** on frequently-queried INFORMATION_SCHEMA patterns
7. **Set up Cloud Monitoring alerts** on slot utilization to avoid over-provisioning
8. **Use `TABLE_STORAGE` views** to identify tables with high time-travel or fail-safe storage costs

### Reservation Cost Attribution

- `INFORMATION_SCHEMA.JOBS` includes `reservation_id` for per-project cost attribution
- "Analysis Slots Attribution" line item in Cloud Billing shows slot hours per project (no additional cost)
- Use `total_slot_ms` for accurate cost allocation across teams/projects

---

## Limitations & Quotas

### Data Retention

| View | Retention |
|------|-----------|
| JOBS / JOBS_TIMELINE | 180 days |
| STREAMING_TIMELINE | 180 days |
| TABLE_STORAGE | Current snapshot (not historical) |
| RESERVATIONS / ASSIGNMENTS / CAPACITY_COMMITMENTS | Current state only |
| RESERVATION_CHANGES | Historical |

### Key Limitations

- **Project migration**: If a project migrates to a new organization, job data before the migration date is not accessible via INFORMATION_SCHEMA.JOBS
- **TABLE_STORAGE delays**: Updates can be delayed by seconds to minutes; partition/table expiration changes may take up to a day
- **Dataset deletion**: If a dataset with 1000+ tables is deleted, TABLE_STORAGE may not reflect the change until the time-travel window passes
- **Streaming views**: Only cover legacy `tabledata.insertAll` method, NOT the Storage Write API
- **total_bytes_billed**: Empty for queries on tables with row-level access policies
- **On-demand workloads**: NOT visible in the Operational Health dashboard (only capacity-based)

---

## Security & Compliance

### Required IAM Permissions

| View | Permission Required | Predefined Roles |
|------|-------------------|-----------------|
| JOBS_BY_PROJECT | `bigquery.jobs.listAll` (all jobs) or `bigquery.jobs.list` (own jobs) | `roles/bigquery.admin`, `roles/bigquery.resourceAdmin` |
| JOBS_BY_ORGANIZATION | `bigquery.jobs.listAll` at org level | `roles/bigquery.admin` (org level) |
| TABLE_STORAGE | `bigquery.tables.list` | `roles/bigquery.dataViewer`, `roles/bigquery.metadataViewer` |
| STREAMING_TIMELINE | `bigquery.tables.list` | `roles/bigquery.dataViewer` |
| RESERVATIONS / ASSIGNMENTS / CAPACITY_COMMITMENTS | `bigquery.reservations.list` / `bigquery.reservationAssignments.list` / `bigquery.capacityCommitments.list` | `roles/bigquery.resourceViewer` |

### Audit Logs for BigQuery

- **Admin Activity logs**: Always enabled for BigQuery admin operations (create/delete datasets, tables, reservations)
- **Data Access logs**: Enabled by default for BigQuery. Record query execution, data reads, metadata access
- BigQuery Data Access audit logs include the SQL query text, making them valuable for compliance auditing
- Route BigQuery audit logs to a dedicated sink for long-term retention beyond 400 days

---

## Operational Excellence & Reliability

### Monitoring Strategy

1. **Slot utilization monitoring**:
   - Query `INFORMATION_SCHEMA.JOBS` for average slot usage
   - Set Cloud Monitoring alerts when slot usage exceeds 80% of reservation capacity
   - Monitor idle slot borrowing with resource utilization charts

2. **Query performance monitoring**:
   - Track `total_slot_ms` and `TIMESTAMP_DIFF(end_time, start_time)` per job
   - Identify slow queries using `query_info.performance_insights`
   - Use `query_info.query_hashes.normalized_literals` to group equivalent queries

3. **Cost monitoring**:
   - Track `total_bytes_billed` per user/project
   - Monitor storage growth via `TABLE_STORAGE`
   - Set budget alerts for unexpected cost spikes

4. **Error monitoring**:
   - Query `error_result` in JOBS view for failed jobs
   - Monitor streaming errors via `STREAMING_TIMELINE`
   - Alert on job failure rates

---

## Best Practices

1. **Always filter by `creation_time`** in JOBS queries -- it's the partition column
2. **Exclude `SCRIPT` jobs** when aggregating `total_slot_ms` or `total_bytes_processed` to avoid double-counting
3. **Use explicit column lists** instead of `SELECT *` for schema stability
4. **Schedule INFORMATION_SCHEMA exports** to dedicated tables for long-term trend analysis beyond 180 days
5. **Use `query_hashes`** to identify and optimize repeated expensive queries
6. **Monitor autoscaling** with short time frames (1-15 second alignment periods) for accurate slot usage
7. **Combine INFORMATION_SCHEMA with Cloud Monitoring** for comprehensive observability
8. **Use TABLE_STORAGE views** to proactively manage storage costs (identify large time-travel or fail-safe usage)
9. **Set up cost attribution** using `reservation_id` and `user_email` from JOBS views
10. **Create saved queries** for common INFORMATION_SCHEMA patterns (daily cost reports, slot usage trends)

---

## Alternatives & Comparison

| Approach | Pros | Cons |
|----------|------|------|
| **INFORMATION_SCHEMA** | SQL-based, detailed, 180-day history | Queries consume resources, no data beyond 180 days |
| **Admin Console (Resource Charts)** | Visual, real-time, no query cost | Limited customization, only 30-day lookback |
| **Cloud Monitoring** | Alerting, dashboards, long retention | Less detailed than INFORMATION_SCHEMA |
| **Audit Logs** | Complete operation history, compliance | Requires log analysis, high volume |
| **BigQuery API (jobs.list)** | Programmatic access | Limited filtering, pagination required |
| **Cloud Billing Export** | Financial analysis | Aggregated, no per-query detail |

### Recommended Combination
- **INFORMATION_SCHEMA** for deep ad-hoc analysis and scheduled reports
- **Admin Console** for daily operational monitoring
- **Cloud Monitoring** for alerting and cross-service dashboards
- **Audit Logs** for security/compliance auditing

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **180-day retention**: INFORMATION_SCHEMA.JOBS retains 180 days of history. If you need longer, export to a table.

2. **SCRIPT double-counting**: Always exclude `statement_type = 'SCRIPT'` when aggregating slot usage or bytes. The parent SCRIPT job includes totals from all child jobs.

3. **Partition column filtering**: `creation_time` is the partition column for JOBS views. Always filter on it first for cost efficiency.

4. **Region qualifier**: All project-scoped and org-scoped INFORMATION_SCHEMA views require a region qualifier (e.g., `` `region-us` ``).

5. **`total_bytes_billed` vs `total_bytes_processed`**: `total_bytes_billed` reflects on-demand billing. For capacity-based pricing, this is informational only. Both are empty for tables with row-level security.

6. **TABLE_STORAGE for cost planning**: Understand `active_logical_bytes` vs `long_term_logical_bytes` for logical billing, and `active_physical_bytes` + `fail_safe_physical_bytes` for physical billing.

7. **STREAMING_TIMELINE only covers legacy insertAll**: The Storage Write API is NOT covered by these views.

8. **Operational Health dashboard excludes on-demand**: Only monitors capacity-based (reservation) workloads.

9. **Admin resource charts data sources**: They query `INFORMATION_SCHEMA.JOBS`, `JOBS_TIMELINE`, `RESERVATIONS`, and `TABLE_STORAGE` internally.

10. **Slot utilization formula**: `total_slot_ms / TIMESTAMP_DIFF(end_time, start_time, MILLISECOND)` gives per-job slot utilization. `SUM(total_slot_ms) / (1000 * 60 * 60 * 24 * N)` gives average slots over N days.

### Common Pitfalls

- **Forgetting the region qualifier**: All project/org-scoped views REQUIRE a region qualifier. Omitting it retrieves from all regions, which may be unintended or expensive.
- **Using `SELECT *`**: Schema changes can break queries. Always list columns explicitly.
- **Not filtering by `creation_time`**: Full-table scans of JOBS views covering 180 days are expensive.
- **Confusing `JOBS_BY_PROJECT` and `JOBS_BY_ORGANIZATION`**: Organization scope requires org-level IAM permissions and scans much more data.
- **Assuming TABLE_STORAGE is real-time**: It has delays from seconds to minutes, and up to a day for expiration-based changes.
- **Project migration data loss**: Job data prior to organization migration is not accessible.

---

## References

- [INFORMATION_SCHEMA Introduction](https://docs.cloud.google.com/bigquery/docs/information-schema-intro)
- [JOBS View](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs)
- [JOBS_TIMELINE View](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline)
- [TABLE_STORAGE View](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage)
- [TABLE_STORAGE_BY_ORGANIZATION View](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage-by-organization)
- [PARTITIONS View](https://docs.cloud.google.com/bigquery/docs/information-schema-partitions)
- [STREAMING_TIMELINE View](https://docs.cloud.google.com/bigquery/docs/information-schema-streaming)
- [ASSIGNMENTS View](https://docs.cloud.google.com/bigquery/docs/information-schema-assignments)
- [CAPACITY_COMMITMENTS View](https://docs.cloud.google.com/bigquery/docs/information-schema-capacity-commitments)
- [Admin Resource Charts](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts)
- [Monitor BigQuery Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring)
- [BigQuery Audit Logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs)
- [BigQuery Monitoring Dashboard](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard)

---

# Observability of Data Processes - Deep Dive for Professional Data Engineer

## Executive Summary

Observability of data processes encompasses end-to-end monitoring, logging, and tracing of data pipelines across GCP services. For the Data Engineer exam, this topic integrates knowledge from Cloud Monitoring, Cloud Logging, Dataflow, Composer, BigQuery, and Pub/Sub into a holistic framework. Key areas include: defining SLOs for data pipelines (freshness, correctness, throughput), monitoring Dataflow streaming jobs (system lag, data freshness, watermarks), tracking Composer/Airflow DAG health, and building comprehensive pipeline observability dashboards. This is often tested through scenario-based questions requiring you to choose the right monitoring approach for a given data pipeline architecture.

Key concepts:
- **Data freshness SLOs**: How current is the data in the pipeline?
- **Data correctness SLIs**: What percentage of records are processed without errors?
- **Pipeline throughput**: How much data flows through per unit time?
- **End-to-end latency**: From source event to destination availability
- **Proactive alerting**: Burn-rate alerts, anomaly detection, forecasting
- **Cross-service observability**: Monitoring pipelines that span multiple GCP services

---

## Architecture

### End-to-End Pipeline Observability Model

```
┌──────────────────────────────────────────────────────────────────┐
│                    DATA PIPELINE                                  │
│                                                                   │
│  Sources          Processing           Sinks                      │
│  ┌─────────┐     ┌─────────────┐     ┌──────────────┐           │
│  │ Pub/Sub  │────>│  Dataflow   │────>│  BigQuery    │           │
│  │ GCS      │     │  Dataproc   │     │  Cloud SQL   │           │
│  │ Kafka    │     │  Composer   │     │  Bigtable    │           │
│  │ IoT Core │     │             │     │  GCS         │           │
│  └────┬────┘     └──────┬──────┘     └──────┬───────┘           │
│       │                  │                    │                    │
└───────┼──────────────────┼────────────────────┼───────────────────┘
        │                  │                    │
        v                  v                    v
┌───────────────────────────────────────────────────────────────────┐
│                  OBSERVABILITY LAYER                               │
│                                                                    │
│  ┌────────────────┐  ┌────────────────┐  ┌─────────────────────┐ │
│  │ Cloud          │  │ Cloud          │  │ Cloud               │ │
│  │ Monitoring     │  │ Logging        │  │ Trace               │ │
│  │ - Metrics      │  │ - Structured   │  │ - Distributed       │ │
│  │ - Dashboards   │  │   Logs         │  │   Tracing           │ │
│  │ - Alerting     │  │ - Log-based    │  │ - Latency           │ │
│  │ - SLO          │  │   Metrics      │  │   Analysis          │ │
│  │   Monitoring   │  │ - Audit Logs   │  │                     │ │
│  └────────────────┘  └────────────────┘  └─────────────────────┘ │
│                                                                    │
│  ┌─────────────────────────────────────────────────────────────┐  │
│  │              Alerting & Notification                         │  │
│  │  Email / SMS / PagerDuty / Slack / Pub/Sub / Webhook        │  │
│  └─────────────────────────────────────────────────────────────┘  │
└───────────────────────────────────────────────────────────────────┘
```

### The Three Pillars for Data Pipelines

| Pillar | GCP Service | Application to Data Pipelines |
|--------|-------------|-------------------------------|
| **Metrics** | Cloud Monitoring | System lag, data freshness, element counts, throughput, slot utilization |
| **Logs** | Cloud Logging | Job logs, error details, audit trails, DAG execution logs |
| **Traces** | Cloud Trace | Request-level latency, cross-service correlation (less common for batch) |

---

## Dataflow Monitoring

### Key Dataflow Metrics

#### Overview Metrics

| Metric | Description | Type |
|--------|-------------|------|
| **Data freshness** | Difference between current time and output watermark | Streaming only |
| **System latency** | Maximum duration an element has been processing or awaiting processing | Streaming only |
| **Throughput** | Volume of data processed per second (elements/s, bytes/s) | Both |
| **Worker error log count** | Rate of errors across all workers | Both |

#### Autoscaling Metrics

| Metric | Description |
|--------|-------------|
| Worker count | Current number of worker instances |
| Target workers | Number of workers the autoscaler wants |
| CPU utilization | Average across all workers |
| Backlog time (Streaming Engine) | Estimated time to consume current backlog |

#### I/O Metrics (available in Metrics Explorer)

| Metric | Description |
|--------|-------------|
| `job/pubsub/read_count` | Pub/Sub pull requests from PubsubIO.Read |
| `job/pubsub/write_count` | Pub/Sub publish requests from PubsubIO.Write |
| `job/bigquery/write_count` | BigQuery write requests from BigQueryIO.Write |
| `job/element_count` | Elements per PCollection |
| `job/estimated_byte_count` | Bytes per PCollection |

#### Resource Metrics

| Metric | Description |
|--------|-------------|
| `job/current_num_vcpus` | Current vCPUs in use |
| `job/total_vcpu_time` | Total vCPU usage (vCPU-seconds) |
| `job/total_pd_usage_time` | Persistent Disk usage (GB-seconds) |
| `job/total_memory_usage_time` | Memory usage (GB-seconds) |

### Data Freshness (Deep Dive)

Data freshness = current time - output watermark time

- **What it measures**: How far behind real-time the pipeline's output is
- **The watermark**: Indicates that all elements with event time before T have been processed
- **Healthy value**: Close to zero or the expected processing delay
- **High values indicate**:
  - Performance bottlenecks (high system latency, stuck transforms)
  - Data source bottlenecks (growing backlogs)
  - Unordered sources like Pub/Sub can cause stuck watermarks even at high throughput
  - Frequent retries from failed element processing

### System Latency (Deep Dive)

System latency = maximum time an element has been processing or awaiting processing

- Includes time waiting inside the source
- For multiple sources/sinks: maximum across all paths
- High system latency + data freshness = pipeline cannot keep up with incoming data
- Monitor per-stage system lag with `job/per_stage_system_lag`

### Custom Beam Metrics

Apache Beam supports three metric types:
- **Counter**: Counted values (reported to Monitoring)
- **Distribution**: Statistical distributions (_MAX, _MIN, _MEAN, _COUNT submetrics)
- **Gauge**: Point-in-time values (not reported to Monitoring by Dataflow)

Custom metrics appear as:
- `dataflow.googleapis.com/job/user_counter` (with `metric_name` and `ptransform` labels)
- `custom.googleapis.com/dataflow/<metric-name>` (backward compatibility)
- Limit: 100 custom metrics per project
- Updates reported approximately every 30 seconds

### Storage and Retention
- Job information stored for 30 days
- Operational logs stored in `_Default` log bucket
- Cloud Monitoring metrics follow standard retention (see Cloud Monitoring deep dive)

---

## Cloud Composer (Airflow) Monitoring

### Environment Health

| Metric | API | Description |
|--------|-----|-------------|
| Environment health | `composer.googleapis.com/environment/healthy` | True/False based on liveness DAG |
| Database health | `composer.googleapis.com/environment/database_health` | SQL connection ping |
| Dependency checks | `composer.googleapis.com/environment/health/dependency_check_count` | Service reachability |
| Permission checks | `composer.googleapis.com/environment/health/dependency_permissions_check_count` | Service permissions |

**Liveness DAG**: `airflow_monitoring` DAG runs on schedule. Success = healthy, failure = unhealthy. The DAG is immutable and should not be modified.

### DAG Metrics

| Metric | API | Description |
|--------|-----|-------------|
| DAG run count | `composer.googleapis.com/workflow/run_count` | Number of completed DAG runs |
| DAG run duration | `composer.googleapis.com/workflow/run_duration` | Time for DAG to reach terminal state |
| Task run count | `composer.googleapis.com/workflow/task/run_count` | Completed task runs |
| Task run duration | `composer.googleapis.com/workflow/task/run_duration` | Time per task |
| Task CPU usage | `composer.googleapis.com/workflow/task/cpu_usage` | CPU percentage per task |
| Task memory usage | `composer.googleapis.com/workflow/task/mem_usage` | Memory percentage per task |

### Airflow-Level Metrics

| Metric | Description |
|--------|-------------|
| DAG run schedule delay | Time between expected and actual DAG start |
| Task schedule delay | Time between first task start and DAGrun expected start |
| Finished/started tasks | Per DAG/task counts |
| Task instance queued duration | Time in QUEUED state before RUNNING |
| Killed zombie tasks | Externally killed tasks detected by scheduler |
| Scheduler heartbeats | Scheduler liveness indicator |

### Database Metrics

| Metric | Description |
|--------|-------------|
| CPU utilization | Airflow metadata database CPU |
| Memory utilization | Database memory usage |
| Disk utilization | Database disk usage |
| Connections / max_connections | Active vs available connections |
| Available for failover | HA readiness |

### Worker Metrics

| Metric | Description |
|--------|-------------|
| Task queue length | Tasks waiting in Celery queue |
| Number of Celery workers | Online workers |
| Worker scale factor target | HPA target for auto-scaling |

### Composer Monitoring Best Practices

1. **Alert on environment health**: `composer.googleapis.com/environment/healthy = False`
2. **Monitor DAG schedule delay**: Large delays indicate scheduler overload or resource contention
3. **Track task queue length**: Growing queue indicates insufficient workers
4. **Monitor database utilization**: >80% CPU/memory indicates need for larger environment size
5. **Watch zombie task counts**: High counts indicate workers being killed (OOM, resource limits)
6. **Monitor task queued duration**: Long queue times indicate worker scaling issues

---

## SLOs for Data Pipelines

### Data Freshness SLO Types

Based on the SRE Workbook, the three most common pipeline freshness SLO formats are:

#### 1. Percentage-Based Processing Time
**Format**: "X% of data processed in Y [seconds/minutes/days]"
- Best for: Batch pipelines
- Example: "99% of user activities are accounted for within 30 minutes of match completion"
- Metric: Input/output data sizes at key processing steps relative to elapsed runtime
- Implementation: Request-based SLI with `TimeSeriesRatio`

#### 2. Oldest-Data Age
**Format**: "The oldest data is no older than X [seconds/minutes/days]"
- Best for: Streaming pipelines
- Example: "Product recommendations are generated from activity no older than 5 minutes"
- Metric: `dataflow.googleapis.com/job/per_stage_system_lag` or data freshness
- Implementation: Windows-based SLI with `WindowsBasedSli` and `metricMeanInRange`

#### 3. Job Completion Deadline
**Format**: "Pipeline job completes successfully within X [seconds/minutes/days]"
- Best for: Batch pipelines with deadlines
- Example: "Customer orders from today are processed by 9 AM the next day"
- Metric: Job elapsed time + completion status

### Implementing SLOs in Cloud Monitoring

#### Correctness SLI (Dataflow)

```json
{
  "serviceLevelIndicator": {
    "requestBased": {
      "goodTotalRatio": {
        "totalServiceFilter": "metric.type=\"dataflow.googleapis.com/job/element_count\" resource.type=\"dataflow_job\" resource.label.\"job_name\"=\"my_job\"",
        "badServiceFilter": "metric.type=\"logging.googleapis.com/log_entry_count\" resource.type=\"dataflow_job\" resource.label.\"job_name\"=\"my_job\" metric.label.\"severity\"=\"error\""
      }
    }
  }
}
```

#### Freshness SLI (Request-Based with DistributionCut)

```json
{
  "serviceLevelIndicator": {
    "requestBased": {
      "distributionCut": {
        "distributionFilter": "metric.type=\"dataflow.googleapis.com/job/per_stage_system_lag\" resource.type=\"dataflow_job\" resource.label.\"job_name\"=\"my_job\"",
        "range": { "min": 0, "max": 100 }
      }
    }
  },
  "goal": 0.99,
  "rollingPeriod": "3600s",
  "displayName": "99% data elements processed under 100s"
}
```

#### Freshness SLI (Windows-Based)

```json
{
  "serviceLevelIndicator": {
    "windowsBased": {
      "windowPeriod": "300s",
      "metricMeanInRange": {
        "timeSeries": "metric.type=\"dataflow.googleapis.com/job/per_stage_system_lag\" resource.type=\"dataflow_job\" resource.label.\"job_name\"=\"my_job\"",
        "range": { "min": "0", "max": "100" }
      }
    }
  },
  "goal": 0.99,
  "rollingPeriod": "86400s"
}
```

### SLO Limits
- 500 SLOs per service in Cloud Monitoring

---

## End-to-End Pipeline Monitoring Patterns

### Pattern 1: Streaming Pipeline (Pub/Sub -> Dataflow -> BigQuery)

| Stage | What to Monitor | Metric |
|-------|----------------|--------|
| **Source** | Message backlog | `pubsub.googleapis.com/subscription/num_undelivered_messages` |
| **Source** | Oldest unacked message | `pubsub.googleapis.com/subscription/oldest_unacked_message_age` |
| **Processing** | Data freshness | `dataflow.googleapis.com/job/data_watermark_age` |
| **Processing** | System lag | `dataflow.googleapis.com/job/system_lag` |
| **Processing** | Worker errors | Error log count |
| **Processing** | Autoscaling | Worker count, CPU utilization, backlog time |
| **Sink** | Streaming insert rate | `INFORMATION_SCHEMA.STREAMING_TIMELINE` |
| **Sink** | Insert errors | `STREAMING_TIMELINE.error_code` |
| **End-to-end** | Data latency | Custom metric: event time to BigQuery availability |

**Alert Configuration:**
- System lag > 5 minutes for > 10 minutes
- Pub/Sub backlog age > 15 minutes
- Data freshness > 10 minutes
- Streaming insert error rate > 1%
- Dataflow job failed

### Pattern 2: Batch Pipeline (GCS -> Composer -> Dataflow -> BigQuery)

| Stage | What to Monitor | Metric |
|-------|----------------|--------|
| **Trigger** | File arrival | GCS object creation notification |
| **Orchestration** | DAG health | `composer.googleapis.com/environment/healthy` |
| **Orchestration** | DAG run duration | `composer.googleapis.com/workflow/run_duration` |
| **Orchestration** | Task failures | `composer.googleapis.com/workflow/task/run_count` (with failure filter) |
| **Processing** | Job elapsed time | `dataflow.googleapis.com/job/elapsed_time` |
| **Processing** | Bytes processed | `dataflow.googleapis.com/job/total_bytes` |
| **Processing** | Job status | `dataflow.googleapis.com/job/is_failed` |
| **Sink** | Load job status | `INFORMATION_SCHEMA.JOBS` (job_type = 'LOAD') |
| **End-to-end** | Pipeline completion | Custom metric or DAG success callback |

**Alert Configuration:**
- DAG run duration > 2x expected
- Any task failure
- Dataflow job failure
- Pipeline not completed by SLA deadline

### Pattern 3: ELT Pipeline (Scheduled Queries in BigQuery)

| Stage | What to Monitor | Metric |
|-------|----------------|--------|
| **Scheduling** | Transfer run status | Data Transfer Service metrics |
| **Processing** | Query performance | `INFORMATION_SCHEMA.JOBS` (total_slot_ms, duration) |
| **Processing** | Bytes processed | `INFORMATION_SCHEMA.JOBS.total_bytes_processed` |
| **Processing** | Errors | `INFORMATION_SCHEMA.JOBS.error_result` |
| **Storage** | Table freshness | `INFORMATION_SCHEMA.TABLE_STORAGE.storage_last_modified_time` |
| **Cost** | Bytes billed | `INFORMATION_SCHEMA.JOBS.total_bytes_billed` |

---

## Tradeoffs

| Consideration | Tradeoff |
|---------------|----------|
| **Monitoring granularity** | Finer granularity = more data, higher cost, better debugging. Coarser granularity = cheaper, less precise. |
| **Alert sensitivity** | Too sensitive = alert fatigue. Too lenient = missed issues. Use multi-window burn-rate alerts. |
| **Custom metrics** | Powerful for pipeline-specific monitoring but limited to 100 per project (Dataflow) and incur cost |
| **Real-time vs. batch monitoring** | Real-time monitoring costs more but catches issues faster. Batch monitoring (periodic INFORMATION_SCHEMA queries) is cheaper but delayed |
| **Centralized vs. distributed dashboards** | Centralized gives holistic view but can be complex. Per-pipeline dashboards are simpler but miss cross-pipeline impacts |
| **SLO strictness** | Tight SLOs catch issues early but may trigger unnecessary alerts. Loose SLOs reduce noise but risk missing real problems |

---

## Pricing & Cost Optimization

### Monitoring Costs for Data Pipelines

| Component | Cost Factor |
|-----------|------------|
| **Cloud Monitoring system metrics** | Free for GCP services |
| **Custom metrics (Beam counters)** | Charged per metric ingestion volume |
| **Log-based metrics** | Free to create; log ingestion may be charged |
| **Dataflow worker VM metrics** | Free (system metrics) |
| **Monitoring agent metrics** | Charged as custom metrics |
| **INFORMATION_SCHEMA queries** | Standard BigQuery query costs |
| **Uptime checks** | Free up to limits |

### Cost Optimization

1. **Limit custom Beam metrics** to essential pipeline health indicators (max 100 per project)
2. **Use system metrics** wherever possible before creating custom ones
3. **Aggregate INFORMATION_SCHEMA queries** with scheduled exports instead of repeated ad-hoc queries
4. **Set appropriate alert evaluation windows** to avoid excessive notification costs
5. **Use log-based metrics** instead of custom metrics when the signal is already in logs
6. **Right-size Composer environments** based on database and worker utilization metrics

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| Dataflow custom metrics per project | 100 |
| Dataflow job info retention | 30 days |
| INFORMATION_SCHEMA JOBS retention | 180 days |
| Cloud Monitoring custom metric retention | 24 months (downsampled after 6 weeks) |
| Log-based metric retention | 6 weeks |
| SLOs per service | 500 |
| Dataflow data freshness during job update | Unavailable for several minutes |
| Composer liveness DAG | Immutable, cannot be customized |

---

## Security & Compliance

### Access Control for Observability

| Component | Required Role |
|-----------|--------------|
| View Dataflow metrics | `roles/dataflow.viewer` |
| Write custom metrics from Dataflow | `roles/monitoring.metricWriter` (on worker service account) |
| View Composer metrics | `roles/composer.environmentAndStorageObjectViewer` |
| Query INFORMATION_SCHEMA | Various `bigquery.*` permissions (see BigQuery deep dive) |
| View Cloud Monitoring dashboards | `roles/monitoring.viewer` |
| Configure alerting policies | `roles/monitoring.alertPolicyEditor` |

### Data Pipeline Audit Trail

1. **Dataflow**: Audit logs capture job creation, updates, cancellation
2. **Composer**: Audit logs capture environment operations; Airflow audit logs capture DAG/task actions
3. **BigQuery**: Data Access logs capture queries executed (enabled by default)
4. **Pub/Sub**: Admin Activity logs for topic/subscription management
5. **Cloud Storage**: Data Access logs for object read/write operations

---

## Operational Excellence & Reliability

### Building a Pipeline Observability Framework

#### Step 1: Define SLIs for Each Pipeline

| SLI Type | Streaming Pipeline | Batch Pipeline |
|----------|-------------------|----------------|
| **Freshness** | Data freshness / system lag | Job completion time vs deadline |
| **Correctness** | Error rate (errors/total elements) | Failed records / total records |
| **Throughput** | Elements per second | Records processed per run |
| **Coverage** | % of sources actively ingested | % of expected files processed |

#### Step 2: Set SLOs with Error Budgets

- Define a rolling window (e.g., 30-day rolling)
- Set realistic goals (e.g., 99.5% freshness SLO)
- Calculate error budget: `(1 - SLO) * window = allowed downtime`
- Create burn-rate alerts at multiple speeds (fast-burn, slow-burn)

#### Step 3: Build Layered Dashboards

1. **Executive dashboard**: Pipeline health summary (green/yellow/red per pipeline)
2. **Operations dashboard**: Detailed metrics per pipeline (freshness, throughput, errors)
3. **Debugging dashboard**: Per-worker, per-stage metrics for incident investigation

#### Step 4: Implement Alerting Tiers

| Tier | Urgency | Channel | Example |
|------|---------|---------|---------|
| P1 - Critical | Immediate | PagerDuty, SMS | Pipeline completely down, data loss |
| P2 - High | Within 1 hour | Slack, email | SLO burn rate > 10x, sustained errors |
| P3 - Medium | Within 4 hours | Email | Elevated latency, resource warnings |
| P4 - Low | Next business day | Dashboard/ticket | Cost anomalies, minor performance degradation |

#### Step 5: Runbook Integration

- Link monitoring documentation to alerting policies
- Include diagnostic steps in notification bodies
- Reference relevant dashboards and log queries
- Define escalation paths

---

## Best Practices

1. **Monitor the full pipeline, not just individual components** -- source, processing, and sink metrics must all be tracked
2. **Use data freshness as the primary streaming SLI** -- it captures end-to-end pipeline health in a single metric
3. **Set alerts on Pub/Sub `oldest_unacked_message_age`** -- it is the earliest indicator of pipeline slowdown
4. **Monitor Composer database utilization** -- a full database can silently break DAG scheduling
5. **Use `query_hashes` in INFORMATION_SCHEMA** to track performance trends for equivalent queries over time
6. **Implement dead-letter queues** and monitor their size as a correctness indicator
7. **Create log-based metrics for pipeline-specific error patterns** (e.g., schema mismatch, null key violations)
8. **Monitor autoscaling behavior** in Dataflow -- check that workers are scaling appropriately with load
9. **Use Composer's DAG run duration metric** as a batch pipeline freshness proxy
10. **Combine Cloud Monitoring alerts with INFORMATION_SCHEMA scheduled queries** for comprehensive coverage

---

## Alternatives & Comparison

| Approach | Strengths | Weaknesses |
|----------|-----------|------------|
| **GCP-native (Monitoring + Logging)** | Deep integration, managed, free tier | GCP-only, limited correlation across non-GCP services |
| **Datadog** | Multi-cloud, excellent APM, unified UI | Cost, requires agents, less GCP-native depth |
| **Grafana + Prometheus** | Open source, customizable, PromQL | Self-managed, requires infrastructure |
| **Monte Carlo / Great Expectations** | Data-quality focused, schema monitoring | Separate tool, not infrastructure monitoring |
| **Apache Airflow native monitoring** | Built into orchestrator | Limited to DAG/task scope, no infrastructure view |
| **Custom monitoring (Pub/Sub + Cloud Functions)** | Fully customizable | Build and maintain overhead |

### Recommended Approach
Use **GCP-native observability** as the foundation:
- Cloud Monitoring for metrics and alerting
- Cloud Logging for structured logs and log-based metrics
- INFORMATION_SCHEMA for BigQuery-specific monitoring
- Complement with **data quality tools** (Great Expectations, dbt tests) for data content validation

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **Data freshness metric**: Understand that data freshness = current time minus output watermark. It is the primary health indicator for streaming pipelines.

2. **System lag vs data freshness**: System lag measures processing time for the oldest element. Data freshness measures how far behind real-time the pipeline is. Both being high = under-resourced pipeline.

3. **Pub/Sub backlog as early warning**: `oldest_unacked_message_age` rises before Dataflow metrics show problems. It is the first indicator of pipeline slowdown.

4. **Composer liveness DAG**: `airflow_monitoring` is immutable and reports environment health. Do not modify it.

5. **SLO types for pipelines**: Know the three freshness SLO formats from the SRE Workbook -- percentage-based, oldest-data-age, and job-completion-deadline.

6. **Choosing between DistributionCut and WindowsBasedSli**: DistributionCut for request-based latency percentiles. WindowsBasedSli for time-window compliance.

7. **Dataflow custom metrics**: Counter and Distribution are reported to Cloud Monitoring. Gauge is NOT. Limit of 100 per project.

8. **Cloud Monitoring for cross-service correlation**: Use a shared metrics scope to see Pub/Sub, Dataflow, and BigQuery metrics together.

9. **STREAMING_TIMELINE covers only legacy insertAll**: If the exam mentions Storage Write API, this view does not apply.

10. **Log-based metrics for error patterns**: Create counter metrics from pipeline error logs to track specific failure modes without custom instrumentation.

### Common Pitfalls

- **Monitoring only the processing layer**: Ignoring source (Pub/Sub backlog) and sink (BigQuery insert errors) metrics misses critical signals
- **Not accounting for Dataflow job update downtime**: Data freshness metrics are unavailable for several minutes during job updates
- **Confusing Composer metrics with Airflow metrics**: Composer exposes both GCP-level metrics (`composer.googleapis.com/...`) and Airflow-native metrics. Know which is which.
- **Setting SLOs too tight**: Overly aggressive freshness SLOs lead to alert fatigue, especially during maintenance windows
- **Forgetting that Dataflow Gauge metrics are not reported**: Only Counter and Distribution make it to Cloud Monitoring
- **Not monitoring the monitoring**: If Composer or Dataflow workers cannot reach the Monitoring API (VPC Service Controls, permissions), metrics silently stop flowing

---

## References

- [Dataflow Monitoring Interface](https://docs.cloud.google.com/dataflow/docs/guides/using-monitoring-intf)
- [Dataflow Metrics in Cloud Monitoring](https://docs.cloud.google.com/dataflow/docs/guides/using-cloud-monitoring)
- [Dataflow Autoscaling Metrics](https://docs.cloud.google.com/dataflow/docs/guides/autoscaling-metrics)
- [Dataflow Data Freshness](https://docs.cloud.google.com/dataflow/docs/guides/using-monitoring-intf#data_freshness_streaming)
- [SLO Monitoring Overview](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring)
- [SLI Metrics for Data Processing](https://docs.cloud.google.com/stackdriver/docs/solutions/slo-monitoring/sli-metrics/data-proc-metrics)
- [Plan Pipelines - Data Freshness](https://docs.cloud.google.com/dataflow/docs/guides/plan-pipelines)
- [Composer Monitoring](https://docs.cloud.google.com/composer/docs/composer-3/monitor-environments)
- [Composer Metrics Reference](https://docs.cloud.google.com/monitoring/api/metrics_gcp_c#gcp-composer)
- [BigQuery INFORMATION_SCHEMA Overview](https://docs.cloud.google.com/bigquery/docs/information-schema-intro)
- [BigQuery Admin Resource Charts](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts)
- [Troubleshoot Slow Streaming Jobs](https://docs.cloud.google.com/dataflow/docs/guides/troubleshoot-slow-streaming-jobs)
- [Google Cloud Observability Pricing](https://cloud.google.com/products/observability/pricing)
- [SRE Workbook - Data Processing Pipelines](https://landing.google.com/sre/workbook/chapters/data-processing)

