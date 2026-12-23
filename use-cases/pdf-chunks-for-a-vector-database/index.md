Source: https://plainprobe.github.io/use-cases/pdf-chunks-for-a-vector-database/

Updated 23 December 2026

# Split a PDF into Chunks for a Vector Database

A RAG pipeline needs passages of a steady size that keep the heading they belong to. Copying text out of a PDF gives neither.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=pdf-chunks-for-a-vector-database) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Put the PDF URLs in **Page URLs**.
2. Set **Chunk size for RAG (tokens)**, for example 350.
3. For each entry of `chunks`, embed `text` and store `headings`, `index` and the document `url` as metadata.
4. Keep `contentHash` and send it back in **Known content hashes (only changed pages)** next time, to skip unchanged documents.

The exact input used for the example below:

```
{
  "urls": [
    "https://arxiv.org/pdf/2005.11401"
  ],
  "chunkTokens": 350
}
```

## Real result

Run `EaLe7GUL727ByY2d0` on 2026-12-23: status SUCCEEDED, 1 item(s), 4.3 s of run time. Output shortened for reading (long text cut with “…”).

“Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks”: 19 pages, 9,809 words, 58 chunks.

```
[
  {
    "url": "https://arxiv.org/pdf/2005.11401",
    "title": "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks",
    "pageCount": 19,
    "wordCount": 9809,
    "chunks": [
      {
        "index": 0,
        "headings": [],
        "text": "Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks Patrick Lewis†‡, Ethan Perez?, Aleksandra Piktus†, Fabio Petroni†, Vladimir Karpukhin†, Naman G…",
        "tokenEstimate": 350
      },
      {
        "index": 1,
        "headings": [],
        "text": "RAG formulations, one which conditions on the same retrieved passages across the whole generated sequence, and another which can use different passages per toke…",
        "tokenEstimate": 350
      },
      "… 56 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=pdf-chunks-for-a-vector-database)

## Frequently asked questions

**Does each chunk carry its page number?**

No. A chunk has its index, headings, text and token estimate. The document has a page count.

**Are token counts exact?**

No, tokenEstimate is an estimate; your model's tokenizer may count differently.

**Price?**

$0.001 per page or document with readable content. This 19-page PDF counts as one.

## Related guides and tools

- [PDF URL to Markdown Text in Python, in One API Call](https://plainprobe.github.io/use-cases/pdf-to-markdown-in-python/)
- [Convert a Web Page to Markdown for RAG (Main Content Only)](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-rag/)
- [Extract Text from a PDF in n8n: Scans, Tables and URLs](https://plainprobe.github.io/guides/pdf-to-text-in-n8n/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
