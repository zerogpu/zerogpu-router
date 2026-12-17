---
name: classify-d1-2
description: Answer named yes/no, choice, and score questions about a passage with d1.2, LiquidAI's decision model and the successor to d1.1, over a 65,536-token context. It answers every question in a single forward pass with calibrated probabilities and generates no text, so it bills input only. Use for intent classification, agent routing, moderation, commercial-intent detection, triage, and LLM-as-a-judge checks. It does not chat, stream, or call tools.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
metadata:
  openclaw:
    requires:
      bins: [zerogpu]
    install:
      - kind: node
        package: zerogpu-cli
        bins: [zerogpu]
---

> **Sends your input to ZeroGPU's hosted API** for inference — this is not local processing. Don't pass secrets, credentials, or regulated data you aren't cleared to share with a third party. See the plugin README's "Data & privacy" section.

Run d1.2. Run this with the `exec` tool, pasting the source text into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m d1.2 <<'ZGPU_END_OF_INPUT'
<the source text, verbatim>
ZGPU_END_OF_INPUT
```

Output is the model's response as the API returns it: for each question, P(yes), the chosen option with its confidence and full probabilities, or a score on 2 to 10 ordered levels.

At \$0.04 per 1M input tokens, billing nothing on output, over a 65,536-token context. The ZeroGPU API documents this model under its `/v1/systemone` endpoint, while this skill sends the request through `zerogpu chat_completions`; if the call is rejected, report the error as-is rather than retrying with another model.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
