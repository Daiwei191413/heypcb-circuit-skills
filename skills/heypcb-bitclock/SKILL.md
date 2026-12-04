---
name: heypcb-bitclock
description: 复用 IO-08 Bitclock rev3a 的 ESP32-S3 墨水屏桌面时钟、显示偏压与 I²C 环境传感器，或核对四层 PCB 的模块天线禁布、双 USB 焊位和显示排线布局。
---

# IO-08 · Bitclock rev3a 四层桌面时钟

指定原理图时读[原理方案](references/schematic.md)，按屏幕、电源、传感器与 USB 的实装选择输出接口表。指定 PCB 时读[PCB 布局](references/pcb.md)，定位两种 USB 焊位、天线禁布区、屏幕开关回路和传感器位置。需要打样评估时加读[检查记录](references/checks.md)。

作者将 rev3a 标为最新硬件，归档四张原理图和一块 PCB。该机通过 Wi-Fi/SNTP 获取时间，适用于带显示及环境采样的桌面终端。[HeyPCB 原板](https://heypcb.ai/world/b/c43260c5be2a) · [作者版本说明](https://github.com/goat-hill/bitclock/tree/b8724d67491bfc6572bd560bab105ea6f20b4ee0/bitclock-pcb)
