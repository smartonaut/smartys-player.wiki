# Installation — Linux + macOS

## Linux

### Release-Pakete (normaler Nutzer)

[Releases](https://github.com/smartonaut/smartys-player/releases) → `SmartysPlayer-<version>.deb` oder `.rpm` laden:

```bash
# Debian/Ubuntu/Linux Mint
sudo apt install ./SmartysPlayer-<version>.deb
# Fedora/openSUSE
sudo dnf install ./SmartysPlayer-<version>.rpm
```

### Aus Quellcode bauen

**Abhängigkeiten (Ubuntu/Debian):**
```bash
sudo apt install openjdk-17-jdk git
```
(Fedora: `sudo dnf install java-17-openjdk-devel git`)

```bash
git clone https://github.com/smartonaut/smartys-player.git
cd smartys-player/desktop/
./gradlew :desktop:run
```

Bundle:
```bash
./gradlew :desktop:packageDistributionForCurrentOS
# → desktop/desktop/build/compose/binaries/main/deb/… bzw. rpm/
```

**Wayland-Hinweis:** Bei Problem mit Fenster-/Skalierung die App mit `-Dcompose.renderer=skiko` oder `--env=linux` starten.

## macOS

### Release
[Releases](https://github.com/smartonaut/smartys-player/releases) → `SmartysPlayer-<version>.dmg` öffnen → in Programme ziehen.

Beim ersten Start macOS-Gatekeeper-Hinweis: rechte Maustaste → **Öffnen** (App ist noch nicht notarisiert/codesigniert — siehe desktop/CODE-SIGNING.md).

### Aus Quellcode bauen
JDK 17 via Homebrew:
```bash
brew install --cask temurin@17
git clone https://github.com/smartonaut/smartys-player.git
cd smartys-player/desktop/
./gradlew :desktop:run
```

## Troubleshooting (Linux/macOS)

| Fehler | Ursache | Lösung |
|--------|---------|--------|
| `Could not determine java version` | falsche Java-Version | `java -version` → 17.x prüfen, ggf. `update-alternatives` |
| Deb-Install schlägt fehl | Alte Version gleicher Paket-ID | `sudo apt remove smartys-player` → neu installieren |
| Grauer Screen / keine UI | Wayland + Compose-Problem | App mit `SKIKO_RENDER_IMMEDIATE=1` oder auf X11-Session starten |
| macOS: „beschädigt" | fehlende Notarisierung | rechtsklick → Öffnen; oder `xattr -d com.apple.quarantine SmartysPlayer.app` |
