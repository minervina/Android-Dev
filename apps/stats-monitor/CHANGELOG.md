# Changelog

All notable releases of **Stats Monitor** (`com.minervina.statsmonitor`).

## [2.0] - 2026-12-17
### Added
- **Home-Screen Android AppWidgets**:
  - Compact Quick-Stats Widget (`4x1`, resizable) with live RAM, Storage, Battery, Health score, network summary, and tap-to-refresh.
  - Detailed Telemetry Dashboard Widget (`4x2`, resizable) with live progress bars, CPU/Network/Uptime lines, and instant refresh.
  - One-tap **Pin Widget** dialog (Android 8.0+) and **Sync Widgets** action.
- **Custom In-App Visual Widgets**:
  - 4 `RadialGaugeView` circular arc gauges (Health Score, RAM, Storage, Battery).
  - 60-sample multi-series `TelemetryChartView` live sparkline graph (RAM %, CPU %, JVM Heap %, network throughput).
- **10x Deep Telemetry Engine (140+ Live Metrics)**:
  - Per-core CPU clocks, governors, `/proc/loadavg`, process CPU % delta, and thread/context-switch stats.
  - `Debug.MemoryInfo` PSS breakdown, Native/JVM heaps, `/proc/self/status`, and `/proc/meminfo` (Swap/Buffers/Cached/Slab).
  - Multi-partition storage (`/data`, `/system`, external, app directories, APK size).
  - `BatteryManager` live/avg current, charge/energy counters, and `PowerManager` thermal/Doze states.
  - Real-time `SensorManager` hardware sensor streams and complete hardware sensor inventory.
  - `LinkProperties` (interface, MTU, IPv4/IPv6, DNS, routes) and `TrafficStats` live RX/TX throughput rates.
  - Display modes/HDR/brightness, `AudioManager` stream volumes, OS/kernel/security diagnostics, and awake vs deep-sleep uptime.
- **Console Controls**: Configurable polling interval (`0.5s`–`5s` / `Paused`), 10 category filter tabs, `Clear Graph`, `Run GC`, `Copy Report`, and `Share` report.

## [1.0] - 2026-12-17
### Added
- Initial pure-Android SDK Stats Monitor release (`com.minervina.statsmonitor`, API 24–35) with 2-second auto-refresh dashboard covering RAM/JVM heap, internal storage, battery, CPU cores/ABI/CPU0 clock, network connectivity, and device/OS/uptime.
