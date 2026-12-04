---
name: heypcb-hub75-passive3
description: 复用 hzeller Passive-3 的树莓派到三组 HUB75 排针直连映射，核对无源控制电平、共享时序扇出和双层 PCB 布局。
---

# HUB75 Passive-3 三路无源适配板

按用户所选入口工作。只给板名时，从任务中的连接、供电、逻辑电平或摆位、布线、铜层等要求判定入口。同时要求两项时，先确定目标网名与管脚，再核对目标 PCB 上的焊盘和铜路径。

- [原理方案](references/schematic.md)用于核对器件、端口、工作状态与目标参数。交付引脚或网络对照、改版条件和需测量的量。
- [PCB 布局](references/pcb.md)用于复查摆位、铜层及关键网络。交付摆位约束、实际走线与待验证项，并标明证据所在层和位号。

参考板是 hzeller/rpi-rgb-led-matrix 的固定版本 `a8dd6854580b`。站内未显示可与该提交逐字节对照的版本号。引用数值时说明来自作者文件、目标板计算还是实测。[HeyPCB 板卡](https://heypcb.ai/world/b/347954b21da4) · [作者固定版本](https://github.com/hzeller/rpi-rgb-led-matrix/tree/a8dd6854580b7e2b18d0f697cec94415dd8824cd/adapter/passive-3)
