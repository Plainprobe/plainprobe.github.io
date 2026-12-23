Source: https://plainprobe.github.io/integrations/make/website-contact-finder/

Updated 5 December 2026

# Public e-mails, phones and social profiles of any website in Make

Run [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/) from Make for completing a list of company websites with their published contact details. The tool runs on Apify as `plainprobe/website-contact-finder`, returns one JSON item per website and costs $0.003 per website; failed items are not charged. [Apify Store page](https://apify.com/plainprobe/website-contact-finder)

## Steps

1. **Run the Actor.** Add the Apify app, module Run an Actor. Connect your Apify account, enter the Actor plainprobe/website-contact-finder, paste the input JSON below and set Run synchronously to Yes.
2. **Get the results.** Add Apify, Get Dataset Items, with the dataset ID (defaultDatasetId) returned by the first module. Each result becomes one bundle.
3. **Send results to Google Sheets.** Add a filter (primaryEmail is not empty) and a Google Sheets module, and map the fields listed in the table below.
4. **Schedule it.** Set the scenario schedule (for example once a day at a fixed time) and turn the scenario on.

Alternative without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~website-contact-finder/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the input above, response parsed, then an **Iterator** on the returned array.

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

## Questions about public e-mails, phones and social profiles of any website in Make

**How much does public e-mails, phones and social profiles of any website cost when run from Make?**

$0.003 per website (one website where at least one contact was found), charged by Apify to your Apify account; Make only counts its own executions or operations. Failed items are not charged.

**Can I send several items in one Make run?**

Yes. Put all of them in the websites list of the input; one Actor run returns one result per website, and Make handles them as separate items.

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

Same tool in other platforms: [n8n](https://plainprobe.github.io/integrations/n8n/website-contact-finder/) · [Zapier](https://plainprobe.github.io/integrations/zapier/website-contact-finder/) · [all Make workflows](https://plainprobe.github.io/integrations/make/)
