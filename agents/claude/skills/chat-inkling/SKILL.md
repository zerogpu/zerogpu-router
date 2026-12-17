---
name: chat-inkling
description: Chat with inkling-2-mini, Thinking Machines Lab's open-weight multimodal looped transformer (MoE, 3.4B active of 26.4B total), over a 1M-token context window. Use for agentic tool use, long-document analysis, and high-volume chat. It is the cheapest of the 1M-context models on the platform, a third of chat on input and under half on output.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call inkling-2-mini. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m inkling-2-mini <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.05 / \$0.25 per 1M input/output tokens over a 1,048,576-token context, this is the cheapest of the 1M-context models on the platform — half `/zerogpu-router:chat-glm-5-3-flash` on input and five sixths of it on output, and a third of `/zerogpu-router:chat` on input and under half on output. The model also understands images, but this skill sends the request as text through `chat_completions`, so image prompts are out of its reach.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
