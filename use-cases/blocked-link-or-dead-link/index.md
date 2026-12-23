Source: https://plainprobe.github.io/use-cases/blocked-link-or-dead-link/

Updated 23 December 2026

# 403 or 404? Tell a Blocked Link from a Dead Link

Many sites answer automated checks with 403, 429 or a 999 code. A naive checker reports them as broken, and you delete links that work fine for people.

[Try it now on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=blocked-link-or-dead-link) Website SEO & AI Readiness Audit · no per-URL charge · failed items are free

## How to do it, step by step

1. Set **Mode** to `status`.
2. Paste up to 1,000 URLs in **Websites to audit**.
3. Treat `broken` as dead: fix or remove.
4. Treat `refused` as unknown: open it in a browser, the page is often alive.
5. Retry `server_error` later before acting.

The exact input used for the example below:

```
{
  "mode": "status",
  "urls": [
    "https://www.linkedin.com/company/apify",
    "https://www.zillow.com/",
    "https://www.reddit.com/r/n8n/",
    "https://httpbin.org/status/404",
    "https://httpbin.org/status/503"
  ]
}
```

## Real result

Run `V1TwTMgWzAStJE14x` on 2026-12-23: status SUCCEEDED, 5 item(s), 2.7 s of run time. Output shortened for reading (long text cut with “…”).

2 `ok`, 1 `refused`, 1 `broken`, 1 `server_error`, 5 URLs in 2.7 s of run time.

Reddit refused the checker (403) while httpbin's test page is truly missing (404): two different verdicts.

```
[
  {
    "inputUrl": "https://www.linkedin.com/company/apify",
    "httpStatus": 200,
    "verdict": "ok",
    "isBroken": false
  },
  {
    "inputUrl": "https://www.zillow.com/",
    "httpStatus": 200,
    "verdict": "ok",
    "isBroken": false
  },
  {
    "inputUrl": "https://www.reddit.com/r/n8n/",
    "httpStatus": 403,
    "verdict": "refused",
    "isBroken": true
  },
  {
    "inputUrl": "https://httpbin.org/status/404",
    "httpStatus": 404,
    "verdict": "broken",
    "isBroken": true
  },
  {
    "inputUrl": "https://httpbin.org/status/503",
    "httpStatus": 503,
    "verdict": "server_error",
    "isBroken": true
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=blocked-link-or-dead-link)

## Official references

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): the meaning of each status code.

## Frequently asked questions

**Why do some sites return 403 to checkers?**

Anti-bot systems refuse requests that do not look like a browser session. The page may well exist.

**Will the checker try to get past the block?**

No. It reports the refusal.

**Price?**

Status mode has no per-URL charge: only the Actor start, $0.00005, was charged for the run shown here.

## Related guides and tools

- [Bulk Check a List of URLs for 404 Errors](https://plainprobe.github.io/use-cases/bulk-check-404-errors-from-a-list/)
- [Check Redirect Chains After a Site Migration](https://plainprobe.github.io/use-cases/check-redirect-chains-after-a-site-migration/)
- [Find Broken Links on a Website, and Which Errors Matter](https://plainprobe.github.io/guides/find-broken-links-on-a-website/)
- [Website SEO & AI Readiness Audit: features, benchmark and prices](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
