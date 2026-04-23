# 34. Dataplex Catalog (Knowledge Catalog) -- Unified Metadata Management

## Executive Summary

**Dataplex Catalog**, now officially known as **Knowledge Catalog** (formerly Dataplex Universal Catalog, and the successor to Data Catalog), is Google Cloud's unified metadata management service. It serves as the central registry for all data assets across an organization, providing capabilities for metadata enrichment, search, lineage visualization, business glossaries, and custom source integration. Knowledge Catalog supersedes the deprecated Data Catalog and adds significant new features including entry links, aspect types, metadata change feeds (via Pub/Sub), and governed custom entry structures.

Key capabilities include:
- **Entries and Entry Groups**: Represent data assets and their containers
- **Aspect Types and Aspects**: Reusable metadata templates and their instances (replacing tags/tag templates)
- **Entry Types**: Templates that define required metadata for entry categories
- **Entry Links**: Relationships between entries (synonym, related, definition, schema-join)
- **Business Glossary**: Taxonomy of business terms linked to data assets and columns
- **Search**: Organization-wide metadata search with VPC-SC scoping
- **Data Lineage**: Visual tracking of data flow across services
- **Metadata Change Feeds**: Near real-time notifications via Pub/Sub

---

## Architecture

### Core Resource Hierarchy

```
Organization
  |
  +-- Project / Region
        |
        +-- Entry Group (container for entries and entry links)
        |     |
        |     +-- System Entry Groups (@bigquery, @cloud_storage, etc.)
        |     +-- Custom Entry Groups (user-created)
        |
        +-- Entry (represents a data asset)
        |     |
        |     +-- System Entries (auto-created for GCP resources)
        |     +-- Custom Entries (user-created for non-GCP sources)
        |     |
        |     +-- Aspects (metadata instances attached to entries or columns)
        |           |
        |           +-- Required Aspects (mandated by entry type)
        |           +-- Optional Aspects (user-added enrichment)
        |
        +-- Aspect Type (reusable metadata template)
        |     |
        |     +-- System Aspect Types (schema, etc.)
        |     +-- Custom Aspect Types (user-defined)
        |
        +-- Entry Type (template defining required aspects for entries)
        |
        +-- Entry Link (relationship between two entries)
        |     |
        |     +-- Symmetric: synonym, related, schema-join
        |     +-- Asymmetric: definition (source -> target)
        |
        +-- Entry Link Type (template for entry links)
        |
        +-- Business Glossary
              |
              +-- Category (hierarchical grouping)
              +-- Term (business definition)
                    |
                    +-- Synonym Links (term-to-term)
                    +-- Related Links (term-to-term)
                    +-- Definition Links (term-to-asset/column)
```

### Key Concepts Explained

#### Entries
An **entry** represents a data asset. Every entry is an instance of an entry type.
- **System entries**: Automatically created and kept up-to-date for Google Cloud resources (BigQuery datasets, tables, Cloud Storage objects, etc.)
- **Custom entries**: Created by users for non-Google resources (on-premises databases, third-party systems, etc.)

**Columns** (also called "paths") represent specific fields within an entry. Columns are created when a schema aspect is attached. You can attach aspects to individual columns (e.g., marking a column as PII).

#### Entry Groups
An entry group is a **container for entries and entry links** that serves as the unit of:
- IAM access control
- Project attribution
- Regional location

System entry groups (e.g., `@bigquery`) are created automatically per-project. Custom entry groups are user-created.

#### Aspects and Aspect Types
An **aspect type** is a reusable metadata template (analogous to Data Catalog's tag templates). An **aspect** is an instance of an aspect type, attached to an entry or column.

Example: An aspect type `ContactInfo` with fields `owner_name`, `email`, `support_team`. Instances of this aspect are attached to individual entries.

Categories:
- **Required aspects**: Mandated by the entry type; cannot be removed
- **Optional aspects**: User-added enrichment metadata

#### Entry Types
An **entry type** is a template that defines which aspect types are required for a category of entries. Example: `StandardOperationalTable` entry type that requires an `OwnerInfo` aspect.

#### Entry Links and Entry Link Types
**Entry links** establish relationships between two entries. Supported link types:
- `synonym` (symmetric) -- two terms mean the same thing
- `related` (symmetric) -- entries are related
- `schema-join` (symmetric) -- entries can be joined by schema
- `definition` (asymmetric) -- one entry defines another

You can attach aspects to entry links.

#### Business Glossary
The business glossary lets you build a **taxonomy of business terms** and associate them with data assets and columns:
- **Categories**: Hierarchical groupings of terms
- **Terms**: Business definitions with descriptions
- **Synonym links**: Connect terms with identical meanings
- **Related links**: Connect terms with related meanings
- **Definition links**: Associate terms with data entries/columns

#### Search
Knowledge Catalog search operates over:
- All supported Google Cloud sources
- Custom entries
- Aspects (except those on entry links)
- Migrated Data Catalog entries

Search requires: `Dataplex Catalog Admin`, `Dataplex Catalog Editor`, or `Dataplex Catalog Viewer` role on the search project. Results are scoped to the same organization and VPC-SC perimeter. Maximum results: 500 (keyword) or 100 (semantic).

#### Metadata Change Feeds
Near real-time metadata change notifications are streamed to **Pub/Sub**, enabling event-driven metadata workflows. This feature is NOT available in legacy Data Catalog.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Unified view across all Google Cloud data assets | Migration effort from Data Catalog (tags -> aspects, tag templates -> aspect types) |
| Entry links enable rich relationship modeling | Entry link aspects not included in search results |
| Business glossary with hierarchy, synonyms, and related terms | Glossary management requires multiple fine-grained permissions |
| Metadata change feeds via Pub/Sub | Only available in Knowledge Catalog (not legacy DC) |
| Custom source integration with governed structure | Custom entries require manual lifecycle management |
| IAM-based access control at entry group level | Entry group descriptions truncated to 1,024 characters from DC |
| Aspect-based metadata model is more flexible than tags | Learning curve for users migrating from Data Catalog |

---

## Pricing & Cost Optimization

### Pricing Components

| Component | Pricing Model |
|-----------|---------------|
| **Metadata storage** | Charged per GB stored (aspects, entries, custom metadata) |
| **API requests** | Included in quotas; no per-request charge |
| **Search** | Subject to quotas, no additional charge |
| **Data lineage** | Enabled per project; storage of lineage events may incur charges |
| **Business glossary** | Included in Knowledge Catalog; no separate charge |
| **Data quality scans** | BigQuery charges for the underlying query; optional Premium SKU for default service agent execution |

### Cost Optimization Tips

1. **Minimize aspect size**: Aspect JSON content is limited to 120 KB (1 MB for data profile aspects). Keep aspects lean to reduce metadata storage costs.
2. **Use required aspects judiciously**: Only make aspects required in entry types when truly mandatory.
3. **Scope search carefully**: Use specific filters (lake, zone, entry type) to reduce search overhead.
4. **Use custom execution identity** for DQ scans to bypass Premium SKU charges and leverage BigQuery commitments.
5. **Batch metadata updates**: Group writes to stay within quota limits and reduce API call overhead.

---

## Limitations & Quotas

### API Quotas

| Quota | Default |
|-------|---------|
| Read requests for entries and aspects per project per region per minute | 6,000 |
| Write requests for entries and aspects per project per region per minute | 1,500 |
| Read requests for aspect types / entry types / entry groups per project per minute | 200 |
| Write requests for aspect types / entry types / entry groups per project per minute | 20 |
| Search requests per project per minute | 1,200 |
| Search requests per organization per minute | 2,400 |
| Search requests per organization per day | 345,600 |
| Metadata export per organization per day | 10 GB |

### Resource Limits

| Limit | Value |
|-------|-------|
| Request size for entry and aspects (including schema) | 2 MB |
| Total size of an entry | 5 MB |
| Maximum aspects per entry | 10,000 |
| Maximum required aspect types per entry type | 20 |
| Maximum enum values in aspect type template | 1,024 |
| JSON content in an aspect (non-schema) | 120 KB |
| JSON content in a data profile aspect | 1 MB |
| Maximum search results | 500 (keyword) / 100 (semantic) |
| Entry ID length | 4,000 characters |
| Entry group description length | 1,024 characters |
| Aspect type field name length | 63 characters |
| Display name of entry type / aspect type / entry group | 256 characters |
| Maximum data products per project per region | 50 |

### Data Lineage API Quotas

| Quota | Default |
|-------|---------|
| Read requests per project per user per region per minute | 1,000 |
| Write requests per project per user per region per minute | 6,000 |
| Open Lineage requests per project per user per region per minute | 3,000 |

---

## Security & Compliance

### IAM Roles

| Role | Description |
|------|-------------|
| `roles/dataplex.catalogViewer` | View entries, search, view lineage |
| `roles/dataplex.catalogEditor` | Create/update entries, aspects, entry links |
| `roles/dataplex.catalogAdmin` | Full admin on catalog resources |
| `roles/datalineage.viewer` | View data lineage |
| `roles/datalineage.editor` | Create/modify lineage events |

### Business Glossary Permissions
Glossary operations require granular permissions:
- `dataplex.glossaries.create/get/update/delete`
- `dataplex.glossaryCategories.create/get/update/delete`
- `dataplex.glossaryTerms.create/get/update/delete`
- `dataplex.entryLinks.create/delete` (for term-to-term and term-to-asset links)
- `dataplex.entryGroups.useSynonymEntryLink` / `useRelatedEntryLink` / `useDefinitionEntryLink`
- `dataplex.glossaryTerms.use` (for linking terms to assets)
- `dataplex.entries.link` (for linking to entries in system entry groups)

### VPC Service Controls
- Search results scoped to the same organization and VPC-SC perimeter
- Data lineage trackable via restricted VIP
- Custom entries and metadata operations supported within perimeters
- Data products can be secured with VPC-SC (Preview)

### Access Control Model
- **Entry group** is the unit of IAM management
- System entry groups inherit permissions from the project
- Custom entry groups allow fine-grained access control
- Aspect permissions are governed by the entry group containing the entry

---

## Operational Excellence & Reliability

### Metadata Synchronization
- **System entries**: Continuously synchronized from supported Google Cloud systems (BigQuery, Cloud Storage, etc.)
- **Custom entries**: Require manual or automated lifecycle management via API
- **Metadata change feeds**: Pub/Sub notifications for near real-time change awareness

### Monitoring
- Audit logs for all catalog operations
- Cloud Logging integration
- Metadata export jobs for backup and analysis
- Lineage graph available in the Console and via API

### Data Lineage Reliability
- BigQuery lineage is automatic (appears within 24 hours)
- Integration with Cloud Composer, Cloud Data Fusion, Dataflow, Dataproc, Looker, Vertex AI
- Custom lineage via Data Lineage API or OpenLineage standard
- Column-level lineage supported only for BigQuery jobs

### Transition from Data Catalog
- Custom entries, glossaries, and entry groups from Data Catalog are available in Knowledge Catalog
- Tag templates and tags can be optionally migrated by administrators
- Knowledge Catalog search includes both KC and DC metadata
- Data Catalog search only includes DC metadata

---

## Best Practices

1. **Use entry types to enforce metadata standards**: Define required aspects for each category of data asset to ensure consistent metadata across the organization.

2. **Model relationships with entry links**: Use `synonym`, `related`, `definition`, and `schema-join` links to create a rich semantic layer over your data assets.

3. **Build a comprehensive business glossary**: Establish standard vocabulary early. Link terms to columns and assets to improve discoverability.

4. **Use entry groups for access control**: Group entries by team or security boundary. Use entry groups as the IAM boundary rather than individual entries.

5. **Leverage metadata change feeds**: Subscribe to Pub/Sub notifications for metadata changes to trigger downstream workflows (validation, notifications, compliance checks).

6. **Enrich system entries with optional aspects**: Add business context (owner, SLA, data classification, freshness) to auto-discovered system entries.

7. **Create custom entries for non-GCP sources**: Register on-premises databases, SaaS data, and third-party systems in Knowledge Catalog for unified discovery.

8. **Use aspect types consistently**: Create reusable aspect types for common metadata patterns (data classification, PII tagging, quality scores, SLAs).

9. **Enable data lineage per project**: Turn on the Data Lineage API in every project where you want lineage tracking. Lineage is per-project, not per-service.

10. **Plan glossary governance**: Assign data stewards per domain to maintain glossary terms. Use synonym and related links to reduce ambiguity.

---

## Alternatives & Comparison

### Knowledge Catalog vs. Data Catalog (Deprecated)

| Feature | Knowledge Catalog | Data Catalog |
|---------|-------------------|--------------|
| Custom source ingestion | Governed structure via entry types | Generic custom entries |
| Metadata enrichment | Aspects and aspect types | Tags and tag templates |
| Entry links | Yes (synonym, related, definition, schema-join) | Not available |
| Metadata change feeds | Yes (Pub/Sub) | Not available |
| Search scope | GCP sources + custom entries + aspects + DC entries | GCP sources + custom entries + tags |
| Data lineage | Entry details via Dataplex API with aspects | Entry details via Data Catalog API |
| Business glossary | Links to assets AND columns | Links to columns only |

### Knowledge Catalog vs. Competitors

| Feature | Knowledge Catalog | AWS Glue Data Catalog | Azure Purview / Microsoft Purview | Alation |
|---------|-------------------|-----------------------|-----------------------------------|---------|
| Unified metadata | Yes | Within AWS | Cross-cloud | Cross-platform |
| Business glossary | Yes, with hierarchy | Limited | Yes | Yes |
| Lineage | Automatic for BQ + integrations | Limited to Glue | Cross-platform | Via connectors |
| Entry links/relationships | Yes | No | Yes (classifications) | Yes |
| Custom sources | Entry types + entry groups | Crawlers | Connectors | Connectors |
| Metadata change feeds | Pub/Sub | EventBridge | Event Grid | Webhooks |
| Pricing | GCP-integrated | Per request + storage | vCore + operations | License-based |

---

## Exam Tips & Pitfalls

1. **Knowledge Catalog replaces Data Catalog**: Data Catalog is deprecated (discontinuation January 30, 2026). If the exam mentions "metadata catalog" or "data discovery," think Knowledge Catalog (Dataplex Catalog).

2. **Tags/Tag Templates vs. Aspects/Aspect Types**: Know the mapping:
   - Data Catalog `tag template` = Knowledge Catalog `aspect type` (global)
   - Data Catalog `public tag` = Knowledge Catalog `optional aspect`
   - Data Catalog `custom entry` = Knowledge Catalog `custom entry` with required aspects

3. **Entry links are unique to Knowledge Catalog**: If the scenario requires modeling relationships between data assets (joins, synonyms, definitions), the answer is Knowledge Catalog entry links.

4. **Metadata change feeds = Pub/Sub**: If the question asks about "real-time metadata change notifications" or "event-driven metadata workflows," the answer is Knowledge Catalog metadata change feeds via Pub/Sub.

5. **Search scoping**: Search results are limited to the same organization AND VPC-SC perimeter. You need at least `Dataplex Catalog Viewer` on the search project. Permissions on individual results are checked independently.

6. **Business glossary**: Can link terms to both assets AND columns. Categories provide hierarchical structure. Synonym and related links connect terms to each other.

7. **Lineage is per-project**: Enabling the Data Lineage API enables lineage for all supported services in that project. It is NOT per-service.

8. **Column-level lineage**: Only supported for BigQuery jobs (CREATE TABLE, INSERT, UPDATE, MERGE, DELETE, SELECT with destination). Other services provide table-level lineage only.

9. **Custom entries require three components**: Entry group (container), entry type (template), entry (the record itself).

10. **Entry groups are the IAM boundary**: Access control is managed at the entry group level, not at the individual entry level. System entry groups (like `@bigquery`) are per-project.

11. **Maximum search results**: 500 for keyword-only search, 100 for all other search modes. If the exam mentions large-scale metadata search, be aware of this limit.

12. **Glossary migration**: Business glossaries created in Data Catalog can be migrated to Knowledge Catalog. As an administrator, you must explicitly migrate them.

---

## References

- [Knowledge Catalog (Dataplex Catalog) Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
- [Ingest Custom Sources](https://docs.cloud.google.com/dataplex/docs/ingest-custom-sources)
- [Enrich Entry Metadata (Aspects)](https://docs.cloud.google.com/dataplex/docs/enrich-entries-metadata)
- [Manage Business Glossaries](https://docs.cloud.google.com/dataplex/docs/manage-glossaries)
- [Search Assets](https://docs.cloud.google.com/dataplex/docs/search-assets)
- [Data Lineage Overview](https://docs.cloud.google.com/dataplex/docs/about-data-lineage)
- [Lineage Views](https://docs.cloud.google.com/dataplex/docs/lineage-views)
- [Track Lineage Quickstart](https://docs.cloud.google.com/dataplex/docs/track-lineage-quickstart)
- [Transition from Data Catalog to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/transition-to-dataplex-catalog)
- [Migrate Glossaries to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/migrate-glossaries)
- [Dataplex IAM Roles](https://docs.cloud.google.com/dataplex/docs/iam-roles)
- [Dataplex Quotas](https://docs.cloud.google.com/dataplex/docs/quotas)
- [VPC Service Controls with Dataplex](https://docs.cloud.google.com/dataplex/docs/vpc-sc)
- [Dataplex Pricing](https://docs.cloud.google.com/dataplex/pricing)
