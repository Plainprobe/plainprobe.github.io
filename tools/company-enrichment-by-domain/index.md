Source: https://plainprobe.github.io/tools/company-enrichment-by-domain/

Updated 23 December 2026

# Company Enrichment by Domain

[Try it on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/company-enrichment-by-domain/#for-ai-agents)

Plainprobe Company Enrichment by Domain is a pay-per-result tool on the Apify platform that turns a company website into a verified company profile. It reads the site's legal notice, contact and about pages, finds the identifiers the company publishes (SIREN, VAT, Y-tunnus, org.nr, HRB, KvK, LEI…), checks them live in the official registries of France, Norway, Finland and the Czech Republic, in EU VIES and in GLEIF, and adds public business contacts, the email provider and the tech stack. Each website comes back as one JSON row with a confidence score and the source of every fact. It costs $0.005 per enriched company; empty, blocked and unreachable websites are free.  ![Real example output of Company Enrichment by Domain](https://plainprobe.github.io/assets/hero/company-enrichment-hero.webp)

## What does Company Enrichment by Domain return?

Company Enrichment by Domain returns one JSON item per company, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Official verification | Company numbers read on the website are checked live in the French, Norwegian, Finnish and Czech registries; VAT numbers in EU VIES; LEIs in GLEIF |
| --- | --- |
| Identifiers from 15 countries | SIREN/SIRET, EU VAT for 27 states, HRB, FN, Companies House, org.nr, Y-tunnus, registrikood, IČO, CVR, Swedish org.nr, KvK, KBO, LEI, each validated by format and checksum; Belgian, Danish and Swedish numbers are also checked in VIES |
| Says how sure it is | verification level, confidence 0 to 100, nameConsistent flag when the official name differs from the brand, plain-English evidence |
| Group-aware | When a site lists several entities, all are checked and the one named like the brand is returned; the others go to relatedEntities |
| Contacts and tech | Public e-mails with MX check, E.164 phones, social profiles, email provider, SPF/DMARC, domain age, technologies |
| Honest billing | One event per enriched company; invalid, unreachable, blocked, duplicate and empty websites are free |

## How does it perform against the most used alternatives?

Measured on 30 European company websites, 5 December 2026. Company number or VAT confirmed by an official source: Plainprobe 14 / 30, foxlabs/company-enrichment 0 (not provided), haketa/impressum-legal-notice-extractor 0 (copied, not checked); Rows describing a different company: Plainprobe 0, foxlabs/company-enrichment 5 / 30, haketa/impressum-legal-notice-extractor 2 / 30.

Benchmark: 30 European company websites, 5 December 2026

|  | Plainprobe | foxlabs/company-enrichment | haketa/impressum-legal-notice-extractor |
| --- | --- | --- | --- |
| Company number or VAT confirmed by an official source | 14 / 30 | 0 (not provided) | 0 (copied, not checked) |
| Rows describing a different company | 0 | 5 / 30 | 2 / 30 |
| Rows with a legal name | 21 / 30 | 30 / 30 | 10 / 30 |
| Websites with a public e-mail | 22 / 30 | Not provided | 11 / 30 |
| Price per 1,000 | $5.00 per enriched company, misses free | $1.00 per record | $2.50 per row |

Same 30 websites (France, Germany, Norway, Finland, Netherlands, Belgium, Italy, Spain), each tool with its default settings, run the same hour on 5 December 2026. Every name was checked against the domain it came from.

Where others do better: foxlabs/company-enrichment returns a name for every query and adds headcount, revenue and funding estimates from a commercial directory, which Plainprobe does not provide, and it costs less per row. Plainprobe returns fewer legal names because it only reports what the website or an official source states. Also measured on the same 30 websites: datagleaner/company-enrichment-by-domain, an Actor with a similar name, returned 7 legal names, 13 websites with an e-mail and no company or VAT number, for $2 per 1,000 enriched rows; it adds logos and social profiles.

## When should you use it, and when not?

Use it for KYB and supplier onboarding from a website: legal entity, company number, VAT validity, status and similar jobs; do not use it for headcount, revenue or funding estimates (use a firmographics provider).

- KYB and supplier onboarding from a website: legal entity, company number, VAT validity, status
- CRM and lead enrichment: domain to legal name, country, contacts and tech stack in one call
- Spotting dissolved companies, invalid VAT numbers and lapsed LEIs in a list of domains
- Letting an AI agent answer "who is behind this website?" with sourced facts

### When not to use it

- Headcount, revenue or funding estimates (use a firmographics provider)
- Named employees or decision makers
- Registry lookups by company name (a national number or an LEI works)
- Registry verification outside FR, NO, FI and CZ (other EU countries are checked through VAT only)

## How much does it cost?

$0.005 per company (one website with a legal identity or a public business contact found), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `company-enriched` | One website with a legal identity or a public business contact found | **$0.005** |

$4.50, $4.00 and $3.50 per 1,000 on Apify Bronze, Silver and Gold plans. The first 25 enriched companies of every account are free until 31 January 2027.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "websites": [
    "qonto.com",
    "supercell.com",
    "hetzner.com"
  ]
}
```

### Output (one item per result, shortened)

```
{
  "domain": "supercell.com",
  "status": "ok",
  "company": {
    "name": "Supercell",
    "legalName": "Supercell Oy",
    "legalNameSource": "official_registry",
    "country": "FI"
  },
  "identity": {
    "verification": "official_registry",
    "confidence": 95,
    "nameConsistent": true,
    "registry": {
      "nationalId": "2336509-6",
      "vatNumber": "FI23365096",
      "lei": "743700MSCHABJ4XW2532",
      "companyStatus": "active",
      "incorporationDate": "2010-07-16",
      "riskSignals": [
        {
          "code": "LEI_LAPSED"
        }
      ]
    }
  },
  "contacts": {
    "primaryEmail": "legal-requests@supercell.com"
  },
  "domainProfile": {
    "emailProvider": "Google Workspace",
    "dmarcPolicy": "quarantine"
  }
}
```

## How do I call it from code, an AI agent or n8n?

Call the Apify API with your token, connect an MCP client to the Apify MCP server, or import the ready n8n workflow.

**API** (returns the results directly):

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~company-enrichment-by-domain/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"websites": ["qonto.com", "supercell.com", "hetzner.com"]}'
```

**AI agents (MCP)**: connect any MCP client (Claude, Cursor, VS Code and others) to the Apify MCP server with this tool enabled: `https://mcp.apify.com?tools=plainprobe/company-enrichment-by-domain`. See [For AI agents](https://plainprobe.github.io/for-ai-agents/).

**No-code**: [ready-to-import n8n workflow](https://plainprobe.github.io/templates/n8n/company-enrichment-by-domain.json), and Make or Zapier through their Apify integrations (Run Actor, then Get dataset items): [setup in 3 steps](https://plainprobe.github.io/integrations/).

**Code and agents**: LangChain `ApifyActorsTool`, CrewAI or plain Python with `apify-client`: [tested examples](https://plainprobe.github.io/integrations/langchain/).

## What do people often ask?

**Is the legal name guaranteed to be right?**

When verification is official_registry or eu_vat, the name comes from a government source, matched through a number the company publishes on its own website. With declared_only or name_only it is what the website says: check nameConsistent and evidence before relying on it.

**Which countries are verified in a registry?**

France, Norway, Finland and the Czech Republic by company number, and every EU member state through VIES when the website publishes a VAT number. German, Austrian, Dutch, Belgian and UK numbers are validated by format and returned as declared.

**What happens when a website blocks robots?**

The row comes back as blocked, free, with the domain profile (email provider, domain age). Bot protections are never bypassed.

**Does it return personal data?**

Only business contacts the company publishes, such as a contact e-mail or phone number; no directors or employees. Users are responsible for GDPR-compliant use: legitimate interest, right to object, unsubscribe link in prospecting.

Guide: [How to Check if a Company Is Hiring (From Its Own Job Board)](https://plainprobe.github.io/guides/check-if-a-company-is-hiring/)

Guide: [How to Find the Contact E-mail and Phone of a Website](https://plainprobe.github.io/guides/find-contact-email-of-a-website/)

Guide: [Get a Company Logo From a Domain Without Clearbit](https://plainprobe.github.io/guides/get-company-logo-from-domain/)

Guide: [How to Check a French Company by SIREN or SIRET](https://plainprobe.github.io/guides/check-french-company-siren/)

Guide: [How to Find What Technology a Website Uses: Stack, DNS, SSL](https://plainprobe.github.io/guides/find-website-technology-stack/)

Guide: [Verify a European Company: Registry Number, VAT and LEI](https://plainprobe.github.io/guides/verify-european-company/)

Guide: [How to Find the Company Behind a Website (Legal Name, VAT)](https://plainprobe.github.io/guides/find-company-behind-a-website/)

Guide: [How to Find a Company's VAT Number From Its Website](https://plainprobe.github.io/guides/find-company-vat-number-from-website/)

Guide: [How to Check SPF, DKIM and DMARC Records of a Domain](https://plainprobe.github.io/guides/check-spf-dmarc-records/)

Guide: [How to Look Up a Company's LEI Code (Free GLEIF API)](https://plainprobe.github.io/guides/lei-code-lookup/)

Guide: [Look Up a Norwegian Company: Brønnøysund Register API](https://plainprobe.github.io/guides/norway-company-lookup/)

Guide: [How to Look Up a Finnish Company (PRH Business ID API)](https://plainprobe.github.io/guides/finland-company-lookup/)

Guide: [Look Up an Estonian Company: e-Business Register Data](https://plainprobe.github.io/guides/estonia-company-lookup/)

Guide: [Validate an EU VAT Number: VIES API and Error Codes](https://plainprobe.github.io/guides/validate-eu-vat-number/)

Guide: [How to Look Up a Domain with RDAP (the JSON WHOIS)](https://plainprobe.github.io/guides/domain-whois-rdap-lookup/)

Guide: [How to Look Up a DKIM Record (and Find the Selector)](https://plainprobe.github.io/guides/dkim-record-lookup/)

Guide: [How to Find a Domain's E-mail Provider (MX Record Lookup)](https://plainprobe.github.io/guides/find-email-provider-of-a-domain/)

Guide: [Validate a SIREN or SIRET Number: Luhn Check, With Code](https://plainprobe.github.io/guides/validate-siren-siret-number/)

[Try it on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [Find the Tech Stack of a List of Websites (Bulk, CSV)](https://plainprobe.github.io/use-cases/tech-stack-of-a-list-of-websites/)
- [Detect Which Websites Use WordPress or Shopify (Bulk Check)](https://plainprobe.github.io/use-cases/detect-wordpress-or-shopify-in-bulk/)
- [Check DMARC and SPF for a List of Domains (Bulk)](https://plainprobe.github.io/use-cases/check-dmarc-for-a-list-of-domains/)
- [Find the SaaS Tools a Company Uses from Its Domain](https://plainprobe.github.io/use-cases/find-saas-tools-a-company-uses/)
- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [Bulk SIREN Lookup from a CSV (French Companies)](https://plainprobe.github.io/use-cases/bulk-siren-lookup-from-a-csv/)
- [Check if a French Company Is Closed or Insolvent (BODACC)](https://plainprobe.github.io/use-cases/check-if-a-french-company-is-closed/)
- [Get the French VAT Number from a SIREN (Bulk)](https://plainprobe.github.io/use-cases/french-vat-number-from-siren/)
- [Supplier Due Diligence in Europe: FR, NO, FI, EE Registers](https://plainprobe.github.io/use-cases/supplier-due-diligence-across-europe/)
- [Verify Suppliers' Legal Entity from Their Websites (KYB)](https://plainprobe.github.io/use-cases/verify-supplier-legal-entity-from-website/)
- [Enrich Company Domains with Legal Name, VAT and Contacts](https://plainprobe.github.io/use-cases/enrich-company-domains-with-legal-name-and-vat/)
- [Check If a Company Is Hiring (from Its Domain)](https://plainprobe.github.io/use-cases/check-if-a-company-is-hiring/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).

[Version française de cette page](https://plainprobe.github.io/fr/outils/enrichissement-entreprise-par-domaine/)
