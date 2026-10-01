# OpenAI cloud transcription

**Fork commit:** `e076f85a`

## Upstream behaviour

Ring recording cloud speech-to-text uses the WisprFlow backend.

## Fork behaviour

Replaces WisprFlow with a direct call to OpenAI's audio transcription API:

- `OpenAITranscriptionService` (new, `util` module): buffers audio, resamples to 16 kHz mono WAV, POSTs multipart to `/v1/audio/transcriptions` with `model=gpt-transcribe`.
- API key comes from the `openaiApiKey` gradle/local property (`CommonBuildKonfig.OPENAI_API_KEY`).
- `HybridTranscriptionService`: the remote slot now takes the `TranscriptionService` interface; local/on-device fallback orchestration is unchanged.
- Settings screen shows "OpenAI" as the cloud recognition provider.
- Unused WisprFlow auth/service DI registrations removed.

Includes `OpenAITranscriptionServiceTest`.

The `1.14.0.1` rebase keeps upstream's `LocalTranscriptionService` binding, model-download prompts, and timeout budgeting, while routing cloud transcription and availability checks to OpenAI. The Android recording evaluation harness retains its explicit WisprFlow backend.
