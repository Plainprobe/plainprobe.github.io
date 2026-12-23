Source: https://plainprobe.github.io/guides/check-broken-links-in-n8n/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Check Broken Links in Bulk in n8n: Status and Redirects

[Try Website SEO & AI Readiness Audit on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

To check a list of links in n8n, send all the URLs in one HTTP Request node to the SEO & AI Readiness Audit Actor on Apify with "mode": "status". Each URL comes back as one item with its HTTP status code, a verdict that separates real broken links (4xx) from servers that only block checkers (401, 403, 429), the full redirect chain, the final URL and isBroken. Route on the verdict with a Switch node and send the dead links to Slack, e-mail or Google Sheets.

## 1. One HTTP Request node for the whole list

Header Auth credential: `Authorization` = `Bearer YOUR_APIFY_TOKEN`. Node: POST `https://api.apify.com/v2/acts/plainprobe~website-seo-ai-readiness-audit/run-sync-get-dataset-items`, body JSON:

```
{
  "mode": "status",
  "urls": ["http://python.org", "https://www.python.org/this-page-does-not-exist"],
  "maxConcurrency": 10
}
```

One item per URL with `inputUrl`, `httpStatus` (`null` when the server never answered), `verdict`, `isBroken` (true for 4xx, 5xx and no answer), `finalUrl`, `redirects` (each hop with its status), `redirectCount`, `contentType`, `responseTimeMs`, `error` and `auditedAt` (ISO 8601). Each URL gets 15 seconds; `maxConcurrency` goes from 1 to 20. Up to 1,000 URLs per run; split longer lists.

Or import the [free n8n workflow template](https://plainprobe.github.io/templates/n8n/website-seo-ai-audit.json) and replace its body with the one above.

## 2. Where the URLs come from

Build the `urls` array from the previous node with an expression such as `{{ $input.all().map(i => i.json.link) }}`: a Google Sheets column, an Airtable view, the links of a CMS export, or every page of a sitemap (see [find all pages of a website](https://plainprobe.github.io/guides/find-all-pages-of-a-website/)). Only `#anchors` are ignored; every other distinct URL is checked, so remove duplicates first with a Remove Duplicates node if your list has many.

## 3. Route the dead links

1. Split Out is not needed: the node already returns one item per URL.
2. Switch node on `verdict`: `broken`, `server_error` and `error` to the alert branch; `refused` to a separate list to check by hand (the server blocks automated checkers, it is not proof that the page is gone); `ok` with `redirectCount` greater than 1 to a redirect clean-up list after a migration.
3. Slack, e-mail or Google Sheets (append row) with `inputUrl`, `httpStatus` and `finalUrl`. Put the whole thing on a Schedule Trigger to watch your links every week.

## 4. Costs and limits

Status mode is not charged per URL: only the standard Actor start event ($0.00005 per GB of memory per run) and the Apify compute of the run. In our test on 11 December 2026, 3 URLs were checked in 3.1 seconds. The checker makes plain HTTP requests: pages that only answer a real browser or need a login are reported, not rendered. To find broken links inside the pages of a site rather than in a list, see [find broken links on a website](https://plainprobe.github.io/guides/find-broken-links-on-a-website/); for status codes outside n8n, see [check HTTP status and redirects in bulk](https://plainprobe.github.io/guides/check-http-status-and-redirects-in-bulk/).

## Official references

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): the meaning of each status code.

## Frequently asked questions

**How do I check if a list of URLs is broken in n8n?**

Send the whole list in one HTTP Request node to the Plainprobe SEO & AI Readiness Audit Actor on Apify in status mode (run-sync-get-dataset-items endpoint, body {"mode": "status", "urls": [...]}) and get back one item per URL with the HTTP status, a verdict (ok (2xx), refused (401, 403, 429), broken (other 4xx), server_error (5xx), other or error (no HTTP answer)), the redirect chain, the final URL and isBroken. A Switch node on verdict then routes the dead links.

**Why not loop an HTTP Request node over each URL?**

It works for a few URLs, but each 404 or timeout stops the workflow unless you enable Continue On Fail, redirects are followed silently so you cannot audit them, and a server that answers 403 to bots looks exactly like a dead page. A dedicated checker keeps those cases apart and runs the URLs in parallel.

**How much does it cost?**

Status mode is not charged per URL: you pay only the standard Actor start event ($0.00005 per GB of memory per run) and the Apify compute of the run. Up to 1,000 URLs per run.

## Related tool

- [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
