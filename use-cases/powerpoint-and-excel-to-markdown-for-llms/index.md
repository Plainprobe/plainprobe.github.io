Source: https://plainprobe.github.io/use-cases/powerpoint-and-excel-to-markdown-for-llms/

Updated 23 December 2026

# Convert PowerPoint and Excel Files to Markdown for an LLM

Decks and spreadsheets hold the numbers your assistant needs, but a model cannot read a .pptx or .xlsx file directly, and exporting them by hand to text loses the tables and the chart values.

[Try it now on Apify](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=powerpoint-and-excel-to-markdown-for-llms) URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG · $0.001 per one page with readable content · failed items are free

## How to do it, step by step

1. Put the file URLs (pptx, xlsx, docx, ods, odt or PDF, mixed with web pages if you like) in **Page URLs**.
2. Each slide becomes a `## Slide N` section; charts come back as their data table, with speaker notes and links kept.
3. Each sheet becomes a `## Sheet` section with a pipe table; dates are ISO 8601 and percentages keep their sign.
4. Check `status` and `tokenEstimate`, then send `markdown` to your model or your chunker.

The exact input used for the example below:

```
{
  "urls": [
    "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/bar-chart.pptx",
    "https://raw.githubusercontent.com/frictionlessdata/datasets/main/files/excel/sample-2-sheets.xlsx"
  ]
}
```

## Real result

Run `Wwp71jkJy7s29s0d0` on 2026-12-14: status SUCCEEDED, 2 item(s), 18.8 s of run time. Output shortened for reading (long text cut with “…”).

The deck came back as one slide with its bar chart rebuilt as a 25-word table (96 ms); the workbook as 2 sheets, each a Markdown table (46 tokens). Both files were served as `application/octet-stream`: the format is detected from the file itself, not from the server's header.

```
[
  {
    "url": "https://raw.githubusercontent.com/apache/poi/trunk/test-data/slideshow/bar-chart.pptx",
    "status": "ok",
    "title": "My Pie Chart",
    "pageCount": 1,
    "wordCount": 25,
    "tokenEstimate": 43,
    "extraction": "pptx",
    "tookMs": 96,
    "markdown": "# My Pie Chart\n\n## Slide 1: My Bar Chart\n\n**Chart** (bar chart)\n\n| Category | Sales |\n| --- | --- |\n| 1st Qtr | 8.2 |\n| 2nd Qtr | 3.2 |\n| 3rd Qtr | 1.4 |\n| 4th Qtr | 1.2 |"
  },
  {
    "url": "https://raw.githubusercontent.com/frictionlessdata/datasets/main/files/excel/sample-2-sheets.xlsx",
    "status": "ok",
    "title": null,
    "pageCount": 2,
    "wordCount": 20,
    "tokenEstimate": 46,
    "extraction": "xlsx",
    "tookMs": 141,
    "markdown": "## Sheet1\n\n| header1 | header2 | header3 |\n| --- | --- | --- |\n| a | b | c |\n| d | e | f |\n\n## Sheet2\n\n| header4 | header5 | header6 |\n| --- | --- | --- |\n| g | h | i |\n| j | k | l |"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/url-to-markdown?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=powerpoint-and-excel-to-markdown-for-llms)

## Frequently asked questions

**Which formats are read?**

PowerPoint .pptx, Excel .xlsx, Word .docx, OpenDocument .odt and .ods, PDF, CSV, RSS/Atom feeds and HTML pages. Old binary .ppt, .xls and .doc files are not supported: save them in the newer format first.

**Are images or slide pictures described?**

No. Text, tables, chart data, SmartArt text and notes are extracted; images are not captioned.

**What does it cost?**

$0.001 per URL converted with content; the first 100 are free (launch offer until 31 January 2027). Failed, blocked and empty URLs are free.

**Is there a free way?**

Yes: python-pptx and openpyxl run locally if you have the files. Use the Actor when the files are URLs, when you mix them with web pages and PDFs, or from an AI agent through the Apify MCP server.

## Related guides and tools

- [PDF URL to Markdown Text in Python, in One API Call](https://plainprobe.github.io/use-cases/pdf-to-markdown-in-python/)
- [Turn Documentation Pages into Markdown for an LLM or RAG](https://plainprobe.github.io/use-cases/documentation-pages-to-markdown-for-llms/)
- [How to Convert Word (DOCX) and PowerPoint to Markdown](https://plainprobe.github.io/guides/convert-docx-to-markdown/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG: features, benchmark and prices](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing options? [LlamaParse alternative](https://plainprobe.github.io/alternatives/llamaparse-alternative/), [Firecrawl alternative](https://plainprobe.github.io/alternatives/firecrawl-alternative/).
