Source: https://plainprobe.github.io/use-cases/verify-supplier-legal-entity-from-website/

Updated 23 December 2026

# Verify Suppliers' Legal Entity from Their Websites (KYB)

Supplier onboarding (KYB) starts with a website and needs the registered legal entity behind it: the exact name, the company number, a valid VAT number and an active status, each from an official source rather than from what the website says.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=verify-supplier-legal-entity-from-website) Company Enrichment by Domain · $0.005 per one website with a legal identity or a public business contact found · failed items are free

## How to do it, step by step

1. Paste the supplier websites into **Websites or domains**, one domain or URL per line (up to 5,000 per run).
2. Run with the default settings: the legal notice, contact and about pages are read, and every company or VAT number found is checked in the registers of France, Norway, Finland and the Czech Republic, in EU VIES and in GLEIF.
3. Sort on `identity.verification`: `official_registry` and `eu_vat` are confirmed by a government source, `registry_name_match` by exact legal name, `declared_only` and `name_only` are what the website says, `none` means nothing was found.
4. Review by hand every row with `nameConsistent: false`, a `companyStatus` other than active, a risk signal, or a verification below your threshold.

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

- `official_registry`, confirmed in a national register through the number published on the website: **9**. qonto.com → QONTO (QONTO) (819489626); swile.co → SWILE (SWILE) (824012173); backmarket.fr → JUNG S.A.S (BACK MARKET) (J.G) (804049476); doctolib.fr → DOCTOLIB (794598813); vipps.no → VIPPS MOBILEPAY AS (918713867); alan.com → ALAN (818353070); supercell.com → Supercell Oy (2336509-6); pennylane.com → PENNYLANE (880265921); sumeria.eu → LYDIA SOLUTIONS (534479589)
- `registry_name_match`, found in a national register by its exact legal name: **1**. bring.no → POSTEN BRING AS (984661185)
- `eu_vat`, VAT number published on the website and confirmed valid by EU VIES: **4**. hetzner.com → Hetzner Online GmbH (DE812871812); ionos.de → IONOS SE (DE815563912); otto.de → Otto GmbH (DE340596305); adyen.com → ADYEN N.V. (NL817154243B01)
- `declared_only`, legal name stated on the website, not confirmed: **1**. n26.com → Upvest Securities GmbH
- `name_only`, legal name on the website, no company or VAT number found: **6**. contentsquare.com → Content Square SAS; ledger.com → Ledger SAS; kahoot.com → Kahoot!; rovio.com → Rovio Entertainment Ltd.; mollie.com → Mollie B.V.; satispay.com → Satispay Europe S.A.
- `none`, no legal identity found: **9**. malt.fr [blocked]; personio.de [unreachable]; celonis.com; finn.no; bol.com [blocked]; wolt.com; glovoapp.com [blocked]; showpad.com; odoo.com

14 of 30 legal identities were confirmed by an official source. sumeria.eu has `nameConsistent: false`: the register names LYDIA SOLUTIONS, not the brand Sumeria, so the row needs a human look. The 4 websites that refused automated visits (malt.fr, personio.de, bol.com, glovoapp.com) were returned as blocked or unreachable and are not charged.

```
[
  {
    "domain": "malt.fr",
    "status": "blocked",
    "legalName": null,
    "verification": "none",
    "id": null,
    "consistent": null,
    "errors": [
      "PAGE_BLOCKED",
      "BOT_PROTECTION"
    ]
  },
  {
    "domain": "qonto.com",
    "status": "ok",
    "legalName": "QONTO (QONTO)",
    "verification": "official_registry",
    "id": "819489626",
    "consistent": true,
    "errors": []
  },
  {
    "domain": "swile.co",
    "status": "ok",
    "legalName": "SWILE (SWILE)",
    "verification": "official_registry",
    "id": "824012173",
    "consistent": true,
    "errors": [
      "RDAP_NOT_AVAILABLE"
    ]
  },
  {
    "domain": "backmarket.fr",
    "status": "ok",
    "legalName": "JUNG S.A.S (BACK MARKET) (J.G)",
    "verification": "official_registry",
    "id": "804049476",
    "consistent": true,
    "errors": []
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=verify-supplier-legal-entity-from-website)

## Official references

- [European e-Justice Portal: business registers](https://e-justice.europa.eu/topics/registers-business-insolvency-land/business-registers-search-company-eu_en): official search across EU countries.

## Frequently asked questions

**Which countries are checked in a register?**

France, Norway, Finland and the Czech Republic by company number, and every EU member state through VIES when the website publishes a VAT number. German, Austrian, Dutch, Belgian and UK numbers are validated by format and checksum and returned as declared.

**What does nameConsistent false mean?**

The official name found through the published number does not resemble the brand on the website. It is not an error: sumeria.eu is run by LYDIA SOLUTIONS. It is a row to read before approving the supplier.

**Are blocked websites charged?**

No. Websites that refuse automated visitors come back as blocked or unreachable and are free; bot protections are never bypassed.

**Does it replace a full KYB check?**

No. It establishes the legal entity and its register status from official sources; ownership, sanctions and financial checks need other sources.

## Related guides and tools

- [Enrich Company Domains with Legal Name, VAT and Contacts](https://plainprobe.github.io/use-cases/enrich-company-domains-with-legal-name-and-vat/)
- [Supplier Due Diligence in Europe: FR, NO, FI, EE Registers](https://plainprobe.github.io/use-cases/supplier-due-diligence-across-europe/)
- [How to Find the Company Behind a Website (Legal Name, VAT)](https://plainprobe.github.io/guides/find-company-behind-a-website/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
