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

## Step-by-step pages per tool

| Tool | Actor | Price |
| --- | --- | --- |
| [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/make/youtube-transcript-for-ai/) | `plainprobe/youtube-transcript-ai` | $0.002 per transcript |
| [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/make/url-to-markdown/) | `plainprobe/url-to-markdown` | $0.001 per page |
| [company enrichment by domain](https://plainprobe.github.io/integrations/make/company-enrichment-by-domain/) | `plainprobe/company-enrichment-by-domain` | $0.005 per company |
| [Website screenshots in bulk](https://plainprobe.github.io/integrations/make/website-screenshot/) | `plainprobe/website-screenshot-monitor` | $0.002 per screenshot |
| [SEO and AI readiness audit](https://plainprobe.github.io/integrations/make/website-seo-ai-audit/) | `plainprobe/website-seo-ai-readiness-audit` | $0.003 per page |
| [Every URL a site lists in its sitemaps, with dates](https://plainprobe.github.io/integrations/make/sitemap-url-extractor/) | `plainprobe/sitemap-url-extractor` | $0.0001 per URL |
| [Public e-mails, phones and social profiles of any website](https://plainprobe.github.io/integrations/make/website-contact-finder/) | `plainprobe/website-contact-finder` | $0.003 per website |

## Other platforms

[n8n](https://plainprobe.github.io/integrations/n8n/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [All integrations](https://plainprobe.github.io/integrations/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/)
