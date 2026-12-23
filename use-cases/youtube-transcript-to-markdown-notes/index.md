Source: https://plainprobe.github.io/use-cases/youtube-transcript-to-markdown-notes/

Updated 23 December 2026

# YouTube Transcript to Markdown Notes (Obsidian, Notion)

A transcript is more useful as a note: a heading per chapter, the source link and date at the top, and timestamps you can click. Building that by hand takes longer than watching the video.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-to-markdown-notes) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. Paste the video URL and turn on **Include Markdown**.
2. Run; the `markdown` field has a header (channel, date, duration, URL), one `##` heading per chapter and timestamped paragraphs.
3. Save it as `title.md` in your Obsidian vault, or paste it into Notion (it converts Markdown).
4. Optional: ask an AI model to add a summary at the top.

The exact input used for the example below:

```
{
  "videos": [
    "https://www.youtube.com/watch?v=Ilg3gGewQ5U"
  ],
  "includeMarkdown": true,
  "includeChunks": false,
  "includeSegments": false
}
```

## Real result

Run `2dXU1Uck25oWCOhDR` on 2026-12-05: status SUCCEEDED, 1 item(s), 3.7 s of run time. Output shortened for reading (long text cut with “…”).

The note for “Backpropagation, intuitively | Deep Learning Chapter 3” has 4 chapter headings and 13,224 characters.

```
[
  {
    "videoId": "Ilg3gGewQ5U",
    "title": "Backpropagation, intuitively | Deep Learning Chapter 3",
    "markdown": "# Backpropagation, intuitively | Deep Learning Chapter 3\n\n**Channel:** 3Blue1Brown  \n**Published:** 2017-11-03T07:03:37-07:00  \n**Duration:** 12:47  \n**URL:** https://www.youtube.com/watch?v=Ilg3gGewQ5U  \n**Transcript language:** en (manual)\n\n## Introduction [0:00]\n\n[0:04] Here, we tackle backpropagation, the core algorithm behind how neural networks learn. After a quick recap for where we are, the first thing I'll do is an intuitive walkthrough for what the algorithm is actually doing, without any reference to the formulas. Then, for those of you who do want to dive into the math, the next vi…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-to-markdown-notes)

## Frequently asked questions

**Does every video have chapters?**

Only when the creator added them. Without chapters the note is a single section with timestamped paragraphs.

**Can I do a whole playlist?**

Yes; each video gives its own markdown field.

**Are timestamps links?**

They are written as [m:ss] markers; add https://youtu.be/ID?t=SECONDS links if your notes app supports them.

## Related guides and tools

- [Get Transcripts of a Whole YouTube Playlist](https://plainprobe.github.io/use-cases/youtube-playlist-transcripts/)
- [YouTube Transcript to Text: Clean Plain Text from Any Video](https://plainprobe.github.io/use-cases/youtube-transcript-to-text/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
