# HeimanHomeHub Releases

海曼空间智能 HeimanHomeHub（macOS 桌面端）的**二进制发布仓库**。本仓库不包含源代码。

## 下载
进入 `releases/<版本>/` 目录，下载对应平台的安装包：

| 文件 | 说明 |
|---|---|
| `HeimanHomeHub-<版本>-osx-arm64.dmg` | 推荐安装方式：打开后将 App 拖入 Applications |
| `HeimanHomeHub-<版本>-osx-arm64.zip` | 免安装压缩包，解压即用 |
| `SHA256SUMS.txt` | 校验文件：`shasum -a 256 -c SHA256SUMS.txt` |
| `RELEASE-NOTES-<版本>.md` | 版本更新摘要 |

## 系统要求
- macOS 12+，Apple Silicon（osx-arm64）原生
- 首次打开如提示「无法验证开发者」：右键 App → 打开（ad-hoc 签名，未做公证）

## 许可
- 本软件为二进制分发；随包附 `THIRD-PARTY-NOTICES.md` 与 `Licenses/`（第三方组件版权与许可声明）。
- 海曼 / Heiman 名称与 Logo 为相应权利人商标，未随本软件授权。
