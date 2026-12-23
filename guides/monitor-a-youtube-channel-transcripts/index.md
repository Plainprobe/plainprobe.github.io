Source: https://plainprobe.github.io/guides/monitor-a-youtube-channel-transcripts/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Monitor a YouTube Channel's Transcripts, Pay Only Once

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

To monitor a YouTube channel's transcripts, schedule a run on the channel URL that lists its newest videos and fetches only the ones you do not have yet. Plainprobe YouTube Transcript for AI does this with one field: stateKey remembers, in your own Apify account, every video already transcribed under that key, so later runs skip them for free and you pay $0.002 only for each new transcript.

## 1. The input

```
{
  "videos": ["https://www.youtube.com/@3blue1brown"],
  "stateKey": "3b1b-monitor",
  "maxVideosPerSource": 50
}
```

Give one or more channel, playlist or video URLs to [Plainprobe YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/). The first run transcribes up to 50 recent videos; every later run with the same `stateKey` returns only videos that were not transcribed before.

## 2. Schedule it

In Apify Console, save the input as a task and add a schedule (daily or weekly), or call the Actor from n8n, Make, cron or an AI agent. Each run's dataset then holds only the new transcripts, ready to embed or summarize. `RUN_STATS.skippedAlreadyDone` tells you how many videos were skipped.

## 3. What it costs

Skipped videos are not charged, nor are videos without captions, private or removed. In our test of 20 December 2026, a second run with the same key skipped the video already transcribed in 3.7 seconds and charged nothing. New transcripts cost $0.002 each, and the first 100 of each Apify account are free until 31 January 2027.

## 4. Resume an interrupted batch

The same key protects large one-off jobs: if a run over a long playlist hits its timeout or spending limit, start it again with the same input. Videos already returned are skipped, the rest are processed. Videos that failed (for example `blocked`) are not remembered, so the next run retries them: in our test of 21 December 2026 on 5 videos, the second run skipped the 3 already transcribed and returned the 2 that YouTube had blocked the first time.

## Good to know

- The memory lives in your own Apify account (key-value store `youtube-transcript-ai-seen`), up to 50,000 video IDs per key. Delete the record to start over.
- Use a different key per project, so two pipelines on the same channel each get every video.
- Only public videos are read; transcripts belong to their creators, so republishing them in full may need permission.

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Frequently asked questions

**How do I get the transcript of every new video a YouTube channel publishes?**

Schedule a job that lists the channel's latest videos (newest first), skips the ones you already have and fetches the transcript of the new ones only. Keep a list of the video IDs already processed so the next run starts where the last one stopped.

**How do I avoid paying twice for the same YouTube transcript?**

Remember which video IDs were already transcribed and skip them before fetching. With Plainprobe YouTube Transcript for AI, set stateKey to any name: videos already returned under that key are skipped and never charged.

**What if a long batch stops halfway?**

Start it again with the same input and the same stateKey: videos already done are skipped for free, and only the remaining ones are processed.

**Should I use publishedAfter or stateKey?**

publishedAfter (for example 7 days) only looks at recent uploads, which is cheap when you run on a fixed schedule. stateKey remembers exactly what you already have, so it also survives missed runs, re-runs and overlapping lists. You can combine both.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
