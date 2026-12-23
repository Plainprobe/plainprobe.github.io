Source: https://plainprobe.github.io/integrations/make/website-seo-ai-audit/

Updated 5 December 2026

# SEO and AI readiness audit in Make

Run [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) from Make for weekly SEO and AI-readiness tracking of your own and competing sites. The tool runs on Apify as `plainprobe/website-seo-ai-readiness-audit`, returns one JSON item per page and costs $0.003 per page; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/website-seo-ai-readiness-audit)

## Steps

1. **Run the Actor.** Add the Apify app, module Run an Actor. Connect your Apify account, enter the Actor plainprobe/website-seo-ai-readiness-audit, paste the input JSON below and set Run synchronously to Yes.
2. **Get the results.** Add Apify, Get Dataset Items, with the dataset ID (defaultDatasetId) returned by the first module. Each result becomes one bundle.
3. **Send results to Google Sheets.** Add a filter (status equals ok) and a Google Sheets module, and map the fields listed in the table below.
4. **Schedule it.** Set the scenario schedule (for example once a day at a fixed time) and turn the scenario on.

Alternative without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~website-seo-ai-readiness-audit/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the input above, response parsed, then an **Iterator** on the returned array.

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

## Questions about seo and ai readiness audit in Make

**How much does seo and ai readiness audit cost when run from Make?**

$0.003 per page (one page fully audited), charged by Apify to your Apify account; Make only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Make run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per page, and Make handles them as separate items.

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/website-seo-ai-audit/) · [Zapier](https://plainprobe.github.io/integrations/zapier/website-seo-ai-audit/) · [all Make workflows](https://plainprobe.github.io/integrations/make/)
