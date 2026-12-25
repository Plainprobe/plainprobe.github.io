Source: https://plainprobe.github.io/integrations/openai-agents/

Updated 25 December 2026

# Give OpenAI Agents SDK agents web pages, PDFs and YouTube transcripts

Two `@function_tool` tools for the OpenAI Agents SDK that call [plainprobe/url-to-markdown](https://apify.com/plainprobe/url-to-markdown) and [plainprobe/youtube-transcript-ai](https://apify.com/plainprobe/youtube-transcript-ai) on Apify: the agent passes a URL and gets clean Markdown or a transcript back, with a hard cost cap per call. The code below was run on 11 December 2026 (openai-agents 0.27.0, apify-client 3.6.0): a 15-page PDF read in 8.9 s (run GcalyQPlYxSr51NJW) and a YouTube transcript in 10.9 s (run SsBK93QeiBvefBXpj), Actor start included, under $0.001 of compute each. Both tools ran again on 25 December 2026 with openai-agents 0.30.0 and apify-client 3.6.1.

## 1. The tools

```
# pip install openai-agents apify-client
import os
from apify_client import ApifyClient
from agents import function_tool

client = ApifyClient(os.environ["APIFY_TOKEN"])

@function_tool
def read_url(url: str) -> str:
    """Fetch one web page, PDF, DOCX or PPTX URL and return its main content as clean Markdown.

    Args:
        url: Absolute http(s) URL of the page or document.
    """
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

@function_tool
def youtube_transcript(video_url: str) -> str:
    """Return the captions of one public YouTube video as plain text, with title and channel.

    Args:
        video_url: YouTube video URL or 11-character video ID.
    """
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

The SDK builds each tool's JSON schema from the type hints and the `Args:` docstring, so the model sees a described `url` or `video_url` parameter. Each tool returns a string; the Markdown is cut at 20,000 characters to protect the context window.

## 2. Give them to an agent

```
import asyncio
from agents import Agent, Runner

researcher = Agent(
    name="Researcher",
    instructions="Answer from primary sources: read the page, PDF or video before you write.",
    tools=[read_url, youtube_transcript],
)
result = asyncio.run(Runner.run(
    researcher,
    "Summarise the key idea of https://arxiv.org/pdf/1706.03762 in 5 bullet points.",
))
print(result.final_output)  # uses OPENAI_API_KEY (or any model provider the SDK supports)
```

The tools were tested by invoking them through the SDK (`on_invoke_tool`, the same path the Runner uses) and by loading them into an `Agent`; the final answer depends on your model provider.

## Or load them through MCP

No wrapper code: the SDK connects to the Apify MCP server and gets both Actors as tools. Tested on 11 December 2026: the server listed `plainprobe--url-to-markdown` and `plainprobe--youtube-transcript-ai` (plus run and dataset helpers) in 0.6 s. Without a cost cap per call, prefer the function tools above for unattended agents.

```
# pip install openai-agents   (no Apify client needed: the tools come from the Apify MCP server)
import asyncio, os
from agents import Agent, Runner
from agents.mcp import MCPServerStreamableHttp

async def main():
    async with MCPServerStreamableHttp(
        name="apify",
        params={
            "url": "https://mcp.apify.com/?tools=plainprobe/url-to-markdown,plainprobe/youtube-transcript-ai",
            "headers": {"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
        },
        client_session_timeout_seconds=300,  # an Actor run takes 5-15 s
    ) as apify:
        agent = Agent(name="Researcher", instructions="Read the source before answering.", mcp_servers=[apify])
        result = await Runner.run(agent, "What does https://arxiv.org/pdf/1706.03762 propose? 5 bullet points.")
        print(result.final_output)

asyncio.run(main())
```

## Many URLs at once

An agent calls tools one URL at a time. To load a whole list or a whole site first, run url-to-markdown once with all URLs (and [sitemap-url-extractor](https://apify.com/plainprobe/sitemap-url-extractor) to list a site's pages): see the tested batch code on the [LlamaIndex page](https://plainprobe.github.io/integrations/llamaindex/), which works the same without LlamaIndex.

## When not to use it

Pages behind a login are not supported. For a single page on a site that never blocks you, a plain HTTP fetch is cheaper.

## Questions

**Do I need an Apify account?**

Yes, a free one. Each tool call runs a Plainprobe Actor on Apify and bills your account per result. The token is read from the APIFY_TOKEN environment variable; the LLM key is separate.

**What does it cost?**

url-to-markdown: first 100 pages free (launch offer, until 31 January 2027), then $1 per 1,000 pages. youtube-transcript-ai: first 100 videos free, then $2 per 1,000. Failed pages and videos without captions are never charged, and max_total_charge_usd caps every call.

**Why not the SDK's hosted WebSearchTool?**

Web search returns snippets from search results. These tools read one exact URL in full, including PDFs, DOCX, PPTX and YouTube captions, and return the text itself, so the agent can quote and cite the source.

**Can I use the Apify MCP server instead?**

Yes, see the MCP section above: MCPServerStreamableHttp pointed at https://mcp.apify.com/?tools=plainprobe/url-to-markdown,plainprobe/youtube-transcript-ai with an Authorization: Bearer header holding your Apify token. The function tools add a cost cap per call and return shorter text.

Other platforms: [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) · [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/) · [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/) · [All integrations](https://plainprobe.github.io/integrations/)
