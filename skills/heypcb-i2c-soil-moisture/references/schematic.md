# 原理方案 · 电容探针与 I²C 采样

1. 从电极向两端追线。ATtiny441 的 5 脚 EXCITATION 经 R4（330 Ω）激励 SENSOR_TRACK。板上该网还接 D1.2 和 D2.1，两只 BAT54 方向不同，其另外两个端子分别接 SENSE_LOW 与 MISO/SENSE_HIGH。两路网络分别接到 IC1.6、IC1.8；C4/C5 为 1 nF。迁移时应把激励、电极与双路采样一并画出。
2. 按原固件解释数值。getCapacitance 读取高、低两个 ADC 通道并返回 1023 − (高读数 − 低读数)。I²C 的 0x00 命令先送出上次结果，再更新测量。低频轮询时，先读一次以启动刷新，查询忙状态结束后再取数。用给定介质的标定点建立含水率映射，保留原始读数及环境条件。[作者固件](../source/main.c) · [作者协议与校准说明](../source/README.md)
3. 查排针复用。P2 的 1–4 脚分别为 GND、SDA、SCL、VCC；P1 编程排针的 1 脚兼作 MISO/SENSE_HIGH。改采样方式或外接编程器时，核对共用脚的驱动方式和负载。
4. 作者随仓库提交的旧 .net 缺少 D1/D2 等节点；例如 SENSOR_TRACK 在旧网表中只列 R4.1，而现有原图和 PCB 上还能找到两只检波二极管。复用这些节点时采用原图与 PCB 的实际端点，记录未逐网核完的部分。[原始原理图](../source/i2c-moist-sensor.sch) · [历史网表](../source/i2c-moist-sensor.net) · [原始 PCB](../source/i2c-moist-sensor.kicad_pcb)

交付激励/检测路径、读取时序、目标介质的校准办法。读数与百分含水率之间的关系需由对应样本测得。
