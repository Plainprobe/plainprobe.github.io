Source: https://plainprobe.github.io/skills/youtube-quote-finder/

Updated 25 December 2026

# YouTube Quote Finder skill for AI agents

This skill lets a coding agent answer “where does she say that?”. It searches the captions of a video, a playlist, a channel or the top results of a YouTube search, then replies with the quote and a link that opens the video at that second.

[Read the skill on GitHub](https://github.com/Plainprobe/plainprobe-skills/tree/main/skills/youtube-quote-finder) [See the Actor on Apify](https://apify.com/plainprobe/youtube-transcript-ai)

## Install

In your project folder, for Claude Code, Codex, Gemini CLI, Grok Build (formerly Cursor) and other agents that read [Agent Skills](https://agentskills.io):

```
npx skills add Plainprobe/plainprobe-skills --skill youtube-quote-finder
```

You need: Node.js, `jq`, the Apify CLI (`npm install -g apify-cli`), and an Apify API token (`apify login` or `APIFY_TOKEN`). Create the token in the [Apify Console](https://console.apify.com/settings/integrations). To install the YouTube skills and the MCP tool together, see [the Claude Code plugin and the Gemini CLI extension](https://plainprobe.github.io/for-ai-agents/#coding-agents).

## What to ask

- In which part of this three-hour lecture does he explain how merges are chosen?
- Check the last 10 videos of this channel and quote every time they mention gradient descent
- Tell me if this channel talked about our product this week

Not for making subtitles or getting a full transcript (use [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/)), or naming who is speaking: captions do not say it.

## Why a plain word search misses quotes

Automatic captions write what they hear. In Andrej Karpathy's lecture on tokenizers, searching “byte pair encoding” finds nothing, because the captions say “bite pair”. The skill makes the agent send several spellings in one run: the exact phrase, its shortest distinctive part, sound-alikes and the abbreviation. If nothing matches, it reads the passages before saying that the subject is absent.

## What it costs

The skill is free. The Actor it calls costs $0.002 per transcript on the free Apify plan, and the first 100 transcripts of each Apify account are free until 31 January 2027. Videos without captions, private or blocked are not charged. Up to 20 search terms per run cost nothing extra.

## Who made it, and what it sends

Plainprobe wrote the skill and sells the Actor behind it: [YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) ([on Apify](https://apify.com/plainprobe/youtube-transcript-ai)). The skill is a text file you can read before installing, under the MIT license. It sends your links and search words to Apify with your own token, and nothing to any other service.

## Other skills

- [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/): Fetch transcripts of videos, playlists, channels or searches: text, SRT or VTT, RAG chunks.
- [YouTube Channel Digest](https://plainprobe.github.io/skills/youtube-channel-digest/): Summarise what a channel or playlist published, with links to the second.
- [URL to Markdown](https://plainprobe.github.io/skills/url-to-markdown/): Read web pages, PDFs and Office files online as clean Markdown.
- [Docs Site to Markdown](https://plainprobe.github.io/skills/docs-site-to-markdown/): Save a documentation site as a folder of Markdown files, then refresh only what changed.
