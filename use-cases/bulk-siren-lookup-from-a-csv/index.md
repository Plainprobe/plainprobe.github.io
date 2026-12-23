Source: https://plainprobe.github.io/use-cases/bulk-siren-lookup-from-a-csv/

Updated 23 December 2026

# Bulk SIREN Lookup from a CSV (French Companies)

Supplier files, CRM exports and invoices contain SIREN numbers but not the details you need: legal name, whether the company is still active, VAT number, activity and address.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=bulk-siren-lookup-from-a-csv) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Copy the SIREN or SIRET column and put `FR:` before each number.
2. Paste it into **Company IDs (optional registry lookup)**.
3. Run; read `legalName`, `companyStatus`, `identifiers.vat` and `registeredAddress` in `registry`.
4. Export and join on `input`.

The exact input used for the example below:

```
{
  "companyIds": [
    "FR:552032534",
    "FR:542051180",
    "FR:775670417"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `ghPAy0Ju5YNrI7Tpe` on 2026-12-23: status SUCCEEDED, 3 item(s), 5.4 s of run time. Output shortened for reading (long text cut with “…”).

- **DANONE**: active, VAT `FR27552032534`, LEI `969500KMUQ2B6CBAF162`
- **TOTALENERGIES SE (TOTALENERGIE SE)**: active, VAT `FR59542051180`, LEI `529900S21EQ1BO4ESM68`
- **LVMH MOET HENNESSY LOUIS VUITTON**: active, VAT `FR81775670417`, LEI `IOG4E947OATN0KJYSD45`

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
        "retrievedAt": "2026-12-23T08:01:46.070Z",
        "updatedAt": "2026-12-21T09:24:13"
      },
      "error": null,
      "leiError": null
    }
  },
  {
    "input": "FR:542051180",
    "status": "ok",
    "registry": {
      "query": {
        "country": "FR",
        "id": "542051180",
        "name": null,
        "lei": null
      },
      "status": "ok",
      "country": "FR",
      "legalName": "TOTALENERGIES SE (TOTALENERGIE SE)",
      "identifiers": {
        "national": "542051180",
        "nationalScheme": "FR-SIREN",
        "vat": "FR59542051180",
        "lei": "529900S21EQ1BO4ESM68"
      },
      "legalForm": {
        "code": "5800",
        "label": null
      },
      "companyStatus": "active",
      "incorporationDate": "1954-01-01",
      "dissolutionDate": null,
      "registeredAddress": {
        "street": "LA DEFENSE 6 2 PLACE JEAN MILLIER 92400 COURBEVOIE",
        "postalCode": "92400",
        "city": "COURBEVOIE",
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
        "nextRenewalDate": "2027-12-12"
      },
      "riskSignals": [],
      "source": {
        "name": "French government company search API (recherche-entreprises.api.gouv.fr, INSEE Sirene + RNE)",
        "licence": "Etalab Open Licence 2.0",
        "url": "https://recherche-entreprises.api.gouv.fr/search?q=542051180",
        "retrievedAt": "2026-12-23T08:01:46.082Z",
        "updatedAt": "2026-12-21T09:24:00"
      },
      "error": null,
      "leiError": null
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=bulk-siren-lookup-from-a-csv)

## Official references

- [French government company search API](https://recherche-entreprises.api.gouv.fr/docs/): free and without a key.
- [Annuaire des Entreprises](https://annuaire-entreprises.data.gouv.fr/): the French government's company pages, to check one by hand.

## Frequently asked questions

**Where does the data come from?**

The French government company search API (INSEE Sirene and RNE), under the Etalab Open Licence 2.0. Each row names its source.

**Can I search by company name?**

No. Give a SIREN, a SIRET or a website.

**Price?**

$0.005 per company found. A company that is not found is not charged.

## Related guides and tools

- [Get the French VAT Number from a SIREN (Bulk)](https://plainprobe.github.io/use-cases/french-vat-number-from-siren/)
- [How to Check a French Company by SIREN or SIRET](https://plainprobe.github.io/guides/check-french-company-siren/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
