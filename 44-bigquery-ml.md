# 44. BigQuery ML

## Executive Summary

BigQuery ML enables data analysts and data scientists to build, train, evaluate, and deploy machine learning models directly within BigQuery using SQL. It eliminates the need to move data to a separate ML framework, supports a wide range of model types (from linear regression to deep neural networks, time series, and remote LLMs), and integrates with Vertex AI for model registration and serving. The TRANSFORM clause ensures consistent feature engineering between training and prediction. BigQuery ML is a high-frequency topic on the Professional Data Engineer exam.

## Architecture

### BigQuery ML Workflow

```
1. CREATE MODEL (train)
    |
    v
2. ML.EVALUATE (evaluate)
    |
    v
3. ML.PREDICT (predict/infer)
    |
    v
4. EXPORT MODEL (optional: export to GCS)
    |
    v
5. Register in Vertex AI Model Registry (optional)
```

### Supported Model Types

#### Internally Trained Models (Built-in)

| Category | Model Type | model_type Value | Use Case |
|---|---|---|---|
| **Supervised** | Linear Regression | `LINEAR_REG` | Predict numerical values |
| | Logistic Regression | `LOGISTIC_REG` | Binary/multi-class classification (up to 50 classes) |
| | Boosted Trees (XGBoost) | `BOOSTED_TREE_CLASSIFIER` / `BOOSTED_TREE_REGRESSOR` | Classification/regression with tree ensembles |
| | Random Forest | `RANDOM_FOREST_CLASSIFIER` / `RANDOM_FOREST_REGRESSOR` | Classification/regression with random forests |
| | DNN | `DNN_CLASSIFIER` / `DNN_REGRESSOR` | Deep neural network classification/regression |
| | Wide & Deep | `WIDE_AND_DEEP_CLASSIFIER` / `WIDE_AND_DEEP_REGRESSOR` | Combines memorization (wide) and generalization (deep) |
| | AutoML Tables | `AUTOML_CLASSIFIER` / `AUTOML_REGRESSOR` | Automated ML (runs in Vertex AI) |
| **Unsupervised** | K-means | `KMEANS` | Clustering/segmentation |
| | Matrix Factorization | `MATRIX_FACTORIZATION` | Recommendations |
| | PCA | `PCA` | Dimensionality reduction |
| | Autoencoder | `AUTOENCODER` | Anomaly detection, embeddings |
| **Time Series** | ARIMA_PLUS | `ARIMA_PLUS` | Forecasting, anomaly detection |
| | ARIMA_PLUS_XREG | `ARIMA_PLUS_XREG` | Multivariate time series forecasting |
| **Other** | Contribution Analysis | `CONTRIBUTION_ANALYSIS` | Dimensional impact analysis |
| | Transform-only | `TRANSFORM_ONLY` | Feature transformation artifact |

#### Imported Models

| Format | Description |
|---|---|
| TensorFlow | TF SavedModel format |
| TensorFlow Lite | TFLite models |
| ONNX | Models from PyTorch, scikit-learn, etc. |
| XGBoost | XGBoost booster format |

#### Remote Models

Remote models reference external endpoints:
- **Google models in Vertex AI**: Gemini, text-embedding, PaLM, etc.
- **Hosted models in Vertex AI**: Custom models deployed to Vertex AI endpoints
- **Cloud AI services**: Cloud Vision, Cloud NLP, Cloud Translation, etc.

```sql
-- Remote model pointing to a Vertex AI endpoint
CREATE OR REPLACE MODEL `project.dataset.my_remote_model`
INPUT (text STRING)
OUTPUT (scores ARRAY<FLOAT64>)
REMOTE WITH CONNECTION `project.region.connection_name`
OPTIONS(
  ENDPOINT = 'https://us-central1-aiplatform.googleapis.com/v1/projects/PROJECT/locations/us-central1/endpoints/ENDPOINT_ID'
)
```

### CREATE MODEL Syntax

```sql
CREATE [OR REPLACE] MODEL [IF NOT EXISTS] `project.dataset.model_name`
[TRANSFORM (transform_clause)]
[INPUT (input_clause)]
[OUTPUT (output_clause)]
[REMOTE WITH CONNECTION `connection_name`]
OPTIONS(
  model_type = 'MODEL_TYPE',
  input_label_cols = ['label_column'],
  -- Training options
  data_split_method = 'AUTO_SPLIT',
  data_split_eval_fraction = 0.2,
  max_iterations = 20,
  learn_rate = 0.1,
  -- Hyperparameter tuning
  num_trials = 20,
  max_parallel_trials = 5,
  hparam_tuning_objectives = ['roc_auc'],
  -- ... many more options per model type
) AS
SELECT * FROM training_data
```

### TRANSFORM Clause (Critical for Exam)

```sql
CREATE OR REPLACE MODEL `project.dataset.mymodel`
TRANSFORM(
  ML.FEATURE_CROSS(STRUCT(f1, f2)) AS cross_f,
  ML.QUANTILE_BUCKETIZE(f3) OVER() AS buckets,
  ML.STANDARD_SCALER(f4) OVER() AS scaled_f4,
  label_col
)
OPTIONS(model_type='linear_reg', input_label_cols=['label_col'])
AS SELECT * FROM t
```

**Key TRANSFORM rules:**
- Only output columns from TRANSFORM are used in training
- During ML.PREDICT, only raw input columns are needed -- transforms are auto-applied
- Statistics (e.g., quantile boundaries, mean/stdev) are stored with the model
- Label column must appear untransformed
- data_split_col must appear untransformed
- No aggregation functions, UDFs, or subqueries allowed inside TRANSFORM

### ML.PREDICT Function

```sql
SELECT *
FROM ML.PREDICT(
  MODEL `project.dataset.model_name`,
  (SELECT f1, f2, f3 FROM input_data),
  STRUCT(
    0.7 AS threshold,              -- Binary classification cutoff
    FALSE AS keep_original_columns, -- PCA only
    2 AS trial_id                   -- Use specific HP tuning trial
  )
)
```

### ML.EVALUATE Function

```sql
-- Auto-evaluation (uses data split from training)
SELECT * FROM ML.EVALUATE(MODEL `project.dataset.model_name`)

-- Evaluate on custom dataset
SELECT * FROM ML.EVALUATE(
  MODEL `project.dataset.model_name`,
  (SELECT * FROM test_data),
  STRUCT(0.5 AS threshold)
)
```

### Automatic Evaluation During CREATE MODEL

| Model Type | Evaluation Data |
|---|---|
| K-means, PCA, Autoencoder, ARIMA_PLUS | Entire input dataset |
| Linear/logistic regression, boosted tree, DNN, etc. | Reserved eval dataset (DATA_SPLIT_METHOD) |
| AutoML Tables | Vertex AI managed split |

## Tradeoffs

| Advantage | Limitation |
|---|---|
| SQL-native -- no Python/Java needed | Limited to supported model types |
| Data stays in BigQuery -- no data movement | No GPU/TPU for built-in models |
| Fast iteration -- CREATE MODEL in minutes | Less control than custom training |
| Automatic preprocessing | Data size quotas per project |
| Integrated hyperparameter tuning | HP tuning less sophisticated than Vertex AI |
| TRANSFORM ensures training-serving consistency | No streaming inference |
| Can import TF/ONNX/XGBoost models | Imported models have format constraints |
| Remote models access Vertex AI LLMs via SQL | Remote models add latency + connection setup |

## Pricing & Cost Optimization

| Operation | Pricing |
|---|---|
| **CREATE MODEL (built-in)** | BigQuery compute pricing (on-demand or editions) |
| **CREATE MODEL (AutoML)** | Vertex AI training pricing |
| **ML.PREDICT / ML.EVALUATE** | BigQuery compute pricing |
| **Remote model inference** | BigQuery compute + Vertex AI inference |
| **EXPORT MODEL** | BigQuery compute + GCS storage |
| **Storage** | Standard BigQuery storage rates |

**Cost optimization:**
1. Use `dry_run` to estimate CREATE MODEL data processing
2. Use `DATA_SPLIT_METHOD = 'NO_SPLIT'` for production retraining (train on all data)
3. Limit `NUM_TRIALS` for hyperparameter tuning
4. Use `MAX_ITERATIONS` to cap training time
5. Use on-demand pricing for experimentation, editions for production
6. Clean up unused models to avoid storage costs

## Limitations & Quotas

- BigQuery ML enforces quotas on a per-project basis
- Model names must be unique per dataset (same naming rules as tables)
- Model name max 1,024 characters, alphanumeric and underscores
- Labels can have up to 50 unique values for logistic regression
- ARIMA is deprecated -- use ARIMA_PLUS
- No model weights function for Boosted Tree, Random Forest, DNN, Wide-and-Deep, AutoML
- AutoML models cannot be exported to see weights
- Standard editions do not support vector index with VECTOR_SEARCH

## Security & Compliance

- **IAM**: BigQuery dataset-level permissions control model access
- **CMEK**: Models encrypted with customer-managed keys
- **VPC Service Controls**: BigQuery supports VPC-SC perimeters
- **Audit logging**: All model operations logged
- **Data governance**: Models governed by same policies as BigQuery tables
- **Remote model connections**: CLOUD_RESOURCE connection requires Vertex AI User role on service account

## Operational Excellence & Reliability

- **ML.TRAINING_INFO**: View training loss curve and metrics per iteration
- **ML.FEATURE_INFO**: Inspect feature statistics and importance
- **ML.TRIAL_INFO**: Compare hyperparameter tuning trials
- **ML.WEIGHTS / ML.CENTROIDS**: Inspect model internals
- **EXPORT MODEL**: Export to GCS for deployment outside BigQuery
- **Model Registry integration**: Register BigQuery ML models in Vertex AI Model Registry
- **Scheduled queries**: Automate periodic model retraining

## Best Practices

1. **Always use TRANSFORM** for feature engineering -- ensures consistency between training and prediction
2. **Start with linear/logistic regression** as baselines before trying complex models
3. **Use AUTO_SPLIT** for initial experiments; switch to CUSTOM split for production
4. **Enable hyperparameter tuning** with NUM_TRIALS for better model quality
5. **Check ML.EVALUATE** before deploying any model
6. **Use ML.EXPLAIN_PREDICT** for model interpretability (supported for select model types)
7. **Export models** to Vertex AI Model Registry for production serving
8. **Use remote models** to access LLMs (Gemini) and embedding models via SQL
9. **Monitor ML.TRAINING_INFO** to detect convergence issues
10. **Version models** by including timestamps or version numbers in model names

## Alternatives & Comparison

| Feature | BigQuery ML | Vertex AI AutoML | Vertex AI Custom Training |
|---|---|---|---|
| **Language** | SQL | No-code (console) | Python/custom |
| **Data movement** | None | May require export | May require export |
| **Model types** | 15+ built-in | Preset objectives | Unlimited |
| **GPU/TPU** | No (built-in) | Managed | Full control |
| **HP tuning** | NUM_TRIALS | Automatic | Full control |
| **TRANSFORM** | Yes | N/A | Manual |
| **Cost** | BigQuery compute | Per node-hour | Per machine-hour |
| **Time to model** | Minutes | Hours | Days |

## Exam Tips & Pitfalls

1. **TRANSFORM is auto-applied**: During ML.PREDICT, you pass raw columns; transforms are automatically restored. This is heavily tested.
2. **ARIMA vs. ARIMA_PLUS**: ARIMA is deprecated; always choose ARIMA_PLUS for time series
3. **Remote models need connections**: CREATE MODEL with REMOTE WITH CONNECTION requires a CLOUD_RESOURCE connection and granting Vertex AI User role to the connection's service account
4. **Model types to memorize**: LINEAR_REG, LOGISTIC_REG, BOOSTED_TREE, RANDOM_FOREST, DNN, WIDE_AND_DEEP, KMEANS, MATRIX_FACTORIZATION, PCA, AUTOENCODER, ARIMA_PLUS, AUTOML
5. **ML.EVALUATE with no data**: Returns metrics from automatic evaluation during CREATE MODEL
6. **Data split matters**: AUTO_SPLIT is default; RANDOM splits randomly; SEQ splits sequentially; CUSTOM uses data_split_col
7. **Imported models**: TensorFlow, ONNX, XGBoost, TFLite can be imported -- inference runs in BigQuery
8. **Remote models**: Inference runs in Vertex AI (not BigQuery) -- SQL is just the interface
9. **ML.EXPLAIN_PREDICT**: Provides feature attributions (Shapley values) for interpretability
10. **ML.FORECAST**: Use with ARIMA_PLUS models for time series forecasting (not ML.PREDICT)
11. **input_label_cols**: Specify the label column(s) for supervised models
12. **50-class limit**: Logistic regression supports up to 50 unique label values
13. **AutoML in BigQuery ML**: Uses Vertex AI under the hood -- creates a Vertex AI training job

## References

- [BigQuery ML introduction](https://docs.cloud.google.com/bigquery/docs/bqml-introduction)
- [CREATE MODEL statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create)
- [ML.PREDICT function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
- [ML.EVALUATE function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-evaluate)
- [End-to-end ML model journeys](https://docs.cloud.google.com/bigquery/docs/e2e-journey)
- [BigQuery ML inference overview](https://docs.cloud.google.com/bigquery/docs/inference-overview)
- [BigQuery ML model weights overview](https://docs.cloud.google.com/bigquery/docs/weights-overview)
- [BigQuery ML evaluation overview](https://docs.cloud.google.com/bigquery/docs/evaluate-overview)
- [Hyperparameter tuning in BigQuery ML](https://docs.cloud.google.com/bigquery/docs/hp-tuning-overview)
- [Feature preprocessing overview](https://docs.cloud.google.com/bigquery/docs/preprocess-overview)
- [Remote models over Google models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model)
- [Remote models over custom endpoints](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model-https)
- [BigQuery ML quotas](https://docs.cloud.google.com/bigquery-ml/quotas)
- [Export model](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-export-model)
