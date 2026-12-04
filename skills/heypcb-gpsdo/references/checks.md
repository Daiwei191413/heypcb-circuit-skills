# GPSDO v2 核对记录

归档提交 `1e73cfad28b2522ae9c11e0e3fb3c222eeca05ac`。主板顶层丝印 v2，作者发布记录有 v1.0、v2.0，v3 在公开改进清单中。包内收录一块实际 PCB 和两张层级原理图。[固定提交](https://github.com/AndreasArendt/gpsdo/tree/1e73cfad28b2522ae9c11e0e3fb3c222eeca05ac/hardware/gpsdo) · [版本讨论](https://github.com/AndreasArendt/gpsdo/issues/1) · [许可证](../source/LICENSE)

| KiCad 10.0.7 检查 | 本地结果 |
| --- | --- |
| 网络引脚集合 | 原理图和 PCB 都有 46 组含至少两个不同引脚的网络，46 组全部一致。88 个 PCB 封装，板框跨度 70 × 70 mm，四个铜层。 |
| 板级 DRC | 87 项违规，11 个错误、76 个警告。错误包括 7 项铜间距、4 项孔间距。另有 1 项 GNDA 未连接及 76 项原理图与 PCB 对应警告。 |
| ERC | 6 个错误、48 个警告。按报告回看电源未驱动、引脚类型和库差异。 |
| 原始库 | 原作者 sym-lib-table 指向其电脑上的 TI 库，固定提交未提供该文件。已用原图内嵌符号和板内焊盘抽取连线。编辑库符号时按实际料号重建映射，其余随附的作者局部库在 source/libs 下。74HC4040 的独立符号与 SOIC-16 封装从 [SnapMagic Search](https://www.snapeda.com/parts/74HC4040D,652/Nexperia/view-part/) 或 [作者固定版本的 Nexperia 库](https://github.com/AndreasArendt/gpsdo/tree/1e73cfad28b2522ae9c11e0e3fb3c222eeca05ac/hardware/libs/nexperia.pretty) 获取，PCB 和原理图保留作者工程内嵌数据。 |

作者仍在测试样机，纳秒级是项目目标。本次没有测量相位噪声、频率稳定度或保持性能。每次改版均需核实 U9 的 OE、PA1 电压范围、J3 的 CC 端接和 GNDA 连通。[DRC](drc.json) · [ERC](erc.json) · [引脚集合核对](evidence.json)
