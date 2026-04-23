# 39. Cloud Data Loss Prevention (Sensitive Data Protection)

## Executive Summary

**Cloud DLP** -- now officially branded as **Sensitive Data Protection** -- is Google Cloud's fully managed service for discovering, classifying, and protecting sensitive data across your cloud environment. It can inspect data in BigQuery, Cloud Storage, Datastore, and any external source via the hybrid inspection API. The service provides 150+ built-in **infoType detectors** (SSN, credit card, email, etc.), supports custom detectors, and offers a rich set of **de-identification transformations** including redaction, masking, tokenization (pseudonymization), bucketing, date shifting, and cryptographic encryption.

For the Professional Data Engineer exam, Sensitive Data Protection is essential for scenarios involving PII detection, data de-identification pipelines, regulatory compliance (GDPR, HIPAA, CCPA), and integration with other GCP services like Data Catalog, Security Command Center, and Dataflow.

## Architecture

### Core Components

```
+------------------+     +-------------------+     +------------------+
| Content API      |     | Storage API       |     | Discovery        |
| (Inline inspect/ |     | (Inspection Jobs/ |     | (Data Profiles   |
|  deidentify)     |     |  Job Triggers)    |     |  org/folder/     |
|                  |     |                   |     |  project scope)  |
+--------+---------+     +--------+----------+     +--------+---------+
         |                        |                          |
         +------------------------+--------------------------+
                                  |
                    +-------------+-------------+
                    | Sensitive Data Protection  |
                    | Engine                     |
                    |  - InfoType Detectors      |
                    |  - Custom Detectors        |
                    |  - Inspection Rules        |
                    |  - De-ID Transformations   |
                    +---------------------------+
                                  |
                    +-------------+-------------+
                    | Templates                  |
                    |  - Inspect Templates       |
                    |  - Deidentify Templates    |
                    +---------------------------+
```

### Three Service Models

| Model | Description | Use Case |
|-------|-------------|----------|
| **Content API** | Synchronous inline inspection/de-identification of text/images | Real-time PII detection in streaming pipelines |
| **Storage Inspection** | Asynchronous jobs scanning BigQuery, GCS, Datastore | Batch scanning of data lakes and warehouses |
| **Discovery (Data Profiling)** | Continuous automated profiling at org/folder/project scope | Shadow data discovery, compliance monitoring |

### InfoType Detectors

| Type | Description | Example |
|------|-------------|---------|
| **Built-in** | 150+ pre-trained detectors | `PHONE_NUMBER`, `EMAIL_ADDRESS`, `US_SOCIAL_SECURITY_NUMBER`, `CREDIT_CARD_NUMBER` |
| **Custom Dictionary** | Word/phrase list matching | Company-specific terms, internal project codes |
| **Large Custom Dictionary** | Generated from GCS/BigQuery source lists | Customer ID lists, employee names (millions of entries) |
| **Regular Expression** | Pattern matching | Custom ID formats (e.g., `CUST-\d{8}`) |
| **Metadata Label** | Key-value metadata matching | File metadata classification |
| **Surrogate** | Detect previously de-identified tokens | Re-identification of FPE/deterministic tokens |

### De-Identification Techniques

| Technique | Reversible? | Description |
|-----------|-------------|-------------|
| **Redaction** | No | Remove sensitive data entirely |
| **Character Masking** | No | Replace characters with fixed symbol (e.g., `***-**-1234`) |
| **InfoType Replacement** | No | Replace with infoType name (e.g., `[EMAIL_ADDRESS]`) |
| **Bucketing** | No | Replace values with ranges (e.g., age 25 -> "20-30") |
| **Date Shifting** | No | Shift dates by random interval within bounds |
| **Cryptographic Hashing** | No | One-way hash (SHA-256 with HMAC key) |
| **Format-Preserving Encryption (FPE-FFX)** | Yes | Encrypt preserving original format (e.g., 16-digit -> 16-digit) |
| **Deterministic Encryption (AES-SIV)** | Yes | Encrypt with consistent output; supports context tweaks |
| **Replace with Fixed Value** | No | Substitute specific value |

### Pseudonymization (Tokenization) Methods

| Method | Output | Reversible? | Format Preserved? |
|--------|--------|-------------|-------------------|
| **Cryptographic Hashing** | Base64-encoded hash | No (one-way) | No |
| **Format-Preserving Encryption (FPE-FFX)** | Same length/format as input | Yes (with key) | Yes |
| **Deterministic Encryption (AES-SIV)** | Base64-encoded ciphertext | Yes (with key) | No |

### Key Management for Tokenization

Cryptographic keys can be provided in three ways:
1. **Cloud KMS-wrapped key** (recommended) -- highest security
2. **Transient key** -- generated per API call, discarded after (no re-identification possible)
3. **Raw key** -- provided in plaintext (not recommended)

### Context Tweaks

For FPE and AES-SIV, you can specify a **context tweak** (a column reference) so the same input value generates different tokens based on context. Example: same email tokenized differently per campaign_id.

## Tradeoffs

| Decision | Option A | Option B |
|----------|----------|----------|
| **Inspection scope** | Inline Content API (real-time, small payloads) | Storage Jobs (batch, large datasets) |
| **Discovery vs. Inspection** | Discovery/Profiling (broad overview, lower cost) | Inspection Jobs (detailed findings, higher cost) |
| **De-identification method** | Redaction/Masking (irreversible, simplest) | Tokenization/Encryption (reversible, complex key management) |
| **Tokenization type** | FPE-FFX (format-preserving, limited alphabet) | AES-SIV (more flexible, not format-preserving) |
| **Key management** | Cloud KMS-wrapped (secure, managed) | Raw key (simple, risky) |
| **InfoType selection** | Default set (broad but expensive) | Specific infoTypes (targeted, cost-efficient) |
| **Template management** | Per-project templates (flexible) | Organization-level templates (consistent governance) |

### Discovery vs. Inspection -- Detailed Comparison

| Aspect | Discovery (Data Profiling) | Inspection Jobs |
|--------|---------------------------|-----------------|
| **Scope** | Org, folder, or project-wide | Single resource (table/bucket) |
| **Output** | High-level data profiles (sensitivity/risk scores) | Concrete findings with location details |
| **Cost** | ~$0.03/GB or $2,500/subscription unit | $1.00-$0.60/GB depending on volume |
| **Automation** | Continuous, automatic | On-demand or scheduled |
| **Best for** | Discovering unknown sensitive data | Detailed analysis of specific resources |

## Pricing & Cost Optimization

### Inspection Pricing (Storage Jobs)

| Volume | Price per GB |
|--------|-------------|
| Up to 1 GB | Free |
| 1 GB - 50 TB | $1.00 |
| 50 TB - 500 TB | $0.75 |
| Over 500 TB | $0.60 |

### Discovery (Data Profiling) Pricing

| Mode | Price |
|------|-------|
| Cost estimation | Free |
| Consumption mode | $0.03/GB (minimum $0.03 for 3 TB floor) |
| Subscription (reserved) | $2,500/subscription unit |

**10 TB example**:
- Discovery: ~$300/month
- Inspection: ~$10,000 per scan

### Content API Pricing
- Inspection: $1.00 - $3.00 per GB
- De-identification: $1.00 - $2.00 per GB

### Cost Optimization Strategies

1. **Always specify infoTypes** -- do not use defaults (scans for ALL_BASIC = expensive)
2. **Use sampling** -- inspect a percentage of rows/files instead of full datasets
3. **Use Discovery for initial classification**, then targeted inspection for specific resources
4. **Use job triggers with incremental scanning** (only scan new data since last run)
5. **Set minimum likelihood thresholds** to reduce false positives
6. **Limit max findings per request** to control output volume
7. **Use templates** to standardize and avoid redundant configuration
8. **Cancel unnecessary jobs** early -- you still pay for completed portions

## Limitations & Quotas

### General Limits
- **Content API**: Maximum 0.5 MB per request (text), 4 MB for images
- **Storage Jobs**: No size limit, but costs scale linearly
- **InfoTypes per request**: Up to 30 infoTypes recommended for performance
- **Custom dictionaries**: Up to hundreds of thousands of words (regular); tens of millions (large custom)
- **Job triggers**: Schedule interval 1 day to 60 days
- **Templates**: Stored per project or organization

### Supported Data Sources

| Service | Storage Inspection | Discovery |
|---------|-------------------|-----------|
| BigQuery | Yes | Yes |
| Cloud Storage | Yes | Yes |
| Datastore | Yes | No |
| Cloud SQL | No (via Discovery) | Yes |
| Vertex AI | No | Yes |
| Amazon S3 | No | Yes |
| Azure Blob Storage | No | Yes |
| Hybrid (any source) | Yes (via Hybrid API) | No |

### De-identification Limitations
- FPE-FFX has alphabet restrictions (must define character set)
- FPE-FFX requires input length of at least 2 characters
- AES-SIV output is longer than input (not format-preserving)
- Transient keys cannot be used for re-identification
- Custom infoTypes for surrogate detection required for re-identification

## Security & Compliance

### IAM Roles

| Role | ID | Purpose |
|------|----|---------|
| DLP Admin | `roles/dlp.admin` | Full control of DLP resources |
| DLP User | `roles/dlp.user` | Create and run jobs, use templates |
| DLP Reader | `roles/dlp.reader` | View jobs and results |
| DLP Jobs Editor | `roles/dlp.jobsEditor` | Manage jobs only |
| DLP De-identify Templates Editor | `roles/dlp.deidentifyTemplatesEditor` | Manage deidentify templates |
| DLP Inspect Templates Editor | `roles/dlp.inspectTemplatesEditor` | Manage inspect templates |

### Integration with Security Services

| Service | Integration |
|---------|-------------|
| **Security Command Center** | Publish DLP findings as SCC findings |
| **Data Catalog** | Tag BigQuery columns with detected infoTypes |
| **Cloud KMS** | Wrap cryptographic keys for tokenization |
| **Pub/Sub** | Receive notifications when jobs complete |
| **Dataflow** | Stream processing with inline DLP transforms |
| **Cloud Logging** | Audit logs for all DLP operations |

### Compliance Use Cases

| Regulation | DLP Capability |
|------------|----------------|
| **GDPR** | PII detection, pseudonymization, right-to-erasure support |
| **HIPAA** | PHI detection (medical record numbers, health info) |
| **PCI DSS** | Credit card number detection and masking |
| **CCPA** | Personal information discovery and de-identification |
| **Data residency** | Data profiles support data residency requirements |

### Data Security
- DLP processes data in-memory and does not store inspection content
- Supports VPC Service Controls perimeters
- All API calls are encrypted in transit
- Results can be stored in customer-controlled BigQuery tables

## Operational Excellence & Reliability

### Template Architecture

```
Organization-Level Templates
  |
  +-- Inspect Template (standard PII detection config)
  |     - infoTypes: [SSN, EMAIL, PHONE, CREDIT_CARD]
  |     - minLikelihood: LIKELY
  |     - maxFindings: 100
  |
  +-- Deidentify Template (standard de-id config)
        - SSN -> Character masking (###-##-XXXX)
        - EMAIL -> Redaction
        - CREDIT_CARD -> FPE-FFX with KMS key
```

### Pipeline Integration Pattern

```
Source Data (GCS/BigQuery)
  --> Dataflow Pipeline
      --> DLP Content API (inspect + deidentify per record)
      --> Write de-identified data to destination
      --> Store transformation metadata in BigQuery
  --> DLP Job Trigger (scheduled re-scan)
      --> Findings to Security Command Center
      --> Tags to Data Catalog
```

### Monitoring
- Monitor DLP job status via Cloud Console or API
- Set up Pub/Sub notifications for job completion
- Review transformation summaries in job results
- Track inspection costs in Billing Console

## Best Practices

1. **Always specify infoTypes** explicitly -- never rely on defaults
2. **Use templates** for consistent configuration across teams
3. **Start with Discovery** to identify sensitive data locations, then use targeted inspection
4. **Use Cloud KMS-wrapped keys** for all cryptographic operations
5. **Implement context tweaks** for tokenization to prevent cross-dataset correlation
6. **Set minimum likelihood to LIKELY or VERY_LIKELY** to reduce false positives
7. **Use sampling** for initial scans to estimate costs before full scans
8. **Schedule job triggers** for continuous monitoring of changing data
9. **Integrate with Data Catalog** to automatically tag sensitive columns
10. **Send findings to Security Command Center** for centralized security visibility
11. **Build automated remediation** pipelines using Pub/Sub notifications
12. **Separate inspection and de-identification templates** for reusability
13. **Use record transformations** for structured data and infoType transformations for unstructured
14. **Test de-identification** with small samples before running at scale
15. **Document your infoType selections** and de-identification rationale for compliance audits

## Alternatives & Comparison

| Feature | Sensitive Data Protection (DLP) | BigQuery Data Masking | Manual Regex/UDFs |
|---------|-------------------------------|----------------------|-------------------|
| **Scope** | Multi-service (BQ, GCS, etc.) | BigQuery only | Per-query |
| **Detection** | 150+ built-in + custom detectors | N/A (relies on policy tags) | Manual pattern matching |
| **De-identification** | 10+ transformation types | 9 predefined + custom | Custom code |
| **Automation** | Job triggers, Discovery | Policy-based at query time | Manual |
| **Cost** | Per-GB pricing | Included in BQ editions | Compute cost only |
| **Best for** | PII discovery + transformation pipelines | Query-time column masking | Simple, known patterns |

### When to Use What
- **Cloud DLP (Sensitive Data Protection)**: When you need to discover unknown PII, de-identify data in pipelines, or scan across multiple services
- **BigQuery Data Masking**: When you need query-time masking for known sensitive columns in BigQuery
- **Both together**: Use DLP to discover sensitive columns, then apply BigQuery data masking policies to them

## Exam Tips & Pitfalls

1. **Branding**: The service is now called "Sensitive Data Protection" but exam may still reference "Cloud DLP" or "Data Loss Prevention." They are the same thing.

2. **Content API vs. Storage Jobs**: Content API is synchronous and for small inline data (< 0.5 MB text). Storage Jobs are asynchronous for scanning BigQuery tables, GCS buckets, or Datastore kinds.

3. **Discovery vs. Inspection**: Discovery provides high-level data profiles (sensitivity scores) across org/folder/project. Inspection provides detailed findings per resource. Discovery is 30x cheaper per GB.

4. **Always specify infoTypes**: If you don't specify infoTypes, DLP uses a default set that can be expensive and slow. Exam scenarios about cost optimization should include this.

5. **Re-identification requires the same key**: FPE-FFX and AES-SIV de-identification can be reversed only with the same cryptographic key. Transient keys CANNOT be used for re-identification.

6. **FPE-FFX preserves format; AES-SIV does not**: If the exam asks about preserving the original data format (e.g., 16-digit credit card stays 16 digits), the answer is FPE-FFX.

7. **Job triggers scan on intervals**: 1 day to 60 days. They can be configured to scan only NEW data since last run.

8. **Templates are reusable**: Inspect and Deidentify templates can be shared across projects. Org-level templates provide consistency.

9. **Integration points**: Know that DLP integrates with Data Catalog (tagging), Security Command Center (findings), Pub/Sub (notifications), Dataflow (streaming), and Cloud KMS (key management).

10. **De-identification pipeline pattern**: The exam often presents a scenario where you need to create de-identified copies of data. The answer typically involves: Dataflow + DLP Content API + Cloud KMS + BigQuery.

11. **Pseudonymization vs. anonymization**: Pseudonymization (tokenization) is reversible with the key. Anonymization (redaction, masking, hashing) is irreversible. GDPR distinguishes between these.

12. **Sampling reduces cost**: If the exam describes a cost concern with DLP, the answer often involves sampling (scan a percentage of rows/files).

## References

- [Sensitive Data Protection Overview](https://docs.cloud.google.com/sensitive-data-protection/docs)
- [InfoTypes and InfoType Detectors](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-infotypes)
- [InfoType Detector Reference](https://docs.cloud.google.com/sensitive-data-protection/docs/infotypes-reference)
- [Creating Custom InfoType Detectors](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-custom-infotypes)
- [De-identifying Sensitive Data](https://docs.cloud.google.com/sensitive-data-protection/docs/deidentify-sensitive-data)
- [Pseudonymization (Tokenization)](https://docs.cloud.google.com/sensitive-data-protection/docs/pseudonymization)
- [Transformations Reference](https://docs.cloud.google.com/sensitive-data-protection/docs/transformations-reference)
- [Jobs and Job Triggers](https://docs.cloud.google.com/sensitive-data-protection/docs/concepts-job-triggers)
- [Creating Job Triggers](https://docs.cloud.google.com/sensitive-data-protection/docs/creating-job-triggers)
- [Data Profiles](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles)
- [De-identification and Re-identification Pipeline Architecture](https://docs.cloud.google.com/architecture/de-identification-re-identification-pii-using-cloud-dlp)
- [DLP with BigQuery](https://docs.cloud.google.com/sensitive-data-protection/docs/dlp-bigquery)
- [DLP with Cloud Storage](https://docs.cloud.google.com/sensitive-data-protection/docs/dlp-gcs)
- [Sensitive Data Protection Pricing](https://cloud.google.com/sensitive-data-protection/pricing)
