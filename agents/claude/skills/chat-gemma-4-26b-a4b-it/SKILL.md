---
name: chat-gemma-4-26b-a4b-it
description: Chat with gemma-4-26b-a4b-it, Google DeepMind's instruction-tuned Gemma 4 Mixture-of-Experts model (25.2B), over a 262K-token context window. Use for general chat and instruction following over long inputs where price matters. It is half chat-gemma on input and the same on output, over the same window.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call gemma-4-26b-a4b-it. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m gemma-4-26b-a4b-it <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.10 / \$0.40 per 1M input/output tokens over a 262,144-token context, this costs half `/zerogpu-router:chat-gemma` on input and the same on output, and matches `/zerogpu-router:chat` on input at four fifths of its output price, over about a quarter of its window.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
