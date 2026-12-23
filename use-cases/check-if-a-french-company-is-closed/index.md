Source: https://plainprobe.github.io/use-cases/check-if-a-french-company-is-closed/

Updated 23 December 2026

# Check if a French Company Is Closed or Insolvent (BODACC)

A company can still be “active” in the register while it is in receivership or liquidation. Before paying a supplier or signing a client, you need both the status and the court notices.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-if-a-french-company-is-closed) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Put `FR:` and the SIREN in **Company IDs (optional registry lookup)**.
2. Read `registry.companyStatus`: what the register says.
3. Read `registry.riskSignals`: `INSOLVENCY_PROCEEDING` gives the number of BODACC notices and the latest date.
4. Treat a recent proceeding as a red flag, even when the status is active.

The exact input used for the example below:

```
{
  "companyIds": [
    "FR:345086177"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `bkSKGDmw6OWfcZDbs` on 2026-12-23: status SUCCEEDED, 1 item(s), 5.3 s of run time. Output shortened for reading (long text cut with “…”).

**CAMAIEU INTERNATIONAL** is still `active` in the register, with these signals:

- `LEI_LAPSED`: LEI 969500P9U1WU4S74XI49 was not renewed (next renewal date 2021-01-08)
- `INSOLVENCY_PROCEEDING`: BODACC lists 6 collective-proceeding notice(s) (receivership, safeguard or liquidation); latest published 2023-11-23 (Avis initial). The registry still lists the company as active until it is struck off.

```
[
  {
    "input": "FR:345086177",
    "status": "ok",
    "registry": {
      "query": {
        "country": "FR",
        "id": "345086177",
        "name": null,
        "lei": null
      },
      "status": "ok",
      "country": "FR",
      "legalName": "CAMAIEU INTERNATIONAL",
      "identifiers": {
        "national": "345086177",
        "nationalScheme": "FR-SIREN",
        "vat": "FR47345086177",
        "lei": "969500P9U1WU4S74XI49"
      },
      "legalForm": {
        "code": "5710",
        "label": null
      },
      "companyStatus": "active",
      "incorporationDate": "1988-01-01",
      "dissolutionDate": null,
      "registeredAddress": {
        "street": "211 AVENUE JULES BRAME 59100 ROUBAIX",
        "postalCode": "59100",
        "city": "ROUBAIX",
        "country": "FR"
      },
      "activity": {
        "code": "47.71Z",
        "scheme": "NAF rev. 2 (NACE-based)",
        "label": null
      },
      "shareCapital": {
        "amount": null,
        "currency": null
      },
      "lei": {
        "status": "LAPSED",
        "nextRenewalDate": "2021-01-08"
      },
      "riskSignals": [
        {
          "code": "LEI_LAPSED",
          "detail": "LEI 969500P9U1WU4S74XI49 was not renewed (next renewal date 2021-01-08)"
        },
        {
          "code": "INSOLVENCY_PROCEEDING",
          "detail": "BODACC lists 6 collective-proceeding notice(s) (receivership, safeguard or liquidation); latest published 2023-11-23 (Avis initial). The registry still lists th…",
          "date": "2023-11-23",
          "source": "BODACC (DILA), Licence Ouverte"
        }
      ],
      "source": {
        "name": "French government company search API (recherche-entreprises.api.gouv.fr, INSEE Sirene + RNE)",
        "licence": "Etalab Open Licence 2.0",
        "url": "https://recherche-entreprises.api.gouv.fr/search?q=345086177",
        "retrievedAt": "2026-12-23T08:02:02.349Z",
        "updatedAt": "2026-12-21T10:07:29"
      },
      "error": null,
      "leiError": null
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-if-a-french-company-is-closed)

## Official references

- [Annuaire des Entreprises](https://annuaire-entreprises.data.gouv.fr/): the French government's company pages, to check one by hand.
- [French government company search API](https://recherche-entreprises.api.gouv.fr/docs/): free and without a key.

## Frequently asked questions

**What is BODACC?**

The official bulletin of civil and commercial notices, including receiverships and liquidations, published by DILA.

**Why is a liquidated company still active?**

The legal unit stays registered until it is struck off, which can take years.

**Is BODACC charged extra?**

No. The run shown here was one company, $0.005.

## Related guides and tools

- [Bulk SIREN Lookup from a CSV (French Companies)](https://plainprobe.github.io/use-cases/bulk-siren-lookup-from-a-csv/)
- [Supplier Due Diligence in Europe: FR, NO, FI, EE Registers](https://plainprobe.github.io/use-cases/supplier-due-diligence-across-europe/)
- [Verify a European Company: Registry Number, VAT and LEI](https://plainprobe.github.io/guides/verify-european-company/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
