# MacManager2

macOS 端华为多屏协同和华为分享的兼容实现。本仓库只提供公开文档和安装包，源码不公开。

## 下载

**[MacManager v1.0.6 正式版](https://github.com/suutaku/MacManager2/releases/tag/v1.0.6)** · 2026 年 12 月 20 日

| Mac 类型 | 安装镜像 | 应用压缩包 | SHA-256 校验文件 |
| --- | --- | --- | --- |
| Apple Silicon | [arm64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/MacManager-1.0.6-arm64.dmg) | [arm64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/MacManager-1.0.6-arm64.zip) | [校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/SHA256SUMS-1.0.6.txt) |
| Intel | [x86_64 DMG](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/MacManager-1.0.6-x86_64.dmg) | [x86_64 ZIP](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/MacManager-1.0.6-x86_64.zip) | [校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/SHA256SUMS-1.0.6-x86_64.txt) |

[历史版本](https://github.com/suutaku/MacManager2/releases)

### 1.0.6 更新内容

- **钥匙串授权**　MacManager 现在通过独立的钥匙串服务读取登录和授权信息。首次升级时，系统可能提示 MacManagerKeychain 访问 `local.macmanager.app.credentials`。请核对请求方和条目，确认后选择“始终允许”，后续只更新主程序时通常无需再次授权。
- **华为分享**　环境检测会分别检查定位权限、Wi-Fi 名称和接收服务。手机能发现 Mac 但发不进文件时，可在设置里查看接收端口、局域网广播或接收组件是否就绪。
- **文件接收**　从手机拖拽或粘贴文件时，如果某段数据没有读全，MacManager 会自动重试。多次重试仍不完整时会停止接收，避免保存残缺文件。
- **菜单与设置**　菜单栏的服务状态只显示多屏协同、剪贴板共享和键鼠共享。设置中，文件拖拽归入多屏协同，文件粘贴归入剪贴板共享，华为分享有独立的接收设置。

### 用 Android 手机写入标签

下载 [MM写卡助手 0.1.1 APK](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/MMWriter-0.1.1.apk) 和 [SHA-256 校验文件](https://github.com/suutaku/MacManager2/releases/download/v1.0.6/MMWriter-0.1.1.sha256)。需要支持 NFC 且能安装 APK 的 Android 8.0 或更高版本手机。也可以借另一部 Android 手机制作标签。装过调试版的用户需要先卸载调试版。

打开助手，扫描 Mac 上的设备码或粘贴写卡口令。核对蓝牙地址尾号，点「确认写入」，等出现「现在请贴卡」再贴近可写的 NDEF 标签。**原内容将被覆盖**，请先用空白标签测试。保持贴近直到校验通过，移开后再结束写卡。请勿转发设备码或口令。

## 从旧版升级

请在应用内检查更新。1.0.0 至 1.0.5 用户会看到 **1.0.6**，旧测试版用户会看到 **20261220a**，安装后均为 1.0.6。手动升级时，请先退出 MacManager，打开对应的 DMG 或解压 ZIP，将 MacManager.app 拖到「应用程序」并替换旧版。

从旧测试版首次升级时，应用会自动清理经校验的旧注册文件和对应的旧钥匙串条目。如需保留原件，请在升级前备份。详见[升级说明](https://github.com/suutaku/MacManager2/releases/tag/v1.0.6)。

两个架构的主程序和文件收发助手均以 macOS 14 为最低部署目标。Apple Silicon 版部分静态依赖由较新版 macOS 构建，尚未在 macOS 14 真机上验证。安装包使用 John's Team 自签名证书，未经 Apple 公证，不含独立 Finder 扩展。手机到 Intel Mac 的完整文件传输仍需真机验证。

## 登录和授权

- 登录华为账号后即可使用华为分享和文件中转站，试用不限时。
- 多屏协同需要 Level 2 或 Level 3 授权。请在设置的账号页面复制申请码，向签发人申请与当前账号和 Mac 匹配的授权文件，再点击「导入授权文件」。设备仍需完成注册和信任配对。
- 请勿公开分享申请码、授权文件、登录凭据或完整日志。

## 文档

[互操作实现笔记（公开版）](docs/PROTOCOL-NOTES.md) 记录了设备发现、投屏、键鼠、剪贴板与文件传输的实现和已知限制。

## 无法连接设备时

先确认已登录并取得对应授权，再检查本地网络和蓝牙权限。如果设备反复重连或服务持续显示灰色，可在设置里使用「重置设备配对」。手机能发现 Mac 但华为分享接收失败时，请打开「设置」中的「环境检测」，查看定位权限、Wi-Fi 名称和华为分享接收状态。多屏协同拖拽或粘贴失败时，请同时检查 SIP、已签名系统卷和文件保险箱。

## 说明

- 本软件仅供**学习、技术交流与研究**使用，**严禁用于任何商业用途**。
- 本项目是非官方、非授权的第三方协议兼容实现，与华为技术有限公司及其关联公司没有任何关系。
- 使用本软件产生的一切后果由使用者自行承担。
- 安装包**不包含**华为的应用注册 / 签名材料。
