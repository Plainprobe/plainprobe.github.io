Source: https://plainprobe.github.io/use-cases/track-competitor-pricing-page-changes/

Updated 23 December 2026

# Track Changes on a Competitor's Pricing Page

Price changes, new plans and removed features show up first on pricing pages. Checking them by hand is easy to forget; generic change monitors fire on every rotating banner.

[Try it now on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=track-competitor-pricing-page-changes) Website Screenshot & Visual Change Monitor · $0.002 per viewport or element capture delivered · failed items are free

## How to do it, step by step

1. Enter the pricing page URLs and set **Mode** to `monitor`.
2. Set a threshold (e.g. 0.5 % of pixels) to ignore tiny visual noise.
3. Schedule the run daily in Apify; the first run is the baseline.
4. Alert on `monitor.changed`, and read `monitor.text.added` / `removed` to see what changed.

The exact input used for the example below:

```
{
  "urls": [
    "https://n8n.io/pricing/"
  ],
  "mode": "monitor",
  "monitorStoreName": "usecase-pricing-demo"
}
```

## Real result

Run `9A7f2eZt5B2Qb9gC6` on 2026-12-05: status SUCCEEDED, 1 item(s), 19.3 s of run time. Output shortened for reading (long text cut with “…”).

![Screenshot of https://n8n.io/pricing/ taken by the Actor](https://plainprobe.github.io/assets/usecases/track-competitor-pricing-page-changes-0.webp)https://n8n.io/pricing/, desktop 1366×768, png, captured 2026-12-05 02:10 UTC in 1.0 s

Second run against the baseline: 0.3292 % of pixels differ, below the 0.5 % threshold, so `changed` is false; the text comparison still lists 1 removed line(s), so you can decide what matters.

```
[
  {
    "url": "https://n8n.io/pricing/",
    "status": "ok",
    "monitor": {
      "baselineCapturedAt": "2026-12-05T01:58:30.456Z",
      "changed": false,
      "changedPercent": 0.3292,
      "sizeChanged": false,
      "thresholdPercent": 0.5,
      "diffImageUrl": "https://api.apify.com/v2/key-value-stores/ZCoD8LnHtWMujpnMv/records/00000-n8n-io-pricing--diff.png?signature=1ezEo0Vsysp3Z6p0WjAsK",
      "text": {
        "changed": true,
        "addedCount": 0,
        "removedCount": 1,
        "added": [],
        "removed": [
          "n8n Plans and Pricing - n8n.io"
        ]
      }
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=track-competitor-pricing-page-changes)

## Frequently asked questions

**Will rotating banners trigger alerts?**

Raise the threshold, hide the element with Hide selectors, or capture only the pricing table with a CSS selector.

**Can I get a webhook?**

Yes, set Webhook URL; it is called when a change passes the threshold.

**Cost of daily monitoring?**

About $0.004 per page per day: $0.002 for the capture plus $0.002 for the comparison.

## Related guides and tools

- [Find the Recently Updated Pages of Any Website](https://plainprobe.github.io/use-cases/find-recently-updated-pages-of-a-website/)
- [Website Thumbnail API: WebP Previews of Any URL](https://plainprobe.github.io/use-cases/website-thumbnail-api/)
- [Monitor a Website for Changes: Screenshots, Text Diffs](https://plainprobe.github.io/guides/monitor-website-changes/)
- [Website Screenshot & Visual Change Monitor: features, benchmark and prices](https://plainprobe.github.io/tools/website-screenshot/)

Comparing options? [ScreenshotOne alternative](https://plainprobe.github.io/alternatives/screenshotone-alternative/).
