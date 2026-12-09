# MacManager 互操作实现笔记（公开版）

> **English abstract** — Engineering notes from a clean-room, interoperability-only reimplementation of
> Huawei's PC/phone collaboration stack on macOS: LAN discovery, NFC / Wi-Fi / BLE entry points,
> DSoftBus authentication and sessions, and the projection / input / clipboard / file services built on top.
> The document records wire formats, observed state machines, implementation choices and hard limits.
> It contains no vendor binaries, credentials, key material, device identifiers or personal data.

- 版本：1.0（2026-12-09）
- 适用：macOS 14+ / Apple Silicon + HarmonyOS 5/6/7 测试机
- 性质：互操作性研究记录，非官方文档
- 配套代码：`MacManager`（Swift 6 + 移植的 OpenHarmony C 组件；本公开仓库只发布文档与安装包，不含源码）

---

## 0. 摘要

MacManager 不是"模拟一个华为 PC"，而是把华为 PC 协同链路中**可公开验证的协议层**在 macOS 上重新实现：

| 层 | 华为侧 | Mac 侧实现 | 状态 |
| --- | --- | --- | --- |
| 发现 | nstackx CoAP 广播 | 移植 nstackx（真实现） | ✅ 真机可用 |
| 入口 | NFC 碰一碰 / BLE FDEE / 二维码 | BLE 扫描 + NFC 解析 + 二维码 | ⚠️ 部分（见 §4/§5） |
| 认证 | DSoftBus AuthFsm + HiChain PAKE | 移植 dsoftbus + hichain（真实现） | ✅ 同账号可用 |
| 传输 | SoftBus session / channel | 移植 Trans + 会话服务 | ✅ 命令/数据通道可用 |
| 投屏 | HiSight / DMSDP | Swift 解码 + 渲染 | ✅ 真机可用 |
| 键鼠 | 原生 cursor 通道 | Swift 编解码 | ✅ 真机可用 |
| 剪贴板 | CFWK clipboard store | Swift 编解码 | ⚠️ 文本可用，输入法联想未解 |
| 文件 | DFile / Handoff | Swift + 原生库 | ✅ 真机可用 |

三条硬边界先说明：

1. **Mac 不能发 802.11 Action 帧**（缺 DriverKit/Wi-Fi 私有 entitlement），所以"原生 PC 碰一碰"的 Wi-Fi Direct 回复路径在 Mac 上走不通。
2. **BLE 回包未获空口确认**：手机在控制器层按 6 字节令牌过滤，Mac 的广播形态仍差最后一步，且缺少独立 BLE 观察者。
3. **NFC 标签的碰一碰是"手机→手机"**；把 Wi-Fi 交给 Mac 的可落地路径是标准 WSC 标签或二维码，不是仿冒手机。

---

## 1. 背景与目标

华为的"多屏协同 / 碰一碰 / 华为分享"在 PC 上由一套组件完成：

```
PCManager / HwMdcCenter
  ├─ 设备发现（nstackx CoAP over UDP）
  ├─ 设备认证（DSoftBus AuthFsm + HiChain device_auth / PAKE）
  ├─ 会话与通道（SoftBus Trans）
  └─ 业务：投屏(HiSight)、键鼠、剪贴板、文件(DFile)、分享
```

MacManager 的目标是：在同一局域网内，让 Mac 以"一台已授权的 PC"的身份完成发现、认证与业务，从而让手机侧的多设备协同、华为分享、投屏、键鼠、剪贴板、文件传输正常工作。

实现原则：

- **能用官方开源实现就用真的**：nstackx、dsoftbus、hichain、deviceauth 直接移植，Swift 只做编排；
- **手写只做保底**：仅在移植不可行时复刻编解码；
- **每一个协议结论都要有真机证据**：日志、抓包、金标（真实 PC）对照。

---

## 2. 总体架构

```
┌───────────────────────────────────────────────┐
│ Swift 业务层                                   │
│  投屏 / 键鼠 / 剪贴板 / 文件 / 分享 / 设置      │
├───────────────────────────────────────────────┤
│ Swift 协议层（HarmonyProtocolKit）              │
│  CoAP 编解码、PAKE 报文、SoftBus 认证帧、       │
│  HiSight 帧、Handoff/DFile 控制、UDMF/剪贴板    │
├───────────────────────────────────────────────┤
│ C 桥接层（DshSoftBusShim）                      │
│  DshSoftBusStart / ConnectAuth / OpenSession    │
├───────────────────────────────────────────────┤
│ 移植的上游实现                                  │
│  nstackx（发现） dsoftbus（认证/传输）           │
│  hichain / deviceauth（PAKE、凭据、建组）        │
├───────────────────────────────────────────────┤
│ macOS 适配                                      │
│  BSD socket、CoreBluetooth、IOBluetooth HCI、   │
│  Security/Keychain、VideoToolbox、AudioToolbox  │
└───────────────────────────────────────────────┘
```

---

## 3. 设备发现（LAN）

### 3.1 协议

- 传输：UDP 组播/广播上的 CoAP（nstackx 的 `device_discover`）。
- 通告里带：`deviceId`、`wlanIp`、**本会话的认证端口 `authPort`**、能力位、设备名等。
- `authPort` **每轮不同，绝不写死**；对端从通告的 serviceData 里解析，再据此发起认证连接。
- 设备去重按 `deviceId`；同名设备可并存，不能只按名字合并。

### 3.2 实现要点

- 发现层用独立线程跑事件循环，App 主循环按需 pump；
- 通告发布/撤回要与连接状态同步：断网后要撤回 LAN 通告，恢复后重新发布；
- 手机可能周期性广播（约 3 秒一次），Mac 侧要能处理重复与乱序；
- `BTstackNearbySession` 只用于 BLE 配对流程，和 LAN 发现是两条独立路径。

### 3.3 端口说明

- 历史 PCManager 用固定 UDP 端口做认证；移植版以**通告中的 `authPort` 为准**，不依赖固定端口。
- 局域网内还有 CoAP 发现端口与业务 TCP 端口；业务端口由会话协商，不在发现阶段写死。

---

## 4. NFC

### 4.1 碰一碰标签的真实语义

对物理标签的只读追踪（手机侧日志）得到：

| 字段 | 观测值 | 含义 |
| --- | --- | --- |
| `bType` | `0x3000`（12288） | 业务类型：设备协同 |
| `ver` | `32` | 标签版本 |
| 分发 | `HiDotDispatch`：`to hap=1`、`to callback=1` | 同时走 HAP 与回调 |
| 选中服务 | `DeviceCollaboration`，SA `65588` | 协同配对，不是 Wi-Fi 分享 |

NDEF 回调为普通 `msgType=1`；UI 侧收到 `deviceType=14`。这条路径的终点是"协同配对"，**不是**把 Wi-Fi 凭据交给 Mac。

> 注意区分：CoAP 发现里的 `bType`（4/5）与 NFC 标签的 `bType=0x3000` 不是一个命名空间，不能混用。

### 4.2 标准 WSC：手机自带的 Wi-Fi NFC 解析

手机 NFC 服务库里有标准实现：

- `NdefWifiDataParser::CheckWifiRecord` / `ParseWiFiPayload`
- MIME 必须是 `application/vnd.wfa.wsc`
- 属性：`0x100E` Credential、`0x1045` SSID、`0x1003` Auth Type、`0x1027` Network Key
- Auth Type 长度必须为 2，Network Key 上限 `0x40`
- 解析成功后走系统 Wi-Fi 连接流程，并提示用户加入

因此：**不需要华为私有的 Wi-Fi Direct Action 帧**，一张标准 WSC NDEF 贴纸就能让手机碰一碰加入指定 Wi-Fi。这是 Mac 侧最"像原生碰一碰"的可用路径（需要 NTAG213/215/216 空白贴纸与写入器）。

安全提醒：贴纸可被任意读取，等于把 Wi-Fi 密码贴在物理位置；只建议写访客网络。

### 4.3 二维码：零硬件路径

手机 WLAN 详情页的二维码内容就是标准格式：

```
WIFI:T:WPA;S:<ssid>;P:<password>;;
```

macOS 侧用 Vision 的 `VNDetectBarcodesRequest` 即可解码。这条路径不依赖任何逆向，是当前最稳的"把 Wi-Fi 交给 Mac"的方式。

### 4.4 结论

| 路径 | 可行性 | 说明 |
| --- | --- | --- |
| 原生 PC 碰一碰（Wi-Fi Direct Action 帧） | ❌ | Mac 发不出 Action 帧（§6.2） |
| 仿冒手机接收碰一碰 | ❌ | 目标设备类型是手机，且需 Wi-Fi Direct 回复能力 |
| 标准 WSC NFC 贴纸 | ✅ | 手机原生解析，无需 Mac 参与 |
| 二维码 | ✅ | 零硬件、零逆向 |

---

## 5. BLE

BLE 是碰一碰的"发现 + 动作协商"通道。手机在 NFC/IMU 触发后会主动广播 FDEE 服务，等待对端回复。

### 5.1 触发条件

不需要 NFC 卡：手机顶边轻触硬物/电脑即可触发 ACC touch：

```
OnMotionChanged(MotionType=2500)
  → HandleNotifyMotionEvent(supportAccTouch=1)
  → HandleIMUTouchEvent(touchType=0, touchPosition=1)
  → GenerateBleAdv → StartActionAdvertise
  → StartActionListen
```

### 5.2 27 字节 FDEE 广播

手机侧请求包（27 B，设备标识已隐去）：

```
01 06 00 02 33 0A 00 04 <6B 设备标识> 28 00 50 31 37 50 F7 00 <2B serviceId> <4B 流水/校验>
```

已确认的字段：

| 位置 | 含义 | 证据 |
| --- | --- | --- |
| byte0–1 | 固定头 `01 06` | 多轮抓包一致 |
| byte2 | `0x00` 请求 / `0x01` 动作回复 | 改 0→1 后手机进入等待下一阶段 |
| 0x09–0x0E | 6 字节设备标识 | 替换为 Mac 标识后包长/结构仍合法 |
| 0x14/0x16 附近 | `serviceId`：`0x0008` / `0x000A` 轮换 | 多轮观测 |
| 其余 | subId / model / tail | 部分仍为推断 |

手机在等待回复时会持续重发，`publishId` 递增。

### 5.3 控制器级扫描过滤（关键）

手机不是在主机层过滤，而是在**控制器**用 APCF 过滤。`EhBleSetScanFilter` 的逻辑：

1. 取本机 64 位十六进制字符串（`LnnGetLocalStrInfo`），用正则 `[0-9A-Fa-f]{16,}` 校验；
2. 取前 15 个十六进制字符 → `strtoll(base=16)` → 60 位整数；
3. 用 48 位 LCG（与 `java.util.Random` 同款）在 `[0,44)` 取 2 个位置，写入 6 字节位图；
4. 过滤器：`data = [00, 05, 04, ??, ??, <6B token>]`，`mask = [00, FF, 04, ??, ??, <6B token>]`。

LCG：

```
x = (value ^ 0x5DEECE66D) & 0xFFFFFFFFFFFF
x = (x * 0x5DEECE66D + 0xB) & 0xFFFFFFFFFFFF
pos = (x >> 24) * 2^-24 * (end - start) + start
```

调用为 `(0, 0x2C, value, out, 2)`，即令牌只有 2 个 bit 置位。

**重要更正**：过滤字节是 `0x05`，不是早期误读的 `0x09`。之前所有"改 MAC / 原样回声 / 全 FF 掩码"的回包都没过这一层，所以手机侧 `RecvTouchAdv=0`。

### 5.4 回包 TLV

27 字节之外的动作负载是 TLV 表（2 字节头：`byte0=(tag<<2)|((len>>8)&3)`，`byte1=len&255`）：

| tag | 长度 | 字段 |
| --- | --- | --- |
| 0 | 4 | modelId |
| 1 | 2 | serviceId |
| 2 | 2 | subId |
| 3 | var | Wi-Fi Direct/prelink 配置 |
| 4 | 6 | MAC |
| 5 | 1 | action 参数字节 |
| 6 | 8 | UDID hash 前缀 |
| 7 | 1 | shareState |
| 8 | var | custData（Base64 ActionPacket） |
| 9 | ≤63 | 设备名 |
| 10 | 1 | adv power |

原生长包（>27 B）走 `0x027D` 厂商数据的扫描响应。

### 5.5 扩展广播实验

最后一种结构完整的尝试：

- 27 B FDEE 头 + AD 头 + 厂商号 `0x027D` + 46 B action TLV = **81 B**；
- 用私有 HCI 的扩展广播下发：

```
BluetoothHCILESetExtendedAdvertisingParameters → 0
BluetoothHCILESetExtendedAdvertisingData       → 0 (81 B)
BluetoothHCILESetExtendedAdvertiseEnable       → 0
```

手机侧仍然 `RecvTouchAdv=0`。两种可能未区分：

1. 广播没真正上空口——HCI 返回 0 只表示控制器受理，`bluetoothd` 可能随后覆盖参数；
2. 确实发了，但被手机控制器过滤——6 字节令牌在包内的窗口位置仍未对齐。

**区分这两者需要一个独立观察者**（nRF/ESP32 sniffer 或第二台手机）。单机条件下无法再前进。

### 5.6 macOS 侧发送实现

- CoreBluetooth 的 `CBAdvertisementDataServiceDataKey` 在 macOS 26 上直接抛异常，无法自定义广播数据；
- 改用 `IOBluetoothHostController` 的私有 HCI：

  ```
  BluetoothHCILESetAdvertisingParameters
  BluetoothHCILESetAdvertisingData
  BluetoothHCILESetAdvertiseEnable
  ```

  返回 0 表示命令被受理，但**不保证**栈不覆盖；
- 接收方向用 CoreBluetooth 扫 FDEE，可稳定看到手机 27 B 广播。

### 5.7 状态

| 能力 | 状态 |
| --- | --- |
| 扫描手机 touch 广播 | ✅ |
| 解析 27 B / serviceId 轮换 | ✅ |
| 构造 27 B / 81 B 回包 | ✅（结构） |
| 回包被手机接受 | ❌ 未证实 |
| 独立观察广播是否空口 | ❌ 缺硬件 |

---

## 6. Wi-Fi

### 6.1 原生 PC 的回复路径

手机侧链路：

```
WifiHmlServiceImpl → WifiHmlChannelOptimization
  → IWlanInterface::SendActionFrame → HDF 请求 0x24
```

802.11 普通 Action 帧布局（主机缓冲区，未附 FCS）：

```
24 B 802.11 管理头（DA / SA / BSSID 三地址）
04 09 00 E0 FC
88 <len = N+6>
0A <len = N+3>
<flags> <发送信道> <本机接收信道>
<N 字节 Wi-Fi Direct 负载>
```

负载前的固定部分共 38 B。Wi-Fi Direct 负载里再套：

```
8 B  外层头（小端 uint16：版本=1、模块、序号、长度）
64 B 网络标识（deviceId 等）
16 B 业务头/TLV
```

已用手机原始 ARM64 组帧分支做过离线验证：2 信道 × 2 标志 × 3 种长度，共 12 组与恢复布局一致；空负载对照不生成帧。未覆盖 PTK 分支。

### 6.2 Mac 侧硬限制

macOS 26.5 上：

- `Apple80211` 导出 Open/Bind/RawSet 等入口；
- 只读探测：`Open` 成功，`BindToInterface` 返回 `-1`；
- 系统日志明确缺少 `com.apple.private.driverkit.driver-access` 与 `com.apple.private.wifi.driverkit`，`IOServiceOpen` 返回 `0xe00002bc`；
- 已签名的 MacManager 也不含这两项权限。

结论：**Mac-only 的 Action 帧发送后端不存在**。没有调用 `Set/RawSet`、没有改信道、没有发包、没有尝试伪造权限。

### 6.3 可落地替代

1. 标准 WSC NFC 贴纸（§4.2）；
2. Wi-Fi 二维码（§4.3）；
3. 手动加入同一局域网（当前实际使用方式）。

### 6.4 网络面备注

- 手机与 Mac 必须同一网段（或可互访）；
- 认证端口来自发现通告，不写死；
- 业务 TCP/CoAP 端口随会话协商。

---

## 7. SoftBus

这是整个项目里最重的部分：把 OpenHarmony 的 DSoftBus 认证与传输**真实现**移植到 macOS，而不是复刻协议。

### 7.1 移植策略

| 组件 | 来源 | 作用 |
| --- | --- | --- |
| nstackx | OpenHarmony | CoAP 设备发现 |
| dsoftbus | OpenHarmony 6 | AuthFsm、会话/通道（Trans） |
| hichain / deviceauth | OpenHarmony 6 | PAKE、账号组、凭据 |
| 适配层 | 本项目 | BSD socket、BLE GATT、macOS 密钥/存储 |

桥接层暴露 C API：`DshSoftBusStart`、`DshSoftBusConnectAuth`、`DshSoftBusOpenHandoffSession`、`DshPakeV1TaskCreate` / `DshPakeV2AuthTaskCreate` 等。

### 7.2 认证：账号组与两套身份

DSoftBus 认证不是"两台设备直接交换密钥"，而是围绕**账号组**：

- 发现用 `accountHash`（账号 ID 的 SHA-256，64 hex 小写）；
- 建组用**原始账号 ID**（`accountUserId`），因为 `GenerateGroupId(userId)` 直接复制；
- 认证前必须先在 hichain 里建好"同账号组"，否则：

  ```
  GaGetAccountGroup: The candidate account group size is: 0
  ProcHandshakeReqEventInner: get cred by input fail
  ```

  即 PAKE 已经在双向跑，但 hichain 查不到组、取不到凭据。

两套凭据要分开：

| 用途 | 内容 |
| --- | --- |
| 建组 | 账号内存凭据的 `pkInfo`（对象）、`pkInfoSignature`、`serverPk`、`credentialType` |
| 本机身份（H） | `privateKeyScalar`、`deviceId`、`userId`（必须与云端 `pkInfo.pubKey` 匹配，走 METHOD_IMPORT） |

把服务端凭据塞进建组字段会从"自签"退化成"验签失败"，这是实机踩过的坑。

### 7.3 PAKE

- **PAKE v1**（account-unrelated）：`operationCode` 1=OP_BIND / 2=AUTHENTICATE / 6=AUTH_KEY_AGREEMENT；`pinCode` 在 BIND/密钥协商时必填；OP_BIND 会自动转入 StandardBindExchange。
- **PAKE v2**（account-related）：需要真的 hichain token（账号已建组且有凭据），否则 task 创建失败；字段含 `authForm`、`credentialType`、`selfDeviceId`、`selfUserId` 等。
- 角色（client/server）由官方 task 读取 `isClient` 决定，桥接层不写协议逻辑。

实机错误码 `-10` = `ERROR_CODE_NO_PEER_PUBLIC_KEY`：手机在 `pkInfo` 里读 `devicePk`，Mac 只给了 `pubKey`，需要补齐字段。

### 7.4 会话与通道

- 手机把 PC 协同的命令通道做成 SoftBus session server：`com.huawei.pcassistant.pc-connect-channel`；
- 手机会等 **35 秒**，只有 Mac 连上（`AcceptSessionAsServer` + `TransOnChannelOpened`）才会进入 `ProcessClientAuthState` → `CreateWinPcSubTask`；
- 用"TCP 拨号 + 0x2A01 通知"近似这一步，手机不认（35 秒后 `wait cmd channel open timeout`）；
- `TransOpenChannel` 前会查 `LnnGetRemoteStrInfo(peerNetworkId, STRING_KEY_UUID)`；移植版没有 LNN 组网，需要由 DeviceManager 侧把对端 UDID 登记进最小远端账本；
- BLE GATT 连接 `BleGattcConnect` 没有地址类型参数，必须由发现层显式告知 `addrType`，否则连错/连不上。

### 7.5 设备管理与分布式数据

- DM（DeviceManager）负责设备目录、网络 ID、可信设备记录；
- 文件发送用 `DistributedDB` 的 profile KV 做设备/能力/选择节点同步；
- DSoftBus 的 LNN 组网在移植版里是最小实现：只维护"对端 networkId → UDID/UUID"的必要账本。

---

## 8. 业务层

### 8.1 投屏（HiSight / DMSDP）

- 传输：SoftBus 通道（或 legacy TCP）；
- 分帧：4 字节大端长度 + body，上限 10 MB（按 Windows 接收端实测；OpenHarmony 略不同）；
- 握手：RTSP 风格（SETUP/PLAY 等）；协商 `aes128ctr` v1；
- 加密：AES-128-CTR，16 字节 key、16 字节 IV（由会话给出）；
- 视频：H.264 解码 + 渲染；音频：PCM 播放；
- 生命周期：第一帧到达才自动开窗；终端事件/连接断开要 retire 窗口并拒绝迟到帧。

### 8.2 键鼠

- 手机侧的 cursor 通道是原生协作通道，不是标准 HID；
- 位置帧有固定包头/几何字段；实测 packet id 19、146 字节 body；
- 身份字段有两套：认证后的 CFWK peer 与手机历史 SoftBus origin。需要允许"历史 origin 别名"，否则 `input-startup-failed`；
- 空闲时抑制光标包，避免持续唤醒。

### 8.3 剪贴板

- 走认证后的 CFWK 连接，不依赖 PC/MTP 配对或投屏；
- 先协商 clipboard store，再推内容；
- GlobalEvent 状态与 wire 数据是两回事：wire `mode0` 是普通文本数据，事件状态另有字段；
- 支持的子集：小体积纯文本（immediate plain text）；
- 已知限制：手机侧输入法（小艺）不推荐/不记录 Mac 来源的剪贴板内容；手机本地复制正常。这是手机侧 remote-event 订阅/投递链路的问题，未在 Mac 侧强行修补。

### 8.4 文件与分享

- **DFile**：文件发送/接收走原生 DFile 通道（`libdfile`），支持批量与目录；
- **Handoff**：`0xAE` 会话提议（类型、session 名、networkID），PC 命令 `2=receive` / `4=send` / `5=dropTargetProbe` / `11=fileList`；
- **Finder 扩展**：通过 App Group 与主 App 共享"可发送设备快照"；需要 Team ID 签名，ad-hoc 构建不含该扩展；
- **华为分享（Ecology）**：Mac 自生成 RSA-2048 身份（存 Keychain），握手为"公钥 → challenge → business"，业务数据用 AES-GCM 会话加密；首次发送需要手机侧接收范围设为"所有人可见"；
- **接收限制**：单文件/总预算、目录深度、重名与路径穿越都要在解码前校验。

---

## 9. 状态矩阵

| 能力 | 机制 | 状态 |
| --- | --- | --- |
| 局域网发现 | nstackx CoAP | ✅ 真机 |
| 同账号认证 | dsoftbus + hichain PAKE v2 | ✅ 真机 |
| 设备注册 | WUCS 凭证 + HMAC | ✅（需用户本地授权材料） |
| 投屏 | HiSight over SoftBus | ✅ 真机 |
| 键鼠 | 原生 cursor 通道 | ✅ 真机 |
| 剪贴板文本 | CFWK store | ✅ 双向纯文本 |
| 剪贴板输入法联想 | 手机侧订阅 | ❌ 未解 |
| 文件发送 | DFile / Handoff | ✅ 真机 |
| 华为分享 | Ecology + DFile | ✅ 真机 |
| NFC 碰一碰（原生 PC） | Wi-Fi Direct Action | ❌ Mac 无发送权限 |
| NFC WSC Wi-Fi | 标准 NDEF | ✅ 方案可行（需贴纸） |
| BLE touch 回包 | FDEE 27/81 B | ❌ 未获空口确认 |
| Wi-Fi 二维码 | Vision 解码 | ✅ 可行 |

---

## 10. 方法论

1. **金标对照**：先用一台真实华为 PC + 手机跑通，抓完整日志与报文，作为"标准答案"。
2. **静态分析**：对手机侧 `libdsoftbus_server_plugin.z.so`、`libcollaboration_service.z.so`、`libshare_service.z.so` 等做反编译，定位过滤器、TLV、状态机。
3. **动态观测**：`hdc` 日志、`uitest dumpLayout`、`snapshot_display`、Binder trace、UDP 抓包；只读，不改手机设置/标签。
4. **字节级重放**：对每个字段做"改一个字节 → 看手机反应"的对照实验；每次只改一个变量。
5. **真实现优先**：能移植 OpenHarmony 源码就不手写；手写代码只做编解码与编排。
6. **失败也记录**：把"试过但无效"的路径写下来，避免重复劳动。

---

## 11. 代码地图

| 目录 | 内容 |
| --- | --- |
| `Sources/HarmonyProtocolKit` | CoAP、PAKE、SoftBus 认证帧、HiSight 帧、Handoff/DFile、UDMF、剪贴板编解码 |
| `Sources/CDshSoftBus` | nstackx / dsoftbus / hichain 移植与统一 C API |
| `Sources/DshSoftBusShim` | Swift ↔ C 桥接 |
| `Sources/SoftBusBLEKit` | BLE 广播/扫描、GATT 会话、CFWK 连接与通道 |
| `Sources/RawHCIShim` / `BTstackBridge` | 私有 HCI、USB 蓝牙控制器 |
| `Sources/HiSightKit` | 投屏帧、RTSP、H.264、音频、输入编解码 |
| `Sources/MacManagerShareKit` | 华为分享（Ecology）、TCP 通道、DFile 接收 |
| `Sources/MacManagerFileSendKit` | Handoff/DFile 控制、DistributedDB、Finder 菜单 |
| `Sources/MacManagerKit` | 状态机、设置、窗口、权限、账号协调 |

---

## 12. 未解与限制

- BLE 回包是否真正空口：缺独立观察者；
- 手机控制器过滤器的"令牌窗口位置"与"种子串是 UDID 还是 accountHash"仍未最终确认；
- Mac 无 802.11 Action 帧发送权限（系统级）；
- 小艺输入法不推荐 Mac 来源剪贴板内容；
- 空目录传输、多台手机同时受控未覆盖；
- 手机系统升级可能导致协议失效。

---

## 13. 声明

- 本项目为**互操作性研究**：目的是让用户自己的设备在自己的网络里协同工作。
- 不包含、也不分发任何华为二进制、私钥、凭据、账号数据或设备标识。
- 未绕过任何账号/设备授权；需要授权的业务仍要求用户自己的账号与设备。
- 文中协议字段来自对公开行为与开源实现的观察，可能与厂商实现存在差异；以真机验证为准。
- 华为、HarmonyOS 等商标归其权利人所有；本项目与华为无关联。

---

## 附录：术语

| 术语 | 含义 |
| --- | --- |
| nstackx | OpenHarmony 的 CoAP 发现组件 |
| DSoftBus | 分布式软总线（发现/认证/传输） |
| HiChain / deviceauth | 设备认证与凭据管理 |
| PAKE | 口令认证密钥交换（v1 设备、v2 账号） |
| CFWK | 协同框架（Collaboration Framework） |
| HiSight | 投屏/多屏协同媒体通道 |
| DFile | 分布式文件传输 |
| Handoff | 跨设备文件/拖拽交接 |
| UDMF | 统一数据管理框架（剪贴板/分享内容） |
| FDEE | 华为 BLE 16-bit 服务 UUID |
| WSC | Wi-Fi Simple Configuration（标准 Wi-Fi NFC 配置） |
