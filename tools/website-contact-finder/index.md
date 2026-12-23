Source: https://plainprobe.github.io/tools/website-contact-finder/

Updated 23 December 2026

# Website Contact & Email Finder: Emails, Phones, Socials

[Try it on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/website-contact-finder/#for-ai-agents)

Plainprobe Website Contact & Email Finder is a pay-per-website tool on the Apify platform that visits the home page and the pages where an organisation publishes its contacts (contact, legal notice, about, team) and returns one record per website: the public e-mails with their mail-server check and a generic or personal flag, phone numbers in E.164 with their type, social profiles on 13 networks, the contact page and form, and the company name and address when published. It respects robots.txt, does not bypass bot protection, refuses private addresses and never probes mailboxes. It costs $0.003 per website where at least one contact was found; other websites are free.

**Switching from vdrmota/contact-info-scraper or automation-lab/website-contact-finder?** Keep your input and your automation: startUrls, maxRequestsPerStartUrl, urls and maxPagesPerSite are understood, and each record also carries their field names (emails and phones as plain lists, linkedIns, facebooks, socialLinks, scanStatus). Only the Actor ID changes in n8n, Make or your code.

## What does Website Contact & Email Finder return?

Website Contact & Email Finder returns one JSON item per website, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Targeted crawl | home page plus contact, legal notice, about and team pages in 7 languages; 10 pages per site by default |
| --- | --- |
| E-mails others miss | mailto, text, HTML entities, [at] [dot] obfuscation, Cloudflare-protected addresses, schema.org; placeholders removed |
| Qualified, not probed | mail server (MX) lookup, generic / personal / unknown, free provider, disposable, third-party addresses kept apart |
| Clean phones | E.164 with country, line type and fax flag; dates and placeholder numbers rejected |
| GDPR-aware | generic_only option for data minimisation, sensitive data never collected, legal notes in the README |

## How does it perform against the most used alternatives?

Measured on 50 small-business websites in 6 countries, 4 December 2026. Websites with a valid e-mail: Plainprobe 37 / 50, vdrmota/contact-info-scraper 35 / 50, automation-lab/website-contact-finder 35 / 50; Websites with a valid phone: Plainprobe 41 / 50, vdrmota/contact-info-scraper 40 / 50, automation-lab/website-contact-finder 32 / 50.

50 small-business websites in 6 countries, 4 December 2026

|  | Plainprobe | vdrmota/contact-info-scraper | automation-lab/website-contact-finder |
| --- | --- | --- | --- |
| Websites with a valid e-mail | 37 / 50 | 35 / 50 | 35 / 50 |
| Websites with a valid phone | 41 / 50 | 40 / 50 | 32 / 50 |
| Websites with social profiles | 36 / 50 | 34 / 50 | 34 / 50 |
| Phone lines that are valid numbers | 100 % | 36 % | 77 % |
| Time for 50 websites | 22 s | 581 s | 429 s |
| Cost for 50 websites | $0.14 | $0.90 | $0.21 |

Same 50 websites for every tool (plumbers in Lyon, employment lawyers in Munich and Madrid, dentists in Chicago, accountants in Manchester, trattorias in Rome), about 10 pages per site, run on Apify. Every e-mail and phone of every tool re-checked with the same rules: syntax, placeholder filter and mail-server lookup for e-mails, libphonenumber validity for phones.

Where others do better: vdrmota/contact-info-scraper found contacts on one more website (46 against 45), because it reads two sites that answer automated visitors with a captcha; Plainprobe reports them as blocked, free, and does not bypass such protections. vdrmota also offers paid lead enrichment.

Public reliability of those alternatives (Apify API, runs that failed, timed out or were aborted over the last 30 days, 4 December 2026): vdrmota/contact-info-scraper 2.2 % of 198,040 runs, automation-lab/website-contact-finder 2.3 % of 3,152 runs.

## Which option should you choose?

The most used alternatives on the Apify Store are vdrmota/contact-info-scraper (3,803 users in the last 30 days) and automation-lab/website-contact-finder (269). Pick vdrmota/contact-info-scraper for contacts plus paid lead enrichment; automation-lab/website-contact-finder for low per-site price on large batches; Plainprobe for bulk contact lookups on lists of websites.

| Option | Price, Apify free plan | Users, last 30 days | Best for |
| --- | --- | --- | --- |
| [plainprobe/website-contact-finder](https://apify.com/plainprobe/website-contact-finder) (ours) | $3 per 1,000 (website with contacts) | 0 | Bulk contact lookups on lists of websites |
| [vdrmota/contact-info-scraper](https://apify.com/vdrmota/contact-info-scraper) | $2 per 1,000 (scraped page) | 3,803 | Contacts plus paid lead enrichment |
| [automation-lab/website-contact-finder](https://apify.com/automation-lab/website-contact-finder) | $0.9 per 1,000 (website scanned) | 269 | Low per-site price on large batches |

Strengths, weaknesses and success rates of each option: [full comparison](https://plainprobe.github.io/compare/#website-contact-finder).

## When should you use it, and when not?

Use it for enriching a list of companies from Google Maps, a directory or a CRM with their public contact channels and similar jobs; do not use it for finding or guessing the private e-mail of a named person.

- Enriching a list of companies from Google Maps, a directory or a CRM with their public contact channels
- Finding the contact page, support address or legal notice of suppliers and partners
- Checking that your own websites publish working contact details

### When not to use it

- Finding or guessing the private e-mail of a named person
- Proving that a mailbox exists (no SMTP probing)
- Sites that only show contacts after a login or a captcha

## How much does it cost?

$0.003 per website (one website where at least one contact was found), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `website_with_contacts` | One website where at least one contact was found | **$0.003** |
| `Actor start` | Once per run, per GB | **$0.00005** |

1,000 websites with contacts cost $3, whatever the number of pages or contacts. Unreachable, blocked, duplicate and empty websites are free. Apify subscribers get 10 to 30 % off.

**Compared with the most used alternatives** (public Store prices, 4 December 2026): vdrmota/contact-info-scraper bills per page crawled plus a start fee ($17.90 per 1,000 websites in our benchmark) and automation-lab/website-contact-finder came to $4.16 per 1,000 websites.

**Launch offer:** your first 50 websites with contacts are free on every Apify account until 31 January 2027.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "websites": [
    "apify.com",
    "python.org",
    "www.service-public.fr"
  ]
}
```

### Output (one item per result, shortened)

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

## How do I call it from code, an AI agent or n8n?

Call the Apify API with your token, connect an MCP client to the Apify MCP server, or import the ready n8n workflow.

**API** (returns the results directly):

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~website-contact-finder/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"websites": ["apify.com", "python.org", "www.service-public.fr"]}'
```

**AI agents (MCP)**: connect any MCP client (Claude, Cursor, VS Code and others) to the Apify MCP server with this tool enabled: `https://mcp.apify.com?tools=plainprobe/website-contact-finder`. See [For AI agents](https://plainprobe.github.io/for-ai-agents/).

**No-code**: [ready-to-import n8n workflow](https://plainprobe.github.io/templates/n8n/website-contact-finder.json), and Make or Zapier through their Apify integrations (Run Actor, then Get dataset items): [setup in 3 steps](https://plainprobe.github.io/integrations/).

**Code and agents**: LangChain `ApifyActorsTool`, CrewAI or plain Python with `apify-client`: [tested examples](https://plainprobe.github.io/integrations/langchain/).

## What do people often ask?

**How much will a run cost, and can it run away?**

You pay per website where contacts are found ($3 per 1,000 after the first 50 free), never per page crawled. Each website gives one result row with all its e-mails, phones and profiles, and crawling stops at maxPagesPerSite (10 by default, 30 at most), so one site cannot produce thousands of billed rows. Sites with nothing found, blocked or unreachable are not charged.

**Is it legal to collect published business contacts?**

In the EU and UK it usually rests on legitimate interest for B2B contact, with duties for you: inform people, honour objections and unsubscribe requests, keep only what you need. Use generic_only to keep role addresses only.

**Does it check that an e-mail works?**

It checks that the domain has a mail server (MX). Mailboxes are never probed, to stay non-intrusive.

**Why is a website blocked?**

It refuses automated visitors (bot protection or captcha). The tool does not get around it and the row is free.

**Am I charged per page?**

No: one flat price per website with at least one contact found.

## Related tools

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/): Need the legal entity too? Company Enrichment by Domain adds the legal name, company number and VAT checked in official registers and EU VIES to the same public business contacts.

Guide: [Find Decision Makers From a List of Company Domains](https://plainprobe.github.io/guides/find-decision-makers-from-a-list-of-domains/)

Guide: [How to Find the Contact E-mail and Phone of a Website](https://plainprobe.github.io/guides/find-contact-email-of-a-website/)

Guide: [Find E-mails From a List of Websites, With CSV Export](https://plainprobe.github.io/guides/find-emails-from-a-list-of-websites/)

[Try it on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [Extract E-mail Addresses from a Website's Own Pages](https://plainprobe.github.io/use-cases/extract-emails-from-a-website/)
- [Find the Phone Numbers of Company Websites (E.164 Format)](https://plainprobe.github.io/use-cases/find-phone-numbers-of-company-websites/)
- [Find the Social Media Profiles of a Company from Its Website](https://plainprobe.github.io/use-cases/find-social-media-profiles-of-a-website/)
- [Get E-mails for a Google Sheet of Websites (No Code)](https://plainprobe.github.io/use-cases/emails-from-a-google-sheet-of-websites/)
- [Find the E-mail Address of a Domain Name](https://plainprobe.github.io/use-cases/find-email-address-from-domain-name/)
- [Find the Contact Page and Contact Form URL of Websites](https://plainprobe.github.io/use-cases/find-contact-page-and-contact-form-urls/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
