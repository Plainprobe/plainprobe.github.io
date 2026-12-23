Source: https://plainprobe.github.io/guides/ai-crawler-readiness/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Is Your Website Ready for AI Crawlers? robots.txt & llms.txt

[Try Website SEO & AI Readiness Audit on Apify](https://apify.com/plainprobe/website-seo-ai-readiness-audit?utm_source=plainprobe.github.io&utm_medium=site)

AI assistants can only cite pages their crawlers are allowed to fetch and able to read. Check that robots.txt does not block the AI crawlers you care about (such as GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot or Google-Extended), that your main content is in the HTML without needing JavaScript, that pages have clear titles, descriptions and valid structured data, and consider publishing an llms.txt file that summarises your site for language models.

## 1. Who are the AI crawlers?

Each AI company publishes the user agents of its crawlers and how to allow or block them. Examples include `GPTBot` and `OAI-SearchBot` (OpenAI), `ClaudeBot` (Anthropic), `PerplexityBot` (Perplexity), `Google-Extended` (a robots.txt token that controls use of content for Google's AI models, not Google Search), `Applebot-Extended` (Apple) and `CCBot` (Common Crawl). Some are used to train models, others to answer users in real time: check each company's documentation to decide which ones to allow.

## 2. Read your robots.txt

Open `https://yoursite.com/robots.txt`. A rule like this blocks one crawler from the whole site:

```
User-agent: GPTBot
Disallow: /
```

A `User-agent: *` group with `Disallow: /` blocks every crawler that has no group of its own. Many sites block AI crawlers by accident through a security plugin or a CDN bot setting: also check your firewall or CDN rules, since a crawler that receives HTTP 403 cannot read the page even when robots.txt allows it.

Policies differ per crawler. On 2 December 2026, our audit read the robots.txt of five sites: python.org, apify.com and stripe.com let every listed AI crawler in; github.com blocked only Bytespider; lemonde.fr blocked ClaudeBot, Claude-SearchBot, Claude-User, Google-Extended, Applebot-Extended, CCBot and Bytespider while allowing GPTBot, OAI-SearchBot and ChatGPT-User. Check each crawler by name, not just the `*` group: see [how to test a robots.txt file](https://plainprobe.github.io/guides/test-robots-txt/).

## 3. Make content readable without JavaScript

Many crawlers read the HTML they receive and do not run JavaScript. If your page is empty until a script runs, they see nothing. Test with `curl -s https://yoursite.com | less`: your main text should be there. Server-side rendering or static pages fix this.

## 4. Help machines understand the page

- A clear `<title>`, meta description and one H1 that say what the page is about.
- A short answer at the top of the page that can be quoted as is.
- Valid JSON-LD structured data (Organization, Product or SoftwareApplication, FAQPage) that matches visible content. Never add ratings or reviews that do not exist.
- An XML sitemap declared in robots.txt, and pages indexed by search engines: several AI assistants rely on search indexes to find pages.

## 5. llms.txt

`/llms.txt` is a proposed convention (llmstxt.org): a Markdown file at the root of a site with a title, a one-paragraph summary and links to the most useful pages, written for language models. It is not an official standard and not all AI companies use it, but it is cheap to add and helps tools that do. See [how to create and check an llms.txt file](https://plainprobe.github.io/guides/create-llms-txt-file/).

## 6. Audit many sites at once

Checking robots.txt rules, llms.txt, JavaScript-only content, metadata and broken links by hand takes time for one site and is impractical for fifty. [Plainprobe Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) runs these checks on a list of sites and returns scores out of 100 and a ranked fix list per site, for $0.003 per audited page. Free alternatives exist for single checks: robots.txt testers in Google Search Console and Bing Webmaster Tools, and validators for structured data such as the Schema Markup Validator.

## Official references

- [RFC 9309, Robots Exclusion Protocol](https://www.rfc-editor.org/rfc/rfc9309): the robots.txt standard.
- [Google crawlers overview](https://developers.google.com/crawling/docs/crawlers-fetchers/overview-google-crawlers): user agents and robots.txt tokens.

## Frequently asked questions

**How do I allow ChatGPT, Claude and Perplexity to read my site?**

Make sure robots.txt does not disallow their crawlers (for example GPTBot, OAI-SearchBot, ClaudeBot, PerplexityBot) and that your firewall or CDN does not answer them with HTTP 403.

**What is llms.txt?**

A proposed convention (llmstxt.org): a Markdown file at /llms.txt with a short summary of the site and links to its key pages, written for language models. It is not an official standard.

**Do AI crawlers run JavaScript?**

Many do not. Keep your main content in the HTML sent by the server, and test with curl to see what a crawler receives.

**Does blocking Google-Extended remove my site from Google Search?**

No. Google-Extended is a robots.txt token that controls use of your content for Google's AI models; it does not affect Google Search indexing.

## Related tool

- [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/)

Comparing with paid tools? [Sitebulb alternative](https://plainprobe.github.io/alternatives/sitebulb-alternative/).
