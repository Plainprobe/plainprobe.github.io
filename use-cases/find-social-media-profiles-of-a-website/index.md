Source: https://plainprobe.github.io/use-cases/find-social-media-profiles-of-a-website/

Updated 23 December 2026

# Find the Social Media Profiles of a Company from Its Website

Searching LinkedIn or X by company name returns homonyms and fan pages. The reliable source is the company's own website, which links its official profiles, usually in the footer.

[Try it now on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-social-media-profiles-of-a-website) Website Contact & Email Finder: Emails, Phones, Socials · $0.003 per one website where at least one contact was found · failed items are free

## How to do it, step by step

1. Put the company domains in **Websites**.
2. Run with the default settings; the footer and contact pages are read.
3. Use the `socials` object: one list per network (linkedin, twitter, youtube, facebook, instagram, github, tiktok…).
4. Join on `domain` to enrich your CRM or lead list.

The exact input used for the example below:

```
{
  "websites": [
    "n8n.io",
    "zapier.com"
  ],
  "emailTypes": "generic_only"
}
```

## Real result

Run `QZYzRzNfC7YfvPv5Z` on 2026-12-05: status SUCCEEDED, 2 item(s), 3.0 s of run time. Output shortened for reading (long text cut with “…”).

- **zapier.com**: status `ok`, primary e-mail none, phone none, social profiles: github, facebook, linkedin, twitter, youtube, instagram, contact page https://zapier.com/apps/categories/contacts
- **n8n.io**: status `ok`, primary e-mail legal@n8n.io, phone none, social profiles: twitter, linkedin, youtube, facebook, instagram, github, contact page https://n8n.io/contact/

```
[
  {
    "domain": "zapier.com",
    "companyName": "Zapier",
    "socials": {
      "github": [
        "https://github.com/zapier"
      ],
      "facebook": [
        "https://www.facebook.com/ZapierApp",
        "https://facebook.com/ZapierApp"
      ],
      "linkedin": [
        "https://www.linkedin.com/company/zapier",
        "https://linkedin.com/company/zapier"
      ],
      "twitter": [
        "https://x.com/zapier"
      ],
      "youtube": [
        "https://www.youtube.com/user/ZapierApp",
        "https://youtube.com/@ZapierApp"
      ],
      "instagram": [
        "https://instagram.com/zapier"
      ]
    }
  },
  {
    "domain": "n8n.io",
    "companyName": "n8n",
    "socials": {
      "twitter": [
        "https://x.com/n8n_io"
      ],
      "linkedin": [
        "https://www.linkedin.com/company/n8n"
      ],
      "youtube": [
        "https://www.youtube.com/c/n8n-io"
      ],
      "facebook": [
        "https://www.facebook.com/n8nio"
      ],
      "instagram": [
        "https://www.instagram.com/n8n.io"
      ],
      "github": [
        "https://github.com/n8n-io"
      ]
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-social-media-profiles-of-a-website)

## Frequently asked questions

**Are the profiles verified?**

They are the links the company publishes on its own website, which is the best public proof that they are official.

**Does it scrape the social networks?**

No. It only reads the company website; it never logs in to or scrapes LinkedIn, X or Facebook.

**What if a site links a share button instead of a profile?**

Share and intent links are filtered out; only profile URLs are kept.

## Related guides and tools

- [Extract E-mail Addresses from a Website's Own Pages](https://plainprobe.github.io/use-cases/extract-emails-from-a-website/)
- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [Website Contact & Email Finder: Emails, Phones, Socials: features, benchmark and prices](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing options? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
