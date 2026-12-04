---
name: heypcb-i2c-soil-moisture
description: 按 Miceuz 的 ATtiny441 I²C 土壤水分传感器单板复用电容检测方案或四层探针布局，核对相对读数、刷新时序、内层感测电极和介质变化后的校准。
---

# ATtiny441 电容式土壤水分传感器

选择用户指定的入口。整板任务先确定原始读数的含义，再把电极几何、板材和目标介质一起纳入校准。

- [原理方案](references/schematic.md)处理激励、双路采样、ADC 读数、I²C 刷新和校准。调用示例为 `$heypcb-i2c-soil-moisture 原理方案`。
- [PCB 布局](references/pcb.md)处理电路区与探针区、内层感测铜和地铜边界。调用示例为 `$heypcb-i2c-soil-moisture PCB 布局`。

参考为 Miceuz 单板，提交 `c687328d2fdbe45b1b6c9d6b92627460e9f3167d`。上游另列生产拼板。站内按名称和尺寸对应到约 18 × 149 mm 的单板条目。[HeyPCB 单板](https://heypcb.ai/world/b/ff4374729715) · [上游固定版本](https://github.com/Miceuz/i2c-moisture-sensor/tree/c687328d2fdbe45b1b6c9d6b92627460e9f3167d)
