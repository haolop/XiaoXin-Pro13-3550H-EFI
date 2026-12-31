<div align="center">

# 联想小新 Pro 13 2019 锐龙版 · 黑苹果 OpenCore EFI

**Lenovo XiaoXin Pro 13 (R5 3550H / Radeon Vega 8) — Hackintosh OpenCore EFI**

![OpenCore](https://img.shields.io/badge/OpenCore-1.0.8-2ea44f)
![macOS](https://img.shields.io/badge/macOS-26.7.2%20Tahoe-000000)
![SMBIOS](https://img.shields.io/badge/SMBIOS-MacBookPro16%2C2-0969da)
![GPU](https://img.shields.io/badge/iGPU-Vega%208%20(Picasso%20%2F%20VCN%201.0)-e11d48)

</div>

## 简介

这是我在 **联想小新 Pro 13（2019 锐龙标压版，Ryzen 5 3550H / Radeon Vega 8）** 上日常使用的 OpenCore 引导 EFI，当前验证系统为 **macOS 26.7.2 Tahoe (25G332, Darwin 25.6)**，显卡与视频编解码由第三方驱动 [TurboAPU](https://github.com/weachy/TurboAPU)（作者 [weachy](https://github.com/weachy)）提供支持。

仓库中的 `EFI/` 即当前正在运行的 ESP EFI 经清理、去重、脱敏后的成品，可直接放入 ESP 的 `EFI` 分区使用。

| 项目 | 值 |
| :--- | :--- |
| 引导 | OpenCore 1.0.8（REL-108-2026-09-27） |
| 验证系统 | macOS 26.7.2 Tahoe (25G332) |
| SMBIOS | `MacBookPro16,2` |
| 主机 | 联想小新 Pro 13 2019 锐龙版 |
| CPU | AMD Ryzen 5 3550H（Picasso，4 核 8 线程，2.1–3.7 GHz） |
| iGPU | AMD Radeon Vega 8（`0x15d8`，DCN 1.0 / VCN 1.0，2 GB UMA） |
| 内存 / 硬盘 | 16 GB DDR4 / 1 TB NVMe（Seagate ZP1000GV30012） |
| 屏幕 | 13.3" 2560 × 1600 |
| 无线 | Broadcom BCM4360（`pci14e4,43a0`，AirPort_BrcmNIC） |
| 声卡 | 内建模拟声卡（AppleALC + SimpleHDA，`alcid=96`） |

## 工作状态

| 功能 | 状态 | 说明 |
| :--- | :---: | :--- |
| 显卡硬件加速（Metal / QE/CI） | ✅ | TurboAPU 1.0.3 驱动 `AMDRadeonX5000`，Metal 3 |
| H.264 / HEVC 8-bit / HEVC 10-bit 硬解 | ✅ | `-tavcn1 -tavcn1hevc -tavcn1hevc10` |
| H.264 / HEVC 8-bit 硬编 | ✅ | `-tavcn1avcenc -tavcn1hevcenc`，H.264 码率控制生效 |
| 内建音频（扬声器 / 麦克风 / 线路输入） | ✅ | AppleALC + SimpleHDA，`alcid=96` |
| Wi-Fi（BCM4360） | ✅ | SimpleBCM 1.2.1 |
| 蓝牙 | ✅ | 与无线同一组合卡 |
| 触控板（I2C 多点触控） | ⚠️ | VoodooI2C + VoodooI2CHID，见「已知问题」 |
| 内建键盘（PS/2） | ✅ | VoodooPS2Controller |
| 电池电量与状态 | ✅ | SMCBatteryManager + ECEnabler |
| 亮度调节（滑块 + 快捷键） | ✅ | SSDT-PNLF + BrightnessKeys |
| USB 端口注入 | ✅ | USBToolBox + UTBMap（仅本机型端口映射） |
| NVMe / 睡眠唤醒 | ✅ | 正常 |

### 已知问题

- **触控板偶发失效**：不断电重启后，I2C 触控板偶发不识别，**关机后再开机**即可恢复。
- **USB 速率**：部分设备只协商到 USB 2.0 速率。
- **能效**：CPU 频率/功耗偏低（约 5 W 级别），性能未完全释放；可用 [XiaoXin Toolbox](https://github.com/AiCherub/XiaoXin-toolbox) 进行能效调节。

> 上述问题不影响日常基本使用；欢迎提交 Issue 交流。

## 目录结构

```text
EFI/
├── BOOT/
│   └── BOOTx64.efi
└── OC/
    ├── ACPI/            5 个 SSDT
    ├── Drivers/         5 个 UEFI 驱动
    ├── Kexts/           26 个驱动包
    ├── Resources/       OpenCanopy 主题（GoldenGate）
    ├── OpenCore.efi
    └── config.plist
```

### ACPI（5）

| 文件 | 作用 |
| :--- | :--- |
| `SSDT-EC.aml` | 伪造 Embedded Controller |
| `SSDT-PNLF.aml` | 内建背光控制（亮度） |
| `SSDT-USBX.aml` | USB 供电属性 |
| `SSDT-XOSI.aml` | 配合 `_OSI → XOSI` 重命名，按 Windows 版本暴露 OSI |
| `SSDT-PS2K-MicMute.aml` | PS/2 键盘麦克风静音键映射 |

ACPI Patch：`EC0 _STA → XSTA`、`_OSI → XOSI`。

### Drivers（5）

`HfsPlus.efi`、`OpenCanopy.efi`、`OpenRuntime.efi`、`ResetNvramEntry.efi`、`ToggleSipEntry.efi`。

### Kexts（26 个包 / 30 条配置项）

| 驱动 | 版本 | 作用 |
| :--- | :--- | :--- |
| Lilu | 1.7.2 | 内核补丁框架（前置依赖） |
| VirtualSMC | 1.3.8 | SMC 模拟 |
| ForgedInvariant | 1.5.0 | AMD 平台 TSC 同步 / 不变量 TSC 修补 |
| AppleMCEReporterDisabler | 1.2 | 禁用 MCE 报告，避免 AMD 平台 panic |
| NullEthernet | 1.0.6 | 无有线网卡时提供 en0 占位（iServices 需要） |
| NVMeFix | 1.1.3 | NVMe 电源管理修补 |
| RestrictEvents | 1.1.6 | 屏蔽 CPU 型号 / 内存事件 |
| **TurboAPU** | **1.0.3** | **Vega APU 显卡加速 + VCN 1.0 硬解硬编 + H.264 码控修复** |
| USBToolBox | 1.2.0 | USB 端口注入框架 |
| UTBMap | 1.1 | 本机 USB 端口映射（仅本机型） |
| VoodooPS2Controller | 2.3.7 | PS/2 内建键盘（含 Keyboard 插件） |
| VoodooI2C | 2.9.2 | I2C 总线驱动（含 Services / GPIO / Input 插件） |
| VoodooI2CHID | 1.0 | I2C HID 触控板 |
| AMDRyzenCPUPowerManagement | 0.7.2 | AMD CPU 电源管理 |
| AppleALC | 1.9.8 | 声卡驱动 |
| SimpleHDA | 1.0.2 | 声卡专用修补（仅 macOS 26 / Darwin 25 加载） |
| BrightnessKeys | 1.0.4 | 亮度快捷键 |
| ECEnabler | 1.0.6 | EC 字段读取（电池） |
| FeatureUnlock | 1.1.8 | 解锁部分受机型限制的系统功能 |
| SMCAMDProcessor | 1.0 | AMD CPU 传感器 / 监控 |
| SMCBatteryManager | 1.3.8 | 电池电量与状态 |
| SMCLightSensor | 1.3.8 | 环境光传感器 |
| SimpleBCM | 1.2.1 | Broadcom 无线网卡驱动（macOS 14+） |
| AMFIPass | 1.4.1 | 允许在 AMFI 启用时注入 |
| NoTouchID | 1.0.3 | 屏蔽无 Touch ID 机型的相关检测 |
| XiaoXinVPC | 1.7.0 | 小新系列虚拟电源控制器（VPC） |

### 启动参数（`NVRAM → boot-args`）

```text
keepsyms=1 -vi2c-force-polling npci=0x2000 alcid=96 -tavcn1 -tavcn1hevc -tavcn1hevc10 -tavcn1avcenc -tavcn1hevcenc
```

| 参数 | 说明 |
| :--- | :--- |
| `keepsyms=1` | panic 时保留符号，便于排查 |
| `-vi2c-force-polling` | VoodooI2C 强制轮询，缓解触控板 I2C 中断丢失 |
| `npci=0x2000` | 避免 PCI 配置阶段卡住 |
| `alcid=96` | AppleALC 声卡布局 ID |
| `-tavcn1` | 启用 TurboAPU 的 VCN 1.0 硬解通道 |
| `-tavcn1hevc` / `-tavcn1hevc10` | 开启 VCN 1.0 的 HEVC Main / Main 10 硬解 |
| `-tavcn1avcenc` / `-tavcn1hevcenc` | 开启 VCN 1.0 的 H.264 / HEVC 硬件编码 |

其它安全相关：`SecureBootModel = Disabled`，`Vault = Optional`，`csr-active-config = 00000000`（SIP 开启）。

## 使用方法

1. 到 [Releases](../../releases) 下载最新 `XiaoXin-Pro13-3550H-EFI-*.zip` 并解压，得到 `EFI` 文件夹。
2. **备份** 你的 ESP：把原 `EFI` 文件夹整体复制到 U 盘（或改名为 `EFI-backup`）。
3. **重新生成三码（强烈建议）**：
   - 本仓库自带的是一套随机生成的三码，仅用于验证可启动；公开三码多人共用会导致 iMessage / FaceTime / App Store 异常，也可能被 Apple 拉黑。
   - 用 [GenSMBIOS](https://github.com/corpnewt/GenSMBIOS) 或 OCAT「PlatformInfo → 生成」选择 `MacBookPro16,2`，把得到的 `SystemSerialNumber`、`MLB`、`SystemUUID`、`ROM` 写入 `EFI/OC/config.plist → PlatformInfo → Generic` 对应四项。
4. 把 `EFI` 文件夹覆盖到 ESP 根目录（ESP 内应为 `EFI/BOOT/BOOTx64.efi`、`EFI/OC/...`）。
5. 开机进入 OpenCanopy 菜单，先选 **Reset NVRAM** 一次，再启动 macOS。

### 注意事项

- **仅适用于同机型同配置**（小新 Pro 13 2019 锐龙版 / R5 3550H / Vega 8）。`UTBMap.kext` 是本机 USB 端口映射，其它机型需要自行重新定制 USB。
- `SimpleHDA.kext` 限定 `MinKernel 25.0.0 / MaxKernel 25.99.99`，只在 macOS 26（Darwin 25）加载；在其它的 macOS 版本上它不会生效，可自行禁用。
- 升级 macOS 大版本前请先备份现有 EFI 并确认驱动兼容性。
- SMBIOS `MacBookPro16,2` 对应 2020 款 13" MacBook Pro（4×Thunderbolt 3）。

## 更新日志

### v1.0.0（2026-12-31）

- 首次公开发布：OpenCore 1.0.8，验证系统 macOS 26.7.2 Tahoe。
- 清理整理：移除 4 个 `*.bak-*` 备份目录、49 个 `._*` AppleDouble 残留、`oldConfig.plist`、6 个未启用 kext（及其配置项）和 4 个未被 config 引用的文件。
- 三码刷新为全新随机生成（`MacBookPro16,2`），不包含原机 SMBIOS 信息。
- 驱动版本：TurboAPU 1.0.3、SimpleBCM 1.2.1、SimpleHDA 1.0.2、VoodooI2C 2.9.2、AppleALC 1.9.8、Lilu 1.7.2、VirtualSMC 1.3.8。

## 第三方组件与致谢

本仓库 `EFI/OC/Kexts` 中的第三方驱动均为原作者发布的二进制原样收录，版权与许可归各自作者所有，清单见 [NOTICE.md](NOTICE.md)。特别感谢：

- [Acidanthera](https://github.com/acidanthera)：OpenCore、Lilu、VirtualSMC、AppleALC、NVMeFix、RestrictEvents、BrightnessKeys、FeatureUnlock、VoodooPS2
- [ChefKiss](https://github.com/ChefKissInc)：ForgedInvariant
- [trulyspinach](https://github.com/trulyspinach/SMCAMDProcessor)：SMCAMDProcessor、AMDRyzenCPUPowerManagement
- [VoodooI2C](https://github.com/VoodooI2C/VoodooI2C)：VoodooI2C、VoodooI2CHID
- [DhinakG](https://github.com/dhinakg)：AMFIPass、USBToolBox
- [1Revenger1](https://github.com/1Revenger1)：ECEnabler
- [Khronokernel](https://github.com/khronokernel)：FeatureUnlock
- [RehabMan](https://github.com/RehabMan)：NullEthernet
- [al3xtjames](https://github.com/al3xtjames)：NoTouchID
- laobamac：SimpleBCM、SimpleHDA
- xlnc：AppleMCEReporterDisabler
- [weachy](https://github.com/weachy) / [TurboAPU](https://github.com/weachy/TurboAPU)：显卡与视频编解码驱动（BSD-3-Clause）

## 免责声明

- 本项目仅用于学习、交流与技术研究，**不包含** macOS 安装镜像、Apple 专有文件或任何序列号生成工具。
- 刷写 EFI 有风险，请先备份；因使用本 EFI 造成的任何数据丢失或设备损坏由使用者自行承担。
- 本项目与联想（Lenovo）、AMD、Apple 均无关联。
- 第三方驱动的版权与许可遵循各自上游，若原作者认为不妥请联系删除。

## 许可

- 由本仓库作者编写的部分（`config.plist`、`ACPI/*.aml`、`README.md`、`NOTICE.md` 等）：[MIT License](LICENSE)
- `EFI/OC/Kexts` 下的第三方驱动：遵循各自上游许可，见 [NOTICE.md](NOTICE.md)
- `TurboAPU.kext` 遵循 BSD-3-Clause，源码见 [weachy/TurboAPU](https://github.com/weachy/TurboAPU)
