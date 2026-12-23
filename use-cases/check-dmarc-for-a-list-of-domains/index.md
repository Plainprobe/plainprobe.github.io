Source: https://plainprobe.github.io/use-cases/check-dmarc-for-a-list-of-domains/

Updated 23 December 2026

# Check DMARC and SPF for a List of Domains (Bulk)

Gmail and Yahoo require DMARC from bulk senders, and MSPs must audit every client domain. Online checkers do one domain at a time.

[Try it now on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-dmarc-for-a-list-of-domains) Company Enrichment by Domain · $0.005 per website or company found · failed items are free

## How to do it, step by step

1. Paste the domains in **Websites or domains**.
2. Turn contacts off and keep **Include domain and tech profile** on.
3. Read `dmarcPolicy`, `spf`, `emailProvider` and `emailSecurityScore` in `domainProfile`.
4. Start with domains that have no DMARC policy or `none`.

The exact input used for the example below:

```
{
  "websites": [
    "paypal.com",
    "lemonde.fr",
    "example.com"
  ],
  "includeContacts": false,
  "verifyEmails": false
}
```

## Real result

Run `hvq6vADZaMDEHrggP` on 2026-12-23: status SUCCEEDED, 3 item(s), 7.2 s of run time. Output shortened for reading (long text cut with “…”).

- **example.com**: DMARC `reject`, SPF present, mail by No mail (null MX), score 80
- **paypal.com**: DMARC `reject`, SPF present, mail by Self-hosted or other, score 75
- **lemonde.fr**: DMARC `quarantine`, SPF present, mail by Google Workspace, score 70

```
[
  {
    "input": "example.com",
    "status": "no_data",
    "domainProfile": {
      "registrableDomain": "example.com",
      "registeredOn": "1995-08-14T04:00:00.000Z",
      "expiresOn": "2027-08-13T04:00:00.000Z",
      "registrar": "RESERVED-Internet Assigned Numbers Authority",
      "domainAgeYears": 31.3,
      "dnssec": true,
      "emailProvider": "No mail (null MX)",
      "emailSecurityScore": 80,
      "spf": true,
      "dmarcPolicy": "reject",
      "mx": [
        ""
      ],
      "nameservers": [
        "elliott.ns.cloudflare.com",
        "hera.ns.cloudflare.com"
      ],
      "sslIssuer": "SSL Corporation",
      "sslValidTo": "2027-02-22T23:53:08.000Z",
      "securityHeadersScore": 0
    }
  },
  {
    "input": "paypal.com",
    "status": "blocked",
    "domainProfile": {
      "registrableDomain": "paypal.com",
      "registeredOn": "1999-07-15T05:32:11.000Z",
      "expiresOn": "2027-07-15T05:32:11.000Z",
      "registrar": "MarkMonitor Inc.",
      "domainAgeYears": 27.4,
      "dnssec": true,
      "emailProvider": "Self-hosted or other",
      "emailSecurityScore": 75,
      "spf": true,
      "dmarcPolicy": "reject",
      "mx": [
        "mx1.paypalcorp.com",
        "mx2.paypalcorp.com"
      ],
      "nameservers": [
        "ns1-pchnet.paypal.com",
        "ns2-pchnet.paypal.com",
        "… 2 more"
      ],
      "sslIssuer": "DigiCert Inc",
      "sslValidTo": "2027-04-10T23:59:59.000Z",
      "securityHeadersScore": null
    }
  },
  {
    "input": "lemonde.fr",
    "status": "no_data",
    "domainProfile": {
      "registrableDomain": "lemonde.fr",
      "registeredOn": "2005-08-02T14:16:36.000Z",
      "expiresOn": "2027-06-09T22:08:09.000Z",
      "registrar": "NAMESHIELD",
      "domainAgeYears": 21.3,
      "dnssec": null,
      "emailProvider": "Google Workspace",
      "emailSecurityScore": 70,
      "spf": true,
      "dmarcPolicy": "quarantine",
      "mx": [
        "aspmx.l.google.com",
        "alt1.aspmx.l.google.com",
        "… 3 more"
      ],
      "nameservers": [
        "ns-cloud-b1.googledomains.com",
        "ns-cloud-b2.googledomains.com",
        "… 2 more"
      ],
      "sslIssuer": "Let's Encrypt",
      "sslValidTo": "2027-03-15T05:57:58.000Z",
      "securityHeadersScore": 68
    }
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=check-dmarc-for-a-list-of-domains)

## Official references

- [RFC 9989, DMARC](https://www.rfc-editor.org/rfc/rfc9989): the current DMARC standard, May 2026; it replaces RFC 7489.
- [RFC 7208, Sender Policy Framework](https://www.rfc-editor.org/rfc/rfc7208): SPF syntax and the 10-lookup limit.

## Frequently asked questions

**What is a good DMARC policy?**

reject or quarantine, once reports show your legitimate mail passes. none only monitors.

**Why is a row marked blocked?**

The website refused automated access. DNS is public, so the mail records are still read, as for paypal.com here.

**What does status no_data mean?**

No legal identity and no public business contact were found on the site. The domain data (technologies, mail, certificate) is still in the row, and the row is not charged.

## Related guides and tools

- [Find the E-mail Address of a Domain Name](https://plainprobe.github.io/use-cases/find-email-address-from-domain-name/)
- [Enrich Company Domains for a CRM (Name, Mail, Stack)](https://plainprobe.github.io/use-cases/enrich-company-domains-for-a-crm/)
- [How to Check SPF, DKIM and DMARC Records of a Domain](https://plainprobe.github.io/guides/check-spf-dmarc-records/)
- [Company Enrichment by Domain: features, benchmark and prices](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing options? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
