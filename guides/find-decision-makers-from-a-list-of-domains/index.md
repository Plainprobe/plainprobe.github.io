Source: https://plainprobe.github.io/guides/find-decision-makers-from-a-list-of-domains/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Find Decision Makers From a List of Company Domains

[Try Website Contact & Email Finder on Apify](https://apify.com/plainprobe/website-contact-finder?utm_source=plainprobe.github.io&utm_medium=site)

To find the decision makers of a company from its domain, read its own public pages (about, team, leadership, legal notice and schema.org markup), keep the people whose title is a founder, C-level, VP or director role at that company, and discard testimonials, investors and former staff. On 8 December 2026 this returned 5 named executives for apify.com and 2 founders for plausible.io in about 3 seconds per run.

## 1. Where companies name their leaders

Most companies name their founders and executives on their own website: an **About**, **Team**, **Leadership** or **Company** page, the legal notice (imprint) in Europe, which must name the managing directors of a company, and often `schema.org` markup (`founder`, `employee`) in the home page source. These pages are public, written by the company itself, and more up to date than a third-party database copied months ago.

## 2. Keep only real decision makers

A page that mentions a person is not proof that this person runs the company. Team and about pages also quote customers ("CEO at Acme" in a testimonial), investors, advisors and former staff. Keep a person only when the title is a senior role *at this company*: founder or co-founder, CEO, CTO, CFO, COO and other C-level titles, VP, head of, director, managing director (Geschäftsführer, gérant). Discard titles that start with `Former` or `Ex-`, and titles that name another company.

## 3. What a real run returns (8 December 2026)

We ran two domains through the tool on 8 December 2026. Each run took about 3 seconds and cost about $0.00013 in compute.

| Domain | Decision makers found | Where | Generic e-mail |
| --- | --- | --- | --- |
| apify.com | 5: Co-founder, Founder & CEO, CFO, CTO, COO | /about (team page) | hello@apify.com |
| plausible.io | 2 founders | home page (schema.org) | hello@plausible.io |

Shortened output for plausible.io:

```
{
  "domain": "plausible.io",
  "companyName": "Plausible Analytics",
  "status": "ok",
  "decisionMakersCount": 2,
  "decisionMakers": [
    {"name": "Marko Saric", "title": "Founder", "seniority": "founder", "sources": ["schema_org"], "foundOn": ["https://plausible.io/"], "email": null}
  ],
  "genericEmail": "hello@plausible.io",
  "linkedinCompany": "https://www.linkedin.com/company/plausible-analytics",
  "source": "company website (public pages, robots.txt respected)",
  "checkedAt": "2026-12-08T21:18:16.001Z"
}
```

Every person comes with the page it was found on, so you can check it in one click. `email` stays `null` unless the company itself publishes that person's address: nothing is guessed.

## 4. A whole list of domains in one call

[Plainprobe Email & Contact Finder by Domain](https://plainprobe.github.io/tools/website-contact-finder/) ([on Apify](https://apify.com/plainprobe/website-contact-finder)) takes a list of domains and, with `includeDecisionMakers` ticked, also reads the team, about, imprint and legal-notice pages of each site (robots.txt respected) and returns the founders, C-level executives, VPs, directors and legal representatives the company publishes, with title, seniority, source page and e-mail when the site shows it, next to the public contact channels. Input:

```
{"websites": ["apify.com", "plausible.io"], "includeDecisionMakers": true}
```

It costs $0.003 per website where contacts are found ($3 per 1,000), decision makers included at no extra cost; empty or unreachable sites are free. It also works from Claude, Cursor or n8n through the Apify MCP server. The former Decision Makers by Domain Actor is deprecated and its features live here. For the general contact details alone, see [how to find the contact e-mail of a website](https://plainprobe.github.io/guides/find-contact-email-of-a-website/).

## Limits and GDPR

- Only people the company names on its own website are found: many small companies publish no team page, and large ones often name only their board.
- No LinkedIn, no paid contact database, no guessed personal e-mail addresses.
- Names and titles are personal data under the GDPR: document your legitimate interest, keep only what you need, honour objections and unsubscribe requests, and do not use them for unsolicited mass e-mailing. You are responsible for how you use the data.

## Official references

- [European Commission: data protection](https://commission.europa.eu/law/law-topic/data-protection_en): the rules on personal data in the EU.

## Frequently asked questions

**How do I find the decision makers of a company from its domain?**

Read the company's own public pages: the about, team, leadership and legal notice pages usually name the founders and executives, and many sites also describe them in schema.org markup. Keep only people whose title is a senior role at that company.

**Can I do this without LinkedIn or a paid contact database?**

Yes, for companies that publish their leadership on their own website. It will not find people the company does not name publicly, and it does not guess personal e-mail addresses.

**Why are some people found on a team page not decision makers?**

Team and about pages also quote customers, investors, advisors and former staff. Titles such as 'Former COO' or 'CEO at another company' must be discarded, or your list will contain the wrong people.

**Is it legal to collect executives' names in the EU?**

Names and titles a company publishes about its own leadership are public, but they are still personal data under the GDPR. Document a legitimate interest, keep only what you need, honour objections, and never use the data for unsolicited mass e-mailing.

## Related tool

- [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/)

Comparing with paid tools? [Hunter.io alternative](https://plainprobe.github.io/alternatives/hunter-io-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
