Source: https://plainprobe.github.io/alternatives/opencorporates-alternative/

Updated 23 December 2026

# OpenCorporates alternative: European company records paid per result

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=alternatives)

For companies in France, Norway, Finland and Estonia, Plainprobe Company Enrichment by Domain looks up a national number and returns the official register record, LEI and risk signals for $0.005 per company found, with no plan. OpenCorporates covers far more countries and offers bulk data, with API plans from £225 a month as listed on 5 December 2026, and free access for public-benefit work.

## How do OpenCorporates and Plainprobe compare?

The table lists only facts read on the OpenCorporates pricing page and on the Plainprobe tool page.

|  | OpenCorporates | Plainprobe |
| --- | --- | --- |
| Pricing model | Monthly or yearly API subscription with a call quota; bulk data delivery on Enterprise | Pay per successful result on Apify, no subscription; failures not charged |
| Price | API Essentials £225/month or £2,250/year (up to 500 calls a month), Starter £660/month or £6,600/year (2,500 calls), Basic £1,200/month or £12,000/year (5,000 calls); Enterprise on request | $0.005 per company (one website with a legal identity or a public business contact found) |
| Input | API calls (quota per month and per day) | Company IDs such as FR:, NO:, FI: or EE: plus the national number, or an LEI; or a website |
| Output format | Structured data through the API; bulk delivery by SFTP on Enterprise | One JSON row per company: legal name, status, legal form, address, activity code, VAT, LEI, risk signals and source |
| API / MCP | Yes, on all paid plans, for internal and external use | Apify REST API, Apify MCP server, n8n template |
| Free tier | Free at-scale access on application for public-benefit work (journalists, NGOs, universities, anti-corruption research) | Apify's free plan includes a monthly usage credit |

OpenCorporates facts as listed on the OpenCorporates pricing page on 5 December 2026: [https://opencorporates.com/pricing/](https://opencorporates.com/pricing/). "Not verified here" means we did not check that point on their official pages. Prices change; check the source.

## When OpenCorporates is the better choice

- You need companies outside France, Norway, Finland and Estonia: OpenCorporates describes itself as the world's largest open legal-entity database.
- You search by company name: Plainprobe needs a number, an LEI or a website.
- You need bulk data files delivered on a schedule.
- Your project is public-benefit research or journalism: they offer free access on application.

## When Plainprobe fits better

- Your companies are in those four countries and you want one schema for all, with no plan.
- You want the LEI and risk signals, such as French insolvency notices, in the same record.
- You check a few hundred companies a month: 500 companies cost $2.50, and companies not found are free.
- You want the source register named on every record.

Not covered by Plainprobe Company Enrichment by Domain: headcount, revenue or funding estimates (use a firmographics provider); named employees or decision makers; registry lookups by company name (a national number or an LEI works); registry verification outside FR, NO, FI and CZ (other EU countries are checked through VAT only).

## How to try Plainprobe

Read the [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) page for features, benchmarks and input examples, or run it on the Apify Store: [Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=alternatives).

## Frequently asked questions

**Which countries does Plainprobe cover by number?**

France, Norway, Finland and Estonia, plus any LEI through GLEIF.

**Does Plainprobe return directors or shareholders?**

No.

**How much do 1,000 company checks cost?**

$5 for 1,000 companies found. Companies that are not found are free.

OpenCorporates is a trademark of its owner; Plainprobe is not affiliated. Other comparisons: [alternatives to paid tools](https://plainprobe.github.io/alternatives/).
