# 47. Vector Search in BigQuery

## Executive Summary

BigQuery provides native vector search capabilities through the **VECTOR_SEARCH** function, **vector indexes** (IVF and TREE_AH), and integration with Vertex AI embedding models. Vector search enables similarity search over high-dimensional embeddings stored in BigQuery tables, powering use cases like RAG, product recommendations, anomaly detection, and entity resolution. BigQuery supports both exact (brute force) and approximate nearest neighbor (ANN) search, with configurable distance metrics (COSINE, EUCLIDEAN, DOT_PRODUCT). The **AI.SEARCH** and **AI.SIMILARITY** functions extend vector search with higher-level abstractions. This is an increasingly important exam topic.

## Architecture

### Vector Search Workflow

```
1. GENERATE EMBEDDINGS
   (Vertex AI API, BigQuery ML remote models, or pre-computed)
       |
       v
2. STORE IN BIGQUERY
   (ARRAY<FLOAT64> or ARRAY<FLOAT32> column)
       |
       v
3. CREATE VECTOR INDEX (optional, for ANN search)
   (IVF or TREE_AH)
       |
       v
4. QUERY WITH VECTOR_SEARCH
   (Exact brute force or ANN with index)
       |
       v
5. RESULTS: Top-K nearest neighbors with distances
```

### VECTOR_SEARCH Function

```sql
SELECT
  query.id AS query_id,
  base.id AS base_id,
  base.title,
  distance
FROM VECTOR_SEARCH(
  -- Base table (the table to search in)
  TABLE my_dataset.my_table,
  -- Column containing embeddings
  'embedding_column',
  -- Query table or subquery (embeddings to search for)
  TABLE my_dataset.query_table,
  -- Options
  top_k => 10,
  distance_type => 'COSINE',
  options => '{"fraction_lists_to_search": 0.05}'  -- ANN tuning
)
```

**Key parameters:**
- **Base table**: The table containing embeddings to search over
- **Column name**: The embedding column (ARRAY<FLOAT64> or ARRAY<FLOAT32>)
- **Query**: Table or subquery containing query embeddings
- **top_k**: Number of nearest neighbors to return
- **distance_type**: COSINE, EUCLIDEAN, or DOT_PRODUCT
- **options**: JSON string with tuning parameters

### Search Options

| Option | Description |
|---|---|
| `fraction_lists_to_search` | For IVF: fraction of inverted lists to search (higher = better recall, slower) |
| `use_brute_force` | Force exact search even when index exists |

### Vector Index Types

```sql
-- IVF Index
CREATE VECTOR INDEX my_ivf_index
ON my_dataset.my_table(embedding)
OPTIONS(
  index_type = 'IVF',
  distance_type = 'COSINE',
  ivf_options = '{"num_lists": 100}'
);

-- TREE_AH Index (ScaNN algorithm)
CREATE VECTOR INDEX my_tree_ah_index
ON my_dataset.my_table(embedding)
OPTIONS(
  index_type = 'TREE_AH',
  distance_type = 'EUCLIDEAN',
  tree_ah_options = '{"leaf_node_embedding_count": 1000, "normalization_type": "L2"}'
);
```

| Index Type | Algorithm | Best For |
|---|---|---|
| **IVF** | Inverted File Index | General-purpose ANN search |
| **TREE_AH** | Tree + Asymmetric Hashing (ScaNN) | High-performance, large datasets |

### Distance Metrics

| Metric | Value | Description | Use Case |
|---|---|---|---|
| `COSINE` | 0 to 2 | 1 - cosine similarity | Text similarity, normalized embeddings |
| `EUCLIDEAN` | 0 to infinity | L2 distance | General distance measurement |
| `DOT_PRODUCT` | -infinity to infinity | Negative inner product | When magnitude matters |

**Note**: VECTOR_SEARCH returns **distance** (lower = more similar for COSINE and EUCLIDEAN).

### Additional Search Functions

| Function | Description | Use Case |
|---|---|---|
| **VECTOR_SEARCH** | SQL-based vector search with optional index | Large-scale similarity search |
| **AI.SEARCH** (Preview) | Higher-level search on tables with autonomous embedding generation | Tables with auto-generated embeddings |
| **AI.SIMILARITY** | Pairwise cosine similarity between two inputs | Small-scale comparisons, no pre-computed embeddings |

### Embedding Generation in BigQuery

```sql
-- Using remote model for batch embedding generation
SELECT *
FROM ML.GENERATE_TEXT_EMBEDDING(
  MODEL `project.dataset.embedding_model`,
  (SELECT text_column AS content FROM source_table),
  STRUCT(TRUE AS flatten_json_output)
)
```

**Autonomous embedding generation** (Preview): BigQuery can automatically generate and maintain embeddings for text columns, keeping them updated as data changes.

### Partitioned Vector Indexes (Preview)

```sql
-- Create partitioned vector index
CREATE VECTOR INDEX my_index
ON my_dataset.my_table(embeddings)
PARTITION BY date_column
OPTIONS(index_type='TREE_AH', distance_type='COSINE');
```

Benefits:
- Partition pruning applied to vector indexes
- Reduced I/O costs when filtering on partition column
- Better recall for pre-filtered queries

Limitations:
- Only TREE_AH indexes can be partitioned
- Cannot partition on autonomous embedding columns
- Partitioning column must match table's partition spec exactly

## Tradeoffs

### Brute Force vs. ANN Search

| Aspect | Brute Force | ANN (with Index) |
|---|---|---|
| **Accuracy** | Exact (100% recall) | Approximate (recall depends on config) |
| **Performance** | Slower on large datasets | Faster |
| **Cost** | Higher (scans all data) | Lower (uses index) |
| **Setup** | No index needed | Requires CREATE VECTOR INDEX |
| **Use case** | Small datasets, ground truth | Large datasets, production |

### Index Type Comparison

| Aspect | IVF | TREE_AH |
|---|---|---|
| **Algorithm** | Inverted file | ScaNN (asymmetric hashing) |
| **Partitioned indexes** | No | Yes |
| **Tuning parameter** | `num_lists` | `leaf_node_embedding_count`, `normalization_type` |
| **Best for** | General use | High-performance, large-scale |

### Recall vs. Performance

- **Higher `fraction_lists_to_search`** = better recall, slower query, higher cost
- **Lower `fraction_lists_to_search`** = lower recall, faster query, lower cost
- Evaluate recall by comparing ANN results with brute force results

## Pricing & Cost Optimization

| Component | Pricing |
|---|---|
| **VECTOR_SEARCH function** | BigQuery compute (on-demand: bytes scanned; editions: slots) |
| **CREATE VECTOR INDEX** | Free for indexing up to per-org limit; own reservation required beyond that |
| **Index storage** | Active storage costs |
| **Embedding storage** | BigQuery storage (active/long-term) |

**Important pricing notes:**
- Using an index is NOT supported in Standard editions (requires Enterprise or Enterprise Plus)
- On-demand: charged for bytes scanned in base table + index + search query
- Editions: charged for slots consumed

**Cost optimization:**

1. **Create vector indexes** for frequently queried tables -- reduces compute cost
2. **Use partitioned indexes** to leverage partition pruning
3. **Tune `fraction_lists_to_search`** -- lower values reduce cost at expense of recall
4. **Use appropriate embedding dimensions** -- smaller embeddings = less storage + faster search
5. **Store pre-computed embeddings** -- avoid regenerating on every query
6. **STORING clause** in index to avoid base table lookups for commonly needed columns
7. **Use editions pricing** for predictable workloads (avoid scanning cost spikes)

## Limitations & Quotas

### Vector Index Limits
- **Minimum table size**: 10 MB (index not populated for smaller tables)
- **Index coverage**: Asynchronous refresh; not immediately available after data changes
- **Per-organization limit**: Total indexed table size has an org-level limit (contact for increase)
- **Autonomous embedding generation**: Index training starts when 80% of rows have embeddings
- **Auto-deleted**: If indexed column is deleted or table is renamed, index is auto-deleted
- **Disabled**: If table shrinks below 10 MB, index is temporarily disabled (BASE_TABLE_TOO_SMALL)
- **Standard editions**: Do NOT support index-accelerated search

### VECTOR_SEARCH Function
- Not accelerated by BigQuery BI Engine
- Pre-filter subqueries may interfere with index usage
- Cannot use logical views in pre-filter

### Embedding Columns
- Must be ARRAY<FLOAT64> or ARRAY<FLOAT32>
- All embeddings in a column must have the same dimensionality

## Security & Compliance

- **IAM permissions required**:
  - `bigquery.tables.createIndex` for CREATE VECTOR INDEX
  - `bigquery.tables.deleteIndex` for DROP VECTOR INDEX
  - `bigquery.datasets.create`, `bigquery.tables.create`, `bigquery.jobs.create` for setup
- **Predefined roles**: BigQuery Data Owner or Data Editor include index permissions
- **CMEK**: Vector indexes encrypted with same keys as underlying tables
- **VPC Service Controls**: BigQuery supports VPC-SC for vector search workloads
- **Audit logging**: Index creation, deletion, and query operations logged

## Operational Excellence & Reliability

### Monitoring Vector Indexes

```sql
-- Check index status and coverage
SELECT table_name, index_name, ddl, coverage_percentage, last_refresh_time
FROM my_project.my_dataset.INFORMATION_SCHEMA.VECTOR_INDEXES
WHERE index_status = 'ACTIVE';

-- Check index columns
SELECT table_name, index_name, index_column_name
FROM my_project.my_dataset.INFORMATION_SCHEMA.VECTOR_INDEX_COLUMNS;

-- Check index options
SELECT table_name, index_name, option_name, option_value
FROM my_project.my_dataset.INFORMATION_SCHEMA.VECTOR_INDEX_OPTIONS;
```

### Verify Index Usage

Check job metadata for `VectorSearchStatistics`:
- `FULLY_USED`: Every search function used an index
- `PARTIALLY_USED`: Some functions used indexes
- `UNUSED`: No index used (check `indexUnusedReasons`)

Common unused reasons:
- `BASE_TABLE_TOO_SMALL`: Table < 10 MB
- `INDEX_SUPPRESSED_BY_FUNCTION_OPTION`: `use_brute_force` was specified
- Index not yet populated (check `coverage_percentage`)

### Index Lifecycle
- Indexes are **automatically refreshed** when base table changes
- Refresh is asynchronous -- there is a delay
- **Unindexed rows are still searched** (brute force for unindexed, index for indexed)
- No rows are missed even during index refresh

## Best Practices

1. **Create vector indexes on large tables** (>10 MB) for performance
2. **Use COSINE distance** for text embeddings (most common and effective)
3. **Tune recall vs. performance** -- start with default, increase `fraction_lists_to_search` if recall is low
4. **Evaluate recall** by comparing ANN results with brute force on a sample
5. **Use partitioned indexes** for time-series data with date-based pre-filters
6. **Pre-compute embeddings** and store in BigQuery rather than generating on-the-fly
7. **Monitor index coverage** -- ensure coverage_percentage is near 100% for production workloads
8. **Use STORING clause** for columns frequently needed in results to avoid base table lookups
9. **Start with IVF** for simplicity; move to TREE_AH for better performance on large datasets
10. **Combine with BigQuery ML** -- generate embeddings with remote models, store, index, and search all in BigQuery

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **BigQuery VECTOR_SEARCH** | SQL-native, no data movement, integrated | Batch latency (not real-time), editions required for index |
| **Vertex AI Vector Search** | High-performance, real-time, managed | Separate service, data movement |
| **Vertex AI Feature Store** | Online serving, feature management | Setup complexity |
| **AlloyDB AI** | PostgreSQL + vector search | Separate database |
| **Cloud SQL for PostgreSQL (pgvector)** | Open-source, familiar | Self-managed scaling |
| **Pinecone (via RAG Engine)** | Specialized vector DB | Third-party cost |
| **Weaviate (via RAG Engine)** | Open-source, full-featured | Operational overhead |
| **Elasticsearch** | Established, hybrid search | Separate infrastructure |

## Exam Tips & Pitfalls

1. **VECTOR_SEARCH without index = brute force (exact)**: This is important -- without an index, ALL rows are scanned for exact results
2. **10 MB minimum for index**: Tables smaller than 10 MB do NOT get populated indexes; search falls back to brute force
3. **ANN = approximate**: Vector indexes trade recall for performance -- results may differ from brute force
4. **Standard editions do NOT support index acceleration**: Must use Enterprise or Enterprise Plus for index benefits
5. **distance_type must match**: The distance type in VECTOR_SEARCH should match the index's distance_type for optimal performance
6. **COSINE distance range**: 0 (identical) to 2 (opposite) -- NOT -1 to 1 like cosine similarity
7. **Index refresh is async**: New rows are searchable immediately (brute force) but not yet indexed
8. **VECTOR_SEARCH returns distance, not similarity**: Lower distance = more similar
9. **CREATE VECTOR INDEX is free** up to the org limit; beyond that, provide your own reservation
10. **fraction_lists_to_search**: Only applies to IVF indexes; controls recall/speed tradeoff
11. **AI.SEARCH vs. VECTOR_SEARCH**: AI.SEARCH is for tables with autonomous embedding generation; VECTOR_SEARCH is the general-purpose function
12. **AI.SIMILARITY**: For small-scale pairwise comparisons; use VECTOR_SEARCH for large-scale search
13. **Embedding generation in BigQuery**: Use ML.GENERATE_TEXT_EMBEDDING with remote models for batch embedding generation within SQL
14. **IVF vs. TREE_AH**: IVF is general-purpose; TREE_AH (ScaNN) supports partitioned indexes and is better for large datasets

## References

- [Introduction to embeddings and vector search](https://docs.cloud.google.com/bigquery/docs/vector-search-intro)
- [Search embeddings with vector search tutorial](https://docs.cloud.google.com/bigquery/docs/vector-search)
- [VECTOR_SEARCH function reference](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/search_functions#vector_search)
- [CREATE VECTOR INDEX statement](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/data-definition-language#create_vector_index_statement)
- [Vector index management](https://docs.cloud.google.com/bigquery/docs/vector-index)
- [INFORMATION_SCHEMA.VECTOR_INDEXES](https://docs.cloud.google.com/bigquery/docs/information-schema-vector-indexes)
- [AI.SEARCH function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-search)
- [AI.SIMILARITY function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-similarity)
- [Autonomous embedding generation](https://docs.cloud.google.com/bigquery/docs/autonomous-embedding-generation)
- [Vector index limits](https://docs.cloud.google.com/bigquery/quotas#vector_index_limits)
- [BigQuery pricing](https://cloud.google.com/bigquery/pricing)
