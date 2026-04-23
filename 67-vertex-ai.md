# 67. Vertex AI

## Executive Summary

Vertex AI is Google Cloud's unified, open platform for building, deploying, and scaling machine learning (ML) models and AI applications. It provides an end-to-end MLOps environment covering data preparation, model training (AutoML and custom), evaluation, deployment (online and batch inference), monitoring, and experiment tracking. Vertex AI also hosts the **Model Garden** with 200+ foundation models (including Gemini), supports **Vertex AI Pipelines** for workflow orchestration, **Vertex AI Workbench** for notebooks, **Model Registry** for lifecycle management, and **Feature Store** for feature serving. For the Professional Data Engineer exam, understanding Vertex AI's role in the ML workflow and its integration with BigQuery, Dataproc, and other data services is essential.

## Architecture

### ML Workflow on Vertex AI

```
Data Preparation --> Model Training --> Evaluation --> Deployment --> Monitoring
      |                   |                |              |              |
  Workbench          AutoML or         Model           Endpoints     Model
  Notebooks          Custom Training   Evaluation      (Online/Batch) Monitoring
      |                   |                |              |              |
  BigQuery +          Experiments +    Pipelines      Model          Drift &
  GCS + Dataproc      Hyperparameter                  Registry       Skew
                      Tuning (Vizier)                                Detection
```

### Core Components

#### Data Preparation
- **Vertex AI Workbench**: Managed JupyterLab notebooks for EDA and prototyping.
  - **Managed notebooks**: Fully managed, auto-scaling, integrated with GCS and BigQuery.
  - **User-managed notebooks**: More control, custom configurations.
- **Integrations**: Cloud Storage, BigQuery, Dataproc Serverless Spark for large-scale processing.

#### Model Training
| Option | Description | Use Case |
|--------|-------------|----------|
| **AutoML** | Code-free model training for tabular, image, text, video | Non-ML experts, rapid prototyping |
| **Custom Training** | Full control with your own code (TensorFlow, PyTorch, scikit-learn, XGBoost) | ML engineers, complex models |
| **Vertex AI Serverless Training** | On-demand compute for custom training | Variable workloads |
| **Vertex AI Training Clusters** | Reserved accelerator clusters for large-scale training | Large, predictable training jobs |
| **Ray on Vertex AI** | Managed Ray clusters for distributed Python/ML | Distributed training/processing |

#### Experiments & Hyperparameter Tuning
- **Vertex AI Experiments**: Track and compare different model architectures, hyperparameters, and training environments.
- **Vertex AI Vizier**: Black-box optimization service for hyperparameter tuning. Supports multi-objective optimization.
- **Vertex AI TensorBoard**: Track, visualize, and compare ML experiments.

#### Model Registry
- Central repository for managing ML model lifecycle.
- Supports versioning, aliases, and labels.
- Deploy models directly from registry to endpoints.
- Supports **AutoML models**, **custom models**, and **BigQuery ML models** (without export).
- Integration with Knowledge Catalog for cross-project model discovery.

#### Pipelines
- **Vertex AI Pipelines**: Orchestrate and automate ML workflows as reusable, reproducible pipelines.
- Built on **Kubeflow Pipelines** and **TFX (TensorFlow Extended)**.
- Supports **Google Cloud Pipeline Components** (pre-built components for GCP services).
- Pipeline metadata stored in **Vertex ML Metadata** for artifact lineage tracking.
- Can sync artifact lineage to Knowledge Catalog for global discovery.

#### Model Serving
| Mode | Description |
|------|-------------|
| **Online inference** | Real-time predictions via endpoints (prebuilt or custom containers) |
| **Batch inference** | Large-scale predictions on datasets |
| **Optimized TensorFlow Runtime** | Efficient TensorFlow model serving |
| **Vertex Explainable AI** | Understand model predictions with feature attributions |

#### Model Monitoring
- **Vertex AI Model Monitoring**: Detect training-serving skew and inference drift in deployed models.
- Automated alerts when data drift exceeds thresholds.
- Supports both tabular and unstructured data models.

#### Feature Store
- **Vertex AI Feature Store**: Centralized repository for organizing, storing, and serving ML features.
- Supports online (low-latency) and offline (batch) serving.
- Feature data backed by BigQuery.
- Integration with data lineage for feature provenance.

### Model Garden

- Curated catalog of **200+ models** including:
  - **Google foundation models**: Gemini, PaLM, Imagen, Codey.
  - **Partner models**: Anthropic Claude, Meta Llama, Mistral.
  - **Open models**: Community and open-source models.
- Models can be deployed to Vertex AI endpoints or fine-tuned.
- Access to underlying TPU/GPU infrastructure.

### Vertex AI Search

- Enterprise search powered by foundation models.
- Supports structured data (BigQuery), unstructured data (documents), and website data.
- Provides grounded answers with source citations.
- Use cases: internal knowledge bases, customer-facing search, document Q&A.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| End-to-end ML platform | Complex pricing model |
| AutoML for rapid prototyping | AutoML has limited customization |
| Unified model registry | Learning curve for full platform |
| Pipeline orchestration (Kubeflow) | Pipeline debugging can be challenging |
| Feature Store integration | Feature Store has additional costs |
| Model monitoring built-in | Monitoring setup requires configuration |
| BigQuery ML integration | Some model types not available in AutoML |
| Multi-framework support | Custom containers needed for non-standard frameworks |

## Pricing & Cost Optimization

### Pricing Components

| Component | Pricing Model |
|-----------|--------------|
| AutoML Training | Per node-hour |
| Custom Training | Per accelerator-hour (GPU/TPU) |
| Online Prediction | Per node-hour + per prediction |
| Batch Prediction | Per node-hour |
| Vertex AI Pipelines | Per pipeline run |
| Feature Store | Online serving: per GB-hour + per million reads; Offline: BigQuery costs |
| Workbench | Compute Engine VM pricing |
| Model Garden | Per-token or per-character for foundation models |
| Vertex AI Search | Per query + per document ingested |

### Cost Optimization Tips

1. **Use AutoML for prototyping** before investing in custom training.
2. **Right-size training VMs**: Use appropriate accelerator types and counts.
3. **Use preemptible/Spot VMs** for training when possible.
4. **Enable autoscaling** on prediction endpoints to match demand.
5. **Use batch prediction** instead of online prediction for non-real-time use cases.
6. **Leverage BigQuery ML** for SQL-based models to avoid separate training infrastructure.
7. **Use Vertex AI Workbench managed notebooks** with auto-shutdown for dev.
8. **Monitor endpoint utilization**: Scale down or delete underutilized endpoints.
9. **Use Model Garden's smaller models** when full-size foundation models are overkill.
10. **Use Vertex AI training clusters** for large-scale jobs to optimize GPU utilization.

## Limitations & Quotas

- **AutoML limitations**: Limited hyperparameter control, fixed architectures, supported data types only.
- **Pipeline complexity**: Kubeflow pipelines have a learning curve; component versioning can be tricky.
- **Feature Store**: Online serving has latency constraints; feature freshness depends on sync frequency.
- **Model size limits**: Deployment model size limits vary by prediction machine type.
- **Regional availability**: Not all features available in all regions.
- **Quota limits**: Training job quotas, endpoint quotas, and GPU/TPU quotas are per-project per-region.
- **BigQuery ML integration**: Not all model types supported for Vertex AI deployment.

## Security & Compliance

- **IAM roles**: `aiplatform.user`, `aiplatform.admin`, `aiplatform.viewer`, and many resource-specific roles.
- **CMEK**: Supported for training data, model artifacts, and pipeline metadata.
- **VPC Service Controls**: Supported for Vertex AI services.
- **Private endpoints**: Deploy models to VPC-peered endpoints for network isolation.
- **Data residency**: Training and prediction can be constrained to specific regions.
- **Model governance**: Model Registry provides versioning and lifecycle management.
- **Explainability**: Vertex Explainable AI provides feature attribution for model transparency.

## Operational Excellence & Reliability

1. **Use Vertex AI Pipelines** for reproducible ML workflows.
2. **Track experiments**: Use Vertex AI Experiments to compare model versions.
3. **Register all models**: Use Model Registry for version control and deployment tracking.
4. **Enable model monitoring**: Detect drift and skew before it impacts predictions.
5. **Use Feature Store**: Centralize features for consistency across training and serving.
6. **Automate retraining**: Trigger pipeline runs based on monitoring alerts or schedules.
7. **Use traffic splitting**: Gradually shift traffic between model versions for safe rollouts.
8. **Monitor prediction latency**: Set up alerts for endpoint performance degradation.
9. **Sync with Knowledge Catalog**: Enable lineage tracking for pipeline artifacts.
10. **Use managed notebooks**: Avoid notebook server management overhead.

## Best Practices

1. **Start with AutoML** for rapid baseline, then iterate with custom training.
2. **Use Vertex AI Pipelines** for all production ML workflows (not ad-hoc notebook runs).
3. **Separate training and serving concerns**: Different IAM roles, different endpoints.
4. **Version everything**: Models, datasets, features, and pipeline definitions.
5. **Monitor continuously**: Deploy model monitoring with every production endpoint.
6. **Use Feature Store** for features shared across multiple models or teams.
7. **Leverage BigQuery ML** for SQL-native model training when appropriate.
8. **Use training clusters** for large-scale distributed training.
9. **Implement A/B testing**: Use traffic splitting for model comparison in production.
10. **Document model lineage**: Use Vertex ML Metadata and Knowledge Catalog.

## Alternatives & Comparison

| Feature | Vertex AI | SageMaker (AWS) | Azure ML | BigQuery ML |
|---------|-----------|----------------|----------|-------------|
| Managed service | Fully managed | Fully managed | Fully managed | Fully managed |
| AutoML | Yes | Yes (Autopilot) | Yes (AutoML) | Yes (limited) |
| Custom training | Full framework support | Full framework support | Full framework support | SQL only |
| Model Garden | 200+ models | JumpStart | Model catalog | N/A |
| Pipelines | Kubeflow-based | SageMaker Pipelines | Azure ML Pipelines | Scheduled queries |
| Feature Store | Yes | Yes | Yes | BigQuery tables |
| Notebook | Workbench | Studio Notebooks | Compute Instances | BigQuery notebooks |
| Foundation models | Gemini, PaLM, etc. | Bedrock | Azure OpenAI | Gemini in BQ |
| ML on SQL data | BigQuery ML integration | Redshift ML | Synapse ML | Native |

## Exam Tips & Pitfalls

1. **Vertex AI = end-to-end ML**: If the question asks about a complete ML platform, model training, deployment, or monitoring, think Vertex AI.
2. **AutoML vs Custom Training**: AutoML for rapid prototyping, limited data, or non-ML users. Custom for full control.
3. **BigQuery ML vs Vertex AI**: BigQuery ML for SQL-native models (linear regression, logistic regression, matrix factorization). Vertex AI for custom deep learning, computer vision, NLP.
4. **Model Registry**: Central repository for all models. Supports BigQuery ML models without export.
5. **Pipelines**: Built on Kubeflow. Used for reproducible ML workflows. NOT Cloud Composer (which is general-purpose orchestration).
6. **Feature Store**: Centralized feature management for online and offline serving. Backed by BigQuery.
7. **Model Monitoring**: Detect training-serving skew and data drift. Separate from general Cloud Monitoring.
8. **Vertex AI Experiments**: Compare model versions and hyperparameters. Different from A/B testing on endpoints.
9. **Ray on Vertex AI**: For distributed Python/ML workloads using the Ray framework.
10. **Vertex AI Search**: Enterprise search with grounded answers. Different from Vertex AI for ML training.

## References

- [Vertex AI Overview](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-unified-platform)
- [Vertex AI MLOps](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-mlops)
- [AutoML](https://docs.cloud.google.com/vertex-ai/docs/training-overview#automl)
- [Custom Training](https://docs.cloud.google.com/vertex-ai/docs/training/overview)
- [Model Registry](https://docs.cloud.google.com/vertex-ai/docs/model-registry/introduction)
- [Vertex AI Pipelines](https://docs.cloud.google.com/vertex-ai/docs/pipelines/introduction)
- [Vertex AI Experiments](https://docs.cloud.google.com/vertex-ai/docs/experiments/intro-vertex-ai-experiments)
- [Model Garden](https://docs.cloud.google.com/vertex-ai/docs/start/introduction-unified-platform#model-garden)
- [Feature Store](https://docs.cloud.google.com/vertex-ai/docs/featurestore/overview)
- [Model Monitoring](https://docs.cloud.google.com/vertex-ai/docs/model-monitoring/overview)
- [Vertex AI Workbench](https://docs.cloud.google.com/vertex-ai/docs/workbench/introduction)
- [Vertex Explainable AI](https://docs.cloud.google.com/vertex-ai/docs/explainable-ai/overview)
- [Ray on Vertex AI](https://docs.cloud.google.com/vertex-ai/docs/open-source/ray-on-vertex-ai/overview)
- [Vertex AI Search](https://docs.cloud.google.com/generative-ai-app-builder/docs/enterprise-search-introduction)
