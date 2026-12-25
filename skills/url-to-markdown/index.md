Source: https://plainprobe.github.io/skills/url-to-markdown/

Updated 25 December 2026

# URL to Markdown skill for AI agents

This skill lets a coding agent read web pages, PDFs, Word, PowerPoint and Excel files from their links as clean Markdown, without menus or cookie banners and with tables kept. It takes up to 1,000 links in one call and says why a page could not be read.

[Read the skill on GitHub](https://github.com/Plainprobe/plainprobe-skills/tree/main/plugins/web/skills/url-to-markdown) [See the Actor on Apify](https://apify.com/plainprobe/url-to-markdown)

## Install

In your project folder, for Claude Code, Codex, Gemini CLI, Grok Build (formerly Cursor) and other agents that read [Agent Skills](https://agentskills.io):

```
npx skills add Plainprobe/plainprobe-skills --skill url-to-markdown
```

You need: Node.js for the install command, `curl`, `jq`, and an Apify API token in `APIFY_TOKEN`. Create the token in the [Apify Console](https://console.apify.com/settings/integrations). To install both web skills and the MCP tool together, see [the plainprobe-web plugin for Claude Code](https://plainprobe.github.io/for-ai-agents/#coding-agents).

## What to ask

- Convert this online PDF to Markdown and keep the tables
- I have 60 article links, I need clean chunks for my vector store
- Which of these pricing pages changed since last week?

Not for one simple page that your agent already reads well for free, files on your disk, pages behind a login, or a web search.

## A real run

On 23 December 2026 we ran the skill's own command on three links. The About page of python.org came back as Markdown of about 1,055 tokens, the PDF of “Attention Is All You Need” as about 10,166 tokens, and a page that does not exist as `failed` with the code `NOT_FOUND`, not charged.

## What it costs

The skill is free. The Actor it calls costs $0.001 per page, and the first 100 pages of each Apify account are free until 31 January 2027. Failed, blocked, empty and unchanged pages are not charged.

## Who made it, and what it sends

Plainprobe wrote the skill and sells the Actor behind it: [URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) ([on Apify](https://apify.com/plainprobe/url-to-markdown)). The skill is a text file you can read before installing, under the MIT license. It sends your links and search words to Apify with your own token, and nothing to any other service.

## Other skills

- [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/): Fetch transcripts of videos, playlists, channels or searches: text, SRT or VTT, RAG chunks.
- [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/): Find where something is said, with the quote and a link that opens at that second.
- [YouTube Channel Digest](https://plainprobe.github.io/skills/youtube-channel-digest/): Summarise what a channel or playlist published, with links to the second.
- [Docs Site to Markdown](https://plainprobe.github.io/skills/docs-site-to-markdown/): Save a documentation site as a folder of Markdown files, then refresh only what changed.
