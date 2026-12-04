# 原理方案 · C3 电池板

## 无线模块与固件引脚

U1 是 SuperMini 模块，U2 是 E22-400M30S。U1 焊盘号、ESP32 GPIO 号及 E22 焊盘号是三个不同的编号体系。画原理图时按下表填引脚，并与目标板固件配置逐项对照。

| 网络 | U1 焊盘 / GPIO | U2 焊盘 |
| --- | --- | --- |
| SCK、MISO、MOSI、NSS | 5 / IO4、9 / IO5、10 / IO6、11 / IO7 | 18、16、17、19 |
| NRST、BUSY、DIO1 | 12 / IO8、14 / IO10、4 / IO3 | 15、14、13 |
| TXEN、RXEN | 15 / IO20、16 / IO21 | 7、6 |
| ANT | J1 中心针 | 21 |

+5V 同时接 U1.8、U2.9/.10。模块逻辑电平需按两块模块手册核对。作者 C3 配置选择 SX1268，显式指定 NSS、RST、BUSY、DIO1、RXEN、TXEN 及电池 ADC GPIO0。[固件配置](../source/variant.h) · [E22 原厂规格书](https://www.ebyte.com/Uploadfiles/Files/2024-12-31/202412311627396369.pdf)

## 分开追充电、升压和电压采样

| 回路 | 原板连接 | 复用时核对 |
| --- | --- | --- |
| 外部 USB 输入 | 背面 J2 的 VBUS 为 +5V_VIN，接 JP1.3。JP1.2 接 IP5306 U3.1/VIN，JP1.1 接板内 +5V。JP1 标为三焊盘常开。 | 选择 J2 供电时需要检查 2–3 的装配连通；选择 1–2 会把 VIN 接到板内 +5V。明确模块 USB、J2、电池同时存在时各电源的来源及反灌路径。 |
| 电池与升压 | BT1 正极经 SW2 到 BS+，负极接地。BS+ 经 L1（1 µH）到 U3.7/SW，经 R5（0.5 Ω）到 U3.6/BAT。U3.8/VOUT 接 +5V。 | 用目标电芯、实装器件与完整 IP5306 型号核对充电、保护条件和负载瞬态。J2 当前 CC1/CC2、D+/D− 均为未连接。若以 C-to-C 取电，应补齐受电端 CC 设计并实测正反插。[USB-IF Type-C 规范](https://www.usb.org/sites/default/files/USB%20Type-C%20Spec%20R2.0%20-%20August%202019.pdf) |
| 电池采样 | BS+→R1→BS→R2→GND，中点 BS 接 U1.1/GPIO0。 | 原图 R1/R2 的值均为“R”。仅可推导 VBS = VBS+ × R2/(R1+R2)。先由满充电压、ADC 输入范围和源阻抗确定两阻值，再校准；作者的固件校准常数不能替代分压比。 |
| 按键与指示 | U3.5/KEY 经 R4（10 kΩ）和 SW1 接地。D1/D2 与 D3/D4 分别反向成对，连接 U3 的 LED1、LED2、LED3。 | 单独列出按键状态及灯序，按实际电源状态测试。 |

交付目标板的引脚对照、JP1 装配选择和电池采样计算。把可从原图读出的参数与等待确定的 R1/R2、目标峰值电流分开填写。[可放大原理图](schematic.svg) · [原生原理图](../source/esp32_loraprs_c3.kicad_sch) · [导出网表](../source/schematic.xml) · [原生检查](checks.md)
