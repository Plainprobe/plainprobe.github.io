Source: https://plainprobe.github.io/guides/monitor-website-changes/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Monitor a Website for Changes: Screenshots, Text Diffs

[Try Website Screenshot & Visual Change Monitor on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=site)

To monitor a website for changes, capture the page on a schedule, compare each capture with the previous one, and alert only when the difference passes a threshold. Comparing raw HTML is noisy because of tracking codes and tokens; comparing the visible text and a screenshot shows what a visitor actually sees. Hide cookie banners and other moving parts before comparing, keep the first capture as a baseline, and send changes to a webhook, Slack or e-mail.

## 1. Choose what to compare

- **Raw HTML**: cheap, but changes on every load (analytics IDs, CSRF tokens, ad slots). Useful only on a precise element.
- **Visible text**: lines added and removed are easy to read in an alert (a new price, a changed clause).
- **Screenshot**: also catches images, banners and layout; a changed-pixel percentage gives a single number to threshold.

## 2. Remove the noise

Most false alarms come from cookie banners, chat widgets, carousels, dates and counters. Hide them with CSS selectors before capturing, capture a single element (for example the pricing table) rather than the full page, and set a threshold such as 0.5 % of pixels changed before alerting.

## 3. Schedule and alert

Run the check on a schedule (cron, a CI job, or the scheduler of the platform you use) and keep the previous capture as the baseline. Send the result to a webhook so a chat message or ticket is created only when something changed, with the before and after image and the text lines that differ.

## 4. Do it for many pages

Competitor pricing pages, terms of service, documentation, job boards, public tenders: the same check runs over a list. [Plainprobe Website Screenshot](https://plainprobe.github.io/tools/website-screenshot/) has a monitor mode that keeps a baseline per page, reports the changed-pixel percentage, a highlighted diff image and the text lines added and removed, and can call your webhook. Monitoring 20 pages daily costs about $2.40 a month; failed and blocked pages are not charged. To be told when a site publishes new pages rather than when a page changes, read its sitemap instead: see [how to find all pages of a website](https://plainprobe.github.io/guides/find-all-pages-of-a-website/).

## Limits to keep in mind

- Pages that block automated browsers return a challenge page: a good monitor reports it as an error instead of a change.
- Personalised or A/B-tested pages can differ between two loads without any real change: capture a stable element.
- Respect the site's terms and robots.txt, and keep the frequency reasonable.

## Frequently asked questions

**How can I get alerted when a web page changes?**

Capture the page on a schedule, compare each capture with the previous one, and send an alert (e-mail, Slack or a webhook) when the difference passes a threshold. Comparing both the screenshot and the visible text catches layout and wording changes.

**Should I compare HTML, text or screenshots?**

HTML changes constantly (tracking IDs, tokens, ads), so raw HTML diffs are noisy. Visible text shows what a reader sees changed; screenshots also catch images, prices shown as images and layout. Using both, with a threshold, gives few false alarms.

**How often should I check a page?**

Daily is enough for competitor pricing, terms and documentation pages; hourly only for pages where minutes matter. Every check costs a page load for you and for the site.

**Can I monitor pages behind a login?**

Not with a public monitor, and it is not something to automate without the site's permission. Monitor public pages only.

## Related tool

- [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/)
- [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/)

Comparing with paid tools? [ScreenshotOne alternative](https://plainprobe.github.io/alternatives/screenshotone-alternative/).
