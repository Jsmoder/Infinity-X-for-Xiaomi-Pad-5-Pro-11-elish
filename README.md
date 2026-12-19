<div align="center">

# Project Infinity-X for Xiaomi Pad 5 Pro 11" (elish)

**English** · [简体中文](#简体中文)

Android 16 custom ROM builds for the Xiaomi Pad 5 Pro 11" WiFi — **unofficial**, maintained by Jsmoder.

[![Android](https://img.shields.io/badge/Android-16-brightgreen)](https://www.android.com)
[![Device](https://img.shields.io/badge/Device-elish-blue)](https://github.com/Jsmoder/android_device_xiaomi_elish)
[![Build](https://img.shields.io/badge/Build-UNOFFICIAL-orange)](https://github.com/Jsmoder/elish-infinity-releases/releases)

</div>

## Downloads

All builds are published on the [Releases](../../releases) page.

| Latest | Android | Date | Type |
|---|---|---|---|
| [v3.12-20261218](../../releases/tag/v3.12-20261218) | 16 | 2026-12-18 | UNOFFICIAL / GAPPS |

Direct links:

- ROM zip — [`Project_Infinity-X-3.12-elish-18.12.2026-GAPPS-UNOFFICIAL.zip`](../../releases/download/v3.12-20261218/Project_Infinity-X-3.12-elish-18.12.2026-GAPPS-UNOFFICIAL.zip)
- Boot images — [`boot.img`](../../releases/download/v3.12-20261218/boot.img) / [`vendor_boot.img`](../../releases/download/v3.12-20261218/vendor_boot.img)
- `super.img` (4.0 GiB) exceeds the 2 GiB per-asset limit and is shipped as three parts
  (`super.img.part0/1/2`). Merge before flashing — Windows: `copy /b super.img.part0 + super.img.part1 + super.img.part2 super.img`;
  Linux/macOS: `cat super.img.part* > super.img`.
- Mirror for Chinese users (China Mobile Cloud, full `super.img`): [yun.139.com](https://yun.139.com/shareweb/#/w/i/2zwSo5DrHAHqq)
- Discussion thread: [XDA](https://xdaforums.com/t/rom-unofficial-16-elish-project-infinity-x-3-12-for-xiaomi-pad-5-pro-11-wifi.4813609/)

## Device

| | |
|---|---|
| Model | Xiaomi Pad 5 Pro 11" WiFi |
| Codename | `elish` |
| Model number | M2105K81AC |
| SoC | Snapdragon 870 |
| Not supported | `enuma` (5G), `dagu` (12.4") |

## Installation

Requires an unlocked bootloader and HyperOS `1.0.2.0.TKYCNXM` firmware.

**fastboot (recommended)**

```bash
fastboot --set-active=a
fastboot flash boot        boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot reboot fastboot
fastboot flash super       super.img
fastboot reboot
```

**recovery sideload**

```bash
fastboot flash boot        boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
adb sideload Project_Infinity-X-3.12-elish-18.12.2026-GAPPS-UNOFFICIAL.zip
```

## Known issues

- XiaomiTWS is not included (requires non-public prebuilt libraries).
- `adb sideload` may stall mid-transfer on some hosts; use the fastboot method.
- AOSP test keys: switching between differently signed builds requires a clean flash.

## Sources

| Component | Repository |
|---|---|
| Device tree | [android_device_xiaomi_elish](https://github.com/Jsmoder/android_device_xiaomi_elish) |
| Common tree | [android_device_xiaomi_sm8250-common](https://github.com/Jsmoder/android_device_xiaomi_sm8250-common) |
| Kernel | [android_kernel_xiaomi_sm8250](https://github.com/LineageOS/android_kernel_xiaomi_sm8250) |
| Vendor blobs | [proprietary_vendor_xiaomi_elish](https://github.com/Jsmoder/proprietary_vendor_xiaomi_elish) |
| Platform | [ProjectInfinity-X](https://github.com/ProjectInfinity-X) |

## Credits

Project Infinity-X, LineageOS, web1n (original `elish` device trees), TheMuppets (vendor blobs).

## Contact

Telegram: [@killtele](https://t.me/killtele)

---

## 简体中文

<div align="center">

# 小米平板5 Pro 11" (elish) 的 Project Infinity-X

[English](#project-infinity-x-for-xiaomi-pad-5-pro-11-elish) · **简体中文**

</div>

## 下载

所有版本都发布在 [Releases](../../releases) 页面。

| 最新版本 | 安卓版本 | 日期 | 类型 |
|---|---|---|---|
| [v3.12-20261218](../../releases/tag/v3.12-20261218) | 16 | 2026-12-18 | 非官方 / GAPPS |

直链：

- 刷机包 — [`Project_Infinity-X-3.12-elish-18.12.2026-GAPPS-UNOFFICIAL.zip`](../../releases/download/v3.12-20261218/Project_Infinity-X-3.12-elish-18.12.2026-GAPPS-UNOFFICIAL.zip)
- 引导镜像 — [`boot.img`](../../releases/download/v3.12-20261218/boot.img) / [`vendor_boot.img`](../../releases/download/v3.12-20261218/vendor_boot.img)
- `super.img`（4.0 GiB）超出 GitHub 单文件上限，已切成三分卷（`super.img.part0/1/2`），刷机前需合并：
  Windows 执行 `copy /b super.img.part0 + super.img.part1 + super.img.part2 super.img`；
  Linux/macOS 执行 `cat super.img.part* > super.img`。
- 国内镜像（中国移动云盘，含完整 `super.img`）：[yun.139.com](https://yun.139.com/shareweb/#/w/i/2zwSo5DrHAHqq)
- 讨论帖：[XDA](https://xdaforums.com/t/rom-unofficial-16-elish-project-infinity-x-3-12-for-xiaomi-pad-5-pro-11-wifi.4813609/)

## 设备信息

| | |
|---|---|
| 机型 | 小米平板5 Pro 11 英寸 WiFi |
| 代号 | `elish` |
| 型号 | M2105K81AC |
| 处理器 | 骁龙 870 |
| 不支持 | 5G 版（`enuma`）、12.4 英寸版（`dagu`） |

## 刷机

前置条件：已解锁 BL，底包为 HyperOS `1.0.2.0.TKYCNXM`。

**方式一：fastboot 直刷（推荐）**

```bash
fastboot --set-active=a
fastboot flash boot        boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot reboot fastboot
fastboot flash super       super.img
fastboot reboot
```

**方式二：Recovery 侧载**

```bash
fastboot flash boot        boot.img
fastboot flash vendor_boot vendor_boot.img
fastboot reboot recovery
adb sideload Project_Infinity-X-3.12-elish-18.12.2026-GAPPS-UNOFFICIAL.zip
```

## 已知问题

- 未内置 XiaomiTWS，因其依赖未公开的预编译库。
- 部分电脑环境下 `adb sideload` 传输中途停滞，建议用 fastboot 方式。
- 使用 AOSP 测试密钥签名，不同签名版本之间互刷需要清数据。

## 源码

| 组件 | 仓库 |
|---|---|
| 设备树 | [android_device_xiaomi_elish](https://github.com/Jsmoder/android_device_xiaomi_elish) |
| 公共设备树 | [android_device_xiaomi_sm8250-common](https://github.com/Jsmoder/android_device_xiaomi_sm8250-common) |
| 内核 | [android_kernel_xiaomi_sm8250](https://github.com/LineageOS/android_kernel_xiaomi_sm8250) |
| Vendor | [proprietary_vendor_xiaomi_elish](https://github.com/Jsmoder/proprietary_vendor_xiaomi_elish) |
| 平台 | [ProjectInfinity-X](https://github.com/ProjectInfinity-X) |

## 致谢

Project Infinity-X、LineageOS、web1n（elish 设备树原作者）、TheMuppets（vendor blobs）。

## 联系

Telegram：[@killtele](https://t.me/killtele)
