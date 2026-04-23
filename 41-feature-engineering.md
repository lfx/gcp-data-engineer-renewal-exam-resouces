# 41. Feature Engineering on GCP

## Executive Summary

Feature engineering on GCP spans two primary surfaces: **BigQuery** for SQL-based feature transforms and **Vertex AI Feature Store** for managed feature management and online serving. BigQuery provides built-in preprocessing functions (TRANSFORM clause, ML.FEATURE_CROSS, ML.QUANTILE_BUCKETIZE, ML.BUCKETIZE, ML.POLYNOMIAL_EXPAND, etc.) that are automatically applied during prediction. Vertex AI Feature Store acts as a metadata layer over BigQuery, enabling low-latency online serving via Bigtable while using BigQuery as the offline store. Together, they form a complete feature pipeline from raw data to online/offline serving, critical for production ML systems.

## Architecture

### BigQuery Feature Transforms

BigQuery ML provides the **TRANSFORM clause** in CREATE MODEL statements. Features defined in the TRANSFORM clause are automatically applied during ML.PREDICT and ML.EVALUATE -- no manual reprocessing needed.

**Key preprocessing functions:**

| Function | Purpose |
|---|---|
| `ML.FEATURE_CROSS(STRUCT(...))` | Creates categorical feature crosses (up to degree 4, max 10 features) |
| `ML.QUANTILE_BUCKETIZE(expr, n) OVER()` | Splits numerical features into quantile-based buckets |
| `ML.BUCKETIZE(expr, split_points)` | Splits numerical features into custom buckets |
| `ML.POLYNOMIAL_EXPAND(STRUCT(...))` | Generates polynomial combinations (up to degree 4, max 10 features) |
| `ML.MIN_MAX_SCALER(expr) OVER()` | Min-max normalization |
| `ML.STANDARD_SCALER(expr) OVER()` | Z-score standardization |
| `ML.MAX_ABS_SCALER(expr) OVER()` | Scales by maximum absolute value |
| `ML.LABEL_ENCODER(expr) OVER()` | Encodes categorical labels as integers |
| `ML.ONE_HOT_ENCODER(expr) OVER()` | One-hot encoding for categorical features |

**Automatic preprocessing:** BigQuery ML also performs automatic preprocessing for model types like linear/logistic regression, boosted tree, DNN, and Wide-and-Deep -- handling NULL imputation, one-hot encoding of strings, and standardization of numerics.

### Vertex AI Feature Store Architecture

```
BigQuery (Offline Store)
    |
    v
Feature Groups --> Feature Registry --> Feature Views
    |                                        |
    v                                        v
Offline Serving                    Online Store (Bigtable)
(BigQuery queries,                       |
 point-in-time joins,                    v
 batch export)                   Online Serving API
                                 (low-latency lookups)
```

**Core resources:**

- **Feature Group**: Corresponds to a BigQuery source table or view containing feature data
- **Feature**: Individual feature column within a feature group
- **Feature View**: Logical collection materialized from BigQuery to Bigtable online store
- **Online Store**: Bigtable-backed storage for latest feature values
- **Feature Registry**: Central interface for recording and discovering feature data sources

### Feature Pipelines

Typical pipeline flow:

1. **Raw data** ingested to BigQuery
2. **SQL transforms** create feature tables (scheduled queries, Dataflow, Dataform)
3. **Feature groups** registered in Feature Registry
4. **Feature views** configured for online serving sync
5. **Periodic refresh** from BigQuery to Bigtable online store
6. **Online serving** via Feature Store API for real-time predictions

## Tradeoffs

| Dimension | BigQuery Transforms | Vertex AI Feature Store |
|---|---|---|
| **Latency** | Seconds (batch SQL) | Milliseconds (online serving) |
| **Data freshness** | Real-time (via SQL) | Depends on sync schedule |
| **Complexity** | SQL-only, simple | Requires setup of online store, feature views |
| **Cost** | BigQuery compute only | BigQuery + Bigtable + Feature Store |
| **Reusability** | Per-model transforms | Cross-team, cross-model feature sharing |
| **Historical data** | Full BigQuery history | BigQuery (offline), latest only (online) |

### Online vs. Offline Features

| Aspect | Offline Features | Online Features |
|---|---|---|
| **Use case** | Model training, batch prediction | Real-time prediction |
| **Storage** | BigQuery | Bigtable via Feature Store |
| **Latency** | Seconds to minutes | Single-digit milliseconds |
| **Data volume** | Full history, terabytes | Latest values, key-value lookups |
| **Freshness** | Historical point-in-time | Periodically synced from BigQuery |

### Feature Freshness

- Feature views in Vertex AI Feature Store are periodically refreshed from BigQuery
- Sync schedule is configurable (e.g., hourly, daily)
- Stale features can degrade model performance -- freshness requirements depend on the use case
- For near-real-time features, consider streaming pipelines (Dataflow) writing to BigQuery + frequent syncs

## Pricing & Cost Optimization

| Component | Pricing Model |
|---|---|
| **BigQuery ML transforms** | BigQuery compute (on-demand or slots) |
| **Feature Store online serving** | Bigtable node-hours + storage |
| **Feature Store (Legacy)** | Per-node-hour for online serving + storage per GB |
| **BigQuery storage** | Active/long-term storage rates |

**Cost optimization tips:**

- Use BigQuery TRANSFORM clause to avoid redundant preprocessing pipelines
- Use materialized views for frequently used feature queries
- Right-size Bigtable clusters for online serving workload
- Use Feature Store only for features that truly need low-latency online serving
- Leverage BigQuery's automatic preprocessing for simple transforms instead of writing custom ones
- Partition and cluster feature tables for efficient scans

## Limitations & Quotas

### BigQuery ML TRANSFORM

- Input columns must be SIMPLE types or ARRAY of SIMPLE types (no STRUCT)
- No aggregation functions inside TRANSFORM
- No UDFs inside TRANSFORM
- No subqueries inside TRANSFORM
- Label, data_split_col, kmeans_init_col, instance_weight_col must appear untransformed
- ML.FEATURE_CROSS: max 10 input features, degree range [2,4]
- ML.POLYNOMIAL_EXPAND: max 10 input features, degree range [1,4]

### Vertex AI Feature Store

- Feature data must reside in BigQuery
- Online store backed by Bigtable (optimized online serving is deprecated)
- Concurrent operations on corpora not supported
- Feature view refresh is asynchronous -- not real-time
- Feature Store (Legacy) is deprecated; migrate to new Feature Store

## Security & Compliance

- **IAM**: Fine-grained access control on Feature Store resources (feature groups, feature views, online stores)
- **Service agents**: Feature view-level service agents can be enabled for per-feature-view BigQuery access control
- **VPC Service Controls**: Supported for Feature Store
- **CMEK**: Supported for Feature Store data encryption
- **Audit logging**: Cloud Audit Logs for Feature Store API calls
- **Data residency**: BigQuery regional/multi-regional storage applies to offline store
- **Knowledge Catalog integration**: Feature metadata tracked for governance and discovery

## Operational Excellence & Reliability

- Feature views handle automatic sync and refresh from BigQuery
- Bigtable online serving provides high availability and horizontal scaling
- Monitor feature freshness via sync status and timestamps
- Use INFORMATION_SCHEMA to track feature metadata and lineage
- Implement feature validation pipelines (data quality checks before serving)
- Version feature tables using time-partitioning for point-in-time correctness

## Best Practices

1. **Use TRANSFORM clause** in BigQuery ML to co-locate preprocessing with model definition -- ensures consistency between training and serving
2. **Register features** in Feature Registry for discoverability and reuse across teams
3. **Design features for both training and serving** -- avoid training-serving skew by using the same transformation logic
4. **Use point-in-time joins** for training data to prevent data leakage
5. **Monitor feature distributions** over time to detect drift
6. **Start simple**: Use BigQuery automatic preprocessing before building custom transform pipelines
7. **Partition feature tables** by time for efficient point-in-time queries
8. **Use Feature Store for online serving** only when you need sub-second latency; batch features can stay in BigQuery
9. **Establish feature ownership** -- each feature group should have a clear owner team
10. **Document features** with descriptions and metadata in the Feature Registry

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **BigQuery ML TRANSFORM** | SQL-native, automatic during predict, no infra | Batch only, no online serving |
| **Vertex AI Feature Store** | Online serving, feature sharing, registry | Requires Bigtable, sync delay |
| **Feature Store (Legacy)** | Established, separate offline store | Deprecated, higher management overhead |
| **Custom Dataflow pipelines** | Full control, streaming | Complex to build and maintain |
| **Feast (open source)** | Portable, multi-cloud | Self-managed, no GCP integration |
| **Tecton** | Advanced feature platform | Third-party cost, vendor lock-in |

## Exam Tips & Pitfalls

1. **TRANSFORM clause is key**: Know that transforms defined in TRANSFORM are automatically applied during ML.PREDICT -- you do NOT need to manually preprocess prediction data
2. **Online vs. Offline**: Feature Store uses BigQuery as the offline store and Bigtable for online serving -- expect questions on when to use each
3. **Feature Store is a metadata layer**: The new Feature Store does NOT copy data to a separate offline store; it reads directly from BigQuery
4. **Feature freshness**: Feature views sync periodically, not in real-time -- understand the latency implications
5. **Legacy vs. New**: Vertex AI Feature Store (Legacy) is deprecated; the exam may test which to choose for new projects
6. **ML.FEATURE_CROSS**: Creates combinations of categorical features -- commonly tested
7. **Automatic preprocessing**: BigQuery ML auto-handles NULLs, one-hot encoding, and standardization for certain model types
8. **Point-in-time correctness**: Critical for training data -- using future feature values causes data leakage
9. **Training-serving skew**: A major MLOps concern -- TRANSFORM clause and Feature Store both help prevent this
10. **Cost awareness**: Online serving (Bigtable) costs significantly more than BigQuery offline storage

## References

- [Vertex AI Feature Store overview](https://docs.cloud.google.com/vertex-ai/docs/featurestore/latest/overview)
- [Feature Store concepts](https://docs.cloud.google.com/vertex-ai/docs/featurestore)
- [Online serving types](https://docs.cloud.google.com/vertex-ai/docs/featurestore/latest/online-serving-types)
- [BigQuery ML feature preprocessing overview](https://docs.cloud.google.com/bigquery/docs/preprocess-overview)
- [BigQuery ML manual preprocessing](https://docs.cloud.google.com/bigquery/docs/manual-preprocessing)
- [BigQuery ML automatic preprocessing](https://docs.cloud.google.com/bigquery/docs/auto-preprocessing)
- [CREATE MODEL TRANSFORM clause](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create#transform)
- [ML.FEATURE_CROSS function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-feature-cross)
- [ML.QUANTILE_BUCKETIZE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-quantile-bucketize)
- [ML.BUCKETIZE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-bucketize)
- [ML.POLYNOMIAL_EXPAND function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-polynomial-expand)
- [BigQuery ML TRANSFORM tutorial](https://docs.cloud.google.com/bigquery/docs/bigqueryml-transform)
