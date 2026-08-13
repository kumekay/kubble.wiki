# Battery screen local fallback

**Status:** local change, pending commit

## Upstream behaviour

The Battery screen (`pebble/.../ui/BatterySettingsScreen.kt`) is a WebView of the proprietary battery-analytics web page at the `bugUrl` host (`/m/battery?email=...&googleIdToken=...`), gated behind Firebase sign-in and the "Send watch analytics" setting. With `bugUrl` empty (self-built forks) the screen dead-ends at the sign-in prompt.

## Fork behaviour

When `bugUrl` is not configured, the screen instead shows each connected watch's live battery level read over BLE (`ConnectedPebble.Battery.batteryLevel`, the same source the watch list uses), with battery icon, watch name and percentage; when nothing is connected it says so. With `bugUrl` configured (official builds) the upstream sign-in + WebView flow is unchanged.

## Planned follow-up

Local battery history: the watch already streams `native_heartbeat_record` analytics items over datalogging (tag 87), whose packed format is fully defined in open-source PebbleOS (`src/fw/services/analytics/native.c` + `include/pbl/services/analytics/analytics.def`) and includes `battery_soc_pct`, voltage, time-to-empty, charge/discharge durations and temperature. Plan: decode these in commonMain, persist a `BatteryStatEntity` in `coreapp.db` (auto-migration 9→10), and chart history in this screen. The cloud backend itself is not open source; Memfault chunks (crash data) are SaaS and out of scope.
