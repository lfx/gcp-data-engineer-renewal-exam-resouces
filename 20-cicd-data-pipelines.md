# 20. CI/CD for Data Pipelines

## Executive Summary

CI/CD (Continuous Integration / Continuous Deployment) for data pipelines applies software engineering practices to data workloads -- version controlling SQL, testing transformations, automating deployments, and managing environments. On GCP, the key tools are Cloud Build (CI/CD automation), Dataform (SQL version control and testing), Artifact Registry (storing build artifacts), Cloud Deploy (CD for GKE/Cloud Run), and standard Git workflows. The exam expects you to understand how to test data pipelines, deploy them safely, manage SQL as code, and implement GitOps patterns for data infrastructure.

---

## Architecture

### CI/CD Pipeline for Data Workloads

```
Developer
    |
    v
Git Repository (GitHub / GitLab / Bitbucket / Cloud Source Repos)
    |
    +--> Push to branch --> Cloud Build Trigger
                              |
                              v
                        CI Pipeline
                        +-- Step 1: Lint SQL / Python code
                        +-- Step 2: Run unit tests
                        +-- Step 3: Build container (if needed)
                        +-- Step 4: Push to Artifact Registry
                        +-- Step 5: Run integration tests
                              |
                              v
                        CD Pipeline
                        +-- Step 6: Deploy to staging
                        +-- Step 7: Run validation tests
                        +-- Step 8: Promote to production
                              |
                              v
                        Production Environment
                        (BigQuery, Dataflow, Dataproc, Composer)
```

### Data Pipeline-Specific CI/CD Concerns

| Concern | Software CI/CD | Data Pipeline CI/CD |
|---------|---------------|-------------------|
| **Artifacts** | Container images, binaries | SQL queries, DAGs, Beam pipelines, Spark jars |
| **Testing** | Unit, integration, E2E | Data quality, schema validation, business rule checks |
| **Deployment** | Rolling update, canary | Schema migration, query update, DAG deployment |
| **Rollback** | Revert container version | Revert query, restore table snapshot, time travel |
| **Environment parity** | Dev/staging/prod containers | Dev/staging/prod datasets, separate projects |

---

## Core CI/CD Tools on GCP

### Cloud Build

Cloud Build is GCP's serverless CI/CD platform that executes build steps defined in `cloudbuild.yaml`.

```yaml
# cloudbuild.yaml for a Dataflow pipeline
steps:
  # Step 1: Run unit tests
  - name: 'python:3.11-slim'
    id: 'test'
    entrypoint: /bin/sh
    args:
      - -c
      - 'pip install -r requirements.txt && python -m pytest tests/ -v'

  # Step 2: Build container image
  - name: 'gcr.io/cloud-builders/docker'
    id: 'build'
    args: ['build', '-t', 'us-central1-docker.pkg.dev/$PROJECT_ID/repo/pipeline:$SHORT_SHA', '.']

  # Step 3: Push to Artifact Registry
  - name: 'gcr.io/cloud-builders/docker'
    id: 'push'
    args: ['push', 'us-central1-docker.pkg.dev/$PROJECT_ID/repo/pipeline:$SHORT_SHA']

  # Step 4: Deploy Dataflow Flex Template
  - name: 'gcr.io/google.com/cloudsdktool/cloud-sdk'
    id: 'deploy'
    entrypoint: gcloud
    args:
      - dataflow
      - flex-template
      - run
      - pipeline-$SHORT_SHA
      - --template-file-gcs-location=gs://templates/pipeline.json
      - --region=us-central1
```

**Cloud Build Features:**
- Serverless -- no infrastructure to manage
- Build triggers on Git push, tag, PR
- Custom builders (custom Docker images for build steps)
- Private pools for VPC-SC compliance
- Build approval gates (manual approval before deployment)
- Substitution variables ($PROJECT_ID, $SHORT_SHA, $BRANCH_NAME)

### Dataform for SQL CI/CD

Dataform provides native version control, testing, and deployment for SQL transformations:

```
Git Repository (connected to Dataform)
    |
    +--> Development Workspace (per developer)
    |         |
    |         +--> Write SQLX files
    |         +--> Test locally (compiled graph)
    |         +--> Push to branch
    |
    +--> Release Configuration (e.g., production)
    |         |
    |         +--> Compilation result (snapshot of code)
    |         +--> Version pinning (Git commitish)
    |
    +--> Workflow Configuration (scheduling)
              |
              +--> Scheduled execution (cron)
              +--> OR triggered via Workflows / Composer
```

**Dataform CI/CD Features:**
- **Git integration**: GitHub, GitLab, Bitbucket, Azure DevOps
- **Development workspaces**: Isolated work environments per developer
- **Assertions**: Data quality tests that run with every execution
- **Release configurations**: Pin to specific Git commits for reproducibility
- **Workflow configurations**: Schedule executions with cron expressions
- **Compilation results**: Immutable snapshots of SQL workflows

### Artifact Registry

- Store container images for Dataflow Flex Templates
- Store Python packages (PyPI) for custom Composer dependencies
- Store Maven/Gradle artifacts for Java Beam pipelines
- Regional and multi-regional repositories
- IAM-based access control
- Vulnerability scanning for container images

---

## Testing Data Pipelines

### Test Pyramid for Data Pipelines

```
                    /\
                   /  \
                  / E2E \          End-to-end pipeline tests
                 /________\        (staging environment)
                /          \
               / Integration \     Integration tests
              /______________\     (mock services, test datasets)
             /                \
            /    Unit Tests     \   Unit tests
           /____________________\   (individual functions, transforms)
```

### Testing Strategies by Pipeline Type

| Pipeline Type | Unit Test | Integration Test | E2E Test |
|--------------|-----------|-----------------|----------|
| **BigQuery SQL** | Dataform assertions | Test against dev dataset | Run full workflow in staging |
| **Dataflow** | Test DoFns individually | TestPipeline with DirectRunner | Deploy to staging with sample data |
| **Dataproc Spark** | Test functions with pytest/ScalaTest | Local Spark with sample data | Submit to staging cluster |
| **Composer DAGs** | Parse DAGs, test Python logic | Test operators individually | Run DAG in staging environment |

### Dataform Assertions (SQL Tests)

```sql
-- definitions/assertions/assert_no_nulls.sqlx
config {
  type: "assertion",
  database: "project",
  schema: "dataset",
  tags: ["data-quality"]
}

SELECT * FROM ${ref("customers")}
WHERE customer_id IS NULL
   OR email IS NULL
-- Returns rows that violate the assertion (should return 0 rows)
```

**Built-in Assertion Types:**
- `uniqueKey`: Verify column uniqueness
- `nonNull`: Verify columns are not null
- `rowConditions`: Custom SQL conditions per row
- Manual assertions: Custom SQL queries

### Dataflow Testing

```python
# Unit test for a DoFn
def test_parse_json():
    with TestPipeline() as p:
        input = p | beam.Create(['{"name": "Alice", "age": 30}'])
        output = input | beam.ParDo(ParseJsonFn())
        assert_that(output, equal_to([{'name': 'Alice', 'age': 30}]))

# Integration test with DirectRunner
def test_pipeline():
    with TestPipeline() as p:
        input = p | beam.io.ReadFromText('test_data.csv')
        output = input | MyTransform()
        output | beam.io.WriteToText('output')
```

### BigQuery SQL Testing Patterns

1. **Test against dev dataset**: Run queries against a dev copy of production data
2. **Use table decorators for time travel**: Test against historical data snapshots
3. **Assert row counts**: Verify expected row counts after transformations
4. **Schema validation**: Check that output schema matches expected schema
5. **Data diff**: Compare output against a known-good baseline

---

## Deployment Strategies

### Strategy 1: Blue-Green for Data Pipelines

```
Blue (current production)          Green (new version)
+-------------------+              +-------------------+
| BigQuery dataset  |              | BigQuery dataset  |
| "prod"            |              | "prod_v2"         |
+-------------------+              +-------------------+
        |                                   |
Verify green is correct           Switch views/aliases
        |                                   |
        +-- Swap prod alias to green -------+
```

### Strategy 2: Canary for Streaming Pipelines

```
Production Dataflow Job (90% traffic)
    |
    +--> Pub/Sub subscription (main)
    |
Canary Dataflow Job (10% traffic)
    |
    +--> Pub/Sub subscription (canary)
    |
Compare output quality --> Promote or rollback
```

### Strategy 3: Shadow (Parallel) Deployment

```
Production Pipeline (writes to prod tables)
    |
Shadow Pipeline (writes to shadow tables, same input)
    |
Compare results --> If match, swap shadow to production
```

### Strategy 4: GitOps for DAG Deployment

```
Developer --> PR to main branch
    |
    v
Cloud Build Trigger
    |
    +--> Lint DAGs (airflow dags test)
    +--> Run unit tests
    +--> Deploy to staging GCS bucket
    +--> Run staging validation
    +--> Deploy to production GCS bucket
```

---

## Tradeoffs

| Approach | Strengths | Weaknesses |
|----------|-----------|------------|
| **Dataform for SQL CI/CD** | Built-in Git, assertions, scheduling | BigQuery-only; limited to SQL |
| **Cloud Build + custom scripts** | Flexible, any pipeline type | More setup required; custom test infrastructure |
| **Composer DAG CI/CD** | Test DAGs end-to-end | Complex; requires staging Composer environment |
| **Terraform for infra-as-code** | Reproducible infrastructure | Learning curve; state management |
| **GitOps** | Declarative, auditable, rollback-friendly | Requires Git discipline; merge conflicts |

### Environment Strategies

| Strategy | Description | Cost | Isolation |
|----------|-------------|------|-----------|
| **Separate projects** | Dev, staging, prod in different GCP projects | High | Complete |
| **Separate datasets** | Dev, staging, prod datasets in same project | Medium | Partial |
| **Dataset suffixes** | `table_dev`, `table_staging`, `table_prod` | Low | Minimal |
| **Dataform compilation variables** | Different configs per environment | Low | Good |

---

## Pricing & Cost Optimization

| Service | Pricing | Free Tier |
|---------|---------|-----------|
| **Cloud Build** | $0.003/build-minute (default pool) | 120 build-minutes/day |
| **Artifact Registry** | $0.10/GB storage + network egress | 500 MB storage |
| **Cloud Deploy** | Free for delivery pipeline; underlying resource costs | N/A |
| **Dataform** | Free (included with BigQuery) | N/A |
| **Cloud Source Repositories** | $1/project-user/month; $0.10/GB storage | 5 users, 50 GB free |

### Optimization Tips

1. **Use Cloud Build caching** -- Cache Docker layers and dependencies between builds
2. **Use Dataform for SQL testing** -- Free; no additional infrastructure needed
3. **Run tests in parallel** -- Cloud Build supports parallel steps to reduce build time
4. **Use staging datasets instead of staging projects** -- Reduce infrastructure duplication cost
5. **Limit E2E test scope** -- Use sampled data for integration tests to reduce BigQuery costs
6. **Clean up test resources** -- Delete test datasets, tables, and Dataflow jobs after CI runs

---

## Limitations & Quotas

### Cloud Build
- Max 10 concurrent builds (default pool, adjustable)
- Max build duration: 24 hours (default pool)
- Max 100 build triggers per project
- Private pools: VPC-SC compliant but additional cost

### Dataform
- Max 1,000 actions per workflow invocation
- Git providers: GitHub, GitLab, Bitbucket, Azure DevOps
- No support for non-BigQuery warehouses

### Artifact Registry
- Max 10,000 container images per repository
- Max 5 TB per repository
- Vulnerability scanning for OS packages (not application dependencies)

---

## Security & Compliance

### CI/CD Security Best Practices

1. **Principle of least privilege**: Each Cloud Build step runs with specific IAM permissions; use dedicated service accounts per pipeline stage
2. **Separate CI/CD service accounts**: Do not use the default Compute Engine service account
3. **Private pools**: Use Cloud Build private pools for VPC-SC compliance and private network access
4. **Secret management**: Store credentials in Secret Manager; reference in Cloud Build with `--secret`
5. **Deployment approval**: Use Cloud Build manual approval gates for production deployments
6. **Binary authorization**: For container-based pipelines, require signed attestations before deployment
7. **Vulnerability scanning**: Enable Artifact Registry vulnerability scanning for container images
8. **Audit trail**: Cloud Build history + Git history provides complete audit trail for all changes

### Terraform + Cloud Build for Infrastructure

```yaml
# cloudbuild-tf-plan.yaml
steps:
  - name: 'hashicorp/terraform'
    args: ['init']
  - name: 'hashicorp/terraform'
    args: ['plan', '-out=tfplan']
  - name: 'hashicorp/terraform'
    args: ['show', '-json', 'tfplan']
    # Policy validation with OPA
  - name: 'openpolicyagent/opa'
    args: ['eval', '--data', 'policies/', '--input', 'tfplan.json', 'data.terraform.deny']
```

---

## Operational Excellence & Reliability

### GitOps Workflow for Data Pipelines

```
Feature Branch --> PR --> Code Review --> Merge to main
    |                                         |
    v                                         v
CI: Lint + Test + Build              CD: Deploy to staging --> Validate --> Deploy to prod
```

### Rollback Strategies

| Component | Rollback Method |
|-----------|----------------|
| **BigQuery SQL** | Re-execute previous Dataform release; BigQuery time travel |
| **Dataflow** | Deploy previous Flex Template version; drain current job |
| **Composer DAGs** | Revert GCS DAG bucket to previous version (Git history) |
| **Dataproc jobs** | Resubmit with previous JAR/PySpark version from Artifact Registry |
| **Infrastructure** | Terraform rollback to previous state; revert Git commit |

### Version Control for SQL

**Dataform Approach:**
```
repository/
  definitions/
    sources/
      raw_events.sqlx          # Source declarations
    staging/
      stg_events.sqlx          # Staging transformations
    marts/
      dim_customers.sqlx       # Business-level tables
      fct_orders.sqlx
    assertions/
      assert_unique_orders.sqlx # Data quality tests
  includes/
    constants.js               # Reusable variables
  dataform.json                # Project configuration
```

**Scheduled Queries + Git:**
```
sql/
  daily/
    etl_customers.sql
    etl_orders.sql
  weekly/
    agg_weekly_metrics.sql
deploy/
  deploy_scheduled_queries.sh  # Script to update BigQuery scheduled queries
```

---

## Best Practices

1. **Treat SQL as code** -- Version control all SQL in Git; use Dataform for BigQuery transformations
2. **Automate everything** -- CI/CD pipeline should lint, test, build, and deploy without manual intervention
3. **Test at multiple levels** -- Unit tests for functions, integration tests for pipeline steps, E2E tests for full pipelines
4. **Use environment separation** -- Dev, staging, and production environments with appropriate data isolation
5. **Implement data quality checks in CI** -- Dataform assertions, BigQuery row/count checks, schema validation
6. **Version Dataflow templates** -- Use Flex Templates with container image tags for versioned deployments
7. **Implement approval gates for production** -- Cloud Build manual approval or PR-based deployment triggers
8. **Use GitOps for Composer DAGs** -- CI/CD pipeline syncs DAGs from Git to GCS bucket; never edit DAGs directly
9. **Maintain deployment history** -- Cloud Build history, Artifact Registry versions, Git tags for traceability
10. **Test DAG integrity** -- Parse DAGs during CI to catch syntax errors before deployment

---

## Alternatives & Comparison

| Scenario | Recommended Approach |
|----------|---------------------|
| SQL transformation CI/CD | Dataform (built-in Git, assertions, releases) |
| Dataflow pipeline CI/CD | Cloud Build + Flex Templates + Artifact Registry |
| Composer DAG deployment | Cloud Build + GCS bucket sync |
| Infrastructure-as-code | Terraform + Cloud Build |
| BigQuery schema management | Dataform or Terraform BigQuery provider |
| ML pipeline CI/CD | Vertex AI Pipelines + Cloud Build |
| Multi-cloud CI/CD | GitHub Actions / GitLab CI (external) + GCP deployment |

---

## Exam Tips & Pitfalls

1. **Dataform is the answer for SQL version control** -- When the question mentions versioning SQL transformations, Dataform is the primary answer.
2. **Cloud Build is not Cloud Deploy** -- Cloud Build handles CI (build and test). Cloud Deploy handles CD (progressive delivery to targets). For data pipelines, Cloud Build often does both.
3. **Flex Templates vs Classic Templates** -- Flex Templates package as container images (versioned via Artifact Registry). Classic Templates package as JSON specs in GCS. Flex Templates are preferred for CI/CD.
4. **DAG deployment to Composer** -- DAGs are deployed by copying Python files to the GCS DAGs folder. CI/CD automates this via `gsutil cp` or `gcloud storage cp`.
5. **Testing data pipelines requires test data** -- The exam may ask about maintaining test datasets. Use BigQuery dataset copies, sampled data, or synthetic data generators.
6. **Dataform assertions run during execution** -- They are NOT separate CI steps. They run alongside the SQL workflow and halt on failure.
7. **Cloud Build private pools for VPC-SC** -- If the question mentions VPC Service Controls and CI/CD, the answer likely involves private pools.
8. **Rollback for BigQuery** -- BigQuery time travel (up to 7 days) allows querying previous table states. This is a form of rollback.
9. **GitOps = declarative + Git as source of truth** -- If the question describes "environments as code" or "Git-based deployment," the answer is GitOps with Cloud Build.
10. **Approval gates** -- Cloud Build supports manual approval. This is important for production deployments where human review is required.
11. **Dataform release configurations** -- Pin releases to specific Git commits (commitish). This ensures reproducibility and enables rollback by deploying a previous release.

---

## References

- [GitOps-style CI/CD with Cloud Build](https://docs.cloud.google.com/kubernetes-engine/docs/tutorials/gitops-cloud-build)
- [Cloud Build Overview](https://docs.cloud.google.com/build/docs/overview)
- [Cloud Build Configuration File Schema](https://docs.cloud.google.com/build/docs/build-config-file-schema)
- [Cloud Build Triggers](https://docs.cloud.google.com/build/docs/triggers)
- [Cloud Build Private Pools](https://docs.cloud.google.com/build/docs/private-pools/private-pools-overview)
- [Cloud Build Approval Gates](https://docs.cloud.google.com/build/docs/securing-builds/gate-builds-on-approval)
- [Dataform Overview](https://docs.cloud.google.com/dataform/docs/overview)
- [Dataform SQL Workflows](https://docs.cloud.google.com/dataform/docs/sql-workflows)
- [Dataform Assertions](https://docs.cloud.google.com/dataform/docs/assertions)
- [Dataform Release Configurations](https://docs.cloud.google.com/dataform/docs/release-configurations)
- [Artifact Registry Overview](https://docs.cloud.google.com/artifact-registry/docs/overview)
- [Cloud Deploy Overview](https://docs.cloud.google.com/deploy/docs/overview)
- [Cloud Deploy Canary Deployment](https://docs.cloud.google.com/deploy/docs/deployment-strategies/canary)
- [Managing Infrastructure as Code with Terraform and Cloud Build](https://docs.cloud.google.com/docs/terraform/resource-management/managing-infrastructure-as-code)
- [Business Continuity with CI/CD on Google Cloud](https://docs.cloud.google.com/architecture/business-continuity-with-cicd-on-google-cloud)
- [Security Foundations Deployment Methodology](https://docs.cloud.google.com/architecture/blueprints/security-foundations/deployment-methodology)
