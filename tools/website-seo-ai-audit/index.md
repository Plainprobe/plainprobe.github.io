Source: https://plainprobe.github.io/tools/website-seo-ai-audit/

Updated 23 December 2026

# Website SEO & AI Readiness Audit

[Try it on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/website-seo-ai-audit/#for-ai-agents)

Plainprobe Website SEO & AI Readiness Audit is a pay-per-page tool on the Apify platform that audits many websites in one run: on-page SEO, technical issues, broken links and AI readiness (which AI crawlers robots.txt allows, llms.txt, content visible without JavaScript). Each site gets five scores out of 100 and a list of fixes ranked by severity and effort. It costs $0.003 per audited page; blocked or unreachable sites are never charged.

**Switching from josh99smith/pagespeed-insights-audit or smart-digital/complete-seo-audit-tool?** Keep your input and your automation: startUrls, maxPages, strategy and apiKey are understood, with url, success and overallScore in each result. Only the Actor ID changes in n8n, Make or your code.  ![Real example output of Website SEO & AI Readiness Audit](https://plainprobe.github.io/assets/hero/website-audit-suite-hero.webp)

## What does Website SEO & AI Readiness Audit return?

Website SEO & AI Readiness Audit returns one JSON item per page, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Five scores | Overall, SEO, technical, links and AI readiness, each out of 100, with the formula published |
| --- | --- |
| Ranked fixes | Every problem ranked by severity x effort, with the fix in plain English and example URLs |
| AI readiness | robots.txt rules for 20 AI crawlers and agents (GPTBot, ClaudeBot, PerplexityBot, Google-Extended, Amazonbot, DuckAssistBot, MistralAI-User…); llms.txt present and valid; content that needs JavaScript; answer-engine signals |
| SEO and technical | Title, description, H1, canonical, noindex, lang, alt text, Open Graph, JSON-LD validity, hreflang, sitemap, duplicates, sitemap pages not linked from audited pages, redirect chains |
| Links | Broken links, up to 50 per page |
| Core Web Vitals (optional) | Google PageSpeed Insights data for each site's start page: real-user LCP, INP and CLS when Google has them, plus lab metrics. Tested on 20 sites: 19 measured, all with real-user data |

## How does it perform against the most used alternatives?

Measured on 40 public websites, 1 December 2026. Sites with a result: Plainprobe 40 / 40, logiover/website-seo-audit-crawler 39 / 40, fayoussef/seo-geo-aeo-audit 38 / 40; Many sites in one run: Plainprobe Yes, logiover/website-seo-audit-crawler Yes, fayoussef/seo-geo-aeo-audit No (one site per run).

Benchmark: 40 public websites, 1 December 2026

|  | Plainprobe | logiover/website-seo-audit-crawler | fayoussef/seo-geo-aeo-audit |
| --- | --- | --- | --- |
| Sites with a result | 40 / 40 | 39 / 40 | 38 / 40 |
| Many sites in one run | Yes | Yes | No (one site per run) |
| Total time | 57.6 s | 41.0 s | 174.2 s (40 runs) |
| Price per page | $0.003 | about $0.0095 | $0.0045 |
| AI-crawler robots.txt and llms.txt checks | Yes | No | Yes |
| Broken-link check | Yes | No | Yes |
| Fixes ranked by severity x effort | Yes | No | Top issues list |

Same 40 public websites for every tool (home page only, broken-link check on, 1 GB of memory), run on Apify. Prices measured from the runs or read on the public Store pages the same day. A larger run of our tool on 99 websites (up to 5 pages each) audited 87 of 89 reachable sites (97.8 %), 385 pages in 5 min 43 s.

Where others do better: logiover/website-seo-audit-crawler was faster on this batch (41 s against 57.6 s); fayoussef/seo-geo-aeo-audit also scores answer-engine signals, which Plainprobe reports without scoring.

Public reliability of those alternatives (Apify API, runs that failed, timed out or were aborted over the last 30 days, 4 December 2026): josh99smith/pagespeed-insights-audit 0.4 % of 731 runs, smart-digital/complete-seo-audit-tool 3.0 % of 369 runs.

## Which option should you choose?

The most used alternatives on the Apify Store are josh99smith/pagespeed-insights-audit (161 users in the last 30 days) and smart-digital/complete-seo-audit-tool (79). Pick josh99smith/pagespeed-insights-audit for Lighthouse and Core Web Vitals scores in bulk; smart-digital/complete-seo-audit-tool for full SEO audit of one site; Plainprobe for SEO plus AI-crawler readiness across many sites.

| Option | Price, Apify free plan | Users, last 30 days | Best for |
| --- | --- | --- | --- |
| [plainprobe/website-seo-ai-readiness-audit](https://apify.com/plainprobe/website-seo-ai-readiness-audit) (ours) | $3 per 1,000 (page audited) | 0 | SEO plus AI-crawler readiness across many sites |
| [josh99smith/pagespeed-insights-audit](https://apify.com/josh99smith/pagespeed-insights-audit) | $4 per 1,000 (page audited) | 161 | Lighthouse and Core Web Vitals scores in bulk |
| [smart-digital/complete-seo-audit-tool](https://apify.com/smart-digital/complete-seo-audit-tool) | $40 per 1,000 (page) | 79 | Full SEO audit of one site |

Strengths, weaknesses and success rates of each option: [full comparison](https://plainprobe.github.io/compare/#website-seo-ai-audit).

## When should you use it, and when not?

Use it for auditing a portfolio of client or company websites at once and similar jobs; do not use it for sites that require a login.

- Auditing a portfolio of client or company websites at once
- Checking whether ChatGPT, Claude or Perplexity crawlers can read a site
- Giving an AI agent a short, ranked to-do list for a website
- Recurring audits with an Apify schedule to catch regressions

### When not to use it

- Sites that require a login
- Full-site performance crawls (Core Web Vitals are measured on the start page only)

## How much does it cost?

$0.003 per page (one page fully audited), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `page_audited` | One page fully audited | **$0.003** |
| `performance_check` | Core Web Vitals for one site's start page (optional, only when it succeeds) | **$0.005** |
| `Actor start` | Once per run (per GB of memory) | **$0.00005** |

Blocked, unreachable and invalid sites are never charged. 1,000 audited pages cost $3, platform compute included.

**Compared with the most used alternatives** (public Store prices, 4 December 2026): josh99smith/pagespeed-insights-audit $4.00 per 1,000 PageSpeed audits and smart-digital/complete-seo-audit-tool $40.00 per 1,000 pages.

**Launch offer:** your first 25 audited pages are free on every Apify account until 31 January 2027.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "urls": [
    {
      "url": "https://www.python.org"
    }
  ],
  "maxPagesPerSite": 5,
  "checkLinks": true
}
```

### Output (one item per result, shortened)

```
{
  "inputUrl": "https://python.org",
  "status": "ok",
  "pagesAudited": 1,
  "scores": {
    "overall": 90,
    "seo": 92,
    "technical": 90,
    "links": 100,
    "aiReadiness": 80
  },
  "topFixes": [
    {
      "code": "SITEMAP_MISSING",
      "severity": "medium",
      "effort": "medium",
      "priority": 1,
      "fix": "Publish an XML sitemap and declare it in robots.txt."
    }
  ],
  "error": null
}
```

## How do I call it from code, an AI agent or n8n?

Call the Apify API with your token, connect an MCP client to the Apify MCP server, or import the ready n8n workflow.

**API** (returns the results directly):

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~website-seo-ai-readiness-audit/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"urls": [{"url": "https://www.python.org"}], "maxPagesPerSite": 5, "checkLinks": true}'
```

**AI agents (MCP)**: connect any MCP client (Claude, Cursor, VS Code and others) to the Apify MCP server with this tool enabled: `https://mcp.apify.com?tools=plainprobe/website-seo-ai-readiness-audit`. See [For AI agents](https://plainprobe.github.io/for-ai-agents/).

**No-code**: [ready-to-import n8n workflow](https://plainprobe.github.io/templates/n8n/website-seo-ai-audit.json), and Make or Zapier through their Apify integrations (Run Actor, then Get dataset items): [setup in 3 steps](https://plainprobe.github.io/integrations/).

**Code and agents**: LangChain `ApifyActorsTool`, CrewAI or plain Python with `apify-client`: [tested examples](https://plainprobe.github.io/integrations/langchain/).

## What do people often ask?

**Does it render JavaScript?**

No. It reads the HTML that search engines and most AI crawlers receive first, which keeps it fast and cheap. Pages whose content only appears after JavaScript are flagged.

**How is the AI readiness score computed?**

40 x the share of major AI crawlers allowed by robots.txt, plus 40 x the visible text available without JavaScript (capped at 300 words), plus 20 for a valid llms.txt.

**Does it bypass bot protection?**

No. Sites that refuse automated clients are returned as SITE_BLOCKED and are not charged.

**What does 1,000 pages cost?**

$3 for 1,000 audited pages plus a tiny start fee per run; platform compute is included.

Guide: [Is Your Website Ready for AI Crawlers? robots.txt & llms.txt](https://plainprobe.github.io/guides/ai-crawler-readiness/)

Guide: [Find All Pages of a Website: Sitemap, robots.txt, Bulk](https://plainprobe.github.io/guides/find-all-pages-of-a-website/)

Guide: [Find Broken Links on a Website, and Which Errors Matter](https://plainprobe.github.io/guides/find-broken-links-on-a-website/)

Guide: [How to Check HTTP Status Codes and Redirects in Bulk](https://plainprobe.github.io/guides/check-http-status-and-redirects-in-bulk/)

Guide: [Check if a Website Is Down: Status, DNS, SSL, Timeouts](https://plainprobe.github.io/guides/check-if-a-website-is-down/)

Guide: [How to Check SSL Certificate Expiry (One Site or Hundreds)](https://plainprobe.github.io/guides/check-ssl-certificate-expiry/)

Guide: [How to Check Website Security Headers (HSTS, CSP)](https://plainprobe.github.io/guides/check-website-security-headers/)

Guide: [Create and Check an llms.txt File, With Real Examples](https://plainprobe.github.io/guides/create-llms-txt-file/)

Guide: [Test a robots.txt File: Allow, Disallow, AI Crawlers](https://plainprobe.github.io/guides/test-robots-txt/)

Guide: [How to Check Core Web Vitals (LCP, INP, CLS) for Any URL](https://plainprobe.github.io/guides/check-core-web-vitals/)

Guide: [Check Broken Links in Bulk in n8n: Status and Redirects](https://plainprobe.github.io/guides/check-broken-links-in-n8n/)

[Try it on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [Check Redirect Chains After a Site Migration](https://plainprobe.github.io/use-cases/check-redirect-chains-after-a-site-migration/)
- [Bulk Check a List of URLs for 404 Errors](https://plainprobe.github.io/use-cases/bulk-check-404-errors-from-a-list/)
- [403 or 404? Tell a Blocked Link from a Dead Link](https://plainprobe.github.io/use-cases/blocked-link-or-dead-link/)
- [Find Pages with Missing or Duplicate Meta Descriptions](https://plainprobe.github.io/use-cases/find-missing-meta-descriptions/)
- [Find Missing Titles, H1s and Canonicals Across a Website](https://plainprobe.github.io/use-cases/find-duplicate-page-titles/)
- [SEO Audit API for Client Reports (JSON Scores and Fixes)](https://plainprobe.github.io/use-cases/seo-audit-api-for-client-reports/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
