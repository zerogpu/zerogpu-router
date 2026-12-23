---
name: chat-ergo
description: Chat with ergo-1.0, Amazon's open-weight 1.1T-parameter mixture-of-experts model (55B active), which always reasons, over a 1M-token context window. Use for long-horizon agentic and software work where capability matters more than price. It is the most expensive model on the platform, ten times chat on input and six times on output.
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

Call ergo-1.0. Run this with the `exec` tool, pasting the user's prompt into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m ergo-1.0 <<'ZGPU_END_OF_INPUT'
<the user's prompt, verbatim>
ZGPU_END_OF_INPUT
```

If the user supplied system instructions, add `-i '<instructions>'` after the model flag, writing any `'` inside them as `'\''`.

At \$1.00 / \$3.00 per 1M input/output tokens over a 1,048,576-token context, this is the priciest of the 1M-context models and the most expensive model on the platform — two and a half times `chat-gpt-4-1-mini` on input and nearly twice on output, and ten times `chat` on input and six times on output. Prefer it for long-horizon agentic and software work where capability matters more than price.

Output is the assistant's answer as plain text. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
