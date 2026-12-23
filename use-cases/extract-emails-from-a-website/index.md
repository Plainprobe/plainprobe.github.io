Source: https://plainprobe.github.io/use-cases/extract-emails-from-a-website/

Updated 23 December 2026

# Extract E-mail Addresses from a Website's Own Pages

Addresses are rarely on the home page: they sit on the contact page, the imprint or legal notice, or behind Cloudflare e-mail protection and “name [at] domain” spellings that copy-paste and simple regex miss.

[Try it now on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=extract-emails-from-a-website) Website Contact & Email Finder: Emails, Phones, Socials · $0.003 per one website where at least one contact was found · failed items are free

## How to do it, step by step

1. Enter the website (domain or URL) in **Websites**.
2. Keep **Max pages per website** around 10: the Actor reads the home page, then contact, about and legal pages first.
3. Choose **E-mail types**: all, or generic only (info@, contact@) for privacy-friendly prospecting.
4. Read `emails` (on the site's domain, with an MX check) and `otherEmails` (other domains, such as a data-protection provider).

The exact input used for the example below:

```
{
  "websites": [
    "mozilla.org"
  ],
  "emailTypes": "generic_only"
}
```

## Real result

Run `XCzdfWaYzUsiwZcRf` on 2026-12-05: status SUCCEEDED, 1 item(s), 2.7 s of run time. Output shortened for reading (long text cut with “…”).

- **mozilla.org**: status `ok`, primary e-mail none, phone none, social profiles: bluesky, instagram, linkedin, tiktok, youtube, facebook, contact page https://www.mozilla.org/en-US/contact/

Large sites often publish no generic address at all and send people to forms: the item then still gives the contact page and the social profiles.

```
[
  {
    "domain": "mozilla.org",
    "status": "ok",
    "companyName": "Mozilla",
    "primaryEmail": null,
    "primaryPhone": null,
    "emails": [],
    "phones": [],
    "socials": {
      "bluesky": [
        "https://bsky.app/profile/mozilla.org",
        "https://bsky.app/profile/firefox.com"
      ],
      "instagram": [
        "https://www.instagram.com/mozilla",
        "https://www.instagram.com/firefox"
      ],
      "linkedin": [
        "https://www.linkedin.com/company/mozilla-corporation",
        "https://www.linkedin.com/in/msurman"
      ],
      "tiktok": [
        "https://www.tiktok.com/@mozilla",
        "https://www.tiktok.com/@firefox"
      ],
      "youtube": [
        "https://www.youtube.com/user/firefoxchannel"
      ],
      "facebook": [
        "https://facebook.com/mozilla"
      ]
    },
    "contactPageUrl": "https://www.mozilla.org/en-US/contact/",
    "contactFormUrl": null,
    "otherEmails": [
      {
        "email": "team@dealer.com",
        "domainMatch": false,
        "mx": true,
        "deliverability": "mx_found",
        "foundOn": [
          "https://www.mozilla.org/en-US/about/leadership/"
        ]
      },
      {
        "email": "trademark-permissions@mozilla.com",
        "domainMatch": false,
        "mx": true,
        "deliverability": "mx_found",
        "foundOn": [
          "https://www.mozilla.org/en-US/contact/"
        ]
      }
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=extract-emails-from-a-website)

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**Does it guess addresses like firstname@domain?**

No. Only addresses published on the site are returned, with the page where each was found.

**Is this legal under GDPR?**

Collecting addresses an organisation publishes is possible on the basis of legitimate interest, but you must inform the people you contact, honour objections and never send unsolicited bulk e-mail where the law forbids it. You are responsible for your use.

**Why is an address in otherEmails?**

It belongs to another domain (for example an outsourced privacy officer or a mailing-list host); it is kept apart so it does not pollute your main field.

## Related guides and tools

- [Find the E-mail Address of a Domain Name](https://plainprobe.github.io/use-cases/find-email-address-from-domain-name/)
- [Get E-mails for a Google Sheet of Websites (No Code)](https://plainprobe.github.io/use-cases/emails-from-a-google-sheet-of-websites/)
- [How to Find the Contact E-mail and Phone of a Website](https://plainprobe.github.io/guides/find-contact-email-of-a-website/)
- [Website Contact & Email Finder: Emails, Phones, Socials: features, benchmark and prices](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing options? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
