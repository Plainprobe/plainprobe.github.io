Source: https://plainprobe.github.io/integrations/n8n/website-seo-ai-audit/

Updated 5 December 2026

# SEO and AI readiness audit in n8n

Run [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) from n8n for weekly SEO and AI-readiness tracking of your own and competing sites. The tool runs on Apify as `plainprobe/website-seo-ai-readiness-audit`, returns one JSON item per page and costs $0.003 per page; failed items are not charged.

[Download the n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-seo-ai-audit.json)

[Apify Store page](https://apify.com/plainprobe/website-seo-ai-readiness-audit)

## Steps

1. **Import the workflow.** Download the ready workflow for this tool and import it in n8n (workflow menu, Import from File). It contains a manual trigger and an HTTP Request node that sends POST https://api.apify.com/v2/acts/plainprobe~website-seo-ai-readiness-audit/run-sync-get-dataset-items.
2. **Add your Apify token.** Create a Header Auth credential with name Authorization and value Bearer YOUR_APIFY_TOKEN (token from Apify Console, Settings, API & Integrations) and select it in the HTTP Request node.
3. **Set the input.** Edit the JSON body of the HTTP Request node: put your own values in urls. Click Test workflow; each result comes back as one n8n item.
4. **Send results to Google Sheets.** Add an If node (status equals ok) and then a Google Sheets node, and map the fields listed in the table below.
5. **Schedule it.** Replace the manual trigger with a Schedule Trigger node and activate the workflow.

Alternative: if you installed the Apify community node, use its operation **Run an Actor and get dataset** with the Actor `plainprobe/website-seo-ai-readiness-audit` and the same input.

## Input to paste

The input is a JSON object; replace the example values with your own.

```
{
  "urls": [
    {
      "url": "https://www.python.org"
    }
  ],
  "maxPagesPerSite": 5,
  "checkLinks": true
}
```

## Which output fields to map to Google Sheets

Each result contains these fields (shortened example below). A useful mapping to Google Sheets, with Slack as another common destination:

| Result field | Where it goes |
| --- | --- |
| `inputUrl` | column A: site |
| `status` | column B: audit status |
| `pagesAudited` | column C: pages audited |
| `scores` | columns D+: one score per column |
| `topFixes` | column with the first fixes to make |

```
{
  "inputUrl": "https://python.org",
  "status": "ok",
  "pagesAudited": 1,
  "scores": {
    "overall": 90,
    "seo": 92,
    "technical": 90,
    "links": 100,
    "aiReadiness": 80
  },
  "topFixes": [
    {
      "code": "SITEMAP_MISSING",
      "severity": "medium",
      "effort": "medium",
      "priority": 1,
      "fix": "Publish an XML sitemap and declare it in robots.txt."
    }
  ],
  "error": null
}
```

## A scheduled workflow you can copy

Every Monday at 07:00, audit your own site and two competitors, append one row per site to a Google Sheet so scores can be compared week by week, and send the topFixes of your own site to Slack.

## What it costs

$0.003 per page (one page fully audited), billed by Apify per successful result, with no subscription. Blocked, unreachable and invalid sites are never charged. 1,000 audited pages cost $3, platform compute included.

Full details, benchmark and pricing table: [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/).

## Questions about seo and ai readiness audit in n8n

**How much does seo and ai readiness audit cost when run from n8n?**

$0.003 per page (one page fully audited), charged by Apify to your Apify account; n8n only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one n8n run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per page, and n8n handles them as separate items.

**Do I need the Apify community node?**

No. The template uses n8n's built-in HTTP Request node. The Apify node (Run an Actor and get dataset) works too if you have installed it.

Same tool in other platforms: [Make](https://plainprobe.github.io/integrations/make/website-seo-ai-audit/) · [Zapier](https://plainprobe.github.io/integrations/zapier/website-seo-ai-audit/) · [all n8n workflows](https://plainprobe.github.io/integrations/n8n/)
