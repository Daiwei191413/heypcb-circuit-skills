---
name: heypcb-esp32-loraprs-tracker
description: 复用 RF-08 LoRa Tracker 标准窄排距 ESP32 DevKit 载板，核对 E22-400M30S 或 Ra-01 二选一装配、36/38 针焊桥、IRQ 到 GPIO 映射，以及共享 SMA 馈线的两层 PCB 布局。
---

# RF-08 · LoRa Tracker 标准载板

[原理方案](references/schematic.md)用于选模块、映射 SPI/中断、配置跳线和检查电源域。[PCB 布局](references/pcb.md)用于检查排距、二选一封装、SMA 共用铜线和布局约束。涉及打样时再读取[原生检查记录](references/checks.md)。

站内直接指向作者的 `esp32dev/lora_tracker.kicad_pcb`，约 40 × 95 mm、18 个封装、43 个网络。作者称其为 22 mm 窄版；以封装实际中心距为装配依据。另有 `_wide` 排距变体，本包只保留所选标准板。该提交未标明可排序的硬件修订号。C3 电池板另属 RF-07。[HeyPCB 原板](https://heypcb.ai/world/b/efca9e0c7188) · [固定版本工程](https://github.com/sh123/esp32_loraprs/tree/0207ddf845ea19355d3735635c50c0b72757e969/extras/schematics/esp32dev)
