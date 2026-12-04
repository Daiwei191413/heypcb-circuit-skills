# 原理方案 · Opera Cake

1. 从目标设备需要的**同时连接组合**开始设计。U1（MASWSS0129）将 A0/B0 直通或交叉到两颗四选一开关；U2、U3（SKY13322-375LF）各管一个次级端口组。A0 可单独访问八路。若两个公共端同时工作，两路必须各占一个次级组。
2. 先验证三组示例状态。A0–A2 加 B0–B3 可用；A0–B2 加 B0–A4 可用；A0–A2 加 B0–A4 同时占 A 组，不可实现。把目标需求映射成允许的组合表。若两组需独立访问同一组的不同端口，这种拓扑不能满足。[官方端口规则](https://hackrf.readthedocs.io/en/stable/opera_cake_hardware.html)
3. U4 是 PCA9557，原网表中的 /A0、/A1、/A2 接其地址引脚。沿 U1 的 RF 引脚及 C9/C10 找两组射频链路，沿 /U1CTRL 等信号找控制和测试点。记录主机配置一个端口时，另一端默认落到哪个分支。[官方配置示例](https://hackrf.readthedocs.io/en/latest/opera_cake_port_configuration.html)
4. 用作可切换滤波器夹具时，将滤波器跨接同编号的 A、B 支路，输出从 A0 经滤波器至 B0 的回路，并为每条被测通路列出直通参考。工作频带与插损、隔离、允许输入功率分别填报；作者对整板给出的推荐频带为 1 MHz–4 GHz。[作者硬件说明](https://greatscottgadgets.com/hackrf/operacake/)

作者导出的网表与原始 PCB 的 203 组引脚集合相同，其中含单引脚网络。[原理图](../source/operacake.sch) · [作者网表](../source/operacake.net)
