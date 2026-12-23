Source: https://plainprobe.github.io/use-cases/tech-stack-of-a-list-of-websites/

Updated 23 December 2026

# Find the Tech Stack of a List of Websites (Bulk, CSV)

Browser extensions show the stack of one site at a time. For lead lists or market maps you need the stack of many domains in one table.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=tech-stack-of-a-list-of-websites) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Paste the domains in **Websites or domains**.
2. Keep **Include domain and tech profile** on; turn contacts off if you only want the stack.
3. Run; `technologies` lists a name and a category for each tool.
4. Export to CSV and filter by category.

The exact input used for the example below:

```
{
  "websites": [
    "allbirds.com",
    "gymshark.com",
    "n8n.io"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `t9s8IbKjDC94xXz3z` on 2026-12-23: status SUCCEEDED, 3 item(s), 5.4 s of run time. Output shortened for reading (long text cut with “…”).

- **gymshark.com**: Shopify, Cloudflare, Google Search Console, Microsoft 365, Meta Business, Atlassian, Adobe, Apple Business and 9 more
- **allbirds.com**: Shopify, Google Tag Manager, Cloudflare, Google Search Console, Microsoft 365, DocuSign, Apple Business, Miro and 1 more
- **n8n.io**: Nuxt, Vue.js, Tailwind CSS, Google Tag Manager, Cloudflare, Google Search Console, Microsoft 365, Notion and 4 more

```
[
  {
    "input": "gymshark.com",
    "status": "no_data",
    "technologies": [
      {
        "name": "Shopify",
        "category": "E-commerce"
      },
      {
        "name": "Cloudflare",
        "category": "CDN"
      },
      {
        "name": "Google Search Console",
        "category": "SEO"
      },
      {
        "name": "Microsoft 365",
        "category": "Productivity suite"
      },
      {
        "name": "Meta Business",
        "category": "Advertising"
      },
      {
        "name": "Atlassian",
        "category": "Collaboration"
      },
      "… 11 more"
    ]
  },
  {
    "input": "allbirds.com",
    "status": "no_data",
    "technologies": [
      {
        "name": "Shopify",
        "category": "E-commerce"
      },
      {
        "name": "Google Tag Manager",
        "category": "Tag manager"
      },
      {
        "name": "Cloudflare",
        "category": "CDN"
      },
      {
        "name": "Google Search Console",
        "category": "SEO"
      },
      {
        "name": "Microsoft 365",
        "category": "Productivity suite"
      },
      {
        "name": "DocuSign",
        "category": "E-signature"
      },
      "… 3 more"
    ]
  },
  {
    "input": "n8n.io",
    "status": "ok",
    "technologies": [
      {
        "name": "Nuxt",
        "category": "JavaScript framework"
      },
      {
        "name": "Vue.js",
        "category": "JavaScript framework"
      },
      {
        "name": "Tailwind CSS",
        "category": "UI framework"
      },
      {
        "name": "Google Tag Manager",
        "category": "Tag manager"
      },
      {
        "name": "Cloudflare",
        "category": "CDN"
      },
      {
        "name": "Google Search Console",
        "category": "SEO"
      },
      "… 6 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=tech-stack-of-a-list-of-websites)

## Frequently asked questions

**Does it load the page in a browser?**

No. It reads the HTML, headers and public DNS records, so heavy client-side apps may reveal less.

**What does status no_data mean?**

No legal identity and no public business contact were found on the site. The domain data (technologies, mail, certificate) is still in the row, and the row is not charged.

**Price?**

$0.005 per website with a legal identity or a public business contact found.

## Related guides and tools

- [Detect Which Websites Use WordPress or Shopify (Bulk Check)](https://plainprobe.github.io/use-cases/detect-wordpress-or-shopify-in-bulk/)
- [Find the SaaS Tools a Company Uses from Its Domain](https://plainprobe.github.io/use-cases/find-saas-tools-a-company-uses/)
- [How to Find What Technology a Website Uses: Stack, DNS, SSL](https://plainprobe.github.io/guides/find-website-technology-stack/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
