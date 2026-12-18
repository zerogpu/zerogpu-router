---
name: chat-deepseek
description: Chat with deepseek-v4.1-flash-1017, the pinned 1017 snapshot of DeepSeek V4.1 Flash, a sparse MoE model on DeepSeek's Causal Encoder-Decoder architecture with a 1M-token context window, function calling, and fast non-thinking replies alongside higher-effort reasoning. Use for large codebases, long documents, extended conversations, and multi-step agent tasks when outputs must stay stable from run to run. Same price and context as chat-deepseek-v4-1-flash.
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

Call deepseek-v4.1-flash-1017. Run this with the `exec` tool, pasting the user's prompt into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m deepseek-v4.1-flash-1017 <<'ZGPU_END_OF_INPUT'
<the user's prompt, verbatim>
ZGPU_END_OF_INPUT
```

If the user supplied system instructions, add `-i '<instructions>'` after the model flag, writing any `'` inside them as `'\''`.

At \$0.10 / \$0.50 per 1M input/output tokens over a 1,048,576-token context, this matches `chat-deepseek-v4-1-flash` on price and window. The snapshot is pinned, so outputs stay stable; prefer it over `chat-deepseek-v4-1-flash` when a pipeline depends on the model's behaviour not changing.

Output is the assistant's answer as plain text — the model's reasoning trace comes back in a separate field and is not printed. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
