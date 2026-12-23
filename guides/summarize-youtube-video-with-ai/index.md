Source: https://plainprobe.github.io/guides/summarize-youtube-video-with-ai/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Summarize a YouTube Video with ChatGPT, Claude or Any LLM

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

To summarize a YouTube video with an LLM, fetch its transcript in the language actually spoken, split it into chunks along the chapters, summarize each chunk with its start time, then merge the partial summaries into one. Keeping a timestamped link per chunk lets the summary cite the exact second. Plainprobe YouTube Transcript for AI returns the text, chapters and ready RAG chunks for videos, playlists and channels at $0.002 per transcript.

## 1. Get the transcript, not the video

A model summarizes words, so the transcript is the input that matters. Take the caption track in the original spoken language (a common mistake is to take an auto-dubbed track in another language), and remove annotations such as `[Music]`. See [how to get a YouTube transcript for AI](https://plainprobe.github.io/guides/get-youtube-transcript-for-ai/) for the details.

## 2. Short video: one prompt

Under about 20 minutes, the whole `text` fits in one prompt for current models:

```
Summarize this YouTube transcript in 5 bullet points, then list
the 3 most useful takeaways. Title: {title}. Channel: {channelName}.

{text}
```

## 3. Long video: map, then reduce

Ask the transcript tool for `chunks` (on by default in Plainprobe YouTube Transcript for AI, up to `chunkMaxChars` characters, never crossing a chapter). Each chunk has `start`, `end`, the chapter title and a `url` to the exact second.

1. **Map**: summarize each chunk in 2 or 3 sentences, keeping its `url`.
2. **Reduce**: send the list of partial summaries and ask for one summary with a link after each point.

```
import os, requests
API = "https://api.apify.com/v2/acts/plainprobe~youtube-transcript-ai/run-sync-get-dataset-items"
items = requests.post(API, headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
                      json={"videos": ["https://www.youtube.com/watch?v=VIDEO_ID"]}, timeout=300).json()
for v in items:
    if v["status"] != "ok":
        continue
    parts = [summarize(c["text"]) + " " + c["url"] for c in v["chunks"]]  # your LLM call
    print(merge(parts))
```

## 4. A whole channel or playlist

Pass a channel or playlist URL with `maxVideosPerSource`, and `publishedAfter` (for example `"7 days"`) to keep only recent uploads. Run it on a schedule for a weekly digest of the channels you follow; the [n8n template](https://plainprobe.github.io/guides/youtube-transcript-n8n/) does this without code.

## Limits to keep in mind

- A transcript misses what is only shown on screen (slides, code, charts): say so in the summary when it matters.
- Automatic captions mishear names; check them before quoting.
- Summarizing and quoting is common practice; republishing full transcripts may need the creator's permission.

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Frequently asked questions

**Can ChatGPT or Claude watch a YouTube video?**

Most chat assistants cannot reliably open a YouTube link themselves. Give them the transcript instead: it holds every spoken word, and with timestamps the model can point to the exact moment.

**How do I summarize a video longer than the model's context?**

Split the transcript into chunks along the video's chapters, summarize each chunk, then summarize the summaries (map-reduce). Chunks of about 1,500 characters, roughly 350 tokens, keep each call small.

**How do I make the summary cite the moment in the video?**

Keep the start time of each chunk and a link like https://www.youtube.com/watch?v=ID&t=754s, and ask the model to end every point with the link of the chunk it came from.

**How much does it cost to summarize 100 videos?**

Fetching 100 transcripts with Plainprobe YouTube Transcript for AI costs $0.20 at $0.002 each; the model cost depends on your provider and the length of the videos.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
