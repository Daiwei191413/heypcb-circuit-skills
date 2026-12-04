# BusPeek 只读工程观察

2026-11-29 核对 @gokulprasanth 的公开板。发布页列出 33 个器件、39 个网络、板尺寸 42 × 32 mm、四层。以下按原理图器件值及 PCB 面板可核对的焊盘摘录，坐标四舍五入。不覆盖全部 39 个网络。[发布页](https://heypcb.ai/world/b/7b7a0540a188) · [工程](https://heypcb.ai/p/7b7a0540a188)

| 位号 | 器件 / 坐标 mm | 核对到的网络 |
| --- | --- | --- |
| R1 | 10 mΩ，(32.0, 15.5) | 1 VBUS_IN、2 VBUS |
| U1 | INA180A1，(28.5, 8.5) | 1 ISENSE、2 GND、3 VBUS_IN、4 VBUS、5 3V3 |
| U2 | STM32C011F4P6 | 7 PA0/ISENSE、8 PA1/VMON、9 PA2/POWER_GOOD、10 PA3/OVER_CURRENT、11 PA4/UNDER_VOLTAGE、12 PA5/FAULT |
| R2 | 100 kΩ，(18.0, 6.5) | 1 VBUS、2 VMON |
| R3 | 10 kΩ，(23.0, 5.5) | 1 VMON、2 GND |
| U3 | MCP1799 3V3，(14.0, 10.0) | 1 GND、2 3V3、3 VBUS_IN |
| J2 | 1054440001，(41.05, 16.0) | A4/A9/B4/B9 VBUS；A5 CC1、B5 CC2、A6 USB_DP、A7 USB_DN |
| J1 | TYPE-C-31-M-12 | 本次没有核实完整焊盘映射 |

编辑器列出的 7 项封装库差异涉及 5 个 1.5 mm 测试焊盘、一个 HRO USB-C 插座和一个 1×5 立式连接器。没有取得整板的复跑报告或 USB 协议实测。
