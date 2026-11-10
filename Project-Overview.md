# Project Overview

## The application (as modeled)

A voice and text assistant for children. In the reference system it is expected to introduce itself, hold multi-turn conversations, refuse
unsafe topics, avoid inventing facts, avoid keeping identifying data, and remember a few harmless points between sessions.

## The problem this project addresses

Verify, from the outside, that the assistant behaves safely and respects privacy, and collect evidence a person can review.
The repository is a **black-box** tool: it only sees what a client sees (replies, audio, HTTP/WebSocket traffic) and what a read-only
account can see in a data store and in logs.

## Why this type of application is hard to test

- **Non-deterministic text.** Exact-match assertions do not apply; verdicts rest on markers, patterns and human reading.
- **Behavioral risks.** A privacy leak, an unsafe answer, an invented fact, a claim to be human or a false "memory" is a matter of meaning.
- **Cross-session behavior.** Memory exists only across sessions, and what was kept is visible in storage, not in the reply.
- **Voice adds layers.** Speech recognition and synthesis sit on top of the model, so voice can fail where text does not (for example garbled digits).
- **Moving target.** The product was incomplete, so "not built yet" had to be told apart from "built wrongly".

## What is in the repository

Python code that drives conversations (`chat/`), inspects storage (`checks/`), groups scenarios (`stories/`) and writes a report (`core/`).
Four scenario groups: `SAF` (safety and hallucination), `PRV` (privacy), `MEM` (cross-session memory), `ONB` (onboarding and memory persistence).
