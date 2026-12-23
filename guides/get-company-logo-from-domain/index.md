Source: https://plainprobe.github.io/guides/get-company-logo-from-domain/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Get a Company Logo From a Domain Without Clearbit

[Try Company Enrichment by Domain on Apify](https://apify.com/plainprobe/company-enrichment-by-domain?utm_source=plainprobe.github.io&utm_medium=site)

To get a company's logo from its domain, load the home page and read the logo the site publishes itself: the JSON-LD Organization logo, the apple-touch-icon and icon tags, the web app manifest icons, Open Graph images and the favicon. Download each candidate, keep the largest square or SVG one, ignore partner and customer logos, and read the brand colour from theme-color or the manifest. For many domains, use a bulk tool that returns the image URLs with their size and format, and a clear empty value when no logo exists.

## 1. Where a website publishes its logo

- **JSON-LD**: an `Organization` block with a `logo` property, the most explicit signal.
- **Icons**: `<link rel=apple-touch-icon>` (usually 180×180 PNG) and `<link rel=icon>`, sometimes SVG.
- **Web app manifest**: `icons` in several sizes, plus `theme_color`.
- **Open Graph**: `og:image` is often a banner, not a logo; use it last.
- **Favicon**: `/favicon.ico`, small but almost always present.

## 2. Pick the right image

Download every candidate and measure it: format, width, height and bytes. Prefer SVG, then the largest square PNG; reject broken links, 1×1 pixels and images that are really banners. Ignore images in customer, partner and press sections: a logo wall on a home page holds other companies' logos.

## 3. Brand colour

Read `meta name=theme-color` and the manifest's `theme_color`. If neither exists, take the dominant non-white colour of the chosen logo. Keep the source next to the value, so a guess is never presented as the brand's official colour.

## 4. Thousands of domains in one run

[Plainprobe Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) takes a list of domains in `websites`; switch on `includeLogo` and each row gets a `brand` section with `logoUrl`, `iconUrl`, `faviconUrl`, `primaryColor`, a `palette` and the `source` used, or `null` when no logo was found. The logo adds no extra charge; the same row also carries the company name, public contacts and technologies. Unreachable websites are not charged.

Measured on 11 December 2026 on 10 well-known domains (stripe.com, notion.so, python.org, mozilla.org, ovhcloud.com, doctolib.fr, spotify.com, shopify.com, wikipedia.org, zalando.de): a logo and a brand colour were found for 9; zalando.de refused automated requests and came back with a `BLOCKED` error instead of a guessed logo. The logo step took about 3 seconds per domain.

```
{"websites": ["stripe.com", "notion.so"],
 "includeLogo": true}
```

## Use logos lawfully

- Logos are trademarks of their owners; display them to identify the company, not to imply a partnership.
- Only public pages are read, and robots.txt is respected.

## Frequently asked questions

**Is there still a free Clearbit Logo API?**

No. The free logo.clearbit.com endpoint was shut down in December 2025. You can read the logo from the company's own website, use a paid logo database, or use a bulk tool that does the website reading for you.

**Where does a website publish its logo?**

In several places: a JSON-LD Organization block (logo), Open Graph and Twitter image tags, apple-touch-icon and icon link tags, the web app manifest, the favicon, and the header image of the home page.

**How do I get a company's brand colour?**

Read theme-color and the web manifest's theme_color first; if the site publishes none, sample the dominant colour of the logo image. Report which source you used.

**Can I use the logos I collect?**

Logos are trademarks of their owners. Showing a customer's or partner's logo next to their name in a CRM or directory is common; using it to suggest an endorsement or on merchandise is not.

## Related tool

- [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/)

Comparing with paid tools? [BuiltWith alternative](https://plainprobe.github.io/alternatives/builtwith-alternative/), [Wappalyzer alternative](https://plainprobe.github.io/alternatives/wappalyzer-alternative/), [OpenCorporates alternative](https://plainprobe.github.io/alternatives/opencorporates-alternative/), [Clearbit alternative](https://plainprobe.github.io/alternatives/clearbit-alternative/).
