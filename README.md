# Professional Data Engineer Renewal - Study Topics

> Extracted line-by-line from the [Professional Data Engineer Renewal Exam Guide](https://services.google.com/fh/files/misc/professional_data_engineer_renewal_exam_guide_english.pdf)

---

## Section 1: Designing Data Processing Systems (~25%)

> Combined document: [Section-1-Designing-Data-Processing-Systems.md](Section-1-Designing-Data-Processing-Systems.md)

### 1.1 Designing for security and compliance

1. [Regional considerations (data sovereignty) for data access and storage](01-regional-considerations-data-sovereignty.md)
2. [Legal and regulatory compliance (GDPR, HIPAA, CCPA, data residency)](02-legal-regulatory-compliance.md)

### 1.2 Designing for reliability and fidelity

3. [Dataform (SQL workflow for data transformation)](03-dataform.md)
4. [Dataflow (Apache Beam managed service, batch & streaming)](04-dataflow.md)
5. [Cloud Data Fusion (CDAP-based visual ETL / data integration)](05-cloud-data-fusion.md)
6. [Prompting LLMs for query generation (Gemini in BigQuery, natural language to SQL)](06-llm-query-generation.md)
7. [Data validation (Great Expectations patterns, Dataflow assertions, data quality checks)](07-data-validation.md)

### 1.3 Designing for flexibility and portability

8. [Data staging (landing zones, raw/curated/refined layers)](08-data-staging.md)
9. [Data cataloging (Dataplex Catalog, Data Catalog)](09-data-cataloging.md)
10. [Data profiling (automated schema and statistics discovery)](10-data-profiling.md)
11. [Data discovery (search, tagging, metadata)](11-data-discovery.md)
12. [Data governance (policies, lineage, classification)](12-data-governance.md)

---

## Section 2: Ingesting and Processing the Data (~10%)

> Combined document: [Section-2-Ingesting-and-Processing-Data.md](Section-2-Ingesting-and-Processing-Data.md)

### 2.1 Planning the data pipelines

13. [Defining data transformation logic (SQL, Python, Spark transforms)](13-data-transformation-logic.md)
14. [Orchestration logic (DAGs, dependencies, scheduling patterns)](14-orchestration-logic.md)

### 2.2 Building the pipelines

15. [Transformations - Processing logic (Dataflow, Dataproc, BigQuery SQL)](15-processing-logic.md)
16. [AI data enrichment (Document AI, Vision AI, NLP API, Gemini for enrichment)](16-ai-data-enrichment.md)

### 2.3 Deploying and operationalizing the pipelines

17. [Cloud Composer (managed Apache Airflow)](17-cloud-composer.md)
18. [Workflows (serverless workflow orchestration)](18-workflows.md)
19. [Job automation and orchestration patterns](19-job-automation-orchestration.md)
20. [CI/CD for data pipelines (Continuous Integration and Continuous Deployment)](20-cicd-data-pipelines.md)

---

## Section 3: Storing the Data (~25%)

> Combined document: [Section-3-Storing-the-Data.md](Section-3-Storing-the-Data.md)

### 3.1 Selecting storage systems

21. [BigQuery (serverless data warehouse, analytics)](21-bigquery.md)
22. [BigLake (unified storage engine, external tables with fine-grained access)](22-biglake.md)
23. [AlloyDB (PostgreSQL-compatible, HTAP database)](23-alloydb.md)
24. [Bigtable (wide-column NoSQL, low-latency at scale)](24-bigtable.md)
25. [Spanner (globally distributed relational database)](25-spanner.md)
26. [Cloud SQL (managed MySQL, PostgreSQL, SQL Server)](26-cloud-sql.md)
27. [Cloud Storage (object storage, GCS buckets, storage classes)](27-cloud-storage.md)
28. [Firestore (serverless NoSQL document database)](28-firestore.md)
29. [Memorystore (managed Redis and Memcached)](29-memorystore.md)

### 3.3 Using a data lake

30. [Managing the data lake (discovery, access controls, cost controls)](30-managing-data-lake.md)
31. [Data lake architecture on GCS and BigLake](31-data-lake-architecture.md)
32. [BigLake external tables and Iceberg tables](32-biglake-iceberg-tables.md)

### 3.4 Designing for a data platform

33. [Dataplex (intelligent data fabric, data mesh)](33-dataplex.md)
34. [Dataplex Catalog (unified metadata management)](34-dataplex-catalog.md)
35. [Building a data platform with BigQuery and Cloud Storage](35-building-data-platform.md)
36. [Federated governance model for distributed data systems (data mesh patterns)](36-federated-governance.md)

---

## Section 4: Preparing and Using Data for Analysis (~25%)

> Combined document: [Section-4-Preparing-and-Using-Data-for-Analysis.md](Section-4-Preparing-and-Using-Data-for-Analysis.md)

### 4.1 Preparing data for visualization

37. [Data masking (dynamic data masking, column-level security)](37-data-masking.md)
38. [Identity and Access Management (IAM) for data access](38-iam-data-access.md)
39. [Cloud Data Loss Prevention (Cloud DLP) - sensitive data detection and de-identification](39-cloud-dlp.md)
40. [Looker / Looker Studio integration patterns](40-looker-visualization.md)

### 4.2 Preparing data for AI and ML

41. [Feature engineering (BigQuery feature transforms, Vertex AI Feature Store)](41-feature-engineering.md)
42. [Training machine learning models (BigQuery ML, Vertex AI)](42-training-ml-models.md)
43. [Serving machine learning models (Vertex AI endpoints, BigQuery ML prediction)](43-serving-ml-models.md)
44. [BigQuery ML (CREATE MODEL, ML.PREDICT, supported model types)](44-bigquery-ml.md)
45. [Preparing unstructured data for embeddings (text, image, multimodal)](45-embeddings-unstructured-data.md)
46. [Retrieval-Augmented Generation (RAG) on GCP (Vertex AI Search, vector search)](46-rag-on-gcp.md)
47. [Vector search in BigQuery](47-vector-search-bigquery.md)

### 4.3 Sharing data

48. [BigQuery data sharing (authorized datasets, authorized views)](48-bigquery-data-sharing.md)
49. [Analytics Hub (data exchange, shared datasets, linked datasets)](49-analytics-hub.md)

---

## Section 5: Maintaining and Automating Data Workloads (~15%)

> Combined document: [Section-5-Maintaining-and-Automating-Data-Workloads.md](Section-5-Maintaining-and-Automating-Data-Workloads.md)

### 5.2 Designing automation and repeatability

50. [Scheduling and orchestrating jobs (Cloud Scheduler, Cloud Composer, cron)](50-scheduling-orchestrating-jobs.md)
51. [Repeatable pipeline patterns (templated Dataflow jobs, parameterized queries)](51-repeatable-pipeline-patterns.md)

### 5.3 Organizing workloads based on business requirements

52. [BigQuery Editions (Standard, Enterprise, Enterprise Plus)](52-bigquery-editions.md)
53. [BigQuery reservations and slot management](53-bigquery-reservations-slots.md)
54. [Capacity management and autoscaling](54-capacity-management-autoscaling.md)

### 5.4 Monitoring and troubleshooting processes

55. [Cloud Monitoring (metrics, dashboards, alerting for data pipelines)](55-cloud-monitoring.md)
56. [Cloud Logging (log analysis, log-based metrics, log sinks)](56-cloud-logging.md)
57. [BigQuery admin panel (INFORMATION_SCHEMA, job monitoring, slot utilization)](57-bigquery-admin-information-schema.md)
58. [Observability of data processes (end-to-end pipeline monitoring)](58-observability-data-processes.md)

---

## Cross-cutting Topics (referenced across multiple sections)

> Combined document: [Section-6-Cross-Cutting-Topics.md](Section-6-Cross-Cutting-Topics.md)

59. [VPC Service Controls (security perimeters for data services)](59-vpc-service-controls.md)
60. [Customer-Managed Encryption Keys (CMEK) for data services](60-cmek.md)
61. [Data lineage (Dataplex lineage, tracking data flow)](61-data-lineage.md)
62. [Apache Iceberg tables in BigQuery](62-iceberg-tables-bigquery.md)
63. [Dataproc (managed Spark/Hadoop clusters)](63-dataproc.md)
64. [Pub/Sub (real-time messaging and event streaming)](64-pubsub.md)
65. [Terraform / IaC for data infrastructure](65-terraform-iac-data.md)
66. [Cost optimization across data services](66-cost-optimization.md)
67. [Vertex AI (end-to-end ML platform)](67-vertex-ai.md)
68. [Document AI (structured data extraction from documents)](68-document-ai.md)
