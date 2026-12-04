# ADSBee BLB01 单级 LNA 原型板 · PCB 布局

1. J1、J2 锚点在 x=98.15 与 114.85 mm，y=33.5 mm。C4 与 C5 也在此线上，U1 锚点 y=33.75 mm。对照铜图核对 SMA 中心焊盘到串容的过渡。
2. RF_IN 和 RF_OUT 在板内各为 1 段 1.4 mm，无换层过孔。芯片侧的网络有 0.25/0.60 mm 两种宽度，含偏置支线。地铜区覆盖前后两面，正面另有 3V3 铜区。
3. 复用时在目标叠层上重算馈线与共面间隙，检查匝地过孔和地焊盘回流，记录 SMA 实际安装位置。量测附带校准参考面与夹具损耗。

## 核对方法

以原板 KiCad 坐标为基准，单位为 mm。先查 [关键位号和网络](layout-data.md)，再结合顶、底两面核对。不镜像的铜图均从上方观察，底面装配请转换到装配视角。

[顶铜与丝印](top.svg) · [底铜与丝印](bottom.svg) · [作者 PCB](../source/proto_lna_board.kicad_pcb) · [完整焊盘、网络和铜区记录](evidence.json) · [作者工程](https://github.com/PantsForBirds/adsbee/tree/84efc0e3a2b11d1383587e5d6fd01671a4f429fb/kicad/prototyping/proto_lna_board)
