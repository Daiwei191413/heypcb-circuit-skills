# HUB75 Passive-3 三路无源适配板 · PCB 布局

1. 三组面板锚点在 x=88.90、116.84、144.78 mm，y=54.61 mm。P1 位于 (107.95,43.18)。用底层图和顶层图一起追 P1.11 到第三个面板的扇出，标出回流路径。
2. OE 与 strobe 都跨多个插座。参考板 OE 有 26 段直线、无过孔；strobe 有 24 段、1 个过孔，两网走线均 0.254 mm。线段数量不等于时延。
3. 保留插头缺口、排线出线及 Pi 排针方向。画出每条线缆的返回地，按目标驱动与负载检查边沿。若需改变驱动方式，应从原理入口重新核算。

## 核对方法

以原板 KiCad 坐标为基准，单位为 mm。先查 [关键位号和网络](layout-data.md)，再结合顶、底两面核对。不镜像的铜图均从上方观察，底面装配请转换到装配视角。原板使用旧版填充策略，KiCad 10 绘图时作了兼容转换。精确核查铜皮应对照原文件及拟采用的制板输出。

[顶铜与丝印](top.svg) · [底铜与丝印](bottom.svg) · [作者 PCB](../source/passive3-rpi-hub75-adapter.kicad_pcb) · [完整焊盘、网络和铜区记录](evidence.json) · [作者工程](https://github.com/hzeller/rpi-rgb-led-matrix/tree/a8dd6854580b7e2b18d0f697cec94415dd8824cd/adapter/passive-3)
