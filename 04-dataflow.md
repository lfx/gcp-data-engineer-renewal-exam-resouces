# Dataflow -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Dataflow is Google Cloud's fully managed, serverless service for executing data processing pipelines written using the **Apache Beam** SDK. It supports both **batch** and **streaming** processing with a unified programming model. Dataflow automatically provisions and manages worker resources, performs autoscaling, and optimizes the execution graph. It is the go-to service for real-time analytics, ETL/ELT pipelines, and data enrichment tasks that require windowing, stateful processing, or exactly-once semantics. Dataflow integrates deeply with Pub/Sub, BigQuery, Cloud Storage, Bigtable, and other GCP services.

---

## Architecture

### Apache Beam Programming Model

Apache Beam provides a portable, unified model for both batch and streaming:

- **Pipeline** -- The top-level container encapsulating the entire data processing workflow.
- **PCollection** -- A distributed dataset; can be bounded (batch) or unbounded (streaming).
- **PTransform** -- A data processing operation (e.g., `ParDo`, `GroupByKey`, `CoGroupByKey`, `Flatten`, `Combine`).
- **I/O Connectors** -- Sources and sinks (Pub/Sub, BigQuery, Kafka, Cloud Storage, JDBC, etc.).
- **Runner** -- The execution engine; `DataflowRunner` submits the pipeline to the Dataflow service.

### Dataflow Service Components

| Component | Description |
|-----------|-------------|
| **Job Manager** | Accepts pipeline graph, optimizes it (fuses stages), and orchestrates execution |
| **Worker VMs** | Compute Engine instances that execute pipeline stages; managed via autoscaling |
| **Dataflow Shuffle** | Service-based shuffle for batch jobs; offloads intermediate data from worker disks |
| **Streaming Engine** | Service-based streaming backend; offloads state management and windowing from worker VMs |
| **Dataflow Prime** | Next-gen runtime with vertical autoscaling (dynamic memory, CPU right-sizing) |

### Runner v2

Runner v2 is the modernized Dataflow worker architecture:

- Required for cross-language pipelines and certain I/O connectors (e.g., Pub/Sub Lite Python connector)
- Required by Streaming Engine for streaming jobs
- Improved resource management and container-based execution
- **Limitations**: `MapState` and `SetState` not supported in Java; `AfterSynchronizedProcessingTime` not supported; classic templates cannot change runner version after build; may increase memory usage for fixed sharding

### Windowing

Windowing divides unbounded PCollections into finite chunks for aggregation:

| Window Type | Beam Name | Description |
|-------------|-----------|-------------|
| **Tumbling** | Fixed | Consistent, disjoint time intervals (e.g., every 30 seconds) |
| **Hopping** | Sliding | Overlapping windows with a period and duration (e.g., 1-min window, 30-sec period) |
| **Session** | Session | Dynamic windows based on gaps in data per key |
| **Global** | Global | A single window for all data (default for batch) |

### Watermarks

A watermark is Dataflow's estimate of when all data for a given window has arrived. Key points:

- The watermark is derived from the data source (e.g., Pub/Sub publish timestamps)
- When the watermark passes the end of a window, results are emitted
- Data arriving after the watermark is considered **late data**
- You can allow late data with `withAllowedLateness()` in Apache Beam

### Triggers

Triggers control when aggregated results are emitted:

| Trigger Type | Fires Based On |
|-------------|----------------|
| **Event-time** | Watermark progress (default) |
| **Processing-time** | Wall-clock time |
| **Data-driven** | Element count or other data properties |
| **Composite** | Combination of the above (e.g., `AfterWatermark().withEarlyFirings().withLateFirings()`) |

Accumulation modes: `ACCUMULATING` (results include all data seen so far) vs. `DISCARDING` (results include only new data since last firing).

### Templates

| Type | Description | Advantages |
|------|-------------|------------|
| **Classic Templates** | Serialized JSON job graph; parameters via `ValueProvider` interface | Simple; Google-provided templates available |
| **Flex Templates** | Docker image in Artifact Registry + spec file in GCS | Dynamic graph construction; no `ValueProvider` needed; supports preprocessing at launch |
| **Google-provided Templates** | Pre-built templates for common scenarios (e.g., Pub/Sub to BigQuery, GCS to BigQuery) | Zero development required for standard patterns |

Flex Templates are recommended for new development. They package the pipeline as a Docker container, allowing custom dependencies, dynamic graph construction, and parameter validation at launch time.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Unified batch + streaming model (Apache Beam) | Steeper learning curve than SQL-based tools |
| Fully managed; no cluster provisioning | Cold start latency (5-7 minutes for template jobs) |
| Automatic horizontal autoscaling | Streaming jobs run continuously (ongoing cost) |
| Exactly-once processing semantics | Complex windowing/trigger logic can be hard to debug |
| Portable code (Beam runs on Flink, Spark, etc.) | Vendor lock-in to Dataflow service features (Shuffle, Streaming Engine, Prime) |
| Streaming Engine offloads state management | Runner v2 has certain limitations (MapState, SetState in Java) |
| FlexRS reduces batch costs by up to 40% | FlexRS jobs have up to 6-hour scheduling delay |

---

## Pricing & Cost Optimization

### Pricing Model

Dataflow charges per job based on:

| Resource | Batch Rate | Streaming Rate |
|----------|-----------|----------------|
| vCPU per hour | $0.056 | $0.069 |
| Memory (GB) per hour | $0.003557 | $0.003557 |
| Dataflow Shuffle (GB) | $0.011 (batch) | N/A |
| Streaming Engine (GB) | N/A | $0.018 |
| Persistent Disk (GB/month) | Standard PD rates | Standard PD rates |
| GPU per hour | Varies by GPU type | Varies by GPU type |

*Prices vary by region; check the pricing page for current rates.*

### Cost Optimization Strategies

1. **FlexRS for batch** -- Use `--flexRSGoal=COST_OPTIMIZED` for non-time-critical batch jobs; uses preemptible VMs + delayed scheduling for up to 40% savings.
2. **Right-size workers** -- Choose appropriate `workerMachineType`; avoid over-provisioning memory/CPU.
3. **Set `maxNumWorkers`** -- Cap the maximum number of workers to control costs.
4. **Use Dataflow Shuffle** (enabled by default for batch) -- Reduces persistent disk usage and improves handling of preemptible VM preemption.
5. **Use Streaming Engine** -- Offloads state to the service; reduces worker disk and memory needs.
6. **Dataflow Prime** -- Enables vertical autoscaling (automatic memory/CPU right-sizing); can reduce over-provisioning.
7. **Avoid very small jobs** -- Consolidate multiple small jobs into fewer larger ones to amortize VM startup costs.
8. **Use `max_workflow_runtime_walltime_seconds`** -- Automatically kill jobs that exceed expected runtime.
9. **Turn off autoscaling** for short-running, predictable batch jobs.
10. **Dynamic thread scaling** -- Let Dataflow tune thread count based on CPU utilization.

---

## Limitations & Quotas

### Quotas

| Quota | Default |
|-------|---------|
| Concurrent jobs per project | 25 (can request increase) |
| Concurrent jobs per organization | 125 |
| Max workers per job | 2,000 (4,000 with Streaming Engine or Dataflow Shuffle) |
| API requests per project per minute | 3,000,000 |
| Job creation requests per user per minute | 60 |
| Monitoring requests per user per minute | 15,000 |
| Shuffle slots per region | Varies (640 in us-central1; 16 in smaller regions) |
| Batch job max runtime | 10 days (auto-cancelled) |

### Limits

| Limit | Value |
|-------|-------|
| Max job creation request size | 10 MB |
| Max template launch request size | 1 MB |
| Max single element size | 2 GB (80 MB with Streaming Engine) |
| Max key size (batch) | 1.5 MB (2 MB Streaming Engine, degraded over 64 KB) |
| Max side input shards | 20,000 |
| Max side input size (Streaming Engine) | 80 MB |
| Max custom metrics per project | 100 |
| Log entries per worker | 15,000 per 30 seconds |
| Pub/Sub message size (Streaming Engine) | 7 MB |

---

## Security & Compliance

### IAM

- **Dataflow service account** -- Used by the Dataflow service to manage GCE resources (`service-PROJECT_NUMBER@dataflow-service-producer-prod.iam.gserviceaccount.com`).
- **Worker service account** -- Used by worker VMs to access pipeline sources/sinks. Defaults to the default Compute Engine SA; should be replaced with a custom SA following least privilege.
- Key roles: `roles/dataflow.admin`, `roles/dataflow.developer`, `roles/dataflow.worker`, `roles/dataflow.viewer`.

### Network Security

- **VPC and Shared VPC** -- Workers can run in a specific VPC network and subnetwork.
- **Private IPs only** -- Use `--usePublicIps=false` to remove public IPs from workers (requires Cloud NAT or Private Google Access for external connectivity).
- **Firewall rules** -- Workers need TCP port 12345 (and 12346 for Java) open between them for inter-worker communication.

### Encryption

- **Default encryption** -- Data at rest encrypted with Google-managed keys.
- **CMEK** -- Customer-managed encryption keys supported for Dataflow Shuffle, Streaming Engine state, and worker persistent disks.
- **Data in transit** -- Encrypted using TLS between workers and GCP services.

### Compliance

- VPC Service Controls supported
- Data residency via regional endpoints (workers stay in specified region)
- Audit logging via Cloud Audit Logs

---

## Operational Excellence & Reliability

### Autoscaling

- **Horizontal autoscaling** -- Dataflow automatically adjusts the number of workers based on backlog and throughput. Algorithm: `THROUGHPUT_BASED` (default for batch and Streaming Engine streaming) or `NONE`.
- **Vertical autoscaling** (Dataflow Prime) -- Dynamically adjusts memory and CPU per worker.
- **Dynamic thread scaling** -- Adjusts the number of threads per worker based on CPU utilization.

### Updating & Draining

- **Update in-place** -- Streaming jobs can be updated with new pipeline code while preserving state (watermarks, windows). Requires compatible pipeline changes.
- **Drain** -- Gracefully stops a streaming job by closing all windows immediately (advances watermark to infinity), writing remaining data, and shutting down. Produces partial windows.
- **Cancel** -- Immediately stops a job; may lose in-flight data.

### Monitoring

- **Dataflow Monitoring UI** -- Job graph visualization, per-step metrics, autoscaling history.
- **Cloud Monitoring** -- System and custom metrics, dashboards, alerting.
- **Cloud Logging** -- Worker logs, job messages.
- **Recommendations** -- Dataflow provides performance recommendations (stored for 30 days).

### Exactly-Once Processing

- Dataflow provides exactly-once semantics for streaming pipelines by default (record-level deduplication and checkpointing).
- For batch, each element is processed exactly once by design.

---

## Best Practices

1. **Use Streaming Engine** for all streaming pipelines -- reduces worker resource needs and improves autoscaling.
2. **Use Dataflow Shuffle** for batch -- enabled by default; offloads intermediate data.
3. **Design for idempotent sinks** -- Even with exactly-once, design sinks to handle retries gracefully.
4. **Use Flex Templates** for new pipelines -- more flexible than classic templates.
5. **Set `maxNumWorkers`** to prevent runaway autoscaling costs.
6. **Use FlexRS** for batch jobs that are not time-sensitive.
7. **Avoid hotkeys** -- Skewed key distributions cause performance bottlenecks in `GroupByKey`. Use `Combine` or add a secondary key for fan-out.
8. **Test locally with DirectRunner** before deploying to Dataflow.
9. **Use custom containers** for complex dependencies (Python, ML models).
10. **Monitor watermark lag** for streaming pipelines -- increasing lag indicates the pipeline is falling behind.
11. **Use side inputs carefully** -- Large side inputs can cause memory pressure; consider using `Reshuffle` or iterating over smaller windows.
12. **Prefer `Combine` over `GroupByKey` + manual aggregation** -- `Combine` is optimized for parallel execution.

---

## Alternatives & Comparison

| Feature | Dataflow | Cloud Data Fusion | Dataproc (Spark) | Dataform | BigQuery (SQL) |
|---------|----------|-------------------|-------------------|----------|----------------|
| Processing model | Apache Beam (batch + stream) | CDAP (visual ETL) | Spark/Hadoop | SQL (SQLX) | SQL |
| Streaming | Yes (native) | Yes (real-time pipelines) | Yes (Spark Streaming) | No | Limited (streaming inserts) |
| Managed | Fully serverless | Managed (instance-based) | Managed clusters | Fully managed | Fully managed |
| Language | Java, Python, Go | No-code / plugins | Java, Scala, Python, R | SQL + JS | SQL |
| Auto-scaling | Yes (horizontal + vertical) | Via Dataproc profiles | Manual or autoscaling policy | N/A | Automatic (slots) |
| Cost model | Per-job (vCPU + mem + shuffle) | Instance hourly + Dataproc | Cluster hourly | Free (BQ only) | Per-query or slots |
| Use case | Real-time ETL, complex transforms | Visual data integration | Heavy Spark/ML workloads | SQL transforms in BQ | Ad-hoc queries, simple transforms |

**When to choose Dataflow**: You need streaming processing, complex event processing with windowing/triggers, or a unified batch+streaming pipeline with exactly-once semantics.

---

## Exam Tips & Pitfalls

1. **Windowing is critical** -- Know the four window types (fixed/tumbling, sliding/hopping, session, global) and when to use each. Session windows are per-key.
2. **Watermarks and late data** -- The watermark is the system's estimate of completeness. Late data arrives after the watermark passes the window end. Use `withAllowedLateness()` to handle it.
3. **Triggers** -- Default trigger fires at watermark. For early results, use early firings. For late data, use late firings. Know `ACCUMULATING` vs. `DISCARDING` modes.
4. **Exactly-once vs. at-least-once** -- Dataflow provides exactly-once for streaming by default. At-least-once mode is available for lower latency at the cost of potential duplicates.
5. **Flex Templates vs. Classic Templates** -- Flex Templates are preferred. Classic templates require `ValueProvider`; Flex templates use Docker containers with dynamic graph construction.
6. **FlexRS** -- Only for batch; uses preemptible VMs + delayed scheduling (up to 6 hours). Cannot specify zone; cannot use M2/M3/H3 machines.
7. **Draining a streaming job** -- Closes all windows immediately with partial results; advances watermark to infinity. Does not fix stuck pipelines.
8. **Updating a streaming job** -- Requires pipeline compatibility (same windowing, compatible transforms). Preserves in-flight state.
9. **Runner v2** -- Required for Streaming Engine in streaming jobs. Know its limitations (no `MapState`/`SetState` in Java).
10. **Dataflow Prime** -- Enables vertical autoscaling; does not support FlexRS, VPC-SC with vertical autoscaling, GPU MPS, or specifying worker machine type.
11. **Side inputs** -- Have a maximum size limit (80 MB with Streaming Engine). Large side inputs should use alternative patterns.
12. **Pub/Sub + Dataflow** -- Classic combination for real-time pipelines. Remember that Pub/Sub provides at-least-once delivery; Dataflow handles deduplication.
13. **Dataflow Shuffle** -- Enabled by default for batch; offloads shuffle data from worker disks to a service. FlexRS automatically enables it.
14. **Max workers** -- 2,000 by default; 4,000 with Streaming Engine or Dataflow Shuffle.
15. **Batch job timeout** -- Automatically cancelled after 10 days.

---

## References

- [Dataflow Overview](https://docs.cloud.google.com/dataflow/docs/overview)
- [Apache Beam Programming Guide](https://beam.apache.org/documentation/programming-guide/)
- [Streaming Pipelines Concepts](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-pipelines)
- [Dataflow Templates](https://docs.cloud.google.com/dataflow/docs/concepts/dataflow-templates)
- [Configuring Flex Templates](https://docs.cloud.google.com/dataflow/docs/guides/templates/configuring-flex-templates)
- [Runner v2](https://docs.cloud.google.com/dataflow/docs/runner-v2)
- [Dataflow Prime](https://docs.cloud.google.com/dataflow/docs/guides/enable-dataflow-prime)
- [Flexible Resource Scheduling (FlexRS)](https://docs.cloud.google.com/dataflow/docs/guides/flexrs)
- [Dataflow Quotas](https://docs.cloud.google.com/dataflow/quotas)
- [Pipeline Options Reference](https://docs.cloud.google.com/dataflow/docs/reference/pipeline-options)
- [Optimizing Costs](https://docs.cloud.google.com/dataflow/docs/optimize-costs)
- [Security and Permissions](https://docs.cloud.google.com/dataflow/docs/concepts/security-and-permissions)
- [Horizontal Autoscaling](https://docs.cloud.google.com/dataflow/docs/horizontal-autoscaling)
- [Stopping a Pipeline (Drain/Cancel)](https://docs.cloud.google.com/dataflow/docs/guides/stopping-a-pipeline)
- [Beam Capability Matrix](https://beam.apache.org/documentation/runners/capability-matrix/)
