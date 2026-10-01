# Firmware updates via GitHub releases

**Fork commit:** `b5ca5842` (+ follow-up fix in the same PR)

## Upstream behaviour

As of release `1.14.0.1`, Core-device (obelix/getafix/asterix) firmware update checks go directly to the Core Devices eng-dash OTA backend. Self-built forks have no configured `bugUrl` or backend credentials. Rebble cohorts only serves classic Pebbles.

## Fork behaviour

Adds `GitHubFirmwareSource` (`pebble/src/commonMain/kotlin/coredevices/pebble/firmware/GitHubFirmwareSource.kt`): resolves the latest `coredevices/PebbleOS` GitHub release and offers the matching `normal_<hardware>_<tag>.pbz` (or `recovery_*.pbz` when the watch is in recovery). The updater picks the target slot from the pbz manifest itself.

The fork uses eng-dash when `bugUrl` is configured, then falls back to GitHub releases on a failed check, followed by Rebble cohorts. Empty `bugUrl` skips eng-dash entirely. Upstream removed Memfault OTA, so the previous Memfault leg is no longer present.

The `1.14.0.1` rebase retains upstream's version/recovery-aware cache and its rule against caching failed checks.

## Files

- `pebble/.../firmware/GitHubFirmwareSource.kt` (new) + `GitHubFirmwareSourceTest.kt`
- `pebble/.../firmware/FirmwareUpdateCheck.kt` (source ordering)
- `pebble/.../watchModule.kt` (DI)
