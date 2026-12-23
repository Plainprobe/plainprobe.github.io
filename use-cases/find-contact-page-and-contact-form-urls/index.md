Source: https://plainprobe.github.io/use-cases/find-contact-page-and-contact-form-urls/

Updated 23 December 2026

# Find the Contact Page and Contact Form URL of Websites

More and more organisations publish a form instead of an address. To reach them (press, partnership, a data request) you need the right page, in many languages: contact, contact-us, nous-contacter, kontakt.

[Try it now on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-contact-page-and-contact-form-urls) Website Contact & Email Finder: Emails, Phones, Socials · $0.003 per one website where at least one contact was found · failed items are free

## How to do it, step by step

1. List the websites.
2. Run; `contactPageUrl` is the page linked as contact, `contactFormUrl` the page that holds a form.
3. Open the form URLs, or give them to your team as a task list.
4. Keep `primaryEmail` when there is one; forms are the fallback.

The exact input used for the example below:

```
{
  "websites": [
    "www.inria.fr",
    "ghost.org"
  ],
  "emailTypes": "generic_only"
}
```

## Real result

Run `3rAqf0pta7yeJFpoQ` on 2026-12-05: status SUCCEEDED, 2 item(s), 2.4 s of run time. Output shortened for reading (long text cut with “…”).

- **ghost.org**: status `ok`, primary e-mail hello@ghost.org, phone none, social profiles: github, contact page https://ghost.org/contact/
- **inria.fr**: status `ok`, primary e-mail none, phone none, social profiles: bluesky, contact page https://www.inria.fr/contact-us

```
[
  {
    "domain": "ghost.org",
    "status": "ok",
    "contactPageUrl": "https://ghost.org/contact/",
    "contactFormUrl": null,
    "primaryEmail": "hello@ghost.org"
  },
  {
    "domain": "inria.fr",
    "status": "ok",
    "contactPageUrl": "https://www.inria.fr/contact-us",
    "contactFormUrl": null,
    "primaryEmail": null
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=find-contact-page-and-contact-form-urls)

## Frequently asked questions

**Does it fill in the forms?**

No. It finds them; sending messages is up to you and must respect the site's terms.

**Which languages are recognised?**

Contact and legal-notice links in English, French, German (Kontakt, Impressum), Spanish and Portuguese, plus URL patterns such as /contact.

**Is a site with only a form charged?**

Yes: a website is charged when any public contact was found (e-mail, phone, contact page or form, social profile); sites with nothing are free.

## Related guides and tools

- [Find the Phone Numbers of Company Websites (E.164 Format)](https://plainprobe.github.io/use-cases/find-phone-numbers-of-company-websites/)
- [Find the E-mail Address of a Domain Name](https://plainprobe.github.io/use-cases/find-email-address-from-domain-name/)
- [Website Contact & Email Finder: Emails, Phones, Socials: features, benchmark and prices](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing options? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
