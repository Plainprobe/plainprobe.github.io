Source: https://plainprobe.github.io/skills/youtube-channel-digest/

Updated 25 December 2026

# YouTube Channel Digest skill for AI agents

This skill has a coding agent read what a YouTube channel or playlist published in a period, then write a digest: three to five points per video, each linked to the second where it is said. It remembers the videos already covered, so the next digest only pays for new ones.

[Read the skill on GitHub](https://github.com/Plainprobe/plainprobe-skills/tree/main/skills/youtube-channel-digest) [See the Actor on Apify](https://apify.com/plainprobe/youtube-transcript-ai)

## Install

In your project folder, for Claude Code, Codex, Gemini CLI, Grok Build (formerly Cursor) and other agents that read [Agent Skills](https://agentskills.io):

```
npx skills add Plainprobe/plainprobe-skills --skill youtube-channel-digest
```

You need: Node.js for the install command, `curl`, `jq`, and an Apify API token in `APIFY_TOKEN`. Create the token in the [Apify Console](https://console.apify.com/settings/integrations). To install the YouTube skills and the MCP tool together, see [the Claude Code plugin and the Gemini CLI extension](https://plainprobe.github.io/for-ai-agents/#coding-agents).

## What to ask

- What did @3blue1brown publish this month? Summarise it for me
- I missed two weeks of this channel, help me catch up
- Write a newsletter section on the latest uploads of these three channels

Not for a raw transcript (use [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/)), one precise quote (use [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/)), or view and subscriber counts.

## How it avoids paying twice

Each digest has a name, sent as `stateKey`. Videos returned under that name are skipped next time and not charged. The skill does not run by itself: schedule it with your agent, and ask for a period slightly longer than the interval so that no video falls between two runs.

## What it costs

The skill is free. The Actor it calls costs $0.002 per transcript on the free Apify plan, and the first 100 transcripts of each Apify account are free until 31 January 2027. Videos without captions, private or blocked are not charged. The agent announces the maximum before it runs.

## Who made it, and what it sends

Plainprobe wrote the skill and sells the Actor behind it: [YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) ([on Apify](https://apify.com/plainprobe/youtube-transcript-ai)). The skill is a text file you can read before installing, under the MIT license. It sends your links and search words to Apify with your own token, and nothing to any other service.

## Other skills

- [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/): Fetch transcripts of videos, playlists, channels or searches: text, SRT or VTT, RAG chunks.
- [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/): Find where something is said, with the quote and a link that opens at that second.
- [URL to Markdown](https://plainprobe.github.io/skills/url-to-markdown/): Read web pages, PDFs and Office files online as clean Markdown.
- [Docs Site to Markdown](https://plainprobe.github.io/skills/docs-site-to-markdown/): Save a documentation site as a folder of Markdown files, then refresh only what changed.
