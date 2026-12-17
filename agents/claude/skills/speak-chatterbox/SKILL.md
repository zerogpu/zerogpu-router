---
name: speak-chatterbox
description: Generate speech from text with chatterbox, the original 0.5B Resemble AI Chatterbox model, for expressive English text-to-speech with zero-shot voice cloning and control over guidance and exaggeration. Use when the user asks to read English text aloud, narrate it, or turn it into audio with the larger Chatterbox model. For the cheapest speech, use speak (chatterbox-nano) — this costs half again as much per minute.
argument-hint: "<text>"
allowed-tools: Bash(zerogpu chat_completions *)
---

Call chatterbox. `$ARGUMENTS` is the raw text to speak — pass it verbatim, no escaping or quoting required (the heredoc below handles every shell metacharacter, newline, quote, and paren safely):

```!
zerogpu chat_completions -m chatterbox <<'ZGPU_END_OF_INPUT'
$ARGUMENTS
ZGPU_END_OF_INPUT
```

Output is the model's response as the API returns it. Report what was synthesized and relay the response's own reference to the audio — do not print an encoded audio payload back to the user.

At \$0.015 per minute of generated audio, billed per second and rounded up to the next whole second per request, it costs half again as much as `/zerogpu-router:speak` (`chatterbox-nano`, \$0.01 per minute) and bills nothing per token. `zerogpu chat_completions` writes the response to stdout and takes no output-file option, so this skill does not save a playable file; if the user needs one, say so rather than reporting a path that does not exist. For the other direction, `/zerogpu-router:transcribe` is the speech-to-text route.

Savings note: only if the command output literally contains a line starting with `💰 ZeroGPU savings`, append that exact line, unchanged, as the last line of your reply. If no such line is present, say nothing about savings and do not mention or suggest `/zerogpu-router:cost-savings` — this note is intentionally occasional, not shown every time.
