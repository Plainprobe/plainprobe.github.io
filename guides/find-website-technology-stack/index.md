Source: https://plainprobe.github.io/guides/find-website-technology-stack/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Find What Technology a Website Uses: Stack, DNS, SSL

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

You can find what a website runs by reading its HTML and HTTP headers for known signatures: a generator tag, script paths, cookies and server headers reveal the CMS, frameworks, analytics and CDN. Its DNS records show the e-mail provider and whether SPF, DKIM and DMARC are set; its certificate and RDAP record give SSL and domain expiry. Browser extensions answer for one site; for hundreds of domains, a bulk tool that returns one JSON record per domain with the evidence for each finding is faster.

## 1. Read the signatures yourself

- **HTML**: `<meta name="generator">`, paths such as `/wp-content/` (WordPress) or `/_next/` (Next.js), analytics snippets.
- **HTTP headers**: `server`, `x-powered-by`, CDN headers such as `cf-ray`.
- **Cookies**: names set by e-commerce platforms and consent tools.

```
curl -sI https://example.com
curl -s https://example.com | grep -io 'generator[^>]*'
```

## 2. Check the e-mail setup in DNS

```
dig +short TXT example.com          # SPF: v=spf1 ...
dig +short TXT _dmarc.example.com   # DMARC: v=DMARC1; p=...
dig +short MX example.com           # mail provider
```

DKIM is published at `<selector>._domainkey.example.com`; the selector depends on the provider (for example `google` or `selector1`). A DMARC policy of `p=none` only monitors; `quarantine` or `reject` protects the domain from spoofing.

## 3. SSL and domain expiry

The certificate's end date is visible with `openssl s_client -connect example.com:443`. Domain registration dates come from RDAP, the JSON successor of WHOIS (the IANA bootstrap file tells you which registry server to ask). Expired certificates and lapsed domains are among the most avoidable outages.

## 4. Do it in bulk

For lead qualification or supplier checks over a list of domains, [Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) returns, per domain, the detected technologies, the e-mail provider, SPF and DMARC, the domain age and public contacts, next to the company behind the site checked in official registries, at $0.005 per enriched company; unreachable and empty websites are free. A DNS-only tool is cheaper if you only need records, and a dedicated detector covers more technologies.

## Limits to keep in mind

- Detection sees only what the public home page and headers reveal; back-office tools and pages behind a login stay invisible.
- A failed DNS lookup is not a missing record: retry before concluding that SPF or DMARC is absent.
- Registrant contacts are personal data in many cases and are redacted by registries; a good tool does not try to return them.

## Frequently asked questions

**How can I see what technology a website is built with?**

Look at the page source and HTTP headers for known signatures (generator meta tag, script paths such as /wp-content/, cookies, server headers), or use a detector that applies a rule set and shows the evidence for each match.

**Can I detect a website's tech stack in bulk?**

Yes: a script or a bulk tool fetches each home page and its headers, applies detection rules and returns one record per domain. Expect some technologies to stay invisible when they only appear after login or deep in the site.

**How do I check a domain's SPF, DKIM and DMARC?**

Query its DNS TXT records: SPF lives at the domain itself, DMARC at _dmarc.domain, and DKIM at selector._domainkey.domain, where the selector depends on the e-mail provider.

**Is WHOIS still the way to see domain expiry?**

Most registries now answer through RDAP, the structured JSON successor of WHOIS; registrant contact details are usually redacted.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
