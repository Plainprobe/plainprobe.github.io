Source: https://plainprobe.github.io/use-cases/website-thumbnail-api/

Updated 23 December 2026

# Website Thumbnail API: WebP Previews of Any URL

Directories, link-in-bio pages and internal dashboards need a preview image per URL. PNG screenshots are heavy; you want small WebP files with a stable URL.

[Try it now on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=website-thumbnail-api) Website Screenshot & Visual Change Monitor · $0.002 per viewport or element capture delivered · failed items are free

## How to do it, step by step

1. List the URLs.
2. Set **Format** to `webp` and **Quality (JPEG/WebP)** around 70.
3. Run; each item has an `imageUrl` you can download or hotlink from your storage.
4. Resize on your side if you need several thumbnail sizes.

The exact input used for the example below:

```
{
  "urls": [
    "https://n8n.io",
    "https://www.python.org"
  ],
  "format": "webp",
  "quality": 70
}
```

## Real result

Run `mDcNEpKdhMCR3x1jO` on 2026-12-05: status SUCCEEDED, 2 item(s), 6.3 s of run time. Output shortened for reading (long text cut with “…”).

![Screenshot of https://www.python.org/ taken by the Actor](https://plainprobe.github.io/assets/usecases/website-thumbnail-api-0.webp)https://www.python.org/, desktop 1366×768, webp, captured 2026-12-05 01:58 UTC in 1.4 s![Screenshot of https://n8n.io/ taken by the Actor](https://plainprobe.github.io/assets/usecases/website-thumbnail-api-1.webp)https://n8n.io/, desktop 1366×768, webp, captured 2026-12-05 01:58 UTC in 3.1 s

https://www.python.org/: 27 KB, https://n8n.io/: 46 KB.

```
[
  {
    "url": "https://www.python.org/",
    "status": "ok",
    "device": "desktop",
    "viewport": {
      "width": 1366,
      "height": 768
    },
    "format": "webp",
    "bytes": 28020,
    "title": "Welcome to Python.org",
    "durationMs": 1427
  },
  {
    "url": "https://n8n.io/",
    "status": "ok",
    "device": "desktop",
    "viewport": {
      "width": 1366,
      "height": 768
    },
    "format": "webp",
    "bytes": 48064,
    "title": "AI Workflow Automation Platform - n8n",
    "durationMs": 3087
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=website-thumbnail-api)

## Frequently asked questions

**How long are image URLs valid?**

Images live in your Apify storage; copy them to your own bucket for permanent hosting.

**Cookie banners?**

Common consent platforms are hidden by CSS; nothing is clicked.

**Price?**

$0.002 per viewport screenshot; failed and blocked pages are free.

## Related guides and tools

- [Take a Mobile Screenshot of a Website (iPhone Size)](https://plainprobe.github.io/use-cases/mobile-screenshot-of-a-website/)
- [Take Dark Mode Screenshots of Websites](https://plainprobe.github.io/use-cases/dark-mode-screenshot-of-a-website/)
- [How to Screenshot Websites in Bulk (2026 Guide)](https://plainprobe.github.io/guides/bulk-website-screenshots/)
- [Website Screenshot & Visual Change Monitor: features, benchmark and prices](https://plainprobe.github.io/tools/website-screenshot/)

Comparing options? [ScreenshotOne alternative](https://plainprobe.github.io/alternatives/screenshotone-alternative/).
