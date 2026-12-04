# 原理方案 · 墨水屏桌面时钟

先确定屏幕具体料号、保留的 USB 焊位和传感器，再出 GPIO 分配表。作者固件通过 Wi-Fi 任务启动 SNTP；若目标要求断电走时，需另外设计后备时基。[主图](schematic.svg) · [可编辑主图](../source/canary.kicad_sch) · [固件校时实现](https://github.com/goat-hill/bitclock/blob/b8724d67491bfc6572bd560bab105ea6f20b4ee0/bitclock-fw/main/tasks/wifi.c)

| 子电路 | 原图连接及复用方法 |
| --- | --- |
| USB 及供电 | J4 为订单 BOM 中的接口，J3 在图中标为 DNP。两焊位共用 VBUS、D± 和一对 CC 网络，R8/R9 各 5.1 kΩ。VBUS 经 D9 到 +5V，再由 U1 TLV76733 输出 3.3 V。更换实装口时按封装核对正反插，避免把两个焊位当独立双口供电。[USB 子图](schematic-USB.svg) |
| USB 数据 | D+ 经 R10 到 U2/GPIO20，D− 经 R11 到 GPIO19，R10/R11 为 0 Ω。C26/C27 各 22 pF，原图标为 DNP。核对保护器件位置、实装支路和未装焊盘。 |
| 显示数据及偏压 | GPIO6/1/10 分别为 SPI 时钟、MOSI、屏片选，GPIO7/5/4 分别为 D/C、复位、忙。J1.2/GDR 驱动 Q1 栅极，J1.3/RESE 接源极和 R6（0.47 Ω），L1（10 µH）、Q1、D3～D5 与电容形成屏偏压网络，VGH/VGL 到 J1.21/.23。换屏先核脚序和允许偏压，再确认启动波形及刷新电流。[显示子图](schematic-Display-Port.svg) |
| 环境传感 | GPIO8/9 为 SDA/SCL，经 R4/R5 各 5.1 kΩ 上拉至 3.3 V，连接 U3 SGP41、U4 SCD40、U5 SHT40。TP4、TP5 分别是 SDA、SCL。核对供电、上下拉和总线电容，实装后按环境气流检查温湿度和气体读数。[传感子图](schematic-Sensors.svg) |
| 颗粒物传感扩展 | J2 给 BMV080 预留 SPI，和屏幕共用 SCK、MOSI，另用 GPIO11 片选、GPIO12/13 接中断。作者说明接口按早期资料设计，允许省略。订单 BOM 中列有 J2，不代表传感器已验证。 |

输出目标的装配清单应明确 J3/J4、J2 和 C26/C27 的取舍，电源预算需同时覆盖 Wi-Fi 发送和墨水屏刷新的峰值。[原生网表](../source/schematic.xml) · [作者订单 BOM](../source/bom.csv)
