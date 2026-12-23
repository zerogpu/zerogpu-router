---
name: chat-ergo
description: Chat with ergo-1.0, Amazon's open-weight 1.1T-parameter mixture-of-experts model (55B active), which always reasons, over a 1M-token context window. Use for long-horizon agentic and software work where capability matters more than price. It is the most expensive model on the platform, ten times chat on input and six times on output.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call ergo-1.0. `$ARGUMENTS` is the raw prompt — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m ergo-1.0 <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$1.00 / \$3.00 per 1M input/output tokens over a 1,048,576-token context, this is the priciest of the 1M-context models and the most expensive model on the platform — two and a half times `/zerogpu-router:chat-gpt-4-1-mini` on input and nearly twice on output, and ten times `/zerogpu-router:chat` on input and six times on output. Prefer it for long-horizon agentic and software work where capability matters more than price.

Output is the assistant's answer as plain text. Relay the answer as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
