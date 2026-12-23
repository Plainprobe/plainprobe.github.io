Source: https://plainprobe.github.io/use-cases/batch-convert-urls-to-markdown/

Updated 23 December 2026

# Batch Convert URLs, PDFs and Office Files to Markdown

Your list of sources mixes HTML pages, PDF papers and Office files, and a few links are dead. You want one call that returns clean text for all of them, tells you which ones failed, and does not stop at the first error.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=batch-convert-urls-to-markdown) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Paste the URLs in **Page URLs** (one per line, any mix of formats).
2. Each URL comes back as its own row: `extraction` says how it was read (main content, pdf, pptx, docx, xlsx, feed).
3. Rows with `status: "failed"` carry the reason and are not charged; the other URLs are still converted.
4. Sum `tokenEstimate` to size your prompt or your embedding job before sending anything to a model.

The exact input used for the example below:

```
{
  "urls": [
    "https://en.wikipedia.org/wiki/Markdown",
    "https://arxiv.org/pdf/1706.03762",
    "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/table_test.pptx",
    "https://example.com/this-page-does-not-exist-404"
  ]
}
```

## Real result

Run `RlaCg0VyeeySLKDu8` on 2026-12-14: status SUCCEEDED, 4 item(s), 20.4 s of run time. Output shortened for reading (long text cut with “…”).

3 of 4 URLs converted in one run: a Wikipedia article (3,247 words), a 15-page PDF paper (5,966 words) and a PowerPoint deck. The dead link came back as its own failed row, free, without stopping the batch.

```
[
  {
    "url": "https://en.wikipedia.org/wiki/Markdown",
    "status": "ok",
    "error": null,
    "contentType": "text/html; charset=UTF-8",
    "title": "Markdown - Wikipedia",
    "extraction": "main",
    "wordCount": 3247,
    "tokenEstimate": 11342,
    "tookMs": 455,
    "markdown": "# Markdown - Wikipedia\n\nFrom Wikipedia, the free encyclopedia\n\n| Markdown |\n| --- |\n|  |\n| [Filename extensions](https://en.wikipedia.org/wiki/Filename_extension) | `.md`, `.markdown`[\\[1\\]](https://en.wikipedia.org/wiki/Markdown#cite_note-df-2022-1)…"
  },
  {
    "url": "https://arxiv.org/pdf/1706.03762",
    "status": "ok",
    "error": null,
    "contentType": "application/pdf",
    "title": "Attention Is All You Need",
    "extraction": "pdf",
    "wordCount": 5966,
    "tokenEstimate": 9915,
    "tookMs": 814,
    "markdown": "Provided proper attribution is provided, Google hereby grants permission to reproduce the tables and figures in this paper solely for use in journalistic or scholarly works. Attention Is All You Need Ashish Vaswani∗ Google Brain avaswani@google.com N…"
  },
  {
    "url": "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/table_test.pptx",
    "status": "ok",
    "error": null,
    "contentType": "application/octet-stream",
    "title": "PowerPoint Presentation",
    "extraction": "pptx",
    "wordCount": 4,
    "tokenEstimate": 31,
    "tookMs": 139,
    "markdown": "# PowerPoint Presentation\n\n## Slide 1\n\n|  |  |  |\n| --- | --- | --- |\n|  |  |  |\n|  |  |  |\n|  |  |  |\n|  |  |  |\n|  |  |  |"
  },
  {
    "url": "https://example.com/this-page-does-not-exist-404",
    "status": "failed",
    "error": {
      "code": "NOT_FOUND",
      "message": "Page not found (HTTP 404).",
      "retryable": false
    },
    "contentType": "text/html; charset=utf-8",
    "title": null,
    "extraction": null,
    "wordCount": 0,
    "tokenEstimate": 0,
    "tookMs": 142,
    "markdown": null
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=batch-convert-urls-to-markdown)

## Frequently asked questions

**How many URLs per run?**

Up to 1,000 URLs per run, fetched in parallel with retries. For bigger lists, split them into several runs.

**Are failed URLs charged?**

No. Only URLs converted with content are charged: $0.001 each, the first 100 free (launch offer until 31 January 2027).

**Can an AI agent call it?**

Yes, through the Apify MCP server (tool plainprobe/url-to-markdown) or the Apify API; the output schema is stable and documented.

**Is there a free way?**

For a few pages, curl plus a local HTML-to-Markdown library works. Use the Actor when formats are mixed, lists are long, or some sites block cloud IPs.

## Related guides and tools

- [Convert PowerPoint and Excel Files to Markdown for an LLM](https://plainprobe.github.io/use-cases/powerpoint-and-excel-to-markdown-for-llms/)
- [Convert an RSS or Atom Feed to Markdown for an LLM](https://plainprobe.github.io/use-cases/rss-feed-to-markdown-for-llms/)
- [Turn Web Pages Into Clean Markdown for an LLM (Real Run)](https://plainprobe.github.io/guides/turn-web-pages-into-markdown-for-an-llm/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
