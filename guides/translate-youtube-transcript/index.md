Source: https://plainprobe.github.io/guides/translate-youtube-transcript/

By [Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Translate a YouTube Transcript and Keep the Timestamps

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

To translate a YouTube transcript, first take the caption track in the original spoken language, then translate it chunk by chunk with a language model, keeping the timestamps. YouTube's own auto-translate works in the player, but it usually refuses requests made by a program: only 6 of 30 succeeded in our test on 23 December 2026. Plainprobe YouTube Transcript for AI returns the original track in timed chunks, at $0.002 per transcript.

## 1. In the YouTube player

Open the video, click the gear icon, then **Subtitles/CC** and **Auto-translate**, and choose a language. The subtitles change on screen, but the transcript panel stays in the original language, so this does not give you text to copy.

## 2. Get the original transcript, then translate the chunks

```
{
  "videos": ["https://www.youtube.com/watch?v=VIDEO_ID"],
  "preferredLanguages": ["fr"]
}
```

[Plainprobe YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) picks the French track (uploaded captions before automatic ones) and returns `chunks`, each with its text and a link to the exact second. Send each chunk to the language model you already use, with the video title for context, and keep the chunk's link next to the translation.

## 3. YouTube's auto-translate through the API

Adding `"translateTo": "en"` asks YouTube for its own translation. Do not rely on it alone: on 23 December 2026, 6 of our 30 translation requests succeeded. When YouTube refuses, the record holds the original transcript, with `translationStatus` set to `translation_failed`. You are not charged for it. Check that field before using the text, and translate the chunks yourself when it is not `translated`.

## 4. Many languages in one channel

For channels that publish in several languages, list them all in `preferredLanguages` (for example `["en", "es", "pt-BR"]`) and keep `languageFallback` on: each video comes back in its best available language, flagged with `languageMatched`, and you translate only the ones that need it.

## Limits to keep in mind

- Machine translation of automatic captions compounds two kinds of errors: check names and numbers before quoting.
- Videos without any caption track cannot be translated this way.
- Translations remain derived from the creator's work: summarizing is common, republishing in full may need permission.

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Frequently asked questions

**Can I get a YouTube transcript in another language?**

Yes, if the video has a caption track. YouTube can machine-translate a caption track into many languages (the Auto-translate option in the player). Plainprobe YouTube Transcript for AI can ask for it with translateTo, but YouTube usually refuses: only 6 of 30 requests succeeded in our test on 23 December 2026. The dependable way is to take the original transcript and translate it with a language model.

**Which language should I ask for first?**

List your languages in preferredLanguages, in order. Uploaded captions in one of them are taken first, then automatic ones; only if none exists does translateTo or languageFallback apply.

**How do I know if the transcript was translated?**

Read translationStatus. The value translated means the text is in the language you asked for; translation_failed means YouTube refused and the record holds the original transcript. The language field gives the language of the returned text.

**Is a translated transcript good enough for RAG?**

Usually yes for search and summaries. For quotes, prefer the original-language track and translate only the passages you cite.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
