# HeimanHomeHub

**Heiman Space Intelligence · Hub de escritorio para el hogar inteligente en macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub trae toda la experiencia de Heiman Smart Home a tu Mac: control de dispositivos en vivo, armado de seguridad, escenas y automatizaciones, plano 3D e informes del hogar — todo en un hub de escritorio con estilo de cristal, siempre en la barra de menús.

> Este repositorio aloja solo **versiones binarias** (sin código fuente).

## Funciones destacadas

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Capturas de pantalla

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Descargar

Obtén la última versión desde [Releases](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | Recomendado — abre y arrastra **HeimanHomeHub** a **Aplicaciones** |
| ZIP | Portátil — descomprime y ejecuta |
| SHA256 | Sumas de verificación — comprueba con `shasum -a 256 -c SHA256SUMS.txt` |

## Requisitos

- macOS 12 o posterior, Apple Silicon (osx-arm64 nativo)
- Una cuenta de Heiman Smart Home (teléfono o correo)
- Primer inicio: si macOS avisa de un desarrollador no identificado, clic derecho en la app → **Abrir** (firma ad-hoc, sin notarizar)

## Primeros pasos

1. Descarga e instala (ver arriba).
2. Inicia HeimanHomeHub desde Aplicaciones — vive en tu **barra de menús**.
3. Inicia sesión con tu cuenta Heiman: hogares, dispositivos, escenas y modos de seguridad se sincronizan automáticamente.
4. Opcional: abre **Ajustes → Widgets de escritorio** para fijar widgets de cristal al escritorio y configurar atajos globales.

## Privacidad y seguridad

- Las credenciales se guardan cifradas localmente (`AES-256-GCM`); nada se envía a terceros.
- Los eventos MQTT de otros hogares o dispositivos eliminados se ignoran — las alertas siempre pertenecen al hogar seleccionado.
- El resumen diario y el informe anual solo son visibles para la familia.

## Licencia

Distribución solo binaria. Los componentes de terceros (Noto Sans SC — OFL, iconos Lucide — ISC, Three.js — MIT y paquetes NuGet MIT) se distribuyen bajo sus licencias originales; ver `THIRD-PARTY-NOTICES.md` y `Licenses/` dentro del paquete. Términos de distribución: [LICENSE](LICENSE).

**Los nombres y logotipos Heiman / heySmart son marcas de sus respectivos propietarios y no se licencian con este software.**

---
© 2026 HeimanHomeHub Contributors
