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

## Step-by-step pages per tool

| Tool | Actor | Price |
| --- | --- | --- |
| [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/n8n/youtube-transcript-for-ai/) | `plainprobe/youtube-transcript-ai` | $0.002 per transcript |
| [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/n8n/url-to-markdown/) | `plainprobe/url-to-markdown` | $0.001 per page |
| [company enrichment by domain](https://plainprobe.github.io/integrations/n8n/company-enrichment-by-domain/) | `plainprobe/company-enrichment-by-domain` | $0.005 per company |
| [Website screenshots in bulk](https://plainprobe.github.io/integrations/n8n/website-screenshot/) | `plainprobe/website-screenshot-monitor` | $0.002 per screenshot |
| [SEO and AI readiness audit](https://plainprobe.github.io/integrations/n8n/website-seo-ai-audit/) | `plainprobe/website-seo-ai-readiness-audit` | $0.003 per page |
| [Every URL a site lists in its sitemaps, with dates](https://plainprobe.github.io/integrations/n8n/sitemap-url-extractor/) | `plainprobe/sitemap-url-extractor` | $0.0001 per URL |
| [Public e-mails, phones and social profiles of any website](https://plainprobe.github.io/integrations/n8n/website-contact-finder/) | `plainprobe/website-contact-finder` | $0.003 per website |

## Other platforms

[Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [All integrations](https://plainprobe.github.io/integrations/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/)
