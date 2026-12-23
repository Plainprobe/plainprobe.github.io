Source: https://plainprobe.github.io/integrations/n8n/website-contact-finder/

Updated 5 December 2026

# Public e-mails, phones and social profiles of any website in n8n

Run [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/) from n8n for completing a list of company websites with their published contact details. The tool runs on Apify as `plainprobe/website-contact-finder`, returns one JSON item per website and costs $0.003 per website; failed items are not charged.

[Download the n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-contact-finder.json)

[Apify Store page](https://apify.com/plainprobe/website-contact-finder)

## Steps

1. **Import the workflow.** Download the ready workflow for this tool and import it in n8n (workflow menu, Import from File). It contains a manual trigger and an HTTP Request node that sends POST https://api.apify.com/v2/acts/plainprobe~website-contact-finder/run-sync-get-dataset-items.
2. **Add your Apify token.** Create a Header Auth credential with name Authorization and value Bearer YOUR_APIFY_TOKEN (token from Apify Console, Settings, API & Integrations) and select it in the HTTP Request node.
3. **Set the input.** Edit the JSON body of the HTTP Request node: put your own values in websites. Click Test workflow; each result comes back as one n8n item.
4. **Send results to Google Sheets.** Add an If node (primaryEmail is not empty) and then a Google Sheets node, and map the fields listed in the table below.
5. **Schedule it.** Replace the manual trigger with a Schedule Trigger node and activate the workflow.

Alternative: if you installed the Apify community node, use its operation **Run an Actor and get dataset** with the Actor `plainprobe/website-contact-finder` and the same input.

## Input to paste

The input is a JSON object; replace the example values with your own.

```
{
  "websites": [
    "apify.com",
    "python.org",
    "www.service-public.fr"
  ]
}
```

## Which output fields to map to Google Sheets

Each result contains these fields (shortened example below). A useful mapping to Google Sheets, with HubSpot as another common destination:

| Result field | Where it goes |
| --- | --- |
| `domain` | company domain |
| `companyName` | company name |
| `primaryEmail` | contact e-mail |
| `phones` | phone number (first item) |
| `socials` | LinkedIn or other profile URLs |

```
{
  "domain": "python.org",
  "status": "ok",
  "companyName": "Python.org",
  "primaryEmail": "jobs@python.org",
  "emails": [
    {
      "email": "jobs@python.org",
      "type": "generic",
      "domainMatch": true,
      "mx": true,
      "deliverability": "mx_found",
      "foundOn": [
        "https://www.python.org/jobs/"
      ]
    }
  ],
  "phones": [],
  "socials": {
    "linkedin": [
      "https://www.linkedin.com/company/python-software-foundation"
    ],
    "twitter": [
      "https://x.com/ThePSF"
    ]
  },
  "pagesCrawled": 10,
  "error": null
}
```

## A scheduled workflow you can copy

Every evening, take the company websites added that day to a Google Sheet, find their public contact details, and create or update one HubSpot company per domain with name, e-mail and phone.

## What it costs

$0.003 per website (one website where at least one contact was found), billed by Apify per successful result, with no subscription. 1,000 websites with contacts cost $3, whatever the number of pages or contacts. Unreachable, blocked, duplicate and empty websites are free. Apify subscribers get 10 to 30 % off.

Full details, benchmark and pricing table: [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/).

## Questions about public e-mails, phones and social profiles of any website in n8n

**How much does public e-mails, phones and social profiles of any website cost when run from n8n?**

$0.003 per website (one website where at least one contact was found), charged by Apify to your Apify account; n8n only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one n8n run?**

Yes. Put all of them in the websites list of the input; one Actor run returns one result per website, and n8n handles them as separate items.

**Do I need the Apify community node?**

No. The template uses n8n's built-in HTTP Request node. The Apify node (Run an Actor and get dataset) works too if you have installed it.

Same tool in other platforms: [Make](https://plainprobe.github.io/integrations/make/website-contact-finder/) · [Zapier](https://plainprobe.github.io/integrations/zapier/website-contact-finder/) · [all n8n workflows](https://plainprobe.github.io/integrations/n8n/)
