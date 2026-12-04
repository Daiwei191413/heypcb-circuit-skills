# 原理方案 · ESP32 DevKit Tracker

先确定两项独立的装配选择：实际 ESP32 DevKit 的针数和脚位，以及 U2 E22-400M30S 或 U3 Ra-01。两种射频模块在此板共用信号线和 J1；每台设备只装一个。把目标 DevKit 的实际 GPIO、板上 U1 插座焊盘号、模块焊盘号分别记录。

| 网络 | U2 E22 | U3 Ra-01 | 主控侧 / 复核点 |
| --- | --- | --- | --- |
| 电源 | 9、10 接 VCC | 3 接 3v3 | J4 的 1/2/3 脚分别为 GND、3v3、VCC。确认所插 DevKit 的供电脚、电压和峰值电流。 |
| ANT | 21 | 1 | 两者通同一网，到 J1 中心针。 |
| SCK、MISO、MOSI、NSS | 18、16、17、19 | 12、13、14、15 | SCK/MISO/NSS 经 JP2/JP1/JP3，MOSI 直连 U1.37（符号名 GPIO23）。 |
| NRST | 15 | 4 | U1.11，符号名 GPIO27。 |
| 板上 BUSY 网 | 14 / BUSY | **5 / DIO0** | U1.12，符号名 GPIO14。 |
| 板上 DIO1 网 | 13 / DIO1 | **6 / DIO1** | U1.13，符号名 GPIO12。 |
| RXEN、TXEN | 6、7 | 无此控制脚 | U1.7/.8，E22 配置分别指定 GPIO32/33。 |

**Ra-01 的 IRQ 要单独核对。** 同提交的 Ra-01 固件配置把标注为 Ra-01 DIO0 的中断参数设为 GPIO12，而这份原图标注 U3.5/DIO0 经 BUSY 网到 GPIO14；GPIO12 对应 U3.6/DIO1。装 Ra-01 时从实际模块焊盘量到实装 DevKit 的 GPIO，再结合所用驱动的 IRQ 参数和中断事件确认配置。E22 的 BUSY、DIO1 映射单独按其固件文件核对。[Ra-01 固件配置](../source/variant-ra01.h) · [E22 固件配置](../source/variant-e22.h) · [Ra-01 原厂规格书](https://fccid.io/2ATPO-RA-01/User-Manual/15-Ra-01-UserMan-US-r3-4753533.pdf)

## 36/38 针适配与焊桥

以下为不依赖具体 DevKit 的 PCB 焊盘事实。用目标插板的针图选择设置，断电测量后再通电。三焊盘桥的 2 脚为公共端，同一桥连两侧会短接相邻引脚。

| 焊桥 | 接 1–2 | 接 2–3 |
| --- | --- | --- |
| JP1，MISO | U1.31 | U1.32 |
| JP2，SCK | U1.30 | U1.31 |
| JP3，NSS | U1.29 | U1.30 |

二焊盘桥 JP4、JP5、JP6 闭合后分别将 U1.14、U1.18、U1.32 接 GND；JP7、JP8 闭合后分别将 U1.1、U1.20 接 3v3。例如 JP1 若选 U1.32，同时闭合 JP6 会把 MISO 接地。先填地和电源，再填 SPI；保留实际连通测量记录。U2 供电旁的 C1/C2 分别为 100 nF/100 µF，Ra-01 的 C3 为 100 nF，检查替代模块时要重新核对其引脚和供电。

交付每只跳线的装配表、选装模块的接口表与 IRQ 验证结果。原图没有独立 GNSS 接收器，扩展传感器或定位模块时要单独设计电源与数据接口。[原理图 SVG](schematic.svg) · [原生原理图](../source/lora_tracker.kicad_sch) · [原生网表](../source/schematic.xml)
