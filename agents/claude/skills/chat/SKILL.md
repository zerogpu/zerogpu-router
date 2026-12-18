---
name: chat
description: Chat reply via ZeroGPU's default chat model, deepseek-v4.1-flash (sparse MoE, 1M-token context, function calling), or gpt-oss-120b (120B MoE, 131K context) when the request names it. Use when the user wants an answer from a ZeroGPU model rather than Claude, including long documents, multi-step instructions, and harder general-knowledge questions.
argument-hint: "<text> [-m gpt-oss-120b]"
allowed-tools: Bash(zerogpu chat_completions *)
---

Answer the prompt in the request below on a ZeroGPU model. Run this with the Bash tool, pasting the prompt into the heredoc verbatim — no escaping, the quoted heredoc handles every shell metacharacter, newline, quote, and paren:

```bash
zerogpu chat_completions -m deepseek-v4.1-flash <<'ZGPU_END_OF_INPUT'
<the prompt, verbatim>
ZGPU_END_OF_INPUT
```

Defaults to `deepseek-v4.1-flash` (\$0.10 / \$0.50 per 1M input/output tokens, 1,048,576-token context, function calling). Use `-m gpt-oss-120b` instead (120B MoE, \$0.15 / \$0.60 per 1M input/output tokens, 131,072-token context) only when the request asks for it.

Output is the assistant's answer as plain text. Both models produce a reasoning trace, which the Chat Completions response carries separately, so only the final answer is printed. Relay that answer as-is, without rewriting or expanding it.

For multilingual prompts, use `/zerogpu-router:chat-qwen`. Over the same 1M-token window, `/zerogpu-router:chat-inkling` costs half as much on input and output, `/zerogpu-router:chat-glm-5-3-flash` costs three fifths as much on output for code and agentic work, and `/zerogpu-router:chat-gpt-4-1-mini` costs four times as much on input and over three times on output when instruction following and tool calling matter most.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings`. This note is intentionally occasional, not shown every time.

Request: $ARGUMENTS
