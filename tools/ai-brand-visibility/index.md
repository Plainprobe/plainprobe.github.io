Source: https://plainprobe.github.io/tools/ai-brand-visibility/

Updated 23 December 2026

Launching soon

# AI Brand Visibility Tracker: ChatGPT, Perplexity, Gemini

Launching on the Apify Store soon[Use it from an AI agent](https://plainprobe.github.io/tools/ai-brand-visibility/#for-ai-agents)

Plainprobe AI Brand Visibility Tracker is a pay-per-answer tool on the Apify platform that sends your buyers' questions to the official APIs of OpenAI (with web search), Perplexity Sonar, Gemini (with Google Search grounding) and Claude (with web search), using your own API keys, and returns one JSON row per answer: whether your brand is mentioned, its position among the competitors you list, the competitors mentioned, the sources cited with their domains, and a simple explained sentiment label. Each run also produces a share-of-voice report per engine and the questions where only competitors are mentioned. It costs $0.003 per analysed answer plus $0.01 per report; failed calls are free. API answers can differ from what the consumer chat apps show.

## What does AI Brand Visibility Tracker return?

AI Brand Visibility Tracker returns one JSON item per answer, with every field always present (null when unknown) and typed, uncharged errors for failures. The table lists what each result contains.

| Official APIs only | OpenAI Responses with web search, Perplexity Sonar, Gemini with Google Search grounding, Claude with web search; no scraping of chat apps |
| --- | --- |
| Per-answer analysis | brand mentioned, position, competitors, cited sources and domains, own-domain citation, snippet, sentiment with its reason |
| Share-of-voice report | mention rate and average position per engine, top cited domains, questions lost to competitors |
| Monitor mode | compare with the previous run, with an HTTPS webhook (public addresses only) |
| Your keys stay yours | secret inputs, sent only to the provider, never logged or written to the output |
| Typed errors | INVALID_API_KEY, QUOTA_EXCEEDED, RATE_LIMITED, TIMEOUT: free rows, partial results kept |

## When should you use it, and when not?

Use it for checking whether AI assistants recommend your product for key buyer questions and similar jobs; do not use it for reproducing what a logged-in user sees in the ChatGPT or Gemini apps.

- Checking whether AI assistants recommend your product for key buyer questions
- Tracking share of voice against named competitors, per engine, over time
- Finding which websites AI assistants cite in your category

### When not to use it

- Reproducing what a logged-in user sees in the ChatGPT or Gemini apps
- Running without any provider API key
- Generating content or rankings for search engines

## How much does it cost?

$0.003 per answer (one successful answer from one engine), paid per result on the Apify platform with no subscription; failed items are not charged.

| Event | When | Price |
| --- | --- | --- |
| `answer_analysed` | One successful answer from one engine | **$0.003** |
| `report` | One report per run | **$0.01** |

Failed calls are free. 25 questions on 4 engines cost $0.31, plus each provider's own API usage on your keys.

## What do the input and output look like?

The input is a small JSON object like the one below; each result is one JSON item in the run's dataset.

### Input

```
{
  "brand": "Plausible",
  "brandDomain": "plausible.io",
  "competitors": [
    "Fathom",
    "Matomo",
    "Google Analytics"
  ],
  "questions": [
    "What is the best privacy-friendly alternative to Google Analytics?"
  ],
  "engines": [
    "gemini"
  ],
  "geminiApiKey": "<your key>"
}
```

### Output (one item per result, shortened)

```
{
  "engine": "gemini",
  "question": "What is the best privacy-friendly alternative to Google Analytics?",
  "ok": true,
  "analysis": {
    "brandMentioned": true,
    "brandPosition": 3,
    "competitorsMentioned": [
      {
        "name": "Google Analytics",
        "position": 1,
        "count": 1
      },
      {
        "name": "Matomo",
        "position": 2,
        "count": 1
      },
      {
        "name": "Fathom",
        "position": 4,
        "count": 1
      }
    ],
    "brandDomainCited": true,
    "sentiment": {
      "label": "positive",
      "reason": "positive words: recommend"
    }
  }
}
```

## How do I call it from code, an AI agent or n8n?

Call the Apify API with your token, connect an MCP client to the Apify MCP server, or import the ready n8n workflow.

**API** (returns the results directly):

```
curl -X POST "https://api.apify.com/v2/acts/plainprobe~ai-brand-visibility-tracker/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H "Content-Type: application/json" \
  -d '{"brand": "Plausible", "brandDomain": "plausible.io", "competitors": ["Fathom", "Matomo", "Google Analytics"], "questions": ["What is the best privacy-friendly alternative to Google Analytics?"], "engines": ["gemini"], "geminiApiKey": "<your key>"}'
```

**AI agents (MCP)**: this Actor is retired and is not offered as an MCP tool. See [For AI agents](https://plainprobe.github.io/for-ai-agents/) for the current tools.

**No-code**: Make or Zapier through their Apify integrations (Run Actor, then Get dataset items): [setup in 3 steps](https://plainprobe.github.io/integrations/).

**Code and agents**: LangChain `ApifyActorsTool`, CrewAI or plain Python with `apify-client`: [tested examples](https://plainprobe.github.io/integrations/langchain/).

## What do people often ask?

**Why do I need my own API keys?**

Answers come from each provider's official API, billed by the provider. A free Gemini key from Google AI Studio is enough to start.

**Are the answers the same as in the ChatGPT app?**

Not exactly: the API uses the same model families without user history or personalisation. Repeat each question 2 or 3 times to smooth out variation.

**Can I track it every week?**

Yes: set a monitor name, schedule the run, and add a webhook to receive the changes.

Launching on the Apify Store soon
