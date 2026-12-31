# HeimanHomeHub

**Heiman Space Intelligence · Hub desktop per la casa intelligente su macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub porta l'intera esperienza Heiman Smart Home sul tuo Mac: controllo dei dispositivi in tempo reale, armamento di sicurezza, scene e automazioni, planimetria 3D e analisi della casa — tutto in un hub desktop in stile vetro, sempre a portata nella barra dei menu.

> Questo repository ospita solo **versioni binarie** (nessun codice sorgente).

## Punti di forza

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Screenshot

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Scarica

Scarica l'ultima build dalle [Release](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | Consigliato — apri e trascina **HeimanHomeHub** in **Applicazioni** |
| ZIP | Portatile — estrai ed esegui |
| SHA256 | Checksum — verifica con `shasum -a 256 -c SHA256SUMS.txt` |

## Requisiti

- macOS 12 o successivo, Apple Silicon (osx-arm64 nativo)
- Un account Heiman Smart Home (telefono o e-mail)
- Primo avvio: se macOS segnala uno sviluppatore non identificato, clic destro sull'app → **Apri** (firma ad-hoc, non notarizzata)

## Per iniziare

1. Scarica e installa (vedi sopra).
2. Avvia HeimanHomeHub da Applicazioni — vive nella **barra dei menu**.
3. Accedi con l'account Heiman: case, dispositivi, scene e modalità di sicurezza si sincronizzano automaticamente.
4. Facoltativo: apri **Impostazioni → Widget desktop** per fissare widget di vetro sul desktop e impostare scorciatoie globali.

## Privacy e sicurezza

- Le credenziali sono salvate crittografate localmente (`AES-256-GCM`); nulla viene inviato a terzi.
- Gli eventi MQTT di altre abitazioni o dispositivi rimossi vengono ignorati — gli allarmi appartengono sempre alla casa selezionata.
- Il brief giornaliero e il report annuale sono visibili solo ai familiari.

## Licenza

Distribuzione solo binaria. I componenti di terze parti (Noto Sans SC — OFL, icone Lucide — ISC, Three.js — MIT e pacchetti NuGet MIT) sono distribuiti secondo le loro licenze originali; vedere `THIRD-PARTY-NOTICES.md` e `Licenses/` nel bundle. Termini di distribuzione: [LICENSE](LICENSE).

**I nomi e i loghi Heiman / heySmart sono marchi dei rispettivi proprietari e non sono concessi in licenza da questo software.**

---
© 2026 HeimanHomeHub Contributors
