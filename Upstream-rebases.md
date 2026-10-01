# Manual upstream rebases

## 2026-10-01 — upstream 1.14.0.1

Replayed all eight fork-only commits as a linear stack onto upstream release tag `1.14.0.1` (`90b9caa3`). Resulting fork tip: `ecd45f86`.

Conflict resolutions:

- OpenAI transcription keeps upstream's `LocalTranscriptionService` DI binding, model-download manager, prompts, and timeout budgeting. New cloud-availability checks use OpenAI, and its implementation accepts the new overall-timeout parameter. The Android recording evaluation harness keeps an explicitly selected WisprFlow backend.
- Core-device OTA retains the GitHub fallback despite upstream switching to eng-dash as its primary source. An empty `bugUrl` skips eng-dash. Upstream's improved firmware cache is retained, and its removal of Memfault OTA is respected.

App rename, battery history/dashboard, database schemas, and tag-plus-commit versioning are preserved. The four upstream commits after the release tag are not included.

Backup branches created before rewriting master:

- `backup/local-master-20261001-141916`
- `backup/origin-master-20261001-141916`
- `backup/checkout-20261001-141916`

The checkout was clean, so no stash was needed. The original feature branches are unchanged.

Verification (JDK 17):

- `./gradlew :androidApp:assembleDebug :util:testAndroidHostTest :pebble:testAndroidHostTest --stacktrace` — passed.
- `./gradlew testDebugUnitTest testAndroidHostTest jvmTest lintDebug --stacktrace` — passed; 1,423 tests passed and 5 skipped, with no failures or errors.
- Existing fork database schemas are unchanged.
- APK reports label `Kubble`, version `1.14.0.1+ecd45f86`, and version code `11400001`.

The Android build uses the supplied dummy Firebase configuration, as upstream CI does. No private backend credentials were added. APK copied to `~/notes/exchange/kubble-1.14.0.1+ecd45f86-debug.apk`; no device installation or iOS build was performed.
