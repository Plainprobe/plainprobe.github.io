Source: https://plainprobe.github.io/skills/youtube-transcript/

Updated 25 December 2026

# YouTube Transcript skill for AI agents

This skill teaches a coding agent to fetch the transcript of YouTube videos, playlists, channels or searches, as plain text, timestamped lines, SRT or VTT files, or chunks ready for a vector store. You ask in plain words; the agent picks the options, checks each video's status and cites the second it quotes.

[Read the skill on GitHub](https://github.com/Plainprobe/plainprobe-skills/tree/main/skills/youtube-transcript) [See the Actor on Apify](https://apify.com/plainprobe/youtube-transcript-ai)

## Install

In your project folder, for Claude Code, Codex, Gemini CLI, Grok Build (formerly Cursor) and other agents that read [Agent Skills](https://agentskills.io):

```
npx skills add Plainprobe/plainprobe-skills --skill youtube-transcript
```

You need: Node.js for the install command, `curl`, and an Apify API token in `APIFY_TOKEN`. With the plugin, the MCP tool uses your Apify sign-in instead of the token. Create the token in the [Apify Console](https://console.apify.com/settings/integrations). To install the YouTube skills and the MCP tool together, see [the Claude Code plugin and the Gemini CLI extension](https://plainprobe.github.io/for-ai-agents/#coding-agents).

## What to ask

- Get the transcript of https://www.youtube.com/watch?v=jNQXAC9IVRw
- Make an SRT file of this video, in Spanish if it exists
- Index the last 20 videos of this channel in my vector store

Not for finding one sentence inside long videos (use [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/)), or transcribing a video that has no captions, which needs a speech-to-text tool.

## What the agent gets for each video

One record per video with a `status`. When it is `ok`, the record holds the title, channel, date, language, whether the captions are manual or automatic, the full `text`, and `chunks` whose `url` opens the video at the right second. Otherwise the status says why: `no_captions`, `private`, `blocked` and so on. The skill tells the agent to report that reason instead of inventing content.

For the same result without a skill, see [how to get a YouTube transcript for AI](https://plainprobe.github.io/guides/get-youtube-transcript-for-ai/).

## What it costs

The skill is free. The Actor it calls costs $0.002 per transcript on the free Apify plan, and the first 100 transcripts of each Apify account are free until 31 January 2027. Videos without captions, private or blocked are not charged.

## Who made it, and what it sends

Plainprobe wrote the skill and sells the Actor behind it: [YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) ([on Apify](https://apify.com/plainprobe/youtube-transcript-ai)). The skill is a text file you can read before installing, under the MIT license. It sends your links and search words to Apify with your own token, and nothing to any other service.

## Other skills

- [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/): Find where something is said, with the quote and a link that opens at that second.
- [YouTube Channel Digest](https://plainprobe.github.io/skills/youtube-channel-digest/): Summarise what a channel or playlist published, with links to the second.
- [URL to Markdown](https://plainprobe.github.io/skills/url-to-markdown/): Read web pages, PDFs and Office files online as clean Markdown.
- [Docs Site to Markdown](https://plainprobe.github.io/skills/docs-site-to-markdown/): Save a documentation site as a folder of Markdown files, then refresh only what changed.
