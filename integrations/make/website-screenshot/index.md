Source: https://plainprobe.github.io/integrations/make/website-screenshot/

Updated 5 December 2026

# Website screenshots in bulk in Make

Run [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/) from Make for visual checks of pages after each release or a daily watch on competitor pages. The tool runs on Apify as `plainprobe/website-screenshot-monitor`, returns one JSON item per screenshot and costs $0.002 per screenshot; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/website-screenshot-monitor)

## Steps

1. **Run the Actor.** Add the Apify app, module Run an Actor. Connect your Apify account, enter the Actor plainprobe/website-screenshot-monitor, paste the input JSON below and set Run synchronously to Yes.
2. **Get the results.** Add Apify, Get Dataset Items, with the dataset ID (defaultDatasetId) returned by the first module. Each result becomes one bundle.
3. **Send results to Slack.** Add a filter (status equals ok) and a Slack module, and map the fields listed in the table below.
4. **Schedule it.** Set the scenario schedule (for example once a day at a fixed time) and turn the scenario on.

Alternative without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~website-screenshot-monitor/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the input above, response parsed, then an **Iterator** on the returned array.

## Input to paste

The input is a JSON object; replace the example values with your own.

```
{
  "urls": [
    "https://example.com",
    "https://www.python.org"
  ],
  "device": "mobile",
  "fullPage": true,
  "format": "png"
}
```

## Which output fields to map to Slack

Each result contains these fields (shortened example below). A useful mapping to Slack, with Google Drive as another common destination:

| Result field | Where it goes |
| --- | --- |
| `url` | page link in the message |
| `imageUrl` | image link (or file to upload to Google Drive) |
| `title` | message title |
| `status` | filter: keep only ok |
| `monitor` | changed-pixel percentage when monitoring |

```
{
  "inputUrl": "example.com",
  "url": "https://example.com/",
  "status": "ok",
  "device": "desktop",
  "format": "png",
  "scope": "viewport",
  "imageUrl": "https://api.apify.com/v2/key-value-stores/.../records/00000-example-com.png",
  "title": "Example Domain",
  "httpStatus": 200,
  "blockedReason": null,
  "loadComplete": true,
  "durationMs": 462,
  "error": null,
  "monitor": null
}
```

## A scheduled workflow you can copy

Every weekday at 08:00, capture your 10 most important pages (home, pricing, signup) in monitor mode, keep only results whose monitor field reports a change, and post the page title, URL and image link to a Slack channel.

## What it costs

$0.002 per screenshot (viewport or element capture delivered), billed by Apify per successful result, with no subscription. Failed, blocked, timed-out and invalid URLs are never charged. 1,000 viewport screenshots cost about $2.00; monitoring 20 pages daily for a month costs about $2.40.

Full details, benchmark and pricing table: [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/).

## Questions about website screenshots in bulk in Make

**How much does website screenshots in bulk cost when run from Make?**

$0.002 per screenshot (viewport or element capture delivered), charged by Apify to your Apify account; Make only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Make run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per screenshot, and Make handles them as separate items.

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/website-screenshot/) · [Zapier](https://plainprobe.github.io/integrations/zapier/website-screenshot/) · [all Make workflows](https://plainprobe.github.io/integrations/make/)
