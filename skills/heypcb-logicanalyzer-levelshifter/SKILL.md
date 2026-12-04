---
name: heypcb-logicanalyzer-levelshifter
description: 复用 gusmanb LogicAnalyzer 的 24 路 TXU0104 采样转接板，分别处理参考电压与直通触发的原理方案、双面正背配对及多通道路由的 PCB 布局。
---

# LogicAnalyzer 24 路电平转换板

用户指定“原理方案”或“PCB 布局”时，进入相应流程。整板任务先建立信号与供电路径，再用同一组位号核对布局。把目标频段或电压、接口、叠层和装配状态与参考版本逐项对应，输出本次任务要求的设计或复核结果。

- [原理方案](references/schematic.md)适用于参数选择、端口定义、元件连接和电路工作状态。示例调用：`$heypcb-logicanalyzer-levelshifter 原理方案`。
- [PCB 布局](references/pcb.md)适用于器件摆位、布线、层叠和回流。示例调用：`$heypcb-logicanalyzer-levelshifter PCB 布局`。

参考板标识为 `4956d577ccfc`；本包工程证据取自上游提交 `4e88df784e4879c1f180456a72d71910dd15faf1`。电路与版图可在本包内复核，板级实测记录另行取证。[HeyPCB 条目](https://heypcb.ai/world/b/4956d577ccfc) · [上游固定版本](https://github.com/gusmanb/logicanalyzer/tree/4e88df784e4879c1f180456a72d71910dd15faf1/Electronics/LogicAnalyzer/LevelShifter)

