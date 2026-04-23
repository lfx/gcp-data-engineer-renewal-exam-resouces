# 45. Preparing Unstructured Data for Embeddings

## Executive Summary

Embeddings are high-dimensional numerical vectors that encode the semantic meaning of entities (text, images, video, code). GCP offers multiple embedding models: **text-embedding-005** and **text-multilingual-embedding-002** for text, **multimodalembedding@001** for images/video/text, and **gemini-embedding-001** as the latest general-purpose model. Preparing unstructured data for embeddings involves chunking strategies, preprocessing, and choosing the right task type. Embeddings power downstream applications including vector search, RAG, classification, clustering, and recommendation systems.

## Architecture

### Embedding Generation Pipeline

```
Unstructured Data (text, images, video, code)
    |
    v
Preprocessing & Chunking
    |
    v
Embedding Model (Vertex AI)
    |
    v
Embedding Vectors (ARRAY<FLOAT64>)
    |
    v
Storage (BigQuery, Vertex AI Vector Search, Feature Store)
    |
    v
Downstream: Vector Search, RAG, Classification, Clustering
```

### Supported Embedding Models

| Model | Modalities | Dimensions | Notes |
|---|---|---|---|
| `gemini-embedding-001` | Text | 3072 (configurable) | Latest, best quality, supports task types |
| `text-embedding-005` | Text | 768 (configurable via outputDimensionality) | Production-grade text embeddings |
| `text-multilingual-embedding-002` | Text (multilingual) | 768 | 100+ languages |
| `multimodalembedding@001` | Text + Image + Video | 128, 256, 512, 1408 | Cross-modal search |

### Task Types for Text Embeddings

Task types optimize embeddings for specific downstream applications:

| Task Type | Format | Description |
|---|---|---|
| `RETRIEVAL_QUERY` | Asymmetric | Search queries (use with RETRIEVAL_DOCUMENT for corpus) |
| `RETRIEVAL_DOCUMENT` | Asymmetric | Documents in a search corpus |
| `QUESTION_ANSWERING` | Asymmetric | Questions (use with RETRIEVAL_DOCUMENT for answers) |
| `FACT_VERIFICATION` | Asymmetric | Statements to verify against documents |
| `CODE_RETRIEVAL_QUERY` | Asymmetric | Natural language queries for code search |
| `SEMANTIC_SIMILARITY` | Symmetric | Comparing text similarity (NOT for retrieval) |
| `CLASSIFICATION` | Symmetric | Text classification with preset labels |
| `CLUSTERING` | Symmetric | Grouping similar texts |

**Critical concept -- Asymmetric vs. Symmetric:**
- **Asymmetric**: Query and document use DIFFERENT task types (e.g., RETRIEVAL_QUERY for queries, RETRIEVAL_DOCUMENT for corpus)
- **Symmetric**: Both inputs use the SAME task type (e.g., both use SEMANTIC_SIMILARITY)

### Text Embedding API

```python
from vertexai.language_models import TextEmbeddingInput, TextEmbeddingModel

model = TextEmbeddingModel.from_pretrained("text-embedding-005")

inputs = [
    TextEmbeddingInput("What is machine learning?", task_type="RETRIEVAL_QUERY"),
]

embeddings = model.get_embeddings(inputs, output_dimensionality=256)
# Returns list of embedding vectors
```

**Parameters:**
- `content`: The text to embed
- `task_type`: Optimization hint for downstream use (default: RETRIEVAL_QUERY)
- `title`: Optional, only valid with RETRIEVAL_DOCUMENT
- `autoTruncate`: If true, long text is automatically truncated (default: true)
- `outputDimensionality`: Truncate embedding to specified dimensions

### Multimodal Embedding API

```python
from vertexai.vision_models import Image, MultiModalEmbeddingModel

model = MultiModalEmbeddingModel.from_pretrained("multimodalembedding@001")
image = Image.load_from_file("gs://bucket/image.png")

embeddings = model.get_embeddings(
    image=image,
    contextual_text="A description",
    dimension=1408
)
# embeddings.image_embedding, embeddings.text_embedding
```

**Key properties:**
- Image and text embeddings share the same semantic space
- Cross-modal search: search images by text or vice versa
- Video embeddings are segmented by time intervals
- Audio in video is NOT analyzed

## Tradeoffs

### Chunking Strategies

| Strategy | Pros | Cons |
|---|---|---|
| **Fixed-size chunks** (e.g., 1024 tokens) | Simple, predictable | May split mid-sentence/concept |
| **Overlapping chunks** (e.g., 256 token overlap) | Preserves context at boundaries | More chunks, higher cost |
| **Sentence-based** | Natural boundaries | Variable sizes |
| **Paragraph-based** | Preserves topic coherence | May be too large or too small |
| **Semantic chunking** | Best quality | Complex, slower |
| **Document AI Layout Parser** | Handles images, tables, charts | Additional API cost |

**Vertex AI RAG Engine defaults:**
- Chunk size: 1024 tokens
- Chunk overlap: 256 tokens

**Key insight:** A smaller chunk size produces more precise embeddings but may lose broader context. A larger chunk size captures more context but the embedding may be too general and miss specific details. The embedding model has a fixed capacity per chunk.

### Embedding Dimension Tradeoffs

| Dimension | Quality | Storage | Latency | Cost |
|---|---|---|---|---|
| Higher (e.g., 3072) | Better | More | Higher | Higher |
| Lower (e.g., 128) | Reduced | Less | Lower | Lower |

- Use `outputDimensionality` to truncate embeddings for cost/performance optimization
- Truncated embeddings retain most semantic information
- Start with full dimensions, reduce if performance/cost requires it

## Pricing & Cost Optimization

| Model | Pricing |
|---|---|
| **Text embeddings** | Per 1,000 characters processed |
| **Multimodal embeddings** | Per image/video processed |
| **Storage** | BigQuery storage for embedding vectors |
| **Vector search** | BigQuery compute or Vertex AI Vector Search |

**Cost optimization strategies:**

1. **Reduce dimensions**: Use `outputDimensionality` to reduce embedding size (saves storage and search cost)
2. **Batch requests**: Process multiple texts in a single API call
3. **Cache embeddings**: Store embeddings in BigQuery once; don't regenerate
4. **Right-size chunks**: Larger chunks = fewer embeddings = lower cost, but potentially lower quality
5. **Use text models for text-only**: multimodalembedding is more expensive; use text-embedding-005 for text-only use cases
6. **Pre-filter before embedding**: Only embed data that will actually be searched

## Limitations & Quotas

### Text Embedding Models
- Rate limits: Varies by model and region (check quotas page)
- Max input length: Model-specific (auto-truncated if `autoTruncate=true`)
- `title` parameter only valid with `task_type=RETRIEVAL_DOCUMENT`

### Multimodal Embedding (multimodalembedding@001)
- **Text**: Max 32 tokens (~32 words); auto-truncated beyond this
- **Language**: English only
- **Image formats**: BMP, GIF, JPG, PNG
- **Image size**: Max 20 MB (resized to 512x512 internally)
- **Video formats**: AVI, FLV, MKV, MOV, MP4, MPEG, MPG, WEBM, WMV
- **Video**: Max 2 minutes analyzed at a time
- **Audio**: Not analyzed in video embeddings
- **API rate**: 120-600 requests per minute per project (region-dependent)

### gemini-embedding-001
- One input at a time (batch via loop)
- Available in us-central1 only (preview limitations)
- No batch predictions or customization

## Security & Compliance

- **Authentication**: All embedding API calls require IAM authentication
- **VPC Service Controls**: Supported for Vertex AI APIs
- **Data residency**: Requests processed in specified region
- **CMEK**: Stored embeddings in BigQuery can be encrypted with customer-managed keys
- **No data retention**: Embedding API does not store input data
- **IAM roles**: `roles/aiplatform.user` for API access

## Operational Excellence & Reliability

- **Idempotent**: Same input produces same embedding (deterministic)
- **Error handling**: Enable `autoTruncate=true` to avoid errors on long inputs
- **Versioning**: Use specific model versions (e.g., `text-embedding-005` not generic names) for reproducibility
- **Monitoring**: Monitor API quotas and rate limits via Cloud Monitoring
- **Batch processing**: Use BigQuery ML remote models for batch embedding generation
- **Pre-compute**: Generate embeddings offline and store for online retrieval

## Best Practices

1. **Choose the right task type** -- RETRIEVAL_QUERY for queries, RETRIEVAL_DOCUMENT for corpus; mismatched types degrade search quality
2. **Use asymmetric task types for retrieval** -- different task types for queries vs. documents
3. **Chunk thoughtfully** -- 1024 tokens with 256 overlap is a good starting point; adjust based on document structure
4. **Use Document AI Layout Parser** for complex documents with tables, images, and charts
5. **Pre-process text** -- clean HTML, remove boilerplate, normalize whitespace before embedding
6. **Store embeddings once** -- compute is expensive; store in BigQuery and reuse
7. **Use text-embedding-005 for text search** and multimodalembedding@001 for cross-modal search
8. **Dot product is not a probability** -- use ranking, not fixed thresholds, for similarity scores
9. **Consider dimensionality reduction** -- lower dimensions trade quality for speed/cost
10. **Test with your data** -- embedding quality varies by domain; validate with your actual use case

## Alternatives & Comparison

| Model/Service | Strengths | Weaknesses |
|---|---|---|
| **text-embedding-005** | Best for text search, task types | Text only, English best |
| **text-multilingual-embedding-002** | 100+ languages | Slightly lower quality than monolingual |
| **gemini-embedding-001** | Latest, highest quality, 3072 dims | Preview, limited availability |
| **multimodalembedding@001** | Cross-modal (image+text+video) | 32-token text limit, English only |
| **OpenAI embeddings** | Good quality, widely used | External service, data leaves GCP |
| **Sentence-BERT (self-hosted)** | Open source, customizable | Self-managed, no GCP integration |
| **BigQuery ML.GENERATE_TEXT_EMBEDDING** | SQL-native embedding generation | Uses remote model connection |

## Exam Tips & Pitfalls

1. **Task types are critical**: RETRIEVAL_QUERY for search queries, RETRIEVAL_DOCUMENT for corpus documents -- wrong pairing degrades quality
2. **SEMANTIC_SIMILARITY is NOT for retrieval**: Do NOT use it for document search; use RETRIEVAL_QUERY/RETRIEVAL_DOCUMENT
3. **Multimodal = same embedding space**: Image and text embeddings from multimodalembedding@001 are in the same space -- enables cross-modal search
4. **32-token limit for multimodal text**: multimodalembedding@001 truncates text to ~32 words
5. **Audio is ignored in video**: Video embeddings do not consider audio content
6. **Chunk size matters**: Smaller chunks = more precise embeddings; larger chunks may lose details
7. **autoTruncate default is true**: Long inputs are silently truncated; set to false if you want errors on too-long inputs
8. **outputDimensionality**: Can reduce embedding dimensions for cost savings; quality degrades gradually
9. **Embedding generation in BigQuery**: Use remote models with ML.GENERATE_TEXT_EMBEDDING for SQL-based batch embedding
10. **CODE_RETRIEVAL_QUERY**: New task type for searching code with natural language queries (text-embedding-005)

## References

- [Get text embeddings](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings)
- [Get multimodal embeddings](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-multimodal-embeddings)
- [Choose an embeddings task type](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/task-types)
- [Text embeddings API reference](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/text-embeddings-api)
- [Multimodal embeddings API reference](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/multimodal-embeddings)
- [Embeddings overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/embeddings/get-text-embeddings)
- [BigQuery vector search intro (embedding generation)](https://docs.cloud.google.com/bigquery/docs/vector-search-intro)
- [RAG data transformations (chunking)](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/fine-tune-rag-transformations)
