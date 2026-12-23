Source: https://plainprobe.github.io/tools/sitemap-url-extractor/

Updated 23 December 2026

# Sitemap URL Extractor: All URLs, lastmod, hreflang

[Try it on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/sitemap-url-extractor/#for-ai-agents)

Plainprobe Sitemap URL Extractor is a pay-per-URL tool on the Apify platform that finds a website's XML sitemaps (from robots.txt, then the standard paths), follows sitemap indexes and gzip files, and returns one JSON row per URL with its last modification date in ISO 8601, change frequency, priority, images and hreflang alternates. It can keep only URLs changed since a date or matching a pattern, and in monitor mode returns only new and updated URLs and lists removed ones. It costs $0.0001 per URL returned; sites without a sitemap give a free, explicit error row. It reads sitemaps only and never crawls pages.

**Switching from apify/sitemap-extractor or boxbox10/sitemap-extractor?** Keep your input and your automation: startUrls, urls and maxUrls are understood, and the dataset then holds URL rows only with url, lastmod and sourceSite. Only the Actor ID changes in n8n, Make or your code.  ![Real example output of Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/assets/hero/sitemap-url-extractor-hero.webp)

## What does Sitemap URL Extractor return?

Sitemap URL Extractor returns one JSON item per URL, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Finds the sitemaps | robots.txt Sitemap lines, then /sitemap.xml and other standard paths, nested indexes and .gz files |
| --- | --- |
| Clean rows | lastmod in ISO 8601 UTC, changefreq, priority, images, hreflang, source sitemap; null when absent |
| Filters | since a date (old child sitemaps are skipped), include and exclude patterns, URL cap per site |
| Monitoring | Only new and updated URLs on each run, removed URLs listed in the site row |
| Only sitemap URLs | HTML pages that end in .xml are not mistaken for sitemaps, so no crawl noise is mixed in |
| Typed errors | NO_SITEMAP_FOUND, SITEMAP_INVALID, SITE_TIME_LIMIT: free rows, partial results kept |

## How does it perform against the most used alternatives?

Measured on 5 public sites, 1 December 2026. Sitemap URLs found: Plainprobe 1,191 / 1,191, apify/sitemap-extractor 1,191 / 1,191; Non-sitemap URLs mixed in: Plainprobe 0, apify/sitemap-extractor 5,865.

Benchmark: 5 public sites, 1 December 2026

|  | Plainprobe | apify/sitemap-extractor |
| --- | --- | --- |
| Sitemap URLs found | 1,191 / 1,191 | 1,191 / 1,191 |
| Non-sitemap URLs mixed in | 0 | 5,865 |
| Sites with no sitemap | Explicit error row, free | Empty, no error |
| Fields per URL | lastmod, changefreq, priority, images, hreflang | URL only |
| Time | 2.9 s | 24 s (stopped at cap) |

Same 5 sites (python.org, ovh.com, djangoproject.com, rust-lang.org, debian.org), default settings, run on Apify the same day. The other tool was stopped at a $0.25 cap. Sitemap counts were checked by hand with curl.

Where the other tool does more: it also follows links found in HTML pages, which helps if you want a crawl rather than a sitemap inventory. On ovh.com, pages ending in .xml are HTML pages, and parsing them as sitemaps produced 5,865 extra URLs.

Public reliability of those alternatives (Apify API, runs that failed, timed out or were aborted over the last 30 days, 4 December 2026): apify/sitemap-extractor 22.6 % of 235 runs, boxbox10/sitemap-extractor 2.6 % of 1,251 runs.

## Which option should you choose?

The most used alternatives on the Apify Store are apify/sitemap-extractor (56 users in the last 30 days) and boxbox10/sitemap-extractor (27). Pick apify/sitemap-extractor for a crawl that also follows HTML links; boxbox10/sitemap-extractor for sitemap URLs with no per-result fee; Plainprobe for clean sitemap inventories for SEO and crawl seeding.

| Option | Price, Apify free plan | Users, last 30 days | Best for |
| --- | --- | --- | --- |
| [plainprobe/sitemap-url-extractor](https://apify.com/plainprobe/sitemap-url-extractor) (ours) | $0.1 per 1,000 (url extracted) | 0 | Clean sitemap inventories for SEO and crawl seeding |
| [apify/sitemap-extractor](https://apify.com/apify/sitemap-extractor) | $0.5 per 1,000 (result) | 56 | A crawl that also follows HTML links |
| [boxbox10/sitemap-extractor](https://apify.com/boxbox10/sitemap-extractor) | No per-result fee (compute only) | 27 | Sitemap URLs with no per-result fee |

Strengths, weaknesses and success rates of each option: [full comparison](https://plainprobe.github.io/compare/#sitemap-url-extractor).

## When should you use it, and when not?

Use it for building a crawl list or page inventory without crawling and similar jobs; do not use it for sites without an XML sitemap (use a crawler).

- Building a crawl list or page inventory without crawling
- Getting the pages published or updated since a date
- Watching a site for new, updated or removed pages
- Checking hreflang coverage across languages

### When not to use it

- Sites without an XML sitemap (use a crawler)
- Page content, titles or status codes
- Pages that are linked but not listed in a sitemap

## How much does it cost?

$0.0001 per URL (one URL returned in the dataset), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `url_extracted` | One URL returned in the dataset | **$0.0001** |
| `Actor start` | Once per run, per GB | **$0.00005** |

Site summaries, failed sites and filtered-out URLs are free. 10,000 URLs cost $1. The default input returns 10,000 URLs in about 3 seconds.

**Compared with the most used alternatives** (public Store prices, 4 December 2026): apify/sitemap-extractor $0.50 per 1,000 URLs; boxbox10/sitemap-extractor is free but you pay its compute.

**Launch offer:** your first 5,000 URLs are free on every Apify account until 31 January 2027.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "sites": [
    "www.ovh.com"
  ],
  "maxUrlsPerSite": 100
}
```

### Output (one item per result, shortened)

```
{
  "type": "url",
  "site": "https://www.ovh.com",
  "url": "https://www.ovh.com/sg/solutions/load-balancer/infrastructure-hybride.xml",
  "lastmod": "2021-12-20T00:00:00.000Z",
  "changefreq": "monthly",
  "priority": 1,
  "images": 0,
  "alternates": [],
  "sitemap": "https://www.ovh.com/sg/sitemap-sg.xml",
  "change": null,
  "checkedAt": "2026-12-01T12:42:11.226Z"
}
```

## How do I call it from code, an AI agent or n8n?

Call the Apify API with your token, connect an MCP client to the Apify MCP server, or import the ready n8n workflow.

**API** (returns the results directly):

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~sitemap-url-extractor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"sites": ["www.ovh.com"], "maxUrlsPerSite": 100}'
```

**AI agents (MCP)**: connect any MCP client (Claude, Cursor, VS Code and others) to the Apify MCP server with this tool enabled: `https://mcp.apify.com?tools=plainprobe/sitemap-url-extractor`. See [For AI agents](https://plainprobe.github.io/for-ai-agents/).

**No-code**: [ready-to-import n8n workflow](https://plainprobe.github.io/templates/n8n/sitemap-url-extractor.json), and Make or Zapier through their Apify integrations (Run Actor, then Get dataset items): [setup in 3 steps](https://plainprobe.github.io/integrations/).

**Code and agents**: LangChain `ApifyActorsTool`, CrewAI or plain Python with `apify-client`: [tested examples](https://plainprobe.github.io/integrations/langchain/). LlamaIndex RAG: [tested loader code](https://plainprobe.github.io/integrations/llamaindex/).

## What do people often ask?

**Does it crawl the site?**

No. It reads only the sitemaps the site publishes, so it is fast and cheap, and returns exactly what the site declares.

**What if a site has no sitemap?**

You get one free row with NO_SITEMAP_FOUND and the paths that were tried.

**How do I get only new pages?**

Use since with a date, or turn on monitor mode and schedule the run: each run returns only new and updated URLs.

**Are compressed sitemaps supported?**

Yes, .xml.gz files are decompressed, up to 50 MB each.

Guide: [Convert a Whole Website or Docs Site to Markdown for RAG](https://plainprobe.github.io/guides/convert-a-whole-website-to-markdown/)

Guide: [Find All Pages of a Website: Sitemap, robots.txt, Bulk](https://plainprobe.github.io/guides/find-all-pages-of-a-website/)

Guide: [How to Find the New Pages a Website Published (Since a Date)](https://plainprobe.github.io/guides/find-new-pages-a-website-published/)

Guide: [Monitor News by Topic From Google News Sitemaps](https://plainprobe.github.io/guides/monitor-news-by-topic-from-news-sitemaps/)

Guide: [Monitor a Website for Changes: Screenshots, Text Diffs](https://plainprobe.github.io/guides/monitor-website-changes/)

Guide: [Find Broken Links on a Website, and Which Errors Matter](https://plainprobe.github.io/guides/find-broken-links-on-a-website/)

Guide: [How to Check HTTP Status Codes and Redirects in Bulk](https://plainprobe.github.io/guides/check-http-status-and-redirects-in-bulk/)

[Try it on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [Convert a Sitemap.xml to CSV (All URLs with lastmod)](https://plainprobe.github.io/use-cases/sitemap-xml-to-csv/)
- [Extract All URLs from a Sitemap Index, Nested or Image](https://plainprobe.github.io/use-cases/extract-urls-from-a-sitemap-index/)
- [Find the Recently Updated Pages of Any Website](https://plainprobe.github.io/use-cases/find-recently-updated-pages-of-a-website/)
- [List All Blog Posts of a Website (from Its Sitemap)](https://plainprobe.github.io/use-cases/list-all-blog-posts-of-a-website/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
