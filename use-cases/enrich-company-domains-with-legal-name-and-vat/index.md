Source: https://plainprobe.github.io/use-cases/enrich-company-domains-with-legal-name-and-vat/

Updated 23 December 2026

# Enrich Company Domains with Legal Name, VAT and Contacts

A CRM or lead list often holds only a domain per company. Sales, billing and data teams need the legal name, a company or VAT number, a business contact and a few technical signals, without guessing the legal entity from the brand.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=enrich-company-domains-with-legal-name-and-vat) Company Enrichment by Domain · $0.005 per one website with a legal identity or a public business contact found · failed items are free

## How to do it, step by step

1. Export the domains from your CRM or spreadsheet and paste them into **Websites or domains** (duplicates are removed).
2. Keep **Include public business contacts** and **Include domain and tech profile** on to get e-mails, phones, social profiles, email provider and technologies.
3. Map `company.legalName`, `identity.registry.nationalId` or `identity.vat.number`, `contacts.primaryEmail` and `technologies` to your CRM fields, and keep `identity.verification` to know which names come from an official source.
4. Rows with status `blocked`, `unreachable` or `no_data` are free: keep them for a manual check.

The exact input used for the example below:

```
{
  "websites": [
    "doctolib.fr",
    "qonto.com",
    "alan.com",
    "swile.co",
    "backmarket.fr",
    "malt.fr",
    "lydia-app.com",
    "pennylane.com",
    "contentsquare.com",
    "ledger.com",
    "hetzner.com",
    "ionos.de",
    "personio.de",
    "n26.com",
    "celonis.com",
    "otto.de",
    "bring.no",
    "finn.no",
    "vipps.no",
    "kahoot.com",
    "supercell.com",
    "wolt.com",
    "rovio.com",
    "bol.com",
    "mollie.com",
    "adyen.com",
    "odoo.com",
    "showpad.com",
    "satispay.com",
    "glovoapp.com"
  ]
}
```

## Real result

Benchmark run of 5 December 2026 (started 03:57 UTC) on 30 European company websites, with the Actor's enrichment code run outside Apify (so there is no Apify run ID), 6 websites in parallel, median 2.7 s per website. Each item is the benchmark's summary of one output row (raw file: benchmarks/results-2026-12-05.json in the Actor's source); lydia-app.com redirected to sumeria.eu, the domain shown in the results. Two named personal e-mail addresses and one sample address from a form placeholder are not shown on this page. 30 item(s); the first 4 are shown below.

21 of 30 domains came back with a legal name and 14 with a company or VAT number confirmed by an official source; 21 with a public business e-mail; technologies were detected for 30. 26 rows were enriched, which at $0.005 each comes to $0.13; the 4 blocked or unreachable websites are free.

| Domain | Status | Legal name | Company or VAT number | Primary e-mail | Technologies |
| --- | --- | --- | --- | --- | --- |
| malt.fr | blocked |  |  |  | 4 |
| qonto.com | ok | QONTO (QONTO) | 819489626 |  | 15 |
| swile.co | ok | SWILE (SWILE) | 824012173 | dpo@swile.co | 18 |
| backmarket.fr | ok | JUNG S.A.S (BACK MARKET) (J.G) | 804049476 | [not shown: sample address from a form placeholder] | 13 |
| contentsquare.com | ok | Content Square SAS |  | contact-fr@contentsquare.com | 21 |
| doctolib.fr | ok | DOCTOLIB | 794598813 | contact.dataprivacy@doctolib.fr | 7 |
| ledger.com | ok | Ledger SAS |  | media@ledger.com | 11 |
| personio.de | unreachable |  |  |  | 13 |
| hetzner.com | ok | Hetzner Online GmbH | DE812871812 | abuse@hetzner.com | 5 |
| celonis.com | ok |  |  | info@celonis.com | 16 |
| n26.com | ok | Upvest Securities GmbH |  | presse@n26.com | 9 |
| bring.no | ok | POSTEN BRING AS | 984661185 |  | 7 |
| ionos.de | ok | IONOS SE | DE815563912 | info@ionos.de | 5 |
| finn.no | ok |  |  |  | 9 |
| kahoot.com | ok | Kahoot! |  | schools@kahoot.com | 18 |
| otto.de | ok | Otto GmbH | DE340596305 | barrierefrei@otto.de | 9 |
| vipps.no | ok | VIPPS MOBILEPAY AS | 918713867 | [not shown: named personal address] | 9 |
| alan.com | ok | ALAN | 818353070 | contact@alan.com | 6 |
| supercell.com | ok | Supercell Oy | 2336509-6 | legal-requests@supercell.com | 13 |
| rovio.com | ok | Rovio Entertainment Ltd. |  | legal@rovio.com | 14 |
| bol.com | blocked |  |  |  | 11 |
| mollie.com | ok | Mollie B.V. |  | [not shown: named personal address] | 12 |
| wolt.com | ok |  |  | support@wolt.com | 25 |
| adyen.com | ok | ADYEN N.V. | NL817154243B01 | ir@adyen.com | 16 |
| glovoapp.com | blocked |  |  |  | 14 |
| satispay.com | ok | Satispay Europe S.A. |  | business@satispay.com | 13 |
| showpad.com | ok |  |  | press@showpad.com | 11 |
| odoo.com | ok |  |  |  | 3 |
| pennylane.com | ok | PENNYLANE | 880265921 | contact@pennylane.com | 20 |
| sumeria.eu | ok | LYDIA SOLUTIONS | 534479589 | contact@sumeria.eu | 9 |

```
[
  {
    "domain": "malt.fr",
    "status": "blocked",
    "brand": null,
    "legalName": null,
    "id": null,
    "email": null,
    "tech": 4
  },
  {
    "domain": "qonto.com",
    "status": "ok",
    "brand": "Qonto",
    "legalName": "QONTO (QONTO)",
    "id": "819489626",
    "email": null,
    "tech": 15
  },
  {
    "domain": "swile.co",
    "status": "ok",
    "brand": "Swile",
    "legalName": "SWILE (SWILE)",
    "id": "824012173",
    "email": "dpo@swile.co",
    "tech": 18
  },
  {
    "domain": "backmarket.fr",
    "status": "ok",
    "brand": "Back Market",
    "legalName": "JUNG S.A.S (BACK MARKET) (J.G)",
    "id": "804049476",
    "email": "[not shown: sample address from a form placeholder]",
    "tech": 13
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=enrich-company-domains-with-legal-name-and-vat)

## Official references

- [VIES, by the European Commission](https://ec.europa.eu/taxation_customs/vies/): check one VAT number by hand.
- [GLEIF API](https://www.gleif.org/en/lei-data/gleif-api): the official source of LEI data.

## Frequently asked questions

**What is charged?**

$0.005 per website where a legal identity or a public business contact was found ($5.00 per 1,000 on the Apify free plan). Invalid, unreachable, blocked, duplicate and empty websites are free.

**Does it return personal data?**

Only business contacts that companies publish about themselves, such as a contact e-mail or phone number; no directors' names. The legal basis is legitimate interest; you are responsible for how you use the results: respect the right to object and offer an unsubscribe link in any prospecting e-mail.

**Does it give headcount or revenue?**

No. It reports what the website and official sources state. For firmographic estimates, use a commercial data provider.

**Can I enrich from company names instead of domains?**

No. Give a website, an LEI, or a national number from France, Norway, Finland or Estonia in Company IDs.

## Related guides and tools

- [Verify Suppliers' Legal Entity from Their Websites (KYB)](https://plainprobe.github.io/use-cases/verify-supplier-legal-entity-from-website/)
- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [Find the E-mail Address of a Domain Name](https://plainprobe.github.io/use-cases/find-email-address-from-domain-name/)
- [How to Find the Company Behind a Website (Legal Name, VAT)](https://plainprobe.github.io/guides/find-company-behind-a-website/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
