Source: https://plainprobe.github.io/integrations/n8n/

Updated 23 December 2026

# Run Plainprobe tools in n8n

Each Plainprobe tool is an Apify Actor. In n8n you can call it with the built-in HTTP Request node in a single request that returns the results, or with the Apify community node. Replace ACTOR with the Actor name from the table below. Usage is billed per result by Apify; failed items are not charged.

## Setup

### Built-in HTTP Request node (no install)

1. Create a credential of type Header Auth: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN` (Apify Console, Settings, API & Integrations).
2. Add an **HTTP Request** node: method POST, URL `https://api.apify.com/v2/acts/plainprobe~ACTOR/run-sync-get-dataset-items`, authentication Generic credential type, Header Auth, body JSON with the tool input.
3. Set the node timeout to 300 seconds. Each result becomes one n8n item.
4. Use a **Schedule Trigger** to run it automatically.

### Apify community node

1. Install the Apify node (self-hosted: Settings, Community Nodes; n8n Cloud: enable verified community nodes).
2. Create an **Apify API** credential (API key) or, on n8n Cloud, **Apify OAuth2 API**.
3. Use the operation **Run an Actor and get dataset**, or **Run an Actor** followed by **Get dataset items**, with the Actor `plainprobe/ACTOR`.
4. The trigger **On new Apify event** can start a workflow when a run finishes.

Keep your Apify token in n8n credentials or connections, never in shared workflow files.

## What to send for each tool

Full walkthrough, with input, output and field mapping: [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/n8n/youtube-transcript-for-ai/) and [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/n8n/url-to-markdown/). The other tools use the same setup: only the Actor name and the input change.

| Tool | Actor | Put your values in | Price | Template |
| --- | --- | --- | --- | --- |
| [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/n8n/youtube-transcript-for-ai/) | `youtube-transcript-ai` | `videos` | $0.002 per transcript | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/youtube-transcript-for-ai.json) |
| [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/n8n/url-to-markdown/) | `url-to-markdown` | `urls` | $0.001 per page | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/url-to-markdown.json) |
| [company enrichment by domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) | `company-enrichment-by-domain` | `websites` | $0.005 per company | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/company-enrichment-by-domain.json) |
| [Website screenshots in bulk](https://plainprobe.github.io/tools/website-screenshot/) | `website-screenshot-monitor` | `urls` | $0.002 per screenshot | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-screenshot.json) |
| [SEO and AI readiness audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) | `website-seo-ai-readiness-audit` | `urls` | $0.003 per page | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-seo-ai-audit.json) |
| [Every URL a site lists in its sitemaps, with dates](https://plainprobe.github.io/tools/sitemap-url-extractor/) | `sitemap-url-extractor` | `sites` | $0.0001 per URL | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/sitemap-url-extractor.json) |
| [Public e-mails, phones and social profiles of any website](https://plainprobe.github.io/tools/website-contact-finder/) | `website-contact-finder` | `websites` | $0.003 per website | [Workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-contact-finder.json) |

Ideas to schedule, with the fields to map: [one recipe per tool](https://plainprobe.github.io/integrations/#recipes).

## Questions about n8n

**Do I need the Apify community node in n8n?**

No. The templates use n8n's built-in HTTP Request node. The Apify node (Run an Actor and get dataset) works too if you have installed it.

**How do I process a long list in n8n?**

Put all the values in the input list of one request rather than looping over single items. A synchronous request is cut after 5 minutes: for longer jobs, use the Apify node to run the Actor, then get the dataset items when it finishes.

## Other platforms

[Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [All integrations](https://plainprobe.github.io/integrations/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/)
