# HeimanHomeHub

**Heiman Space Intelligence · Smart Home desktophub voor macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub brengt de volledige Heiman Smart Home-ervaring naar je Mac: live apparaatbediening, beveiligingsinschakeling, scènes & automatiseringen, een 3D-plattegrond en thuisinzichten — allemaal in één native glass-stijl desktophub, altijd binnen bereik in de menubalk.

> Deze repository host uitsluitend **binaire releases** (geen broncode).

## Hoogtepunten

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Schermafbeeldingen

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Downloaden

Download de nieuwste build via [Releases](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | Aanbevolen — open en sleep **HeimanHomeHub** naar **Programma's** |
| ZIP | Draagbaar — uitpakken en starten |
| SHA256 | Checksums — verifieer met `shasum -a 256 -c SHA256SUMS.txt` |

## Vereisten

- macOS 12 of later, Apple Silicon (native osx-arm64)
- Een Heiman Smart Home-account (telefoon of e-mail)
- Eerste start: meldt macOS een onbekende ontwikkelaar, rechtsklik op de app → **Open** (ad-hoc handtekening, niet genotariseerd)

## Aan de slag

1. Download en installeer (zie boven).
2. Start HeimanHomeHub vanuit Programma's — de app woont in je **menubalk**.
3. Log in met je Heiman-account: huizen, apparaten, scènes en beveiligingsmodi synchroniseren automatisch.
4. Optioneel: open **Instellingen → Desktop-widgets** om glas-widgets op het bureaublad te pinnen en globale sneltoetsen in te stellen.

## Privacy & beveiliging

- Inloggegevens worden lokaal versleuteld opgeslagen (`AES-256-GCM`); niets wordt naar derden gestuurd.
- MQTT-gebeurtenissen van andere huishoudens of verwijderde apparaten worden genegeerd — alarmen horen altijd bij het geselecteerde thuis.
- De dagelijkse briefing en het jaarverslag zijn alleen zichtbaar voor gezinsleden.

## Licentie

Alleen binaire distributie. Derde partijen (Noto Sans SC — OFL, Lucide-pictogrammen — ISC, Three.js — MIT en NuGet-MIT-pakketten) worden onder hun originele licenties gedistribueerd; zie `THIRD-PARTY-NOTICES.md` en `Licenses/` in de app-bundle. Distributievoorwaarden: [LICENSE](LICENSE).

**Heiman / heySmart namen en logo's zijn handelsmerken van de respectieve eigenaren en worden niet in licentie gegeven door deze software.**

---
© 2026 HeimanHomeHub Contributors
