Source: https://plainprobe.github.io/integrations/n8n/website-screenshot/

Updated 5 December 2026

# Website screenshots in bulk in n8n

Run [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/) from n8n for visual checks of pages after each release or a daily watch on competitor pages. The tool runs on Apify as `plainprobe/website-screenshot-monitor`, returns one JSON item per screenshot and costs $0.002 per screenshot; failed items are not charged.

[Download the n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-screenshot.json)

[Apify Store page](https://apify.com/plainprobe/website-screenshot-monitor)

## Steps

1. **Import the workflow.** Download the ready workflow for this tool and import it in n8n (workflow menu, Import from File). It contains a manual trigger and an HTTP Request node that sends POST https://api.apify.com/v2/acts/plainprobe~website-screenshot-monitor/run-sync-get-dataset-items.
2. **Add your Apify token.** Create a Header Auth credential with name Authorization and value Bearer YOUR_APIFY_TOKEN (token from Apify Console, Settings, API & Integrations) and select it in the HTTP Request node.
3. **Set the input.** Edit the JSON body of the HTTP Request node: put your own values in urls. Click Test workflow; each result comes back as one n8n item.
4. **Send results to Slack.** Add an If node (status equals ok) and then a Slack node, and map the fields listed in the table below.
5. **Schedule it.** Replace the manual trigger with a Schedule Trigger node and activate the workflow.

Alternative: if you installed the Apify community node, use its operation **Run an Actor and get dataset** with the Actor `plainprobe/website-screenshot-monitor` and the same input.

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

## Questions about website screenshots in bulk in n8n

**How much does website screenshots in bulk cost when run from n8n?**

$0.002 per screenshot (viewport or element capture delivered), charged by Apify to your Apify account; n8n only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one n8n run?**

Yes. Put all of them in the urls list of the input; one Actor run returns one result per screenshot, and n8n handles them as separate items.

**Do I need the Apify community node?**

No. The template uses n8n's built-in HTTP Request node. The Apify node (Run an Actor and get dataset) works too if you have installed it.

Same tool in other platforms: [Make](https://plainprobe.github.io/integrations/make/website-screenshot/) · [Zapier](https://plainprobe.github.io/integrations/zapier/website-screenshot/) · [all n8n workflows](https://plainprobe.github.io/integrations/n8n/)
