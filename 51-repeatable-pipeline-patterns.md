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
