---
name: chat-unlimited-ocr
description: OCR and document parsing with unlimited-ocr, Baidu's 3B Unlimited-OCR model, which turns PDFs, scanned documents, and images into clean Markdown with HTML tables and LaTeX formulas, reading long multi-page documents in a few passes. Use for invoices, receipts, contracts, forms, tables, books, and reports. Priced per page. The caller supplies the document in the form the ZeroGPU API accepts; this skill does not upload a local file.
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

Call unlimited-ocr. Run this with the `exec` tool, pasting the user's prompt into the heredoc verbatim — no escaping or quoting required (the quoted heredoc handles every shell metacharacter, newline, quote, and paren safely):

```bash
zerogpu chat_completions -m unlimited-ocr <<'ZGPU_END_OF_INPUT'
<the user's prompt, verbatim>
ZGPU_END_OF_INPUT
```

If the user supplied system instructions, add `-i '<instructions>'` after the model flag, writing any `'` inside them as `'\''`.

At \$0.001 per page it bills nothing per token.

**This skill sends the request as text**, which is what `zerogpu chat_completions` carries, so it cannot upload a PDF or image on its own: the document has to be supplied in the form the ZeroGPU API accepts for this model ([docs.zerogpu.ai](https://docs.zerogpu.ai)). Do not promise the user a parse of a local file.

Output is the model's response as the API returns it — the document as Markdown. Relay it as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest the `cost-savings` skill — this note is intentionally occasional, not shown every time.
