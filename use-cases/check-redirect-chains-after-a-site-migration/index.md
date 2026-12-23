Source: https://plainprobe.github.io/use-cases/check-redirect-chains-after-a-site-migration/

Updated 23 December 2026

# Check Redirect Chains After a Site Migration

After a migration, old URLs must land on the right page in one 301. Chains (http → https → new path) waste crawl budget and slow users; loops and 404 endings lose traffic.

[Try it now on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-redirect-chains-after-a-site-migration) Website SEO & AI Readiness Audit · no per-URL charge · failed items are free

## How to do it, step by step

1. Set **Mode** to `status`.
2. Paste up to 1,000 URLs in **Websites to audit**.
3. Run. Each row has every hop in `redirects`, then `finalUrl` and its `httpStatus`.
4. Fix rows where `redirectCount` is above 1 or the final status is not 200.

The exact input used for the example below:

```
{
  "mode": "status",
  "urls": [
    "http://python.org",
    "http://www.wikipedia.org",
    "http://apify.com",
    "http://twitter.com",
    "http://docs.python.org/3/library/urllib2.html"
  ]
}
```

## Real result

Run `7kT866ovO5LP4nO9m` on 2026-12-23: status SUCCEEDED, 5 item(s), 3.2 s of run time. Output shortened for reading (long text cut with “…”).

4 `ok`, 1 `server_error`, 5 URLs in 3.2 s of run time.

The old Python docs URL needs two hops: http to https, then the new path. That is the chain to shorten.

```
[
  {
    "inputUrl": "http://python.org/",
    "httpStatus": 200,
    "verdict": "ok",
    "redirects": [
      {
        "url": "http://python.org/",
        "status": 301
      }
    ],
    "redirectCount": 1,
    "finalUrl": "https://www.python.org/"
  },
  {
    "inputUrl": "http://www.wikipedia.org/",
    "httpStatus": 200,
    "verdict": "ok",
    "redirects": [
      {
        "url": "http://www.wikipedia.org/",
        "status": 301
      }
    ],
    "redirectCount": 1,
    "finalUrl": "https://www.wikipedia.org/"
  },
  {
    "inputUrl": "http://apify.com/",
    "httpStatus": 200,
    "verdict": "ok",
    "redirects": [
      {
        "url": "http://apify.com/",
        "status": 301
      }
    ],
    "redirectCount": 1,
    "finalUrl": "https://apify.com/"
  },
  {
    "inputUrl": "http://twitter.com/",
    "httpStatus": 520,
    "verdict": "server_error",
    "redirects": [],
    "redirectCount": 0,
    "finalUrl": "http://twitter.com/"
  },
  {
    "inputUrl": "http://docs.python.org/3/library/urllib2.html",
    "httpStatus": 200,
    "verdict": "ok",
    "redirects": [
      {
        "url": "http://docs.python.org/3/library/urllib2.html",
        "status": 301
      },
      {
        "url": "https://docs.python.org/3/library/urllib2.html",
        "status": 301
      }
    ],
    "redirectCount": 2,
    "finalUrl": "https://docs.python.org/3/library/urllib.request.html"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-redirect-chains-after-a-site-migration)

## Official references

- [MDN: redirections in HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Guides/Redirections): permanent and temporary redirects.

## Frequently asked questions

**301 or 302?**

Each hop shows its status. Permanent moves should be 301 or 308.

**Does it follow JavaScript or meta refresh redirects?**

No, HTTP redirects only.

**Price?**

Status mode has no per-URL charge: only the Actor start, $0.00005, was charged for the run shown here.

## Related guides and tools

- [Bulk Check a List of URLs for 404 Errors](https://plainprobe.github.io/use-cases/bulk-check-404-errors-from-a-list/)
- [403 or 404? Tell a Blocked Link from a Dead Link](https://plainprobe.github.io/use-cases/blocked-link-or-dead-link/)
- [How to Check HTTP Status Codes and Redirects in Bulk](https://plainprobe.github.io/guides/check-http-status-and-redirects-in-bulk/)
- [Website SEO & AI Readiness Audit: features, benchmark and prices](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
