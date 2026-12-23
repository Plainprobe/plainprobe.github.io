Source: https://plainprobe.github.io/guides/check-ssl-certificate-expiry/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Check SSL Certificate Expiry (One Site or Hundreds)

[Try Website SEO & AI Readiness Audit on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

Run echo | openssl s_client -connect apify.com:443 -servername apify.com | openssl x509 -noout -enddate to read the certificate's expiry date, and add -checkend 2592000 to fail when it expires within 30 days. For a list of domains, loop the command, or read sslIssuer and sslValidTo in Plainprobe Company Enrichment by Domain. On 2 December 2026 apify.com had an Amazon wildcard certificate valid to 2027-01-16, 45 days left.

## 1. One site with openssl

```
echo | openssl s_client -connect apify.com:443 -servername apify.com 2>/dev/null \
  | openssl x509 -noout -enddate -issuer -subject
```

`-servername` sends SNI, so you get the certificate of that host and not the server's default one. `notAfter` is the expiry date in UTC.

## 2. Alert before it expires

```
echo | openssl s_client -connect apify.com:443 -servername apify.com 2>/dev/null \
  | openssl x509 -noout -checkend 2592000 || echo "expires within 30 days"
```

`-checkend` takes seconds and exits with code 1 when the certificate will have expired by then: put it in a daily cron job or a CI step.

## 3. Common pitfalls

- **TLS-inspecting proxies** replace the certificate with their own: a check from a corporate network or a sandbox can show the proxy's expiry date, not the site's.
- **www and apex** can use different certificates: check both hosts.
- **Timeouts**: wrap the command in `timeout 15` so one dead host does not block a batch.

## 4. Hundreds of domains as JSON

Loop the openssl command above over your list and keep the `notAfter` date; run it from a scheduler every day and alert below 21 days. For a one-off list, [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) returns `sslIssuer` and `sslValidTo` with each company row: on 23 December 2026, example.com came back with SSL Corporation, valid to 22 February 2027. It sends no expiry alerts, so keep the script or your monitoring service for that.

## Limits to keep in mind

- A valid date does not mean a valid chain: check the issuer and hostname match too.
- Only check hosts you are allowed to probe; one TLS handshake per host per day is plenty.
- An expired certificate takes the site down for visitors: see [how to check if a website is down](https://plainprobe.github.io/guides/check-if-a-website-is-down/) for what that failure looks like.

## Official references

- [RFC 5280, X.509 certificates](https://www.rfc-editor.org/rfc/rfc5280): the validity dates of a certificate.

## Frequently asked questions

**How do I check when an SSL certificate expires?**

Run echo | openssl s_client -connect example.com:443 -servername example.com 2>/dev/null | openssl x509 -noout -enddate. The notAfter line is the expiry date in UTC.

**How do I alert before a certificate expires?**

openssl x509 -checkend 2592000 exits with code 1 when the certificate expires within 30 days (2,592,000 seconds), so a cron job or CI step can fail on it.

**Why does my check show a different certificate than my browser?**

Without -servername the server may return its default certificate instead of the one for your host (SNI). A corporate TLS-inspecting proxy also replaces the certificate: run the check from a network without inspection.

**How many days do certificates last now?**

Under CA/Browser Forum ballot SC-081, the maximum lifetime of public TLS certificates fell from 398 to 200 days on 15 March 2026, and drops to 100 days in March 2027 and 47 days in March 2029, so expiry checks matter more every year. Let's Encrypt certificates last 90 days.

## Related tool

- [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
