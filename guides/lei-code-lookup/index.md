Source: https://plainprobe.github.io/guides/lei-code-lookup/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Look Up a Company's LEI Code (Free GLEIF API)

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

Use the free GLEIF API, no key needed: https://api.gleif.org/api/v1/lei-records?filter[entity.legalName]=Equinor%20ASA returns LEI OW6OFBNCKXC4US5C7523 for EQUINOR ASA (status ISSUED, jurisdiction NO). To check a known code, call https://api.gleif.org/api/v1/lei-records/&lt;LEI&gt;.

## 1. Search by name

```
curl -s 'https://api.gleif.org/api/v1/lei-records?filter%5Bentity.legalName%5D=Equinor%20ASA&page%5Bsize%5D=2' \
  | jq -r '.data[].attributes | [.lei, .entity.legalName.name, .registration.status] | @tsv'
# OW6OFBNCKXC4US5C7523  EQUINOR ASA  ISSUED
```

## 2. Validate a code

An LEI has 20 characters and ends with two check digits computed with ISO 7064 MOD 97-10, like an IBAN. Check the digits locally first, then call `/api/v1/lei-records/<LEI>` to confirm that it exists and read its legal address and registration status.

## 3. Read the status

- **ISSUED**: the record is current.
- **LAPSED**: the annual renewal was not paid; the company may still exist.
- **RETIRED / MERGED**: the entity no longer uses the code.

## 4. From LEI to the national register

The GLEIF record holds the registration authority and the local company number. [Plainprobe Company Enrichment](https://plainprobe.github.io/tools/company-enrichment-by-domain/) takes `LEI:<20 characters>` or a national number (`FR:`, `NO:`, `FI:`, `EE:`) in **Company IDs (optional registry lookup)** and returns the GLEIF or official register record (legal name, status, address, LEI), at $5.00 per 1,000 companies found; unknown LEIs are not charged.

## Limits to keep in mind

- Only entities active in financial markets usually have an LEI; many small companies have none.
- Name search matches the registered legal name, so try the full legal form (ASA, SA, Oyj).

## Official references

- [GLEIF API](https://www.gleif.org/en/lei-data/gleif-api): the official source of LEI data.

## Frequently asked questions

**What is an LEI code?**

A Legal Entity Identifier is a 20-character code (ISO 17442) that identifies a legal entity in financial transactions. The global LEI index is published by GLEIF as open data.

**How do I find a company's LEI?**

Search the GLEIF API by legal name: https://api.gleif.org/api/v1/lei-records?filter[entity.legalName]=Equinor%20ASA returns the matching records with their LEI, status and address.

**Is GLEIF data free to use?**

Yes. GLEIF publishes LEI data under the CC0 licence, free of charge, and its API needs no key.

**Does an LEI tell me whether a company is still active?**

Only partly: the LEI registration status (ISSUED, LAPSED, RETIRED) is about the code, not the company. Check the national register for the company's legal status.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
