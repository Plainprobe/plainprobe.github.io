Source: https://plainprobe.github.io/guides/find-contact-email-of-a-website/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Find the Contact E-mail and Phone of a Website

[Try Website Contact & Email Finder on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=site)

To find the contact details of a website, read the home page, the contact page, the legal notice and the about or team pages, collect mailto and tel links, decode obfuscated and Cloudflare-protected e-mails, check each e-mail domain's mail servers (MX), and normalise phone numbers to E.164 with a phone library so dates and company IDs are rejected. On 50 small-business websites measured on 4 December 2026, 37 published a valid e-mail, 41 a valid phone and 36 social profiles; 2 refused automated visitors with a captcha.

## 1. Where contacts are published

- The **contact** page and the footer of the home page.
- The **legal notice**: mandatory in France (mentions légales), Germany and Austria (Impressum), Spain (aviso legal) and Italy (note legali). It usually gives the company name, address, phone and e-mail.
- The **about**, **team** and **locations** pages, and schema.org data in the page source (`Organization` or `LocalBusiness` with `email`, `telephone` and `address`).

## 2. E-mails that a simple search misses

- **Obfuscated**: `contact [at] acme [dot] fr`, `contact(at)acme.fr`.
- **HTML entities**: `contact&#64;acme.fr`.
- **Cloudflare email protection**: a `data-cfemail` hex string; the first byte is a key XORed with every following byte.
- **False positives** to drop: image names like `logo@2x.png`, placeholders like `your-email@example.com`, error-tracking IDs.

## 3. Check e-mails without sending anything

Look up the MX records of each e-mail domain (`dig MX acme.fr`): no MX and no A record means mail cannot be delivered. Flag role addresses (contact@, info@, sales@) apart from personal ones (first.last@), and keep addresses of other organisations, such as the web agency or the host named in the legal notice, out of your main list.

## 4. What 50 real websites publish (measured 4 December 2026)

We sampled 50 small-business websites: plumbers in Lyon, employment lawyers in Munich and Madrid, dentists in Chicago, accountants in Manchester, trattorias in Rome. **37** published a valid e-mail, **41** a valid phone number and **36** at least one social profile; 45 had at least one of them. Two answered automated visitors with a captcha page. By country, the share of sites with an e-mail ranged from 9 of 9 (Madrid law firms) and 7 of 8 (Manchester accountants) down to 3 of 9 (Chicago dentists, who mostly publish a phone and a form) and 1 of 6 (Rome trattorias). Among three tools tested, the share of extracted phone lines that were real numbers ranged from 36 % to 100 %: dates and company IDs are the usual culprits.

## 5. Many websites at once

[Plainprobe Website Contact & Email Finder](https://plainprobe.github.io/tools/website-contact-finder/) crawls only the pages that matter (10 per site by default) and returns, per website, the e-mails with their MX check and a generic or personal flag, phones in E.164, social profiles, the contact page and form, at $0.003 per website with contacts; other websites are free. On the 50 websites it took 22 seconds. To see which provider handles a domain's mail and whether its SPF and DMARC are set, see [how to find a domain's e-mail provider](https://plainprobe.github.io/guides/find-email-provider-of-a-domain/).

## Use the results lawfully

- Collect only what the organisation itself publishes; never guess addresses.
- In the EU and UK, rely on legitimate interest for B2B contact, inform the people within a month (GDPR art. 14), and honour objections and unsubscribe requests immediately.
- Respect robots.txt and do not get around captchas or bot protection.

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**How do I find the contact e-mail of a website?**

Look at the contact page, the legal notice (imprint, mentions légales) and the footer, and search the page source for mailto: links. Many sites hide addresses as name [at] domain [dot] com or behind Cloudflare email protection, which a simple search misses.

**How do I know if an e-mail address is valid?**

Check the syntax, then look up the mail servers (MX records) of its domain: no MX and no A record means no mail can be delivered. Proving that one mailbox exists needs an SMTP conversation, which many servers treat as intrusive.

**Is it legal to collect e-mails published on websites?**

Publishing does not make an address free to use. In the EU and UK, B2B contact usually relies on legitimate interest: inform the people (GDPR art. 14), honour objections at once, keep only what you need, and follow e-mail marketing rules.

**Why are phone numbers found by scrapers often wrong?**

Pages are full of digit sequences that look like numbers: company IDs, dates, order numbers. Parse each candidate with a phone library for the site's country and keep only valid numbers, in E.164.

## Related tool

- [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/)
- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
