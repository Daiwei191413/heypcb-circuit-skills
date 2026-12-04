# HUB75 Active-3 三路有源适配板 · PCB 布局

1. U1→U4 在 y=54.356 mm 依次排开，相邻芯片间距 17.78 mm。C1…C4 在各自芯片附近，三个 Panel 连接器同在 y=67.056 mm。高亮每颗芯片的 20、10 脚，检查去耦环路和接地过孔。
2. 从 Panel-1.13 与 Panel-3.13 反查，两条时钟分别回到 U1.17 和 U4.17；strobe 的三个输出都出自 U2。区分独立缓冲网与 row_A…D 的共享扇出，按最远端负载和线缆核验。
3. 固定面板接插件及 E 跳线的可达空间，再摆缓冲器。输出逐链时钟路径、共享地址分支和电源输入路径。双面 GND 铜区要结合排针过孔周围的连续性复查。

## 核对方法

以原板 KiCad 坐标为基准，单位为 mm。先查 [关键位号和网络](layout-data.md)，再结合顶、底两面核对。不镜像的铜图均从上方观察，底面装配请转换到装配视角。原板使用旧版填充策略，KiCad 10 绘图时作了兼容转换。精确核查铜皮应对照原文件及拟采用的制板输出。

[顶铜与丝印](top.svg) · [底铜与丝印](bottom.svg) · [作者 PCB](../source/active3-rpi-hub75-adapter.kicad_pcb) · [完整焊盘、网络和铜区记录](evidence.json) · [作者工程](https://github.com/hzeller/rpi-rgb-led-matrix/tree/a8dd6854580b7e2b18d0f697cec94415dd8824cd/adapter/active-3)
