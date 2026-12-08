# Hourglass Timeout

An animated hourglass countdown timer for Android (WebView + SVG).
Version 1.0. No permissions requested; works fully offline.

## Features

- Presets: 10s, 30s, 1 min, 2 min, 5 min
- Start/pause (`Space`), reset (`R`), flip (`F`), auto-flip toggle (`A`)
- Cycle counter and percentage remaining

## Tech

HTML/SVG/JS page in a native WebView shell. The source of truth is
`index.html` in this repo’s root — the build script copies it into the
app assets.

## Build

Requires JDK 17 and the Android SDK (platform 35, build-tools 35.0.0).

```sh
cd android && ./build-apk.sh
```

No Gradle and no AndroidX: Java is compiled against the Android framework
APIs only, then packaged with `aapt2` / `d8` / `apksigner`. If no local
debug keystore exists, the script generates one automatically.

Personal sideload build (debug-signed for your own devices) — not a
Play Store release.
