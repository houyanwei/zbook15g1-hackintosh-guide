# HP ZBook 15 G1 黑苹果 macOS 15 Sequoia 完美驱动实录

> **本教程及 EFI 驱动方案由 侯燕微 和 WorkBuddy 共同打造。**

OpenCore 引导 + macOS 15.8.4 Sequoia，在一台 HP ZBook 15 G1 上把 **BCM94360HMB 的 WiFi 与蓝牙**、**Quadro K1100M 外接显示器** 全部驱动成功（外加 HD4600 核显），并把这套踩坑经验完整开源，让同机型的人能直接搜到、少走弯路。

## 在线阅读

- 教程主页（推荐，带目录、截图、FAQ、结构化数据）：https://zbook-g1-hackintosh-guide.app.workbuddy.host/
- GitHub Pages 镜像：启用 Pages 后为 `https://<你的用户名>.github.io/<仓库名>/`

## 这份教程覆盖什么

| 章节 | 内容 |
| --- | --- |
| 01 OCLP 图形根补丁 | **关键前提**：先在 OCLP 2.5.1 里用 GUI 打完 Post-Install Root Patch，HD4600 与 K1100M 才有驱动；CLI 在黑苹果上会跳过，必须走图形界面 |
| 02 WiFi（BCM94360HMB） | `IOSkywalkFamily` + `IO80211FamilyLegacy` + `AirPortBrcmNIC` 的加载顺序、`AirportBrcmFixup`、`AMFIPass`、`brcmfx-country=#a`，以及"kext 顺序放错就失效"的坑 |
| 03 蓝牙（BCM20702A0） | 免驱芯片的正确姿势：`BlueToolFixup` + `BrcmPatchRAM3` + `BrcmFirmwareData`，`boot-args` 加 `-btlfxboardid -btlfxallowanyaddr`，NVRAM Delete 必须包含 `boot-args` 才能覆盖旧值；`BrcmBluetoothInjector` 会 Kernel Panic |
| 04 外接显示器 | K1100M 刷原厂 vBIOS 注入、NVCAP、`agdpmod=vit9696` 解 AGDP board-id 限制、Optimus/mux 下 GPU 0 显示"未连接"属正常 |
| 05 最终配置 | boot-args 全量、25 个 kext 的最终顺序、`PlatformInfo` 说明 |
| 下载 EFI | 已脱敏（Serial / MLB / UUID 清空）的 OpenCore EFI，下载后把 `.bin` 改回 `.zip` 解压即可 |

## 关于 EFI

`EFI-OC-ZBook15G1.bin` 是脱敏后的 OpenCore EFI 压缩包（内容为 zip，因托管平台限制改了后缀）。下载后重命名为 `EFI-OC-ZBook15G1.zip` 再解压，把 `EFI` 文件夹放到 ESP 分区根目录即可。**已清空三码**，请自行生成或填入你自己的 Serial / MLB / UUID。

## 关键词

HP ZBook 15 G1 黑苹果 · BCM94360HMB 驱动 · BCM94360HMB macOS 15 · BCM20702A0 蓝牙 · macOS 15.8.4 Sequoia 黑苹果 · OpenCore Sequoia · OCLP 图形根补丁 · HD4600 驱动 · Quadro K1100M 黑苹果 · K1100M 外接屏 · agdpmod=vit9696 · btlfxboardid · btlfxallowanyaddr · AirPortBrcmNIC · IOSkywalkFamily · 黑苹果 WiFi 蓝牙 外接屏

## 免责声明

本项目仅为个人折腾记录，仅供学习交流。黑苹果违反 Apple 最终用户许可协议，刷 vBIOS 有变砖风险，操作前请自行备份。EFI 中的三码已脱敏，请勿用于商业用途或非法用途。

## 许可

教程内容采用 CC BY-NC-SA 4.0 许可，转载请注明「侯燕微 和 WorkBuddy 共同打造」。
