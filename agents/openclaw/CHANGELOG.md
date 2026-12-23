# Changelog

## 5.5.0

Model catalog sync: the ZeroGPU API serves three models no skill called, and each now gets one — `ergo-1.0`, a 1M-token reasoning model for agentic and software work, `unlimited-ocr` for document OCR, and LiquidAI's `d1.2` decision model. `ergo-1.0` is now the most expensive model on the platform, so `chat-gpt-4-1-mini` no longer claims that title. Skill names and arguments are unchanged apart from the notes below.

### Added

- **`chat-ergo`.** Calls `ergo-1.0`, Amazon's open-weight 1.1T-parameter mixture-of-experts model (55B active), which always reasons, for long-horizon agentic and software work over a 1,048,576-token context, at \$1.00 / \$3.00 per 1M input/output tokens — the priciest 1M-context model and the most expensive model on the platform, ten times `chat` on input and six times on output.
- **`chat-unlimited`.** Calls `unlimited-ocr`, Baidu's 3B Unlimited-OCR model, which turns PDFs, scans, and images into clean Markdown with HTML tables and LaTeX formulas, at \$0.001 per page and nothing per token. The skill sends the request as text, so the document has to be supplied in the form the ZeroGPU API accepts; it cannot upload a local file.
- **`classify-decisions-d1-2`.** Calls `d1.2`, LiquidAI's decision model and the successor to d1.1, which answers named yes/no, choice, and score questions in one forward pass with calibrated probabilities, for intent classification, agent routing, moderation, triage, and LLM-as-a-judge checks. A 65,536-token context at \$0.04 per 1M input tokens, billing nothing on output — four times `classify-decisions` on input. The API documents the model on `/v1/systemone`; the skill sends it through `chat_completions`.
- Task-specific skill count goes from 36 to 39.

### Changed

- **`chat-gpt-4-1-mini` is the second most expensive model on the platform, not the most expensive.** Corrected in its description, which the agent matches on: `ergo-1.0` costs two and a half times as much on input and nearly twice on output, so `chat-gpt-4-1-mini` is now the priciest 1M-context model after `chat-ergo`.

## 5.4.0

Model catalog sync: the ZeroGPU API now serves `deepseek-v4.1-flash-1214`, DeepSeek's December 14 update of V4.1 Flash, so `chat-deepseek-v4-1-flash-1214` is new. `d1.2` and `unlimited-ocr` still cannot be called correctly through the `zerogpu` CLI, so they still get no skill. Skill names and arguments are unchanged apart from the notes below.

### Added

- **`chat-deepseek-v4-1-flash-1214`.** Calls `deepseek-v4.1-flash-1214`, DeepSeek's December 14 update of V4.1 Flash for coding agents and computer use, pinned so outputs stay stable — the same 1,048,576-token context and \$0.10 / \$0.50 per 1M input/output tokens as `chat-deepseek-v4-1-flash` and `chat-deepseek`. Task-specific skill count goes from 35 to 36.

## 5.3.0

Model catalog sync: the ZeroGPU API stopped serving `LFM2.5-1.2B-Instruct` and `LFM2.5-1.2B-Thinking`, so `chat-liquid` and `chat-thinking` are gone — they failed on every call — and eight models it now serves get skills, among them three more 1M-token chat models and a cheaper summarizer. `chat` now calls `deepseek-v4.1-flash` by default, with `gpt-oss-120b` still available through `-m`. `d1.2` (served only on `/v1/systemone`) and `unlimited-ocr` (which needs a document sent as a file part) cannot be called correctly through the `zerogpu` CLI yet, so they get no skill. Several prices had also moved: `chat-deepseek-v4-1-flash` was advertising three times its real input price, and `decide-tools`, `extract-signals`, and `moderate` now bill nothing on output, which changes how they compare to the models around them. Skill names and arguments are unchanged apart from the notes below.

### Added

- **`chat-deepseek`.** Calls `deepseek-v4.1-flash-1017`, the pinned 1017 snapshot of DeepSeek V4.1 Flash, so outputs stay stable — the same 1,048,576-token context and \$0.10 / \$0.50 per 1M input/output tokens as `chat-deepseek-v4-1-flash`.
- **`chat-mimo`.** Calls `mimo-v2.6-flash`, Xiaomi's open-source 309B foundation model, for everyday chat, long-document analysis, agentic tool use, and fast high-volume inference over a 1,048,576-token context, at \$0.10 / \$0.28 per 1M input/output tokens.
- **`chat-inkling`.** Calls `inkling-2-mini`, Thinking Machines Lab's open-weight multimodal looped transformer (3.4B active of 26.4B), for agentic tool use, long documents, and high-volume chat over a 1,048,576-token context. At \$0.05 / \$0.25 per 1M input/output tokens it is now the cheapest 1M-context model on the platform. The skill sends text, so image prompts are out of its reach.
- **`chat-ternary`.** Calls `ternary-bonsai-2-27b`, PrismML's 27B reasoning model derived from Qwen3.8-27B, for coding, mathematics, tool calling, and long-document reasoning over a 262,144-token context, at \$0.10 / \$0.60 per 1M input/output tokens.
- **`chat-gemma` and `chat-gemma-4-26b-a4b-it`.** Call Google DeepMind's Gemma 4 instruct models over a 262,144-token context: `gemma-4-31b-it` (31B dense, \$0.20 / \$0.40 per 1M input/output tokens) for general assistant tasks and summarisation, and `gemma-4-26b-a4b-it` (25.2B MoE, \$0.10 / \$0.40) at half the input price.
- **`summarize-20b`.** Calls `gpt-oss-20b`, OpenAI's open-weight 21B (3.6B active) reasoning model, with the same summarization prompt and 131,072-token context as `zerogpu-summarize`. At \$0.02 / \$0.10 per 1M input/output tokens it is the cheapest summarizer, under a seventh of `zerogpu-summarize` on input.
- **`speak-chatterbox`.** Calls `chatterbox`, the original 0.5B Resemble AI Chatterbox model, for expressive English text-to-speech with zero-shot voice cloning. \$0.015 per minute of generated audio, half again as much as `zerogpu-speak`, billing nothing per token.
- Task-specific skill count goes from 29 to 37 with these eight — 27 to 35 net of the removals below.

### Changed

- **`chat` calls `deepseek-v4.1-flash` by default, not `gpt-oss-120b`.** The default is now \$0.10 / \$0.50 per 1M input/output tokens over a 1,048,576-token context with function calling, rather than \$0.15 / \$0.60 over 131,072 tokens. Pass `-m gpt-oss-120b` to keep the old model. Every skill that priced itself against `chat` was recomputed against the new default: the chat skills now range from half its price (`chat-inkling`) to four times it on input (`chat-gpt-4-1-mini`), and `decide-tools` costs two fifths of it on input.
- **`chat-deepseek-v4-1-flash`: \$0.10 / \$0.50 per 1M input/output tokens, not \$0.30 / \$1.20.** Corrected in its description, which the agent matches on, and in the README. It is now the model `chat` calls by default, matches `chat-glm-5-3-flash` on input, and is a quarter of `chat-gpt-4-1-mini` on input.
- **`chat-glm-5-3-flash`: \$0.10 / \$0.30 per 1M input/output tokens, not \$0.10 / \$0.35.** It no longer calls itself the cheapest 1M-context model — `chat-inkling` is — and its description now compares it with `chat-deepseek-v4-1-flash` on the new prices.
- **`chat-gpt-4-1-mini` no longer compares itself with "the three 1M-context models" or the 1.2B edge models.** It is still the priciest 1M-context model and the most expensive model on the platform; its ratios against `chat-glm-5-3-flash` and `chat-deepseek-v4-1-flash` were recomputed.
- **`classify-decisions`: \$0.01 per 1M input tokens, not \$0.004.** Still the cheapest classifier on the platform, now half `classify-structured` on input rather than a fifth.
- **`decide-tools`: \$0.04 per 1M input tokens and nothing on output, not \$0.05 / \$0.15.** About a quarter of `chat` on input.
- **`extract-signals`: \$0.02 per 1M input tokens and nothing on output, not \$0.04 / \$0.10.**
- **`moderate`: \$0.04 per 1M input tokens and nothing on output, not \$0.10 / \$0.15.** `moderate-llama` (\$0.18 / \$0.18) now costs four and a half times as much on input rather than under twice.
- **`chat` and `chat-qwen` no longer point to `chat-liquid`, `chat-thinking`, or the 1.2B edge models.**

### Removed

- **`chat-liquid` and `chat-thinking`.** `LFM2.5-1.2B-Instruct` and `LFM2.5-1.2B-Thinking` are no longer served by the ZeroGPU API, so both skills failed on every call. Task-specific skill count goes from 29 to 27 before the additions above.

## 5.2.0

Model catalog sync: the ZeroGPU API no longer serves four models the plugin called, so `chat-deepseek`, `chat-glm`, `extract-pii`, and `redact-pii` are gone — they failed on every call — and twelve models it now serves get skills: the GPT-4.1, GPT-5.4, GPT-5.6, and GPT-6 chat lines, `glm-5.3-flash`, `qwen3.6-35b-a3b`, a cheaper summarizer, multilingual entity extraction, decision routing, tool selection, and speech in both directions. `moderate` and `extract-signals` were quoting prices a fifth and a half of what the API charges, and `chat` was still sending long inputs to two models that no longer exist. Skill names and arguments are unchanged apart from the notes below.

### Added

- **`chat-glm-5-3-flash`.** Calls `glm-5.3-flash`, Z.ai's efficient open-weight model for coding and long-horizon agent tasks, whose hybrid sparse and linear attention holds a 1M-token context window with function calling and adjustable reasoning effort. \$0.10 / \$0.35 per 1M input/output tokens — the cheapest of the three 1M-context models on the platform, a third of `chat-deepseek-v4-1-flash` on input and under a third on output.
- **`chat-gpt-4-1-mini`.** Calls `gpt-4.1-mini`, OpenAI's fast, cost-efficient GPT-4.1 model, strong at instruction following and tool calling across a 1M-token context window, with function calling and structured outputs. \$0.40 / \$1.60 per 1M input/output tokens — the priciest 1M-context model and the most expensive model on the platform, roughly 2.7x `chat` on input and output alike.
- **`chat-gpt-6-luna`.** Calls `gpt-6-luna`, the most efficient model of OpenAI's GPT-6 family, built for high-volume, cost-sensitive work over a 272K-token context, with adjustable reasoning effort, function calling, and structured outputs. \$0.10 / \$0.50 per 1M input/output tokens — half `chat-gpt-5-6-luna` on input over the same window.
- **`chat-gpt-5-6-luna`.** Calls `gpt-5.6-luna`, the cost-optimized model of OpenAI's GPT-5.6 family, over a 272K-token context, with adjustable reasoning effort, function calling, and structured outputs. \$0.20 / \$1.20 per 1M input/output tokens.
- **`chat-gpt-5-4-nano`.** Calls `gpt-5.4-nano`, the most cost-efficient model in OpenAI's GPT-5.4 family, built for high-volume and latency-sensitive classification, extraction, routing, and sub-agent work, with function calling, structured outputs, and a 400K-token context. \$0.20 / \$1.25 per 1M input/output tokens — it matches `chat-gpt-5-6-luna` on input over a larger window.
- **`chat-qwen3-6-35b-a3b`.** Calls `qwen3.6-35b-a3b`, a 35B open-weight Mixture-of-Experts model with structured output and tool calling over a 16,384-token context, the smallest of the chat models. \$0.20 / \$1.50 per 1M input/output tokens — twice `chat-qwen` on input over half its context, so `chat-qwen` stays the better default for text. The model also reads images and video, which this skill cannot send, and it says so.
- **`summarize-llama-3-2-3b`.** Calls `llama-3.2-3b-instruct-fast`, Meta's Llama 3.2 3B Instruct packaged by ZeroGPU for fast, low-cost summarization on edge GPUs, over a 131K-token context. \$0.05 / \$0.30 per 1M input/output tokens — a third of `zerogpu-summarize` on input, at 3B parameters rather than 8B.
- **`extract-entities-multi`.** Calls `gliner2.5-multi-v1` (287M), a multilingual information extraction model built on mDeBERTa-v3-base, for custom-label entity recognition in text that is not in English. \$0.02 / \$0.05 per 1M input/output tokens, the same as `extract-entities`, so the choice is about language, not cost.
- **`classify-decisions`.** Calls `gliner2.5-decide-v1` (486M), a zero-shot decision model: supply the labels or options at request time to classify intent, route agents and tools, triage support requests, decide moderation, and decide when a human handoff is needed, with several decision heads in one call. \$0.004 per 1M input tokens and nothing on output — the cheapest classifier on the platform, a fifth of `classify-structured` on input.
- **`decide-tools`.** Calls `zlm-v1-tool-decisions` (0.6B, 24,576-token context), which combines MCP tool selection with query and argument generation in a single inference step and returns `NO_TOOL` when no tool is needed. \$0.05 / \$0.15 per 1M input/output tokens — a third of `chat` on input.
- **`zerogpu-transcribe`.** Calls `whisper-tiny`, OpenAI's 39M-parameter Whisper model and the smallest in the family, for fast, high-volume speech-to-text across many languages, with speech translation into English. \$0.02 per minute of audio and nothing per token. The skill sends text through `chat_completions`, so the caller supplies the audio in the form the ZeroGPU API accepts; it does not upload a local recording, and it says so rather than promising one.
- **`zerogpu-speak`.** Calls `chatterbox-nano`, Resemble AI's 110M-parameter text-to-speech model, with expressive speech and voice cloning at low latency. \$0.01 per minute of generated audio and nothing per token — the cheapest audio model on the platform. It prints the API's response and does not save a playable file.
- Both audio skills take the `zerogpu-` prefix for the same reason `zerogpu-summarize` does: OpenClaw silently drops a plugin skill whose name collides with a bundled one.
- Skill count goes from 24 to 32, of which 29 are task routes.

### Changed

- **`moderate`: `zlm-v1-moderation-edge` costs \$0.10 / \$0.15 per 1M input/output tokens, not \$0.02 / \$0.05.** Corrected in its body and in `moderate-llama`, where `llama-guard-4-12b` is now under twice `moderate` on input and a fifth more on output — it was described as nine times and under four times, which steered long-form screening to the wrong model on cost.
- **`extract-signals`: `zlm-v1-signal-extract` costs \$0.04 / \$0.10 per 1M input/output tokens, not \$0.02 / \$0.05.** Corrected in its body.
- **`classify-structured`, `extract-entities`, and `extract-json` call `gliner2.5-base-v1`.** `gliner2-base-v1` is no longer served, and the API's replacement is an English schema-based extraction model built on DeBERTa-v3-base (194M) that handles the same `ner`, `json`, and `classification` shapes, so all three skills keep their names, arguments, and output.
- **`chat` routes long inputs to models that exist.** Its closing note sent anything over 131K tokens to `chat-deepseek` or `chat-glm`; it now names `chat-glm-5-3-flash`, `chat-deepseek-v4-1-flash`, and `chat-gpt-4-1-mini`, the three 1M-context models, with `gpt-4.1-mini` at roughly 2.7x this skill.
- **`chat-deepseek-v4-1-flash` is the middle of three 1M-context models, not the pricier of two.** Its description and body compared it with `chat-deepseek` and `chat-glm`, both gone; at \$0.30 / \$1.20 it is three times `chat-glm-5-3-flash` on input and roughly three quarters of `chat-gpt-4-1-mini` on both.

### Removed

- **`chat-deepseek`.** `deepseek-v4-flash-0731` is no longer served by the ZeroGPU API, so the skill failed on every call. For a 1M-token context, `chat-glm-5-3-flash` is now the cheapest route and `chat-deepseek-v4-1-flash` the DeepSeek one.
- **`chat-glm`.** `glm-5.2` is no longer served. `glm-5.3-flash` takes its place through the new `chat-glm-5-3-flash`, with a 1M-token context instead of 262K and at a tenth of the old input price.
- **`extract-pii` and `redact-pii`.** `gliner-multi-pii-v1` is no longer served, and the API returns no PII-specific replacement, so both skills are gone and the plugin no longer advertises PII redaction. `extract-entities` still pulls caller-named entity types, including the standard PII categories, but it does not mask them in-line.

## 5.1.0

Model catalog sync: three models the ZeroGPU API now serves get skills — `chat-deepseek-v4-1-flash` for the V4.1 Flash line, `moderate-llama` for long-form safety screening, and `extract-signals` for structured contextual signals. `chat-deepseek` no longer claims to be the only 1M-context model, a claim the agent reads when it picks between the two. Skill names and arguments are unchanged apart from the notes below.

### Added

- **`chat-deepseek-v4-1-flash`.** Calls `deepseek-v4.1-flash`, a sparse MoE model on DeepSeek's Causal Encoder-Decoder architecture (8B active on input, 16B on output) that keeps the 1M-token context of the V4 Flash line and adds function calling and a higher-effort reasoning mode. \$0.30 / \$1.20 per 1M input/output tokens — roughly twice `chat-deepseek` on input and three times on output, so `chat-deepseek` stays the cheaper choice at the same context size.
- **`moderate-llama`.** Calls `llama-guard-4-12b`, Meta's dense 12B safety classifier derived from Llama 4 Scout, which returns a safe/unsafe verdict plus the policy categories a violation falls under, over a 164K-token context. \$0.18 / \$0.18 per 1M input/output tokens. Use it for long passages, whole transcripts, or a model's own reply; `moderate` remains far cheaper for short text and returns OpenAI's 13-category envelope.
- **`extract-signals`.** Calls `zlm-v1-signal-extract` (80M, 400-token context, \$0.02 / \$0.05 per 1M input/output tokens), which turns a passage into topics, keywords, intent, and other contextual attributes in one call — for enrichment, contextual targeting, agent routing, and analytics pipelines.
- Skill count goes from 21 to 24, of which 21 are task routes.

### Changed

- **`chat-deepseek` is the cheaper of two 1M-context models, not the only one.** `deepseek-v4.1-flash` now carries the same 1M-token window, so the description no longer claims the platform's largest context outright — it is four times `chat-glm`'s — and the body compares the two on price instead.

## 5.0.0

Model catalog sync: `chat-deepseek` now calls the version-pinned `deepseek-v4-flash-0731`, `chat-glm` carries a 262K-token context rather than 1M, and the `embed` and chat skills state prices and model sizes the API actually serves — numbers the agent reads out of skill descriptions when it picks a route. `generate-followups` is gone, because its model is no longer served. Skill names and arguments are unchanged apart from the notes below.

### Changed

- **`chat-deepseek` calls `deepseek-v4-flash-0731`.** The API renamed `deepseek-v4-flash`, and the old id no longer resolves. Its price is \$0.16 / \$0.38 per 1M input/output tokens, not \$0.07 / \$0.14, so it is now roughly a seventh of `chat-glm` on input and a ninth on output — not a sixteenth — and `chat` no longer undercuts it on output.
- **`chat-glm`: the context window is 262K tokens, not 1M.** Corrected in its description, which the agent matches on, and in `chat`, `chat-deepseek`, and both READMEs. `chat-deepseek` now holds the platform's largest context, so `chat-glm` is described as the most capable model rather than the largest-context one, and the two are no longer paired as "the two 1M-context models".
- **`embed`: both models cost \$0.004 per 1M input tokens, not \$0.50.** `all-minilm-l6-v2` takes a 512-token window, not 256, and `bge-small-en-v1.5` is 33M parameters, not 33.4M. Since both windows are 512, chunk length is no longer a reason to switch models, and that hint is gone.
- **`chat`: `gpt-oss-120b` is 120B parameters, not 117B.** Corrected in its description.
- **`chat-qwen`: `qwen3-30b-a3b-fp8` is 30B parameters, not 30.5B.** Corrected in its description.

### Removed

- **`generate-followups`.** `zlm-v1-followup-questions-edge` is no longer served by the ZeroGPU API, so the skill failed on every call. Skill count goes from 19 to 18.

## 4.4.0

The plugin no longer breaks when the `zerogpu` CLI changes its models. Every inference skill now names its own model and calls one of the CLI's model-agnostic endpoint commands, added in `zerogpu-cli` 3.8.0, so a model the CLI adds, renames, or drops from a per-task command no longer changes what these skills send. Skill names and arguments are unchanged. `signin`, `status`, and `cost-savings` still wrap `zerogpu login`, `zerogpu status`, and `zerogpu cost_savings`.

### Changed

- **17 skills call `zerogpu chat_completions -m <model>`:** `chat`, `chat-liquid`, `chat-thinking`, `chat-qwen`, `chat-deepseek`, `chat-glm`, `zerogpu-summarize`, `classify-iab`, `classify-iab-enriched`, `classify-domain`, `classify-zero-shot`, `classify-structured`, `extract-entities`, `extract-json`, `extract-pii`, `redact-pii`, and `generate-followups`. Chat Completions serves every one of these models, including the ones some CLI commands send to `/v1/responses`, so one endpoint covers them all. Checked against the live API before the switch: `classify-iab`, `classify-iab-enriched`, `classify-domain`, `generate-followups`, `redact-pii`, `extract-pii`, `extract-entities`, `extract-json`, and `classify-structured` print output identical to the CLI commands they used to wrap.
- **`moderate` calls `zerogpu moderations` and `embed` calls `zerogpu embeddings`.** Their models are not served on Chat Completions (`400 Model not supported`). This fixes the 4.3.0 known issue: both skills failed with an unknown-command error because the CLI never shipped `moderate` or `embed`. They work now.
- **Skill bodies are now instructions for the agent's `exec` tool.** They used to be Claude Code dynamic-context blocks — a `` ```! `` fence with `$ARGUMENTS` substituted into it — and OpenClaw does neither: it does not run those blocks and does not substitute `$ARGUMENTS`, so the agent had to reinterpret each one. Every skill now shows the exact command to run, with a placeholder for the text, and the agent fills it in. `signin`, `status`, and `cost-savings` get the same treatment; the commands they run are unchanged.
- **The options travel in the request.** The agent turns the same arguments as before into the new command: `-i` on the chat skills, `-l`/`--labels` and `-t` on `extract-entities`, `-s` on `classify-structured` and `extract-json`, `-t` and `-c` on `extract-pii`, and `-m` on `embed`. Labels, thresholds, and schemas go in `--metadata` with the `usecase` the gliner models require (`ner`, `classification`, `json`, `extract-pii`, `redact`), and zero-shot labels go in the system message as `[a, b, c]`, the only place `deberta-v3-small` reads them. `classify-zero-shot`'s argument hint no longer advertises `-t`, which the CLI never accepted for zero-shot.
- **`zerogpu-summarize`** sends the same system prompt as `zerogpu summarize`, through `-i`.
- **`chat-thinking`** prints the full response (`--raw`), and the agent shows the reasoning, then the answer. On Chat Completions the reasoning is a separate field rather than part of the text.
- **`redact-pii`** now tells the agent the output is JSON and to lead with `redacted_text`. The output itself is unchanged; the old wording described it as plain text.
- **The text reaches the CLI on stdin** through a quoted heredoc rather than as a command-line argument, so very large prompts to the 1M-context models no longer risk the OS argument-length limit.
- **`moderate` and `embed`** no longer print a stray backtick in their savings note.

### Requires

- `zerogpu-cli` >= 3.8.0 (`npm install -g zerogpu-cli@latest`). On an older CLI every inference skill fails with `error: unknown command 'chat_completions'` (or `'moderations'` / `'embeddings'`).

### Known issues

- **`chat-thinking` was not verified live.** `LFM2.5-1.2B-Thinking` returned `500` on both `/v1/responses` and `/v1/chat/completions` throughout testing, so the new reasoning-then-answer handling has not been checked against a real response.
- **`chat-qwen` can come back empty.** `qwen3-30b-a3b-fp8` sometimes spends its whole completion budget on reasoning and returns no content, which prints `Response did not contain any message content.` The old `zerogpu chat -m qwen3-30b-a3b-fp8` fails the same way on the same prompts.

## 4.3.1

Maintenance release: the plugin now releases and publishes itself from CI. **No skill, model, or output changes.** All 22 skills behave exactly as they do in 4.3.0.

This is also the first release cut by the new workflow, so it doubles as its end-to-end test.

### Changed

- **Releases are automatic.** `openclaw-plugin-release` no longer waits for a hand-pushed tag. It runs after `openclaw-plugin-validate` passes on `main`, and when `package.json` carries a version with no GitHub release yet and the top `CHANGELOG.md` section matches it, it creates the `zerogpu-openclaw-plugin--v<version>` tag on the validated commit, publishes the GitHub release with that section as the body, and publishes the plugin to ClawHub. A version that is already released is skipped; a changelog that does not match fails the run without tagging or publishing.
- **Every plugin PR is a release.** `openclaw-plugin-validate` now fails a PR that changes anything under `agents/openclaw/` unless it bumps the version above `main`'s and puts the matching `## <version>` section at the top of the changelog. This replaces the looser "CHANGELOG was touched" check. Changelog-only PRs are exempt.
- **Lockfile version is checked.** `openclaw-plugin-validate` now also fails when `package-lock.json` disagrees with `package.json`.
- **`scripts/openclaw-release` removed.** Bumping, tagging, and pushing no longer happen on a laptop.
- `docs/OPENCLAW_PLUGIN_RELEASE_GUIDE.md` rewritten for the new flow, including what to do when a run fails.

## 4.3.0

Two skills for capabilities the platform has been serving that neither plugin exposed: content moderation and text embeddings. Skill count goes from 20 to 22.

Both models are routable only on their own endpoints, which is why they needed skills of their own rather than a flag on an existing one: a `/responses` call with either returns `400 model_not_found`.

### Added

- **`moderate`** wraps `zerogpu moderate`. Screens text against OpenAI's 13 safety categories via `zlm-v1-moderation-edge` (86M params, \$0.02 / \$0.05 per 1M input/output tokens) and returns the native moderations envelope — a `flagged` verdict, per-category booleans, and calibrated `category_scores` — so it drops into any pipeline written against `omni-moderation-latest`. In ZeroGPU's [published benchmarks](https://zerogpu.ai/benchmarks/moderation-edge) it beats omni-moderation on the binary safe/unsafe call and on 9 of 13 categories. The skill tells the agent to report the verdict and only the categories that came back true, without restating the flagged text, and to run the check even when the passage is unpleasant — reporting a flag is the point of the skill, not a reason to decline it.
- **`embed`** wraps `zerogpu embed`. Turns text into a 384-dimensional vector for semantic search, RAG retrieval, clustering, and deduplication. Defaults to `all-minilm-l6-v2` (22.7M params, 256-token window), the general-purpose choice for short chunks; `-m bge-small-en-v1.5` (33.4M params, 512-token window) is tuned for English retrieval and is the one to reach for when chunks run long or ranking quality is the bottleneck. Both cost \$0.50 per 1M input tokens and bill nothing on output, and both return the same vector width, so they are interchangeable in an existing index. The skill explicitly tells the agent not to print 384 floats into the conversation unless you ask for them.

### Changed

- **The glm-5.2 cost comparison was wrong in four places, and it was steering routing.** `gpt-oss-120b` was repriced to \$0.15 / \$0.60 per 1M, but these skills still quoted \$0.03 / \$0.10 and told the agent that `chat-glm` costs "roughly 20x" `chat`. At the real prices it is about 7x on input and 6x on output. That multiplier is not decoration: it sits in the bodies of `chat` and `chat-glm` — and in `chat-glm`'s `description`, which is what the agent matches on — precisely to push work down to the cheaper model, so a 3x-inflated figure was distorting the choice in both directions. Corrected in both skills and the plugin README's routes table. The neighbouring claims were re-derived and both still hold: glm-5.2 is still over 50x the 1.2B edge models (\$1.10 against \$0.02), and `chat-deepseek` is still roughly a sixteenth of `chat-glm` (\$0.07 against \$1.10).

### Known issues

- **Neither new skill works until the CLI ships the commands.** `zerogpu moderate` and `zerogpu embed` do not exist in any published `zerogpu-cli` release, including 3.7.0; both skills fail with an unknown-command error until they do. This is the same shape as `chat-deepseek`, which shipped against a model the API had not enabled yet and started working untouched. The assumed surface is the text as the first positional argument, plus `-m` on `embed` for the model, matching `zerogpu chat`. If the CLI lands different names or flags, only the two `SKILL.md` files change.

### Requires

- `zerogpu-cli` >= the release that adds `moderate` and `embed`. Every other skill in this plugin is unaffected and keeps working on 3.7.0.

## 4.2.0

**The `summarize` skill has never worked.** Not in this release, not in 4.1.0, not in any prior version — for any user. It is renamed to **`zerogpu-summarize`** and works now. If you installed this plugin to offload summarization, that offload was not happening.

### Fixed

- **`summarize` never loaded, silently.** OpenClaw ships its own bundled skill named `summarize` (the summarize.sh CLI, for URLs, YouTube, podcasts, and PDFs). Two skills cannot share a name, and the bundled one won. Nothing errored and nothing warned — the skill simply was not there, so the agent summarized with its own frontier model instead: no edge offload, no backing-model line, no savings recorded. Renaming to `zerogpu-summarize` sidesteps the collision entirely. It is now the only skill here whose name is not the bare task name; every other skill is unchanged.
- **The skill's description now stakes out the boundary against the bundled skill.** Both load side by side, and the agent chooses between them on description alone, so `zerogpu-summarize` claims plain-text passages already in the conversation and explicitly cedes URLs, videos, PDFs, and local files to the bundled `summarize`. Ask for a link to be summarized and you still get the bundled skill — that is correct; the `zerogpu` CLI takes text only and cannot fetch a URL.

### Requires

- **`zerogpu-cli` >= 3.5.0.** The `zerogpu summarize` command underneath this skill was independently broken: it posted to the Responses API, which does not serve `llama-3.1-8b-instruct-fast`, so every call returned `400 invalid_prompt`. 3.5.0 routes it to Chat Completions and adds the system prompt that makes the model summarize rather than answer the passage. Both fixes are needed for this skill to work — run `npm install -g zerogpu-cli@latest` when you upgrade.

### Internal

- **CI now fails on skill-name collisions.** `openclaw-plugin-validate` diffs the plugin's skill names against `openclaw/skills/*` in the installed dependency, and separately checks that `openclaw.plugin.json`, the skill directories, and each `SKILL.md` `name:` field all agree. OpenClaw adds bundled skills continuously; the next collision breaks the build instead of shipping dead.

## 4.1.0

Two skills for the open-weight models the docs catalog gained, both with a 1,048,576-token context window. Skill count goes from 18 to 20.

The reason to care about either is size: `chat` tops out at a 131,072-token context, and until now nothing here went past it.

### Added

- **`chat-glm`** wraps `zerogpu chat -m glm-5.2`. A 753B MoE flagship (8 of 256 experts per token) with a 1M-token context, for whole repositories, book-length documents, and long agent transcripts. It is the most capable model on the platform and the most expensive by a wide margin: \$1.10 / \$3.50 per 1M input/output tokens, against \$0.03 / \$0.10 for `chat` and \$0.02 / \$0.05 for the edge models. That is roughly 20x `chat` and over 50x `chat-liquid`, so this is the one skill where the usual savings framing does not hold. Its description says so explicitly, to keep the host model from picking it for prompts that `chat` would handle.
- **`chat-deepseek`** wraps `zerogpu chat -m deepseek-v4-flash`. A 284B MoE model (13B active per token) with the same 1M context, tuned for coding and agentic workflows, at \$0.07 / \$0.14 per 1M. Roughly a sixteenth of `chat-glm`, so it is the better default whenever the task is code or tool-use rather than sheer input size.

Both models are served by the Chat Completions API rather than the Responses API; the CLI routes them automatically.

### Changed

- **`chat` now points at the new skills.** Its "for X use Y" line previously stopped at `chat-qwen`; it now also names `chat-deepseek` and `chat-glm` for input that exceeds its 131K context.
- **The root README's routes table was rewritten.** It had drifted badly: it claimed eleven routes, used the retired MCP-era `zerogpu_*` tool names rather than skill names, listed `zerogpu_chat` as `LFM2.5-1.2B-Instruct` (the default moved to `gpt-oss-120b` in 4.0.0), still showed the old `zlm-v1` enriched IAB id, and omitted `classify-domain`, `generate-followups`, `chat-liquid`, and `chat-qwen` entirely.

### Known issues

- **`chat-deepseek` does not work yet.** `deepseek-v4-flash` is published in the ZeroGPU API reference but not yet served: the API returns `404 model_not_found` for it. The skill is correct per the published spec and will start working the moment the platform enables the model, with no further change here. `chat-glm` was verified working end to end.

### Requires

- `zerogpu-cli` >= 3.4.0, the release that added `glm-5.2` and `deepseek-v4-flash` to the `chat --model` allowlist. Earlier versions reject both with `Unknown model` before any request is made. Run `npm install -g zerogpu-cli@latest` before upgrading this plugin.

## 4.0.0

`chat` now runs on **`gpt-oss-120b`** instead of `LFM2.5-1.2B-Instruct`. The old edge-model behavior moves to a new `chat-liquid` skill, and `chat-gpt-oss` is removed because `chat` now covers it. Skill count stays at 18.

### Breaking

- **`chat-gpt-oss` removed.** `chat` targets the same model, so the two were duplicates. Point anything that called `chat-gpt-oss` at `chat`; the command, output, and cost are identical.
- **`chat` switched models,** `LFM2.5-1.2B-Instruct` to `gpt-oss-120b`. That is 1.2B parameters to a 117B MoE, and a 32,768-token context to 131,072. Answers improve materially on long documents and multi-step instructions, and cost per call goes up: `gpt-oss-120b` is \$0.03 / \$0.10 per 1M input/output tokens against \$0.02 / \$0.05 for the edge model, so roughly 1.5x input and 2x output. Both stay far below frontier pricing. `gpt-oss-120b` also emits a reasoning trace; the skill omits the CLI's `-r` flag, so only the final answer prints.
- **`chat` now requires `zerogpu-cli` ≥ 3.3.0,** the release that added `chat --model`. It previously ran on any 3.x. Run `npm install -g zerogpu-cli@latest` before upgrading this plugin.

**To keep the old behavior,** use the `chat-liquid` skill wherever you used `chat`.

### Added

- **`chat-liquid`** wraps `zerogpu chat -m LFM2.5-1.2B-Instruct`, the fastest and cheapest chat on the platform. Same model and flags `chat` used in 3.1.1. Its internal quoting was switched to the heredoc-into-variable form the other model skills use, which changes nothing about what reaches the model.

### Changed

- Every chat skill now passes `--model` explicitly instead of relying on the CLI default, so a future change to that default cannot silently move a skill onto another model.
- `plugin/README.md`: the Generation table now lists `chat` on `gpt-oss-120b` and `chat-liquid` on `LFM2.5-1.2B-Instruct`, and the Data & privacy skill list is updated.

## 3.1.1

Documentation punctuation only. **No skill, model, or output changes.** All 18 skills behave exactly as they do in 3.1.0.

### Changed

- `plugin/README.md`, the ClawHub listing: removed all 21 em dashes. Each sentence was repunctuated to fit rather than having the dash swapped for a hyphen. The tagline and feature bullets take colons, joined independent clauses take a semicolon or a full stop, and asides move into parentheses. The three worked examples now read "**Summarize** a meeting recap", "**Classify** a support ticket", and "**Redact PII** from a CRM note".
- `../README.md`, the OpenClaw integration page: same treatment, 4 em dashes removed.

No content was added or removed. Badges, topic tags, the grouped skill tables, the Data & privacy section, and every command and model id are untouched.

## 3.1.0

Catches the plugin up to the [ZeroGPU model catalog](https://docs.zerogpu.ai/docs/model-catalog), which added three models and renamed a fourth, and to `zerogpu-cli` 3.3.0, which added the commands to reach them. **Four new skills; the existing 14 are unchanged.** Also a rewritten ClawHub listing.

Keep the CLI current — `npm install -g zerogpu-cli@latest` — and every skill works.

### Added

- `generate-followups` — suggested next questions for a passage, "people also ask" style. Model `zlm-v1-followup-questions-edge`, wrapping `zerogpu generate_followups`. The CLI has shipped this command since 3.1.0; the plugin never exposed it.
- `classify-domain` — IAB classification from a bare hostname, no page fetch. Model `zlm-v1-iab-domain-classifier`, wrapping `zerogpu classify_domain`. Payloads run up to 10x smaller than sending page text, which is the point for bidstream enrichment and allow/deny-list scoring. The agent strips the scheme, path, and query before calling, so pasting a full URL works.
- `chat-gpt-oss` — heavier chat via `gpt-oss-120b` (117B MoE, 131,072-token context) for long documents and multi-step instructions the 1.2B edge models can't carry. Wraps `zerogpu chat -m gpt-oss-120b`.
- `chat-qwen` — heavier multilingual chat via `qwen3-30b-a3b-fp8` (30.5B MoE, 100+ languages). Wraps `zerogpu chat -m qwen3-30b-a3b-fp8`; this model is served by the Chat Completions API rather than the Responses API, which the CLI handles.

Both new chat models return a reasoning trace. Neither skill passes the CLI's `-r` flag, so only the final answer is printed — matching how `chat` behaves. `chat-thinking` remains the skill that surfaces reasoning.

Savings tracking covers all four: every call goes through the CLI, and 3.3.0 prices each of these models in its savings table, so they contribute to the `cost-savings` skill like any other.

### Changed

- `classify-iab-enriched` — documented model renamed `zlm-v1-iab-classify-edge-enriched` → `zlm-v2-iab-classify-edge-enriched`, following the catalog and CLI 3.3.0. No behavior change: the skill still shells out to `zerogpu classify_iab_enriched`.
- **`plugin/README.md` rewritten for the ClawHub listing.** Leads on the positioning that matters — open-weight and small language models, OpenAI-compatible APIs, pay-as-you-go, and a catalog growing by roughly a model a day. Adds a topic-tag row and badges for docs, API compatibility, and pricing alongside the existing website/dashboard/license badges, matching how established ClawHub plugins present themselves. The 18 skills are now grouped into Classification, Extraction & PII, Generation, and Account tables instead of one flat list, and Links became a Support table with docs and issues rows.
- **Plugin description** (`openclaw.plugin.json`, `plugin/package.json`) — "trivial AI tasks … small/nano models" reworded to "your AI tasks … open-weight and small language models", noting OpenAI compatibility and pay-as-you-go pricing. This is the copy ClawHub shows on the plugin card.
- **Package keywords** — added `open-weight-models`, `small-language-models`, `openai-compatible`, `classification`, `pii-redaction`, and `summarization`. ClawHub renders these as the listing's topic tags, so the plugin now surfaces for those searches.
- **No version pinning in the docs.** Dropped the stale `clawhub:zerogpu-router@2.0.0` pin example and the `zerogpu-cli` ≥ 3.3.0 floor callout; install guidance is now simply `zerogpu-cli@latest`. Functionally unchanged — the three new model skills still need the CLI release that carries `chat --model` and `classify_domain`, users just aren't asked to track version numbers.

## 3.0.1

Fixes a gateway boot failure on OpenClaw `2026.7.1`. Installs of this plugin could leave the gateway
crash-looping after an OpenClaw upgrade, never reporting ready. **No skill behavior or output changes.**

### Fixed
- Removed `peerDependencies.openclaw` from the published `plugin/package.json`. `2026.7.1` added a
  startup plugin-convergence gate that fails closed: for any plugin whose shipped manifest declares
  an `openclaw` peer, it audits that the plugin's `node_modules/openclaw` symlink still resolves to
  the *live* host package root. That symlink is an absolute path written once at plugin-install time,
  so an OpenClaw upgrade that relocates the package root (notably a Node version change — `2026.7.1`
  narrowed `engines.node` to `>=22.22.3 <23 || >=24.15.0 <25 || >=25.9.0`, and per-version global
  prefixes under nvm/fnm/volta move with it) leaves it stale. The audit then fails with
  `missing-openclaw-peer-link` and the gateway refuses to report ready.

  The gateway's own repair pass for this (`repairManagedNpmOpenClawPeerLinks`) only walks managed npm
  roots under `~/.openclaw/npm`. This plugin installs as a ClawHub code-plugin into
  `~/.openclaw/extensions`, so it was audited but never repaired — the failure persisted across every
  restart instead of self-healing.

  The peer declaration was never needed at runtime: the host loader aliases `openclaw/plugin-sdk/*`
  to its own modules, so `dist/index.js` resolves `definePluginEntry` without the symlink. `openclaw`
  stays in `devDependencies` for the build and type-check, which are unchanged.

**Recovering an already-broken install:** the gate reads the `package.json` of the *installed* copy
under `~/.openclaw/extensions/`, so that directory has to be replaced — publishing this release does
not repair machines on its own. Reinstalling in place clears the failure:

```sh
openclaw plugins install clawhub:zerogpu-router --force
```

`--force` is required: a plain `plugins install` refuses when the plugin directory already exists.
To only unbrick the gateway without reinstalling, `openclaw plugins uninstall zerogpu-router --force`
also restores boot. Note that `openclaw plugins update` skips `path`-source installs entirely.

## 3.0.0

Security and compliance release. Resolves every finding from the ClawHub security audit and moves the plugin onto a patched OpenClaw gateway. **Breaking:** the minimum supported gateway is now `2026.7.1` — older gateways can no longer install this version.

### Breaking
- Minimum OpenClaw gateway raised to **`2026.7.1`**. `peerDependencies.openclaw`, `openclaw.compat.pluginApi`, and `openclaw.compat.minGatewayVersion` moved from `>=2026.4.0` to `>=2026.7.1` (`plugin/package.json`). Upgrade the gateway before upgrading the plugin.

### Security
- Bumped `openclaw` off the vulnerable `2026.4.0` / `2026.4.27` line (each flagged with 10 published advisories) to the current stable **`2026.7.1`** across `peerDependencies`, `devDependencies`, and the `openclaw.build` block; refreshed `plugin/package-lock.json` so the build toolchain no longer resolves a flagged release.

### Added
- Data-transfer disclosures on every content-routing skill (`chat`, `chat-thinking`, `summarize`, `classify-iab`, `classify-iab-enriched`, `classify-structured`, `classify-zero-shot`, `extract-entities`, `extract-json`, `extract-pii`, `redact-pii`) — each now states up front that input is sent to ZeroGPU's hosted API, not processed locally, and warns against submitting secrets or regulated data.
- The PII skills (`redact-pii`, `extract-pii`) additionally note that the **raw, un-redacted text** reaches the service before masking/extraction.
- A **Data & privacy** section in `plugin/README.md` covering third-party transmission, PII handling, and credential storage.
- An up-front warning in the `signin` skill that it persists an API key to local config and upserts `ZEROGPU_API_KEY` into the user's shell profile, plus guidance against passing the key as a literal argument on shared machines.

### Changed
- `plugin/README.md` no longer implies inference runs locally — the "runs the CLI locally" line now clarifies that the local CLI **sends text to ZeroGPU's hosted API** — and the plain-language trigger guidance gains an explicit "your input leaves your machine" opt-in caveat.

### Fixed
- Build no longer fails under the `2026.7.x` SDK: the default export in `plugin/src/index.ts` is annotated with `ReturnType<typeof definePluginEntry>` so the emitted declaration references the public SDK entry point instead of an internal type module (TS2742).

## 2.1.2

Cost-savings output is now host-neutral, and the dollar figure is a rounded estimate. The `💰 ZeroGPU savings` note (and the `cost_savings` report) previously said "Claude" — misleading in OpenClaw, where Claude isn't the agent host but the pricing baseline used to value the savings. It now reads **"frontier-model tokens offloaded"** / **"instead of your frontier model."**

Requires `zerogpu-cli` ≥ 3.2.1, which emits the reworded, rounded output. **No skill routing or logic changes.**

### Changed
- Savings output wording — "Claude" → "frontier model" in the running-total note and the `cost_savings` report, removing the ambiguity between the agent host and the pricing baseline. The dollar figure now rounds to whole dollars (`≈ $2`, or `under $1` below a dollar); token counts stay exact; the baseline is still shown explicitly (`vs baseline claude-opus-4-8`) and overridable via `ZEROGPU_SAVINGS_MODEL`.
- `README.md`, `plugin/README.md` — updated the illustrative savings lines (`$2.14` → `≈ $2`, "Claude tokens offloaded" → "frontier-model tokens offloaded").
- `openclaw.plugin.json`, `package.json`: version `2.1.1` → `2.1.2`.

## 2.1.1

Docs fix. **No skill behavior or output changes** — installing this is
behavior-identical to 2.1.0.

### Fixed
- Quickstart now installs the `zerogpu` CLI explicitly (`npm install -g zerogpu-cli`) and runs
  `zerogpu login` *before* `openclaw plugins install` (`README.md`, `plugin/README.md`).
  Installing the plugin does not provision the CLI — the `requires.bins` install spec only runs
  when a skill executes inside an agent turn, so a bare `zerogpu login` in the terminal failed
  with `command not found` on a fresh machine.
- Dropped the "OpenClaw provisions the CLI automatically on first use — no manual global install"
  guidance from both READMEs, which contradicted the terminal login step.

## 2.1.0

Metadata-only release. **No skill behavior or output changes** — installing this is
behavior-identical to 2.0.1.

### Added
- Plugin icon (`openclaw.plugin.json`), shown in the ClawHub plugin listing.

## 2.0.1

Docs and metadata fixes. **No skill behavior or output changes** — installing this is
behavior-identical to 2.0.0.

### Fixed
- Removed a stray reference to a nonexistent "follow-ups" skill from the plugin description
  (`package.json`, `openclaw.plugin.json`) and the plugin README. The plugin ships 14 skills;
  there is no follow-ups route.

## 2.0.0

### Changed
- Renamed the plugin to **`zerogpu-router`** (was `zerogpu-openclaw-plugin`).
- Distributed as a ClawHub **code-plugin** package. Install with:

```
openclaw plugins install clawhub:zerogpu-router
zerogpu login
```

- The `zerogpu` CLI is now provisioned automatically: each skill declares it via
  `requires.bins` + a `node` install spec (`zerogpu-cli`), so OpenClaw installs it on
  first use — no manual `npm install -g zerogpu-cli`.
- The release pipeline now publishes the **plugin package** to ClawHub
  (`clawhub package publish`) instead of publishing individual skills. All 14 skills
  ship bundled inside the plugin.
- `signin` no longer requires a Project ID — `zerogpu login` now takes just the API key.
- Skill copy polish — restored per-skill backing-model names in descriptions and the
  "savings note is occasional" guidance, so skills no longer over-surface the
  `cost-savings` skill.

## 1.4.0

### Added
- CLI-based ZeroGPU integration for OpenClaw
- Introduced modular skill structure (11 subskills)

### Changed
- Replaced MCP routing with direct `zerogpu` CLI execution
- Removed dependency on MCP server configuration
- Simplified plugin installation (no `openclaw mcp set` required)

### Install

```
npm install -g zerogpu-cli
zerogpu login
openclaw plugins install npm:zerogpu-openclaw-plugin
```