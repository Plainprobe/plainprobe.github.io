Source: https://plainprobe.github.io/guides/dkim-record-lookup/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Look Up a DKIM Record (and Find the Selector)

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

A DKIM key lives in the TXT record selector._domainkey.domain. curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=google._domainkey.python.org&type=TXT' returned a v=DKIM1; k=rsa key on 2 December 2026, while selector1, s1 and default returned NXDOMAIN. The selector is in the s= tag of the DKIM-Signature header of any e-mail from the domain.

## 1. One selector with DNS over HTTPS

```
curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=google._domainkey.python.org&type=TXT' | jq -r '.Status, .Answer[0].data'
```

Status 0 with a `v=DKIM1` string means the key exists; status 3 (NXDOMAIN) means this selector does not. With dig: `dig +short TXT google._domainkey.python.org`.

## 2. Find the selector

Read the headers of a real message from the domain: in `DKIM-Signature: v=1; a=rsa-sha256; d=example.com; s=selector1; ...`, `s=` is the selector. Without a message, try the common ones: `google` (Google Workspace), `selector1` and `selector2` (Microsoft 365), `k1` (Mailchimp), `s1`, `s2`, `default`, `dkim`, `mail`.

## 3. Common pitfalls

- **Long keys** (2048-bit) are split into several quoted strings in one TXT record: join them before parsing.
- **CNAME selectors**: Microsoft 365 and many senders publish a CNAME to their own zone; follow it.
- **An empty p=** means the key was revoked.

## 4. Many domains, SPF, DKIM and DMARC together

Loop the dig commands above over your domains and selectors. For SPF, DMARC and the mail provider in bulk, [Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) returns them per domain with the company behind it, at $0.005 per enriched company; it does not test DKIM selectors, so keep the script for DKIM. See also [How to check SPF and DMARC](https://plainprobe.github.io/guides/check-spf-dmarc-records/).

## Limits to keep in mind

- Guessing selectors can miss a custom one: "not found" means "not found among the selectors tried".
- A published key does not prove that every message is signed: check DMARC reports for that.

## Official references

- [RFC 6376, DKIM Signatures](https://www.rfc-editor.org/rfc/rfc6376): selectors and the public key record.

## Frequently asked questions

**How do I find a domain's DKIM record?**

Query the TXT record of selector._domainkey.domain. The selector is chosen by the sender, so you must know or guess it: google for Google Workspace, selector1 and selector2 for Microsoft 365, k1 for Mailchimp, s1 and s2 for several others.

**Where do I find the DKIM selector of an e-mail I received?**

Open the message headers and read the DKIM-Signature line: s= is the selector and d= the signing domain. That is the only reliable way to know which selector a domain really uses.

**What does NXDOMAIN mean for a DKIM lookup?**

The selector does not exist for that domain (DNS status 3). It does not prove that the domain has no DKIM: it may use another selector.

**Is DKIM enough to stop spoofing?**

No. DKIM signs messages, SPF lists allowed senders, and DMARC tells receivers what to do when both fail. A domain needs all three, with a DMARC policy of quarantine or reject.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
