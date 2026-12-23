Source: https://plainprobe.github.io/use-cases/mobile-screenshot-of-a-website/

Updated 23 December 2026

# Take a Mobile Screenshot of a Website (iPhone Size)

Most traffic is mobile, yet QA and competitor reviews are often done on desktop. You need true phone renderings, with the mobile layout and touch behaviour.

[Try it now on Apify](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=mobile-screenshot-of-a-website) Website Screenshot & Visual Change Monitor · $0.002 per viewport or element capture delivered · failed items are free

## How to do it, step by step

1. List the URLs.
2. Set **Device** to `mobile` (or `custom` with your own width and pixel density).
3. Turn on **Full page** for the whole scroll.
4. Run and compare against the desktop captures.

The exact input used for the example below:

```
{
  "urls": [
    "https://www.lemonde.fr"
  ],
  "device": "mobile"
}
```

## Real result

Run `Hz8cRKmkkmJayNUlc` on 2026-12-05: status SUCCEEDED, 1 item(s), 5.0 s of run time. Output shortened for reading (long text cut with “…”).

![Screenshot of https://www.lemonde.fr/ taken by the Actor](https://plainprobe.github.io/assets/usecases/mobile-screenshot-of-a-website-0.webp)https://www.lemonde.fr/, mobile 390×844, png, captured 2026-12-05 01:58 UTC in 1.8 s

```
[
  {
    "url": "https://www.lemonde.fr/",
    "status": "ok",
    "device": "mobile",
    "viewport": {
      "width": 390,
      "height": 844
    },
    "format": "png",
    "title": "Le Monde in English – World news, culture and opinion"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/website-screenshot-monitor?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=mobile-screenshot-of-a-website)

## Frequently asked questions

**Which phone does mobile emulate?**

A 390-pixel-wide viewport at 3× density with touch enabled, like recent iPhones.

**Is it a real device?**

It is Chromium emulating a phone, which renders the site's mobile layout.

**Tablets?**

Use device tablet.

## Related guides and tools

- [Website Thumbnail API: WebP Previews of Any URL](https://plainprobe.github.io/use-cases/website-thumbnail-api/)
- [Take Dark Mode Screenshots of Websites](https://plainprobe.github.io/use-cases/dark-mode-screenshot-of-a-website/)
- [Take Website Screenshots in n8n and Get Change Alerts](https://plainprobe.github.io/guides/website-screenshots-in-n8n/)
- [Website Screenshot & Visual Change Monitor: features, benchmark and prices](https://plainprobe.github.io/tools/website-screenshot/)

Comparing options? [ScreenshotOne alternative](https://plainprobe.github.io/alternatives/screenshotone-alternative/).
