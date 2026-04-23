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
