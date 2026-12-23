Source: https://plainprobe.github.io/guides/get-youtube-transcript-for-ai/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# How to Get a YouTube Transcript for AI and RAG

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

To get a YouTube transcript ready for an AI model, fetch the caption track in the language actually spoken (uploaded captions first, then automatic ones), clean sound annotations such as [Music], then split the text into chunks along the video's chapters and keep the start time of each chunk to cite the exact second. On 50 videos in 7 languages measured on 4 December 2026, 41 had a transcript and 9 had none at all; tools that took the first track in YouTube's list returned the wrong language on 11 of 40 videos.

## 1. One video by hand

On youtube.com, open the video description, click **Show transcript**, then use the three-dot menu to hide or show timestamps and copy the text. This is fine for one video; it does not give you the chapters, the metadata or a format a program can read.

## 2. Choose the right caption track

A video can have **uploaded** captions (written by the creator, usually accurate) and **automatic** ones (speech recognition). Many videos are now also auto-dubbed: they list automatic tracks in 20 or more languages, all labelled *auto-generated*. On our test set, a tool that took the first track in the list returned a TED talk in Albanian and a programming tutorial in Arabic. The reliable rule: find the language of the original audio track, then take the uploaded captions in that language, else the automatic ones.

## 3. Clean and split for RAG

- Remove sound annotations such as `[Music]`, `[Applause]` and `♪`.
- Read the chapters from the description: lines starting with `0:00`, at least three, in ascending order.
- Cut chunks of about 1,000 to 2,000 characters that never cross a chapter, and keep `start`, `end`, the chapter title and a link like `https://www.youtube.com/watch?v=ID&t=754s` so the model can cite the moment.

## 4. What 50 real videos return (measured 4 December 2026)

We sampled 50 videos: 40 from ten searches in French, Spanish, German, Japanese, Hindi and English, 8 from science and programming channels, a classic video and one non-existent ID. **41** had a transcript; **8** had no captions at all (music mixes, Shorts, one cooking video) and one did not exist. Of the 41, the spoken language was French, Spanish, German, Hindi or English; several English videos were auto-dubbed into more than 20 languages.

## 5. Playlists, channels and thousands of videos

[Plainprobe YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) takes video, playlist, channel or search URLs and returns one JSON record per video with a status, the metadata, the text, timestamped segments and RAG chunks per chapter, plus optional Markdown, SRT and VTT, at $0.002 per transcript; videos without captions are free. On the same 50 videos it returned all 41 transcripts in the spoken language, in about 0.6 s of compute per video. To fetch a whole channel or playlist and search it for a word, see [how to download all transcripts from a YouTube channel](https://plainprobe.github.io/guides/download-all-transcripts-from-a-youtube-channel/). For documents and web pages rather than videos, see [PDF to Markdown for LLMs](https://plainprobe.github.io/guides/pdf-to-markdown-for-llm/).

## Limits to keep in mind

- Transcripts belong to their creators: quoting and summarising is common, republishing whole transcripts may not be allowed.
- Automatic captions have no punctuation in some languages and mishear names; prefer uploaded captions when they exist.
- Age-restricted and members-only videos need an account and are not read.

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Official references

- [YouTube Data API: captions.download](https://developers.google.com/youtube/v3/docs/captions/download): the official method and the permissions it needs.
- [YouTube Help: automatic captioning](https://support.google.com/youtube/answer/6373554): why quality varies and when captions are missing.

## Frequently asked questions

**How do I get the transcript of a YouTube video?**

On youtube.com, open the description and click Show transcript, then copy the text. For many videos, or to feed an AI model, use a tool that returns the transcript as JSON with timestamps.

**Why is the transcript in the wrong language?**

Many videos are auto-dubbed or auto-translated, so they list automatic tracks in 20 or more languages. A tool that takes the first track in the list often returns one of them. Pick the track that matches the original audio track.

**Can I get a transcript if the video has no captions?**

Not from YouTube: some videos have neither uploaded nor automatic captions (often music and Shorts). You would need to run speech recognition on audio you have the right to use.

**How should I split a transcript for RAG?**

Split along chapters when the video has them, keep chunks of about 1,000 to 2,000 characters, and store the start time with each chunk so the answer can link to the exact second.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)
- [URL to Markdown: web pages, PDF, DOCX and PPTX for LLMs and RAG](https://plainprobe.github.io/tools/url-to-markdown/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
