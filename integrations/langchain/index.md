Source: https://plainprobe.github.io/integrations/langchain/

Updated 25 December 2026

# Plainprobe tools in LangChain and Python

Each Plainprobe tool is an Apify Actor, so a LangChain agent can call it through the official `langchain-apify` package (`ApifyActorsTool`), and any Python script can call it with `apify-client`. The examples below were run on 25 December 2026 with langchain-apify 1.0.0; the agent in section 3 needs your model key, so it was checked only up to the model call. Billing is per successful result; failed items are free.

## 1. One tool, one call

The tool name exposed to the model is `apify_actor_plainprobe_url-to-markdown`; the model passes the Actor input under `run_input`.

```
# pip install langchain-apify   (tested with langchain-apify 1.0.0, 25 December 2026)
# export APIFY_TOKEN=...          (Apify Console > Settings > API & Integrations)
import logging
from langchain_apify import ApifyActorsTool

logging.disable(logging.INFO)  # optional: hides the Actor run log that langchain-apify streams to the console

read_url = ApifyActorsTool("plainprobe/url-to-markdown", max_total_charge_usd=0.10)

print(read_url.name)  # apify_actor_plainprobe_url-to-markdown
result = read_url.invoke({"run_input": {"urls": ["https://example.com"]}})
print(result[:500])   # JSON list of items, wrapped in an untrusted-content marker
```

## 2. A YouTube transcript tool that keeps the context small

`ApifyActorsTool` returns every field. For a 25-minute video that was 104,141 characters, because timed segments and RAG chunks repeat the text. This tool returns the title, link and text only: 23,537 characters for the same video (measured on 25 December 2026).

```
# pip install langchain-apify   (tested with langchain-apify 1.0.0 and apify-client 3.6.1, 25 December 2026)
import os
from apify_client import ApifyClient
from langchain_core.tools import tool

apify = ApifyClient(os.environ["APIFY_TOKEN"])

@tool
def youtube_transcript(url: str) -> str:
    """Get the title and full transcript of one YouTube video from its URL."""
    run = apify.actor("plainprobe/youtube-transcript-ai").call(
        run_input={"videos": [url], "maxVideosPerSource": 1, "includeSegments": False, "includeChunks": False},
        max_total_charge_usd=0.05,
        logger=None,
    )
    video = next(apify.dataset(run.default_dataset_id).iterate_items(), None)
    if video is None:
        return "No result for this link."
    if video["status"] != "ok":
        return f"No transcript: {video['error']['message']}"
    return f"{video['title']}\n{video['url']}\n\n{video['text']}"

print(youtube_transcript.invoke({"url": "https://www.youtube.com/watch?v=jNQXAC9IVRw"}))
```

A private or removed video gives a one-line reason and is not charged.

## 3. Give an agent both tools

Put the function from section 2 in the same file.

```
# pip install langchain langchain-apify langchain-openai   (any chat model with tool calling works)
import logging
from langchain.agents import create_agent
from langchain_apify import ApifyActorsTool

logging.disable(logging.INFO)  # optional: keeps the agent's console readable (no streamed run log)

tools = [
    ApifyActorsTool("plainprobe/url-to-markdown", max_total_charge_usd=0.10),
    youtube_transcript,  # the function from section 2
]
agent = create_agent("openai:gpt-4o-mini", tools)
answer = agent.invoke({"messages": [("user", "Read https://www.python.org/about/ and list three facts.")]})
print(answer["messages"][-1].content)
```

Replace the model string with the provider you use. Each tool call starts one Actor run (a few seconds of start-up, then about 1 s per page).

## 4. Load a YouTube channel as LangChain documents

One `Document` per chunk, each with a link that opens the video at the right second.

```
# pip install langchain-apify   (tested with langchain-apify 1.0.0 and apify-client 3.6.1, 25 December 2026)
# export APIFY_TOKEN=...
from langchain_apify import ApifyWrapper
from langchain_core.documents import Document

def to_document(video):
    return Document(
        page_content=video.get("text") or "",
        metadata={"status": video["status"], "title": video.get("title"), "url": video["url"],
                  "chunks": video.get("chunks") or []},
    )

loader = ApifyWrapper().call_actor(
    actor_id="plainprobe/youtube-transcript-ai",
    run_input={"videos": ["https://www.youtube.com/@3blue1brown"], "maxVideosPerSource": 3, "includeSegments": False},
    dataset_mapping_function=to_document,
)
videos = [d for d in loader.load() if d.metadata["status"] == "ok"]

# One Document per chunk, each with a link that opens the video at the right second
docs = [
    Document(page_content=c["text"], metadata={"title": v.metadata["title"], "source": c["url"]})
    for v in videos for c in v.metadata["chunks"]
]
print(len(videos), "videos,", len(docs), "chunks")
print(docs[0].metadata, docs[0].page_content[:80])
```

On 25 December 2026 this printed `3 videos, 60 chunks`. A channel's latest videos change, so your numbers will differ.

## 5. Plain Python, no framework

```
# pip install apify-client   (tested with apify-client 3.6.1, 25 December 2026)
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("plainprobe/youtube-transcript-ai").call(
    run_input={"videos": ["https://www.youtube.com/watch?v=jNQXAC9IVRw"], "preferredLanguages": ["en"]},
    max_total_charge_usd=0.05,  # hard cap for this run
    logger=None,                # do not stream the run log to the console
)
for item in client.dataset(run.default_dataset_id).iterate_items():
    if item["status"] == "ok":
        print(item["title"], item["text"][:80])
    else:  # no captions or private video: returned free, with a reason
        print(item["status"], item["error"]["message"])
```

In apify-client 3.x, `call()` returns a Run object: use `run.default_dataset_id`, not `run["defaultDatasetId"]` as in 1.x examples.

## Tools you can plug in

| Tool | LangChain | Price |
| --- | --- | --- |
| [company enrichment by domain](https://plainprobe.github.io/tools/company-enrichment-by-domain/) | `ApifyActorsTool("plainprobe/company-enrichment-by-domain")` | $0.005 per company |
| [Website screenshots in bulk](https://plainprobe.github.io/tools/website-screenshot/) | `ApifyActorsTool("plainprobe/website-screenshot-monitor")` | $0.002 per screenshot |
| [SEO and AI readiness audit](https://plainprobe.github.io/tools/website-seo-ai-audit/) | `ApifyActorsTool("plainprobe/website-seo-ai-readiness-audit")` | $0.003 per page |
| [YouTube transcripts as clean text and RAG chunks](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) | `ApifyActorsTool("plainprobe/youtube-transcript-ai")` | $0.002 per transcript |
| [Public e-mails, phones and social profiles of any website](https://plainprobe.github.io/tools/website-contact-finder/) | `ApifyActorsTool("plainprobe/website-contact-finder")` | $0.003 per website |
| [Web pages, PDF, DOCX and PPTX as clean Markdown, first 100 free](https://plainprobe.github.io/tools/url-to-markdown/) | `ApifyActorsTool("plainprobe/url-to-markdown")` | $0.001 per page |

Input fields for each tool are on its page, under "Input to paste".

## Questions

**Do I need an Apify account?**

Yes, a free one: the tool runs on Apify and is billed to your Apify account per successful result. Set the token in the APIFY_TOKEN environment variable.

**How do I cap the cost of an agent that loops?**

Pass max_total_charge_usd to ApifyActorsTool (or to actor().call() in apify-client). The run stops charging at that amount.

**Is the tool output safe to put in a prompt?**

langchain-apify wraps the result in an untrusted-content marker by default (mark_output_untrusted=True), so the model treats page text as data. Keep it on.

**Does it work with CrewAI or LlamaIndex?**

Yes. CrewAI ships its own ApifyActorsTool in crewai-tools (pass actor_name="plainprobe/url-to-markdown"; it reads the token from APIFY_API_TOKEN, not APIFY_TOKEN), and LlamaIndex has an Apify reader in llama-index-readers-apify (tested example on the LlamaIndex integration page). The Actor names and inputs on this page are the same everywhere.

**Am I charged for failed pages or videos without captions?**

No. Items that fail (blocked page, timeout, no captions, private video) are returned with a status and are free.

Other platforms: [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/) · [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) · [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/) · [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/) · [All integrations](https://plainprobe.github.io/integrations/)
