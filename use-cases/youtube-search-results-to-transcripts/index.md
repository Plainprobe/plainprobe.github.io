Source: https://plainprobe.github.io/use-cases/youtube-search-results-to-transcripts/

Updated 23 December 2026

# Transcribe the Top YouTube Search Results for a Keyword

To learn what the top videos on a topic actually say (for content research, competitive analysis or a summary), you would search, open each video and copy its transcript by hand.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-search-results-to-transcripts) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. Put your keywords in **Search queries** (one per line); leave Videos empty.
2. Set how many results per query to transcribe.
3. Run; each item is one video with its channel, date and text.
4. Send the texts to an AI model to compare or summarise them.

The exact input used for the example below:

```
{
  "searchQueries": [
    "n8n ai agent tutorial"
  ],
  "maxVideosPerSource": 3,
  "includeChunks": false,
  "includeSegments": false
}
```

## Real result

Run `436rfye4v4T9ASaGS` on 2026-12-05: status SUCCEEDED, 3 item(s), 5.3 s of run time. Output shortened for reading (long text cut with “…”).

Query “n8n ai agent tutorial”:

- **n8n Tutorial for Beginners 2026: How to Build AI Agents** (11 min): 2,670 words, auto captions in `en`, 0 chapters
- **n8n AI Agent Tutorial for Beginners 2026 - Step by Step** (23 min): 4,310 words, manual captions in `en`, 18 chapters
- **n8n Tutorial for Beginners in 2026: How to Build AI Agents** (17 min): 3,972 words, auto captions in `en`, 0 chapters

```
[
  {
    "videoId": "TKnaDGpN7Ns",
    "title": "n8n Tutorial for Beginners 2026: How to Build AI Agents",
    "channelName": "Youri van Hofwegen",
    "publishDate": "2025-12-04T07:00:54-08:00",
    "wordCount": 2670
  },
  {
    "videoId": "PfdnYe2690E",
    "title": "n8n AI Agent Tutorial for Beginners 2026 - Step by Step",
    "channelName": "Metics Media",
    "publishDate": "2025-07-21T06:00:46-07:00",
    "wordCount": 4310
  },
  {
    "videoId": "xl7Y49yLPDs",
    "title": "n8n Tutorial for Beginners in 2026: How to Build AI Agents",
    "channelName": "Youri van Hofwegen",
    "publishDate": "2026-10-13T06:43:02-07:00",
    "wordCount": 3972
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-search-results-to-transcripts)

## Frequently asked questions

**Which results are used?**

The top video results of YouTube search for the query, in YouTube's order; playlists and channels in the results are skipped.

**Can I search in another language?**

Yes; write the query in that language and set Preferred languages accordingly.

**Are ads or Shorts included?**

Ads are never included; only video results are taken.

## Related guides and tools

- [Get a YouTube Transcript in French, Spanish or Any Language](https://plainprobe.github.io/use-cases/youtube-transcript-in-another-language/)
- [Download All Transcripts of a YouTube Channel in Bulk](https://plainprobe.github.io/use-cases/youtube-channel-transcripts-in-bulk/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
