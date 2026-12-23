Source: https://plainprobe.github.io/data/apify-actor-benchmarks/

Updated 23 December 2026

# Apify Actor benchmark data: success rate, speed and cost (December 2026)

Across the 20 most used Actors in 10 common categories (screenshots, PDF text, YouTube transcripts, contacts, sitemaps, SEO audits, tech stack, company data, URL status), the median share of successful public runs over 30 days was 97.8 %, from 77.4 % to 100 %. Our own head-to-head tests on identical inputs are in the second CSV file, with the method below.

## What does this page contain?

Two datasets you can download: a reliability and price snapshot of popular Apify Actors, and our head-to-head benchmark results.

- **Store reliability snapshot**: price, 30-day users and public run outcomes of 20 competing Actors, read from the public Apify Store API on 4 December 2026. [Download CSV](https://plainprobe.github.io/data/apify-store-snapshot-2026-12-04.csv).
- **Head-to-head benchmarks**: Plainprobe Actors and two alternatives run on the same inputs (50 YouTube videos, 50 websites, 100 websites, 20 PDFs…). [Download CSV](https://plainprobe.github.io/data/plainprobe-benchmarks-2026-12.csv).

## How reliable are the most used Apify Actors?

Most popular Actors finish the large majority of their runs; the lowest shares in this sample were apify/sitemap-extractor (77.4 %), euroscrape/france-companies (89.3 %), khadinakbar/broken-link-checker (94.5 %). A run counts as successful only when it ends with the status SUCCEEDED; aborted runs (often stopped by their user) count as unsuccessful.

| Actor | Category (our tool) | Users, 30 days | Public runs, 30 days | Successful | Price, Apify free plan |
| --- | --- | --- | --- | --- | --- |
| [johnvc/YoutubeTranscripts](https://apify.com/johnvc/YoutubeTranscripts) | youtube-transcript-ai | 8,145 | 234,296 | 99.8 % | $2.75 per 1,000 (video processed) |
| [vdrmota/contact-info-scraper](https://apify.com/vdrmota/contact-info-scraper) | website-contact-finder | 3,803 | 198,040 | 97.8 % | $2 per 1,000 (scraped page) |
| [starvibe/youtube-video-transcript](https://apify.com/starvibe/youtube-video-transcript) | youtube-transcript-ai | 2,716 | 347,240 | 99.9 % | $5 per 1,000 (result) |
| [apify/screenshot-url](https://apify.com/apify/screenshot-url) | website-screenshot-monitor | 2,049 | 128,302 | 96.4 % | No per-result fee (compute only) |
| [cheapapi/website-screenshot-api](https://apify.com/cheapapi/website-screenshot-api) | website-screenshot-monitor | 360 | 11,250 | 95.7 % | $0.89 per 1,000 (screenshot) |
| [automation-lab/website-contact-finder](https://apify.com/automation-lab/website-contact-finder) | website-contact-finder | 269 | 3,152 | 97.7 % | $0.9 per 1,000 (website scanned) |
| [josh99smith/pagespeed-insights-audit](https://apify.com/josh99smith/pagespeed-insights-audit) | website-seo-ai-readiness-audit | 161 | 731 | 99.6 % | $4 per 1,000 (page audited) |
| [memo23/pdf-text-extractor](https://apify.com/memo23/pdf-text-extractor) | document-to-markdown | 155 | 21,405 | 99.9 % | $5 per 1,000 (pdf processed) |
| [builtwith/builtwith-official-technology-scraper](https://apify.com/builtwith/builtwith-official-technology-scraper) | domain-tech-stack-intelligence | 148 | 80,112 | 100 % | $2 per 1,000 (result) |
| [automation-lab/pdf-text-extractor](https://apify.com/automation-lab/pdf-text-extractor) | document-to-markdown | 137 | 1,465 | 99.4 % | $3 per 1,000 (pdf extracted) |
| [smart-digital/complete-seo-audit-tool](https://apify.com/smart-digital/complete-seo-audit-tool) | website-seo-ai-readiness-audit | 79 | 369 | 97 % | $40 per 1,000 (page) |
| [scrapemint/website-tech-stack-detector](https://apify.com/scrapemint/website-tech-stack-detector) | domain-tech-stack-intelligence | 65 | 139 | 99.3 % | $10 per 1,000 (tech stack row) |
| [solidcode/northdata-scraper](https://apify.com/solidcode/northdata-scraper) | company-registry-lookup | 57 | 1,371 | 97.7 % | $4.75 per 1,000 (result) |
| [apify/sitemap-extractor](https://apify.com/apify/sitemap-extractor) | sitemap-url-extractor | 56 | 235 | 77.4 % | $0.5 per 1,000 (result) |
| [trev0n/northdata-scraper](https://apify.com/trev0n/northdata-scraper) | company-registry-lookup | 45 | 6,455 | 97.5 % | $2 per 1,000 (result) |
| [khadinakbar/broken-link-checker](https://apify.com/khadinakbar/broken-link-checker) | bulk-url-status-checker | 40 | 127 | 94.5 % | $1 per 1,000 (link checked) |
| [dltik/pappers-sirene-scraper](https://apify.com/dltik/pappers-sirene-scraper) | french-company-profile | 32 | 555 | 100 % | $8 per 1,000 (company fetched) |
| [boxbox10/sitemap-extractor](https://apify.com/boxbox10/sitemap-extractor) | sitemap-url-extractor | 27 | 1,251 | 97.4 % | No per-result fee (compute only) |
| [logiover/bulk-url-status-checker](https://apify.com/logiover/bulk-url-status-checker) | bulk-url-status-checker | 19 | 389 | 99.5 % | $2.5 per 1,000 (result) |
| [euroscrape/france-companies](https://apify.com/euroscrape/france-companies) | french-company-profile | 10 | 75 | 89.3 % | $4 per 1,000 (company) |

## How do Plainprobe Actors compare on identical inputs?

The comparisons of the Actors we still offer are on the [benchmarks page](https://plainprobe.github.io/benchmarks/), and all figures are in the CSV file. The tables below keep the results of Actors we have since retired: same inputs for every tool, run on Apify the same day.

### Company Registry Lookup (FR, NO, FI, EE + LEI): 20 companies in 4 countries, 1 December 2026

|  | Plainprobe | trev0n/northdata-scraper |
| --- | --- | --- |
| Correct legal entity returned | 20 / 20 | 9 / 20 (first result per name) |
| Run time for 20 companies | 9 s | 258 s (rate-limited by its source) |
| LEI attached | 16 / 20 | Not provided |
| Data source | Official registers + GLEIF | Third-party aggregator site |
| Price | $0.003 per company | $0.002 per row + $0.005 per run |

Same 20 company names (5 each in France, Norway, Finland and Estonia), run on Apify the same day. A larger run of 99 queries returned 92 records, typed all 6 invalid inputs and found 1 honest not-found (an absorbed company), in 92 s.

Where others do better: trev0n/northdata-scraper is cheaper per row and covers more countries, including Germany. It was run on names only, without its country filter.

### Document to Markdown & JSON (PDF, DOCX, PPTX, HTML, OCR): 20 public PDFs (502 pages), 1 December 2026

|  | Plainprobe | memo23/pdf-text-extractor |
| --- | --- | --- |
| Documents converted | 20 / 20 | 20 / 20 |
| Tables returned as Markdown / JSON | 118 | 0 |
| Text recovered on a two-column paper (LLaMA-2) | 47.4k words | 42.6k words |
| Run time for 20 PDFs | 56 s | 14 s |
| Price for these 20 PDFs | $0.08 + start | $0.105 |

Same 20 public PDFs (research papers, government forms, manuals), run on Apify the same day with default settings.

Where others do better: memo23/pdf-text-extractor is about 4 times faster because it extracts plain text only, without table detection or layout analysis.

### Domain Intelligence API: Tech Stack, DNS, SPF/DMARC, SSL, WHOIS: 20 public domains, 1 December 2026

|  | Plainprobe | scrapemint/website-tech-stack-detector | gazidev/bulk-dns-lookup |
| --- | --- | --- | --- |
| Domains answered | 20 / 20 | 14 / 20 | 20 / 20 |
| Technologies found | 46, each with evidence | 30 | Not provided (DNS only) |
| E-mail grade, SSL, RDAP, security headers | All four | None | E-mail only |
| Time for 20 domains | 5.6 s | 19.5 s | 5.5 s |
| Price for 20 domains | $0.06 | $0.19 | $0.02 |

Same 20 domains (github.com, bbc.co.uk, lemonde.fr, stripe.com, gov.uk, notion.so, ikea.com…), default settings, run on Apify the same day. A larger run of 103 inputs returned 100 reports and typed the 3 invalid inputs, in about 20 s.

Where others do better: scrapemint found Shopify on shopify.com and Amazon S3 on zalando.com where we found nothing; gazidev is cheaper if you only need DNS and e-mail records in bulk.

### Company Hiring Signals: open jobs by domain: 30 European and US companies, 4 December 2026

|  | Plainprobe | factpipe/ats-jobs-feed | fantastic-jobs/career-site-job-listing-api |
| --- | --- | --- | --- |
| Companies with jobs found | 26 / 30 | 25 / 30 | 17 / 30 |
| Time | 16 s | 144 s | 6 s |
| Cost for these 30 companies | $0.08 (3,197 jobs summarised) | $0.38 for 76 jobs | ~$38 to list all 3,197 jobs |

The same 30 company domains run once on the Apify platform.

Where others do better: job-listing tools cover career sites this one does not read (Workday, custom sites) and return full job descriptions. Plainprobe is cheaper for a company-level view: how many jobs, which roles, how recent.

## What method was used?

Public Store API readings for the snapshot, and identical inputs run the same day on Apify for the benchmarks.

1. Store snapshot: `GET https://api.apify.com/v2/acts/<username>~<name>` for each Actor, fields `stats.totalUsers30Days`, `stats.publicActorRunStats30Days`, `stats.actorReviewRating` and the current `pricingInfos` entry (free-plan price of the primary event). The script is published with the site source.
2. Benchmarks: same input list for every tool, default settings, run on Apify the same day; outputs checked with the same rules (for example, every phone number re-validated). Competitor prices were read on their public Store pages that day.
3. Limits: 30-day run stats include runs by every user, whatever their input; our own Actors are too new to have public runs by other users, so they are left out of the reliability table.

## Can I reuse this data?

Yes: the CSV files are free to reuse with a link to this page. Figures change every day; the date of each reading is in the files.

Sources: prices, users, ratings and run counts read on the public Apify Store API on 4 December 2026 ([CSV](https://plainprobe.github.io/data/apify-store-snapshot-2026-12-04.csv)); "in our test" figures come from the dated benchmark on each tool page. Prices are those of the Apify free plan; paid plans are often cheaper per result. Successful public runs count runs by all users of the Actor, including aborted ones as unsuccessful.
