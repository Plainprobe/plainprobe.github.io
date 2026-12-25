Source: https://plainprobe.github.io/skills/docs-site-to-markdown/

Updated 25 December 2026

# Docs Site to Markdown skill for AI agents

This skill saves a documentation site, a help center or a blog as a folder of Markdown files, one per page, that an agent can search offline. It shows the number of pages and the maximum cost first, and a refresh only pays for the pages that changed.

[Read the skill on GitHub](https://github.com/Plainprobe/plainprobe-skills/tree/main/plugins/web/skills/docs-site-to-markdown) [See the Actor on Apify](https://apify.com/plainprobe/url-to-markdown)

## Install

In your project folder, for Claude Code, Codex, Gemini CLI, Grok Build (formerly Cursor) and other agents that read [Agent Skills](https://agentskills.io):

```
npx skills add Plainprobe/plainprobe-skills --skill docs-site-to-markdown
```

You need: Node.js for the install command, Python 3.9 or later, and an Apify API token in `APIFY_TOKEN`. Create the token in the [Apify Console](https://console.apify.com/settings/integrations). To install both web skills and the MCP tool together, see [the plainprobe-web plugin for Claude Code](https://plainprobe.github.io/for-ai-agents/#coding-agents).

## What to ask

- Download the API section of these docs as Markdown files
- Build a knowledge base from our help center
- Refresh the docs folder we downloaded last month

Not for reading one or a few links (use [URL to Markdown](https://plainprobe.github.io/skills/url-to-markdown/)), a site without a sitemap, or a project that already publishes its docs as Markdown: the skill tells the agent to look for that free source first.

## A real run

On 23 December 2026 we saved five pages of the Apify API documentation: five files written. We then ran the same command again: zero written, five unchanged.

## What it costs

The skill is free. The two Actors it calls cost $0.0001 per link listed and $0.001 per page converted, so about $0.11 for 100 pages. Unchanged and failed pages are not charged for conversion. The first 5,000 links and 100 pages of each Apify account are free until 31 January 2027.

## Who made it, and what it sends

Plainprobe wrote the skill and sells the Actor behind it: [Sitemap URL Extractor](https://plainprobe.github.io/tools/sitemap-url-extractor/) ([on Apify](https://apify.com/plainprobe/sitemap-url-extractor)) and [URL to Markdown](https://plainprobe.github.io/tools/url-to-markdown/) ([on Apify](https://apify.com/plainprobe/url-to-markdown)). The skill is a text file you can read before installing, under the MIT license. It sends your links and search words to Apify with your own token, and nothing to any other service.

## Other skills

- [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/): Fetch transcripts of videos, playlists, channels or searches: text, SRT or VTT, RAG chunks.
- [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/): Find where something is said, with the quote and a link that opens at that second.
- [YouTube Channel Digest](https://plainprobe.github.io/skills/youtube-channel-digest/): Summarise what a channel or playlist published, with links to the second.
- [URL to Markdown](https://plainprobe.github.io/skills/url-to-markdown/): Read web pages, PDFs and Office files online as clean Markdown.
