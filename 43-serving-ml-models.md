# 43. Serving Machine Learning Models on GCP

## Executive Summary

GCP provides multiple model serving options: **Vertex AI Endpoints** for online predictions (real-time, low-latency), **Vertex AI Batch Prediction** for asynchronous bulk inference, and **BigQuery ML PREDICT** for SQL-based inference on data already in BigQuery. Vertex AI supports traffic splitting for A/B testing, autoscaling, model versioning via Model Registry, private endpoints, and model co-hosting for cost efficiency. The serving strategy depends on latency requirements, data location, traffic patterns, and cost constraints.

## Architecture

### Vertex AI Online Prediction

```
Client Request
    |
    v
Vertex AI Endpoint (public, private, or PSC)
    |
    v
Traffic Split (e.g., 80% Model A, 20% Model B)
    |                           |
    v                           v
DeployedModel A            DeployedModel B
(n1-standard-4, GPU)       (n1-standard-8)
    |                           |
    v                           v
Autoscaler (min/max replicas)
    |
    v
Prediction Response
```

**Endpoint types:**
- **Shared public endpoint**: Default, shared IP address across models
- **Dedicated public endpoint**: Dedicated DNS, better isolation
- **Private Service Connect endpoint**: Private network, no public IP

### Vertex AI Batch Prediction

```
BatchPredictionJob
    |
    v
Model (from Model Registry, not deployed to endpoint)
    |
    v
Input Data (BigQuery table or GCS files)
    |
    v
Processing (managed compute, auto-scaled)
    |
    v
Output (BigQuery table or GCS files)
```

No endpoint deployment required -- requests go directly to the Model resource.

### BigQuery ML PREDICT

```sql
SELECT *
FROM ML.PREDICT(
  MODEL `project.dataset.model_name`,
  (SELECT * FROM `project.dataset.input_table`)
)
```

- Inference runs inside BigQuery compute
- No separate serving infrastructure
- Supports trained models, imported models (TF, ONNX, XGBoost, TFLite), and remote models (Vertex AI endpoints)

### Model Registry & Versioning

```
Model Registry
    |
    +-- Model "fraud_detector"
    |       +-- Version 1 (alias: "champion")
    |       +-- Version 2 (alias: "challenger")
    |       +-- Version 3
    |
    +-- Model "recommender"
            +-- Version 1
```

- Models are organized by name and version
- Aliases (e.g., "champion", "challenger") point to specific versions
- Deploy any version to any endpoint
- Compare versions using Vertex AI Model Evaluation

### A/B Testing via Traffic Splitting

```python
# Deploy model A with 80% traffic
endpoint.deploy(model_a, traffic_percentage=80, ...)

# Deploy model B with 20% traffic
endpoint.deploy(model_b, traffic_percentage=20, ...)
```

Traffic split is specified per DeployedModel on the endpoint. All percentages must sum to 100%. Use this pattern for:
- Canary deployments (90/10 split)
- A/B testing (50/50 split)
- Gradual rollouts (incrementally shift traffic)

### Rolling Deployments

Replace a deployed model with a new version while reusing compute resources. The new model replaces the old one in-place without changing the endpoint URL or traffic split configuration.

## Tradeoffs

| Dimension | Online Prediction | Batch Prediction | BigQuery ML PREDICT |
|---|---|---|---|
| **Latency** | Milliseconds | Minutes to hours | Seconds |
| **Throughput** | Per-request | Bulk processing | Full table scans |
| **Infrastructure** | Always-on endpoint | On-demand compute | BigQuery slots |
| **Cost model** | Per node-hour (always on) | Per job | BigQuery compute |
| **Data location** | Any (via API) | GCS or BigQuery | BigQuery only |
| **Scaling** | Autoscaling | Auto-managed | BigQuery auto-scaling |
| **Model types** | Any | Custom, AutoML | BQML, imported, remote |

### When to Use Each

- **Online prediction**: Real-time applications, user-facing features, sub-second latency requirements
- **Batch prediction**: Periodic scoring of large datasets, recommendations, reports
- **BigQuery ML PREDICT**: Data already in BigQuery, analyst-driven workflows, SQL-native teams

## Pricing & Cost Optimization

### Online Prediction (Vertex AI Endpoints)
- Charged per **node-hour** (machine type + accelerators)
- Minimum nodes are always running (minimum cost floor)
- Autoscaling adds/removes nodes based on traffic
- GPUs significantly increase cost

### Batch Prediction
- Charged per **machine-hour** during job execution
- No idle cost -- pay only when job runs
- Can use lower-cost machine types for batch workloads

### BigQuery ML PREDICT
- Standard BigQuery compute pricing
- On-demand: bytes scanned
- Editions: slot-hours consumed

**Cost optimization strategies:**

1. **Scale to Zero (Preview)**: Set `min_replica_count=0` to scale down when idle (dedicated endpoints only, single model)
2. **Model co-hosting**: Deploy multiple models to a shared `DeploymentResourcePool` to share VMs
3. **Right-size machines**: Start with smaller machine types; monitor GPU utilization
4. **Use batch prediction** instead of online when real-time is not needed
5. **Autoscaling**: Set appropriate min/max replica counts
6. **BigQuery ML PREDICT for SQL workloads**: No serving infrastructure cost
7. **Shared endpoints**: Use shared (not dedicated) endpoints when isolation is not required
8. **Idle timeout (Scale to Zero)**: Configure `idle_scaledown_period` for intermittent workloads

### Scale to Zero Details (Preview)
- Set `min_replica_count=0` in DedicatedResources
- `min_scaleup_period`: Buffer before scale-to-zero evaluation (default 1 hour, min 5 min, max 8 hours)
- `idle_scaledown_period`: Duration of no traffic before scaling to zero (default 1 hour)
- First request after scale-down returns HTTP 429 (client must retry)
- Models scaled to zero for >30 days are automatically undeployed
- Not compatible with shared public endpoints or multi-host GPU/TPU

## Limitations & Quotas

### Vertex AI Online Prediction
- Max models per endpoint varies by configuration
- Autoscaling has min and max replica bounds
- Scale to Zero: single model per endpoint only
- Private endpoints require VPC peering or PSC setup
- Co-hosted models share resources -- performance interference possible

### Vertex AI Batch Prediction
- Input must be in GCS or BigQuery
- Output to GCS or BigQuery
- Asynchronous -- no real-time response
- Job-level quotas per project per region

### BigQuery ML PREDICT
- TRANSFORM clause transformations are auto-applied (cannot be overridden)
- Remote models require CLOUD_RESOURCE connection with Vertex AI User role
- BigQuery ML quotas apply per project
- KEEP_ORIGINAL_COLUMNS only applies to PCA models
- TRIAL_ID can specify which hyperparameter tuning trial to use

## Security & Compliance

- **IAM**: `roles/aiplatform.user` for predictions; endpoint-level permissions
- **VPC Service Controls**: Supported for endpoints
- **Private endpoints**: No public IP; use PSC or VPC peering
- **CMEK**: Model artifacts and prediction data encrypted with customer keys
- **Authentication**: All prediction requests require IAM authentication (service account or user)
- **Network isolation**: Private Service Connect endpoints for most restrictive environments
- **Audit logging**: Prediction requests logged in Cloud Audit Logs
- **Custom service accounts**: Specify per-deployment for least-privilege access

## Operational Excellence & Reliability

- **Autoscaling**: Automatically scales based on CPU/GPU utilization or request rate
- **Health checks**: Vertex AI monitors model container health
- **Canary deployments**: Use traffic splits to test new models before full rollout
- **Model monitoring**: Detect prediction drift, training-serving skew, feature attribution
- **Logging**: Prediction request/response logging (configurable)
- **Local testing**: Use `LocalModel` and `LocalEndpoint` with Vertex AI SDK for Python
- **Rollback**: Change traffic split back to previous model version if issues detected
- **Multi-region**: Deploy endpoints in multiple regions for redundancy

## Best Practices

1. **Use Model Registry** for all models -- enables versioning, aliases, and centralized management
2. **Test locally first** using `LocalModel`/`LocalEndpoint` before deploying to cloud endpoint
3. **Implement gradual rollouts** -- never deploy 100% traffic to a new model immediately
4. **Set appropriate autoscaling** -- min replicas for baseline traffic, max for peak
5. **Monitor prediction latency and errors** -- set up alerts for degradation
6. **Use batch prediction for large-scale scoring** -- much cheaper than online for bulk data
7. **Use BigQuery ML PREDICT when data is in BigQuery** -- avoid unnecessary data movement
8. **Enable prediction logging** for debugging and compliance
9. **Use private endpoints** for sensitive workloads
10. **Co-host sparse-traffic models** in shared deployment resource pools to reduce cost

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **Vertex AI Online Prediction** | Low latency, autoscaling, A/B testing | Always-on cost |
| **Vertex AI Batch Prediction** | Cost-effective bulk scoring | No real-time |
| **BigQuery ML PREDICT** | SQL-native, no infra | Seconds latency, BigQuery only |
| **Cloud Run** | Serverless, container-based | Manual model management |
| **GKE + KServe** | Maximum control, Kubernetes-native | Operational complexity |
| **TensorFlow Serving on GKE** | Open-source, customizable | Self-managed infrastructure |
| **Remote models in BigQuery ML** | SQL interface to Vertex AI endpoints | Added latency, connection setup |

## Exam Tips & Pitfalls

1. **Online vs. Batch**: Online = endpoint deployment required; Batch = no endpoint needed (BatchPredictionJob goes directly to Model)
2. **Traffic splitting**: All percentages must sum to 100%; temporary ID "0" represents the model being deployed
3. **Model Registry versions**: Models have versions with IDs, aliases, and metadata -- know how to reference them
4. **BigQuery ML PREDICT auto-applies TRANSFORM**: If the model was created with TRANSFORM, you only pass raw input columns to ML.PREDICT
5. **Remote models**: BigQuery ML can reference Vertex AI endpoints as remote models -- the CREATE MODEL uses REMOTE WITH CONNECTION clause
6. **Scale to Zero**: Only works with dedicated endpoints, single model, and returns 429 on first request after idle
7. **Co-hosting**: Multiple models share VMs via DeploymentResourcePool -- saves cost but creates resource contention
8. **Prebuilt vs. custom containers**: Use prebuilt serving containers (TF Serving, NVIDIA Triton) when possible
9. **Private endpoints**: Required for compliance scenarios (HIPAA, FedRAMP) -- use PSC or VPC peering
10. **Rolling deployment**: Replaces a model in-place, reusing compute -- different from traffic-split gradual migration
11. **Prediction types matter**: know that THRESHOLD parameter in ML.PREDICT sets the binary classification cutoff (default 0.5)

## References

- [Vertex AI Prediction overview](https://docs.cloud.google.com/vertex-ai/docs/predictions/overview)
- [Get online predictions](https://docs.cloud.google.com/vertex-ai/docs/predictions/get-online-predictions)
- [Get batch predictions](https://docs.cloud.google.com/vertex-ai/docs/predictions/get-batch-predictions)
- [Deploy model to endpoint](https://docs.cloud.google.com/vertex-ai/docs/general/deployment)
- [Model Registry & versioning](https://docs.cloud.google.com/vertex-ai/docs/model-registry/introduction)
- [Model co-hosting](https://docs.cloud.google.com/vertex-ai/docs/predictions/model-co-hosting)
- [Rolling deployment](https://docs.cloud.google.com/vertex-ai/docs/predictions/rolling-deployment)
- [Autoscaling](https://docs.cloud.google.com/vertex-ai/docs/predictions/autoscaling)
- [Configure compute for prediction](https://docs.cloud.google.com/vertex-ai/docs/predictions/configure-compute)
- [BigQuery ML.PREDICT syntax](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-predict)
- [BigQuery ML inference overview](https://docs.cloud.google.com/bigquery/docs/inference-overview)
- [Private Service Connect endpoints](https://docs.cloud.google.com/vertex-ai/docs/predictions/private-service-connect)
- [Deploy model via console](https://docs.cloud.google.com/vertex-ai/docs/predictions/deploy-model-console)
