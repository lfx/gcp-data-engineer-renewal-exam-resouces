# Prompting LLMs for Query Generation -- Deep Dive for GCP Professional Data Engineer

## Executive Summary

Google Cloud provides multiple ways to leverage Large Language Models (LLMs) for query generation and data analysis within the BigQuery ecosystem. The primary mechanisms are: (1) **Gemini in BigQuery** -- interactive natural language to SQL generation within the BigQuery Studio UI, and (2) **ML.GENERATE_TEXT / AI.GENERATE_TEXT** -- SQL functions that invoke Vertex AI LLMs from within BigQuery queries to generate text, including SQL, from data stored in tables. These capabilities enable data analysts and engineers to use natural language to explore data, generate queries, perform classification, sentiment analysis, and other generative AI tasks directly against their data warehouse. Understanding these features is increasingly important for the Professional Data Engineer exam as AI/ML integration becomes a core part of modern data platforms.

---

## Architecture

### 1. Gemini in BigQuery (Interactive SQL Generation)

Gemini in BigQuery provides AI-assisted coding features directly in the BigQuery Studio query editor:

| Feature | Description |
|---------|-------------|
| **SQL Auto-generation** | Enter a natural language comment (`/* prompt */`) in the query editor; Gemini generates corresponding SQL |
| **SQL Generation Tool** | Dedicated side panel for entering natural language prompts to generate SQL queries |
| **Auto-completion** (Preview) | Context-aware SQL completions as you type |
| **Query Explanation** | Gemini explains existing SQL queries in natural language |
| **Comment-to-SQL** | Highlight SQL with embedded NL comments; Gemini converts comments to SQL |
| **Python Code Generation** | Generate Python code in BigQuery notebooks |
| **BigQuery DataFrames** | Generate bigframes (pandas-compatible) code |

**How it works**: Gemini uses the metadata of recently queried tables (schema, column names, descriptions) to generate contextually relevant SQL. It does NOT read your actual data -- only metadata.

### 2. ML.GENERATE_TEXT / AI.GENERATE_TEXT (Programmatic LLM Invocation)

These BigQuery ML functions let you invoke Vertex AI models from within SQL queries:

```
-- Step 1: Create a remote model pointing to a Vertex AI LLM
CREATE OR REPLACE MODEL `project.dataset.gemini_model`
  REMOTE WITH CONNECTION DEFAULT
  OPTIONS (ENDPOINT = 'gemini-2.5-flash');

-- Step 2: Use ML.GENERATE_TEXT to generate text from table data
SELECT *
FROM ML.GENERATE_TEXT(
  MODEL `project.dataset.gemini_model`,
  (SELECT CONCAT('Classify this review: ', review_text) AS prompt
   FROM `project.dataset.reviews`),
  STRUCT(1024 AS max_output_tokens, 0.2 AS temperature)
);
```

**Architecture flow**:
1. You create a **BigQuery ML remote model** that references a Vertex AI endpoint (Gemini, Claude, Mistral, Llama, etc.)
2. The remote model uses a **BigQuery connection** (Cloud Resource connection) with a service account that has Vertex AI permissions
3. You call `ML.GENERATE_TEXT` or `AI.GENERATE_TEXT` with a query that produces a `prompt` column
4. BigQuery sends each prompt row to the Vertex AI model and returns the response

### Supported Models

| Model Family | Examples | Notes |
|-------------|----------|-------|
| **Gemini** (Google) | gemini-2.5-flash, gemini-2.5-pro, gemini-2.0-flash | GA and Preview; supports multimodal input via object tables |
| **Claude** (Anthropic) | claude-sonnet-4, claude-haiku-4-5, claude-opus-4 | Text-only input in BigQuery ML |
| **Mistral AI** | mistral-large-2411, mistral-small-2503 | Text-only |
| **Llama** (Meta) | llama-4-scout, llama-3.1-405b | Via OpenAPI endpoint format |
| **Open models** | Various supported open models | Via Vertex AI Model Garden |
| **Fine-tuned models** | Fine-tuned Gemini models | Via Vertex AI tuning |

### AI.GENERATE_TEXT vs. ML.GENERATE_TEXT

- **AI.GENERATE_TEXT** -- Newer function with simplified output column names. Recommended for new queries.
- **ML.GENERATE_TEXT** -- Original function with more verbose output (nested JSON). Still fully supported.

Both functions accept the same model types and parameters.

---

## Tradeoffs

| Advantage | Disadvantage |
|-----------|--------------|
| Generate SQL without deep SQL expertise | LLM-generated SQL may be incorrect or suboptimal; always review |
| Analyze unstructured data at scale (classification, sentiment, extraction) | Vertex AI API costs per request (token-based pricing) |
| No data movement -- LLM runs against data in BigQuery | Latency: each row is a separate API call to Vertex AI |
| Supports multiple model families (Gemini, Claude, Mistral, Llama) | Rate limits and quotas on Vertex AI API |
| Interactive SQL generation speeds up exploratory analysis | Gemini uses only metadata, not actual data values, for SQL generation |
| Global endpoint available for Gemini (better availability) | Cannot control processing region with global endpoint |
| Works with object tables for multimodal (image, audio, video) analysis | Video analysis limited to first 2 minutes |

---

## Pricing & Cost Optimization

### Gemini in BigQuery (Interactive Features)

- Gemini SQL generation, auto-completion, and explanation are included with **Gemini Code Assist** subscription or BigQuery editions (check current bundling).
- No per-query charge for the AI assistance itself.

### ML.GENERATE_TEXT / AI.GENERATE_TEXT

- You pay **Vertex AI inference costs** based on the model used (per input/output token).
- You also pay standard **BigQuery compute costs** for the query that generates the prompts.
- Pricing varies significantly by model:

| Model | Approximate Input Cost | Approximate Output Cost |
|-------|----------------------|------------------------|
| Gemini 2.5 Flash | $0.15 / 1M tokens | $0.60 / 1M tokens |
| Gemini 2.5 Pro | $1.25 / 1M tokens | $10.00 / 1M tokens |
| Claude Sonnet 4 | $3.00 / 1M tokens | $15.00 / 1M tokens |

*Prices are approximate and subject to change; check Vertex AI pricing page.*

### Cost Optimization Strategies

1. **Minimize input rows** -- Write query results to a staging table first, then reference that table in `ML.GENERATE_TEXT`. Avoid sending unnecessary rows to the model.
2. **Use cheaper models** -- Gemini Flash is significantly cheaper than Pro for many tasks.
3. **Limit `max_output_tokens`** -- Set it to the minimum needed for your task.
4. **Avoid `LIMIT`/`OFFSET` in the prompt query** -- These clauses process all data first, then filter. Instead, pre-filter with `WHERE` clauses or use a pre-materialized table.
5. **Batch similar prompts** -- Group related data into single prompts where possible to reduce API call overhead.
6. **Cache results** -- Store LLM outputs in a table to avoid re-processing the same data.
7. **Use lower temperature** (e.g., 0.0-0.2) for deterministic tasks like classification to get consistent results.

---

## Limitations & Quotas

| Limitation | Detail |
|------------|--------|
| Max output tokens | Varies by model; typically 1,024-8,192 tokens |
| Video analysis | First 2 minutes only for object table video inputs |
| Model availability | Must be available in the region where the BigQuery dataset resides |
| Connection requirement | Remote models require a BigQuery Cloud Resource connection |
| Prompt column | Input query must produce a column named `prompt` |
| Rate limits | Subject to Vertex AI quota (requests per minute, tokens per minute) |
| Object table formats | Must match Gemini API supported mimeTypes |
| Claude/Mistral input | Text-only in BigQuery ML (no multimodal) |
| Global endpoint | Cannot control data processing region; not suitable for data residency requirements |
| Gemini SQL generation | Uses table metadata only; may not understand data semantics without good column descriptions |
| AI.GENERATE_TEXT with Gemini 2.5 | Incurs charges for the thinking process |

---

## Security & Compliance

### IAM Roles Required

| Role | Purpose |
|------|---------|
| `roles/bigquery.dataEditor` | Create datasets, tables, and models |
| `roles/bigquery.connectionsAdmin` | Create and manage BigQuery connections |
| `roles/bigquery.jobUser` | Run BigQuery jobs |
| `roles/resourcemanager.projectIamAdmin` | Grant permissions to the connection's service account |
| `roles/bigquery.admin` | Required to configure the default connection |

### Connection Service Account

- The BigQuery connection has an associated service account that needs **Vertex AI User** permissions to invoke models.
- For object table analysis, the SA also needs **Storage Admin** on the GCS bucket.

### Data Privacy

- **Gemini in BigQuery** uses table **metadata only** (schema, column names, descriptions) for SQL generation -- it does not read row-level data.
- **ML.GENERATE_TEXT** sends actual data (the `prompt` column content) to the Vertex AI model endpoint. Ensure compliance with data handling policies.
- Data sent to Vertex AI is subject to Google Cloud's data processing terms; it is NOT used to train Google models.

### Global Endpoint Warning

- Using the Gemini global endpoint (`locations/global/...`) means you cannot control or know the region where processing happens. Do NOT use if you have data residency requirements.

---

## Operational Excellence & Reliability

### Gemini SQL Generation Best Practices

1. **Query relevant tables first** -- Gemini uses metadata of recently queried tables for context. Query a table before asking Gemini to generate SQL about it.
2. **Be specific in prompts** -- "Show me the top 10 customers by revenue in Q4 2024" is better than "show me customer data."
3. **Use table and column descriptions** -- Well-documented schemas improve Gemini's SQL generation accuracy.
4. **Review and test generated SQL** -- Always review, refine, and test before using in production.
5. **Use the Refine feature** -- Iterate on generated SQL by providing additional instructions.

### ML.GENERATE_TEXT Best Practices

1. **Pre-filter data** -- Materialize the minimal set of rows into a staging table before calling the function.
2. **Use structured output** (Gemini) -- Request JSON output for classification/extraction tasks to simplify downstream processing.
3. **Handle errors** -- ML.GENERATE_TEXT returns errors in the response; filter for and handle failed rows.
4. **Set appropriate temperature** -- Use 0.0 for deterministic tasks (classification), higher for creative tasks.
5. **Monitor token usage** -- Track Vertex AI usage to manage costs and stay within quotas.

### Prompt Engineering for Data Tasks

| Task | Prompt Pattern |
|------|---------------|
| **Classification** | "Classify the following text into one of these categories: [A, B, C]. Text: {text}" |
| **Sentiment Analysis** | "Rate the sentiment of this review as POSITIVE, NEGATIVE, or NEUTRAL: {review}" |
| **Entity Extraction** | "Extract all product names mentioned in this text and return as JSON: {text}" |
| **SQL Generation** | "Write a GoogleSQL query to find the top 10 customers by total order value from the orders table" |
| **Data Summarization** | "Summarize the following customer support ticket in one sentence: {ticket}" |
| **Data Cleaning** | "Standardize this address to US postal format: {address}" |

---

## Best Practices

1. **Document your schemas** -- Add descriptions to tables and columns in BigQuery; this improves Gemini's SQL generation quality.
2. **Use AI.GENERATE_TEXT for new code** -- It has simplified output column names compared to ML.GENERATE_TEXT.
3. **Pre-materialize prompt data** -- Write filtered data to a table before calling generate functions to minimize Vertex AI costs.
4. **Use system instructions** (Gemini) -- Provide context about your data domain in the prompt for better results.
5. **Implement few-shot prompting** -- Include 2-3 examples in the prompt for classification and extraction tasks.
6. **Validate LLM outputs** -- Never trust LLM-generated SQL blindly; always validate against expected results.
7. **Use BigQuery connections wisely** -- Create connections per environment (dev/prod) with appropriate service accounts.
8. **Cache LLM results** -- Store outputs in tables to avoid re-processing; use incremental processing for new data only.
9. **Choose the right model** -- Use Flash for simple tasks (cheaper, faster), Pro for complex reasoning, Claude for tasks where Anthropic models excel.
10. **Leverage the global endpoint** (when data residency allows) to improve availability and reduce 429 errors.

---

## Alternatives & Comparison

| Feature | Gemini in BigQuery | ML.GENERATE_TEXT | Vertex AI (direct) | Gemini API | Looker + Gemini |
|---------|-------------------|------------------|---------------------|------------|-----------------|
| Use case | Interactive SQL generation | Batch LLM inference on BQ data | General-purpose AI/ML | App development | BI with NL queries |
| Data location | BQ (metadata only) | BQ tables | Any (via API) | Any (via API) | Looker semantic model |
| Coding required | No | SQL only | Python/REST | Python/REST | No |
| Batch processing | No | Yes | Yes (Batch API) | Yes | No |
| Multimodal | No | Yes (Gemini + object tables) | Yes | Yes | No |
| Cost | Included with BQ | BQ + Vertex AI tokens | Vertex AI tokens | Gemini API tokens | Looker + Gemini |

**When to choose**:
- **Gemini in BigQuery**: Exploratory analysis, ad-hoc query generation, learning SQL
- **ML.GENERATE_TEXT / AI.GENERATE_TEXT**: Batch processing of data through LLMs at scale (classification, extraction, enrichment)
- **Vertex AI direct**: Custom ML pipelines, fine-tuning, complex multi-step AI workflows

---

## Exam Tips & Pitfalls

1. **ML.GENERATE_TEXT requires a remote model** -- You must first `CREATE MODEL ... REMOTE WITH CONNECTION ... OPTIONS(ENDPOINT = '...')` before using the function.
2. **The prompt column** -- The input query must produce a column named `prompt`. If your table doesn't have one, use `SELECT col AS prompt`.
3. **AI.GENERATE_TEXT vs. ML.GENERATE_TEXT** -- AI.GENERATE_TEXT is the newer, recommended function. Both work the same way; AI version has cleaner output columns.
4. **Connection and service account** -- The BigQuery connection's service account needs Vertex AI permissions. This is a common setup step.
5. **Gemini in BigQuery uses metadata only** -- It does NOT read your data to generate SQL. It uses column names, types, and descriptions.
6. **Do not use LIMIT/OFFSET in prompt queries** -- This processes all data first, then filters. Use WHERE clauses or pre-materialize.
7. **Cost awareness** -- Each row in ML.GENERATE_TEXT is a separate Vertex AI API call. Processing millions of rows is expensive.
8. **Data Canvas** (Preview) -- A visual, AI-driven data exploration tool in BigQuery Studio that uses natural language. May appear in newer exam questions.
9. **Temperature parameter** -- Lower = more deterministic (0.0 for classification); higher = more creative. Default varies by model.
10. **Supported models** -- Know that Gemini, Claude, Mistral, and Llama are all supported via remote models. Gemini supports multimodal (text + images/video); others are text-only in BigQuery ML.
11. **Global endpoint** -- Improves availability but cannot guarantee data processing region. Important for data sovereignty questions.
12. **Thinking tokens** -- Gemini 2.5 models charge for the thinking process. This is an additional cost factor.

---

## References

- [Write SQL with Gemini in BigQuery](https://docs.cloud.google.com/bigquery/docs/write-sql-gemini)
- [Generate Text (AI.GENERATE_TEXT tutorial)](https://docs.cloud.google.com/bigquery/docs/generate-text)
- [ML.GENERATE_TEXT Function Reference](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-generate-text)
- [AI.GENERATE_TEXT Function Reference](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-ai-generate-text)
- [CREATE MODEL for Remote Models](https://docs.cloud.google.com/bigquery/docs/reference/standard-sql/bigqueryml-syntax-create-remote-model)
- [Generative AI Overview in BigQuery](https://docs.cloud.google.com/bigquery/docs/generative-ai-overview)
- [Introduction to Prompt Design](https://docs.cloud.google.com/vertex-ai/generative-ai/docs/learn/prompts/introduction-prompt-design)
- [BigQuery ML Remote Model Locations](https://docs.cloud.google.com/bigquery/docs/locations#locations-for-remote-models)
- [Gemini in BigQuery Setup](https://docs.cloud.google.com/bigquery/docs/gemini-set-up)
- [BigQuery Connections](https://docs.cloud.google.com/bigquery/docs/working-with-connections)
