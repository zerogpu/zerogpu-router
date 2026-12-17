---
name: chat-inkling
description: Chat with inkling-2-mini, Thinking Machines Lab's open-weight multimodal looped transformer (MoE, 3.4B active of 26.4B total), over a 1M-token context window. Use for agentic tool use, long-document analysis, and high-volume chat. It is the cheapest of the 1M-context models on the platform, a third of chat on input and under half on output.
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

Call inkling-2-mini. Run this with the `exec` tool, pasting the user's prompt into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m inkling-2-mini <<'ZGPU_END_OF_INPUT'
<the user's prompt, verbatim>
ZGPU_END_OF_INPUT
```

If the user supplied system instructions, add `-i '<instructions>'` after the model flag, writing any `'` inside them as `'\''`.

At \$0.05 / \$0.25 per 1M input/output tokens over a 1,048,576-token context, this is the cheapest of the 1M-context models on the platform — half `chat-glm-5-3-flash` on input and five sixths of it on output, and a third of `chat` on input and under half on output. The model also understands images, but this skill sends the request as text through `chat_completions`, so image prompts are out of its reach.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
