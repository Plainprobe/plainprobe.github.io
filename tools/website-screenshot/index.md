Source: https://plainprobe.github.io/tools/website-screenshot/

Updated 23 December 2026

# Website Screenshot & Visual Change Monitor

[Try it on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/website-screenshot/#for-ai-agents)

Plainprobe Website Screenshot is a pay-per-result tool on the Apify platform that captures public web pages in bulk as PNG, JPEG, WebP or PDF (viewport, full page or a single element, desktop to mobile), hides cookie banners automatically, and can alert you when a page changes visually. It costs $0.002 per screenshot; failed or blocked pages are never charged. In our 1 December 2026 test on 100 websites it captured 89 of 89 reachable sites in 7.6 minutes.

**Switching from apify/screenshot-url or cheapapi/website-screenshot-api?** Keep your input and your automation: urls, url, delay, viewportWidth, scrollToBottom, selectorsToHide and waitUntil networkidle2 are understood, and each result also carries screenshotUrl and screenshotKey (or key and url_). Only the Actor ID changes in n8n, Make or your code.  ![Real example output of Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/assets/hero/website-screenshot-monitor-hero.webp)

## What does Website Screenshot & Visual Change Monitor return?

Website Screenshot & Visual Change Monitor returns one JSON item per screenshot, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Capture modes | Viewport, full page (auto-scroll for lazy images, up to 20,000 px) or one element by CSS selector |
| --- | --- |
| Devices | Desktop, desktop HD, laptop, tablet, mobile (touch rendering) or a custom size and pixel density; light or dark mode, locale, time zone |
| Formats | PNG, JPEG, WebP or PDF, each with a direct public image URL |
| Clean captures | Common cookie-consent platforms, popups and chat widgets hidden with CSS (no consent is clicked); custom selectors and CSS |
| Change monitoring | Changed-pixel percentage, highlighted diff image, visible text lines added and removed, optional webhook; pair it with an Apify schedule |
| Reliable batches | Up to 5,000 URLs per run, parallel pages, retries with backoff, typed errors; one bad URL never stops the batch |

## How does it perform against the most used alternatives?

Measured on 100 public websites, 1 December 2026. Reachable sites captured: Plainprobe 89 / 89, apify/screenshot-url 88 / 89, cheapapi/website-screenshot-api 87 / 89; Sites that block automated browsers (11): Plainprobe Detected, typed error, not charged, apify/screenshot-url 3 returned as normal screenshots of the block page, 8 missing, cheapapi/website-screenshot-api All 11 returned as normal screenshots.

Benchmark: 100 public websites, 1 December 2026

|  | Plainprobe | apify/screenshot-url | cheapapi/website-screenshot-api |
| --- | --- | --- | --- |
| Reachable sites captured | 89 / 89 | 88 / 89 | 87 / 89 |
| Sites that block automated browsers (11) | Detected, typed error, not charged | 3 returned as normal screenshots of the block page, 8 missing | All 11 returned as normal screenshots |
| Unexplained errors | 0 | 9 URLs with no result and no error | 0 |
| Time for 100 URLs | 7.6 min | 34.9 min | 29.2 min |
| Price per 1,000 viewport screenshots | $2.00 (compute included) | Free Actor; about $2.96 of compute | $0.89 |
| Change monitoring | Yes (pixels and text) | No | No |

Same list of 100 varied public websites (documentation, news, government, e-commerce, developer tools) for every tool, run on Apify with 2 GB of memory and default settings. Competitor prices read on their public Store pages the same day.

Where others do better: apify/screenshot-url is maintained by Apify and has no per-result fee; cheapapi/website-screenshot-api is about twice as cheap per screenshot. Choose Plainprobe when you need block-page detection, typed uncharged errors or visual change monitoring.

Public reliability of those alternatives (Apify API, runs that failed, timed out or were aborted over the last 30 days, 4 December 2026): apify/screenshot-url 3.6 % of 128,302 runs, cheapapi/website-screenshot-api 4.3 % of 11,250 runs.

## Which option should you choose?

The most used alternatives on the Apify Store are apify/screenshot-url (2,049 users in the last 30 days) and cheapapi/website-screenshot-api (360). Pick apify/screenshot-url for free Actor maintained by Apify; cheapapi/website-screenshot-api for lowest price per screenshot; Plainprobe for batches where block pages and silent failures matter, and change monitoring.

| Option | Price, Apify free plan | Users, last 30 days | Best for |
| --- | --- | --- | --- |
| [plainprobe/website-screenshot-monitor](https://apify.com/plainprobe/website-screenshot-monitor) (ours) | $2 per 1,000 (screenshot) | 0 | Batches where block pages and silent failures matter, and change monitoring |
| [apify/screenshot-url](https://apify.com/apify/screenshot-url) | No per-result fee (compute only) | 2,049 | Free Actor maintained by Apify |
| [cheapapi/website-screenshot-api](https://apify.com/cheapapi/website-screenshot-api) | $0.89 per 1,000 (screenshot) | 360 | Lowest price per screenshot |

Strengths, weaknesses and success rates of each option: [full comparison](https://plainprobe.github.io/compare/#website-screenshot).

## When should you use it, and when not?

Use it for visual QA of many pages after a release and similar jobs; do not use it for pages behind a login you are not entitled to.

- Visual QA of many pages after a release
- Tracking competitor home and pricing pages for changes
- Compliance and evidence archives of public pages
- Thumbnails for directories and link previews
- Giving an AI agent a picture of a page it needs to look at

### When not to use it

- Pages behind a login you are not entitled to
- Getting past anti-bot protection: block pages are detected and reported, never bypassed

## How much does it cost?

$0.002 per screenshot (viewport or element capture delivered), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `screenshot` | Viewport or element capture delivered | **$0.002** |
| `screenshot_full` | Full-page capture or PDF delivered | **$0.003** |
| `comparison` | Monitor-mode comparison with the previous capture | **$0.002** |
| `Actor start` | Once per run (per GB of memory) | **$0.00005** |

Failed, blocked, timed-out and invalid URLs are never charged. 1,000 viewport screenshots cost about $2.00; monitoring 20 pages daily for a month costs about $2.40.

**Compared with the most used alternatives** (public Store prices, 4 December 2026): apify/screenshot-url is a free Actor that cost about $2.96 of compute per 1,000 in our benchmark; cheapapi/website-screenshot-api charges $0.89.

**Launch offer:** your first 25 screenshots are free on every Apify account until 31 January 2027.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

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

### Output (one item per result, shortened)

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

## How do I call it from code, an AI agent or n8n?

Call the Apify API with your token, connect an MCP client to the Apify MCP server, or import the ready n8n workflow.

**API** (returns the results directly):

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~website-screenshot-monitor/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls": ["https://example.com", "https://www.python.org"], "device": "mobile", "fullPage": true, "format": "png"}'
```

**AI agents (MCP)**: connect any MCP client (Claude, Cursor, VS Code and others) to the Apify MCP server with this tool enabled: `https://mcp.apify.com?tools=plainprobe/website-screenshot-monitor`. See [For AI agents](https://plainprobe.github.io/for-ai-agents/).

**No-code**: [ready-to-import n8n workflow](https://plainprobe.github.io/templates/n8n/website-screenshot.json), and Make or Zapier through their Apify integrations (Run Actor, then Get dataset items): [setup in 3 steps](https://plainprobe.github.io/integrations/).

**Code and agents**: LangChain `ApifyActorsTool`, CrewAI or plain Python with `apify-client`: [tested examples](https://plainprobe.github.io/integrations/langchain/).

## What do people often ask?

**Does it click Accept on cookie banners?**

No. Common consent platforms are hidden with CSS, so no consent is given on your behalf.

**Am I charged when a screenshot fails?**

No. Failed, blocked, timed-out and invalid URLs return a typed error code and are never charged; you pay only for delivered images.

**Can I capture only the top of a page or a single section?**

Yes. Set device to custom with a height from 200 to 4,320 px for a fixed-size viewport capture, or give a CSS selector (for example #pricing) to capture one element. Full-page captures stop at 20,000 px.

**Do lazy-loaded images show up on full-page captures?**

Yes. For full-page captures the page is scrolled through first (scrollToLoad, on by default), then returned to the top and captured in one shot rather than stitched from tiles, so a sticky or fixed header appears only once (covered by an automated test).

**Do emojis render, or show up as empty squares?**

They render in color: the capture browser ships a color emoji font. Checked on a live run against getemoji.com on 11 December 2026.

**Can it capture pages behind a login or bypass bot protection?**

No. Block and challenge pages are detected and returned as status error_page with a reason, and they are not charged.

**How fast is it?**

About 0.5 to 3 seconds per simple page with several pages in parallel; 100 varied websites took 7.6 minutes in our test.

**Where are the images stored?**

In the run's key-value store on Apify; every result has a direct imageUrl. Monitor baselines persist between runs.

**How does change monitoring work?**

The first capture becomes the baseline. Each later run compares against it and reports the changed-pixel percentage, a diff image and the text lines added or removed, and can call your webhook.

Guide: [How to Screenshot Websites in Bulk (2026 Guide)](https://plainprobe.github.io/guides/bulk-website-screenshots/)

Guide: [Monitor a Website for Changes: Screenshots, Text Diffs](https://plainprobe.github.io/guides/monitor-website-changes/)

Guide: [How to Convert a URL to PDF (One Page or Thousands)](https://plainprobe.github.io/guides/convert-url-to-pdf/)

Guide: [Take Website Screenshots in n8n and Get Change Alerts](https://plainprobe.github.io/guides/website-screenshots-in-n8n/)

[Try it on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [Website Thumbnail API: WebP Previews of Any URL](https://plainprobe.github.io/use-cases/website-thumbnail-api/)
- [Take a Mobile Screenshot of a Website (iPhone Size)](https://plainprobe.github.io/use-cases/mobile-screenshot-of-a-website/)
- [Track Changes on a Competitor's Pricing Page](https://plainprobe.github.io/use-cases/track-competitor-pricing-page-changes/)
- [Take Dark Mode Screenshots of Websites](https://plainprobe.github.io/use-cases/dark-mode-screenshot-of-a-website/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [ScreenshotOne alternative](https://plainprobe.github.io/alternatives/screenshotone-alternative/).
