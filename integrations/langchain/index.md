Source: https://plainprobe.github.io/integrations/langchain/

Updated 11 December 2026

# Plainprobe tools in LangChain and Python

Each Plainprobe tool is an Apify Actor, so a LangChain agent can call it through the official `langchain-apify` package (`ApifyActorsTool`), and any Python script can call it with `apify-client`. The examples below were run on 10 December 2026 and returned results (runs ch5mDdXldVSL0PQ5P and 9UAx0m9EjDKeIhPnB). Billing is per successful result; failed items are free.

## 1. One tool, one call

The tool name exposed to the model is `apify_actor_plainprobe_url-to-markdown`; the model passes the Actor input under `run_input`.

```
# pip install langchain-apify   (tested with langchain-apify 0.3.0, 10 December 2026)
# export APIFY_TOKEN=...          (Apify Console > Settings > API & Integrations)
import logging
from langchain_apify import ApifyActorsTool

logging.disable(logging.INFO)  # optional: hides the Actor run log that langchain-apify streams to the console

read_url = ApifyActorsTool("plainprobe/url-to-markdown", max_total_charge_usd=0.10)
transcript = ApifyActorsTool("plainprobe/youtube-transcript-ai", max_total_charge_usd=0.10)

print(read_url.name)  # apify_actor_plainprobe_url-to-markdown
result = read_url.invoke({"run_input": {"urls": ["https://example.com"]}})
print(result[:500])   # JSON list of items, wrapped in an untrusted-content marker
```

## 2. Give an agent a "read this URL" and a "get this transcript" tool

```
# pip install langchain langchain-apify langchain-openai   (any chat model with tool calling works)
import logging
from langchain.agents import create_agent
from langchain_apify import ApifyActorsTool

logging.disable(logging.INFO)  # optional: keeps the agent's console readable (no streamed run log)

tools = [
    ApifyActorsTool("plainprobe/url-to-markdown", max_total_charge_usd=0.10),
    ApifyActorsTool("plainprobe/youtube-transcript-ai", max_total_charge_usd=0.10),
]
agent = create_agent("openai:gpt-4o-mini", tools)
answer = agent.invoke({"messages": [("user", "Read https://www.python.org/about/ and list three facts.")]})
print(answer["messages"][-1].content)
```

Replace the model string with the provider you use. Each tool call starts one Actor run (a few seconds of start-up, then about 1 s per page).

## 3. Plain Python, no framework

```
# pip install apify-client   (tested with apify-client 3.6.0, 10 December 2026)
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
