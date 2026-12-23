Source: https://plainprobe.github.io/guides/pdf-to-text-in-n8n/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Extract Text from a PDF in n8n: Scans, Tables and URLs

[Try URL to Markdown on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

To get the text of a PDF in n8n, use the built-in Extract From File node (Extract From PDF) when the file is already a binary in your workflow and has a text layer. For PDFs given by URL, scanned pages, tables or long documents for an AI model, call a document conversion Actor on Apify from an HTTP Request node: it returns Markdown, tables as JSON, OCR text and chunks ready for a vector store.

## 1. Simple case: the built-in node

Read Binary File, Google Drive or an HTTP Request node with response format File gives you the PDF as binary data; then **Extract From File**, operation *Extract From PDF*, returns its text. It is free and runs inside n8n. Its limits: no OCR (a scanned PDF returns an empty string), tables come out as loose lines, multi-column pages can be read across the columns, and headings are lost, which hurts chunking for RAG.

## 2. URLs, scans and tables: one HTTP Request node

Header Auth credential: `Authorization` = `Bearer YOUR_APIFY_TOKEN`. Node: POST `https://api.apify.com/v2/acts/plainprobe~url-to-markdown/run-sync-get-dataset-items`, body JSON:

```
{
  "urls": ["https://arxiv.org/pdf/1706.03762"],
  "chunkTokens": 800
}
```

One item per URL with `status`, `contentType`, `pageCount`, `wordCount`, `tokenEstimate`, `markdown`, `chunks` and a typed `error` when it fails. Tested on 11 December 2026: the 15-page paper above came back as 6,118 words of Markdown in under 30 seconds. DOCX, PPTX and ordinary web pages work in the same call. PDF tables come back as Markdown tables; check complex ones by hand, see [extract tables from a PDF](https://plainprobe.github.io/guides/extract-tables-from-pdf/).

## 3. Send the text to an AI model or a vector store

1. IF node on `status` equal to `ok`; route the others to a log or an alert with `error.code`.
2. Split Out node on `chunks` to get one item per chunk.
3. An embeddings node and your vector store (Pinecone, Qdrant, Supabase, Postgres pgvector), keeping `url` as metadata so answers can cite their source.

For a summary instead, pass `{{ $json.markdown }}` to an AI node; Markdown keeps headings and lists, which models read better than raw text.

## 4. Costs and limits

With URL to Markdown, the first 100 pages are free (launch offer until 31 January 2027), then $0.001 per document with content; failed, blocked and empty results are free, so 1,000 PDFs cost $1. Files behind a login, legacy .doc/.ppt, files over 20 MB and handwriting are out of scope. Background: [PDF to Markdown for LLMs](https://plainprobe.github.io/guides/pdf-to-markdown-for-llm/) and [extract tables from a PDF](https://plainprobe.github.io/guides/extract-tables-from-pdf/).

## Frequently asked questions

**How do I extract text from a PDF in n8n?**

For a PDF you already hold as a binary file, the built-in Extract From File node (operation Extract From PDF) returns its text. For PDFs given by URL, scans, tables or long documents, an HTTP Request node can POST the URLs to a document conversion Actor on Apify and get back Markdown, page count, tables as JSON and RAG chunks.

**Can n8n read scanned PDFs?**

Not with the built-in node: a scanned PDF has no text layer, so Extract From PDF returns an empty string. Plainprobe URL to Markdown runs English OCR on the first pages of a scan; for long or non-English scans, use a dedicated OCR service.

**How much does it cost?**

With Plainprobe URL to Markdown, the first 100 pages are free (launch offer until 31 January 2027), then $0.001 per document or page with content. Failed, blocked and empty results are free.

## Related tool

- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

## Setup reference

See also: [web pages and documents to Markdown in n8n](https://plainprobe.github.io/integrations/n8n/url-to-markdown/).

Comparing with paid tools? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
