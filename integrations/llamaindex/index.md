Source: https://plainprobe.github.io/integrations/llamaindex/

Updated 25 December 2026

# Web pages and PDFs into LlamaIndex as clean Markdown

The official LlamaIndex Apify reader can run [plainprobe/url-to-markdown](https://apify.com/plainprobe/url-to-markdown) to turn a list of URLs, HTML pages and PDFs alike, into Markdown Documents for a RAG index. Many URLs per run, heading-aware chunks, and you pay only for pages actually converted: first 100 pages free, then $1 per 1,000. The code below was run again on 25 December 2026 (llama-index-core 0.14.26, llama-index-readers-apify 0.7.0): 2 of 2 URLs converted in 12 s end to end, Actor start included.

## 1. One Document per page with ApifyActor

```
# pip install llama-index-core llama-index-readers-apify
import logging
import os
from llama_index.core import Document
from llama_index.readers.apify import ApifyActor

logging.disable(logging.INFO)  # the reader streams the Actor run log otherwise

reader = ApifyActor(os.environ["APIFY_TOKEN"])
docs = reader.load_data(
    actor_id="plainprobe/url-to-markdown",
    run_input={"urls": [
        "https://docs.apify.com/platform/actors",
        "https://arxiv.org/pdf/1706.03762",  # PDFs work too
    ]},
    dataset_mapping_function=lambda item: Document(
        text=item.get("markdown") or "",
        metadata={"url": item["url"], "title": item.get("title"),
                  "status": item["status"], "fetched_at": item.get("fetchedAt")},
    ),
)
docs = [d for d in docs if d.metadata["status"] == "ok"]  # failed pages are empty and free
```

Test result: 2 Documents, 3,707 characters for the Apify docs page and 40,853 for the 15-page "Attention Is All You Need" PDF.

## 2. Split by headings inside LlamaIndex

```
from llama_index.core.node_parser import MarkdownNodeParser

nodes = MarkdownNodeParser().get_nodes_from_documents(docs)
# then VectorStoreIndex(nodes) with the embedding model of your choice
```

Headings survive the conversion, so the parser cuts at real section boundaries: 34 nodes on the two test pages.

## 3. Or use the Actor's own chunks, with a cost cap

The reader maps one dataset item to one Document. For one Document per chunk, set `chunkTokens` and read the dataset with apify-client:

```
# pip install apify-client llama-index-core
import os
from apify_client import ApifyClient
from llama_index.core import Document

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("plainprobe/url-to-markdown").call(
    run_input={"urls": ["https://docs.apify.com/platform/actors"], "chunkTokens": 500},
    max_total_charge_usd=1,  # hard cost cap for this run
    logger=None,  # no streamed run log in your console
)
items = client.dataset(run.default_dataset_id).list_items().items
docs = [
    Document(text=chunk["text"],
             metadata={"url": item["url"], "headings": " > ".join(chunk["headings"] or [])})
    for item in items if item["status"] == "ok"
    for chunk in item["chunks"] or []
]
```

Test result: with the same two URLs, 41 chunk Documents (10 for the docs page, 31 for the PDF), each tagged with its heading path.

## 4. YouTube transcripts into the same index

[plainprobe/youtube-transcript-ai](https://apify.com/plainprobe/youtube-transcript-ai) returns each video's captions as plain text with title, channel and language, so talks and tutorials can sit next to web pages in one index:

```
# pip install apify-client llama-index-core
import os
from apify_client import ApifyClient
from llama_index.core import Document

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("plainprobe/youtube-transcript-ai").call(
    run_input={"videos": ["https://www.youtube.com/watch?v=jNQXAC9IVRw"], "preferredLanguages": ["en"]},
    max_total_charge_usd=0.05,  # hard cost cap for this run
    logger=None,  # no streamed run log in your console
)
items = client.dataset(run.default_dataset_id).list_items().items
docs = [
    Document(text=item["text"],
             metadata={"url": item["url"], "title": item["title"], "channel": item["channelName"],
                       "language": item["language"], "published": item["publishDate"]})
    for item in items if item["status"] == "ok"  # videos without captions are returned free
]
```

Test result (10 December 2026, run UFT0fY1lpbBBZUwVS): 1 Document, "Me at the zoo", English captions, 14 s end to end, Actor start included. Each item also carries timestamped `segments`, `chapters` and ready-made `chunks` (with a link to the exact second) if you want one Document per section:

```
# One Document per chunk instead, each with a link to the exact second
chunk_docs = [
    Document(text=chunk["text"],
             metadata={"url": chunk["url"], "title": item["title"], "chapter": chunk["chapter"],
                       "start_s": chunk["start"], "end_s": chunk["end"]})
    for item in items if item["status"] == "ok"
    for chunk in item["chunks"] or []
]
```

Test result on the same run: 2 chunk Documents (chapters "Intro" and "The cool thing"), the first linking to `&t=1s`. Price: first 100 transcripts free (launch offer, until 31 January 2027), then $2 per 1,000 videos; videos without captions, private or removed are never charged.

## 5. Index a whole site: sitemap, then Markdown

[plainprobe/sitemap-url-extractor](https://apify.com/plainprobe/sitemap-url-extractor) reads a site's sitemaps (robots.txt, indexes, gzip) and returns its page URLs, filtered by path or date. Pass them to url-to-markdown and you get a whole section of a site as Documents, without crawling links:

```
# pip install apify-client llama-index-core llama-index-embeddings-openai
import os
from apify_client import ApifyClient
from llama_index.core import Document, VectorStoreIndex

client = ApifyClient(os.environ["APIFY_TOKEN"])

# 1. List the site's pages from its sitemap, filtered by path
run = client.actor("plainprobe/sitemap-url-extractor").call(
    run_input={"sites": ["docs.apify.com"], "include": "/academy/scraping-with-ai", "maxUrlsPerSite": 5},
    max_total_charge_usd=0.05,
    logger=None,  # no streamed run log in your console
)
urls = [item["url"] for item in client.dataset(run.default_dataset_id).iterate_items()
        if item.get("url")]  # skip the per-site summary row

# 2. Convert every page to Markdown
run = client.actor("plainprobe/url-to-markdown").call(
    run_input={"urls": urls},
    max_total_charge_usd=0.10,
    logger=None,  # no streamed run log in your console
)
docs = [
    Document(text=item["markdown"],
             metadata={"url": item["url"], "title": item.get("title"), "content_hash": item.get("contentHash")})
    for item in client.dataset(run.default_dataset_id).iterate_items()
    if item["status"] == "ok"
]
index = VectorStoreIndex.from_documents(docs)  # default embeddings: OpenAI, needs OPENAI_API_KEY
```

Test result (11 December 2026, runs q3US4RKP4siIh8PI3 and xfbAsPKnxWqSeTu8e): 5 URLs from the sitemap, 5 Documents of 4,560 to 18,016 characters, 35 s end to end with both Actor starts, $0.0025 of compute for both runs. For a full site, raise `maxUrlsPerSite` or use `since` to take only pages changed after a date; keep the `content_hash` values and pass them in `knownHashes` next time so unchanged pages are free. Sitemap price: first 5,000 URLs free (launch offer, until 31 January 2027), then $0.10 per 1,000 URLs; sites without a sitemap are never charged.

## Useful options

- `contentMode`: main content only (default) or the full page.
- `targetSelector` and `removeSelectors`: keep or drop parts of a page by CSS selector.
- `renderJs`: render JavaScript-heavy pages in a browser.
- `knownHashes`: previous `contentHash` values; unchanged pages are free, so re-indexing a site costs only what changed.

All fields: [Actor page and README](https://apify.com/plainprobe/url-to-markdown).

## When not to use it

For one page read once, LlamaIndex's own web readers are enough. Pages behind a login are not supported.

## Questions

**Do I need an Apify account?**

Yes, a free one. The reader runs plainprobe/url-to-markdown (or youtube-transcript-ai) on Apify and bills your account per page converted. Pass your token to ApifyActor (here from the APIFY_TOKEN environment variable).

**What does it cost?**

The first 100 pages are free (launch offer, until 31 January 2027), then $1 per 1,000 pages converted. Failed, blocked or empty pages are never charged.

**Can it read PDFs?**

Yes. Give the PDF URL like any page: its text is converted to Markdown in the same run. Scanned PDFs without a text layer return little text.

**Built-in chunks or a LlamaIndex parser?**

Either. chunkTokens splits at headings, then paragraphs, and returns each chunk with its heading path, ready to become one Document. Or keep one Document per page and let MarkdownNodeParser split it inside LlamaIndex.

**How do I refresh an index without paying for unchanged pages?**

Keep each page's contentHash and pass the list in knownHashes on the next run. Unchanged pages come back with status unchanged and no body, and are free.

Other platforms: [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) · [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/) · [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/) · [All integrations](https://plainprobe.github.io/integrations/)
