Source: https://plainprobe.github.io/guides/estonia-company-lookup/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Look Up an Estonian Company: e-Business Register Data

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

The Estonian e-Business Register publishes a free daily CSV of all registered legal entities (about 19 MB zipped, CC BY 4.0). Download ettevotja_rekvisiidid__lihtandmed.csv.zip from avaandmed.ariregister.rik.ee and search it: registry code 12417834 is Bolt Technology OÜ, status R (registered), VAT EE102090374, Tallinn.

## 1. Download and search the file

```
curl -s -o ee.zip 'https://avaandmed.ariregister.rik.ee/sites/default/files/avaandmed/ettevotja_rekvisiidid__lihtandmed.csv.zip'
unzip -p ee.zip | grep -m1 ';12417834;' | cut -d';' -f1-7
# Bolt Technology OÜ;12417834;Osaühing;;EE102090374;R;Registrisse kantud
```

The file is semicolon-separated UTF-8 with a header line. The columns are name, registry code, legal form, sub-type, VAT number, status code and status text, then the registration date and address fields.

## 2. Read the status

- **R**: entered in the register (active).
- **L**: in liquidation.
- **N**: in bankruptcy.

A code that is not in the file is either wrong or belongs to a deleted company.

## 3. Check the registry code first

Registry codes have 8 digits; the last one is a modulo 11 check digit (weights 1 to 7, then a second pass with weights 3 to 9 if the remainder is 10; a second 10 gives 0). Validating locally avoids searching for typos.

## 4. Without downloading 19 MB

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) also takes company numbers without a website: put `EE:12417834` in **Company IDs (optional registry lookup)** and you get one JSON row with the official legal name, status, legal form, registered address, activity code, incorporation date and LEI when one exists, read from the Estonian e-Business Register (RIK). It costs $5.00 per 1,000 companies found; malformed or unknown numbers are free. For a one-off check the free file above is enough; the Actor saves the download when you have a list.

```
{"companyIds": ["EE:12417834"], "websites": []}
```

## Limits to keep in mind

- The file is refreshed daily, so a change made today may appear tomorrow.
- It holds identity data only: no annual reports or board members.

## Official references

- [e-Business Register of Estonia](https://ariregister.rik.ee/eng): search one company by hand.

## Frequently asked questions

**How do I look up an Estonian company by registry code?**

Download the free daily open data file of the Estonian e-Business Register (Äriregister) and search the 8-digit registry code in it: each line gives the name, legal form, VAT number, status, registration date and address.

**What do the Estonian status codes mean?**

In the open data file, R means entered in the register (active), L means in liquidation and N means in bankruptcy. Deleted companies are not in the simple data file.

**Is the Estonian business register data free?**

Yes. The e-Business Register open data files are published under the Creative Commons Attribution 4.0 licence (CC BY 4.0), so commercial reuse is allowed with attribution.

**Does the file include sole proprietors?**

Yes: sole proprietors (FIE) are registered under a person's name. Leave them out unless you have a lawful reason to process personal data.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
