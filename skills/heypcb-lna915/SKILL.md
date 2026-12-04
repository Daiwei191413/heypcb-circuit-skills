---
name: heypcb-lna915
description: 按 HackRF LNA915 参考设计复用或核对 902–928 MHz 的 SAW 预选、同轴取电与掉电旁路；支持独立调用原理方案或四层射频 PCB 布局。
---

# LNA915 射频接收前端

用户指定“原理方案”或“PCB 布局”时，进入相应流程。整板任务先建立信号与供电路径，再用同一组位号核对布局。把目标频段或电压、接口、叠层和装配状态与参考版本逐项对应，输出本次任务要求的设计或复核结果。

- [原理方案](references/schematic.md)适用于参数选择、端口定义、元件连接和电路工作状态。示例调用：`$heypcb-lna915 原理方案`。
- [PCB 布局](references/pcb.md)适用于器件摆位、布线、层叠和回流。示例调用：`$heypcb-lna915 PCB 布局`。

参考板标识为 `621aed3ca16e`；本包工程证据取自上游提交 `6166455ade2685559d2472e8ec8e178f5279bd14`。电路与版图可在本包内复核，板级实测记录另行取证。[HeyPCB 条目](https://heypcb.ai/world/b/621aed3ca16e) · [上游固定版本](https://github.com/greatscottgadgets/hackrf/tree/6166455ade2685559d2472e8ec8e178f5279bd14/hardware/LNA915)

