---
name: chat-ternary
description: Chat with ternary-bonsai-2-27b (Bonsai 2 27B), PrismML's 27B reasoning model derived from Qwen3.8-27B, with coding, mathematics, and tool calling over a 262K-token context window. Use for long-document reasoning, agentic tool use, and cost-efficient batch inference. It matches chat on input and costs a fifth more on output, over about a quarter of its context.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call ternary-bonsai-2-27b. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m ternary-bonsai-2-27b <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.10 / \$0.60 per 1M input/output tokens over a 262,144-token context, this matches `/zerogpu-router:chat` on input and costs a fifth more on output, over about a quarter of its window. The model also understands images, but this skill sends the request as text through `chat_completions`, so image prompts are out of its reach.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
