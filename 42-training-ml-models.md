# 42. Training Machine Learning Models on GCP

## Executive Summary

GCP offers multiple training approaches across the ML expertise spectrum: **AutoML** (no-code), **BigQuery ML** (SQL-based), **Vertex AI Serverless Training** (custom code, managed infra), **Vertex AI Training Clusters** (reserved high-performance compute), and **Ray on Vertex AI** (distributed computing framework). Each approach differs in expertise required, control, scalability, and cost. The exam tests your ability to choose the right training method based on the scenario's constraints -- team expertise, data size, model complexity, and latency requirements.

## Architecture

### Training Methods Comparison

| Method | Expertise | Code Required | Control | Infra Management | Best For |
|---|---|---|---|---|---|
| **AutoML** | None | No (codeless) | Limited | Fully managed | Prototyping, teams without ML expertise |
| **BigQuery ML** | SQL | SQL only | Limited | Fully managed | SQL-centric teams, tabular data |
| **Serverless Training** | High | Python/custom | Full | Google-managed provisioning | Experimentation, custom models |
| **Training Clusters** | High | Python/custom | Maximum | Reserved resources | Large-scale, mission-critical training |
| **Ray on Vertex AI** | Moderate | Python/Ray | Significant | Managed Ray clusters | Distributed workloads, Ray ecosystem |

### BigQuery ML Training

```sql
CREATE OR REPLACE MODEL `project.dataset.model_name`
OPTIONS(
  model_type = 'BOOSTED_TREE_CLASSIFIER',
  input_label_cols = ['label'],
  data_split_method = 'AUTO_SPLIT',
  num_trials = 20,          -- hyperparameter tuning
  max_parallel_trials = 5
) AS
SELECT * FROM `project.dataset.training_data`
```

**Key characteristics:**
- Training happens inside BigQuery using BigQuery compute
- No data movement required -- data stays in BigQuery
- Fast iteration with SQL
- Supports hyperparameter tuning via `NUM_TRIALS`
- Automatic data splitting (train/eval/test)

### Vertex AI Custom Training Architecture

```
Training Code (Container)
    |
    v
CustomJob / TrainingPipeline / HyperparameterTuningJob
    |
    v
Worker Pool Specs:
  [0] Primary/Chief (required, replica_count=1)
  [1] Workers (optional)
  [2] Parameter Servers / Reduction Server (optional)
  [3] Evaluators (optional)
    |
    v
Compute Engine VMs (with optional GPUs/TPUs)
    |
    v
Model artifacts --> Cloud Storage --> Model Registry
```

### Distributed Training

Vertex AI supports distributed training via **worker pools**:

| Worker Pool | Position | Role |
|---|---|---|
| `workerPoolSpecs[0]` | Primary/Chief | Coordinates all replicas (required, count=1) |
| `workerPoolSpecs[1]` | Workers | Training replicas |
| `workerPoolSpecs[2]` | Parameter Servers / Reduction Server | Parameter distribution |
| `workerPoolSpecs[3]` | Evaluators | Model evaluation during training |

**TF_CONFIG environment variable** is automatically set by Vertex AI for distributed TensorFlow training, containing cluster topology and task assignments. Use `tf.distribute.Strategy` (e.g., `MultiWorkerMirroredStrategy`, `ParameterServerStrategy`) rather than parsing TF_CONFIG directly.

### Hyperparameter Tuning

```
StudySpec:
  metrics:
    - metricId: "accuracy"
      goal: MAXIMIZE
  parameters:
    - parameterId: "learning_rate"
      doubleValueSpec: {min: 0.001, max: 0.1}
      scaleType: UNIT_LOG_SCALE
    - parameterId: "batch_size"
      discreteValueSpec: {values: [32, 64, 128, 256]}

HyperparameterTuningJob:
  maxTrialCount: 50
  parallelTrialCount: 5
  searchAlgorithm: ALGORITHM_UNSPECIFIED (Bayesian default)
```

**Search algorithms:**
- **Bayesian optimization** (default): Smart search, learns from previous trials
- **Grid search**: Exhaustive, good for small parameter spaces
- **Random search**: Random sampling, good baseline

**Parameter types:**
- `doubleValueSpec`: Continuous floating-point
- `integerValueSpec`: Integer values
- `categoricalValueSpec`: Categorical choices
- `discreteValueSpec`: Discrete numeric values

**Scale types:** `UNIT_LINEAR_SCALE`, `UNIT_LOG_SCALE`, `UNIT_REVERSE_LOG_SCALE`

## Tradeoffs

| Dimension | AutoML | BigQuery ML | Custom Training |
|---|---|---|---|
| **Time to first model** | Hours | Minutes | Days/weeks |
| **Model quality ceiling** | Good | Moderate-Good | Best (unlimited) |
| **Data size limits** | Yes (varies) | Yes (quotas) | No |
| **Hyperparameter tuning** | Automatic | Supported (NUM_TRIALS) | Full control |
| **GPU/TPU support** | Managed | N/A | Full control |
| **Export/portability** | Limited | Export to GCS (TF, XGBoost) | Full control |
| **Cost** | Higher per hour | Cheapest (BigQuery slots) | Variable |
| **Distributed training** | Managed | N/A | Full control |

## Pricing & Cost Optimization

### BigQuery ML
- Uses BigQuery compute pricing (on-demand or editions/slots)
- No separate ML training charges
- Dry run available to estimate data processed

### AutoML
- Charged per node-hour of training
- Budget for training hours is configurable
- Early stopping available to reduce cost

### Vertex AI Custom Training
- Charged per machine-hour (VM type + accelerators)
- Serverless: pay only during job execution
- Training clusters: pay for reserved capacity (guaranteed availability)

**Cost optimization strategies:**
1. Start with AutoML/BQML for baseline, then invest in custom training
2. Use preemptible/spot VMs for training (70% cheaper, may be interrupted)
3. Right-size machine types -- start small, scale up as needed
4. Use early stopping to avoid wasted training epochs
5. Set parallel trial limits in hyperparameter tuning to control costs
6. Use Reduction Server for large distributed jobs (reduces network overhead)
7. Export BigQuery ML models instead of retraining in Vertex AI when possible

## Limitations & Quotas

### BigQuery ML
- Model types limited to built-in algorithms + imported models + remote models
- Data size quotas per project
- Limited control over training infrastructure
- No GPU/TPU support for built-in models

### AutoML
- Predefined objectives only (classification, regression, forecasting, etc.)
- Cannot modify hyperparameter values manually
- Data size limitations vary by data type
- Training budget specified in node-hours

### Vertex AI Custom Training
- Max 4 worker pools per job
- Primary replica count must be 1
- Region-specific GPU/TPU availability
- Serverless training subject to quota limits
- Training clusters require capacity reservation

### Hyperparameter Tuning
- Max trials and parallel trials configurable
- Each trial runs a full training job (cost multiplier)
- Bayesian optimization works best with sequential trials (fewer parallel)
- Use `cloudml-hypertune` Python package to report metrics

## Security & Compliance

- **VPC peering**: Custom training jobs can run within a VPC for network isolation
- **CMEK**: Training data and model artifacts encrypted with customer-managed keys
- **Service accounts**: Custom service accounts for training jobs
- **IAM roles**: `roles/aiplatform.user` for training job submission
- **Private endpoints**: Training within private network (no public IP)
- **Audit logging**: Cloud Audit Logs for all training operations
- **Data residency**: Training jobs run in specified regions

## Operational Excellence & Reliability

- **Training pipelines**: Use Vertex AI Pipelines (Kubeflow) for reproducible training workflows
- **Experiment tracking**: Vertex AI Experiments tracks metrics, parameters, and artifacts
- **Model Registry**: Automatically registers trained models with versioning
- **Checkpointing**: Save model checkpoints to GCS for fault tolerance
- **Tensorboard**: Vertex AI Tensorboard for training visualization
- **Monitoring**: Cloud Monitoring for training job metrics (GPU utilization, etc.)
- **Retry policy**: Configure retries for transient failures in training jobs

## Best Practices

1. **Choose the simplest approach that meets requirements** -- start with AutoML or BQML before custom training
2. **Always set a data split** -- use train/eval/test splits to avoid overfitting
3. **Use TRANSFORM clause in BigQuery ML** for reproducible feature engineering
4. **Leverage hyperparameter tuning** -- even a few trials can significantly improve model quality
5. **Use distributed training** for large datasets/models -- configure worker pools appropriately
6. **Store training artifacts in GCS** -- model checkpoints, logs, TensorBoard data
7. **Use prebuilt containers** when possible -- TensorFlow, PyTorch, XGBoost, scikit-learn
8. **Version everything** -- data, code, hyperparameters, model artifacts
9. **Set training budgets** -- use max_trial_count and training hour budgets to control costs
10. **Monitor GPU utilization** -- ensure you're actually using the GPU; otherwise, use CPU-only machines

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **AutoML** | Zero code, fast prototyping | Limited model types, higher cost |
| **BigQuery ML** | SQL-native, no data movement | Limited model types, no GPU |
| **Vertex AI Serverless** | Full control, pay-per-use | Provisioning time, no guaranteed capacity |
| **Vertex AI Training Clusters** | Reserved capacity, fastest start | Higher cost (reserved), requires planning |
| **Ray on Vertex AI** | Ray ecosystem, distributed | Learning curve for Ray |
| **Dataproc + Spark ML** | Spark ecosystem, large data | Cluster management overhead |
| **AI Platform Training (Legacy)** | Established | Migrating to Vertex AI |

## Exam Tips & Pitfalls

1. **Know when to choose each training method**: AutoML = no ML expertise; BQML = SQL teams; Custom = full control needed
2. **Distributed training worker pools**: memorize the 4 pool positions (Primary, Workers, Parameter Servers, Evaluators)
3. **TF_CONFIG**: Automatically set by Vertex AI for distributed TensorFlow -- do NOT parse it directly; use `tf.distribute.Strategy`
4. **Hyperparameter tuning is Bayesian by default**: Learns from previous trials; fewer parallel trials = better optimization
5. **BigQuery ML can do hyperparameter tuning**: Use `NUM_TRIALS` option in CREATE MODEL
6. **Training clusters vs. serverless**: Clusters = guaranteed capacity for critical jobs; Serverless = experimentation
7. **AutoML cannot be manually tuned**: If the exam says "tune hyperparameters manually," AutoML is NOT the answer
8. **Data splitting matters**: BigQuery ML uses DATA_SPLIT_METHOD (AUTO_SPLIT, RANDOM, CUSTOM, SEQ, NO_SPLIT)
9. **cloudml-hypertune package**: Required to report metrics from training code to hyperparameter tuning service
10. **Model export**: BigQuery ML models can be exported to GCS (TF SavedModel, XGBoost booster) for deployment elsewhere
11. **Reduction Server**: Optimizes gradient communication in distributed training -- reduces network bandwidth
12. **Training pipelines vs. training jobs**: Pipelines = full workflow (data prep + training + evaluation + deployment); Jobs = just training

## References

- [Training methods overview](https://docs.cloud.google.com/vertex-ai/docs/start/training-methods)
- [Vertex AI custom training overview](https://docs.cloud.google.com/vertex-ai/docs/training/overview)
- [Distributed training](https://docs.cloud.google.com/vertex-ai/docs/training/distributed-training)
- [Hyperparameter tuning overview](https://docs.cloud.google.com/vertex-ai/docs/training/hyperparameter-tuning-overview)
- [Using hyperparameter tuning](https://docs.cloud.google.com/vertex-ai/docs/training/using-hyperparameter-tuning)
- [Vertex AI training clusters](https://docs.cloud.google.com/vertex-ai/docs/training/training-clusters/overview)
- [Ray on Vertex AI](https://docs.cloud.google.com/vertex-ai/docs/open-source/ray-on-vertex-ai/overview)
- [BigQuery ML introduction](https://docs.cloud.google.com/bigquery/docs/bqml-introduction)
- [BigQuery ML hyperparameter tuning](https://docs.cloud.google.com/bigquery/docs/hp-tuning-overview)
- [Configure compute for training](https://docs.cloud.google.com/vertex-ai/docs/training/configure-compute)
- [End-to-end ML model journeys](https://docs.cloud.google.com/bigquery/docs/e2e-journey)
