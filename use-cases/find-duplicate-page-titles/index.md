Source: https://plainprobe.github.io/use-cases/find-duplicate-page-titles/

Updated 23 December 2026

# Find Missing Titles, H1s and Canonicals Across a Website

Templates break silently: one page type loses its title or canonical after a redesign, and nobody notices until rankings drop.

[Try it now on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-duplicate-page-titles) Website SEO & AI Readiness Audit · $0.003 per one page fully audited · failed items are free

## How to do it, step by step

1. Enter the home page or a section URL.
2. Audit 10 to 50 pages; start from a page that links to each template you want covered.
3. Look at `topFixes`: codes such as `TITLE_MISSING`, `H1_MISSING`, `CANONICAL_MISSING` with page counts and examples.
4. Fix the template, then rerun to confirm.

The exact input used for the example below:

```
{
  "urls": [
    {
      "url": "https://n8n.io"
    }
  ],
  "maxPagesPerSite": 10,
  "checkLinks": false
}
```

## Real result

Run `pk64pzX2tChCAYj9z` on 2026-12-05: status SUCCEEDED, 1 item(s), 2.4 s of run time. Output shortened for reading (long text cut with “…”).

10 pages audited in 0.7 s. Scores: overall 97, SEO 94, technical 100, links 100, AI readiness 97. Fixes in priority order:

- `TITLE_MISSING` (high, 1 page(s)): Add a <title> of 30 to 60 characters.
- `H1_MISSING` (medium, 1 page(s)): Add one <h1> that states the page topic.
- `META_DESCRIPTION_MISSING` (medium, 1 page(s)): Add <meta name="description"> of 70 to 160 characters.
- `CANONICAL_MISSING` (low, 1 page(s)): Add <link rel="canonical" href="…"> pointing to the preferred URL.
- `HTML_LANG_MISSING` (low, 1 page(s)): Set <html lang="…">.
- `OPEN_GRAPH_INCOMPLETE` (low, 1 page(s)): Add og:title and og:image for link previews.

```
[
  {
    "inputUrl": "https://n8n.io",
    "pagesAudited": 10,
    "scores": {
      "overall": 97,
      "seo": 94,
      "technical": 100,
      "links": 100,
      "aiReadiness": 97
    },
    "topFixes": [
      {
        "code": "TITLE_MISSING",
        "severity": "high",
        "fix": "Add a <title> of 30 to 60 characters.",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://n8n.io/llms.txt"
        ],
        "effort": "quick",
        "priority": 1
      },
      {
        "code": "H1_MISSING",
        "severity": "medium",
        "fix": "Add one <h1> that states the page topic.",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://n8n.io/llms.txt"
        ],
        "effort": "quick",
        "priority": 2
      },
      {
        "code": "META_DESCRIPTION_MISSING",
        "severity": "medium",
        "fix": "Add <meta name=\"description\"> of 70 to 160 characters.",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://n8n.io/llms.txt"
        ],
        "effort": "quick",
        "priority": 3
      },
      {
        "code": "CANONICAL_MISSING",
        "severity": "low",
        "fix": "Add <link rel=\"canonical\" href=\"…\"> pointing to the preferred URL.",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://n8n.io/llms.txt"
        ],
        "effort": "quick",
        "priority": 4
      },
      {
        "code": "HTML_LANG_MISSING",
        "severity": "low",
        "fix": "Set <html lang=\"…\">.",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://n8n.io/llms.txt"
        ],
        "effort": "quick",
        "priority": 5
      },
      {
        "code": "OPEN_GRAPH_INCOMPLETE",
        "severity": "low",
        "fix": "Add og:title and og:image for link previews.",
        "scope": "page",
        "pages": 1,
        "exampleUrls": [
          "https://n8n.io/llms.txt"
        ],
        "effort": "quick",
        "priority": 6
      }
    ],
    "siteIssues": []
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-duplicate-page-titles)

## Official references

- [Google: title links](https://developers.google.com/search/docs/appearance/title-link): how Google picks the title of a result.

## Frequently asked questions

**What are siteIssues?**

Problems that affect the whole site, such as a missing sitemap or duplicate descriptions across pages.

**Does it render JavaScript?**

It reads the HTML the server returns, as most crawlers first do.

**Is AI readiness included?**

Yes: llms.txt, AI crawler rules in robots.txt and structured data are scored too.

## Related guides and tools

- [Find Pages with Missing or Duplicate Meta Descriptions](https://plainprobe.github.io/use-cases/find-missing-meta-descriptions/)
- [SEO Audit API for Client Reports (JSON Scores and Fixes)](https://plainprobe.github.io/use-cases/seo-audit-api-for-client-reports/)
- [Website SEO & AI Readiness Audit: features, benchmark and prices](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing options? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
