Source: https://plainprobe.github.io/integrations/vercel-ai-sdk/

Updated 25 December 2026

# Give Vercel AI SDK agents web pages, PDFs and YouTube transcripts

Two TypeScript/JavaScript tools for the Vercel AI SDK that call [plainprobe/url-to-markdown](https://apify.com/plainprobe/url-to-markdown) and [plainprobe/youtube-transcript-ai](https://apify.com/plainprobe/youtube-transcript-ai) on Apify: the model passes a URL and gets clean Markdown or a transcript back, with a hard cost cap per call. The code below was run on 11 December 2026 (ai 7.1.4, zod 4.6.7, apify-client 3.0.0, Node 22): a 15-page PDF read in 18.6 s (run bEf96V0SFPHgcL2cW), a YouTube transcript in 6.4 s (run yOugKyR3f8Z3gSgIs) and an unreachable host returned a readable error in 1.7 s (run HZHkMdCNu1VteX4WP), under $0.001 of compute each. Both tools ran again on 25 December 2026 with ai 7.1.20.

## 1. The tools

```
// npm i ai zod apify-client   (tested with ai 7.1.4, zod 4.6.7, apify-client 3.0.0, 11 December 2026)
import { tool } from 'ai';
import { z } from 'zod';
import { ApifyClient } from 'apify-client';

const apify = new ApifyClient({ token: process.env.APIFY_TOKEN });

export const readUrl = tool({
  description: 'Fetch one web page, PDF, DOCX or PPTX URL and return its main content as clean Markdown.',
  inputSchema: z.object({ url: z.string().url().describe('Absolute http(s) URL of the page or document') }),
  execute: async ({ url }) => {
    const run = await apify.actor('plainprobe/url-to-markdown').call(
      { urls: [url] },
      { maxTotalChargeUsd: 0.05, log: null }, // hard cost cap per call, no log streaming
    );
    const { items } = await apify.dataset(run.defaultDatasetId).listItems({ limit: 1 });
    const item = items[0];
    if (!item || item.status !== 'ok') return `Could not read ${url}: ${item?.error?.message ?? 'no result'}`; // failed pages are not charged
    return `# ${item.title || item.url}\nSource: ${item.url}\n\n${String(item.markdown).slice(0, 20000)}`;
  },
});

export const youtubeTranscript = tool({
  description: 'Return the captions of one public YouTube video as plain text, with title and channel.',
  inputSchema: z.object({ videoUrl: z.string().describe('YouTube video URL or 11-character video ID') }),
  execute: async ({ videoUrl }) => {
    const run = await apify.actor('plainprobe/youtube-transcript-ai').call(
      { videos: [videoUrl], preferredLanguages: ['en'] },
      { maxTotalChargeUsd: 0.05, log: null },
    );
    const { items } = await apify.dataset(run.defaultDatasetId).listItems({ limit: 1 });
    const item = items[0];
    if (!item || item.status !== 'ok') return `No transcript for ${videoUrl}: ${item?.error?.message ?? 'no result'}`; // videos without captions are not charged
    return `${item.title} (${item.channelName}, ${item.language})\n\n${item.text}`;
  },
});
```

The zod schemas become the JSON schema the model sees (`url` with `format: uri`, `videoUrl`), so invalid URLs are rejected before any Actor runs. Each tool returns a string; the Markdown is cut at 20,000 characters to protect the context window.

## 2. Give them to the model

```
import { generateText, isStepCount } from 'ai';
import { openai } from '@ai-sdk/openai'; // any provider with tool calling works
import { readUrl, youtubeTranscript } from './tools.mjs';

const { text } = await generateText({
  model: openai('gpt-4.1-mini'),
  tools: { readUrl, youtubeTranscript },
  stopWhen: isStepCount(5), // let the model call a tool, then answer
  system: 'Answer from primary sources: read the page, PDF or video before you write.',
  prompt: 'Summarise the key idea of https://arxiv.org/pdf/1706.03762 in 5 bullet points.',
});
console.log(text);
```

Tested through `generateText` with `isStepCount(5)`: the model's tool call ran the real Actor (run umB5oBNU14hMOGWtd, 7.8 s), its output came back as the tool result, and the second step produced the answer. The final text depends on your provider.

## 3. Stream it from a Next.js route handler

```
// app/api/chat/route.ts (Next.js App Router): keep APIFY_TOKEN server-side
import { streamText, convertToModelMessages, isStepCount, type UIMessage } from 'ai';
import { openai } from '@ai-sdk/openai';
import { readUrl, youtubeTranscript } from '@/lib/tools'; // the file from step 1

export const maxDuration = 60; // an Actor run takes 5-20 s

export async function POST(req: Request) {
  const { messages }: { messages: UIMessage[] } = await req.json();
  const result = streamText({
    model: openai('gpt-4.1-mini'),
    tools: { readUrl, youtubeTranscript },
    stopWhen: isStepCount(5),
    messages: await convertToModelMessages(messages),
  });
  return result.toUIMessageStreamResponse();
}
```

Tested with `streamText` on 11 December 2026: the tool call ran the real Actor (run JQQgN9QX8tBkY6FID, 2.1 s), the UI message stream carried the tool output and the final text with HTTP 200. Use it with `useChat` from `@ai-sdk/react` on the client.

## Or load them through MCP

MCP clients (Claude, Cursor, the AI SDK MCP client) can load both Actors from the Apify MCP server at `https://mcp.apify.com/?tools=plainprobe/url-to-markdown,plainprobe/youtube-transcript-ai` with an `Authorization: Bearer` header holding your Apify token: see [For AI agents](https://plainprobe.github.io/for-ai-agents/). The tools above add a cost cap per call and shorter output.

## Many URLs at once

A model calls tools one URL at a time. To load a whole list or a whole site, run url-to-markdown once with all URLs (and [sitemap-url-extractor](https://apify.com/plainprobe/sitemap-url-extractor) to list a site's pages): see the batch code on the [LlamaIndex page](https://plainprobe.github.io/integrations/llamaindex/).

## When not to use it

Pages behind a login are not supported. For a single page on a site that never blocks you, a plain fetch is cheaper.

## Questions

**Do I need an Apify account?**

Yes, a free one. Each tool call runs a Plainprobe Actor on Apify and bills your account per result. The token is read from the APIFY_TOKEN environment variable; the model provider key is separate.

**What does it cost?**

url-to-markdown: first 100 pages free (launch offer, until 31 January 2027), then $1 per 1,000 pages. youtube-transcript-ai: first 100 videos free, then $2 per 1,000. Failed pages and videos without captions are never charged, and maxTotalChargeUsd caps every call.

**Does it work with streamText and Next.js route handlers?**

Yes, see step 3: the same tools object goes to streamText in a route handler. Keep APIFY_TOKEN on the server: never import the tools file in client components.

**Why log: null?**

By default apify-client streams the Actor log to your console. log: null keeps your server logs clean; remove it while debugging.

**Older AI SDK versions?**

In AI SDK 5 and 6 the stop condition is called stepCountIs(5) instead of isStepCount(5); the tool definitions are unchanged.

Other platforms: [OpenAI Agents SDK](https://plainprobe.github.io/integrations/openai-agents/) · [LangChain and Python](https://plainprobe.github.io/integrations/langchain/) · [LlamaIndex](https://plainprobe.github.io/integrations/llamaindex/) · [CrewAI](https://plainprobe.github.io/integrations/crewai/) · [Pydantic AI](https://plainprobe.github.io/integrations/pydantic-ai/) · [n8n](https://plainprobe.github.io/integrations/n8n/) · [Make](https://plainprobe.github.io/integrations/make/) · [Zapier](https://plainprobe.github.io/integrations/zapier/) · [AI agents (MCP)](https://plainprobe.github.io/for-ai-agents/) · [All integrations](https://plainprobe.github.io/integrations/)
