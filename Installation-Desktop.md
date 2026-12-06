# Installation — Desktop (Windows / macOS / Linux)

> **Zielvorgabe:** Soll auf Desktop-Systemen den **VLC** ablösen — normale Dateien, Streams und Playlists plus IPTV-Features.

## Status

In Arbeit. Builds erscheinen in den [Releases](https://github.com/smartonaut/smartys-player/releases), sobald die Desktop-Version den VLC-Ersetzungsstand erreicht hat.

## Aus Quellcode bauen (für Entwickler)

### Voraussetzungen
- **JDK 17+** (z.B. Temurin)
- **Gradle** (Wrapper liegt im Repo)
- Desktop-Kernel-Subsysteme für Compose Desktop sind automatisch enthalten

### Build + Start
```bash
cd desktop/
./gradlew :desktop:run        # Test-Lauf
./gradlew :desktop:packageDistributionForCurrentOS    # Installationsbundle
```

Erzeugte Bundle liegen unter:
```
desktop/desktop/build/compose/binaries/main/
```
(Windows `.msi`/`.exe`, macOS `.dmg`, Linux `.deb`/`.rpm`)

## Was der Desktop-Player können soll

- Lokale Dateien (Videos: mkv/mp4/avi, Musik: mp3/flac, Bilder)
- Streams (HLS, DASH, RTSP, URLs)
- Playlists (m3u-Datei) und Merkliste
- IPTV-Logik (Xtream-Codes, EPG) wie bei den TV-Versionen

## Troubleshooting

| Fehler | Ursache | Lösung |
|--------|---------|--------|
| Gradle findet JDK nicht | Falsche JAVA_HOME | `export JAVA_HOME=/Pfad/zum/JDK-17` |
| Build hängt bei „resolving dependencies" | First-run-Download | Einfach laufen lassen, erste Ausführung lädt Gradle-Deps |
| `.msi` nicht da | nur Windows | `packageDistributionForCurrentOS` unter Windows starten |
