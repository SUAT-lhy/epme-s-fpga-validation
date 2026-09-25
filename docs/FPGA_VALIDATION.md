# FPGA 验证结果

## 1. 验证环境

| 项目 | 配置 |
|---|---|
| 开发板 | AMD Xilinx ZCU102 |
| FPGA | XCZU9EG-FFVB1156-2-E |
| Vivado | 2025.2 |
| Vitis | 2025.2 |
| Verilator | 5.052 |
| PL 时钟 | 124,987,511 Hz，名义 125 MHz |
| EPME 点并行度 | 4 路 |
| 任务上下文 | 2 个，首板连接 context 0 |
| 点格式 | PointXYZI，16 B/点 |
| AXI-Stream | 128 bit |
| AXI DMA | Simple mode，MM2S 与 S2MM 开启 |
| UART | 115200 8N1，PS UART0 |
| ILA | 1024 samples，7 probes |

## 2. 验证结果汇总

| 证据层 | 结果 | 直接证明 |
|---|---:|---|
| ZCU102 实板 | 10 / 10 PASS | JTAG 启动、CSR、L0、MASK FILTER、REDUCE、DMA 与 TLAST 闭环 |
| 实板 ILA | 2 次触发采集 | APB 寄存器写入和 AXI-Stream 输入输出真实握手 |
| Vivado 实现 | 125 MHz PASS | setup WNS +0.261 ns、TNS 0、hold WHS +0.010 ns、路由错误 0 |
| RTL 行为仿真 | 57 / 57 PASS | 数值、握手、反压、批次与顶层数据通路 |
| RTL lint | 45 / 45 PASS | 可编译顶层和模块静态检查 |
| C 与 Python ABI 对拍 | 431 / 431 一致 | 软件与参考模型对命令包和错误码理解一致 |

![验证证据汇总](../assets/verification_summary.png)

## 3. ZCU102 实板冒烟项目

| 测试 | 结果 |
|---|---:|
| DMA simple mode 初始化，SG 关闭 | PASS |
| HAL 启用 GLOBAL_CTRL 与 context 0 | PASS |
| 读取 ID、CAPS、LANES 4、NCTX 2 | PASS |
| L0 四元数共轭 QCONJ | PASS |
| v1 硬件拒绝未实现 opcode | PASS |
| 5 点 MASK FILTER，mask `0x15` | PASS |
| MASK 统计、长度和 TLAST | PASS |
| 2 点 REDUCE 计数 | PASS |
| REDUCE min/max/centroid 数值 | PASS |
| DMA 缓存 flush/invalidate 与结果可见性 | PASS |

UART 最终输出：

```text
EPME-S M5 smoke: PASS (0 failures)
```

## 4. Vivado 时序与资源

| 指标 | 结果 |
|---|---:|
| 125 MHz setup | WNS +0.261 ns，TNS 0 |
| 125 MHz hold | WHS +0.010 ns，THS 0 |
| 最差 bus skew | 0.716 ns |
| 可路由网络 | 367,034，routing errors 0 |
| CLB LUT | 240,158 / 274,080，87.62% |
| CLB registers | 156,177 / 548,160，28.49% |
| DSP | 746 / 2,520，29.60% |
| BRAM tiles | 15.5 / 912，1.70% |

200 MHz 版本的 WNS 为 -1.533 ns，没有作为首板放行条件。当前首板按 125 MHz 使用。

## 5. 版本追溯

- 对应源代码提交：`2f201612959c6d426203cd6cd6b495fbd862ee98`
- Vivado 生成文件：`hardware/epme_zcu102.bit`
- ILA 调试探针：`hardware/epme_zcu102.ltx`
- Vitis 硬件平台：`hardware/epme_zcu102.xsa`
- 原始实现指标：`hardware/implementation_metrics.txt`

