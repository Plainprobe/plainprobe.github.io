Source: https://plainprobe.github.io/guides/check-if-a-company-is-hiring/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Check if a Company Is Hiring (From Its Own Job Board)

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

To check if a company is hiring, find its job board from the careers page (Greenhouse, Lever, Ashby, Workable and similar), read the open jobs from the board's public API, then look at how many were posted in the last 7 and 30 days and when the newest one appeared: recent postings, not the total, show active hiring.

## 1. Find the job board

Start from the home page footer or the **Careers** / **Jobs** page. Most companies embed or link a board hosted by an applicant tracking system (ATS): `boards.greenhouse.io/<company>`, `jobs.lever.co/<company>`, `jobs.ashbyhq.com/<company>`, `apply.workable.com/<company>`. The part after the slash is the board name you need.

## 2. Read the jobs from the official API

These ATS publish a public, read-only job-board API intended for career sites, with no login. For example `https://boards-api.greenhouse.io/v1/boards/<company>/jobs` returns every open job as JSON with its title, location and last update. Lever, Ashby and Workable have equivalents. This is more reliable than parsing the careers page, and it avoids job aggregators and LinkedIn entirely.

## 3. Look at dates, not only the total

Count the jobs posted in the last 7 and 30 days and note the newest posting date. A board with many old jobs and nothing new is not a growth signal; a board with dozens of jobs posted this month is. Add the share of remote jobs and the departments if you score accounts or follow competitors.

## 4. What 6 real companies show (measured 6 December 2026)

We ran six company domains through the tool on 6 December 2026. All six boards were found: four on Greenhouse, two on Ashby.

| Domain | ATS | Open jobs | Posted in 7 days | Posted in 30 days | Newest job |
| --- | --- | --- | --- | --- | --- |
| stripe.com | Greenhouse | 750 | 32 | 182 | 2026-12-04 |
| datadoghq.com | Greenhouse | 392 | 26 | 83 | 2026-12-04 |
| notion.so | Ashby | 177 | 13 | 59 | 2026-12-04 |
| alan.com | Ashby | 143 | 31 | 79 | 2026-12-04 |
| figma.com | Greenhouse | 132 | 5 | 30 | 2026-12-03 |
| gitlab.com | Greenhouse | 22 | 0 | 0 | 2025-10-23 |

The last row is the lesson: GitLab's board still lists 22 open jobs, but none was posted in the last 30 days and the newest dates from October 2025. Alan, with fewer jobs than Stripe, posted the most in the last week. The total alone would have ranked them wrongly. These are six well-known companies, not a random sample; on a benchmark of 30 European and US companies (4 December 2026), a board was found and read for 26.

## 5. Many companies at once

[Plainprobe Company Enrichment](https://plainprobe.github.io/tools/company-enrichment-by-domain/) takes a list of domains; with `includeJobs` switched on, it finds each public board itself (Greenhouse, Lever, Ashby, Workable, SmartRecruiters, Recruitee, Personio, Workday) and adds a `jobs` section to each row: whether the company is hiring, the ATS and board URL, open jobs, jobs posted in the last 30 days, remote share, top departments and the latest titles. A company with no board found gets `hiring: false` and a clear note, never an invented count. Ready-made inputs: [check if a company is hiring](https://plainprobe.github.io/use-cases/check-if-a-company-is-hiring/) and [find companies hiring for a role](https://plainprobe.github.io/use-cases/check-if-a-company-is-hiring/).

## Limits to keep in mind

- Companies that use Workday, post only on LinkedIn or on their own site are not covered by this method.
- Posting dates are those the ATS exposes (publication or last update, depending on the system).
- Job postings say what a company wants to hire, not what it will actually hire.

## Official references

- [Greenhouse Job Board API](https://docs.greenhouse.io/job-board.html): the public endpoints and their fields.

## Frequently asked questions

**How do I know if a company is hiring?**

Open its careers page and follow the link to its job board (often Greenhouse, Lever, Ashby or Workable). Count the open jobs and, more importantly, look at the posting dates: jobs posted in the last 30 days show active hiring.

**Is a long list of open jobs a sign of growth?**

Not on its own. Some boards keep evergreen or stale postings for months. Compare the total with the jobs posted in the last 7 and 30 days and with the date of the newest job.

**Can I get this data without scraping LinkedIn?**

Yes. Most tech and mid-size companies publish their jobs through an applicant tracking system whose public job-board API is meant to be read by other sites, with no account.

**Which companies cannot be checked this way?**

Companies that post jobs only on their own site, on Workday or on LinkedIn, and small companies with no job board at all.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
