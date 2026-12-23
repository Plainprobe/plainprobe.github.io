Source: https://plainprobe.github.io/use-cases/documentation-pages-to-markdown-for-llms/

Updated 23 December 2026

# Turn Documentation Pages into Markdown for an LLM or RAG

An assistant or a RAG index needs the text of documentation pages, page by page, with headings kept and site chrome removed, from several frameworks at once.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=documentation-pages-to-markdown-for-llms) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. List the documentation URLs in **Page URLs**, one per line.
2. Keep **Content** on `main` so headings and code blocks stay and menus go.
3. Run; each page is one dataset row with `markdown`, `wordCount` and `tokenEstimate`.
4. Load the rows into your vector store or prompt, keeping `url` and `fetchedAt` as the source and date.

The exact input used for the example below:

```
{
  "urls": [
    "https://docs.python.org/3/tutorial/venv.html",
    "https://docs.astro.build/en/getting-started/",
    "https://fastapi.tiangolo.com/tutorial/first-steps/"
  ],
  "contentMode": "main"
}
```

## Real result

Run `luF0POralJTPn2srE` on 2026-12-06: status SUCCEEDED, 3 item(s), 3.6 s of run time. Output shortened for reading (long text cut with “…”).

- **12. Virtual Environments and Packages** (https://docs.python.org/3/tutorial/venv.html): 1021 words, about 1974 tokens, fetched in 408 ms
- **Getting started** (https://docs.astro.build/en/getting-started/): 178 words, about 534 tokens, fetched in 230 ms
- **First Steps - FastAPI** (https://fastapi.tiangolo.com/tutorial/first-steps/): 1771 words, about 3867 tokens, fetched in 312 ms

```
[
  {
    "url": "https://docs.python.org/3/tutorial/venv.html",
    "status": "ok",
    "title": "12. Virtual Environments and Packages",
    "siteName": "Python documentation",
    "wordCount": 1021,
    "tokenEstimate": 1974,
    "tookMs": 408,
    "markdown": "# 12. Virtual Environments and Packages\n\n## 12.1. Introduction[¶](https://docs.python.org/3/tutorial/venv.html#introduction)\n\nPython applications will often use packages and modules that don’t come as…"
  },
  {
    "url": "https://docs.astro.build/en/getting-started/",
    "status": "ok",
    "title": "Getting started",
    "siteName": "Docs",
    "wordCount": 178,
    "tokenEstimate": 534,
    "tookMs": 230,
    "markdown": "# Getting started\n\n## Astro Docs\n\nGuides, resources, and API references to help you build with Astro.\n\n[Install Astro](https://docs.astro.build/en/install-and-setup/) [Learn about Astro’s features](ht…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=documentation-pages-to-markdown-for-llms)

## Frequently asked questions

**How many pages per run?**

A list of URLs of any length; pages are fetched in parallel (**Parallel pages**, 10 by default).

**Does it follow links to crawl the whole site?**

No, it converts the URLs you give. To list every page of a documentation site first, use Sitemap URL Extractor.

**Is a very long page cut?**

Only above **Max characters per page** (200,000 by default); the row then says `truncated: true`.

## Related guides and tools

- [Convert a Web Page to Markdown for ChatGPT or Claude](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-chatgpt/)
- [Extract All URLs from a Sitemap Index, Nested or Image](https://plainprobe.github.io/use-cases/extract-urls-from-a-sitemap-index/)
- [Convert a Web Page to Markdown for RAG (Main Content Only)](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-rag/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
