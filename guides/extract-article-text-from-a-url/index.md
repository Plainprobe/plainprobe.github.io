Source: https://plainprobe.github.io/guides/extract-article-text-from-a-url/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Extract the Article Text From a URL, Without Menus or Ads

[Try URL to Markdown on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

To extract the article from a URL, download the page, keep only its main content (the article element or the densest block of text), drop navigation, footers, sidebars and cookie banners, and read the title, author and publication date from the page's metadata. Return plain text for simple processing or Markdown to keep headings and links for an LLM; for many URLs, use a bulk tool that reports each failure separately.

## 1. Find the main content

Well-built pages wrap the story in `<article>` or `<main>`. When they do not, readability-style algorithms score each block by its amount of text and links and keep the densest one. Then remove what is left of share buttons, related-article lists, newsletter boxes and consent banners.

## 2. Read the metadata, do not guess it

The title, author, publication date and language are usually published as metadata: Open Graph tags, a JSON-LD `Article` block, `meta name=author` and `article:published_time`. Use them when present and return an empty value when not: an invented date is worse than none.

## 3. Plain text or Markdown

Plain text is enough to count words, detect language or classify. For an LLM or a knowledge base, prefer Markdown: it keeps headings, lists, links, tables and code blocks for a fraction of the tokens of HTML. See [how to turn web pages into Markdown for an LLM](https://plainprobe.github.io/guides/turn-web-pages-into-markdown-for-an-llm/).

## 4. Many URLs in one run

[Plainprobe URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) takes 1 to 1,000 URLs and, with `contentMode: main` (the default), returns the main content only, with `title`, `author`, `publishedAt`, `language`, `wordCount` and a token estimate, and `null` when a page does not publish a field. Add `"formats": ["markdown", "text"]` to get plain text as well. Each URL gets its own `status`, so a broken link does not stop the batch; PDF, DOCX and PPTX links are converted in the same run. Price on the Apify Store: $0.001 per page with readable content.

```
{"urls": ["https://www.python.org/about/"],
 "contentMode": "main", "formats": ["markdown", "text"]}
```

## 5. Paywalls and JavaScript pages

- **JavaScript**: if the downloaded HTML has almost no text, render the page in a headless browser first, only for those pages.
- **Paywalls and logins**: content behind them is not public; a fair tool returns what is visible and does not bypass the wall.

## Use article text lawfully

- Articles belong to their publishers: summarising, analysing and quoting is common, republishing them in full usually is not.
- Respect robots.txt and the site's terms.

## Frequently asked questions

**How do I get only the article text from a web page?**

Find the main or article element, or score the page's blocks by text density (the readability approach), then drop navigation, footers, sidebars, share buttons and cookie banners before saving the text.

**Can I get the title, author and publication date too?**

Usually yes: read them from the page's metadata (Open Graph, JSON-LD Article, meta author and article:published_time). When a site publishes none, the honest answer is an empty value, not a guess.

**Plain text or Markdown?**

Plain text is enough for counting words or simple NLP. Markdown keeps headings, lists, links and tables, which helps an LLM understand the structure and lets you split long articles at headings.

**Can I extract articles from many URLs at once?**

Yes. Send the list to a bulk tool that returns one record per URL with a status, so a paywalled or broken link is reported without stopping the batch.

## Related tool

- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing with paid tools? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
