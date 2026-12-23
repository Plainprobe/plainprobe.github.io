Source: https://plainprobe.github.io/tools/url-to-markdown/

Updated 23 December 2026

# URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG

[Try it on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/url-to-markdown/#for-ai-agents)

Plainprobe URL to Markdown is a pay-per-result tool on the Apify platform that turns a list of URLs (web pages, PDF, Word, PowerPoint, Excel) into clean Markdown (or plain text or HTML) for LLM prompts, RAG pipelines and AI agents. It keeps the main content and drops navigation, footers and cookie banners, renders JavaScript pages with a browser only when needed, and returns one JSON row per URL with the title, author, publication date, language, word count and a token estimate. It costs $0.001 per page with readable content; failed, blocked or empty pages are free, and robots.txt is respected.

## How do I connect it to my agent, my code or n8n?

Pick one of the four ways below. Each needs an Apify account and its API token, found in the [Apify Console](https://console.apify.com/settings/integrations). The Python, HTTP and n8n examples were run on 23 December 2026.

[MCP](https://plainprobe.github.io/tools/url-to-markdown/#mcp) · [Python](https://plainprobe.github.io/tools/url-to-markdown/#python) · [HTTP](https://plainprobe.github.io/tools/url-to-markdown/#http) · [n8n](https://plainprobe.github.io/tools/url-to-markdown/#n8n)

### MCP: Claude, Grok Build (formerly Cursor), VS Code and other clients

In Claude, open Settings, Connectors, Add custom connector, paste this URL and sign in with Apify:

```
https://mcp.apify.com?tools=plainprobe/url-to-markdown
```

In Grok Build (formerly Cursor), put this in `.cursor/mcp.json`:

```
{
  "mcpServers": {
    "url-to-markdown": {
      "url": "https://mcp.apify.com?tools=plainprobe/url-to-markdown",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Then ask, for example: “Read https://www.python.org/about/ and summarize it in five lines.” VS Code setup and a URL that also reads YouTube transcripts: [For AI agents](https://plainprobe.github.io/for-ai-agents/).

### Python

```
# pip install apify-client
import os
from pathlib import Path
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("plainprobe/url-to-markdown").call(run_input={
    "urls": ["https://www.python.org/about/", "https://en.wikipedia.org/wiki/Large_language_model"],
})
# apify-client 3 returns an object, earlier versions a dict
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for i, page in enumerate(client.dataset(dataset_id).iterate_items(), 1):
    if page["status"] != "ok":
        print(page["url"], page["status"])
        continue
    Path(f"page-{i}.md").write_text(page["markdown"], encoding="utf-8")
    print(f"page-{i}.md", page["title"], page["wordCount"], "words,", page["tokenEstimate"], "tokens")
```

It saves one Markdown file per page and prints its title, word count and estimated tokens, so you know the size before sending it to a model. A page that fails keeps its row, with the reason in `status`, and is not charged.

```
page-1.md Welcome to Python.org 345 words, 1055 tokens
page-2.md Large language model - Wikipedia 16343 words, 48534 tokens
```

Agent frameworks, with tested code: [LangChain](https://plainprobe.github.io/integrations/langchain/), [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/), [CrewAI](https://plainprobe.github.io/integrations/crewai/), [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/), [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/), [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) (TypeScript).

### HTTP, from any language

One request, and the Markdown comes back in the response:

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~url-to-markdown/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls": ["https://www.python.org/about/", "https://en.wikipedia.org/wiki/Large_language_model"], "contentMode": "main", "formats": ["markdown"], "renderJs": "auto"}'
```

For hundreds of pages, start an asynchronous run instead and read the dataset when it finishes: a synchronous request is cut after 5 minutes.

### n8n

[Download the workflow](https://plainprobe.github.io/templates/n8n/url-to-markdown.json), use Import from File in n8n, then create a Header Auth credential (name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`) and select it in the HTTP Request node. Each page becomes one n8n item. Make and Zapier: [setup in 3 steps](https://plainprobe.github.io/integrations/).

[Try it on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

## What does URL to Markdown return?

URL to Markdown returns one JSON item per page, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Main content only | navigation, footers and banners removed; contentMode full keeps the whole page |
| --- | --- |
| PDF, DOCX and PPTX | document links are detected and converted to Markdown; tables in PDF files come back as Markdown tables, complex ones should be checked |
| JavaScript when needed | renderJs auto uses a browser only for pages that need one |
| Metadata | title, author, publishedAt, language, wordCount, tokenEstimate |
| Three formats | markdown, text or html, with an optional character cap per page |
| Polite | robots.txt respected, no captcha or bot-protection bypass |
| Typed errors | ROBOTS_DISALLOWED, ACCESS_DENIED, NOT_FOUND, TIMEOUT and more: free rows |

## How does it perform against the most used alternatives?

Measured on 30 public URLs, 4 December 2026. Pages with content: Plainprobe 25 / 30, apify/web-fetch 30 / 30, apify/rag-web-browser 25 / 30; Time for 30 URLs: Plainprobe 16 s, apify/web-fetch 136 s, apify/rag-web-browser 135 s.

Benchmark: 30 public URLs, 4 December 2026

|  | Plainprobe | apify/web-fetch | apify/rag-web-browser |
| --- | --- | --- | --- |
| Pages with content | 25 / 30 | 30 / 30 | 25 / 30 |
| Time for 30 URLs | 16 s | 136 s | 135 s |
| Price per 1,000 pages | $1.00 (failures free) | $1.50 | $2.28 |

The same 30 URLs (articles, docs, product pages, JavaScript sites) run once on the Apify platform with each tool's default settings.

Where others do better: apify/web-fetch returned content for all 30 URLs. The 5 pages Plainprobe missed answered with a bot challenge, a 403 or a robots.txt refusal; Plainprobe reports them as free errors and does not bypass such protections.

## When should you use it, and when not?

Use it for feeding web pages into an LLM prompt or a RAG index and similar jobs; do not use it for crawling a whole website by following links (list its URLs with Sitemap URL Extractor first).

- Feeding web pages into an LLM prompt or a RAG index
- Giving an AI agent a reliable 'read this URL' tool
- Archiving articles as Markdown with their metadata

### When not to use it

- Crawling a whole website by following links (list its URLs with Sitemap URL Extractor first)
- Pages behind a login, a paywall or a captcha
- Legacy .doc, .ppt and .xls files, or files over 20 MB (scanned PDFs: English OCR on the first 10 pages only)

## How much does it cost?

$0.001 per page (one page with readable content), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `page` | One page with readable content | **$0.001** |

Launch offer: the first 100 pages are free on every Apify account until 31 January 2027. Failed, blocked and empty pages are free. 1,000 pages cost $1.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "urls": [
    "https://www.python.org/about/",
    "https://en.wikipedia.org/wiki/Large_language_model"
  ],
  "contentMode": "main",
  "formats": [
    "markdown"
  ],
  "renderJs": "auto"
}
```

### Output (one item per result, shortened)

```
{
  "url": "https://www.python.org/about/",
  "status": "ok",
  "httpStatus": 200,
  "title": "About Python",
  "language": "en",
  "markdown": "# About Python ...",
  "wordCount": 412,
  "tokenEstimate": 560,
  "renderedWithBrowser": false,
  "truncated": false,
  "error": null
}
```

## What do people often ask?

**Why fewer words than the raw page?**

Navigation, footers and banners are removed so the text fits in fewer tokens. Set contentMode to full to keep everything.

**Does it handle JavaScript websites?**

Yes: with renderJs auto, pages that need a browser are rendered with one, the others are fetched directly.

**How many URLs per run?**

Up to 1,000. For a whole site, list its URLs with Sitemap URL Extractor first.

**Am I charged for failed pages?**

No: blocked, empty and failed pages are free and come back with a typed error code.

**Do http:// links and slow or flaky sites work?**

Yes. http:// URLs are fetched and followed to https:// when the site redirects. A timeout, HTTP 429 or 5xx is retried once after a short pause, and a host that still fails is tried once more through Apify Proxy (fetchedViaProxy: true). If it still fails you get a clear error code and are not charged.

## Related tools

- [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/): Need every URL of a site first? Sitemap URL Extractor lists them from robots.txt and sitemaps, ready to pass to URL to Markdown.

Guide: [Turn Web Pages Into Clean Markdown for an LLM (Real Run)](https://plainprobe.github.io/guides/turn-web-pages-into-markdown-for-an-llm/)

Guide: [How to Get a YouTube Transcript for AI and RAG](https://plainprobe.github.io/guides/get-youtube-transcript-for-ai/)

Guide: [Download All Transcripts of a YouTube Channel or Playlist](https://plainprobe.github.io/guides/download-all-transcripts-from-a-youtube-channel/)

Guide: [Convert a Whole Website or Docs Site to Markdown for RAG](https://plainprobe.github.io/guides/convert-a-whole-website-to-markdown/)

Guide: [Extract the Article Text From a URL, Without Menus or Ads](https://plainprobe.github.io/guides/extract-article-text-from-a-url/)

Guide: [How to Convert PDF to Markdown for LLMs and RAG (2026 Guide)](https://plainprobe.github.io/guides/pdf-to-markdown-for-llm/)

Guide: [How to Convert a URL to PDF (One Page or Thousands)](https://plainprobe.github.io/guides/convert-url-to-pdf/)

Guide: [How to Convert Word (DOCX) and PowerPoint to Markdown](https://plainprobe.github.io/guides/convert-docx-to-markdown/)

Guide: [How to Convert HTML and Web Pages to Markdown (for LLMs too)](https://plainprobe.github.io/guides/convert-html-to-markdown/)

Guide: [How to Extract Tables from a PDF (Measured on a Real Paper)](https://plainprobe.github.io/guides/extract-tables-from-pdf/)

Guide: [Extract Text from a PDF in n8n: Scans, Tables and URLs](https://plainprobe.github.io/guides/pdf-to-text-in-n8n/)

[Try it on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [PDF URL to Markdown Text in Python, in One API Call](https://plainprobe.github.io/use-cases/pdf-to-markdown-in-python/)
- [Convert PowerPoint and Excel Files to Markdown for an LLM](https://plainprobe.github.io/use-cases/powerpoint-and-excel-to-markdown-for-llms/)
- [Convert an RSS or Atom Feed to Markdown for an LLM](https://plainprobe.github.io/use-cases/rss-feed-to-markdown-for-llms/)
- [Batch Convert URLs, PDFs and Office Files to Markdown](https://plainprobe.github.io/use-cases/batch-convert-urls-to-markdown/)
- [Convert Word .docx Files to Markdown for RAG](https://plainprobe.github.io/use-cases/word-docx-to-markdown-for-rag/)
- [Convert a Web Page to Markdown for RAG (Main Content Only)](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-rag/)
- [Split a PDF into Chunks for a Vector Database](https://plainprobe.github.io/use-cases/pdf-chunks-for-a-vector-database/)
- [Convert a Web Page to Markdown for ChatGPT or Claude](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-chatgpt/)
- [Turn Documentation Pages into Markdown for an LLM or RAG](https://plainprobe.github.io/use-cases/documentation-pages-to-markdown-for-llms/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
