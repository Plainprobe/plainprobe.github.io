Source: https://plainprobe.github.io/use-cases/youtube-transcript-in-another-language/

Updated 23 December 2026

# Get a YouTube Transcript in French, Spanish or Any Language

Most transcript tools return English or whatever comes first. For French, Spanish or German videos, or for videos that offer several caption tracks, you need to choose the language and know which one you got.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-in-another-language) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. Set **Languages** in order, for example `fr` then `en`.
2. Keep **Fall back to original language** on to get another track rather than nothing.
3. Turn on **Prefer automatic captions** only if you want the automatic track over a manual one.
4. Check `language`, `captionType` and `languageMatched` on each item.

The exact input used for the example below:

```
{
  "searchQueries": [
    "recette pâte à crêpes"
  ],
  "maxVideosPerSource": 2,
  "preferredLanguages": [
    "fr"
  ],
  "includeChunks": false,
  "includeSegments": false
}
```

## Real result

Run `XWfNkWgMGAIERrf61` on 2026-12-05: status SUCCEEDED, 2 item(s), 5.0 s of run time. Output shortened for reading (long text cut with “…”).

Query “recette pâte à crêpes”, preferred language `fr`:

- **La recette des crêpes par un maître-crêpier - HD - Savoir Cuisiner** (4 min): 908 words, auto captions in `fr`, 0 chapters
- **🥞 Ma pâte à crêpes** (4 min): 698 words, manual captions in `fr`, 0 chapters

```
[
  {
    "videoId": "p-XOehv3j20",
    "title": "La recette des crêpes par un maître-crêpier - HD - Savoir Cuisiner",
    "language": "fr",
    "languageName": "French (auto-generated)",
    "captionType": "auto",
    "availableLanguages": [
      {
        "code": "fr",
        "name": "French (auto-generated)",
        "type": "auto"
      }
    ],
    "text": "bonjour je vais vous présenter aujourd'hui une recette de pâte à crêpes très très connu en bretagne très simple très facile à réaliser et c'est celle que nous utilisons ici et que nous présentons à nos stagiaires à l'éco…"
  },
  {
    "videoId": "LrRnrL8Nnhk",
    "title": "🥞 Ma pâte à crêpes",
    "language": "fr",
    "languageName": "French",
    "captionType": "manual",
    "availableLanguages": [
      {
        "code": "fr",
        "name": "French",
        "type": "manual"
      },
      {
        "code": "fr",
        "name": "French (auto-generated)",
        "type": "auto"
      }
    ],
    "text": "Salut à tous, aujourd'hui je vais vous apprendre à faire un appareil à crêpes. Et oui, les crêpes c'est toujours simple, facile à faire et ça fait toujours plaisir à partager avec les enfants l'après-midi. Moi en tout ca…"
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-in-another-language)

## Frequently asked questions

**What if the language I want does not exist?**

With fallback on, you get the best available track and languageMatched is false; with fallback off, the item is returned as language_unavailable and not charged.

**Does it translate?**

Not reliably. It returns the caption tracks that exist on YouTube. The translateTo option asks YouTube for a machine translation, but only 6 of our 30 requests succeeded on 23 December 2026. When it fails, you get the original text free of charge, with translationStatus set to translation_failed. To translate, send the chunks to a language model.

**How do I know which languages a video has?**

availableLanguages lists every track with its code and whether it is manual or automatic.

## Related guides and tools

- [Download a YouTube Transcript as SRT or VTT Subtitles](https://plainprobe.github.io/use-cases/youtube-transcript-to-srt-subtitles/)
- [Transcribe the Top YouTube Search Results for a Keyword](https://plainprobe.github.io/use-cases/youtube-search-results-to-transcripts/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
