Source: https://plainprobe.github.io/integrations/n8n/company-enrichment-by-domain/

Updated 5 December 2026

# company enrichment by domain in n8n

Run [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) from n8n for turning company domains into verified legal entities for a CRM, KYB or supplier onboarding. The tool runs on Apify as `plainprobe/company-enrichment-by-domain`, returns one JSON item per company and costs $0.005 per company; failed items are not charged.

[Download the n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/company-enrichment-by-domain.json)

[Apify Store page](https://apify.com/plainprobe/company-enrichment-by-domain)

## Steps

1. **Import the workflow.** Download the ready workflow for this tool and import it in n8n (workflow menu, Import from File). It contains a manual trigger and an HTTP Request node that sends POST https://api.apify.com/v2/acts/plainprobe~company-enrichment-by-domain/run-sync-get-dataset-items.
2. **Add your Apify token.** Create a Header Auth credential with name Authorization and value Bearer YOUR_APIFY_TOKEN (token from Apify Console, Settings, API & Integrations) and select it in the HTTP Request node.
3. **Set the input.** Edit the JSON body of the HTTP Request node: put your own values in websites. Click Test workflow; each result comes back as one n8n item.
4. **Send results to HubSpot.** Add an If node (status equals ok) and then a HubSpot node, and map the fields listed in the table below.
5. **Schedule it.** Replace the manual trigger with a Schedule Trigger node and activate the workflow.

Alternative: if you installed the Apify community node, use its operation **Run an Actor and get dataset** with the Actor `plainprobe/company-enrichment-by-domain` and the same input.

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

## Questions about company enrichment by domain in n8n

**How much does company enrichment by domain cost when run from n8n?**

$0.005 per company (one website with a legal identity or a public business contact found), charged by Apify to your Apify account; n8n only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one n8n run?**

Yes. Put all of them in the websites list of the input; one Actor run returns one result per company, and n8n handles them as separate items.

**Do I need the Apify community node?**

No. The template uses n8n's built-in HTTP Request node. The Apify node (Run an Actor and get dataset) works too if you have installed it.

Same tool in other platforms: [Make](https://plainprobe.github.io/integrations/make/company-enrichment-by-domain/) · [Zapier](https://plainprobe.github.io/integrations/zapier/company-enrichment-by-domain/) · [all n8n workflows](https://plainprobe.github.io/integrations/n8n/)
