Source: https://plainprobe.github.io/use-cases/extract-urls-from-a-sitemap-index/

Updated 23 December 2026

# Extract All URLs from a Sitemap Index, Nested or Image

Large sites publish a sitemap index pointing to dozens of child sitemaps by type. Online converters often read only the first level and return a list of sitemap files, not pages.

[Try it now on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=extract-urls-from-a-sitemap-index) Sitemap URL Extractor: All URLs, lastmod, hreflang · $0.0001 per one url returned in the dataset · failed items are free

## How to do it, step by step

1. Enter the site or the index URL.
2. Run; child sitemaps are followed recursively, duplicates removed.
3. Use `include` / `exclude` (regular expressions) to keep only part of the site.
4. Image and video sitemaps are read too; `images` counts the images listed for a URL.

The exact input used for the example below:

```
{
  "sites": [
    "wordpress.org"
  ],
  "maxUrlsPerSite": 50
}
```

## Real result

Run `GvWK3Ak3lpLksuqxn` on 2026-12-05: status SUCCEEDED, 50 item(s), 1.9 s of run time. Output shortened for reading (long text cut with “…”).

50 URLs returned from 3 sitemap file(s) (`image-sitemap-1.xml`, `news-sitemap.xml`, `video-sitemap-1.xml`); 50 carry a `lastmod` date, the newest 2026-12-04.

```
[
  {
    "url": "https://wordpress.org/design/",
    "lastmod": "2026-12-03T19:43:26.000Z",
    "changefreq": null,
    "priority": null,
    "alternates": [],
    "sitemap": "https://wordpress.org/news-sitemap.xml",
    "images": 0
  },
  {
    "url": "https://wordpress.org/download/releases/6-3/",
    "lastmod": "2023-07-11T04:29:39.000Z",
    "changefreq": null,
    "priority": null,
    "alternates": [],
    "sitemap": "https://wordpress.org/video-sitemap-1.xml",
    "images": 0
  },
  {
    "url": "https://wordpress.org/6-3-hero-animation-v2-mp4-compressed/",
    "lastmod": "2023-08-10T02:07:05.000Z",
    "changefreq": null,
    "priority": null,
    "alternates": [],
    "sitemap": "https://wordpress.org/video-sitemap-1.xml",
    "images": 0
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=extract-urls-from-a-sitemap-index)

## Official references

- [Sitemaps XML protocol](https://www.sitemaps.org/protocol.html): tags, index files and size limits.

## Frequently asked questions

**How deep does it follow indexes?**

Indexes inside indexes are followed; loops are detected.

**Can I get only one child sitemap?**

Yes: pass that file in Sitemap URLs instead of the site.

**Is there a URL limit?**

Max URLs per site caps the output (default 100) so a test run stays cheap; raise it for a full export.

## Related guides and tools

- [Convert a Sitemap.xml to CSV (All URLs with lastmod)](https://plainprobe.github.io/use-cases/sitemap-xml-to-csv/)
- [List All Blog Posts of a Website (from Its Sitemap)](https://plainprobe.github.io/use-cases/list-all-blog-posts-of-a-website/)
- [Sitemap URL Extractor: All URLs, lastmod, hreflang: features, benchmark and prices](https://plainprobe.github.io/tools/sitemap-url-extractor/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
