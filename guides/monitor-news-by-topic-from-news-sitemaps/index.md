Source: https://plainprobe.github.io/guides/monitor-news-by-topic-from-news-sitemaps/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Monitor News by Topic From Google News Sitemaps

[Try Sitemap URL Extractor on Apify](https://apify.com/plainprobe/sitemap-url-extractor?utm_source=plainprobe.github.io&utm_medium=site)

To follow a topic across news sites, read each publisher's Google News sitemap: it lists the articles of the last two days with headline, publication date, publisher and sometimes keywords. Keep the entries whose headline or keywords match your topic, then schedule the check every hour or day and keep only URLs you have not seen. No article page is loaded, so it takes seconds per publisher.

## Step by step

1. **Find the news sitemaps**: Read each publisher's robots.txt for a sitemap URL containing news, or try /sitemap_news.xml.
2. **Write the topic filter**: A case-insensitive regex on headlines and keywords, such as budget|inflation or ukraine.
3. **Run and keep the matches**: Each matching article becomes one JSON row with url, newsTitle, newsPublishedAt, newsPublication, newsLanguage and newsKeywords.
4. **Schedule without duplicates**: Run hourly or daily with monitor mode so each run returns only the articles added since the previous one.

## By hand: read one news sitemap

```
curl -s https://www.lemonde.fr/sitemap_news.xml \
 | grep -o '<news:title>[^<]*'
```

Each `<url>` holds a `<news:news>` block with `<news:publication>` (name and language), `<news:publication_date>` and `<news:title>`; some publishers add `<news:keywords>`. Dates use W3C formats with time zones: convert them to UTC before sorting.

## Real example: two topics, two publishers

On 10 December 2026 we ran [Plainprobe Sitemap URL Extractor](https://plainprobe.github.io/tools/sitemap-url-extractor/) with this input:

```
{
  "sitemapUrls": [
    "https://www.lefigaro.fr/sitemap_news.xml",
    "https://www.lemonde.fr/sitemap_news.xml"
  ],
  "titleInclude": "budget|ukraine",
  "maxUrlsPerSite": 50
}
```

It finished in 9.3 seconds and returned 50 matching articles (39 from one publisher, 11 from the other), each as a JSON row with the headline, the publication time in ISO 8601 UTC, the publisher name and the language. Only matching rows are charged; the first 5,000 URLs are free.

## Hourly feed without duplicates

Add `"monitor": true` and a `monitorName` per watch list: each run returns only the articles that were not in the previous run. Send the rows to Slack, a sheet or a webhook. Because news sitemaps keep only about two days of articles, run at least daily so nothing scrolls out between two runs.

## Limits to keep in mind

- Only publishers with a Google News sitemap are covered; for blogs, an RSS or Atom feed gives the same rows.
- The filter sees headlines and keywords, not the article text: a topic named only in the body is missed.
- Many publishers no longer fill `news:keywords`; the headline is then the only field matched.

## Official references

- [Google: news sitemaps](https://developers.google.com/search/docs/crawling-indexing/sitemaps/news-sitemap): required tags and the two-day rule.
- [Sitemaps XML protocol](https://www.sitemaps.org/protocol.html): tags, index files and size limits.

## Frequently asked questions

**What is a Google News sitemap?**

An XML sitemap that news publishers keep for Google News. Each entry gives the article URL, the headline, the publication date and the publisher name, and covers only the articles of the last two days, so it is small and updated within minutes.

**How do I find a publisher's news sitemap?**

Look in its robots.txt for a Sitemap line containing news, or try /sitemap_news.xml or /news-sitemap.xml. For example lemonde.fr and lefigaro.fr both publish /sitemap_news.xml.

**Can I filter articles by topic without reading them?**

Yes. The headline and, when the publisher lists them, the news keywords are in the sitemap itself, so a regex such as budget|ukraine on those fields keeps only the matching articles without loading any article page.

**Is this allowed?**

News sitemaps are public files published for search engines and aggregators. Reading them gives URLs, headlines and dates, not the article text; respect each publisher's terms for anything you do with the articles themselves.

## Related tool

- [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
