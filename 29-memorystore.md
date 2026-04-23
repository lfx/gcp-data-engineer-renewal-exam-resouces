# 29. Memorystore

## Executive Summary

Memorystore is Google Cloud's fully managed in-memory data store service supporting **Redis** and **Memcached**. It is designed for sub-millisecond latency caching, session management, real-time analytics, and message brokering. Memorystore comes in three product variants: **Memorystore for Redis** (standalone instances), **Memorystore for Redis Cluster** (distributed Redis cluster), and **Memorystore for Memcached**. Each variant provides different scalability, HA, and feature characteristics to match various caching workloads.

---

## Architecture

### Memorystore for Redis (Standalone)

- **Basic Tier**: Single Redis node, ephemeral cache. No replication, no HA. Best for non-critical caching where data loss on restart is acceptable.
- **Standard Tier**: Primary node with a replica in a different zone. Provides automatic failover and cross-zone replication. Optional read replicas for distributed reads.
- **Maximum instance size**: 300 GB.
- **Maximum network bandwidth**: 16 Gbps.
- Supports Redis versions 5.x, 6.x, 7.x.

### Memorystore for Redis Cluster

- **Distributed architecture**: Data is sharded across multiple primary nodes. Clients connect directly to individual shard addresses (no single point of failure).
- **Node types**: From shared-core-nano (1.4 GB) to highmem-2xlarge (110 GB).
- **Shards**: 1 to 250 primary nodes per cluster.
- **Replicas**: 0 to 5 replicas per shard for HA and read scaling.
- **Horizontal scaling**: Add/remove shards (scale out/in).
- **Vertical scaling**: Change node types (scale up/down).
- **Maximum writable capacity**: Up to 27.5 TB (250 shards x 110 GB highmem-2xlarge).

### Memorystore for Memcached

- Distributed Memcached instances for simple key-value caching.
- No persistence, no replication (by design -- Memcached is an ephemeral cache).
- Supports the standard Memcached protocol.
- Good for simple caching where you do not need Redis features.

### Networking

- **VPC Peering**: Memorystore instances are provisioned within a VPC network using peering.
- **Connection Modes** (Redis standalone):
  - **Direct Peering**: Automatic VPC peering per instance. Default mode.
  - **Private Service Access**: Uses the shared private services access connection. Enables Shared VPC and centralized IP management.
- **Redis Cluster**: Uses its own networking model. Clients connect directly to shard endpoints.
- **Serverless VPC Access**: Required for App Engine and Cloud Functions to connect to Memorystore.
- All connections use **internal IP addresses only** -- no public IP option.

---

## Key Features

### High Availability

**Redis Standalone (Standard Tier)**:
- Cross-zone replication with automatic failover.
- Read replicas (up to 5) for distributed reads.

**Redis Cluster**:
- At least 1 replica per shard recommended for HA.
- Multi-zone distribution of primaries and replicas.
- **Automatic failover**: If a primary fails, a replica is promoted. Approximately seconds-level failover.
- **Impact of zone outage (multi-zone HA)**: Entire keyspace remains available for reads/writes, but read capacity is reduced.
- **Impact of zone outage (no replicas)**: Portion of keyspace in affected zone is flushed and unavailable.

### Persistence (Redis Cluster)

Two types, choose one (not both simultaneously):

| Feature | AOF Persistence | RDB Persistence |
|---------|----------------|-----------------|
| **Mechanism** | Append-only file, persists every second or every write | Periodic snapshots (hourly) |
| **Data durability** | Higher (up to every-second) | Lower (hourly snapshots) |
| **Performance impact** | Higher | Lower |
| **Best for** | Data durability priority | Performance priority |

**Recommendation**: Enable both persistence AND HA for best protection. HA handles node failures; persistence handles rare scenarios where all nodes in a shard fail.

### Caching Patterns

| Pattern | Description |
|---------|-------------|
| **Cache-aside (Lazy Loading)** | App checks cache first; on miss, reads from DB and populates cache. Most common. |
| **Write-through** | App writes to cache and DB simultaneously. Ensures cache is always current. |
| **Write-behind** | App writes to cache; cache asynchronously writes to DB. Lower latency writes. |
| **Read-through** | Cache automatically loads from DB on miss. |
| **Refresh-ahead** | Cache proactively refreshes entries before expiration. |

### Scaling

**Redis Standalone**:
- Scale instance size up/down (vertical).
- Scale read replica count (with Standard Tier read replicas enabled).
- Cannot upgrade from Basic to Standard Tier (must import/export data).

**Redis Cluster**:
- **Horizontal**: Add/remove shards.
- **Vertical**: Change node type.
- Online scaling without downtime.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Sub-millisecond latency | Data in memory -- more expensive per GB than disk storage |
| Fully managed (patching, monitoring, HA) | No public IP -- must be in same VPC or use VPC connector |
| Redis Cluster: massive scale (27.5 TB) | Redis standalone: max 300 GB |
| HA with automatic failover (Standard/Cluster) | Basic Tier: no HA, data lost on failure |
| Persistence options (Redis Cluster) | Memcached: no persistence at all |
| Compatible with OSS Redis clients | Cannot upgrade Basic to Standard Tier |
| No free tier | Requires Serverless VPC Access for serverless services |
| Direct shard connection (Cluster) avoids SPOF | Cluster requires Redis Cluster-aware client libraries |

---

## Pricing & Cost Optimization

### Pricing Model

- **Per node per hour**: Based on node type and capacity.
- **Network**: Internal VPC traffic is free. Cross-region or internet egress charged.
- **No free tier** for Memorystore.

### Node Types (Redis Cluster Examples)

| Node Type | Size | Use Case |
|-----------|------|----------|
| redis-shared-core-nano | 1.4 GB | Dev/test only (no SLA) |
| redis-standard-small | 6.5 GB | Small production workloads |
| redis-highmem-medium | 13 GB | Memory-intensive workloads |
| redis-highcpu-medium | 13 GB | CPU-intensive workloads |
| redis-standard-large | 26 GB | General purpose large |
| redis-highmem-xlarge | 58 GB | Large memory workloads |
| redis-highmem-2xlarge | 110 GB | Largest available node |

### Cost Optimization Strategies

- **Right-size instances**: Monitor memory usage and scale down if utilization is low.
- **Use shared-core-nano** for dev/test only (no SLA).
- **Set maxmemory-policy** to evict data when memory is full (e.g., `allkeys-lru`).
- **Use TTL on keys** to automatically expire stale data.
- **Scale out with smaller nodes** instead of scaling up with larger nodes -- better price-performance.
- **Consider Memcached** for simple caching if you do not need Redis features (persistence, pub/sub, data structures).
- **Avoid over-provisioning replicas** -- only use replicas for HA or read scaling when needed.
- **Keep maxmemory at 80%** of node capacity to leave room for operations like snapshotting.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Redis standalone max size | 300 GB |
| Redis standalone max read replicas | 5 |
| Redis Cluster max shards | 250 primary nodes |
| Redis Cluster max replicas per shard | 5 |
| Redis Cluster max writable capacity | 27.5 TB |
| Network | Internal (private) IP only |
| Connection mode upgrade | Cannot switch Basic to Standard |
| Redis Cluster SLA | Requires non-nano node types |
| Memcached persistence | None |
| In-transit encryption | Supported (Redis standalone and Cluster) |

---

## Security & Compliance

### Authentication

- **AUTH**: Redis AUTH command supported for password-based authentication.
- **IAM**: IAM controls who can create/manage instances (control plane). Not used for data plane authentication.
- **In-transit encryption**: TLS encryption supported for Redis standalone and Cluster.

### Network Security

- **VPC-only access**: All instances use internal IP. No public internet access.
- **VPC peering**: Isolates Memorystore traffic within your VPC.
- **Private Service Access**: For Shared VPC and centralized IP management.
- **Serverless VPC Access connector**: Required for App Engine, Cloud Functions, Cloud Run.
- **VPC Service Controls**: Supported for additional security perimeter.

### Compliance

- Memorystore instances operate within Google Cloud's compliance framework.
- CMEK support varies by product variant.
- Data is encrypted at rest by default.

---

## Operational Excellence & Reliability

### Monitoring

- **Cloud Monitoring**: Memory usage, CPU, connections, cache hit ratio, evictions, replication lag.
- **Redis INFO command**: Detailed runtime statistics.
- **Maintenance windows**: Schedule maintenance during low-traffic periods.

### Backup & Recovery

- **Redis Cluster RDB/AOF persistence**: Provides data durability across restarts.
- **Redis standalone**: Export (RDB) to GCS for backup. Import from GCS for restore.
- **No automated backup scheduling** for Redis standalone -- use manual export or scheduled jobs.

### Maintenance

- **Maintenance windows**: Configurable for all variants.
- Maintenance events may cause brief interruptions; HA instances minimize impact through failover.

---

## Best Practices

1. **Always use Standard Tier or Cluster with replicas** for production workloads.
2. **Keep maxmemory at 80%** of node capacity for operational headroom.
3. **Set appropriate eviction policies**: `allkeys-lru` is a good default for caching workloads.
4. **Use TTL on all cache keys** to prevent unbounded memory growth.
5. **Use Redis Cluster-aware client libraries** for Redis Cluster (e.g., redis-py with cluster mode, Jedis cluster, Lettuce).
6. **Enable in-transit encryption** for sensitive data.
7. **Monitor cache hit ratio** -- low hit ratio indicates ineffective caching.
8. **Use connection pooling** in your application to avoid excessive connection overhead.
9. **Co-locate Memorystore in the same region** as your application for lowest latency.
10. **Use Serverless VPC Access** connectors for Cloud Run, App Engine, and Cloud Functions.
11. **For Redis Cluster**, over-provision capacity to handle zone outages gracefully.
12. **Export Redis data regularly** to GCS for disaster recovery (standalone instances).

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Memorystore for Redis** | Managed Redis for caching, sessions, pub/sub, leaderboards, queues |
| **Memorystore for Redis Cluster** | Large-scale Redis with sharding, >300 GB, horizontal scaling |
| **Memorystore for Memcached** | Simple key-value caching without persistence needs |
| **Cloud CDN** | Edge caching for HTTP content (static files, API responses) |
| **Cloud NDB with Redis** | Built-in Redis caching for Cloud NDB (App Engine) |
| **Self-managed Redis on GCE** | Need full Redis control (modules, unsupported commands) |
| **Bigtable** | Need persistent, low-latency NoSQL with disk-based storage |

### Redis vs. Memcached on Memorystore

| Feature | Redis | Memcached |
|---------|-------|-----------|
| Data structures | Rich (strings, lists, sets, hashes, sorted sets, streams) | Simple key-value |
| Persistence | AOF/RDB (Cluster), Export (standalone) | None |
| Replication/HA | Yes | No |
| Pub/Sub | Yes | No |
| Lua scripting | Yes | No |
| Max single instance size | 300 GB (standalone), 27.5 TB (Cluster) | Varies |

---

## Exam Tips & Pitfalls

1. **No public IP**: Memorystore is VPC-only. If a question mentions connecting from outside GCP, you need VPN, Interconnect, or a proxy.
2. **Cannot upgrade Basic to Standard Tier**: You must export and import data into a new Standard instance.
3. **Memorystore for Memcached has NO persistence** -- data is lost on restart. If the question requires data durability, choose Redis.
4. **Redis Cluster requires cluster-aware clients**: Standard Redis clients will not work correctly with Redis Cluster.
5. **Serverless VPC Access connector** is required for App Engine, Cloud Functions, and Cloud Run to reach Memorystore.
6. **HA for Redis Cluster requires at least 1 replica per shard**. Without replicas, a zone failure causes partial keyspace loss.
7. **Persistence and HA complement each other**: HA handles node failures; persistence handles scenarios where all nodes in a shard fail.
8. **AOF vs. RDB**: AOF = better durability (every second), higher performance impact. RDB = hourly snapshots, lower performance impact.
9. **shared-core-nano has no SLA** -- do not use for production.
10. **Redis standalone max 300 GB** -- if the question describes a dataset larger than 300 GB, use Redis Cluster.
11. **Connection modes**: Direct Peering is the default. Private Service Access is needed for Shared VPC and centralized IP management.
12. **Cache hit ratio** is the key metric for evaluating caching effectiveness. Low hit ratio = wasted money.

---

## References

- [Memorystore for Redis Overview](https://docs.cloud.google.com/memorystore/docs/redis/redis-overview)
- [Memorystore for Redis Tiers](https://docs.cloud.google.com/memorystore/docs/redis/redis-tiers)
- [Memorystore for Redis Networking](https://docs.cloud.google.com/memorystore/docs/redis/networking)
- [Memorystore for Redis Cluster Overview](https://docs.cloud.google.com/memorystore/docs/cluster/overview)
- [Redis Cluster HA and Replicas](https://docs.cloud.google.com/memorystore/docs/cluster/ha-and-replicas)
- [Redis Cluster Persistence](https://docs.cloud.google.com/memorystore/docs/cluster/persistence-overview)
- [Redis Cluster Node Specification](https://docs.cloud.google.com/memorystore/docs/cluster/cluster-node-specification)
- [Redis Cluster Scaling](https://docs.cloud.google.com/memorystore/docs/cluster/about-scaling-instance-capacity)
- [Memorystore Pricing](https://cloud.google.com/memorystore/pricing)
- [Memorystore for Redis Quotas](https://docs.cloud.google.com/memorystore/docs/redis/quotas)
- [Memorystore for Redis Cluster Best Practices](https://docs.cloud.google.com/memorystore/docs/cluster/general-best-practices)
