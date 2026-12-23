Source: https://plainprobe.github.io/guides/check-core-web-vitals/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Check Core Web Vitals (LCP, INP, CLS) for Any URL

[Try Website SEO & AI Readiness Audit on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

Call the PageSpeed Insights API with the URL and strategy=mobile, then read loadingExperience.metrics for real-user field data (LCP, INP, CLS at the 75th percentile) and lighthouseResult for lab data. Good means LCP ≤ 2.5 s, INP ≤ 200 ms, CLS ≤ 0.1. Read field data first when it exists: on 2 December 2026, lab and field LCP gave different verdicts on 2 of 4 sites, and only field data shows INP.

## 1. One API call

```
curl -s "https://www.googleapis.com/pagespeedonline/v5/runPagespeed?url=https://www.python.org/&strategy=mobile&category=performance&key=YOUR_KEY" \
 | jq '{score: .lighthouseResult.categories.performance.score,
        field: .loadingExperience.metrics}'
```

The key is free from Google Cloud (enable “PageSpeed Insights API”). The call usually takes 10 to 60 seconds.

## 2. Field data vs lab data

`loadingExperience.metrics` holds field data from the Chrome UX Report: the 75th percentile of real visits over 28 days, with a category FAST, AVERAGE or SLOW. `lighthouseResult` holds one lab run on a simulated mid-range phone with a throttled network. In field data, CLS is multiplied by 100 (a value of 1 means 0.01).

## 3. Real results, 2 December 2026

| Site (mobile) | Lab score | Lab LCP | Field LCP | Field INP | Field CLS |
| --- | --- | --- | --- | --- | --- |
| python.org | 89 | 3.5 s | 1.3 s | 87 ms | 0.00 |
| lemonde.fr | 70 | 6.6 s | 1.1 s | 151 ms | 0.01 |
| apify.com | 73 | 2.0 s | 2.4 s | 368 ms | 0.02 |
| stripe.com | 49 | 5.0 s | 4.3 s | 359 ms | 0.00 |

python.org and lemonde.fr miss the LCP threshold in the lab but pass all three metrics with real users. apify.com and stripe.com fail INP in the field (over 200 ms), and stripe.com also has a poor field LCP (over 4 s), which no lab score shows on its own. Lab and field can disagree in both directions: read the field data first, then use the lab report to find the cause.

## 4. What to fix first

- **LCP**: deliver the main image or heading early (preload it, no lazy-loading above the fold, faster server response).
- **INP**: break up long JavaScript tasks and defer third-party scripts.
- **CLS**: give images, ads and embeds a fixed size.

## 5. Many sites at once

[Plainprobe Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) can add PageSpeed Insights data (field LCP, INP, CLS and lab metrics) for each site's start page, next to SEO and AI-crawler checks, as JSON. On 1 December 2026 it measured 19 of 20 public sites, all 19 with field data. The check costs $0.005 per site, charged only when it succeeds.

## Limits to keep in mind

- Field data needs enough Chrome traffic; small sites get lab data only.
- Lab results vary by a few points from run to run.
- The audit measures the start page only, not every page.

## Official references

- [Web Vitals, by Google](https://web.dev/articles/vitals): definitions and thresholds of LCP, INP and CLS.

## Frequently asked questions

**What are good Core Web Vitals values?**

At the 75th percentile of real visits: LCP at most 2.5 s, INP at most 200 ms and CLS at most 0.1. A page passes when all three are good.

**Why is my Lighthouse score low when field data is good?**

Lighthouse loads the page once on a simulated slow phone and network. Field data (CrUX) comes from real Chrome users over 28 days. Google ranks on field data, so trust it when it exists.

**Does every page have field data?**

No. CrUX only reports pages and origins with enough Chrome traffic. Small sites often get lab data only, which is still useful to find problems.

**Is the PageSpeed Insights API free?**

Yes, with a free Google Cloud API key and a daily quota. Each call takes about 10 to 60 seconds because Lighthouse runs on Google's side.

## Related tool

- [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
