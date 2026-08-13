# Battery screen local fallback

**Fork commit:** `e7df6cc4`

## Upstream behaviour

The Battery screen (`pebble/.../ui/BatterySettingsScreen.kt`) is a WebView of the proprietary battery-analytics web page at the `bugUrl` host (`/m/battery?email=...&googleIdToken=...`), gated behind Firebase sign-in and the "Send watch analytics" setting. With `bugUrl` empty (self-built forks) the screen dead-ends at the sign-in prompt. The cloud backend is not open source; there is no backend repo in the coredevices GitHub org.

## Fork behaviour

When `bugUrl` is not configured, the screen shows each connected watch's live battery level read over BLE (`ConnectedPebble.Battery.batteryLevel`, the same source the watch list uses), with battery icon, watch name and percentage; tapping a watch selects it for the history chart below. With `bugUrl` configured (official builds) the upstream sign-in + WebView flow is unchanged.

## Local battery history

The watch streams `native_heartbeat_record` analytics items over datalogging (tag 87). The record's packed format is fully defined in open-source PebbleOS (`src/fw/services/analytics/native.c` + `include/pbl/services/analytics/analytics.def`): little-endian, version 3, `u8 version + u64 unix timestamp + 20-byte build id` followed by fixed-order metrics. The fork decodes it in commonMain (`util/.../coredevices/heartbeat/HeartbeatRecord.kt`, schema-driven parser) and persists per serial to a `battery_stats` table in `coreapp.db` (`BatteryStatEntity`, auto-migration 9→10, 30-day retention), fed from `RealPebbleWebServices.uploadAnalyticsHeartbeat` regardless of the upload toggle — the data never leaves the device. The screen charts SOC over time for the selected watch, and shows a per-component active-time breakdown for the last 24 h (Bluetooth connected time, CPU active time from `cpu_running_pct`, `hrm_on_time_ms`, `backlight_on_time_ms`, `vibrator_on_time_ms`, `speaker_on_time_ms`) as horizontal bars with duration and share of the window — the local stand-in for the cloud page's consumption distribution. Each heartbeat record covers the window since the previous one (`prv_record_metrics(..., true)` in `native.c`), so the timers are per-window and sum meaningfully.

Stored fields: `battery_soc_pct`, `battery_soc_pct_min`, `battery_voltage`, `battery_tte_s`, `battery_charge_time_ms`, `battery_discharge_duration_ms`, `battery_temp_c`, plus the component timers above and `cpu_running_pct`. The parser schema was verified field-by-field against a local PebbleOS checkout (`include/pbl/services/analytics/analytics.def`, 101 fields, record version 3).

Parser unit tests include a total record-size check against the firmware's `_Static_assert` (567 bytes) plus truncation and trailing-bytes (forward-compat) cases. Memfault chunks (crash data) go to the Memfault SaaS and are out of scope.

## Migration note

The first installed build of this feature shipped the table as schema v10; the component
columns landed as v11 (not folded into v10) because devices that already ran the first
build carry the old v10 identity hash — reusing version 10 with a different hash crashes
at startup with "Room cannot verify the data integrity". Schema `10.json` in the repo is
deliberately the old shape so the 10→11 auto-migration can be computed for those devices.
