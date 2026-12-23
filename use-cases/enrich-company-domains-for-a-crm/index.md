Source: https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/

Updated 23 December 2026

# Enrich Company Domains for a CRM (Name, Mail, Stack)

Lead scoring needs signals beyond the company name: how old the domain is, which mail provider it uses, whether the certificate is valid, what tools run on the site.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=enrich-company-domains-for-a-crm) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Export the domains from your CRM and paste them in **Websites or domains**.
2. Run with the default options.
3. Map `company.legalName`, `contacts.primaryEmail`, `domainProfile.domainAgeYears` and `domainProfile.emailProvider` to your fields.
4. Check `identity.verification` before you trust a legal name.

The exact input used for the example below:

```
{
  "websites": [
    "hubspot.com",
    "pipedrive.com"
  ]
}
```

## Real result

Run `2aEp37jYCTe7xKUBr` on 2026-12-23: status SUCCEEDED, 2 item(s), 8.8 s of run time. Output shortened for reading (long text cut with “…”).

- **pipedrive.com**: Pipedrive Inc., 16.4 years old, mail by Google Workspace
- **hubspot.com**: HubSpot Inc., 21.8 years old, mail by Google Workspace

```
[
  {
    "input": "pipedrive.com",
    "status": "ok",
    "company": {
      "name": "Pipedrive",
      "nameSource": "website_schema_org",
      "legalName": "Pipedrive Inc.",
      "legalNameSource": "website_legal_notice",
      "description": "Pipedrive is the easy-to-use, #1 user-rated CRM tool. Get more qualified leads and grow your business with our sales CRM. Sign up for a 14-day free trial.",
      "logoUrl": "https://cdn.was-1.pipedriveassets.com/www-main-renderer/_next/static/media/logo_1920x1080.593db9da.jpg",
      "foundingDate": "2010",
      "country": "DE",
      "language": "en"
    },
    "contacts": {
      "primaryEmail": "press@pipedrive.com",
      "primaryPhone": null,
      "emails": [
        {
          "email": "press@pipedrive.com",
          "type": "generic",
          "deliverability": "mx_found",
          "foundOn": "https://www.pipedrive.com/en/about"
        },
        {
          "email": "support@pipedrive.com",
          "type": "generic",
          "deliverability": "mx_found",
          "foundOn": "https://support.pipedrive.com/en/contact-us?ref=www"
        },
        "… 3 more"
      ],
      "phones": [],
      "socials": {
        "facebook": [
          "https://www.facebook.com/pipedrive"
        ],
        "instagram": [
          "https://www.instagram.com/pipedrive"
        ],
        "twitter": [
          "https://x.com/pipedrive"
        ],
        "linkedin": [
          "https://www.linkedin.com/company/pipedrive"
        ],
        "youtube": [
          "https://www.youtube.com/@pipedrive"
        ]
      },
      "contactPageUrl": "https://support.pipedrive.com/en/contact-us?ref=www",
      "contactFormUrl": null,
      "address": null
    },
    "domainProfile": {
      "registrableDomain": "pipedrive.com",
      "registeredOn": "2010-07-07T15:09:42.000Z",
      "expiresOn": "2028-08-01T11:59:59.000Z",
      "registrar": "GoDaddy.com, LLC",
      "domainAgeYears": 16.4,
      "dnssec": true,
      "emailProvider": "Google Workspace",
      "emailSecurityScore": 75,
      "spf": true,
      "dmarcPolicy": "reject",
      "mx": [
        "aspmx.l.google.com",
        "alt1.aspmx.l.google.com",
        "… 3 more"
      ],
      "nameservers": [
        "leah.ns.cloudflare.com",
        "vin.ns.cloudflare.com"
      ],
      "sslIssuer": "Google Trust Services",
      "sslValidTo": "2027-02-13T13:19:02.000Z",
      "securityHeadersScore": 78
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=enrich-company-domains-for-a-crm)

## Frequently asked questions

**Where do registration dates come from?**

From RDAP, the successor of WHOIS.

**Personal data?**

Published business contacts can include personal data. You are responsible for how you use them, including the right to object; turn contacts off if you do not need them.

**Can I push results to HubSpot or Salesforce?**

Yes, map the fields after each run with Make, n8n or Zapier.

## Related guides and tools

- [Find the Tech Stack of a List of Websites (Bulk, CSV)](https://plainprobe.github.io/use-cases/tech-stack-of-a-list-of-websites/)
- [Find the Social Media Profiles of a Company from Its Website](https://plainprobe.github.io/use-cases/find-social-media-profiles-of-a-website/)
- [Enrich Company Domains with Legal Name, VAT and Contacts](https://plainprobe.github.io/use-cases/enrich-company-domains-with-legal-name-and-vat/)
- [How to Look Up a Domain with RDAP (the JSON WHOIS)](https://plainprobe.github.io/guides/domain-whois-rdap-lookup/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
