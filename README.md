# MacManager2

macOS 端华为多屏协同 / 华为分享的兼容实现。安装包只通过 Releases 分发，本仓库不包含源码。

## 下载

请到 [Releases](https://github.com/suutaku/MacManager2/releases) 下载测试包。

- **最新（2026-12-11b）：`v1.0-beta-20261211b`** —— 仅 Apple Silicon（arm64），开发者签名，含 Finder 扩展；
  **未入网（全新安装、尚未配对）也能被手机发现**，并修复首次配对报 `coordinator-not-started` 的问题。
- **上一版：`v1.0-beta-20261211`** —— 修复合盖 / 休眠唤醒后剪切板、多屏协同、文件传输不自动重连。
- **更早：`v1.0-beta`** —— arm64 与 x86_64 两个 ad-hoc 安装包；Intel 机器请从该版本下载 x86_64 包。

> ⚠️ **Intel（x86_64）版尚未在 Intel 真机测试**，仅完成构建、签名与 Rosetta 冒烟检查，
> 可能无法正常运行。有 Apple Silicon 设备请优先使用 arm64 版。

## 文档

- [互操作实现笔记（公开版）](docs/PROTOCOL-NOTES.md)：LAN 发现、NFC、BLE、Wi-Fi、SoftBus，以及投屏 / 键鼠 / 剪贴板 / 文件传输的实现记录、真机证据与已知限制。

## 说明

- 本软件仅供**学习、技术交流与研究**使用，**严禁用于任何商业用途**。
- 本项目是非官方、非授权的第三方协议兼容实现，与华为技术有限公司及其关联公司没有任何关系。
- 使用本软件产生的一切后果由使用者自行承担。
- 安装包**不包含**华为的应用注册 / 签名材料；如你合法持有，放置方式见 release 说明与包内 `README.txt`。
