Source: https://plainprobe.github.io/integrations/n8n/url-to-markdown/

Updated 11 December 2026

# Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free in n8n

Run [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/) from n8n for finding broken links and redirect chains in large URL lists. The tool runs on Apify as `plainprobe/url-to-markdown`, returns one JSON item per page and costs $0.001 per page; failed items are not charged.

[Download the n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/url-to-markdown.json)

[Apify Store page](https://apify.com/plainprobe/url-to-markdown)

## Steps

1. **Import the workflow.** Download the ready workflow for this tool and import it in n8n (workflow menu, Import from File). It contains a manual trigger and an HTTP Request node that sends POST https://api.apify.com/v2/acts/plainprobe~url-to-markdown/run-sync-get-dataset-items.
2. **Add your Apify token.** Create a Header Auth credential with name Authorization and value Bearer YOUR_APIFY_TOKEN (token from Apify Console, Settings, API & Integrations) and select it in the HTTP Request node.
3. **Set the input.** Edit the JSON body of the HTTP Request node: put your own values in urls. Click Test workflow; each result comes back as one n8n item.
4. **Send results to Google Sheets.** Add an If node (verdict is not ok) and then a Google Sheets node, and map the fields listed in the table below.
5. **Schedule it.** Replace the manual trigger with a Schedule Trigger node and activate the workflow.

Alternative: if you installed the Apify community node, use its operation **Run an Actor and get dataset** with the Actor `plainprobe/url-to-markdown` and the same input.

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

## Questions about web pages, pdf, docx and pptx as clean markdown, first 100 free in n8n

**How much does web pages, pdf, docx and pptx as clean markdown, first 100 free cost when run from n8n?**

$0.001 per page (one page with readable content), charged by Apify to your Apify account; n8n only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one n8n run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per page, and n8n handles them as separate items.

**Do I need the Apify community node?**

No. The template uses n8n's built-in HTTP Request node. The Apify node (Run an Actor and get dataset) works too if you have installed it.

Same tool in other platforms: [Make](https://plainprobe.github.io/integrations/make/url-to-markdown/) · [Zapier](https://plainprobe.github.io/integrations/zapier/url-to-markdown/) · [all n8n workflows](https://plainprobe.github.io/integrations/n8n/)
