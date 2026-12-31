# HeimanHomeHub

**Heiman Space Intelligence · Smarthome-skrivbordshub för macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub ger hela Heiman Smart Home-upplevelsen på din Mac: live enhetsstyrning, säkerhetslarm, scener & automationer, en 3D-planritning och heminsikter — allt i en native glasstilad skrivbordshub, alltid till hands i menyraden.

> Denna repository är värd för endast **binära releaser** (ingen källkod).

## Höjdpunkter

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Skärmbilder

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Hämta

Hämta senaste bygget från [Releases](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | Rekommenderas — öppna och dra **HeimanHomeHub** till **Program** |
| ZIP | Portabel — packa upp och kör |
| SHA256 | Kontrollsummor — verifiera med `shasum -a 256 -c SHA256SUMS.txt` |

## Krav

- macOS 12 eller senare, Apple Silicon (native osx-arm64)
- Ett Heiman Smart Home-konto (telefon eller e-post)
- Första start: om macOS rapporterar okänd utvecklare, högerklicka på appen → **Öppna** (ad-hoc-signatur, ej notariserad)

## Kom igång

1. Hämta och installera (se ovan).
2. Starta HeimanHomeHub från Program — appen bor i din **menyrad**.
3. Logga in med ditt Heiman-konto: hem, enheter, scener och säkerhetslägen synkas automatiskt.
4. Valfritt: öppna **Inställningar → Skrivbordswidgetar** för att fästa glaswidgetar på skrivbordet och ställa in globala genvägar.

## Integritet & säkerhet

- Inloggningsuppgifter sparas krypterade lokalt (`AES-256-GCM`); inget skickas till tredje part.
- MQTT-händelser från andra hushåll eller borttagna enheter ignoreras — larm tillhör alltid det valda hemmet.
- Dagsöversikten och årsrapporter är endast synliga för familjen.

## Licens

Endast binär distribution. Tredjepartskomponenter (Noto Sans SC — OFL, Lucide-ikoner — ISC, Three.js — MIT samt NuGet-MIT-paket) distribueras under sina ursprungliga licenser; se `THIRD-PARTY-NOTICES.md` och `Licenses/` i app-paketet. Distributionsvillkor: [LICENSE](LICENSE).

**Heiman / heySmart namn och logotyper är varumärken som tillhör respektive ägare och licensieras inte genom denna programvara.**

---
© 2026 HeimanHomeHub Contributors
