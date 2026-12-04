# 原理方案 · GPS 驯服恒温晶振

先在目标设计上标出外部 PPS 电平、调谐电压范围、10 MHz 负载和期望的保持性能。用下表把参考、反馈和输出分别追到端点。[原理总图](schematic.svg) · [微控制器页](schematic-Microcontroller.svg) · [可编辑主图](../source/gpsdo.kicad_sch) · [逐脚网表](../source/schematic.xml)

| 功能 | 原板路径 | 复用动作 |
| --- | --- | --- |
| 秒参考 | J1.1 → PPS_5V → U2.4，U2.3 → PPS_3V3 → U6.10/PA0。U2 为 SN74LVC1T45，方向脚接 GND。 | 明确外部 GNSS 的 PPS 输出电平、极性及公共地。记录 PA0 的捕获边沿。 |
| 本地频率反馈 | OCXO 引脚 1 → U8.2，74HC161 的 Q0～Q3 接 J7.1～4，丝印分别为 5 MHz、2.5 MHz、1.25 MHz、625 kHz。Q3 另经 U1 从 5 V 域到 3.3 V 域，送 U6.29/PA8。 | 以 10 MHz 为标称输入核算 2、4、8、16 分频。分开记录 PA8 本地计数和 PA0 秒边沿。 |
| 调谐基准 | U3 REF5040 → R4 → U5 OPA197 跟随器 → R8 → U4.4/REF，TP3 可测；U6 的 PA5、PA7、PA15 分别送 DAC 时钟、数据、片选。 | 给出基准误差和调谐范围预算，核对所选 AD5541A 封装和逻辑电源。 |
| 调谐与读回 | U4.2/VOUT 接 U6.11/PA1，再经 R1（100 Ω）到 OCXO 引脚 3 与 TP1。TH1 的温度分压接 U6.13/PA3。 | DAC 的满量程随参考电压变化。PA1 在 R1 前直接读回，先检查最大 DAC 码下 PA1 允许电压和源阻抗，再设定限幅或分压。 |
| 10 MHz 同轴输出 | OCXO_Out 同接 U9.1、U9.2；U9.4 经 R18（33 Ω）到 J5 中心针，TP2 同网。 | SN74LVC1G125DBV 的 1 脚是低有效 OE，2 脚是 A。原接线在时钟高电平时让输出高阻。复用时独立设置 OE，按目标电平和负载核对驱动，然后在 J5 实测。 |

原图 USB-C 的 CC1、CC2 各经 22 kΩ 接 VCC_5V。若用 J3 从主机取电，须按目标电源角色重作 CC 端接和供电预算，并计入 OCXO 预热电流。接线一致性无法验证闭环稳定度。实际测量时分别记录预热时间、锁定后频偏、失去 PPS 后的漂移，以及测量所用的独立基准。[U9 原厂手册](https://www.ti.com/lit/ds/symlink/sn74lvc1g125.pdf) · [DAC 原厂资料](https://www.analog.com/en/products/ad5541a.html) · [作者 v3 改进清单](https://github.com/AndreasArendt/gpsdo/issues/1)
