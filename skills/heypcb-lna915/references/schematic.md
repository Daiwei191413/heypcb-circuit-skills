# 原理方案 · LNA915

先确定天线端、接收机端、工作频段和直流从哪个端口送入。设计以 P1B 为天线端、P1A 为 HackRF 端。复用到其他目标时，先画两种状态的信号路径，再选择器件。

| 条件 | 电路如何连接 |
| --- | --- |
| P1A 加 3.3 V，接收 | P1B → C5 → U4 SAW → C1 → U1 的 RF1 支路 → C8 → U3 LNA → C6 → U2 的 RF1 支路 → C2 → P1A。 |
| 供电撤掉，作者标为 TX | P1A → C2 → U2 的 RF2 支路 → C7 → U1 的 RF2 支路 → C1 → U4 SAW → C5 → P1B。 |

1. U1/U2 都是 GRF6011，VSEL 和 VDD 接同一 VCC。替换时从候选手册核实**完全失电**时哪条路低损耗；只满足通电控制真值表的器件不能直接继承本板行为。[开关原厂数据](https://www.guerrilla-rf.com/includes/prodFiles/6011/GRF6011DS.pdf)
2. U4 为 FAR-F5QA-915M00-M2AK-J，U3 为 BGB741L7ESD。把接收态的前置滤波器与 U1 插损计入整机噪声预算，同时检查阻塞信号经过滤波后给 LNA 留下的线性余量。换频段时重新选滤波器、核对匹配及偏置。发射态仍有 SAW，按候选整条通路核算允许功率。[LNA 手册](https://www.infineon.com/dgdl/Infineon-BGB741L7ESD-DataSheet-v03_01-EN.pdf?fileId=5546d46265f064ff016638972c994ed7)
3. P1A 经 39 nH 的 L1 取电。P1B 的 L2 默认 DNP；装上 L2 后，两个外部中心端具备直流通路。将 L2 的装配状态、外部有源天线和仪表能否承受该偏置写进端口表。C9、D4、R2 也标记为 DNP。
4. 交付目标端口表、上电与掉电路径、装配选项和待测项。若需板级指标，分别记录接收态增益/NF/带外抑制、掉电态插损及测量参考面。

原图与 PCB 中的 25 个位号、70 个逻辑引脚、17 组网络已交叉比对。[原理图](../source/LNA915.sch) · [逐网结果](../source/LNA915-netlist.xml)
