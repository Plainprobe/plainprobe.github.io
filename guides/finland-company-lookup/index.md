Source: https://plainprobe.github.io/guides/finland-company-lookup/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Look Up a Finnish Company (PRH Business ID API)

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

Finland's Patent and Registration Office (PRH) publishes the trade register as a free JSON API with no key: https://avoindata.prh.fi/opendata-ytj-api/v3/companies?businessId=0112038-9 returns Nokia Oyj. The companySituations field lists bankruptcy (KONK), liquidation (SELTILA) and restructuring (SANE).

## 1. By Business ID

```
curl -s 'https://avoindata.prh.fi/opendata-ytj-api/v3/companies?businessId=0112038-9' \
  | jq -r '.companies[0] | [.businessId.value, ([.names[] | select(.endDate == null) | .name][0])] | @tsv'
# 0112038-9  Nokia Oyj
```

Names, forms and addresses are lists with start and end dates: keep the entries whose `endDate` is null to get the current values.

## 2. By name

```
curl -s 'https://avoindata.prh.fi/opendata-ytj-api/v3/companies?name=Nokia%20Oyj' | jq '.totalResults'
# 1
```

## 3. Check the Business ID first

For 0112038-9: 0×7 + 1×9 + 1×10 + 2×5 + 0×8 + 3×4 + 8×2 = 57; 57 mod 11 = 2; 11 − 2 = 9, the check digit. Validating locally avoids paying for calls on typos.

## 4. Batch lookups in one format

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) also takes company numbers without a website: put `FI:0112038-9` in **Company IDs (optional registry lookup)** and you get one JSON row with the official legal name, status, legal form, registered address, activity code, incorporation date and LEI when one exists, read from the PRH open data API. It costs $5.00 per 1,000 companies found; malformed or unknown numbers are free. The same input accepts French, Norwegian and Estonian numbers. For the full list of historical names and companySituations entries, call PRH directly as above.

```
{"companyIds": ["FI:0112038-9"], "websites": []}
```

## Limits to keep in mind

- Sole traders (toiminimi) are registered under a person's name: treat them as personal data.
- Financial statements are not in this API.

## Official references

- [PRH open data](https://avoindata.prh.fi/en): the Finnish register's own API.

## Frequently asked questions

**How do I look up a Finnish company by Business ID?**

Call the free PRH open data API (YTJ v3): https://avoindata.prh.fi/opendata-ytj-api/v3/companies?businessId=0112038-9 returns Nokia Oyj with its names, legal form, addresses, main business line and any bankruptcy, liquidation or restructuring situation. No key is needed.

**How do I search Finnish companies by name?**

Use the same endpoint with name=, for example ?name=Nokia%20Oyj. Include the legal form (Oy, Oyj) to narrow the results.

**How is a Finnish Business ID (Y-tunnus) validated?**

It is 7 digits, a hyphen and a check digit. Multiply the digits by 7, 9, 10, 5, 8, 4, 2, sum them and take the remainder modulo 11: 0 gives check digit 0, 1 is invalid, otherwise the check digit is 11 minus the remainder.

**Can I reuse PRH data commercially?**

Yes. The PRH open data API is published under the Creative Commons Attribution 4.0 licence (CC BY 4.0): cite the Finnish Patent and Registration Office as the source.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
