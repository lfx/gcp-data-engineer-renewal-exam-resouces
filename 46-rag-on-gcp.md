# 46. Retrieval-Augmented Generation (RAG) on GCP

## Executive Summary

Retrieval-Augmented Generation (RAG) is a methodology that enables Large Language Models (LLMs) to generate responses grounded in external data sources, reducing hallucinations and improving factual accuracy. GCP provides multiple RAG implementations: **Vertex AI RAG Engine** (fully managed RAG orchestration), **Vertex AI Search** (Google Search-quality retrieval), **Grounding with Google Search** (world knowledge), and component APIs for building custom RAG systems (embeddings, vector search, ranking, generation). The exam tests your understanding of when to use each approach and how the RAG lifecycle works.

## Architecture

### RAG Lifecycle

```
1. DATA INGESTION
   (GCS, Google Drive, Slack, Jira, BigQuery, SharePoint, local files)
       |
       v
2. DATA TRANSFORMATION
   (Chunking: default 1024 tokens, 256 overlap)
       |
       v
3. EMBEDDING GENERATION
   (text-embedding-005, gemini-embedding-001, etc.)
       |
       v
4. DATA INDEXING
   (Corpus / Vector Store: Weaviate, Pinecone, Vertex AI Vector Search,
    Spanner, Cloud SQL for PostgreSQL, or built-in managed)
       |
       v
5. RETRIEVAL
   (User query --> embed --> vector similarity search --> top-K results)
       |
       v
6. GENERATION
   (Retrieved context + user query --> Gemini/LLM --> grounded response)
```

### Vertex AI RAG Engine Architecture

```
User Query
    |
    v
RAG Engine API (retrieveContexts / generateContent)
    |
    +-- Embedding Model (configurable)
    |
    +-- Vector Store Backend:
    |     - Vertex AI Feature Store (Spanner-backed)
    |     - Weaviate
    |     - Pinecone
    |     - Vertex AI Vector Search
    |     - Cloud SQL for PostgreSQL
    |
    +-- Retrieval (similarity search, top-K)
    |
    +-- LLM Generation (Gemini, with grounded context)
    |
    v
Grounded Response (with citations)
```

**Core resources:**
- **RAG Corpus**: A collection/index of documents (knowledge base)
- **RAG File**: Individual document within a corpus
- **Feature Store**: Vector database backing for online retrieval

### Grounding Options on GCP

| Grounding Type | Description | Use Case |
|---|---|---|
| **Grounding with Google Search** | Connect LLM to Google's search engine | World knowledge, current events |
| **Grounding with Google Maps** | Geospatial context from Google Maps | Location-aware responses |
| **Grounding with Vertex AI Search** | RAG over your enterprise documents | Enterprise knowledge bases |
| **Grounding with RAG Engine** | Managed RAG with configurable vector store | Custom RAG applications |
| **Grounding with Elasticsearch** | Use existing Elasticsearch indexes | Existing search infrastructure |
| **Grounding with your search API** | Bring any external search API | Custom search backends |
| **Web Grounding for Enterprise** | Compliant web index for regulated industries | Healthcare, finance compliance |
| **Grounding with Parallel web search** | LLM-optimized web index | Most recent web information |
| **Inline text grounding** | Ground on text provided in the request | Ad-hoc fact checking |

### Vertex AI Search (Builder API)

Vertex AI Search provides Google Search-quality retrieval over enterprise data:

- **Data stores**: Ingest from BigQuery, GCS, websites, third-party connectors
- **Search types**: Semantic search, keyword search, hybrid search
- **Document types**: Unstructured (PDFs, HTML), structured (BigQuery, CSV), websites
- **Features**: Extractive answers, snippets, summarization, grounded generation

### Check Grounding API

Validates that LLM-generated responses are grounded in provided facts:

- Input: Answer candidate (text) + reference facts
- Output: Support score (0-1), citations per claim
- Latency: < 500ms (designed for real-time use)
- Use case: Filter out hallucinated responses before returning to users

```
Answer candidate: "Google was founded by Larry Page and Sergey Brin in 1975"
Result: Partially grounded -- names correct, date wrong
        Overall support score: 0.5
```

## Tradeoffs

| Solution | Ease of Use | Customization | Quality | Cost |
|---|---|---|---|---|
| **Vertex AI RAG Engine** | High (managed) | Moderate | High | Higher (Spanner/vector store) |
| **Vertex AI Search** | High (managed) | Moderate | Very High (Google Search-quality) | Based on queries + storage |
| **Grounding with Google Search** | Highest | Low | High for general knowledge | Per-query |
| **Custom RAG (component APIs)** | Low | Maximum | Depends on implementation | Variable |
| **Inline text grounding** | Very High | Low | Depends on provided facts | Per-query |

### When to Use Which

- **Vertex AI RAG Engine**: Custom RAG with specific vector store requirements, enterprise data
- **Vertex AI Search**: Enterprise search and RAG with minimal setup, diverse document types
- **Google Search grounding**: General knowledge, current events, no document management needed
- **Custom RAG**: Full control over every component (parsing, chunking, embedding, retrieval, generation)
- **Check Grounding API**: Post-generation validation, compliance requirements

## Pricing & Cost Optimization

| Component | Pricing |
|---|---|
| **RAG Engine** | Embedding generation + vector store (Spanner) + LLM inference |
| **Vertex AI Search** | Per query + data storage + processing |
| **Grounding with Google Search** | Per grounded generation request |
| **Embedding generation** | Per 1,000 characters |
| **LLM generation** | Per input/output token |
| **Vector store (Spanner)** | Node-hours + storage |

**Spanner cost note**: If RAG Engine uses a managed Spanner instance as vector DB in a GA location, you are billed for that Spanner instance.

**Cost optimization:**

1. **Right-size chunk sizes** -- larger chunks = fewer embeddings = lower embedding cost
2. **Limit top-K retrieval** -- fewer retrieved chunks = less LLM context = lower generation cost
3. **Pre-filter before retrieval** -- use metadata filters to narrow search
4. **Cache frequent queries** -- avoid re-generating responses for common questions
5. **Use Check Grounding API** to reject ungrounded responses early (cheaper than re-generation)
6. **Batch document ingestion** to amortize processing costs
7. **Choose appropriate vector store** -- Spanner for high-volume; Feature Store for existing setup

## Limitations & Quotas

### Vertex AI RAG Engine
- VPC-SC and CMEK supported; Data residency and AXT NOT supported
- Concurrent operations on corpora NOT supported
- Document AI Layout Parser: max 20 MB per file, max 500 pages per PDF
- Chunking defaults: 1024 tokens chunk size, 256 tokens overlap
- Must be on allowlist for certain regions (us-central1, us-east1, us-east4 for new projects)
- File operations: upload, import, list, get, delete (no update in place)

### Vertex AI Search
- Data store types: unstructured, structured, website
- Search quality depends on document quality and structure
- Grounded generation is available to select customers (contact sales)

### Check Grounding API
- Sentence-level granularity (one sentence = one claim)
- Checks entailment, not factual correctness of the facts themselves

## Security & Compliance

- **VPC Service Controls**: Supported for RAG Engine and Vertex AI Search
- **CMEK**: Supported for RAG Engine data encryption
- **IAM**: Fine-grained access control on corpora and files
- **Audit logging**: All RAG operations logged
- **Data residency**: Regional processing; data stays in specified region
- **Secret Manager**: API keys (e.g., Slack, Jira) stored securely
- **Service accounts**: RAG Engine uses service accounts for data source access
- **Web Grounding for Enterprise**: Compliant web index for regulated industries (HIPAA, FedRAMP)

## Operational Excellence & Reliability

- **Document AI Layout Parser**: Highest accuracy for documents with images, charts, tables
- **Chunking configuration**: Adjustable chunk_size and chunk_overlap per corpus
- **Multiple data sources**: GCS, Google Drive, Slack, Jira, SharePoint, BigQuery
- **Embedding model selection**: Configurable per corpus
- **Vector store flexibility**: Choose from multiple backends (Spanner, Pinecone, Weaviate, etc.)
- **Monitoring**: Track retrieval quality, generation quality, and grounding scores
- **Iterative improvement**: Adjust chunking, embedding models, and retrieval parameters based on quality metrics

## Best Practices

1. **Choose the right chunking strategy** -- start with 1024/256 defaults; adjust based on document type
2. **Use Document AI Layout Parser** for PDFs with complex formatting (tables, images, charts)
3. **Match embedding task types** -- use RETRIEVAL_DOCUMENT for corpus, RETRIEVAL_QUERY for queries
4. **Set appropriate top-K** -- too few results miss relevant context; too many add noise and cost
5. **Use the Check Grounding API** for critical applications to validate responses before returning to users
6. **Implement metadata filtering** -- filter by date, source, category before vector search
7. **Version your corpora** -- maintain separate corpora for different document versions
8. **Monitor retrieval quality** -- track if retrieved chunks are actually relevant to queries
9. **Use Vertex AI Search** for enterprise-grade retrieval when you need Google Search-quality results
10. **Combine retrieval methods** -- hybrid search (semantic + keyword) often outperforms either alone

## Alternatives & Comparison

| Solution | Strengths | Weaknesses |
|---|---|---|
| **Vertex AI RAG Engine** | Fully managed, multiple vector stores | Spanner cost, region limitations |
| **Vertex AI Search** | Google Search-quality, diverse data | Less customizable retrieval |
| **Google Search grounding** | Zero management, world knowledge | No custom data |
| **Custom RAG on GCP** | Full control | Complex to build and maintain |
| **LangChain + Vertex AI** | Flexible, open-source framework | Self-managed orchestration |
| **LlamaIndex + Vertex AI** | Rich indexing strategies | Self-managed |
| **AWS Bedrock Knowledge Bases** | AWS equivalent | Different ecosystem |
| **Azure AI Search + OpenAI** | Azure equivalent | Different ecosystem |

## Exam Tips & Pitfalls

1. **RAG = Retrieval + Generation**: Two distinct phases -- retrieval finds relevant context; generation uses it to create grounded responses
2. **Vertex AI RAG Engine vs. Vertex AI Search**: RAG Engine = managed RAG runtime; Vertex AI Search = managed retrieval engine (can be used as RAG retriever)
3. **Grounding reduces hallucinations**: Know this is the primary benefit of RAG
4. **Chunking impacts quality**: Smaller chunks = more precise embeddings; larger chunks = more context but potentially less precise
5. **Check Grounding API**: Validates if an answer is supported by facts -- does NOT check if facts are true
6. **Document AI Layout Parser**: Use for complex documents; default for best accuracy with images/charts
7. **Data sources for RAG Engine**: GCS, Google Drive, Slack, Jira, SharePoint, BigQuery, local upload
8. **Corpus = index**: In RAG Engine, a corpus IS the index that structures data for searching
9. **Grounding with Google Search**: Requires Google Search Suggestions compliance; subject to specific service terms
10. **Dynamic retrieval**: Google Search grounding can conditionally activate based on whether the query needs current information
11. **Cost trap**: Spanner-backed vector store in RAG Engine can be expensive -- consider alternatives for cost-sensitive workloads
12. **CMEK + VPC-SC supported; Data residency NOT supported** by RAG Engine

## References

- [Vertex AI RAG Engine overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/rag-overview)
- [Manage RAG corpus](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/manage-your-rag-corpus)
- [RAG data transformations](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/fine-tune-rag-transformations)
- [Document AI Layout Parser integration](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/layout-parser-integration)
- [RAG data ingestion](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/rag-engine/use-data-ingestion)
- [Grounding overview](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/overview)
- [Ground responses using RAG](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/ground-responses-using-rag)
- [Grounded generation API](https://docs.cloud.google.com/generative-ai-app-builder/docs/grounded-gen)
- [Check Grounding API](https://docs.cloud.google.com/generative-ai-app-builder/docs/check-grounding)
- [Vertex AI APIs for RAG](https://docs.cloud.google.com/generative-ai-app-builder/docs/builder-apis)
- [Vertex AI Search overview](https://docs.cloud.google.com/enterprise-search)
- [Grounding with Google Search](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/grounding/grounding-with-google-search)
- [RAG API reference v1](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/model-reference/rag-api-v1)
