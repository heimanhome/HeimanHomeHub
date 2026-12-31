# HeimanHomeHub

**Heiman Space Intelligence · Smart-Home-Desktop-Hub für macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub bringt das volle Heiman Smart Home Erlebnis auf Ihren Mac: Live-Gerätesteuerung, Sicherheitsbewaffnung, Szenen & Automatisierungen, 3D-Grundriss und Home-Insights — alles in einem nativen Glas-Desktop-Hub, immer über die Menüleiste erreichbar.

> Dieses Repository enthält ausschließlich **Binärversionen** (kein Quellcode).

## Funktionen

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Screenshots

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Download

Holen Sie sich den neuesten Build aus den [Releases](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | Empfohlen — öffnen und **HeimanHomeHub** in **Programme** ziehen |
| ZIP | Portabel — entpacken und starten |
| SHA256 | Prüfsummen — prüfen mit `shasum -a 256 -c SHA256SUMS.txt` |

## Voraussetzungen

- macOS 12 oder neuer, Apple Silicon (natives osx-arm64)
- Ein Heiman Smart Home App-Konto (Telefon oder E-Mail)
- Erster Start: meldet macOS einen unbekannten Entwickler, Rechtsklick auf die App → **Öffnen** (Ad-hoc-Signatur, nicht notariert)

## Erste Schritte

1. Herunterladen und installieren (siehe oben).
2. HeimanHomeHub aus Programme starten — die App lebt in Ihrer **Menüleiste**.
3. Mit dem Heiman-Konto anmelden; Haushalte, Geräte, Szenen und Sicherheitsmodi synchronisieren automatisch.
4. Optional: **Einstellungen → Desktop-Widgets** öffnen, um Glas-Widgets auf den Desktop zu pinnen, und globale Kurzbefehle festlegen.

## Datenschutz & Sicherheit

- Zugangsdaten werden lokal verschlüsselt gespeichert (`AES-256-GCM`); nichts wird an Dritte übertragen.
- MQTT-Ereignisse anderer Haushalte oder entfernter Geräte werden ignoriert — Alarme gehören immer zum ausgewählten Zuhause.
- Tagesbrief und Jahresbericht sind nur für Familienmitglieder sichtbar.

## Lizenz

Ausschließlich Binärvertrieb. Drittkomponenten (Noto Sans SC — OFL, Lucide-Symbole — ISC, Three.js — MIT sowie NuGet-MIT-Pakete) werden unter ihren Original-Lizenzen vertrieben; siehe `THIRD-PARTY-NOTICES.md` und `Licenses/` im App-Bundle. Vertriebsbedingungen siehe [LICENSE](LICENSE).

**Heiman / heySmart Namen und Logos sind Marken der jeweiligen Inhaber und werden durch diese Software nicht lizenziert.**

---
© 2026 HeimanHomeHub Contributors
