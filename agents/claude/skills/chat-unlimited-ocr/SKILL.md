---
name: chat-unlimited-ocr
description: OCR and document parsing with unlimited-ocr, Baidu's 3B Unlimited-OCR model, which turns PDFs, scanned documents, and images into clean Markdown with HTML tables and LaTeX formulas, reading long multi-page documents in a few passes. Use for invoices, receipts, contracts, forms, tables, books, and reports. Priced per page. The caller supplies the document in the form the ZeroGPU API accepts; this skill does not upload a local file.
argument-hint: "<request>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call unlimited-ocr. `$ARGUMENTS` is the raw request — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m unlimited-ocr <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

At \$0.001 per page it bills nothing per token.

**This skill sends the request as text**, which is what `zerogpu chat_completions` carries, so it cannot upload a PDF or image on its own: the document has to be supplied in the form the ZeroGPU API accepts for this model ([docs.zerogpu.ai](https://docs.zerogpu.ai)). Do not promise the user a parse of a local file.

Output is the model's response as the API returns it — the document as Markdown. Relay it as-is — do not rewrite or expand it.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
