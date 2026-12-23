Source: https://plainprobe.github.io/use-cases/detect-wordpress-or-shopify-in-bulk/

Updated 23 December 2026

# Detect Which Websites Use WordPress or Shopify (Bulk Check)

Agencies and plugin or theme sellers target sites by platform. You need to know, for each domain in a list, whether it runs WordPress, Shopify or something else.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=detect-wordpress-or-shopify-in-bulk) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Paste the domains in **Websites or domains**.
2. Keep **Include domain and tech profile** on.
3. Filter `technologies` on category `CMS` or `E-commerce`.
4. No match means nothing was detected, not that the site has no CMS.

The exact input used for the example below:

```
{
  "websites": [
    "techcrunch.com",
    "kyliecosmetics.com",
    "bbc.co.uk",
    "wired.com"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `w825tffKALjxvX02Q` on 2026-12-23: status SUCCEEDED, 4 item(s), 5.7 s of run time. Output shortened for reading (long text cut with “…”).

- **techcrunch.com**: WordPress
- **kyliecosmetics.com**: Shopify
- **wired.com**: none detected
- **bbc.co.uk**: none detected

```
[
  {
    "input": "techcrunch.com",
    "status": "no_data",
    "technologies": [
      {
        "name": "WordPress",
        "category": "CMS"
      },
      {
        "name": "Google Tag Manager",
        "category": "Tag manager"
      },
      {
        "name": "reCAPTCHA",
        "category": "Security"
      },
      {
        "name": "Cloudflare",
        "category": "CDN"
      },
      "… 10 more"
    ]
  },
  {
    "input": "kyliecosmetics.com",
    "status": "no_data",
    "technologies": [
      {
        "name": "Shopify",
        "category": "E-commerce"
      },
      {
        "name": "Vue.js",
        "category": "JavaScript framework"
      },
      {
        "name": "Google Tag Manager",
        "category": "Tag manager"
      },
      {
        "name": "OneTrust",
        "category": "Consent management"
      },
      "… 5 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=detect-wordpress-or-shopify-in-bulk)

## Frequently asked questions

**Can it detect headless WordPress?**

Only if the front end leaves WordPress traces. A fully headless site usually hides them.

**Shopify Plus?**

It detects Shopify; the plan is not public.

**What does status no_data mean?**

No legal identity and no public business contact were found on the site. The domain data (technologies, mail, certificate) is still in the row, and the row is not charged.

## Related guides and tools

- [Find the Tech Stack of a List of Websites (Bulk, CSV)](https://plainprobe.github.io/use-cases/tech-stack-of-a-list-of-websites/)
- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
