---
name: chat-gemma
description: Chat with gemma-4-31b-it, Google DeepMind's 31B dense multimodal Gemma 4 instruct model, over a 262K-token context window. Use for general assistant tasks, long-document understanding, and content summarisation. Prefer chat-gemma-4-26b-a4b-it when price matters — it is half the price on input over the same window.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call gemma-4-31b-it. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m gemma-4-31b-it <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.20 / \$0.40 per 1M input/output tokens over a 262,144-token context, this costs twice `/zerogpu-router:chat-gemma-4-26b-a4b-it` on input and the same on output. The model also accepts images, but this skill sends the request as text through `chat_completions`, so image prompts are out of its reach.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
