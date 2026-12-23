Source: https://plainprobe.github.io/integrations/zapier/website-screenshot/

Updated 5 December 2026

# Website screenshots in bulk in Zapier

Run [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/) from Zapier for visual checks of pages after each release or a daily watch on competitor pages. The tool runs on Apify as `plainprobe/website-screenshot-monitor`, returns one JSON item per screenshot and costs $0.002 per screenshot; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/website-screenshot-monitor)

## Steps

1. **Choose a trigger.** Start the Zap with Schedule by Zapier (every day or every week) or with a new row in Google Sheets that holds your input.
2. **Run the Actor.** Add the Apify app, action Run Actor. Connect your Apify account (Zapier opens Apify; click Allow Access), choose the Actor plainprobe/website-screenshot-monitor and paste the input JSON below.
3. **Get the results.** Add the Apify search Fetch dataset items with the dataset ID of that run, so the next steps receive the result fields.
4. **Send results to Slack.** Add a Filter by Zapier step (status equals ok) and a Slack action, and map the fields listed in the table below.
5. **Turn the Zap on.** Test each step, then publish the Zap.

Alternative: **Webhooks by Zapier**, event POST, URL `https://api.apify.com/v2/acts/plainprobe~website-screenshot-monitor/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, payload type JSON with the input above. The response is the array of results.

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

## Questions about website screenshots in bulk in Zapier

**How much does website screenshots in bulk cost when run from Zapier?**

$0.002 per screenshot (viewport or element capture delivered), charged by Apify to your Apify account; Zapier only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Zapier run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per screenshot, and Zapier handles them as separate items.

**Can I use Zapier without the Apify app?**

Yes. Use Webhooks by Zapier, POST, URL https://api.apify.com/v2/acts/plainprobe~website-screenshot-monitor/run-sync-get-dataset-items, header Authorization: Bearer YOUR_APIFY_TOKEN and the input JSON as data. The response is the list of results.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/website-screenshot/) · [Make](https://plainprobe.github.io/integrations/make/website-screenshot/) · [all Zapier workflows](https://plainprobe.github.io/integrations/zapier/)
