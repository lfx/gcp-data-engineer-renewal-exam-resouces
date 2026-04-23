# Dataform -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Dataform is a fully managed service within Google Cloud for developing, testing, version-controlling, and scheduling complex SQL workflows that transform data in BigQuery. It uses **Dataform core**, an open-source meta-language built on top of SQL (files use the `.sqlx` extension), providing dependency management, automated data quality testing (assertions), and inline documentation. Dataform compiles SQLX into standard GoogleSQL, resolves the dependency tree, and executes the resulting SQL statements in BigQuery in the correct order. It is tightly integrated with BigQuery and is the recommended transformation layer for ELT pipelines that land raw data into BigQuery first and then transform it in place.

---

## Architecture

### Core Workflow

1. **Repositories** -- A Dataform repository stores all SQLX and JavaScript files that define a workflow. Repositories support Git-based version control and can be linked to third-party Git providers (GitHub, GitLab, Bitbucket).
2. **Development Workspaces** -- Within a repository, developers create isolated workspaces where they write, compile, test, and push changes back to the main branch via Git.
3. **Dataform Core (SQLX)** -- An extension of SQL where each `.sqlx` file declares a database relation (table, view, incremental table, materialized view) plus its configuration, dependencies, documentation, and assertions.
4. **Compilation** -- Dataform compiles SQLX into standard SQL in a hermetic, sandboxed environment (no internet access, no external API calls). During compilation it:
   - Adds boilerplate DDL (`CREATE TABLE`, `INSERT`, `MERGE`, etc.)
   - Transpiles any inline JavaScript to SQL
   - Resolves all `ref()` references into fully qualified table names
   - Builds the dependency tree (DAG)
   - Checks for missing or circular dependencies
5. **Execution** -- Dataform runs the compiled SQL in BigQuery following the dependency order, then runs assertion queries.

### Key File Types

| File Type | Purpose |
|-----------|---------|
| `definitions/*.sqlx` | Table, view, incremental table, assertion, or operations definitions |
| `definitions/sources/*.sqlx` | Data source declarations (`type: "declaration"`) |
| `includes/*.js` | Reusable JavaScript functions and constants |
| `workflow_settings.yaml` | Repository-wide settings (project, dataset, location, variables) |

### Dependency Management

Dependencies are declared in two ways:

- **`ref()` function** -- Referencing another table inline in a `SELECT` statement automatically creates a dependency edge.
- **`config` block `dependencies`** -- Explicitly listing dependencies for actions that are not directly referenced in the query body.

Supported dependency types: data source declarations, tables/views, custom SQL operations (with `hasOutput: true`), and assertions.

### Scheduling & Execution

- **Release Configurations** -- Define how and when compilation results are created (e.g., on a cron schedule) with optional compilation overrides (project, schema suffix, table prefix, compilation variables).
- **Workflow Configurations** -- Select a release configuration, choose which actions/tags to run, and set the execution schedule.
- **External Orchestration** -- Scheduling can also be done via Cloud Composer (Managed Airflow) or Workflows + Cloud Scheduler using the Dataform API.
- **Tags** -- Actions can be tagged (e.g., `"daily"`, `"hourly"`) so that scheduled runs target only specific subsets.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Native BigQuery integration; no infrastructure to manage | Only supports BigQuery as a target warehouse |
| Git-based version control built in | Cannot call external APIs during compilation (hermetic sandbox) |
| Declarative dependency management via `ref()` | Limited to SQL/SQLX; not suitable for complex Python/Spark transformations |
| Built-in assertions for data quality | No built-in orchestration across non-Dataform tasks (need Composer or Workflows) |
| Compilation overrides enable dev/staging/prod isolation | Incremental tables require careful design of `uniqueKey` and `WHERE` clauses |
| Open-source Dataform core and CLI available | Visual pipeline designer not available; code-first approach only |

---

## Pricing & Cost Optimization

Dataform itself has **no additional per-execution charge** -- you pay only for the BigQuery resources consumed when your SQL workflows run. Key cost considerations:

- **BigQuery compute** -- On-demand pricing (per TB scanned) or flat-rate/edition pricing (slots). Optimizing your SQL (avoiding `SELECT *`, using partitioning, clustering) directly reduces cost.
- **BigQuery storage** -- Standard and long-term storage rates apply to all tables Dataform creates.
- **Compilation** -- Free; happens in a managed sandbox.
- **Repository and workspace management** -- Free.

### Cost Optimization Tips

1. Use **incremental tables** instead of full table rebuilds where possible.
2. Use `updatePartitionFilter` with partitioned incremental tables to limit merge scans.
3. Leverage `pre_operations` with BigQuery scripting to avoid full table scans of source partitioned tables.
4. Set the `protected: true` property on incremental tables built from transient data to prevent accidental full refreshes.
5. Use compilation overrides to target a development dataset during dev, avoiding writes to production tables.

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| Target warehouse | BigQuery only |
| Compilation | Hermetic -- no internet access, no external API calls |
| Concurrent executions | Subject to BigQuery concurrent query limits and Dataform API rate limits |
| Repository Git providers | GitHub, GitLab, Azure DevOps, Bitbucket supported; SSH key authentication |
| SQLX language | SQL + limited JavaScript; no Python, Spark, or external language support |
| Compilation result | Same code always compiles to same SQL (deterministic) |
| Scheduling granularity | Cron-based via workflow configurations or external orchestrators |
| API rate limits | Subject to standard GCP API quotas |
| Single-region | Each repository is created in a single region; cross-region not supported |

---

## Security & Compliance

### IAM Roles

| Role | Scope |
|------|-------|
| `roles/dataform.admin` | Full access to all Dataform resources |
| `roles/dataform.editor` | Edit workspaces, trigger executions |
| `roles/dataform.viewer` | Read-only access |
| `roles/dataform.codeCreator` / `codeEditor` / `codeOwner` | Fine-grained code-level permissions |

### Service Accounts

- **Default Dataform service agent** (`service-PROJECT_NUMBER@gcp-sa-dataform.iam.gserviceaccount.com`) -- automatically created when you create your first repository. Needs `BigQuery Data Editor`, `BigQuery Job User`, and `BigQuery Data Viewer` roles.
- **Custom service accounts** -- Can be configured per repository or per workflow configuration. The default service agent needs `Service Account User` and `Service Account Token Creator` on the custom SA.
- **Strict act-as mode** -- Recommended security hardening; ensures that the service account used for execution is explicitly authorized.

### Additional Security

- **VPC Service Controls** -- Supported; requests from Dataform that use the service agent remain within the VPC-SC perimeter of the project.
- **Secret Manager integration** -- Dataform can access secrets stored in Secret Manager for Git authentication tokens.
- **Column-level security** -- Dataform supports BigQuery policy tags for column-level access control.
- **Audit logging** -- All Dataform API calls are logged in Cloud Audit Logs.

---

## Operational Excellence & Reliability

- **Hermetic compilation** guarantees that the same code always produces the same SQL, enabling reproducible builds.
- **Compilation overrides** and **workspace compilation overrides** let you separate dev, staging, and production environments using different projects, schema suffixes, or table prefixes (including the dynamic `${workspaceName}` variable).
- **Release + Workflow configurations** decouple compilation from execution, allowing you to schedule automatic releases and executions independently.
- **Assertions** (built-in `nonNull`, `uniqueKey`, `uniqueKeys`, `rowConditions`, and custom assertion files) run automatically after table creation to catch data quality issues early.
- **Execution tags** let you selectively run subsets of your workflow, useful for debugging or partial refreshes.
- **Execution logs** show exactly which SQL was run, whether assertions passed, and how long each action took.
- **`disabled: true`** on a table definition prevents it from running while keeping it in the dependency graph -- useful for temporarily disabling broken actions.

---

## Best Practices

1. **Use `ref()` everywhere** -- Never hard-code table names; always use `ref()` so Dataform can track dependencies and apply compilation overrides.
2. **Organize files by domain** -- Use subdirectories under `definitions/` (e.g., `staging/`, `marts/`, `sources/`).
3. **Define source declarations** -- Declare all external data sources so dependencies are explicit and the DAG is complete.
4. **Add assertions to every important table** -- At minimum, use `nonNull` on primary keys and `uniqueKey` on dimension tables.
5. **Use incremental tables wisely** -- Define proper `uniqueKey`, use `${when(incremental(), ...)}` for conditional WHERE clauses, and use `updatePartitionFilter` on partitioned tables.
6. **Leverage JavaScript includes** -- Centralize reusable logic (e.g., date macros, standard transformations) in `includes/*.js`.
7. **Use compilation variables** for environment-specific logic (e.g., `executionSetting: dev` vs. `prod`).
8. **Enable strict act-as mode** on repositories for tighter security.
9. **Use custom service accounts** per workflow configuration following the principle of least privilege.
10. **Tag your actions** and use workflow configurations to run only relevant subsets on different schedules.

---

## Alternatives & Comparison

| Feature | Dataform | dbt (on BigQuery) | Cloud Data Fusion | Dataflow |
|---------|----------|-------------------|-------------------|----------|
| Paradigm | SQL-first ELT | SQL-first ELT | Visual ETL/ELT | Code-first ETL/ELT (Beam) |
| Language | SQLX (SQL + JS) | SQL + Jinja | No-code / low-code | Java, Python, Go |
| Target | BigQuery only | Multi-warehouse | Multi-target | Multi-sink |
| Managed | Fully managed in GCP | dbt Cloud or self-hosted | Fully managed | Fully managed |
| Streaming | No | No | Yes (real-time pipelines) | Yes (Apache Beam) |
| Testing | Built-in assertions | Built-in tests | Limited | Custom (unit tests) |
| Version Control | Built-in Git | Git (external) | Export/import pipelines | Git (external) |
| Scheduling | Built-in + Composer/Workflows | dbt Cloud scheduler | Built-in + Composer | External (Composer, etc.) |
| Cost | Free (pay only for BQ) | dbt Cloud has per-seat pricing | Instance hourly cost + Dataproc | Per-job (vCPU, memory, shuffle) |

**When to choose Dataform**: You need SQL-based transformations within BigQuery, want a managed service with Git integration, and your data is already in BigQuery (ELT pattern).

---

## Exam Tips & Pitfalls

1. **Dataform is BigQuery-only** -- If the exam scenario involves transforming data in Spanner, Cloud SQL, or another warehouse, Dataform is not the answer.
2. **Dataform vs. dbt** -- On the exam, Dataform is the "Google-native" answer for SQL transformations in BigQuery. dbt may not appear as an option.
3. **Incremental tables** -- Know the difference between append-only (`INSERT`) and merge (`uniqueKey` + `MERGE`). If `uniqueKey` is set, Dataform uses a `MERGE` statement.
4. **`ref()` function** -- The exam may test whether you know that `ref()` both creates a dependency AND resolves to the fully qualified table name.
5. **Hermetic compilation** -- Dataform cannot call external APIs at compile time. This is by design for reproducibility.
6. **Assertions are not blocking by default** -- Assertions run after table creation. A failed assertion does not roll back the table. You must configure downstream dependencies on assertions to gate execution.
7. **Scheduling** -- Dataform has built-in scheduling via release + workflow configurations, but for cross-service orchestration (e.g., load data first, then transform), use Cloud Composer or Workflows.
8. **Service accounts** -- The default Dataform service agent needs BigQuery roles. Custom service accounts require additional IAM grants (`iam.serviceAccountUser`, `iam.serviceAccountTokenCreator`).
9. **Compilation overrides** -- Know the three levels: workflow_settings.yaml defaults, workspace compilation overrides, and release configuration overrides.
10. **Tags** -- Tags on SQLX files let you selectively run parts of the workflow. This is useful for scenarios like "run only hourly tables every hour."

---

## References

- [Dataform Overview](https://docs.cloud.google.com/dataform/docs/overview)
- [Introduction to SQL Workflows](https://docs.cloud.google.com/dataform/docs/sql-workflows)
- [Set Dependencies](https://docs.cloud.google.com/dataform/docs/dependencies)
- [Create Tables (including incremental)](https://docs.cloud.google.com/dataform/docs/create-tables)
- [Test Data Quality (Assertions)](https://docs.cloud.google.com/dataform/docs/assertions)
- [Access Control](https://docs.cloud.google.com/dataform/docs/access-control)
- [Configure Compilation](https://docs.cloud.google.com/dataform/docs/configure-compilation)
- [Schedule Runs](https://docs.cloud.google.com/dataform/docs/schedule-runs)
- [Manage Repository Settings](https://docs.cloud.google.com/dataform/docs/manage-repository)
- [Managing Code Lifecycle](https://docs.cloud.google.com/dataform/docs/managing-code-lifecycle)
- [Dataform Core Reference](https://docs.cloud.google.com/dataform/docs/reference/dataform-core-reference)
- [Schedule Dataform with Workflows](https://docs.cloud.google.com/workflows/docs/schedule-execute-dataform-sql-workflow)
