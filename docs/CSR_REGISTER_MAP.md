# FPGA 地址与 CSR 寄存器配置

## 1. ZCU102 板级地址

| 地址范围 | 模块 | 用途 |
|---|---|---|
| `0xA000_0000`—`0xA000_FFFF` | AMD AXI DMA | A53 配置 MM2S 和 S2MM simple mode 传输 |
| `0xA001_0000`—`0xA001_FFFF` | EPME-S CSR | AXI-to-APB Bridge 转换后的 32 bit APB4 寄存器窗口 |
| 低地址 2 GiB DDR | PS DDR | DMA 输入、输出与结果缓冲区 |

context 0 的寄存器窗口起始地址为 `0xA001_1000`。板级 DMA 连接 context 0；context 1 保留在 EPME-S 核心内部。

## 2. 全局 CSR

以下偏移相对于 EPME-S CSR 基地址 `0xA001_0000`。

| 寄存器 | 偏移 | 属性 | 板级值或作用 |
|---|---:|---|---|
| `ID` | `0x000` | RO | `0x45504D53`，标识 EPMS |
| `VERSION` | `0x004` | RO | `0x01000001`，IP 1.0.0，ABI 1 |
| `CAPS_LO` | `0x008` | RO | v1 opcode 支持位图，板级实测 `0x190043EF` |
| `CAPS_HI` | `0x00C` | RO | opcode `0x20`—`0x3F` 支持位图 |
| `CAPS_EXT` | `0x010` | RO | 扩展 opcode 支持位图 |
| `CFG0` | `0x018` | RO | 板级 `0x00010204`：LANES 4、NCTX 2、内部 DMA 关闭、FP32 |
| `CFG1` | `0x01C` | RO | 板级 `0x00010218` |
| `GLOBAL_CTRL` | `0x020` | RW | bit0 ENABLE，bit1 SOFT_RESET |
| `GLOBAL_STATUS` | `0x024` | RO | IDLE、ANY_ERROR、各 context BUSY |
| `MPAM_CFG` | `0x028` | RW | 产品集成预留；首板未使用 |
| `AXI_ATTR` | `0x02C` | RW | 产品集成预留；板级 DMA 位于 IP 外部 |
| `ERR_LOG_ADDR_LO/HI` | `0x030`/`0x034` | RO | 最近一次总线或 SMMU 错误地址 |
| `WDT_LIMIT` | `0x038` | RW | 内部看门狗周期，0 表示关闭 |

## 3. Context CSR

以下偏移相对于 context 基地址。context 0 的板级绝对地址为 `0xA001_1000 + offset`。

| 寄存器 | 偏移 | 属性 | 作用 |
|---|---:|---|---|
| `CTX_CTRL` | `+0x000` | RW | bit0 ENABLE，bit1 ABORT，bit2 PAUSE；首板启动时写 1 |
| `CTX_STATUS` | `+0x004` | RO | BUSY、QUEUE_EMPTY、ERROR、当前 opcode |
| `DOORBELL_LO/HI` | `+0x008`/`+0x00C` | RW | 内存命令模式预留；首板 Stream 模式不使用 |
| `Q_BASE_LO/HI` | `+0x010`/`+0x014` | RW | 队列模式预留 |
| `Q_SIZE` | `+0x018` | RW | 队列条目数 |
| `Q_HEAD` | `+0x01C` | RW | 软件生产者指针 |
| `Q_TAIL` | `+0x020` | RO | 硬件消费者指针 |
| `IRQ_ENABLE` | `+0x024` | RW | DONE、ERROR、QUEUE_EMPTY、WATERMARK 中断使能 |
| `IRQ_STATUS` | `+0x028` | W1C | 中断状态，写 1 清除 |
| `LAST_TAG` | `+0x02C` | RO | 最近完成任务的 tag |
| `ERR_CODE` | `+0x030` | RO | 最近错误码 |
| `PERF_CTRL` | `+0x040` | RW | 性能计数器使能和清零 |
| `PERF_CYCLES` | `+0x044` | RO | 忙周期数 |
| `PERF_PACKETS` | `+0x048` | RO | 完成包数 |
| `PERF_ELEMENTS` | `+0x04C` | RO | 处理元素数 |
| `PERF_STALL_IN` | `+0x050` | RO | 输入等待周期 |
| `PERF_STALL_OUT` | `+0x054` | RO | 输出反压周期 |
| `PERF_FILTERED` | `+0x058` | RO | 被筛除的点数 |
| `DIRECT_OP[]` | `+0x100`—`+0x1FC` | RW | L0 操作数写入区，共 64 个 32 bit word |
| `DIRECT_TRIG` | `+0x200` | RW | 写 opcode 触发 L0 运算 |
| `DIRECT_STATUS` | `+0x204` | RO | bit0 READY |
| `DIRECT_RESULT[]` | `+0x210`—`+0x2FC` | RO | L0 结果区，共 60 个 32 bit word |

## 4. 首板启动顺序

1. 读取 `ID`、`VERSION`、`CAPS_LO` 和 `CFG0`，确认硬件配置匹配。
2. 向 `GLOBAL_CTRL` 写 `1`，启用 EPME-S 全局控制。
3. 向 context 0 的 `CTX_CTRL` 写 `1`，启用任务上下文。
4. 配置 AXI DMA S2MM 接收地址与长度。
5. 配置 AXI DMA MM2S 输入地址与长度，启动传输。
6. 等待 DMA 与 EPME-S 完成，读取结果并清除中断状态。

L0 直调时，软件先写完 `DIRECT_OP[]`，最后写 `DIRECT_TRIG`。硬件完成后将 `DIRECT_STATUS.READY` 置 1，软件再读取 `DIRECT_RESULT[]`。

