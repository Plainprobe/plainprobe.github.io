Source: https://plainprobe.github.io/guides/youtube-transcript-api-pricing/

[By Plainprobe](https://plainprobe.github.io/about/) · Updated 23 December 2026

# YouTube Transcript API Pricing: 10 Options Compared (2026)

[Try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site)

For 10,000 YouTube transcripts a month, the hosted services we checked on 23 December 2026 cost between about $18 and $47: TranscriptAPI $18 on annual billing, Scrape Creators $18.80 of a $47 credit pack, our own Actor $19 with the Apify Starter plan, Supadata $47. The open-source youtube-transcript-api library is free, but usually needs a paid proxy on a cloud server.

## Monthly cost by volume

Lowest published way to buy each volume, before tax. One of these options is ours: Plainprobe.

| Option | 1,000 a month | 10,000 a month | 100,000 a month |
| --- | --- | --- | --- |
| [youtube-transcript-api](https://github.com/jdepoix/youtube-transcript-api), your own computer | $0 | $0, if YouTube does not block you | Proxy needed, price varies |
| [TranscriptAPI](https://transcriptapi.com/pricing), annual billing | $4.50 | $18 | $153 |
| TranscriptAPI, monthly billing | $5 | $27.50 | $252.50 |
| [Scrape Creators](https://scrapecreators.com/pricing), credits that do not expire | $1.88 of a $47 pack | $18.80 of a $47 pack | $99.40 of a $497 pack |
| [Supadata](https://supadata.ai/pricing) | $15 | $47 | $187 |
| [Plainprobe on Apify](https://plainprobe.github.io/tools/youtube-transcript-for-ai/) | $2, inside Apify's free $5 | $19 (Starter plan, $18 used) | $199 (Scale plan, $160 used) |

If price is your only criterion, we are not the cheapest at any of these volumes.

## How each figure was worked out

- **TranscriptAPI**: 1,000 credits in the plan ($5 monthly, or $54 a year), then $2.50 per 1,000 extra credits, $1.50 on the annual plan. One successful request is one credit.
- **Scrape Creators**: $47 for 25,000 credits, $497 for 500,000, counted at one credit per transcript, which its page gives as the cost of most requests. You pay for the whole pack at the start.
- **Supadata**: one credit per transcript. For 1,000 we took Basic ($5 a month billed yearly, 300 credits) plus one recharge of 1,000 credits at $10; for 10,000, Mega at $47 for 30,000 credits. For 100,000 we took Mega plus 70,000 extra credits at $10 per 5,000, which is cheaper than the $297 Giga plan.
- **Plainprobe**: $2 per 1,000 on Apify's free plan, $1.80 on Starter, $1.60 on Scale. The [Apify plan](https://apify.com/pricing) price is prepaid usage, and what is left can run other Actors. The start fee, a fraction of a cent per run, is not counted.

## Other Actors on Apify

Apify hosts many transcript Actors, each with its own price. List prices per 1,000 transcripts on the free plan, read from the Apify API on 23 December 2026. We did not test how reliable they are.

| Actor | Per 1,000 |
| --- | --- |
| `supreme_coder/youtube-transcript-scraper` | $1.00 |
| `codepoetry/youtube-transcript-ai-scraper` | $1.00, plus $0.0025 per run |
| `plainprobe/youtube-transcript-ai` (ours) | $2.00 |
| `johnvc/YoutubeTranscripts`, the most used | $2.76 |
| `karamelo/youtube-transcripts` | $7.00 |
| `pintostudio/youtube-transcript-scraper` | $10.00 |

Apify's free plan includes $5 of usage a month, then stops until the next month or an upgrade. That is about 2,500 transcripts at $2 per 1,000.

## What the price per transcript hides

- **Videos without captions.** Ask whether an empty answer is charged. We do not charge it. Scrape Creators says that most of its endpoints do charge a credit for an empty result. The Supadata pricing page does not say.
- **Speech recognition.** If your videos have no captions, you need a service that listens to the audio. Supadata does, at 2 credits per minute. Plainprobe does not.
- **Unused credits.** Supadata's monthly credits do not roll over. Scrape Creators' do not expire.
- **Listing a channel.** TranscriptAPI counts one credit per page of a channel or playlist. With Plainprobe, only returned transcripts count.
- **Repeats.** If you check the same channel every day, look for a memory of videos already read, or keep your own list, so that you do not pay twice.

## Which one to choose

- **A few videos from your own computer:** the free library.
- **A steady volume, one simple endpoint:** TranscriptAPI on annual billing.
- **Irregular volume, or other social networks too:** Scrape Creators.
- **Videos without captions:** Supadata.
- **Whole channels, text cut into chunks with a link to the second, or a workflow already on Apify, n8n or MCP:** [Plainprobe YouTube Transcript for AI](https://plainprobe.github.io/tools/youtube-transcript-for-ai/).

On a server, read first [why the free library gets blocked](https://plainprobe.github.io/guides/youtube-transcript-api-blocked/).

## Method

Prices were read on each vendor's public pricing page and in the public Apify API on 23 December 2026. Prices change: check the linked page before you decide. We compared prices only, not speed or success rate.

## Connect it to your agent or code

Copy-paste setup for [MCP (Claude, Cursor)](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#mcp), [Python](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#python), [HTTP](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#http) and [n8n](https://plainprobe.github.io/tools/youtube-transcript-for-ai/#n8n), or [try YouTube Transcript for AI on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=site).

## Official references

- [YouTube Data API: captions.download](https://developers.google.com/youtube/v3/docs/captions/download): the official method and the permissions it needs.

## Frequently asked questions

**Is there a free YouTube transcript API?**

The open-source youtube-transcript-api library is free and works well from a home connection. TranscriptAPI and Supadata give 100 free credits (Supadata every month), and Apify's free plan includes $5 of usage a month.

**Does the official YouTube Data API return transcripts?**

Not for other people's videos: downloading a caption track requires permission to edit the video's captions, says Google's documentation.

**What is the cheapest hosted option for 10,000 transcripts a month?**

Among the services compared here on 23 December 2026, TranscriptAPI on annual billing, at $18 a month. Scrape Creators comes to $18.80, but you buy a $47 pack of credits first.

## Related tool

- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing with paid tools? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
