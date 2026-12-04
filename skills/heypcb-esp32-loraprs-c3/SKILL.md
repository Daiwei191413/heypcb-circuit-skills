---
name: heypcb-esp32-loraprs-c3
description: 复用 RF-07 ESP32-C3 SuperMini、E22-400M30S 与 IP5306 的 18650 LoRa APRS 电池板。支持独立核对收发 GPIO、取电跳线、电池采样，或两层 SMA 馈线、开关电源与背面装配。
---

# RF-07 · ESP32-C3 LoRa APRS 电池板

使用 [原理方案](references/schematic.md) 确定电源状态、GPIO 与测量点，使用 [PCB 布局](references/pcb.md) 定位模块、射频线、电源回路和背面接口。输入只指定一个入口时，按该入口交付。询问可否打样时一并读取[原生检查记录](references/checks.md)。

板型标识为 C3 SuperMini＋E22＋背面单节电池座。站内为 29 个元件、38 个网络、约 101 × 30 mm，固定作者 PCB 均吻合。作者板文件未标数值硬件修订，保留此提交中的 C3 设计。要查 36/38 针 DevKit 及双射频模块选装，请按 RF-08 识别。[HeyPCB 原板](https://heypcb.ai/world/b/5a27ed90c9c3) · [固定版本工程](https://github.com/sh123/esp32_loraprs/tree/0207ddf845ea19355d3735635c50c0b72757e969/extras/schematics/esp32c3)
