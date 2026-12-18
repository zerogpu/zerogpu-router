---
name: chat-ternary
description: Chat with ternary-bonsai-2-27b (Bonsai 2 27B), PrismML's 27B reasoning model derived from Qwen3.8-27B, with coding, mathematics, and tool calling over a 262K-token context window. Use for long-document reasoning, agentic tool use, and cost-efficient batch inference. It matches chat on input and costs a fifth more on output, over about a quarter of its context.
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

Call ternary-bonsai-2-27b. Run this with the `exec` tool, pasting the user's prompt into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m ternary-bonsai-2-27b <<'ZGPU_END_OF_INPUT'
<the user's prompt, verbatim>
ZGPU_END_OF_INPUT
```

If the user supplied system instructions, add `-i '<instructions>'` after the model flag, writing any `'` inside them as `'\''`.

At \$0.10 / \$0.60 per 1M input/output tokens over a 262,144-token context, this matches `chat` on input and costs a fifth more on output, over about a quarter of its window. The model also understands images, but this skill sends the request as text through `chat_completions`, so image prompts are out of its reach.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
