Source: https://plainprobe.github.io/guides/norway-company-lookup/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Look Up a Norwegian Company: Brønnøysund Register API

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

Norway's official company register (Enhetsregisteret, Brønnøysund Register Centre) has a free JSON API with no key: https://data.brreg.no/enhetsregisteret/api/enheter/923609016 returns EQUINOR ASA, legal form ASA, Stavanger, not bankrupt, not in liquidation. Search by name with /enheter?navn=equinor.

## 1. By organisation number

```
curl -s 'https://data.brreg.no/enhetsregisteret/api/enheter/923609016' \
  | jq -r '[.organisasjonsnummer, .navn, .organisasjonsform.kode, .forretningsadresse.kommune, .konkurs, .underAvvikling] | @tsv'
# 923609016  EQUINOR ASA  ASA  STAVANGER  false  false
```

## 2. By name

```
curl -s 'https://data.brreg.no/enhetsregisteret/api/enheter?navn=equinor&size=2' \
  | jq -r '._embedded.enheter[] | [.organisasjonsnummer, .navn] | @tsv'
# 923609016  EQUINOR ASA
# 959733600  EQUINOR PENSJON
```

Name search returns related entities too: keep the one whose legal form and address match.

## 3. Read the status fields

- `konkurs`: bankruptcy proceedings.
- `underAvvikling`: voluntary liquidation; `underTvangsavviklingEllerTvangsopplosning`: compulsory dissolution.
- `slettedato`: the entity has been deleted from the register.
- `organisasjonsform.kode`: ASA (listed), AS (private limited), ENK (sole proprietorship, a person).

## 4. Batch lookups in one format

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) also takes company numbers without a website: put `NO:923609016` in **Company IDs (optional registry lookup)** and you get one JSON row with the official legal name, status, legal form, registered address, activity code, incorporation date and LEI when one exists, read from the Brønnøysund register. It costs $5.00 per 1,000 companies found; malformed or unknown numbers are free. The same input accepts French, Finnish and Estonian numbers, so a mixed list comes back in one format. It does not return Brreg's bankruptcy and liquidation flags one by one: read them from the API above if you need them.

```
{"companyIds": ["NO:923609016"], "websites": []}
```

## Limits to keep in mind

- Sole proprietorships (ENK) are registered under a person's name: treat them as personal data.
- The register gives legal facts, not financial statements; annual accounts are a separate Brreg service.

## Official references

- [Brønnøysund open data documentation](https://data.brreg.no/enhetsregisteret/api/dokumentasjon/en/index.html): the Norwegian register's own API.

## Frequently asked questions

**How do I look up a Norwegian company by organisation number?**

Call the free Brønnøysund Register Centre API: https://data.brreg.no/enhetsregisteret/api/enheter/923609016 returns the name, legal form, address, NACE code and bankruptcy or liquidation flags as JSON. No key is needed.

**How do I search Norwegian companies by name?**

Use https://data.brreg.no/enhetsregisteret/api/enheter?navn=equinor&size=5. Results are ordered by relevance, so check the organisation form (ASA, AS) to pick the right entity.

**How is a Norwegian organisation number validated?**

It has 9 digits and the last one is a MOD 11 check digit computed with the weights 3, 2, 7, 6, 5, 4, 3, 2. A number that fails the check does not exist.

**Can I reuse Brønnøysund data commercially?**

Yes. The Central Coordinating Register for Legal Entities is published under the Norwegian Licence for Open Government Data (NLOD 2.0), which allows commercial reuse with attribution.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
