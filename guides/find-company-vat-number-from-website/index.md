Source: https://plainprobe.github.io/guides/find-company-vat-number-from-website/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Find a Company's VAT Number From Its Website

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

A European company's VAT number is usually printed in its legal notice (Impressum in Germany and Austria, mentions légales in France, imprint, aviso legal, note legali), linked from the footer; failing that, look in the footer itself, the terms of sale, the privacy policy and on invoices. Search the page for the local label (VAT, TVA, USt-IdNr, P.IVA, BTW, NIF/CIF, MOMS, ALV), add the two-letter country prefix if it is missing, check the format, then confirm it in EU VIES. VIES says valid or invalid and, for most countries, returns the registered name: adyen.com publishes NL817154243B01, which VIES returns as ADYEN N.V. For Germany it returns no name, so hetzner.com's DE812871812 comes back only as valid.

## Step by step

1. **Open the legal notice**: Follow the footer link named Impressum, mentions légales, imprint, legal notice, aviso legal or note legali. If there is none, read the footer, the terms of sale and the privacy policy.
2. **Search for the VAT label**: Look for the label used in the site's language: VAT, TVA, USt-IdNr, UID, P.IVA, BTW, NIF or CIF, MOMS, ALV, MVA. Copy the number next to it, not the company number or the phone number nearby.
3. **Normalise the number**: Remove spaces, dots and hyphens, and add the country prefix if the site prints only the digits (an Italian partita IVA, for example). Greece uses EL, not GR.
4. **Check the format**: Compare it with the format of its country in the table below; for France, check that the two-character key matches the SIREN.
5. **Confirm it in VIES**: Enter the number in EU VIES. Read the status and, when the country returns it, the registered name, and compare that name with the company you expect.

## Where websites print the VAT number

The E-Commerce Directive (2000/31/EC, article 5) requires an online service provider established in the EU to publish its VAT number when it has one, so most company websites in Europe show it somewhere. In order of likelihood:

1. **The legal notice**: *Impressum* (Germany, Austria), *mentions légales* (France), *imprint* or *legal notice*, *aviso legal* (Spain), *note legali* (Italy). Hetzner publishes DE812871812 on its legal notice page, next to its commercial register entry HRB 6089.
2. **The footer** of every page: common in Italy (partita IVA), the Netherlands and Belgium.
3. **The terms of sale** and the **privacy policy**, which names the data controller and often its numbers.
4. **Invoices, order confirmations and quotes**: an EU invoice must show the seller's VAT number, so a past invoice is the most reliable source when you are already a customer.
5. **The page source**: Organization markup (JSON-LD) sometimes carries a `vatID` or `taxID` property.

The number is not always on the main domain. Check the web shop, the investor or corporate site and the legal pages of a subdomain before concluding that a company publishes none.

## The label in each language

| Language or country | Labels you will see |
| --- | --- |
| English | VAT, VAT no., VAT reg. no., VAT ID, VAT number |
| French | TVA, N° TVA intracommunautaire, TVA intracommunautaire |
| German | USt-IdNr., Umsatzsteuer-Identifikationsnummer, UID-Nr. (Austria), MwSt-Nr. |
| Italian | P.IVA, Partita IVA |
| Spanish, Portuguese | NIF, CIF, IVA |
| Dutch (Netherlands, Belgium) | BTW, BTW-nummer |
| Danish, Swedish | Momsnr., Momsregistreringsnummer (MOMS) |
| Finnish | ALV, ALV-numero |
| Norwegian | MVA (after the organisation number) |
| Czech, Polish | DIČ, NIP |

Some labels are ambiguous: *IVA* alone can be Spanish or Italian, *NIF* can be Spanish or Portuguese, and *BTW* can be Dutch or Belgian. Use the country of the website, its language and the address to choose the prefix, then let the format decide.

## VAT number formats by country

The number is the two-letter country code followed by the national part. These are the formats our validator accepts (country code first, then the national part):

| Country | Prefix | National part |
| --- | --- | --- |
| Austria | AT | U + 8 digits |
| Belgium | BE | 10 digits starting with 0 or 1 (the enterprise number) |
| Bulgaria | BG | 9 or 10 digits |
| Croatia | HR | 11 digits |
| Cyprus | CY | 8 digits + 1 letter |
| Czech Republic | CZ | 8 to 10 digits |
| Denmark | DK | 8 digits (the CVR number) |
| Estonia | EE | 9 digits |
| Finland | FI | 8 digits (the Business ID without its hyphen) |
| France | FR | 2-character key + 9-digit SIREN |
| Germany | DE | 9 digits |
| Greece | EL | 9 digits |
| Hungary | HU | 8 digits |
| Ireland | IE | 7 digits + 1 or 2 letters, or digit, letter, 5 digits, letter |
| Italy | IT | 11 digits |
| Latvia | LV | 11 digits |
| Lithuania | LT | 9 or 12 digits |
| Luxembourg | LU | 8 digits |
| Malta | MT | 8 digits |
| Netherlands | NL | 9 digits + B + 2 digits |
| Poland | PL | 10 digits |
| Portugal | PT | 9 digits |
| Romania | RO | 2 to 10 digits |
| Slovakia | SK | 10 digits |
| Slovenia | SI | 8 digits |
| Spain | ES | 9 characters: a letter or digit, 7 digits, a letter or digit |
| Sweden | SE | 10 digits + 01 (the organisation number + 01) |
| Northern Ireland | XI | 9 or 12 digits |
| **Not in VIES** |  |  |
| United Kingdom | GB | 9 or 12 digits |
| Norway | NO | 9-digit organisation number (modulus 11) + MVA |
| Switzerland | CH | E + 9 digits |

Real examples from our 5 December 2026 test: `DE812871812` (hetzner.com), `DE340596305` (otto.de), `DE815563912` (ionos.de), `NL817154243B01` (adyen.com), `FR03529991119` (ledger.com).

## How to check it

**1. Format and check digits.** A number that does not fit its country's format is a typo, or not a VAT number at all. France has an extra test that needs no lookup: the two-digit key is computed from the SIREN as `(12 + 3 × (SIREN mod 97)) mod 97`. Ledger's legal notice publishes `FR03529991119`: 529991119 mod 97 = 94, 12 + 3 × 94 = 294, 294 mod 97 = 3, so the key is 03 and the number matches the company's SIREN 529991119.

**2. VIES.** The European Commission's VIES service (ec.europa.eu/taxation_customs/vies) is free and says whether the number is valid for intra-EU trade. What it returns depends on the member state:

| Website | VAT number published | VIES answer (5 December 2026) |
| --- | --- | --- |
| adyen.com | NL817154243B01 | valid, name ADYEN N.V. |
| hetzner.com | DE812871812 | valid, no name or address (Germany does not return them) |
| otto.de | DE340596305 | valid |
| ionos.de | DE815563912 | valid |
| proximus.be | BE enterprise number | valid, name SA DPU PROXIMUS |

For a German number, VIES confirms that the number exists, not that it belongs to the company you think; match the name from the website's legal notice and the commercial register entry printed next to it (Hetzner: HRB 6089). VIES is also sometimes unavailable: in our 30-website test it did not answer for 3 of them, so retry before concluding that a number is invalid.

**3. Company numbers that are VAT numbers.** In Belgium the enterprise number (KBO/BCE) is the VAT number with the prefix `BE`; in Denmark the CVR number is the VAT number with `DK`; in Sweden the organisation number becomes the VAT number with `SE` in front and `01` at the end. So a Belgian, Danish or Swedish website that shows only its company number has also given you its VAT number, and VIES can check it. For proximus.be, the Belgian enterprise number checked in VIES returned SA DPU PROXIMUS.

More on VIES requests and error codes: [How to validate an EU VAT number](https://plainprobe.github.io/guides/validate-eu-vat-number/).

## Pitfalls

- **VAT groups.** Where a country allows VAT grouping, several companies can share one VAT number, and the name VIES returns can be the group or its representative rather than the company that runs the website. Confirm the entity with its own company number in the national register.
- **Several entities on one page.** Group and partner websites often list the operator, a parent company and payment or investment partners, each with its own number. The legal name read on n26.com in our test was Upvest Securities GmbH, a partner, not the brand. Take the number next to the entity named like the brand, not the first one on the page.
- **Numbers without a prefix.** Italian sites usually print the 11-digit partita IVA alone; Spanish ones a 9-character NIF. Add the prefix from the label and the country, then check the format. A digit run longer than the format allows is not that number: it may be glued to a phone number or a postcode.
- **The company number is not the VAT number**, except in Belgium, Denmark and Sweden. A German HRB number, a French SIREN or a Dutch KvK number cannot be sent to VIES as such; for France, compute the key from the SIREN as shown above.
- **The UK and Norway are not in VIES** (nor is Switzerland). Norwegian numbers are organisation numbers followed by MVA, confirmed in the Brønnøysund Register Centre.
- **No number at all.** Of the 26 readable websites in our test, 5 published no legal identity we could find. Look at invoices, or search the national register by exact legal name.
- **Websites that refuse robots.** 4 of the 30 websites refused automated visits. Read them in a browser instead of trying to get around the protection.

## Do it for a list of websites in one call

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) ([on Apify](https://apify.com/plainprobe/company-enrichment-by-domain)) runs the steps above for each website: it reads the home page and the legal, contact and about pages (robots.txt respected), finds the VAT number under any of the labels above, with or without its prefix, discards numbers that fail their format test (including the French key), and checks the rest in EU VIES; French, Norwegian, Finnish and Czech company numbers are also checked in their national registers. Input:

```
{"websites": ["hetzner.com", "adyen.com", "otto.de"]}
```

Real output for hetzner.com on 5 December 2026, shortened:

```
{
  "domain": "hetzner.com",
  "status": "ok",
  "company": {"legalName": "Hetzner Online GmbH", "country": "DE"},
  "identity": {
    "verification": "eu_vat",
    "confidence": 85,
    "identifiers": [
      {"type": "DE_HANDELSREGISTER", "value": "HRB 6089", "foundOn": "https://www.hetzner.com/legal/legal-notice/"},
      {"type": "VAT", "value": "DE812871812", "foundOn": "https://www.hetzner.com/legal/legal-notice/"}
    ],
    "vat": {"number": "DE812871812", "status": "valid", "valid": true, "name": null, "address": null, "source": "EU VIES"},
    "evidence": ["VAT DE812871812 confirmed valid by EU VIES"]
  }
}
```

Each row says where the number was found, what VIES answered, and how the identity was verified. When VIES does not answer, the row says so in `errors` (`VIES_UNAVAILABLE`) instead of reporting the number as invalid. In the 30-website test, the VAT check through VIES confirmed the legal entity of hetzner.com, adyen.com, otto.de and ionos.de. It costs $0.005 per enriched company; websites where nothing is found, blocked or unreachable are free.

For one website at a time, without an account, the x402 endpoint returns the same verified identity:

```
GET https://plainprobe-x402.plainprobe.workers.dev/v1/identity?domain=hetzner.com
```

It answers `402 Payment Required` with the price, $0.01 per verified identity, paid in USDC on Base; only verified answers are charged, and not found, invalid input and errors are free. If you already have the VAT number, `GET /v1/vat?vat=` checks it in VIES. Details: [Plainprobe for AI agents](https://plainprobe.github.io/for-ai-agents/). To find the full legal identity behind a website, not only its VAT number, see [How to find the company behind a website](https://plainprobe.github.io/guides/find-company-behind-a-website/).

## Official references

- [VIES, by the European Commission](https://ec.europa.eu/taxation_customs/vies/): check one VAT number by hand.

## Frequently asked questions

**Where is the VAT number on a company website?**

In the legal notice (Impressum, mentions légales, imprint, aviso legal, note legali), usually linked from the footer; otherwise in the footer itself, the terms of sale, the privacy policy or on invoices. Italian websites often print the partita IVA in the footer of every page.

**How do I check that a VAT number is real?**

Enter it in VIES, the free service of the European Commission. It says whether the number is valid for intra-EU trade; many member states also return the registered name and address, but Germany returns only valid or invalid. Check the format and, for France, the key derived from the SIREN before the lookup.

**Can I check a UK or Norwegian VAT number in VIES?**

No. VIES covers the 27 EU member states and Northern Ireland (XI prefix) only. A GB number has 9 or 12 digits; a Norwegian VAT number is the 9-digit organisation number followed by MVA, which the Brønnøysund Register Centre confirms.

**How do I get the VAT numbers of many companies from their websites?**

Use a tool that reads each website's legal pages, validates the numbers it finds and checks them in VIES. Plainprobe Company Enrichment by Domain does this for a list of domains on Apify ($0.005 per enriched company, free when nothing is found), and the x402 endpoint /v1/identity does it for one domain at $0.01 per verified identity.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
