# Voron 双轴霍尔限位板 · PCB 布局

1. U1 在 (124.589,106.831)，U2 在 (174.550,93.612)，分别位于长板两端。先固定磁体运动轨迹及封装敏感轴，再定板框。不要仅按两点直线距离指定触发距离。
2. VR1、VR2 与 J1 在背面，U3 在正面中部。前面铺 3V3，背面铺 GND；分别高亮两只传感器的 2 脚和两路门限，避开电机线束和高 di/dt 回路。
3. 交付磁体投影、板面朝向、插头及螺丝刀操作空间，比较 X/Y 到主控的返回路径。保留装机后的重复归零测试。

## 核对方法

以原板 KiCad 坐标为基准，单位为 mm。先查 [关键位号和网络](layout-data.md)，再结合顶、底两面核对。不镜像的铜图均从上方观察，底面装配请转换到装配视角。原板使用旧版填充策略，KiCad 10 绘图时作了兼容转换。精确核查铜皮应对照原文件及拟采用的制板输出。

[顶铜与丝印](top.svg) · [底铜与丝印](bottom.svg) · [作者 PCB](../source/HallEffectXY-Endstop.kicad_pcb) · [完整焊盘、网络和铜区记录](evidence.json) · [作者工程](https://github.com/VoronDesign/Voron-Hardware/tree/5e5fca5761380576a8bb77f7301cdee90afa0e6e/Hall_Effect_XY_Endstop/KiCad)
