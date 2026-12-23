Source: https://plainprobe.github.io/integrations/make/

Updated 23 December 2026

# Run Plainprobe tools in Make

Each Plainprobe tool is an Apify Actor. In Make, use the Apify app (Run an Actor, then Get Dataset Items) or a single HTTP module. Replace ACTOR with the Actor name from the table below. Usage is billed per result by Apify; failed items are not charged.

## Setup

### Apify app

1. Add the **Apify** module **Run an Actor**, connect your Apify account, choose the Actor `plainprobe/ACTOR`, paste the input JSON and set **Run synchronously** to Yes.
2. Add **Get Dataset Items** with the `defaultDatasetId` from the first module.
3. Map the fields into the next module and set the scenario schedule.
4. For long runs, use the trigger **Watch Actor Runs** in a separate scenario instead of waiting.

### HTTP module

1. Add **HTTP > Make a request**: method POST, URL `https://api.apify.com/v2/acts/plainprobe~ACTOR/run-sync-get-dataset-items`.
2. Header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON with the tool input, parse the response.
3. Add an **Iterator** on the returned array.

Keep your Apify token in Make credentials or connections, never in shared workflow files.

## What to send for each tool

Full walkthrough, with input, output and field mapping: [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/make/youtube-transcript-for-ai/) and [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/make/url-to-markdown/). The other tools use the same setup: only the Actor name and the input change.

| Tool | Actor | Put your values in | Price |
| --- | --- | --- | --- |
| [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/make/youtube-transcript-for-ai/) | `youtube-transcript-ai` | `videos` | $0.002 per transcript |
| [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/make/url-to-markdown/) | `url-to-markdown` | `urls` | $0.001 per page |
| [company enrichment by domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) | `company-enrichment-by-domain` | `websites` | $0.005 per company |
| [Website screenshots in bulk](https://plainprobe.github.io/tools/website-screenshot/) | `website-screenshot-monitor` | `urls` | $0.002 per screenshot |
| [SEO and AI readiness audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) | `website-seo-ai-readiness-audit` | `urls` | $0.003 per page |
| [Every URL a site lists in its sitemaps, with dates](https://plainprobe.github.io/tools/sitemap-url-extractor/) | `sitemap-url-extractor` | `sites` | $0.0001 per URL |
| [Public e-mails, phones and social profiles of any website](https://plainprobe.github.io/tools/website-contact-finder/) | `website-contact-finder` | `websites` | $0.003 per website |

Ideas to schedule, with the fields to map: [one recipe per tool](https://plainprobe.github.io/integrations/#recipes).

## Questions about Make

**What if the run takes longer than Make waits?**

Keep the list short per scenario run, or turn Run synchronously off and use the Watch Actor Runs trigger in a second scenario to fetch the dataset when the run finishes.

**How do I avoid running the next modules on failed items?**

Each result becomes one bundle, and every module after it runs once per bundle. Put a filter right after Get Dataset Items that keeps only the bundles whose status equals ok.

## Other platforms

[n8n](https://plainprobe.github.io/integrations/n8n/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [All integrations](https://plainprobe.github.io/integrations/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/)
