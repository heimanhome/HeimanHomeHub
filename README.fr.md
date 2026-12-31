# HeimanHomeHub

**Heiman Space Intelligence · Hub de maison intelligente pour macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub apporte toute l'expérience Heiman Smart Home sur votre Mac : contrôle des appareils en direct, armement de sécurité, scènes & automatisations, plan 3D et analyses du foyer — le tout dans un hub de bureau au style verre, toujours à portée dans la barre des menus.

> Ce référentiel héberge uniquement des **versions binaires** (pas de code source).

## Points forts

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Captures d'écran

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Télécharger

Récupérez la dernière version depuis les [Releases](https://github.com/heimanhome/HeimanHomeHub/releases) :

| | |
|---|---|
| DMG | Recommandé — ouvrez et glissez **HeimanHomeHub** dans **Applications** |
| ZIP | Portable — décompressez et lancez |
| SHA256 | Sommes de contrôle — vérifiez avec `shasum -a 256 -c SHA256SUMS.txt` |

## Configuration requise

- macOS 12 ou ultérieur, Apple Silicon (osx-arm64 natif)
- Un compte Heiman Smart Home (téléphone ou e-mail)
- Premier lancement : si macOS signale un développeur non identifié, clic droit sur l'app → **Ouvrir** (signature ad-hoc, non notariée)

## Premiers pas

1. Téléchargez et installez (voir ci-dessus).
2. Lancez HeimanHomeHub depuis Applications — l'app vit dans votre **barre des menus**.
3. Connectez-vous avec votre compte Heiman : foyers, appareils, scènes et modes de sécurité se synchronisent automatiquement.
4. Optionnel : ouvrez **Réglages → Widgets de bureau** pour épingler des widgets en verre sur le bureau et définir des raccourcis globaux.

## Confidentialité & sécurité

- Les identifiants sont chiffrés localement (`AES-256-GCM`) ; rien n'est envoyé à des tiers.
- Les événements MQTT d'autres foyers ou d'appareils supprimés sont ignorés — les alertes appartiennent toujours au foyer sélectionné.
- Le brief quotidien et le rapport annuel ne sont visibles que par la famille.

## Licence

Distribution binaire uniquement. Les composants tiers (Noto Sans SC — OFL, icônes Lucide — ISC, Three.js — MIT et paquets NuGet MIT) sont distribués sous leurs licences d'origine ; voir `THIRD-PARTY-NOTICES.md` et `Licenses/` dans le bundle. Conditions de distribution : [LICENSE](LICENSE).

**Les noms et logos Heiman / heySmart sont des marques de leurs propriétaires respectifs et ne sont pas concédés par ce logiciel.**

---
© 2026 HeimanHomeHub Contributors
