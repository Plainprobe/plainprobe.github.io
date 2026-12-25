Source: https://plainprobe.github.io/tools/youtube-transcript-for-ai/

Updated 25 December 2026

# YouTube Transcript for AI: RAG Chunks, Chapters, SRT

[Try it on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site) [Use it from an AI agent](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#for-ai-agents)

Plainprobe YouTube Transcript for AI is a pay-per-transcript tool on the Apify platform that takes YouTube video, playlist, channel or search URLs and returns one record per video: a status (ok, no_captions, private, unavailable, age_restricted and others), the title, channel, publish date, duration, views and description, the transcript as plain text, timestamped segments, and RAG chunks that never cross a chapter and carry a link to the exact second. It reads the original audio track to return the transcript in the language actually spoken, preferring captions uploaded by the creator. It costs $0.002 per transcript returned; videos without a transcript are free. It reads only public captions and metadata, without an account, and never downloads video or audio.

**Switching from johnvc/YoutubeTranscripts or starvibe/youtube-video-transcript?** Keep your input and your automation: youtube_url, channel, channel_url, languages, language, max_videos and output_formats are understood, and each record also carries their field names (video_id, timestamped, non_timestamped, transcript_text). Only the Actor ID changes in n8n, Make or your code.

## How do I connect it to my agent, my code or n8n?

Pick one of the four ways below. Each needs an Apify account and its API token, found in the [Apify Console](https://console.apify.com/settings/integrations). The Python, HTTP and n8n examples were run on 23 December 2026.

[MCP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp) · [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python) · [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) · [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n)

### MCP: Claude, Grok Build (formerly Cursor), VS Code and other clients

In Claude, open Settings, Connectors, Add custom connector, paste this URL and sign in with Apify:

```
https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai
```

In Grok Build (formerly Cursor), put this in `.cursor/mcp.json`:

```
{
  "mcpServers": {
    "youtube-transcripts": {
      "url": "https://mcp.apify.com?tools=plainprobe/youtube-transcript-ai",
      "headers": {
        "Authorization": "Bearer YOUR_APIFY_TOKEN"
      }
    }
  }
}
```

Then ask, for example: “Get the transcript of https://www.youtube.com/watch?v=T-D1OfcDW1M and list its main points with timestamps.” VS Code setup and a URL that also reads web pages: [For AI agents](https://plainprobe.github.io/for-ai-agents/). Two free [agent skills](https://plainprobe.github.io/skills/) also teach Claude Code or Gemini CLI to use it.

### Python

```
# pip install apify-client
import os
from apify_client import ApifyClient

client = ApifyClient(os.environ["APIFY_TOKEN"])
run = client.actor("plainprobe/youtube-transcript-ai").call(run_input={
    "videos": ["https://www.youtube.com/watch?v=T-D1OfcDW1M"],
    "preferredLanguages": ["en"],
})
# apify-client 3 returns an object, earlier versions a dict
dataset_id = run["defaultDatasetId"] if isinstance(run, dict) else run.default_dataset_id
for video in client.dataset(dataset_id).iterate_items():
    if video["status"] != "ok":
        print(video["url"], video["status"])
        continue
    print(video["title"], "-", video["wordCount"], "words")
    for chunk in video["chunks"]:
        print(chunk["url"], chunk["text"][:80])
```

It prints the title, then one line per chunk with a link to the exact second. YouTube sometimes refuses a request: that video comes back with the status `blocked`, is not charged, and can be sent again.

```
What is Retrieval-Augmented Generation (RAG)? - 1062 words
https://www.youtube.com/watch?v=T-D1OfcDW1M&t=0s Large language models. They are everywhere. They get some things amazingly right
https://www.youtube.com/watch?v=T-D1OfcDW1M&t=86s So we have two problems here. One is no source. And the second problem is that I
https://www.youtube.com/watch?v=T-D1OfcDW1M&t=187s This can be closed like some collection of documents, collection of policies, wh
...
```

Agent frameworks, with tested code: [LangChain](https://plainprobe.github.io/integrations/langchain/), [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/), [CrewAI](https://plainprobe.github.io/integrations/crewai/), [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/), [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/), [Vercel AI SDK](https://plainprobe.github.io/integrations/vercel-ai-sdk/) (TypeScript).

### HTTP, from any language

One request, and the transcripts come back in the response:

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~youtube-transcript-ai/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"videos": ["https://www.youtube.com/watch?v=jNQXAC9IVRw", "https://youtu.be/T-D1OfcDW1M"], "preferredLanguages": ["en"]}'
```

For a whole channel, start an asynchronous run instead and read the dataset when it finishes: a synchronous request is cut after 5 minutes.

### n8n

[Download the workflow](https://plainprobe.github.io/templates/n8n/youtube-transcript-for-ai.json), use Import from File in n8n, then create a Header Auth credential (name `Authorization`, value `Bearer YOUR_APIFY_TOKEN`) and select it in the HTTP Request node. Each video becomes one n8n item. Step by step, with a schedule for new videos: [YouTube transcripts in n8n](https://plainprobe.github.io/guides/youtube-transcript-n8n/). Make and Zapier: [setup in 3 steps](https://plainprobe.github.io/integrations/).

[Try it on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

## What does YouTube Transcript for AI return?

YouTube Transcript for AI returns one JSON item per transcript, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Spoken language, not a random track | auto-dubbed videos list 20+ automatic tracks; the original audio track decides, uploaded captions first |
| --- | --- |
| Made for LLMs | plain text, segments, RAG chunks per chapter with start, end and a deep link, optional Markdown, SRT and VTT |
| Bulk sources | video URLs or IDs, Shorts, playlists, channels and @handles, their /shorts and /streams tabs, hashtag pages, search URLs and queries |
| A status for every video | no_captions, private, unavailable, members_only, age_restricted, blocked: never a silent failure, never charged |
| Fast and light | 0.6 s of compute per video on 256 MB; 50 videos in about 30 s |

## How does it perform against the most used alternatives?

Measured on 50 YouTube videos in 7 languages, 4 December 2026. Transcripts returned: Plainprobe 41 / 50 (all that exist), johnvc/YoutubeTranscripts 19 / 50 with defaults (English only); 41 with 10 languages set, starvibe/youtube-video-transcript 40 / 50; In the language actually spoken: Plainprobe 41 / 41, johnvc/YoutubeTranscripts 19 / 19, starvibe/youtube-video-transcript 29 / 40 (11 in Arabic, Albanian, Chinese, Afrikaans or English instead).

50 YouTube videos in 7 languages, 4 December 2026

|  | Plainprobe | johnvc/YoutubeTranscripts | starvibe/youtube-video-transcript |
| --- | --- | --- | --- |
| Transcripts returned | 41 / 50 (all that exist) | 19 / 50 with defaults (English only); 41 with 10 languages set | 40 / 50 |
| In the language actually spoken | 41 / 41 | 19 / 19 | 29 / 40 (11 in Arabic, Albanian, Chinese, Afrikaans or English instead) |
| Compute time per video | 0.6 s | 1.4 s (2.3 s with 10 languages) | 2.9 s plus one run start per video |
| Price per 1,000 transcripts | $2.00 | $2.75 | $5.00 |
| Metadata fields filled | 91 % | 71 % | 85 % |
| RAG chunks, chapters, deep links | Yes | No | No |

Same 50 videos for every tool (40 from 10 searches in French, Spanish, German, Japanese, Hindi and English, 8 from Veritasium and an auto-dubbed Coding Train playlist, 1 classic, 1 non-existent ID), run on Apify with 256 MB and default settings. Prices read on the public Store pages the same day. 9 videos have no captions at all, confirmed by every tool.

Where others do better: johnvc/YoutubeTranscripts offers translation, which YouTube usually refuses to this tool (6 of 30 requests succeeded on 23 December 2026), and it is right on every video once you list the languages in advance. Choose Plainprobe when you do not know the language beforehand, need RAG chunks, or process playlists and channels.

Public reliability of those alternatives (Apify API, runs that failed, timed out or were aborted over the last 30 days, 4 December 2026): johnvc/YoutubeTranscripts 0.2 % of 234,296 runs, starvibe/youtube-video-transcript 0.1 % of 347,240 runs.

## Which option should you choose?

The most used alternatives on the Apify Store are johnvc/YoutubeTranscripts (8,145 users in the last 30 days) and starvibe/youtube-video-transcript (2,716). Pick johnvc/YoutubeTranscripts for English videos, or translating transcripts; starvibe/youtube-video-transcript for occasional single videos; Plainprobe for RAG pipelines and videos in unknown languages.

| Option | Price, Apify free plan | Users, last 30 days | Best for |
| --- | --- | --- | --- |
| [plainprobe/youtube-transcript-ai](https://apify.com/plainprobe/youtube-transcript-ai) (ours) | $2 per 1,000 (transcript returned) | 0 | RAG pipelines and videos in unknown languages |
| [johnvc/YoutubeTranscripts](https://apify.com/johnvc/YoutubeTranscripts) | $2.75 per 1,000 (video processed) | 8,145 | English videos, or translating transcripts |
| [starvibe/youtube-video-transcript](https://apify.com/starvibe/youtube-video-transcript) | $5 per 1,000 (result) | 2,716 | Occasional single videos |

Strengths, weaknesses and success rates of each option: [full comparison](https://plainprobe.github.io/compare/#youtube-transcript-for-ai).

## When should you use it, and when not?

Use it for feeding talks, courses and interviews to an LLM or a RAG index with citable timestamps and similar jobs; do not use it for videos without any captions (no speech recognition is run).

- Feeding talks, courses and interviews to an LLM or a RAG index with citable timestamps
- Analysing every video of a channel or playlist
- Producing SRT or WebVTT subtitle files and readable Markdown

### When not to use it

- Videos without any captions (no speech recognition is run)
- Dependable translation: YouTube refuses most translation requests, and the original transcript is then returned
- Downloading video or audio

## How much does it cost?

$0.002 per transcript (one video whose transcript was returned), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `transcript` | One video whose transcript was returned | **$0.002** |
| `Actor start` | Once per run, per GB | **$0.00005** |

1,000 transcripts cost $2. Videos without captions, private, removed or blocked videos are free. Apify subscribers get 10 to 30 % off.

**Compared with the most used alternatives** (public Store prices, 4 December 2026): johnvc/YoutubeTranscripts $2.75 and starvibe/youtube-video-transcript $5.00 per 1,000 transcripts.

**Launch offer:** your first 100 transcripts are free on every Apify account until 31 January 2027.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "videos": [
    "https://www.youtube.com/watch?v=jNQXAC9IVRw",
    "https://youtu.be/T-D1OfcDW1M"
  ],
  "preferredLanguages": [
    "en"
  ]
}
```

### Output (one item per result, shortened)

```
{
  "videoId": "T-D1OfcDW1M",
  "status": "ok",
  "title": "What is Retrieval-Augmented Generation (RAG)?",
  "channelName": "IBM Technology",
  "publishDate": "2023-08-23T04:00:32-07:00",
  "durationSeconds": 395,
  "language": "en",
  "captionType": "manual",
  "wordCount": 1062,
  "text": "Large language models. They are everywhere. ...",
  "chunks": [
    {
      "index": 0,
      "start": 0.06,
      "end": 85.26,
      "chapter": null,
      "charCount": 1417,
      "url": "https://www.youtube.com/watch?v=T-D1OfcDW1M&t=0s"
    }
  ],
  "error": null
}
```

## What do people often ask?

**What if a video has no captions?**

You get a record with status no_captions, free. The tool does not run speech recognition.

**How many videos succeed in a large run?**

In our largest test on 23 December 2026, 560 videos taken from 28 YouTube searches, 520 came back with a transcript (92.9 %) in 11 min 44 s. Of the other 40, 13 had no captions, 10 were unavailable, 6 were not yet available, 9 were blocked and 2 failed. None of those 40 was charged. Other lists will give other rates.

**Which language do I get?**

Your first preferredLanguages code that exists; otherwise the spoken language, flagged languageMatched: false. Leave the list empty to always get the spoken language.

**Can it read a whole channel?**

Yes: give the channel URL or @handle and a maximum number of videos; channels are listed newest first. Add /shorts or /streams to the URL for one tab, and publishedAfter or publishedBefore for a period.

**Is a YouTube account needed?**

No. Only public captions and metadata are read; age-restricted and members-only videos return a status instead.

Guide: [How to Get a YouTube Transcript for AI and RAG](https://plainprobe.github.io/guides/get-youtube-transcript-for-ai/)

Guide: [Download YouTube Subtitles as SRT or VTT, Even in Bulk](https://plainprobe.github.io/guides/download-youtube-subtitles-srt-vtt/)

Guide: [Summarize a YouTube Video with ChatGPT, Claude or Any LLM](https://plainprobe.github.io/guides/summarize-youtube-video-with-ai/)

Guide: [YouTube Transcript API Pricing: 10 Options Compared (2026)](https://plainprobe.github.io/guides/youtube-transcript-api-pricing/)

Guide: [youtube-transcript-api: Fix RequestBlocked and IpBlocked](https://plainprobe.github.io/guides/youtube-transcript-api-blocked/)

Guide: [Translate a YouTube Transcript and Keep the Timestamps](https://plainprobe.github.io/guides/translate-youtube-transcript/)

Guide: [Monitor a YouTube Channel's Transcripts, Pay Only Once](https://plainprobe.github.io/guides/monitor-a-youtube-channel-transcripts/)

Guide: [Download All Transcripts of a YouTube Channel or Playlist](https://plainprobe.github.io/guides/download-all-transcripts-from-a-youtube-channel/)

Guide: [Get YouTube Transcripts in n8n (Free Workflow Template)](https://plainprobe.github.io/guides/youtube-transcript-n8n/)

[Try it on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

## Use cases with real examples

- [YouTube Transcript to Text: Clean Plain Text from Any Video](https://plainprobe.github.io/use-cases/youtube-transcript-to-text/)
- [Download a YouTube Transcript as SRT or VTT Subtitles](https://plainprobe.github.io/use-cases/youtube-transcript-to-srt-subtitles/)
- [YouTube Transcript API Blocked on a Cloud Server: What Works](https://plainprobe.github.io/use-cases/youtube-transcript-api-blocked-on-cloud-server/)
- [Get a YouTube Transcript in Python (with Timestamps)](https://plainprobe.github.io/use-cases/youtube-transcript-in-python/)
- [Download All Transcripts of a YouTube Channel in Bulk](https://plainprobe.github.io/use-cases/youtube-channel-transcripts-in-bulk/)
- [Get Transcripts of a Whole YouTube Playlist](https://plainprobe.github.io/use-cases/youtube-playlist-transcripts/)
- [YouTube Transcript Chunks for LangChain or LlamaIndex RAG](https://plainprobe.github.io/use-cases/youtube-transcript-chunks-for-langchain-rag/)
- [Transcribe the Top YouTube Search Results for a Keyword](https://plainprobe.github.io/use-cases/youtube-search-results-to-transcripts/)
- [Get a YouTube Transcript in French, Spanish or Any Language](https://plainprobe.github.io/use-cases/youtube-transcript-in-another-language/)
- [YouTube Transcript to Markdown Notes (Obsidian, Notion)](https://plainprobe.github.io/use-cases/youtube-transcript-to-markdown-notes/)
- [Get YouTube Transcripts in Make.com (Formerly Integromat)](https://plainprobe.github.io/use-cases/youtube-transcript-in-make-com/)

## Compared with paid tools

Fair comparisons with dated prices, including when the paid tool is the better choice: [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
