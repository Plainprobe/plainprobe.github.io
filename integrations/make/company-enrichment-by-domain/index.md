Source: https://plainprobe.github.io/integrations/make/company-enrichment-by-domain/

Updated 5 December 2026

# company enrichment by domain in Make

Run [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) from Make for turning company domains into verified legal entities for a CRM, KYB or supplier onboarding. The tool runs on Apify as `plainprobe/company-enrichment-by-domain`, returns one JSON item per company and costs $0.005 per company; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/company-enrichment-by-domain)

## Steps

1. **Run the Actor.** Add the Apify app, module Run an Actor. Connect your Apify account, enter the Actor plainprobe/company-enrichment-by-domain, paste the input JSON below and set Run synchronously to Yes.
2. **Get the results.** Add Apify, Get Dataset Items, with the dataset ID (defaultDatasetId) returned by the first module. Each result becomes one bundle.
3. **Send results to HubSpot.** Add a filter (status equals ok) and a HubSpot module, and map the fields listed in the table below.
4. **Schedule it.** Set the scenario schedule (for example once a day at a fixed time) and turn the scenario on.

Alternative without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~company-enrichment-by-domain/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the input above, response parsed, then an **Iterator** on the returned array.

## Input to paste

The input is a JSON object; replace the example values with your own.

```
{
  "websites": [
    "qonto.com",
    "supercell.com",
    "hetzner.com"
  ]
}
```

## Which output fields to map to HubSpot

Each result contains these fields (shortened example below). A useful mapping to HubSpot, with Google Sheets as another common destination:

| Result field | Where it goes |
| --- | --- |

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

## A scheduled workflow you can copy

Every night, take the companies created in HubSpot that day, enrich each one from its website domain, and write back the legal name, company number, VAT validity and registry status; companies whose verification is name_only or none go to a review list.

## What it costs

$0.005 per company (one website with a legal identity or a public business contact found), billed by Apify per successful result, with no subscription. $4.50, $4.00 and $3.50 per 1,000 on Apify Bronze, Silver and Gold plans. The first 25 enriched companies of every account are free until 31 January 2027.

Full details, benchmark and pricing table: [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/).

## Questions about company enrichment by domain in Make

**How much does company enrichment by domain cost when run from Make?**

$0.005 per company (one website with a legal identity or a public business contact found), charged by Apify to your Apify account; Make only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Make run?**

Yes. Put all of them in the websites list of the input; one Actor run returns one result per company, and Make handles them as separate items.

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/company-enrichment-by-domain/) · [Zapier](https://plainprobe.github.io/integrations/zapier/company-enrichment-by-domain/) · [all Make workflows](https://plainprobe.github.io/integrations/make/)
