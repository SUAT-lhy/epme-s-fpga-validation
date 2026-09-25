# EPME-S 算子固化 IP 与 ZCU102 FPGA 验证

本仓库保存 EPME-S v1 算子固化 IP 的项目介绍、接口与 CSR 配置、ZCU102 FPGA 验证结果及首板可编程文件。仓库面向项目合作、板级复现和客户 SoC 接入评估，不包含 RTL 源代码。

当前仓库为私有工程交付包，请勿公开转发。

## EPME-S 是什么

EPME-S 是面向机器人和具身智能处理器的点云与位姿运算硬件 IP。它位于系统处理器、共享内存和后续感知、定位或控制模块之间：

- 软件通过 APB4 控制与状态寄存器配置任务。
- 系统现有 DMA 通过 128 bit AXI-Stream 送入命令、位姿、筛选参数和点云。
- EPME-S 在一次点云遍历中完成坐标变换、筛选和统计。
- 结果保持点的原始顺序，并输出筛选位图、包围盒、质心和计数。
- 核心默认不包含 AXI-MM 主口或自带 DMA，便于接入客户已有的数据通路。

![EPME-S IP 逻辑架构](assets/epme_s_ip_logic.png)

## ZCU102 验证系统

ZCU102 上的 Cortex-A53 运行最小测试程序；板载 DDR 保存输入和结果；AMD AXI DMA 在 DDR 与 EPME-S 流接口之间搬运数据；FPGA 可编程逻辑承载 EPME-S 实例。

![ZCU102 FPGA 验证系统](assets/epme_s_zcu102_validation_logic.png)

## 当前验证结论

| 验证层 | 结果 |
|---|---:|
| ZCU102 实板冒烟测试 | 10 / 10 PASS |
| 实板 ILA | 2 次触发采集完成 |
| Vivado 125 MHz 实现 | PASS，setup WNS +0.261 ns，TNS 0 |
| RTL 行为仿真 | 57 / 57 PASS |
| RTL lint | 45 / 45 PASS |
| C 与 Python ABI 对拍 | 431 / 431 一致 |

本次结果证明软件可以配置真实 FPGA 硬件、发起 DMA、完成 EPME-S 运算并校验写回结果。客户 SoC 上的性能、功耗和系统级收益仍需结合客户真实数据流评估。

## 主要文件

- [项目与接口说明](docs/PROJECT_OVERVIEW.md)
- [CSR 地址与寄存器配置](docs/CSR_REGISTER_MAP.md)
- [FPGA 验证结果](docs/FPGA_VALIDATION.md)
- [ZCU102 板卡与部署说明](docs/ZCU102_BOARD.md)
- [完整上板测试报告](docs/EPME-S_ZCU102_上板测试报告_20260925.docx)
- [最终 bitstream](hardware/epme_zcu102.bit)
- [硬件文件说明与校验值](hardware/README.md)

## 版本信息

- FPGA：AMD Xilinx ZCU102，XCZU9EG-FFVB1156-2-E
- 工具：Vivado 2025.2，Vitis 2025.2，Verilator 5.052
- 可编程逻辑时钟：124,987,511 Hz，按名义 125 MHz 管理
- EPME-S 配置：FP32、4 路点流水、2 个任务上下文、128 bit AXI-Stream
- 对应源代码提交：`2f201612959c6d426203cd6cd6b495fbd862ee98`
- 板级验证日期：2026-09-24

