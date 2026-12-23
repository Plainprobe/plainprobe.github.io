Source: https://plainprobe.github.io/guides/turn-web-pages-into-markdown-for-an-llm/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Turn Web Pages Into Clean Markdown for an LLM (Real Run)

[Try URL to Markdown on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

To give a web page to an LLM, download it, keep only the main content (not menus, footers or cookie banners), convert that HTML to Markdown, and check the token count before you send it. Accept text/markdown first, because some docs sites serve the Markdown source directly. On 5 real pages on 7 December 2026, this took 18.7 seconds in one call and the results ranged from about 640 to 9,900 tokens per page.

## 1. Keep the main content, not the whole page

A full page carries navigation, footers, related links and consent banners that waste tokens and confuse retrieval. Look for the `main` or `article` element, or use a readability algorithm, and convert only that part. Keep the page title as the first heading so each chunk still says where it comes from.

## 2. Ask for Markdown first

Send `Accept: text/markdown, text/html;q=0.9`. Several documentation sites answer with their Markdown source. In our run, `react.dev/learn/thinking-in-react` returned Markdown with YAML front matter (`title: Thinking in React`) instead of HTML: nothing to convert, and the title comes from the front matter.

## 3. Follow redirects and keep the final URL

Cite the page you actually read. `gov.uk/vat-registration` redirects to `gov.uk/register-for-vat`, and the MDN 402 page moved under `/Reference/Status/402`. Store both the requested URL and the final URL, plus the canonical URL when the page declares one.

## 4. A real run on 5 pages (7 December 2026)

Input sent to [URL to Markdown on the Apify Store](https://apify.com/plainprobe/url-to-markdown):

```
{"urls": [
  "https://docs.python.org/3/tutorial/classes.html",
  "https://developer.mozilla.org/en-US/docs/Web/HTTP/Status/402",
  "https://en.wikipedia.org/wiki/Retrieval-augmented_generation",
  "https://react.dev/learn/thinking-in-react",
  "https://www.gov.uk/vat-registration"
],
 "contentMode": "main", "formats": ["markdown"]}
```

| Page | How it was read | Words | Tokens (est.) | Fetch time |
| --- | --- | --- | --- | --- |
| Python tutorial, Classes | main content | 5,245 | 9,870 | 0.44 s |
| Wikipedia, RAG | main content | 2,992 | 8,331 | 0.26 s |
| react.dev, Thinking in React | Markdown served as is | 3,011 | 5,756 | 0.58 s |
| GOV.UK, Register for VAT | main content, after redirect | 786 | 1,421 | 0.48 s |
| MDN, 402 Payment Required | main content, after redirect | 214 | 637 | 0.57 s |

All 5 came back with `status: "ok"`. The whole run took 18.7 seconds including start-up. At $0.001 per page with readable content, these 5 pages cost $0.005; a page that fails is a free row with an error code. One row of output, shortened:

```
{"url": "https://www.gov.uk/vat-registration",
 "finalUrl": "https://www.gov.uk/register-for-vat",
 "status": "ok", "httpStatus": 200,
 "title": "Register for VAT", "language": "en",
 "modifiedAt": "2024-10-10T16:19:32.000Z",
 "wordCount": 786, "tokenEstimate": 1421,
 "extraction": "main", "renderedWithBrowser": false,
 "markdown": "# Register for VAT\n\n...", "error": null}
```

The token estimate is what decides the next step: the Python chapter alone is close to 10,000 tokens and should be split into chunks; the MDN page fits whole in any prompt.

## 5. Doing it yourself or with a tool

For one page, `curl` plus pandoc or markdownify is enough (see [how to convert HTML to Markdown](https://plainprobe.github.io/guides/convert-html-to-markdown/)). For lists of URLs, or from an AI agent through the Apify MCP server, [Plainprobe URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) does the steps above in one call: main content, served Markdown, redirects, metadata, token estimate, and a browser only when a page needs it. The same call converts PDF, DOCX and PPTX links. To keep only the article of a news or blog page, see [how to extract the article text from a URL](https://plainprobe.github.io/guides/extract-article-text-from-a-url/). To convert every page of a site, see [how to convert a whole website to Markdown](https://plainprobe.github.io/guides/convert-a-whole-website-to-markdown/).

## 6. Split it for retrieval (RAG)

For a vector store, cut the Markdown at headings first, then at blank lines, never inside a code block, and keep the heading path with each piece so the retrieved chunk still says where it comes from. Since version 0.1.9 the Actor does this when you add `"chunkTokens": 300` (100 to 8,000) to the input, at the same price. Real run on 8 December 2026: `python.org/about/` (about 1,110 tokens) came back as 8 chunks of at most 300 tokens, the first ones tagged `[]` (text before the first heading), `["Getting Started"]` and `["Friendly & Easy to Learn"]`. Each chunk is `{index, headings, text, tokenEstimate}`, ready to embed.

## Limits to keep in mind

- Pages behind a login, a paywall or a captcha are not read; robots.txt is respected.
- Token counts are estimates; the exact number depends on the model's tokenizer.
- Content belongs to its publisher: check the site's terms before storing or reusing it.

## Frequently asked questions

**Why give an LLM Markdown instead of HTML?**

Markdown keeps headings, lists, links, code blocks and tables but drops tags, scripts and attributes, so the same content costs far fewer tokens and the model sees the structure of the page.

**How many tokens does a web page take once converted?**

It depends on the page, not on the HTML size. On 5 pages measured on 7 December 2026, the main content ranged from about 640 tokens (an MDN reference page) to about 9,900 tokens (a long Python tutorial chapter).

**What about pages that are built with JavaScript?**

Fetch the HTML first; if the main content is nearly empty and the page looks like an app, render it in a headless browser and convert the rendered HTML. Rendering is slower, so only do it when needed.

**How big should RAG chunks of a web page be?**

Start around 300 to 800 tokens, cut at headings and paragraphs rather than at a fixed character count, and store the heading path with each chunk. Smaller chunks give sharper matches; larger ones keep more context for the answer.

**Some sites already serve Markdown. Should I use it?**

Yes. Docs sites increasingly answer requests for text/markdown with the source file. Keep it as is and read the title from its front matter instead of converting HTML.

## Related tool

- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing with paid tools? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
