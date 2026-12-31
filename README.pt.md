# HeimanHomeHub

**Heiman Space Intelligence · Hub de desktop para casa inteligente no macOS**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

O HeimanHomeHub traz toda a experiência Heiman Smart Home para o seu Mac: controle de dispositivos ao vivo, armamento de segurança, cenários e automações, planta 3D e insights do lar — tudo em um hub de desktop com estilo de vidro, sempre à mão na barra de menus.

> Este repositório hospeda apenas **versões binárias** (sem código-fonte).

## Destaques

- Home dashboard · Device control · Security center
- Scenes & automations · 3D floor plan · Home insights
- Desktop widgets · 10 languages · AES-encrypted local credential storage

## Capturas de tela

| | |
|---|---|
| ![Home](docs/screenshots/home.png) | ![Devices](docs/screenshots/devices.png) |
| ![Security](docs/screenshots/security.png) | ![Scenes](docs/screenshots/scenes.png) |
| ![Dashboard](docs/screenshots/dashboard.png) | ![3D Floor Plan](docs/screenshots/floorplan-3d.png) |
| ![Daily Brief](docs/screenshots/daily-brief.png) | ![Annual Report](docs/screenshots/annual-report.png) |

## Baixar

Obtenha a versão mais recente em [Releases](https://github.com/heimanhome/HeimanHomeHub/releases):

| | |
|---|---|
| DMG | Recomendado — abra e arraste **HeimanHomeHub** para **Aplicativos** |
| ZIP | Portátil — descompacte e execute |
| SHA256 | Somas de verificação — confira com `shasum -a 256 -c SHA256SUMS.txt` |

## Requisitos

- macOS 12 ou posterior, Apple Silicon (osx-arm64 nativo)
- Uma conta Heiman Smart Home (telefone ou e-mail)
- Primeira abertura: se o macOS indicar desenvolvedor não identificado, clique com o botão direito no app → **Abrir** (assinatura ad-hoc, sem notarização)

## Primeiros passos

1. Baixe e instale (veja acima).
2. Inicie o HeimanHomeHub pelos Aplicativos — o app vive na **barra de menus**.
3. Entre com sua conta Heiman: lares, dispositivos, cenários e modos de segurança sincronizam automaticamente.
4. Opcional: abra **Ajustes → Widgets de desktop** para fixar widgets de vidro na mesa e definir atalhos globais.

## Privacidade e segurança

- As credenciais são armazenadas criptografadas localmente (`AES-256-GCM`); nada é enviado a terceiros.
- Eventos MQTT de outros lares ou dispositivos removidos são ignorados — os alertas pertencem sempre ao lar selecionado.
- O resumo diário e o relatório anual são visíveis apenas para a família.

## Licença

Distribuição apenas binária. Os componentes de terceiros (Noto Sans SC — OFL, ícones Lucide — ISC, Three.js — MIT e pacotes NuGet MIT) são distribuídos sob suas licenças originais; veja `THIRD-PARTY-NOTICES.md` e `Licenses/` no pacote. Termos de distribuição: [LICENSE](LICENSE).

**Os nomes e logotipos Heiman / heySmart são marcas de seus respectivos proprietários e não são licenciados por este software.**

---
© 2026 HeimanHomeHub Contributors
