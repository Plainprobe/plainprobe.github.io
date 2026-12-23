Source: https://plainprobe.github.io/use-cases/supplier-due-diligence-across-europe/

Updated 23 December 2026

# Supplier Due Diligence in Europe: FR, NO, FI, EE Registers

Onboarding suppliers from several countries means visiting one register per country, each in its own language and format.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=supplier-due-diligence-across-europe) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Write each supplier as `COUNTRY:number` (FR, NO, FI, EE) or `LEI:` and its code.
2. Paste the list in **Company IDs (optional registry lookup)**.
3. Run; every record has the same fields whatever the country.
4. Review `companyStatus`, `riskSignals` and the `lei` status.

The exact input used for the example below:

```
{
  "companyIds": [
    "FR:855200887",
    "NO:923609016",
    "FI:0112038-9"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `9vyHpV0PcYgMRB2o0` on 2026-12-23: status SUCCEEDED, 3 item(s), 3.6 s of run time. Output shortened for reading (long text cut with “…”).

- **EQUINOR ASA**: active, VAT `NO923609016MVA`, LEI `OW6OFBNCKXC4US5C7523`
- **Nokia Oyj**: active, VAT `FI01120389`, LEI `549300A0JPRWG1KI7U06`
- **COMPAGNIE GENERALE DES ETABLISSEMENTS MICHELIN (CGEM)**: active, VAT `FR09855200887`, LEI `549300SOSI58J6VIW052`

```
[
  {
    "input": "NO:923609016",
    "status": "ok",
    "registry": {
      "query": {
        "country": "NO",
        "id": "923609016",
        "name": null,
        "lei": null
      },
      "status": "ok",
      "country": "NO",
      "legalName": "EQUINOR ASA",
      "identifiers": {
        "national": "923609016",
        "nationalScheme": "NO-ORGNR",
        "vat": "NO923609016MVA",
        "lei": "OW6OFBNCKXC4US5C7523"
      },
      "legalForm": {
        "code": "ASA",
        "label": "Allmennaksjeselskap"
      },
      "companyStatus": "active",
      "incorporationDate": "1972-09-18",
      "dissolutionDate": null,
      "registeredAddress": {
        "street": "Forusbeen 50",
        "postalCode": "4035",
        "city": "STAVANGER",
        "country": "NO"
      },
      "activity": {
        "code": "06.100",
        "scheme": "NACE (SN2007)",
        "label": "Utvinning av råolje"
      },
      "shareCapital": {
        "amount": 5976872600,
        "currency": "NOK"
      },
      "lei": {
        "status": "ISSUED",
        "nextRenewalDate": "2027-11-09"
      },
      "riskSignals": [],
      "source": {
        "name": "Brønnøysund Register Centre (Enhetsregisteret)",
        "licence": "NLOD 2.0",
        "url": "https://data.brreg.no/enhetsregisteret/api/enheter/923609016",
        "retrievedAt": "2026-12-23T08:02:39.858Z"
      },
      "error": null,
      "leiError": null
    }
  },
  {
    "input": "FI:0112038-9",
    "status": "ok",
    "registry": {
      "query": {
        "country": "FI",
        "id": "0112038-9",
        "name": null,
        "lei": null
      },
      "status": "ok",
      "country": "FI",
      "legalName": "Nokia Oyj",
      "identifiers": {
        "national": "0112038-9",
        "nationalScheme": "FI-YTUNNUS",
        "vat": "FI01120389",
        "lei": "549300A0JPRWG1KI7U06"
      },
      "legalForm": {
        "code": "17",
        "label": "Public limited company"
      },
      "companyStatus": "active",
      "incorporationDate": "1896-12-19",
      "dissolutionDate": null,
      "registeredAddress": {
        "street": "Karakaari 7",
        "postalCode": "02610",
        "city": "ESPOO",
        "country": "FI"
      },
      "activity": {
        "code": "70100",
        "scheme": "TOL 2008 (NACE)",
        "label": "Activities of head offices"
      },
      "shareCapital": {
        "amount": null,
        "currency": null
      },
      "lei": {
        "status": "ISSUED",
        "nextRenewalDate": "2027-10-09"
      },
      "riskSignals": [],
      "source": {
        "name": "Finnish Patent and Registration Office (PRH), YTJ open data",
        "licence": "CC BY 4.0",
        "url": "https://avoindata.prh.fi/opendata-ytj-api/v3/companies?businessId=0112038-9",
        "retrievedAt": "2026-12-23T08:02:40.534Z"
      },
      "error": null,
      "registrySituations": [],
      "leiError": null
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=supplier-due-diligence-across-europe)

## Official references

- [European e-Justice Portal: business registers](https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en): official search across EU countries.
- [VIES, by the European Commission](https://ec.europa.eu/taxation_customs/vies/): check one VAT number by hand.

## Frequently asked questions

**Which countries are covered?**

France, Norway, Finland and Estonia by national number, plus the global LEI index (GLEIF).

**Can I search by name?**

No, by number only.

**Is the data official?**

Yes; each record names its source register.

## Related guides and tools

- [Check if a French Company Is Closed or Insolvent (BODACC)](https://plainprobe.github.io/use-cases/check-if-a-french-company-is-closed/)
- [Get the French VAT Number from a SIREN (Bulk)](https://plainprobe.github.io/use-cases/french-vat-number-from-siren/)
- [Verify Suppliers' Legal Entity from Their Websites (KYB)](https://plainprobe.github.io/use-cases/verify-supplier-legal-entity-from-website/)
- [How to Look Up a Company's LEI Code (Free GLEIF API)](https://plainprobe.github.io/guides/lei-code-lookup/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
