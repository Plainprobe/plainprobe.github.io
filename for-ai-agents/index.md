Source: https://plainprobe.github.io/for-ai-agents/

Updated 25 December 2026

# Plainprobe for AI agents

Every Plainprobe tool runs on Apify and can be called by an AI agent through the Apify MCP server or the Apify REST API. Inputs are documented JSON, outputs are stable JSON with null for missing values, errors are typed and not charged, and each result includes its source and a timestamp.

## Tools

| Tool | Apify Actor | Price | MCP URL (this tool only) |
| --- | --- | --- | --- |
| [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) | `plainprobe/youtube-transcript-ai` | from $0.002 per transcript | `https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai` |
| [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/) | `plainprobe/url-to-markdown` | from $0.001 per page | `https://mcp.apify.com?tools=plainprobe/url-to-markdown` |
| [Company Enrichment by Domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) | `plainprobe/company-enrichment-by-domain` | from $0.005 per company | `https://mcp.apify.com?tools=plainprobe/company-enrichment-by-domain` |
| [Website Screenshot & Visual Change Monitor](https://plainprobe.github.io/tools/website-screenshot/) | `plainprobe/website-screenshot-monitor` | from $0.002 per screenshot | `https://mcp.apify.com?tools=plainprobe/website-screenshot-monitor` |
| [Website SEO & AI Readiness Audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) | `plainprobe/website-seo-ai-readiness-audit` | from $0.003 per page | `https://mcp.apify.com?tools=plainprobe/website-seo-ai-readiness-audit` |
| [Sitemap URL Extractor: All URLs, lastmod, hreflang](https://plainprobe.github.io/tools/sitemap-url-extractor/) | `plainprobe/sitemap-url-extractor` | from $0.0001 per URL | `https://mcp.apify.com?tools=plainprobe/sitemap-url-extractor` |
| [Website Contact & Email Finder: Emails, Phones, Socials](https://plainprobe.github.io/tools/website-contact-finder/) | `plainprobe/website-contact-finder` | from $0.003 per website | `https://mcp.apify.com?tools=plainprobe/website-contact-finder` |

Machine-readable: [/llms.txt](https://plainprobe.github.io/llms.txt) (every Actor with its Apify URL, run-sync URL, example input and price), [MCP server card](https://plainprobe.github.io/.well-known/mcp/server-card.json), [OpenAPI for the x402 service](https://plainprobe.github.io/openapi.json), [Atom feed of guides](https://plainprobe.github.io/guides/feed.xml).

## Connect through MCP

Plainprobe does not run its own MCP server: the tools are served by the official Apify MCP server at `https://mcp.apify.com`, which exposes each Actor as a tool with its input schema. The `tools` URL parameter selects which Actors load. The snippets below load two: YouTube transcripts and URL to Markdown. Tool definitions take space in the agent's context (about 48,000 characters for these two, 119,000 for all seven, measured on 25 December 2026), so add another Actor from the table above only when the agent needs it, separated by a comma. The server accepts OAuth sign-in or an Apify API token as a Bearer header (create a token in the [Apify Console](https://console.apify.com/settings/integrations)). The same server is listed in the official MCP registry as `io.github.Plainprobe/plainprobe-actors` and on [Glama](https://glama.ai/mcp/connectors/io.github.Plainprobe/plainprobe-actors).

### Claude (claude.ai and Claude Desktop)

Open Settings, Connectors, Add custom connector, name it Plainprobe and enter this URL as the remote MCP server URL, then sign in with Apify when prompted . For YouTube transcripts only, use `https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai`.

```
https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai,plainprobe/url-to-markdown
```

### Claude Desktop (JSON config, local server)

Requires Node.js 22 or later. Local stdio server from the Apify MCP server package, limited to the same two Actors.

```
{
  "mcpServers": {
    "plainprobe": {
      "command": "npx",
      "args": [
        "-y",
        "@apify/actors-mcp-server",
        "--tools",
        "plainprobe/youtube-transcript-ai,plainprobe/url-to-markdown"
      ],
      "env": {
        "APIFY_TOKEN": "YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### Grok Build, formerly Cursor (.cursor/mcp.json)

Remote server with a Bearer token. Without the headers block, the editor can use OAuth.

```
{
  "mcpServers": {
    "plainprobe": {
      "url": "https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai,plainprobe/url-to-markdown",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

### VS Code and GitHub Copilot (.vscode/mcp.json)

Remote HTTP server; VS Code asks you to sign in with Apify.

```
{
  "servers": {
    "plainprobe": {
      "type": "http",
      "url": "https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai,plainprobe/url-to-markdown"
    }
  }
}
```

The agent then sees each tool with its input schema and can call it; results are read from the run's dataset.

## Install in Claude Code, Gemini CLI or another coding agent

The public repository [Plainprobe/plainprobe-skills](https://github.com/Plainprobe/plainprobe-skills) holds two plugins. **plainprobe-youtube** has three skills: fetch transcripts, find the moment something is said, and write a digest of a channel's recent videos. **plainprobe-web** has two: turn links, PDF and Office files into Markdown, and save a documentation site as a folder. Each plugin also connects its MCP tool. See [what each skill does and costs](https://plainprobe.github.io/skills/).

### Claude Code (three YouTube skills and the MCP tool)

Type these two commands in Claude Code, then run `/mcp` and sign in with Apify.

```
/plugin marketplace add Plainprobe/plainprobe-skills
/plugin install plainprobe-youtube@plainprobe
```

### Claude Code, for web pages and PDFs (two more skills)

Optional, after the first command above. Adds the URL to Markdown tool.

```
/plugin install plainprobe-web@plainprobe
```

### Gemini CLI (three YouTube skills and the MCP tool)

Run this in a terminal, then type `/mcp auth youtube-transcript` in Gemini CLI to sign in with Apify.

```
gemini extensions install https://github.com/Plainprobe/plainprobe-skills
```

### Other agents (all five skills, no MCP tool)

The command lists them and asks which ones you want. Needs Node.js, and an Apify API token in the `APIFY_TOKEN` environment variable.

```
npx skills add Plainprobe/plainprobe-skills
```

You need an Apify account. The skills are free; the Actors they call are paid. YouTube: the first 100 transcripts are free until 31 January 2027, then $2 per 1,000 on the free Apify plan; videos without a transcript are not charged. Web pages: the first 100 are free until the same date, then $1 per 1,000; failed pages are not charged.

## Call the REST API

### curl: run YouTube Transcript for AI: RAG Chunks, Chapters, SRT and get the results

One synchronous call that returns the dataset items (`run-sync-get-dataset-items`). Replace `$APIFY_TOKEN` with your token. Every other Actor works the same way: change the Actor name and the input from its [tool page](https://plainprobe.github.io/tools/youtube-transcript-for-ai/).

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~youtube-transcript-ai/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"videos": ["https://www.youtube.com/watch?v=jNQXAC9IVRw", "https://youtu.be/T-D1OfcDW1M"], "preferredLanguages": ["en"]}'
```

For long batches, start an asynchronous run and read the dataset when it finishes.

## LangChain and CrewAI

### LangChain (ApifyActorsTool)

Wraps any Actor by ID as a LangChain tool, building its input schema from the Actor's build. The two `include` options keep the answer short: on a 25-minute video, 25,408 characters instead of 104,141. For a tool that returns the text only, see [LangChain and Python](https://plainprobe.github.io/integrations/langchain/).

```
# pip install langchain-apify
import os
from langchain_apify import ApifyActorsTool

os.environ["APIFY_TOKEN"] = "YOUR_APIFY_TOKEN"

tool = ApifyActorsTool("plainprobe/youtube-transcript-ai")
result = tool.invoke(input={"run_input": {'videos': ['https://www.youtube.com/watch?v=jNQXAC9IVRw', 'https://youtu.be/T-D1OfcDW1M'], 'preferredLanguages': ['en'], 'includeSegments': False, 'includeChunks': False}})
print(result)
```

### CrewAI (ApifyActorsTool)

The CrewAI tool uses the Apify integration of `langchain-apify` and reads the token from `APIFY_API_TOKEN`. In an agent, pass `tools=[tool]` and omit `run_input`. Lighter option with a cost cap per call, tested: [CrewAI tools for web pages, PDFs and YouTube transcripts](https://plainprobe.github.io/integrations/crewai/). OpenAI Agents SDK: [tested function tools and MCP connection](https://plainprobe.github.io/integrations/openai-agents/). TypeScript: [tested Vercel AI SDK tools](https://plainprobe.github.io/integrations/vercel-ai-sdk/). Pydantic AI: [tested tools](https://plainprobe.github.io/integrations/pydantic-ai/).

```
# pip install 'crewai[tools]' langchain-apify
# export APIFY_API_TOKEN='YOUR_APIFY_TOKEN'
from crewai_tools import ApifyActorsTool

tool = ApifyActorsTool(actor_name="plainprobe/youtube-transcript-ai")
results = tool.run(run_input={'videos': ['https://www.youtube.com/watch?v=jNQXAC9IVRw', 'https://youtu.be/T-D1OfcDW1M'], 'preferredLanguages': ['en'], 'includeSegments': False, 'includeChunks': False})
print(results)
```

## Can an agent run these Actors without an Apify account?

Yes, with [Apify agentic payments](https://docs.apify.com/agents/payments), which Apify marks as experimental. The agent buys a prepaid Apify token, then uses it like a normal API token, over HTTP or with the MCP server.

- How to pay: stablecoins through x402 (Base or Solana) or MPP, a Skyfire token, or a card issued in the US.
- Minimum: $1. The balance is a hard cap, expires after 14 days and is not refunded.
- What to spend it on: any Actor on this page, YouTube transcripts and URL to Markdown included, at the same price per result.

## Pay per call with x402, without an account

Five of our services, mostly company and domain checks, are also sold over HTTP with the [x402](https://www.x402.org/) protocol: the agent calls the endpoint, receives `402 Payment Required` with the price, pays in USDC on Base and gets the JSON answer. Only useful answers are settled; invalid input, not found and errors are free. Base URL: `https://plainprobe-x402.plainprobe.workers.dev`. OpenAPI 3.1 description: [/openapi.json](https://plainprobe.github.io/openapi.json) (also served at `/openapi.json` on the service itself).

| Endpoint | What it returns | Price |
| --- | --- | --- |
| `GET /v1/identity?domain=` | The legal entity behind a website, verified in official registries (FR, NO, FI, CZ), EU VIES or GLEIF | $0.01 per verified identity |
| `GET /v1/company?country=&id=` | Official register record (FR, NO, FI) or LEI lookup | $0.01 per record found |
| `GET /v1/vat?vat=` | EU VAT number valid or not (VIES) | $0.01 per definite answer |
| `GET /v1/domain?domain=` | DNS, e-mail security grade, registration, technologies | $0.01 per report |
| `GET /v1/status?urls=` | HTTP status and redirect chain for up to 10 URLs | $0.01 per call |

### See the price before paying

An unpaid request returns `402` with the payment requirements in the `PAYMENT-REQUIRED` response header. An x402 client library pays and retries automatically.

```
curl -i "https://plainprobe-x402.plainprobe.workers.dev/v1/identity?domain=supercell.com"
```

## What an agent can rely on

- Every field is always present; unknown values are `null`.
- Errors are items with a stable `error` code and a readable `message`; they are never charged.
- One bad input never stops a batch.
- Each result carries its source and an ISO 8601 UTC timestamp.
- Only publicly available data is returned. Website Contact & Email Finder can return published contact details, which may be personal data: you are responsible for how you use them.

## Machine-readable summary

[/llms.txt](https://plainprobe.github.io/llms.txt) lists the tools and pages; [/llms-full.txt](https://plainprobe.github.io/llms-full.txt) contains the full text of the site.
