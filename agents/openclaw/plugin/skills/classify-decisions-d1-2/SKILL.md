---
name: classify-decisions-d1-2
description: Answer named yes/no, choice, and score questions about text with d1.2, LiquidAI's decision model and the successor to d1.1, over a 65,536-token context. Every question is answered in one forward pass with calibrated probabilities and no generated text, so it bills only input. Use for intent classification, agent routing, moderation, commercial-intent detection, triage, and LLM-as-a-judge checks. For dynamic-label routing at the lowest price, use classify-decisions — this costs four times as much on input.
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

Run a d1.2 decision. Run this with the `exec` tool, pasting the source text and the questions to answer into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m d1.2 <<'ZGPU_END_OF_INPUT'
<the source text and questions, verbatim>
ZGPU_END_OF_INPUT
```

Output is the model's response as the API returns it. Relay it as-is — do not rewrite or expand it.

At \$0.04 per 1M input tokens, billing nothing on output, over a 65,536-token context, it costs four times `classify-decisions` on input. The ZeroGPU API documents this model on `/v1/systemone`, while this skill sends the request through `chat_completions`; it does not chat, stream, or call tools.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
