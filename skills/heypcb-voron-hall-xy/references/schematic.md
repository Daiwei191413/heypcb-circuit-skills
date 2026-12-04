# Voron 双轴霍尔限位板 · 原理方案

1. 先记机械安装面、两个磁体的极向和主控输入上拉。由 J1.4 的 5 V 经 U4 产生 3.3 V。U1、U2 均为 SS49E，分别沿不同轴工作。
2. U1.2 进 LM393 的 U3.2，X 门限进 U3.3，U3.1 输出 X_SIG。U2.2 进 U3.5，Y 门限进 U3.6，U3.7 输出 Y_SIG。两路传感器接在比较器相反的输入端，极性和靠近磁体时的状态必须各自记录。
3. VR1/VR2 为 10 kΩ，滑臂与一端并接；门限节点分别还有 1 kΩ 串联、10 kΩ 到地、0.1 µF 到地。J1.1/2/3/4 分别是地、X、Y、5 V。两路指示灯通过 1 kΩ 接到输出。复用时单独核对 LM393 开集电极的上拉电压与主控门限。
4. 从两只微调器中点开始，分别测远离/接近磁体的传感器电压和比较器状态，记录极向、距离与重复触发偏差。交付两轴标定表。

## 连接依据

从作者旧版原图的符号缓存、引脚坐标、旋转或镜像、连线和网标重建连接。按「位号＋引脚号」比较有两个及以上不同引脚的网络，原理图与 PCB 均有 14 组，全部吻合。这个比较不验证实物性能或走线是否布通。

[作者原理图](../source/HallEffectXY-Endstop.sch) · [作者符号缓存](../source/HallEffectXY-Endstop-cache.lib) · [逐网引脚集合](../source/legacy-connectivity.xml) · [焊盘与走线数据](evidence.json) · [固定版本来源](https://github.com/VoronDesign/Voron-Hardware/tree/5e5fca5761380576a8bb77f7301cdee90afa0e6e/Hall_Effect_XY_Endstop/KiCad)
