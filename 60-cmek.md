# 60. Customer-Managed Encryption Keys (CMEK)

## Executive Summary

Customer-Managed Encryption Keys (CMEK) allow you to control the encryption keys that protect your data at rest in Google Cloud services. By default, Google encrypts all data at rest using **Google-managed keys** (Google default encryption). With CMEK, you use **Cloud KMS** to create, manage, rotate, and control access to your own key encryption keys (KEKs), giving you auditability and administrative control over the encryption lifecycle. CMEK is a critical security control for regulated industries and is heavily tested on the Professional Data Engineer exam.

## Architecture

### Encryption Hierarchy (Envelope Encryption)

Google Cloud uses **envelope encryption** across all services:

```
Data at rest
    |
    v
[Data Encryption Key (DEK)] -- encrypts actual data
    |
    v
[Key Encryption Key (KEK)] -- encrypts the DEK
    |
    v
[CMEK key in Cloud KMS] -- you control this key
```

- **Without CMEK**: Google owns and manages both the DEK and KEK.
- **With CMEK**: You manage the KEK in Cloud KMS. Google still manages the DEK, but it is wrapped (encrypted) by your KEK.

### Encryption Options Comparison

| Option | Key Ownership | Key Management | Where Key Lives |
|--------|--------------|----------------|-----------------|
| Google default encryption | Google | Google | Google infrastructure |
| CMEK | Customer | Customer (via Cloud KMS) | Cloud KMS (software or HSM) |
| CSEK | Customer | Customer | Customer provides key per API call |
| EKM | Customer | Customer + External partner | External key manager |

### Cloud KMS Key Types

- **Software keys**: Keys stored in software (cheapest, FIPS 140-2 Level 1).
- **HSM keys**: Keys stored in Hardware Security Modules (FIPS 140-2 Level 3).
- **External keys (EKM)**: Keys managed outside Google Cloud via Cloud External Key Manager.
- **Key types**: Symmetric (AES-256) for encryption; Asymmetric for signing/encryption.

### CMEK per Service

| Service | CMEK Scope | Key Location Requirement | Notes |
|---------|-----------|-------------------------|-------|
| **BigQuery** | Dataset default or per-table | Same region as dataset | AES-256 KEK; one KMS call per table create/query |
| **Cloud Storage** | Per bucket or per object | Same region as bucket | Applied to new objects; existing objects unchanged |
| **Spanner** | Per database (at creation) | Same region as instance config; multi-region supported | Immutable after creation; must backup/restore to change |
| **Bigtable** | Per cluster | Same region as cluster | Immutable; non-CMEK cannot convert to CMEK |
| **Dataflow** | Per job | Same region | Protects pipeline state and shuffle data |
| **Pub/Sub** | Per topic | Same region | Protects message data at rest |
| **Dataproc** | Per cluster | Same region | Protects cluster and job data |

### Key Rotation

- **Automatic rotation**: Cloud KMS supports automatic key rotation with a configurable period (minimum 1 day).
- **Key versions**: Each rotation creates a new key version. The primary version is used for new encryption; older versions are used for decryption.
- **BigQuery specifics**: Rotating a KMS key does NOT automatically re-encrypt existing tables. You must update the table to use the latest key version. New tables in a dataset with a default key will use the latest version.
- **Spanner specifics**: When CMEK key is rotated, Spanner re-encrypts only the intermediate KEKs with the latest primary version.
- **Bigtable specifics**: Uses envelope encryption; only intermediate keys need re-encryption on rotation.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Full control over key lifecycle | Operational overhead of key management |
| Auditability via Cloud Audit Logs | Key unavailability = service disruption |
| Meet regulatory compliance requirements | Additional Cloud KMS costs |
| Can disable/destroy keys to make data inaccessible | Destroyed keys = permanent data loss |
| Works with organization policies | Some services have immutable encryption config |
| EKM provides key material outside Google | EKM adds latency and external dependency |

## Pricing & Cost Optimization

### Cloud KMS Pricing

- **Active key versions**: ~$0.06/month per key version (software); ~$1.00+/month (HSM).
- **Cryptographic operations**: ~$0.03 per 10,000 operations (encrypt/decrypt).
- **BigQuery**: One encrypt call per table creation/truncation; one decrypt call per table per query. Costs do NOT scale with table size.
- **Bigtable**: Encryption/decryption per table per cluster. Low cost given envelope encryption.
- **Spanner**: Minimal KMS operations based on KEK re-encryption, not per-row.

### Cost Optimization Tips

1. Use **software keys** unless HSM or EKM is required by compliance.
2. **Consolidate key usage** where possible (e.g., one key per dataset rather than per table).
3. Monitor key version count -- each active version incurs monthly charges.
4. Use **Cloud KMS Autokey** (available for some services) to automatically provision keys on demand.
5. Schedule key rotation appropriately (not too frequent, not too infrequent -- annually is common).

## Limitations & Quotas

### General Limitations

- CMEK must be configured **at resource creation** for most services (Spanner, Bigtable). Cannot be retrofitted.
- Destroying a key = **permanent data loss**. Cloud KMS has a 24-hour minimum destruction delay (configurable up to 120 days).
- Key must be in the **same region** as the protected resource.
- **CSEK is NOT supported** by BigQuery or BigLake tables.
- Spanner: Cannot change encryption config after database creation (must backup/restore or export/import).
- Bigtable: Non-CMEK instances cannot convert to CMEK; clusters cannot change keys.

### External Key (EKM) Specifics

- If an EKM key is unavailable, services continue on a **best-effort basis for up to 1 hour**, then go offline.
- Spanner: If a database remains disabled for more than **7 consecutive days**, it is automatically deleted.
- Bigtable: If a cluster remains disabled for more than **30 consecutive days**, it is automatically deleted.

### Cloud KMS Quotas

- Crypto requests: 60,000 per minute per project (default, can be increased).
- Key versions: No hard limit, but each incurs cost.

## Security & Compliance

- **Audit Logging**: All key operations (create, rotate, disable, destroy, encrypt, decrypt) are logged in Cloud Audit Logs.
- **Key Access Justification (KAJ)**: Available with Cloud EKM. Adds a justification field to all key requests; external partners can auto-approve/deny based on justification.
- **Organization Policies**:
  - `gcp.restrictCmekCryptoKeyProjects`: Restrict which KMS projects can be used.
  - `gcp.restrictNonCmekServices`: Require CMEK for specific services.
- **Separation of Duties**: Keep KMS keys in a separate project from data projects. Grant `cloudkms.cryptoKeyEncrypterDecrypter` role to service agents, not end users.
- **Compliance**: CMEK with HSM keys meets FIPS 140-2 Level 3. EKM keys support Assured Workloads and data sovereignty requirements.

## Operational Excellence & Reliability

1. **Key availability is critical**: If a CMEK key is disabled or destroyed, all protected resources become inaccessible.
2. **Monitor key state**: Set up Cloud Monitoring alerts on key state changes.
3. **Implement key rotation**: Enable automatic rotation with appropriate period (90 days to 1 year).
4. **Separate KMS project**: Use a dedicated project for Cloud KMS with tightly controlled IAM.
5. **Backup strategy**: For Spanner/Bigtable, backups are encrypted with the key version at backup time. The key version must remain available to restore.
6. **Test key disable/re-enable**: Understand the propagation time (up to 4 hours for some services).
7. **Use Autokey where available**: Reduces operational burden for key provisioning.

## Best Practices

1. **Use CMEK for all production data** handling sensitive or regulated information.
2. **Store keys in a separate GCP project** with restricted IAM access.
3. **Enable automatic key rotation** (e.g., every 365 days).
4. **Never destroy key versions** without confirming all dependent resources are decommissioned.
5. **Set destruction delay** to maximum (120 days) for production keys.
6. **Use organization policies** to enforce CMEK usage across the organization.
7. **Grant minimal permissions**: Only `cryptoKeyEncrypterDecrypter` to service agents.
8. **Monitor with Cloud Audit Logs**: Track all key usage and administrative actions.
9. **Test disaster recovery**: Verify that backups can be restored with available key versions.
10. **Document key-to-resource mappings**: Know which keys protect which resources.

## Alternatives & Comparison

| Feature | Google Default | CMEK | CSEK | EKM |
|---------|---------------|------|------|-----|
| Key management | Google | Customer (Cloud KMS) | Customer (self-managed) | Customer (external) |
| Service support | All | 50+ services | GCS, Compute Engine only | Select services |
| Key rotation | Automatic | Customer-controlled | Manual per-request | Customer-controlled |
| Auditability | Limited | Full (Cloud Audit Logs) | Limited | Full + KAJ |
| Key availability risk | None (Google manages) | Customer manages availability | Must provide key per call | External system dependency |
| Compliance | Basic | High (HSM = FIPS 140-2 L3) | High | Highest (data sovereignty) |
| Cost | Free | Cloud KMS fees | Free (no KMS) | EKM + partner fees |

## Exam Tips & Pitfalls

1. **CMEK vs CSEK**: CMEK uses Cloud KMS; CSEK means you supply the key with every API call. BigQuery does NOT support CSEK.
2. **Key rotation**: BigQuery does NOT auto-re-encrypt on key rotation. You must explicitly update tables.
3. **Spanner**: Encryption config is immutable after database creation. To change, you must backup and restore.
4. **Bigtable**: CMEK is per cluster, not per table. Non-CMEK instances cannot be converted.
5. **EKM unavailability**: Services continue for up to 1 hour, then go offline. Spanner auto-deletes after 7 days; Bigtable after 30 days.
6. **Envelope encryption**: Know the DEK -> KEK -> CMEK hierarchy. CMEK wraps the KEK, not the data directly.
7. **Service agent role**: The service agent needs `roles/cloudkms.cryptoKeyEncrypterDecrypter` on the key.
8. **Same region requirement**: CMEK key must be in the same region as the protected resource.
9. **Organization policies**: `gcp.restrictNonCmekServices` forces CMEK usage; `gcp.restrictCmekCryptoKeyProjects` limits which KMS projects are allowed.
10. **Destroy key = lose data**: This is permanent. The 24-hour minimum scheduled destruction delay is a safety net.

## References

- [Cloud KMS Overview](https://docs.cloud.google.com/kms/docs)
- [Customer-Managed Encryption Keys (CMEK)](https://docs.cloud.google.com/kms/docs/cmek)
- [BigQuery CMEK](https://docs.cloud.google.com/bigquery/docs/customer-managed-encryption)
- [Cloud Storage CMEK](https://docs.cloud.google.com/storage/docs/encryption/customer-managed-keys)
- [Spanner CMEK](https://docs.cloud.google.com/spanner/docs/cmek)
- [Bigtable CMEK](https://docs.cloud.google.com/bigtable/docs/cmek)
- [Cloud EKM](https://docs.cloud.google.com/kms/docs/ekm)
- [Envelope Encryption](https://docs.cloud.google.com/kms/docs/envelope-encryption)
- [CMEK Organization Policies](https://docs.cloud.google.com/kms/docs/cmek-org-policy)
- [Key Rotation](https://docs.cloud.google.com/kms/docs/key-rotation)
- [Cloud KMS Pricing](https://cloud.google.com/kms/pricing)
