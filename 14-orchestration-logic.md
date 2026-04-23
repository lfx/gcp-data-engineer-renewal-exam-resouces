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
