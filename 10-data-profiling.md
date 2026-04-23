# Data Profiling on Google Cloud Platform

## Executive Summary

Data profiling on GCP is the automated analysis of data to understand its structure, quality, distribution, and statistical characteristics. The primary service is **Dataplex Knowledge Catalog data profile scans**, which analyze BigQuery and Iceberg REST Catalog tables to generate statistical insights including null counts, unique value percentages, value distributions, and string length statistics. Profiling automatically detects sensitive information, recommends data quality rules, and publishes results to both BigQuery and Knowledge Catalog for discovery. It operates in two modes: **Standard** (comprehensive, customizable) and **Lightweight** (low-latency, seconds-fast results). Data profiling serves as the foundational step before data quality enforcement and is deeply integrated with the auto data quality feature.

---

## Architecture

### Conceptual Model

```
                    +---------------------------+
                    |   Data Profile Scan       |
                    |   (Knowledge Catalog)     |
                    +---------------------------+
                              |
                    +---------+---------+
                    |                   |
              +-----------+      +-----------+
              | BigQuery  |      | Iceberg   |
              | Table     |      | REST Table|
              +-----------+      +-----------+
                    |
           +--------+--------+
           |                  |
    +-------------+    +-------------+
    | Standard    |    | Lightweight |
    | Mode        |    | Mode        |
    +-------------+    +-------------+
           |                  |
    +------+------+    +------+------+
    | Full Table  |    | Fast scan   |
    | Incremental |    | (seconds)   |
    | Sampling    |    | No filters  |
    | Filters     |    +-------------+
    +-------------+
           |
    +------+------+
    | Results     |
    | - Per column|
    | - Export BQ |
    | - Publish   |
    |   catalog   |
    | - Analysis  |
    |   trends    |
    +-------------+
```

### Profile Scan Results by Column Type

| Column Type | Statistics Generated |
|-------------|---------------------|
| **Numeric** | % null, % unique, top 10 values, average, std deviation, min, Q1, median, Q3, max |
| **String** | % null, % unique, top 10 values, average/min/max string length |
| **Date/Time/Timestamp/Binary** | % null, % unique, top 10 values |
| **Nested/Complex (Record, Array, JSON)** | % null only |

Note: Approximate values may differ from actual by 1-2% for performance optimization.

### Profiling Modes

| Feature | Standard Mode | Lightweight Mode (Preview) |
|---------|--------------|---------------------------|
| **Latency** | Minutes | Seconds |
| **Customization** | Sampling, row/column filters, scope | No customization |
| **Scope** | Full table or incremental | Full table only |
| **Views/External tables** | Supported | Not supported |
| **Use cases** | Detailed analysis, long-term monitoring | AI agent grounding, rapid health reports, global discovery |
| **Cost** | Higher (full scan) | Lower (optimized) |

### Execution Identity Options

1. **Default Service Agent**: `service-PROJECT_NUMBER@gcp-sa-dataplex.iam.gserviceaccount.com` - Used automatically
2. **Custom Service Account (BYOSA)**: Bring your own service account for principle of least privilege
3. **End-User Credentials (EUC)**: Use the calling user's credentials for fine-grained access

Benefits of custom execution identity:
- Integration with row-level and column-level access policies
- Improved auditability in audit logs
- Billing unification under BigQuery (leverage enterprise discounts and slot commitments)

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Standard vs. Lightweight mode** | Standard (comprehensive) | Lightweight (fast) | Standard provides full customization and filter support; Lightweight returns in seconds but cannot be customized |
| **Full table vs. Incremental scan** | Full table scan | Incremental (date/timestamp column) | Full table gives complete picture; Incremental is faster and cheaper for append-only tables |
| **Sampling size** | 100% scan | Sampled (e.g., 10-50%) | Full scan is most accurate; Sampling reduces cost and time with slight accuracy tradeoff |
| **Default vs. custom execution identity** | Default service agent | Custom SA / EUC | Default is simpler; Custom enables fine-grained access control and billing unification |
| **On-demand vs. scheduled** | On-demand scans | Scheduled recurring scans | On-demand for ad hoc analysis; Scheduled for continuous monitoring and trend analysis |
| **Dataplex profiling vs. Sensitive Data Protection** | Dataplex data profiling | SDP data profiles | Dataplex is for statistical profiling; SDP is for sensitive data detection and classification |

---

## Pricing & Cost Optimization

### Cost Components

1. **BigQuery charges**: BigQuery charges for the scan job running in the scan project (slot consumption for on-demand or reserved pricing)
2. **Knowledge Catalog Premium SKU**: Applicable when using default service agent (bypassed with custom execution identity)
3. **Export storage**: If exporting results to a BigQuery table, storage costs apply

### Optimization Strategies

1. **Use custom execution identity**: Route charges through BigQuery to leverage existing enterprise discounts and slot commitments
2. **Use sampling**: Reduce scan costs by sampling 10-50% of large tables (sufficient for most profiling use cases)
3. **Use incremental scans**: Only scan new data partitions instead of the full table
4. **Use column filters**: Exclude columns that don't need profiling to reduce compute
5. **Use Lightweight mode** for quick health checks and pre-screening before running full Standard scans
6. **Schedule off-peak**: Run scheduled scans during off-peak hours when slot utilization is lower
7. **Export to BigQuery**: Build custom dashboards with Looker Studio on exported results instead of re-running scans

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| **Supported data sources** | BigQuery tables and Iceberg REST Catalog tables only |
| **Lightweight mode limitations** | No customization (scope, filters, sampling). No views or external tables. |
| **Nested/complex columns** | Only % null is computed for Record, Array, JSON, or repeated-mode columns |
| **Approximate values** | May differ from actual by 1-2% |
| **Top N values** | Maximum 10 most common values per column |
| **One table per scan** | Each data profile scan is associated with exactly one table |
| **Service account permissions** | Requires `bigquery.jobUser` on project and `bigquery.dataViewer` on each table |
| **Partition filter requirement** | If table has `Require partition filter = true`, must use partition column as row filter |
| **Data profile aspect size limit** | 1 MB maximum |

---

## Security & Compliance

- **Sensitive data detection**: Data profiling automatically detects sensitive information in scanned data
- **Access control integration**: Custom execution identity enables integration with row-level and column-level access policies
- **Audit trail**: Custom service accounts and EUC provide clearer tracking in audit logs
- **IAM requirements**: Service account needs `bigquery.jobUser` (project level) and `bigquery.dataViewer` (table level)
- **VPC Service Controls**: Profiling respects VPC-SC perimeters
- **Data residency**: Scans run in Google tenant projects in the same region as the data
- **Result publishing**: Profile results can be published to Knowledge Catalog for governed discovery, with access controlled via catalog IAM

---

## Operational Excellence & Reliability

### Reporting and Monitoring

1. **Published results**: View latest profile results on the source table's Data Profile tab in both BigQuery and Knowledge Catalog
2. **Historical reports**: View detailed per-job reports including column-level profile information and scan configuration
3. **Analysis tab**: Trend analysis for column statistics over multiple profile jobs (e.g., track how average values change over time)
4. **Custom dashboards**: Export results to BigQuery tables and build dashboards in Looker Studio

### Integration with Data Quality

- Profile scans **recommend data quality check rules** based on discovered patterns
- Use `generateDataQualityRules` API on a profile scan to get rule recommendations
- Feed recommendations into auto data quality scans for continuous monitoring

### Automation

- **Terraform support**: Use `google_dataplex_datascan` resource for Infrastructure as Code
- **Scheduled scans**: Configure recurring scans at defined frequencies
- **API-driven**: Full REST API and gcloud CLI support for automation

---

## Best Practices

1. **Profile before defining quality rules**: Run a profile scan first, then use auto-generated rule recommendations to bootstrap data quality scans
2. **Use incremental scans for large tables**: Set a date/timestamp column as the increment to only scan new data
3. **Sample appropriately**: For tables over 1 TB, use 10-20% sampling for regular monitoring and 100% for initial baselines
4. **Publish results to catalog**: Enable publishing so profile results appear in Knowledge Catalog for discovery
5. **Export results for trend analysis**: Export to BigQuery and build dashboards to track profile metrics over time
6. **Use custom execution identity for production**: Provides better access control, auditability, and cost management
7. **Schedule regular scans**: Set up weekly or daily scans for critical tables to detect data drift early
8. **Filter sensitive columns**: Use column filters to exclude already-masked columns from profiling
9. **Combine with Sensitive Data Protection**: Use Dataplex profiling for statistical analysis and SDP for PII/sensitive data detection

---

## Alternatives & Comparison

| Feature | Dataplex Data Profiling | Sensitive Data Protection (DLP) Profiles | dbt Data Tests | Great Expectations |
|---------|------------------------|----------------------------------------|----------------|-------------------|
| **Purpose** | Statistical profiling | Sensitive data detection & classification | Data validation rules | Data profiling + validation |
| **Managed** | Fully managed | Fully managed | Requires dbt runtime | Self-hosted or Cloud |
| **Scope** | BigQuery + Iceberg tables | BigQuery, GCS, Datastore | Any dbt-supported source | Many data sources |
| **Sensitivity detection** | Basic (via integration) | Advanced (150+ infoTypes) | No | No |
| **Rule recommendations** | Yes (auto-generated) | No | Manual | Manual |
| **Cost model** | BigQuery compute | Per GB inspected | dbt Cloud pricing | Open source / Cloud |
| **GCP integration** | Native (Knowledge Catalog) | Native (GCP) | Via BigQuery adapter | Via connectors |

### Dataplex Profiling vs. Sensitive Data Protection

- **Use Dataplex profiling** when you need: statistical column analysis, data distribution understanding, quality rule recommendations, trend monitoring
- **Use Sensitive Data Protection** when you need: PII detection, sensitive data classification, de-identification, regulatory compliance scanning

Both can be used together: SDP for classification, Dataplex for statistical profiling.

---

## Exam Tips & Pitfalls

1. **Dataplex profiling is for statistics, not PII detection**: If the question asks about finding SSNs, credit cards, or PII, the answer is Sensitive Data Protection, not Dataplex profiling.
2. **Profile scans generate quality rule recommendations**: This is a key integration point -- profile first, then apply recommended quality rules.
3. **Lightweight mode is for speed, not depth**: If the question mentions "seconds" or "real-time profiling," think Lightweight mode. If it mentions "custom filters" or "sampling," think Standard mode.
4. **Custom execution identity bypasses Knowledge Catalog Premium SKU**: Routes charges directly through BigQuery. Important for cost optimization questions.
5. **One scan per table**: You cannot profile multiple tables in a single scan. Each scan targets exactly one BigQuery or Iceberg table.
6. **Incremental scans need a date/timestamp column**: Typically the partition column. If the question mentions "only scan new data," think incremental scan.
7. **Nested columns only get null stats**: Record, Array, JSON columns only report % null. No distribution statistics.
8. **Service account setup is required**: The Dataplex service agent needs `bigquery.jobUser` on the project and `bigquery.dataViewer` on the table. This is a common setup question.
9. **Results publish to both BigQuery AND Knowledge Catalog**: Profile results appear on the table's Data Profile tab in both services.
10. **Trend analysis is built-in**: The Analysis tab shows how column statistics trend over multiple scan jobs -- useful for detecting data drift.

---

## References

- [Data Profiling Overview](https://docs.cloud.google.com/dataplex/docs/data-profiling-overview)
- [Use Data Profiling](https://docs.cloud.google.com/dataplex/docs/use-data-profiling)
- [Auto Data Quality Overview](https://docs.cloud.google.com/dataplex/docs/auto-data-quality-overview)
- [Use Auto Data Quality](https://docs.cloud.google.com/dataplex/docs/use-auto-data-quality)
- [Knowledge Catalog Pricing](https://cloud.google.com/dataplex/pricing)
- [Data Profiling Tutorial (Codelab)](https://docs.cloud.google.com/walkthroughs/dataplex/data_profiling)
- [Dataplex Data Scan API Reference](https://docs.cloud.google.com/dataplex/docs/reference/rest/v1/projects.locations.dataScans)
- [Sensitive Data Protection Data Profiles](https://docs.cloud.google.com/sensitive-data-protection/docs/data-profiles)
- [Terraform Dataplex Data Scan Resource](https://registry.terraform.io/providers/hashicorp/google/latest/docs/resources/dataplex_datascan)
