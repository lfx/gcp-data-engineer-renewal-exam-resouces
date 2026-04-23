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
