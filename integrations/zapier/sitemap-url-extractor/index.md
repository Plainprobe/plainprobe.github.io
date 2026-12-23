Source: https://plainprobe.github.io/integrations/zapier/sitemap-url-extractor/

Updated 5 December 2026

# Every URL a site lists in its sitemaps, with dates in Zapier

Run [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/) from Zapier for listing every page of a site and spotting new or removed pages. The tool runs on Apify as `plainprobe/sitemap-url-extractor`, returns one JSON item per URL and costs $0.0001 per URL; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/sitemap-url-extractor)

## Steps

1. **Choose a trigger.** Start the Zap with Schedule by Zapier (every day or every week) or with a new row in Google Sheets that holds your input.
2. **Run the Actor.** Add the Apify app, action Run Actor. Connect your Apify account (Zapier opens Apify; click Allow Access), choose the Actor plainprobe/sitemap-url-extractor and paste the input JSON below.
3. **Get the results.** Add the Apify search Fetch dataset items with the dataset ID of that run, so the next steps receive the result fields.
4. **Send results to Google Sheets.** Add a Filter by Zapier step (type equals url) and a Google Sheets action, and map the fields listed in the table below.
5. **Turn the Zap on.** Test each step, then publish the Zap.

Alternative: **Webhooks by Zapier**, event POST, URL `https://api.apify.com/v2/acts/plainprobe~sitemap-url-extractor/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, payload type JSON with the input above. The response is the array of results.

## Input to paste

The input is a JSON object; replace the example values with your own.

```
{
  "sites": [
    "www.ovh.com"
  ],
  "maxUrlsPerSite": 100
}
```

## Which output fields to map to Google Sheets

Each result contains these fields (shortened example below). A useful mapping to Google Sheets, with Slack as another common destination:

| Result field | Where it goes |
| --- | --- |
| `url` | column A: URL |
| `lastmod` | column B: last modified |
| `site` | column C: site |
| `change` | filter: new or removed URLs |
| `sitemap` | column D: source sitemap |

```
{
  "type": "url",
  "site": "https://www.ovh.com",
  "url": "https://www.ovh.com/sg/solutions/load-balancer/infrastructure-hybride.xml",
  "lastmod": "2021-12-20T00:00:00.000Z",
  "changefreq": "monthly",
  "priority": 1,
  "images": 0,
  "alternates": [],
  "sitemap": "https://www.ovh.com/sg/sitemap-sg.xml",
  "change": null,
  "checkedAt": "2026-12-01T12:42:11.226Z"
}
```

## A scheduled workflow you can copy

Every day at 09:00, read the sitemaps of the sites you follow, keep only the results whose change field marks a new URL, append them to a Google Sheet and post a short list to Slack.

## What it costs

$0.0001 per URL (one url returned in the dataset), billed by Apify per successful result, with no subscription. Site summaries, failed sites and filtered-out URLs are free. 10,000 URLs cost $1. The default input returns 10,000 URLs in about 3 seconds.

Full details, benchmark and pricing table: [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/).

## Questions about every url a site lists in its sitemaps, with dates in Zapier

**How much does every url a site lists in its sitemaps, with dates cost when run from Zapier?**

$0.0001 per URL (one url returned in the dataset), charged by Apify to your Apify account; Zapier only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Zapier run?**

Yes. Put all of them in the sites list of the input; one Actor run returns one result per URL, and Zapier handles them as separate items.

**Can I use Zapier without the Apify app?**

Yes. Use Webhooks by Zapier, POST, URL https://api.apify.com/v2/acts/plainprobe~sitemap-url-extractor/run-sync-get-dataset-items, header Authorization: Bearer YOUR_APIFY_TOKEN and the input JSON as data. The response is the list of results.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/sitemap-url-extractor/) · [Make](https://plainprobe.github.io/integrations/make/sitemap-url-extractor/) · [all Zapier workflows](https://plainprobe.github.io/integrations/zapier/)
