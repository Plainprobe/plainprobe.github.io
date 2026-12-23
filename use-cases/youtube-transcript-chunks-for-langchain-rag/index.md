Source: https://plainprobe.github.io/use-cases/youtube-transcript-chunks-for-langchain-rag/

Updated 23 December 2026

# YouTube Transcript Chunks for LangChain or LlamaIndex RAG

Feeding a raw transcript to a text splitter loses the timestamps, so your RAG answers cannot link to the moment in the video. Chunks should keep start, end and chapter as metadata.

[Try it now on Apify](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-chunks-for-langchain-rag) YouTube Transcript for AI: RAG Chunks, Chapters, SRT · $0.002 per one video whose transcript was returned · failed items are free

## How to do it, step by step

1. Paste the video URLs; keep **RAG chunks** on.
2. Set **Chunk size (characters)** (1,000 to 1,500 suits most embedding models).
3. For each item, turn every chunk into a document: `page_content = chunk.text`, metadata = `videoId`, `start`, `end`, `chapter`.
4. Each chunk also has a `url` that opens the video at the chunk's first second, for citations.

```
from langchain_core.documents import Document
docs = [Document(page_content=c["text"],
                 metadata={"source": f"https://youtu.be/{v['videoId']}?t={int(c['start'])}", "chapter": c["chapter"]})
        for v in items if v["status"] == "ok" for c in v["chunks"]]
```

### Check that a transcript is complete before you index it

A transcript that stops early raises no error. Each item has `durationSeconds` and timed `segments`, which is enough to check it (keep **Timestamped segments** on):

```
def coverage_and_gap(video):
    end = gap = 0
    for s in video["segments"]:
        gap = max(gap, s["start"] - end)
        end = max(end, s["start"] + s["dur"])
    return end / video["durationSeconds"], gap

for video in items:
    if video["status"] != "ok":
        continue
    coverage, gap = coverage_and_gap(video)
    if coverage < 0.90:
        print("captions stop early, look before indexing:", video["videoId"])
    elif gap > 60:
        print(f"no captions for {gap:.0f} s, index it but remember the gap:", video["videoId"])
```

We ran this on 484 videos from our own test runs, which are not a random sample. 4 had coverage under 0.90 and 17 had a gap of more than a minute. Two transcripts were really incomplete, both uploaded by the creator: a 6-hour Python course whose captions stop at 5 h 05, and a 12-minute tutorial with 7 minutes without text. The second one passes the coverage test, because one credit line appears in the last second: check both numbers.

The exact input used for the example below:

```
{
  "videos": [
    "https://www.youtube.com/watch?v=wjZofJX0v4M"
  ],
  "includeChunks": true,
  "chunkMaxChars": 1000,
  "includeSegments": false
}
```

## Real result

Run `b08zT1Y5M5ZmpiyXc` on 2026-12-05: status SUCCEEDED, 1 item(s), 4.3 s of run time. Output shortened for reading (long text cut with “…”).

The 27-minute video gave 35 chunks of at most 1,000 characters; each chunk carries its start and end time and its chapter (first chunk: “Predict, sample, repeat”).

```
[
  {
    "videoId": "wjZofJX0v4M",
    "title": "Transformers, the tech behind LLMs | Deep Learning Chapter 5",
    "wordCount": 5137,
    "chunks": [
      {
        "index": 0,
        "start": 0,
        "end": 54.183,
        "chapter": "Predict, sample, repeat",
        "text": "The initials GPT stand for Generative Pretrained Transformer. So that first word is straightforward enough, these are bots that generate new text. Pretrained refers to how the model went through a process of learning from a massive amount of data, and the prefix insinuates that there's more room to …",
        "charCount": 963,
        "url": "https://www.youtube.com/watch?v=wjZofJX0v4M&t=0s"
      },
      {
        "index": 1,
        "start": 54.183,
        "end": 107.551,
        "chapter": "Predict, sample, repeat",
        "text": "producing synthetic speech just from text. All those tools that took the world by storm in 2022 like DALL-E and Midjourney that take in a text description and produce an image are based on transformers. Even if I can't quite get it to understand what a pi creature is supposed to be, I'm still blown …",
        "charCount": 967,
        "url": "https://www.youtube.com/watch?v=wjZofJX0v4M&t=54s"
      },
      "… 33 more"
    ]
  }
]
```

[Try it now with your own input](https://apify.com/plainprobe/youtube-transcript-ai?utm_source=plainprobe.github.io&utm_medium=use-case&utm_campaign=youtube-transcript-chunks-for-langchain-rag)

## Frequently asked questions

**Why not split the text myself?**

You can, but you lose the timing of each passage. The Actor builds chunks from the timed captions and keeps start, end, chapter and a deep link per chunk.

**Which chunk size should I use?**

Around 1,000 characters (roughly 200 tokens) works well for retrieval; use larger chunks if your model has a long context and you retrieve few chunks.

**Does it work with LlamaIndex?**

Yes: build TextNode objects with the same text and metadata.

## Related guides and tools

- [Get a YouTube Transcript in Python (with Timestamps)](https://plainprobe.github.io/use-cases/youtube-transcript-in-python/)
- [Split a PDF into Chunks for a Vector Database](https://plainprobe.github.io/use-cases/pdf-chunks-for-a-vector-database/)
- [Convert a Web Page to Markdown for RAG (Main Content Only)](https://plainprobe.github.io/use-cases/web-page-to-markdown-for-rag/)
- [YouTube Transcript for AI: RAG Chunks, Chapters, SRT: features, benchmark and prices](https://plainprobe.github.io/tools/youtube-transcript-for-ai/)

Comparing options? [Supadata alternative](https://plainprobe.github.io/alternatives/supadata-alternative/).
