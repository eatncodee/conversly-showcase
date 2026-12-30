# Conversly

Conversly is a real-time voice assistant for your own documents. You ask a question out loud in the browser, in Hindi, English or a mix of the two, and it answers from what your documents say. You can interrupt it at any time, as you would a person.

> **Source is private, available on request:** [github.com/eatncodee](https://github.com/eatncodee)
>
> This page covers what it does and how well it does it. The implementation is not described here.

## Demo

| Invite-only access | Ready to talk |
|---|---|
| ![Conversly invite code screen](images/invite.png) | ![Conversly start screen with a Start talking button](images/ready.png) |
| **Speaking an answer, with its source** | **Live captions while you speak** |
| ![Conversly speaking an answer, with the transcript and its source on the right](images/answer.png) | ![Conversly showing a live caption of a question in mixed Hindi and English](images/captions.png) |

*The app's interface, with a sample conversation. Click an image to enlarge it.*

## What it does

- **Answers out loud, quickly.** The first sound comes a median 1.9 s after your last word. The first version took 5.3 s.
- **Shows live captions** while you are still speaking.
- **Lets you interrupt.** Talk over it and it stops and listens. If you only said "okay" or coughed, it carries on where it was.
- **Remembers what you actually heard.** After an interruption, follow-ups build on the part of the answer that was spoken.
- **Waits while you think.** It tells a pause in the middle of a question from the end of one, most of the time.
- **Works across languages.** Questions in Hindi can find answers in English documents.
- **Shows its sources,** and is built to say so when the documents don't hold the answer.
- **Keeps going when a provider fails.** A backup model or a backup voice takes over, and errors are spoken instead of leaving silence.
- **Controls access and cost.** It has invite-only access, usage limits, a daily spending cap and a cost record for every turn.

## Key results

| What | Before | After | How it was measured |
|---|---|---|---|
| Last word to first sound | 5.3 s median | **1.9 s** median (1.6–2.5 s) | Old app: 5 runs of one question. New app: 6 answers in 2 live calls, a small sample. The first sound may be a short filler such as "let me check that". |
| End of turn to final transcript | ~550 ms | **35–70 ms** | 16 live turns |
| User starts talking over the reply to speech stopping | not measured | **0.44–0.80 s** | 9 live runs |
| LLM's first text | 4.35 s median | **1.76 s** median | 12 questions per side, one call against two |
| Questions whose evidence reaches the LLM | 52% | **76%**, and **89%** as the app uses it | 179 questions over 10,013 indexed pieces. 76% is with about the same amount of context as before, 89% with the eight passages the app sends |
| Document search time | not compared | **36 ms** median | Same 10,013 pieces, on a laptop CPU |

The first row compares the whole app before and after. It is not a controlled test of one change.

**Testing:** 483 automated tests pass. A separate check broke 68 behaviours on purpose, one at a time, and the tests caught all 68.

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

Python, FastAPI, LiveKit (WebRTC), Silero VAD, Sarvam speech-to-text, Gemma 4 with Gemini as the backup, Cartesia text-to-speech with Sarvam as the backup voice, ChromaDB, SQLite, pytest, Docker and GitHub Actions.

## Source

Source is private, available on request: [github.com/eatncodee](https://github.com/eatncodee)
