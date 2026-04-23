# BigQuery Admin Panel and INFORMATION_SCHEMA - Deep Dive for Professional Data Engineer

## Executive Summary

BigQuery INFORMATION_SCHEMA views are system-defined metadata views that expose real-time and historical information about BigQuery resources, jobs, and configurations. Combined with the BigQuery Admin panel (Monitoring page in the Console), they provide a comprehensive observability layer for BigQuery administrators and data engineers. For the exam, you must understand which INFORMATION_SCHEMA views exist, how to query them for slot utilization, job optimization, and cost analysis, and how the Admin resource charts visualize this data. This is one of the most practically tested areas on the Data Engineer exam.

Key capabilities include:
- **INFORMATION_SCHEMA views** for metadata on jobs, tables, datasets, reservations, streaming, and more
- **Admin resource charts** for visual monitoring of slot usage, job concurrency, and bytes processed
- **Operational health dashboard** for organization-wide reservation monitoring
- **Jobs Explorer** for interactive job analysis
- **Audit logs** for tracking BigQuery operations
- **180-day job history** for deep retrospective analysis

---

## Architecture

### INFORMATION_SCHEMA View Categories

```
INFORMATION_SCHEMA Views
├── Dataset-scoped views (require dataset qualifier)
│   ├── TABLES / TABLE_OPTIONS
│   ├── COLUMNS / COLUMN_FIELD_PATHS
│   ├── TABLE_CONSTRAINTS / KEY_COLUMN_USAGE
│   ├── PARTITIONS
│   └── VIEWS / MATERIALIZED_VIEWS
│
├── Project-scoped views (require region qualifier)
│   ├── JOBS / JOBS_BY_PROJECT
│   ├── JOBS_TIMELINE / JOBS_TIMELINE_BY_PROJECT
│   ├── TABLE_STORAGE / TABLE_STORAGE_BY_PROJECT
│   ├── STREAMING_TIMELINE / STREAMING_TIMELINE_BY_PROJECT
│   ├── ASSIGNMENTS / ASSIGNMENTS_BY_PROJECT
│   ├── CAPACITY_COMMITMENTS / CAPACITY_COMMITMENTS_BY_PROJECT
│   ├── RESERVATIONS / RESERVATIONS_BY_PROJECT
│   └── RESERVATION_CHANGES / RESERVATION_CHANGES_BY_PROJECT
│
└── Organization-scoped views (require region qualifier)
    ├── JOBS_BY_ORGANIZATION
    ├── TABLE_STORAGE_BY_ORGANIZATION
    └── STREAMING_TIMELINE_BY_ORGANIZATION
```

### Admin Console Components

```
BigQuery Console > Monitoring Page
├── Operational Health Tab
│   ├── Summary View (all locations, last 30 minutes)
│   └── Detailed View (specific location/reservation)
│       ├── Slot usage
│       ├── Shuffle usage
│       ├── Job concurrency
│       ├── Errors
│       ├── Job duration
│       ├── Bytes processed
│       └── Total storage
│
├── Resource Utilization Tab
│   ├── Reservation Slot Usage
│   ├── Edition Utilization Overview
│   ├── On-Demand Slot Usage
│   └── Custom Metric Views
│
└── Jobs Explorer
    ├── Filter by project, user, reservation
    ├── Job type analysis
    └── Performance details
```

---

## INFORMATION_SCHEMA Views - Detailed Reference

### JOBS and JOBS_BY_PROJECT

The most important view for Data Engineer exam questions. Contains running jobs plus job history for the **past 180 days**.

**Key Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `job_id` | STRING | Unique job identifier |
| `user_email` | STRING | User or service account that ran the job (clustering column) |
| `job_type` | STRING | QUERY, LOAD, EXTRACT, COPY |
| `statement_type` | STRING | SELECT, INSERT, UPDATE, DELETE, MERGE, CREATE_TABLE, SCRIPT, etc. |
| `priority` | STRING | INTERACTIVE or BATCH |
| `state` | STRING | RUNNING, DONE, PENDING |
| `creation_time` | TIMESTAMP | When the job was created (partitioning column) |
| `start_time` | TIMESTAMP | When the job started executing |
| `end_time` | TIMESTAMP | When the job completed |
| `total_bytes_processed` | INTEGER | Bytes scanned by the job |
| `total_bytes_billed` | INTEGER | Bytes billed (on-demand pricing) |
| `total_slot_ms` | INTEGER | Slot milliseconds consumed |
| `cache_hit` | BOOLEAN | Whether results came from cache |
| `reservation_id` | STRING | Reservation used by the job |
| `error_result` | RECORD | Error details if job failed |
| `query_info.performance_insights` | RECORD | Performance recommendations |
| `query_info.query_hashes.normalized_literals` | STRING | Hash for identifying equivalent queries |
| `bi_engine_statistics` | RECORD | BI Engine acceleration details |

**Critical Scoping Rules:**
- `JOBS_BY_PROJECT`: Shows jobs in the current project
- `JOBS_BY_ORGANIZATION`: Shows jobs across the entire organization
- Always requires a region qualifier: `` `region-us`.INFORMATION_SCHEMA.JOBS ``
- Data retention: **180 days**
- Partitioned by `creation_time`, clustered by `user_email`

### JOBS_TIMELINE and JOBS_TIMELINE_BY_PROJECT

Provides per-second slot utilization data for jobs. Each row represents one second of a job's execution.

**Key Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `job_id` | STRING | Job identifier |
| `period_start` | TIMESTAMP | Start of the 1-second period |
| `period_slot_ms` | INTEGER | Slot milliseconds used in this period |
| `period_shuffle_ram_usage_ratio` | FLOAT | Shuffle RAM usage ratio |
| `period_estimated_runnable_units` | INTEGER | Units of schedulable work |

**Use Cases:**
- Real-time slot usage analysis
- Identify peak usage periods
- Match slot usage behavior from Admin resource charts

### TABLE_STORAGE

Current snapshot of storage usage per table/materialized view.

**Key Columns:**

| Column | Type | Description |
|--------|------|-------------|
| `total_rows` | INT64 | Total rows in the table |
| `total_logical_bytes` | INT64 | Uncompressed logical bytes |
| `active_logical_bytes` | INT64 | Logical bytes younger than 90 days |
| `long_term_logical_bytes` | INT64 | Logical bytes older than 90 days |
| `total_physical_bytes` | INT64 | Compressed physical bytes (active + long-term + time-travel) |
| `active_physical_bytes` | INT64 | Physical bytes younger than 90 days |
| `time_travel_physical_bytes` | INT64 | Physical bytes for time-travel storage |
| `fail_safe_physical_bytes` | INT64 | Physical bytes for fail-safe storage |
| `storage_last_modified_time` | TIMESTAMP | Last data write time |

**Billing Model Estimation:**
- **Logical billing**: Use `active_logical_bytes` + `long_term_logical_bytes`
- **Physical billing**: Use `active_physical_bytes` + `fail_safe_physical_bytes` + `long_term_physical_bytes`

### PARTITIONS

Per-partition metadata for tables.

| Column | Type | Description |
|--------|------|-------------|
| `partition_id` | STRING | Partition identifier (NULL for unpartitioned) |
| `total_rows` | INTEGER | Rows in partition |
| `total_logical_bytes` | INTEGER | Logical bytes |
| `total_billable_bytes` | INTEGER | Billable bytes |
| `last_modified_time` | TIMESTAMP | Last data write to partition |
| `storage_tier` | STRING | ACTIVE or LONG_TERM |

### STREAMING_TIMELINE

Per-minute aggregated streaming statistics for legacy `tabledata.insertAll` (NOT Storage Write API).

| Column | Type | Description |
|--------|------|-------------|
| `start_timestamp` | TIMESTAMP | 1-minute interval start (partitioning column) |
| `table_id` | STRING | Table receiving streaming inserts |
| `error_code` | STRING | Error code (NULL for success) |
| `total_requests` | INTEGER | Request count in interval |
| `total_rows` | INTEGER | Row count in interval |
| `total_input_bytes` | INTEGER | Byte count in interval |

Data retention: **180 days**

### Reservation-Related Views

| View | Description |
|------|-------------|
| `RESERVATIONS` | Current reservations (name, slot capacity, edition) |
| `RESERVATION_CHANGES` | History of reservation modifications |
| `CAPACITY_COMMITMENTS` | Current capacity commitments (slot count, plan, state) |
| `ASSIGNMENTS` | Current reservation assignments (job type, assignee) |

---

## Common Query Patterns

### Calculate Average Slot Utilization (7 Days)

```sql
SELECT
  SUM(total_slot_ms) / (1000 * 60 * 60 * 24 * 7) AS avg_slots
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  creation_time BETWEEN
    TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 8 DAY)
    AND CURRENT_TIMESTAMP()
  AND job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
  AND end_time BETWEEN
    TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
    AND CURRENT_TIMESTAMP();
```

**Key notes:**
- Filter `creation_time` first (it's the partition column) for efficient scanning
- Exclude `SCRIPT` statement_type to avoid double-counting (parent SCRIPT job includes child job totals)
- SCRIPT jobs have `reservation_id = NULL`

### Bytes Processed per User

```sql
SELECT
  user_email,
  SUM(total_bytes_billed) AS bytes_billed
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
GROUP BY user_email
ORDER BY bytes_billed DESC;
```

### Top 10 Most Expensive Queries

```sql
SELECT
  job_id,
  user_email,
  total_bytes_billed,
  total_slot_ms,
  TIMESTAMP_DIFF(end_time, start_time, SECOND) AS duration_seconds,
  query_info.query_hashes.normalized_literals AS query_hash
FROM `region-us`.INFORMATION_SCHEMA.JOBS
WHERE
  creation_time > TIMESTAMP_SUB(CURRENT_TIMESTAMP(), INTERVAL 7 DAY)
  AND job_type = 'QUERY'
  AND statement_type != 'SCRIPT'
  AND state = 'DONE'
ORDER BY total_bytes_billed DESC
LIMIT 10;
```

### Identify Reservation Slot Usage

```sql
SELECT
  reservation_id,
  AVG(TIMESTAMP_DIFF(end_time, creation_time, MILLISECOND)) AS avg_latency_ms,
  SUM(total_bytes_processed) AS total_bytes,
  COUNT(*) AS query_count
FROM `region-us`.INFORMATION_SCHEMA.JOBS_BY_ORGANIZATION
WHERE
  creation_time >= '2024-06-25 00:00:00'
  AND creation_time < '2024-06-30 00:00:00'
  AND (statement_type != 'SCRIPT' OR statement_type IS NULL)
  AND reservation_id = 'my_reservation'
GROUP BY reservation_id;
```

### Storage Cost Analysis

```sql
SELECT
  project_id,
  table_schema AS dataset_id,
  table_name,
  total_logical_bytes / POW(1024, 3) AS total_gb,
  active_logical_bytes / POW(1024, 3) AS active_gb,
  long_term_logical_bytes / POW(1024, 3) AS long_term_gb,
  time_travel_physical_bytes / POW(1024, 3) AS time_travel_gb
FROM `region-us`.INFORMATION_SCHEMA.TABLE_STORAGE
ORDER BY total_logical_bytes DESC
LIMIT 20;
```

### Streaming Error Analysis

```sql
SELECT
  TIMESTAMP_TRUNC(start_timestamp, DAY) AS day,
  table_id,
  error_code,
  SUM(total_requests) AS num_requests,
  SUM(total_rows) AS num_rows
FROM `region-us`.INFORMATION_SCHEMA.STREAMING_TIMELINE
WHERE table_id = 'my_table'
GROUP BY day, table_id, error_code
ORDER BY day DESC;
```

---

## Admin Resource Charts

### Operational Health Dashboard

- Displays organization-wide metrics across all locations and reservations
- Metrics: slot usage, shuffle usage, job concurrency, errors, job duration, bytes processed, total storage
- **Does NOT monitor on-demand workloads** (only capacity-based)
- Data sources: `INFORMATION_SCHEMA.JOBS`, `JOBS_TIMELINE`, `RESERVATIONS`, `TABLE_STORAGE`
- Live data toggle: queries fresh data every 5 minutes (default: data may be up to 1 hour stale)
- Maximum lookback: 30 days

### Resource Utilization Charts

- Track past resource use for capacity planning and troubleshooting
- Configurable metric views:
  - **Reservation slot usage**: Total slots, idle slots, baseline/autoscaled slots
  - **Edition utilization overview**: Slot utilization across editions
  - **On-demand slot usage**: For non-reservation workloads
- Grouping: by reservation, project, user, job type
- Filtering: by project, reservation, user, statement type
- Data can be updated in real time with Live Data toggle

### Jobs Explorer

- Interactive tool for analyzing individual jobs
- Filter by: project, user, reservation, job type, time range
- View: job details, slot usage timeline, performance insights
- Link to query plan and execution details

---

## Tradeoffs

| Consideration | Tradeoff |
|---------------|----------|
| **INFORMATION_SCHEMA queries cost** | Queries against INFORMATION_SCHEMA consume slots/bytes like regular queries. Large organization-scoped queries can be expensive. |
| **Real-time vs cost** | Live Data mode in admin charts queries fresh data every 5 minutes but consumes more resources. Default staleness of ~1 hour is more efficient. |
| **180-day retention** | Job history beyond 180 days is lost. For longer retention, export to BigQuery tables or Cloud Storage. |
| **Organization vs project scope** | `_BY_ORGANIZATION` views show all jobs across the org but require higher permissions and can be expensive to query. |
| **SELECT * vs explicit columns** | Always list explicit columns in INFORMATION_SCHEMA queries. Schema changes can break `SELECT *` queries. |
| **Partitioning awareness** | Always filter on `creation_time` first (partition column) to minimize scanned data and cost. |

---

## Pricing & Cost Optimization

### Cost of INFORMATION_SCHEMA Queries

- INFORMATION_SCHEMA queries are treated as regular BigQuery queries
- On-demand: charged per bytes scanned
- Capacity-based: consume slots from your reservation
- `JOBS_BY_ORGANIZATION` queries can scan very large volumes across the entire org

### Cost Optimization Strategies

1. **Always filter by `creation_time`** (partition column) to minimize scans
2. **Use `_BY_PROJECT` views** when org-wide visibility is not needed
3. **Avoid `SELECT *`** -- explicitly list needed columns
4. **Exclude `SCRIPT` statement types** to avoid double-counting in aggregations
5. **Schedule regular exports** of INFORMATION_SCHEMA data to a dedicated table for cheaper retrospective analysis
6. **Use materialized views** on frequently-queried INFORMATION_SCHEMA patterns
7. **Set up Cloud Monitoring alerts** on slot utilization to avoid over-provisioning
8. **Use `TABLE_STORAGE` views** to identify tables with high time-travel or fail-safe storage costs

### Reservation Cost Attribution

- `INFORMATION_SCHEMA.JOBS` includes `reservation_id` for per-project cost attribution
- "Analysis Slots Attribution" line item in Cloud Billing shows slot hours per project (no additional cost)
- Use `total_slot_ms` for accurate cost allocation across teams/projects

---

## Limitations & Quotas

### Data Retention

| View | Retention |
|------|-----------|
| JOBS / JOBS_TIMELINE | 180 days |
| STREAMING_TIMELINE | 180 days |
| TABLE_STORAGE | Current snapshot (not historical) |
| RESERVATIONS / ASSIGNMENTS / CAPACITY_COMMITMENTS | Current state only |
| RESERVATION_CHANGES | Historical |

### Key Limitations

- **Project migration**: If a project migrates to a new organization, job data before the migration date is not accessible via INFORMATION_SCHEMA.JOBS
- **TABLE_STORAGE delays**: Updates can be delayed by seconds to minutes; partition/table expiration changes may take up to a day
- **Dataset deletion**: If a dataset with 1000+ tables is deleted, TABLE_STORAGE may not reflect the change until the time-travel window passes
- **Streaming views**: Only cover legacy `tabledata.insertAll` method, NOT the Storage Write API
- **total_bytes_billed**: Empty for queries on tables with row-level access policies
- **On-demand workloads**: NOT visible in the Operational Health dashboard (only capacity-based)

---

## Security & Compliance

### Required IAM Permissions

| View | Permission Required | Predefined Roles |
|------|-------------------|-----------------|
| JOBS_BY_PROJECT | `bigquery.jobs.listAll` (all jobs) or `bigquery.jobs.list` (own jobs) | `roles/bigquery.admin`, `roles/bigquery.resourceAdmin` |
| JOBS_BY_ORGANIZATION | `bigquery.jobs.listAll` at org level | `roles/bigquery.admin` (org level) |
| TABLE_STORAGE | `bigquery.tables.list` | `roles/bigquery.dataViewer`, `roles/bigquery.metadataViewer` |
| STREAMING_TIMELINE | `bigquery.tables.list` | `roles/bigquery.dataViewer` |
| RESERVATIONS / ASSIGNMENTS / CAPACITY_COMMITMENTS | `bigquery.reservations.list` / `bigquery.reservationAssignments.list` / `bigquery.capacityCommitments.list` | `roles/bigquery.resourceViewer` |

### Audit Logs for BigQuery

- **Admin Activity logs**: Always enabled for BigQuery admin operations (create/delete datasets, tables, reservations)
- **Data Access logs**: Enabled by default for BigQuery. Record query execution, data reads, metadata access
- BigQuery Data Access audit logs include the SQL query text, making them valuable for compliance auditing
- Route BigQuery audit logs to a dedicated sink for long-term retention beyond 400 days

---

## Operational Excellence & Reliability

### Monitoring Strategy

1. **Slot utilization monitoring**:
   - Query `INFORMATION_SCHEMA.JOBS` for average slot usage
   - Set Cloud Monitoring alerts when slot usage exceeds 80% of reservation capacity
   - Monitor idle slot borrowing with resource utilization charts

2. **Query performance monitoring**:
   - Track `total_slot_ms` and `TIMESTAMP_DIFF(end_time, start_time)` per job
   - Identify slow queries using `query_info.performance_insights`
   - Use `query_info.query_hashes.normalized_literals` to group equivalent queries

3. **Cost monitoring**:
   - Track `total_bytes_billed` per user/project
   - Monitor storage growth via `TABLE_STORAGE`
   - Set budget alerts for unexpected cost spikes

4. **Error monitoring**:
   - Query `error_result` in JOBS view for failed jobs
   - Monitor streaming errors via `STREAMING_TIMELINE`
   - Alert on job failure rates

---

## Best Practices

1. **Always filter by `creation_time`** in JOBS queries -- it's the partition column
2. **Exclude `SCRIPT` jobs** when aggregating `total_slot_ms` or `total_bytes_processed` to avoid double-counting
3. **Use explicit column lists** instead of `SELECT *` for schema stability
4. **Schedule INFORMATION_SCHEMA exports** to dedicated tables for long-term trend analysis beyond 180 days
5. **Use `query_hashes`** to identify and optimize repeated expensive queries
6. **Monitor autoscaling** with short time frames (1-15 second alignment periods) for accurate slot usage
7. **Combine INFORMATION_SCHEMA with Cloud Monitoring** for comprehensive observability
8. **Use TABLE_STORAGE views** to proactively manage storage costs (identify large time-travel or fail-safe usage)
9. **Set up cost attribution** using `reservation_id` and `user_email` from JOBS views
10. **Create saved queries** for common INFORMATION_SCHEMA patterns (daily cost reports, slot usage trends)

---

## Alternatives & Comparison

| Approach | Pros | Cons |
|----------|------|------|
| **INFORMATION_SCHEMA** | SQL-based, detailed, 180-day history | Queries consume resources, no data beyond 180 days |
| **Admin Console (Resource Charts)** | Visual, real-time, no query cost | Limited customization, only 30-day lookback |
| **Cloud Monitoring** | Alerting, dashboards, long retention | Less detailed than INFORMATION_SCHEMA |
| **Audit Logs** | Complete operation history, compliance | Requires log analysis, high volume |
| **BigQuery API (jobs.list)** | Programmatic access | Limited filtering, pagination required |
| **Cloud Billing Export** | Financial analysis | Aggregated, no per-query detail |

### Recommended Combination
- **INFORMATION_SCHEMA** for deep ad-hoc analysis and scheduled reports
- **Admin Console** for daily operational monitoring
- **Cloud Monitoring** for alerting and cross-service dashboards
- **Audit Logs** for security/compliance auditing

---

## Exam Tips & Pitfalls

### High-Frequency Exam Topics

1. **180-day retention**: INFORMATION_SCHEMA.JOBS retains 180 days of history. If you need longer, export to a table.

2. **SCRIPT double-counting**: Always exclude `statement_type = 'SCRIPT'` when aggregating slot usage or bytes. The parent SCRIPT job includes totals from all child jobs.

3. **Partition column filtering**: `creation_time` is the partition column for JOBS views. Always filter on it first for cost efficiency.

4. **Region qualifier**: All project-scoped and org-scoped INFORMATION_SCHEMA views require a region qualifier (e.g., `` `region-us` ``).

5. **`total_bytes_billed` vs `total_bytes_processed`**: `total_bytes_billed` reflects on-demand billing. For capacity-based pricing, this is informational only. Both are empty for tables with row-level security.

6. **TABLE_STORAGE for cost planning**: Understand `active_logical_bytes` vs `long_term_logical_bytes` for logical billing, and `active_physical_bytes` + `fail_safe_physical_bytes` for physical billing.

7. **STREAMING_TIMELINE only covers legacy insertAll**: The Storage Write API is NOT covered by these views.

8. **Operational Health dashboard excludes on-demand**: Only monitors capacity-based (reservation) workloads.

9. **Admin resource charts data sources**: They query `INFORMATION_SCHEMA.JOBS`, `JOBS_TIMELINE`, `RESERVATIONS`, and `TABLE_STORAGE` internally.

10. **Slot utilization formula**: `total_slot_ms / TIMESTAMP_DIFF(end_time, start_time, MILLISECOND)` gives per-job slot utilization. `SUM(total_slot_ms) / (1000 * 60 * 60 * 24 * N)` gives average slots over N days.

### Common Pitfalls

- **Forgetting the region qualifier**: All project/org-scoped views REQUIRE a region qualifier. Omitting it retrieves from all regions, which may be unintended or expensive.
- **Using `SELECT *`**: Schema changes can break queries. Always list columns explicitly.
- **Not filtering by `creation_time`**: Full-table scans of JOBS views covering 180 days are expensive.
- **Confusing `JOBS_BY_PROJECT` and `JOBS_BY_ORGANIZATION`**: Organization scope requires org-level IAM permissions and scans much more data.
- **Assuming TABLE_STORAGE is real-time**: It has delays from seconds to minutes, and up to a day for expiration-based changes.
- **Project migration data loss**: Job data prior to organization migration is not accessible.

---

## References

- [INFORMATION_SCHEMA Introduction](https://docs.cloud.google.com/bigquery/docs/information-schema-intro)
- [JOBS View](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs)
- [JOBS_TIMELINE View](https://docs.cloud.google.com/bigquery/docs/information-schema-jobs-timeline)
- [TABLE_STORAGE View](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage)
- [TABLE_STORAGE_BY_ORGANIZATION View](https://docs.cloud.google.com/bigquery/docs/information-schema-table-storage-by-organization)
- [PARTITIONS View](https://docs.cloud.google.com/bigquery/docs/information-schema-partitions)
- [STREAMING_TIMELINE View](https://docs.cloud.google.com/bigquery/docs/information-schema-streaming)
- [ASSIGNMENTS View](https://docs.cloud.google.com/bigquery/docs/information-schema-assignments)
- [CAPACITY_COMMITMENTS View](https://docs.cloud.google.com/bigquery/docs/information-schema-capacity-commitments)
- [Admin Resource Charts](https://docs.cloud.google.com/bigquery/docs/admin-resource-charts)
- [Monitor BigQuery Reservations](https://docs.cloud.google.com/bigquery/docs/reservations-monitoring)
- [BigQuery Audit Logs](https://docs.cloud.google.com/bigquery/docs/reference/auditlogs)
- [BigQuery Monitoring Dashboard](https://docs.cloud.google.com/bigquery/docs/monitoring-dashboard)
