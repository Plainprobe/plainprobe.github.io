Source: https://plainprobe.github.io/use-cases/check-if-a-company-is-hiring/

Updated 23 December 2026

# Check If a Company Is Hiring (from Its Domain)

Sales, recruiting and investment teams want to know whether a company is growing right now. Open jobs and how recent they are say more than a headcount estimate.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-if-a-company-is-hiring) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Paste the domains in **Websites or domains**.
2. Turn on **Include open jobs (hiring signals)**.
3. Read `jobs.postedLast30Days`: a high number means active hiring; a board full of old jobs does not.
4. Use `topDepartments` and `latestTitles` to see which teams are growing.

The exact input used for the example below:

```
{
  "websites": [
    "gitlab.com",
    "figma.com",
    "alan.com"
  ],
  "includeJobs": true,
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `Uui1sBTeqzWCs5PJU` on 2026-12-23: status SUCCEEDED, 3 item(s), 18.0 s of run time. Output shortened for reading (long text cut with “…”).

- **gitlab.com**: 22 open jobs, 0 posted in the last 30 days, 100 % remote (greenhouse)
- **alan.com**: 117 open jobs, 66 posted in the last 30 days, 62 % remote (ashby)
- **figma.com**: 152 open jobs, 40 posted in the last 30 days, 0 % remote (greenhouse)

```
[
  {
    "input": "gitlab.com",
    "status": "no_data",
    "jobs": {
      "hiring": true,
      "ats": "greenhouse",
      "boardUrl": "https://job-boards.greenhouse.io/gitlabcrm",
      "jobCount": 22,
      "postedLast30Days": 0,
      "remoteShare": 1,
      "topDepartments": [
        {
          "name": "Sales",
          "count": 7
        },
        {
          "name": "Engineering",
          "count": 4
        },
        {
          "name": "G&A",
          "count": 4
        },
        "… 3 more"
      ],
      "latestTitles": [
        "Leadership at GitLab",
        "Japan Sales Expression of Interest Form",
        "Professional Services Expression of Interest",
        "… 12 more"
      ],
      "note": null
    }
  },
  {
    "input": "alan.com",
    "status": "ok",
    "jobs": {
      "hiring": true,
      "ats": "ashby",
      "boardUrl": "https://jobs.ashbyhq.com/alan",
      "jobCount": 117,
      "postedLast30Days": 66,
      "remoteShare": 0.62,
      "topDepartments": [
        {
          "name": "Sales 🇫🇷",
          "count": 21
        },
        {
          "name": "Engineering",
          "count": 16
        },
        {
          "name": "Medical Team",
          "count": 8
        },
        "… 7 more"
      ],
      "latestTitles": [
        "Senior Growth Marketer",
        "Marketing Operations",
        "Marketing Operations",
        "… 12 more"
      ],
      "note": null
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-if-a-company-is-hiring)

## Official references

- [Greenhouse Job Board API](https://docs.greenhouse.io/job-board.html): the public endpoints and their fields.

## Frequently asked questions

**Where do the jobs come from?**

From the company's own public job board, such as Greenhouse or Ashby.

**Can I filter by role?**

No. Read latestTitles and topDepartments, or open boardUrl for the full list.

**What does status no_data mean?**

No legal identity and no public business contact were found on the site. The domain data (technologies, mail, certificate) is still in the row, and the row is not charged.

## Related guides and tools

- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
