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
