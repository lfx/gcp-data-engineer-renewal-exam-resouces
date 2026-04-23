# 18. Workflows

## Executive Summary

Google Cloud Workflows is a fully managed, serverless orchestration platform for executing services in a defined order. It uses YAML or JSON syntax to define workflows, supports HTTP-based service integration, provides built-in connectors for Google Cloud APIs, and scales from zero to handle high volumes of executions. Workflows is ideal for service orchestration, batch job automation, and simple data pipeline coordination. It complements Cloud Composer -- use Workflows for lightweight service chains and Composer for complex data-processing DAGs.

---

## Architecture

### Workflows Execution Model

```
Workflow Definition (YAML/JSON)
    |
    v
Deploy --> Workflows Service (managed)
    |
    v
Trigger (gcloud CLI / Console / API / Cloud Scheduler / Eventarc)
    |
    v
Execution
    +-- Step 1: assign variables
    +-- Step 2: call HTTP service
    +-- Step 3: switch/condition
    +-- Step 4: parallel branches
    |     +-- Branch A: call Cloud Run
    |     +-- Branch B: call BigQuery connector
    +-- Step 5: subworkflow call
    +-- Step 6: return result
    |
    v
Execution Complete (result stored)
```

### Key Architectural Properties

- **Serverless**: No infrastructure to provision; scales to zero when idle
- **Stateful**: Execution state is durably persisted; survives infrastructure failures
- **Long-running**: Executions can last up to 1 year
- **Low latency**: Millisecond-level step execution latency
- **HTTP-native**: All external calls are HTTP-based

---

## Core Concepts

### Workflow Syntax (YAML)

```yaml
main:
  params: [args]
  steps:
    - init:
        assign:
          - project: ${sys.get_env("GOOGLE_CLOUD_PROJECT_ID")}
    - callService:
        call: http.get
        args:
          url: https://example.com/api
          headers:
            Authorization: ${"Bearer " + args.token}
        result: response
    - checkResult:
        switch:
          - condition: ${response.body.status == "success"}
            next: processSuccess
          - condition: ${response.body.status == "failure"}
            next: processFailure
    - processSuccess:
        return: ${response.body.data}
    - processFailure:
        raise:
          code: 500
          message: "Service returned failure"
```

### Steps and Flow Control

| Construct | Description |
|-----------|-------------|
| **assign** | Set variable values (max 50 assignments per step) |
| **call** | Invoke HTTP endpoint, connector, or subworkflow |
| **switch** | Conditional branching (max 50 conditions) |
| **for** | Iterate over a list or range |
| **parallel** | Execute branches or iterations concurrently |
| **try/except** | Catch and handle errors |
| **try/retry** | Retry with configurable backoff |
| **raise** | Raise custom errors |
| **return** | Return a value from a workflow or subworkflow |
| **next** | Jump to a specific step |

### Connectors

Workflows provides built-in connectors that simplify Google Cloud API calls:

| Connector | Use Case |
|-----------|----------|
| **BigQuery** | Run queries, load data, manage tables |
| **Dataflow** | Launch Flex/Classic templates |
| **Dataproc** | Submit batch jobs |
| **Cloud Run** | Invoke services |
| **Cloud Functions** | Call functions |
| **Pub/Sub** | Publish messages |
| **Cloud Storage** | Manage objects/buckets |
| **Firestore** | Read/write documents |
| **Secret Manager** | Retrieve secrets |
| **Batch** | Submit batch compute jobs |
| **Workflows (self)** | Execute child workflows |
| **Compute Engine** | Start/stop VMs |

**Connector Benefits:**
- Handle request formatting automatically
- Built-in retry policies (idempotent for GET, non-idempotent for others)
- Automatic handling of long-running operations (LRO polling)
- Default 30-minute timeout per request

### Subworkflows

```yaml
main:
  steps:
    - callSub:
        call: processItem
        args:
          item: "data1"
        result: output

processItem:
  params: [item]
  steps:
    - process:
        return: ${"Processed: " + item}
```

- Local to the workflow definition (cannot be reused across workflows)
- Support parameters and return values
- Max call stack depth: 20 levels

### Parallel Execution

```yaml
- parallelStep:
    parallel:
      shared: [results]
      concurrency_limit: 5
      for:
        value: item
        in: ${items}
        steps:
          - process:
              call: http.post
              args:
                url: https://api.example.com/process
                body:
                  data: ${item}
              result: response
          - collect:
              assign:
                - results: ${list.concat(results, response.body)}
```

**Parallel Rules:**
- Max 10 branches per parallel step
- Max 20 concurrent branches/iterations (global limit)
- Max 2 levels of nested parallel steps
- Use `shared` variables for cross-branch data
- `concurrency_limit` controls per-step concurrency (does NOT cascade to nested parallels)

### Callbacks

```yaml
- createCallback:
    call: events.create_callback_endpoint
    args:
      http_callback_method: POST
    result: callback
- waitForApproval:
    call: events.await_callback
    args:
      callback: ${callback}
      timeout: 86400  # 24 hours
    result: approval
```

- Wait for external events without polling
- Callback endpoints are HTTPS URLs
- Can wait up to 1 year
- Useful for human-in-the-loop approvals, external system events

---

## Tradeoffs

| Advantage | Limitation |
|-----------|-----------|
| Serverless, scales to zero | No built-in UI for monitoring DAG dependencies |
| Millisecond step latency | Not designed for heavy data processing |
| Up to 1 year execution | Max 100,000 steps per execution |
| Built-in error handling and retries | Max 512 KB per variable |
| YAML/JSON -- no code deployment needed | No backfill support |
| Connectors handle LROs automatically | Limited to HTTP-based integrations |
| Event-driven via Eventarc | No task-level monitoring like Airflow UI |
| Pay per step (very cost-effective) | No data-processing-specific features |

---

## Pricing & Cost Optimization

### Pricing Model

| Step Type | Price |
|-----------|-------|
| Internal steps (assign, switch, etc.) | $0.01 per 1,000 steps |
| External HTTP calls | $0.025 per 1,000 calls |
| First 5,000 steps/month | Free |

### Cost Comparison Example

| Scenario | Workflows Cost | Composer Cost |
|----------|---------------|---------------|
| 10 steps, runs 100 times/day | ~$0.90/month | ~$300+/month (environment) |
| 50 steps, runs 10 times/day | ~$0.45/month | ~$300+/month |
| 1000 steps, runs 1000 times/day | ~$300/month | ~$500+/month |

### Optimization Tips

1. **Combine multiple assignments into one step** -- Each assign step with multiple variables counts as 1 step
2. **Use connectors instead of raw HTTP** -- Connectors handle retries and LRO polling efficiently
3. **Minimize unnecessary steps** -- Each step counts toward quota and billing
4. **Use parallel steps** -- Reduce total execution time (and potential timeout costs)
5. **Free memory by assigning null** -- Clear variables when no longer needed to avoid memory limits

---

## Limitations & Quotas

### Step Limits

| Limit | Value |
|-------|-------|
| Max steps per execution | 100,000 |
| Max assignments per step | 50 |
| Max conditions per switch | 50 |
| Max call stack depth | 20 |
| Minimum steps | 1 |

### Parallel Step Limits

| Limit | Value |
|-------|-------|
| Max branches per parallel step | 10 |
| Max parallel nesting depth | 2 |
| Max concurrent branches/iterations | 20 |
| Max uncaught exceptions per parallel step | 100 |

### Resource Limits

| Limit | Value |
|-------|-------|
| Max variable size | 512 KB |
| Max execution duration | 1 year |
| Max request timeout | 30 minutes (configurable via connector_params) |
| Max workflow definition size | 1 MB (YAML/JSON) |
| Max concurrent executions | Project-level quota (adjustable) |

---

## Security & Compliance

- **IAM**: Workflow-level IAM; service accounts for execution; Workflows Admin, Workflows Invoker, Workflows Viewer roles
- **Service Account Authentication**: Workflows authenticate to Google Cloud APIs using the workflow's service account
- **VPC Service Controls**: Supported; can set up service perimeters
- **Private Endpoints**: Invoke private endpoints via Service Directory's service registry (no public egress)
- **IAP Integration**: Invoke Identity-Aware Proxy-secured endpoints
- **Secret Manager**: Call Secret Manager connector to retrieve secrets at runtime
- **Environment Variables**: Both built-in (project, location, workflow ID) and user-defined environment variables
- **Audit Logging**: All workflow deployments and executions logged via Cloud Audit Logs
- **Compliance**: Certifications and standards compliant (listed in docs)

---

## Operational Excellence & Reliability

### Error Handling

**Try/Except:**
```yaml
- riskyStep:
    try:
      call: http.get
      args:
        url: https://unreliable-service.com
    except:
      as: e
      steps:
        - handleError:
            switch:
              - condition: ${e.code == 404}
                return: "Not found"
              - condition: true
                raise: ${e}
```

**Try/Retry with Exponential Backoff:**
```yaml
- retryStep:
    try:
      call: http.get
      args:
        url: https://flaky-service.com
    retry:
      predicate: ${http.default_retry_predicate}
      max_retries: 5
      backoff:
        initial_delay: 1
        max_delay: 60
        multiplier: 2
```

### Saga Pattern

For distributed transactions, implement compensating transactions:
```yaml
- step1:
    try:
      call: createOrder
    except:
      steps:
        - compensate:
            call: cancelOrder
```

### Monitoring

- **Execution history**: View in Cloud Console with status, duration, input/output
- **Cloud Logging**: Execution logs with step-level detail
- **Cloud Monitoring**: Execution count, duration, error rate metrics
- **Alerting**: Set up alerts on execution failures or duration thresholds

---

## Best Practices

1. **Use Workflows for service orchestration, not data processing** -- Workflows coordinates services; it does not process data itself
2. **Use connectors over raw HTTP calls** -- Built-in retry, LRO handling, and request formatting
3. **Implement the saga pattern for distributed transactions** -- Compensating transactions ensure consistency
4. **Use callbacks instead of polling** -- Wait for events efficiently without consuming steps
5. **Store only what you need** -- Clear variables by assigning null; respect the 512 KB limit
6. **Use subworkflows for reusable logic** -- Avoid duplicating step sequences
7. **Use parallel steps for independent operations** -- Reduce end-to-end execution time
8. **Call child workflows for modular design** -- Use Workflows connector to execute other workflows
9. **Set meaningful timeouts** -- Prevent indefinite waits on external services
10. **Use environment variables for configuration** -- Deploy the same workflow to different environments

---

## Common Use Cases

| Use Case | Pattern |
|----------|---------|
| **Schedule Dataform SQL workflow** | Cloud Scheduler --> Workflows --> Dataform compile + execute |
| **Process uploaded files** | Eventarc (GCS) --> Workflows --> Document AI --> BigQuery |
| **Daily BigQuery ETL** | Cloud Scheduler --> Workflows --> BigQuery connector (run query) |
| **Multi-service pipeline** | Workflows: Step 1 (Dataflow) --> Step 2 (BigQuery) --> Step 3 (notify) |
| **Human-in-the-loop approval** | Workflows: create callback --> send email --> await_callback |
| **Infrastructure automation** | Workflows: start VMs --> run batch --> stop VMs |
| **Batch file processing** | Workflows: list GCS files --> parallel for: process each file |

---

## Alternatives & Comparison

| Feature | Workflows | Composer | Cloud Functions | Eventarc |
|---------|-----------|----------|-----------------|----------|
| **Type** | Orchestrator | Orchestrator | Compute | Event router |
| **Serverless** | Yes | No (provisioned) | Yes | Yes |
| **State management** | Built-in | Airflow DB | Stateless | Stateless |
| **Max duration** | 1 year | Unlimited | 60 min (2nd gen) | N/A |
| **Backfills** | No | Yes | No | No |
| **Cost when idle** | $0 | $300+/month | $0 | $0 |
| **Best for** | Service chains | Complex DAGs | Event handlers | Event routing |

---

## Exam Tips & Pitfalls

1. **Workflows scales to zero; Composer does not** -- If the question mentions cost optimization for intermittent workloads, Workflows is the answer.
2. **Workflows is NOT a data processing engine** -- It orchestrates services. For heavy data processing, use Dataflow/Dataproc triggered BY Workflows.
3. **512 KB variable limit** -- Do NOT try to pass large datasets between steps. Use GCS or BigQuery for intermediate data.
4. **100,000 steps per execution** -- This is a hard limit. For very complex workflows, split into child workflows.
5. **Parallel step limits** -- Max 10 branches, max 20 concurrent, max 2 nesting levels. Know these numbers.
6. **Callbacks vs polling** -- Callbacks are preferred for waiting; they do not consume steps while waiting. Polling consumes steps.
7. **Connectors handle LROs** -- You do NOT need to write polling loops for long-running operations when using connectors.
8. **Eventarc integration** -- Workflows can be triggered by Eventarc (Pub/Sub, Cloud Audit Logs, GCS events). Events are at-least-once.
9. **Workflows for Dataform scheduling** -- A common exam pattern: Cloud Scheduler triggers Workflows, which compiles and executes a Dataform SQL workflow.
10. **Execution can wait up to 1 year** -- For long-running business processes, this is a key advantage over Cloud Functions (max 60 min).
11. **Workflows is compliant** -- Supports VPC-SC, private endpoints, IAP, and security certifications.
12. **No Airflow-like UI** -- Workflows has execution history but no DAG visualization or task-level monitoring comparable to Airflow.

---

## References

- [Workflows Overview](https://docs.cloud.google.com/workflows/docs/overview)
- [Workflows Best Practices](https://docs.cloud.google.com/workflows/docs/best-practice)
- [Workflows Syntax Reference](https://docs.cloud.google.com/workflows/docs/reference/syntax)
- [Workflows Connectors](https://docs.cloud.google.com/workflows/docs/connectors)
- [Workflows Connectors Reference](https://docs.cloud.google.com/workflows/docs/reference/googleapis)
- [Parallel Steps](https://docs.cloud.google.com/workflows/docs/reference/syntax/parallel-steps)
- [Execute Parallel Steps](https://docs.cloud.google.com/workflows/docs/execute-parallel-steps)
- [Workflows Quotas and Limits](https://docs.cloud.google.com/workflows/quotas)
- [Callbacks in Workflows](https://docs.cloud.google.com/workflows/docs/creating-callback-endpoints)
- [Trigger Workflows with Eventarc](https://docs.cloud.google.com/workflows/docs/trigger-workflow-eventarc)
- [Schedule a Workflow](https://docs.cloud.google.com/workflows/docs/schedule-workflow)
- [Schedule Dataform with Workflows](https://docs.cloud.google.com/workflows/docs/schedule-execute-dataform-sql-workflow)
- [Choose Between Workflows and Composer](https://docs.cloud.google.com/workflows/docs/choose-orchestration)
- [Choose Between Workflows and Application Integration](https://docs.cloud.google.com/workflows/docs/choose-app-integ-or-workflows)
