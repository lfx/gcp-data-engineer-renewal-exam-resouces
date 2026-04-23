# 19. Job Automation and Orchestration Patterns

## Executive Summary

Job automation on GCP involves triggering, scheduling, and coordinating data processing jobs using services like Cloud Scheduler, Pub/Sub, Eventarc, Cloud Functions, and Workflows. The exam expects you to understand how to build event-driven automation pipelines, choose between time-driven and event-driven patterns, compare orchestration tools, and design reliable automation that handles failures gracefully. This topic ties together the individual orchestration tools (Composer, Workflows) with the triggering and eventing infrastructure.

---

## Architecture

### GCP Automation Ecosystem

```
                     Triggers
    +----------------+--------+------------------+
    |                |        |                  |
Cloud Scheduler  Eventarc   Pub/Sub         Manual/API
  (cron)        (events)   (messages)       (gcloud, REST)
    |                |        |                  |
    v                v        v                  v
    +--------+-------+--------+------------------+
    |           Orchestration Layer               |
    |                                             |
    |  Workflows    Cloud Composer    Direct Calls|
    |  (serverless)  (Airflow)       (Functions)  |
    +-----+----------+----------+----------------+
          |          |          |
          v          v          v
    +-----------+-----------+-----------+
    |           Execution Layer         |
    |                                   |
    | BigQuery  Dataflow  Dataproc     |
    | Cloud Run  Batch    Cloud Funcs  |
    +-----------------------------------+
```

### Core Automation Services

| Service | Type | Description |
|---------|------|-------------|
| **Cloud Scheduler** | Time-based trigger | Fully managed cron job scheduler |
| **Pub/Sub** | Message broker | Asynchronous message passing between services |
| **Eventarc** | Event router | Routes events from GCP services to targets |
| **Cloud Functions** | Event handler | Lightweight compute triggered by events |
| **Workflows** | Orchestrator | Serverless workflow execution |
| **Cloud Composer** | Orchestrator | Managed Apache Airflow |
| **Cloud Tasks** | Task queue | Distributed task execution with rate limiting |

---

## Automation Patterns

### Pattern 1: Time-Driven Automation (Cloud Scheduler)

```
Cloud Scheduler (cron: 0 2 * * *)
    |
    +--> Target: HTTP (Cloud Run / Cloud Functions / Workflows)
    |
    +--> Target: Pub/Sub (topic message)
    |
    +--> Target: App Engine HTTP
```

**Cloud Scheduler Features:**
- Unix-cron format scheduling (minimum granularity: 1 minute)
- Targets: HTTP/HTTPS, Pub/Sub, App Engine HTTP
- Retry configuration: max retry duration, min/max backoff
- OAuth/OIDC authentication for HTTP targets
- Time zone support
- Pause/resume jobs

**Example: Schedule a BigQuery query daily**
```bash
gcloud scheduler jobs create http daily-etl \
  --schedule="0 2 * * *" \
  --uri="https://REGION-PROJECT.cloudfunctions.net/run-bq-query" \
  --http-method=POST \
  --oidc-service-account-email=sa@project.iam.gserviceaccount.com
```

### Pattern 2: Event-Driven Automation (Eventarc)

```
Event Source                    Eventarc               Target
+-----------+                 +----------+          +----------+
| GCS       | -- object.create --> | Filter | --> | Workflows |
| BigQuery  | -- audit.log ------> |        | --> | Cloud Run |
| Pub/Sub   | -- message.publish ->|        | --> | Functions |
| Custom    | -- direct event ---> |        | --> | GKE       |
+-----------+                 +----------+          +----------+
```

**Eventarc Event Types:**
- **Cloud Audit Logs**: Trigger on API calls to any GCP service
- **Direct Events**: Native events from GCS, Firebase, Pub/Sub
- **Third-party Events**: Via Pub/Sub integration

**Example: Process files on upload**
```bash
gcloud eventarc triggers create process-upload \
  --destination-workflow=process-file-workflow \
  --event-filters="type=google.cloud.storage.object.v1.finalized" \
  --event-filters="bucket=my-data-bucket" \
  --service-account=sa@project.iam.gserviceaccount.com
```

### Pattern 3: Pub/Sub-Driven Pipeline

```
Data Source --> Pub/Sub Topic --> Subscription --> Consumer
                    |
                    +--> Push subscription --> Cloud Run / Functions
                    |
                    +--> Pull subscription --> Dataflow
                    |
                    +--> BigQuery subscription --> BigQuery table
                    |
                    +--> Export subscription --> GCS
```

**Pub/Sub as Orchestration Glue:**
- Decouple producers from consumers
- At-least-once delivery guarantee
- Fan-out: Multiple subscriptions per topic
- Dead-letter topics for failed messages
- Message ordering (with ordering keys)
- Exactly-once delivery (with Cloud Dataflow or exactly-once mode)

### Pattern 4: Chained Event Pipeline

```
Cloud Scheduler
    |
    v (Pub/Sub message)
Cloud Run: Query Runner
    |
    v (Pub/Sub message on completion)
Cloud Run: Chart Creator
    |
    v (GCS object.create event via Eventarc)
Cloud Run: Notifier
    |
    v (email notification)
```

### Pattern 5: Composer-Orchestrated Automation

```python
# DAG example: Daily ETL pipeline
with DAG('daily_etl', schedule_interval='0 2 * * *') as dag:
    
    extract = GCSToBigQueryOperator(
        task_id='extract',
        bucket='raw-data',
        source_objects=['data/*.csv'],
        destination_project_dataset_table='project.raw.table'
    )
    
    transform = BigQueryInsertJobOperator(
        task_id='transform',
        configuration={'query': {'query': 'SELECT ... FROM raw.table', ...}}
    )
    
    validate = BigQueryCheckOperator(
        task_id='validate',
        sql='SELECT COUNT(*) FROM transformed.table WHERE date = CURRENT_DATE()'
    )
    
    notify = SlackWebhookOperator(
        task_id='notify',
        message='ETL complete'
    )
    
    extract >> transform >> validate >> notify
```

---

## Orchestration Tool Comparison

### Comprehensive Comparison Matrix

| Feature | Cloud Scheduler | Eventarc | Workflows | Composer | Cloud Functions |
|---------|----------------|----------|-----------|----------|-----------------|
| **Type** | Trigger | Event Router | Orchestrator | Orchestrator | Compute |
| **Serverless** | Yes | Yes | Yes | No | Yes |
| **Scheduling** | Cron-based | Event-based | Via Scheduler | Built-in (cron) | Via triggers |
| **Dependencies** | None | None | Sequential/parallel steps | DAG-based | None |
| **Retry** | Configurable | At-least-once | Built-in (try/retry) | Task-level | Built-in |
| **State** | Stateless | Stateless | Stateful (1 year) | Stateful (DB) | Stateless |
| **Max duration** | N/A | N/A | 1 year | Unlimited | 60 min (2nd gen) |
| **Cost when idle** | $0.10/job/month | $0 | $0 | $300+/month | $0 |
| **Best for** | Cron triggers | Event routing | Service chains | Complex DAGs | Event handlers |

### Decision Framework

```
Is the pipeline complex (>5 tasks, dependencies, branching)?
  |
  YES --> Do you need Airflow-specific features (backfill, XCom, sensors)?
  |         |
  |         YES --> Cloud Composer
  |         NO  --> Workflows
  |
  NO --> Is it triggered by an event?
          |
          YES --> Is processing needed?
          |        |
          |        YES --> Cloud Functions / Cloud Run
          |        NO  --> Eventarc (route directly)
          |
          NO --> Is it on a schedule?
                  |
                  YES --> Cloud Scheduler --> target (Workflows/Functions/Pub/Sub)
                  NO  --> Manual trigger (API/gcloud)
```

---

## Tradeoffs

### Time-Driven vs Event-Driven

| Aspect | Time-Driven | Event-Driven |
|--------|-------------|-------------|
| **Trigger** | Clock/cron | System event |
| **Latency** | Minutes (schedule granularity) | Seconds (event delivery) |
| **Resource usage** | May run with no data | Only runs when events occur |
| **Predictability** | Highly predictable | Varies with event volume |
| **Backpressure** | N/A | Must handle burst events |
| **Idempotency** | Important (retry on failure) | Critical (events can duplicate) |
| **Monitoring** | Simple (cron success/failure) | Complex (event delivery, processing) |
| **Cost** | Fixed (predictable) | Variable (event-proportional) |

### Tight vs Loose Coupling

| Approach | Tight Coupling | Loose Coupling |
|----------|---------------|----------------|
| **Pattern** | Direct HTTP calls | Pub/Sub messages |
| **Reliability** | Single failure breaks chain | Services independent |
| **Scalability** | Limited by slowest service | Each service scales independently |
| **Debugging** | Easier (linear flow) | Harder (distributed tracing) |
| **Example** | Workflows direct HTTP | Pub/Sub + Cloud Functions |

---

## Pricing & Cost Optimization

| Service | Pricing | Free Tier |
|---------|---------|-----------|
| **Cloud Scheduler** | $0.10/job/month | 3 jobs free per account |
| **Eventarc** | Free (Pub/Sub charges apply for message delivery) | N/A |
| **Pub/Sub** | $40/TiB ingested; $0/TiB delivered (first 10 GiB) | 10 GiB/month |
| **Cloud Functions** | Per invocation + compute time | 2M invocations/month |
| **Workflows** | $0.01/1000 internal steps; $0.025/1000 external calls | 5,000 steps/month |
| **Cloud Composer** | Per environment (compute + DB + storage) | None |

### Cost Optimization Strategies

1. **Use Cloud Scheduler + Workflows instead of Composer for simple pipelines** -- Save $300+/month
2. **Use Pub/Sub dead-letter topics** -- Avoid infinite retries and associated costs
3. **Batch events** -- Process multiple events in a single Cloud Function invocation (batch triggers)
4. **Use event filters** -- Eventarc filters reduce unnecessary function invocations
5. **Right-size Cloud Functions** -- Match memory/CPU to actual usage
6. **Use Pub/Sub BigQuery subscription** -- Skip Dataflow for simple Pub/Sub to BigQuery ingestion

---

## Limitations & Quotas

### Cloud Scheduler
- Max 500 jobs per project
- Minimum schedule: 1 minute
- Max message body: 10 MB (Pub/Sub), 1 MB (HTTP)
- Retry: max 5 retries per attempt

### Eventarc
- Max 50 triggers per GCS bucket (Audit Log based)
- Event size: max Workflows argument size for Workflows targets
- Deduplication window: 24 hours for Workflows targets
- Delivery: at-least-once (no exactly-once guarantee)

### Pub/Sub
- Max message size: 10 MB
- Max throughput: 1 GiB/s per project per region (adjustable)
- Max subscriptions per topic: 10,000
- Message retention: max 31 days
- Acknowledgement deadline: max 600 seconds

### Cloud Functions
- Max execution time: 60 minutes (2nd gen)
- Max memory: 32 GiB
- Max concurrent instances: 3,000 per function
- Max deployment size: 100 MB (compressed), 500 MB (uncompressed)

---

## Security & Compliance

- **Cloud Scheduler**: OAuth/OIDC for HTTP targets; Pub/Sub IAM for Pub/Sub targets
- **Eventarc**: Service account for trigger; IAM permissions on target services
- **Pub/Sub**: IAM publisher/subscriber roles; VPC-SC support; CMEK for message encryption
- **Cloud Functions**: IAM invoker role; VPC connector for private resources; Secret Manager integration
- **Workflows**: Service account authentication; VPC-SC; private endpoints via Service Directory

### Best Practice: Least Privilege
- Create dedicated service accounts for each automation component
- Grant only the permissions needed (e.g., Pub/Sub Publisher for scheduler, BigQuery Job User for functions)
- Use Workload Identity for GKE-based consumers

---

## Operational Excellence & Reliability

### Reliability Patterns

1. **Dead-letter topics** -- Route unprocessable Pub/Sub messages to a dead-letter topic after max retries
2. **Idempotent consumers** -- Design all event handlers to handle duplicate events safely
3. **Exponential backoff** -- Configure retry with exponential backoff on all components
4. **Circuit breaker** -- Use Pub/Sub acknowledgement deadline and retry policies to avoid overwhelming downstream services
5. **Monitoring and alerting** -- Set up alerts for: Scheduler job failures, Pub/Sub undelivered message count, Function error rate, Workflow execution failures

### Idempotency Strategies

| Strategy | Description | Use Case |
|----------|-------------|----------|
| **Deduplication table** | Store processed event IDs in BigQuery | Event-driven BigQuery loads |
| **MERGE instead of INSERT** | Upsert logic prevents duplicates | Batch processing with retries |
| **Conditional writes** | Check if output exists before writing | File processing |
| **Idempotent API calls** | Use client-supplied request IDs | API-based automation |
| **Partition overwrite** | WRITE_TRUNCATE a specific partition | Daily batch ETL |

### Monitoring Dashboard

| Metric | Service | Alert Threshold |
|--------|---------|-----------------|
| Job execution status | Cloud Scheduler | Any failure |
| Undelivered messages | Pub/Sub | > 0 for 5 minutes |
| Oldest unacked message age | Pub/Sub | > 10 minutes |
| Function execution errors | Cloud Functions | Error rate > 1% |
| Workflow execution failures | Workflows | Any failure |
| DAG run failures | Composer | Any failure |

---

## Best Practices

1. **Use event-driven when data freshness matters** -- File uploads, real-time streams, CDC
2. **Use time-driven for predictable batch workloads** -- Daily ETL, weekly reports, monthly aggregations
3. **Decouple with Pub/Sub** -- Place Pub/Sub between producers and consumers for reliability and scalability
4. **Implement dead-letter handling** -- Never silently drop failed messages
5. **Make all handlers idempotent** -- Events and schedules can trigger duplicate executions
6. **Use Eventarc for GCP-native events** -- Cleaner than manually creating Pub/Sub topics for GCS/BigQuery events
7. **Prefer Workflows over function chains** -- Explicit orchestration is more maintainable than implicit function-to-function chains
8. **Use Cloud Scheduler for the "when"; Workflows for the "what"** -- Scheduler triggers the workflow; the workflow defines the logic
9. **Monitor end-to-end pipeline latency** -- Track from event generation to final output, not just individual step duration
10. **Test automation with manual triggers** -- Cloud Scheduler supports "Force Run"; Workflows supports console/CLI execution

---

## Alternatives & Comparison

| Scenario | Recommended Pattern |
|----------|-------------------|
| Daily BigQuery ETL with 3 steps | Cloud Scheduler --> Workflows --> BigQuery |
| Process files on GCS upload | Eventarc --> Workflows --> Document AI/BigQuery |
| Complex multi-service pipeline with backfills | Cloud Composer |
| Real-time stream processing | Pub/Sub --> Dataflow --> BigQuery |
| Batch job automation (start VMs, run, stop) | Cloud Scheduler --> Workflows --> Compute Engine/Batch |
| ML model retraining weekly | Cloud Scheduler --> Vertex AI Pipelines |
| Cross-project data sync | Pub/Sub (cross-project topic) --> Cloud Functions |
| Alert on BigQuery table update | Eventarc (Audit Log) --> Cloud Functions --> notification |

---

## Exam Tips & Pitfalls

1. **Cloud Scheduler is a trigger, NOT an orchestrator** -- It fires at a schedule but does not manage dependencies or monitor execution.
2. **Eventarc delivers at-least-once** -- Design consumers for duplicate event handling. The deduplication window for Workflows is 24 hours.
3. **Pub/Sub vs Eventarc** -- Eventarc uses Pub/Sub under the hood but provides declarative event routing. Prefer Eventarc for GCP-native events; use Pub/Sub directly for custom events.
4. **Cloud Functions vs Cloud Run for event handling** -- Functions for simple event handlers; Cloud Run for complex processing, longer execution, or container-based workloads.
5. **Workflows + Cloud Scheduler is the "serverless Composer"** -- For simple pipelines, this combination replaces Composer at a fraction of the cost.
6. **Idempotency is always tested on the exam** -- If a question mentions retries, the correct answer involves idempotent design.
7. **Dead-letter topics are exam favorites** -- Know how to configure dead-letter topics on Pub/Sub subscriptions (max delivery attempts, dead-letter topic).
8. **Eventarc can trigger Workflows directly** -- No need for an intermediate Cloud Function to trigger a workflow on a GCS event.
9. **Cloud Scheduler free tier is 3 jobs per account** -- Not per project. Additional jobs cost $0.10/month each.
10. **Pub/Sub ordering is optional** -- Only messages with the same ordering key are delivered in order. Without ordering keys, delivery is unordered.
11. **Cloud Tasks vs Pub/Sub** -- Cloud Tasks for HTTP target tasks with rate limiting and deduplication. Pub/Sub for general messaging. Cloud Tasks is NOT typically used for data pipeline orchestration.

---

## References

- [Cloud Scheduler Overview](https://docs.cloud.google.com/scheduler/docs)
- [Cloud Scheduler + Cloud Functions Tutorial](https://docs.cloud.google.com/scheduler/docs/tut-gcf-pub-sub)
- [Eventarc Overview](https://docs.cloud.google.com/eventarc/docs/overview)
- [Trigger Workflows with Eventarc](https://docs.cloud.google.com/workflows/docs/trigger-workflow-eventarc)
- [Pub/Sub Event-Driven Cloud Run Functions](https://docs.cloud.google.com/run/docs/tutorials/pubsub-eventdriven)
- [Eventarc BigQuery Processing Pipeline](https://docs.cloud.google.com/eventarc/standard/docs/run/bigquery)
- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [Choose Between Workflows and Composer](https://docs.cloud.google.com/workflows/docs/choose-orchestration)
- [Dataproc Workflow Schedule Solutions](https://docs.cloud.google.com/dataproc/docs/concepts/workflows/workflow-schedule-solutions)
- [Pipeline Orchestration with Cloud Data Fusion](https://docs.cloud.google.com/data-fusion/docs/concepts/orchestrate-pipelines)
- [Orchestrate BigQuery Workloads](https://docs.cloud.google.com/bigquery/docs/orchestrate-workloads)
