---
name: chat-mimo
description: Chat with mimo-v2.6-flash, Xiaomi's open-source 309B foundation model, over a 1M-token context window. Use for everyday chat and Q&A, long-document analysis, agentic tool use, and fast high-volume inference. It matches chat on input and costs just over half its output price, over the same 1M-token window.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call mimo-v2.6-flash. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m mimo-v2.6-flash <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.10 / \$0.28 per 1M input/output tokens over a 1,048,576-token context, this matches `/zerogpu-router:chat-glm-5-3-flash` on input and costs marginally less on output, and matches `/zerogpu-router:chat` on input at just over half its output price.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
