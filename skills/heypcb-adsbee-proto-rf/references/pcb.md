# ADSBee 双 SAW 接收前端原型板 · PCB 布局

1. J1/J6 中心沿板左右排列，其锚点为 (33,28)/(71,28)。两 SAW 的锚点 x 为 45.5875/59.5875 mm，中间为 U2。由输入到输出分段高亮，核对 X1、X2 的端口方向。
2. /IN 与 /OUT 各有三段 1.073 mm 铜线，0 过孔；滤波器到芯片之间的信号网使用 0.4 mm。两面有 GND 铜区，供电插针 J2 在背面，U1 与滤波器链分开摆放。
3. 保留两端 SMA 的实际几何与接地焊脚，分别检查每个 SAW 地脚及 BGA2818 多个地脚的回流。在目标板厚、介电常数、铜厚及阻焊条件下重算传输线。

## 核对方法

以原板 KiCad 坐标为基准，单位为 mm。先查 [关键位号和网络](layout-data.md)，再结合顶、底两面核对。不镜像的铜图均从上方观察，底面装配请转换到装配视角。

[顶铜与丝印](top.svg) · [底铜与丝印](bottom.svg) · [作者 PCB](../source/proto_ads_bee_rf_board.kicad_pcb) · [完整焊盘、网络和铜区记录](evidence.json) · [作者工程](https://github.com/PantsForBirds/adsbee/tree/84efc0e3a2b11d1383587e5d6fd01671a4f429fb/kicad/prototyping/proto_ads_bee_rf_board)
