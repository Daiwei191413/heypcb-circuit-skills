---
name: heypcb-logicanalyzer-pico
description: 复用 LogicAnalyzer V2 四层 Pico 采样主板，独立核对 24 路板载 TXU0104 电平转换、三档 VREF 和触发级联，或按 DIN/DOUT 与参考电源检查 PCB 布局。
---

# LogicAnalyzer V2 采样主板

- [原理方案](references/schematic.md)用于探头接线、电压域、转换方向、触发和 Pico 输入针脚。交付端口针表、每组转换器两侧的电源和核对结果。
- [PCB 布局](references/pcb.md)用于复用 32 针探头座、六颗收发器阵列、双电源去耦和采集总线。交付摆位及实际走线证据，列出目标叠层下仍需核实的量。

本 Skill 采用作者 LogicAnalyzerV2。HeyPCB 对应条目 JITX Design 显示 30 个元件、55 个网络、约 56 × 65 mm，与该工程相符。[高版板卡](https://heypcb.ai/world/b/c3f48b78d2fb) · [作者 V2 工程](https://github.com/gusmanb/logicanalyzer/tree/4e88df784e4879c1f180456a72d71910dd15faf1/Electronics/LogicAnalyzer/LogicAnalyzerV2)
