# 16. AI Data Enrichment

## Executive Summary

AI data enrichment uses machine learning APIs and models to add intelligence, metadata, and structure to raw data. On GCP, key services include Document AI (document parsing and extraction), Vision AI (image analysis), Cloud Natural Language API (text analysis), and Gemini models via BigQuery ML or Vertex AI for generative enrichment. The exam focuses on knowing which API to use for which data type, how to integrate these into data pipelines (Dataflow, BigQuery), and the tradeoffs between pre-trained APIs, custom models, and generative AI approaches.

---

## Architecture

### AI Enrichment Services Landscape

```
Raw Data (documents, images, text, audio, video)
    |
    +-- Documents --> Document AI (OCR, entity extraction, classification)
    |
    +-- Images    --> Vision AI (labels, objects, text, faces, landmarks)
    |
    +-- Text      --> Natural Language API (entities, sentiment, syntax, classification)
    |                 Gemini via BigQuery ML (classification, extraction, summarization)
    |
    +-- Audio     --> Speech-to-Text API
    |
    +-- Video     --> Video Intelligence API (labels, shots, objects, text)
    |
    +-- Any       --> Vertex AI Custom Models / AutoML
    |
    +--> Enriched data --> BigQuery / GCS / Downstream systems
```

### Integration Patterns

**Pattern 1: Batch Enrichment via BigQuery ML**
```sql
SELECT uri, result
FROM ML.GENERATE_TEXT(
  MODEL `project.dataset.gemini_model`,
  TABLE `project.dataset.raw_data`,
  STRUCT('Classify this text: ' AS PROMPT, 0.2 AS TEMPERATURE)
);
```

**Pattern 2: Pipeline Enrichment via Dataflow**
```
Pub/Sub / GCS --> Dataflow Pipeline
    |
    +--> ParDo: Call Vision AI API per element
    |
    +--> ParDo: Call NL API per element
    |
    +--> Write enriched records to BigQuery
```

**Pattern 3: Event-driven Enrichment via Workflows**
```
GCS Upload Event --> Cloud Functions / Eventarc
    |
    +--> Workflows: Call Document AI
    |
    +--> Workflows: Write results to BigQuery/Firestore
```

**Pattern 4: Apache Beam Enrichment Transform**
- Dataflow provides a native `EnrichmentTransform` for BigQuery, Bigtable, and Vertex AI Feature Store lookups
- ML inference via `RunInference` PTransform for model predictions in-pipeline

---

## Core AI Services for Data Enrichment

### Document AI

| Capability | Description |
|-----------|-------------|
| **OCR** | Extract text from scanned documents, PDFs, images |
| **Entity Extraction** | Parse structured fields (names, dates, amounts) from forms, invoices, receipts |
| **Classification** | Classify document types (invoice vs receipt vs contract) |
| **Splitting** | Split multi-document PDFs into individual documents |
| **Enrichment & Normalization** | Standardize addresses, normalize dates/amounts using Enterprise Knowledge Graph |
| **Custom Processors** | Train custom extraction models via Document AI Workbench |

**Processor Categories:**
- General: OCR, Form Parser, Document Splitter
- Lending: Bank Statement Parser, W2 Parser, Pay Slip Parser
- Procurement: Invoice Parser, Expense Parser
- Identity: US Driver License, Passport Parser
- Custom: Custom Classifier, Custom Extractor

### Vision AI (Cloud Vision API)

| Feature | Enum | Description |
|---------|------|-------------|
| **Label Detection** | LABEL_DETECTION | Generalized labels for image content |
| **Text Detection (OCR)** | TEXT_DETECTION | Extract text from images (sparse text) |
| **Document Text Detection** | DOCUMENT_TEXT_DETECTION | Dense text and handwriting extraction |
| **Object Localization** | OBJECT_LOCALIZATION | Detect and locate multiple objects with bounding boxes |
| **Face Detection** | FACE_DETECTION | Detect faces and facial attributes |
| **Landmark Detection** | LANDMARK_DETECTION | Identify landmarks with coordinates |
| **Logo Detection** | LOGO_DETECTION | Detect brand logos |
| **Safe Search** | SAFE_SEARCH_DETECTION | Detect adult, violent, racy content |
| **Image Properties** | IMAGE_PROPERTIES | Dominant colors |
| **Web Detection** | WEB_DETECTION | Find similar images and web references |

### Cloud Natural Language API

| Method | Description |
|--------|-------------|
| **analyzeSentiment** | Determine positive/negative/neutral sentiment |
| **analyzeEntities** | Identify known entities (people, places, organizations) |
| **analyzeEntitySentiment** | Entity recognition + sentiment per entity |
| **analyzeSyntax** | Sentence extraction, tokenization, POS tagging, dependency trees |
| **classifyText** | Classify content into 700+ categories |
| **moderateText** | Detect harmful/sensitive content categories |
| **annotateText** | All features in one call |

### BigQuery ML + Gemini for Enrichment

| Function | Description |
|----------|-------------|
| **ML.GENERATE_TEXT / AI.GENERATE_TEXT** | Text generation, classification, summarization, extraction using Gemini |
| **ML.GENERATE_EMBEDDING / AI.GENERATE_EMBEDDING** | Generate vector embeddings for similarity search |
| **ML.UNDERSTAND_TEXT** | NLP tasks (sentiment, entities) via pre-trained models |
| **ML.ANNOTATE_IMAGE** | Vision API features via BigQuery SQL |
| **ML.PROCESS_DOCUMENT** | Document AI processing via BigQuery SQL |

**Example: Sentiment Analysis in BigQuery**
```sql
SELECT text,
       ML.UNDERSTAND_TEXT(MODEL `project.dataset.nl_model`,
                          text, 'CLASSIFY_TEXT') AS classification
FROM `project.dataset.reviews`;
```

**Example: Gemini Enrichment in BigQuery**
```sql
SELECT title, result
FROM AI.GENERATE_TEXT(
  MODEL `project.dataset.gemini_model`,
  (SELECT CONCAT('Extract 3 key words: ', review) AS prompt, *
   FROM `bigquery-public-data.imdb.reviews` LIMIT 5),
  STRUCT(0.2 AS temperature, 100 AS max_output_tokens)
);
```

---

## Tradeoffs

| Approach | Strengths | Weaknesses |
|----------|-----------|------------|
| **Pre-trained APIs** (Vision, NL, Document AI) | No training needed, immediate results, well-tested | Generic; may not fit domain-specific needs |
| **Custom models** (AutoML, Vertex AI) | Domain-specific accuracy, custom labels | Requires labeled training data, training time/cost |
| **Gemini via BigQuery ML** | Flexible, no training, SQL-accessible, multimodal | Higher per-query cost, quota limits, non-deterministic |
| **Dataflow Enrichment** | Scalable, streaming-capable, exactly-once | More complex setup, requires Beam knowledge |
| **Batch Document AI** | High throughput, async processing | Higher latency, async polling required |

### When to Use What

| Data Type | Quick Enrichment | Custom Enrichment | Generative Enrichment |
|-----------|-----------------|-------------------|----------------------|
| **Documents** | Document AI pre-trained | Document AI Workbench (custom) | Gemini via BigQuery ML |
| **Images** | Vision API | Vertex AI AutoML Vision | Gemini multimodal |
| **Text** | Natural Language API | Vertex AI AutoML Text | Gemini via BigQuery ML |
| **Structured data** | BigQuery ML built-in models | Vertex AI custom training | Gemini for classification/extraction |

---

## Pricing & Cost Optimization

| Service | Pricing Model | Free Tier |
|---------|---------------|-----------|
| **Document AI** | Per page processed (varies by processor: $0.01-$0.10+/page) | 1,000 pages/month (most processors) |
| **Vision API** | Per image per feature ($1.50-$3.50 per 1,000 images) | 1,000 units/month |
| **Natural Language API** | Per 1,000 characters ($1-$2 per 1,000 records) | 5,000 units/month |
| **BigQuery ML + Gemini** | Vertex AI per-token pricing + BigQuery compute | N/A |
| **Vertex AI AutoML** | Training (per node-hour) + prediction (per node-hour) | N/A |

### Cost Optimization

1. **Batch API calls** -- Use batch/async processing for Document AI and Vision API to reduce per-call overhead
2. **Pre-filter data** -- Only send relevant documents/images to AI APIs; filter by file type, size, or metadata first
3. **Use BigQuery ML for at-scale text enrichment** -- SQL-based approach processes entire tables; handles retries and quotas
4. **Cache enrichment results** -- Store API responses to avoid re-processing; use BigQuery tables as enrichment caches
5. **Use free tiers** -- Document AI, Vision, and NL API all have generous free tiers for development
6. **Right-size Gemini models** -- Use Flash models (cheaper, faster) for simple tasks; Pro models for complex reasoning

---

## Limitations & Quotas

### Document AI
- Online (sync) requests: 15-30 max pages per request (varies by processor)
- Batch (async) requests: 30-200 max pages per request
- API rate limits: project-level QPM limits
- Custom processors: limited training data formats and sizes

### Vision API
- Max 16 images per batch request
- Max 10 MB per image
- Max 2,000 pages for async PDF processing
- Rate limits: 1,800 requests/minute per project

### Natural Language API
- Max 1,000,000 characters per request
- Rate limits: 600 requests/minute per project
- classifyText requires minimum 20 characters

### BigQuery ML (AI Functions)
- Subject to Vertex AI quotas (tokens per minute, requests per minute)
- Resource exhausted errors when parallel queries exceed quota
- Use iterative SQL scripts or Dataform packages to handle quota retries

---

## Security & Compliance

- **Data Residency**: Document AI supports US and EU processing regions; Vision and NL API support regional endpoints (eu-vision.googleapis.com)
- **VPC Service Controls**: Supported by Document AI, Vision AI, Natural Language API
- **CMEK**: Document AI supports CMEK for stored processor data
- **IAM**: Fine-grained roles (Document AI Editor, Vision API User, etc.)
- **DLP Integration**: Use Cloud DLP before enrichment to redact PII from documents/text
- **Data in Transit**: All API calls use TLS encryption
- **BigQuery ML**: Connection service accounts need Vertex AI User role; data stays in BigQuery

---

## Operational Excellence & Reliability

### Pipeline Integration Best Practices

1. **Use async/batch processing for large volumes** -- Document AI batch processing, Vision API async annotation
2. **Implement retry logic** -- All AI APIs can return transient errors; use exponential backoff
3. **Handle quota exhaustion gracefully** -- BigQuery ML remote inference scripts retry iteratively until all rows succeed
4. **Monitor API usage** -- Cloud Monitoring for API call counts, error rates, latency
5. **Version control prompts** -- When using Gemini, store prompts in version control and test prompt changes

### Error Handling Patterns

- **Dead-letter queues** -- Route failed enrichment records to a separate table/topic for investigation
- **Fallback enrichment** -- If primary API fails, use a simpler fallback (e.g., regex extraction instead of NL API)
- **Partial enrichment** -- Enrich what you can; mark failed fields as NULL rather than failing the entire record
- **Quota-aware batching** -- Throttle API calls to stay within quota limits; use Dataflow rate limiting

---

## Best Practices

1. **Choose the right API for the data type** -- Document AI for documents, Vision for images, NL API for text, Gemini for flexible/generative tasks
2. **Pre-process before calling APIs** -- Resize images, extract text before NL API, split large PDFs before Document AI
3. **Use BigQuery ML for SQL-accessible enrichment** -- AI.GENERATE_TEXT, ML.ANNOTATE_IMAGE, ML.PROCESS_DOCUMENT bring AI into SQL workflows
4. **Enrich at ingestion when possible** -- Use Dataflow streaming to enrich data as it arrives, storing enriched results directly
5. **Cache enrichment results** -- Store API responses in BigQuery to avoid costly re-processing
6. **Use Document AI enrichment/normalization** -- Built-in Enterprise Knowledge Graph normalizes addresses, names, and dates automatically
7. **Design enrichment as a separate pipeline step** -- Decouple enrichment from core ETL for independent scaling and error handling
8. **Test with sample data first** -- AI API results can be unexpected; validate with representative samples before full-scale processing
9. **Use Dataflow EnrichmentTransform** -- Apache Beam's built-in enrichment handler for BigQuery, Bigtable, and Feature Store lookups

---

## Alternatives & Comparison

| Task | Pre-trained API | Custom Model | Generative AI |
|------|----------------|-------------|---------------|
| **Invoice parsing** | Document AI Invoice Parser | Document AI Workbench Custom Extractor | Gemini multimodal |
| **Image tagging** | Vision API Label Detection | Vertex AI AutoML Vision | Gemini Vision |
| **Sentiment analysis** | NL API analyzeSentiment | Vertex AI AutoML Text | Gemini classification |
| **Text classification** | NL API classifyText | Vertex AI AutoML Text | Gemini zero-shot classification |
| **Data extraction from forms** | Document AI Form Parser | Document AI Custom Extractor | Gemini structured output |
| **Content moderation** | Vision SafeSearch + NL moderateText | Custom model | Gemini with safety settings |
| **Vector embeddings** | BigQuery ML.GENERATE_EMBEDDING | Hugging Face via Dataflow | Vertex AI Embeddings API |

---

## Exam Tips & Pitfalls

1. **Document AI vs Vision API for OCR** -- Document AI is preferred for scanned documents, forms, and structured extraction. Vision API TEXT_DETECTION is for general image OCR (signs, photos). DOCUMENT_TEXT_DETECTION is for dense document text.
2. **BigQuery ML remote models require a connection** -- You must create a BigQuery connection, grant the service account Vertex AI User role, then create a remote model.
3. **AI.GENERATE_TEXT vs ML.GENERATE_TEXT** -- AI.GENERATE_TEXT is the newer, recommended function with simplified output columns. They use the same underlying mechanism.
4. **Document AI entity enrichment** -- Know that Document AI uses Enterprise Knowledge Graph to normalize and enrich extracted entities (e.g., standardizing addresses).
5. **NL API annotateText combines all features** -- A single call can do sentiment, entities, syntax, and classification. Use this when you need multiple analyses.
6. **Quota errors with BigQuery ML AI functions** -- Resource exhausted errors are common at scale. The solution is iterative processing scripts, NOT increasing table size per query.
7. **Vision API is NOT Document AI** -- They are separate products. Exam may try to confuse them. Vision API = image analysis. Document AI = document processing.
8. **Dataflow enrichment is for streaming** -- When the question mentions real-time enrichment of streaming data, the answer is Dataflow with API calls in ParDo transforms.
9. **Gemini for flexible enrichment** -- When the question describes a novel classification or extraction task without pre-trained support, Gemini via BigQuery ML is the answer.
10. **Cost: Pre-trained APIs are cheapest for standard tasks** -- Do not use Gemini for tasks that pre-trained APIs handle well (e.g., basic OCR, standard sentiment analysis).

---

## References

- [Document AI Overview](https://docs.cloud.google.com/document-ai/docs)
- [Document AI Enrichment & Normalization](https://docs.cloud.google.com/document-ai/docs/enrichment)
- [Document AI Processor List](https://docs.cloud.google.com/document-ai/docs/processors-list)
- [Cloud Vision API Features](https://docs.cloud.google.com/vision/docs/features-list)
- [Cloud Vision OCR](https://docs.cloud.google.com/vision/docs/ocr)
- [Natural Language API Basics](https://docs.cloud.google.com/natural-language/docs/basics)
- [Natural Language API Reference](https://docs.cloud.google.com/natural-language/docs/reference/rest)
- [BigQuery ML.GENERATE_TEXT Function](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text)
- [Generate Text with Gemini in BigQuery](https://docs.cloud.google.com/bigquery/docs/generate-text)
- [Gemini Tutorial for BigQuery](https://docs.cloud.google.com/bigquery/docs/generate-text-tutorial-gemini)
- [Dataflow ML and Enrichment Notebooks](https://docs.cloud.google.com/dataflow/docs/machine-learning/notebooks)
- [Smarter Applications with Document AI and Workflows](https://docs.cloud.google.com/document-ai/docs)
