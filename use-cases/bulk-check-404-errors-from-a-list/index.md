Source: https://plainprobe.github.io/use-cases/bulk-check-404-errors-from-a-list/

Updated 23 December 2026

# Bulk Check a List of URLs for 404 Errors

Product feeds, link lists, citations and old campaigns accumulate dead URLs. Opening them one by one is slow; browser extensions stop at a few hundred.

[Try it now on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=bulk-check-404-errors-from-a-list) Website SEO & AI Readiness Audit · no per-URL charge · failed items are free

## How to do it, step by step

1. Set **Mode** to `status`.
2. Paste up to 1,000 URLs in **Websites to audit**.
3. Run, then filter `isBroken` = true, or `verdict` = `broken`.
4. Export as CSV and fix or remove the dead links.

The exact input used for the example below:

```
{
  "mode": "status",
  "urls": [
    "https://www.python.org/about/",
    "https://www.python.org/this-page-is-gone",
    "https://docs.python.org/3/library/os.html",
    "https://docs.python.org/3/library/nonexistent-module.html",
    "https://en.wikipedia.org/wiki/HTTP_404",
    "https://en.wikipedia.org/wiki/This_article_does_not_exist_xyz"
  ]
}
```

## Real result

Run `3jQOU5RucWzrZ89OU` on 2026-12-23: status SUCCEEDED, 6 item(s), 5.1 s of run time. Output shortened for reading (long text cut with “…”).

3 `ok`, 3 `broken`, 6 URLs in 5.1 s of run time.

```
[
  {
    "inputUrl": "https://www.python.org/about/",
    "httpStatus": 200,
    "verdict": "ok",
    "finalUrl": "https://www.python.org/about/",
    "isBroken": false
  },
  {
    "inputUrl": "https://www.python.org/this-page-is-gone",
    "httpStatus": 404,
    "verdict": "broken",
    "finalUrl": "https://www.python.org/this-page-is-gone",
    "isBroken": true
  },
  {
    "inputUrl": "https://docs.python.org/3/library/os.html",
    "httpStatus": 200,
    "verdict": "ok",
    "finalUrl": "https://docs.python.org/3/library/os.html",
    "isBroken": false
  },
  {
    "inputUrl": "https://docs.python.org/3/library/nonexistent-module.html",
    "httpStatus": 404,
    "verdict": "broken",
    "finalUrl": "https://docs.python.org/3/library/nonexistent-module.html",
    "isBroken": true
  },
  {
    "inputUrl": "https://en.wikipedia.org/wiki/HTTP_404",
    "httpStatus": 200,
    "verdict": "ok",
    "finalUrl": "https://en.wikipedia.org/wiki/HTTP_404",
    "isBroken": false
  },
  {
    "inputUrl": "https://en.wikipedia.org/wiki/This_article_does_not_exist_xyz",
    "httpStatus": 404,
    "verdict": "broken",
    "finalUrl": "https://en.wikipedia.org/wiki/This_article_does_not_exist_xyz",
    "isBroken": true
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=bulk-check-404-errors-from-a-list)

## Official references

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): the meaning of each status code.

## Frequently asked questions

**Can a missing page show as ok?**

Yes, when the site answers 200 for it, for example with a bot-check page or its home page. Open a few ok links by hand on sites you do not know.

**What is the difference between 404 and 410?**

404 means not found; 410 means gone on purpose.

**Price?**

Status mode has no per-URL charge: only the Actor start, $0.00005, was charged for the run shown here.

## Related guides and tools

- [403 or 404? Tell a Blocked Link from a Dead Link](https://plainprobe.github.io/use-cases/blocked-link-or-dead-link/)
- [Check Redirect Chains After a Site Migration](https://plainprobe.github.io/use-cases/check-redirect-chains-after-a-site-migration/)
- [Check Broken Links in Bulk in n8n: Status and Redirects](https://plainprobe.github.io/guides/check-broken-links-in-n8n/)
- [Website SEO & AI Readiness Audit: features, benchmark and prices](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
