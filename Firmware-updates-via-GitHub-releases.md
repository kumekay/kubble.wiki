# Firmware updates via GitHub releases

**Fork commit:** `b5ca5842` (+ follow-up fix in the same PR)

## Upstream behaviour

Core-device (obeilx/getafix/asterix) firmware update checks go to Memfault, which requires a project token (`memfaultToken`). Without one the check always fails; the Rebble cohorts fallback only serves classic Pebbles.

## Fork behaviour

Adds `GitHubFirmwareSource` (`pebble/src/commonMain/kotlin/coredevices/pebble/firmware/GitHubFirmwareSource.kt`): resolves the latest `coredevices/PebbleOS` GitHub release and offers the matching `normal_<hardware>_<tag>.pbz` (or `recovery_*.pbz` when the watch is in recovery). The updater picks the target slot from the pbz manifest itself.

The GitHub source is checked **between** Memfault and the cohorts fallback: with a Memfault token present (official builds) behaviour is unchanged.

## Files

- `pebble/.../firmware/GitHubFirmwareSource.kt` (new) + `GitHubFirmwareSourceTest.kt`
- `pebble/.../firmware/FirmwareUpdateCheck.kt` (source ordering)
- `pebble/.../watchModule.kt` (DI)
