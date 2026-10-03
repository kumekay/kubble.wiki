# Kubble wiki

Kubble (`kumekay/kubble`) is a personal fork of [coredevices/mobileapp](https://github.com/coredevices/mobileapp), the Pebble/Core companion app. This wiki documents every deviation the fork makes from `upstream/master`, so rebases and future work know what is fork-specific and why.

## Ground rules for the fork

- Internal-only gradle properties (`memfaultToken`, `bugUrl`, `tokenUrl`) are intentionally **empty** in self-built forks. Missing Core Devices backend credentials are not a bug: cloud-dependent features get local fallbacks instead.
- All changes stay in the fork; nothing is pushed or PR'd against the coredevices upstream.
- Whenever a change diverges from upstream behaviour, it gets a page (or a section) here.

## Deviations from upstream

- [App rename to Kubble](App-rename)
- [Firmware updates via GitHub releases](Firmware-updates-via-GitHub-releases)
- [OpenAI cloud transcription](OpenAI-cloud-transcription)
- [Version name from upstream release tag and commit ID](Version-name)
- [Battery screen local fallback](Battery-screen-local-fallback)

## Configuration and maintenance

- [Personal Firebase on Android](Android-Firebase)
- [Manual upstream rebases](Upstream-rebases)
