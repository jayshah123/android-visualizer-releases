# Android Visualizer — Official Releases

Binary installers and release notes for **Android Visualizer**, a local-first desktop workbench for Android engineers combining:

- **Dumpsys Viz** (13 Android 12–16 OS parsers, AOSP `Hide System` filter, cross-service Entity Graph, Timeline diffs & live polling)
- **AVD Manager** (create, edit hardware, launch, wipe & manage Android Virtual Devices)
- **App Inspection & Inline SQLite Browser** (zero-SDK `run-as`/root disk browser, multi-folder & emulator disk SQLite discovery, paginated/sortable/filterable Data grid, JSON & Epoch Cell Inspector, Foreign Key jump, multi-statement SQL Console, staged Write Mode with SQL preview, Force-Stop guard & 1-click Rollback)
- **Performance (Perfetto & WebView)** (6 trace presets, WebView Chromium sub-tracing, embedded `ui.perfetto.dev` modal & browser Pop Out)
- **Logs** (12 curated AOSP Logcat profiles, entity scoping & runtime ProtoLog / `log.tag.*` verbose toggles)
- **Network Control** (1-click USB Proxy, Ports & Tunnels, Android 14–16 User/System Conscrypt CA Certs, Private DNS & Emulator QoS)

---

## Install on macOS via Homebrew Cask

```bash
brew install --cask --no-quarantine jayshah123/tap/adb-dumpsys-visualizer
```

Upgrade to the latest version:
```bash
brew upgrade --cask adb-dumpsys-visualizer
```

Uninstall:
```bash
brew uninstall --cask adb-dumpsys-visualizer
```

> **Note on unsigned macOS builds**: If downloading the `.dmg` manually from the [Releases](https://github.com/jayshah123/android-visualizer-releases/releases) page, right-click **Android Visualizer.app** → **Open** on first launch, or run:
> ```bash
> xattr -cr "/Applications/Android Visualizer.app"
> ```

## Manual Downloads

Grab prebuilt installers from the **[Releases](https://github.com/jayshah123/android-visualizer-releases/releases)** page:
- **macOS Apple Silicon (`arm64`)**: `Android.Visualizer_<version>_aarch64.dmg`
- **macOS Intel (`x64`)**: `Android.Visualizer_<version>_x64.dmg`
