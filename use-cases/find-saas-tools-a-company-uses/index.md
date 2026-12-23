Source: https://plainprobe.github.io/use-cases/find-saas-tools-a-company-uses/

Updated 23 December 2026

# Find the SaaS Tools a Company Uses from Its Domain

Sales teams want to know which tools a prospect already pays for. Page-based detectors only see the marketing website; the internal stack is invisible to them.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-saas-tools-a-company-uses) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Paste the company domains in **Websites or domains**.
2. Keep **Include domain and tech profile** on.
3. Filter `technologies` on categories such as `Collaboration`, `Productivity suite` or `E-signature`.
4. Use them to segment prospects.

The exact input used for the example below:

```
{
  "websites": [
    "stripe.com",
    "airbnb.com"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `jSCsKlAKoasZ8wqjg` on 2026-12-23: status SUCCEEDED, 2 item(s), 5.3 s of run time. Output shortened for reading (long text cut with “…”).

- **stripe.com**: Microsoft 365, Meta Business, Atlassian, DocuSign, Apple Business, Notion
- **airbnb.com**: Microsoft 365, Meta Business, Atlassian, DocuSign, Adobe, Apple Business, Miro

```
[
  {
    "input": "stripe.com",
    "status": "no_data",
    "technologies": [
      {
        "name": "nginx",
        "category": "Web server"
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
      {
        "name": "DocuSign",
        "category": "E-signature"
      },
      {
        "name": "Apple Business",
        "category": "Productivity suite"
      },
      {
        "name": "Stripe",
        "category": "Payment"
      },
      {
        "name": "Notion",
        "category": "Collaboration"
      },
      {
        "name": "Canva",
        "category": "Design"
      },
      {
        "name": "OpenAI",
        "category": "AI"
      },
      {
        "name": "Anthropic",
        "category": "AI"
      },
      "… 5 more"
    ]
  },
  {
    "input": "airbnb.com",
    "status": "no_data",
    "technologies": [
      {
        "name": "Ruby on Rails",
        "category": "Web framework"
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
      {
        "name": "DocuSign",
        "category": "E-signature"
      },
      {
        "name": "Adobe",
        "category": "Productivity suite"
      },
      {
        "name": "Apple Business",
        "category": "Productivity suite"
      },
      {
        "name": "Stripe",
        "category": "Payment"
      },
      {
        "name": "Miro",
        "category": "Collaboration"
      },
      {
        "name": "Canva",
        "category": "Design"
      },
      {
        "name": "OpenAI",
        "category": "AI"
      },
      "… 1 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-saas-tools-a-company-uses)

## Frequently asked questions

**Is a detection proof of current use?**

No. A DNS record shows the domain was verified with a vendor; it can stay after the tool is dropped.

**Does the row say where each tool was seen?**

No, only its name and category.

**What does status no_data mean?**

No legal identity and no public business contact were found on the site. The domain data (technologies, mail, certificate) is still in the row, and the row is not charged.

## Related guides and tools

- [Find the Tech Stack of a List of Websites (Bulk, CSV)](https://plainprobe.github.io/use-cases/tech-stack-of-a-list-of-websites/)
- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
