# 63. Dataproc

## Executive Summary

Dataproc is Google Cloud's fully managed service for running Apache Spark, Hadoop, Hive, Pig, and Presto workloads. It supports both **cluster-based** (Dataproc on Compute Engine) and **serverless** (Dataproc Serverless) execution models. Dataproc dramatically reduces the time and cost of managing big data infrastructure by provisioning clusters in seconds, supporting autoscaling, and integrating deeply with the GCP ecosystem (Cloud Storage, BigQuery, Bigtable, Pub/Sub). For the Professional Data Engineer exam, understanding when to use Dataproc vs. Dataflow vs. BigQuery and how to optimize cluster configurations is essential.

## Architecture

### Cluster Types

| Type | Configuration | Use Case |
|------|--------------|----------|
| **Standard** | 1 master + N workers (min 2 primary workers) | General-purpose Spark/Hadoop workloads |
| **High Availability (HA)** | 3 masters + N workers | Production workloads requiring master node failover |
| **Single Node** | 1 master, 0 workers | Development, testing, lightweight processing |

### Cluster Components

```
Master Node(s)
  - YARN ResourceManager
  - HDFS NameNode
  - Spark History Server
  - Hive Metastore (optional)
  - Component Gateway (optional)

Worker Nodes (Primary)
  - YARN NodeManager
  - HDFS DataNode
  - Spark Executors

Secondary Workers (Preemptible/Spot)
  - YARN NodeManager only
  - No HDFS DataNode
  - Can be removed at any time
```

### Dataproc Serverless

- **No cluster management**: Submit Spark jobs directly; infrastructure is auto-provisioned and auto-scaled.
- **Batch processing**: `gcloud dataproc batches submit spark ...`
- **Interactive**: Dataproc Serverless for Spark in Jupyter notebooks (via Vertex AI Workbench).
- **Pricing**: Per-second billing for resources consumed during job execution.
- **Auto-scaling**: Handled automatically by the service.

### Key Features

| Feature | Description |
|---------|-------------|
| **Autoscaling** | Policy-based scaling of worker nodes based on YARN metrics |
| **Initialization Actions** | Scripts executed on each node during cluster creation/scaling |
| **Component Gateway** | Secure HTTPS access to cluster web UIs (YARN, Spark History, etc.) via Apache Knox |
| **Dataproc Metastore** | Managed Hive Metastore (fully managed, SPANNER-backed) |
| **Optional Components** | Jupyter, Zeppelin, Hive, Presto, Ranger, Solr, Flink, etc. |
| **Custom Images** | Pre-configured VM images for faster cluster creation |
| **Workflow Templates** | Reusable multi-step job orchestration |
| **GPUs** | Attach accelerators (NVIDIA Tesla T4, V100, A100, etc.) for ML workloads |
| **Ephemeral Clusters** | Create clusters per job, delete after completion |
| **GCS Connector** | Native integration with Cloud Storage as HDFS replacement |

### Autoscaling

Autoscaling policies define how clusters scale based on YARN metrics:

- **Primary workers**: Can scale between min and max bounds.
- **Secondary workers**: Scale independently (typically use preemptible/Spot VMs).
- **Cooldown period**: Prevents rapid scaling oscillation.
- **Graceful decommissioning**: Ensures in-progress tasks complete before node removal.
- **Not available for single-node clusters** (cannot resize).
- **Available for HA clusters**.
- **Metrics**: Based on YARN pending memory, available memory, and container utilization.

### Initialization Actions

- Shell scripts stored in GCS, executed on every node during cluster creation and scaling.
- Run as root user.
- Default timeout: 10 minutes (configurable).
- **Best practice**: Copy scripts from public bucket to your own versioned GCS bucket. Never reference `gs://goog-dataproc-initialization-actions-*` directly in production.
- Node role detection via metadata: use `dataproc-role` metadata to run different logic on master vs workers.

### Dataproc Metastore

- Fully managed, serverless Hive Metastore service.
- Backed by Cloud Spanner for durability and availability.
- Compatible with Hive, Spark SQL, Presto/Trino, and other engines.
- Shared across multiple Dataproc clusters and Dataproc Serverless jobs.
- Supports Apache Iceberg tables.

### Component Gateway

- Provides secure HTTPS access to cluster web UIs (YARN, Spark History Server, HDFS NameNode, etc.).
- Uses Apache Knox as a proxy.
- Accessed via: `https://<cluster-uuid>-dot-<region>.dataproc.googleusercontent.com/`
- Authentication via OAuth 2.0 Bearer token in `Proxy-Authorization` header.
- Enable with `--enable-component-gateway` flag.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Fast cluster provisioning (~90 seconds) | Cluster management overhead (vs serverless) |
| Full Spark/Hadoop ecosystem | More complex than BigQuery for SQL workloads |
| Autoscaling support | Preemptible workers can be reclaimed |
| GCS integration replaces HDFS | HDFS-dependent workloads need adaptation |
| Serverless option available | Serverless has limited customization |
| Deep GCP integration | Requires Spark/Hadoop expertise |
| GPU support for ML | Higher cost than equivalent Dataflow for streaming |
| Ephemeral cluster pattern | Init actions add startup time |

### Dataproc vs Dataflow vs BigQuery

| Criteria | Dataproc | Dataflow | BigQuery |
|----------|----------|----------|----------|
| **Best for** | Existing Spark/Hadoop workloads, ML with Spark MLlib | Stream and batch ETL, new pipelines | SQL analytics, ad-hoc queries |
| **Programming model** | Spark (Python, Scala, Java, R) | Apache Beam (Java, Python, Go) | SQL |
| **Cluster management** | Customer (or Serverless) | Fully managed | Fully managed |
| **Streaming** | Spark Structured Streaming | First-class streaming | Streaming inserts, Pub/Sub subscriptions |
| **Auto-scaling** | Policy-based or Serverless | Automatic | Automatic |
| **ML support** | Spark MLlib, TensorFlow | TensorFlow (limited) | BigQuery ML |
| **Hadoop ecosystem** | Full | Partial (via connectors) | None |

## Pricing & Cost Optimization

### Pricing Model

- **Dataproc on Compute Engine**: Compute Engine VM costs + Dataproc cluster management fee (~$0.01/vCPU/hour premium).
- **Dataproc Serverless**: Per-second billing for vCPU, memory, and shuffle storage consumed.
- **Preemptible/Spot VMs**: Up to 60-91% discount for secondary workers.

### Cost Optimization Strategies

1. **Use ephemeral clusters**: Create per job, delete after completion.
2. **Use Dataproc Serverless** for intermittent or variable workloads.
3. **Configure autoscaling** to right-size clusters dynamically.
4. **Use preemptible/Spot VMs** for secondary workers (fault-tolerant workloads).
5. **Set `--delete-max-idle`** to auto-delete idle clusters (e.g., 30 minutes).
6. **Use GCS instead of HDFS** for persistent storage (ephemeral clusters + GCS = no data loss).
7. **Right-size VMs**: Use appropriate machine types for workload characteristics.
8. **Use local SSDs** for shuffle-heavy workloads instead of larger boot disks.
9. **Monitor with Cloud Monitoring**: Identify underutilized resources.
10. **Use committed use discounts** for sustained Dataproc usage.

## Limitations & Quotas

- **Cluster size**: Limited by Compute Engine quota for CPUs, disks, and IPs in the region.
- **Single-node clusters**: Cannot be resized or autoscaled.
- **Initialization action timeout**: Default 10 minutes (configurable per action).
- **Autoscaling**: Not available for single-node clusters. Clusters in ERROR state are not autoscaled.
- **Dataproc Serverless**: Limited customization (no init actions, no custom images, fewer optional components).
- **Component Gateway**: Only available on clusters with the flag enabled at creation.
- **Metastore**: One metastore service per Dataproc cluster. Metastore must be in the same region.
- **Image versions**: Must use supported image versions. EOL images cannot create new clusters.

## Security & Compliance

- **Kerberos**: Built-in support for Kerberos authentication on clusters.
- **CMEK**: Customer-managed encryption keys for cluster and job data.
- **VPC Service Controls**: Supported for Dataproc clusters.
- **Personal authentication**: OAuth-based user identity propagation to cluster.
- **IAM roles**: `dataproc.admin`, `dataproc.editor`, `dataproc.viewer`, `dataproc.worker`.
- **Confidential Computing**: Supported via `--confidential-compute` flag (SEV-compatible images).
- **Private IP clusters**: Clusters with internal-only IPs (no public internet access).
- **Ranger**: Optional component for fine-grained data access control.
- **Data lineage**: Automatic lineage capture for Spark and Hive via Dataplex integration.

## Operational Excellence & Reliability

1. **Use HA clusters** (3 masters) for production workloads.
2. **Store data in GCS**, not HDFS, for durability and ephemeral cluster support.
3. **Version initialization actions**: Always copy to your own versioned GCS bucket.
4. **Use custom images** for faster, more reliable cluster creation.
5. **Monitor cluster health**: Use Cloud Monitoring and Logging.
6. **Set up idle deletion**: `--delete-max-idle=30m` prevents forgotten clusters.
7. **Handle ERROR clusters**: Delete and recreate rather than attempting to fix.
8. **Test init actions**: Validate on dev clusters before production.
9. **Use workflow templates** for multi-step job orchestration.
10. **Consider Dataproc Serverless** to eliminate cluster management entirely.

## Best Practices

1. **Ephemeral clusters + GCS** is the recommended pattern: create cluster, run job, delete cluster.
2. **Decouple storage (GCS) from compute (Dataproc)** for flexibility and cost optimization.
3. **Use Dataproc Serverless** for Spark SQL/PySpark workloads that do not need custom cluster configs.
4. **Use autoscaling** for long-running clusters with variable workloads.
5. **Prefer preemptible/Spot VMs** for secondary workers in fault-tolerant workloads.
6. **Use Dataproc Metastore** for shared schema management across clusters.
7. **Enable Component Gateway** for secure web UI access without SSH tunneling.
8. **Use labels** for cost allocation and resource organization.
9. **Migrate from on-prem Hadoop** by moving data to GCS and using ephemeral Dataproc clusters.
10. **Use Dataproc Hub** or Vertex AI Workbench for interactive notebook access.

## Alternatives & Comparison

| Feature | Dataproc | Dataproc Serverless | Dataflow | Cloud Composer |
|---------|----------|-------------------|----------|----------------|
| Type | Managed clusters | Serverless Spark | Serverless Beam | Managed Airflow |
| Cluster management | Customer | None | None | Google-managed |
| Spark support | Full | PySpark, Spark SQL | Via SparkRunner (limited) | Via Dataproc operator |
| Hadoop support | Full | No | No | Via Dataproc operator |
| Streaming | Spark Streaming | No | Yes (native) | Orchestration only |
| Auto-scaling | Policy-based | Automatic | Automatic | Fixed infrastructure |
| GPUs | Yes | No | Yes (limited) | No |
| Best for | Existing Spark/Hadoop, ML | Ad-hoc Spark, SQL | New stream/batch ETL | Workflow orchestration |

## Exam Tips & Pitfalls

1. **Dataproc = existing Spark/Hadoop workloads**: If the question mentions existing Spark code, PySpark, Hadoop, or Hive, think Dataproc.
2. **Dataflow = new pipelines, streaming first**: If the question is about building new ETL, especially streaming, think Dataflow.
3. **Ephemeral clusters**: The recommended pattern for Dataproc. Create, run, delete.
4. **GCS replaces HDFS**: The #1 migration advice. Use `gs://` URIs instead of `hdfs://`.
5. **Autoscaling**: Based on YARN metrics. Not available for single-node clusters.
6. **Preemptible workers**: Secondary workers only, no HDFS DataNode. Good for cost savings in fault-tolerant jobs.
7. **Init actions**: Always copy to your own GCS bucket. Never reference public buckets in production.
8. **Dataproc Serverless**: No cluster management, auto-scaling, per-second billing. Best for variable/intermittent Spark workloads.
9. **Metastore**: Managed Hive Metastore backed by Spanner. Shared across clusters.
10. **Component Gateway**: Secure web UI access. Enable at cluster creation time.

## References

- [Dataproc Overview](https://docs.cloud.google.com/dataproc/docs/concepts/overview)
- [Dataproc Serverless](https://docs.cloud.google.com/dataproc-serverless/docs/overview)
- [Autoscaling](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/autoscaling)
- [Initialization Actions](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/init-actions)
- [Cluster Types](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/single-node-clusters)
- [Component Gateway](https://docs.cloud.google.com/dataproc/docs/concepts/accessing/dataproc-gateways)
- [Dataproc Metastore](https://docs.cloud.google.com/dataproc-metastore/docs/overview)
- [Custom Images](https://docs.cloud.google.com/dataproc/docs/guides/dataproc-images)
- [Dataproc Pricing](https://cloud.google.com/dataproc/pricing)
- [Workflow Templates](https://docs.cloud.google.com/dataproc/docs/concepts/workflows/overview)
- [High Availability Clusters](https://docs.cloud.google.com/dataproc/docs/concepts/configuring-clusters/high-availability)
