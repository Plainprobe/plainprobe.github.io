Source: https://plainprobe.github.io/use-cases/french-vat-number-from-siren/

Updated 23 December 2026

# Get the French VAT Number from a SIREN (Bulk)

Invoices to EU businesses need the client's VAT number. The French one is derived from the SIREN with a checksum key.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=french-vat-number-from-siren) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Put `FR:` before each SIREN and paste the list in **Company IDs (optional registry lookup)**.
2. Read `registry.identifiers.vat`.
3. Compare `registry.legalName` with the name on the invoice.
4. Before you invoice without VAT, check that the number is active in the EU VIES service.

The exact input used for the example below:

```
{
  "companyIds": [
    "FR:552032534",
    "FR:443061841"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `bBITU6VHhjcqrGhp9` on 2026-12-23: status SUCCEEDED, 2 item(s), 5.7 s of run time. Output shortened for reading (long text cut with “…”).

- **DANONE**: active, VAT `FR27552032534`, LEI `969500KMUQ2B6CBAF162`
- **GOOGLE FRANCE**: active, VAT `FR64443061841`, LEI `9845004B3AADDD5FB669`

```
[
  {
    "input": "FR:552032534",
    "status": "ok",
    "registry": {
      "query": {
        "country": "FR",
        "id": "552032534",
        "name": null,
        "lei": null
      },
      "status": "ok",
      "country": "FR",
      "legalName": "DANONE",
      "identifiers": {
        "national": "552032534",
        "nationalScheme": "FR-SIREN",
        "vat": "FR27552032534",
        "lei": "969500KMUQ2B6CBAF162"
      },
      "legalForm": {
        "code": "5599",
        "label": null
      },
      "companyStatus": "active",
      "incorporationDate": "1955-01-01",
      "dissolutionDate": null,
      "registeredAddress": {
        "street": "59-61 RUE LA FAYETTE 75009 PARIS",
        "postalCode": "75009",
        "city": "PARIS",
        "country": "FR"
      },
      "activity": {
        "code": "70.10Z",
        "scheme": "NAF rev. 2 (NACE-based)",
        "label": null
      },
      "shareCapital": {
        "amount": null,
        "currency": null
      },
      "lei": {
        "status": "ISSUED",
        "nextRenewalDate": "2027-07-06"
      },
      "riskSignals": [],
      "source": {
        "name": "French government company search API (recherche-entreprises.api.gouv.fr, INSEE Sirene + RNE)",
        "licence": "Etalab Open Licence 2.0",
        "url": "https://recherche-entreprises.api.gouv.fr/search?q=552032534",
        "retrievedAt": "2026-12-23T08:01:51.886Z",
        "updatedAt": "2026-12-21T09:24:13"
      },
      "error": null,
      "leiError": null
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=french-vat-number-from-siren)

## Official references

- [VIES, by the European Commission](https://ec.europa.eu/taxation_customs/vies/): check one VAT number by hand.
- [Insee: SIREN number](https://www.insee.fr/fr/metadonnees/definition/c2047): the official definition, in French.

## Frequently asked questions

**How is the French VAT key computed?**

Key = (12 + 3 × (SIREN mod 97)) mod 97, written on two digits after FR.

**Does this lookup check VIES?**

The run shown here returns the number, not a VIES answer. Check it in VIES before relying on it.

**Why can a computed number be invalid in VIES?**

A company not registered for intra-EU VAT still has a computable number.

## Related guides and tools

- [Bulk SIREN Lookup from a CSV (French Companies)](https://plainprobe.github.io/use-cases/bulk-siren-lookup-from-a-csv/)
- [Supplier Due Diligence in Europe: FR, NO, FI, EE Registers](https://plainprobe.github.io/use-cases/supplier-due-diligence-across-europe/)
- [Validate an EU VAT Number: VIES API and Error Codes](https://plainprobe.github.io/guides/validate-eu-vat-number/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
