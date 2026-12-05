# Lenovo Legion Y9000X 2022 (82TF / IAH7) Hackintosh

Lenovo Legion Y9000X 2022 的 OpenCore 黑苹果配置仓库、硬件驱动调优与实测验证记录。

> **重要声明**：仓库中 [`EFI/OC/config.plist`](EFI/OC/config.plist) 的 SMBIOS 三码及 MAC 均已使用**等长占位符**脱敏；复制到自己的电脑使用前，请务必用 **GenSMBIOS** 为 `MacBookPro16,1` 重新生成专属三码并填入。

---

## 基本信息

- **机器型号**：Lenovo Legion Y9000X 2022 (`82TF`, IAH7)
- **核心硬件**：Intel Core i5-12500H (Alder Lake-P) · 16 GB 内存 · NVIDIA RTX 3050 Ti Laptop GPU（独显直连） · Intel AX211 Wi-Fi/BT · Realtek ALC287 + 2× Cirrus CS35L41 (`17AA386E`) + Intel SST DMIC
- **系统版本**：macOS Sequoia `15.8.3` (`24H241`, Darwin `24.6.0`)
- **引导配置**：OpenCore `DBG-109-2026-10-10` · SMBIOS `MacBookPro16,1`（`UpdateSMBIOSMode = Custom`，兼容 Windows 双系统）
- **图形驱动**：NullMoth `3.2`（`/Library/Extensions/NVRM*.kext` + `AMFIPass 1.4.1`）直驱内屏

---

## 当前硬件与功能状态（2026-12-05 实测）

| 模块 | 状态 | 实现方案与实测说明 |
|---|---|---|
| **GPU 加速与功耗** | ✅ 基本完善 | NullMoth `3.2` + [`tools/nvrm610.conf`](tools/nvrm610.conf)（已移除致闪烁参数 `NVMTL_FBFETCH_WS=1`）+ [`tools/nvrm-powersource.c`](tools/nvrm-powersource.c) 幂等切换电池/交流电策略；支持 H.264/HEVC 硬件编解码。<br>**已知差异**：少数第三方应用弹窗/特殊图层（如部分透明浮窗或汽水音乐菜单）偶有轻度渲染瑕疵；无原生苹果 ProMotion VRR 自适应刷新率。 |
| **CPU 变频与多核** | ✅ 12核稳定 | `AppleXcpmCfgLock=True` + `ProvideCurrentCpuInfo=True` + `CpuTopologyRebuild 2.0.2` + `RestrictEvents 1.1.7`；“关于本机”正确识别 `i5-12500H`，XCPM 原生变频工作正常。<br>**固件局限**：该机型 BIOS 开启超线程（16 线程）会在早期内核引导冻结（内核 HT 强制补丁亦保持禁用），当前以 **12 核 12 线程** 稳定运行。 |
| **内建扬声器** | ✅ 可用 | ALC287（`layout-id=13`）+ CS35L41 I2C 双功放：[`EFI/OC/ACPI/SSDT-CSPK.aml`](EFI/OC/ACPI/SSDT-CSPK.aml) + `CirrusAudioFixup 1.2.0` (`1.8.6`) + `VoodooGPIO 1.4` + `AppleALC 1.9.12`。（含 `-cirrusnodsp`，见下方安全提示） |
| **内置数字麦克风** | ✅ 已修复 | `IntelSSTDMIC.kext` `1.0.4` + `-sstdmiclayout=4`（Alder Lake `8086:51c8` 2ch 48kHz，置入 `AppleALC` 之后），macOS 15.8 实测可正常拾音且不冲突外放。 |
| **Wi-Fi** | ✅ 可用 | `itlwm 2.3.0` + HeliPort。 |
| **蓝牙** | ✅ 可用 | AX211 (`8087:0033`, BlazarU 变体) 使用 `IntelBluetoothFirmware 2.5.3` + `IntelBTPatcher 2.5.3` + `BlueToolFixup 2.7.3` + `-btlfxallowanyaddr`，实测无 `bluetoothd` 崩溃。 |
| **触控板 / 键盘 / 亮度** | ✅ 可用 | `VoodooI2C 2.9.1`（`VoodooI2CHID` + `VoodooGPIO 1.4`）+ `VoodooPS2Controller 2.3.7` + `BrightnessKeys 1.0.4` + `nvrmacpibl=1`。 |
| **电池显示与 80% 限充** | ⚠️ 显示正常 | [`EFI/OC/ACPI/SSDT-BAT0.aml`](EFI/OC/ACPI/SSDT-BAT0.aml) v3.1（381B）+ `ECEnabler 1.0.4` + `SMCBatteryManager 1.3.9`，容量/健康度正常无“维修”误报。<br>**80% 充电上限**：macOS 原生固定 80% 上限仅限新款 Apple Silicon 白苹果；联想 ACPI 暴露 `VPC0 (VPC2004)`，如需开启 80% 养护模式，推荐在双系统 Windows 的 **联想电脑管家** 开启一次交由硬件 EC 记忆（或后续测试启用默认禁用的 `YogaSMC 1.5.3` / `ReYogaSMC`）。 |
| **三码与苹果服务基础** | ✅ 已验证 | 切换 `MacBookPro16,1` 后实测本机 NVMe 引导：`IOPlatformSerialNumber`、`MLB`、`Hardware UUID`、DataHub `system-id` 全部正常注入，`en0` 标记为 `IOBuiltin=Yes` 且原生 NVRAM 可写，推送与 IDS 后台服务正常。 |
| **开机速度优化** | ✅ 已提速 | `-nvrmnobootscreen`（跳过约 `4.98 s` 画面快照）+ `SetApfsTrimTimeout=0`（APFS 扫描由 `4.20 s` 降至 `0.000001 s`）+ `Misc.Debug.Target=3`；实测从内核启动到显卡亮屏（`boot hold RELEASED`）约 **`12.2–12.9 s`**。 |

---

## 版本更新与验证记录（Changelog）

| 日期 | 关键更新与验证结果 | 详细记录 / 提交 |
|---|---|---|
| **2026-12-05 (晚)** | **SMBIOS、显卡调优、开机提速、仓库同步与三码验证**<br>- SMBIOS 从 `iMacPro1,1` 迁至 `MacBookPro16,1`，本机 NVMe 实测三码注入、`en0` 内建、NVRAM 可写全部正常。<br>- 同步 NullMoth `3.2` 调优 [`tools/nvrm610.conf`](tools/nvrm610.conf)，移除致弹窗闪烁参数 `NVMTL_FBFETCH_WS=1`。<br>- 新增 `-nvrmnobootscreen` + `SetApfsTrimTimeout=0`，实测消除 `4.20 s` TRIM 扫描与 `4.98 s` 启动拷贝；更新并验证 `381B` [`EFI/OC/ACPI/SSDT-BAT0.aml`](EFI/OC/ACPI/SSDT-BAT0.aml)；仓库 `config.plist` 三码改为等长全零占位符。<br>- 更新 `README.md` 与 `CHANGES-2026-12-05.md`。 | [CHANGES-2026-12-05.md](CHANGES-2026-12-05.md)<br>commits: `44de51a` · `100412d` · `88953b7` · `a2a3b3c` |
| **2026-12-05 (午)** | **攻克内置数字麦克风 & 处理器正确识别**<br>- 新增 `IntelSSTDMIC.kext` v1.0.4 + `-sstdmiclayout=4` 修复 Intel SST DMIC 拾音。<br>- 音频 `layout-id` 统一为 `13`，移除 `-cirrusdbg`，启用 `RestrictEvents 1.1.7` 恢复 `i5-12500H` 型号显示，关闭 OC 落盘日志（`Target=3`）。 | [CHANGES-2026-12-05.md](CHANGES-2026-12-05.md)<br>commit `5af484f` |
| **2026-11-15** | **精简 `boot-args`**：移除 `-v` 与 `debug=0x100`，回归静默引导并验证开机分段耗时无回归。 | commit `bb76044` |
| **2026-11-11** | 升级 NullMoth 至 `2.9`，`nvrm-powersource` 持续幂等运行；完善 `.gitignore` 防止含真实三码的 ESP 备份误推。 | commits `f7db3af` · `df78eb2` |
| **2026-11-09 ~ 10** | `SSDT-BAT0` v3.1 引入固定电池序列号覆盖，触发 `powerd` 重评消除“建议维修”；`nvrm-powersource` 改写为 SET 前先 GET 的幂等策略，消除每 3 分钟切换导致的窗体撕裂/闪烁。 | commits `0642324` · `deccd17` |
| **2026-11-05 ~ 08** | 定位 AX211 (`8087:0033`) **BlazarU** 固件错配并升级至 `IntelBluetoothFirmware 2.5.3` 修复蓝牙崩溃循环；攻克 ALC287 + 双 CS35L41 (`17AA386E`) 无声问题，引入 `SSDT-CSPK` 复位脉冲 + `CirrusAudioFixup`。 | [CHANGES-2026-11-05.md](CHANGES-2026-11-05.md) |
| **2026-11-04** | 破案待机高温 84°C 根因（NVRM 上报 AC 状态触发 80W/P0 策略），编写 `tools/nvrm-powersource` 切电池策略降为 45W / ~61°C。 | [CHANGES-2026-11-04.md](CHANGES-2026-11-04.md) |
| **2026-11-03** | 初版调优：注入 dGPU `DynamicPowerManagement=1`、配置 HiDPI、`SSDT-BAT0` 修正电池读数。 | [CHANGES-2026-11-03.md](CHANGES-2026-11-03.md) |

---

## 目录说明

- [`EFI/`](EFI/) — OpenCore EFI（已脱敏）：
  - **已启用 ACPI**：`SSDT-SBUS.aml`、`SSDT-EC.aml`、`SSDT-GPI0.aml`、`SSDT-MCHC.aml`、`SSDT-PLUG-ALT.aml`、`SSDT-RTCAWAC.aml`、`SSDT-USBX.aml`、`SSDT-BAT0.aml`、`SSDT-CSPK.aml`
  - **已启用核心 Kext**：`Lilu 1.7.3`、`VirtualSMC 1.3.9`（含电池/光感/CPU/SuperIO）、`PC711Probe 1.8.1`、`PM981Block 1.0.0`、`CpuTscSync 1.1.2`、`NVMeFix 1.1.4`、`USBToolBox 1.2.0` + `UTBDefault 1.0`、`XHCI-unsupported 0.9.2`、`VoodooI2C 2.9.1` + `VoodooI2CHID 1.0`、`VoodooPS2Controller 2.3.7`、`AMFIPass 1.4.1`、`AppleALC 1.9.12`、`IntelSSTDMIC 1.0.4`、`BrightnessKeys 1.0.4`、`CpuTopologyRebuild 2.0.2`、`IntelBluetoothFirmware 2.5.3`、`IntelBTPatcher 2.5.3`、`BlueToolFixup 2.7.3`、`RestrictEvents 1.1.7`、`ECEnabler 1.0.4`、`itlwm 2.3.0`、`CirrusAudioFixup 1.2.0`
  - **默认禁用备用**：`YogaSMC 1.5.3`、`UTBMap 1.0`（2 端口旧映射，勿启用）、`WhateverGreen 1.7.2`、`WhateverXe 0.6.1`、`SSDT-USB-Reset.aml`、`SSDT-PNLF.aml`
- [`tools/`](tools/) — 显卡调优配置 [`nvrm610.conf`](tools/nvrm610.conf)、电源策略工具 [`nvrm-powersource.c`](tools/nvrm-powersource.c)、音频探针及源码（`hdaprobe.swift`/`amp.swift`）、ASL 编译器与表源文件
- [`SSDT-BAT0.dsl`](SSDT-BAT0.dsl) / [`SSDT-BAT0.aml`](SSDT-BAT0.aml) — 电池容量与序列号覆盖补丁源码及产物
- `CHANGES-*.md` — 各阶段排障取证与验证日志

---

## 自用前必看与重要警告

1. **必须先补全三码才能正常登录 iMessage / FaceTime**：
   仓库 [`EFI/OC/config.plist`](EFI/OC/config.plist) 中的以下字段已设为等长占位符，直接用它们无法通过三码注入校验（OpenCore 会回退 OEM 序列号）：
   - `PlatformInfo -> Generic -> SystemSerialNumber`：`000000000000`（12 位）
   - `PlatformInfo -> Generic -> MLB`：`00000000000000000`（17 位）
   - `PlatformInfo -> Generic -> SystemUUID`：`00000000-0000-0000-0000-000000000000`（36 位）
   - `PlatformInfo -> Generic -> ROM`：`001122334455`（建议填本机 `en0` 网卡 MAC）
2. **扬声器音量警告（`-cirrusnodsp`）**：
   当前配置禁用功放 DSP 保护，**外放请保持中小音量**，避免功放长时间过载爆音或损伤硬件。
3. **关键 Quirk 与启动参数勿随意改动**：
   - `Booter -> Quirks -> SetupVirtualMap = True` **必须开启**，否则本机无法引导。
   - `Kernel -> Quirks -> ProvideCurrentCpuInfo = True` 必须保持开启；不要添加 `agdpmod=pikera`，不要删除 `-cirrusnodsp` 或 `-sstdmiclayout=4`。
   - 引导异常时可在 OpenCore 选单选择 **`1401: Start once without NVIDIA driver`** 无显卡驱动应急进系统恢复备份。

---

相关上游与致谢：[Acidanthera OpenCorePkg](https://github.com/acidanthera/OpenCorePkg) · [NullMoth nvrm-driver](https://github.com/nullmoth/nvidia-macos-driver) · [IntelSSTDMIC](https://github.com/qqaoshi888/IntelSSTDMIC) · [CirrusAudioFixup](https://github.com/hoaug-tran/CirrusAudioFixup) · [AppleALC](https://github.com/acidanthera/AppleALC) · [IntelBluetoothFirmware](https://github.com/lshbluesky/IntelBluetoothFirmware) · [YogaSMC](https://github.com/zhen-zen/YogaSMC) / [ReYogaSMC](https://github.com/hoaug-tran/ReYogaSMC)
