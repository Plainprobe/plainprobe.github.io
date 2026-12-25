Source: https://plainprobe.github.io/benchmarks/

Updated 25 December 2026

# Benchmarks

How Plainprobe tools compare with the most used alternatives on the Apify Store, measured by us on the same inputs, with the date and the method. Where another tool does better, we say so. The [reliability figures of popular Apify Actors](https://plainprobe.github.io/data/apify-actor-benchmarks/) can be downloaded as CSV. Raw data and scripts are kept with each tool's source. All figures as CSV: [benchmark data](https://plainprobe.github.io/data/apify-actor-benchmarks/); side-by-side choice: [comparison](https://plainprobe.github.io/compare/).

## How does Company Enrichment by Domain compare?

Measured on 30 European company websites, 5 December 2026. Company number or VAT confirmed by an official source: Plainprobe 14 / 30, foxlabs/company-enrichment 0 (not provided), haketa/impressum-legal-notice-extractor 0 (copied, not checked); Rows describing a different company: Plainprobe 0, foxlabs/company-enrichment 5 / 30, haketa/impressum-legal-notice-extractor 2 / 30.

Benchmark: 30 European company websites, 5 December 2026

|  | Plainprobe | foxlabs/company-enrichment | haketa/impressum-legal-notice-extractor |
| --- | --- | --- | --- |
| Company number or VAT confirmed by an official source | 14 / 30 | 0 (not provided) | 0 (copied, not checked) |
| Rows describing a different company | 0 | 5 / 30 | 2 / 30 |
| Rows with a legal name | 21 / 30 | 30 / 30 | 10 / 30 |
| Websites with a public e-mail | 22 / 30 | Not provided | 11 / 30 |
| Price per 1,000 | $5.00 per enriched company, misses free | $1.00 per record | $2.50 per row |

Same 30 websites (France, Germany, Norway, Finland, Netherlands, Belgium, Italy, Spain), each tool with its default settings, run the same hour on 5 December 2026. Every name was checked against the domain it came from.

Where others do better: foxlabs/company-enrichment returns a name for every query and adds headcount, revenue and funding estimates from a commercial directory, which Plainprobe does not provide, and it costs less per row. Plainprobe returns fewer legal names because it only reports what the website or an official source states. Also measured on the same 30 websites: datagleaner/company-enrichment-by-domain, an Actor with a similar name, returned 7 legal names, 13 websites with an e-mail and no company or VAT number, for $2 per 1,000 enriched rows; it adds logos and social profiles.

[Tool details →](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

## How does Website Screenshot & Visual Change Monitor compare?

Measured on 100 public websites, 1 December 2026. Reachable sites captured: Plainprobe 89 / 89, apify/screenshot-url 88 / 89, cheapapi/website-screenshot-api 87 / 89; Sites that block automated browsers (11): Plainprobe Detected, typed error, not charged, apify/screenshot-url 3 returned as normal screenshots of the block page, 8 missing, cheapapi/website-screenshot-api All 11 returned as normal screenshots.

Benchmark: 100 public websites, 1 December 2026

|  | Plainprobe | apify/screenshot-url | cheapapi/website-screenshot-api |
| --- | --- | --- | --- |
| Reachable sites captured | 89 / 89 | 88 / 89 | 87 / 89 |
| Sites that block automated browsers (11) | Detected, typed error, not charged | 3 returned as normal screenshots of the block page, 8 missing | All 11 returned as normal screenshots |
| Unexplained errors | 0 | 9 URLs with no result and no error | 0 |
| Time for 100 URLs | 7.6 min | 34.9 min | 29.2 min |
| Price per 1,000 viewport screenshots | $2.00 (compute included) | Free Actor; about $2.96 of compute | $0.89 |
| Change monitoring | Yes (pixels and text) | No | No |

Same list of 100 varied public websites (documentation, news, government, e-commerce, developer tools) for every tool, run on Apify with 2 GB of memory and default settings. Competitor prices read on their public Store pages the same day.

Where others do better: apify/screenshot-url is maintained by Apify and has no per-result fee; cheapapi/website-screenshot-api is about twice as cheap per screenshot. Choose Plainprobe when you need block-page detection, typed uncharged errors or visual change monitoring.

[Tool details →](https://plainprobe.github.io/tools/website-screenshot/)

## How does Website SEO & AI Readiness Audit compare?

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

[Tool details →](https://plainprobe.github.io/tools/website-seo-ai-audit/)

## How does Sitemap URL Extractor: All URLs, lastmod, hreflang compare?

Measured on 5 public sites, 1 December 2026. Sitemap URLs found: Plainprobe 1,191 / 1,191, apify/sitemap-extractor 1,191 / 1,191; Non-sitemap URLs mixed in: Plainprobe 0, apify/sitemap-extractor 5,865.

Benchmark: 5 public sites, 1 December 2026

|  | Plainprobe | apify/sitemap-extractor |
| --- | --- | --- |
| Sitemap URLs found | 1,191 / 1,191 | 1,191 / 1,191 |
| Non-sitemap URLs mixed in | 0 | 5,865 |
| Sites with no sitemap | Explicit error row, free | Empty, no error |
| Fields per URL | lastmod, changefreq, priority, images, hreflang | URL only |
| Time | 2.9 s | 24 s (stopped at cap) |

Same 5 sites (python.org, ovh.com, djangoproject.com, rust-lang.org, debian.org), default settings, run on Apify the same day. The other tool was stopped at a $0.25 cap. Sitemap counts were checked by hand with curl.

Where the other tool does more: it also follows links found in HTML pages, which helps if you want a crawl rather than a sitemap inventory. On ovh.com, pages ending in .xml are HTML pages, and parsing them as sitemaps produced 5,865 extra URLs.

[Tool details →](https://plainprobe.github.io/tools/sitemap-url-extractor/)

## How does YouTube Transcript for AI: RAG Chunks, Chapters, SRT compare?

Measured on 50 YouTube videos in 7 languages, 4 December 2026. Transcripts returned: Plainprobe 41 / 50 (all that exist), johnvc/YoutubeTranscripts 19 / 50 with defaults (English only); 41 with 10 languages set, starvibe/youtube-video-transcript 40 / 50; In the language actually spoken: Plainprobe 41 / 41, johnvc/YoutubeTranscripts 19 / 19, starvibe/youtube-video-transcript 29 / 40 (11 in Arabic, Albanian, Chinese, Afrikaans or English instead).

50 YouTube videos in 7 languages, 4 December 2026

|  | Plainprobe | johnvc/YoutubeTranscripts | starvibe/youtube-video-transcript |
| --- | --- | --- | --- |
| Transcripts returned | 41 / 50 (all that exist) | 19 / 50 with defaults (English only); 41 with 10 languages set | 40 / 50 |
| In the language actually spoken | 41 / 41 | 19 / 19 | 29 / 40 (11 in Arabic, Albanian, Chinese, Afrikaans or English instead) |
| Compute time per video | 0.6 s | 1.4 s (2.3 s with 10 languages) | 2.9 s plus one run start per video |
| Price per 1,000 transcripts | $2.00 | $2.75 | $5.00 |
| Metadata fields filled | 91 % | 71 % | 85 % |
| RAG chunks, chapters, deep links | Yes | No | No |

Same 50 videos for every tool (40 from 10 searches in French, Spanish, German, Japanese, Hindi and English, 8 from Veritasium and an auto-dubbed Coding Train playlist, 1 classic, 1 non-existent ID), run on Apify with 256 MB and default settings. Prices read on the public Store pages the same day. 9 videos have no captions at all, confirmed by every tool.

Where others do better: johnvc/YoutubeTranscripts offers translation, which YouTube usually refuses to this tool (6 of 30 requests succeeded on 23 December 2026), and it is right on every video once you list the languages in advance. Choose Plainprobe when you do not know the language beforehand, need RAG chunks, or process playlists and channels.

[Tool details →](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

## How does Website Contact & Email Finder: Emails, Phones, Socials compare?

Measured on 50 small-business websites in 6 countries, 4 December 2026. Websites with a valid e-mail: Plainprobe 37 / 50, vdrmota/contact-info-scraper 35 / 50, automation-lab/website-contact-finder 35 / 50; Websites with a valid phone: Plainprobe 41 / 50, vdrmota/contact-info-scraper 40 / 50, automation-lab/website-contact-finder 32 / 50.

50 small-business websites in 6 countries, 4 December 2026

|  | Plainprobe | vdrmota/contact-info-scraper | automation-lab/website-contact-finder |
| --- | --- | --- | --- |
| Websites with a valid e-mail | 37 / 50 | 35 / 50 | 35 / 50 |
| Websites with a valid phone | 41 / 50 | 40 / 50 | 32 / 50 |
| Websites with social profiles | 36 / 50 | 34 / 50 | 34 / 50 |
| Phone lines that are valid numbers | 100 % | 36 % | 77 % |
| Time for 50 websites | 22 s | 581 s | 429 s |
| Cost for 50 websites | $0.14 | $0.90 | $0.21 |

Same 50 websites for every tool (plumbers in Lyon, employment lawyers in Munich and Madrid, dentists in Chicago, accountants in Manchester, trattorias in Rome), about 10 pages per site, run on Apify. Every e-mail and phone of every tool re-checked with the same rules: syntax, placeholder filter and mail-server lookup for e-mails, libphonenumber validity for phones.

Where others do better: vdrmota/contact-info-scraper found contacts on one more website (46 against 45), because it reads two sites that answer automated visitors with a captcha; Plainprobe reports them as blocked, free, and does not bypass such protections. vdrmota also offers paid lead enrichment.

[Tool details →](https://plainprobe.github.io/tools/website-contact-finder/)

## How does URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG compare?

Measured on 30 public URLs, 4 December 2026. Pages with content: Plainprobe 25 / 30, apify/web-fetch 30 / 30, apify/rag-web-browser 25 / 30; Time for 30 URLs: Plainprobe 16 s, apify/web-fetch 136 s, apify/rag-web-browser 135 s.

Benchmark: 30 public URLs, 4 December 2026

|  | Plainprobe | apify/web-fetch | apify/rag-web-browser |
| --- | --- | --- | --- |
| Pages with content | 25 / 30 | 30 / 30 | 25 / 30 |
| Time for 30 URLs | 16 s | 136 s | 135 s |
| Price per 1,000 pages | $1.00 (failures free) | $1.50 | $2.28 |

The same 30 URLs (articles, docs, product pages, JavaScript sites) run once on the Apify platform with each tool's default settings.

Where others do better: apify/web-fetch returned content for all 30 URLs. The 5 pages Plainprobe missed answered with a bot challenge, a 403 or a robots.txt refusal; Plainprobe reports them as free errors and does not bypass such protections.

[Tool details →](https://plainprobe.github.io/tools/url-to-markdown/)
