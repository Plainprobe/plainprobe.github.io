Source: https://plainprobe.github.io/use-cases/find-email-address-from-domain-name/

Updated 23 December 2026

# Find the E-mail Address of a Domain Name

You know a company's domain (from a signup, an invoice or a list) and need a way to write to it. Guessing info@domain bounces when the address does not exist.

[Try it now on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-email-address-from-domain-name) Website Contact & Email Finder: Emails, Phones, Socials · $0.003 per one website where at least one contact was found · failed items are free

## How to do it, step by step

1. Enter the domain names; no need for https:// or www.
2. Run; the website is found from the domain and its contact and legal pages are read.
3. Prefer addresses with `mx: true` and `domainMatch: true`: they belong to the domain and the domain receives mail.
4. If status is `no_contacts`, use the `contactFormUrl` or the social profiles instead.

The exact input used for the example below:

```
{
  "websites": [
    "signal.org",
    "fsf.org",
    "basecamp.com"
  ],
  "emailTypes": "generic_only"
}
```

## Real result

Run `DF9uvmGgKN9LHQG8s` on 2026-12-05: status SUCCEEDED, 3 item(s), 2.7 s of run time. Output shortened for reading (long text cut with “…”).

- **signal.org**: status `ok`, primary e-mail press@signal.org, phone none, social profiles: bluesky, github, instagram, twitter, contact page not found
- **basecamp.com**: status `no_contacts`, primary e-mail none, phone none, social profiles: none, contact page not found
- **fsf.org**: status `ok`, primary e-mail info@fsf.org, phone +16175425942, social profiles: bluesky, contact page https://www.fsf.org/about/contact/

One domain publishes no address at all: it is returned as `no_contacts` and not charged, rather than with a guessed address.

```
[
  {
    "domain": "signal.org",
    "status": "ok",
    "primaryEmail": "press@signal.org",
    "emails": [
      {
        "email": "press@signal.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "cloudflare",
        "foundOn": [
          "https://signal.org/",
          "https://signal.org/legal/",
          "… 1 more"
        ]
      }
    ],
    "contactPageUrl": null
  },
  {
    "domain": "basecamp.com",
    "status": "no_contacts",
    "primaryEmail": null,
    "emails": [],
    "contactPageUrl": null
  },
  {
    "domain": "fsf.org",
    "status": "ok",
    "primaryEmail": "info@fsf.org",
    "emails": [
      {
        "email": "info@fsf.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "text",
        "foundOn": [
          "https://www.fsf.org/about/contact/",
          "https://www.fsf.org/about/ways-to-donate/"
        ]
      },
      {
        "email": "sales@fsf.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "mailto",
        "foundOn": [
          "https://shop.fsf.org/"
        ]
      }
    ],
    "contactPageUrl": "https://www.fsf.org/about/contact/"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-email-address-from-domain-name)

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**Does it verify the mailbox exists?**

It checks that the domain has working mail servers (MX). It does not probe individual mailboxes, which servers treat as abuse.

**Can it find the e-mail of a specific person?**

Only if that person's address is published on the website. It does not guess name patterns.

**Why not just use info@?**

Many domains do not have it, and mail to a non-existent address hurts your sender reputation.

## Related guides and tools

- [Extract E-mail Addresses from a Website's Own Pages](https://plainprobe.github.io/use-cases/extract-emails-from-a-website/)
- [Check DMARC and SPF for a List of Domains (Bulk)](https://plainprobe.github.io/use-cases/check-dmarc-for-a-list-of-domains/)
- [Website Contact & Email Finder: Emails, Phones, Socials: features, benchmark and prices](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing options? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
