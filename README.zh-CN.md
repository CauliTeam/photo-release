# Cauli Photo 0.0.2-alpha.1

[English](README.md)

Alpha 临时测试版 · 构建号 2

## 源码对应

应用源码：源码仓库 `main` 上的 `release/0.0.2-alpha.1`，提交 `f4a7319a80fb7984d2a7f16de35bef9b6a1c6748`。本仓库的 `v0.0.2-alpha.1` tag 标识发布说明。

## 下载

| 平台 | 安装包 | 校验文件 |
| --- | --- | --- |
| macOS · Apple Silicon | [dmg](https://github.com/CauliTeam/photo-release/releases/download/v0.0.2-alpha.1/CauliPhoto_0.0.2-alpha.1_aarch64.dmg) | [SHA-256](https://github.com/CauliTeam/photo-release/releases/download/v0.0.2-alpha.1/CauliPhoto_0.0.2-alpha.1_aarch64.dmg.sha256) |
| Windows · x64 | [exe](https://github.com/CauliTeam/photo-release/releases/download/v0.0.2-alpha.1/CauliPhoto_0.0.2-alpha.1_x64-setup.exe) | [SHA-256](https://github.com/CauliTeam/photo-release/releases/download/v0.0.2-alpha.1/CauliPhoto_0.0.2-alpha.1_x64-setup.exe.sha256) |

[macOS 蓝奏云](https://wwbjh.lanzouu.com/iAFUB4il25ri) · [Windows 蓝奏云](https://wwbjh.lanzouu.com/i61Q04il269g) · [Windows LibRaw 源码](https://github.com/CauliTeam/photo-release/releases/download/v0.0.2-alpha.1/CauliPhoto_0.0.2-alpha.1_Windows-LibRaw-source.tar.gz)

## 更新内容

- 默认进入选片，支持目录扫描、RAW + JPEG 配对、照片预览、评分、入选、淘汰和保护标记。
- 图库功能正在测试中，首次进入会弹窗，图库顶部会持续显示提示。建议先用少量照片副本试用。
- App 和 CLI 使用同一套授权规则。

## 安装说明

### macOS

打开 DMG，将 **Cauli Photo.app** 拖入 **Applications（应用程序）**，然后启动安装副本。

测试包使用 ad-hoc 签名，未公证。若系统拦截，先核对来源和校验值，尝试启动后到 **系统设置 → 隐私与安全性 → 仍要打开**。若仍提示“已损坏”，重新下载并核对校验值。对于确认可信的测试副本，可先验证签名，再仅移除此应用的隔离属性：

```sh
codesign --verify --deep --strict --verbose=2 '/Applications/Cauli Photo.app'
# 仅在签名验证通过后继续。
xattr -dr com.apple.quarantine '/Applications/Cauli Photo.app'
open '/Applications/Cauli Photo.app'
```

不要自行重签名应用或关闭系统整体安全检查。正常启用 Gatekeeper 的下载放行流程尚未实测。

首次启动或替换应用后可能弹出钥匙串授权。它用于访问本地加密数据库的密钥（`app.cauli.photo.desktop` / `application-state-key-v1`），请输入“登录”钥匙串密码，并仅允许可信的 Cauli Photo 访问。提示可能再次出现，不要为消除提示删除密钥或重置钥匙串。

### Windows

运行安装包，完成后启动 Cauli Photo。若 SmartScreen 拦截已确认可信、校验一致的安装包，可在界面允许时选择 **更多信息 → 仍要运行**。不要关闭系统防护，企业策略可能不允许安装。若安装器提示缺少 Microsoft WebView2 Runtime，按提示安装。浏览器下载后的 SmartScreen 路径尚未实测。

## 校验方法

将安装包和对应的 `.sha256` 下载到同一目录。

macOS：

```sh
shasum -a 256 -c 'CauliPhoto_0.0.2-alpha.1_aarch64.dmg.sha256'
```

Windows 使用 `Get-FileHash -Algorithm SHA256 -LiteralPath '<安装包文件名>'`，与对应 `.sha256` 文件第一项比较。
