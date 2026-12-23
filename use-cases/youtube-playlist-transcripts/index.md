Source: https://plainprobe.github.io/use-cases/youtube-playlist-transcripts/

Updated 23 December 2026

# Get Transcripts of a Whole YouTube Playlist

Courses and lecture series live in playlists. To build notes, a study guide or a searchable index you need every episode's text, in order.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-playlist-transcripts) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. Paste the playlist URL (`youtube.com/playlist?list=…`) in **Videos**.
2. Set the maximum number of videos to take from it.
3. Run; items come back in playlist order with `title`, `chapters` and `text`.
4. Export as JSON for code, or Markdown (turn on **Include Markdown**) for a notes app.

The exact input used for the example below:

```
{
  "videos": [
    "https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi"
  ],
  "maxVideosPerSource": 3,
  "includeChunks": false,
  "includeSegments": false
}
```

## Real result

Run `kFraz2xDlgmtrz2w3` on 2026-12-05: status SUCCEEDED, 3 item(s), 14.8 s of run time. Output shortened for reading (long text cut with “…”).

First 3 videos of the 3Blue1Brown deep-learning playlist:

- **But what is a neural network? | Deep learning chapter 1** (18 min): 3,357 words, manual captions in `en`, 12 chapters
- **Gradient descent, how neural networks learn | Deep Learning Chapter 2** (20 min): 3,602 words, manual captions in `en`, 11 chapters
- **Backpropagation, intuitively | Deep Learning Chapter 3** (12 min): 2,223 words, manual captions in `en`, 5 chapters

```
[
  {
    "videoId": "aircAruvnKk",
    "title": "But what is a neural network? | Deep learning chapter 1",
    "durationSeconds": 1120,
    "wordCount": 3357,
    "chapters": [
      {
        "start": 0,
        "title": "Introduction example",
        "end": 67
      },
      {
        "start": 67,
        "title": "Series preview",
        "end": 162
      },
      {
        "start": 162,
        "title": "What are neurons?",
        "end": 215
      },
      "… 9 more"
    ]
  },
  {
    "videoId": "IHZwWFHWa-w",
    "title": "Gradient descent, how neural networks learn | Deep Learning Chapter 2",
    "durationSeconds": 1233,
    "wordCount": 3602,
    "chapters": [
      {
        "start": 0,
        "title": "Introduction",
        "end": 30
      },
      {
        "start": 30,
        "title": "Recap",
        "end": 109
      },
      {
        "start": 109,
        "title": "Using training data",
        "end": 181
      },
      "… 8 more"
    ]
  },
  {
    "videoId": "Ilg3gGewQ5U",
    "title": "Backpropagation, intuitively | Deep Learning Chapter 3",
    "durationSeconds": 767,
    "wordCount": 2223,
    "chapters": [
      {
        "start": 0,
        "title": "Introduction",
        "end": 23
      },
      {
        "start": 23,
        "title": "Recap",
        "end": 187
      },
      {
        "start": 187,
        "title": "Intuitive walkthrough example",
        "end": 573
      },
      "… 2 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-playlist-transcripts)

## Frequently asked questions

**Does it keep the playlist order?**

Yes, videos are expanded in the order of the playlist.

**Can I mix playlists and single videos?**

Yes, put any mix of video, playlist and channel URLs in the same list.

**Private or unlisted playlists?**

Private playlists cannot be read. Unlisted ones work if you have the link.

## Related guides and tools

- [Download All Transcripts of a YouTube Channel in Bulk](https://plainprobe.github.io/use-cases/youtube-channel-transcripts-in-bulk/)
- [YouTube Transcript to Markdown Notes (Obsidian, Notion)](https://plainprobe.github.io/use-cases/youtube-transcript-to-markdown-notes/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
