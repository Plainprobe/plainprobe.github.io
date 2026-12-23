Source: https://plainprobe.github.io/use-cases/pdf-to-markdown-in-python/

Updated 23 December 2026

# PDF URL to Markdown Text in Python, in One API Call

You need the text of PDFs for a prompt or a RAG index, from a server or a notebook, without installing poppler or PyMuPDF, and you want to know how many tokens it will cost before sending it to a model.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=pdf-to-markdown-in-python) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. `pip install apify-client`.
2. Send the PDF URL(s) with the code below; the same call also converts HTML pages and DOCX or PPTX links.
3. Read `markdown`: the text of every page, pages separated by `---`.
4. Check `tokenEstimate` against your model's context window, and `status` for files that could not be read.

```
from apify_client import ApifyClient
client = ApifyClient("YOUR_APIFY_TOKEN")
run = client.actor("plainprobe/url-to-markdown").call(
    run_input={"urls": ["https://arxiv.org/pdf/1810.04805"]},
    logger=None)  # no streamed run log in your console
doc = next(client.dataset(run.default_dataset_id).iterate_items())
print(doc["status"], doc["pageCount"], "pages,", doc["tokenEstimate"], "tokens")
open("bert.md", "w", encoding="utf-8").write(doc["markdown"])
```

The exact input used for the example below:

```
{
  "urls": [
    "https://arxiv.org/pdf/1810.04805"
  ]
}
```

## Real result

Run `ZDYRY7Mj71ZBjchhC` on 2026-12-23: status SUCCEEDED, 1 item(s), 2.3 s of run time. Output shortened for reading (long text cut with “…”).

The 16-page paper came back as 9,670 words (about 16,260 tokens) in 0.4 s, pages separated by `---`. `publishedAt` comes from the file's metadata.

Table 1 of the paper, copied from the `markdown` field of this run:

```
| System | MNLI-(m/mm) | QQP | QNLI | SST-2 | CoLA | STS-B | MRPC | RTE | Average |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
|  | 392k | 363k | 108k | 67k | 8.5k | 5.7k | 3.5k | 2.5k | - |
| Pre-OpenAI SOTA | 80.6/80.1 | 66.1 | 82.3 | 93.2 | 35.0 | 81.0 | 86.0 | 61.7 | 74.0 |
| BiLSTM+ELMo+Attn | 76.4/76.1 | 64.8 | 79.8 | 90.4 | 36.0 | 73.3 | 84.9 | 56.8 | 71.0 |
| OpenAI GPT | 82.1/81.4 | 70.3 | 87.4 | 91.3 | 45.4 | 80.0 | 82.3 | 56.0 | 75.1 |
| BERTBASE | 84.6/83.4 | 71.2 | 90.5 | 93.5 | 52.1 | 85.8 | 88.9 | 66.4 | 79.6 |
| BERTLARGE | 86.7/85.9 | 72.1 | 92.7 | 94.9 | 60.5 | 86.5 | 89.3 | 70.1 | 82.1 |
```

```
[
  {
    "url": "https://arxiv.org/pdf/1810.04805",
    "status": "ok",
    "contentType": "application/pdf",
    "title": "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding",
    "publishedAt": "2019-05-28T00:07:51.000Z",
    "pageCount": 16,
    "wordCount": 9670,
    "tokenEstimate": 16260,
    "extraction": "pdf",
    "tookMs": 441,
    "markdown": "BERT: Pre-training of Deep Bidirectional Transformers for Language Understanding Jacob Devlin Ming-Wei Chang Kenton Lee Kristina Toutanova Google AI Language {jacobdevlin,mingweichang,kentonl,kristout}@google.com Abstract We introduce a new language representation model called BERT, which stands for Bidirectional Encoder Representations from Transformers. Unlike recent language representation mode…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=pdf-to-markdown-in-python)

## Frequently asked questions

**Are headings and tables rebuilt?**

Tables yes, when their columns line up; headings no. On 23 December 2026, all 8 numbered tables of the BERT paper above came back as Markdown pipe tables. On the harder 26-page LoRA paper (arXiv 2106.09685) most did, but in one of them 6 of 14 rows stayed squeezed into a single cell. An unclear table stays as lines of text, so check the tables you rely on. If you need Markdown headings from a PDF, a local library such as pymupdf4llm does layout analysis.

**What about scanned PDFs?**

Pages without a text layer are read with OCR (English, first 10 pages) and the row says `extraction: "ocr"`. For longer scans or other languages, run a dedicated OCR first.

**What does it cost?**

$0.001 per URL converted with content, whatever the number of PDF pages; the first 100 are free (launch offer until 31 January 2027). Failed, blocked and empty URLs are free.

**Is there a free way?**

Yes: pypdf or pymupdf run locally. Use the Actor when the files are URLs, when you mix PDFs with web pages and DOCX, or when you do not want binary dependencies on your server.

## Related guides and tools

- [Turn Documentation Pages into Markdown for an LLM or RAG](https://plainprobe.github.io/use-cases/documentation-pages-to-markdown-for-llms/)
- [Convert a Web Page to Markdown for ChatGPT or Claude](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-chatgpt/)
- [How to Convert PDF to Markdown for LLMs and RAG (2026 Guide)](https://plainprobe.github.io/guides/pdf-to-markdown-for-llm/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
