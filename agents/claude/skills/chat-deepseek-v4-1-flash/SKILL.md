---
name: chat-deepseek-v4-1-flash
description: Chat with deepseek-v4.1-flash, a sparse MoE model on DeepSeek's Causal Encoder-Decoder architecture (8B active on input, 16B on output) with a 1M-token context window. Use for large codebases, long documents, extended conversations, and multi-step agent tasks that want higher-effort reasoning or function calling. Costs two thirds of chat on input and five sixths on output, over eight times its context.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call deepseek-v4.1-flash. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m deepseek-v4.1-flash <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.10 / \$0.50 per 1M input/output tokens this matches `/zerogpu-router:chat-glm-5-3-flash` on input and costs two thirds more on output, and is a quarter of `/zerogpu-router:chat-gpt-4-1-mini` on input and under a third on output. `/zerogpu-router:chat-deepseek` runs the pinned 1017 snapshot of this model at the same price, for when outputs must stay stable. Prefer it when the task wants V4.1's higher-effort reasoning or function calling; for ordinary coding and agentic work at the same context size, `chat-glm-5-3-flash` is cheaper.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
