Source: https://plainprobe.github.io/use-cases/web-page-to-markdown-for-rag/

Updated 23 December 2026

# Convert a Web Page to Markdown for RAG (Main Content Only)

Raw HTML is mostly navigation, scripts and boilerplate. Embedding it wastes tokens and pollutes retrieval; you want the article itself, as Markdown, in chunks that know which section they come from.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=web-page-to-markdown-for-rag) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Put the page URLs in **URLs**.
2. Keep **Content mode** on `main` to drop nav, header, footer and aside blocks.
3. Set **Chunk size for RAG (tokens)** (`chunkTokens`), for example 500: the Markdown is split at headings, then paragraphs, never inside a code block.
4. Embed each chunk's `text` with its `headings` and the page `url` as metadata.

The exact input used for the example below:

```
{
  "urls": [
    "https://en.wikipedia.org/wiki/Retrieval-augmented_generation"
  ],
  "contentMode": "main",
  "chunkTokens": 500
}
```

## Real result

Run `PKR5DqNsDRx1WYmYS` on 2026-12-11: status SUCCEEDED, 1 item(s), 1.9 s of run time. Output shortened for reading (long text cut with “…”).

The article came back as 2,992 words of Markdown (about 8,331 tokens) in 19 chunks of at most about 500 tokens, each with its heading path; links kept as absolute URLs.

```
[
  {
    "url": "https://en.wikipedia.org/wiki/Retrieval-augmented_generation",
    "status": "ok",
    "title": "Retrieval-augmented generation - Wikipedia",
    "wordCount": 2992,
    "tokenEstimate": 8331,
    "extraction": "main",
    "markdown": "# Retrieval-augmented generation - Wikipedia\n\n**Retrieval-augmented generation** (**RAG**) is a technique that enables [large language models](https://en.wikipedia.org/wiki/Large_language_model) (LLMs) to retrieve and incorporate new information from external data sources.[\\[1\\]](https://en.wikipedia.org/wiki/Retrieval-augmented_generation#cite_note-IBM-2023-1)[\\[2\\]](https://en.wikipedia.org/wiki…",
    "chunks": [
      {
        "index": 0,
        "headings": [
          "Retrieval-augmented generation - Wikipedia"
        ],
        "text": "# Retrieval-augmented generation - Wikipedia\n\n**Retrieval-augmented generation** (**RAG**) is a technique that enables [large language models](https://en.wikipedia.org/wiki/Large_language_model) (LLMs) to retrieve and incorporate new information from external data sources.[\\[1\\]](https://en.wikipedia.org/wiki/Retrieval-augmented_generation#cite_note-IBM-2023-1)[\\[2\\]](https://en.wikipedia.org/wiki…",
        "tokenEstimate": 324
      },
      {
        "index": 1,
        "headings": [
          "Retrieval-augmented generation - Wikipedia"
        ],
        "text": "RAG improves LLMs by incorporating [information retrieval](https://en.wikipedia.org/wiki/Information_retrieval) before generating responses.[\\[4\\]](https://en.wikipedia.org/wiki/Retrieval-augmented_generation#cite_note-BUZBP-4) Unlike LLMs that solely rely on their static training data, RAG pulls relevant text from databases, uploaded documents, or web sources.[\\[1\\]](https://en.wikipedia.org/wiki…",
        "tokenEstimate": 471
      },
      "… 17 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=web-page-to-markdown-for-rag)

## Frequently asked questions

**Does it run JavaScript?**

Yes, when needed: with **JavaScript rendering** on `auto`, a page is opened in a browser only when the plain HTML has too little text.

**Why keep links?**

Links are context for the model and let answers cite sources; turn off **Keep links** if you prefer plain text.

**Can it crawl a whole site?**

It converts the URLs you give. To list every page of a site first, use the sitemap extractor and pass its URLs.

**What does it cost?**

$0.001 per page converted with content; the first 100 are free (launch offer until 31 January 2027). Failed, blocked and empty pages are free.

## Related guides and tools

- [Turn Documentation Pages into Markdown for an LLM or RAG](https://plainprobe.github.io/use-cases/documentation-pages-to-markdown-for-llms/)
- [YouTube Transcript Chunks for LangChain or LlamaIndex RAG](https://plainprobe.github.io/use-cases/youtube-transcript-chunks-for-langchain-rag/)
- [Convert a Sitemap.xml to CSV (All URLs with lastmod)](https://plainprobe.github.io/use-cases/sitemap-xml-to-csv/)
- [How to Convert HTML and Web Pages to Markdown (for LLMs too)](https://plainprobe.github.io/guides/convert-html-to-markdown/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
