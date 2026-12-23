# Herogpu Router (formerly ZeroGPU Router)

**Cut your OpenClaw agent's inference costs.** Route your AI tasks (summarize, classify, extract JSON, speech, short chat) to open-weight and small language models instead of burning frontier-model tokens. Our APIs are OpenAI-compatible and pay-as-you-go.

[![Website](https://img.shields.io/badge/website-herogpu.com-22c55e)](https://herogpu.com/)
[![Dashboard](https://img.shields.io/badge/dashboard-platform.herogpu.com-3b82f6)](https://platform.herogpu.com)
[![Docs](https://img.shields.io/badge/docs-docs.herogpu.com-8b5cf6)](https://docs.herogpu.com)
[![OpenAI compatible](https://img.shields.io/badge/API-OpenAI--compatible-000000)](https://docs.herogpu.com/api-reference/chat-completions)
[![Pricing](https://img.shields.io/badge/pricing-pay--as--you--go-f59e0b)](https://docs.herogpu.com/docs/model-catalog)
[![License](https://img.shields.io/badge/license-MIT-eab308)](https://github.com/zerogpu/zerogpu-router/blob/main/LICENSE)

`#cost-optimization` `#model-routing` `#open-weight-models` `#small-language-models` `#classification` `#pii-redaction` `#summarization` `#openai-compatible`

---

## What it does

Your OpenClaw agent keeps doing the heavy reasoning. Routine tasks get offloaded to herogpu's open-weight and small models, typically **100–1000× cheaper per call**.

Our open-weight models are the most cost-effective on the market right now. You'll find models here you won't see anywhere else, and we add roughly one a day.

- **39 task-specific skills:** `zerogpu-summarize`, `classify-iab`, `extract-json`, `zerogpu-transcribe`, and more
- **Nothing to host or register:** each skill shells out to the local `zerogpu` CLI through the agent's `exec` tool
- **Unaffected by CLI model updates:** each skill names its own model and calls the CLI's model-agnostic `chat_completions`, `moderations`, or `embeddings` command
- **Savings you can see:** every call logs its model, usage, and a real dollar figure
- **OpenAI-compatible, pay-as-you-go:** no commitments, no idle GPU cost

## Quickstart

Get an API key at [platform.herogpu.com](https://platform.herogpu.com), then:

```bash
# 1. Install the CLI the skills shell out to (3.8.0 or newer)
npm install -g zerogpu-cli@latest

# 2. Log in (prompts for your API key)
zerogpu login

# 3. Install the plugin
openclaw plugins install clawhub:zerogpu-router
```

> Every skill shells out to the `zerogpu` CLI, so install it globally and run a one-time
> `zerogpu login` before using the plugin. The skills need **3.8.0 or newer**, the release
> that added the `chat_completions`, `moderations`, and `embeddings` commands; on an older
> CLI they fail with `error: unknown command 'chat_completions'`. In sandboxed/Docker agents,
> make sure `zerogpu` is available inside the container.

## Try it

Ask your agent in plain language. It picks the right skill, shells out to the local `zerogpu` CLI (which **sends your text to herogpu's hosted API** for inference, instead of using the host model), and replies with the result plus a savings line. The replies below are illustrative: the models are small, so output is concise and a little mechanical.

> **Your input leaves your machine.** These skills transmit the text you give them to herogpu's third-party service. See [Data & privacy](#data--privacy) below before feeding them anything sensitive. Because the agent can pick these skills from plain-language requests, decide up front what you're comfortable routing off-box.

**Summarize** a meeting recap:

```text
summarize this: Team, quick recap of today's sync. We agreed to push the mobile
checkout redesign to the March release because the payments integration slipped a
sprint. QA flagged two blocker bugs on Android that engineering will prioritize
this week. Marketing still wants the new pricing page live before the end of the
quarter, so we will revisit scope on Thursday. Please update your tickets before
standup tomorrow.
```

Reply:

```text
mobile checkout redesign pushed to march release, payments integration slipped a
sprint. qa flagged two android blocker bugs, engineering to fix this week.
marketing wants pricing page live by end of quarter, scope revisited thursday.
update tickets before standup.

model: llama-3.1-8b-instruct-fast · 78 tokens in / 41 out
💰 ZeroGPU savings so far: ≈ $2 (18,730 frontier-model tokens offloaded)
```

**Classify** a support ticket against your own labels:

```text
classify this support ticket as billing, bug, feature-request, or account:
"I was charged twice for my October subscription, and the second charge is a
different amount than my plan. Please refund the duplicate and explain the
difference."
```

Reply:

```text
[
  { "label": "billing",         "score": 0.94 },
  { "label": "account",         "score": 0.29 },
  { "label": "bug",             "score": 0.07 },
  { "label": "feature-request", "score": 0.02 }
]

model: deberta-v3-small · 61 tokens in
💰 ZeroGPU savings so far: ≈ $2 (19,180 frontier-model tokens offloaded)
```

## The skills you get

**Classification**

| Skill | Workload | Backing model |
|---|---|---|
| `classify-iab` | IAB topic classification | `zlm-v1-iab-classify-edge` |
| `classify-iab-enriched` | IAB categories plus topics, keywords, intent | `zlm-v2-iab-classify-edge-enriched` |
| `classify-domain` | IAB classification from a bare hostname, no page fetch | `zlm-v1-iab-domain-classifier` |
| `classify-zero-shot` | Classify against a flat label list | `deberta-v3-small` |
| `classify-structured` | Multi-axis schema classification | `gliner2.5-base-v1` |
| `classify-decisions` | Dynamic-label decisions, intent and routing | `gliner2.5-decide-v1` |
| `classify-decisions-d1-2` | Yes/no, choice and score questions in one pass | `d1.2` |

**Extraction**

| Skill | Workload | Backing model |
|---|---|---|
| `extract-entities` | People, places, companies, dates, custom entities | `gliner2.5-base-v1` |
| `extract-entities-multi` | The same, for text that is not in English | `gliner2.5-multi-v1` |
| `extract-json` | Pull structured fields into grouped JSON | `gliner2.5-base-v1` |
| `extract-signals` | Topics, keywords, intent and other contextual signals | `zlm-v1-signal-extract` |

**Generation**

| Skill | Workload | Backing model |
|---|---|---|
| `zerogpu-summarize` | TL;DRs, abstracts, meeting summaries | `llama-3.1-8b-instruct-fast` |
| `summarize-llama-3-2-3b` | Cheaper summaries at 3B parameters | `llama-3.2-3b-instruct-fast` |
| `summarize-20b` | Cheapest summaries, with reasoning | `gpt-oss-20b` |
| `chat` | Default chat: long context, multi-step instructions | `deepseek-v4.1-flash`, `gpt-oss-120b` |
| `chat-qwen` | Multilingual chat, 100+ languages | `qwen3-30b-a3b-fp8` |
| `chat-qwen3-6-35b-a3b` | Content extraction and agent workflows, 16K-token context | `qwen3.6-35b-a3b` |
| `chat-deepseek-v4-1-flash` | 1M-token context with higher-effort reasoning and function calling | `deepseek-v4.1-flash` |
| `chat-glm-5-3-flash` | Coding and long-horizon agents, 1M-token context | `glm-5.3-flash` |
| `chat-gpt-4-1-mini` | 1M-token context, instruction following and tool calling | `gpt-4.1-mini` |
| `chat-gpt-5-6-luna` | Cost-optimized high-volume chat, 272K-token context | `gpt-5.6-luna` |
| `chat-gpt-5-4-nano` | High-volume, latency-sensitive routing and extraction, 400K-token context | `gpt-5.4-nano` |
| `chat-gpt-6-luna` | Most efficient GPT-6, 272K-token context | `gpt-6-luna` |
| `chat-deepseek` | Pinned DeepSeek V4.1 Flash snapshot, 1M-token context | `deepseek-v4.1-flash-1017` |
| `chat-deepseek-v4-1-flash-1214` | Pinned December 14 DeepSeek V4.1 Flash update for coding agents, 1M-token context | `deepseek-v4.1-flash-1214` |
| `chat-mimo` | Everyday chat, long documents and agentic tool use, 1M-token context | `mimo-v2.6-flash` |
| `chat-inkling` | Agentic and high-volume chat, cheapest 1M-token context | `inkling-2-mini` |
| `chat-ternary` | Reasoning, coding and math, 262K-token context | `ternary-bonsai-2-27b` |
| `chat-gemma` | General assistant tasks and summarisation, 262K-token context | `gemma-4-31b-it` |
| `chat-gemma-4-26b-a4b-it` | Cheaper Gemma 4 MoE chat, 262K-token context | `gemma-4-26b-a4b-it` |
| `chat-ergo` | Long-horizon agentic and software work, 1M-token context | `ergo-1.0` |
| `chat-unlimited` | OCR and document parsing of PDFs, scans and images to Markdown | `unlimited-ocr` |
| `decide-tools` | Pick the right tool for a request and generate its arguments | `zlm-v1-tool-decisions` |

**Moderation and embeddings**

| Skill | Workload | Backing model |
|---|---|---|
| `moderate` | Safety verdict across OpenAI's 13 moderation categories | `zlm-v1-moderation-edge` |
| `moderate-llama` | Safe/unsafe verdict with the policy categories named | `llama-guard-4-12b` |
| `embed` | Text to 384-dimensional vectors for search, RAG, dedupe | `all-minilm-l6-v2`, `bge-small-en-v1.5` |

**Speech**

| Skill | Workload | Backing model |
|---|---|---|
| `zerogpu-transcribe` | Speech to text for voice agents, meetings, subtitles | `whisper-tiny` |
| `zerogpu-speak` | Text to speech with expressive delivery and voice cloning | `chatterbox-nano` |
| `speak-chatterbox` | Expressive English text to speech on the larger Chatterbox | `chatterbox` |

**Account**

| Skill | Workload |
|---|---|
| `cost-savings` | Cumulative dollars and tokens offloaded to herogpu |
| `signin` | Sign in and persist API key |
| `status` | Show current sign-in status |

Every skill returns `{ <task fields>, model, usage, savings }`. Browse the full catalog with pricing at [docs.herogpu.com](https://docs.herogpu.com/docs/model-catalog).

## Watch your savings

Live dashboard at **[platform.herogpu.com](https://platform.herogpu.com)**: token usage, latency, per-tool savings, broken down by agent and time range.

## Data & privacy

**These skills are not local processing.** Every content skill (`zerogpu-summarize`, `summarize-llama-3-2-3b`, `summarize-20b`, `classify-*`, `extract-*`, `decide-tools`, `moderate`, `moderate-llama`, `embed`, `chat`, `chat-qwen`, `chat-qwen3-6-35b-a3b`, `chat-deepseek-v4-1-flash`, `chat-glm-5-3-flash`, `chat-gpt-4-1-mini`, `chat-gpt-5-6-luna`, `chat-gpt-5-4-nano`, `chat-gpt-6-luna`, `chat-deepseek`, `chat-deepseek-v4-1-flash-1214`, `chat-mimo`, `chat-inkling`, `chat-ternary`, `chat-gemma`, `chat-gemma-4-26b-a4b-it`, `chat-ergo`, `chat-unlimited`, `zerogpu-transcribe`, `zerogpu-speak`, `speak-chatterbox`) passes the text you supply to the local `zerogpu` CLI, which transmits it over the network to herogpu's hosted models. The CLI runs locally; the inference does not.

Before using these skills:

- **Do not** send secrets, credentials, API keys, or regulated data (PHI, cardholder data, etc.) unless you have cleared third-party processing with herogpu for that data.
- Treat inputs the way you'd treat any third-party API call: assume the request may be logged or retained per herogpu's terms and retention policy. Review those at [herogpu.com](https://herogpu.com/) for your compliance needs.

**Credentials:** `zerogpu login` (the `signin` skill) writes your API key to a local config file and upserts `ZEROGPU_API_KEY` into your shell profile, a persistent change to your environment. Revoke keys from the [dashboard](https://platform.herogpu.com).

## Support

| | |
|---|---|
| Website | <https://herogpu.com> |
| Docs | <https://docs.herogpu.com> |
| Dashboard | <https://platform.herogpu.com> |
| Source | <https://github.com/zerogpu/zerogpu-router> |
| Setup guide | <https://github.com/zerogpu/zerogpu-router/tree/main/agents/openclaw> |
| Issues | <https://github.com/zerogpu/zerogpu-router/issues> |
| Contact | <hello@zerogpu.ai> |

## License

MIT. See [LICENSE](https://github.com/zerogpu/zerogpu-router/blob/main/LICENSE).
