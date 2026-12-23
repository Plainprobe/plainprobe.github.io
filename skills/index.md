Source: https://plainprobe.github.io/skills/

Updated 23 December 2026

# Agent skills by Plainprobe

An agent skill is a text file that teaches a coding agent, such as Claude Code or Gemini CLI, how to do one job well. Ours are free, open source and call Plainprobe Actors on Apify, which are paid per result.

## Skills

### [YouTube Transcript](https://plainprobe.github.io/skills/youtube-transcript/)

Fetch transcripts of videos, playlists, channels or searches: text, SRT or VTT, RAG chunks.

### [YouTube Quote Finder](https://plainprobe.github.io/skills/youtube-quote-finder/)

Find where something is said, with the quote and a link that opens at that second.

## Install all of them

```
npx skills add Plainprobe/plainprobe-skills
```

The command lists the skills and asks which ones you want. The source is on [GitHub](https://github.com/Plainprobe/plainprobe-skills), under the MIT license.

## Skill, MCP tool or API?

The [MCP tool](https://plainprobe.github.io/for-ai-agents/#mcp) gives an agent the ability to call the Actor. The skill adds the method: which options to choose, what to check, how to cite, when not to pay. The [REST API](https://plainprobe.github.io/for-ai-agents/#rest) suits code that runs without an agent. All three call the same Actors at the same price.
