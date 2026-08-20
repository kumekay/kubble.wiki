# Version name from upstream timestamp

**Fork commit:** `3863749e`

## Upstream behaviour

`versionName` is `git describe` of the newest tag anywhere in the repo. The fork carries no tags, so this always yielded `"unknown"`.

## Fork behaviour

`androidApp/build.gradle.kts` now derives `versionName` as
`<UTC commit timestamp of merge-base(HEAD, upstream/master)>+<short HEAD sha>`,
e.g. `2026-08-12T14:03:44Z+b5ca5842`. The timestamp reflects the upstream base the fork sits on; the short sha identifies the fork tip. `versionCode` retains upstream's tag-derived numeric format.
