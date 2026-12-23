Source: https://plainprobe.github.io/guides/find-company-behind-a-website/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Find the Company Behind a Website (Legal Name, VAT)

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

To find the company behind a website, open its legal notice (mentions légales in France, Impressum in Germany and Austria, aviso legal in Spain, note legali in Italy; in other countries the footer, the terms and the privacy policy), copy the legal name and the company or VAT number it publishes, then confirm that number in an official source: the national business register, EU VIES for a VAT number and GLEIF for an LEI. Compare the official name with the brand, because they often differ: sumeria.eu is run by LYDIA SOLUTIONS. On 30 European company websites tested on 5 December 2026, this method confirmed the legal entity of 14 in an official source; 4 refused automated visits.

## Step by step

1. **Open the legal notice**: Look for a link named mentions légales, Impressum, imprint, legal notice, aviso legal or note legali, usually in the footer. If there is none, read the footer, the terms of sale and the privacy policy.
2. **Copy the identifiers**: Note the exact legal name, the legal form and every number: company number (SIREN, HRB, Companies House, org.nr, Y-tunnus, KvK), VAT number and LEI.
3. **Check the format**: Validate each number's length and check digit before any lookup; this catches typos and numbers that are not company numbers.
4. **Confirm in an official source**: Look the company number up in the national business register, the VAT number in EU VIES and the LEI in GLEIF. Read the status: active, in liquidation or dissolved.
5. **Compare name and brand**: Check that the official name is the entity you expect to deal with. When the website names a different company than the brand, find out why before signing or paying.

## Where the legal notice lives, country by country

Across the EU, the E-Commerce Directive (2000/31/EC, article 5) requires an online service provider to publish its name, geographic address, e-mail address, trade register and registration number, and VAT number. Each country names the page differently:

| Country | Where to look | What you usually find |
| --- | --- | --- |
| France | *Mentions légales* (required by the LCEN law), often `/mentions-legales` | Raison sociale, legal form, share capital, RCS city and SIREN, VAT number |
| Germany, Austria | *Impressum* (§ 5 DDG in Germany, ECG in Austria), often `/impressum` | Company name and legal form, register court and HRB/HRA number (FN in Austria), USt-IdNr (UID in Austria) |
| United Kingdom | Footer, *Legal* or terms page (company disclosure rules) | Registered name, company number, registered office, place of registration |
| Spain | *Aviso legal* (LSSI law) | Razón social, CIF/NIF, Registro Mercantil entry |
| Italy | *Note legali* and the footer | Ragione sociale and partita IVA, usually in the footer of every page |
| Netherlands, Belgium | Footer, *colofon*, terms or privacy page | KvK number and BTW number; Belgian enterprise number (KBO/BCE) |
| Nordic countries | No fixed page: footer, privacy policy, terms, web shop pages | Org.nr (Norway), Y-tunnus (Finland), MVA or VAT number |

Two other places help everywhere: the **privacy policy**, which must name the data controller under article 13 of the GDPR, and the **Organization markup** (JSON-LD) in the page source, which sometimes carries `legalName`, `vatID` or `taxID`. The number is not always on the main site: Supercell's Finnish Business ID appears on `store.supercell.com`, not on its legal documents page.

## Which identifiers to look for

| Identifier | Country | Format | Real example (5 December 2026) |
| --- | --- | --- | --- |
| SIREN (SIRET, RCS) | France | 9 digits with a Luhn check digit; SIRET = SIREN + 5 digits | Qonto: 819489626 |
| Handelsregister | Germany | Court + HRB or HRA + number | Hetzner Online GmbH: HRB 6089 |
| USt-IdNr | Germany | `DE` + 9 digits | Hetzner: DE812871812 |
| Firmenbuchnummer, UID | Austria | FN + digits + letter; `ATU` + 8 digits |  |
| Companies House number | United Kingdom | 8 characters (digits, or 2 letters + 6 digits) |  |
| Organisasjonsnummer | Norway | 9 digits, modulus 11; VAT form `NO` + number + `MVA` | Vipps MobilePay: 918713867 |
| Y-tunnus (Business ID) | Finland | 7 digits, hyphen, check digit; VAT `FI` + 8 digits | Supercell Oy: 2336509-6, VAT FI23365096 |
| KvK number, BTW | Netherlands | 8 digits; VAT `NL` + 9 digits + `B` + 2 digits | Adyen: NL817154243B01 |
| Enterprise number | Belgium | 10 digits; the VAT number is `BE` + the same digits |  |
| Partita IVA, CIF/NIF | Italy, Spain | 11 digits; 9 characters starting or ending with a letter |  |
| IČO | Czech Republic | 8 digits; VAT (DIČ) `CZ` + the IČO for companies | Apify Technologies s.r.o.: 04788290 |
| Registry code | Estonia | 8 digits |  |
| LEI | Worldwide | 20 characters (ISO 17442) | Supercell Oy: 743700MSCHABJ4XW2532 |

Check the length and the check digit before any lookup. A legal notice is full of other numbers (phone numbers, share capital, postcodes), and a random 9-digit number is not a SIREN until its Luhn check passes and the register knows it. More on formats: [validate a SIREN or SIRET](https://plainprobe.github.io/guides/validate-siren-siret-number/) and [validate an EU VAT number](https://plainprobe.github.io/guides/validate-eu-vat-number/). Where to find the VAT number on a website and how to check it: [How to find a company's VAT number from its website](https://plainprobe.github.io/guides/find-company-vat-number-from-website/).

## Verify the identifiers in official sources

1. **National register**: France, Annuaire des Entreprises or the free Recherche d'entreprises API; Norway, the Brønnøysund Register Centre; Finland, PRH / YTJ open data; Czech Republic, the ARES register; Estonia, the e-Business Register; United Kingdom, Companies House; Germany, the common register portal handelsregister.de; Netherlands, KvK. Read the exact legal name, the status, the incorporation date and the registered address.
2. **EU VIES** for a VAT number: valid or not for intra-EU trade. Some countries also return the name and address; for Hetzner's DE812871812, VIES answered *valid* with no name, as it does for German numbers. VIES is sometimes unavailable: in our test it did not answer for 3 of 30 websites, so retry before concluding.
3. **GLEIF** for an LEI: the record links to the national register and shows the renewal status. Supercell Oy's LEI had not been renewed (next renewal date 28 July 2026), a small signal worth knowing in a KYB file.

A number confirmed in an official source settles the legal identity; a name read on a page does not. Background on each register: [How to verify a European company](https://plainprobe.github.io/guides/verify-european-company/); LEI details: [LEI lookup](https://plainprobe.github.io/guides/lei-code-lookup/).

## Pitfalls seen on 30 real company websites

We ran the method on 30 European company websites (France, Germany, Norway, Finland, Netherlands, Belgium, Italy, Spain) on 5 December 2026. What went wrong, and what to do about it:

- **The brand is not the legal name.** sumeria.eu is operated by **LYDIA SOLUTIONS** (SIREN 534479589), backmarket.fr by JUNG S.A.S, bring.no by POSTEN BRING AS, vipps.no by VIPPS MOBILEPAY AS. Match on the number; flag the cases where the official name does not resemble the brand, as sumeria.eu does.
- **The page names another company.** The legal name read on n26.com was Upvest Securities GmbH, which does not match the brand. Group and partner websites often list several entities (the operator, a parent, a payment or investment partner): pick the one named like the brand and keep the others aside rather than taking the first name on the page.
- **No number at all.** Of the 26 websites that could be read, 5 published no legal identity we could find (celonis.com, finn.no, wolt.com, showpad.com, odoo.com) and 6 only a legal name without a number. For those, search the register by exact name and confirm with the address.
- **Websites that refuse robots.** malt.fr, bol.com and glovoapp.com answered with bot protection and personio.de with HTTP 429 (too many requests). Read them by hand in a browser; do not try to get around the protection.
- **Directory tools that match the wrong domain.** A tool that looks companies up in a commercial directory returned another company for 5 of the 30 domains: alan.com came back as alan-agency.com, malt.fr as axhotelsmalta.com, bring.no as getbring.com, otto.de as otto-js.com and bol.com as bolstr.com. Always check that the domain in the answer is the domain you asked about.

## Do it in one call: the supercell.com example

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) runs the steps above for each website: it reads the home page and the legal, contact and about pages (10 pages per site by default, robots.txt respected), validates every identifier it finds, checks it in the registers of France, Norway, Finland and the Czech Republic, in EU VIES and in GLEIF, and says how sure it is. Input:

```
{"websites": ["supercell.com"]}
```

Real output of 5 December 2026, shortened:

```
{
  "domain": "supercell.com",
  "status": "ok",
  "company": {"name": "Supercell", "legalName": "Supercell Oy", "legalNameSource": "official_registry", "country": "FI"},
  "identity": {
    "verification": "official_registry",
    "confidence": 95,
    "nameConsistent": true,
    "identifiers": [{"type": "FI_YTUNNUS", "value": "2336509-6", "foundOn": "https://store.supercell.com/"}],
    "registry": {
      "legalName": "Supercell Oy",
      "nationalId": "2336509-6",
      "vatNumber": "FI23365096",
      "lei": "743700MSCHABJ4XW2532",
      "companyStatus": "active",
      "incorporationDate": "2010-07-16",
      "registeredAddress": {"street": "Jätkäsaarenlaituri 1", "postalCode": "00180", "city": "HELSINKI", "country": "FI"},
      "riskSignals": [{"code": "LEI_LAPSED", "detail": "LEI 743700MSCHABJ4XW2532 was not renewed (next renewal date 2026-07-28)"}],
      "source": {"name": "Finnish Patent and Registration Office (PRH), YTJ open data", "licence": "CC BY 4.0"}
    },
    "evidence": ["FI-YTUNNUS 2336509-6 published on the website and found in the official registry"]
  },
  "contacts": {"primaryEmail": "legal-requests@supercell.com"},
  "domainProfile": {"emailProvider": "Google Workspace", "dmarcPolicy": "quarantine"}
}
```

The Business ID was found on the web shop subdomain, confirmed in the Finnish register (status, incorporation date, address, VAT number) and linked to GLEIF, which flagged the lapsed LEI; the whole website took 1.6 seconds. On the 30-website test, 14 legal identities were confirmed in an official source and no row was matched to another company's domain; the 4 blocked or unreachable websites were returned as such and not charged. It costs $0.005 per enriched company, and websites where nothing is found are free. If you already have the company number, put it in **Company IDs (optional registry lookup)** (for example `FR:552100554` or `LEI:743700MSCHABJ4XW2532`) and the same Actor queries the register directly.

Worked examples on the same 30 websites: [verify the legal entity of a supplier list](https://plainprobe.github.io/use-cases/verify-supplier-legal-entity-from-website/) and [enrich a list of company domains with legal name, VAT and contacts](https://plainprobe.github.io/use-cases/enrich-company-domains-with-legal-name-and-vat/). To add the company's logo and brand colour to each row, see [how to get a company logo from a domain](https://plainprobe.github.io/guides/get-company-logo-from-domain/).

## Personal data

Legal notices identify companies, but they can also name people (a publication director, a sole trader). Keep to what you need: the legal entity and business contacts the company publishes. If you store contact details, your legal basis is usually legitimate interest under the GDPR; record it, honour the right to object and offer an unsubscribe link in any prospecting e-mail. Company Enrichment by Domain returns business contacts only and no directors' names; you remain responsible for how you use the results.

## Official references

- [European e-Justice Portal: business registers](https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en): official search across EU countries.
- [RFC 9083, RDAP responses](https://www.rfc-editor.org/rfc/rfc9083): the meaning of each JSON field.

## Frequently asked questions

**How do I find out which company is behind a website?**

Open the legal notice (mentions légales, Impressum, imprint, aviso legal, note legali) or, when there is none, the footer, the terms of sale and the privacy policy, which must name the data controller under the GDPR. Copy the legal name and the company or VAT number, then confirm the number in the official business register of the country, in EU VIES for a VAT number and in GLEIF for an LEI.

**Is the WHOIS record of the domain enough?**

No. Since the GDPR, registrant names are redacted in most WHOIS and RDAP answers, and the registrant can be an agency or a group company. The domain record gives dates and the registrar; the legal identity comes from the legal notice and an official register.

**Why is the legal name different from the brand?**

Brands are trade names; the legal entity can have another name. In our 5 December 2026 test, sumeria.eu is operated by LYDIA SOLUTIONS, backmarket.fr by JUNG S.A.S and bring.no by POSTEN BRING AS. Match on the company number, not on the name.

**How do I check that a European VAT number is valid?**

Use VIES, the free service of the European Commission. It says whether the number is registered for intra-EU trade; some member states also return the registered name and address, others (Germany, for example) only valid or invalid. UK (GB) and Norwegian VAT numbers are not in VIES.

**What if the website blocks automated visitors?**

Open it in a normal browser and read the legal notice by hand. In our test, 4 of 30 company websites refused automated visits (bot protection or HTTP 429); a responsible tool reports them as blocked instead of getting around the protection.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).

[Version française de cette page](https://plainprobe.github.io/fr/guides/trouver-entreprise-derriere-un-site/)
