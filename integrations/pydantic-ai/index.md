Source: https://plainprobe.github.io/integrations/pydantic-ai/

Updated 25 December 2026

# Give Pydantic AI agents web pages, PDFs and YouTube transcripts

Two Pydantic AI tools that call [plainprobe/url-to-markdown](https://apify.com/plainprobe/url-to-markdown) and [plainprobe/youtube-transcript-ai](https://apify.com/plainprobe/youtube-transcript-ai) on Apify: the agent passes a URL and gets clean Markdown or a transcript back, with a hard cost cap per call. The code below was run on 11 December 2026 through the Pydantic AI agent loop (pydantic-ai 2.80.0, apify-client 3.6.0, Python 3.13): a 15-page PDF read in 26.3 s (run 2ZAE6iXNTYctTPznY, $0.003 of compute), a YouTube transcript in 5.6 s (run knHVnLWb5qtlEotFk) and an unreachable host returned a readable error in 3.4 s (run O1RXf38LF78oNwfvZ), Actor start included. Both tools ran again on 25 December 2026 with pydantic-ai-slim 2.84.0 and apify-client 3.6.1.

## 1. The tools

```
# pip install pydantic-ai apify-client   (tested with pydantic-ai 2.80.0, apify-client 3.6.0, 11 December 2026)
import os
from apify_client import ApifyClient
from pydantic_ai import Agent

client = ApifyClient(os.environ["APIFY_TOKEN"])
agent = Agent(
    # no model here: it is chosen at run time, so the tools also load without any LLM key
    instructions="Answer from primary sources: read the page, PDF or video before you write.",
)

@agent.tool_plain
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

@agent.tool_plain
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

Pydantic AI builds each tool's JSON schema from the type hints and the `Args:` docstring; the model sees `{"url": {"type": "string", "description": "Absolute http(s) URL of the page or document."}}` (checked in the test). Each tool returns a string; the Markdown is cut at 20,000 characters to protect the context window.

## 2. Run the agent

```
result = agent.run_sync(
    "Summarise the key idea of https://arxiv.org/pdf/1706.03762 in 5 bullet points.",
    model="openai:gpt-5.1",  # needs OPENAI_API_KEY; "anthropic:...", "google-gla:...", "ollama:..." work the same
)
print(result.output)
```

The final answer depends on your model. Switch provider with the model string, for example `"anthropic:claude-sonnet-4-5"` or `"google-gla:gemini-2.5-flash"`.

## 3. Test the tools without a model key

```
# Run the tools through the real agent loop without an LLM key: a scripted model
from pydantic_ai.models.function import FunctionModel
from pydantic_ai.messages import ModelResponse, TextPart, ToolCallPart, ToolReturnPart

def scripted(messages, info):
    done = [p for m in messages for p in m.parts if isinstance(p, ToolReturnPart)]
    if not done:
        return ModelResponse(parts=[ToolCallPart("read_url", {"url": "https://arxiv.org/pdf/1706.03762"})])
    return ModelResponse(parts=[TextPart(done[0].content[:300])])

print(agent.run_sync("test", model=FunctionModel(scripted)).output)
```

This is how the page was tested: `FunctionModel` plays the model, so the tool call, argument validation, the real Actor run and the tool result all go through Pydantic AI exactly as in production, with no LLM cost. Handy in CI.

## Many URLs at once

An agent calls tools one URL at a time. To load a whole list or a whole site first, run url-to-markdown once with all URLs (and [sitemap-url-extractor](https://apify.com/plainprobe/sitemap-url-extractor) to list a site's pages): see the tested batch code on the [LlamaIndex page](https://plainprobe.github.io/integrations/llamaindex/), which works the same without LlamaIndex.

## When not to use it

Pages behind a login are not supported. For a single page on a site that never blocks you, a plain HTTP fetch is cheaper.

## Questions

**Do I need an Apify account?**

Yes, a free one. Each tool call runs a Plainprobe Actor on Apify and bills your account per result. The token is read from the APIFY_TOKEN environment variable; the model provider key is separate.

**What does it cost?**

url-to-markdown: first 100 pages free (launch offer, until 31 January 2027), then $1 per 1,000 pages. youtube-transcript-ai: first 100 videos free, then $2 per 1,000. Failed pages and videos without captions are never charged, and max_total_charge_usd caps every call.

**Why tool_plain and not tool?**

These tools need no RunContext. If you keep the Apify client in your agent dependencies (deps_type), use @agent.tool and read it from ctx.deps instead of a module-level client.

**Can I use the Apify MCP server instead?**

Yes: Pydantic AI connects to MCP servers over Streamable HTTP. Point it at https://mcp.apify.com/?tools=plainprobe/url-to-markdown,plainprobe/youtube-transcript-ai with an Authorization: Bearer header holding your Apify token (see For AI agents). The tools on this page add a cost cap per call and shorter output.

**Why logger=None?**

By default apify-client streams the Actor log to your console. logger=None keeps your output clean; remove it while debugging.

Other platforms: [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) · [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/) · [All integrations](https://plainprobe.github.io/integrations/)
