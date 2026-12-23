Source: https://plainprobe.github.io/guides/pdf-to-markdown-for-llm/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Convert PDF to Markdown for LLMs and RAG (2026 Guide)

[Try URL to Markdown on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

To feed a PDF to an LLM or a RAG index, convert it to Markdown rather than plain text: headings, lists and tables survive, and the result is easy to split into chunks. Simple text extractors are fast but flatten tables and mix up two-column layouts; layout-aware converters keep tables as Markdown or JSON, read columns in order and run OCR on scanned pages. For a few files a local library is enough; for many public documents from URLs, a ready-made converter that returns JSON per document saves the plumbing.

## Why Markdown and not plain text

An LLM reads tokens, not pages. Plain text loses the signals that tell the model what is a title, a list or a table, and a flattened table becomes a puzzle of numbers. Markdown keeps that structure for very few extra tokens: `#` for headings, `|` for table cells. It also gives natural split points for RAG chunks.

## The four hard parts of a PDF

- **Tables**: a PDF only stores text at positions; the columns have to be rebuilt from ruling lines or alignment.
- **Reading order**: on two-column papers, naive extraction reads across both columns line by line.
- **Noise**: hyphenated line ends, page headers and footers, rotated margin stamps.
- **Scans**: pages that are only images need OCR, which is slower and less exact.

## Option 1: a local library

For a few files on your own machine, open-source libraries do the job. A minimal example with pymupdf4llm:

```
import pymupdf4llm
md = pymupdf4llm.to_markdown("paper.pdf")
open("paper.md", "w").write(md)
```

Other options include Docling, Marker and pdfplumber (good for tables). Check the licence of each library before using it in a commercial product, and plan for OCR separately if you have scans.

## Option 2: a converter on Apify

When documents come as public URLs, in batches, or must be read by an AI agent, a hosted converter avoids installing anything. [Plainprobe URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) takes up to 1,000 URLs per run, detects PDF, DOCX and PPTX links and returns one JSON record per document with the Markdown (tables kept), title, author, date, language and a token estimate. Scanned PDFs get English OCR on the first 10 pages only; files over 20 MB, legacy .doc/.ppt and files behind a login are out of scope. The first 100 documents are free (launch offer until 31 January 2027), then $0.001 per document with content; failed and empty results are free.

A plain text extractor is the faster choice when you only need the words; a layout-aware converter is the one to use when tables and reading order matter. Spot-check a few tables against the original either way.

## Chunking for RAG

- Split on paragraph or heading boundaries, never in the middle of a sentence or table.
- Keep the heading path (for example *3 Methods > 3.2 Data*) and the page range with each chunk: retrieval is better and answers can cite their page.
- Keep tables whole when possible, or repeat the header row in each piece.
- Start around a few hundred words per chunk and tune on your own questions.

## Checklist before you index

- Spot-check one converted table against the original PDF.
- Look at the word count: a near-empty result often means a scanned PDF without OCR.
- Check the OCR confidence on scanned pages.
- Record the source URL and conversion date with each document.

## Frequently asked questions

**Why convert PDF to Markdown before sending it to an LLM?**

Markdown keeps headings, lists and tables with very few extra tokens, so the model sees the structure of the document instead of a flat stream of lines; it is also easy to split into chunks for RAG.

**How do I keep tables from a PDF?**

Use a converter that detects tables and outputs them as Markdown tables or JSON records. Plain text extractors flatten tables into lines of words and lose the columns.

**How do I handle scanned PDFs?**

Scanned pages contain images, not text. They need OCR (for example Tesseract); check the OCR confidence and expect lower quality on poor scans and handwriting.

**What chunk size should I use for RAG?**

A common starting point is a few hundred words per chunk, split on paragraph or heading boundaries, keeping the heading path and page numbers with each chunk so answers can cite their source.

## Related tool

- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing with paid tools? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
