# OpenSquilla mobile

> Android packaging of the OpenSquilla gateway. One APK, no companion app, no
> server required — the FastAPI gateway boots inside the app via Chaquopy and
> serves the Vue web UI in a local WebView on 127.0.0.1:18790.

- Release APK: [releases/OpenSquilla-mobile-debug.apk](releases/OpenSquilla-mobile-debug.apk)
- Min Android: 8.0 (API 26), ABI: arm64-v8a
- License: MIT

## What this is

OpenSquilla mobile is the Android packaging of the
[OpenSquilla](https://github.com/opensquilla/opensquilla) gateway. The full
desktop Python package is bundled into the APK at
`app/src/main/python/opensquilla/`. Chaquopy extracts it to the app private
files directory and starts a uvicorn instance on the loopback only. The
Vue web UI is served by the same FastAPI process and rendered in a WebView.

## Project layout

```
app/
|-- build.gradle                 # Chaquopy + Android Gradle configuration
|-- src/main/
|   |-- AndroidManifest.xml
|   |-- java/ai/opensquilla/app/
|   |   `-- MainActivity.kt      # WebView host, status-bar insets, file picker
|   |-- python/
|   |   |-- opensquilla_android.py   # Chaquopy entry: boots the gateway
|   |   `-- opensquilla/             # Full desktop Python package
|   |       `-- gateway/
|   |           |-- config.py
|   |           |-- boot.py
|   |           |-- control_ui.py
|   |           |-- health/           # doctor report + evaluators
|   |           |-- squilla_router/
|   |           |-- skills/
|   |           `-- ...
|   `-- res/
|-- wheels/                      # Pre-built Chaquopy wheels (pydantic-core, etc.)
`-- releases/                    # Debug APK
```

## Build from source

Build the web UI first (Vite output lands in the dist directory), then build
the APK:

```bash
cd opensquilla-webui
npm ci
npm run build
cd ..

cd opensquilla-apk
./gradlew :app:assembleDebug
# -> app/build/outputs/apk/debug/app-debug.apk
```
