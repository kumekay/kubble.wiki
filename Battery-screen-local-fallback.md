# Battery screen local fallback

**Fork commits:** `0fd67974`, `d3c67677`

## Upstream behaviour

The Battery screen (`pebble/.../ui/BatterySettingsScreen.kt`) is a WebView of the proprietary battery-analytics web page at the `bugUrl` host (`/m/battery?email=...&googleIdToken=...`), gated behind Firebase sign-in and the "Send watch analytics" setting. With `bugUrl` empty (self-built forks) the screen dead-ends at the sign-in prompt. The cloud backend is not open source; there is no backend repo in the coredevices GitHub org.

## Fork behaviour

When `bugUrl` is not configured, the screen recreates the cloud dashboard in shared Compose UI. It has the same horizontally scrolling watch/serial selector, teal summary card, battery estimate and three-day SOC chart, interactive `% drop` / `Heavy app` tags, component-impact pie chart, and health-setting advice. Known disconnected watches and watches with stored history remain selectable; a connected watch's current percentage still comes directly from BLE (`ConnectedPebble.Battery.batteryLevel`). With `bugUrl` configured (official builds), the upstream sign-in + WebView flow is unchanged.

## Local battery history

The watch streams `native_heartbeat_record` analytics items over datalogging (tag 87). The record's packed format is fully defined in open-source PebbleOS (`src/fw/services/analytics/native.c` + `include/pbl/services/analytics/analytics.def`): little-endian, version 3, `u8 version + u64 unix timestamp + 20-byte build id` followed by fixed-order metrics. The fork decodes it in commonMain (`util/.../coredevices/heartbeat/HeartbeatRecord.kt`, schema-driven parser) and persists per serial to a `battery_stats` table in `coreapp.db` (`BatteryStatEntity`, auto-migration 9→10, 30-day retention), fed from `RealPebbleWebServices.uploadAnalyticsHeartbeat` regardless of the upload toggle — the data never leaves the device.

The cloud-style summary uses the firmware's time-to-empty estimate. The chart and hourly tags use SOC, reported SOC drop, and app CPU time. The pie chart treats explicit component timers (Bluetooth, heart-rate monitor, vibrator, backlight, and speaker) as their shares of the displayed window and attributes the remainder to System. Each heartbeat record covers the window since the previous one (`prv_record_metrics(..., true)` in `native.c`), so these timers are per-window. Health advice is driven by the settings captured in the latest heartbeat rather than hard-coded.

Stored fields include `battery_soc_pct`, `battery_soc_pct_drop`, `battery_soc_pct_min`, `battery_voltage`, `battery_tte_s`, charge/discharge duration and temperature; component timers; CPU and app CPU percentages; watchface name; and the relevant health/HR settings. The parser schema was verified field-by-field against a local PebbleOS checkout (`include/pbl/services/analytics/analytics.def`, 101 fields, record version 3).

Parser unit tests include a total record-size check against the firmware's `_Static_assert` (567 bytes) plus truncation and trailing-bytes (forward-compat) cases. Memfault chunks (crash data) go to the Memfault SaaS and are out of scope.

## Migration note

The first installed build of this feature shipped the table as schema v10; the component
columns landed as v11 (not folded into v10) because devices that already ran the first
build carry the old v10 identity hash — reusing version 10 with a different hash crashes
at startup with "Room cannot verify the data integrity". Schema `10.json` in the repo is
deliberately the old shape so the 10→11 auto-migration can be computed for those devices.
Schema v12 adds the cloud-dashboard fields (SOC drop, app CPU, watchface, and health settings)
through an 11→12 auto-migration.
