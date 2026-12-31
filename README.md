# HeimanHomeHub

**Heiman Space Intelligence · Smart Home Desktop Hub for macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub brings the full Heiman Smart Home experience to your Mac: live device control, security arming, scenes & automations, a 3D floor plan and home insights — all in one native glass-styled desktop hub, always at your side in the menu bar.

> This repository hosts **binary releases only** (no source code).

## ✨ Highlights

- **Home dashboard** — four-pole ambient light field, live device cards, guard status, quick scenes and weather in one glass panel
- **Device control** — real product images, per-category parameter controls (dual-thumb sliders, color wheels, one-tap actions), device sharing and firmware OTA
- **Security center** — Home / Away / Sleep arming with one tap, per-mode trigger devices, entry delay & bell settings, scheduled & automatic arming rules, tamper health matrix and full arming logs
- **Scenes & automations** — visual editor for device conditions, time points, time ranges, delays and notifications, synced with the mobile app
- **3D floor plan** — cloud-synced 3D home with 2D editing, day/night views and real device binding
- **Home insights** — AI daily brief and annual home report (security score, environment, device usage, scenes, energy)
- **Desktop widgets** — floating glass widgets for devices, guard, scenes, metrics, weather, alerts, daily brief and annual report
- **10 languages** — English, 简体中文, Deutsch, Français, Español, Italiano, Português, Nederlands, Svenska, العربية
- **Security** — AES-128-CBC login transport, AES-256-GCM token storage, per-family MQTT event isolation

## 📸 Screenshots

| Home | Devices |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |

| Security | Scenes |
|---|---|
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |

| Dashboard | 3D Floor Plan |
|---|---|
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |

| Device Drawer | Daily Brief |
|---|---|
| ![Device Drawer](docs/screenshots/device-drawer.png) | ![Daily Brief](docs/screenshots/daily-brief.png) |

| Annual Report | Scenes (Dark) |
|---|---|
| ![Annual Report](docs/screenshots/annual-report.png) | ![Scenes Dark](docs/screenshots/scenes-dark.png) |

## 📥 Download

Grab the latest build from [Releases](https://github.com/heimanhome/HeimanHomeHub/releases):

| File | Purpose |
|---|---|
| `HeimanHomeHub-<version>-osx-arm64.dmg` | Recommended — open and drag **HeimanHomeHub** into **Applications** |
| `HeimanHomeHub-<version>-osx-arm64.zip` | Portable — unzip and run |
| `SHA256SUMS.txt` | Checksums — verify with `shasum -a 256 -c SHA256SUMS.txt` |

## 🖥 Requirements

- macOS 12 or later, Apple Silicon (native osx-arm64)
- A Heiman Smart Home App account (phone number or e-mail)
- First launch: if macOS reports an unidentified developer, right-click the app → **Open** (ad-hoc signature, not notarized)

## 🚀 Getting Started

1. Download and install (see above).
2. Launch HeimanHomeHub from Applications — it lives in your **menu bar**.
3. Sign in with your Heiman Smart Home account. Homes, devices, scenes and security modes sync automatically.
4. Optional: open **Settings → Desktop widgets** to pin glass widgets to your desktop, and set global shortcuts.

## 🔒 Privacy & Security

- Credentials are encrypted locally (`AES-256-GCM`); nothing is uploaded to third parties.
- MQTT events from other households or removed devices are ignored — alerts always belong to your selected home.
- The daily brief and annual report are visible to family members only.

## 📄 License

Binary-only distribution. Third-party components (Noto Sans SC — OFL, Lucide icons — ISC, Three.js — MIT, and NuGet MIT packages) are distributed under their original licenses; see `THIRD-PARTY-NOTICES.md` and `Licenses/` inside the app bundle. See [LICENSE](LICENSE) for distribution terms.

**Heiman / heySmart names and logos are trademarks of their respective owners and are not licensed through this software.**

---
© 2026 HeimanHomeHub Contributors
