Source: https://plainprobe.github.io/use-cases/find-missing-meta-descriptions/

Updated 23 December 2026

# Find Pages with Missing or Duplicate Meta Descriptions

Missing or duplicated meta descriptions let Google pick random snippets, which lowers clicks. On a big site you cannot open every page to check.

[Try it now on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-missing-meta-descriptions) Website SEO & AI Readiness Audit · $0.003 per one page fully audited · failed items are free

## How to do it, step by step

1. Enter the start URL and how many pages to audit.
2. Turn off link checking for a faster metadata-only audit.
3. Read `topFixes`: issues sorted by priority with the number of pages and example URLs.
4. Per page, `seo.description` and `seo.title` show the current values.

The exact input used for the example below:

```
{
  "urls": [
    {
      "url": "https://www.python.org"
    }
  ],
  "maxPagesPerSite": 10,
  "checkLinks": false
}
```

## Real result

Run `HyDs7M3cgfBHgyVBH` on 2026-12-05: status SUCCEEDED, 1 item(s), 2.8 s of run time. Output shortened for reading (long text cut with “…”).

10 pages audited in 0.6 s. Scores: overall 90, SEO 93, technical 90, links 100, AI readiness 80. Fixes in priority order:

- `SITEMAP_MISSING` (medium): Publish an XML sitemap and declare it in robots.txt (Sitemap: https://…/sitemap.xml).
- `CANONICAL_MISSING` (low, 10 page(s)): Add <link rel="canonical" href="…"> pointing to the preferred URL.
- `H1_MULTIPLE` (low, 7 page(s)): Keep a single <h1> (found 5).
- `LLMS_TXT_MISSING_OR_INVALID` (low): Publish /llms.txt (https://llmstxt.org) listing your key pages.
- `DUPLICATE_DESCRIPTIONS` (low): 1 meta description(s) are shared by several pages; write one per page.

```
[
  {
    "inputUrl": "https://www.python.org",
    "pagesAudited": 10,
    "scores": {
      "overall": 90,
      "seo": 93,
      "technical": 90,
      "links": 100,
      "aiReadiness": 80
    },
    "topFixes": [
      {
        "code": "SITEMAP_MISSING",
        "severity": "medium",
        "fix": "Publish an XML sitemap and declare it in robots.txt (Sitemap: https://…/sitemap.xml).",
        "scope": "site",
        "pages": null,
        "exampleUrls": [],
        "effort": "medium",
        "priority": 1
      },
      {
        "code": "CANONICAL_MISSING",
        "severity": "low",
        "fix": "Add <link rel=\"canonical\" href=\"…\"> pointing to the preferred URL.",
        "scope": "page",
        "pages": 10,
        "exampleUrls": [
          "https://www.python.org/",
          "https://www.python.org/jobs/",
          "https://www.python.org/community/irc/",
          "https://www.python.org/community/",
          "https://www.python.org/about/"
        ],
        "effort": "quick",
        "priority": 2
      },
      {
        "code": "H1_MULTIPLE",
        "severity": "low",
        "fix": "Keep a single <h1> (found 5).",
        "scope": "page",
        "pages": 7,
        "exampleUrls": [
          "https://www.python.org/",
          "https://www.python.org/community/irc/",
          "https://www.python.org/about/apps/",
          "https://www.python.org/about/quotes/",
          "https://www.python.org/psf-landing/"
        ],
        "effort": "quick",
        "priority": 3
      },
      {
        "code": "LLMS_TXT_MISSING_OR_INVALID",
        "severity": "low",
        "fix": "Publish /llms.txt (https://llmstxt.org) listing your key pages.",
        "scope": "site",
        "pages": null,
        "exampleUrls": [],
        "effort": "quick",
        "priority": 4
      },
      {
        "code": "DUPLICATE_DESCRIPTIONS",
        "severity": "low",
        "fix": "1 meta description(s) are shared by several pages; write one per page.",
        "scope": "site",
        "pages": null,
        "exampleUrls": [],
        "effort": "medium",
        "priority": 5
      }
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-missing-meta-descriptions)

## Official references

- [Google: meta descriptions](https://developers.google.com/search/docs/appearance/snippet): how Google picks the text under a result.

## Frequently asked questions

**How long should a meta description be?**

Roughly 120 to 160 characters; Google truncates longer ones on most screens.

**Does Google always use my description?**

No, but a unique, relevant one is used far more often than none.

**How are pages chosen?**

The start page first, then the internal pages it links to, up to your page limit.

## Related guides and tools

- [Find Missing Titles, H1s and Canonicals Across a Website](https://plainprobe.github.io/use-cases/find-duplicate-page-titles/)
- [SEO Audit API for Client Reports (JSON Scores and Fixes)](https://plainprobe.github.io/use-cases/seo-audit-api-for-client-reports/)
- [Website SEO & AI Readiness Audit: features, benchmark and prices](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
