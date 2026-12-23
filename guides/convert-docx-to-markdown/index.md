Source: https://plainprobe.github.io/guides/convert-docx-to-markdown/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Convert Word (DOCX) and PowerPoint to Markdown

[Try URL to Markdown on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=site)

To convert a Word document to Markdown, run pandoc input.docx -t gfm -o output.md --extract-media=media: headings, lists, emphasis, simple tables and images come through as GitHub-flavoured Markdown. Merged table cells, text boxes and tracked changes need checking by hand. For many DOCX and PPTX files, or to feed documents to an AI model, a bulk converter that returns Markdown plus tables as JSON and ready-made chunks saves the scripting.

## 1. One file with pandoc

```
pandoc input.docx -t gfm -o output.md --extract-media=media
```

`-t gfm` gives GitHub-flavoured Markdown with pipe tables; `--extract-media` saves the embedded images and links them. Check the result once: Word styles that are not real headings (bold text at a larger size) come out as plain paragraphs.

## 2. What breaks

- **Merged or nested table cells**: no Markdown equivalent; the table may be flattened or kept as HTML.
- **Text boxes, headers and footers**: often dropped or moved.
- **Tracked changes and comments**: accept or reject them before converting.
- **Headings made by hand**: use real heading styles in the source if you control it.

## 3. Preparing the result for AI

Keep the heading hierarchy, split the Markdown into chunks along headings, and store the file name and conversion date with each chunk (worked example with a real run: [Word .docx to Markdown for RAG](https://plainprobe.github.io/use-cases/word-docx-to-markdown-for-rag/)). Tables are easier for a model to use as JSON rows than as long pipe tables. See also [PDF to Markdown for LLMs](https://plainprobe.github.io/guides/pdf-to-markdown-for-llm/) and [HTML to Markdown](https://plainprobe.github.io/guides/convert-html-to-markdown/).

## 4. Many files

[Plainprobe URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) takes up to 1,000 public URLs per run, detects DOCX, PPTX and PDF files by their content and returns each as Markdown with its title, word count, token estimate and page count, plus optional chunks for RAG (`chunkTokens`); the first 100 pages are free (launch offer until 31 January 2027), then $0.001 per page with content; failed, blocked and empty pages are free. Web pages go through the same call, so a mixed list of links needs no sorting.

## Limits to keep in mind

- Password-protected files cannot be converted.
- Charts and SmartArt are images or drawings, not text.
- Convert only documents you are allowed to process.

## Official references

- [Pandoc user's guide](https://pandoc.org/MANUAL.html): input and output formats, with every option.

## Frequently asked questions

**How do I convert a Word document to Markdown?**

With pandoc: pandoc input.docx -t gfm -o output.md --extract-media=media converts headings, lists, bold text, tables and images to GitHub-flavoured Markdown. For many files, run it in a loop or use a bulk converter.

**Do tables survive the conversion?**

Simple tables do. Merged cells and nested tables have no Markdown equivalent; a converter that also returns tables as JSON keeps them usable.

**Why convert Word files to Markdown for AI?**

Markdown keeps the structure (headings, lists, tables) in few tokens, so chunking and retrieval work better than with plain text or raw XML.

**What about PowerPoint files?**

A PPTX converts slide by slide: titles become headings and text boxes become paragraphs or lists. Speaker notes and images need explicit handling.

## Related tool

- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing with paid tools? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
