# 50. Scheduling and Orchestrating Jobs

## Executive Summary

GCP offers multiple mechanisms for scheduling and orchestrating data pipeline jobs, each suited to different complexity levels. **Cloud Scheduler** provides simple cron-based triggers for HTTP endpoints, Pub/Sub topics, and App Engine apps. **Cloud Composer** (managed Apache Airflow) handles complex multi-step workflows with dependencies. **BigQuery scheduled queries** offer built-in recurring SQL execution via the Data Transfer Service. **Dataform workflow configurations** schedule SQL-based data transformations with release management. Understanding when to use each tool -- and how they integrate -- is essential for the Data Engineer exam.

---

## Architecture

### Scheduling Tools Comparison

```
Complexity / Features
  ^
  |  Cloud Composer (Airflow)
  |    - Full DAG orchestration
  |    - Cross-service dependencies
  |    - Retry/backfill/monitoring
  |
  |  Dataform Workflow Configs
  |    - SQL transformation pipelines
  |    - Release configurations
  |    - Tag-based execution
  |
  |  BigQuery Scheduled Queries
  |    - Recurring SQL (SELECT/DDL/DML)
  |    - Parameterized with @run_time/@run_date
  |    - Built on Data Transfer Service
  |
  |  Cloud Scheduler
  |    - Simple cron triggers
  |    - HTTP/Pub/Sub/App Engine targets
  |    - At-least-once delivery
  +-----------------------------------------> Simplicity
```

### 1. Cloud Scheduler

**Purpose**: Fully managed enterprise-grade cron job scheduler.

**Architecture**:
- Creates cron jobs that fire at defined times/intervals
- Targets: HTTP/S endpoints, Pub/Sub topics, App Engine HTTP apps
- Uses unix-cron format: `minute hour day-of-month month day-of-week`
- "At least once" delivery (targets must be idempotent)
- Automatic retry with exponential backoff

**Key Features**:
- Regional service (available in all supported GCP regions for HTTP/Pub/Sub targets)
- App Engine target must be in same project and region
- Retry policy configurable (max retries, backoff, deadline)
- No App Engine deployment required for HTTP/Pub/Sub targets

### 2. Cloud Composer (Managed Airflow)

**Purpose**: Complex workflow orchestration with dependencies across GCP services.

**Architecture**:
- Managed Apache Airflow environment (Composer 1, 2, or 3)
- DAGs (Directed Acyclic Graphs) define task dependencies
- Operators: BigQueryOperator, DataflowOperator, DataprocOperator, GCSOperator, etc.
- Scheduler evaluates DAGs and triggers tasks based on schedule and dependencies
- DAGs stored in GCS bucket (`/dags` folder)

**Key Features**:
- `schedule_interval` supports cron expressions, timedelta, or preset strings
- Sensors wait for external conditions (file arrival, Pub/Sub message)
- XComs for inter-task communication
- Task retries, SLAs, and alerting built-in
- Backfill support for historical runs

### 3. BigQuery Scheduled Queries

**Purpose**: Recurring SQL query execution without external orchestration.

**Architecture**:
- Built on BigQuery Data Transfer Service
- Supports GoogleSQL SELECT, DDL, and DML statements
- Parameterized with `@run_time` (TIMESTAMP) and `@run_date` (DATE)
- Destination table can use `{run_date}` and `{run_time}` templates
- Write disposition: APPEND or TRUNCATE

**Key Features**:
- Schedule formats: `every 24 hours`, `every monday 09:00`, `1st sunday of sep,oct,nov 00:00`
- Minimum interval: 5 minutes
- Can run as service account or user credentials
- On-demand execution supported (no schedule, run manually)
- CMEK support for encrypted destination tables

### 4. Dataform Schedules

**Purpose**: Schedule SQL-based data transformation workflows in BigQuery.

**Scheduling Methods**:

| Method | Goal | Trigger Type |
|--------|------|-------------|
| Workflow configurations | Standard, time-based production runs | Time-based (cron) |
| Workflows + Cloud Scheduler | Lightweight serverless orchestration alongside other APIs | Time-based or event-driven |
| Managed Airflow (Composer) | Complex pipelines with dependencies outside BigQuery | Time-based or event-driven |
| Cloud Build triggers | Automate releases after Git push | Event-driven |

**Workflow Configurations**:
- Select release configuration, workflow actions, and schedule
- Execute all actions, selected actions, or tag-based selection
- Options: include dependencies, include dependents, full refresh
- Job priority: interactive (default) or batch
- Minimum 1-hour gap recommended between compilation and execution
- Max 100 unique service accounts per repository's workflow configurations

---

## Cron Pattern Reference

### Unix-Cron Format (Cloud Scheduler, Dataform)

```
* * * * *
| | | | |
| | | | +-- Day of week (0-7, SUN-SAT)
| | | +---- Month (1-12, JAN-DEC)
| | +------ Day of month (1-31)
| +-------- Hour (0-23)
+---------- Minute (0-59)
```

**Examples**:
- `0 9 * * 1-5` = 9 AM weekdays
- `*/15 * * * *` = every 15 minutes
- `0 0 1 * *` = midnight on the 1st of each month
- `30 16 * * 7` = 4:30 PM every Sunday

### BigQuery Schedule Format

```
every N hours|minutes|days
every day HH:MM
every monday|tuesday|... HH:MM
Nth day_of_week of month_list HH:MM
```

**Examples**:
- `every 24 hours`
- `every 3 hours`
- `every monday 09:00`
- `1st sunday of sep,oct,nov 00:00`

---

## Tradeoffs

| Tool | Pros | Cons | Best For |
|------|------|------|----------|
| Cloud Scheduler | Simple, serverless, cheap | No dependency management, no monitoring UI | Simple triggers, event-driven patterns |
| Cloud Composer | Full orchestration, dependencies, retry | Expensive, complex setup, overhead | Multi-step pipelines, cross-service deps |
| BQ Scheduled Queries | Zero infrastructure, built-in | BQ-only, no complex dependencies | Recurring SQL analytics, ETL |
| Dataform Workflow Configs | Integrated with Dataform, release management | BQ-only, limited to Dataform workflows | SQL transformation pipelines |
| Workflows + Scheduler | Serverless orchestration, lightweight | Less feature-rich than Composer | Simple multi-step API workflows |

---

## Pricing & Cost Optimization

### Cloud Scheduler
- **3 free jobs per account** per month
- **$0.10/job/month** after free tier
- Each execution attempt counts toward billing

### Cloud Composer
- **Composer 2/3**: Pay for environment resources (compute, database, web server, storage)
- **Typical costs**: $300-$1,000+/month for a small environment
- Cost optimization: Use smaller machine types, reduce worker count, use Composer 3 (auto-scaling)

### BigQuery Scheduled Queries
- **No additional charge** for scheduling
- Standard BigQuery query pricing applies (on-demand or capacity)
- Requires Data Transfer Service API enabled

### Dataform
- **No additional charge** for Dataform itself
- Standard BigQuery pricing for executed queries
- Composer costs if using Composer for scheduling

### Cost Optimization Tips

1. Use **BQ scheduled queries** for simple recurring SQL instead of spinning up Composer.
2. Use **Cloud Scheduler + Cloud Functions/Cloud Run** for lightweight event-driven patterns instead of Composer.
3. Right-size **Composer environments** -- don't over-provision workers.
4. Schedule **BQ queries at off-peak hours** for better on-demand slot availability.
5. Use **batch priority** for Dataform scheduled queries to reduce costs.

---

## Limitations & Quotas

### Cloud Scheduler
- Max 500 jobs per project (can be increased)
- Minimum execution frequency: 1 minute
- At-least-once delivery (may execute multiple times)
- App Engine targets limited to same project/region

### Cloud Composer
- DAG parse time limits (slow parsing degrades scheduler)
- Max DAG file size recommendations
- Environment startup time: 15-25 minutes
- Network connectivity required for GCP service access

### BigQuery Scheduled Queries
- Minimum schedule interval: **5 minutes**
- Queries running exactly on the hour may trigger multiple times (use off-the-hour schedules like 08:58 or 09:03)
- Must use GoogleSQL (legacy SQL not supported)
- Cannot configure notifications via CLI (use console or API)
- Parameterized destination tables require proper write disposition

### Dataform Workflow Configurations
- If a scheduled run doesn't finish before the next run, the next run is skipped and marked with error
- Max 100 unique service accounts per repository's workflow configurations
- Cannot use default Dataform service agent for workflow execution (must use custom service account or user credentials)

---

## Security & Compliance

### Authentication & Authorization

**Cloud Scheduler**:
- Service account for Pub/Sub and App Engine targets
- OAuth or OIDC tokens for HTTP targets
- `cloudscheduler.jobs.create` and target-specific permissions required

**Cloud Composer**:
- Environment service account controls GCP access
- DAG-level access control in Composer 2+
- Secrets management via Secret Manager or Airflow Variables

**BigQuery Scheduled Queries**:
- Can run as user credentials or service account
- Requires `bigquery.transfers.update` or `bigquery.jobs.create`
- Service account needs `bigquery.datasets.get` on target dataset

**Dataform**:
- Custom service account or Google Account user credentials
- `roles/dataform.editor` for running workflows
- Strict act-as mode recommended for scheduling security

### Best Security Practices

1. Use **service accounts** (not user credentials) for scheduled jobs in production.
2. Apply **least-privilege** IAM roles to service accounts.
3. Use **Secret Manager** for credentials in Composer DAGs.
4. Enable **VPC SC** for Composer environments handling sensitive data.

---

## Operational Excellence & Reliability

### Monitoring

- **Cloud Scheduler**: Job execution status in console, Cloud Monitoring metrics
- **Cloud Composer**: Airflow UI, Cloud Monitoring, DAG run history, task logs
- **BQ Scheduled Queries**: Transfer run history in console, email notifications, Pub/Sub notifications
- **Dataform**: Workflow invocation history, compilation results

### Reliability Patterns

1. **Idempotency**: All scheduled targets should handle duplicate executions gracefully.
2. **Retry configuration**: Configure retries with exponential backoff.
3. **Alerting**: Set up alerts for failed scheduled runs.
4. **Backfill**: Use Composer or BQ scheduled queries' backfill capabilities for missed runs.
5. **Dead-letter handling**: Use Pub/Sub dead-letter topics for failed message delivery.

---

## Best Practices

1. **Choose the simplest tool** that meets your requirements -- don't use Composer for simple recurring queries.
2. **Use off-the-hour schedules** for BigQuery scheduled queries to avoid duplicate triggers.
3. **Implement idempotent targets** for Cloud Scheduler (it provides at-least-once delivery).
4. **Parameterize BQ scheduled queries** with `@run_time` and `@run_date` for time-partitioned results.
5. **Use Dataform workflow configurations** for SQL transformation pipelines instead of ad-hoc BQ scheduled queries.
6. **Keep Composer DAGs lightweight** -- move heavy logic to operators, not Python code in the DAG file.
7. **Test DAGs locally** before deploying to Composer environments.
8. **Use tags in Dataform** for selective execution of workflow actions.
9. **Schedule compilation and execution separately** in Dataform -- keep at least 1 hour between them.
10. **Set up monitoring and alerting** for all scheduled jobs regardless of tool.

---

## Alternatives & Comparison

| Requirement | Recommended Tool |
|-------------|-----------------|
| Simple recurring SQL query | BigQuery Scheduled Queries |
| SQL transformation pipeline with dependencies | Dataform Workflow Configurations |
| Multi-service orchestration (BQ + Dataflow + GCS) | Cloud Composer |
| Simple API trigger on a schedule | Cloud Scheduler + Cloud Functions |
| Lightweight multi-step API workflow | Workflows + Cloud Scheduler |
| Event-driven pipeline (file arrival) | Cloud Composer (sensor) or Eventarc |
| CI/CD-triggered data pipeline | Cloud Build + Dataform |

---

## Exam Tips & Pitfalls

1. **Cloud Scheduler delivers "at least once"**: Targets MUST be idempotent. This is frequently tested.
2. **BQ scheduled queries use Data Transfer Service**: You must enable the BigQuery Data Transfer Service API. The exam may ask about prerequisites.
3. **Composer vs. Cloud Scheduler**: If the question mentions "complex dependencies" or "multi-step pipeline," the answer is Composer. If it says "simple cron trigger," it is Cloud Scheduler.
4. **Off-the-hour BQ schedules**: The exam may describe duplicate data issues and ask for the fix -- schedule at 08:58 instead of 09:00.
5. **Dataform scheduling methods**: Know the four methods (workflow configs, Workflows + Scheduler, Composer, Cloud Build) and when each is appropriate.
6. **Cron format**: The exam may present a cron expression and ask what schedule it represents, or vice versa.
7. **BQ scheduled query parameters**: `@run_time` is TIMESTAMP, `@run_date` is DATE. Destination table supports `{run_date}` and `{run_time}` template variables.
8. **Service accounts for scheduling**: Both BQ scheduled queries and Dataform require explicit service account configuration. The default Dataform service agent CANNOT be used for scheduled executions.
9. **Cloud Scheduler targets**: HTTP/S, Pub/Sub, App Engine. The exam may ask which target type to use for a given scenario.
10. **Cost optimization**: If the question asks about the cheapest way to schedule a recurring BQ query, the answer is BQ scheduled queries (no infrastructure cost), not Composer.

---

## References

- [Cloud Scheduler Overview](https://docs.cloud.google.com/scheduler/docs/overview)
- [Create Cloud Scheduler Jobs](https://docs.cloud.google.com/scheduler/docs/creating)
- [Cron Job Schedules](https://docs.cloud.google.com/scheduler/docs/configuring/cron-job-schedules)
- [BigQuery Scheduling Queries](https://docs.cloud.google.com/bigquery/docs/scheduling-queries)
- [Dataform Schedule Runs](https://docs.cloud.google.com/dataform/docs/schedule-runs)
- [Cloud Composer Writing DAGs](https://docs.cloud.google.com/composer/docs/composer-3/write-dags)
- [Cloud Composer DAG Best Practices](https://docs.cloud.google.com/composer/docs/composer-3/write-dags)
- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [BigQuery Data Transfer Service](https://docs.cloud.google.com/bigquery/docs/dts-introduction)
