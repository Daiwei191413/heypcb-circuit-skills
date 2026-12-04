# ADSBee 双 SAW 接收前端原型板 · 原理方案

1. 由 J1 输入顺次画 C3→X1→C4→U2→C5→X2→C8→J6。四个串联电容均为 39 pF，两个滤波器均标 SF2321D。X1/X2 的 2、5 脚分别是输入、输出。
2. U2 为 BGA2818，6 脚接输入，3 脚接输出，1 脚接 3.3 V，2/4/5 脚接地。J2.1 的 +5V 经 D1 到 U1 AZ1117-3.3 的输入；C2 给稳压输入去耦，C6/C7 在输出侧，C1 22 nF 接在 U2 电源网上。
3. 输入滤波器的损耗会出现在放大器之前。需要增益或噪声预算时，先取得目标频点下的滤波器损耗、放大器增益与噪声系数，再沿电路次序计算。
4. 交付逐级通路、供电测试点及板级插损/增益测试条件。扫描通带与带外响应，单独记录连接器和夹具贡献。

## 连接依据

使用 KiCad 10 从作者原理图导出 XML 网表。按「位号＋引脚号」比较有两个及以上不同引脚的网络，原理图与 PCB 均有 12 组，全部吻合。这个比较不验证实物性能或走线是否布通。

[作者原理图](../source/proto_ads_bee_rf_board.kicad_sch) · [可放大原理图](schematic.svg) · [逐网引脚集合](../source/schematic.xml) · [焊盘与走线数据](evidence.json) · [固定版本来源](https://github.com/PantsForBirds/adsbee/tree/84efc0e3a2b11d1383587e5d6fd01671a4f429fb/kicad/prototyping/proto_ads_bee_rf_board)
