# 52. BigQuery Editions

## Executive Summary

BigQuery offers three capacity-based editions -- **Standard**, **Enterprise**, and **Enterprise Plus** -- plus a pay-per-query **on-demand** model. Editions are a property of compute (reservations), not storage -- you can query any dataset regardless of edition. Each edition provides different features, SLAs, pricing, and slot management capabilities. The Standard edition is the most affordable but has significant feature restrictions (no BigQuery ML, no CMEK, no fine-grained security). Enterprise is the workhorse for most production workloads. Enterprise Plus adds managed disaster recovery, compliance controls (Assured Workloads), and the highest SLA. Understanding which features require which edition is critical for the certification exam.

---

## Architecture

### Edition Model

```
BigQuery Compute Model
  |
  +-- On-Demand Pricing (pay per TiB scanned)
  |     - No reservations required
  |     - Per-project slot limits with burst
  |     - 99.99% SLA
  |
  +-- Capacity-Based Pricing (editions)
        |
        +-- Standard Edition
        |     - Autoscaling only (no baseline)
        |     - Max 1,600 slots per reservation
        |     - 99.9% SLA
        |
        +-- Enterprise Edition
        |     - Autoscaling + Baseline
        |     - Commitment discounts (1yr/3yr)
        |     - 99.99% SLA
        |
        +-- Enterprise Plus Edition
              - Autoscaling + Baseline
              - Commitment discounts (1yr/3yr)
              - Managed Disaster Recovery
              - 99.99% SLA
```

### Key Concept: Editions Are Compute Properties

- Editions are set on **reservations**, not on projects or datasets.
- A project can use different editions in different regions.
- A project can mix on-demand and capacity-based billing across regions.
- You can query datasets regardless of how they are stored -- the edition controls compute features.

---

## Feature Comparison

### Administration Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **Pricing model** | Slot-hours (1 min minimum) | Slot-hours (1 min minimum) | Slot-hours (1 min minimum) | Per TiB processed |
| **SLA** | 99.9% | 99.99% | 99.99% | 99.99% |
| **Compute model** | Autoscaling only | Autoscaling + Baseline | Autoscaling + Baseline | On-demand |
| **Max reservation size** | 1,600 slots | Quota-based | Quota-based | N/A |
| **Max reservations per admin project** | 10 (up to 16,000 slots/org) | 200 | 200 | N/A |
| **Commitment plans** | None | 1yr (20% off), 3yr (40% off) | 1yr (20% off), 3yr (40% off) | N/A |
| **Assignments** | Project only | Project, Folder, Organization | Project, Folder, Organization | N/A |
| **Assignment types** | QUERY, PIPELINE | QUERY, CONTINUOUS, PIPELINE, ML_EXTERNAL, BACKGROUND, + others | QUERY, CONTINUOUS, PIPELINE, ML_EXTERNAL, BACKGROUND, + others | N/A |
| **BI Engine** | No | Yes | Yes | Yes |
| **Workload management** | No concurrency target | Idle capacity sharing, target concurrency | Idle capacity sharing, target concurrency | No |
| **Managed disaster recovery** | No | No | Yes | No |
| **Compliance (Assured Workloads)** | No | No | Yes | Yes |

### Data & Query Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **BigQuery ML** | No | Yes | Yes | Yes |
| **Continuous queries** | No | Yes | Yes | No |
| **Materialized views** | Query only (cannot create) | Full support (create, refresh, smart tuning) | Full support | Full support |
| **Cached results** | Single-user | Cross-user | Cross-user | Single-user |
| **Search indexes** | No (SEARCH function only) | Yes | Yes | Yes |
| **Vector indexes** | No (VECTOR_SEARCH function only) | Yes | Yes | Yes |
| **BigQuery Omni** | No | Yes | No | Yes |
| **BigQuery Graph** | No | Yes | Yes | No |

### Security Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **Storage encryption** | Google-managed keys only | CMEK + Google-managed | CMEK + Google-managed | CMEK + Google-managed |
| **Fine-grained security** | No | Column-level, Row-level, Data masking | Column-level, Row-level, Data masking | Column-level, Row-level, Data masking |
| **VPC Service Controls** | No | Yes | Yes | Yes |
| **Data export to Bigtable/Spanner/AlloyDB** | No | Yes | Yes | No |

### Data Sharing Features

| Feature | Standard | Enterprise | Enterprise Plus | On-Demand |
|---------|----------|------------|-----------------|-----------|
| **Analytics Hub / Data sharing** | Yes | Yes | Yes | Yes |
| **Data clean rooms** | Yes | Yes | Yes | Yes |
| **Egress controls** | Yes | Yes | Yes | Yes |

---

## When to Use Each Edition

### Standard Edition
- **Cost-sensitive** workloads with predictable, low-volume queries
- Ad-hoc analytics where advanced features are not needed
- Development and testing environments
- Workloads that do NOT need: BigQuery ML, CMEK, fine-grained security, BI Engine, continuous queries

### Enterprise Edition
- **Production workloads** requiring BigQuery ML, CMEK, or fine-grained security
- Workloads needing **BI Engine** for dashboard acceleration
- **Multi-cloud analytics** with BigQuery Omni (AWS/Azure)
- Workloads requiring **search/vector indexes** for performance
- Organizations needing **folder/org-level** reservation assignments

### Enterprise Plus Edition
- **Mission-critical workloads** requiring managed disaster recovery
- **Regulated industries** needing Assured Workloads compliance (FedRAMP, CJIS, IL4, ITAR)
- Workloads requiring the same features as Enterprise plus DR and compliance

### On-Demand
- **Unpredictable or sporadic** query patterns
- Small teams or projects with low query volume
- When you want to **avoid commitment** and pay only for what you use
- Can be combined with editions (different regions can use different pricing models)

---

## Tradeoffs

| Aspect | Standard | Enterprise | Enterprise Plus | On-Demand |
|--------|----------|------------|-----------------|-----------|
| Cost predictability | Medium (autoscaling) | High (baseline + commitments) | High (baseline + commitments) | Low (variable) |
| Feature access | Limited | Comprehensive | Maximum | Comprehensive |
| SLA | 99.9% | 99.99% | 99.99% | 99.99% |
| Capacity guarantees | No (autoscaling only) | Yes (baseline slots) | Yes (baseline + DR) | No |
| Management overhead | Low | Medium | Medium-High | Lowest |
| Scaling | Auto only | Auto + Baseline | Auto + Baseline | Automatic |

---

## Pricing & Cost Optimization

### Pricing Tiers (as of reference date -- verify current pricing)

| Edition | Pay-as-You-Go Rate | 1-Year Commitment | 3-Year Commitment |
|---------|-------------------|-------------------|-------------------|
| Standard | Lowest PAYG rate | N/A | N/A |
| Enterprise | Higher PAYG rate | 20% discount | 40% discount |
| Enterprise Plus | Highest PAYG rate | 20% discount | 40% discount |
| On-Demand | ~$6.25/TiB | N/A | N/A |

### Cost Optimization Tips

1. **Start with on-demand** and analyze usage patterns before committing to editions.
2. **Use the Slot Recommender** to identify optimal baseline and autoscaling settings.
3. **Buy commitments** for baseline workloads to save 20-40%.
4. **Use Standard edition** for dev/test environments that do not need advanced features.
5. **Mix on-demand and capacity** across regions -- use capacity in high-volume regions, on-demand elsewhere.
6. **Monitor idle slots** and redistribute capacity across reservations.
7. **Set autoscaling max** carefully -- 1-minute minimum billing means short queries at high slot counts waste money.
8. **Use batch priority** for non-urgent queries to reduce slot contention.

---

## Limitations & Quotas

### Standard Edition
- Max 1,600 slots per reservation
- Max 10 reservations per admin project (up to 16,000 slots/org)
- No baseline slots (autoscaling only)
- No commitment plans
- Project-level assignments only (no folder/org)

### All Editions
- Slots are subject to regional quotas (shared across all editions)
- Cannot change edition on a reservation -- must delete and recreate
- Reservations are regional -- cannot share slots across regions
- Cannot share idle slots between different editions

### On-Demand
- Per-project and per-organization slot limits with transient burst
- No reservation management
- No workload management features

---

## Security & Compliance

### Edition-Specific Security

- **Standard**: Google-managed encryption only. No column-level security, no row-level security, no data masking, no VPC SC.
- **Enterprise**: Full security suite -- CMEK, column-level access control, row-level security, dynamic data masking, VPC Service Controls.
- **Enterprise Plus**: All Enterprise features PLUS Assured Workloads for regulatory compliance (FedRAMP, CJIS, IL4, ITAR).
- **On-Demand**: Full security suite (same as Enterprise).

### Key Security Implication

If shared datasets have row-level security or data masking, subscribers querying via linked datasets MUST be on **Enterprise or Enterprise Plus** edition.

---

## Operational Excellence & Reliability

### SLA Differences

| Edition | Monthly SLO |
|---------|-------------|
| Standard | >= 99.9% |
| Enterprise | >= 99.99% |
| Enterprise Plus | >= 99.99% |
| On-Demand | >= 99.99% |

### Disaster Recovery

- Only **Enterprise Plus** supports managed disaster recovery with cross-region failover.
- Other editions must implement custom DR (e.g., cross-region dataset copies, scheduled backups).

### Monitoring

- All editions support `INFORMATION_SCHEMA` for job monitoring.
- Slot utilization monitoring via BigQuery Admin resource charts.
- Autoscaling monitoring available for all capacity-based editions.

---

## Best Practices

1. **Map workloads to editions**: Use Standard for dev, Enterprise for prod, Enterprise Plus for regulated/DR needs.
2. **Use the edition feature matrix** to determine the minimum edition required for your feature needs.
3. **Don't use editions for access control**: Feature availability per edition can change. Use IAM instead.
4. **Combine on-demand and editions**: Use on-demand for unpredictable workloads, editions for steady-state.
5. **Right-size commitments**: Analyze 30-90 days of usage before buying annual commitments.
6. **Monitor continuously**: Use Slot Recommender and admin charts to optimize edition selection.
7. **Plan for edition upgrades**: If you start on Standard and later need CMEK, you must recreate reservations on Enterprise.
8. **Understand cross-edition restrictions**: Idle slots cannot be shared between editions.

---

## Alternatives & Comparison

### BigQuery Editions vs. Other Data Warehouses

| Feature | BigQuery Standard | BigQuery Enterprise | Snowflake | Redshift |
|---------|------------------|--------------------| ----------|----------|
| Serverless | Yes | Yes | Yes (serverless) | Provisioned + Serverless |
| ML built-in | No | Yes (BQML) | Snowpark ML | Redshift ML |
| Encryption (CMEK) | No | Yes | Enterprise+ | Yes |
| Multi-cloud | No | Yes (Omni) | Yes | No |
| Disaster recovery | No | No (manual) | Built-in | Cross-AZ |

---

## Exam Tips & Pitfalls

1. **Standard edition cannot create materialized views**: It can only QUERY existing ones. The exam may test this distinction.
2. **Standard has no BigQuery ML**: If a question mentions training a model in BigQuery, the project must use Enterprise, Enterprise Plus, or on-demand.
3. **Standard has no CMEK**: If the question requires customer-managed encryption keys, Standard edition is excluded.
4. **Standard has no fine-grained security**: No column-level, row-level, or data masking. If these are required, Enterprise or higher (or on-demand) is needed.
5. **Enterprise Plus is the ONLY edition with managed disaster recovery**: This is a frequently tested fact.
6. **Assured Workloads requires Enterprise Plus**: For compliance regimes (FedRAMP, CJIS, IL4, ITAR), only Enterprise Plus is suitable.
7. **BigQuery Omni only on Enterprise and On-Demand**: Enterprise Plus does NOT support Omni. This is a common exam trap.
8. **On-demand has most features**: On-demand pricing actually provides access to many features (BQML, CMEK, fine-grained security) that Standard edition does not. The exam may test this.
9. **Editions are compute, not storage**: You can query any dataset from any edition. The edition controls what compute features are available.
10. **Cannot change edition on a reservation**: You must delete and recreate. The exam may present a scenario requiring an edition change.
11. **Idle slots cannot cross editions**: Enterprise slots cannot be shared as idle with Standard reservations (and vice versa).
12. **Commitment discounts**: 1-year = 20% off, 3-year = 40% off. Standard edition has NO commitments.
13. **Continuous queries**: Only available on Enterprise and Enterprise Plus (NOT Standard, NOT on-demand).

---

## References

- [Understand BigQuery Editions](https://docs.cloud.google.com/bigquery/docs/editions-intro)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)
- [Introduction to Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro)
- [Introduction to Slots Autoscaling](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro)
- [Assured Workloads](https://docs.cloud.google.com/assured-workloads/docs/supported-products)
- [BigQuery Managed Disaster Recovery](https://docs.cloud.google.com/bigquery/docs/managed-disaster-recovery)
- [Slot Recommender](https://docs.cloud.google.com/bigquery/docs/slot-recommender)
- [BigQuery Quotas and Limits](https://docs.cloud.google.com/bigquery/quotas)
