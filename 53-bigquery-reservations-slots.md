# 53. BigQuery Reservations and Slot Management

## Executive Summary

BigQuery reservations provide explicit control over compute capacity through **slots** -- virtual compute units that execute SQL queries and other job types. The capacity-based pricing model uses **reservations** (pools of slots), **assignments** (mapping projects/folders/orgs to reservations), and optional **commitments** (discounted long-term slot purchases). Each reservation has a **baseline** (guaranteed always-on slots) and an **autoscaling** component (slots allocated on demand up to a maximum). Understanding how slots, reservations, assignments, idle capacity sharing, and commitments interact is essential for cost optimization and workload management.

---

## Architecture

### Core Components

```
Administration Project
  |
  +-- Capacity Commitments (optional, for discounts)
  |     +-- Annual (1-year, 20% discount)
  |     +-- Three-Year (40% discount)
  |
  +-- Reservations (pools of slots)
  |     +-- etl_reservation
  |     |     +-- Baseline: 500 slots (guaranteed)
  |     |     +-- Max Autoscaling: 300 additional slots
  |     |
  |     +-- dashboard_reservation
  |     |     +-- Baseline: 300 slots (guaranteed)
  |     |     +-- Max Autoscaling: 200 additional slots
  |     |
  |     +-- default (auto-created)
  |
  +-- Assignments
        +-- etl_project -> etl_reservation (PIPELINE)
        +-- bi_project -> dashboard_reservation (QUERY)
        +-- org -> etl_reservation (QUERY, fallback)
```

### How Slots Work

1. **A slot** is a virtual compute unit. BigQuery automatically determines how many slots a query needs.
2. **Query execution**: SQL is converted into an execution plan with stages. Stages execute in parallel across slots.
3. **Dynamic execution**: BigQuery dynamically adjusts slot allocation, repartitions work, and uses speculative execution.
4. **You cannot manually control** slot allocation per query -- BigQuery manages this automatically.

### Reservation Hierarchy

```
Capacity Commitment (1000 slots, annual, Enterprise)
  |
  +-- Covers baseline slots across reservations
  |
  Reservation A (baseline: 700, autoscale max: 600)
  |   +-- Max possible: 700 + 300 idle + 600 autoscale = 1600
  |
  Reservation B (baseline: 300, autoscale max: 800)
      +-- Max possible: 300 + 700 idle + 800 autoscale = 1800
```

### Maximum Available Slots Formula

```
Max Slots = Baseline Slots
          + Idle Slots (from other reservations, same edition & admin project)
          + Autoscaling Slots (up to max)
```

---

## Slots Deep Dive

### On-Demand vs. Capacity-Based

| Aspect | On-Demand | Capacity-Based |
|--------|-----------|----------------|
| Billing | Per TiB processed | Per slot-hour (1 min minimum) |
| Slot limits | Per-project/org limits with burst | Explicit reservation size |
| Control | None | Full (baseline, autoscale, assignments) |
| Cost predictability | Low | High |
| Feature gating | N/A | Features depend on edition |

### Baseline Slots

- **Guaranteed capacity**: Always allocated and available, whether used or not.
- **Always charged**: You pay for baseline slots 24/7.
- **Best for**: Steady-state workloads that consistently need compute.
- **Commitments cover baselines**: Slot commitments provide discounted rates for baseline slots.
- **If commitment expires**: Baseline slots continue at pay-as-you-go rate -- manually reduce baselines to avoid unexpected charges.

### Autoscaling Slots

- **On-demand scaling**: BigQuery adds slots as workloads increase, up to the configured maximum.
- **Scaling behavior**: Scales up in multiples of 50. Can scale multiple increments at once.
- **Scale-down minimum**: 1 minute minimum before scaling down.
- **Billing**: Charged at capacity compute pricing for the number of SCALED slots (not used slots).
- **No commitment discounts**: Autoscaling slots are always at pay-as-you-go rates.
- **Subject to capacity availability**: Not guaranteed. Use baselines for guaranteed capacity.

### Idle Slots

- **Definition**: Uncommitted slots (from baselines not in use) available to other reservations.
- **Sharing rules**:
  - Shared within same region and administration project
  - Can ONLY share between same-edition reservations
  - Autoscaled slots are NOT shareable as idle (may scale down)
  - Immediately preempted when the owning reservation needs them
- **`ignore_idle_slots`**: Set to `true` to prevent a reservation from borrowing idle slots. The reservation can still SHARE its own idle slots.
- **Zero-baseline reservation**: Can have 0 baseline slots and still get idle slots (if `ignore_idle_slots` is false).

---

## Reservations

### Creating Reservations

- Specify edition (Standard, Enterprise, Enterprise Plus)
- Set baseline slots (0 or more)
- Set max reservation size (baseline + autoscaling)
- Autoscaling slots = max reservation size - baseline slots

### Reservation Properties

| Property | Description |
|----------|-------------|
| `name` | Unique reservation name |
| `edition` | Standard, Enterprise, or Enterprise Plus |
| `slot_capacity` (baseline) | Number of guaranteed slots |
| `autoscale.max_slots` | Maximum autoscaling slots |
| `ignore_idle_slots` | Whether to use idle slots from other reservations |
| `concurrency_target` | Target number of concurrent queries (Enterprise/Plus only) |

### Default Reservation

- If you purchase commitments before creating reservations, a `default` reservation is auto-created.
- No special behavior -- treat it like any other reservation.

### Edition Constraints

- To change edition: delete reservation, recreate with new edition.
- Cannot mix editions in a single reservation.
- Idle slots do not cross edition boundaries.

---

## Assignments

### How Assignments Work

- Map a **project, folder, or organization** to a **reservation** for a specific **job type**.
- Most specific assignment wins: project > folder > organization.
- If no assignment exists at any level: on-demand pricing.
- **None assignment**: Explicitly assigns a resource to on-demand (overrides inherited assignment).

### Job Types

| Job Type | Description |
|----------|-------------|
| `QUERY` | Interactive and batch queries |
| `PIPELINE` | Load, export, copy jobs |
| `CONTINUOUS` | Continuous queries (Enterprise/Plus) |
| `ML_EXTERNAL` | External ML model inference |
| `BACKGROUND` | Background tasks (search index, etc.) |
| `BACKGROUND_COLUMN_METADATA_INDEX` | Column metadata indexing |
| `BACKGROUND_CHANGE_DATA_CAPTURE` | CDC processing |
| `BACKGROUND_SEARCH_INDEX_REFRESH` | Search index refresh |

### Assignment Rules

- **Standard edition**: Project assignments ONLY (no folder/org).
- **Enterprise/Enterprise Plus**: Project, folder, or organization assignments.
- **Flexible assignments**: Override the default reservation at runtime for individual queries (all editions).
- A reservation must have non-zero baseline, non-zero autoscaling, or available idle slots to accept assignments.

### None Assignment Pattern

```
Organization -> Enterprise Reservation (all projects default to capacity billing)
  |
  +-- Project: sandbox -> None (uses on-demand billing)
  +-- Project: dev -> None (uses on-demand billing)
  +-- Project: prod-analytics -> (inherits org assignment -> capacity billing)
```

---

## Slot Commitments

### Commitment Types

| Type | Duration | Discount | Renewal |
|------|----------|----------|---------|
| Annual | 365 days | 20% | Configurable (renew, convert, or expire) |
| Three-Year | 1,095 days | 40% | Configurable |

### Commitment Properties

- Purchased in **50-slot increments** (up to regional quota).
- Billed monthly, but financial commitment is for the full period.
- **Cannot be canceled** during the commitment period.
- **Cover baseline slots**: Commitments provide discounted rates for baselines.
- **Do not cover autoscaling**: Autoscaled slots are always at PAYG rates.
- **Subject to capacity availability** at purchase time (once purchased, guaranteed for duration).

### Commitment vs. Baseline Interaction

```
Scenario: 1000-slot commitment + 800 baseline slots across reservations
  |
  +-- 800 baseline slots covered by commitment (discounted rate)
  +-- 200 committed slots unused -> shared as idle slots
  +-- Any autoscaling slots -> billed at PAYG rate

Scenario: 800-slot commitment + 1000 baseline slots across reservations
  |
  +-- 800 baseline slots covered by commitment (discounted rate)
  +-- 200 excess baseline slots -> billed at PAYG rate
  +-- Any autoscaling slots -> billed at PAYG rate
```

---

## Tradeoffs

| Strategy | Pros | Cons | Best For |
|----------|------|------|----------|
| On-demand only | No commitment, simple | Unpredictable costs, no workload isolation | Low/sporadic usage |
| Baseline only | Predictable, guaranteed | Pay for unused capacity | Steady workloads |
| Autoscaling only | Pay for what you use | No guaranteed capacity, 1-min minimum billing | Bursty workloads |
| Baseline + Autoscaling | Balance of guarantee and flexibility | More complex to manage | Production mixed workloads |
| Commitments + Baseline | Maximum savings | Long-term financial commitment | Sustained high-volume workloads |

---

## Pricing & Cost Optimization

### Cost Optimization Strategies

1. **Analyze before committing**: Use 30-90 days of usage data and Slot Recommender before buying commitments.
2. **Set baselines to steady-state usage**: Use autoscaling for peaks.
3. **Right-size autoscaling max**: Too high wastes money (1-min minimum); too low causes queuing.
4. **Batch workloads together**: Autoscaling is most efficient with concurrent queries (amortizes the 1-min minimum).
5. **Avoid single-query autoscaling**: Sending queries one at a time causes repeated 1-minute scaling charges.
6. **Monitor commitment expiration**: If a commitment expires and baselines remain, you pay PAYG rates for those baselines.
7. **Use idle slots wisely**: Keep `ignore_idle_slots` = false for most reservations to benefit from unused capacity.
8. **Separate workloads by priority**: Use different reservations for ETL (can wait) vs. dashboards (need fast response).

### Cost Monitoring

- `INFORMATION_SCHEMA.RESERVATIONS_TIMELINE` and `INFORMATION_SCHEMA.JOBS` for slot usage analysis.
- BigQuery Admin resource charts for visual monitoring.
- Slot Recommender for edition and sizing recommendations.

---

## Limitations & Quotas

### Slot Quotas

- Regional slot quota shared across all editions.
- Default quota varies by region -- request increases as needed.
- Sum of max reservation sizes (baseline + autoscaling) cannot exceed regional quota.

### Reservation Limits

| Edition | Max Reservations per Admin Project |
|---------|-----------------------------------|
| Standard | 10 |
| Enterprise | 200 |
| Enterprise Plus | 200 |

### Other Limits

- Slot commitments purchased in 50-slot increments.
- Cannot share capacity across organizations.
- Cannot share idle slots across editions.
- Cannot share idle slots across administration projects.
- Reservations are regional -- cannot use slots from another region.

---

## Security & Compliance

- **Administration project**: Central project that manages reservations and commitments. Must be secured with appropriate IAM.
- **IAM Roles**:
  - `roles/bigquery.resourceAdmin`: Create/manage reservations and commitments
  - `roles/bigquery.resourceEditor`: Manage existing reservations
  - `roles/bigquery.resourceViewer`: View reservations and workloads
- **Billing**: Changing the billing account on the admin project does not affect existing commitments.
- **Cross-org**: Cannot share capacity across organizations. Each org needs its own admin project.

---

## Operational Excellence & Reliability

### Monitoring

- **Admin resource charts**: Slot utilization, job performance, autoscaling behavior
- **INFORMATION_SCHEMA views**: `RESERVATIONS_TIMELINE`, `ASSIGNMENTS`, `CAPACITY_COMMITMENTS`
- **Autoscaling monitoring**: Track scaled slot count vs. baseline, identify waste

### Reliability Patterns

1. **Set non-zero baselines** for production reservations to ensure guaranteed capacity.
2. **Don't rely solely on autoscaling** for time-critical workloads -- capacity is not guaranteed.
3. **Contact BigQuery team** weeks in advance for large, inorganic demand spikes (e.g., Black Friday).
4. **Use multiple reservations** to isolate workloads and prevent one workload from starving another.
5. **Monitor query queues** -- if queries are queuing, increase baseline or autoscaling limits.

---

## Best Practices

1. **Start with autoscaling, add baselines gradually** as you understand usage patterns.
2. **Use Slot Recommender** to determine optimal baseline and autoscaling settings.
3. **Buy commitments for steady-state baselines** to save 20-40%.
4. **Create separate reservations** for different workload types (ETL, BI, ad-hoc, ML).
5. **Assign at the organization level** and use `None` assignments to opt out specific projects.
6. **Monitor commitment expiration dates** and plan renewals in advance.
7. **Keep `ignore_idle_slots` = false** for most reservations to maximize utilization.
8. **Set autoscaling max carefully**: Balance performance vs. cost. Use the 1-minute minimum billing rule when sizing.
9. **Use flexible assignments** for one-off queries that need specific reservation capacity.
10. **Review and adjust monthly**: Slot needs change with business patterns -- revisit reservations regularly.

---

## Exam Tips & Pitfalls

1. **Baseline vs. autoscaling billing**: Baseline slots are always charged. Autoscaling slots are charged per scaled slot-minute (1-min minimum). The exam loves this distinction.
2. **Commitments don't cover autoscaling**: Commitments only cover baseline slots. Autoscaled slots are always PAYG.
3. **Most specific assignment wins**: Project > Folder > Organization. If no assignment, on-demand.
4. **None assignment**: Explicitly opts a project out of capacity billing to on-demand. Critical for mixed billing scenarios.
5. **Idle slot sharing rules**: Same region, same admin project, same edition. Autoscaled slots are NOT shared as idle. Know these rules cold.
6. **Standard edition limitations**: No folder/org assignments, no commitments, max 1,600 slots, max 10 reservations.
7. **Commitment expiration trap**: If a commitment expires and baselines remain, you pay PAYG for those baselines. The exam may present this as a cost surprise scenario.
8. **50-slot increments**: Slots scale in multiples of 50 (both commitments and autoscaling).
9. **Cannot change edition on reservation**: Must delete and recreate. The exam may ask how to upgrade an edition.
10. **Cross-region**: Reservations are regional. A project can be on-demand in one region and capacity-based in another.
11. **Default reservation**: Auto-created when you buy commitments without creating reservations first. No special behavior.
12. **Job types for assignments**: Know QUERY vs. PIPELINE vs. CONTINUOUS. The exam may ask which job type to use for load jobs (PIPELINE) vs. interactive queries (QUERY).
13. **Autoscaling best practice**: Most efficient for heavy, long-running workloads with multiple concurrent queries. Avoid one-at-a-time queries.

---

## References

- [Understand Slots](https://docs.cloud.google.com/bigquery/docs/slots)
- [Introduction to Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-intro)
- [Workload Management with Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-workload-management)
- [Manage Workload Assignments](https://docs.cloud.google.com/bigquery/docs/reservations-assignments)
- [Slots Autoscaling Introduction](https://docs.cloud.google.com/bigquery/docs/slots-autoscaling-intro)
- [Capacity Commitments](https://docs.cloud.google.com/bigquery/docs/reservations-commitments)
- [Monitor Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring)
- [Slot Recommender](https://docs.cloud.google.com/bigquery/docs/slot-recommender)
- [BigQuery Quotas - Reservations](https://docs.cloud.google.com/bigquery/quotas#reservations)
- [BigQuery Pricing](https://cloud.google.com/bigquery/pricing)
