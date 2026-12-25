Source: https://plainprobe.github.io/use-cases/youtube-channel-transcripts-in-bulk/

Updated 25 December 2026

# Download All Transcripts of a YouTube Channel in Bulk

Researching a creator, building a knowledge base from a channel or tracking what a competitor says means reading dozens of videos. Copying transcripts one by one does not scale.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-channel-transcripts-in-bulk) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. Paste the channel URL (`https://www.youtube.com/@handle` or `/channel/UC…`) in **Videos**.
2. Set **Max videos per source** (newest first).
3. Keep chunks on if the text goes to a vector database; turn them off for a CSV export.
4. Schedule the run weekly on Apify to collect new uploads.

The exact input used for the example below:

```
{
  "videos": [
    "https://www.youtube.com/@3blue1brown"
  ],
  "maxVideosPerSource": 3,
  "includeChunks": false,
  "includeSegments": false
}
```

## Real result

Run `aXfq639vsus1HG8ML` on 2026-12-05: status SUCCEEDED, 3 item(s), 2.6 s of run time. Output shortened for reading (long text cut with “…”).

The newest 3 videos of the channel:

- **We've been asking: “What if AI solved the Riemann Hypothesis?”** (13 min): 2,422 words, manual captions in `en`, 13 chapters
- **This algorithm changed how I think about compression | Compression is Intelligence, part 3** (37 min): 7,076 words, manual captions in `en`, 7 chapters
- **There's never been a better time to go into math** (40 min): 8,859 words, manual captions in `en`, 7 chapters

```
[
  {
    "videoId": "zqzk43bSdDI",
    "title": "We've been asking: “What if AI solved the Riemann Hypothesis?”",
    "publishDate": "2026-11-21T18:02:12-08:00",
    "durationSeconds": 818,
    "wordCount": 2422,
    "captionType": "manual"
  },
  {
    "videoId": "qbsb9DpdZ6s",
    "title": "This algorithm changed how I think about compression | Compression is Intelligence, part 3",
    "publishDate": "2026-11-17T08:43:16-08:00",
    "durationSeconds": 2245,
    "wordCount": 7076,
    "captionType": "manual"
  },
  {
    "videoId": "LKrwhjOI8Nc",
    "title": "There's never been a better time to go into math",
    "publishDate": "2026-10-16T09:15:20-07:00",
    "durationSeconds": 2444,
    "wordCount": 8859,
    "captionType": "manual"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-channel-transcripts-in-bulk)

## Frequently asked questions

**How many videos can I take from one channel?**

Set the limit as high as you need; each transcript is charged once and videos without captions are free.

**Are Shorts and live streams included?**

Not by default: a channel link reads its regular videos. To read the others, add /shorts or /streams to the channel URL; each link counts as its own source. Videos without captions come back with a status and are free.

**Can I get only new videos?**

Run it on a schedule with a small limit and keep the videoId values you already have.

## Related guides and tools

- [Get Transcripts of a Whole YouTube Playlist](https://plainprobe.github.io/use-cases/youtube-playlist-transcripts/)
- [Transcribe the Top YouTube Search Results for a Keyword](https://plainprobe.github.io/use-cases/youtube-search-results-to-transcripts/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
