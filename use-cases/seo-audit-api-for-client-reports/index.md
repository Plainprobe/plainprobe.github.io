Source: https://plainprobe.github.io/use-cases/seo-audit-api-for-client-reports/

Updated 23 December 2026

# SEO Audit API for Client Reports (JSON Scores and Fixes)

Agencies produce the same audit every month for every client. Desktop crawlers need a person to click; you want an API that returns scores and a fix list you can drop into a report template.

[Try it now on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=seo-audit-api-for-client-reports) Website SEO & AI Readiness Audit · $0.003 per one page fully audited · failed items are free

## How to do it, step by step

1. Call the Actor with the client's URL and a page limit (5 to 50).
2. Store `scores` (overall, seo, technical, links, aiReadiness) per month to show trends.
3. Paste `topFixes` into the report: each has a plain-English fix, severity, effort and priority.
4. Schedule it monthly per client in Apify, or trigger it from n8n.

The exact input used for the example below:

```
{
  "urls": [
    {
      "url": "https://ghost.org"
    }
  ],
  "maxPagesPerSite": 5,
  "checkLinks": true
}
```

## Real result

Run `BTjXyuYnjjUbCUtVa` on 2026-12-05: status SUCCEEDED, 1 item(s), 2.8 s of run time. Output shortened for reading (long text cut with “…”).

5 pages audited in 1.1 s. Scores: overall 94, SEO 98, technical 100, links 100, AI readiness 79. Fixes in priority order:

- `H1_MULTIPLE` (low, 2 page(s)): Keep a single <h1> (found 2).
- `LLMS_TXT_MISSING_OR_INVALID` (low): Publish /llms.txt (https://llmstxt.org) listing your key pages.
- `IMG_ALT_MISSING` (low, 1 page(s)): Add alt text to 1 image(s).

```
[
  {
    "inputUrl": "https://ghost.org",
    "status": "ok",
    "pagesAudited": 5,
    "scores": {
      "overall": 94,
      "seo": 98,
      "technical": 100,
      "links": 100,
      "aiReadiness": 79
    },
    "topFixes": [
      {
        "code": "H1_MULTIPLE",
        "severity": "low",
        "fix": "Keep a single <h1> (found 2).",
        "scope": "page",
        "pages": 2,
        "exampleUrls": [
          "https://ghost.org/publishers/",
          "https://ghost.org/creators/"
        ],
        "effort": "quick",
        "priority": 1
      },
      {
        "code": "LLMS_TXT_MISSING_OR_INVALID",
        "severity": "low",
        "fix": "Publish /llms.txt (https://llmstxt.org) listing your key pages.",
        "scope": "site",
        "pages": null,
        "exampleUrls": [],
        "effort": "quick",
        "priority": 2
      },
      {
        "code": "IMG_ALT_MISSING",
        "severity": "low",
        "fix": "Add alt text to 1 image(s).",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://ghost.org/"
        ],
        "effort": "medium",
        "priority": 3
      }
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=seo-audit-api-for-client-reports)

## Frequently asked questions

**Can I white-label the output?**

Yes; it is raw JSON, so you design the report.

**Core Web Vitals?**

Turn on the performance check with your PageSpeed API key.

**How long does an audit take?**

A few seconds for 5 to 10 pages (1.1 s for the 5 pages below).

## Related guides and tools

- [Find Pages with Missing or Duplicate Meta Descriptions](https://plainprobe.github.io/use-cases/find-missing-meta-descriptions/)
- [Find Missing Titles, H1s and Canonicals Across a Website](https://plainprobe.github.io/use-cases/find-duplicate-page-titles/)
- [Is Your Website Ready for AI Crawlers? robots.txt & llms.txt](https://plainprobe.github.io/guides/ai-crawler-readiness/)
- [Website SEO & AI Readiness Audit: features, benchmark and prices](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
