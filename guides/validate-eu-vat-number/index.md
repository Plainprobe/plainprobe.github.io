Source: https://plainprobe.github.io/guides/validate-eu-vat-number/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Validate an EU VAT Number: VIES API and Error Codes

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

To validate an EU VAT number, POST the country code and number to the free VIES REST API at ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number. It returns valid true or false and usually the registered name: FI01120389 is valid for Nokia Oyj. MS_MAX_CONCURRENT_REQ or MS_UNAVAILABLE mean the national database did not answer, not that the number is invalid.

## 1. One number with curl

```
curl -s -X POST https://ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number \
  -H 'Content-Type: application/json' \
  -d '{"countryCode":"FI","vatNumber":"01120389"}'
# {"valid": true, "name": "Nokia Oyj", "requestDate": "2026-12-02T10:44:30.036Z", ...}
```

Send the number without the country prefix and without spaces or dots. A wrong check digit (FI01120388) returns `"valid": false`.

## 2. Read the error codes

- **INVALID_INPUT**: the country is not in VIES (Norway, Switzerland, United Kingdom) or the number has the wrong format.
- **MS_MAX_CONCURRENT_REQ**: the national database is saturated. We got it for France on 2 December 2026 while Finland and Estonia answered.
- **MS_UNAVAILABLE**, **TIMEOUT**, **SERVICE_UNAVAILABLE**: temporary; retry.

Treat all of these as unknown, never as invalid. The endpoint `/rest-api/check-status` lists which national databases are available right now.

## 3. VAT groups and names

Some numbers belong to a VAT group: EE102090374 returns *Bolt Operations OÜ (Representative of VAT Group)*, not the company you looked up. Germany and a few other countries return no name at all. Match on the registry number, not on the name returned by VIES.

## 4. Many numbers

Check the format and check digit locally first, then query VIES with a few requests in parallel at most and retries with a growing delay. [Plainprobe Company Enrichment](https://plainprobe.github.io/tools/company-enrichment-by-domain/) does this for a list of company websites: it finds the VAT number published on the legal pages, validates it and checks it live in VIES; when VIES does not answer, the row says so (`VIES_UNAVAILABLE`) and stays usable. With company numbers in **Company IDs (optional registry lookup)** (`FR:`, `NO:`, `FI:`, `EE:`), it returns the VAT number from the official register record. See also [How to verify a European company](https://plainprobe.github.io/guides/verify-european-company/).

## Limits to keep in mind

- A valid VAT number proves registration for VAT, not that the company is solvent or still trading.
- VIES has no bulk endpoint: large lists take time.
- For sole traders, the name returned is a person's name: treat it as personal data.

## Frequently asked questions

**How do I check if an EU VAT number is valid?**

Send the country code and the number to the European Commission's free VIES REST API (POST https://ec.europa.eu/taxation_customs/vies/rest-api/check-vat-number). It answers valid true or false and, for most countries, the registered name and address.

**Why does VIES return MS_MAX_CONCURRENT_REQ or MS_UNAVAILABLE?**

VIES only relays your query to the national tax database of that country. When that database is busy or down, you get MS_MAX_CONCURRENT_REQ or MS_UNAVAILABLE instead of an answer: that means unknown, not invalid. Retry later with a growing delay.

**Can I check a Norwegian, Swiss or UK VAT number in VIES?**

No. VIES covers the EU member states and Northern Ireland (XI) only; a Norwegian number returns INVALID_INPUT. Check those companies in their national registers instead.

**How is a French VAT number built from a SIREN?**

FR + a 2-digit key + the 9-digit SIREN, where the key is (12 + 3 × (SIREN mod 97)) mod 97. SIREN 552032534 gives FR27552032534. A correct key only proves the format; VIES says whether the number is active.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
