Source: https://plainprobe.github.io/guides/download-youtube-subtitles-srt-vtt/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# Download YouTube Subtitles as SRT or VTT, Even in Bulk

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

To download YouTube subtitles as SRT or VTT, read the video's caption track (uploaded captions first, then automatic ones) and write each caption line with its start and end time in the subtitle format. For one of your own videos, YouTube Studio offers a download button; for any public video, playlist or channel, Plainprobe YouTube Transcript for AI returns the SRT and WebVTT files as strings when includeSrt and includeVtt are on, at $0.002 per video with captions.

## 1. Your own videos: YouTube Studio

In YouTube Studio, open **Subtitles**, pick the video and the language, then use the three-dot menu to download the track as `.srt`, `.vtt` or `.sbv`. This only works for videos on your channel.

## 2. Any public video, playlist or channel

Send the URLs to [Plainprobe YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) with the subtitle outputs switched on:

```
{
  "videos": ["https://www.youtube.com/@channel"],
  "maxVideosPerSource": 50,
  "preferredLanguages": ["en"],
  "includeSrt": true,
  "includeVtt": true
}
```

Each record has `srt` and `vtt` fields: save them as `VIDEO_ID.srt` and `VIDEO_ID.vtt`. With `cleanText` on (the default), sound annotations such as `[Music]` are removed; turn it off to keep them for accessibility.

## Free, on your own computer: yt-dlp

```
yt-dlp --skip-download --write-auto-subs --sub-langs en --sub-format vtt "https://www.youtube.com/watch?v=aircAruvnKk"
```

This asks for the automatic captions; use `--write-subs` for the ones uploaded by the creator. It works well for a few videos from a home connection. From a server, YouTube may ask it to sign in to confirm it is not a bot.

The raw file repeats lines: in automatic captions, each line appears when it is spoken, in a 10 ms cue, and above the next line. On 23 December 2026, one 19-minute video with automatic captions gave 10,041 words as downloaded and 3,365 once cleaned. YouTube Transcript for AI removes these repeats before it writes the text, SRT and VTT.

## 3. Save the files from the API

```
curl -s -X POST "https://api.apify.com/v2/acts/plainprobe~youtube-transcript-ai/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"videos": ["https://www.youtube.com/watch?v=jNQXAC9IVRw"], "includeSrt": true}' \
  | jq -r '.[] | select(.status=="ok") | .srt' > video.srt
```

For several videos, loop over the records and write one file per `videoId`.

## 4. Only part of a video

`startTime` and `endTime` (for example `"1:30"` and `"4:00"`) cut the transcript, segments and subtitle files to that range, which is handy for clips and Shorts made from a longer video.

## Limits to keep in mind

- Subtitles belong to the video's creator: reuse them for accessibility, study or your own edits, and ask before republishing.
- Automatic captions are speech recognition: names and technical terms may be misheard, and some languages come without punctuation.
- Videos without any caption track (often music and some Shorts) have nothing to download.

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Official references

- [WebVTT, by the W3C](https://www.w3.org/TR/webvtt1/): the caption format, cue by cue.
- [YouTube Data API: captions.download](https://developers.google.com/youtube/v3/docs/captions/download): the official method and the permissions it needs.

## Frequently asked questions

**Why does every line appear two or three times in my YouTube subtitle file?**

Automatic captions scroll, so the file stores each line when it is spoken, once more in a 10 ms cue, and again above the next line. Skip the cues shorter than 0.02 seconds and ignore the first line of the others. Do not simply keep each line once: a chorus or a repeated answer would disappear.

**How do I download YouTube subtitles as an SRT file?**

YouTube Studio lets you download captions only for your own videos. For any public video, use a tool that reads the caption track and writes it as SRT: with Plainprobe YouTube Transcript for AI, set includeSrt to true and each video record gets an srt field holding the whole file.

**What is the difference between SRT and VTT?**

Both are plain-text subtitle files with numbered or timed cues. SRT uses commas in timestamps (00:01:02,500) and is read by most video players and editors; WebVTT (.vtt) starts with a WEBVTT line, uses dots (00:01:02.500) and is the format of the HTML5 track element on the web.

**Can I download subtitles for a whole playlist or channel?**

Yes: pass the playlist or channel URL instead of a video URL and set maxVideosPerSource (up to 1,000). Each video comes back as one record with its own srt and vtt strings; videos without captions are marked and not charged.

**Can I get the subtitles in another language?**

Set preferredLanguages to the languages you want, in order. If a video has no track in those languages, translateTo asks YouTube for its own translation, which YouTube usually refuses; the record then holds the original text and translationStatus says translation_failed.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
