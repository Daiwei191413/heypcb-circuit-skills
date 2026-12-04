# ADSBee BLB01 单级 LNA 原型板 · 原理方案

1. 先明确复用频段、偏置电源、目标阻抗与测量参考面。J1→C4 100 pF→U1.2，U1.7→C5 12 pF→J2，两端均串隔直电容。U1 地焊盘 9 接地。
2. 沿输入侧追 +3V3→R1 6.8 kΩ→U1.1 所在节点，再经 L1 27 nH 到 U1.2；C2 12 pF 从该偏置节点接地。输出侧 +3V3→R2 0 Ω→L2 82 nH→U1.7，C3 100 pF 在 R2 与 L2 之间接地。C1 0.1 µF 跨 3.3 V 与地。
3. 两支路穿过的器件及直流压降不同。更换频率或供电时列出电感自谐振、容值与封装寄生、芯片工作点。上电前比较 J1/J2 中心针到电源的直流通路。
4. 交付偏置节点和端口表、静态电流，以及有明确参考面的 S11/S21/S22 待测表。读图无法给出实测增益、噪声系数或稳定范围。

## 连接依据

使用 KiCad 10 从作者原理图导出 XML 网表。按「位号＋引脚号」比较有两个及以上不同引脚的网络，原理图与 PCB 均有 8 组，全部吻合。这个比较不验证实物性能或走线是否布通。

[作者原理图](../source/proto_lna_board.kicad_sch) · [可放大原理图](schematic.svg) · [逐网引脚集合](../source/schematic.xml) · [焊盘与走线数据](evidence.json) · [固定版本来源](https://github.com/PantsForBirds/adsbee/tree/84efc0e3a2b11d1383587e5d6fd01671a4f429fb/kicad/prototyping/proto_lna_board)
