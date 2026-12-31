# 第三方组件与许可声明（NOTICE）

本仓库 `EFI/OC/Kexts` 中的第三方内核驱动均为**原作者发布的二进制原样收录**（未修改），版权与许可归各自作者所有。以下信息取自各 kext 的 `Info.plist` 与上游项目，如有出入以各上游仓库的 LICENSE 为准。

> 说明：仓库作者自行编写的 `config.plist`、`ACPI/*.aml` 等文件适用根目录 [LICENSE](LICENSE)（MIT）；**不适用于**下表任何第三方组件。

## 内核驱动（Kexts）

| 组件 | 版本 | 版权 / 许可（来自 Info.plist） | 上游 / 来源 |
| :--- | :--- | :--- | :--- |
| Lilu | 1.7.2 | © 2016–2020 vit9696，开源许可见上游 | https://github.com/acidanthera/Lilu |
| VirtualSMC | 1.3.8 | © 2017 vit9696，开源许可见上游 | https://github.com/acidanthera/VirtualSMC |
| SMCBatteryManager | 1.3.8 | © 2018 usrsse2，开源许可见上游 | https://github.com/acidanthera/VirtualSMC |
| SMCLightSensor | 1.3.8 | © 2018 vit9696，开源许可见上游 | https://github.com/acidanthera/VirtualSMC |
| AppleALC | 1.9.8 | © 2017 vit9696，开源许可见上游 | https://github.com/acidanthera/AppleALC |
| NVMeFix | 1.1.3 | © 2019 acidanthera，开源许可见上游 | https://github.com/acidanthera/NVMeFix |
| RestrictEvents | 1.1.6 | © 2020 vit9696，开源许可见上游 | https://github.com/acidanthera/RestrictEvents |
| BrightnessKeys | 1.0.4 | Acidanthera，开源许可见上游 | https://github.com/acidanthera/BrightnessKeys |
| FeatureUnlock | 1.1.8 | © 2021 Khronokernel，开源许可见上游 | https://github.com/acidanthera/FeatureUnlock |
| VoodooPS2Controller | 2.3.7 | Acidanthera，开源许可见上游 | https://github.com/acidanthera/VoodooPS2 |
| VoodooI2C | 2.9.2 | © 2020 Alexandre Daoud，开源许可见上游 | https://github.com/VoodooI2C/VoodooI2C |
| VoodooI2CHID | 1.0 | © 2017 Alexandre Daoud，开源许可见上游 | https://github.com/VoodooI2C/VoodooI2C |
| ForgedInvariant | 1.5.0 | © 2024–2025 ChefKiss，**Thou Shalt Not Profit License 1.5** | https://github.com/ChefKissInc/ForgedInvariant |
| AMFIPass | 1.4.1 | © 2022–2023 Dhinak G.，开源许可见上游 | https://github.com/dhinakg/AMFIPass |
| ECEnabler | 1.0.6 | 1Revenger1，开源许可见上游 | https://github.com/1Revenger1/ECEnabler |
| USBToolBox | 1.2.0 | © 2020–2021 Dhinak G.，开源许可见上游 | https://github.com/USBToolBox/kext |
| UTBMap | 1.1 | 同上（本机 USB 端口映射数据） | https://github.com/USBToolBox/kext |
| NoTouchID | 1.0.3 | racermaster，开源许可见上游 | https://github.com/al3xtjames/NoTouchID |
| NullEthernet | 1.0.6 | © 2014 RehabMan，开源许可见上游 | https://github.com/RehabMan/OS-X-Null-Ethernet |
| SMCAMDProcessor | 1.0 | © 2020 trulyspinach，开源许可见上游 | https://github.com/trulyspinach/SMCAMDProcessor |
| AMDRyzenCPUPowerManagement | 0.7.2 | © 2020 trulyspinach，开源许可见上游 | https://github.com/trulyspinach/SMCAMDProcessor |
| AppleMCEReporterDisabler | 1.2 | 作者 xlnc（Info.plist 未声明许可） | 上游发布页 |
| **TurboAPU** | 1.0.3 | © 2026 weachy，**BSD-3-Clause** | https://github.com/weachy/TurboAPU |
| SimpleBCM | 1.2.1 | © 2026 laobamac，**All rights reserved**（见下方说明） | 作者 laobamac 发布页 |
| SimpleHDA | 1.0.2 | © 2026 laobamac，**All rights reserved**（见下方说明） | 作者 laobamac 发布页 |
| XiaoXinVPC | 1.7.0 | Info.plist 未声明版权/许可 | 原 ESP 自带（来源未注明，如为原作者请见下） |

## 关于 SimpleBCM / SimpleHDA（请特别留意）

- 两个 kext 的 `Info.plist` 版权字段均为 `Copyright © 2026 laobamac. All rights reserved.`，**未附带开源许可证**。
- 根据 SimpleBCM 上游 `NOTICE.md` 的说明，SimpleBCM 内嵌了来自 OpenCore Legacy Patcher 归档的 Apple 驱动组件（`IO80211FamilyLegacy`、`AirPortBrcmNIC` 等），这些组件版权归 Apple 所有并受 Apple 条款约束；SimpleBCM 本身只是以适配/注入方式使用它们。
- 本仓库仅为**个人黑苹果配置分享**而原样收录这两个文件；如果你（版权方）不希望被收录，提出后我们会立即从仓库与 Release 中移除，并在 README 中改为「请前往上游获取」的指引。
- 其它使用者如需再分发，请自行确认已获得作者许可。

## 不属于本仓库的内容

- 不含任何 macOS 安装镜像、Apple 系统文件或 Apple 专有资源。
- 不含序列号生成工具（GenSMBIOS / macserial 等），`config.plist` 中的 SMBIOS 三码为随机生成的示例值，与任何真实 Mac 无关。

## 未收录的驱动（相比原机 ESP）

以下驱动在原 ESP 的 `config.plist` 中处于 `Enabled = false`，未被使用，本仓库已将其与对应配置项一并移除，仅在此记录：

`NootedRed.kext` 1.3.3（ChefKiss，ChefKiss Open Knowledge License v1）、`TurboAPUFix.kext` 1.1.0、`XiaoXinBLFix.kext` 2.2.0、`AMDPowerManagement.kext` 0.9.7（trulyspinach）、`UTBDefault.kext` 1.0、`ThinkBookVPC.kext` 1.3.0。
