Source: https://plainprobe.github.io/guides/check-french-company-siren/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Check a French Company by SIREN or SIRET

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

Every French company has a 9-digit SIREN number, and each of its establishments a 14-digit SIRET (SIREN plus 5 digits). You can check a company for free on the official Annuaire des Entreprises website or through the free government API Recherche d'entreprises, verify its intra-EU VAT number with the European Commission's VIES service, and look for insolvency proceedings in BODACC. To check hundreds of companies at once and get clean JSON, use a bulk tool built on these official sources.

## SIREN, SIRET and VAT number

- **SIREN**: 9 digits, identifies the legal unit. Its last digit is a Luhn check digit, so typos can be caught before any lookup.
- **SIRET**: 14 digits = SIREN + 5-digit establishment number (NIC). A company has one head-office SIRET and one per establishment.
- **French VAT number**: `FR` + a 2-digit key + the SIREN. The key is `(12 + 3 × (SIREN mod 97)) mod 97`, padded to 2 digits. Example: Danone, SIREN 552032534, VAT FR27552032534.

## Free official ways to check one company

- **Annuaire des Entreprises** (annuaire-entreprises.data.gouv.fr): the government's free public website; search by name, SIREN or SIRET.
- **API Recherche d'entreprises** (recherche-entreprises.api.gouv.fr): free, no key, JSON, built on INSEE SIRENE and the national business register; about 7 requests per second.
- **INSEE Sirene API**: the statistical register itself, free with an account and a key.
- **VIES** (ec.europa.eu/taxation_customs/vies): official check that a VAT number is registered for intra-EU trade. It is often saturated, especially for France at night (CET): retry later.
- **BODACC** (bodacc.fr and its open data): official legal announcements, including the opening of insolvency proceedings (sauvegarde, redressement, liquidation).

## What to look at before working with a company

- Status: active or closed (cessée), and the creation date.
- Legal form and activity code (NAF) consistent with what they sell you.
- Head office address and number of open establishments.
- VAT number valid in VIES if you invoice across EU borders.
- Recent BODACC notices: insolvency proceedings are a red flag for payment terms.

## Checking many companies at once

Doing this by hand for a list of suppliers or leads takes hours. A bulk tool reads your list of numbers and returns one clean record per company. In [Plainprobe Company Enrichment](https://plainprobe.github.io/tools/company-enrichment-by-domain/), put each number in **Company IDs (optional registry lookup)** as `FR:552100554` (SIREN or SIRET): each one returns the official legal name, status, legal form, registered address, activity code, incorporation date, VAT number and LEI when known, read from the official open data above, at $5.00 per 1,000 companies found. Malformed or unknown numbers come back as an error row and are not charged.

Other tools on the Apify Store collect French company data by scraping third-party websites; check the licence of the source before reusing or reselling the data. Official open data is published under the Etalab Open Licence 2.0, which allows reuse and resale.

## Personal data

Sole traders (entrepreneurs individuels) are natural persons: their name and address are personal data under the GDPR. Company directors are also natural persons. If you only need to check the company, avoid collecting them; Plainprobe deliberately returns no personal data.

## Official references

- [Insee: SIREN number](https://www.insee.fr/fr/metadonnees/definition/c2047): the official definition, in French.
- [French government company search API](https://recherche-entreprises.api.gouv.fr/docs/): free and without a key.
- [Annuaire des Entreprises](https://annuaire-entreprises.data.gouv.fr/): the French government's company pages, to check one by hand.

## Frequently asked questions

**What is the difference between SIREN and SIRET?**

SIREN is the 9-digit number of the company; SIRET is the 14-digit number of one of its establishments (SIREN plus a 5-digit NIC).

**How do I find the VAT number of a French company?**

It is FR + a 2-digit key + the SIREN, where the key is (12 + 3 x (SIREN mod 97)) mod 97. Check that it is registered with the EU VIES service.

**Is there a free API for French company data?**

Yes: the government API Recherche d'entreprises (recherche-entreprises.api.gouv.fr) is free, needs no key and returns JSON, at about 7 requests per second.

**How can I tell if a French company is in insolvency proceedings?**

Look for announcements of sauvegarde, redressement or liquidation judiciaire in BODACC, the official bulletin of legal announcements, available as open data.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).

[Version française de cette page](https://plainprobe.github.io/fr/guides/verifier-entreprise-siren-siret/)
