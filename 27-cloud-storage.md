# 27. Cloud Storage (GCS)

## Executive Summary

Google Cloud Storage (GCS) is a globally available, highly durable (99.999999999% -- eleven 9s) object storage service. It provides unlimited storage with no minimum object size, supports multiple storage classes for cost optimization, and offers features like lifecycle management, versioning, retention policies, signed URLs, and transfer services. GCS serves as the foundational storage layer for data lakes, backups, static website hosting, ML training data, and virtually any unstructured data workload on GCP.

---

## Architecture

### Core Concepts

- **Buckets**: Top-level containers for objects. Each bucket has a globally unique name, a location (region, dual-region, multi-region, or zone), a default storage class, and access control settings.
- **Objects**: Individual files stored in buckets, identified by name (key) within the flat namespace. Each object has metadata, a generation number, and a metageneration number.
- **Flat Namespace**: GCS does not have true directories; the "/" in object names is a naming convention. Managed Folders provide folder-level IAM.

### Storage Classes

| Storage Class | API Name | Min Storage Duration | Retrieval Fees | Use Case |
|---------------|----------|---------------------|----------------|----------|
| **Rapid** | RAPID | None | None | AI/ML, analytics (zonal buckets only) |
| **Standard** | STANDARD | None | None | Frequently accessed ("hot") data |
| **Nearline** | NEARLINE | 30 days | Yes | Accessed ~once/month |
| **Coldline** | COLDLINE | 90 days | Yes | Accessed ~once/quarter |
| **Archive** | ARCHIVE | 365 days | Yes | Accessed <once/year, compliance archives |

**Key properties shared by all classes:**
- 99.999999999% (eleven 9s) annual durability.
- Low latency (milliseconds) -- even Archive class has no offline retrieval delay.
- Same APIs, tools, and security model across all classes.

### Availability SLAs

| Location Type | Standard | Nearline/Coldline/Archive |
|---------------|----------|--------------------------|
| Multi-region | 99.95% | 99.9% |
| Dual-region | 99.95% | 99.9% |
| Region | 99.9% | 99.0% |

### Autoclass

- Automatically transitions objects between storage classes based on access patterns.
- Eliminates manual lifecycle management for cost optimization.
- Objects start as Standard and move to cooler classes when not accessed; moves back to warmer classes when accessed again.
- Cannot use SetStorageClass lifecycle rules when Autoclass is enabled.

---

## Key Features

### Object Lifecycle Management

- **Rules** define automatic actions (Delete, SetStorageClass, AbortIncompleteMultipartUpload) based on conditions (age, storage class, creation date, etc.).
- **SetStorageClass transitions** follow a one-way hierarchy: Standard -> Nearline -> Coldline -> Archive.
- Lifecycle rules are evaluated daily (not real-time).
- Lifecycle Delete respects retention policies and object holds -- it will not delete objects until retention is satisfied.

### Object Versioning

- When enabled, replacing or deleting a live object creates a **noncurrent version**.
- Noncurrent versions are identified by generation number.
- Deleting a noncurrent version makes it soft-deleted (retained for soft-delete retention period, default 7 days).
- Versioning + lifecycle rules = powerful protection (e.g., delete noncurrent versions after N days).
- **Important**: After changing versioning config, wait 30 seconds before deleting/replacing objects.

### Retention Policies & Object Lock

- **Bucket-level retention policy**: Prevents deletion/replacement of objects until they reach a minimum age.
- **Locked retention policy**: Once locked, the retention period CANNOT be reduced or removed (compliance use case).
- **Object-level retention**: Individual objects can have their own retention configuration.
- **Object holds**: Temporary holds and event-based holds prevent deletion regardless of retention.
- An object can be subject to BOTH bucket-level and object-level retention -- both must be satisfied.

### Signed URLs

- Provide **time-limited access** to specific objects without requiring GCP credentials.
- Generated using a service account key or HMAC key.
- Support GET (download), PUT (upload), and other HTTP methods.
- **Maximum expiration**: 7 days (604,800 seconds) for V4 signing.
- Use `gcloud storage sign-url` or client libraries to create them.
- The service account needs `iam.serviceAccounts.signBlob` permission (Service Account Token Creator role).
- Signed URLs work with XML API endpoints only.

### Transfer Service

- **Storage Transfer Service**: For large-scale data movement from AWS S3, Azure Blob, other cloud providers, HTTP sources, or between GCS buckets.
- **Transfer Appliance**: Physical appliance for offline/bulk data transfer (petabyte-scale).
- **gcloud storage / gsutil**: CLI tools for smaller transfers, supports parallel uploads.
- **Max concurrent transfer operations**: 200 per project.
- Supports manifest-based transfers, bandwidth management, metadata preservation.

### Soft Delete

- Enabled by default with a 7-day retention period.
- Soft-deleted objects can be restored within the retention window.
- Provides protection against accidental deletion.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Eleven 9s durability | Object storage, not file system (no append, no partial update) |
| Unlimited storage, no minimum object size | Eventual consistency for some operations (listing after delete) |
| Low latency even for Archive class | Minimum storage duration charges for Nearline/Coldline/Archive |
| Global accessibility | Egress costs can be significant for large data transfers |
| Rich lifecycle management | Lifecycle rules evaluated daily, not in real-time |
| Autoclass simplifies cost management | Autoclass not compatible with SetStorageClass lifecycle rules |
| Strong consistency for object read-after-write | No native POSIX file system semantics (use Cloud Storage FUSE for that) |

---

## Pricing & Cost Optimization

### Pricing Components

1. **Storage**: Per GB/month, varies by class and location. Standard > Nearline > Coldline > Archive for storage cost; inverse for access cost.
2. **Operations**: Per 10,000 operations (Class A: mutations/writes, Class B: reads/metadata).
3. **Retrieval**: Per GB for Nearline, Coldline, Archive.
4. **Network Egress**: Free within same region to GCP services; charged for internet and cross-region.
5. **Early deletion**: If objects are deleted before min storage duration, you pay the remainder.
6. **Replication**: Turbo replication for dual-regions has additional cost.

### Cost Optimization Strategies

- **Use Autoclass** to automatically optimize storage class based on access patterns.
- **Lifecycle rules** to transition to cheaper classes and delete old data.
- **Choose appropriate location type**: Regional is cheapest; multi-region for global access.
- **Avoid early deletion** by understanding minimum storage durations.
- **Compress data** before storing to reduce storage and egress costs.
- **Use Requester Pays** for shared datasets to shift egress costs.
- **Monitor with Cloud Monitoring** and set budget alerts.
- **Use Storage Insights** inventory reports to understand data distribution.

---

## Limitations & Quotas

| Limit | Value |
|-------|-------|
| Maximum object size | 5 TiB |
| Maximum bucket name length | 63 characters (222 with dots) |
| Maximum object name length | 1024 bytes (UTF-8) |
| Buckets per project | Soft limit, can be increased |
| Object listing glob pattern size | 1024 bytes |
| Resumable upload session duration | 7 days |
| XML API multipart upload parts | 10,000 parts, each 5 MiB-5 GiB |
| HMAC keys per service account | 10 |
| Managed folders nesting | 15 levels |
| Signed URL max expiration (V4) | 7 days |
| Bandwidth per region (Google egress) | 200 Gbps default quota |
| Batch request size | < 10 MiB, max 100 calls |
| Inventory report configs per bucket | 100 |

---

## Security & Compliance

### Access Control

- **Uniform bucket-level access**: Recommended. All access controlled by IAM only (no ACLs).
- **Fine-grained (ACLs)**: Legacy. Per-object ACLs alongside IAM.
- **Managed Folders**: Folder-level IAM within a bucket.
- **Signed URLs / Signed Policy Documents**: Temporary, scoped access without requiring GCP identity.

### Encryption

- **Default**: Google-managed encryption keys (automatic, no config needed).
- **CMEK**: Customer-Managed Encryption Keys via Cloud KMS.
- **CSEK**: Customer-Supplied Encryption Keys (you provide the key per request).
- **Client-side encryption**: Encrypt before uploading.

### Compliance & Data Protection

- **Bucket Lock** (locked retention policy): For regulatory compliance (SEC 17a-4, CFTC, FINRA).
- **Object holds**: Temporary and event-based holds for litigation holds.
- **VPC Service Controls**: Define security perimeters to prevent data exfiltration.
- **Organization Policy constraints**: Enforce retention policies, restrict public access.
- **Detailed audit logging mode**: Enhanced logging for compliance.
- **Soft delete**: Protection against accidental deletion.

---

## Operational Excellence & Reliability

### Durability & Availability

- **Eleven 9s durability** across all storage classes and locations.
- **Geo-redundancy**: Multi-region and dual-region buckets replicate across geographically separate data centers.
- **Turbo replication**: RPO of 15 minutes for dual-region buckets (additional cost).

### Monitoring

- **Cloud Monitoring**: Request counts, latency, bandwidth, storage usage.
- **Cloud Audit Logs**: Admin activity and data access logging.
- **Storage Insights**: Inventory reports for large-scale bucket analysis.
- **Pub/Sub notifications**: Trigger on object changes (create, delete, archive, metadata update).

### Performance

- **Parallel composite uploads**: Upload large files in parallel parts.
- **Resumable uploads**: Fault-tolerant uploads for large files.
- **gcloud storage**: Supports parallel operations, sliced downloads.
- **Cloud Storage FUSE**: Mount buckets as file systems for applications that need POSIX semantics.
- **Rapid storage class**: Optimized for AI/ML workloads in zonal buckets with higher throughput.

---

## Best Practices

1. **Use Uniform bucket-level access** for simplified and consistent access control.
2. **Enable Object Versioning** for critical data to protect against accidental overwrites.
3. **Set lifecycle rules** to automatically transition and delete objects.
4. **Use Autoclass** when access patterns are unpredictable.
5. **Enable soft delete** (default 7 days) as a safety net.
6. **Lock retention policies** only when required for compliance -- this is irreversible.
7. **Use signed URLs** for temporary external access instead of making buckets public.
8. **Choose the right location**: Co-locate with compute for performance; use multi-region for global availability.
9. **Use Transfer Service** for large-scale or recurring transfers from other clouds.
10. **Do not use parallel composite uploads** with retention policies (component parts cannot be deleted).
11. **Enable Pub/Sub notifications** for event-driven architectures.
12. **Use requester pays** for shared datasets.

---

## Alternatives & Comparison

| Service | When to Choose |
|---------|---------------|
| **Cloud Storage (GCS)** | Object storage for data lakes, backups, static content, ML data |
| **Persistent Disk** | Block storage for VMs (attached disks) |
| **Filestore** | Managed NFS file system for workloads needing POSIX semantics |
| **Cloud Storage FUSE** | Mount GCS as a file system (less performant than Filestore) |
| **AWS S3** | Equivalent service on AWS |
| **Azure Blob Storage** | Equivalent service on Azure |

### GCS vs. Filestore

- GCS: Object storage, global, unlimited capacity, eleven 9s durability.
- Filestore: NFS file system, regional, capacity provisioned upfront, for apps needing file system semantics.

### GCS vs. Persistent Disk

- GCS: Object storage for unstructured data.
- Persistent Disk: Block storage for VM boot/data disks.

---

## Exam Tips & Pitfalls

1. **All storage classes have the same durability** (eleven 9s). They differ in availability, access cost, and minimum storage duration.
2. **Archive class is NOT offline** -- data is available in milliseconds, unlike AWS Glacier Deep Archive (which has hours-long retrieval).
3. **Lifecycle rules are evaluated once per day** -- not real-time. Do not expect immediate transitions.
4. **SetStorageClass can only go "colder"**: Standard -> Nearline -> Coldline -> Archive. Cannot go from Archive to Standard via lifecycle.
5. **Locked retention policies are irreversible** -- you cannot unlock, reduce, or remove them.
6. **Signed URLs max 7 days** (V4). If a question asks about access lasting longer, use IAM or ACLs.
7. **Minimum storage duration**: Nearline=30d, Coldline=90d, Archive=365d. If data is deleted early, you still pay for the full duration.
8. **Autoclass vs. Lifecycle**: Autoclass moves objects in both directions automatically; lifecycle SetStorageClass only moves colder.
9. **Object versioning** creates noncurrent versions on overwrite/delete. Combined with lifecycle rules, you can auto-clean old versions.
10. **Transfer Service** is for large-scale, scheduled, or cross-cloud transfers. For small ad-hoc transfers, use `gcloud storage cp`.
11. **Requester Pays**: The requester (not the bucket owner) pays for access and egress. Useful for sharing public datasets.
12. **CMEK vs. CSEK**: CMEK uses Cloud KMS-managed keys; CSEK requires you to supply the key with every request.
13. **Soft delete** is separate from Object Versioning -- it applies even without versioning enabled.
14. **Bucket names are globally unique** and visible in URLs -- never put sensitive information in bucket names.

---

## References

- [Cloud Storage Documentation](https://docs.cloud.google.com/storage/docs)
- [Storage Classes](https://docs.cloud.google.com/storage/docs/storage-classes)
- [Object Lifecycle Management](https://docs.cloud.google.com/storage/docs/lifecycle)
- [Object Versioning](https://docs.cloud.google.com/storage/docs/object-versioning)
- [Retention Policies & Bucket Lock](https://docs.cloud.google.com/storage/docs/bucket-lock)
- [Object Lock (Object-level Retention)](https://docs.cloud.google.com/storage/docs/object-lock)
- [Signed URLs](https://docs.cloud.google.com/storage/docs/access-control/signed-urls)
- [Signing URLs with Helpers](https://docs.cloud.google.com/storage/docs/access-control/signing-urls-with-helpers)
- [Cloud Storage Quotas](https://docs.cloud.google.com/storage/quotas)
- [Cloud Storage Pricing](https://cloud.google.com/storage/pricing)
- [Autoclass](https://docs.cloud.google.com/storage/docs/autoclass)
- [Storage Transfer Service](https://docs.cloud.google.com/storage-transfer/docs)
- [Storage Transfer Quotas](https://docs.cloud.google.com/storage-transfer/quotas)
- [Soft Delete](https://docs.cloud.google.com/storage/docs/soft-delete)
- [Rapid Bucket](https://docs.cloud.google.com/storage/docs/rapid/rapid-bucket)
