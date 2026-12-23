Source: https://plainprobe.github.io/integrations/zapier/website-seo-ai-audit/

Updated 5 December 2026

# SEO and AI readiness audit in Zapier

Run [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) from Zapier for weekly SEO and AI-readiness tracking of your own and competing sites. The tool runs on Apify as `plainprobe/website-seo-ai-readiness-audit`, returns one JSON item per page and costs $0.003 per page; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/website-seo-ai-readiness-audit)

## Steps

1. **Choose a trigger.** Start the Zap with Schedule by Zapier (every day or every week) or with a new row in Google Sheets that holds your input.
2. **Run the Actor.** Add the Apify app, action Run Actor. Connect your Apify account (Zapier opens Apify; click Allow Access), choose the Actor plainprobe/website-seo-ai-readiness-audit and paste the input JSON below.
3. **Get the results.** Add the Apify search Fetch dataset items with the dataset ID of that run, so the next steps receive the result fields.
4. **Send results to Google Sheets.** Add a Filter by Zapier step (status equals ok) and a Google Sheets action, and map the fields listed in the table below.
5. **Turn the Zap on.** Test each step, then publish the Zap.

Alternative: **Webhooks by Zapier**, event POST, URL `https://api.apify.com/v2/acts/plainprobe~website-seo-ai-readiness-audit/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, payload type JSON with the input above. The response is the array of results.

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

## Questions about seo and ai readiness audit in Zapier

**How much does seo and ai readiness audit cost when run from Zapier?**

$0.003 per page (one page fully audited), charged by Apify to your Apify account; Zapier only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Zapier run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per page, and Zapier handles them as separate items.

**Can I use Zapier without the Apify app?**

Yes. Use Webhooks by Zapier, POST, URL https://api.apify.com/v2/acts/plainprobe~website-seo-ai-readiness-audit/run-sync-get-dataset-items, header Authorization: Bearer YOUR_APIFY_TOKEN and the input JSON as data. The response is the list of results.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/website-seo-ai-audit/) · [Make](https://plainprobe.github.io/integrations/make/website-seo-ai-audit/) · [all Zapier workflows](https://plainprobe.github.io/integrations/zapier/)
