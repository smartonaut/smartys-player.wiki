# Installation — Desktop Windows

> **Zielvorgabe:** Soll auf Desktop den **VLC** ablösen — normale Dateien, Streams und Playlists plus IPTV-Features.

## Aus Release installieren (normaler Nutzer)

Bundles erscheinen in den [Releases](https://github.com/smartonaut/smartys-player/releases) — dort `SmartysPlayer-<version>-windows.msi` (oder `.exe` als Portable) herunterladen, doppelklicken, fertig. Kein JDK nötig, alles inklusive.

## Aus Quellcode bauen (Entwickler)

### 1. JDK 17 installieren

- [Temurin JDK 17](https://adoptium.net/temurin/releases/?version=17) → **Windows x64 `.msi`**
- Beim Installer **„Set JAVA_HOME"** anhaken (ist sonst der häufigste Stolperstein)

Prüfen in **PowerShell**:
```powershell
java -version      # muss "17" anzeigen
echo $env:JAVA_HOME
```

### 2. Repo klonen + bauen

```powershell
git clone https://github.com/smartonaut/smartys-player.git
cd smartys-player\desktop\
.\gradlew.bat :desktop:run
```

Erster Lauf lädt Gradle + Dependencies (~2–5 min, einmalig).

Installationsbundle erzeugen:
```powershell
.\gradlew.bat :desktop:packageDistributionForCurrentOS
```

Ergebnis liegt hier:
```
desktop\desktop\build\compose\binaries\main\msi\SmartysPlayer-<version>.msi
```

## Troubleshooting (Windows-spezifisch)

| Fehler | Ursache | Lösung |
|--------|---------|--------|
| `JAVA_HOME is not set` | Env-Variable fehlt | Systemsteuerung → System → Umgebungsvariablen → Neues: `JAVA_HOME = C:\Program Files\Eclipse Adoptium\jdk-17...` — **neue** PowerShell öffnen |
| `javac -version unbekannt` | JRE statt JDK | Temurin **JDK** installieren, nicht nur Runtime |
| Long-Path-Fehler im Gradle-Cache | Windows 260-Zeichen-Limit | Repo nicht zu tief ablegen (z.B. `C:\dev\` statt verschachtelter Desktop-Ordner) |
| Antivirus blockt gradlew.bat | false positive | Ordner aus Schließung/Ausnahme nehmen |
| `.msi` nicht erzeugt | Nur mit Windows-Bau | `packageDistributionForCurrentOS` unter Windows ausführen |
