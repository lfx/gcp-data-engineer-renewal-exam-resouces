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
