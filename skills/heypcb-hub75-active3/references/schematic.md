# HUB75 Active-3 三路有源适配板 · 原理方案

1. 先确定面板扫描比、HUB75 的 E 线脚位、控制器电平和排线数量。把一条链的颜色、地址与扫描时序画全，再扩到三条。
2. U1、U3、U4 分别缓冲三路颜色、clock 和 OE。U2 使用三个输入接同一 strobe，输出成为三条独立网；面板的 13/14/15 脚依次为该链的 clock/strobe/OE。各 U 的 1、20 脚接 VCC，19 脚接地。作者指定 5 V HCT/AHCT 输入系列。
3. E 地址取自 P1.10，P3 的 RxD 也在 row_E。P6 为缓冲后的 E，P8 为地，P7 两脚通往三个面板的 4/8 脚。根据目标面板把 E 和地接到相应位置，先做断电连通检查。
4. 交付三列面板脚表、E 桥接方案及上电状态。R1 的一端接 OE，另一端是 P1.1 所在网，核实 Pi 上拉电源。接上真实排线后在各链远端验证时钟沿、输出使能和数据稳定时间。

## 连接依据

从作者旧版原图的符号缓存、引脚坐标、旋转或镜像、连线和网标重建连接。按「位号＋引脚号」比较有两个及以上不同引脚的网络，原理图与 PCB 均有 63 组，全部吻合。这个比较不验证实物性能或走线是否布通。

[作者原理图](../source/active3-rpi-hub75-adapter.sch) · [作者符号缓存](../source/active3-rpi-hub75-adapter-cache.lib) · [逐网引脚集合](../source/legacy-connectivity.xml) · [焊盘与走线数据](evidence.json) · [固定版本来源](https://github.com/hzeller/rpi-rgb-led-matrix/tree/a8dd6854580b7e2b18d0f697cec94415dd8824cd/adapter/active-3)
