# 64. Pub/Sub

## Executive Summary

Cloud Pub/Sub is Google Cloud's fully managed, real-time messaging service that enables asynchronous communication between independent applications. It decouples senders (publishers) and receivers (subscribers) through a topic-subscription model. Pub/Sub guarantees **at-least-once delivery** by default and supports **exactly-once delivery** for pull subscriptions. It integrates deeply with GCP services including Dataflow, BigQuery, Cloud Storage, Cloud Run, and Cloud Functions. For the Professional Data Engineer exam, understanding Pub/Sub's delivery semantics, subscription types, ordering, dead letter topics, and when to use Pub/Sub vs. Pub/Sub Lite is critical.

## Architecture

### Core Components

```
Publisher --> [Topic] --> [Subscription 1] --> Subscriber A (Pull)
                    |
                    +--> [Subscription 2] --> Subscriber B (Push to Cloud Run)
                    |
                    +--> [Subscription 3] --> BigQuery Table (BigQuery subscription)
                    |
                    +--> [Subscription 4] --> GCS Bucket (Cloud Storage subscription)
```

1. **Topic**: Named resource to which publishers send messages. Messages are replicated across 3 zones within a region.
2. **Subscription**: Named resource representing a message stream delivered to subscribers. Each subscription receives a copy of every message published to the topic.
3. **Message**: Data (up to 10 MB) + optional attributes (key-value pairs, up to 100 attributes).

### Subscription Types

| Type | Description | Use Case |
|------|-------------|----------|
| **Pull** | Subscriber actively polls for messages | Custom processing, Dataflow, long-running consumers |
| **Push** | Pub/Sub delivers to an HTTPS endpoint | Cloud Run, Cloud Functions, webhooks |
| **BigQuery** | Direct write to BigQuery table | Analytics ingestion without a subscriber |
| **Cloud Storage** | Write to GCS as files (Avro/text) | Data archival, batch processing |

### Delivery Semantics

#### At-Least-Once (Default)
- Every message is delivered at least once.
- Duplicates are possible. Subscribers should be idempotent.

#### Exactly-Once Delivery
- Available only for **pull subscriptions**.
- NOT available for push subscriptions (because push acknowledgment feedback loop is unreliable).
- Subscribers receive unique acknowledgment IDs; Cloud KMS ensures ack processing is exactly-once.
- **Performance impact**: Throughput is reduced. Ordered + exactly-once limits throughput to ~1,000 messages/sec per ordering key.

### Message Ordering

- Enabled per subscription with `enableMessageOrdering = true`.
- Messages with the **same ordering key** are delivered in order.
- Publisher must set ordering keys on messages.
- **Per-key ordering** (Pub/Sub) vs **per-partition ordering** (Pub/Sub Lite).
- **Throughput limit**: 1 MBps per ordering key.
- **Important**: Ordering is NOT preserved across different subscribers or across different ordering keys.

### Dead Letter Topics

- A subscription property (NOT a topic property).
- After configured max delivery attempts (5-100, default 5), undeliverable messages are forwarded to a dead letter topic.
- The original message is wrapped in a new message with source subscription attributes.
- Pub/Sub creates a new subscription on the dead letter topic for consuming forwarded messages.
- **Do NOT use with Dataflow** (Dataflow has its own retry mechanism; interaction is unpredictable).

### Message Filtering

- Subscription-level attribute-based filtering.
- Filter expressions on message attributes (NOT message body).
- Filtered-out messages are automatically acknowledged.
- Available for Pub/Sub only (NOT Pub/Sub Lite).

### Schema Validation

- Topics can enforce message schema (Avro or Protocol Buffer).
- Messages that don't match the schema are rejected at publish time.
- Schemas are versioned with revisions (up to 20 revisions per schema).
- Available for Pub/Sub only (NOT Pub/Sub Lite).

### BigQuery Subscriptions

- Direct delivery from Pub/Sub to BigQuery using the Storage Write API.
- Messages are batched and written to the table.
- Supports **use topic schema** or **use table schema** modes.
- Supports **write metadata** (adds Pub/Sub metadata columns).
- Supports **drop unknown fields** for schema flexibility.
- Does NOT support exactly-once (at-least-once only); use downstream deduplication in BigQuery.
- Lightweight alternative to Dataflow for simple Pub/Sub-to-BigQuery pipelines.

### Single Message Transforms (SMTs)

- Manipulate, validate, and filter messages inline as they stream through.
- Can be attached to subscriptions for lightweight modifications.
- Avoid using filter SMTs on subscriptions feeding Dataflow (interferes with autoscaling).

## Pub/Sub vs Pub/Sub Lite

| Feature | Pub/Sub | Pub/Sub Lite |
|---------|---------|-------------|
| Capacity | Auto-provisioned | Pre-provisioned |
| Pricing | Pay per use | Pay for provisioned capacity |
| Replication | 3 zones | 1-2 zones |
| Message routing | Global | Zonal or regional |
| Dead letter topics | Yes | No |
| Exactly-once | Yes | No |
| Message filtering | Yes | No |
| Schema validation | Yes | No |
| CMEK | Yes | No |
| Ordering | Per-key | Per-partition |
| Retention | Up to 31 days | Unlimited |
| Subscription types | Pull, Push, BigQuery, GCS | Standard, Export |
| Client libraries | 8+ languages | Java, Python, Go |

**When to use Pub/Sub Lite**: High-volume, cost-sensitive workloads where you can pre-estimate capacity and don't need global routing, filtering, or exactly-once delivery.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Fully managed, serverless | No guaranteed ordering without ordering keys |
| Auto-scales to any volume | Exactly-once only for pull subscriptions |
| Global message routing | 10 MB max message size |
| Multiple subscription types | Dead letter topics are approximate |
| Deep GCP integration | Push subscriptions need HTTPS endpoints |
| Schema validation | Message body filtering not supported (attributes only) |
| Exactly-once delivery option | Performance impact with exactly-once |

## Pricing & Cost Optimization

### Pub/Sub Pricing

- **Message delivery**: Per TB of data delivered (~$40/TB for first 10 TB, decreasing at scale).
- **Seek/snapshot storage**: Per GB-month of retained messages.
- **Topic message retention**: Per GB-month.
- **No charge**: First 10 GB per month is free tier.

### Cost Optimization Tips

1. **Use BigQuery subscriptions** instead of Dataflow for simple Pub/Sub-to-BigQuery without transformation.
2. **Use Cloud Storage subscriptions** for archival instead of custom subscribers.
3. **Filter at subscription level** to reduce downstream processing costs.
4. **Use Pub/Sub Lite** for high-volume, cost-sensitive workloads.
5. **Minimize message retention** to only what you need.
6. **Batch messages** where possible to reduce per-message overhead.
7. **Use compressed payloads** to reduce data volume charges.
8. **Monitor unacknowledged message backlog** to prevent storage cost spikes.

## Limitations & Quotas

### Resource Limits

| Resource | Limit |
|----------|-------|
| Topics per project | 10,000 |
| Subscriptions per project | 10,000 |
| Subscriptions per topic | 10,000 |
| Snapshots per project | 5,000 |
| Schemas per project | 10,000 |
| Revisions per schema | 20 |

### Message Limits

| Resource | Limit |
|----------|-------|
| Publish request size | 10 MB total |
| Messages per publish request | 1,000 |
| Message data size | 10 MB |
| Attributes per message | 100 |
| Attribute key size | 256 bytes |
| Attribute value size | 1,024 bytes |
| Ordering key throughput | 1 MBps per ordering key |

### Retention

- Topic message retention: Up to **31 days**.
- Subscription message retention (unacknowledged): **7 days** default.
- Subscription expiration: **31 days** of inactivity (default).

## Security & Compliance

- **IAM roles**: `pubsub.publisher`, `pubsub.subscriber`, `pubsub.editor`, `pubsub.admin`, `pubsub.viewer`.
- **CMEK**: Supported for Pub/Sub topics (NOT Pub/Sub Lite).
- **VPC Service Controls**: Supported.
- **Push authentication**: OIDC tokens for push subscription endpoints.
- **Message encryption**: All messages encrypted at rest and in transit by default. CMEK adds customer key control.
- **Access Transparency**: Supported for Pub/Sub (NOT Pub/Sub Lite).

## Operational Excellence & Reliability

1. **Monitor backlog**: Use `subscription/num_undelivered_messages` metric to detect processing lag.
2. **Set up dead letter topics** for all production subscriptions to capture unprocessable messages.
3. **Use exactly-once with caution**: Only when business logic requires it; impacts throughput.
4. **Configure retry policies**: Set appropriate minimum and maximum backoff.
5. **Set acknowledgment deadlines**: Match to your processing time (10 seconds to 600 seconds).
6. **Use message retention** for replay capability.
7. **Monitor exactly-once warning metrics**: Track `subscription/exactly_once_warning_count`.
8. **Use regional endpoints** for consistent routing when quota is region-specific.

## Best Practices

1. **Design idempotent subscribers**: Pub/Sub is at-least-once by default.
2. **Use ordering keys** only when ordering is truly required (reduces throughput).
3. **Use BigQuery subscriptions** for direct analytics ingestion without a processing pipeline.
4. **Use dead letter topics** for production subscriptions (but NOT with Dataflow).
5. **Set appropriate message retention** for replay scenarios.
6. **Use message filtering** to reduce subscriber processing load.
7. **Enable schema validation** for data quality at ingestion.
8. **Batch acknowledge messages** for better performance.
9. **Use StreamingPull** (not unary Pull) for low-latency message consumption.
10. **Monitor and alert on backlog growth** and acknowledgment rates.

## Alternatives & Comparison

| Feature | Pub/Sub | Kafka (Confluent on GCP) | Pub/Sub Lite | Amazon SNS/SQS |
|---------|---------|------------------------|-------------|----------------|
| Type | Managed messaging | Self/managed Kafka | Budget managed | AWS managed |
| Ordering | Per-key | Per-partition | Per-partition | FIFO queues |
| Exactly-once | Pull only | Transactions | No | SQS FIFO |
| Retention | 31 days | Configurable | Unlimited | 14 days (SQS) |
| Auto-scale | Yes | Manual/operator | No | Yes |
| BigQuery integration | Native | Via connectors | Via export | None |
| Pricing model | Pay per use | VM/cluster costs | Provisioned | Pay per use |

## Exam Tips & Pitfalls

1. **At-least-once is default**: Subscribers must be idempotent. Exactly-once is opt-in, pull-only.
2. **BigQuery subscription**: If the question says "stream messages directly to BigQuery without a processing pipeline," the answer is BigQuery subscription.
3. **Dead letter topics**: Set on the SUBSCRIPTION, not the topic. Min 5, max 100 delivery attempts.
4. **Ordering**: Requires ordering key on messages + `enableMessageOrdering` on subscription. Per-key, not global.
5. **Push vs Pull**: Push for serverless endpoints (Cloud Run, Functions). Pull for custom processors and Dataflow.
6. **Pub/Sub Lite**: Lower cost, pre-provisioned capacity, but fewer features (no filtering, no exactly-once, no dead letter).
7. **Do NOT use dead letter topics or exactly-once with Dataflow**: Dataflow has its own mechanisms.
8. **Do NOT use message ordering with Dataflow**: Ordering is not preserved through Beam transforms.
9. **Message filtering**: On ATTRIBUTES only, not message body.
10. **Schema validation**: Rejects non-conforming messages at PUBLISH time.

## References

- [Pub/Sub Overview](https://docs.cloud.google.com/pubsub/docs/overview)
- [Subscription Overview](https://docs.cloud.google.com/pubsub/docs/subscription-overview)
- [BigQuery Subscriptions](https://docs.cloud.google.com/pubsub/docs/bigquery)
- [Cloud Storage Subscriptions](https://docs.cloud.google.com/pubsub/docs/cloudstorage)
- [Exactly-Once Delivery](https://docs.cloud.google.com/pubsub/docs/exactly-once-delivery)
- [Dead Letter Topics](https://docs.cloud.google.com/pubsub/docs/dead-letter-topics)
- [Message Ordering](https://docs.cloud.google.com/pubsub/docs/ordering)
- [Message Filtering](https://docs.cloud.google.com/pubsub/docs/filtering)
- [Choosing Pub/Sub or Pub/Sub Lite](https://docs.cloud.google.com/pubsub/docs/choosing-pubsub-or-lite)
- [Pub/Sub Quotas](https://docs.cloud.google.com/pubsub/quotas)
- [Pub/Sub Pricing](https://cloud.google.com/pubsub/pricing)
- [Streaming with Pub/Sub and Dataflow](https://docs.cloud.google.com/dataflow/docs/concepts/streaming-with-cloud-pubsub)
