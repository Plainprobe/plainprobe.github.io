Source: https://plainprobe.github.io/integrations/zapier/url-to-markdown/

Updated 23 December 2026

# Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free in Zapier

Run [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/) from Zapier for giving an AI step or a knowledge base the clean text of web pages, PDF and Office files. The tool runs on Apify as `plainprobe/url-to-markdown`, returns one JSON item per page and costs $0.001 per page; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/url-to-markdown)

## Steps

1. **Choose a trigger.** Start the Zap with Schedule by Zapier (every day or every week) or with a new row in Google Sheets that holds your input.
2. **Run the Actor.** Add the Apify app, action Run Actor. Connect your Apify account (Zapier opens Apify; click Allow Access), choose the Actor plainprobe/url-to-markdown and paste the input JSON below.
3. **Get the results.** Add the Apify search Fetch dataset items with the dataset ID of that run, so the next steps receive the result fields.
4. **Send results to Notion.** Add a Filter by Zapier step (status equals ok) and a Notion action, and map the fields listed in the table below.
5. **Turn the Zap on.** Test each step, then publish the Zap.

Alternative: **Webhooks by Zapier**, event POST, URL `https://api.apify.com/v2/acts/plainprobe~url-to-markdown/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, payload type JSON with the input above. The response is the array of results.

## Input to paste

The input is a JSON object; replace the example values with your own.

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

## Which output fields to map to Notion

Each result contains these fields (shortened example below). A useful mapping to Notion, with an AI step or a vector store as another common destination:

| Result field | Where it goes |
| --- | --- |
| `title` | page title |
| `markdown` | page content, or the text sent to the AI step |
| `url` | URL property: source |
| `wordCount` | number property: words |
| `tokenEstimate` | check that the text fits your model before sending it |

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

## A scheduled workflow you can copy

Every morning, read the new links of a Google Sheet (articles, documentation pages, PDF reports), convert them to Markdown in one run, send each text to an AI step for a five-line summary, and save the title, the source URL and the summary as a new Notion page.

## What it costs

$0.001 per page (one page with readable content), billed by Apify per successful result, with no subscription. Launch offer: the first 100 pages are free on every Apify account until 31 January 2027. Failed, blocked and empty pages are free. 1,000 pages cost $1.

Full details, benchmark and pricing table: [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/).

## Questions about web pages, pdf, docx and pptx as clean markdown, first 100 free in Zapier

**How much does web pages, pdf, docx and pptx as clean markdown, first 100 free cost when run from Zapier?**

$0.001 per page (one page with readable content), charged by Apify to your Apify account; Zapier only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Zapier run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per page, and Zapier handles them as separate items.

**Can I use Zapier without the Apify app?**

Yes. Use Webhooks by Zapier, POST, URL https://api.apify.com/v2/acts/plainprobe~url-to-markdown/run-sync-get-dataset-items, header Authorization: Bearer YOUR_APIFY_TOKEN and the input JSON as data. The response is the list of results.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/url-to-markdown/) · [Make](https://plainprobe.github.io/integrations/make/url-to-markdown/) · [all Zapier workflows](https://plainprobe.github.io/integrations/zapier/)
