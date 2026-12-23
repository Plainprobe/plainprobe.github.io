Source: https://plainprobe.github.io/use-cases/web-page-to-markdown-for-chatgpt/

Updated 23 December 2026

# Convert a Web Page to Markdown for ChatGPT or Claude

Copying a web page into an LLM brings menus, cookie banners and footers with it. You want only the main text, as Markdown, and an idea of how many tokens it will cost.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=web-page-to-markdown-for-chatgpt) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Paste the page URL into **URLs**.
2. Keep **Content mode** on `main` to drop navigation, header and footer.
3. Turn off **Keep links** if you only need the text for a prompt.
4. Copy `markdown` into your prompt; check `tokenEstimate` against the context window of your model.

The exact input used for the example below:

```
{
  "urls": [
    "https://docs.n8n.io/workflows/"
  ],
  "contentMode": "main",
  "includeLinks": false
}
```

## Real result

Run `EUeeszzL6HSVG1OsU` on 2026-12-06: status SUCCEEDED, 1 item(s), 5.2 s of run time. Output shortened for reading (long text cut with “…”).

- **Understand workflows | Build | n8n Docs**: 221 words, about 399 tokens, final URL `https://docs.n8n.io/build/understand-workflows`, browser rendering: no

The requested address redirected to another page; `finalUrl` shows where the text really came from.

```
[
  {
    "url": "https://docs.n8n.io/workflows/",
    "finalUrl": "https://docs.n8n.io/build/understand-workflows",
    "status": "ok",
    "title": "Understand workflows | Build | n8n Docs",
    "language": "en",
    "wordCount": 221,
    "tokenEstimate": 399,
    "extraction": "main",
    "markdown": "# Understand workflows | Build | n8n Docs\n\nFor the complete documentation index, see llms.txt. Markdown versions of documentation pages are available by appending `.md` to page URLs.\n\nSkip to content\n\nn8n Docs\n\n⌘Ctrlk\n\nForumChangelog\n\n-   Get started\n-   Deploy\n-   Build\n-   Nodes\n-   Connect\n-   Ad…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=web-page-to-markdown-for-chatgpt)

## Frequently asked questions

**Does it work on pages that need JavaScript?**

Yes. With **JavaScript rendering** on `auto`, a page is opened in a browser only when the plain HTML has too little text.

**How is the token count estimated?**

It is an estimate from the text length, good for sizing a prompt; the exact count depends on the model's tokenizer.

**Can it read pages behind a login?**

No. Only public pages are fetched, without an account.

## Related guides and tools

- [Turn Documentation Pages into Markdown for an LLM or RAG](https://plainprobe.github.io/use-cases/documentation-pages-to-markdown-for-llms/)
- [Convert a Web Page to Markdown for RAG (Main Content Only)](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-rag/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
