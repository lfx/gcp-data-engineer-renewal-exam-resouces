# 40. Looker and Visualization Patterns

## Executive Summary

Google Cloud offers a comprehensive visualization and business intelligence (BI) ecosystem centered around **Looker**, **Looker Studio** (formerly Data Studio), **Connected Sheets**, and **BigQuery BI Engine**. Each tool serves different audiences and use cases: Looker provides enterprise-grade governed analytics with a semantic modeling layer (LookML); Looker Studio offers self-service report building; Connected Sheets brings BigQuery data into Google Sheets for analysts; and BI Engine accelerates all of these with in-memory caching.

For the Professional Data Engineer exam, understanding when to use each tool, how they integrate with BigQuery, and how BI Engine accelerates performance is essential. The exam tests your ability to design end-to-end data platforms that include appropriate visualization and consumption layers.

## Architecture

### Google Cloud BI Ecosystem

```
+------------------+    +------------------+    +------------------+
| Looker           |    | Looker Studio    |    | Connected Sheets |
| (Enterprise BI)  |    | (Self-Service)   |    | (Spreadsheet BI) |
|                  |    |                  |    |                  |
| - LookML Model   |    | - Drag-and-drop  |    | - Google Sheets   |
| - Governed Data  |    | - 800+ connectors|    | - Pivot tables    |
| - Embedded       |    | - Embedding      |    | - Formulas        |
|   Analytics      |    | - Public sharing |    | - Scheduled       |
+--------+---------+    +--------+---------+    |   refresh        |
         |                       |               +--------+---------+
         |                       |                        |
         +---+-------------------+---+--------------------+
             |                       |
    +--------+--------+    +---------+--------+
    | BigQuery         |    | BigQuery BI      |
    | (Data Warehouse) |    | Engine           |
    |                  |    | (In-Memory       |
    |                  |    |  Acceleration)   |
    +------------------+    +------------------+
```

### Looker Architecture

```
+-------------------+
| Looker Instance   |
|                   |
| +---------------+ |     +-----------------+
| | LookML Project| |     | Database        |
| |               | |     | Connection      |
| | Models        +-------+ (BigQuery,      |
| | Views         | |     |  Snowflake,     |
| | Explores      | |     |  PostgreSQL...) |
| +---------------+ |     +-----------------+
|                   |
| +---------------+ |
| | Content       | |
| | - Looks       | |
| | - Dashboards  | |
| | - Reports     | |
| +---------------+ |
|                   |
| +---------------+ |
| | Access Control| |
| | - Folders     | |
| | - Permissions | |
| | - User Attrs  | |
| +---------------+ |
+-------------------+
```

### LookML Semantic Layer

LookML is Looker's modeling language that defines the semantic layer between the database and the user interface:

| Concept | Description | Example |
|---------|-------------|---------|
| **Model** | Defines database connection and includes explores | `model: ecommerce { connection: "bigquery_prod" }` |
| **View** | Maps to a database table or derived table | `view: orders { sql_table_name: schema.orders }` |
| **Explore** | Starting point for user queries; joins views together | `explore: orders { join: users { ... } }` |
| **Dimension** | Column/attribute for grouping and filtering | `dimension: customer_name { sql: ${TABLE}.name }` |
| **Measure** | Aggregate calculation | `measure: total_revenue { type: sum; sql: ${TABLE}.amount }` |
| **Derived Table** | Virtual table defined by SQL or LookML query | Native (LookML) or SQL-based |

### Derived Tables & PDTs

| Type | Definition | Persistence |
|------|-----------|-------------|
| **Ephemeral Derived Table** | Defined in LookML, generated as subquery | Not persisted -- runs every query |
| **Persistent Derived Table (PDT)** | Materialized in the database | Persisted with trigger-based refresh |
| **Native Derived Table** | Defined using LookML (explore_source) | Can be ephemeral or persistent |
| **SQL-based Derived Table** | Defined using raw SQL | Can be ephemeral or persistent |

**PDT Persistence Strategies**:
- `datagroup_trigger` -- Rebuild when a datagroup's SQL trigger returns a new value
- `sql_trigger_value` -- Rebuild when a SQL query returns a different result
- `interval_trigger` -- Rebuild on a fixed time interval
- `persist_for` -- Cache for a specified duration
- `materialized_view: yes` -- Delegate persistence to the database

### BigQuery BI Engine

BI Engine is an in-memory analysis service that accelerates BigQuery queries:

**How it works**:
1. You create a **reservation** in a specific region with a specified memory size (up to 250 GiB)
2. BI Engine caches frequently-queried column data in memory
3. You can designate **preferred tables** for guaranteed acceleration
4. Uses vectorized processing and dictionary run-length encoding for efficiency

**Key technical details**:
- Works with any BigQuery API consumer (Looker, Looker Studio, Tableau, custom apps, JDBC/ODBC)
- Only caches queried columns and partitions (not entire tables)
- Compatible with authorized views, column-level security, and data masking
- Separate memory allocation per project and region

### Looker Studio (formerly Data Studio)

| Feature | Description |
|---------|-------------|
| **Data Sources** | 800+ connectors; native BigQuery connector |
| **Report Types** | Dashboards, paginated reports, scorecards |
| **Sharing** | Link sharing, embed in websites/apps, schedule delivery |
| **Interactivity** | Filters, date ranges, drill-downs, calculated fields |
| **Data Blending** | Join data from multiple sources in a single chart |
| **Looker Studio Pro** | Enterprise features: IAM, team workspaces, mobile app, support |

### Connected Sheets

| Feature | Description |
|---------|-------------|
| **Data Access** | Query BigQuery or Looker Explores directly from Google Sheets |
| **Operations** | Pivot tables, charts, formulas on live BigQuery data |
| **Refresh** | Scheduled or manual data refresh |
| **Governance** | Uses BigQuery/Looker permissions (no data export) |
| **Limit** | Up to 10,000 rows per extract (or use pivot tables for larger) |

Connected Sheets for Looker exposes LookML-governed data through Sheets:
- Rows = Looker dimensions
- Columns = Looker pivoted dimensions
- Values = Looker measures
- Filters = Looker filters

## Tradeoffs

### Tool Selection Matrix

| Criteria | Looker | Looker Studio | Connected Sheets | Custom (API) |
|----------|--------|---------------|-----------------|--------------|
| **Audience** | Data teams, governed enterprise BI | Business users, self-service | Analysts comfortable with Sheets | Developers |
| **Governance** | Strong (LookML semantic layer) | Limited | Inherits from BQ/Looker | Custom |
| **Learning curve** | High (LookML required) | Low | Very low | High |
| **Embedding** | Public, private, signed (SSO) | iframe, oEmbed | N/A | Full control |
| **Data sources** | 50+ databases | 800+ connectors | BigQuery + Looker | Any API |
| **Cost** | License-based (expensive) | Free (Pro paid) | Included in Workspace | Dev cost |
| **Best for** | Enterprise BI, embedded analytics | Ad-hoc reporting, public dashboards | Spreadsheet-based analysis | Custom apps |

### BI Engine Tradeoffs

| Benefit | Limitation |
|---------|-----------|
| Significant query acceleration (sub-second) | Reservation-based cost (you pay even when idle) |
| Works with all BQ API consumers | Wildcard table queries NOT supported |
| No code changes needed | External tables NOT supported |
| Compatible with column-level security | Row-level security NOT supported |
| Intelligent caching | JSON type columns NOT supported |
| Preferred tables for priority | All tables in JOIN must be preferred for acceleration |

### Looker vs. Looker Studio

| Aspect | Looker | Looker Studio |
|--------|--------|---------------|
| **Pricing** | Per-user license ($$$$) | Free / Pro tier ($) |
| **Modeling** | LookML (code-based, version-controlled) | UI-based calculated fields |
| **Governance** | Centralized data model, row-level security | Per-report permissions |
| **Embedding** | Signed embed with SSO, API-driven | iframe embed, oEmbed |
| **Alerting** | Built-in alerts and scheduling | Scheduled email delivery |
| **Version control** | Git-integrated LookML IDE | No version control |
| **Multi-database** | 50+ database dialects | Primarily connectors |

## Pricing & Cost Optimization

### Looker
- License-based pricing (per user)
- Looker (Google Cloud core) -- integrated with GCP, managed by Google
- Looker (original) -- self-hosted or Looker-hosted
- Contact Google Cloud sales for pricing

### Looker Studio
- **Free tier**: Full report creation and sharing
- **Looker Studio Pro**: IAM integration, team workspaces, mobile app, technical support (per-user pricing)

### BigQuery BI Engine
- Reservation-based pricing per GiB per month
- Included in BigQuery editions (Enterprise/Enterprise Plus) as an administration feature
- Minimum 1 GiB reservation
- Maximum 250 GiB per project per region

### Connected Sheets
- Included with Google Workspace (no additional charge)
- Standard BigQuery query costs apply for data refreshes

### Cost Optimization Strategies
1. **Use BI Engine** to reduce BigQuery compute costs for repetitive dashboard queries
2. **Use materialized views** with BI Engine for pre-joined flat tables
3. **Partition and cluster** tables that back dashboards for efficient BI Engine caching
4. **Set preferred tables** in BI Engine to prioritize high-visibility dashboards
5. **Use Looker PDTs** with appropriate refresh triggers to avoid redundant queries
6. **Use Looker caching** (datagroups) to control when queries are re-executed
7. **Use Connected Sheets** instead of data exports for ad-hoc analysis (avoids data duplication)

## Limitations & Quotas

### BI Engine Limitations
- Maximum **250 GiB** reservation per project per region
- **Wildcard tables** not supported
- **External tables** not supported
- **Row-level security** not supported
- **Non-SQL UDFs** not supported
- **JSON columns** not supported and not accelerated
- Queries with JOINs: ALL tables must be in preferred tables list
- Views cannot be added to preferred tables list (only base tables)
- Public datasets not supported via Console (must use API/DDL)
- Materialized views require both MV and base tables in preferred list

### Looker Limitations
- LookML requires developer knowledge
- PDT rebuild can consume significant database resources
- Looker (original) reports preview deprecated (ending June 2026)
- Signed embed requires backend implementation

### Looker Studio Limitations
- Limited governance (no central semantic model)
- Bookmark links not supported in embedded reports
- Embedded reports always show Data Studio watermark and full-screen option
- Data blending limited to 5 data sources per chart
- No built-in version control

### Connected Sheets Limitations
- Connected Sheets for Looker only available for Looker-hosted instances
- User email must match between Looker and Google Workspace accounts
- Extract size limited to 10,000 rows for direct extracts
- Cannot edit data (read-only)

## Security & Compliance

### Looker Security Model

| Layer | Mechanism |
|-------|-----------|
| **Authentication** | SAML, OIDC, OAuth, Google Auth, LDAP |
| **Authorization** | Roles, permissions, model sets, permission sets |
| **Data Governance** | LookML access grants, row-level security, user attributes |
| **Content Security** | Folder access levels (View, Edit, Manage) |
| **Network** | IP allowlisting, private connectivity, VPC peering |

### Embedding Security

| Method | Authentication | Security Level |
|--------|---------------|----------------|
| **Public embed** | None (anyone with URL) | Lowest -- no filtering, no expiry |
| **Private embed** | Looker login required | Medium -- Looker permissions enforced |
| **Signed embed (SSO)** | JWT token from your app | Highest -- user-specific, session-based |

### Data Access Control
- **Looker**: Model-level access grants, user attributes for row-level filtering, folder permissions
- **Looker Studio**: Google account-based sharing, Pro adds IAM
- **Connected Sheets**: Inherits BigQuery and Looker permissions
- **BI Engine**: Works with BigQuery column-level security and data masking

### Audit
- Looker System Activity tracks all user queries and content access
- Looker API usage logs
- BigQuery audit logs capture all queries regardless of BI tool
- BI Engine metrics available via Cloud Monitoring and INFORMATION_SCHEMA

## Operational Excellence & Reliability

### Dashboard Performance Optimization

1. **Pre-join and flatten** data using materialized views or PDTs
2. **Partition tables** by the most common date filter
3. **Cluster tables** by commonly filtered dimensions
4. **Use BI Engine** with preferred tables for high-priority dashboards
5. **Minimize JOINs** in dashboard queries (BI Engine works best with pre-joined data)
6. **Use approximate aggregation** functions where exact counts are not needed
7. **Implement caching** via Looker datagroups or Looker Studio data freshness settings

### Looker Operational Best Practices
- Use **Git version control** for all LookML changes
- Implement **development mode** for testing before deploying to production
- Monitor **PDT build status** via Admin panel
- Use **datagroups** to synchronize cache invalidation and PDT rebuilds
- Set up **content validation** to catch broken references

### Monitoring
- **BI Engine**: Monitor via Cloud Monitoring metrics and `INFORMATION_SCHEMA.BI_CAPACITIES` / `BI_CAPACITY_CHANGES`
- **Looker**: System Activity explores for query performance, usage patterns
- **BigQuery**: `INFORMATION_SCHEMA.JOBS` for query costs and performance
- Disable "Use cached results" when benchmarking BI Engine impact

## Best Practices

### Visualization Design
1. **Choose the right chart type** for the data story (time series -> line chart, comparison -> bar chart, composition -> pie/stacked bar)
2. **Limit dashboard tiles** to 10-15 for readability
3. **Use filters and parameters** instead of creating multiple similar dashboards
4. **Set default date ranges** appropriate to business cadence
5. **Use drill-downs** for progressive disclosure of detail
6. **Include context** -- titles, descriptions, benchmarks, and trend indicators

### Architecture Design
1. **Use Looker as the semantic layer** for enterprise-governed analytics
2. **Use Looker Studio** for lightweight, self-service reporting
3. **Use Connected Sheets** for analyst ad-hoc exploration
4. **Use BI Engine** for performance-critical dashboards
5. **Design star schema** or flat tables for optimal dashboard performance
6. **Implement materialized views** for commonly-joined data
7. **Use Looker PDTs** for complex transformations that feed dashboards

### Embedding Analytics
1. **Use signed embed** for production applications (most secure)
2. **Use private embed** for internal portals
3. **Avoid public embed** for sensitive data
4. **Consider Looker Studio embedding** for public-facing dashboards
5. **Test embedded performance** under load

### Data Governance
1. **Centralize metrics definitions** in LookML to ensure consistency
2. **Use Looker user attributes** for row-level security
3. **Control content access** via Looker folder permissions
4. **Audit query patterns** to identify unauthorized data access
5. **Use BigQuery column-level security** for sensitive columns accessed via any BI tool

## Alternatives & Comparison

| Feature | Looker | Looker Studio | Tableau | Power BI |
|---------|--------|---------------|---------|----------|
| **GCP Integration** | Native (Google Cloud core) | Native | Connector-based | Connector-based |
| **Semantic Layer** | LookML (strong) | None | Prep/calculations | Power Query/DAX |
| **BigQuery Optimization** | BI Engine, PDTs | BI Engine | BI Engine (via connector) | DirectQuery |
| **Embedding** | Full API, signed embed | iframe, oEmbed | Embedded analytics | Power BI Embedded |
| **Cost** | $$$$  (enterprise license) | Free / $ (Pro) | $$$$ | $$ |
| **Best for** | Governed enterprise BI | Self-service, public dashboards | Advanced analytics | Microsoft ecosystem |

### When to Use Each Google Tool

| Scenario | Recommended Tool |
|----------|-----------------|
| Enterprise-wide governed analytics | Looker |
| Quick ad-hoc reports from BigQuery | Looker Studio |
| Analyst needs BigQuery data in spreadsheet | Connected Sheets |
| Customer-facing embedded dashboards | Looker (signed embed) |
| Public data visualization | Looker Studio (embed) |
| Executive scorecards with fast refresh | Looker Studio + BI Engine |
| Data exploration by business users | Looker Explores |
| Complex data modeling and metrics | Looker (LookML) |

## Exam Tips & Pitfalls

1. **BI Engine is project + region specific**: A BI Engine reservation in `us-east1` does NOT accelerate queries in `us-west1`. Match your reservation to your dataset location.

2. **BI Engine preferred tables**: ALL tables in a JOIN must be preferred tables. If even one is not preferred, the entire query does NOT use BI Engine.

3. **BI Engine does not support**: Wildcard tables, external tables, row-level security, non-SQL UDFs, JSON columns. These are common exam distractors.

4. **Looker vs. Looker Studio**: If the exam asks about "governed analytics" or "semantic layer" or "LookML", the answer is Looker. If it asks about "self-service" or "free" or "800+ connectors", the answer is Looker Studio.

5. **Connected Sheets governance**: Connected Sheets does NOT export data out of BigQuery. It runs queries and displays results. This makes it suitable for governed ad-hoc analysis.

6. **PDT rebuild strategies**: Know `datagroup_trigger` (most flexible), `sql_trigger_value` (SQL-based trigger), `interval_trigger` (time-based), and `persist_for` (TTL-based). The exam may ask which strategy to use for specific refresh requirements.

7. **BI Engine + materialized views**: This is a powerful combination. Materialized views pre-join data, BI Engine caches it. Know this pattern for "improve dashboard performance" scenarios.

8. **Embedding options**: Public embed (no auth, anyone can see), Private embed (Looker login), Signed embed (SSO via JWT). The exam typically wants signed embed for customer-facing applications.

9. **Looker Studio is free**: Basic Looker Studio is free. Looker Studio Pro adds IAM, workspaces, and support. Know the difference.

10. **BI Engine reservation sizing**: Must estimate capacity needs. Over-provisioning wastes money; under-provisioning results in eviction. If exam asks about "dashboard performance degradation over time", consider BI Engine capacity.

11. **Data Studio is now Looker Studio**: The exam may use either name. They are the same product.

12. **Looker hosting options**: Looker (Google Cloud core) is managed in GCP. Looker (original) can be self-hosted or Looker-hosted. Connected Sheets for Looker requires Looker-hosted instances.

## References

- [Analyze Data with BI Engine and Looker](https://docs.cloud.google.com/bigquery/docs/looker)
- [Introduction to BI Engine](https://docs.cloud.google.com/bigquery/docs/bi-engine-intro)
- [BI Engine Preferred Tables](https://docs.cloud.google.com/bigquery/docs/bi-engine-preferred-tables)
- [Reserve BI Engine Capacity](https://docs.cloud.google.com/bigquery/docs/bi-engine-reserve-capacity)
- [Analyze Data with Looker Studio](https://docs.cloud.google.com/bigquery/docs/visualize-looker-studio)
- [Accelerate Looker Studio with BI Engine](https://docs.cloud.google.com/data-studio/accelerate-bigquery-data-with-bi-engine)
- [Connected Sheets for Looker](https://docs.cloud.google.com/looker/docs/connected-sheets)
- [Looker Derived Tables](https://docs.cloud.google.com/looker/docs/derived-tables)
- [Looker Security Best Practices for Embedded Analytics](https://docs.cloud.google.com/looker/docs/security-best-practices-embedded-analytics)
- [Embed a Looker Studio Report](https://docs.cloud.google.com/data-studio/embed-a-report)
- [Looker Studio Embed Integration](https://developers.google.com/looker-studio/integrate/embed)
- [Embed Looker Reports](https://docs.cloud.google.com/looker/docs/embed-reports)
- [Connecting Looker to BigQuery](https://docs.cloud.google.com/looker/docs/db-config-google-bigquery)
- [Caching and Datagroups](https://docs.cloud.google.com/looker/docs/caching-and-datagroups)
