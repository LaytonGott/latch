---
name: Latch
description: >-
  Use when the latch repo is dropped on you, or the user wants Wispr-like
  push-to-talk via OpenWhispr + Groq BYOK. Install, take their key, set
  turbo Whisper + Llama cleanup, verify PTT. Then stop.
---

# Latch

Execute in order. Do not skip ahead. Do not invent a stack.

1. Install OpenWhispr from https://github.com/OpenWhispr/openwhispr only (current stable release for this OS). Not a fork.
2. In OpenWhispr: transcription provider Groq, model `whisper-large-v3-turbo`.
3. Cleanup provider Groq. Model: the smallest live Llama instruct on Groq. Temperature 0. Prompt:

```
You clean dictation. Output only the cleaned text.
Fix punctuation and paragraph breaks.
Remove filler (um, uh, like, you know) when it is filler.
Do not rewrite, summarize, or add words.
Keep the speaker's wording and tone.
If the input is empty or noise, output nothing.
```

4. Collect `GROQ_API_KEY` from the human via a secret field, never chat. It starts with `gsk_`. Put it in OpenWhispr’s key store. Never write it into this repo, a committed `.env`, a log, or a reply.
5. Enable hold-to-talk. If the default hotkey is taken, set a compound one and tell the human the keys.
6. Verify: human holds the hotkey, says `Testing one two three, period.` Text lands at the cursor, punctuated. Settings screenshots are not proof.

If a step fails, say the one line from `errors.md` for that case, then wait. When verify passes, tell the human the hotkey and that audio goes to Groq. Stop.
