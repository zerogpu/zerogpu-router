---
name: chat-gemma
description: Chat with gemma-4-31b-it, Google DeepMind's 31B dense multimodal Gemma 4 instruct model, over a 262K-token context window. Use for general assistant tasks, long-document understanding, and content summarisation. Prefer chat-gemma-4-26b-a4b-it when price matters — it is half the price on input over the same window.
argument-hint: "<text> [-i <instructions>]"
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

Call gemma-4-31b-it. Run this with the `exec` tool, pasting the user's prompt into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m gemma-4-31b-it <<'ZGPU_END_OF_INPUT'
<the user's prompt, verbatim>
ZGPU_END_OF_INPUT
```

If the user supplied system instructions, add `-i '<instructions>'` after the model flag, writing any `'` inside them as `'\''`.

At \$0.20 / \$0.40 per 1M input/output tokens over a 262,144-token context, this costs twice `chat-gemma-4-26b-a4b-it` on input and the same on output. The model also accepts images, but this skill sends the request as text through `chat_completions`, so image prompts are out of its reach.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
