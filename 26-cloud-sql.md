# 26. Cloud SQL

## Executive Summary

Cloud SQL is Google Cloud's fully managed relational database service supporting **MySQL**, **PostgreSQL**, and **SQL Server**. It automates provisioning, patching, backups, and replication while providing high availability, read replicas, and secure connectivity options. Cloud SQL comes in two editions: **Enterprise** (standard) and **Enterprise Plus** (premium performance, availability, and observability). It is the go-to choice for lift-and-shift migrations of traditional RDBMS workloads to GCP and for applications that require ACID transactions, relational schemas, and SQL compatibility.

---

## Architecture

### Core Components

- **Primary Instance**: The main read/write database instance running in a single zone.
- **Standby Instance (HA)**: A synchronous replica in a different zone within the same region, used for automatic failover.
- **Read Replicas**: Asynchronous replicas that serve read traffic, can be in-region, cross-region, or cascading.
- **Cloud SQL Auth Proxy**: A client-side proxy that provides secure, authenticated, and encrypted connections to Cloud SQL instances.

### High Availability (HA) Configuration

- HA instances are also called **regional instances** -- they have a primary zone and a secondary zone within the same region.
- Uses **synchronous replication** to regional persistent disk: all writes are committed to both zones before being acknowledged.
- **Failover** is automatic. When the primary becomes unresponsive (heartbeat failure), the standby becomes the new primary. Typical failover time is approximately **60 seconds**.
- After failover, the original primary is destroyed and recreated as the new standby.
- **Failback** can be triggered manually to return the primary to the original zone.
- Automated backups and PITR must be enabled for HA instances.

### Read Replicas

- **Up to 10 read replicas** per primary (MySQL/PostgreSQL); up to 8 for SQL Server.
- **Cascading replicas**: up to 4 levels deep (including the primary).
- **Cross-region read replicas**: supported for disaster recovery and bringing reads closer to users.
- Replicas cannot be backed up independently; backups are on the primary only.
- **DR replicas**: can be promoted to primary during a disaster (advanced DR in Enterprise Plus).
- Replicas share maintenance windows with the primary; replicas are updated first, then the primary.
- No built-in load balancing between replicas -- you implement this yourself (e.g., connection pooling).

### Connectivity Options

| Method | Best For | Key Characteristics |
|--------|----------|---------------------|
| **Cloud SQL Auth Proxy** | Public IP connections | Automatic TLS 1.3 encryption, IAM-based auth, no authorized networks needed |
| **Cloud SQL Language Connectors** | Java, Python, Go, Node.js apps | Same benefits as Auth Proxy, embedded in application |
| **Direct Connection (Private IP)** | Low-latency internal access | Uses VPC peering, lowest latency, manage SSL/TLS yourself |
| **Direct Connection (Public IP)** | External clients | Requires authorized networks and SSL certificates |
| **Private Service Connect** | Advanced networking | Endpoint-based, no VPC peering required |

**Recommendation**: Use Private IP with direct connection for internal workloads. Use Cloud SQL Auth Proxy or Language Connectors for public IP connections.

### Editions

| Feature | Enterprise | Enterprise Plus |
|---------|-----------|-----------------|
| SLA | 99.95% (excludes maintenance) | 99.99% (includes maintenance) |
| Maintenance downtime | < 60 seconds | < 1 second (near-zero) |
| Data Cache | No | Yes (local SSD, up to 4x read improvement) |
| Machine Series | Shared core, Dedicated core, N4 | N2, C4A |
| Max vCPUs | 96 | 128 |
| Query Insights retention | 7 days | 30 days |
| Advanced DR | No | Yes |
| Managed Connection Pooling | No | Yes |
| AI-assisted troubleshooting | No | Yes |
| Index Advisor | No | Yes |

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Fully managed (patching, backups, HA) | No superuser/SUPER privileges |
| Supports 3 major RDBMS engines | Max storage ~64 TB (engine-dependent) |
| Easy HA with synchronous replication | HA doubles the cost |
| Cloud SQL Auth Proxy simplifies security | Higher latency than self-managed on Compute Engine |
| Enterprise Plus near-zero downtime maintenance | Enterprise Plus costs more |
| Cross-region replicas for DR | No multi-master / active-active writes |
| IAM database authentication (MySQL, PostgreSQL) | SQL Server does not support IAM DB auth |
| PITR for all engines | PITR log retention: 7 days (Enterprise), 35 days (Enterprise Plus) |

---

## Pricing & Cost Optimization

### Pricing Components

1. **Instance (vCPU + Memory)**: Charged per second (minimum 1 minute). Pricing varies by edition, machine series, and region.
2. **Storage**: SSD or HDD (Enterprise), Performance PD-SSD (Enterprise Plus N2), Hyperdisk Balanced (N4). Charged per GB/month.
3. **Network Egress**: Cross-region replication, internet egress.
4. **HA**: Doubles CPU, RAM, and storage costs.
5. **Backups**: Charged per GB stored.
6. **IP Address**: Static IP charges if not attached.

### Cost Optimization Strategies

- **Right-size instances**: Use Query Insights to identify over-provisioned instances.
- **Use shared-core instances** (db-f1-micro, db-g1-small) for dev/test.
- **Stop instances** when not in use (dev/test environments).
- **Use committed use discounts** (CUDs) for predictable workloads.
- **Enable automatic storage increase** but set a cap to prevent runaway costs.
- **Use read replicas** for read-heavy workloads instead of scaling up the primary.
- **Choose HDD** for non-performance-sensitive workloads.
- **Consider Autoclass or lifecycle policies** if Cloud SQL exports data to GCS for archival.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Max storage per instance | Up to 64 TB (varies by engine and machine type) |
| Max read replicas (MySQL/PostgreSQL) | 10 per primary |
| Max read replicas (SQL Server) | 8 per primary |
| Cascading replica depth | 4 levels (including primary) |
| Max concurrent connections | Depends on instance size and engine |
| Max databases per instance | Engine-dependent (e.g., 4096 for MySQL) |
| No superuser privileges | SUPER, FILE, SHUTDOWN not available |
| Backup retention | Configurable, up to 365 days for automated backups |
| Maintenance window | Can defer up to 90 days; deny maintenance period available |
| No cross-region HA | HA is intra-region only; use cross-region replicas for DR |

---

## Security & Compliance

### Authentication & Authorization

- **IAM database authentication**: Available for MySQL and PostgreSQL. Users authenticate with OAuth 2.0 tokens instead of passwords.
- **Cloud SQL Auth Proxy**: Provides IAM-based connection authorization and automatic TLS encryption.
- **Cloud SQL Language Connectors**: Embedded libraries for Java, Python, Go, Node.js with same security benefits.
- **Built-in database auth**: Standard username/password authentication.

### Encryption

- **Data at rest**: Encrypted by default with Google-managed keys. Supports **CMEK** (Customer-Managed Encryption Keys) and **Cloud EKM** (External Key Manager).
- **Data in transit**: TLS 1.3 via Auth Proxy or configured SSL certificates. Enforcing SSL is recommended.

### Network Security

- **Private IP**: Uses VPC peering for private, internal-only access.
- **Private Service Connect**: Endpoint-based connectivity without VPC peering.
- **VPC Service Controls**: Prevents data exfiltration.
- **Authorized Networks**: Whitelist IP ranges for public IP access.
- **Connection Organization Policies**: Restrict connection types at the org level.

### Compliance

- Cloud SQL is covered by SOC 1/2/3, ISO 27001, HIPAA, PCI DSS, FedRAMP.
- **Access Transparency** and **Key Access Justifications** supported.
- **Audit logging**: Cloud Audit Logs for admin and data access.

---

## Operational Excellence & Reliability

### Backups

- **Automated backups**: Configurable schedule, retention up to 365 days.
- **On-demand backups**: Manual backups that persist until deleted.
- **Point-in-time recovery (PITR)**: Restore to any second within the log retention window (7 or 35 days).
- Backups are stored in the same region as the instance (multi-region backup location configurable).

### Maintenance

- **Maintenance windows**: Specify day and hour for updates.
- **Deny maintenance periods**: Block maintenance for up to 90 days.
- **Self-service maintenance**: Trigger maintenance at your convenience.
- **Enterprise Plus**: Near-zero downtime maintenance (< 1 second).

### Monitoring & Observability

- **Query Insights**: Identify slow queries, analyze query plans, filter by database/user/tag.
- **Enterprise Plus Query Insights**: Wait event analysis, index advisor, AI-assisted troubleshooting, 30-day retention.
- **Cloud Monitoring**: CPU, memory, storage, connections, replication lag metrics.
- **Cloud Logging**: Database logs exported to Cloud Logging.

### Disaster Recovery

- Cross-region read replicas for DR.
- **Enterprise Plus Advanced DR**: Designated DR replicas, switchover with zero data loss, DR drills.
- Clone instances for testing without impacting production.

---

## Best Practices

1. **Always enable HA** for production workloads.
2. **Use Private IP** for internal applications to reduce latency and attack surface.
3. **Use Cloud SQL Auth Proxy** for any public IP connections.
4. **Enable automated backups and PITR** -- these are required for HA anyway.
5. **Set maintenance windows** during low-traffic periods.
6. **Use read replicas** to offload analytics and reporting queries.
7. **Monitor replication lag** on read replicas.
8. **Right-size instances** using Query Insights and Cloud Monitoring data.
9. **Enable IAM database authentication** for PostgreSQL/MySQL to integrate with GCP IAM.
10. **Use connection pooling** (e.g., PgBouncer, ProxySQL, or Enterprise Plus Managed Connection Pooling) to manage connection limits.
11. **Test failover regularly** by manually initiating failover.
12. **Use CMEK** if your compliance requirements mandate customer-controlled encryption keys.

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Cloud SQL** | Managed MySQL/PostgreSQL/SQL Server with HA, backups, and easy migration |
| **AlloyDB** | PostgreSQL-compatible, need highest performance (4x faster than standard PostgreSQL for transactional, 100x for analytical) |
| **Cloud Spanner** | Global distribution, horizontal scaling, 99.999% SLA, unlimited scale |
| **Bare Metal Solution** | Need Oracle or specialized RDBMS on dedicated hardware |
| **Self-managed on Compute Engine** | Need SUPER privileges, unsupported extensions, or full OS control |
| **Firestore / Bigtable** | NoSQL workloads, not relational |

### Cloud SQL vs. AlloyDB

- AlloyDB offers better performance for PostgreSQL workloads but costs more.
- AlloyDB provides columnar engine for analytical queries.
- Cloud SQL supports MySQL and SQL Server; AlloyDB is PostgreSQL-only.

### Cloud SQL vs. Cloud Spanner

- Cloud Spanner offers global consistency and horizontal scaling but at higher cost.
- Cloud SQL is better for traditional RDBMS lift-and-shift.
- Spanner uses GoogleSQL or PostgreSQL interface but is not a drop-in replacement.

---

## Exam Tips & Pitfalls

1. **HA costs 2x**: Know that an HA-configured instance costs double (CPU + RAM + storage).
2. **HA is intra-region only**: Cloud SQL HA uses synchronous replication within a region. For cross-region DR, use cross-region read replicas.
3. **Read replicas cannot serve as failover targets** unless they are specifically configured as DR replicas (Enterprise Plus).
4. **Cloud SQL Auth Proxy does NOT create a new network path** -- it uses existing IP connectivity (public or private).
5. **Failover takes ~60 seconds** for Enterprise edition; Enterprise Plus provides near-zero downtime.
6. **No SUPER privileges**: If a question mentions needing SUPER or full OS access, Cloud SQL is NOT the answer.
7. **Maintenance order**: Read replicas are updated FIRST, then the primary. This minimizes read disruption.
8. **IAM DB auth is NOT available for SQL Server**.
9. **Cannot stop a read replica** -- you can restart, delete, or disable replication, but not stop it.
10. **Before deleting a primary**, you must first promote or delete all read replicas.
11. **Before restoring from backup**, you must promote or delete all read replicas.
12. **Private IP uses VPC peering**; once assigned, Private IP cannot be removed.
13. **PITR requires binary logging (MySQL) or WAL (PostgreSQL)** to be enabled.
14. **Shared-core instances (f1-micro, g1-small) do NOT qualify for the SLA**.

---

## References

- [Cloud SQL Feature Support](https://docs.cloud.google.com/sql/docs/feature_support)
- [Cloud SQL High Availability](https://docs.cloud.google.com/sql/docs/mysql/high-availability)
- [Cloud SQL Read Replicas](https://docs.cloud.google.com/sql/docs/mysql/replication)
- [Cloud SQL Auth Proxy](https://docs.cloud.google.com/sql/docs/mysql/sql-proxy)
- [Cloud SQL Connection Options](https://docs.cloud.google.com/sql/docs/mysql/connection-options)
- [Cloud SQL Editions](https://docs.cloud.google.com/sql/docs/mysql/editions-intro)
- [Cloud SQL Machine Series](https://docs.cloud.google.com/sql/docs/mysql/machine-series-overview)
- [Cloud SQL Pricing](https://cloud.google.com/sql/pricing)
- [Cloud SQL IAM Database Authentication](https://docs.cloud.google.com/sql/docs/postgres/authentication)
- [Cloud SQL Backups](https://docs.cloud.google.com/sql/docs/mysql/backup-recovery/backups)
- [Cloud SQL Maintenance](https://docs.cloud.google.com/sql/docs/mysql/maintenance)
- [Cloud SQL Query Insights](https://docs.cloud.google.com/sql/docs/mysql/using-query-insights)
- [Cloud SQL Private IP](https://docs.cloud.google.com/sql/docs/mysql/configure-private-ip)
- [Cloud SQL Private Service Connect](https://docs.cloud.google.com/sql/docs/mysql/about-private-service-connect)
