# 25. Cloud Spanner -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Cloud Spanner is Google Cloud's fully managed, globally distributed relational database service that combines the benefits of relational structure (schemas, SQL, ACID transactions) with horizontal scalability typically associated with NoSQL systems. Spanner is unique in providing **external consistency** -- the strongest possible consistency guarantee for distributed databases -- powered by **TrueTime**, Google's globally synchronized clock infrastructure. It supports **interleaved tables** for parent-child data co-location, **secondary indexes** (including interleaved indexes), a **PostgreSQL interface**, **Spanner Graph** for graph query capabilities, and features like full-text search, vector search, and geo-partitioning. Spanner offers three editions (Standard, Enterprise, Enterprise Plus) with compute capacity measured in **processing units** or **nodes** (1 node = 1,000 PUs).

---

## Architecture

### Distributed Architecture
- Spanner distributes data across multiple zones and regions based on the **instance configuration**.
- Data is divided into **splits** (analogous to tablets/shards). Splits are automatically created and merged based on data volume and access patterns.
- Each split is replicated across zones/regions according to the instance configuration.
- Spanner uses a **Paxos-based** replication protocol to maintain consistency across replicas.

### Instance Configurations

| Type | Description | SLA | Use Case |
|------|-------------|-----|----------|
| **Regional** | 3 read-write replicas in 3 zones within 1 region | 99.999% | Most workloads; lowest write latency |
| **Dual-region** | 2 regions in same country with read-write replicas | 99.999% | Higher availability, data sovereignty |
| **Multi-region** | 2+ read-write regions + witness + optional read-only regions | 99.999% | Global availability, disaster recovery |

### Replica Types
- **Read-write replicas**: Can vote in write quorums and serve reads. Located in read-write regions.
- **Read-only replicas**: Serve reads only. Do not vote. Placed in optional read-only regions for low-latency reads.
- **Witness replicas**: Vote in write quorums but do not store full data copies or serve reads. Used in multi-region configs.

### Compute Capacity
- Measured in **processing units (PUs)** or **nodes** (1 node = 1,000 PUs).
- Minimum: 100 PUs. Granular increments for small workloads.
- Each PU/node provides compute resources distributed across all zones in the configuration.
- Compute can be scaled up/down without downtime.
- Storage: 10 TiB per node.

### TrueTime
- A highly available, distributed clock provided to applications on all Google servers.
- Generates monotonically increasing timestamps with bounded uncertainty intervals.
- Enables Spanner to assign proper timestamps to transactions without global communication.
- Ensures **external consistency**: transactions are ordered consistent with their real-time order.

---

## Key Features

### External Consistency
- Strongest possible consistency for transaction-processing systems.
- Stricter than serializability, linearizability, and strong consistency.
- If transaction T1 commits before T2 starts, ALL observers see T1's effects before T2's.
- No anomalies from reordering: the system behaves as if transactions execute sequentially in real-time order.
- Enables strong reads across the entire database (all regions) without blocking writes.
- **Stale reads**: Read from an earlier timestamp for lower latency (similar performance to eventual consistency but with stronger guarantees -- data from a consistent snapshot).

### Multi-Version Concurrency Control (MVCC)
- Multiple immutable versions of data maintained with proper timestamps.
- Reads don't block writes; writes don't block reads.
- Snapshot reads at a specific timestamp return consistent data without locks.
- TrueTime ensures timestamp ordering matches transaction commit order.

### Interleaved Tables
- Parent-child table relationships where child rows are physically co-located with parent rows.
- Child table's primary key must start with parent's primary key columns.
- Dramatically improves performance for queries that join parent and child data.
- Supports `ON DELETE CASCADE` and `ON DELETE NO ACTION`.
- Example: `Singers` -> `Albums` -> `Songs` hierarchy.

```sql
CREATE TABLE Singers (
  SingerId INT64 NOT NULL,
  FirstName STRING(1024),
  LastName STRING(1024)
) PRIMARY KEY (SingerId);

CREATE TABLE Albums (
  SingerId INT64 NOT NULL,
  AlbumId INT64 NOT NULL,
  AlbumTitle STRING(MAX)
) PRIMARY KEY (SingerId, AlbumId),
  INTERLEAVE IN PARENT Singers ON DELETE CASCADE;
```

### Secondary Indexes
- Fully consistent (not eventually consistent like many NoSQL databases).
- Can be created at table creation time or added to existing tables (online, no downtime).
- Adding an index to an existing table triggers automatic **backfill** (background process at low priority).
- **Interleaved indexes**: Co-locate index data with a parent table for faster lookups.
- **STORING clause**: Include additional columns in the index to avoid back-joins to the base table.
- **NULL-filtered indexes**: Exclude rows with NULL values for sparse properties.
- Use `FORCE_INDEX` hint when the optimizer doesn't automatically choose the best index.

```sql
-- Regular secondary index
CREATE INDEX SingersByLastName ON Singers(LastName);

-- Interleaved index
CREATE INDEX SongsBySingerAlbumSongName 
  ON Songs(SingerId, AlbumId, SongName),
  INTERLEAVE IN Albums;

-- Index with STORING clause
CREATE INDEX AlbumsByTitle ON Albums(AlbumTitle) 
  STORING (MarketingBudget);
```

### Spanner Graph
- Graph database capabilities built into Spanner (Enterprise and Enterprise Plus editions).
- Uses **ISO GQL** (Graph Query Language) compatible interface.
- Define property graphs over existing Spanner tables using `CREATE PROPERTY GRAPH` (no data migration needed).
- **Nodes**: Mapped from table rows. Element key defaults to primary key.
- **Edges**: Directed relationships between nodes. Can interleave in parent table.
- **Properties**: Columns from input tables exposed as node/edge properties.
- **Labels**: Classify node and edge types (defaults to table name).
- Use cases: fraud detection, recommendations, social networks, supply chain, knowledge graphs.
- Graph-optimized storage and query enhancements.
- Supports interoperability between relational SQL and graph queries.
- Optimize reverse edge traversal with secondary indexes interleaved in destination node table.

### PostgreSQL Interface
- Spanner supports a PostgreSQL-compatible interface (dialect).
- Allows PostgreSQL syntax for DDL, DML, and queries.
- Applications can use standard PostgreSQL drivers and tools.
- Some limitations compared to GoogleSQL dialect (e.g., Spanner Graph does not support PostgreSQL interface).
- Useful for teams with PostgreSQL expertise or for migration scenarios.

### Additional Features
- **Full-text search**: Create search indexes for text search (Enterprise/Enterprise Plus).
- **Vector search**: KNN and ANN distance functions with vector indexes (Enterprise/Enterprise Plus).
- **Geo-partitioning**: Place data in specific regions for compliance (Enterprise Plus).
- **Tiered storage**: SSD + HDD tiers for cost optimization.
- **Throughput-optimized writes**: Increase write throughput for specific workloads.
- **Managed autoscaler**: Automatically adjust compute capacity based on utilization (Enterprise/Enterprise Plus).
- **Leader-aware routing**: Routes read-write transactions to the leader region to reduce latency.

---

## Tradeoffs

| Dimension | Advantage | Consideration |
|-----------|-----------|---------------|
| External consistency | Strongest guarantee; simplifies app development | Small write latency overhead from TrueTime coordination |
| Global distribution | Multi-region HA with 99.999% SLA | Multi-region writes have higher latency (quorum across regions) |
| Relational + scale | SQL with horizontal scaling | More expensive than NoSQL for simple key-value workloads |
| Interleaved tables | Excellent parent-child co-location | Schema must be designed upfront; changes are complex |
| Secondary indexes | Fully consistent, online creation | Backfill time depends on data size and instance load |
| PostgreSQL interface | Familiar syntax | Some Spanner features (Graph, GoogleSQL-specific) not available |
| Managed autoscaler | Automatic capacity management | May not react fast enough for sudden spikes |

---

## Pricing & Cost Optimization

### Editions

| Edition | Key Features | Availability |
|---------|-------------|--------------|
| **Standard** | Regional configs, basic features | Regional only |
| **Enterprise** | Spanner Graph, full-text search, vector search, managed autoscaler, custom read-only replicas | Regional + dual-region |
| **Enterprise Plus** | Multi-region configs, geo-partitioning, advanced compliance | All configurations |

### Pricing Components
- **Compute**: Per node-hour (or per 100 PU-hour). Price varies by edition and region.
- **Storage**: Per GB/month. SSD and HDD (tiered) priced separately.
- **Network**: Cross-region reads and multi-region replication included in multi-region pricing. Cross-region client traffic charged.
- **Backups**: Per GB/month for backup storage.

### Performance per Node (Regional)
| Metric | Value |
|--------|-------|
| Peak reads (SSD) | ~22,500 QPS per region |
| Peak writes (SSD) | ~3,500 QPS total |
| Peak writes with throughput-optimized | ~22,500 QPS total |
| Storage | 10 TiB per node |

### Cost Optimization Strategies
1. **Use processing units** for small workloads (minimum 100 PUs instead of 1 full node).
2. **Right-size compute**: Monitor CPU utilization; keep below 65% (regional) or 45% per region (multi-region).
3. **Use stale reads** (15+ seconds staleness in multi-region) to avoid routing to leader region.
4. **Use tiered storage** to store infrequently accessed data on HDD.
5. **Add indexes after data loading** (bulk load first, then create indexes for faster backfill).
6. **Use throughput-optimized writes** for batch ingestion scenarios.
7. **Use managed autoscaler** (Enterprise/Plus) to automatically scale compute up/down.
8. **Free trial**: 90-day regional instance, 10 GB storage, limited compute.

---

## Limitations & Quotas

| Resource | Limit |
|----------|-------|
| Databases per instance (>= 1 node) | 100 |
| Databases per instance (< 1 node) | 10 per 100 PUs |
| Roles per database | 100 |
| Storage per node | 10 TiB |
| Database ID length | 2-30 characters |
| Backup retention | Max 1 year |
| Concurrent backup operations per database | 1 (on-demand) |
| Concurrent restore operations per instance | 10 |
| Max transaction duration | 60 seconds (strong reads); configurable |
| Max columns per table | 1,024 |
| Max index count per database | Based on schema complexity |
| Interleaving depth | 7 levels |

---

## Security & Compliance

- **Encryption**: Data encrypted at rest (Google-managed, CMEK, or Cloud EKM). Encrypted in transit.
- **IAM**: Fine-grained database-level roles. Control access to databases, tables, and operations.
- **Fine-grained access control**: Database roles for table-level and column-level permissions.
- **VPC Service Controls**: Restrict Spanner API access within security perimeters.
- **Audit logging**: Cloud Audit Logs for admin and data access.
- **CMEK**: Customer-managed encryption keys for data at rest.
- **Assured Workloads**: Enterprise Plus supports compliance controls (FedRAMP, CJIS, IL4, ITAR) via Assured Workloads.
- **Data residency**: Instance configuration determines geographic placement.
- **Private connectivity**: Private Google Access, VPC peering.

---

## Operational Excellence & Reliability

- **SLA**: 99.999% for regional (with Enterprise), dual-region, and multi-region configurations.
- **Automatic sharding**: Spanner creates, splits, and merges data splits automatically based on load.
- **Zero-downtime maintenance**: Schema changes, node scaling, and software updates happen without downtime.
- **Online schema changes**: Add/drop tables, columns, indexes without taking the database offline.
- **Backup and restore**: Automated backup schedules, point-in-time recovery, on-demand backups.
- **Monitoring**: Cloud Monitoring, Query Insights, Query Plan Visualizer, Key Visualizer, introspection tools.
- **Leader-aware routing**: Dynamically routes transactions to reduce latency in multi-region configs.
- **Managed autoscaler**: Enterprise/Plus editions auto-adjust compute capacity.

---

## Best Practices

### Schema Design
1. **Avoid hotspots**: Do not use monotonically increasing values (timestamps, sequential IDs) as the first part of primary keys.
2. **Use UUIDs or bit-reversed sequences** for primary keys to distribute writes.
3. **Use interleaved tables** for parent-child relationships that are frequently joined.
4. **Design primary keys** for your most common access patterns.
5. **Add secondary indexes** for alternate query patterns. Use STORING clause to avoid back-joins.

### Performance
6. **Place compute near the leader region** for write-heavy workloads in multi-region configs.
7. **Use stale reads** (15+ seconds) outside the leader region for better read performance.
8. **Keep CPU utilization below 65%** (regional) or **45% per region** (multi-region).
9. **Use throughput-optimized writes** for large batch operations.
10. **Avoid large transactions**: Keep transactions short and small.

### Operations
11. **Load data before creating indexes**: Create indexes after bulk data load for faster backfill.
12. **Monitor with Key Visualizer** and Query Insights for hotspot detection and query optimization.
13. **Use the managed autoscaler** for automatic capacity management.
14. **Test schema design** with representative data before production deployment.

---

## Alternatives & Comparison

| Feature | Spanner | AlloyDB | Cloud SQL | CockroachDB | Amazon Aurora |
|---------|---------|---------|-----------|-------------|---------------|
| Distribution | Global (multi-region) | Regional (cross-region replication) | Regional (read replicas) | Global | Regional (global DB option) |
| Consistency | External consistency | Strong (regional) | Strong (regional) | Serializable | Strong (regional) |
| SQL dialect | GoogleSQL + PostgreSQL | PostgreSQL | MySQL/PostgreSQL | PostgreSQL | MySQL/PostgreSQL |
| Horizontal scaling | Yes (automatic sharding) | Read scaling only | Read replicas only | Yes | Read replicas |
| SLA | Up to 99.999% | 99.99% | 99.95-99.99% | Self-managed | 99.99% |
| Graph | Spanner Graph (GQL) | No | No | No | No |
| Vector search | Yes | Yes (ScaNN) | pgvector | No | pgvector |
| HTAP | Limited | Yes (columnar engine) | No | No | No |
| Min compute | 100 PUs | 2 vCPUs | 1 vCPU | Self-managed | 2 vCPUs |
| Pricing | Per node-hour + storage | Per vCPU-hour + storage | Per vCPU-hour + storage | Self-managed | Per ACU-hour + storage |

### When to Choose Spanner
- Need globally distributed, strongly consistent relational database.
- Mission-critical applications requiring 99.999% availability.
- Financial systems, inventory management, gaming leaderboards requiring external consistency.
- Graph workloads on relational data (Spanner Graph).
- Applications needing both SQL and horizontal write scaling.

### When NOT to Choose Spanner
- Simple, single-region relational workloads -> Choose **Cloud SQL** or **AlloyDB**.
- PostgreSQL compatibility with HTAP -> Choose **AlloyDB**.
- Massive-scale analytics -> Choose **BigQuery**.
- Low-latency key-value at extreme scale -> Choose **Bigtable**.
- Budget-constrained small applications -> Choose **Cloud SQL** or **Firestore**.

---

## Exam Tips & Pitfalls

1. **External consistency > serializability > linearizability > strong consistency**. Spanner provides external consistency by default. Know the hierarchy.
2. **TrueTime enables external consistency**. It assigns monotonically increasing timestamps to transactions, ensuring real-time ordering without global communication.
3. **Interleaved tables**: Used for parent-child co-location. Primary key of child must START with parent's primary key. Max 7 levels deep.
4. **Secondary indexes are fully consistent** (not eventually consistent). They are backfilled automatically when created on existing tables.
5. **Multi-region = higher write latency** because write quorum spans multiple regions. Place write-heavy compute in the leader region.
6. **Stale reads (15+ seconds)** in multi-region configs avoid routing to leader, improving read latency.
7. **Processing units vs. nodes**: 1 node = 1,000 PUs. Use PUs for small instances (100 PU minimum).
8. **Spanner Graph**: Available in Enterprise/Enterprise Plus. Uses GQL (not available in PostgreSQL interface). Created with `CREATE PROPERTY GRAPH` over existing tables.
9. **Hotspot prevention**: Never use monotonically increasing keys (timestamps, auto-increment). Use UUID, hash prefix, or bit-reversed sequence.
10. **CPU utilization targets**: 65% for regional, 45% per region for multi-region.
11. **Schema changes are online**: No downtime. But adding indexes to large tables can take hours (backfill at low priority).
12. **Spanner does NOT provide eventual consistency** as a default. Stale reads provide a controlled alternative with strong guarantees.
13. **PostgreSQL interface**: Useful for compatibility but does not support all Spanner features (e.g., no Spanner Graph, some GoogleSQL-specific functions).
14. **Editions matter**: Standard = regional only, basic features. Enterprise = Graph, search, vector, autoscaler. Enterprise Plus = multi-region, geo-partitioning.
15. **No serverless pricing model**: Spanner charges for provisioned compute (PUs/nodes) even when idle. Managed autoscaler helps but cannot scale to zero.

---

## References

- [Spanner Overview](https://docs.cloud.google.com/spanner/docs/overview)
- [TrueTime and External Consistency](https://docs.cloud.google.com/spanner/docs/true-time-external-consistency)
- [Instance Configurations](https://docs.cloud.google.com/spanner/docs/instance-configurations)
- [Compute Capacity, Nodes, and Processing Units](https://docs.cloud.google.com/spanner/docs/compute-capacity)
- [Schema Design Best Practices](https://docs.cloud.google.com/spanner/docs/schema-design)
- [Secondary Indexes](https://docs.cloud.google.com/spanner/docs/secondary-indexes)
- [Interleaved Tables](https://docs.cloud.google.com/spanner/docs/schema-and-data-model)
- [Spanner Graph Overview](https://docs.cloud.google.com/spanner/docs/graph/overview)
- [Spanner Graph Schema Design](https://docs.cloud.google.com/spanner/docs/graph/schema-overview)
- [Spanner Graph Queries](https://docs.cloud.google.com/spanner/docs/graph/queries-overview)
- [Spanner Graph Best Practices](https://docs.cloud.google.com/spanner/docs/graph/best-practices-designing-schema)
- [ISO Standards Compliance](https://docs.cloud.google.com/spanner/docs/graph/iso-standards)
- [Spanner Editions Overview](https://docs.cloud.google.com/spanner/docs/editions-overview)
- [Performance](https://docs.cloud.google.com/spanner/docs/performance)
- [Replication](https://docs.cloud.google.com/spanner/docs/replication)
- [Quotas and Limits](https://docs.cloud.google.com/spanner/quotas)
- [Spanner Pricing](https://cloud.google.com/spanner/pricing)
- [Free Trial Instance](https://docs.cloud.google.com/spanner/docs/free-trial-instance)
- [Migrating from DynamoDB to Spanner](https://docs.cloud.google.com/spanner/docs/migrating-dynamodb-to-cloud-spanner)
