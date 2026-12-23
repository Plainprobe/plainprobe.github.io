Source: https://plainprobe.github.io/guides/check-spf-dmarc-records/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Check SPF, DKIM and DMARC Records of a Domain

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

SPF is the TXT record of the domain that starts with v=spf1; DMARC is the TXT record of _dmarc.domain that starts with v=DMARC1; DKIM is at selector._domainkey.domain. One DNS-over-HTTPS query per record is enough: curl -s -H 'accept: application/dns-json' 'https://cloudflare-dns.com/dns-query?name=_dmarc.google.com&type=TXT' returns v=DMARC1; p=reject.

## 1. Query the records

```
curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=_dmarc.google.com&type=TXT' | jq -r '.Answer[].data'
# "v=DMARC1; p=reject; rua=mailto:..."

curl -s -H 'accept: application/dns-json' \
  'https://cloudflare-dns.com/dns-query?name=google.com&type=TXT' | jq -r '.Answer[].data' | grep spf1
# "v=spf1 include:_spf.google.com ~all"
```

DNS over HTTPS works from any machine with curl, without a local resolver tool.

## 2. Read the result

- **DMARC p=**: `none` only monitors, `quarantine` sends failing mail to spam, `reject` blocks it. `rua=` is where aggregate reports go.
- **SPF ending**: `-all` (fail) or `~all` (soft fail) are normal; `+all` lets anyone send as the domain.
- **DKIM**: a TXT record with `v=DKIM1; k=rsa; p=...` at the selector the sender uses.

## 3. Common mistakes

- Two SPF records on the same domain: receivers treat SPF as broken.
- More than 10 DNS lookups through `include:` chains: SPF fails with a permanent error.
- DMARC published on the domain instead of `_dmarc.`.
- A temporary DNS failure read as “no record”: retry before concluding that SPF is missing.

## 4. Many domains

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) returns, in its `domainProfile` block, `spf`, `dmarcPolicy`, an `emailSecurityScore`, the MX records and e-mail provider, `sslIssuer`, `sslValidTo` and the registration date, next to the company identity and detected technologies, as one JSON record per website ($5 per 1,000 companies, charged only when a legal identity or business contact is found (other rows are free)). It does not test DKIM selectors: for that, see [How to look up a DKIM record](https://plainprobe.github.io/guides/dkim-record-lookup/). To see which provider receives the mail, see [How to find a domain's e-mail provider](https://plainprobe.github.io/guides/find-email-provider-of-a-domain/).

## Limits to keep in mind

- DKIM selectors cannot be listed from DNS, so a missing DKIM result is not proof of absence.
- Records show the published policy, not whether mail actually passes.

## Official references

- [RFC 9989, DMARC](https://www.rfc-editor.org/rfc/rfc9989): the current DMARC standard, May 2026; it replaces RFC 7489.
- [RFC 7208, Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208): SPF syntax and the 10-lookup limit.
- [RFC 6376, DKIM Signatures](https://www.rfc-editor.org/rfc/rfc6376): selectors and the public key record.

## Frequently asked questions

**How do I check a domain's DMARC record?**

Query the TXT record of _dmarc.example.com. A valid record starts with v=DMARC1 and its p= tag says what receivers should do with failing mail: none (monitor), quarantine or reject.

**How do I check a domain's SPF record?**

Query the TXT records of the domain itself and keep the one that starts with v=spf1. There must be only one SPF record, and it should end with ~all or -all.

**Can I check DKIM without knowing the selector?**

Not reliably. DKIM keys live at selector._domainkey.example.com and the selector is chosen by the sender, so a checker can only try common selectors (google, selector1, selector2, k1 and so on).

**Can I check SPF and DMARC for many domains at once?**

Yes: loop over the domains with a DNS-over-HTTPS query per record, or use a bulk tool that returns one JSON record per domain with the parsed policy and a score.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
