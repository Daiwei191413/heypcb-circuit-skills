# Voron STM32 Klipper 扩展板 · PCB 布局

1. Q1…Q4 横排，x 从 142.676 到 112.196 mm，间距 10.16 mm。F1 靠近 J5、J6。每个 Mosfet 输出网包含 2.0 和 0.25 mm 线段，细段需区分是否只去指示灯。沿实际负载回路逐段标出承流铜、过孔、端子与地返回。
2. 背面存在 Vin 铜区。T0/T1 的 J8/J9、R16/R17、C5/C6 在另一端；USB D+/D− 各是 7 段、0 过孔、0.2 mm。保留模拟地路径与 USB 参考面，结合叠层核算阻抗。
3. 交付电流路径图、保险丝位置、热敏滤波布局和连接器朝向。满载组合、驱动关断瞬态及温升须用目标器件、铜厚和散热条件验证。

## 核对方法

以原板 KiCad 坐标为基准，单位为 mm。先查 [关键位号和网络](layout-data.md)，再结合顶、底两面核对。不镜像的铜图均从上方观察，底面装配请转换到装配视角。原板使用旧版填充策略，KiCad 10 绘图时作了兼容转换。精确核查铜皮应对照原文件及拟采用的制板输出。

[顶铜与丝印](top.svg) · [底铜与丝印](bottom.svg) · [作者 PCB](../source/STM32_Klipper_Expander.kicad_pcb) · [完整焊盘、网络和铜区记录](evidence.json) · [作者工程](https://github.com/VoronDesign/Voron-Hardware/tree/5e5fca5761380576a8bb77f7301cdee90afa0e6e/Klipper_Expander/KiCad)
