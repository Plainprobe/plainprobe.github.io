Source: https://plainprobe.github.io/use-cases/find-recently-updated-pages-of-a-website/

Updated 23 December 2026

# Find the Recently Updated Pages of Any Website

To follow what a competitor publishes or changes, crawling the whole site every week is slow and heavy. Their sitemap already says which pages changed and when.

[Try it now on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-recently-updated-pages-of-a-website) Sitemap URL Extractor: All URLs, lastmod, hreflang · $0.0001 per one url returned in the dataset · failed items are free

## How to do it, step by step

1. Enter the website in **Websites**.
2. Set **Modified since** to a date (ISO, e.g. `2026-11-01`).
3. Run; only URLs with a lastmod on or after that date are returned.
4. Turn on **Monitor mode (only new and updated URLs)** and schedule the run to get only added and removed URLs each time.

The exact input used for the example below:

```
{
  "sites": [
    "ghost.org"
  ],
  "since": "2026-11-01",
  "maxUrlsPerSite": 50
}
```

## Real result

Run `w2b09fepCIRUErwh3` on 2026-12-05: status SUCCEEDED, 50 item(s), 1.0 s of run time. Output shortened for reading (long text cut with “…”).

Pages of ghost.org with a lastmod on or after 1 November 2026:

50 URLs returned from 4 sitemap file(s) (`sitemap-posts.xml`, `sitemap-authors.xml`, `sitemap-pages.xml`, `sitemap-pages.xml`); 50 carry a `lastmod` date, the newest 2026-12-05.

```
[
  {
    "url": "https://ghost.org/about/",
    "lastmod": "2026-11-17T16:49:13.000Z",
    "changefreq": null,
    "priority": null,
    "alternates": [],
    "sitemap": "https://ghost.org/sitemap-pages.xml"
  },
  {
    "url": "https://ghost.org/6/",
    "lastmod": "2026-11-16T08:59:56.000Z",
    "changefreq": null,
    "priority": null,
    "alternates": [],
    "sitemap": "https://ghost.org/sitemap-pages.xml"
  },
  {
    "url": "https://ghost.org/business/",
    "lastmod": "2026-11-16T08:59:56.000Z",
    "changefreq": null,
    "priority": null,
    "alternates": [],
    "sitemap": "https://ghost.org/sitemap-pages.xml"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-recently-updated-pages-of-a-website)

## Official references

- [Sitemaps XML protocol](https://www.sitemaps.org/protocol.html): tags, index files and size limits.

## Frequently asked questions

**How reliable is lastmod?**

It is what the site declares. Most CMS update it on every edit; some set it to the build date for every page. Spot-check a few URLs.

**What does monitor mode add?**

It remembers the previous list and returns change: added or removed for each URL.

**Can I watch several competitors?**

Yes, list several sites; each is reported separately.

## Related guides and tools

- [Track Changes on a Competitor's Pricing Page](https://plainprobe.github.io/use-cases/track-competitor-pricing-page-changes/)
- [Convert a Sitemap.xml to CSV (All URLs with lastmod)](https://plainprobe.github.io/use-cases/sitemap-xml-to-csv/)
- [Sitemap URL Extractor: All URLs, lastmod, hreflang: features, benchmark and prices](https://plainprobe.github.io/tools/sitemap-url-extractor/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
