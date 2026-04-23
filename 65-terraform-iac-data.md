# 65. Terraform / IaC for Data Infrastructure

## Executive Summary

Terraform is an open-source Infrastructure as Code (IaC) tool by HashiCorp that enables declarative provisioning and management of Google Cloud infrastructure. Using the **Google Cloud provider** (`hashicorp/google` and `hashicorp/google-beta`), you can manage BigQuery datasets/tables, Dataflow jobs, Cloud Composer environments, Pub/Sub topics, Cloud Storage buckets, Dataproc clusters, and virtually all GCP data services through version-controlled configuration files. For the Professional Data Engineer exam, understanding IaC principles, state management, and how Terraform fits into data infrastructure workflows is important for questions about automation, reproducibility, and operational best practices.

## Architecture

### How Terraform Works

```
1. Author Configuration (.tf files)
   |
   v
2. terraform init (download providers, initialize backend)
   |
   v
3. terraform plan (preview changes, generate execution plan)
   |
   v
4. terraform apply (provision resources via Google Cloud APIs)
   |
   v
5. State File (terraform.tfstate) -- maps config to real resources
   |
   v
6. Subsequent applies: compare config vs state, apply deltas
```

### Google Cloud Providers

| Provider | Description |
|----------|-------------|
| `hashicorp/google` | GA Google Cloud APIs |
| `hashicorp/google-beta` | Beta Google Cloud APIs |

Both are developed using **Magic Modules**, which generates provider code from a single codebase.

### State Management

- **Local state**: Default. `terraform.tfstate` stored on local filesystem. Not suitable for teams.
- **Remote state (GCS backend)**: Recommended for teams. Store state in a Cloud Storage bucket with versioning enabled.
- **State locking**: GCS backend supports state locking to prevent concurrent modifications.

```hcl
terraform {
  backend "gcs" {
    bucket = "my-project-tfstate"
    prefix = "env/prod"
  }
}
```

### Key Data Service Resources

| GCP Service | Terraform Resource | Key Configuration |
|-------------|-------------------|-------------------|
| BigQuery Dataset | `google_bigquery_dataset` | location, access, default_encryption, labels |
| BigQuery Table | `google_bigquery_table` | schema, time_partitioning, clustering, encryption |
| BigQuery Reservation | `google_bigquery_reservation` | slot_capacity, edition |
| Cloud Storage Bucket | `google_storage_bucket` | location, lifecycle_rule, versioning, encryption |
| Pub/Sub Topic | `google_pubsub_topic` | message_retention_duration, schema_settings |
| Pub/Sub Subscription | `google_pubsub_subscription` | ack_deadline, push_config, dead_letter_policy |
| Dataflow Job | `google_dataflow_job` | template_gcs_path, parameters, temp_gcs_location |
| Dataflow Flex Template | `google_dataflow_flex_template_job` | container_spec_gcs_path, parameters |
| Cloud Composer | `google_composer_environment` | node_config, software_config, pypi_packages |
| Dataproc Cluster | `google_dataproc_cluster` | cluster_config, autoscaling_config, init_actions |
| Dataproc Serverless Batch | `google_dataproc_batch` | pyspark_batch, runtime_config |
| Spanner Instance | `google_spanner_instance` | config, num_nodes, processing_units |
| Spanner Database | `google_spanner_database` | ddl, encryption_config |
| Bigtable Instance | `google_bigtable_instance` | cluster, display_name, instance_type |
| Cloud KMS Key | `google_kms_crypto_key` | rotation_period, purpose |
| VPC Service Controls | `google_access_context_manager_service_perimeter` | status, resources, restricted_services |

### Modules

Terraform modules encapsulate reusable infrastructure patterns:

- **Google-published modules**: [terraform-google-modules](https://github.com/terraform-google-modules) on GitHub.
- **Registry modules**: Available at [registry.terraform.io](https://registry.terraform.io/namespaces/terraform-google-modules).
- **Blueprints**: Google-provided opinionated deployable modules.

Key data-related modules:
- `terraform-google-modules/bigquery` -- BigQuery datasets and tables
- `terraform-google-modules/pubsub` -- Pub/Sub topics and subscriptions
- `terraform-google-modules/composer` -- Cloud Composer environments
- `terraform-google-modules/dataflow` -- Dataflow jobs
- `terraform-google-modules/project-factory` -- Project provisioning

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Declarative, reproducible infrastructure | Learning curve for HCL and Terraform concepts |
| Version-controlled infrastructure changes | State file management complexity |
| Multi-cloud support (not GCP-locked) | Some GCP features only available in beta provider |
| Plan before apply (preview changes) | Drift detection requires explicit `plan` |
| Module reuse reduces duplication | Module versioning needs discipline |
| Rich GCP provider coverage | Some resources have eventual consistency issues |
| Community and Google-supported modules | Import of existing resources can be complex |

### Terraform vs Alternatives

| Feature | Terraform | Cloud Deployment Manager | Pulumi | gcloud CLI scripts |
|---------|-----------|------------------------|--------|-------------------|
| Language | HCL | YAML/Jinja2/Python | Python/JS/Go/etc. | Shell |
| Multi-cloud | Yes | No (GCP only) | Yes | No |
| State management | Built-in | Google-managed | Built-in | None |
| Plan/preview | Yes | Yes | Yes | No |
| Community | Largest | Limited | Growing | N/A |
| Modules | Rich ecosystem | Templates | Component model | N/A |
| Google recommendation | Recommended | Being deprecated | Supported | Manual operations |

## Pricing & Cost Optimization

- **Terraform itself is free** (open source). Terraform Cloud/Enterprise has paid tiers.
- **GCS for state**: Minimal cost (storage + operations).
- **Cost optimization through IaC**:
  - Version-control infrastructure to prevent unauthorized resource creation.
  - Use Terraform to enforce lifecycle policies, auto-delete, and right-sizing.
  - Tag all resources with labels for cost allocation.
  - Use modules to standardize cost-efficient configurations.
  - Implement review processes for infrastructure changes (via PR reviews of .tf files).

## Limitations & Quotas

- **Provider API coverage**: Not all GCP features are immediately available in the Terraform provider. Beta features require the `google-beta` provider.
- **State file**: Single point of truth. Corruption or loss can be catastrophic. Always use remote state with versioning.
- **Import limitations**: Importing existing resources requires manual state mapping. Not all resource attributes are importable.
- **Eventual consistency**: Some GCP APIs have eventual consistency, causing Terraform to report errors on freshly created resources.
- **Large state files**: Very large deployments can have slow plan/apply times.
- **Destroy behavior**: `terraform destroy` deletes all managed resources. Protect critical resources with `lifecycle { prevent_destroy = true }`.

## Security & Compliance

- **Service account credentials**: Use Workload Identity Federation or service account keys for authentication. Never store keys in .tf files.
- **Sensitive values**: Use `sensitive = true` for variables. Store secrets in Secret Manager, not Terraform state.
- **State encryption**: GCS backend encrypts state at rest. Use CMEK for additional control.
- **Drift detection**: Regular `terraform plan` runs detect unauthorized changes.
- **Policy as Code**: Use Sentinel (Terraform Enterprise) or OPA/Conftest for policy enforcement.
- **Audit trail**: Git history of .tf files provides complete infrastructure change history.
- **Least privilege**: Terraform service account should have only required IAM roles.

## Operational Excellence & Reliability

1. **Use remote state (GCS)** with versioning and state locking.
2. **Pin provider versions** to minor versions (e.g., `~> 4.0.0`).
3. **Use separate state files** per environment (dev, staging, prod).
4. **Run `terraform plan`** in CI/CD before applying.
5. **Use environment directories**: Separate directories for dev/staging/prod, referencing shared modules.
6. **Expose outputs via remote state**: Allow other configurations to reference your resources.
7. **Never manually modify state**: Use `terraform state` commands if manipulation is needed.
8. **Use `lifecycle` blocks**: `prevent_destroy` for critical resources, `create_before_destroy` for zero-downtime updates.
9. **Implement CI/CD pipelines**: Use Cloud Build, GitHub Actions, or GitLab CI for automated plan/apply.
10. **Review plans before apply**: Mandatory human review for production changes.

## Best Practices

1. **One module per service**: Create reusable modules for BigQuery, Pub/Sub, Composer, etc.
2. **Environment separation**: Use directory-per-environment pattern, not workspaces for environment isolation.
3. **Pin versions**: Provider version, module version, and Terraform CLI version.
4. **Use `versions.tf`** file to declare required providers and versions.
5. **Use `variables.tf` and `outputs.tf`**: Clearly define inputs and outputs.
6. **Label all resources**: Use labels for cost allocation, environment, team, and application.
7. **Store state in GCS**: With versioning, encryption, and limited IAM access.
8. **Use data sources**: Reference existing resources without managing them.
9. **Avoid `terraform apply -auto-approve`** in production.
10. **Document modules**: Include README, examples, and variable descriptions.
11. **Use `terraform validate`** and `terraform fmt` in CI pipelines.
12. **Manage secrets outside Terraform**: Use Secret Manager, not variable files.

## Exam Tips & Pitfalls

1. **Terraform is Google's recommended IaC tool**: Cloud Deployment Manager is being deprecated. If the exam asks about IaC for GCP, think Terraform.
2. **State management**: Know that state should be stored in GCS with versioning. State file maps config to real resources.
3. **Declarative model**: You declare the desired end state; Terraform determines the operations needed.
4. **`plan` then `apply`**: Terraform previews changes before executing. This is a key advantage.
5. **Modules**: Encapsulate reusable patterns. Google provides many official modules.
6. **Provider versioning**: `google` for GA, `google-beta` for beta features.
7. **Lifecycle rules**: `prevent_destroy` protects against accidental deletion.
8. **Remote state**: Enables team collaboration and cross-configuration references.
9. **Import**: Existing resources can be imported into Terraform state, but it requires careful mapping.
10. **Not all resources are Terraform-friendly**: Some GCP resources (especially very new ones) may not be in the provider yet.

## References

- [Terraform on Google Cloud Overview](https://docs.cloud.google.com/docs/terraform/terraform-overview)
- [Terraform Best Practices](https://docs.cloud.google.com/docs/terraform/best-practices/root-modules)
- [Terraform FAQ](https://docs.cloud.google.com/docs/terraform/faq)
- [Store Terraform State in GCS](https://docs.cloud.google.com/docs/terraform/resource-management/store-state)
- [Managing Infrastructure as Code](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)
- [Terraform Modules and Blueprints](https://docs.cloud.google.com/docs/terraform/blueprints/terraform-blueprints)
- [Google Cloud Provider Registry](https://registry.terraform.io/providers/hashicorp/google/latest/docs)
- [Terraform Google Modules GitHub](https://github.com/terraform-google-modules)
- [Terraform Samples](https://cloud.google.com/docs/samples?language=terraform)
- [Basic Commands](https://docs.cloud.google.com/docs/terraform/basic-commands)
