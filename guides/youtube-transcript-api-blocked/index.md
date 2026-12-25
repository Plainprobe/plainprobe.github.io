Source: https://plainprobe.github.io/guides/youtube-transcript-api-blocked/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 25 December 2026

# youtube-transcript-api: Fix RequestBlocked and IpBlocked

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

youtube-transcript-api raises RequestBlocked or IpBlocked when YouTube refuses requests from cloud IP addresses, which is why the same script works locally and fails on AWS, Google Cloud, Azure or a CI runner. There are two fixes: route the library through rotating residential proxies, or call a hosted transcript API that handles the network side, such as Plainprobe YouTube Transcript for AI on Apify ($0.002 per transcript).

## 1. What the error means

`youtube-transcript-api` is a popular open-source Python library that reads YouTube's caption data directly, without an API key. Its own error text gives two causes: too many requests from your address, or an address that belongs to a cloud provider. In version 1.2.6 (3 December 2026) `IpBlocked` is a subclass of `RequestBlocked`, so `except RequestBlocked` catches both.

## 2. How often it happens (measured)

On 23 December 2026 we ran version 1.2.6 without a proxy on one cloud machine: 10 well-known videos, three rounds.

| Method | Result |
| --- | --- |
| Library, cloud machine, no proxy | 28 of 30 requests refused; one video passed in rounds 2 and 3 |
| Plainprobe Actor, same 10 videos, one run | 10 of 10 returned in 20.6 s (run ZqTkCoNoAOtGiGp07) |

This is one machine on one day. The library with a proxy was not measured. On a larger batch our Actor is not perfect either: 92.9 % of 560 videos came back; the others are reported with a status and not charged.

## 3. Fix A: give the library a proxy

The library accepts a proxy configuration:

```
from youtube_transcript_api import YouTubeTranscriptApi
from youtube_transcript_api.proxies import GenericProxyConfig, WebshareProxyConfig

# Any rotating residential proxy
api = YouTubeTranscriptApi(proxy_config=GenericProxyConfig(
    http_url="http://USER:PASS@HOST:PORT", https_url="http://USER:PASS@HOST:PORT"))

# Or Webshare: retries on a new address when YouTube refuses (10 times by default)
api = YouTubeTranscriptApi(proxy_config=WebshareProxyConfig(
    proxy_username="USER", proxy_password="PASS"))

segments = api.fetch("dQw4w9WgXcQ", languages=["en"]).to_raw_data()
```

The class and argument names were checked against version 1.2.6; we did not run it with a paid proxy. You pay for the proxy and look after the library's updates. Its error text also mentions logging in with cookies, and advises against it: YouTube may ban the account.

With `WebshareProxyConfig`, a refusal with HTTP 429 surfaces as `requests.exceptions.RetryError`, not `IpBlocked` (version 1.2.6, reproduced with simulated responses; [issue 647](https://github.com/jdepoix/youtube-transcript-api/issues/647)). Catch both, as in the next section.

## 4. Fix B: keep the library, fall back to a hosted API

This function tries the free library first and calls [Plainprobe YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) only when YouTube refuses. We ran both branches.

```
from youtube_transcript_api import YouTubeTranscriptApi, RequestBlocked
from requests.exceptions import RetryError
import os, requests
API = "https://api.apify.com/v2/acts/plainprobe~youtube-transcript-ai/run-sync-get-dataset-items"

def transcript(video_id):
    try:
        return YouTubeTranscriptApi().fetch(video_id, languages=["en"]).to_raw_data()
    except (RequestBlocked, RetryError):  # IpBlocked is a subclass; RetryError: HTTP 429 behind Webshare
        r = requests.post(API, headers={"Authorization": f"Bearer {os.environ['APIFY_TOKEN']}"},
                          json={"videos": [video_id], "preferredLanguages": ["en"]}, timeout=300)
        r.raise_for_status()
        item = r.json()[0]
        if item["status"] != "ok":
            raise RuntimeError(f"{video_id}: {item['status']}")
        return [{"text": s["text"], "start": s["start"], "duration": s["dur"]} for s in item["segments"]]

print(transcript("dQw4w9WgXcQ")[0])
```

The Actor names the length of a segment `dur`; the last line renames it to the library's `duration`, so the rest of your code does not change. You need an Apify token in `APIFY_TOKEN`.

## Node.js: “Transcript is disabled on this video” can mean your server is blocked

The npm package `youtube-transcript` does not always say that YouTube refused it. On 23 December 2026, on one cloud machine, we asked for three videos that all have captions:

| Package | Answer from the blocked machine |
| --- | --- |
| `youtube-transcript` 1.3.1 | “Transcript is disabled on this video” |
| `youtube-transcript-plus` 2.0.5 | “No transcripts are available for the video” |
| `youtube-caption-extractor` 1.10.3 | “Sign in to confirm you're not a bot” |

Test your server with a video you know has captions, such as `jNQXAC9IVRw`:

```
import { fetchTranscript } from 'youtube-transcript';

const server = await fetchTranscript('jNQXAC9IVRw').then(() => 'unknown', () => 'probably blocked');
console.log(server);
```

If it fails too, suspect your address, not the video: do not store “no transcript”. If it passes, you still do not know, because a machine can be refused for one video and served for another in the same minute. Ask for the failing video again several times, later, before you store anything. The same two fixes apply: a rotating residential proxy, or a hosted API.

## 5. What you gain beyond single videos

- Playlists, channels (newest first) and YouTube searches as input, up to 1,000 videos per source.
- The transcript in the language actually spoken, with a fallback flag when your preferred language is missing.
- A `status` per video: videos without captions, private or removed videos are reported and not charged.

## When to keep the library

For a script on your own computer, a handful of videos, or a residential connection, the open-source library is free and works well. A hosted API pays off when the code runs on a server, in a scheduled job or inside an AI agent. See [what each hosted option costs](https://plainprobe.github.io/guides/youtube-transcript-api-pricing/).

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Official references

- [YouTube Data API: captions.download](https://developers.google.com/youtube/v3/docs/captions/download): the official method and the permissions it needs.
- [YouTube Help: automatic captioning](https://support.google.com/youtube/answer/6373554): why quality varies and when captions are missing.

## Frequently asked questions

**Why does youtube-transcript-api fail on my server?**

YouTube blocks many requests that come from cloud and data-centre IP addresses (AWS, Google Cloud, Azure and similar). The open-source library then raises RequestBlocked or IpBlocked, even though the same code works on your laptop.

**How do I fix RequestBlocked in youtube-transcript-api?**

The library's own documentation suggests routing requests through rotating residential proxies. The alternative is a hosted transcript API that manages the network side for you, such as an Apify Actor called over HTTP.

**Why do I get RetryError "too many 429 error responses"?**

YouTube is refusing your proxy's addresses. With WebshareProxyConfig, version 1.2.6 of the library retries, then raises requests.exceptions.RetryError instead of IpBlocked. Treat it as a block, not as a missing transcript.

**Why does youtube-transcript say the transcript is disabled when the video has captions?**

From a server, that message can hide a refusal by YouTube. Try a video you know has captions: if it fails too, your server's address is probably blocked. If it passes, ask for the failing video again later before you conclude.

**Is there a youtube-transcript-api alternative for production?**

Plainprobe YouTube Transcript for AI is an Apify Actor called with one HTTP request; it returns the text, timestamped segments, chapters, RAG chunks and metadata at $0.002 per transcript, and it also accepts playlists, channels and searches.

**Does it work from n8n, LangChain or an AI agent?**

Yes: it is a plain HTTPS endpoint, and it is also exposed as a tool through the Apify MCP server, so Claude, Cursor and other MCP clients can call it directly.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
