Source: https://plainprobe.github.io/use-cases/rss-feed-to-markdown-for-llms/

Updated 23 December 2026

# Convert an RSS or Atom Feed to Markdown for an LLM

You want a model to summarise or watch a blog, a changelog or a news feed, but feed XML is noisy (CDATA, HTML inside tags, namespaces) and wastes tokens.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=rss-feed-to-markdown-for-llms) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Put the feed URL (RSS 2.0 or Atom) in **Page URLs**; mix it with web pages or PDFs if you like.
2. The feed title becomes the `# heading`; each post becomes a `## [title](link)` section with its ISO 8601 date and author.
3. Read `tokenEstimate` to check the size, then send `markdown` to your model with your summary prompt.
4. Schedule the run on Apify to get the feed again every day.

The exact input used for the example below:

```
{
  "urls": [
    "https://blog.python.org/feeds/posts/default?alt=rss"
  ]
}
```

## Real result

Run `7TWLTeeslg51ealhl` on 2026-12-14: status SUCCEEDED, 1 item(s), 1.8 s of run time. Output shortened for reading (long text cut with “…”).

The feed “Python Insider” came back in 45 ms as 1,192 words (about 3,186 tokens), one linked section per post with its date and author.

```
[
  {
    "url": "https://blog.python.org/feeds/posts/default?alt=rss",
    "status": "ok",
    "title": "Python Insider",
    "wordCount": 1192,
    "tokenEstimate": 3186,
    "extraction": "feed",
    "tookMs": 45,
    "markdown": "# Python Insider\n\nThe official blog of the Python core development team.\n\nWebsite: https://blog.python.org/\n\n## [Python 3.15.3 and 3.14.11 are out](https://blog.python.org/2026/12/python-3153-31411/)\n\n*2026-12-08T00:00:00.000Z · Hugo van Kemenade*\n\nGet yer bug fixes\n\n## [XTM Transifex sponsors Python’s documentation translations](https://blog.python.org/2026/11/transifex-sponsors-python-docs/)\n\n*2026-11-16T00:00:00.000Z · Stan Ulbrych*\n\nXTM Transifex is supporting Python’s documentation translat…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=rss-feed-to-markdown-for-llms)

## Frequently asked questions

**Does it fetch the full article of each post?**

No. It converts what the feed contains (title, link, date, author, summary or content). To get full articles, send the post links to the same Actor as URLs.

**Which feed formats?**

RSS 2.0 and Atom, gzipped or not. The format is detected from the content, not the file extension.

**What does it cost?**

$0.001 per URL converted with content; the first 100 are free (launch offer until 31 January 2027). Failed, blocked and empty URLs are free.

**Is there a free way?**

Yes: feedparser in Python. Use the Actor when you also convert web pages, PDFs or Office files in the same call, or from an AI agent through the Apify MCP server.

## Related guides and tools

- [Convert a Web Page to Markdown for ChatGPT or Claude](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-chatgpt/)
- [Convert PowerPoint and Excel Files to Markdown for an LLM](https://plainprobe.github.io/use-cases/powerpoint-and-excel-to-markdown-for-llms/)
- [Turn Web Pages Into Clean Markdown for an LLM (Real Run)](https://plainprobe.github.io/guides/turn-web-pages-into-markdown-for-an-llm/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
