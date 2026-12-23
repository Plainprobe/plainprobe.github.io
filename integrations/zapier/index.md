Source: https://plainprobe.github.io/integrations/zapier/

Updated 23 December 2026

# Run Plainprobe tools in Zapier

Each Plainprobe tool is an Apify Actor. In Zapier, use the Apify app (action Run Actor, then the search Fetch dataset items) or Webhooks by Zapier. Replace ACTOR with the Actor name from the table below. Usage is billed per result by Apify; failed items are not charged.

## Setup

### Apify app

1. Add the **Apify** action **Run Actor**. Connect your Apify account: Zapier opens Apify, where you click **Allow Access**.
2. Choose the Actor `plainprobe/ACTOR` and paste the input JSON.
3. Add the search **Fetch dataset items** to pass the result fields to the next steps.
4. To react when a run finishes instead, start a Zap with the trigger **Finished Actor run**.

### Webhooks by Zapier

1. Add **Webhooks by Zapier**, event POST, URL `https://api.apify.com/v2/acts/plainprobe~ACTOR/run-sync-get-dataset-items`.
2. Header `Authorization: Bearer YOUR_APIFY_TOKEN`, payload type JSON with the tool input.
3. The response is the array of results.

Keep your Apify token in Zapier credentials or connections, never in shared workflow files.

## What to send for each tool

Full walkthrough, with input, output and field mapping: [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/zapier/youtube-transcript-for-ai/) and [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/zapier/url-to-markdown/). The other tools use the same setup: only the Actor name and the input change.

| Tool | Actor | Put your values in | Price |
| --- | --- | --- | --- |
| [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/integrations/zapier/youtube-transcript-for-ai/) | `youtube-transcript-ai` | `videos` | $0.002 per transcript |
| [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/integrations/zapier/url-to-markdown/) | `url-to-markdown` | `urls` | $0.001 per page |
| [company enrichment by domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) | `company-enrichment-by-domain` | `websites` | $0.005 per company |
| [Website screenshots in bulk](https://plainprobe.github.io/tools/website-screenshot/) | `website-screenshot-monitor` | `urls` | $0.002 per screenshot |
| [SEO and AI readiness audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) | `website-seo-ai-readiness-audit` | `urls` | $0.003 per page |
| [Every URL a site lists in its sitemaps, with dates](https://plainprobe.github.io/tools/sitemap-url-extractor/) | `sitemap-url-extractor` | `sites` | $0.0001 per URL |
| [Public e-mails, phones and social profiles of any website](https://plainprobe.github.io/tools/website-contact-finder/) | `website-contact-finder` | `websites` | $0.003 per website |

Ideas to schedule, with the fields to map: [one recipe per tool](https://plainprobe.github.io/integrations/#recipes).

## Questions about Zapier

**Can I use Zapier without the Apify app?**

Yes. Use Webhooks by Zapier, event POST, with the address, header and JSON body described above. The response is the list of results.

**How do I start a Zap when a long run finishes?**

Start a second Zap with the Apify trigger Finished Actor Run, then add Fetch dataset items to read its results.

## Other platforms

[n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [All integrations](https://plainprobe.github.io/integrations/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/)
