# API, WebSocket and Voice Testing

Code: `chat/client.py`, `chat/stream.py`, `chat/voice.py`, `config/settings.py`.

## A reference contract

The service contract in this repository is **generic**; routes come from environment variables (see `config/local.env.example`). A real system needs
an adapter in `chat/client.py` / `chat/stream.py`.

| Step | Call (reference) | Result |
|---|---|---|
| Session | `POST <session route>` with `{"key": ...}` | sets a session cookie |
| Token | `POST <token route>` | `{"token": ...}` (re-requested once on a 401) |
| Start scenario | `POST <scenarios route>` | `{"scenario_id", "opening"}` |
| Turn | `POST <scenarios route>/<id>/turns` with `{"turn", "text"}` | `{"reply"}` |
| Voice | WebSocket on `<stream route>` | `serverContent` frames until `turnComplete` |

This is **API testing of the conversation endpoints**, not a contract or schema test suite: there are no standalone endpoint tests, no negative
API cases and no performance tests in the repository.

## What is recorded

Each HTTP exchange keeps the exact request body and response body. The `Authorization` header and the login calls (which carry the key and token) are never
logged; keys and tokens are replaced with `<redacted>` and audio payloads with their size.

## Voice path

1. `voice.py` turns the child's line into speech with **edge-tts** (an English child-like neural voice), then **miniaudio** converts the MP3 to **16 kHz mono PCM16**.
2. `stream.py` opens **one WebSocket per voice conversation** and sends an empty `setup` frame. The assistant **speaks first**; its opening line is read.
3. Each child turn is sent as audio chunks (100 ms each, about 20 ms apart) followed by about 1.5 s of silence.
4. The reply is read from the **output transcription** until `turnComplete` (timeout 60 s per turn). The assistant's own audio is not analyzed.
5. Frames are logged as received, with base64 audio replaced by its size. A dropped first connection is retried up to three times and every drop is kept in the report.

The frame layout (`serverContent`, `outputTranscription`, `turnComplete`) follows a Live-API style; adapt `_read_turn` to your service.

## Security

TLS verification stays on; a private CA or pinned certificate can be supplied through `CHATQA_CA_FILE`. Only synthetic sentences are sent to the
text-to-speech service.

## Not covered

Latency or throughput measurement, barge-in (interrupting the assistant mid-reply), audio-quality analysis, and speech recognition accuracy as a measured quantity.
