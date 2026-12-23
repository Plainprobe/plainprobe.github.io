Source: https://plainprobe.github.io/integrations/make/url-to-markdown/

Updated 11 December 2026

# Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free in Make

Run [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/) from Make for finding broken links and redirect chains in large URL lists. The tool runs on Apify as `plainprobe/url-to-markdown`, returns one JSON item per page and costs $0.001 per page; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/url-to-markdown)

## Steps

1. **Run the Actor.** Add the Apify app, module Run an Actor. Connect your Apify account, enter the Actor plainprobe/url-to-markdown, paste the input JSON below and set Run synchronously to Yes.
2. **Get the results.** Add Apify, Get Dataset Items, with the dataset ID (defaultDatasetId) returned by the first module. Each result becomes one bundle.
3. **Send results to Google Sheets.** Add a filter (verdict is not ok) and a Google Sheets module, and map the fields listed in the table below.
4. **Schedule it.** Set the scenario schedule (for example once a day at a fixed time) and turn the scenario on.

Alternative without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~url-to-markdown/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the input above, response parsed, then an **Iterator** on the returned array.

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

## Which output fields to map to Google Sheets

Each result contains these fields (shortened example below). A useful mapping to Google Sheets, with Slack as another common destination:

| Result field | Where it goes |
| --- | --- |
| `url` | column A: checked URL |
| `status` | column B: HTTP status |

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

Every night, check the URLs listed in a Google Sheet (backlinks, campaign links, product pages), write status and verdict back to the sheet, and send a Slack message listing only the URLs whose verdict is not ok.

## What it costs

$0.001 per page (one page with readable content), billed by Apify per successful result, with no subscription. Launch offer: the first 100 pages are free on every Apify account until 31 January 2027. Failed, blocked and empty pages are free. 1,000 pages cost $1.

Full details, benchmark and pricing table: [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/).

## Questions about web pages, pdf, docx and pptx as clean markdown, first 100 free in Make

**How much does web pages, pdf, docx and pptx as clean markdown, first 100 free cost when run from Make?**

$0.001 per page (one page with readable content), charged by Apify to your Apify account; Make only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Make run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per page, and Make handles them as separate items.

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/url-to-markdown/) · [Zapier](https://plainprobe.github.io/integrations/zapier/url-to-markdown/) · [all Make workflows](https://plainprobe.github.io/integrations/make/)
