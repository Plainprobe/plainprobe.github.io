Source: https://plainprobe.github.io/guides/convert-a-whole-website-to-markdown/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Convert a Whole Website or Docs Site to Markdown for RAG

[Try Sitemap URL Extractor on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=site)

To convert a whole website to Markdown, first list its pages from the XML sitemap (found in robots.txt or at /sitemap.xml), keep only the sections you need with a path filter, then fetch each page, keep its main content and convert it to Markdown. For RAG, split each page at headings and store the URL with every chunk; to stay current, re-convert only pages whose lastmod or content hash changed.

## 1. List the pages from the sitemap

Most sites publish an XML sitemap, declared in `robots.txt` or served at `/sitemap.xml`, `/sitemap_index.xml` or `/wp-sitemap.xml`. It lists the pages the owner wants indexed, often with a `lastmod` date. Large sites split it into an index of several sitemaps, sometimes gzipped. See [how to find all pages of a website](https://plainprobe.github.io/guides/find-all-pages-of-a-website/) for the details.

## 2. Keep only the sections you need

A docs site often mixes guides, API reference, blog posts, release notes and translations. Filter the URL list before converting anything: a path pattern such as `/docs/`, an exclusion for `/blog/` or other languages, and a maximum path depth. Count the URLs per section first, so you know the size and cost of the job before you start.

## 3. Convert the main content of each page

Fetch each page, keep the `main` or `article` content without menus, footers and cookie banners, and convert it to Markdown that keeps headings, lists, tables, links and code blocks. Render JavaScript only for pages that come back nearly empty. Step by step, with a real run, in [how to turn web pages into clean Markdown for an LLM](https://plainprobe.github.io/guides/turn-web-pages-into-markdown-for-an-llm/).

## 4. Two Actors, one pipeline

[Plainprobe Sitemap URL Extractor](https://plainprobe.github.io/tools/sitemap-url-extractor/) takes a domain, discovers its sitemaps and returns the URLs with their `lastmod`, with `include`, `exclude`, `maxPathDepth` and `since` filters; `countOnly` gives the size of each section for free. Then pass the URLs (up to 1,000 per run) to [Plainprobe URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) with `contentMode: main` and, for RAG, `chunkTokens` (for example 500) to get chunks with their heading path.

```
// 1. Sitemap URL Extractor
{"sites": ["docs.example.com"], "include": "/docs/", "maxUrlsPerSite": 1000}

// 2. URL to Markdown
{"urls": ["https://docs.example.com/docs/intro", "..."],
 "contentMode": "main", "chunkTokens": 500}
```

Prices on the Apify Store: $0.10 per 1,000 URLs listed (the first 5,000 free until 31 January 2027) and $0.001 per page converted with readable content. A 1,000-page docs site therefore costs about $1 to convert.

## 5. Keep the copy up to date

Schedule the sitemap step with `since` (for example `7 days`) or its `monitor` mode to get only new or updated pages. When converting, pass the previous `contentHash` values in `knownHashes`: unchanged pages come back as `unchanged` and are not charged.

## Use website content lawfully

- Only public pages are read; nothing behind a login or paywall, and robots.txt is respected.
- Content belongs to its publisher: an internal knowledge base is usually fine, republishing a whole site is not. Check the site's terms and licence.

## Frequently asked questions

**How do I convert an entire website to Markdown?**

List the site's pages first (its XML sitemap is the fastest and politest source), filter the list to the sections you need, then convert each page's main content to Markdown and keep the URL next to each file.

**Is a sitemap better than crawling links?**

For most sites, yes: the sitemap already lists the pages the owner wants indexed, with their last-modified dates, so you fetch nothing twice and avoid menus, tags and search pages. Crawl links only when a site has no sitemap.

**How do I keep a Markdown copy of a docs site up to date?**

Store a hash of each page's Markdown. On the next run, list only pages whose lastmod is newer, convert them, and skip any page whose hash did not change.

**How do I turn a whole website into a knowledge base for RAG?**

Convert only the main content of each page, split the Markdown at headings into chunks of a few hundred tokens, and keep the page URL and heading path with every chunk so answers can cite their source.

## Related tool

- [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
