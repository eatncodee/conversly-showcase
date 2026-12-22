# Conversly

Conversly is a real-time voice assistant for your own documents. You ask a question out loud in the browser, in Hindi, English or a mix of the two, and it answers from what your documents say. You can interrupt it at any time, as you would a person.

> **Source is private, available on request:** [github.com/eatncodee](https://github.com/eatncodee)
>
> This page covers what it does and how well it does it. The implementation is not described here.

## Demo

> **Placeholder: demo video or screenshot to be added.**

## What it does

- **Answers out loud, quickly.** The first spoken response comes in a median 2.5 s, down from 5.3 s in the first version.
- **Shows live captions** while you are still speaking.
- **Lets you interrupt.** Talk over it and it stops and listens. If you only said "okay" or coughed, it carries on where it was.
- **Remembers what you actually heard.** After an interruption, follow-ups build on the part of the answer that was spoken.
- **Waits while you think.** It tells a pause in the middle of a question from the end of one, most of the time.
- **Works across languages.** Questions in Hindi can find answers in English documents.
- **Shows its sources,** and is built to say so when the documents don't hold the answer.
- **Keeps going when a provider fails.** A backup voice takes over, and errors are spoken instead of leaving silence.
- **Controls access and cost.** It has invite-only access, usage limits, a daily spending cap and a cost record for every turn.

## Key results

| What | Before | After | How it was measured |
|---|---|---|---|
| Last word to first spoken response | 5.3 s median | **2.5 s** median (2.1–4.8 s) | Old app: 5 runs of one question. New app: 9 live turns of mixed questions. The first sound may be a short filler such as "let me check that". |
| End of turn to final transcript | ~550 ms | **35–40 ms** | Live runs |
| User starts talking over the reply to speech stopping | not measured | **0.44–0.80 s** | 8 live runs |
| LLM's first text | 4.35 s median | **1.76 s** median | 12 questions per side |
| Questions whose evidence reaches the LLM | 52% | **76%** | 179 questions over 10,013 indexed pieces, with about the same amount of context |
| Document search time | not compared | **36 ms** median | Same 10,013 pieces, on a laptop CPU |

The first row compares the whole app before and after. It is not a controlled test of one change.

**Testing:** 338 automated tests pass. A separate check breaks 43 behaviours on purpose, one at a time, and the tests catch all 43.

## Architecture

```mermaid
flowchart LR
  user["Browser<br/>microphone and speaker"]
  turn["Speech and<br/>turn detection"]
  stt["Streaming<br/>speech-to-text"]
  search[("Local<br/>document search")]
  llm["LLM"]
  tts["Streaming voice<br/>with a backup"]

  user -->|"live audio (WebRTC)"| turn
  turn --> stt
  stt --> search
  search --> llm
  llm --> tts
  tts -->|"live audio (WebRTC)"| user
  turn -.->|"user interrupts: stop speaking"| tts
```

## Tech stack

Python, FastAPI, LiveKit (WebRTC), Silero VAD, Sarvam speech-to-text, Gemini, Cartesia text-to-speech with Sarvam as the backup voice, ChromaDB, SQLite, pytest, Docker and GitHub Actions.

## Limits

- **Not deployed publicly.** It has been run on a laptop against the live speech, LLM and LiveKit services.
- **The latency samples are small.** Most of the remaining wait is the LLM, on a free-tier key whose speed varies a lot between calls.
- **The search scores may be a little high.** The search was tuned on the same questions it is scored on, and the "before" score is a re-run of the old search under slightly different conditions from the old app.
- **Only Hindi, English and a mix of the two were tested.**
- **Echo was checked only in my own calls,** not across different devices and browsers.

## Source

Source is private, available on request: [github.com/eatncodee](https://github.com/eatncodee)
