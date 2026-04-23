# 28. Firestore

## Executive Summary

Firestore is Google Cloud's fully managed, serverless, NoSQL document database designed for automatic scaling, high performance, and ease of application development. It offers two modes: **Native mode** (full-featured with real-time listeners, mobile/web client libraries, and offline support) and **Datastore mode** (optimized for server-side workloads with Datastore API compatibility). Firestore provides strong consistency, ACID transactions, composite indexes, TTL (time-to-live), and security rules. It is available in **Standard** and **Enterprise** editions.

---

## Architecture

### Data Model

- **Documents**: JSON-like records containing fields with values (strings, numbers, booleans, timestamps, arrays, maps, references, geopoints).
- **Collections**: Groups of documents. Every document must belong to a collection.
- **Subcollections**: Collections nested within documents, enabling hierarchical data organization.
- **Maximum document size**: 1 MiB (1,048,576 bytes).
- **Maximum nesting depth**: 20 levels for nested entity values.

### Native Mode vs. Datastore Mode

| Feature | Native Mode | Datastore Mode |
|---------|-------------|----------------|
| **Data model** | Documents and collections | Entities organized into kinds and entity groups |
| **Consistency** | Strongly consistent everywhere | Strongly consistent (improved over legacy Datastore) |
| **Real-time updates** | Yes (listeners) | No |
| **Mobile/Web client libraries** | Yes (Android, iOS, Web, Unity, C++) | No |
| **Offline data persistence** | Yes | No |
| **Security Rules** | Yes (Firestore Security Rules) | No (IAM only) |
| **API** | Firestore v1 API | Datastore v1 API |
| **Console viewer** | Firestore Viewer + Firebase Console | Datastore Viewer |
| **Namespaces** | Not supported | Supported |
| **App Engine integration** | Limited | Full support (legacy runtimes) |

**Recommendation**: Use **Native mode** for all new applications. Use **Datastore mode** only if you have existing applications dependent on the Datastore API.

### Storage Layer

- Both modes share the **same underlying storage layer** with identical availability, consistency, and scaling capabilities.
- Firestore in Datastore mode removes legacy Datastore limitations:
  - All queries are strongly consistent (unless explicitly requesting eventual consistency).
  - Transactions no longer limited to 25 entity groups.
  - Writes to an entity group no longer limited to 1 per second.

### Multi-Database Support

- A single project can have **both Native mode and Datastore mode databases**, but each database is a single type.
- Maximum of **100 databases per project**.
- Free tier applies to only one database per project.

---

## Key Features

### Real-Time Listeners (Native Mode)

- Clients can **listen to documents or queries** and receive real-time notifications when data changes.
- Powered by a strongly consistent storage layer.
- Ideal for chat apps, collaborative editing, live dashboards, gaming leaderboards.

### Composite Indexes

- Required for queries with **multiple fields** or **range/inequality filters** on different fields.
- Automatically created for single-field queries.
- Custom composite indexes defined in `firestore.indexes.json` or via console.
- **Maximum 200 composite indexes** (without billing); **1000 with billing enabled**.

### Transactions & Batched Writes

- **Transactions**: Atomic read-modify-write operations. Reads must come before writes.
- **Batched writes**: Atomic write-only operations (set, update, delete) on up to 500 documents.
- **Maximum transaction size**: 10 MiB.
- **Transaction lock deadline**: 20 seconds.
- **Transaction timeout**: 270 seconds total, 60-second idle expiration.
- Failed transactions are automatically rolled back.

### Time-to-Live (TTL)

- Automatically deletes expired documents based on a timestamp field.
- Data is typically deleted within **24 hours** of the expiration time (not instantaneous).
- **One TTL index per collection**, maximum **500 TTL indexes** per database (Native mode) or **1000 TTL policies** (Datastore mode).
- TTL deletes are treated with lower priority to minimize impact on other operations.
- Cloud Firestore honors the latest TTL field value -- updating the field extends the document's life.

### Security Rules (Native Mode)

- Declarative rules controlling read/write access based on authentication, document data, and request context.
- Supports `get()`, `exists()`, and `getAfter()` for cross-document validation.
- **Limits**: 10 document access calls per single request; 20 for batched writes/transactions.
- Maximum ruleset size: 256 KB source, 250 KB compiled.

### Editions

| Feature | Standard | Enterprise |
|---------|----------|-----------|
| Pricing model | Per document read/write/delete | Per read/write unit |
| Real-time update pricing | Document reads | Dedicated real-time update units |
| Free tier writes | 20,000/day | 40,000/day |
| PITR | Not available | Available |
| Backups | Available | Available |

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Serverless, zero ops, auto-scaling | Not suitable for complex joins or relational queries |
| Strong consistency across all queries | Max document size 1 MiB |
| Real-time listeners (Native mode) | TTL deletion not instantaneous (up to 24 hours) |
| Offline support for mobile/web | Composite index limits |
| ACID transactions | Transactions limited to 10 MiB |
| Automatic scaling to zero | Can be expensive at very high throughput |
| Multiple databases per project | Cannot change mode after database creation |
| MongoDB API compatibility (new) | No SQL interface (use Datastore mode SQL-like GQL) |

---

## Pricing & Cost Optimization

### Pricing Components

1. **Document operations**: Reads, writes, deletes charged per operation.
2. **Index entry reads**: Charged per 1,000 entries for complex queries (queries with >1 range field).
3. **Storage**: Per GiB stored (includes document data, indexes, and metadata overhead).
4. **Network egress**: Charged per GiB for data leaving GCP.
5. **TTL deletes**: Charged as managed delete units.
6. **PITR/Backup storage**: Additional charges for point-in-time recovery data and backups.

### Free Tier

| Resource | Free Quota |
|----------|-----------|
| Storage | 1 GiB |
| Document reads | 50,000/day |
| Document writes | 20,000/day |
| Document deletes | 20,000/day |
| Egress | 10 GiB/month |

### Cost Optimization Strategies

- **Design efficient queries**: Minimize the number of documents read. Use specific queries instead of broad collection reads.
- **Use cursors/pagination** instead of large offsets.
- **Batch writes** to reduce per-write overhead.
- **Use TTL** to automatically clean up expired data and reduce storage costs.
- **Denormalize data** to reduce the number of reads (read one document instead of joining multiple).
- **Use aggregate queries** (count, sum, avg) instead of reading all documents to compute values.
- **Index management**: Remove unused indexes to save storage costs.
- **Choose the right edition**: Enterprise for advanced features; Standard for simpler use cases.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Maximum document size | 1 MiB (1,048,572 bytes) |
| Maximum databases per project | 100 |
| Maximum composite indexes (with billing) | 1,000 |
| Maximum TTL indexes | 500 (Native), 1,000 (Datastore) |
| Maximum transaction size | 10 MiB |
| Maximum entity key size | 6 KiB (Datastore mode) |
| Maximum indexed string property | 1,500 bytes UTF-8 |
| Maximum unindexed property size | ~1 MiB |
| Maximum composite index entry sum per entity | 2 MiB |
| Maximum indexed properties + index entries per entity | 20,000 |
| Maximum nested depth | 20 levels |
| Maximum export/import per minute | 20 |
| Maximum concurrent exports/imports | 50 |
| Maximum security rules document access calls | 10/request, 20/batch |
| Maximum property transformations per entity per commit | 500 |

### Write Rate Considerations

- Single document: Maximum 1 write per second (sustained).
- Collection/collection group: Virtually unlimited (writes distributed across keys).
- Design document IDs to avoid hotspots (no monotonically increasing IDs).

---

## Security & Compliance

### Authentication & Authorization

- **IAM**: Controls access at the database and project level (both modes).
- **Firestore Security Rules** (Native mode): Fine-grained, request-level access control for mobile/web clients.
- **Firebase Authentication**: Integrates with Security Rules for user-based access.

### Encryption

- Data encrypted at rest by default with Google-managed keys.
- **CMEK** support available (requires allowlist for Datastore mode).

### Compliance

- Firestore SLA covers both modes.
- SOC 1/2/3, ISO 27001, HIPAA eligible.
- Data residency: Choose from multiple regional and multi-regional locations.

---

## Operational Excellence & Reliability

### Backups & Recovery

- **Scheduled backups**: Configurable backup schedules.
- **Point-in-Time Recovery (PITR)**: Enterprise edition. Restore to any point within the retention window.
- **Export/Import**: Export data to GCS for cross-project migration or long-term archival.
- **Clone operations**: Create database copies for testing.

### Monitoring

- **Cloud Monitoring**: Read/write operations, storage, active connections, document count.
- **Firebase Console Usage tab**: Visual dashboard of daily operations.
- **Cloud Audit Logs**: Admin and data access logging.

### Scaling

- **Automatic**: Firestore scales horizontally with no configuration. Handles millions of concurrent connections.
- **500/50/5 rule**: Ramp up traffic gradually -- start at 500 ops/sec, increase by 50% every 5 minutes.

---

## Best Practices

1. **Use Native mode** for all new applications unless you have an existing Datastore dependency.
2. **Design document IDs** to avoid sequential patterns (no timestamps or auto-increment as IDs).
3. **Keep documents small** -- denormalize and distribute data across documents/subcollections.
4. **Use composite indexes judiciously** -- each index consumes storage and increases write costs.
5. **Enable TTL** for ephemeral data (sessions, caches, logs) to reduce storage costs.
6. **Use batched writes** for bulk operations (up to 500 documents per batch).
7. **Implement pagination with cursors** instead of offset-based pagination.
8. **Use aggregate queries** (count, sum, avg) instead of fetching all documents.
9. **Use Security Rules** for mobile/web clients -- never rely solely on client-side validation.
10. **Monitor the 500/50/5 ramp-up rule** for new collections to avoid throttling.
11. **Export data regularly** to GCS for backup and analytics.
12. **Use multiple databases** to isolate workloads (e.g., production vs. staging).

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Firestore (Native)** | Serverless NoSQL with real-time sync, mobile/web apps |
| **Firestore (Datastore)** | Server-side NoSQL with Datastore API compatibility |
| **Bigtable** | High-throughput, wide-column NoSQL for IoT, time-series, analytics (>1 TB) |
| **MongoDB Atlas** | Need MongoDB compatibility (though Firestore now offers MongoDB API compatibility) |
| **Cloud SQL** | Need relational model, ACID transactions with SQL, complex joins |
| **Spanner** | Global distribution, relational + horizontal scaling |
| **Firebase Realtime Database** | Legacy Firebase real-time database (Firestore is the successor) |

### Firestore vs. Bigtable

- Firestore: Document model, rich queries, real-time, serverless, mobile/web SDKs.
- Bigtable: Wide-column, single-row-key-based access, higher throughput, lower latency at scale, no real-time listeners.
- Bigtable is better for >1 TB time-series, IoT, or analytics data.

### Firestore vs. Firebase Realtime Database

- Firestore: Stronger queries, better scaling, offline support, more data types.
- Realtime DB: Simpler pricing, better for very simple key-value lookups.

---

## Exam Tips & Pitfalls

1. **Native mode vs. Datastore mode is a one-time choice per database** (but you can have both modes in the same project as separate databases).
2. **Datastore mode now has strong consistency** -- this is different from legacy Datastore which had eventual consistency for non-ancestor queries.
3. **TTL deletes are NOT immediate** -- up to 24 hours. If a question requires immediate deletion, use client-side delete.
4. **1 write per second per document** -- if a question describes high write rates to a single document, it will cause contention.
5. **Security Rules** are only available in Native mode. Datastore mode uses IAM only.
6. **Real-time listeners** are only available in Native mode.
7. **Offline persistence** is only available in Native mode mobile/web client libraries.
8. **Transaction reads must come before writes** -- transactions fail if you read after writing.
9. **Maximum document size is 1 MiB** -- if a question involves large documents, consider splitting data into subcollections.
10. **Index writes increase cost** -- each indexed field adds a write. Use `ExcludeFromIndexes` for fields you never query on.
11. **Firestore charges for index entry reads** on complex queries (multiple range/inequality fields).
12. **Free tier is per-project, one database only**.
13. **For App Engine workloads**, Datastore mode is recommended. For new mobile/web apps, Native mode.
14. **MongoDB API compatibility** is a new feature -- Firestore can now accept MongoDB protocol connections.

---

## References

- [Firestore Documentation](https://docs.cloud.google.com/firestore/native/docs)
- [Native Mode vs. Datastore Mode](https://docs.cloud.google.com/datastore/docs/firestore-or-datastore)
- [Firestore Pricing](https://docs.cloud.google.com/firestore/pricing)
- [Firestore Quotas and Limits](https://docs.cloud.google.com/firestore/quotas)
- [Firestore Transactions](https://docs.cloud.google.com/firestore/native/docs/manage-data/transactions)
- [Firestore TTL](https://firebase.google.com/docs/firestore/enterprise/ttl)
- [Firestore Security Rules](https://docs.cloud.google.com/firestore/native/docs/security/get-started)
- [Firestore Best Practices](https://docs.cloud.google.com/datastore/docs/best-practices)
- [Firestore Enterprise Pricing](https://cloud.google.com/firestore/enterprise/pricing)
- [Firestore in Datastore Mode Limits](https://docs.cloud.google.com/datastore/docs/concepts/limits)
- [Firestore MongoDB Compatibility](https://docs.cloud.google.com/firestore/mongodb-compatibility/docs)
