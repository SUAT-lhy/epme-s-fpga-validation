# ZCU102 板卡与部署说明

## 1. 验证板资源对应关系

| ZCU102 资源 | 验证中的作用 | 客户 SoC 中对应部分 |
|---|---|---|
| Cortex-A53 | 运行最小测试程序，配置任务并校验结果 | 系统处理器或控制核 |
| PS DDR | 保存命令、点云和结果缓冲区 | 共享内存 |
| AMD AXI DMA | DDR 与 AXI-Stream 之间的数据搬运 | 客户现有 DMA 或数据搬运单元 |
| FPGA 可编程逻辑 | 承载 EPME-S IP | 客户芯片中的硬件算子核 |
| ILA | 观察 APB 和 AXI-Stream 信号 | 芯片验证阶段的片上调试手段 |

![ZCU102 板级验证逻辑](../assets/epme_s_zcu102_validation_logic.png)

## 2. 板卡连接与启动设置

- 开发板供电并连接 JTAG USB。
- 连接 PS UART USB，串口参数为 115200 8N1。
- 启动模式拨到 JTAG。本次验证不从 QSPI32 启动。
- 通过 Vivado/Vitis 2025.2 下载 bitstream、初始化 PS 并运行 A53 standalone 测试程序。

## 3. 可编程文件

| 文件 | 用途 |
|---|---|
| `hardware/epme_zcu102.bit` | ZCU102 FPGA 可编程逻辑镜像 |
| `hardware/epme_zcu102.ltx` | 与 bitstream 匹配的 ILA 调试探针定义 |
| `hardware/epme_zcu102.xsa` | Vitis 平台所需的硬件描述 |

下载 bitstream 后仍需完成 PS 初始化、解除 PS-PL 隔离与复位，再启动 A53 测试程序。仅成功下载 bitstream 不代表上板测试已经通过。

## 4. 板级数据路径

1. A53 在 DDR 中准备命令、位姿、筛选条件和点云。
2. A53 通过 AXI-to-APB Bridge 配置 EPME-S CSR。
3. DMA 从 DDR 读取输入并送入 `S_AXIS_L1`。
4. EPME-S 完成坐标变换、筛选和统计。
5. `M_AXIS_RESULT` 输出结果，DMA 写回 DDR。
6. A53 收到完成通知后读取结果并与预期值比较。

## 5. 实测现场

![ZCU102 实测平台](../assets/zcu102_board_test.jpg)

![Vivado ILA 实测波形](../assets/zcu102_vivado_ila.png)

