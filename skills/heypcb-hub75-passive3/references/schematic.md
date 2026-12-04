# HUB75 Passive-3 三路无源适配板 · 原理方案

1. 先取得面板输入缓冲器型号、门限、扫描比和最长排线。作者将原板用于至多 1:16 扫描，逻辑高电平直接来自 Pi。
2. P1.11 的 clock 直达三个 Panel 的 13 脚。P1.7 对应三个 14 脚的 strobe，P1.12 对应三个 15 脚的 OE。地址 A/B/C/D 共用，9…12 脚顺序一致；每个连接器的上下半屏 RGB 则各有一组。
3. 三个 Panel 的 4、8、16 脚均接地。图中没有 E 地址选择桥和电平缓冲。若目标要求 1:32 扫描或面板 VIH 高于目标 GPIO 可保证的 VOH，标出所需改版、重新选接口。
4. 交付 Pi→三个面板的逐脚表及电平预算。在目标线缆和面板组合下逐路点亮单色，最远端用示波器验证 clock、strobe、OE 时序。

## 连接依据

从作者旧版原图的符号缓存、引脚坐标、旋转或镜像、连线和网标重建连接。按「位号＋引脚号」比较有两个及以上不同引脚的网络，原理图与 PCB 均有 27 组，全部吻合。这个比较不验证实物性能或走线是否布通。

[作者原理图](../source/passive3-rpi-hub75-adapter.sch) · [作者符号缓存](../source/passive3-rpi-hub75-adapter-cache.lib) · [逐网引脚集合](../source/legacy-connectivity.xml) · [焊盘与走线数据](evidence.json) · [固定版本来源](https://github.com/hzeller/rpi-rgb-led-matrix/tree/a8dd6854580b7e2b18d0f697cec94415dd8824cd/adapter/passive-3)
