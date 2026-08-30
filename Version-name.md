# Version name from upstream release tag and commit ID

**Fork commits:** `b4393e76`, `69f80b04`

## Upstream behaviour

Core Devices publishes numeric release tags such as `1.10.0.2`. Android derives `versionName` from the most recent tag reachable from `HEAD`, and packs that tag into `versionCode`.

## Fork behaviour

Kubble's Android `versionName` combines the upstream release tag with the short fork commit ID, for example `1.10.0.2+69f80b04`. This identifies both the upstream release base and the exact fork build. `versionCode` remains derived from the numeric tag.

Updating the upstream base is deliberately manual: when asked to `rebase-upstream`, an agent finds the latest numeric upstream release tag, rebases the linear stack of fork-only commits onto it, verifies the result, and pushes both the rewritten fork branch and the upstream tag to `origin`. There is no scheduled fork-sync workflow because conflicts and fork-specific behaviour require review during each rebase.
