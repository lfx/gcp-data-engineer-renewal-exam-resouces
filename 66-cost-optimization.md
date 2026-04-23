# 66. Cost Optimization Across Data Services

## Executive Summary

Cost optimization in Google Cloud data services requires a multi-faceted approach spanning compute, storage, networking, and licensing. Key tools include BigQuery editions and pricing models, GCS lifecycle policies, committed use discounts (CUDs), billing export to BigQuery, budgets and alerts, and the FinOps hub. The Professional Data Engineer exam tests understanding of pricing models (on-demand vs. capacity-based), cost control mechanisms, and best practices for reducing costs without sacrificing performance or reliability.

## Architecture

### Cost Management Ecosystem

```
                    [FinOps Hub]
                    (Recommendations & Savings Tracking)
                         |
    +--------------------+--------------------+
    |                    |                    |
[Budgets &          [Billing Export      [CUD
 Alerts]             to BigQuery]       Recommendations]
    |                    |                    |
    v                    v                    v
[Programmatic       [Cost Analysis &     [Purchase
 Notifications]      Dashboards]          Commitments]
    |                    |                    |
    +--------------------+--------------------+
                         |
                [Resource Optimization]
                (Right-sizing, Lifecycle, Autoscaling)
```

### BigQuery Pricing Models

| Model | Description | Best For |
|-------|-------------|----------|
| **On-demand** | Pay per TB scanned (~$6.25/TB in US) | Variable/unpredictable workloads |
| **BigQuery Editions (PAYG)** | Pay-as-you-go slot pricing (Enterprise, Enterprise Plus, Standard) | Variable workloads needing more control |
| **Capacity Commitments** | Reserved slots for 1 or 3 years | Predictable, steady workloads |
| **Spend-based CUDs** | Commit to hourly spend across PAYG SKUs | Broad BigQuery usage across services |

#### BigQuery Editions

| Edition | Features | Use Case |
|---------|----------|----------|
| **Standard** | Basic features, auto-scaling | Cost-sensitive workloads |
| **Enterprise** | CMEK, streaming, BI Engine, data masking | Most production workloads |
| **Enterprise Plus** | All Enterprise + multi-region failover | Mission-critical workloads |

### Spend-Based CUDs for BigQuery

- **1-year commitment**: 10% discount on PAYG capacity.
- **3-year commitment**: 20% discount on PAYG capacity.
- Applies across ALL BigQuery PAYG SKUs in a region, including: BigQuery editions, Composer 3, Knowledge Catalog, Managed Spark.
- Purchased per region. Cannot be canceled after purchase.
- Measured in dollars per hourly discounted commitment.
- You pay the commitment even if actual usage is lower.

### Cloud Storage Cost Optimization

#### Storage Classes

| Class | Min Duration | Use Case | Price (US) |
|-------|-------------|----------|------------|
| Standard | None | Frequently accessed data | ~$0.020/GB/month |
| Nearline | 30 days | Once/month access | ~$0.010/GB/month |
| Coldline | 90 days | Once/quarter access | ~$0.004/GB/month |
| Archive | 365 days | Once/year access | ~$0.0012/GB/month |

#### Lifecycle Policies

Automate storage class transitions and object deletion:

```json
{
  "lifecycle": {
    "rule": [
      {
        "action": {"type": "SetStorageClass", "storageClass": "NEARLINE"},
        "condition": {"age": 30}
      },
      {
        "action": {"type": "SetStorageClass", "storageClass": "COLDLINE"},
        "condition": {"age": 90}
      },
      {
        "action": {"type": "Delete"},
        "condition": {"age": 365}
      }
    ]
  }
}
```

### Billing Export to BigQuery

- Export **standard usage**, **detailed usage**, and **pricing** data to BigQuery.
- Enables custom cost analysis, dashboards (via Looker Studio), and programmatic queries.
- Includes credits, labels, tags, and resource-level detail.
- **Enable as early as possible** -- data is only available from when export is enabled.
- Three export types:
  - **Standard usage cost**: Daily aggregated costs.
  - **Detailed usage cost**: Resource-level granular data.
  - **Pricing data**: SKU-level pricing information.

### Budgets and Alerts

- Set budgets at the billing account or project level.
- Default alert thresholds: 50%, 75%, 100%, 150% of budget.
- Can send email alerts to billing admins/users or custom Monitoring notification channels.
- **Programmatic notifications**: Use Pub/Sub to trigger Cloud Functions for automated responses (e.g., disable billing, restrict APIs).
- Budgets do NOT cap spending -- they are alerts only.

### FinOps Hub

- GA dashboard for monitoring savings, recommendations, and optimization goals.
- Shows CUD utilization and recommendations.
- Generates recommendations based on historical usage.
- Shows savings from CUDs, sustained use discounts, and other optimizations.

## Tradeoffs

| Optimization | Benefit | Risk |
|-------------|---------|------|
| On-demand pricing | No commitment, pay per use | Unpredictable costs at scale |
| Capacity commitments | Predictable, lower costs | Overcommitment if usage decreases |
| Spend-based CUDs | Broad discount across services | Must predict hourly spend accurately |
| GCS lifecycle policies | Automated storage cost reduction | Early deletion of needed data |
| BigQuery partitioning/clustering | Reduced scan costs | Schema design overhead |
| Preemptible/Spot VMs | Up to 91% discount | Instances can be preempted |
| Ephemeral clusters (Dataproc) | Pay only during job execution | Cluster startup overhead |
| Auto-scaling | Right-sized resources | May not scale fast enough for bursts |

## Pricing & Cost Optimization

### Cross-Service Optimization Strategies

#### BigQuery

1. **Use partitioned and clustered tables**: Reduces data scanned (and thus cost) for filtered queries.
2. **Set custom cost controls**: `maximum_bytes_billed` per query prevents expensive runaway queries.
3. **Use BigQuery BI Engine**: In-memory analysis for dashboards, reduces slot consumption.
4. **Prefer `SELECT specific_columns` over `SELECT *`**: Reduces bytes scanned.
5. **Use materialized views**: Pre-computed results reduce repeated computation costs.
6. **Consider editions**: For predictable workloads, editions + commitments are cheaper than on-demand.
7. **Use table expiration**: Auto-delete temporary and staging tables.
8. **Monitor with INFORMATION_SCHEMA**: Track query costs, slot usage, and storage.
9. **Use long-term storage pricing**: Tables not modified for 90+ days automatically get ~50% storage discount.

#### Cloud Storage

1. **Implement lifecycle policies**: Automate transitions to cheaper storage classes.
2. **Use Autoclass**: Automatic storage class management based on access patterns.
3. **Delete unnecessary versions**: Object versioning can multiply storage costs.
4. **Use requester-pays buckets**: For shared datasets, shift egress costs to consumers.
5. **Choose the right region**: Multi-region is more expensive than single-region.
6. **Compress data**: Reduce storage and egress costs.

#### Dataflow

1. **Use Streaming Engine**: Off-loads streaming state to a managed service, reducing worker costs.
2. **Right-size workers**: Use appropriate machine types and disk sizes.
3. **Use FlexRS** (Flexible Resource Scheduling) for batch jobs: Accepts delayed start for lower cost.
4. **Monitor autoscaling**: Ensure pipelines scale down when load decreases.

#### Dataproc

1. **Use ephemeral clusters**: Create per job, delete immediately after.
2. **Use preemptible/Spot VMs** for secondary workers.
3. **Set `--delete-max-idle`**: Auto-delete idle clusters.
4. **Use Dataproc Serverless** for intermittent Spark workloads.
5. **Use autoscaling policies**: Scale down during low-demand periods.

#### Pub/Sub

1. **Use BigQuery/GCS subscriptions**: Avoid running separate subscriber infrastructure.
2. **Filter at subscription level**: Avoid processing unnecessary messages.
3. **Use Pub/Sub Lite** for high-volume, cost-sensitive scenarios.
4. **Minimize message retention** to reduce storage costs.

#### Composer (Airflow)

1. **Right-size the environment**: Adjust node count and machine types.
2. **Use Composer 2/3**: More efficient resource utilization.
3. **Schedule environment shutdown** for dev environments outside business hours.

## Limitations & Quotas

- **Budgets are alerts only**: They do NOT automatically stop spending.
- **CUDs cannot be canceled**: Once purchased, you pay for the full term.
- **Billing export delay**: Standard cost data may have up to 24-hour delay.
- **GCS lifecycle policies**: Cannot transition to a higher storage class (e.g., Coldline to Standard).
- **BigQuery on-demand**: $6.25/TB first 1 TB free/month for analysis; no guaranteed capacity.
- **Organization policy propagation**: Up to 15 minutes for policy changes.

## Security & Compliance

- **Billing IAM roles**: Separate billing roles from resource management roles.
  - `roles/billing.admin`: Full billing management.
  - `roles/billing.viewer`: View-only access to billing data.
  - `roles/billing.user`: Associate projects with billing accounts.
- **Billing export**: Export to a separate analytics project with restricted access.
- **Tags for compliance**: Use resource tags/labels for cost attribution and compliance tracking.
- **Budget programmatic notifications**: Use Pub/Sub + Cloud Functions to automatically respond to budget alerts (e.g., disable APIs, notify stakeholders).

## Operational Excellence & Reliability

1. **Enable billing export to BigQuery immediately** when setting up any project.
2. **Set budgets for every project** with appropriate alert thresholds.
3. **Review FinOps hub monthly** for optimization recommendations.
4. **Conduct quarterly CUD reviews**: Assess commitment utilization and adjust.
5. **Implement cost anomaly detection**: Use the Anomalies dashboard or custom BigQuery queries.
6. **Automate cost controls**: Use programmatic budget notifications for automated responses.
7. **Use labels consistently**: Enforce labeling via organization policies for cost attribution.
8. **Review query costs in BigQuery**: Use `INFORMATION_SCHEMA.JOBS` to identify expensive queries.
9. **Monitor storage growth**: Set up alerts for rapid storage cost increases.
10. **Train teams on cost awareness**: Include cost impact in architecture reviews.

## Best Practices

1. **Start with on-demand, move to commitments** once usage patterns are established.
2. **Enable billing export to BigQuery on day one**.
3. **Set budgets with programmatic notifications** for automated cost control.
4. **Use GCS lifecycle policies** on every bucket with data retention requirements.
5. **Partition and cluster BigQuery tables** to minimize scan costs.
6. **Use `maximum_bytes_billed`** on BigQuery queries to prevent cost surprises.
7. **Label everything**: Projects, datasets, buckets, tables, clusters.
8. **Right-size compute resources**: Use autoscaling, serverless options, and preemptible VMs.
9. **Review CUD recommendations in FinOps hub** before purchasing.
10. **Use long-term storage pricing**: Don't modify old BigQuery tables unnecessarily.

## Alternatives & Comparison

| Approach | Scope | Automation | Impact |
|----------|-------|-----------|--------|
| Budgets & Alerts | Project/billing account | Alert-based | Awareness |
| Programmatic Notifications | Project/billing account | Fully automated | Cost control |
| CUDs | Service-specific | Manual purchase | Direct cost reduction |
| GCS Lifecycle | Per bucket | Fully automated | Storage cost reduction |
| BQ Partitioning/Clustering | Per table | Query-time | Compute cost reduction |
| Preemptible/Spot VMs | Per instance/cluster | Manual or autoscaling | Compute cost reduction |
| Serverless options | Per workload | Fully managed | Pay-per-use efficiency |
| FinOps Hub | Billing account | Recommendation-based | Strategic optimization |

## Exam Tips & Pitfalls

1. **Budgets do NOT stop spending**: They are alerts only. To stop spending, use programmatic notifications to disable billing.
2. **BigQuery on-demand vs editions**: On-demand charges per TB scanned. Editions charge for slots (compute capacity). Know when each is appropriate.
3. **Spend-based CUDs**: Apply across ALL BigQuery PAYG SKUs in a region (including Composer 3, Managed Spark).
4. **GCS Autoclass**: Automatically manages storage classes based on access patterns -- good answer for "minimize storage costs with minimal management."
5. **BigQuery long-term storage**: Tables not modified for 90+ days get automatic discount. Do NOT use INSERT to add data if it resets the modification timer unnecessarily.
6. **Partitioning + clustering**: The #1 answer for "reduce BigQuery query costs."
7. **`maximum_bytes_billed`**: Prevents individual queries from exceeding a cost threshold.
8. **Billing export to BigQuery**: Always enable. Used for detailed cost analysis and custom dashboards.
9. **Ephemeral Dataproc clusters**: The recommended pattern. Create, run job, delete.
10. **Labels**: Required for effective cost attribution across projects and teams.

## References

- [Cloud Billing Overview](https://docs.cloud.google.com/billing/docs/concepts)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)
- [BigQuery Committed Use Discounts](https://docs.cloud.google.com/bigquery/docs/bigquery-cud)
- [Cloud Storage Pricing](https://cloud.google.com/storage/pricing)
- [GCS Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [Budgets and Alerts](https://docs.cloud.google.com/billing/docs/how-to/budgets)
- [Billing Export to BigQuery](https://docs.cloud.google.com/billing/docs/how-to/export-data-bigquery)
- [FinOps Hub](https://docs.cloud.google.com/billing/docs/how-to/finops-hub)
- [Programmatic Budget Notifications](https://docs.cloud.google.com/billing/docs/how-to/budgets-programmatic-notifications)
- [Committed Use Discounts Overview](https://docs.cloud.google.com/docs/cuds)
- [BigQuery Cost Controls](https://docs.cloud.google.com/bigquery/docs/custom-quotas)
- [Cost Anomalies](https://docs.cloud.google.com/billing/docs/how-to/manage-anomalies)
