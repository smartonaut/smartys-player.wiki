# Installation

## LG webOS
1. Developer Mode App installieren (LG Content Store) und mit Developer-Account starten
2. IPK aus [Releases](https://github.com/smartonaut/smartys-player/releases) laden
3. Auf dem Entwickler-Rechner: `ares-install --device tv com.smartys.tech_1.5.78_all.ipk`
Details: [webos/README](https://github.com/smartonaut/smartys-player/blob/main/webos/README.md)

## Samsung Tizen
1. Samsung Developer Mode aktivieren
2. WGT aus [Releases](https://github.com/smartonaut/smartys-player/releases) laden
3. `tizen install -n SmartysIPTV.wgt -t <TV-IP>`
Details: [tizen/README](https://github.com/smartonaut/smartys-player/blob/main/tizen/README.md)

## Fire TV / Android TV
1. APK aus [Releases](https://github.com/smartonaut/smartys-player/releases) laden (z.B. SmartysPlayer-v0.8.52-firetv.apk)
2. Downloads-Installation aktivieren → APK öffnen
Alternativ via ADB: `adb install -r app-tv-release.apk`

## Desktop (Windows/macOS/Linux)
Noch in Entwicklung — Builds erscheinen in [Releases](https://github.com/smartonaut/smartys-player/releases).
Ziel: **VLC-Ersatz** (lokale Dateien, Streams, Playlists)

## iOS
Private Beta — auf Anfrage über TestFlight.
