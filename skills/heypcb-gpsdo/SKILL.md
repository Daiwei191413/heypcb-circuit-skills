---
name: heypcb-gpsdo
description: 按 AndreasArendt GPSDO v2 复用外部 GNSS 1PPS、10 MHz OCXO、STM32 捕获和 DAC 调谐，或分析四层时钟板的分地、同轴输出与回流。
---

# GPSDO v2 · 四层频率基准板

按用户指定的入口工作。做原理图时读[原理方案](references/schematic.md)，给出参考输入、测频反馈、调谐和输出各条链路。做布局时读[PCB 布局](references/pcb.md)，在真实铜层上定位分区、回流及端口。两项都要求时沿用相同位号。若要改板或评估打样，先查看 U9 使能及 GNDA 未连接项的[核对记录](references/checks.md)。

选用作者主分支固定提交，板正面丝印 `v2`。该板从外部接收 PPS。站内 70 × 70 mm、88 个封装，对应原生工程。按位号追踪时注意板上三处图案使用同一非电气位号。[HeyPCB 原板](https://heypcb.ai/world/b/c5d3a43955c8) · [作者硬件](https://github.com/AndreasArendt/gpsdo/tree/1e73cfad28b2522ae9c11e0e3fb3c222eeca05ac/hardware/gpsdo)
