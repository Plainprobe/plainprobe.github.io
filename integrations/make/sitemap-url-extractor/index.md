Source: https://plainprobe.github.io/integrations/make/sitemap-url-extractor/

Updated 5 December 2026

# Every URL a site lists in its sitemaps, with dates in Make

Run [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/) from Make for listing every page of a site and spotting new or removed pages. The tool runs on Apify as `plainprobe/sitemap-url-extractor`, returns one JSON item per URL and costs $0.0001 per URL; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/sitemap-url-extractor)

## Steps

1. **Run the Actor.** Add the Apify app, module Run an Actor. Connect your Apify account, enter the Actor plainprobe/sitemap-url-extractor, paste the input JSON below and set Run synchronously to Yes.
2. **Get the results.** Add Apify, Get Dataset Items, with the dataset ID (defaultDatasetId) returned by the first module. Each result becomes one bundle.
3. **Send results to Google Sheets.** Add a filter (type equals url) and a Google Sheets module, and map the fields listed in the table below.
4. **Schedule it.** Set the scenario schedule (for example once a day at a fixed time) and turn the scenario on.

Alternative without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~sitemap-url-extractor/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the input above, response parsed, then an **Iterator** on the returned array.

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

## Questions about every url a site lists in its sitemaps, with dates in Make

**How much does every url a site lists in its sitemaps, with dates cost when run from Make?**

$0.0001 per URL (one url returned in the dataset), charged by Apify to your Apify account; Make only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Make run?**

Yes. Put all of them in the sites list of the input; one Actor run returns one result per URL, and Make handles them as separate items.

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/sitemap-url-extractor/) · [Zapier](https://plainprobe.github.io/integrations/zapier/sitemap-url-extractor/) · [all Make workflows](https://plainprobe.github.io/integrations/make/)
