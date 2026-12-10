# Android Visualizer

A local-first desktop workbench for Android engineers combining **Dumpsys Viz**, **AVD Manager**, **App Inspection (Disk & Inline SQLite Browser)**, **Performance (Perfetto & WebView)**, **Logs (Logcat & Verbose Tags)**, and **Network Control (USB Proxy, Ports & Tunnels, Android 14–16 CA Certs, Private DNS & Emulator QoS)** in one fast native desktop app.

<p align="center">
  <img src="media/demo.gif" alt="Android Visualizer walkthrough — Processes, Column Filters, AOSP Glossary, Window 2D, Services, JobScheduler, and Dark Mode Entity Graph" width="100%" />
</p>

---

## Install on macOS via Homebrew Cask

```bash
brew install --cask --no-quarantine jayshah123/tap/adb-dumpsys-visualizer
```

Upgrade / uninstall:
```bash
brew upgrade --cask adb-dumpsys-visualizer
brew uninstall --cask adb-dumpsys-visualizer
```

> **Unsigned macOS builds**: If downloading a `.dmg` manually from the **[Releases](https://github.com/jayshah123/android-visualizer-releases/releases)** page, right-click **Android Visualizer.app** → **Open** on first launch, or run:
> ```bash
> xattr -cr "/Applications/Android Visualizer.app"
> ```

---

## Feature Walkthroughs & Previews

### Inline SQLite Browser & SQL Operations (`App Inspection → SQLite DB`)
Discovers SQLite databases across `databases/`, `no_backup/` (e.g. `androidx.work.workdb`), `files/`, and `app_webview/` — or opens any emulator disk path (`/sdcard/...`, `/data/...`) directly. Includes WAL folding, paginated/sortable/filterable **Data** grid, **Cell Inspector** (JSON pretty-print, Unix epoch timestamp decoder, Hex), **Foreign Key `↗`** click-to-jump + `← Back`, **Structure** DDL, multi-statement **SQL Console**, explicit **Refresh / Pull Fresh** controls, and opt-in **Write Mode** with staged edits, SQL preview, live PID `Force-Stop` guard, and 1-click **Rollback**.

<p align="center">
  <img src="media/sqlite-browser.gif" alt="Inline SQLite browser walkthrough — Data grid, JSON and Epoch Cell Inspector, FK jump, Structure DDL, Write Mode, Staged Edits, Push modal, WorkManager DB, and emulator disk path" width="100%" />
</p>

![Inline SQLite browser showing schema rail, Data grid, and JSON Cell Inspector](media/app-storage-sqlite.png)

### Per-App Sandbox Disk Explorer & 1-Click App Trace Import
Inspect `/data/user/<user_id>/<package>` on stock `user` builds via `run-as` (no app SDK needed; `adb root` fallback on `userdebug`), preview XML/JSON/text/SQLite files, and open app-saved `.pftrace` files directly in Perfetto.

![Per-App Disk Explorer showing storage breakdown, JSON preview, and 1-click Perfetto import](media/app-storage-disk.png)

### WorkManager & JobScheduler Testing + BG Favorability (`QuotaController`)
Isolate `WorkManager` jobs, trigger **`▶ Force Run`** (`-f`), run honest constraint checks (`-s`), test **`⏱ Timeout`** (`Worker.onStopped()`), adjust **Standby Buckets**, jump to **`↗ WorkDB`**, and inspect the transparent **0–100 BG Favorability** score alongside live Service Logs.

![WorkManager and JobScheduler actions bar, BG Favorability index, and docked Service Logs drawer](media/workmanager-actions.png)

### Doze & Battery Simulation (with Mocked-Battery Guardrails)
Simulate `Unplug Battery`, `Force Deep/Light Idle`, `Step →`, and battery levels with a persistent **`↻ Reset Battery`** guardrail banner across Battery, Jobs, and Doze.

![Doze state machine forced into IDLE with Mocked Battery Active warning banner](media/doze-battery-sim.png)

### AOSP `Hide System` Filter & Service-Scoped Logs (`L`)
Strip away Android OS noise across every entity table using authoritative AOSP `FLAG_SYSTEM`, UID, `oom_adj`, and `WindowManager` chrome rules, and toggle the service-scoped **Logs** drawer (`L`) with runtime `ProtoLog` & `log.tag.*` verbose controls.

![Processes view with global User Apps Only filter active](media/hide-system-filter.png)
![WindowManager view with Service Logs drawer and Verbose Logging popover](media/service-logs-verbose.png)

### Perfetto Control, Window 2D Viewport, Cross-Service Graph & AOSP Glossary (`?`)
![Perfetto Control workbench with WebView sub-tracing preset and captured profiles](media/perfetto-control.png)
![Window Manager 2D display geometry and z-order layer stack](media/window.png)
![Dark mode interactive cross-service entity graph](media/graph-dark.png)
![Searchable AOSP Process State and Tag Glossary modal](media/glossary.png)

---

## Downloads

Grab the latest prebuilt binaries from the **[Releases](https://github.com/jayshah123/android-visualizer-releases/releases)** page:
- **macOS Apple Silicon (`arm64`)**: `Android.Visualizer_<version>_aarch64.dmg`
- **macOS Intel (`x64`)**: `Android.Visualizer_<version>_x64.dmg`
- **Offline Demo Mode**: Click **Demo** in the top toolbar to explore all 6 workspaces without an attached Android device.
