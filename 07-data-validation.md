# Data Validation -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Data validation is a critical practice in data engineering that ensures data meets quality expectations before it is used for analytics, machine learning, or business decisions. Google Cloud provides multiple tools and patterns for data validation across the data lifecycle: **TensorFlow Data Validation (TFDV)** for ML pipeline schema enforcement and anomaly detection, **Dataplex/Knowledge Catalog Auto Data Quality** for rule-based data quality scanning in BigQuery, **Dataplex Data Quality Tasks (CloudDQ)** for YAML-defined quality checks, **Dataform assertions** for inline SQL-based quality testing, and **custom validation in Dataflow** using Apache Beam transforms. Understanding when and how to apply each tool is essential for the Professional Data Engineer certification.

---

## Architecture

### Data Validation Across the Pipeline

```
Sources --> Ingestion --> [Validation] --> Transform --> [Validation] --> Serve --> [Validation]
           (Schema      (Schema          (Assertions,    (Anomaly     (Monitoring,
            enforcement,  checks,          business        detection,    data
            format        data quality     rules,          drift         contracts)
            validation)   scans)           completeness)   detection)
```

### Key Validation Tools on GCP

| Tool | Where It Fits | Best For |
|------|---------------|----------|
| **TFDV (TensorFlow Data Validation)** | ML pipelines (TFX) | Schema inference, anomaly detection, skew/drift detection between training and serving data |
| **Dataplex Auto Data Quality** | BigQuery tables | Rule-based scanning with built-in rules, monitoring, alerting, and managed execution |
| **Dataplex Data Quality Tasks (CloudDQ)** | BigQuery + GCS tables | YAML-defined quality rules, serverless Spark execution, incremental validation |
| **Dataform Assertions** | BigQuery (Dataform workflows) | Inline quality checks during SQL transformations |
| **Dataflow Custom Validation** | Apache Beam pipelines | Real-time and batch validation during ETL/ELT processing |
| **BigQuery Constraints** | BigQuery tables | Primary key and foreign key constraints (informational, not enforced), NOT NULL columns |
| **Great Expectations** | Any data (open-source) | Comprehensive validation framework; can run on Dataproc or Dataflow |

---

## TensorFlow Data Validation (TFDV)

### Overview

TFDV is a library for exploring, validating, and monitoring ML data at scale. It is a core component of **TFX (TensorFlow Extended)** pipelines.

### Key Capabilities

| Capability | Description |
|-----------|-------------|
| **Statistics Generation** | Compute descriptive statistics from datasets using `tfdv.generate_statistics_from_csv()` or `tfdv.generate_statistics_from_tfrecord()` |
| **Schema Inference** | Auto-generate a schema from training data statistics using `tfdv.infer_schema()` -- defines feature types, domains, presence, valency |
| **Anomaly Detection** | Validate data against a schema using `tfdv.validate_statistics()` -- detects missing features, out-of-range values, unexpected types |
| **Training-Serving Skew Detection** | Compare training data distributions with serving data to detect distribution skew |
| **Drift Detection** | Compare consecutive data spans (e.g., day N vs. day N+1) using L-infinity distance (categorical) or Jensen-Shannon divergence (numeric) |
| **Schema Environments** | Define different schemas for training vs. serving (e.g., label column only in training) |

### TFDV Workflow

```python
import tensorflow_data_validation as tfdv

# 1. Generate statistics
train_stats = tfdv.generate_statistics_from_csv(data_location=TRAIN_DATA)

# 2. Infer schema
schema = tfdv.infer_schema(statistics=train_stats)
tfdv.display_schema(schema=schema)

# 3. Validate evaluation data
eval_stats = tfdv.generate_statistics_from_csv(data_location=EVAL_DATA)
anomalies = tfdv.validate_statistics(statistics=eval_stats, schema=schema)
tfdv.display_anomalies(anomalies)

# 4. Configure environments (training vs. serving)
schema.default_environment.append('TRAINING')
schema.default_environment.append('SERVING')
tfdv.get_feature(schema, 'label').not_in_environment.append('SERVING')

# 5. Check for skew and drift
payment_type = tfdv.get_feature(schema, 'payment_type')
payment_type.skew_comparator.infinity_norm.threshold = 0.01
company = tfdv.get_feature(schema, 'company')
company.drift_comparator.infinity_norm.threshold = 0.001

skew_anomalies = tfdv.validate_statistics(
    train_stats, schema,
    previous_statistics=eval_stats,
    serving_statistics=serving_stats
)
```

### Key Design Patterns

- **Auto-generated schema is a starting point** -- Always review and refine the inferred schema.
- **Versioned schemas** -- Check schemas into version control and promote them through the pipeline explicitly.
- **Continuous validation** -- Run TFDV in production to detect data drift early.
- **Schema environments** -- Use `not_in_environment` to handle features that differ between training and serving.
- **Threshold tuning** -- Set skew/drift thresholds iteratively based on domain knowledge.

---

## Dataplex Auto Data Quality

### Overview

Dataplex (Knowledge Catalog) Auto Data Quality provides managed, rule-based data quality scanning for BigQuery and Iceberg REST Catalog tables. It runs in a Google-managed tenant project (no infrastructure setup needed).

### Key Features

| Feature | Description |
|---------|-------------|
| **Built-in Rules** | Non-null, uniqueness, set/range checks, regex patterns, SQL expressions, row-level and aggregate-level rules |
| **Rule Recommendations** | Auto-generate rules from data profiling scan results |
| **Data Quality Scan** | A managed job that evaluates rules against a table |
| **Dimensions** | Rules are grouped by dimension: Freshness, Volume, Completeness, Validity, Consistency, Accuracy, Uniqueness |
| **Monitoring & Alerting** | Cloud Logging integration, email notifications, quality score thresholds |
| **Failed Records Query** | Auto-generated query to retrieve rows that failed validation |
| **Rules as Code** | Manage rules in YAML/JSON and deploy via Terraform or API |
| **Reusable Rule Templates** | Create templates for common patterns (email validation, FK checks) and share across scans |

### Quality Score

Each scan produces a **data quality score** (0-100%) at the table level and per dimension. You can set alerts when the score drops below a threshold.

### Rule Types

| Rule Type | Example |
|-----------|---------|
| `NON_NULL_EXPECTATION` | Column must not contain nulls |
| `SET_EXPECTATION` | Column values must be in a defined set |
| `RANGE_EXPECTATION` | Numeric column must be within min/max range |
| `REGEX_EXPECTATION` | Column must match a regex pattern |
| `UNIQUENESS_EXPECTATION` | Column values must be unique |
| `STATISTIC_RANGE_EXPECTATION` | Aggregate statistics must be within range |
| `ROW_CONDITION_EXPECTATION` | Custom SQL expression must be true for each row |
| `TABLE_CONDITION_EXPECTATION` | Custom SQL expression must be true at table level |
| `SQL_ASSERTION` | Custom SQL query that must return zero rows |

### Limitations

- Rule recommendations not supported in gcloud CLI
- Fixed dimension names (7 predefined); custom names available via API/CLI
- Max 1000 rules per scan
- Column-level scores only via API
- Only BigQuery and Iceberg REST Catalog tables supported

---

## Dataplex Data Quality Tasks (CloudDQ)

### Overview

A legacy (but still supported) offering based on the open-source [CloudDQ](https://github.com/GoogleCloudPlatform/cloud-data-quality) engine. Uses YAML specification files stored in GCS to define quality rules, which are converted to BigQuery SQL and executed via serverless Spark.

### Key Features

- Customizable YAML syntax for rule definitions
- Serverless execution (no infrastructure setup)
- Zero-copy; rules pushed down to BigQuery as SQL
- Schedulable via Knowledge Catalog scheduler or external orchestrators (Airflow)
- Results stored in a BigQuery table
- Incremental validations (only validate new partitions)

### YAML Structure

```yaml
row_filters:
  NONE:
    filter_sql_expr: |- 
      True

rules:
  VALUE_ZERO_OR_POSITIVE:
    rule_type: CUSTOM_SQL_EXPR
    dimension: correctness
    params:
      custom_sql_expr: |-
        $column >= 0
  
  VALID_ITEM_ID:
    rule_type: REGEX
    dimension: conformance
    params:
      pattern: |-
        [A-Z]{5}[0-9]{15}

rule_bindings:
  TRANSACTION_AMOUNT_VALID:
    entity_uri: bigquery://projects/PROJECT/datasets/DATASET/tables/TABLE
    column_id: amount
    row_filter_id: NONE
    rule_ids:
      - VALUE_ZERO_OR_POSITIVE
```

### Recommendation

Google recommends migrating to **Auto Data Quality** for new implementations, as it provides a fully managed experience with a richer feature set.

---

## Dataform Assertions

### Overview

Dataform provides built-in assertions that run automatically after table creation within Dataform SQL workflows.

### Assertion Types

| Type | Description |
|------|-------------|
| `nonNull` | Specified columns must not contain NULL values |
| `uniqueKey` | Specified column(s) must have unique values |
| `uniqueKeys` | Multiple key combinations must be unique |
| `rowConditions` | Custom SQL conditions that must be true for all rows |
| **Custom assertions** | Standalone `.sqlx` files with `type: "assertion"` that return failing rows |

### Example

```sql
config {
  type: "table",
  assertions: {
    uniqueKey: ["user_id"],
    nonNull: ["user_id", "customer_id", "email"],
    rowConditions: [
      'signup_date is null or signup_date > "2022-01-01"',
      'email like "%@%.%"'
    ]
  }
}
SELECT ...
```

### Key Behavior

- Assertions run **after** the table is created, not before.
- A failed assertion does **not** roll back the table creation.
- To block downstream actions on assertion failure, add the assertion as an explicit dependency of the downstream action.
- Custom assertions (`type: "assertion"`) are standalone files that return rows violating the condition.

---

## Data Validation in Dataflow (Apache Beam)

### Patterns

| Pattern | Description |
|---------|-------------|
| **Schema validation** | Validate incoming records against an expected schema (e.g., Avro, JSON Schema) using `ParDo` |
| **Dead-letter queue** | Route invalid records to a separate PCollection/sink for analysis; continue processing valid records |
| **Custom DoFn validation** | Apply business rules in a `DoFn` (null checks, range checks, format validation) |
| **Side outputs** | Use `TupleTag` to separate valid and invalid records |
| **TFDV integration** | Run TFDV within a Beam pipeline for schema validation at scale |
| **Windowed validation** | Aggregate validation metrics per window for streaming quality monitoring |

### Example: Dead-Letter Pattern

```python
class ValidateRecord(beam.DoFn):
    def process(self, element):
        if element['amount'] is not None and element['amount'] >= 0:
            yield element
        else:
            yield beam.pvalue.TaggedOutput('dead_letter', element)

results = (
    pipeline
    | 'Read' >> beam.io.ReadFromPubSub(...)
    | 'Validate' >> beam.ParDo(ValidateRecord())
        .with_outputs('dead_letter', main='valid')
)

results.valid | 'Write Valid' >> beam.io.WriteToBigQuery(...)
results.dead_letter | 'Write Invalid' >> beam.io.WriteToBigQuery(dead_letter_table)
```

---

## BigQuery Native Validation

### Constraints

| Constraint | Behavior |
|-----------|----------|
| `NOT NULL` | Enforced; rejects rows with NULL values in the column |
| `PRIMARY KEY` | Informational only; NOT enforced but used by query optimizer |
| `FOREIGN KEY` | Informational only; NOT enforced but used by query optimizer |

### Column-Level Security

- **Policy tags** enforce column-level access control.
- **Data masking** can be applied via policy tags to redact sensitive data.

### Data Profiling

- **Dataplex Data Profiling** scans compute statistics, distributions, and patterns for BigQuery columns.
- Profile results can be used to auto-generate data quality rules.

---

## Tradeoffs

| Tool | Strengths | Weaknesses |
|------|-----------|------------|
| **TFDV** | ML-specific (schema, skew, drift); integrates with TFX | Python only; primarily for ML pipelines |
| **Auto Data Quality** | Managed, rich rules, monitoring, alerts, rules-as-code | BigQuery/Iceberg only; max 1000 rules |
| **CloudDQ Tasks** | YAML-based, open-source, incremental | Legacy; being superseded by Auto DQ |
| **Dataform Assertions** | Inline with SQL transforms; zero additional cost | BigQuery only; post-creation (no prevention); limited to SQL |
| **Dataflow Validation** | Real-time; custom logic; dead-letter pattern | Requires coding; no declarative rule engine |
| **BigQuery Constraints** | Simple, native | PK/FK not enforced; only NOT NULL is enforced |

---

## Pricing & Cost Optimization

| Tool | Cost |
|------|------|
| **TFDV** | Free (open-source library); compute costs on Dataflow/Dataproc if run at scale |
| **Auto Data Quality** | Knowledge Catalog scan costs (BigQuery query costs + tenant project compute); no charge for organizer/scheduler |
| **CloudDQ Tasks** | BigQuery query costs + Managed Service for Apache Spark (serverless Spark) costs |
| **Dataform Assertions** | Free (included in BigQuery query costs) |
| **Dataflow Validation** | Included in Dataflow job costs (vCPU, memory) |

### Optimization Tips

1. **Use incremental validations** -- Only validate new data partitions to reduce BigQuery scan costs.
2. **Sample data** for profiling and initial rule development.
3. **Use Auto DQ rule recommendations** based on profiling scans to avoid manual rule authoring.
4. **Combine validation with transformation** -- In Dataform, add assertions inline with table definitions. In Dataflow, validate within the same pipeline.
5. **Set appropriate thresholds** -- Don't fail on minor deviations; use percentage-based thresholds.
6. **Use BigQuery reservations** for predictable DQ scanning costs.

---

## Limitations & Quotas

| Tool | Key Limitations |
|------|----------------|
| **TFDV** | Best suited for structured/tabular data; schema inference is best-effort; requires manual refinement |
| **Auto Data Quality** | Max 1000 rules per scan; BigQuery and Iceberg only; column-level scores only via API |
| **CloudDQ Tasks** | Legacy; serverless Spark execution adds startup latency |
| **Dataform Assertions** | Post-creation only; no rollback on failure; SQL-based only |
| **Dataflow Validation** | Custom code required; no declarative rule engine |
| **BigQuery PK/FK** | NOT enforced; informational only for query optimization |

---

## Security & Compliance

### Data Quality as a Compliance Control

- Regulatory frameworks (GDPR, CCPA, SOX) often require data quality measures.
- Data quality results can be stored, tagged, and audited in Dataplex/Data Catalog.
- Quality scores and rule results can be monitored and alerted via Cloud Logging.

### Data Contracts

A **data contract** is a formal agreement between data producers and consumers about data quality expectations:

| Contract Element | Implementation on GCP |
|-----------------|----------------------|
| Schema | BigQuery schema, TFDV schema, Avro/Protobuf schema |
| Quality rules | Dataplex Auto DQ rules, Dataform assertions |
| Freshness SLA | Dataplex freshness dimension, Cloud Monitoring alerts |
| Completeness | Non-null rules, row count expectations |
| Ownership | Data Catalog business context, Dataplex governance |

### Schema Enforcement

| Layer | Mechanism |
|-------|-----------|
| **Ingestion** | Pub/Sub schemas (Avro, Protobuf), BigQuery schema on load |
| **Processing** | Dataflow schema validation, TFDV in TFX |
| **Storage** | BigQuery table schema, NOT NULL constraints |
| **Serving** | BigQuery views with validation logic, policy tags |

---

## Operational Excellence & Reliability

### Validation Pipeline Patterns

1. **Gate pattern** -- Validation runs as a gate between pipeline stages; downstream processing is blocked until validation passes.
2. **Monitor pattern** -- Validation runs in parallel with the main pipeline; alerts on failures but does not block.
3. **Dead-letter pattern** -- Invalid records are diverted to a separate destination; valid records continue through the pipeline.
4. **Reconciliation pattern** -- Compare source and destination counts/checksums after a pipeline run.

### Monitoring & Alerting

- **Dataplex Cloud Logging** -- `data_scan` and `data_quality_scan_rule_result` log entries for every quality scan.
- **Email notifications** -- Configure alerts for quality score drops, job failures, or job completions.
- **Cloud Monitoring dashboards** -- Create custom dashboards for data quality metrics.
- **TFDV** -- Integrate anomaly detection results into your CI/CD pipeline for ML models.

---

## Best Practices

1. **Validate early and often** -- Add validation at ingestion, transformation, and serving layers.
2. **Use the right tool for the job** -- TFDV for ML pipelines, Auto DQ for BigQuery quality, Dataform assertions for SQL transforms, Dataflow for real-time validation.
3. **Define data contracts** between producers and consumers with explicit schema, quality rules, and SLAs.
4. **Version your schemas** -- Check TFDV schemas and DQ rule YAML files into version control.
5. **Automate quality scans** -- Schedule Auto DQ scans or CloudDQ tasks to run after every data load.
6. **Use profiling to discover rules** -- Run Dataplex data profiling first, then use rule recommendations.
7. **Handle invalid data gracefully** -- Use dead-letter queues in Dataflow; don't silently drop records.
8. **Monitor quality trends** -- Track quality scores over time to detect gradual degradation.
9. **Use incremental validation** for large tables to minimize costs and execution time.
10. **Document validation rules** alongside the data they protect using Data Catalog tags or Dataplex metadata.

---

## Alternatives & Comparison

| Feature | TFDV | Auto Data Quality | CloudDQ Tasks | Dataform | Great Expectations | Soda |
|---------|------|-------------------|---------------|----------|--------------------|------|
| Rule types | Schema, skew, drift | 8+ built-in + custom SQL | Custom YAML rules | SQL assertions | 300+ expectations | 40+ checks |
| Managed | Library (run anywhere) | Fully managed | Serverless Spark | Fully managed | Self-managed | SaaS/self-managed |
| Target data | Any structured data | BigQuery, Iceberg | BigQuery, GCS | BigQuery | Any | Any |
| ML-specific | Yes (skew, drift, schema environments) | No | No | No | Partial | No |
| Scheduling | Via TFX/Airflow | Built-in | Built-in/Airflow | Built-in | External | Built-in |
| Alerting | Custom | Cloud Logging + email | Custom | Execution logs | Custom | Built-in |
| Cost | Free (open source) | BQ + scan costs | BQ + Spark costs | Free (BQ only) | Free (open source) | Tiered pricing |

---

## Exam Tips & Pitfalls

1. **TFDV is for ML pipelines** -- If the question mentions training/serving skew, schema inference for ML features, or TFX pipeline, the answer is TFDV.
2. **Auto Data Quality vs. CloudDQ Tasks** -- Auto DQ is the newer, recommended approach. CloudDQ Tasks are YAML-based and use serverless Spark. Know both exist but Auto DQ is preferred.
3. **Dataform assertions are post-creation** -- They do NOT prevent bad data from being written. They detect quality issues after the fact. To block downstream processing, make the assertion a dependency.
4. **BigQuery PK/FK are NOT enforced** -- This is a common exam pitfall. They are informational for the query optimizer only. Only `NOT NULL` is enforced.
5. **Dead-letter queue pattern** -- The standard pattern for handling invalid records in Dataflow/Beam pipelines. Expect exam questions about routing bad data.
6. **Schema enforcement at ingestion** -- Use Pub/Sub schemas (Avro/Protobuf) to enforce schemas at the message level before data reaches Dataflow or BigQuery.
7. **Data contracts** -- An emerging concept. Know that they combine schema, quality rules, SLAs, and ownership metadata.
8. **TFDV skew detection types** -- Schema skew (different schemas), feature skew (different feature values), distribution skew (different distributions). Know all three.
9. **TFDV uses L-infinity distance** for categorical drift and **Jensen-Shannon divergence** for numeric drift.
10. **Dataplex dimensions** -- Freshness, Volume, Completeness, Validity, Consistency, Accuracy, Uniqueness. Know these for data quality governance questions.
11. **Incremental validation** -- Both CloudDQ and Auto DQ support validating only new data partitions. Important for cost optimization questions.
12. **Data profiling feeds quality rules** -- Dataplex data profiling generates statistics that can automatically suggest quality rules. This is the recommended workflow.

---

## References

- [TensorFlow Data Validation Guide](https://www.tensorflow.org/tfx/guide/tfdv)
- [TFDV Tutorial](https://www.tensorflow.org/tfx/tutorials/data_validation/tfdv_basic)
- [TFDV Get Started](https://www.tensorflow.org/tfx/data_validation/get_started)
- [Auto Data Quality Overview](https://docs.cloud.google.com/dataplex/docs/auto-data-quality-overview)
- [Use Auto Data Quality](https://docs.cloud.google.com/dataplex/docs/use-auto-data-quality)
- [Reuse Data Quality Rules](https://docs.cloud.google.com/dataplex/docs/reuse-data-quality-rules)
- [Data Quality Tasks Overview (CloudDQ)](https://docs.cloud.google.com/dataplex/docs/data-quality-tasks-overview)
- [Check Data Quality (CloudDQ)](https://docs.cloud.google.com/dataplex/docs/check-data-quality)
- [Manage Data Quality Rules as Code](https://docs.cloud.google.com/dataplex/docs/manage-data-quality-rules-as-code)
- [Data Profiling Overview](https://docs.cloud.google.com/dataplex/docs/data-profiling-overview)
- [Dataform Assertions](https://docs.cloud.google.com/dataform/docs/assertions)
- [BigQuery Constraints](https://docs.cloud.google.com/bigquery/docs/information-schema-table-constraints)
- [CDMC Framework on GCP (Data Quality Control)](https://docs.cloud.google.com/docs/security/implement-cdmc-framework)
- [Knowledge Catalog Pricing](https://cloud.google.com/dataplex/pricing)
- [CloudDQ Open Source](https://github.com/GoogleCloudPlatform/cloud-data-quality)
