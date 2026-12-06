# Installation — Desktop (Übersicht)

> **Zielvorgabe:** Soll auf Desktop den **VLC** ablösen — lokale Dateien, Streams, Playlists plus IPTV.

## Release-Builds (normaler Nutzer)

Bundles erscheinen in den [Releases](https://github.com/smartonaut/smartys-player/releases):

- **Windows:** `.msi` / Portable `.exe` → einfach installieren, kein JDK nötig
- **Linux:** `.deb` / `.rpm` → `sudo apt install ./Datei.deb`
- **macOS:** `.dmg` → in Programme ziehen

## Aus Quellcode bauen — je OS eine eigene Anleitung

- **[Windows](Installation-Desktop-Windows)** — Windows-first (die Mehrheit): Temurin-JDK-Installer inkl. JAVA_HOME-Option, PowerShell, `gradlew.bat`, Long-Path- und Antivirus-Stolpersteine
- **[Linux + macOS](Installation-Desktop-LinuxMac)** — `apt`/`dnf`/Homebrew, `./gradlew`, Wayland-Skalierung, macOS-Quarantäne

## Was der Desktop-Player können soll

- Lokale Dateien (Videos: mkv/mp4/avi, Musik: mp3/flac)
- Streams (HLS, DASH, RTSP, URLs)
- Playlists (m3u) und Merkliste
- IPTV-Logik (Xtream-Codes, EPG) wie bei den TV-Versionen

## Status

In Arbeit — Desktop-Bundle landen in den Releases, sobald die VLC-Parität steht.
