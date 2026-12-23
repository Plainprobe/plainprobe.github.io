Source: https://plainprobe.github.io/integrations/

Updated 23 December 2026

# n8n and Make templates

Every Plainprobe tool is an Apify Actor, so any automation tool that can send an HTTP request can run it and get the results back in one call: POST https://api.apify.com/v2/acts/plainprobe~ACTOR/run-sync-get-dataset-items with your Apify token. Below: ready-to-import n8n workflows and the Make setup.

Setup by platform: [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex (RAG)](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/) · [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) · [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/). Comparing with a paid tool? See [alternatives](https://plainprobe.github.io/alternatives/).

## n8n: import a ready workflow

1. Download the workflow of the tool you need.
2. In n8n, open a new workflow, then **… menu > Import from File** (or paste the JSON into the canvas).
3. Create a **Header Auth** credential: name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`, and select it in the HTTP Request node.
4. Edit the JSON body with your own input, click **Test workflow**. Each result becomes one n8n item, ready for Google Sheets, Airtable, Notion, Slack or an AI node.
5. Replace the manual trigger with a **Schedule Trigger** to run it daily.

| Tool | Template |
| --- | --- |
| [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/youtube-transcript-for-ai.json) |
| [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/url-to-markdown.json) |
| [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/company-enrichment-by-domain.json) |
| [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-screenshot.json) |
| [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-seo-ai-audit.json) |
| [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/sitemap-url-extractor.json) |
| [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/) | [n8n workflow (JSON)](https://plainprobe.github.io/templates/n8n/website-contact-finder.json) |

The token never goes into the workflow file: it stays in your n8n credentials. You can also use the Apify node for n8n (Run an Actor, then Get dataset items) with the Actor ID `plainprobe/ACTOR`.

## Make: two modules

1. Add the **Apify** app, module **Run an Actor**, connect your Apify account, choose the Actor (for example `plainprobe/youtube-transcript-ai`), paste the input JSON shown on the tool page and turn on **Run synchronously**.
2. Add **Apify > Get Dataset Items** with the dataset ID from the first module (`defaultDatasetId`).
3. Map the fields into Google Sheets, Airtable, HubSpot or an OpenAI module. Schedule the scenario as you like.

Without the Apify app: one **HTTP > Make a request** module, method POST, URL `https://api.apify.com/v2/acts/plainprobe~ACTOR/run-sync-get-dataset-items`, header `Authorization: Bearer YOUR_APIFY_TOKEN`, body type JSON, **Parse response** on, then an **Iterator** on the returned array.

## One scheduled recipe per tool

These work the same way in n8n, Make and Zapier.

### YouTube transcripts as clean text and RAG chunks

Every day, take the videos you saved to a list, fetch their transcripts, ask an AI step for a summary and key points from the text field, and save title, channel and summary to Notion.

Fields to map: `title` (context for the prompt, or page title in Notion), `channelName` (who is speaking: useful in the prompt), `text` (text sent to the AI step), `chunks` (pieces with start time and link, for a vector store or for quotes), `language` (tell the model the source language). Filter: status equals ok. [Input and output example](https://plainprobe.github.io/tools/youtube-transcript-for-ai/).

### Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free

Every morning, read the new links of a Google Sheet (articles, documentation pages, PDF reports), convert them to Markdown in one run, send each text to an AI step for a five-line summary, and save the title, the source URL and the summary as a new Notion page.

Fields to map: `title` (page title), `markdown` (page content, or the text sent to the AI step), `url` (URL property: source), `wordCount` (number property: words), `tokenEstimate` (check that the text fits your model before sending it). Filter: status equals ok. [Input and output example](https://plainprobe.github.io/tools/url-to-markdown/).

### company enrichment by domain

Every night, take the companies created in HubSpot that day, enrich each one from its website domain, and write back the legal name, company number, VAT validity and registry status; companies whose verification is name_only or none go to a review list.

Fields to map: . Filter: status equals ok. [Input and output example](https://plainprobe.github.io/tools/company-enrichment-by-domain/).

### Website screenshots in bulk

Every weekday at 08:00, capture your 10 most important pages (home, pricing, signup) in monitor mode, keep only results whose monitor field reports a change, and post the page title, URL and image link to a Slack channel.

Fields to map: `url` (page link in the message), `imageUrl` (image link (or file to upload to Google Drive)), `title` (message title), `status` (filter: keep only ok), `monitor` (changed-pixel percentage when monitoring). Filter: status equals ok. [Input and output example](https://plainprobe.github.io/tools/website-screenshot/).

### SEO and AI readiness audit

Every Monday at 07:00, audit your own site and two competitors, append one row per site to a Google Sheet so scores can be compared week by week, and send the topFixes of your own site to Slack.

Fields to map: `inputUrl` (column A: site), `status` (column B: audit status), `pagesAudited` (column C: pages audited), `scores` (columns D+: one score per column), `topFixes` (column with the first fixes to make). Filter: status equals ok. [Input and output example](https://plainprobe.github.io/tools/website-seo-ai-audit/).

### Every URL a site lists in its sitemaps, with dates

Every day at 09:00, read the sitemaps of the sites you follow, keep only the results whose change field marks a new URL, append them to a Google Sheet and post a short list to Slack.

Fields to map: `url` (column A: URL), `lastmod` (column B: last modified), `site` (column C: site), `change` (filter: new or removed URLs), `sitemap` (column D: source sitemap). Filter: type equals url. [Input and output example](https://plainprobe.github.io/tools/sitemap-url-extractor/).

### Public e-mails, phones and social profiles of any website

Every evening, take the company websites added that day to a Google Sheet, find their public contact details, and create or update one HubSpot company per domain with name, e-mail and phone.

Fields to map: `domain` (company domain), `companyName` (company name), `primaryEmail` (contact e-mail), `phones` (phone number (first item)), `socials` (LinkedIn or other profile URLs). Filter: primaryEmail is not empty. [Input and output example](https://plainprobe.github.io/tools/website-contact-finder/).

## Code and AI agents

LangChain agents and Python scripts: [tested ApifyActorsTool and apify-client examples](https://plainprobe.github.io/integrations/langchain/). LlamaIndex RAG pipelines: [web pages, PDFs, whole sites via sitemap and YouTube transcripts as Documents](https://plainprobe.github.io/integrations/llamaindex/). CrewAI agents: [tested tools for web pages, PDFs and YouTube transcripts](https://plainprobe.github.io/integrations/crewai/). OpenAI Agents SDK: [tested function tools for the same two Actors](https://plainprobe.github.io/integrations/openai-agents/). TypeScript and Next.js: [tested Vercel AI SDK tools](https://plainprobe.github.io/integrations/vercel-ai-sdk/). Pydantic AI: [tested tools, with a no-key test through FunctionModel](https://plainprobe.github.io/integrations/pydantic-ai/). Same endpoint from any language, or through the Apify MCP server for Claude, Cursor and other MCP clients: see [For AI agents](https://plainprobe.github.io/for-ai-agents/).
