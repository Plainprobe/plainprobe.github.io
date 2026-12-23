Source: https://plainprobe.github.io/use-cases/find-phone-numbers-of-company-websites/

Updated 23 December 2026

# Find the Phone Numbers of Company Websites (E.164 Format)

Phone numbers are written in dozens of national formats (01 53 73 22 22, +33 (0)1…, 0800 …). To load them into a CRM or a dialer you need one standard format and the country.

[Try it now on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-phone-numbers-of-company-websites) Website Contact & Email Finder: Emails, Phones, Socials · $0.003 per one website where at least one contact was found · failed items are free

## How to do it, step by step

1. List the websites in **Websites**.
2. Set **Default phone country** (ISO code such as `FR`, `DE`, `US`) so national numbers without +prefix are read correctly.
3. Run; `primaryPhone` is the main number, `phones` lists all with type and source page.
4. Sites that block automated visits come back as `blocked` and are not charged.

The exact input used for the example below:

```
{
  "websites": [
    "www.ademe.fr",
    "www.cnil.fr"
  ],
  "defaultCountry": "FR",
  "emailTypes": "generic_only"
}
```

## Real result

Run `LX645h43G5kxNHSbw` on 2026-12-05: status SUCCEEDED, 2 item(s), 3.1 s of run time. Output shortened for reading (long text cut with “…”).

- **ademe.fr**: status `blocked`, primary e-mail none, phone none, social profiles: none, contact page not found
- **cnil.fr**: status `ok`, primary e-mail none, phone +33153732222, social profiles: twitter, linkedin, contact page https://www.cnil.fr/fr/saisir-la-cnil/nous-contacter

One of the two sites refused automated visits; the Actor reports it as blocked instead of returning an empty success, and does not try to bypass the protection.

```
[
  {
    "domain": "ademe.fr",
    "status": "blocked",
    "companyName": null,
    "primaryEmail": null,
    "primaryPhone": null,
    "emails": [],
    "phones": [],
    "socials": {},
    "contactPageUrl": null,
    "contactFormUrl": null,
    "error": {
      "code": "BOT_PROTECTION",
      "message": "the site refused automated access (HTTP 403, bot protection); no bypass is attempted"
    }
  },
  {
    "domain": "cnil.fr",
    "status": "ok",
    "companyName": null,
    "primaryEmail": null,
    "primaryPhone": "+33153732222",
    "emails": [],
    "phones": [
      {
        "number": "+33153732222",
        "international": "+33 1 53 73 22 22",
        "country": "FR",
        "type": "FIXED_LINE",
        "isFax": false,
        "method": "labelled",
        "foundOn": [
          "https://www.cnil.fr/fr/mentions-legales",
          "https://www.cnil.fr/fr/saisir-la-cnil/nous-contacter",
          "https://www.cnil.fr/fr/accessibilite"
        ]
      }
    ],
    "socials": {
      "twitter": [
        "https://x.com/cnil",
        "https://x.com/CNIL"
      ],
      "linkedin": [
        "https://fr.linkedin.com/company/cnil---commission-nationale-de-l%27informatique-et-des-libert-s"
      ]
    },
    "contactPageUrl": "https://www.cnil.fr/fr/saisir-la-cnil/nous-contacter",
    "contactFormUrl": null,
    "error": null
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-phone-numbers-of-company-websites)

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**What is E.164?**

The international format: a plus sign, the country code and the number without spaces, e.g. +33153732222. CRMs and dialers accept it everywhere.

**Does it find mobile numbers of employees?**

It returns only numbers published on the site; most are switchboards or support lines.

**Are blocked sites charged?**

No; only websites where contacts were found are charged.

## Related guides and tools

- [Find the Social Media Profiles of a Company from Its Website](https://plainprobe.github.io/use-cases/find-social-media-profiles-of-a-website/)
- [Find the Contact Page and Contact Form URL of Websites](https://plainprobe.github.io/use-cases/find-contact-page-and-contact-form-urls/)
- [Website Contact & Email Finder: Emails, Phones, Socials: features, benchmark and prices](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing options? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
