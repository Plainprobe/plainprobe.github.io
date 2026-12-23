Source: https://plainprobe.github.io/guides/find-emails-from-a-list-of-websites/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Find E-mails From a List of Websites, With CSV Export

[Try Website Contact & Email Finder on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=site)

To find e-mails from a list of websites, give the domains to a crawler that reads only the pages where companies publish contacts (home, contact, legal notice, about and team pages), decodes hidden addresses, checks each e-mail domain's mail servers and returns one row per website. With Plainprobe Website Contact & Email Finder, 50 small-business sites took 22 seconds and gave a valid e-mail for 37 of them; export the rows as CSV or send them to a Google Sheet with n8n or Make.

## 1. Clean the list first

- One domain per line; the scheme and paths are optional (`acme.fr`, `https://www.acme.fr/en/`).
- Remove duplicates and marketplaces or social profiles (a Facebook page is not the company's website).
- Keep the country if you know it: it helps read national phone numbers.

## 2. Run the whole list in one call

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~website-contact-finder/run-sync-get-dataset-items?format=csv" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"websites": ["python.org", "acme.fr"], "defaultCountry": "FR"}' -o contacts.csv
```

Without code: paste the list into the **Websites** field of the Actor on Apify and download the result as CSV or Excel from the Output tab. For more than a few hundred sites, start an asynchronous run and download the dataset when it finishes.

## 3. Read the result

One row per website with `status` (`ok`, `no_contacts`, `blocked`, `unreachable`…), `primaryEmail`, all `emails` with `type` (generic or personal), `mx` (the domain can receive mail) and the page where each was found, `phones` in international E.164 format, `socials`, the contact page and form URLs. Websites without any contact are free.

Good filters: keep e-mails with `mx: true` and `domainMatch: true` for the company's own address; use `emailTypes: "generic_only"` if you only want role addresses.

## 4. Send the rows to a sheet automatically

Import the [n8n workflow](https://plainprobe.github.io/templates/n8n/website-contact-finder.json), add a Google Sheets node after the HTTP Request node (Append row, map `domain`, `primaryEmail`, `primaryPhone`). In Make, use Apify > Run an Actor then Get Dataset Items: [setup in 3 steps](https://plainprobe.github.io/integrations/).

## 5. What 50 real websites gave (measured 4 December 2026)

Same 50 small-business sites in 6 countries for every tool, same verification rules: Plainprobe found a valid e-mail on 37 sites and a valid phone on 41, in 22 seconds for the whole list, for about $2.70 per 1,000 sites; the most used alternative found 35 and 40 in 581 seconds, for about $17.90 per 1,000 sites. Two sites behind a captcha were read by that alternative through a proxy; we do not bypass protections. Full table on the [tool page](https://plainprobe.github.io/tools/website-contact-finder/).

## Use the data lawfully

- Collect only what organisations publish themselves; never guess addresses.
- Inform the people you contact within a month and say where you found their address (GDPR art. 14).
- Honour objections and unsubscribe requests immediately, and do not keep data longer than needed.
- No sensitive data and no data about minors.

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**How do I extract e-mails from a list of websites?**

Put the domains in one list, crawl only the pages that publish contacts (home, contact, legal notice, about, team), collect mailto links and decoded addresses, check each e-mail domain's MX records, and export one row per website. A bulk tool does this for thousands of sites in minutes.

**How many websites publish an e-mail address?**

In our sample of 50 small-business websites in 6 countries (4 December 2026), 37 published a valid e-mail address, 41 a valid phone number and 36 at least one social profile.

**Can I export the results to CSV or Google Sheets?**

Yes. Add format=csv to the Apify API call to get a CSV file, or use the n8n or Make template to append rows to a Google Sheet.

**Is it legal to e-mail addresses found this way?**

In the EU and UK, contacting businesses can rely on legitimate interest, but you must inform the people (GDPR art. 14), honour objections at once and follow the e-mail marketing rules of each country. Prefer generic addresses (contact@, info@) for first contact.

## Related tool

- [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing with paid tools? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
