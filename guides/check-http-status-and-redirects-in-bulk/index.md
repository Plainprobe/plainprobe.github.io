Source: https://plainprobe.github.io/guides/check-http-status-and-redirects-in-bulk/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Check HTTP Status Codes and Redirects in Bulk

[Try Website SEO & AI Readiness Audit on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

To check HTTP status codes in bulk, request each URL, follow its redirects hop by hop and record the first status, every redirect, the final URL and the final status. With curl, curl -sIL shows the full chain for one URL; a loop handles a few dozen. Separate 404/410 and DNS failures (broken) from 401/403/429 (refused) and 5xx (retry later). For hundreds or thousands of URLs, a bulk checker returns one JSON row per URL with the verdict, final URL and redirect hops.

## 1. One URL with curl

```
curl -sIL --max-time 10 http://python.org | grep -i -E '^(HTTP|location)'
```

Each `HTTP/` line is one hop and each `location` line says where it goes next. Some servers answer HEAD differently from GET; if the result looks odd, repeat with `curl -sL -o /dev/null -D -`.

## 2. A short list in a loop

```
while read u; do
  curl -s -o /dev/null -L --max-time 10 \
    -w '%{http_code} %{num_redirects} %{url_effective} '"$u"'\n' "$u"
done < urls.txt
```

Prints the final code, the number of redirects, the final URL and the original URL. A `000` code means no answer at all: DNS failure, refused connection or timeout.

## 3. What real URLs return (measured 2 December 2026)

Eight URLs checked in one run of our bulk checker, 1.7 s in total: **http://python.org**, **http://github.com**, **http://apify.com** and **http://djangoproject.com** each answer 200 after one 301 to HTTPS (and to www for python.org and djangoproject.com); **http://wikipedia.org** takes two 301 hops (HTTPS, then www); the retired **docs.python.org/2/library/urllib2.html** still answers 200 directly; a missing python.org page answers 404; a domain that does not exist fails DNS. Response times ranged from 84 to 209 ms. Even big sites run redirect chains: link to the final URL.

## 4. Which codes matter

- **200**: fine. **301/308**: permanent move, update your links. **302/307**: temporary, check it is intended.
- **404, 410, DNS failure**: broken.
- **401, 403, 429**: the server refuses robots or rate-limits; not proof of a broken page.
- **5xx and timeouts**: retry later before acting.

## 5. Hundreds or thousands of URLs

For a flat list of URLs, the curl loop above run in parallel (for example with `xargs -P 8`) is enough and costs nothing; keep 401, 403 and 429 apart from real failures. When the URLs are pages of your own sites and you also want to know which links inside them are broken, [Plainprobe Website SEO & AI Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) audits many sites in one run and reports, per page, up to 50 broken links with their status codes (401/403/429 excluded) and redirect chains, plus titles, canonicals and AI-crawler rules, at $0.003 per audited page. To get the URL list of a site first, see [find all pages of a website](https://plainprobe.github.io/guides/find-all-pages-of-a-website/); to find broken links inside pages, see [find broken links](https://plainprobe.github.io/guides/find-broken-links-on-a-website/).

## Limits to keep in mind

- A status code says the server answered, not that the content is right: a soft 404 returns 200 with an error page.
- Check politely: limit concurrency per domain and respect each site's terms.
- Results are a snapshot; schedule the check for links that matter. To tell an outage from a DNS, SSL or timeout failure, see [how to check if a website is down](https://plainprobe.github.io/guides/check-if-a-website-is-down/).

## Official references

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): the meaning of each status code.
- [MDN: redirections in HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections): permanent and temporary redirects.

## Frequently asked questions

**How do I check the HTTP status code of a URL?**

Run curl -s -o /dev/null -w '%{http_code}' URL for the final code, or curl -sIL URL to see every hop of the redirect chain. For hundreds of URLs, use a bulk checker that returns the status, final URL and each redirect hop as JSON.

**How do I check where a URL redirects?**

Follow the Location header of each 3xx answer until a non-redirect status: curl -sIL URL | grep -i -E '^(HTTP|location)' prints every hop. Count the hops: more than one is a chain worth fixing.

**Is a 301 redirect bad for SEO?**

No, a single 301 passes the page's value to the new URL. Chains of several redirects, redirect loops and links that keep pointing to the old URL waste crawl budget and slow visitors down.

**Why does a URL work in my browser but fail in a checker?**

Some servers refuse automated requests with 401, 403 or 429, or need cookies or JavaScript. Treat these as refused checks rather than broken pages.

## Related tool

- [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/)
- [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
