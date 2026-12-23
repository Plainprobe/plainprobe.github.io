Source: https://plainprobe.github.io/use-cases/youtube-transcript-in-make-com/

Updated 23 December 2026

# Get YouTube Transcripts in Make.com (Formerly Integromat)

Make has no built-in module that returns a YouTube transcript. Scenarios that summarise videos or turn them into posts need the text as a variable.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-in-make-com) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. In Make, add the **Apify** app > *Run an Actor*; Actor `plainprobe/youtube-transcript-ai`, Run synchronously = Yes.
2. Input JSON: `{"videos": ["{{1.url}}"], "includeChunks": false, "includeSegments": false}` where 1.url comes from your trigger (RSS of a channel, a sheet, a form).
3. Add **Apify > Get Dataset Items** with the run's dataset ID.
4. Map `text` and `title` to the next module (OpenAI, Google Docs, Notion).

The exact input used for the example below:

```
{
  "videos": [
    "https://www.youtube.com/watch?v=IHZwWFHWa-w"
  ],
  "includeChunks": false,
  "includeSegments": false
}
```

## Real result

Run `A91lbniGwpzZnXhBy` on 2026-12-05: status SUCCEEDED, 1 item(s), 7.7 s of run time. Output shortened for reading (long text cut with “…”).

- **Gradient descent, how neural networks learn | Deep Learning Chapter 2** (20 min): 3,602 words, manual captions in `en`, 11 chapters

The run took 7.7 s, well within Make's synchronous limit.

```
[
  {
    "videoId": "IHZwWFHWa-w",
    "title": "Gradient descent, how neural networks learn | Deep Learning Chapter 2",
    "channelName": "3Blue1Brown",
    "durationSeconds": 1233,
    "language": "en",
    "captionType": "manual",
    "wordCount": 3602,
    "text": "Last video I laid out the structure of a neural network. I'll give a quick recap here so that it's fresh in our minds, and then I have two main goals for this video. The first is to introduce the idea of gradient descent…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-in-make-com)

## Frequently asked questions

**Do I need code?**

No; the Apify app in Make covers it with two modules.

**How do I trigger it on new uploads?**

Use Make's RSS module on https://www.youtube.com/feeds/videos.xml?channel_id=UC… and pass each new link to the Actor.

**What does it cost?**

A Make operation per module plus the Actor's price per transcript; videos without captions are free.

## Related guides and tools

- [YouTube Transcript to Text: Clean Plain Text from Any Video](https://plainprobe.github.io/use-cases/youtube-transcript-to-text/)
- [Download All Transcripts of a YouTube Channel in Bulk](https://plainprobe.github.io/use-cases/youtube-channel-transcripts-in-bulk/)
- [Get YouTube Transcripts in n8n (Free Workflow Template)](https://plainprobe.github.io/guides/youtube-transcript-n8n/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

## Setup reference

See also: [YouTube transcripts in Make: input, fields and schedule](https://plainprobe.github.io/integrations/make/youtube-transcript-for-ai/).

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
