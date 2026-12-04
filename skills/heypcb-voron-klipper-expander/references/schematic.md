# Voron STM32 Klipper 扩展板 · 原理方案

1. 分开画 J5 负载电源与 J1 USB VCC。J5.2 经 F1 到 Vin，J6 奇数脚共 Vin，偶数脚依次为四个 MOSFET 漏极。USB VCC 通过 U2 AP2127K-3.3 给 STM32F042 逻辑供电，两路共地。
2. U1.6…9 对应 PWM0…3，经 R7…R10 各 100 Ω 进栅极，R11…R14 各 10 kΩ 从 PWM 侧下拉，Q1…Q4 源极接地。复核启动态、目标电感负载的关断电流路径、保险丝与端子的共同额定条件。
3. J8/J9 接 T0/T1，各用 4.7 kΩ 上拉到 3.3 V、4.7 µF 对地，再到 U1.12/.11。I²C 的 SDA/SCL 分别是 J2.2/.3，以 4.7 kΩ 上拉。U3 的输入来自 Neopixel，输出通 J11.2；J11.1 另接 J10.1，单独核对灯条电源来源。
4. 交付每一路负载及其占空比、总电流预算、热敏电阻曲线、ADC 建立时间与上电默认状态。作者说明的每路 3 A 不能直接相加为同时连续电流。

## 连接依据

从作者旧版原图的符号缓存、引脚坐标、旋转或镜像、连线和网标重建连接。按「位号＋引脚号」比较有两个及以上不同引脚的网络，原理图与 PCB 均有 39 组，全部吻合。这个比较不验证实物性能或走线是否布通。

[作者原理图](../source/STM32_Klipper_Expander.sch) · [作者符号缓存](../source/STM32_Klipper_Expander-cache.lib) · [逐网引脚集合](../source/legacy-connectivity.xml) · [焊盘与走线数据](evidence.json) · [固定版本来源](https://github.com/VoronDesign/Voron-Hardware/tree/5e5fca5761380576a8bb77f7301cdee90afa0e6e/Klipper_Expander/KiCad)
