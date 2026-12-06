# Installation — Fire TV / Android TV (Schritt für Schritt)

## Variante A — APK direkt auf dem Fire TV (ohne PC)

### Entwickler-Optionen aktivieren
1. **Einstellungen → Mein Fire TV → Info**
2. Auf den Gerätetyp **7× schnell drücken** → „Entwickleroptionen" schaltet frei

### Download + Installation
1. **Downloads-App** auf dem Fire TV öffnen (oder Browser)
2. APK aus den [Releases](https://github.com/smartonaut/smartys-player/releases) laden (z.B. `SmartysPlayer-v0.8.52-firetv.apk`)
3. Beim ersten Öffnen: **„Apps aus unbekannten Quellen"** erlauben
4. APK öffnen → **Installieren** → fertig

## Variante B — ADB vom PC

### TV vorbereiten
Einstellungen → Entwickleroptionen → **Netzwerk-Debugging aktivieren** (IP + Port `5555` wird angezeigt).

### PC: ADB verbinden + installieren

```bash
adb connect 192.168.1.225:5555
adb devices                      # sollte das Gerät auflisten
adb install -r SmartysPlayer-v0.8.52-firetv.apk
```

`-r` = vorhandene Version drüber installieren (Versionlog bleibt).

### App starten
Auf dem Fire TV aus dem Launcher — oder:
```bash
adb shell monkey -p com.smartys.iptv -c android.intent.category.LAUNCHER 1
```

## Troubleshooting

| Fehler | Ursache | Lösung |
|--------|---------|--------|
| `adb: device offline` | IP/Port falsch oder Debugging aus | Einstellungen prüfen, TV neustarten, erneut `adb connect` |
| „Installieren schlägt fehl" | Alte Version installiert mit eigener Signatur | Erst entfernen: `adb uninstall com.smartys.iptv` — dann neu installieren |
| App verschwindet nach TV-Update | Fire TV Updates räumen Seiten-Apps manchmal weg | Variante A nochmal ausführen |
| Kein Ton/Bild bei HLS | Fire TV 1. Gen: Codec-Support | Einstellungen im Player: „Software-Decoder" aktivieren |

## Google TV / Android TV (sonstige)

Identisch zu Variante B, ADB heißt hier **„Netzwerk-Debugging"** unter „App-Einstellungen → Entwickleroptionen". App-ID ist dieselbe `com.smartys.iptv`.
