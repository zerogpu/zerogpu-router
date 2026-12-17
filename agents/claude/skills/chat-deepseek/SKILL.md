---
name: chat-deepseek
description: Chat with deepseek-v4.1-flash-1017, the pinned 1017 snapshot of DeepSeek V4.1 Flash, a sparse MoE model on DeepSeek's Causal Encoder-Decoder architecture with a 1M-token context window, function calling, and fast non-thinking replies alongside higher-effort reasoning. Use for large codebases, long documents, extended conversations, and multi-step agent tasks when outputs must stay stable from run to run. Same price and context as chat-deepseek-v4-1-flash.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call deepseek-v4.1-flash-1017. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m deepseek-v4.1-flash-1017 <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.10 / \$0.50 per 1M input/output tokens over a 1,048,576-token context, this matches `/zerogpu-router:chat-deepseek-v4-1-flash` on price and window. The snapshot is pinned, so outputs stay stable; prefer it over `chat-deepseek-v4-1-flash` when a pipeline depends on the model's behaviour not changing.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
