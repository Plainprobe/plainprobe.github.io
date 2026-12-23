Source: https://plainprobe.github.io/guides/verify-european-company/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Verify a European Company: Registry Number, VAT and LEI

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

To verify a European company, find its national registration number, check it in the official business register of its country (most offer free public search, and several a free open API), confirm its VAT number in the EU VIES service, and look up its LEI in the free GLEIF database. Check the status (active or dissolved), the legal name and the registered address against what the company told you. For many companies across several countries, a bulk tool built on the official registers saves mapping each format by hand.

## Registration numbers by country

- **France**: SIREN, 9 digits with a Luhn check digit (SIRET = SIREN + 5 digits per establishment). VAT: `FR` + 2-digit key + SIREN.
- **Norway**: organisation number, 9 digits with a modulus 11 check digit. VAT-registered companies show it as `NO` + number + `MVA`.
- **Finland**: Business ID (Y-tunnus), 7 digits, a hyphen and a check digit, such as `0112038-9`. VAT: `FI` + the 8 digits without the hyphen.
- **Estonia**: registry code, 8 digits. VAT: `EE` + 9 digits, a separate number.

Validating the check digit first catches typos before any lookup.

## Free official registers

- **France**: Annuaire des Entreprises and the free API Recherche d'entreprises (see our [French company guide](https://plainprobe.github.io/guides/check-french-company-siren/)).
- **Norway**: Brønnøysund Register Centre, open API without a key.
- **Finland**: the Finnish Patent and Registration Office (PRH) and its open data API.
- **Estonia**: the e-Business Register, whose basic data is published as open data.

Always check the licence of the data before reusing it in a product.

## VAT and LEI

**VIES** (ec.europa.eu/taxation_customs/vies) confirms whether an EU VAT number is registered for intra-EU trade; Norway is not in the EU, so its VAT numbers are not in VIES. Request, answer and error codes: [How to validate an EU VAT number](https://plainprobe.github.io/guides/validate-eu-vat-number/). **GLEIF** (gleif.org) gives the LEI of companies that have one, with its status and next renewal date: a lapsed LEI is a signal worth a question.

## What to look at

- Status: active, under liquidation, bankrupt or dissolved.
- Exact legal name and legal form: they should match the invoice or contract.
- Registered address and incorporation date: a company created last month signing a large contract deserves a second look.
- Risk signals published by the register, such as bankruptcy or liquidation entries.

## Checking many companies at once

For supplier onboarding or CRM cleaning, the same checks run over a list. [Plainprobe Company Enrichment](https://plainprobe.github.io/tools/company-enrichment-by-domain/) takes company numbers in **Company IDs (optional registry lookup)** (`FR:552100554`, `NO:923609016`, `FI:2336509-6`, `EE:10137319` or `LEI:<20 characters>`) and returns one record with the same keys for every country: legal name, status, legal form, registered address, incorporation date and LEI when known. It never returns owners or directors. If you only have the website, give the domain instead: it finds the identifiers published on the legal pages and checks them in the registers, VIES and GLEIF. $5.00 per 1,000 companies found; not-found and invalid entries are free.

## Official references

- [European e-Justice Portal: business registers](https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en): official search across EU countries.
- [VIES, by the European Commission](https://ec.europa.eu/taxation_customs/vies/): check one VAT number by hand.

## Frequently asked questions

**What is an LEI?**

A Legal Entity Identifier: a 20-character code (ISO 17442) that identifies a legal entity worldwide. The GLEIF database of all LEIs is free to query through a public API.

**How do I check if a European VAT number is valid?**

Use VIES, the European Commission's free service, which asks the tax administration of the country concerned whether the number is registered for intra-EU trade. It can be temporarily unavailable for some countries.

**Is there a free API for Norwegian companies?**

Yes: the Brønnøysund Register Centre publishes an open API for the Central Coordinating Register for Legal Entities, without a key.

**How can I check many companies in several countries at once?**

Normalise each identifier to its country format, query each official register, and map the answers to one common record. A bulk tool built on the official registers does this and returns the same JSON keys for every country.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
