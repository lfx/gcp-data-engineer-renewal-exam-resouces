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
