# Data Cataloging on Google Cloud Platform

## Executive Summary

Data cataloging on GCP is the practice of organizing, annotating, and managing metadata for data assets across an organization. The primary service is **Dataplex Knowledge Catalog** (formerly Dataplex Universal Catalog / Dataplex Catalog), which has superseded the legacy **Data Catalog** service. Knowledge Catalog provides a unified metadata management platform with **aspect types** (successor to tag templates), **business glossaries**, **entry links**, **metadata change feeds**, and comprehensive search across all Google Cloud sources. Understanding the evolution from Data Catalog to Knowledge Catalog and the mapping between their concepts is essential for the Professional Data Engineer exam.

---

## Architecture

### Knowledge Catalog Core Concepts

| Concept | Description | Data Catalog Equivalent |
|---------|-------------|----------------------|
| **Entry** | Represents a data asset (BQ table, GCS object, Spanner table, etc.) | Entry |
| **Entry Group** | Logical grouping of entries. System groups (e.g., `@bigquery`) auto-created per project | Entry Group |
| **Entry Type** | Defines the kind of entry (e.g., table, view, dataset) | N/A (implicit) |
| **Aspect** | Metadata attached to an entry (successor to tags) | Tag |
| **Aspect Type** | Template defining aspect structure (successor to tag templates). Can be global | Tag Template |
| **Entry Link** | Relationship between entries (e.g., schema-join). Supports aspects on links | N/A |
| **Business Glossary** | Taxonomy of standardized business terms linked to data assets and columns | Business Glossary (limited) |
| **Metadata Change Feeds** | Near real-time notifications streamed to Pub/Sub | N/A |

### Supported Google Cloud Sources (Auto-cataloged)

Knowledge Catalog automatically discovers and catalogs metadata from:
- **BigQuery**: Tables, views, materialized views, models, routines, datasets
- **Cloud Storage**: Buckets, objects (via Dataplex Discovery or BigQuery automatic discovery)
- **Spanner**: Instances, databases, tables
- **AlloyDB**: Clusters, instances, databases, tables, views
- **Pub/Sub**: Topics, subscriptions
- **Vertex AI**: Feature stores, datasets, models, pipelines
- **Cloud SQL**: Instances, databases
- **Bigtable**: Instances, tables
- **Dataproc Metastore**: Databases, tables

### Custom Source Ingestion

For non-GCP sources, you can create custom entries with governed structure:
- Define custom **entry types** to represent external assets
- Use the **Dataplex API** (`CreateEntry`, `UpdateEntry`) to ingest metadata
- Import metadata at scale using **metadata jobs** (`CreateMetadataJob`)

### Search Architecture

Knowledge Catalog search operates across:
- All Google Cloud sources
- Custom entries created in Knowledge Catalog
- Aspects (except those on entry links)
- Custom entries migrated from Data Catalog

Search results are scoped to the **same organization** and **VPC Service Controls perimeter** as the project performing the search. Required roles: `Dataplex Catalog Admin`, `Editor`, or `Viewer`.

---

## Tradeoffs

| Decision | Option A | Option B | Tradeoff |
|----------|----------|----------|----------|
| **Knowledge Catalog vs. Data Catalog** | Knowledge Catalog (modern, more features) | Data Catalog (legacy, simpler) | Knowledge Catalog adds entry links, metadata change feeds, advanced search. Data Catalog is being deprecated. Migrate to Knowledge Catalog. |
| **Aspect types vs. tag templates** | Aspect types (global, reusable) | Tag templates (regional) | Tag templates are regional but can create tags cross-region. Aspect types in Knowledge Catalog are global. |
| **Centralized vs. federated cataloging** | Single catalog project | Per-domain catalog projects | Centralized simplifies search; federated supports data mesh governance. Dataplex lakes/zones support both models. |
| **Manual vs. automatic metadata enrichment** | Manual aspect attachment | Automated via metadata jobs | Automation scales better; manual provides more context and accuracy |
| **Business glossary scope** | Organization-wide glossary | Per-domain glossaries | Organization-wide ensures consistency; per-domain enables domain ownership |

---

## Pricing & Cost Optimization

### Knowledge Catalog Pricing Components

| Component | Pricing |
|-----------|---------|
| **Metadata storage** (aspects, entries) | Charged per metadata storage volume |
| **API requests** (read/write) | Included in base pricing |
| **Data profile scans** | Charged via BigQuery compute (or Knowledge Catalog Premium SKU) |
| **Data quality scans** | Charged via BigQuery compute |
| **Data lineage** | Charged per lineage events processed |
| **Discovery scans** | Included with Dataplex |

### Cost Optimization Strategies

1. **Use custom execution identity** for data scans to route charges through BigQuery (leverage existing slot commitments)
2. **Limit aspect size** to stay within the 120 KB JSON content limit and reduce storage costs
3. **Use metadata jobs** for bulk ingestion instead of individual API calls to reduce operational overhead
4. **Scope search** to specific projects/regions to minimize search API consumption
5. **Transition from Data Catalog tags** to Knowledge Catalog aspects to avoid maintaining dual systems

---

## Limitations & Quotas

### API Request Quotas

| Quota | Default |
|-------|---------|
| Read requests for entries/aspects per project per region per minute | 6,000 |
| Write requests for entries/aspects per project per region per minute | 1,500 |
| Read requests for aspect types/entry types/entry groups per project per minute | 200 |
| Write requests for aspect types/entry types/entry groups per project per minute | 20 |
| Search requests per project per minute | 1,200 |
| Search requests per organization per minute | 2,400 |
| Search requests per organization per day | 345,600 |
| Metadata export per organization per day | 10 GB |

### Resource Limits

| Limit | Value |
|-------|-------|
| Entry request size (including schema aspect) | 2 MB |
| Entry ID length | 4,000 characters |
| Aspect JSON content size (except schema/profile) | 120 KB |
| Data profile aspect size | 1 MB |
| Total entry size | 5 MB |
| Maximum aspects per entry | 10,000 |
| Maximum required aspect types per entry type | 20 |
| Maximum enum values per aspect type template | 1,024 |
| Maximum search results (keyword mode) | 500 |
| Maximum search results (semantic/AI mode) | 100 |
| Maximum data products per project per region | 50 |

---

## Security & Compliance

- **IAM Roles**: Predefined roles include `Dataplex Catalog Admin`, `Editor`, `Viewer`. Fine-grained access via custom roles.
- **VPC Service Controls**: Search results restricted to same organization and VPC-SC perimeter as the search project
- **Policy Tags & Taxonomies**: Remain unchanged between Data Catalog and Knowledge Catalog. Used for column-level security enforcement.
- **Data Classification**: Integrate with Sensitive Data Protection to auto-classify catalog entries based on content inspection
- **Audit Logging**: All catalog API calls logged in Cloud Audit Logs
- **Entry-level IAM**: Control who can view or modify specific entries and entry groups
- **Cross-organization limitations**: Knowledge Catalog search does not support cross-organization queries (separate API calls per org required)

---

## Operational Excellence & Reliability

- **Metadata Change Feeds**: Subscribe to Pub/Sub for near real-time notifications when metadata changes (Knowledge Catalog only)
- **Automated Discovery**: Enable on Dataplex lakes/zones to auto-detect new tables and register them in the catalog
- **Schema Evolution Handling**: Curated zones detect schema drift; set `userManaged: true` to prevent Discovery from overwriting manual schema edits
- **Bulk Metadata Import**: Use `CreateMetadataJob` for importing catalog content for multiple entries at scale
- **Migration Path**: Transition from Data Catalog to Knowledge Catalog using the documented migration guides. Custom entries, glossaries, and entry groups carry over automatically.
- **Monitoring**: Track API usage via Cloud Monitoring; set alerts for quota exhaustion

---

## Best Practices

1. **Migrate to Knowledge Catalog**: Data Catalog is legacy. Knowledge Catalog adds entry links, metadata change feeds, and broader source support.
2. **Build a comprehensive business glossary**: Define standardized terms, create hierarchies (categories > terms), link synonyms, and associate terms with data assets and columns.
3. **Use aspect types for metadata enrichment**: Create reusable aspect types for common metadata patterns (data owner, SLA, freshness, quality score).
4. **Enable automated discovery**: Configure Dataplex Discovery on all lakes/zones to auto-register new data assets.
5. **Establish naming conventions**: Use consistent naming for entry groups, aspect types, and glossary terms across the organization.
6. **Scope access by entry group**: Use entry group-level IAM to control who can manage metadata for different data domains.
7. **Integrate with Sensitive Data Protection**: Auto-classify catalog entries by running DLP inspection and attaching sensitivity aspects.
8. **Subscribe to metadata change feeds**: Use Pub/Sub notifications to trigger downstream workflows when metadata changes.
9. **Tag critical datasets early**: Prioritize cataloging high-value, widely-used datasets first.

---

## Alternatives & Comparison

| Feature | Knowledge Catalog (Dataplex) | Data Catalog (Legacy) | Open-source (Apache Atlas, DataHub) |
|---------|----------------------------|----------------------|-------------------------------------|
| **GCP integration** | Native, auto-discovery | Native, auto-discovery | Requires custom connectors |
| **Custom sources** | Governed entry types | Generic custom entries | Flexible entity types |
| **Metadata enrichment** | Aspects, aspect types, entry links | Tags, tag templates | Custom metadata models |
| **Business glossary** | Link to assets AND columns, search by terms | Link to columns only | Varies by tool |
| **Search** | Keyword + AI semantic search | Keyword search | Depends on implementation |
| **Lineage** | Integrated, retrieves entry details via Dataplex API | Retrieves via Data Catalog API | Separate lineage tools needed |
| **Change notifications** | Pub/Sub metadata change feeds | Not available | Varies |
| **Pricing** | Pay-per-use (GCP pricing) | Pay-per-use (GCP pricing) | Self-managed infrastructure |

---

## Exam Tips & Pitfalls

1. **Knowledge Catalog is the current answer**: If an exam question mentions "data catalog" or "metadata management" on GCP, the answer is Knowledge Catalog (Dataplex Catalog), not legacy Data Catalog.
2. **Know the concept mapping**: Tag templates --> Aspect types. Tags --> Aspects. This mapping is heavily tested.
3. **Business glossary differences**: In Knowledge Catalog, glossary terms can link to both assets AND columns. In legacy Data Catalog, terms link only to columns.
4. **Entry links are Knowledge Catalog only**: If a question mentions relationships between entries (e.g., schema joins), the answer is Knowledge Catalog entry links.
5. **Metadata change feeds = Pub/Sub**: Only available in Knowledge Catalog. Data Catalog has no equivalent.
6. **Search scope matters**: Knowledge Catalog search is scoped to the same org and VPC-SC perimeter. Cross-org search requires separate API calls.
7. **Policy tags/taxonomies are NOT migrated**: They remain in Data Catalog API and don't need migration. They work with both systems.
8. **Custom entries carry over**: Custom entries created in Data Catalog are automatically available in Knowledge Catalog.
9. **Trick question on tag templates**: "Global" aspect types in Knowledge Catalog correspond to tag templates in Data Catalog (which are regional but can create tags cross-region).
10. **Don't confuse Dataplex lakes/zones with catalog**: Lakes/zones organize data storage resources. Knowledge Catalog organizes metadata. They complement each other but serve different purposes.

---

## References

- [Knowledge Catalog (Dataplex Catalog) Overview](https://docs.cloud.google.com/dataplex/docs/catalog-overview)
- [Transition from Data Catalog to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/transition-to-dataplex-catalog)
- [Manage Business Glossaries](https://docs.cloud.google.com/dataplex/docs/manage-glossaries)
- [Manage Aspects and Enrich Metadata](https://docs.cloud.google.com/dataplex/docs/enrich-entries-metadata)
- [Ingest Custom Sources into Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/ingest-custom-sources)
- [Search for Data Assets](https://docs.cloud.google.com/dataplex/docs/search-assets)
- [Knowledge Catalog Quotas and Limits](https://docs.cloud.google.com/dataplex/docs/quotas)
- [Migrate Glossaries to Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/migrate-glossaries)
- [Data Catalog Entries and Entry Groups (Legacy)](https://docs.cloud.google.com/data-catalog/docs/entries-and-entry-groups)
- [Search Syntax for Knowledge Catalog](https://docs.cloud.google.com/dataplex/docs/search-syntax)
