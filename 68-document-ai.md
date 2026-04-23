# 68. Document AI

## Executive Summary

Document AI is Google Cloud's document understanding platform that transforms unstructured data from documents (PDFs, images, scanned forms) into structured data using machine learning. It provides pre-built processors for common document types (invoices, receipts, tax forms, bank statements), customizable extractors for domain-specific documents, and OCR capabilities. Document AI processes documents through an API-based workflow: you create a processor, send documents for processing, and receive structured JSON output with extracted entities, text, tables, and form fields. For the Professional Data Engineer exam, understanding when and how to use Document AI for data extraction pipelines is important.

## Architecture

### Processing Pipeline

```
Input Document            Processor                    Structured Output
(PDF, Image, TIFF) -->  [Document AI API] -->  [Document Object (JSON)]
                              |                         |
                         Enterprise OCR              Entities
                         Form Parser                 Key-Value Pairs
                         Custom Extractor            Tables
                         Layout Parser               Text + Layout
                         Specialized Parsers         Confidence Scores
```

### Processor Categories

| Category | Purpose | Processors |
|----------|---------|-----------|
| **Digitize** | Extract text and layout | Enterprise Document OCR |
| **Extract** | Extract structured data | Form Parser, Layout Parser, Custom Extractor, Specialized Parsers |
| **Classify** | Classify and split documents | Custom Classifier, Custom Splitter |

### Processor Types

#### Enterprise Document OCR
- Extracts text and layout information from any document.
- Supports image quality analysis.
- Handles printed and handwritten text.
- Supports embedded text extraction from digital PDFs (native PDF parsing).
- Advanced versioning for consistent, frozen OCR outputs.

#### Form Parser
- Extracts key-value pairs (KVP), tables, selection marks (checkboxes).
- Detects up to 11 generic entities automatically.
- No schema specification needed -- model auto-detects form elements.
- Works on structured forms.

#### Layout Parser
- Transforms documents into structured representations.
- Extracts paragraphs, tables, lists, headings, page headers/footers.
- Creates **context-aware chunks** for GenAI and retrieval-augmented generation (RAG).
- Ideal for feeding document content into LLMs.

#### Custom Extractor
Three modeling options:

| Method | Description | Training Data Needed | Layout Variation |
|--------|-------------|---------------------|-----------------|
| **Foundation model (GenAI)** | Zero-to-few-shot prediction based on generative AI | 0-50+ documents | High to low |
| **Custom model** | Traditional ML model trained on your data | 10-100+ documents | Low to medium |
| **Template** | Fixed layout extraction | 3 documents minimum | None |

- Foundation model is recommended as the **first option** for all variable layouts.
- Supports document-level prompts (up to 500 characters) for extraction hints.
- Custom model supports HITL integration for quality assurance.

#### Custom Classifier
- Classifies documents by type.
- Useful for document routing in processing pipelines.

#### Custom Splitter
- Splits multi-document PDFs into individual documents.
- Identifies document boundaries within a single file.

#### Specialized (Pre-trained) Parsers
- **Invoice Parser**: Header and line-item extraction from invoices.
- **Expense Parser**: Receipt and expense report extraction.
- **Bank Statement Parser**: Bank statement data extraction.
- **Pay Stub Parser**: Payroll document extraction.
- **Tax form parsers**: 1040, W-2, 1099, and other US tax forms.
- **Contract parser**: Legal contract analysis.
- **Lending parsers**: Mortgage and lending document processing.
- Can be **uptrained** to improve quality or add support for unsupported languages.

### Processing Modes

| Mode | Description | Page Limits |
|------|-------------|------------|
| **Online (Synchronous)** | Immediate response, single document | 15 pages (30 with imageless mode) |
| **Batch (Asynchronous)** | Process multiple documents, results in GCS | 100-1,000 pages (varies by processor) |

### Human-in-the-Loop (HITL)

**Note: HITL is deprecated as of January 16, 2024, and will no longer be available after January 16, 2025.**

- Previously enabled human verification and correction of extracted data.
- Supported confidence threshold filters, labeler pool management, analytics.
- For new implementations, Google recommends working with certified partners (Devoteam, Searce, Quantiphi).
- Custom solutions can be built using Document AI API + human review workflows.

### Document AI Warehouse

**Note: Document AI Warehouse is deprecated as of January 16, 2024.**

- Previously provided document storage, search, and management capabilities.
- For new implementations, consider Knowledge Catalog or custom solutions.

## Tradeoffs

| Advantage | Disadvantage |
|-----------|-------------|
| Pre-built processors for common documents | HITL and Warehouse deprecated |
| Foundation model for custom extraction | Custom model training requires labeled data |
| Handles printed + handwritten text | Page limits for online processing |
| Schema-free form parsing | Complex document layouts may need custom extraction |
| Multi-language support | Not all languages supported for all processors |
| Uptraining for specialized parsers | Uptraining requires labeled examples |
| Layout Parser for GenAI/RAG | Public preview for Layout Parser |
| CMEK support | Custom extractor training has costs |

## Pricing & Cost Optimization

### Pricing Model

- Charged per page processed.
- Different rates for different processor types.
- Online and batch processing charged at different rates.
- First 1,000 pages/month free for most processors.

### Approximate Pricing (varies by processor)

| Processor | Price per 1,000 pages |
|-----------|----------------------|
| Enterprise OCR | ~$1.50 |
| Form Parser | ~$30 |
| Custom Extractor | ~$30-65 |
| Specialized Parsers | ~$10-65 |

### Cost Optimization Tips

1. **Use batch processing** for large volumes (lower per-page cost).
2. **Start with Form Parser** before custom extractor if the document is a standard form.
3. **Use foundation model** for custom extraction first (fewer training documents needed).
4. **Filter documents** before sending to Document AI (only process relevant pages).
5. **Use imageless mode** for digital PDFs (up to 30 pages online vs 15 standard).
6. **Upwork pre-trained parsers** instead of building custom from scratch.
7. **Monitor usage** to stay within free tier when possible.

## Limitations & Quotas

### Processing Limits

| Processor Type | Online (Sync) | Batch (Async) | Imageless Mode (Online) |
|---------------|---------------|---------------|------------------------|
| Enterprise OCR | 15 pages | 500 pages | 30 pages |
| Form Parser | 15 pages | 100 pages | 30 pages |
| Layout Parser | 15 pages | 500 pages | 30 pages |
| Custom Extractor | 15 pages | 200 pages | 30 pages |
| Custom Classifier | 15 pages | 200 pages | 30 pages |
| Custom Splitter | 15 pages | 1,000 pages | 30 pages |

### Other Limitations

- Custom Extractor with checkboxes: Max 10 pages (online and batch).
- Schema size (definition field): 300 KB max.
- Document-level prompt: 500 characters max.
- Supported file types: PDF, TIFF, GIF, JPEG, PNG, BMP, WebP.
- Maximum file size: 20 MB for online, varies for batch.
- Some processor versions are region-specific.

## Security & Compliance

- **IAM roles**:
  - `roles/documentai.admin`: Full management of processors.
  - `roles/documentai.viewer`: View processors and results.
  - `roles/storage.admin`: For managing input/output storage.
- **CMEK**: Supported for custom extractor processor data (Google-managed or customer-managed encryption).
- **VPC Service Controls**: Supported since June 2021 (GA).
- **Data residency**: Processors are regional; data is processed in the selected region.
- **Data processing**: Subject to Google Cloud Data Processing and Security Terms.
- **Cross-project access**: Supported with additional IAM configuration for the Document AI service agent.

## Operational Excellence & Reliability

1. **Version pin processors**: Use specific processor versions for production stability.
2. **Monitor processing errors**: Set up alerts on processing failure rates.
3. **Use batch processing for large volumes**: More efficient and cost-effective.
4. **Build custom review workflows**: Since HITL is deprecated, implement your own review pipeline.
5. **Test with diverse documents**: Validate processor accuracy with representative samples.
6. **Schedule batch jobs**: Use Cloud Workflows or Composer for automated processing pipelines.
7. **Handle rate limits gracefully**: Implement exponential backoff for API calls.
8. **Store results in BigQuery**: Parse Document AI JSON output into structured BigQuery tables.

## Best Practices

1. **Choose the right processor**: Use the decision flowchart -- OCR for text, Form Parser for forms, Custom Extractor for domain-specific documents.
2. **Start with foundation model** for custom extraction before investing in custom model training.
3. **Uptrain pre-trained parsers** rather than building custom from scratch when a close match exists.
4. **Use Layout Parser for GenAI/RAG pipelines**: Creates context-aware chunks for LLM consumption.
5. **Implement confidence threshold filtering**: Only send low-confidence extractions for human review.
6. **Build end-to-end pipelines**: Document AI + Cloud Functions + BigQuery for automated processing.
7. **Use batch processing** for document backlogs and high-volume processing.
8. **Monitor extraction quality**: Track accuracy metrics and retrain/uptrain when quality degrades.
9. **Handle multi-page documents**: Use Custom Splitter to identify document boundaries before extraction.
10. **Keep processor versions stable**: Don't auto-update processor versions in production.

## Alternatives & Comparison

| Feature | Document AI | Amazon Textract | Azure Form Recognizer | Tesseract OCR |
|---------|------------|----------------|----------------------|--------------|
| Managed service | Yes | Yes | Yes | No (open source) |
| Pre-built parsers | 25+ specialized | Limited | Pre-built models | OCR only |
| Custom extraction | Foundation model + custom | Custom queries | Custom models | No |
| GenAI integration | Layout Parser (RAG) | Queries API | GPT-based extraction | No |
| Form parsing | Yes (auto-detect) | Yes | Yes | No |
| Table extraction | Yes | Yes | Yes | No |
| Handwriting | Yes | Yes | Yes | Limited |
| Multi-language | 200+ languages (OCR) | Limited | Limited | 100+ |
| Batch processing | Yes | Yes | Yes | Manual |
| Pricing | Per page | Per page | Per page | Free |

## Exam Tips & Pitfalls

1. **Document AI = structured data extraction from documents**: If the question mentions extracting data from PDFs, invoices, receipts, or scanned documents, think Document AI.
2. **Processor selection**: Know the difference between OCR (text extraction), Form Parser (key-value pairs), and Custom Extractor (domain-specific entities).
3. **Foundation model is recommended first** for custom extraction: Requires fewer training documents.
4. **Layout Parser for GenAI**: Creates context-aware chunks for RAG and LLM pipelines.
5. **HITL is deprecated**: Do not select HITL as a current solution. Recommend partner-built review workflows.
6. **Document AI Warehouse is deprecated**: Do not select it. Use Knowledge Catalog or GCS + BigQuery.
7. **Batch vs Online**: Online for real-time, single-document processing. Batch for high-volume, asynchronous.
8. **Page limits**: 15 pages online (30 with imageless mode for digital PDFs). Much higher for batch.
9. **Uptraining**: Improve pre-trained parsers with your own labeled data rather than starting from scratch.
10. **Integration pattern**: Document AI -> Cloud Functions/Workflows -> BigQuery is a common pipeline.

## References

- [Document AI Overview](https://docs.cloud.google.com/document-ai/docs/overview)
- [Document AI Documentation](https://docs.cloud.google.com/document-ai/docs)
- [Full Processor and Detail List](https://docs.cloud.google.com/document-ai/docs/processors-list)
- [Extracting Data Overview](https://docs.cloud.google.com/document-ai/docs/extracting-overview)
- [Custom Extractor](https://docs.cloud.google.com/document-ai/docs/ce-mechanisms)
- [Layout Parser](https://docs.cloud.google.com/document-ai/docs/layout-parse-chunk)
- [Form Parser](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_form-parser)
- [Enterprise Document OCR](https://docs.cloud.google.com/document-ai/docs/processors-list#processor_doc-ocr)
- [Quotas and Limits](https://docs.cloud.google.com/document-ai/limits)
- [Pricing](https://docs.cloud.google.com/document-ai/pricing)
- [Deprecations](https://docs.cloud.google.com/document-ai/docs/deprecation)
- [HITL Overview (Deprecated)](https://docs.cloud.google.com/document-ai/docs/hitl)
- [Supported File Types](https://docs.cloud.google.com/document-ai/docs/file-types)
- [Supported Languages](https://docs.cloud.google.com/document-ai/docs/languages)
