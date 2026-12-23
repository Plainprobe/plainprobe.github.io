Source: https://plainprobe.github.io/guides/find-new-pages-a-website-published/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Find the New Pages a Website Published (Since a Date)

[Try Sitemap URL Extractor on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=site)

To see what a website published recently, read its XML sitemaps and keep the URLs whose lastmod is after your date, or within a window such as the last 7 days. Sitemaps are found through robots.txt or /sitemap.xml, and a sitemap index can skip child sitemaps older than your date, so this takes seconds even on large sites. When a site gives no reliable dates, compare today's URL list with the previous one instead.

## Step by step

1. **Pick the sites**: List the domains to watch: competitors' blogs, documentation, news or product sections.
2. **Set the window**: Use an absolute date (2026-11-01) for a one-off check, or a relative window (7 days) for a scheduled run.
3. **Narrow by path**: Add an include pattern such as /blog/ to keep only one section.
4. **Schedule and route**: Run it weekly and send the rows to a sheet, Slack or your own pipeline; switch to monitor mode for sites without dates.

## By hand: lastmod after a date

```
curl -s https://example.com/sitemap.xml \
 | grep -o '<lastmod>[^<]*\|<loc>[^<]*'
```

Each `<url>` may carry a `<lastmod>` in one of several W3C date formats. Convert them to ISO 8601 before comparing. In a sitemap index, each child sitemap often has its own `<lastmod>`: children older than your date cannot contain newer pages and can be skipped.

## Real example: the last 14 days

On 9 December 2026 we ran [Plainprobe Sitemap URL Extractor](https://plainprobe.github.io/tools/sitemap-url-extractor/) with this input:

```
{
  "sites": ["blog.cloudflare.com", "apify.com"],
  "since": "14 days",
  "maxUrlsPerSite": 20
}
```

It finished in 7 seconds. blog.cloudflare.com returned 20 URLs updated in the window (the cap we set), each as a JSON row with `url`, `lastmod`, `changefreq`, `priority` and `hreflang` alternates. apify.com returned 0 rows and no error: its sitemaps carry no `lastmod` at all (checked file by file), which is exactly the case where list comparison works better than dates.

## Weekly feed with a relative window

A fixed date goes stale: a schedule with `since: "2026-11-01"` keeps returning the same old pages. A relative window such as `"7 days"`, `"24 hours"` or `"2 weeks"` is counted back from each run's start, so a weekly schedule always returns last week's pages. Add `include: "/blog/"` to watch only one section.

## Sites without dates: compare lists

Turn on `monitor` with a `monitorName` per watch list: each run returns only URLs that are new or have a newer `lastmod` than in the previous run, and the site summary lists URLs that disappeared. The first run returns the full list as the baseline.

## Limits to keep in mind

- A sitemap shows what the owner declares; pages only reachable by links are missing.
- Some sites set every `lastmod` to today: the date filter then returns everything, and list comparison is the fix.
- Sitemaps can lag behind publication by minutes to days, depending on the site's CMS.

## Official references

- [Sitemaps XML protocol](https://www.sitemaps.org/protocol.html): tags, index files and size limits.

## Frequently asked questions

**How can I see the new pages a website published?**

Read its XML sitemaps and keep the URLs whose lastmod date is recent, for example the last 7 days. For sites whose dates are unreliable, save the full URL list and compare it with the next one: URLs that were not there before are the new pages.

**How do I get new pages every week automatically?**

Schedule a sitemap extractor with a relative window such as since = "7 days": each run looks back from its own start, so the same input keeps working week after week. Monitor mode, which compares with the previous run, also catches pages without a date.

**Why do some new pages have no lastmod?**

lastmod is optional in the sitemaps.org protocol. Many sites set it, some omit it, and some set every URL to today's date. Date filters drop URLs without lastmod, so use list comparison (monitor mode) for those sites.

**Is this the same as crawling the site?**

No. A sitemap lists the pages the owner declares, in seconds and with one request per sitemap file. A crawler follows links, finds unlisted pages, but is slower and loads the site much more.

## Related tool

- [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
