# 24. Bigtable -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Cloud Bigtable is a fully managed, wide-column NoSQL database service designed for large analytical and operational workloads requiring consistent sub-10ms latency at massive scale. It can handle billions of rows, thousands of columns, and petabytes of data. Bigtable is the same database that powers many core Google services (Search, Maps, Gmail). It exposes an HBase-compatible API, making it accessible from the Apache big data ecosystem, and provides native client libraries for multiple languages. Key capabilities include **autoscaling**, **multi-cluster replication** (up to 99.999% SLA), **change streams** (CDC), and integration with Hadoop/Spark/Dataflow/BigQuery. Schema design is driven by query patterns, with the **row key** being the single most critical design decision.

---

## Architecture

### Core Concepts
- **Instance**: A container for clusters. An instance can contain 1-8 clusters across different zones/regions.
- **Cluster**: A group of nodes in a specific zone that processes requests. Each cluster has its own storage.
- **Node**: A compute resource that manages data. Nodes handle read/write requests and background tasks (compaction, replication).
- **Table**: Data is organized into tables. Each table has a single index: the **row key**.
- **Tablets**: Bigtable automatically splits tables into contiguous ranges of rows called tablets (splits). Tablets are distributed across nodes for load balancing.

### Data Model
- **Row key**: The single indexed value per row. Must be unique. Rows are sorted lexicographically by row key (big-endian byte order).
- **Column family**: A grouping of related columns. Must be created before use. Limit: 100 column families per table.
- **Column qualifier**: Identifies a specific column within a family. Created dynamically by application writes.
- **Cell**: The intersection of row + column qualifier + timestamp. Each cell contains a versioned value.
- **Timestamps**: Each cell value has a timestamp. Multiple versions can exist. Garbage collection policies control retention.
- **Sparse**: Columns that don't exist in a row consume no storage.

### Storage Architecture
- **SSD storage**: Low-latency reads/writes. 5 TB per node (configurable, 2.5 TB autoscaling target).
- **HDD storage**: Lower-cost, higher-latency. 16 TB per node. Suitable for batch/throughput workloads.
- **Tiered storage** (Preview): Separate lower-cost tier for infrequently accessed data. 32 TB per node limit.
- Data is automatically compressed, replicated for durability, and distributed across nodes.

---

## Key Features

### Row Key Design (Critical)
The row key is the ONLY index in Bigtable. All schema design revolves around it.

**Best practices**:
- Design row keys based on the queries you will execute (read patterns drive design).
- Store multiple delimited values in row keys (e.g., `device_type#device_id#timestamp`).
- Keep row keys short (max 4 KB; shorter is better for memory/performance).
- Use row key prefixes for range scans (most efficient read pattern).
- Pad numeric values with leading zeros for proper lexicographic sorting.

**Anti-patterns to avoid**:
- **Timestamps at the start**: Creates hotspots (sequential writes to one node).
- **Sequential numeric IDs**: New users/IDs push traffic to a few nodes.
- **Hashed row keys**: Destroys natural sort order, prevents range scans.
- **Single row for frequently updated values**: Overloads one tablet. Instead, use new rows with timestamps in the key.
- **Domain names in natural order**: Reverse them (e.g., `com.google.www`) for better distribution.

**Patterns for time-series data**:
- Prefix with high-cardinality value (user ID, device ID) before timestamp.
- Use reversed timestamps (`Long.MAX_VALUE - timestamp`) to get most-recent-first ordering.

### Column Families
- Group related columns that are accessed together.
- Max 100 column families per table.
- Each family has independent garbage collection policies.
- Column family names: `[_a-zA-Z0-9][-_.a-zA-Z0-9]*`.
- Not stored in any specific order (columns within a family ARE sorted lexicographically).

### HBase API Compatibility
- Bigtable provides a customized HBase client for Java.
- Enables migration from self-managed HBase to Bigtable.
- Key differences from HBase:
  - Cannot configure block size or compression per column family (Bigtable manages).
  - No row-level ACLs or cell-level visibility.
  - Tags not supported.
  - Deletes do NOT mask puts (unlike HBase).
  - Some Delete methods unsupported.
- For non-migration use cases, use native Cloud Bigtable client libraries instead.

### Autoscaling
- Bigtable continuously monitors CPU and storage utilization and adjusts node count automatically.
- Configuration parameters: CPU utilization target, storage utilization target, min nodes, max nodes.
- Scaling dimensions are evaluated independently; highest recommended node count is used.
- **Scale up**: Fast, triggered by increased load or storage.
- **Scale down**: Slower (to prevent latency impact).
- Recommended for most workloads.
- **Not ideal for**: Bursty traffic or sudden batch workloads (nodes need time to rebalance after scaling).
- For predictable spikes, pre-adjust autoscaling settings before the burst.

**Performance targets for autoscaling**:
| Optimization Goal | Max CPU Utilization | Max Storage Utilization |
|-------------------|--------------------|-----------------------|
| Throughput | 90% | 70% |
| Latency | 60% | 60% |

**Storage per node**:
| Storage Type | Capacity per Node |
|-------------|------------------|
| SSD | 5 TB (2.5 TB autoscaling target) |
| HDD | 16 TB (8 TB autoscaling target) |

### Replication
- Multi-cluster replication for high availability and geographic distribution.
- Up to 8 clusters per instance across different zones/regions.
- Replication is automatic, asynchronous, and eventual by default.
- **SLA**: 99.999% for multi-cluster instances with multi-cluster routing.

**Consistency models**:

| Routing Policy | Consistency Model |
|---------------|------------------|
| Single-cluster routing | Read-your-writes consistency |
| Multi-cluster routing (clusters in different regions) | Read-your-writes within source region |
| Multi-cluster routing + row-affinity | Higher rate of read-your-writes |
| Multi-cluster routing (same region, multiple clusters) | Eventually consistent |

**Replication impact on performance**:
- **Reads**: Improved throughput and reduced latency (data closer to users).
- **Writes**: Does NOT increase write throughput. Each cluster replicates all writes, consuming CPU. Write throughput may decrease.
- A 6-node single-cluster instance has 2x the write throughput of a 2x3-node replicated instance.

### Application Profiles (App Profiles)
- Configure how requests are routed to clusters.
- **Single-cluster routing**: All requests go to one cluster. Provides read-your-writes consistency. Supports single-row transactions.
- **Multi-cluster routing**: Requests routed to nearest healthy cluster. Provides automatic failover.
- **Row-affinity routing**: Sticky routing based on row key for higher read-your-writes consistency with multi-cluster routing.

### Change Streams (CDC)
- Captures data changes to a table as they happen.
- Stores data change records including: row key, entries (writes/deletions), commit timestamp, cluster ID, change type (user or GC), token, estimated low watermark.
- Retention: 1-7 days (configurable).
- Use cases: trigger downstream logic, integrate with analytics pipelines, audit/archival.
- **Reading change streams**: Requires single-cluster routing app profile with single-row transactions enabled.
- Options: Dataflow templates (to BigQuery, to Pub/Sub), Bigtable Beam connector, Java client library.
- Change stream storage shares cluster resources but does NOT count toward storage utilization %.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| Scale | Petabytes, billions of rows, consistent latency | Row key is the only index (no secondary indexes natively) |
| Performance | Sub-10ms reads/writes at scale | Schema design is critical; poor row keys cause hotspots |
| HBase compatibility | Easy migration from HBase | HBase API has limitations in Bigtable (no cell-level ACLs, etc.) |
| Replication | 99.999% SLA, automatic failover | Eventually consistent across clusters; no increased write throughput |
| Autoscaling | Cost optimization, automated | Rebalancing takes time after scale-up; not ideal for sudden bursts |
| Simplicity | No complex schemas to manage | Application must handle data modeling; no SQL joins/aggregations |
| Change streams | Native CDC | Requires single-cluster routing; 1-7 day retention only |

---

## Pricing & Cost Optimization

### Pricing Components
- **Nodes**: Per-hour pricing per node per cluster. SSD and HDD nodes priced differently.
- **Storage**: Per-GB/month. SSD more expensive than HDD. Change stream storage is billed separately.
- **Network**: Free for intra-region replication. Cross-region and cross-continent replication incur network costs. Multi-cluster routing failover to another region incurs network charges.

### Cost Optimization Strategies
1. **Use autoscaling** to avoid over-provisioning. Set appropriate min/max nodes.
2. **Choose HDD** for throughput-oriented batch workloads where latency > 10ms is acceptable.
3. **Right-size clusters**: Monitor CPU and storage utilization; don't let either exceed targets.
4. **Use SSD tiered storage** (Preview) for infrequently accessed data at lower cost.
5. **Minimize unnecessary clusters**: Each replication cluster adds full node and storage costs.
6. **Use single-cluster routing** when multi-cluster HA is not needed to avoid replication overhead.
7. **Design efficient row keys**: Poor key design causes hotspots, requiring more nodes.
8. **Set appropriate garbage collection policies** to avoid storing excessive cell versions.
9. **Free trial**: 10-day trial (extendable to 90 days) with 1 SSD node, 500 GB storage.

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| Max clusters per instance | 8 |
| Column families per table | 100 |
| Tables per instance | 1,000 |
| Row key size | 4 KB |
| Max cell size | 100 MB |
| Max row size | 256 MB |
| SSD storage per node | 5 TB |
| HDD storage per node | 16 TB |
| Change stream retention | 1-7 days |
| No secondary indexes | Must use row key design or continuous materialized views |
| No SQL | HBase API or native gRPC client; no SQL query language |
| No transactions across rows | Single-row transactions only (with single-cluster routing) |
| No joins | Application-level joins only |

---

## Security & Compliance

- **Encryption**: Data encrypted at rest (Google-managed or CMEK) and in transit (TLS).
- **IAM**: Instance-level and table-level access control via IAM roles.
- **No row-level or cell-level ACLs**: Unlike HBase, Bigtable does not support per-row or per-cell access control.
- **VPC Service Controls**: Restrict Bigtable API access to defined perimeters.
- **Audit logging**: Cloud Audit Logs for admin and data operations.
- **Private connectivity**: VPC-native; can use Private Google Access.
- **Key Visualizer**: Visual tool for identifying access patterns, hotspots, and data distribution issues.
- **Compliance**: SOC 1/2/3, ISO 27001/27017/27018, HIPAA, PCI DSS, FedRAMP.

---

## Operational Excellence & Reliability

- **SLA**: 99.9% for single-cluster; 99.99% for multi-cluster in same region; 99.999% for multi-cluster routing across zones.
- **Automatic rebalancing**: Bigtable continuously redistributes data (tablets) across nodes for optimal performance.
- **No downtime for scaling**: Add/remove nodes or clusters without downtime.
- **Monitoring**: Cloud Monitoring integration with dashboards for CPU, storage, latency, throughput, replication lag.
- **Key Visualizer**: Diagnose hotspots and access pattern issues.
- **Backups**: Table-level backups with configurable retention. Restore to new tables.
- **Change streams**: Enable CDC for downstream processing and audit.

---

## Best Practices

1. **Row key design is paramount**: Design based on read patterns. Use composite keys with delimiters. Distribute writes evenly.
2. **Avoid hotspots**: Never start row keys with timestamps or sequential IDs. Use high-cardinality prefixes.
3. **Store related data in one table**: Use row key prefixes to separate datasets within a single table (reduces backend connection overhead).
4. **Use tall, narrow tables**: Prefer many rows with few columns over few rows with many columns.
5. **Keep row keys short**: Save memory and improve performance.
6. **Use autoscaling**: Set CPU target (60% for latency, 90% for throughput), appropriate min/max.
7. **Choose the right storage type**: SSD for latency-sensitive; HDD for batch/throughput.
8. **Use multi-cluster replication** for HA and geographic distribution. Understand write throughput implications.
9. **Use app profiles** to separate workloads (e.g., one for real-time reads, one for batch processing).
10. **Set garbage collection policies** per column family to manage cell versions and storage.
11. **Monitor with Key Visualizer** to identify and resolve hotspots.
12. **Test with production-like data**: Bigtable performance improves over time as it learns access patterns and optimizes tablet distribution.

---

## Alternatives & Comparison

| Feature | Bigtable | Datastore/Firestore | Spanner | DynamoDB | Apache HBase |
|---------|----------|--------------------|---------|-----------|----|
| Data model | Wide-column NoSQL | Document | Relational | Key-value/Document | Wide-column |
| Consistency | Strong (single-cluster), Eventual (multi) | Strong | External consistency | Eventually consistent (global tables) | Strong |
| Latency | Sub-10ms | ~10ms | ~5-10ms | Single-digit ms | Sub-10ms |
| Scale | Petabytes | Terabytes | Petabytes | Petabytes | Petabytes (self-managed) |
| SQL support | No | GQL (Firestore) | Full SQL | PartiQL | No |
| Secondary indexes | No (use materialized views) | Yes | Yes | Yes (GSI/LSI) | No |
| Managed | Yes | Yes | Yes | Yes | No (self-managed) |
| Replication | Multi-cluster (automatic) | Multi-region | Multi-region (synchronous) | Global tables | Manual |
| SLA | Up to 99.999% | 99.999% | Up to 99.999% | 99.999% | N/A |
| Pricing | Per node-hour + storage | Per operation + storage | Per node-hour + storage | Per RCU/WCU + storage | Infrastructure cost |

### When to Choose Bigtable
- High-throughput, low-latency read/write workloads at scale (IoT, time-series, ad tech, finance).
- Migrating from HBase.
- MapReduce / Hadoop / Spark integration.
- Need for CDC (change streams) to feed analytics pipelines.

### When NOT to Choose Bigtable
- Need SQL, joins, or complex queries -> Choose **Spanner** or **BigQuery**.
- Need ACID transactions across rows -> Choose **Spanner**.
- Small datasets (< 1 TB) -> Choose **Firestore** or **Cloud SQL**.
- Need secondary indexes -> Choose **Spanner**, **Firestore**, or **DynamoDB**.

---

## Exam Tips & Pitfalls

1. **Row key design is the #1 exam topic for Bigtable**. Know hotspot anti-patterns (timestamp-first, sequential IDs, hashed keys). Know good patterns (composite keys with high-cardinality prefix).
2. **Bigtable is NOT a relational database**: No SQL, no joins, no secondary indexes (natively), single-row transactions only.
3. **Replication improves reads but NOT writes**. Adding clusters does not increase write throughput -- it may decrease it.
4. **Single-cluster routing = read-your-writes consistency**. Multi-cluster routing = eventual consistency (with caveats for row-affinity and different-region clusters).
5. **Change streams require single-cluster routing** with single-row transactions enabled.
6. **Autoscaling** is recommended for most workloads but NOT for sudden bursts (nodes need time to rebalance).
7. **SSD vs. HDD**: SSD for latency-sensitive workloads; HDD for batch/throughput. HDD nodes have 16 TB storage vs. 5 TB for SSD.
8. **Column families**: Max 100 per table. Group columns accessed together. Set GC policies per family.
9. **Tall, narrow tables**: Prefer many rows over wide rows. Each new row costs no more than a new cell.
10. **Integration**: Bigtable integrates with BigQuery (external tables), Dataflow (change streams), Dataproc (HBase connector), and Cloud Functions.
11. **No per-row ACLs**: Unlike HBase, Bigtable does not support cell-level or row-level security. Access control is at instance/table level via IAM.
12. **Garbage collection**: Old cell versions are not deleted immediately. GC runs periodically and uses cluster resources.

---

## References

- [Bigtable Overview](https://docs.cloud.google.com/bigtable/docs/overview)
- [Schema Design Best Practices](https://docs.cloud.google.com/bigtable/docs/schema-design)
- [Schema Design for Time Series](https://docs.cloud.google.com/bigtable/docs/schema-design-time-series)
- [Autoscaling](https://docs.cloud.google.com/bigtable/docs/autoscaling)
- [Performance](https://docs.cloud.google.com/bigtable/docs/performance)
- [Replication Overview](https://docs.cloud.google.com/bigtable/docs/replication-overview)
- [Replication and Performance](https://docs.cloud.google.com/bigtable/docs/replication-performance)
- [Replication Settings](https://docs.cloud.google.com/bigtable/docs/replication-settings)
- [Application Profiles](https://docs.cloud.google.com/bigtable/docs/app-profiles)
- [Change Streams Overview](https://docs.cloud.google.com/bigtable/docs/change-streams-overview)
- [Differences Between HBase and Bigtable](https://docs.cloud.google.com/bigtable/docs/hbase-differences)
- [Bigtable for Cassandra Users](https://docs.cloud.google.com/bigtable/docs/cloud-bigtable-for-cassandra-users)
- [Key Visualizer](https://docs.cloud.google.com/bigtable/docs/key-visualizer)
- [Quotas and Limits](https://docs.cloud.google.com/bigtable/quotas)
- [Bigtable Pricing](https://cloud.google.com/bigtable/pricing)
