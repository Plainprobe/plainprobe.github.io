Source: https://plainprobe.github.io/guides/check-if-a-website-is-down/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Check if a Website Is Down: Status, DNS, SSL, Timeouts

[Try Website SEO & AI Readiness Audit on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

To check if a website is down, request it from a network other than yours and read the answer: a 2xx or 3xx status means it is up; 5xx means the server is up but failing; no answer at all means a DNS failure, a refused connection, an SSL error or a timeout. If it works from elsewhere but not for you, the problem is local. For many sites, a bulk checker returns one verdict per URL with the status code, the error code and the response time.

## 1. One site with curl

```
curl -s -o /dev/null -L --max-time 10 \
  -w '%{http_code} %{time_total}s %{url_effective}\n' https://example.com
```

A code between 200 and 399 means the site answers. `000` means no HTTP answer at all: run `curl -v` to see whether DNS, the connection, TLS or the timeout failed.

## 2. Down for everyone or just you?

Repeat the test from another network: a phone on mobile data, a server or a cloud tool. If the site answers there, look at your side: DNS cache (`nslookup example.com 1.1.1.1`), VPN, proxy, firewall or a block by your ISP. If it fails everywhere, the site itself is down.

## 3. What real failures look like (measured 3 December 2026)

In one run of our bulk checker (2.7 s in total, 5 s timeout): **www.python.org** and **apify.com** answered 200 in 116 and 160 ms; **httpbin.org/status/503** answered 503 in 65 ms (the server is reachable but failing: verdict `server_error`); **expired.badssl.com** returned no page at all, error `CERT_HAS_EXPIRED`, which is what browsers show visitors as a security warning; an unregistered domain failed with `DNS_FAILED`. Three different ways to be down, three different fixes.

## 4. Read the failure

- **DNS failure**: the domain does not resolve. Check that it has not expired (see [WHOIS and RDAP lookup](https://plainprobe.github.io/guides/domain-whois-rdap-lookup/)) and that the DNS records exist.
- **SSL error**: expired or mismatched certificate; renew it (see [check SSL certificate expiry](https://plainprobe.github.io/guides/check-ssl-certificate-expiry/)).
- **Connection refused or timeout**: the server or its firewall is not answering.
- **5xx**: the server answers but the application fails; retry, then check the logs.
- **401, 403, 429**: the site is up but refuses automated requests; not an outage.

## 5. Many sites at once

For uptime, a monitoring service that checks every minute from several locations is the right tool. For a periodic health check of many sites, [Plainprobe Website SEO & AI Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) loads each start page, returns a status per site with an error when it cannot be audited, and adds broken links, redirect chains and a ranked fix list, at $0.003 per audited page; schedule it on Apify to run every day. For status codes and redirect chains of a URL list, see [check HTTP status codes in bulk](https://plainprobe.github.io/guides/check-http-status-and-redirects-in-bulk/).

## Limits to keep in mind

- One check from one place is a snapshot: confirm a failure with a second check before alerting.
- A 200 does not prove the page works: an error page can return 200 (a soft 404).
- This is not a replacement for a full monitoring service with alerting from several regions.

## Official references

- [RFC 9110, HTTP Semantics](https://www.rfc-editor.org/rfc/rfc9110): the meaning of each status code.

## Frequently asked questions

**How do I check if a website is down for everyone or just me?**

Request it from another network: run curl -s -o /dev/null -w '%{http_code}' URL from a server or a cloud tool. If it answers 200 there but not for you, the problem is local (DNS cache, firewall, VPN, ISP). If it fails everywhere, the site is down.

**What does a 503 error mean?**

503 Service Unavailable means the server is reachable but refuses to serve the page right now: maintenance, overload or a failing backend. It is usually temporary; retry after a minute before raising an alarm.

**Is an expired SSL certificate the same as a site being down?**

For visitors, yes: browsers and most HTTP clients refuse the connection with an error such as CERT_HAS_EXPIRED, even though the server still answers. Fix it by renewing the certificate; check expiry dates ahead of time.

**How often should I check my website's uptime?**

Every 1 to 5 minutes for a site that earns money, from at least two locations, and alert only after two failed checks in a row to avoid false alarms. For a list of many sites, a scheduled bulk check every hour or day is usually enough.

## Related tool

- [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
