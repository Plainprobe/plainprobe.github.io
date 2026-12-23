Source: https://plainprobe.github.io/use-cases/word-docx-to-markdown-for-rag/

Updated 23 December 2026

# Convert Word .docx Files to Markdown for RAG

Your knowledge base lives in Word documents shared as links. Copy-paste loses the headings and tables, and plain-text extraction flattens lists, so retrieval returns chunks without context.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=word-docx-to-markdown-for-rag) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Put the .docx or .odt URLs in **Page URLs**, or call it from Python with the code below (direct download links; mix them with web pages or PDFs if you like).
2. Set **Chunk size for RAG (tokens)** (tokens per chunk) to get `chunks` ready to embed, each with its heading path.
3. Headings become `#` levels, numbered and bulleted lists stay lists, tables become Markdown tables and hyperlinks stay `[text](url)`.
4. Send `chunks` to your embedding model, or `markdown` to your LLM as context.

```
from apify_client import ApifyClient
client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("plainprobe/url-to-markdown").call(
    run_input={"urls": ["https://calibre-ebook.com/downloads/demos/demo.docx"],
               "chunkTokens": 400},
    logger=None)
for doc in client.dataset(run.default_dataset_id).iterate_items():
    print(doc["status"], doc["wordCount"], len(doc["chunks"] or []))
    for chunk in doc["chunks"] or []:
        print(" > ".join(chunk["headings"]), chunk["tokenEstimate"])
```

The exact input used for the example below:

```
{
  "urls": [
    "https://calibre-ebook.com/downloads/demos/demo.docx"
  ],
  "chunkTokens": 400
}
```

## Real result

Run `U2gTftC1ENkC1m69Q` on 2026-12-14: status SUCCEEDED, 1 item(s), 19.6 s of run time. Output shortened for reading (long text cut with “…”).

The Word demo file came back in 108 ms as 1,555 words (about 2,482 tokens), split into 18 chunks of at most 400 tokens, each with its heading path.

```
[
  {
    "url": "https://calibre-ebook.com/downloads/demos/demo.docx",
    "status": "ok",
    "title": "DOCX Demo",
    "extraction": "docx",
    "wordCount": 1555,
    "tokenEstimate": 2482,
    "tookMs": 108,
    "markdown": "# Demonstration of DOCX support in calibre\n\nThis document demonstrates the ability of the calibre DOCX Input plugin to convert the various typographic features in a Microsoft Word (2007 and newer) document. Convert this document to a modern ebook format, such as AZW3 for Kindles or EPUB for other eb…",
    "chunks": [
      {
        "index": 0,
        "headings": [
          "Demonstration of DOCX support in calibre"
        ],
        "text": "# Demonstration of DOCX support in calibre\n\nThis document demonstrates the ability of the calibre DOCX Input plugin to convert the various typographic features in a Microsoft Word (2007 and newer) document. Convert this document to a modern ebook format, such as AZW3 for Kindles or EPUB for other eb…",
        "tokenEstimate": 176
      },
      {
        "index": 1,
        "headings": [
          "Demonstration of DOCX support in calibre",
          "Text Formatting"
        ],
        "text": "## Text Formatting",
        "tokenEstimate": 5
      },
      "… 16 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=word-docx-to-markdown-for-rag)

## Frequently asked questions

**Which Word formats are read?**

Word .docx and OpenDocument .odt. The old binary .doc format is not supported: save it as .docx first.

**Are images, comments and tracked changes kept?**

Images are not captioned and comments are skipped. Tracked changes are read as the document currently shows them.

**What does it cost?**

$0.001 per URL converted with content; the first 100 are free (launch offer until 31 January 2027). Failed, blocked and empty URLs are free.

**Is there a free way?**

Yes: pandoc or mammoth convert local files. Use the Actor when the files are URLs, when they are mixed with web pages and PDFs, when you want chunks with heading paths, or from an AI agent through the Apify MCP server.

## Related guides and tools

- [Convert PowerPoint and Excel Files to Markdown for an LLM](https://plainprobe.github.io/use-cases/powerpoint-and-excel-to-markdown-for-llms/)
- [Batch Convert URLs, PDFs and Office Files to Markdown](https://plainprobe.github.io/use-cases/batch-convert-urls-to-markdown/)
- [How to Convert Word (DOCX) and PowerPoint to Markdown](https://plainprobe.github.io/guides/convert-docx-to-markdown/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
