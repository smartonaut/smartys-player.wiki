# Installation

Ausführliche Anleitung je Plattform — inkl. Developer-Mode-Einrichtung, Tools und Troubleshooting-Tabelle:

| Plattform | Anleitung |
|-----------|-----------|
| **LG webOS** | [Installation-webOS](Installation-webOS) |
| **Samsung Tizen** | [Installation-Tizen](Installation-Tizen) |
| **Fire TV / Android TV** | [Installation-FireTV](Installation-FireTV) |
| **Desktop (Win/Mac/Linux)** | [Installation-Desktop](Installation-Desktop) |
| **Android Handy / iOS** | [Installation-Mobile](Installation-Mobile) |

Kurzfassung:

- **LG webOS:** Developer-Mode-App im Content Store, dann `ares-install --device tv <ipk>` — IPK aus [Releases](https://github.com/smartonaut/smartys-player/releases)
- **Tizen:** Apps-Menü mit **12345** → Developer Mode, Certificate Manager mit TV-DUID, dann `tizen install -n <wgt>` — WGT aus [Releases](https://github.com/smartonaut/smartys-player/releases)
- **FireTV:** APK direkt über Downloads-App (Variante A, ohne PC) oder via `adb connect + adb install` — APK aus [Releases](https://github.com/smartonaut/smartys-player/releases)
- **Desktop:** Builds folgen in den Releases (Ziel: **VLC-Ersatz**)
- **iOS:** private Beta per TestFlight, auf Anfrage
