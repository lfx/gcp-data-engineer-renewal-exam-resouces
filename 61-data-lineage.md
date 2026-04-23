# 61. Data Lineage

## Executive Summary

Data lineage in Google Cloud tracks how data flows through your systems -- where it originates, how it is transformed, and where it ends up. It is managed through the **Data Lineage API** within **Dataplex** (formerly part of Data Catalog, now part of Knowledge Catalog). When enabled, lineage information is automatically captured for supported GCP services including BigQuery, Dataflow, Cloud Data Fusion, Dataproc, Cloud Composer, Vertex AI, and Looker. You can also ingest lineage from custom sources via the API or OpenLineage standard. Data lineage is essential for data governance, impact analysis, regulatory compliance, and debugging data quality issues.

## Architecture

### Core Concepts (Hierarchical Model)

1. **Process**: Represents a data transformation or movement operation (e.g., a BigQuery job, a Dataflow pipeline, a Composer DAG task).
2. **Run**: A single execution of a process (e.g., one execution of a scheduled query).
3. **Event**: Records the actual data movement within a run -- specifies source and target entities (tables, datasets, etc.).

```
Process (e.g., "ETL Pipeline")
   |
   +-- Run (e.g., "2024-01-15 execution")
        |
        +-- Event (Source: staging.raw_data -> Target: analytics.clean_data)
```

### Data Lineage Workflow

1. **Data Sources & Ingestion**:
   - **Automatic**: Supported GCP services automatically report lineage when the Data Lineage API is enabled.
   - **Custom**: Use the Data Lineage API or import OpenLineage events for unsupported systems.

2. **Lineage Platform**:
   - Data Lineage API is the single entry point for all lineage information.
   - Processes, stores, and indexes lineage data for querying.

3. **User Experience**:
   - **Visual exploration**: Interactive graph or list view in the Google Cloud console (Knowledge Catalog, BigQuery, Vertex AI).
   - **Programmatic access**: REST API for automation, custom reports, and integration.

### Supported Services (Automatic Lineage Capture)

| Service | Lineage Level | Notes |
|---------|--------------|-------|
| **BigQuery** | Table-level and column-level | Copy, load, query (DDL/DML), views, materialized views |
| **Dataflow** | Table-level | Pipeline-level lineage |
| **Cloud Data Fusion** | Table-level | Pipeline lineage |
| **Cloud Composer (Airflow)** | Table-level | DAG-level lineage |
| **Dataproc (Spark)** | Table-level | Managed Spark lineage |
| **Dataproc (Hive)** | Table-level | Hive query lineage |
| **Dataproc Serverless** | Table-level | Serverless Spark lineage |
| **Looker (Google Cloud core)** | Table-level | Preview |
| **Vertex AI** | Pipeline artifacts | Models, datasets, Feature Store |
| **Lakehouse (Iceberg REST Catalog)** | Table and column level | BigLake Iceberg tables |

### BigQuery Lineage Details

Automatically captured for:
- **New tables**: CREATE TABLE, CREATE TABLE AS SELECT, CREATE TABLE COPY, CREATE TABLE CLONE, CREATE VIEW, CREATE MATERIALIZED VIEW, copy jobs, load jobs (from GCS)
- **Existing tables**: SELECT (views), INSERT SELECT, MERGE, UPDATE, DELETE
- **NOT captured**: BigQuery Data Transfer Service recurring load jobs
- **Timing**: Lineage appears within **24 hours** after the BigQuery job completes

### Lineage Views

- **Graph view**: Interactive visualization of relationships between data assets and columns. Nodes represent entities; edges represent processes.
- **List view**: Tabular format with customizable columns and export capability.
- **Column-level lineage**: Shows dependencies between specific columns, labeled as "Exact copy" or "Other".

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Automatic capture for many GCP services | BigQuery lineage may take up to 24 hours to appear |
| Column-level lineage for BigQuery | Not all services support column-level lineage |
| OpenLineage standard integration | Custom sources require manual API integration |
| Cross-service lineage visibility | Requires enabling API in both recording and viewing projects |
| Supports impact analysis and compliance | DTS recurring load jobs are not captured |
| Free for automatic lineage capture | Custom lineage writing may incur API costs |

## Pricing & Cost Optimization

- **Data Lineage API**: No separate charge for automatic lineage capture from supported GCP services.
- **Dataplex API costs**: Lineage data is stored in Dataplex; costs may apply for custom lineage writes and API calls.
- **Knowledge Catalog costs**: Viewing lineage in the console uses Knowledge Catalog; see [Dataplex pricing](https://cloud.google.com/dataplex/pricing).
- **Cost optimization**: Enable lineage only in projects where you need it. Disable for non-production projects to minimize API usage.

## Limitations & Quotas

- Lineage is enabled **per project**, not per service. Enabling the Data Lineage API activates lineage for ALL supported services in the project.
- BigQuery lineage appears within **24 hours** (not real-time).
- BigQuery Data Transfer Service recurring load jobs do NOT generate lineage.
- Column-level lineage is only available for BigQuery jobs.
- Custom lineage requires `fullyQualifiedName` matching existing Knowledge Catalog entries for graph visualization.
- SQL statements in custom lineage process attributes are displayed as-is -- you must filter sensitive information yourself.
- Lineage information is captured across projects, so you need permissions in **multiple projects**.

## Security & Compliance

### IAM Roles

| Role | Purpose |
|------|---------|
| `roles/datalineage.viewer` | View lineage (needed in both recording and viewing projects) |
| `roles/bigquery.dataViewer` | View BigQuery table details in lineage |
| `roles/bigquery.resourceViewer` | View BigQuery job details |
| `roles/dataplex.catalogViewer` | View other cataloged assets |

### Compliance Benefits

- **Regulatory compliance**: Track data provenance for GDPR, CCPA, HIPAA.
- **Impact analysis**: Before changing a source table, see all downstream dependencies.
- **Root cause analysis**: Trace data quality issues back to their source.
- **Audit trail**: All lineage data is queryable and exportable for audit purposes.

## Operational Excellence & Reliability

1. **Enable early**: Enable the Data Lineage API as early as possible in your project lifecycle to capture maximum lineage history.
2. **Enable in both projects**: Lineage must be enabled in both the project where data is processed and the project where you view lineage.
3. **Use OpenLineage for custom sources**: Standardized format ensures future compatibility.
4. **Monitor lineage completeness**: Periodically verify that expected lineage events are being captured.
5. **Integrate with governance workflows**: Use lineage data in data governance tools and processes.

## Best Practices

1. **Enable Data Lineage API in all data projects** to capture comprehensive lineage.
2. **Use column-level lineage** for BigQuery to understand exact data flow between columns.
3. **Integrate OpenLineage** for non-GCP or custom data sources to get end-to-end visibility.
4. **Leverage programmatic access** (API) for automated lineage reporting and compliance documentation.
5. **Combine with Knowledge Catalog** for a unified data governance experience.
6. **Document custom processes**: Add the `sql` attribute to custom lineage processes for query visibility in the graph.
7. **Control lineage ingestion**: For Dataproc, you can control lineage ingestion at the service level.
8. **Review lineage before schema changes**: Use impact analysis to understand downstream effects.
9. **Export lineage data** for external compliance and audit systems.
10. **Assign viewer roles broadly**: Lineage is most useful when all stakeholders can view it.

## Alternatives & Comparison

| Feature | GCP Data Lineage (Dataplex) | Apache Atlas | dbt lineage | OpenLineage |
|---------|---------------------------|-------------|-------------|-------------|
| Managed service | Yes | No (self-hosted) | Built into dbt | Standard/framework |
| Automatic capture | Yes (GCP services) | No | dbt models only | Depends on integration |
| Column-level | BigQuery only | Yes | Yes | Depends on collector |
| Cross-service | Yes (GCP ecosystem) | Yes (Hadoop ecosystem) | dbt + connected tools | Yes (any compliant tool) |
| API-based | Yes | Yes | Yes | Yes |
| Cost | Included with GCP | Open source | Free / dbt Cloud | Open source |

## Exam Tips & Pitfalls

1. **Data lineage is part of Dataplex/Knowledge Catalog** (not a standalone service). Enable the "Data Lineage API."
2. **Enabled per project, not per service**: When you enable it, ALL supported services in that project start reporting lineage.
3. **BigQuery lineage delay**: Up to 24 hours. Not real-time.
4. **Column-level lineage**: Only for BigQuery, available in both graph and list views.
5. **Cross-project lineage**: Requires `datalineage.viewer` role in BOTH the recording project and the viewing project.
6. **OpenLineage integration**: GCP supports importing OpenLineage events for third-party/custom sources.
7. **Vertex AI lineage**: Pipeline artifacts, models, datasets, and Feature Store views are tracked.
8. **Not captured**: BigQuery Data Transfer Service recurring load jobs.
9. **Custom lineage**: Use the Data Lineage API with `fullyQualifiedName` matching Knowledge Catalog entries.
10. **No admin role needed**: Lineage capture happens automatically; you only need viewer roles to see it.

## References

- [About Data Lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [View Data Lineage](https://docs.cloud.google.com/dataplex/docs/use-lineage)
- [Data Lineage API Reference](https://docs.cloud.google.com/dataplex/docs/reference/data-lineage/rest)
- [Lineage Considerations](https://docs.cloud.google.com/dataplex/docs/lineage-considerations)
- [Integrate with OpenLineage](https://docs.cloud.google.com/dataplex/docs/open-lineage)
- [BigQuery Lineage](https://docs.cloud.google.com/dataplex/docs/about-data-lineage#bigquery)
- [Dataflow Lineage](https://docs.cloud.google.com/dataflow/docs/guides/lineage)
- [Composer Lineage](https://docs.cloud.google.com/composer/docs/composer-2/lineage-integration)
- [Vertex AI Pipeline Lineage](https://docs.cloud.google.com/vertex-ai/docs/pipelines/lineage)
- [Knowledge Catalog Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
