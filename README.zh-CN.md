# HeimanHomeHub

**海曼空间智能 · macOS 智能家居桌面中枢**

[English](README.md) | [简体中文](README.zh-CN.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Italiano](README.it.md) | [Português](README.pt.md) | [Nederlands](README.nl.md) | [Svenska](README.sv.md) | [العربية](README.ar.md)

HeimanHomeHub 把完整的海曼智能家居体验带到你的 Mac：设备实时控制、安防布防、场景与自动化、三维户型与家庭洞察——全部集成在一个原生玻璃质感桌面中枢中，常驻菜单栏。

> 本仓库仅托管**二进制发布产物**（不含源代码）。

## ✨ 功能亮点

- **首页看板** —— 四极柔光背景、实时设备卡片、守护状态、快捷场景与天气一屏呈现
- **设备控制** —— 真实产品图、分品类参数控件（双滑块、色轮、一键动作）、设备共享与固件 OTA
- **安防中心** —— 在家 / 离家 / 夜间一键布防、各模式触发设备、延时布防与铃声设置、定时与自动化布撤防规则、防拆健康矩阵与完整布防日志
- **场景与自动化** —— 可视化编辑设备状态、时间点、时段、延迟与通知，与手机 App 同步
- **三维户型** —— 云端同步 3D 家装，支持 2D 编辑、昼夜视图与真实设备绑定
- **家庭洞察** —— AI 每日简报与年度家庭报告（安全评分、环境、设备使用、场景、能耗）
- **桌面组件** —— 设备、安防、场景、环境仪表、天气、告警、每日简报与年度报告玻璃悬浮组件
- **10 种语言** —— 简体中文、English、Deutsch、Français、Español、Italiano、Português、Nederlands、Svenska、العربية
- **安全** —— 登录 AES-128-CBC 加密传输、令牌 AES-256-GCM 本地加密保存、MQTT 事件按家庭隔离

## 📸 界面截图

| 首页 | 设备列表 |
|---|---|
| ![首页](docs/screenshots/home.png) | ![设备列表](docs/screenshots/devices.png) |

| 安防中心 | 场景联动 |
|---|---|
| ![安防中心](docs/screenshots/security.png) | ![场景联动](docs/screenshots/scenes.png) |

| 数据看板 | 三维户型 |
|---|---|
| ![数据看板](docs/screenshots/dashboard.png) | ![三维户型](docs/screenshots/floorplan-3d.png) |

| 设备详情 | 每日简报 |
|---|---|
| ![设备详情](docs/screenshots/device-drawer.png) | ![每日简报](docs/screenshots/daily-brief.png) |

| 年度报告 | 场景（深色） |
|---|---|
| ![年度报告](docs/screenshots/annual-report.png) | ![场景深色](docs/screenshots/scenes-dark.png) |

## 📥 下载

从 [Releases](https://github.com/heimanhome/HeimanHomeHub/releases) 获取最新版本：

| 文件 | 说明 |
|---|---|
| `HeimanHomeHub-<版本>-osx-arm64.dmg` | 推荐安装：打开后将 **HeimanHomeHub** 拖入 **Applications** |
| `HeimanHomeHub-<版本>-osx-arm64.zip` | 免安装压缩包，解压即用 |
| `SHA256SUMS.txt` | 校验文件：`shasum -a 256 -c SHA256SUMS.txt` |

## 🖥 系统要求

- macOS 12 或更高版本，Apple Silicon（osx-arm64）原生
- 海曼智家 App 账号（手机号或邮箱）
- 首次打开如提示「无法验证开发者」：右键 App → 打开（ad-hoc 签名，未做公证）

## 🚀 快速开始

1. 下载并安装（见上）。
2. 从 Applications 启动 HeimanHomeHub —— 应用常驻**菜单栏**。
3. 登录海曼智家账号，家庭、设备、场景与安防模式自动同步。
4. 可选：打开 **设置 → 桌面组件** 将玻璃组件钉到桌面，并配置全局快捷键。

## 🔒 隐私与安全

- 凭据本地加密保存（`AES-256-GCM`），不上传任何第三方。
- 其他家庭或已移除设备的 MQTT 事件自动忽略——告警永远属于你所选的家庭。
- 每日简报与年度报告仅家庭成员可见。

## 📄 许可

仅二进制分发。第三方组件（Noto Sans SC 字体 — OFL、Lucide 图标 — ISC、Three.js — MIT 及 NuGet MIT 组件）按其原始许可分发，见安装包内 `THIRD-PARTY-NOTICES.md` 与 `Licenses/`。分发条款见 [LICENSE](LICENSE)。

**海曼 / heySmart 名称与 Logo 为相应权利人商标，未随本软件授权。**

---
© 2026 HeimanHomeHub Contributors
