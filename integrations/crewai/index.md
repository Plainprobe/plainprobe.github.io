Source: https://plainprobe.github.io/integrations/crewai/

Updated 25 December 2026

# Give CrewAI agents web pages, PDFs and YouTube transcripts

Two small CrewAI tools that call [plainprobe/url-to-markdown](https://apify.com/plainprobe/url-to-markdown) and [plainprobe/youtube-transcript-ai](https://apify.com/plainprobe/youtube-transcript-ai) on Apify: the agent passes a URL and gets clean Markdown or a transcript back, with a hard cost cap per call. The code below was run on 11 December 2026 (crewai 1.15.51, apify-client 3.6.0): a 15-page PDF read in 10.5 s (run QdpbO27QbYuqXM2jE) and a YouTube transcript in 11.2 s (run 5zMJ8TlJcRs6eZa9R), Actor start included, under $0.001 of compute each. Both tools ran again on 25 December 2026 with crewai 1.15.54 and apify-client 3.6.1.

## 1. The tools

```
# pip install crewai apify-client
import os
from apify_client import ApifyClient
from crewai.tools import tool

client = ApifyClient(os.environ["APIFY_TOKEN"])

@tool("Read web page or PDF as Markdown")
def read_url(url: str) -> str:
    """Fetch one web page, PDF, DOCX or PPTX URL and return its main content as clean Markdown."""
    run = client.actor("plainprobe/url-to-markdown").call(
        run_input={"urls": [url]},
        logger=None,  # keep the run log out of your console
        max_total_charge_usd=0.05,  # hard cost cap per call
    )
    item = next(client.dataset(run.default_dataset_id).iterate_items(), None)
    if not item or item["status"] != "ok":  # failed pages are not charged
        error = (item or {}).get("error") or {}
        return f"Could not read {url}: {error.get('message', 'no result')}"
    return f"# {item.get('title') or item['url']}\nSource: {item['url']}\n\n{item['markdown'][:20000]}"

@tool("Get YouTube transcript")
def youtube_transcript(video_url: str) -> str:
    """Return the captions of one public YouTube video as plain text, with title and channel."""
    run = client.actor("plainprobe/youtube-transcript-ai").call(
        run_input={"videos": [video_url], "preferredLanguages": ["en"]},
        logger=None,
        max_total_charge_usd=0.05,
    )
    item = next(client.dataset(run.default_dataset_id).iterate_items(), None)
    if not item or item["status"] != "ok":  # videos without captions are not charged
        error = (item or {}).get("error") or {}
        return f"No transcript for {video_url}: {error.get('message', 'no result')}"
    return f"{item['title']} ({item['channelName']}, {item['language']})\n\n{item['text']}"
```

Each tool returns a plain string, which is what CrewAI passes back to the LLM. The Markdown is cut at 20,000 characters to protect the context window; raise or lower it to suit your model.

## 2. Give them to an agent

```
from crewai import Agent, Crew, Task

researcher = Agent(
    role="Research analyst",
    goal="Answer questions from primary sources: web pages, PDFs and talks",
    backstory="You read the source before you write.",
    tools=[read_url, youtube_transcript],
)
task = Task(
    description="Summarise the key idea of https://arxiv.org/pdf/1706.03762 in 5 bullet points.",
    expected_output="5 bullet points with the source URL",
    agent=researcher,
)
print(Crew(agents=[researcher], tasks=[task]).kickoff())  # uses your LLM key (OpenAI by default)
```

The tools were tested by calling them directly (`read_url.run(url=...)`) and by loading them into an `Agent`; the crew run itself depends on your LLM provider.

## Many URLs at once

An agent calls tools one URL at a time. To load a whole list or a whole site before the crew starts, run url-to-markdown once with all URLs (and [sitemap-url-extractor](https://apify.com/plainprobe/sitemap-url-extractor) to list a site's pages): see the tested batch code on the [LlamaIndex page](https://plainprobe.github.io/integrations/llamaindex/), which works the same without LlamaIndex.

## When not to use it

Pages behind a login are not supported. For a single page on a site that never blocks you, a plain HTTP fetch is cheaper.

## Questions

**Do I need an Apify account?**

Yes, a free one. Each tool call runs a Plainprobe Actor on Apify and bills your account per result. The token is read from the APIFY_TOKEN environment variable.

**What does it cost?**

url-to-markdown: first 100 pages free (launch offer, until 31 January 2027), then $1 per 1,000 pages. youtube-transcript-ai: first 100 videos free, then $2 per 1,000. Failed pages and videos without captions are never charged, and max_total_charge_usd caps every call.

**Why not CrewAI's ScrapeWebsiteTool?**

It fetches raw HTML from your own machine. These tools return clean Markdown, read PDFs, DOCX and PPTX as well as web pages, retry through a proxy, and keep the agent's context small.

**Can I use the Apify MCP server instead?**

Yes. CrewAI agents can load MCP tools; point them at https://mcp.apify.com/?tools=plainprobe/url-to-markdown,plainprobe/youtube-transcript-ai with your Apify token. See the For AI agents page.

Other platforms: [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/) · [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) · [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/) · [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/) · [All integrations](https://plainprobe.github.io/integrations/)
