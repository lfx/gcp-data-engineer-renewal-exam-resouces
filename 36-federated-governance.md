# 36. Federated Governance Model for Distributed Data Systems

## Executive Summary

A **federated governance model** is the organizational and technical framework that enables **data mesh** architectures, where data ownership is decentralized to domain teams while central teams provide shared governance policies, platform infrastructure, and discovery services. On Google Cloud, this model is primarily implemented using **Dataplex (Knowledge Catalog)** for governance, **BigQuery** for analytical data products, **Cloud Storage** for data lakes, and a suite of tools for self-serve infrastructure (Terraform, Cloud Composer, etc.).

The four pillars of a data mesh -- **domain ownership, data as a product, self-serve data platform, and federated computational governance** -- map directly to Google Cloud services:

| Data Mesh Pillar | GCP Implementation |
|------------------|-------------------|
| Domain Ownership | Dataplex lakes per domain, separate GCP projects per domain |
| Data as a Product | BigQuery authorized views/datasets, BigLake tables, Pub/Sub topics |
| Self-Serve Data Platform | Terraform IaC templates, Service Catalog, Dataplex, Cloud Composer |
| Federated Computational Governance | Dataplex (Knowledge Catalog) for central metadata, DQ, lineage; IAM + Org policies for guardrails |

---

## Architecture

### Data Mesh Reference Architecture on Google Cloud

```
                    +----------------------------------+
                    |       CENTRAL SERVICES           |
                    |                                  |
                    |  Knowledge Catalog (Dataplex)    |
                    |   - Metadata catalog             |
                    |   - Business glossary            |
                    |   - Data quality policies        |
                    |   - Data lineage                 |
                    |   - Search & discovery           |
                    |                                  |
                    |  Data Platform Team              |
                    |   - Terraform IaC templates      |
                    |   - CI/CD pipelines              |
                    |   - Shared services              |
                    |   - Observability & monitoring   |
                    |                                  |
                    |  Governance Team                 |
                    |   - Privacy policies             |
                    |   - Compliance guardrails        |
                    |   - Org policies / IAM           |
                    +--------+-------+---------+------+
                             |       |         |
              +--------------+   +---+---+   +-+-------------+
              |                  |       |   |               |
    +---------v--------+ +------v-----+ +---v-----------+   |
    | SALES DOMAIN     | | SUPPLY     | | PRODUCT       |   |
    | (Dataplex Lake)  | | CHAIN      | | DOMAIN        |   |
    |                  | | DOMAIN     | | (Dataplex     |   |
    | Zones:           | | (Dataplex  | |  Lake)        |   |
    |  - Raw (offline) | |  Lake)     | |               |   |
    |  - Raw (online)  | |            | | Zones:        |   |
    |  - Curated       | | Zones:     | |  - Raw        |   |
    |                  | |  - Raw     | |  - Curated    |   |
    | Assets:          | |  - Curated | |               |   |
    |  - GCS buckets   | |            | | Products:     |   |
    |  - BQ datasets   | | Products:  | |  - Authorized |   |
    |                  | |  - Auth.   | |    views      |   |
    | Products:        | |    views   | |  - BigLake    |   |
    |  - Auth. views   | |  - Pub/Sub | |    tables     |   |
    |  - BQ Sharing    | |    topics  | |               |   |
    +------------------+ +------------+ +---------------+   |
              |                  |               |          |
              v                  v               v          v
    +----------------------------------------------------------+
    |              DATA CONSUMERS                              |
    |  - BI teams (Looker Studio, BigQuery SQL)                |
    |  - Data scientists (Spark, Vertex AI)                    |
    |  - Operational systems (Pub/Sub consumers)               |
    +----------------------------------------------------------+
```

### Four Key Functions in a Data Mesh

#### 1. Data Producer Teams (Domain-Based)

Roles within each domain:
| Role | Key Responsibilities |
|------|---------------------|
| **Data Product Owner** | Business accountability, lifecycle management, coordination with governance team |
| **Data Product Technical Lead** | Implementation, publishing interfaces, technical standards |
| **Data Product Support** | Production support, SLA maintenance |
| **Subject Matter Expert (SME)** | Cross-domain data element definitions, product scope guidance |
| **Data Owner** | Accountability for a content area |

Domain teams:
- Create and maintain data products over their lifecycle
- Own the data quality of their domain
- Expose data through well-defined consumption interfaces
- Register products in the central catalog with appropriate metadata

#### 2. Data Consumer Teams (Domain-Based)

Consumer lifecycle:
1. **Discover**: Search Knowledge Catalog for data products via tags, glossary terms, metadata
2. **Explore**: Use BigQuery Studio, Jupyter Notebooks for interactive prototyping
3. **Consume**: Build BI reports, ML models, or operational applications using published interfaces

Consumer types:
- **BI/Analytics**: BigQuery authorized views (most common)
- **Data Science/ML**: Direct read APIs (Storage Read API, Cloud Storage API)
- **Operational**: Pub/Sub topics for streaming data

#### 3. Central Data Governance Team

| Role | Responsibilities |
|------|-----------------|
| **Data Governance Specialist** | Compliance oversight, privacy policies, internal audits |
| **Data Steward** (embedded in each domain) | Codify policies, define taxonomy, ensure metadata standards |
| **Data Governance Engineer** | Build tools for automated annotations, monitoring, compliance verification |

Key functions:
- Recommend mesh-wide privacy, protection, and retention policies
- Define and maintain the organizational taxonomy (aspect types, glossary terms)
- Automate policy verification and enforcement
- Perform internal audits and share compliance reports

#### 4. Central Self-Serve Data Platform Team

| Role | Responsibilities |
|------|-----------------|
| **Data Platform Product Owner** | Platform strategy, roadmap, ecosystem of data infrastructure |
| **Data Platform Engineer** | Terraform templates, pipeline templates, shared services, CI/CD |
| **Platform & Security Engineer** | Alignment with enterprise-wide technology frameworks |
| **Enterprise Architect** | Alignment with enterprise data strategy |

Key deliverables:
- **IaC templates** for workspace environments (IAM, networking, security guardrails, billing tags)
- **Terraform modules** for deploying Google Cloud resources (BigQuery datasets, GCS buckets, Dataplex lakes)
- **Application templates** for data pipelines (common libraries, logging integration, CI/CD)
- **Shared services** for observability (uptime checks, custom metrics, scorecards, alerting)

### Consumption Interfaces for Data Products

| Interface Type | Implementation | Best For |
|----------------|---------------|----------|
| **Authorized views** | BigQuery authorized views over base tables | SQL-based analytics, BI |
| **Authorized datasets** | Convenient authorization for multiple views | Grouping multiple products |
| **BigLake tables** | Cloud Storage data queryable via BigQuery SQL | Multi-engine data products |
| **Storage Read API** | Direct BigQuery table reads | ML, high-throughput reads |
| **Cloud Storage API** | Direct GCS bucket access | Non-SQL consumers, small datasets |
| **Pub/Sub topics** | Streaming data interface | Real-time operational processes |

### Versioning Strategies

| Strategy | Description | Best When |
|----------|-------------|-----------|
| **Dataset versioning** | Version the dataset name (e.g., `sales_v1`, `sales_v2`) | Major updates affecting most views |
| **View versioning** | Version view names within a dataset (e.g., `orders_v1`, `orders_v2`) | Incremental changes to individual views |
| **Hybrid** | Compatible changes within a dataset; incompatible changes create new dataset | Balance between the two approaches |

### Data Location Considerations

- Data should be processed in the **same region** it is stored in to avoid egress charges
- **Multi-regional BigQuery** locations are best for exposing data products
- **Regional GCS buckets** are best for performance when using BigLake tables or direct read APIs
- Cross-region queries are NOT supported in BigQuery (unless global queries Preview)
- BigQuery flat-rate commitments are regional
- Data can be replicated across regions, but only replicate subsets when needed
- Pub/Sub cross-region consumption incurs egress charges

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Domain autonomy enables faster data product delivery | Requires organizational change and data culture maturity |
| Central governance ensures compliance without bottlenecks | Balance between freedom and standardization is difficult |
| Self-serve platform reduces cognitive load for domain teams | Central platform team can become a bottleneck if too restrictive |
| Data products have clear ownership and SLAs | Cross-domain data products require coordination |
| Dataplex provides unified governance layer | Multiple GCP services to configure and manage |
| Terraform IaC enables reproducible, auditable infrastructure | Initial investment in template creation and maintenance |
| BigQuery authorized views prevent direct base table access | View management overhead at scale |
| Analytics Hub enables cross-org sharing without data copying | VPC-SC perimeters add complexity to sharing workflows |

### Centralization vs. Decentralization

- **Too centralized**: Platform team becomes bottleneck, domains can't innovate
- **Too decentralized**: Ungoverned technology landscape, compliance risks
- **Right balance**: Central team provides vetted templates and guardrails; domains have freedom to choose from provided options

---

## Pricing & Cost Optimization

### Cost Attribution in Data Mesh

| Concern | Solution |
|---------|----------|
| **Project-per-domain** | Separate GCP projects per domain for clear billing attribution |
| **Resource tagging** | Labels on all resources for cost allocation |
| **BigQuery slots** | Regional reservations assigned to domain projects; autoscaling within bounds |
| **Cross-domain queries** | Consumers incur compute costs; data producers bear storage costs |
| **Shared services** | Central platform team project for Dataplex, Terraform state, CI/CD |

### Cost Optimization Strategies

1. **Use BigQuery Editions with reservations per domain** for predictable costs
2. **Authorized views over data copying** to eliminate duplicate storage costs
3. **Analytics Hub over manual sharing** to prevent data replication across orgs
4. **Dataplex DQ scans with custom execution identity** to leverage BQ commitments
5. **Terraform modules with cost guardrails** (e.g., prevent oversized Dataproc clusters)
6. **Cloud Storage lifecycle policies** per domain for automatic tiering
7. **Policy validation tools** to catch cost anomalies before deployment
8. **FinOps reporting** as a shared service from the central platform team

---

## Limitations & Quotas

### Organizational Limits

| Limit | Consideration |
|-------|---------------|
| Domain proliferation | Too many domains leads to governance overhead; start with 3-5 domains |
| Data product discovery | Maximum 500 search results in Knowledge Catalog (keyword mode) |
| Cross-region queries | Not supported in BigQuery (blocks cross-domain analytics across regions) |
| Cross-project permissions | IAM propagation in Dataplex takes up to 30 minutes |
| Schema evolution | Versioning strategy must be decided upfront; breaking changes require consumer migration |

### Technical Limits

| Component | Key Limit |
|-----------|-----------|
| Dataplex lakes/zones/assets | Subject to per-project resource quotas |
| Dataplex search | 1,200 requests/project/minute; 2,400/org/minute |
| BigQuery authorized views | Performance depends on underlying table optimization |
| BigQuery datasets | Location is immutable after creation |
| BigQuery Sharing | VPC-SC complicates cross-perimeter sharing |
| Pub/Sub topics | 10,000 subscriptions per project |
| Terraform state | State file management becomes critical at scale |

---

## Security & Compliance

### Federated Security Model

```
Organization Level
  +-- Org Policies (restrict locations, disable exports, enforce encryption)
  +-- VPC Service Controls (perimeters around domains)
  +-- Centrally defined IAM roles and groups
  |
  v
Domain/Project Level
  +-- Dataplex lake-level data roles (Reader/Writer/Owner)
  +-- Zone-level fine-grained access
  +-- BigQuery dataset/table/column/row-level security
  +-- Policy tags for sensitive data classification
  +-- Data masking policies
  |
  v
Data Product Level
  +-- Authorized views (hide base table access)
  +-- BigLake fine-grained access control
  +-- Analytics Hub subscription-based access
  +-- Data egress restrictions on shared listings
```

### Governance Automation

- **Computational governance**: Policies defined as code, automatically applied via:
  - Terraform modules with embedded security guardrails
  - Policy validation tools for compliance checks
  - Automated metadata annotation tools
  - Dataplex DQ scans for data quality enforcement
  - Cloud Logging + alerting for policy violations

### Compliance in a Data Mesh

| Requirement | Implementation |
|-------------|---------------|
| Data residency | Org policies restricting BigQuery dataset locations |
| PII protection | Sensitive Data Protection (DLP) + policy tags + column-level security |
| Access auditing | Cloud Audit Logs + BigQuery INFORMATION_SCHEMA |
| Data retention | Cloud Storage lifecycle policies + BigQuery table expiration |
| Lineage tracking | Dataplex Data Lineage API (automatic for BigQuery) |
| Consent management | Row-level security based on consent attributes |

---

## Operational Excellence & Reliability

### Platform Operations

- **IaC-first approach**: All infrastructure deployed via Terraform
- **GitOps for data products**: Domain teams use Git + CI/CD to manage data product definitions
- **Automated compliance**: Policy validation in CI/CD pipelines before deployment
- **Centralized monitoring**: Cloud Monitoring dashboards for cross-domain observability
- **Data product scorecards**: Track freshness, quality, usage, and SLA adherence

### SLA Management

- Each data product should have a defined SLA covering:
  - Data freshness (how often is it updated)
  - Data quality (DQ scan pass rate)
  - Availability (uptime of the consumption interface)
  - Support response time
- SLAs are documented in the Knowledge Catalog as metadata (aspects)

### Incident Management

- Data product support role is accountable for production issues
- Central platform team provides shared tooling for alerting and monitoring
- Cross-domain incidents require coordination through the governance team
- Post-incident reviews should update data product metadata and documentation

---

## Best Practices

### Organizational

1. **Start with 3-5 domains**: Don't try to mesh the entire organization at once. Start with domains that have clear ownership and active data sharing needs.

2. **Embed data stewards in domains**: Data stewards bridge the governance team and domain teams. They codify central policies into domain-specific implementations.

3. **Define a data product specification template**: Standardize what metadata every data product must provide (owner, SLA, schema version, description, sample queries).

4. **Create a data marketplace**: Use Knowledge Catalog search and BigQuery Sharing as the discovery layer for data products.

5. **Invest in the platform team early**: The self-serve platform is what makes data mesh scalable. Without it, domains reinvent the wheel.

### Technical

6. **Use Dataplex lakes as domain boundaries**: One lake per domain. Zones for subdomains (teams) or data stages (raw, curated).

7. **Expose data products through authorized views**: Never give consumers direct access to base tables. Use authorized views for SQL interfaces, Pub/Sub topics for streaming.

8. **Version your interfaces**: Choose dataset versioning or view versioning upfront. Document the strategy.

9. **Automate data quality**: Every data product pipeline should include Dataplex auto data quality scans with pass/fail gates.

10. **Use IaC templates for everything**: Terraform modules for project setup, IAM, networking, storage, and data product registration. Use Service Catalog for self-service deployment.

11. **Implement metadata change feeds**: Subscribe to Knowledge Catalog Pub/Sub notifications to trigger downstream workflows when metadata changes.

12. **Tag resources for cost attribution**: Use GCP labels on all resources (project, dataset, bucket, lake) with domain and product identifiers.

### Governance

13. **Define computational policies as code**: Express governance policies as automated checks (Terraform policy validation, DQ rules, IAM guardrails).

14. **Use business glossary from day one**: Establish standard vocabulary before domains start publishing products. It is much harder to retrofit.

15. **Monitor data lineage**: Enable Data Lineage API in every project. Use lineage graphs for impact analysis before making schema changes.

---

## Alternatives & Comparison

### Data Mesh vs. Traditional Centralized Architecture

| Aspect | Data Mesh (Federated) | Traditional Centralized |
|--------|----------------------|------------------------|
| Data ownership | Domain teams | Central data team |
| Governance | Federated (central policies, local implementation) | Centralized |
| Scalability | Scales with number of domains | Bottleneck at central team |
| Time to value | Faster per-domain | Slower (central team queue) |
| Consistency | Requires careful governance | Easier to enforce uniformly |
| Skills required | Distributed data engineering | Centralized data engineering |
| GCP implementation | Dataplex + BQ + many projects | BQ + single project |

### Google Cloud vs. Competitors for Data Mesh

| Capability | Google Cloud | AWS | Azure |
|------------|-------------|-----|-------|
| Domain data management | Dataplex lakes/zones | Lake Formation | Purview domains |
| Data product catalog | Knowledge Catalog | Glue Data Catalog + custom | Microsoft Purview |
| Data sharing | BigQuery Sharing (Analytics Hub) | AWS Data Exchange | Azure Data Share |
| Self-serve platform | Terraform + Service Catalog | AWS Service Catalog + CDK | Azure DevOps + Bicep |
| Data quality | Dataplex auto DQ | Deequ / Glue DQ | Azure Data Quality |
| Lineage | Data Lineage API (automatic for BQ) | Limited (Glue/custom) | Purview lineage |
| Business glossary | Knowledge Catalog glossary | Custom / Collibra | Purview glossary |
| Computational governance | Org policies + Dataplex + Terraform | SCP + Lake Formation + CDK | Azure Policy + Purview |

### Data Mesh Implementation Maturity Levels

| Level | Description | GCP Implementation |
|-------|-------------|--------------------|
| **L1: Centralized** | Single team owns all data | Single project, central BQ datasets |
| **L2: Federated ingestion** | Domains own ingestion, central team owns transformation | Separate ingestion projects, central BQ |
| **L3: Domain data products** | Domains own end-to-end, central governance | Dataplex lakes per domain, authorized views |
| **L4: Full data mesh** | Self-serve platform, computational governance, marketplace | Full IaC templates, Knowledge Catalog, Analytics Hub |

---

## Exam Tips & Pitfalls

1. **When the exam says "data mesh"**: Think Dataplex lakes (domains), zones (subdomains), authorized views (data products), Knowledge Catalog (discovery), and a central governance team.

2. **Four functions to know**: Data producers, data consumers, central governance team, central platform team. The exam may describe scenarios requiring you to identify which function is responsible.

3. **Federated != ungoverned**: Federated governance means central policies with local implementation. The central governance team defines policies; data stewards in each domain enforce them.

4. **Self-serve platform**: If the scenario describes domain teams repeatedly requesting infrastructure from a central team (bottleneck), the answer is a self-serve data platform with IaC templates.

5. **Consumption interfaces**: Know the hierarchy of preference:
   - SQL analytics -> Authorized views (most common)
   - ML/data science -> Storage Read API or BigLake
   - Streaming/operational -> Pub/Sub topics
   - Direct file access -> Cloud Storage API (least preferred)

6. **Data product lifecycle**: If asked about managing data product versions, know dataset versioning vs. view versioning approaches.

7. **Dataplex is the governance backbone**: Knowledge Catalog for metadata, DQ scans for quality, Data Lineage for tracking, Business Glossary for vocabulary, Pub/Sub feeds for metadata change notifications.

8. **Domain = Dataplex lake**: This mapping is key for the exam. Each business domain gets its own Dataplex lake with raw and curated zones.

9. **Authorized views prevent direct access**: If the exam asks how to share data without exposing base tables, the answer is authorized views or authorized datasets in BigQuery.

10. **Cross-region gotcha**: Data products in different regions cannot be joined via BigQuery SQL. If the exam describes cross-region analytics, the answer involves data replication or global queries (Preview).

11. **Data steward vs. data governance specialist**: The steward is embedded in the domain and codifies policies. The governance specialist provides oversight and defines organization-wide policies.

12. **Platform team pitfall**: The central platform team should NOT own the data or the data products. They own the platform infrastructure and tooling. Domains own their data.

13. **IaC is essential**: If the exam asks about "reproducible domain environments" or "standardized data product deployment," the answer involves Terraform modules and CI/CD pipelines.

14. **Analytics Hub for cross-org sharing**: If the scenario involves sharing data between separate organizations or business units without data copying, think BigQuery Sharing (Analytics Hub) with linked datasets.

15. **Start small, scale up**: If asked about the recommended approach to implementing a data mesh, the answer is to start with a few domains and expand. Don't try to mesh everything at once.

---

## References

- [Data Mesh on Google Cloud (Architecture Series)](https://docs.cloud.google.com/architecture/data-mesh)
- [Build Data Products in a Data Mesh](https://docs.cloud.google.com/architecture/build-data-products-data-mesh)
- [Design a Self-Service Data Platform for a Data Mesh](https://docs.cloud.google.com/architecture/design-self-service-data-platform-data-mesh)
- [Discover and Consume Data Products in a Data Mesh](https://docs.cloud.google.com/architecture/discover-consume-data-products-data-mesh)
- [Deploy an Enterprise Data Mesh Blueprint](https://docs.cloud.google.com/architecture/blueprints/deploy_enterprise_data_mesh)
- [Build a Data Mesh Quickstart (Dataplex)](https://docs.cloud.google.com/dataplex/docs/build-a-data-mesh-quickstart)
- [Knowledge Catalog Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
- [BigQuery Sharing (Analytics Hub) Introduction](https://docs.cloud.google.com/bigquery/docs/analytics-hub-introduction)
- [BigQuery Authorized Views](https://docs.cloud.google.com/bigquery/docs/authorized-views)
- [BigLake Introduction](https://docs.cloud.google.com/biglake/docs/introduction)
- [Dataplex Best Practices](https://docs.cloud.google.com/dataplex/docs/best-practices)
- [Terraform Best Practices for Google Cloud](https://cloud.google.com/docs/terraform/best-practices-for-terraform)
- [Data Mesh Whitepaper (Google Cloud)](https://services.google.com/fh/files/misc/build-a-modern-distributed-datamesh-with-google-cloud-whitepaper.pdf)
- [Data Mesh Demo Repository](https://github.com/GoogleCloudPlatform/data-mesh-demo)
