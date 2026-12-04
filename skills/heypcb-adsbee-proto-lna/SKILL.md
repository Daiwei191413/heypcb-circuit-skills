---
name: heypcb-adsbee-proto-lna
description: 复用 ADSBee 的 BLB01 单级射频放大器测试板、输入输出偏置支路和双 SMA 标测布局，核对 DC 隔离与端口过渡。
---

# ADSBee BLB01 单级 LNA 原型板

按用户所选入口工作。只给板名时，从任务中的连接、供电、逻辑电平或摆位、布线、铜层等要求判定入口。同时要求两项时，先确定目标网名与管脚，再核对目标 PCB 上的焊盘和铜路径。

- [原理方案](references/schematic.md)用于核对器件、端口、工作状态与目标参数。交付引脚或网络对照、改版条件和需测量的量。
- [PCB 布局](references/pcb.md)用于复查摆位、铜层及关键网络。交付摆位约束、实际走线与待验证项，并标明证据所在层和位号。

参考板是 PantsForBirds/adsbee 的固定版本 `84efc0e3a2b1`。站内未显示可与该提交逐字节对照的版本号。引用数值时说明来自作者文件、目标板计算还是实测。[HeyPCB 板卡](https://heypcb.ai/world/b/ac640b2cdc5a) · [作者固定版本](https://github.com/PantsForBirds/adsbee/tree/84efc0e3a2b11d1383587e5d6fd01671a4f429fb/kicad/prototyping/proto_lna_board)
