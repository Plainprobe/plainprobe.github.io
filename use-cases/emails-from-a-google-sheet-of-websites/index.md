Source: https://plainprobe.github.io/use-cases/emails-from-a-google-sheet-of-websites/

Updated 23 December 2026

# Get E-mails for a Google Sheet of Websites (No Code)

You have a spreadsheet with a column of websites and want the next columns filled with each organisation's public e-mail and phone, without opening every site.

[Try it now on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=emails-from-a-google-sheet-of-websites) Website Contact & Email Finder: Emails, Phones, Socials · $0.003 per one website where at least one contact was found · failed items are free

## How to do it, step by step

1. Copy the website column and paste it into the Actor's **Websites** field (one per line).
2. Run; one row per website comes back in the same order.
3. Export as CSV or Excel from the Output tab, or use Apify's Google Sheets integration to write rows directly.
4. Use `VLOOKUP` / `XLOOKUP` on the domain to bring `primaryEmail` next to your original rows.

The exact input used for the example below:

```
{
  "websites": [
    "djangoproject.com",
    "postgresql.org",
    "debian.org"
  ],
  "emailTypes": "generic_only"
}
```

## Real result

Run `Myhgh4R8awcjR5Zw0` on 2026-12-05: status SUCCEEDED, 3 item(s), 3.1 s of run time. Output shortened for reading (long text cut with “…”).

- **djangoproject.com**: status `ok`, primary e-mail none, phone none, social profiles: github, twitter, bluesky, linkedin, contact page https://www.djangoproject.com/contact/foundation/
- **debian.org**: status `ok`, primary e-mail debian-events-eu@lists.debian.org, phone none, social profiles: github, bluesky, contact page https://www.debian.org/contact
- **postgresql.org**: status `ok`, primary e-mail press@postgresql.org, phone none, social profiles: none, contact page https://www.postgresql.org/about/contact/

```
[
  {
    "domain": "djangoproject.com",
    "status": "ok",
    "primaryEmail": null,
    "emails": []
  },
  {
    "domain": "debian.org",
    "status": "ok",
    "primaryEmail": "debian-events-eu@lists.debian.org",
    "emails": [
      {
        "email": "debian-events-eu@lists.debian.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "mailto",
        "foundOn": [
          "https://www.debian.org/contact"
        ]
      },
      {
        "email": "events@debian.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "mailto",
        "foundOn": [
          "https://www.debian.org/contact"
        ]
      },
      "… 3 more"
    ]
  },
  {
    "domain": "postgresql.org",
    "status": "ok",
    "primaryEmail": "press@postgresql.org",
    "emails": [
      {
        "email": "press@postgresql.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "mailto",
        "foundOn": [
          "https://www.postgresql.org/about/press/"
        ]
      },
      {
        "email": "security@postgresql.org",
        "type": "generic",
        "domainMatch": true,
        "freeProvider": false,
        "disposable": false,
        "mx": true,
        "deliverability": "mx_found",
        "method": "mailto",
        "foundOn": [
          "https://www.postgresql.org/about/contact/",
          "https://www.postgresql.org/about/governance/"
        ]
      },
      "… 1 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=emails-from-a-google-sheet-of-websites)

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**How many sites can I process?**

Thousands per run; for very large lists start the run asynchronously and download the result when it ends.

**Will the order match my sheet?**

Each row has the input value, so join on it rather than relying on order.

**Do sites without contacts cost anything?**

No; only websites where at least one contact was found are charged.

## Related guides and tools

- [Extract E-mail Addresses from a Website's Own Pages](https://plainprobe.github.io/use-cases/extract-emails-from-a-website/)
- [Find the Phone Numbers of Company Websites (E.164 Format)](https://plainprobe.github.io/use-cases/find-phone-numbers-of-company-websites/)
- [Find E-mails From a List of Websites, With CSV Export](https://plainprobe.github.io/guides/find-emails-from-a-list-of-websites/)
- [Website Contact & Email Finder: Emails, Phones, Socials: features, benchmark and prices](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing options? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
