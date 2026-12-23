Source: https://plainprobe.github.io/guides/bulk-website-screenshots/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Screenshot Websites in Bulk (2026 Guide)

[Try Website Screenshot & Visual Change Monitor on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=site)

To screenshot many websites at once you can script a headless browser yourself (free, but you handle retries, cookie banners and blocked pages), use a paid screenshot API, or run a ready-made tool on a platform like Apify that takes a list of URLs and returns one image per page. For a few hundred pages, a ready-made bulk tool is usually the fastest route; for millions of captures, your own infrastructure or a dedicated API plan is often cheaper.

## Option 1: by hand in the browser

Chrome and Firefox can capture a full page from their developer tools (Chrome: open DevTools, press Ctrl+Shift+P, type *screenshot*, choose *Capture full size screenshot*). It is free and fine for a handful of pages, but it does not scale and gives inconsistent sizes.

## Option 2: a Playwright or Puppeteer script

A short script gives you full control and costs nothing but your time and machine:

```
from playwright.sync_api import sync_playwright
urls = ["https://example.com", "https://www.python.org"]
with sync_playwright() as p:
    browser = p.chromium.launch()
    page = browser.new_page(viewport={"width": 1366, "height": 768})
    for i, url in enumerate(urls):
        page.goto(url, wait_until="networkidle", timeout=30000)
        page.screenshot(path=f"shot-{i}.png", full_page=True)
    browser.close()
```

What a script like this does not handle out of the box: retries on timeouts and HTTP 429/503, cookie banners covering the page, lazy-loaded images in full-page captures, sites that answer automated browsers with a block or challenge page (you get a screenshot of the block page and may not notice), crashed browsers, and running many pages in parallel.

## Option 3: a screenshot API

Hosted screenshot APIs take a URL and return an image. They are convenient inside an application, usually priced by monthly plan or per capture. Check how they handle failures: whether you pay for a capture of an error or block page, and whether a batch tells you which URLs failed and why.

## Option 4: a bulk tool on Apify

On the Apify Store several ready-made tools take a list of URLs and return one image per page, billed per result or by compute. We measured three of them on the same 100 public websites on 1 December 2026:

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

The free `apify/screenshot-url` is a good choice for occasional PNG captures; `cheapapi/website-screenshot-api` is the cheapest per capture; [Plainprobe Website Screenshot](https://plainprobe.github.io/tools/website-screenshot/) was the fastest in this test and the only one that flagged pages blocked to automated browsers instead of returning them as normal screenshots.

## Pitfalls to check whatever you choose

- **Block pages**: about 1 site in 10 in our test refused automated browsers. Make sure your tool tells you, or you will archive pictures of error pages.
- **Cookie banners**: hide them with CSS rather than clicking Accept, which would give consent on your behalf.
- **Lazy images**: scroll the page before a full-page capture or images stay blank.
- **Pages that never finish loading**: trackers and long polling can keep a page "loading" forever; capture what is rendered after a time limit instead of failing.
- **Legal**: capture public pages only and respect each site's terms.

## Monitoring pages for visual changes

If you capture the same pages regularly, compare each new image with the previous one: a changed-pixel percentage and a highlighted diff image show what moved, and the visible text added or removed tells you what changed in words. Plainprobe's monitor mode does this and can call a webhook; with a script you can use an image-diff library such as pixelmatch.

## Frequently asked questions

**What is the cheapest way to screenshot many websites?**

A Playwright or Puppeteer script on your own machine costs nothing but time; among ready-made bulk tools on the Apify Store, prices measured on 1 December 2026 ranged from about $0.90 to $2.96 per 1,000 screenshots.

**How do I take a full-page screenshot of a long page?**

Scroll the page first so lazy-loaded images appear, then capture with the full-page option (Playwright: page.screenshot(full_page=True)).

**Why are some of my screenshots error or captcha pages?**

About 1 site in 10 in our test refused automated browsers. Use a tool that detects block pages and reports them instead of returning them as normal screenshots.

**Can I be alerted when a web page changes?**

Yes: capture it on a schedule and compare each image with the previous one (changed-pixel percentage, diff image, text added and removed), with a webhook on change.

## Related tool

- [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/)

Comparing with paid tools? [ScreenshotOne alternative](https://plainprobe.github.io/alternatives/screenshotone-alternative/).
