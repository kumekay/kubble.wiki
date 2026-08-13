# OpenAI cloud transcription

**Fork commit:** `6ad6a20d`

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
