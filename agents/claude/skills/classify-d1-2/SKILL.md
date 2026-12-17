---
name: classify-d1-2
description: Answer named yes/no, choice, and score questions about a passage with d1.2, LiquidAI's decision model and the successor to d1.1, over a 65,536-token context. It answers every question in a single forward pass with calibrated probabilities and generates no text, so it bills input only. Use for intent classification, agent routing, moderation, commercial-intent detection, triage, and LLM-as-a-judge checks. It does not chat, stream, or call tools.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Run d1.2. `$ARGUMENTS` is the raw source text — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m d1.2 <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

Output is the model's response as the API returns it: for each question, P(yes), the chosen option with its confidence and full probabilities, or a score on 2 to 10 ordered levels.

At \$0.04 per 1M input tokens, billing nothing on output, over a 65,536-token context. The ZeroGPU API documents this model under its `/v1/systemone` endpoint, while this skill sends the request through `zerogpu chat_completions`; if the call is rejected, report the error as-is rather than retrying with another model.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
