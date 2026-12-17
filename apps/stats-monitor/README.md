# Stats Monitor Pro (Android)

Lightweight, pure-Android SDK real-time system telemetry monitor and home-screen widget suite with zero third-party dependencies.

## Package Details

| Property | Value |
| :--- | :--- |
| **APK File** | [`stats-monitor.apk`](./stats-monitor.apk) (`83,152` bytes) |
| **Package ID** | `com.minervina.statsmonitor` |
| **Version** | `2.0` (`versionCode: 2`) |
| **Min / Target SDK** | Android 7.0 (`API 24`) / Android 15 (`API 35`) |
| **Signing** | APK Signature Scheme v2 & v3, 4-byte `zipalign` verified |
| **SHA-256** | `8ef1eacbb43f81616ad59f25eae2258ab0f4c6a912a325b6784b4c8b2fda77a7` |

## Features

### Home-Screen Android AppWidgets
- **Compact Quick-Stats Widget (`4x1`, resizable)**: Displays live RAM %, Storage %, Battery %, composite Health score, active network summary, one-tap refresh (`↻`), and tap-to-open-app.
- **Detailed Telemetry Dashboard Widget (`4x2`, resizable)**: Displays home-screen progress bars for RAM, Storage, and Battery alongside CPU, live network speed, uptime, health verdict, and an instant refresh button.
- **In-App Pin & Sync**: One-tap **Pin Widget** dialog on Android 8.0+ (`API 26+`) and instant **Sync Widgets** trigger.

### In-App Visual Widgets & Controls
- **4 Custom Radial Arc Gauges**: Composite Health Score, System RAM, Internal Storage, and Battery.
- **60-Sample Multi-Series Live Graph**: Smooth sparklines for RAM % (with filled gradient area), CPU %, and ART/JVM Heap % plus live network throughput badge.
- **Interactive Telemetry Console**: Configurable polling interval (`0.5s`, `1s`, `2s`, `5s`, `Paused`), 10 category filter tabs, `Clear Graph`, `Run GC`, `Copy Report`, and `Share` full diagnostic report.

### Telemetry Subsystems (140+ Metrics)
1. **CPU, SoC & Process**: Logical/online cores, 64/32-bit ABIs, SoC metadata, governor, per-core `cpu0..cpuN` cur/min/max MHz, `/proc/loadavg`, app PID/UID, process CPU % delta, active threads, and `/proc/self/status` context switches.
2. **Memory, PSS & `/proc/meminfo`**: System RAM & low-memory threshold, `Debug.MemoryInfo` PSS breakdown (Total, Dalvik, Native, Other PSS, Private/Shared Dirty), JVM & Native heaps, `/proc/self/status` (`VmPeak`, `VmSize`, `VmRSS`, `VmSwap`), and `/proc/meminfo` (`Buffers`, `Cached`, `SwapTotal`/`SwapFree`, `Dirty`, `Active`, `Inactive`, `Slab`).
3. **Storage & Partitions**: `/data`, `/system`, external storage state/flags, app `filesDir`/`cacheDir`/`codeCacheDir` file counts & sizes, and installed APK size.
4. **Battery, Power & Thermal**: Level, plug source, health, chemistry, °C/°F temperature, voltage (mV), live & average current (mA), charge counter (mAh), energy counter (nWh), Battery Saver/Doze states, and API 29+ thermal status.
5. **Live Hardware Sensors**: Real-time `SensorManager` streams (Accelerometer + `|g|`, Gyroscope, Magnetometer + µT, Ambient Light `lx`, Proximity `cm`, Barometer `hPa` + estimated altitude, Ambient Temp, Humidity, Step Counter) plus full hardware sensor inventory.
6. **Network, LinkProperties & Traffic**: Active transports, `NetworkCapabilities`, interface & MTU, IPv4/IPv6 addresses, DNS servers, routes, and real-time RX/TX rates & boot totals via `TrafficStats` (Total, Cellular, App UID).
7. **Display, Audio, OS & Security**: Resolution, DPI/physical inches/diagonal, refresh rate & supported modes max Hz, HDR capabilities, brightness, font scale, night mode, `AudioManager` stream volumes, build/security patch/fingerprint, kernel version, Keyguard security, Developer/ADB status, and awake vs deep-sleep uptime.

## Installation

1. Download [`stats-monitor.apk`](./stats-monitor.apk) to your Android device (Android 7.0+ / API 24+).
2. (Optional) Verify integrity:
   ```bash
   sha256sum stats-monitor.apk
   # Expected: 8ef1eacbb43f81616ad59f25eae2258ab0f4c6a912a325b6784b4c8b2fda77a7
   ```
3. Open the APK file on your device (enable **Install unknown apps** if prompted) or install via ADB:
   ```bash
   adb install -r stats-monitor.apk
   ```
4. To add home-screen widgets, long-press your home screen -> **Widgets** -> **Stats Monitor**, or tap **Pin Widget** inside the app (Android 8.0+).

## Permissions

- `android.permission.ACCESS_NETWORK_STATE` — Used solely to read active network transport type, capabilities, and link properties. No internet permission is requested; all telemetry stays strictly local on-device.

## License

Licensed under the [MIT License](./LICENSE).
