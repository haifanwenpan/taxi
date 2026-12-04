# Taxi DMA RTL 零基础系统学习与精读指南

> [!NOTE]
> 本文档专为**具备数字逻辑/SystemVerilog 基础、但缺乏 DMA（Direct Memory Access，直接内存访问）与总线突发传输背景**的工程师编写，围绕 `/home/chenye/learning/taxi/src/dma` 下的开源高性能 DMA RTL 设计展开。文档包含**零基础 DMA 背景全景速成**、**全部 23 个 RTL 文件的分类索引与核心源码精读**、**5 处真实源码隐患排雷**，以及在本地环境中**实测跑通的全部 12 组 Cocotb + Verilator 仿真与 GTKWave 波形观测手册**。

---

## 目录与五阶段学习路线图

`src/dma/rtl/` 共有 **23 个 SystemVerilog 文件**（总计 **11,398 行**代码），它们并非单一的 DMA IP，而是一套**工程级分层 DMA 架构库**——既包含传统的“AXI ↔ AXI-Stream / AXI4”直通式搬运核，更提供了一套支撑 100G 网卡（如 Corundum）的高并发**分段式片上 RAM（Segmented PSDPRAM）DMA 子系统**。推荐按以下五阶段循序渐进学习：

1. **阶段一：DMA 核心背景知识 + 通用接口与分段 RAM 底座**
   - 先吃透第一章的方向命名陷阱、描述符闭环、4KB/RCB 边界拆分以及为什么采用 `2×` 位宽分段式片上缓存。
   - 精读：[taxi_dma_desc_if.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_desc_if.sv) → [taxi_dma_ram_if.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_if.sv) → [taxi_dma_psdpram.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram.sv) / [taxi_dma_psdpram_async.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram_async.sv)
2. **阶段二：经典直通式 AXI4 DMA 与 Central DMA（无片上大缓存）**
   - 掌握 4KB 边界拆分、非对齐字节移位窗口、`bubble_cycle` 预热、写短包零掩码补拍与超长包丢弃尾拍。
   - 精读：[taxi_axi_dma_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_rd.sv) → [taxi_axi_dma_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_wr.sv) → [taxi_axi_dma.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma.sv) → [taxi_axi_cdma.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_cdma.sv)
3. **阶段三：分段式客户端（Client）与多口互连织网（Mux / Demux）**
   - 理解“主机侧 DMA 引擎 ↔ 分段片上 RAM ↔ 业务侧 AXI-Stream 客户端”三段解耦，以及 `tag`/`sel` 高位编码路由。
   - 精读：[taxi_dma_client_axis_source.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_client_axis_source.sv) / [taxi_dma_client_axis_sink.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_client_axis_sink.sv) → [taxi_dma_desc_mux.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_desc_mux.sv) → [taxi_dma_ram_demux_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_demux_rd.sv) / [taxi_dma_ram_demux_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_demux_wr.sv) → [taxi_dma_if_mux.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_mux.sv)
4. **阶段四：分段式 AXI4 DMA 主机引擎（支持乱序 ID 与零 RMW 任意偏移）**
   - 攻克单周期任意偏移跨段回绕写入（`ram_mask_0/1`）、`OP_TBL` 环形操作表与乱序完成/顺序提交。
   - 精读：[taxi_dma_if_axi_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_rd.sv) → [taxi_dma_if_axi_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_wr.sv) → [taxi_dma_if_axi.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi.sv)
5. **阶段五：Xilinx UltraScale(+) PCIe 高性能 DMA 引擎**
   - 攻克 PCIe Tag 池双级映射、Completion 乱序尾地址减法寻址、双 LUTRAM 翻转位消除单写口冲突、RQ 级联复用与硬件流控。
   - 精读：[taxi_dma_if_pcie_us_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_rd.sv) → [taxi_dma_if_pcie_us_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_wr.sv) → [taxi_dma_if_pcie_us.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us.sv)

---

### `src/dma/rtl` 全量 23 个文件分类索引表

| 所属层次 | 文件名（可点击） | 行数 | 接口体系 | 核心职责 | 是否有配套 TB |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **通用接口** | [taxi_dma_desc_if.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_desc_if.sv) | 116 | `taxi_dma_desc_if` | DMA 搬运描述符请求（`req_*`）与完成状态（`sts_*`）标准接口 | 被全库 TB 共用 |
| **通用接口** | [taxi_dma_ram_if.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_if.sv) | 80 | `taxi_dma_ram_if` | 多段并行伪双口 RAM 读写接口（含 `sel` 路由与 `wr_done` 落盘脉冲） | 被分段 DMA TB 共用 |
| **分段存储** | [taxi_dma_psdpram.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram.sv) | 118 | `taxi_dma_ram_if` | 同步分段式伪双口 RAM（支持单段字节写与可配读流水线） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_psdpram/test_taxi_dma_psdpram.py) |
| **分段存储** | [taxi_dma_psdpram_async.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram_async.sv) | 119 | `taxi_dma_ram_if` | 异步双时钟分段式伪双口 RAM（*含 L110 源码 Bug，见 2.4 排雷*） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_psdpram_async/test_taxi_dma_psdpram_async.py) |
| **直通 AXI DMA** | [taxi_axi_dma.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma.sv) | 128 | AXI4 ↔ AXI-Stream | 经典 AXI4 DMA 顶层（组合 `axi_dma_rd` 与 `axi_dma_wr`） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_axi_dma/test_taxi_axi_dma.py) |
| **直通 AXI DMA** | [taxi_axi_dma_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_rd.sv) | 621 | AXI4 Read → AXIS | AXI4 读搬运引擎（4KB 拆分、非对齐字节移位、输出流控 FIFO） | 由 `taxi_axi_dma` 覆盖 |
| **直通 AXI DMA** | [taxi_axi_dma_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_wr.sv) | 875 | AXIS → AXI4 Write | AXI4 写搬运引擎（非对齐拼接、短包补零掩码、超长包丢弃、`BVALID` 回收） | 由 `taxi_axi_dma` 覆盖 |
| **直通 CDMA** | [taxi_axi_cdma.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_cdma.sv) | 740 | AXI4 Read → AXI4 Write | 中央内存拷贝引擎（Mem-to-Mem，读写双侧 4KB 拆分与双端非对齐） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_axi_cdma/test_taxi_axi_cdma.py) |
| **分段客户端** | [taxi_dma_client_axis_source.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_client_axis_source.sv) | 505 | `dma_ram_rd` → AXIS | 从分段 RAM 读出数据并按任意子流位宽发送 AXI-Stream 帧 | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_client_axis_source/test_taxi_dma_client_axis_source.py) |
| **分段客户端** | [taxi_dma_client_axis_sink.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_client_axis_sink.sv) | 572 | AXIS → `dma_ram_wr` | 接收 AXI-Stream 帧并写入分段 RAM（精确字节使能与 `wr_done` 确认） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_client_axis_sink/test_taxi_dma_client_axis_sink.py) |
| **互连织网** | [taxi_dma_desc_mux.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_desc_mux.sv) | 443 | `taxi_dma_desc_if` | 多口描述符仲裁器（Tag/Sel 高位打标 + 零气泡 Skid Buffer + 状态回路由） | 结构见第四章 |
| **互连织网** | [taxi_dma_ram_demux.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_demux.sv) | 78 | `taxi_dma_ram_if` | 分段 RAM 读写双向解复用顶层（包装 `_rd` 与 `_wr`） | 结构见第四章 |
| **互连织网** | [taxi_dma_ram_demux_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_demux_rd.sv) | 296 | `taxi_dma_ram_if` | RAM 读端口 `1:N` 解复用（按 `sel` 分发读命令 + `fifo_sel` 保序回传数据） | 结构见第四章 |
| **互连织网** | [taxi_dma_ram_demux_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_demux_wr.sv) | 283 | `taxi_dma_ram_if` | RAM 写端口 `1:N` 解复用（按 `sel` 分发写命令 + `done_count` 保序汇总 `wr_done`） | 结构见第四章 |
| **互连织网** | [taxi_dma_if_mux.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_mux.sv) | 126 | Desc + RAM Mux | 组合描述符仲裁与 RAM 解复用（供多个客户端共享同一个 DMA 主机引擎） | 结构见第四章 |
| **互连织网** | [taxi_dma_if_mux_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_mux_rd.sv) | 104 | Desc + RAM Wr Demux | 读方向客户端复用（`desc_mux` + `ram_demux_wr`） | 结构见第四章 |
| **互连织网** | [taxi_dma_if_mux_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_mux_wr.sv) | 104 | Desc + RAM Rd Demux | 写方向客户端复用（`desc_mux` + `ram_demux_rd`） | 结构见第四章 |
| **分段 AXI 引擎** | [taxi_dma_if_axi.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi.sv) | 210 | AXI4 ↔ Segmented RAM | 分段式 AXI4 DMA 主机顶层（包装 `if_axi_rd` 与 `if_axi_wr`） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_axi/test_taxi_dma_if_axi.py) |
| **分段 AXI 引擎** | [taxi_dma_if_axi_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_rd.sv) | 1030 | AXI4 Read → RAM Wr | 读 AXI4 写入分段 RAM（支持 `USE_AXI_ID` 乱序收包、`OP_TBL` 顺序提交） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_axi_rd/test_taxi_dma_if_axi_rd.py) |
| **分段 AXI 引擎** | [taxi_dma_if_axi_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_wr.sv) | 1149 | RAM Rd → AXI4 Write | 读分段 RAM 写入 AXI4（支持 `IMM_EN` 立即数写、`mask_fifo`、乱序 `BID`） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_axi_wr/test_taxi_dma_if_axi_wr.py) |
| **分段 PCIe 引擎** | [taxi_dma_if_pcie_us.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us.sv) | 307 | US(+) RQ/RC ↔ Seg RAM | UltraScale(+) PCIe DMA 顶层（级联 `rd_inst` RQ 与 `wr_inst` RQ） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_pcie_us/test_taxi_dma_if_pcie_us.py) |
| **分段 PCIe 引擎** | [taxi_dma_if_pcie_us_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_rd.sv) | 1978 | US(+) RQ/RC → RAM Wr | PCIe MRd 发射与 RC 乱序 Completion 重组写入分段 RAM（全库最核心复杂模块） | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_pcie_us_rd/test_taxi_dma_if_pcie_us_rd.py) |
| **分段 PCIe 引擎** | [taxi_dma_if_pcie_us_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_wr.sv) | 1416 | RAM Rd + RQ → US(+) RQ | 从分段 RAM 读出组装 PCIe MWr TLP，并仲裁合并读通道发来的 MRd TLP | [有](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_pcie_us_wr/test_taxi_dma_if_pcie_us_wr.py) |

### 系统级两大范式架构全景图

在学习代码之前，必须先看清 `src/dma/rtl/` 内部存在**两套截然不同的 DMA 工程范式**：

```mermaid
flowchart TB
    subgraph P1["范式 A：经典直通式 DMA (无片上大缓存, 适合简单外设/流式加速)"]
        direction LR
        DESC_A["描述符队列 (taxi_dma_desc_if)"] --> AXI_DMA["taxi_axi_dma (_rd / _wr)"]
        AXI_DMA <--> AXIS_U["用户流接口 (taxi_axis_if)"]
        AXI_DMA <--> AXI_M1["AXI4 主总线 (DDR / HBM)"]
        DESC_C["描述符"] --> CDMA["taxi_axi_cdma"]
        CDMA <--> AXI_M2["AXI4 源/目的内存互连"]
    end

    subgraph P2["范式 B：分段式片上 RAM DMA 子系统 (适合高带宽网卡/多队列/PCIe 乱序)"]
        direction TB
        HOST["外部总线 (PCIe US+ RQ/RC 或 AXI4 主存)"] <==> ENG["主机 DMA 引擎<br/>(taxi_dma_if_pcie_us 或 taxi_dma_if_axi)"]
        ENG -- "dma_ram_wr / rd & rd/wr_desc" <--> MUX["互连织网 (taxi_dma_if_mux / desc_mux / ram_demux)"]
        MUX <--> RAM0["片上暂存区 0<br/>(taxi_dma_psdpram, 2x 宽双段)"]
        MUX <--> RAM1["片上暂存区 1<br/>(taxi_dma_psdpram, 2x 宽双段)"]
        RAM0 <--> CLI0["客户端 0 (taxi_dma_client_axis_source / sink)"]
        RAM1 <--> CLI1["客户端 1 (如 MAC TX / RX 或控制面)"]
        CLI0 <--> AXIS0["用户流接口 0 (taxi_axis_if)"]
        CLI1 <--> AXIS1["用户流接口 1 (taxi_axis_if)"]
    end
```

---

## 第一章：DMA 零基础全景速成（写给 RTL 工程师）

### 1.1 为什么需要 DMA？以及极易混淆的“读写方向”

在没有 DMA 的系统里，CPU 只能通过 **PIO（Programmed I/O）** 逐字读写外设寄存器（MMIO）。一次 PCIe 读操作往返延迟高达数百纳秒到上微秒，CPU 跑满也只能搬出几十 MB/s；而 **DMA 引擎**让硬件外设直接扮演总线 **Master（主机/Requester）**，CPU 只需在内存中写好一张“搬运任务单”（描述符），踢一脚门铃（Doorbell），硬件就能以总线满带宽自主搬运数千字节甚至数兆字节。

> [!IMPORTANT]
> **新手第一大坑：DMA Read vs DMA Write 到底谁读谁写？**
> 在硬件总线视角（尤其 PCIe 和 Taxi 命名体系）中，**所有读写永远站在“DMA 主机引擎对外部总线的动作”这一侧命名**：
> - **DMA Read（读通道，`*_rd`）**：DMA 引擎**从外部主存/Host 内存发起读请求（AR / MRd）**，把读回来的数据**写入片上 RAM 或吐出给用户流（`m_axis_rd_data`）**。在网卡语境下对应 **Host-to-Card（H2C / MM2S）**，常用于**发包（TX）**！
> - **DMA Write（写通道，`*_wr`）**：DMA 引擎**从片上 RAM 或用户流（`s_axis_wr_data`）取数据**，向**外部主存/Host 内存发起写请求（AW+W / MWr）**。在网卡语境下对应 **Card-to-Host（C2H / S2MM）**，常用于**收包（RX）**！
>
> 记忆口诀：**DMA Read = 读外部（写本地）；DMA Write = 写外部（读本地）**。在 [taxi_dma_if_mux_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_mux_rd.sv) 中你会看到 `dma_ram_wr`（因为 DMA Read 要**写**客户端 RAM），而在 [taxi_dma_if_mux_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_mux_wr.sv) 中接的是 `dma_ram_rd`（因为 DMA Write 要**读**客户端 RAM）——切勿被方向词绕晕！

---

### 1.2 描述符（Descriptor）、Tag 闭环与内存可见性

一个标准 DMA 操作由两条单向通道构成闭环：
1. **请求通道（`req_*`）**：上层调度器通过 `req_valid`/`req_ready` 握手下发任务：源地址、目的地址、搬运字节数 `req_len`、以及上层用于追踪该任务的编号 `req_tag`。
2. **完成状态通道（`sts_*`）**：搬运**真正完成**后，DMA 引擎拉高 1 拍 `sts_valid`（无 `ready` 反压），回传原 `sts_tag`、实际搬运字节数 `sts_len` 及 4-bit 错误码 `sts_error`。

#### 关键工程概念
- **Scatter-Gather（分散/聚集）**：操作系统分配的物理内存往往是不连续的 4KB 物理页。硬件只要不断按顺序接收多个小描述符（或配合上层描述符表读取引擎），就能把分散的内存页拼成一个完整数据包发出，或把一个大包拆写进多个分散页。
- **Immediate Write（立即数写，`req_imm_en` / `req_imm`）**：在发送完成大量数据后，驱动/硬件经常要向主机内存写一个 4B/8B 的“完成队列条目（Completion Entry）”或更新某个指针。如果每次写 8 字节都要先写进片上 RAM 再读出来，非常浪费 RAM 带宽和端口；于是 `taxi_dma_if_axi_wr`（及接口预留的 `taxi_dma_if_pcie_us`）允许在描述符中直接携带 `req_imm` 立即数，旁路片上 RAM 直接写出。
- **内存可见性（Memory Visibility）与为什么不能“发完就报完成”**：
  - 对于 **AXI4 写**：DMA 发出最后一拍 `WLAST` 并不代表数据已落盘到 DDR，必须等待从机在 B 通道回传 `BVALID`（且带回 `BID` 与 `BRESP`）才能拉高 `sts_valid`。
  - 对于 **PCIe 写（Posted MWr）**：PCIe MWr 没有协议级完成包，但 Xilinx UltraScale+ PCIe 硬核内部有 RQ 发射排队队列，硬核把 TLP 真正送出事务层/链路层时，会通过 `s_axis_rq_seq_num_0/1` 回传我们在 `tuser` 中附带的 `seq_num`。等待 `seq_num` 回传后再报 `sts_valid`，才能保证后续发中断（MSI-X）时，Host 内存里一定已经能读到这批刚写入的数据（**利用 PCIe 强保序规则：同 TC 的后续 MWr 中断包绝对不会超越前面的 DMA MWr 数据包**）。
  - 对于 **片上 RAM 写**：数据从引擎发出写命令后可能还要穿过两级输出 FIFO、Demux 流水线和同步/异步 RAM 写周期，因此必须等 RAM 返回 `wr_done` 脉冲后，才向客户端返回 `sts_valid`（详见 `taxi_dma_client_axis_sink` 与 `taxi_dma_if_axi_rd`）。

---

### 1.3 总线硬约束与非对齐搬运的本质

高速总线对突发传输（Burst）有极其严格的协议铁律，任何 DMA RTL 的一半代码量都在做“拆包”与“字节移位”：

| 总线协议 | 最大单次突发长度上限 | 地址边界铁律 | 非对齐处理手段 |
| :--- | :--- | :--- | :--- |
| **AXI4** | 协议最大 256 拍（`AWLEN`/`ARLEN` 为 8 bit，表示拍数减 1），受参数 `AXI_MAX_BURST_LEN` 限制 | **严禁跨越 4KB 地址边界**（否则从机译码会越界到相邻设备） | 首拍通过 `wstrb` 低位掩零屏蔽起始无效字节；读侧则多读字节并在内部用移位器裁掉 |
| **PCIe** | 写不超过 **MPS**（Max Payload Size，常见 128B/256B/512B）；读不超过 **MRRS**（Max Read Request Size，常见 512B/4KB） | **严禁跨越 4KB 地址边界**；读请求通常还会按 **128B RCB** 边界或 4KB 对齐拆分 | TLP 头中 `Address[1:0]` 必须为 `00`（DW 对齐），字节级起始/结束偏移通过 **First BE** 与 **Last BE** 两个 4-bit 掩码实现 |

#### 非对齐移位为什么会有 `bubble_cycle` 和 `extra_cycle`？
假设总线位宽为 4 字节（32-bit，`AXI_STRB_W = 4`），要把数据写入目的地址 `0x1002`（偏移 `offset = 2`），而输入 AXI-Stream 是从字节 0 开始紧凑排列的：
- **输入第 0 拍**：`[B3, B2, B1, B0]`
- **输出到 AXI 第 0 拍**（地址 `0x1000`，`wstrb = 4'b1100`）：只能放下 `[B1, B0, xx, xx]`，多出来的 `[B3, B2]` 必须暂存进 `save_axis_tdata_reg`！
- **输入结束后**（`tlast=1`）：`save_axis_tdata_reg` 里还留着上一拍剩下的高字节 `[B3, B2]`，状态机必须多跑一拍 **`shift_axis_extra_cycle_reg`** 把残留字节吐成输出尾拍 `[xx, xx, B3, B2]`（`wstrb = 4'b0011`）。
- 反之，如果是 **DMA Read** 从非对齐地址 `0x1002` 读出 `[B1, B0, xx, xx]` 要拼成紧凑的 AXI-Stream 第 0 拍 `[B3, B2, B1, B0]`：光收到 AXI 第 0 拍是不够的（因为还缺 `B3, B2`），所以第一拍只能先存进 `save_axi_rdata_reg` 而不输出流数据——这一拍空等就叫 **`bubble_cycle`**！等第 1 拍 `[xx, xx, B3, B2]` 到达后，通过双倍拼接窗口 `{m_axi_rd.rdata, save_axi_rdata_reg}` 一把切出完整的 `[B3, B2, B1, B0]`！

---

### 1.4 带宽延迟积（BDP）、In-Flight Tag 并发与乱序完成

在 PCIe Gen3 x16 系统中，内存读往返延迟（RTT）可达 **1~2 μs**。若采用“发一个 MRd → 等 CplD 回来 → 再发下一个”的串行方式，吞吐率会暴跌至带宽的 1% 以下。

**流水线填满公式（Little's Law / BDP）**：
$$\text{所需在途数据量 (BDP)} = \text{链路上行带宽} \times \text{往返延迟 RTT}$$
例如 100 Gbps（12.5 GB/s）× 1.5 μs = **18.75 KB**。若单次 MRd 为 512 B，则总线必须支持至少 **37+ 个并发在途读请求（Outstanding / In-flight Requests）**。

这就带来了两大硬件挑战：
1. **Tag 管理**：每个在途读请求必须分配唯一的硬件 **Tag**（PCIe 标准为 5/6/8-bit，开启 Extended Tag 后最多 256 个并发；AXI4 则通过 `ARID`/`AWID` 区分并发流）。
2. **乱序完成（Out-of-Order Completion）**：
   - 主机 Root Complex / 内存控制器对不同地址或不同缓存命中的请求，**返回 `CplD` 或 `RDATA` 的顺序完全可能乱序**（例如 Tag 5 的数据比 Tag 2 先到，或者一个 512B MRd 被拆成 4 个 128B RCB 分片先后穿插返回）。
   - 如果采用传统 FIFO，乱序回包会把数据顺序彻底写乱；必须有一个**支持随机偏移写入、多路并发写入无阻塞**的暂存结构来“就地重组”。

---

### 1.5 核心架构思想：为什么采用 `RAM_DATA_W = 2 × BUS_DATA_W` 的分段式片上 RAM？

这是整套 Taxi DMA 库（尤其是 `taxi_dma_if_axi_*` 与 `taxi_dma_if_pcie_us_*`）最精妙、最值得反复琢磨的架构创新！

#### 传统单片双口 RAM 的死穴
假设总线数据位宽为 $W$ 字节（例如 64-bit 总线，$W=8$ 字节，或 512-bit 总线，$W=64$ 字节）。如果片上 RAM 也做成宽度 $W$ 的单段 BRAM：
- 当你要把总线的一拍 $W$ 字节写入 RAM 的**非对齐地址**（起始字节偏移不是 $W$ 的整数倍）时，这 $W$ 个字节必然跨越 **Row $A$ 的高字节部分** 和 **Row $A+1$ 的低字节部分**！
- 单口/伪双口 BRAM 在一个时钟周期内只能给出一个写地址，因此一拍非对齐数据需要**拆成 2 个周期写入**（带宽直接腰斩 50%），或者做复杂的 Read-Modify-Write。

#### Taxi 的解法：`2 × BUS_DATA_W` 双段（或更多段）`PSDPRAM`
Taxi 规定：**片上 RAM 总位宽必须是总线位宽的 2 倍（`RAM_DATA_W = 2 * BUS_DATA_W`），且至少分成 `SEGS ≥ 2` 个独立寻址、独立字节使能的 Segment（段）**。

以最常见的 64-bit 总线（8 字节/拍）为例，RAM 总宽为 128-bit（16 字节/行），分为 **2 个 Segment（Seg 0 负责字节 `0..7`，Seg 1 负责字节 `8..15`）**：

```
RAM 行号 (16B/行)        Seg 0 (字节 0..7)                Seg 1 (字节 8..15)
Row A:            [ 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 ]  [ 8 | 9 | A | B | C | D | E | F ]
Row A+1:          [ 0 | 1 | 2 | 3 | 4 | 5 | 6 | 7 ]  [ 8 | 9 | A | B | C | D | E | F ]
```

**数学证明（为什么永远不会发生 Bank 冲突？）**：
- 每次读写的数据长度不超过总线宽度 $W = 8$ 字节（即**半行**）。
- 假设当前周期起始字节在行内偏移 `start_offset = 11`（位于 Row $A$ 的 Seg 1），写满 8 字节后，结束字节偏移 `end_offset = (11 + 8 - 1) mod 16 = 2`（**回绕**到 Row $A+1$ 的 Seg 0）！
- 此时我们只需要：
  - 给 **Seg 1** 发写地址 `Row A`，字节掩码高 5 位有效（字节 11..15）；
  - 同时给 **Seg 0** 发写地址 `Row A + 1`，字节掩码低 3 位有效（字节 0..2）；
  - 数据端只需要用 `{2{data}}` 桶形移位对齐一次即可！
- 因为**单次跨度 $W$ 严格等于总行宽 $2W$ 的一半**，回绕后的 `end_offset` 所在的 Segment 编号**永远严格小于** `start_offset` 所在的 Segment 编号，**绝对不会落在同一个 Segment 上**！
- 同理，当 512-bit PCIe（64B/拍）配合 1024-bit RAM（128B/行，4 个 256-bit 段）时，64B 数据最多跨 3 个连续段，依然永不撞段！

**四大工程收益**：
1. **任意源/目的非对齐组合，永远单周期 100% 线速吞吐**（无气泡、无降速、无需 RMW）。
2. **天然吸收总线乱序完成**：读引擎为每个并发 `pcie_tag` / `axi_id` 记录各自的 RAM 目的基址，无论哪个 Tag 先返回、是否按 128B RCB 拆包乱序到达，直接按字节地址独立就地写入对应段，写完即对齐！
3. **跨时钟域隔离极简**：把 `taxi_dma_psdpram_async` 放到 PCIe 250MHz 时钟域和用户逻辑 322MHz/400MHz 时钟域之间，只靠描述符握手做 CDC 即可完成整包搬运。
4. **零拷贝多队列扩展**：通过 `taxi_dma_if_mux` 给每个客户端分配不同的 `ram_sel`，DMA 引擎无需感知物理上有几个独立队列 RAM。

---

## 第二章：DMA 通用接口与分段 RAM 底座精讲

### 2.1 [taxi_dma_desc_if.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_desc_if.sv)（L11–116）

该 SystemVerilog 接口统一了全库所有 DMA 引擎与客户端之间的控制面交互，分为 **请求通道（`req_src` / `req_snk`）** 和 **完成状态通道（`sts_src` / `sts_snk`）**：

| 信号组 | 信号名 | 默认/参数位宽 | 作用说明 |
| :--- | :--- | :--- | :--- |
| **源端参数** | `req_src_addr` / `req_src_sel` / `req_src_asid` | `SRC_ADDR_W` / `SRC_SEL_W` / `SRC_ASID_W` | 源地址；多 RAM 端口路由选择 `sel`（`SRC_SEL_EN` 使能）；地址空间 ID `asid`（预留供 SMMU/ATS 等扩展） |
| **目的端参数** | `req_dst_addr` / `req_dst_sel` / `req_dst_asid` | `DST_ADDR_W` / `DST_SEL_W` / `DST_ASID_W` | 目的地址；目的 RAM 选择 `sel`（`DST_SEL_EN` 使能）；目的 `asid` |
| **立即数写** | `req_imm` / `req_imm_en` | `IMM_W` / 1 | 当 `IMM_EN=1` 且 `req_imm_en=1` 时，DMA 写引擎直接把 `req_imm` 写出，不读片上 RAM |
| **长度与 Tag** | `req_len` / `req_tag` | `LEN_W` / `TAG_W` | 搬运字节长度与发起方追踪标签（`req_valid` & `req_ready` 握手） |
| **流透传字段** | `req_id` / `req_dest` / `req_user` | `ID_W` / `DEST_W` / `USER_W` | 供 AXI-Stream 客户端透传 `tid`/`tdest`/`tuser` |
| **状态回传** | `sts_len` / `sts_tag` / `sts_id` / `sts_dest` / `sts_user` / `sts_error` / `sts_valid` | 同上 + `4-bit` error | 完成脉冲（无 `ready`）。注意实际仅 `axi_dma_wr` 与 `client_axis_sink` 会上报真实收到字节数 `sts_len`，其余引擎通常置 0 |

#### 全库统一 `sts_error[3:0]` 错误码表
在 [taxi_axi_dma_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_rd.sv#L117-L129) 与 [taxi_dma_if_pcie_us_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_rd.sv#L253-L265) 中定义了相同的 4-bit 错误编码：

| 编码值 | 枚举名 | 含义 |
| :---: | :--- | :--- |
| `4'd0` | `DMA_ERROR_NONE` | 搬运成功，无错误 |
| `4'd1` | `DMA_ERROR_TIMEOUT` | PCIe Completion 超时（`RC_ERR_TIMEOUT`） |
| `4'd2` | `DMA_ERROR_PARITY` | 奇偶校验错（预留枚举） |
| `4'd4` | `DMA_ERROR_AXI_RD_SLVERR` | AXI 读响应 `SLVERR`（`2'b10`） |
| `4'd5` | `DMA_ERROR_AXI_RD_DECERR` | AXI 读响应 `DECERR`（`2'b11`） |
| `4'd6` | `DMA_ERROR_AXI_WR_SLVERR` | AXI 写响应 `SLVERR`（`2'b10`） |
| `4'd7` | `DMA_ERROR_AXI_WR_DECERR` | AXI 写响应 `DECERR`（`2'b11`） |
| `4'd8` | `DMA_ERROR_PCIE_FLR` | 遇到 Function Level Reset（`RC_ERR_FLR`） |
| `4'd9` | `DMA_ERROR_PCIE_CPL_POISONED` | 收到毒化（EP=1）Completion（`RC_ERR_POISONED`） |
| `4'd10` | `DMA_ERROR_PCIE_CPL_STATUS_UR` | 收到 Unsupported Request 完成状态 |
| `4'd11` | `DMA_ERROR_PCIE_CPL_STATUS_CA` | 收到 Completer Abort 完成状态 |

---

### 2.2 [taxi_dma_ram_if.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_ram_if.sv)（L11–80）

该接口将一块 RAM 在逻辑上切分为 `SEGS` 个并行段（每段宽 `SEG_DATA_W` bit，字节使能宽 `SEG_BE_W = SEG_DATA_W/8`，段内行地址宽 `SEG_ADDR_W`）：
- **写通道（`wr_mst` / `wr_slv`）**：所有命令信号均以 `[SEGS-1:0]` 为外维数组，意味着**每个段都有自己独立的 `wr_cmd_valid[n]` / `wr_cmd_ready[n]` 握手及 `wr_done[n]` 脉冲**！
  - `wr_cmd_sel[n]`：选择目标 RAM 实例号（经由 `taxi_dma_ram_demux_wr` 路由时剥离高位）。
  - `wr_cmd_be[n]`：按字节屏蔽，支持只写该段中的某几个字节，其余保持不变。
  - `wr_done[n]`：写数据真正写入存储阵列后拉高 1 拍（单周期写 RAM 在下一拍拉高），供上游严格确认数据已落盘后再发 `sts_valid` 或通知后续消费端读取。
- **读通道（`rd_mst` / `rd_slv`）**：包含独立的读命令通道（`rd_cmd_sel/addr/valid/ready`）和带反压的读响应通道（`rd_resp_data/valid/ready`）。

---

### 2.3 [taxi_dma_psdpram.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram.sv)（L18–118）与“冒泡推挤”读流水线

`taxi_dma_psdpram` 通过 `for (genvar n = 0; n < SEGS; n = n + 1)` 为每个段例化一块独立的简单双口 BRAM：
1. **地址位宽检查（L46–56）**：`INT_ADDR_W = $clog2(SIZE/(SEGS*SEG_BE_W))`，检查接口的 `SEG_ADDR_W` 必须足够寻址总字节数 `SIZE`。
2. **综合属性与字节使能写入（L60–81）**：
   - `(* ramstyle = "no_rw_check" *)` 告诉综合器无需在读写同地址时插 bypass 逻辑，确保推断为纯真双口/伪双口 BRAM。
   - L71–76 按字节 `i = 0 .. SEG_BE_W-1` 判断 `wr_cmd_be[n][i]` 写入对应 `8` bit，并在写命令有效下一拍拉高 `wr_done_reg`（注：L75 把 `wr_done_reg <= dma_ram_wr.wr_cmd_valid[n]` 放在了字节循环里，效果等同于放在循环外）。
3. **带反压的 `PIPELINE` 级冒泡推进流水线（L86–113）**：
   当上游发出连续读请求而下游 `rd_resp_ready[n]` 突然反压时，为了不覆盖 BRAM 输出寄存器里的数据，同时又不浪费空余的流水级气泡，设计了一个极精巧的压缩推进逻辑：
   - L91–97：从最后一级 `j = PIPELINE-1` 倒序向前检查，只要下游接收（`rd_resp_ready[n]`）**或者第 `j` 级之后还存在空位**（`(PIPELINE'(~rd_resp_valid_pipe_reg) >> j) != 0`），就可以把 `j-1` 级的数据向前推进一格并清空 `j-1` 级的 valid 标志！
   - L109：只要输出准备就绪，**或者 `PIPELINE` 级流水线还没有全满**（`&rd_resp_valid_pipe_reg == 0`），就可以继续接受新的 `rd_cmd_valid[n]`：
     ```systemverilog
     assign dma_ram_rd.rd_cmd_ready[n] = dma_ram_rd.rd_resp_ready[n] || &rd_resp_valid_pipe_reg == 0;
     ```

---

### 2.4 [taxi_dma_psdpram_async.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram_async.sv) 源码排雷

`taxi_dma_psdpram_async` 仅将写端口与读端口分别置于 `clk_wr/rst_wr` 和 `clk_rd/rst_rd` 两个时钟域（依靠上层描述符握手保证同一地址先写完再跨时钟域读出，因此内部无需格雷码指针）。

> [!CAUTION]
> **源码排雷（[taxi_dma_psdpram_async.sv L110](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram_async.sv#L110) 逻辑取反 Bug！）**：
> 对比同步版本 L109 与异步版本 L110：
> - 同步版正确写法：`assign dma_ram_rd.rd_cmd_ready[n] = dma_ram_rd.rd_resp_ready[n] || &rd_resp_valid_pipe_reg == 0;`（只要流水线没全满就能收新命令）。
> - 异步版错误写法：`assign dma_ram_rd.rd_cmd_ready[n] = dma_ram_rd.rd_resp_ready[n] || &rd_resp_valid_pipe_reg != 0;`（写成了 `!= 0`！）。
> - **后果**：复位后 `rd_resp_valid_pipe_reg` 全为 0，此时 `&rd_resp_valid_pipe_reg` 为 0，表达式后半部分为假，`rd_cmd_ready` 完全等同于 `rd_resp_ready`；一旦下游反压拉低 `rd_resp_ready`，读命令立刻卡死；更严重的是，若流水线真正填满（`&rd_resp_valid_pipe_reg == 1`）而下游未 ready 时，`rd_cmd_ready` 反而会错误地变为 1，导致覆盖丢失数据！
> - **为什么配套 TB 没测出来？** 查看 [test_taxi_dma_psdpram_async.py L55–57](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_psdpram_async/test_taxi_dma_psdpram_async.py#L55-L57)：`set_backpressure_generator` 函数体里直接写了一个 `pass`（未对 `rd_resp_ready` 注入反压），导致 `rd_resp_ready` 恒为 1，掩盖了这个 Bug！工程使用异步版前务必将 `!= 0` 修正为 `== 0`。

---

## 第三章：模块精讲一 —— 经典直通式 AXI4 DMA 与 CDMA

这一章精读无片上大缓存的直通式引擎：[taxi_axi_dma_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_rd.sv)、[taxi_axi_dma_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_wr.sv) 与 [taxi_axi_cdma.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_cdma.sv)。

### 3.1 [taxi_axi_dma_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_rd.sv)（L18–621）：AXI4 读 → AXI-Stream

#### 双状态机流水架构
模块内部分为完全解耦的两个状态机，中间通过单级命令寄存器 `axis_cmd_*_reg` 传递任务参数：
1. **地址拆包发射机（`axi_state_reg`：`AXI_STATE_IDLE` / `AXI_STATE_START`，L227–335）**：
   - 接收 `rd_desc_req` 后，算出非对齐所需的右移对齐偏移量：
     ```systemverilog
     axis_cmd_offset_next = AXI_STRB_W > 1 ? OFFSET_W'(AXI_STRB_W) - OFFSET_W'(rd_desc_req.req_src_addr & OFFSET_MASK) : '0;
     axis_cmd_bubble_cycle_next = axis_cmd_offset_next > 0;
     ```
   - 计算输入 AXI 需读取的拍数 `axis_cmd_input_cycle_count_next`（加上起始字节偏移再除以总线字节数）和输出 AXI-Stream 需吐出的拍数 `axis_cmd_output_cycle_count_next`（仅按 `req_len` 计算）。
   - 在 `AXI_STATE_START`（L293–318）同时遵循**两大约束**切分每次 `AR` 请求的字节数 `tr_count_next`：
     1. 若剩余总长度 `op_count_reg` 超过 `AXI_MAX_BURST_SIZE - (addr & OFFSET_MASK)`（注意当起始非对齐时，最大可读字节数要扣除首拍浪费的偏移字节，才能保证拍数不超过 `AXI_MAX_BURST_LEN`），则截断在 `AXI_MAX_BURST_SIZE`；
     2. 无论上述哪种情况，只要本次 `[addr, addr + len)` 跨过 `12'hfff`（4KB 边界），立刻截断到 `13'h1000 - (addr & 12'hfff)`。
   - **细节提示**：L75 和 L293 处计算 `AXI_MAX_BURST_SIZE` 时使用的是模块参数 `AXI_MAX_BURST_LEN`，而不是 L56 取小后的 `AXI_MAX_BURST_LEN_INT`，因此配置时请确保参数 `AXI_MAX_BURST_LEN <= m_axi_rd.MAX_BURST_LEN`。

2. **数据重排拼拍机（`axis_state_reg`：`AXIS_STATE_IDLE` / `AXIS_STATE_READ`，L337–478）**：
   - 利用 L193–194 构成的 **双倍宽度滑动拼接窗**：
     ```systemverilog
     wire [AXI_DATA_W*2-1:0] axi_rdata_full = {m_axi_rd.rdata, save_axi_rdata_reg};
     wire [AXI_DATA_W-1:0] shift_axi_rdata = axi_rdata_full[(OFFSET_W+1)'(AXI_STRB_W-offset_reg)*AXI_BYTE_SIZE +: AXI_DATA_W];
     ```
   - **手算例题**（32-bit 总线，`AXI_STRB_W=4`，从 `0x1001` 读 5 字节 `B0..B4`）：
     - `offset = 4 - 1 = 3`，`bubble_cycle = 1`。`input_cycle_count = (5+1-1)>>2 = 1`（输入 2 拍：第 0 拍 `[B2,B1,B0,xx]`，第 1 拍 `[xx,xx,B4,B3]`）；`output_cycle_count = (5-1)>>2 = 1`（输出 2 拍）。
     - 拍 0（`first_cycle && bubble_cycle`）：收到第 0 拍输入，触发 `transfer_in_save=1` 将其存入 `save_axi_rdata_reg`，**不产生输出**，清零 `bubble_cycle`。
     - 拍 1：收到第 1 拍输入，`axi_rdata_full = {[xx,xx,B4,B3], [B2,B1,B0,xx]}`。切窗起始字节为 `4 - 3 = 1`，正好从字节 1 切出 `[B3,B2,B1,B0]` 输出第 0 拍！同时更新 `save_axi_rdata_reg = [xx,xx,B4,B3]`，且 `input_active_next` 变为 0（因为 2 拍输入已经收完！）。
     - 拍 2（`!input_active_reg`）：无需等 `m_axi_rd.rvalid`（L413 `|| !input_active_reg`），直接从 `{..., [xx,xx,B4,B3]}` 切出 `[xx,xx,xx,B4]`，设 `tkeep=4'b0001`、`tlast=1`，并拉高 `rd_desc_sts.sts_valid`（附上期间锁存的 `SLVERR`/`DECERR`）！
3. **输出流控 FIFO（L546–617）**：32 项分布式 LUTRAM，用 `out_fifo_half_full_reg`（超过半满即拉低 `m_axis_rd_data_tready_int`）屏蔽长组合路径并吸收下游反压。

---

### 3.2 [taxi_axi_dma_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_dma_wr.sv)（L18–875）：AXI-Stream → AXI4 写

写引擎必须同时应对三大难题：**输入流非对齐拼接**、**输入帧长 ≠ 描述符长度（短包或超长包）**、以及**异步回收 AXI 写响应（B 通道）**。

```mermaid
stateDiagram-v2
    [*] --> STATE_IDLE
    STATE_IDLE --> STATE_START: "wr_desc_req 握手 (且 active_count 未满)"
    STATE_START --> STATE_WRITE: "发送 AW 请求 (tr_count 按 4KB/MAX_BURST 拆分)"
    STATE_WRITE --> STATE_START: "当前 Burst 结束(output_last_cycle) 且 op_count > 0"
    STATE_WRITE --> STATE_IDLE: "shift_axis_tlast && output_last_cycle (正好收完)"
    STATE_WRITE --> STATE_FINISH_BURST: "shift_axis_tlast && !output_last_cycle (流提前短结束)"
    STATE_WRITE --> STATE_DROP_DATA: "output_last_cycle && op_count==0 && !shift_axis_tlast (流超长)"
    STATE_FINISH_BURST --> STATE_IDLE: "补足零 wstrb 哑拍直到 WLAST"
    STATE_DROP_DATA --> STATE_IDLE: "吸干并丢弃剩余 AXIS 直到 tlast"
```

四大精妙机制逐一拆解：
1. **流尾多余一拍处理（`shift_axis_extra_cycle_reg`，L259–291 & L771）**：
   - 当输入带 `tlast=1` 时，查看其高 `offset` 个字节的 `tkeep` 是否非零（L771：`((s_axis_wr_data.tkeep >> (AXIS_KEEP_W_INT - offset_reg)) != 0)`）。
   - 若为非零，说明这一拍的高字节跨到了下一拍才能写完，于是置位 `shift_axis_extra_cycle_reg = 1`，把 `s_axis_wr_data.tready` 暂时拉低（L289：`shift_axis_input_tready = !(tlast && tready && tvalid)`），下一拍在不接收新输入的情况下，由 `STATE_WRITE` 把 `save_axis_tdata_reg` 里的残留字节吐出！
   - 若高 `offset` 个字节本来就是无效的（如 `tkeep` 没超过边界），则在当前拍直接置位 `shift_axis_tlast`（L288），不浪费 extra cycle！
2. **短包补拍（`STATE_FINISH_BURST`，L630–661）**：
   - AXI 协议规定一旦发出 `AWLEN`，**W 通道必须严丝合缝发够 `AWLEN+1` 拍并以 `WLAST=1` 结尾**，绝不能中途停掉！如果 AXI-Stream 提前结束（`tlast=1` 时还没发到 `output_last_cycle`），状态机跳入 `STATE_FINISH_BURST`，不断发送 **`wstrb = '0`** 的哑拍（不修改目的内存任何字节）直到发满 `WLAST`。
3. **超长包丢弃（`STATE_DROP_DATA`，L662–681）**：
   - 若描述符指定只写 `req_len` 字节，但输入 AXI-Stream 发了更多数据，状态机在写满 `req_len` 后不再发 AXI 写请求，而是跳入 `STATE_DROP_DATA` 空转吃掉剩余数据直到 `shift_axis_tlast`（确保下一帧边界对齐）。注意：`taxi_axi_dma_wr` 声明了 `abort` 输入口但当前版本源码中未接入逻辑。
4. **基于 `status_fifo` 与 `active_count_reg` 的连续多突发发射（L688–717 & L774–793）**：
   - 每当完成一个 AXI 写突发（`WLAST` 拍或提前 `tlast` 拍），就往 `status_fifo` 压入一条记录（含当前累计真实字节数 `sts_len`、以及是否为最后一笔突发 `status_fifo_wr_last`）。
   - 主状态机无需原地傻等上一笔突发的 `BVALID` 就能立刻在 `STATE_START` 发下一笔 `AW`，只要活跃突发计数 `active_count_reg < 32` 即可；B 通道在后台异步弹出 `status_fifo`，遇到最后一条（`status_fifo_last==1`）才拉高 `wr_desc_sts.sts_valid`。

---

### 3.3 [taxi_axi_cdma.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_axi_cdma.sv)（L18–740）：AXI4 内存到内存搬运

`taxi_axi_cdma`（Central DMA）内部直接把 `m_axi_rd.rdata` 经由移位器连到 `m_axi_wr.wdata`，省去了大缓存。它最难的地方在于**源地址和目的地址各自都有自己的 4KB 边界与非对齐偏移**！

- **两级嵌套 4KB 拆分（`READ_STATE_START` + `READ_STATE_REQ`，L282–384）**：
  1. 外层 `READ_STATE_START` 先根据**目的写地址 `write_addr_reg`** 算出一笔合法的写突发长度 `axi_count_next`（不超 `AXI_MAX_BURST_SIZE` 且不跨写端 4KB 边界），并通过 `axi_cmd_*` 下发给写数据通路 `axi_state`。
  2. 内层 `READ_STATE_REQ` 再把这 `axi_count_reg` 字节按**源读地址 `read_addr_reg`** 的 4KB 边界拆成一笔或多笔 `AR` 读请求发出（即**1 笔写突发可能对应 1~2 笔读突发**！）。
- **双端非对齐相对偏移算法（L312–315）**：
  ```systemverilog
  axi_cmd_offset_next = OFFSET_W'(write_addr_reg & OFFSET_MASK) - OFFSET_W'(read_addr_reg & OFFSET_MASK);
  axi_cmd_bubble_cycle_next = OFFSET_W'(read_addr_reg & OFFSET_MASK) > OFFSET_W'(write_addr_reg & OFFSET_MASK);
  ```
  - 理解核心：源偏移记为 $S$，目的偏移记为 $D$。只有当 $S > D$ 时（源数据的有效字节在拍内更靠左/高位，第 0 拍读回来的有效字节数 $W-S$ 小于写第 0 拍需要的有效字节数 $W-D$），才需要 `bubble_cycle=1` 先攒 1 拍输入；若 $S \le D$（第 0 拍读回来的字节数已经够填满写第 0 拍），则不需要 `bubble_cycle`，第 0 拍读数据一到立刻就能吐出第 0 拍写数据！
  - 而 `offset` 取无符号模减 `(D - S) mod W`（L191 配合 `{m_axi_rd.rdata, save_axi_rdata_reg}`），神奇地统一覆盖了 $S \le D$ 与 $S > D$ 两种情况！
- **双通道错误优先级汇总（L556–567）**：每完成一笔写突发在 `status_fifo` 中暂存该阶段锁存的读响应 `rresp`，等到 B 通道 `bvalid` 到来后综合 `rresp` 与 `bresp` 上报 `sts_error`。

---

## 第四章：模块精讲二 —— 分段式客户端与多口互连织网（Fabric）

进入**范式 B**！在这一体系中，**主机引擎**只管对接 PCIe/AXI4 与分段 RAM；**客户端（Client）**只管对接分段 RAM 与用户业务逻辑（如以太网 MAC 的 AXI-Stream）；两者中间通过 **Mux/Demux 织网**实现多队列扩展。

### 4.1 [taxi_dma_client_axis_source.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_client_axis_source.sv) 与 [taxi_dma_client_axis_sink.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_client_axis_sink.sv)

这对模块是分段式 RAM 与用户侧标准 AXI-Stream（`taxi_axis_if`）之间的桥梁。它们必须解决一个核心参数化问题：**用户侧 `AXIS_DATA_W` 通常小于等于总 `RAM_DATA_W`（例如 128-bit 双段 RAM 对接 64-bit、32-bit 甚至 8-bit AXI-Stream）**。

#### 窄流宽与多段 RAM 的自动切片映射（L77–81）
- `PART_COUNT = (RAM_SEGS * RAM_SEG_BE_W) / AXIS_KEEP_W_INT`：一行完整 RAM 可以切成多少个 AXI-Stream 拍（必须是 2 的幂）。
- `PARTS_PER_SEG` & `SEGS_PER_PART`：
  - 若 RAM 总宽 128-bit（2 段×64b），AXIS 宽 32-bit：`PART_COUNT = 4`，`PARTS_PER_SEG = 2`，`SEGS_PER_PART = 1`。每次读/写只需要激活 **1 个段**，按行内偏移选择低半段或高半段！
  - 若 RAM 总宽 128-bit（2 段×64b），AXIS 宽 128-bit：`PART_COUNT = 1`，`SEGS_PER_PART = 2`。每次同时激活 **全部 2 个段**。

#### 精读要点
- **`taxi_dma_client_axis_source`（读 RAM → 发 AXIS，505 行）**：
  - `read_state` 负责发起分段读命令：只向当前 `addr_next` 所覆盖的段（`read_ram_mask_next`，L215–219 & L250–254）置位 `rd_cmd_valid`，避免无效段占用带宽；同时通过 `axis_cmd_*_reg` 通知输出级。
  - `axis_state` 等待对应段的 `rd_resp_valid` 全齐且输出 LUTRAM FIFO 未半满，按 `addr_reg` 行内偏移右移切出 `AXIS_DATA_W` 数据发出，尾拍按 `last_cycle_offset_reg` 计算 `tkeep` 与 `tlast=1`，并拉高 `desc_sts.sts_valid`。
- **`taxi_dma_client_axis_sink`（收 AXIS → 写 RAM，572 行）**：
  - 支持和 `taxi_axi_dma_wr` 一样的**长度截断与超长丢弃**：
    - `keep_mask_reg`（L270–274 & L298–302）：当最后一拍到达描述符长度上限 `req_len` 时，强制屏蔽多余字节的写使能（避免写脏目的 RAM 缓冲区后面的相邻字节）；
    - `STATE_DROP_DATA`（L389–404）：若输入帧在 `req_len` 后还没发完（未见 `tlast`），丢弃剩余字节直到 `tlast`；
    - L325–331：若输入帧比 `req_len` 短（提前出现 `tlast`），精确计算尾拍有效字节数 `cycle_size`，通过 `sts_len` 汇报真实写入字节数！
  - **严格落盘确认（L417–431 & L551–557）**：每个段维护一个 `done_count_reg` 计数器累加 `dma_ram_wr.wr_done[n]`，同时 `status_fifo` 记录每一拍写入了哪些段（`status_fifo_mask`）。只有当 `status_fifo` 队首对应的段全部收到 `done_count` 且 `status_fifo_last == 1` 时，才弹出并拉高 `desc_sts.sts_valid`！

---

### 4.2 互连织网：[taxi_dma_desc_mux.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_desc_mux.sv)、`taxi_dma_ram_demux` 与 `taxi_dma_if_mux`

在大型设计（如多端口网卡）中，通常有多个队列或客户端共享同一个主机 DMA 引擎。Taxi 的织网设计通过 **高位比特打标（Tag & Select Extension）** 实现了完全无状态的树状级联：

1. **`taxi_dma_desc_mux.sv`（多路描述符汇聚，443 行）**：
   - **输入寄存 + 阻塞仲裁（L139–202）**：每个输入口配备 1 级输入寄存器；调用 `taxi_arbiter`（支持固定优先级或 Round-Robin）仲裁选出 `grant_index`。
   - **高位注入身份号（L207–228）**：
     - 将 `grant_index`（宽 `CL_PORTS = $clog2(PORTS)`）强行覆盖写入 `dma_req_tag` 的**最高 `CL_PORTS` 位**！要求 `DMA_TAG_W >= CLIENT_TAG_W + $clog2(PORTS)`（L74 静态断言检查）。
     - 若开启 `EXTEND_SEL=1`，同时将 `grant_index` 注入 `dma_req_src_sel` / `dma_req_dst_sel` 的最高 `CL_PORTS` 位，使下行传回的 RAM 读写路由自动指向对应客户端！
   - **零气泡双缓冲 Skid Buffer（L262–401）**：使用 `output` + `temp` 两套寄存器实现 `req_valid`/`req_ready` 全吞吐流水线打拍。
   - **状态精准回路由（L404–439）**：收到引擎返回的 `dma_sts` 后，直接右移取出 `dma_sts.sts_tag` 的高 `CL_PORTS` 位，将 `client_sts_valid_reg` 译码打回原请求端口，并剥离高位还原 `CLIENT_TAG_W` 的原始 Tag！

2. **`taxi_dma_ram_demux_rd.sv`（296 行）与 `taxi_dma_ram_demux_wr.sv`（283 行）**：
   - **按段独立并行解复用**：在每个 Segment `n` 内部独立实例化：
     - 下行命令按 `cmd_sel` 的最高 `CL_PORTS` 位选通目标 `ram[p]`（同样带 Skid Buffer 打拍），并将剥离高位后的低位 `sel` 透传下去（支持多级树状级联！）。
     - **关键的保序 FIFO（`fifo_sel`，32 深 LUTRAM）**：因为不同客户端 RAM 的延迟可能不同（或有的接了同步 RAM、有的接了异步 RAM/外设），为了防止后发的命令响应先返回导致数据串线，每发一笔命令就把 `select_cmd` 压入 `fifo_sel`；返回通道严格按 `fifo_sel` 队首指定的端口号 `select_resp` 依次读取 `rd_resp_data`（或依次消费 `done_count_reg` 汇总的 `wr_done`）！

3. **`taxi_dma_if_mux.sv`（126 行）**：
   把“读描述符 Mux + RAM 写 Demux”（`taxi_dma_if_mux_rd`）和“写描述符 Mux + RAM 读 Demux”（`taxi_dma_if_mux_wr`）打包成一站式多端口扩展器。

---

## 第五章：模块精讲三 —— 分段式 AXI4 DMA 主机引擎

[taxi_dma_if_axi_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_rd.sv)（1,030 行）与 [taxi_dma_if_axi_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_wr.sv)（1,149 行）是连接 AXI4 主存与分段式片上 RAM 的引擎。

### 5.1 核心必背：单周期任意偏移跨段读写手算推导

分段式引擎（`taxi_dma_if_axi_*` 与 `taxi_dma_if_pcie_us_*`）在数据通路上共享同一套**零冲突单周期跨段读写算法**。以 **64-bit AXI（8B/拍） + 128-bit 双段 RAM（16B/行，Seg0=0..7, Seg1=8..15）** 为例，逐行对照 `taxi_dma_if_axi_rd.sv` L540–600：

**场景**：从 AXI 地址 `0x1002`（`axi_off = 2`）读取 10 字节 `D0..D9`，写入 RAM 地址 `0x200B`（行 `0x200`，行内 `ram_off = 11`）。

1. **计算初始行内字节对齐差 `offset`（L575）**：
   $$\text{offset} = (\text{ram\_addr}[3:0] - \text{axi\_addr}[2:0]) \pmod 8 = (11 - 2) \pmod 8 = 1$$
   意思是：**把 AXI 读回的数据左移 1 个字节，第 0 拍的低字节正好对齐到 RAM 字节偏移 11（`11 mod 8 = 3`？注意这里 `axi_rdata` 里 `D0` 在字节位置 `2`，加 `offset=1` 后正好移到模 8 位置 `3`，而 `11 mod 8 = 3`！）**。
   验证数据桶形移位（L553）：
   ```systemverilog
   ram_wr_cmd_data_int = RAM_DATA_W'({3{m_axi_rdata_int_reg}} >> (AXI_DATA_W - offset_reg*AXI_BYTE_SIZE));
   ```
   因为把 `rdata` 重复 3 份拼成 192-bit 再右移 `(8 - 1) = 7` 字节，等价于在 16 字节行内循环移位 `offset` 字节——所有字节都自动落在了正确的模 16 字节槽位上！
2. **第 0 拍计算有效字节数与段掩码（L578–595）**：
   - 第 0 拍 AXI 读回有效的只有高 `8 - 2 = 6` 个字节（`cycle_byte_count = 6`，即 `D0..D5`）。
   - `start_offset = 11`（二进制 `1011`，段号 `11 >> 3 = 1`）。
   - `{ram_wrap, end_offset} = 11 + 6 - 1 = 16` → **`ram_wrap = 1`，`end_offset = 0`**！
   - `ram_mask_0 = 2'b11 << 1 = 2'b10`（覆盖当前行 Seg 1）；
   - `ram_mask_1 = 2'b11 >> (2 - 1 - 0) = 2'b01`（覆盖下一行 Seg 0）。
   - 因为 `ram_wrap == 1`，`ram_mask = ram_mask_0 | ram_mask_1 = 2'b11`（同时写两段！），且 `ram_wr_cmd_be_int`（L545）采用按位**或**：`('hffff << 11) | ('hffff >> 15) = 16'b1111_1000_0000_0001`（Seg1 字节 11..15 有效，Seg0 字节 0 有效）。
   - 看 L547–552：对于 `ram_mask_1[0]=1` 的 Seg 0，写地址自动 `+1` 变为 **`Row 0x201`**；而 Seg 1 保持 **`Row 0x200`**！
3. **第 1 拍**：`addr_next` 推进 `+6` 变为 `0x2011`（`Row 0x201`，偏移 `1`），`op_count` 剩 4 字节（`D6..D9`），`start_offset=1, end_offset=4, ram_wrap=0`，`ram_mask = 2'b01`，单拍写入 `Row 0x201` Seg 0 的字节 1..4，搬运完成！

---

### 5.2 [taxi_dma_if_axi_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_rd.sv)（L18–1030）与 [taxi_dma_if_axi_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_wr.sv)（L18–1149）

#### 环形操作表 `OP_TBL` 与乱序 ID 处理
在直通式 DMA 中，不同请求必须排队串行；而分段式引擎内部维护了一张 **`OP_TBL_SIZE` 项环形操作表（默认 32 项）**：
- **Tag 即 AXI ID**：每拆出一个合法的 4KB/Burst 子请求，就从 `op_tbl_start_ptr_reg` 分配一个 `op_tag`，并直接将该 `op_tag` 作为 `m_axi_rd.arid` / `m_axi_wr.awid` 发出！
- **乱序接收 + 顺序提交（`USE_AXI_ID = 1`）**：
  - 在 `taxi_dma_if_axi_rd` 中，当从机乱序返回 `m_axi_rd.rid` 时，状态机直接用 `rid` 查表取出对应的 `ram_sel`/`ram_addr`/`offset` 把数据就地写入 RAM（注意当 `USE_AXI_ID=1` 且 `R` 通道多 ID 交织（Interleaving）时，由于状态机按突发切状态，实际要求同一笔 `rid` 的突发内部连续返回或按顺序发，若设 `USE_AXI_ID=0` 则严格按 `op_tbl_read_complete_ptr_reg` FIFO 顺序收）。
  - 写进 RAM 后，`status_fifo` 等待 `out_done` 确认落盘，再置位 `op_tbl_write_complete[ptr]`。
  - **顺序提交指针 `op_tbl_finish_ptr_reg`（L777–793）**：即使 Tag 3 比 Tag 1 先写完 RAM，`op_tbl_finish_ptr_reg` 也只在队首指针所在项的 `op_tbl_write_complete == 1` 时才步进释放表项，遇到 `op_tbl_last == 1` 时统一拉高 `rd_desc_sts.sts_valid`！这样既享受了多 ID 并发带宽，又向软件/上层保证描述符状态按请求序回收。
- **`error_a` / `error_b` 翻转位技巧（L890, L900, L781）**：
  因为 `op_tbl_error_code` 是分布在分布式 RAM 里的数据，如果要对每个表项在复位或启动时清零，单写端口会与完成写路径冲突。Taxi 的解法极为巧妙：**给每个表项配两个单 bit 标志 `error_a` 和 `error_b`**：
  - 启动新任务时令 `error_a[ptr] <= error_b[ptr]`（两者相等表示“无错”）；
  - 中途出错时由另一处写口将 `error_b[ptr] <= !error_a[ptr]`（两者不等表示“有错”）；
  - 提交时只需比较 `error_a != error_b` 即可判断是否出错，**彻底消除了双处写同一存储阵列的综合冲突**！

#### `taxi_dma_if_axi_wr.sv` 的三级流水与 `IMM_EN` 旁路
- **三级流水**：`req_state`（拆突发 + 填 `OP_TBL`） → `read_state`（计算每拍需要读取的 `read_ram_mask`，把掩码压入 `mask_fifo` 并向分段 RAM 发读命令） → `axi_state`（读 `mask_fifo` 与 `OP_TBL`，凑齐 `rd_resp_valid` 后对齐移位吐出 `WDATA`/`WSTRB`/`WLAST`）。
- **立即数写旁路（`IMM_EN=1 && req_imm_en=1`）**：
  - `read_state` 不拉高 `ram_rd_cmd_valid`（L629），只往 `mask_fifo` 压入全零掩码 `0`（L636）；
  - `axi_state` 看到 `ram_mask_reg == 0` 时无需等 RAM 数据（`(0 & ~rd_resp_valid) == 0` 恒成立），直接将 `{2{RAM_DATA_W'(axi_imm_reg)}}` 送入移位器写出（L786）！
- **零长度描述符支持（`req_len == 0`）**：两个模块均会把 `zero_len` 置 1 并转为 1 字节的哑突发（`axi_wr` 写掩码强制全 `'0`，L755；`axi_rd` 丢弃读回数据不写 RAM，L609），确保仍能正常走完协议与状态回传。

> [!CAUTION]
> **源码排雷（[taxi_dma_if_axi_wr.sv L391](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_wr.sv#L391) 信号名笔误！）**：
> 在 L391 行统计信号赋值中写成了：
> ```systemverilog
> stat_wr_tx_stall_next = (m_axi.awvalid && !m_axi.awready) || (m_axi.wvalid && !m_axi.wready);
> ```
> 本模块声明的接口端口名是 **`m_axi_wr`**，根本没有 `m_axi`！
> **为什么 `make` 仿真和 `pytest` 竟然编译通过了？** 因为在配套的 `test_taxi_dma_if_axi_wr.sv` 和 `test_taxi_dma_if_axi.sv` 中，Testbench 顶层恰好把接口实例命名为 `taxi_axi_if m_axi();`，触发了 SystemVerilog 的**向上层次名解析（Upward Name Resolution）**，让 `uut` 内部的 `m_axi.awvalid` 意外链接到了父模块 TB 的 `m_axi` 实例！一旦放到自己工程的顶层（假如你把接口命名为 `axi_bus`），综合/仿真会立刻报 `Cannot find symbol 'm_axi'` 报错！工程集成时务必改为 `m_axi_wr.awvalid` 等。

---

## 第六章：模块精讲四 —— Xilinx UltraScale(+) PCIe 高性能 DMA 引擎

[taxi_dma_if_pcie_us_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_rd.sv)（1,978 行）与 [taxi_dma_if_pcie_us_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_wr.sv)（1,416 行）直接对接 Xilinx UltraScale / UltraScale+ PCIe Hard IP 的 **RQ（Requester Request）** 和 **RC（Requester Completion）** AXI-Stream 通道，支持 **64 / 128 / 256 / 512-bit** 全系列总线位宽（`USER_W` 对应 60/62/137 及 75/161）。

### 6.1 [taxi_dma_if_pcie_us.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us.sv)（L18–307）：级联共享 RQ 通道与 `SEQ_NUM` 分区

UltraScale(+) 硬核只有**一条**共享的 `m_axis_rq` 发送通道，但 DMA 读（发 `MRd`）和 DMA 写（发 `MWr`）都要往外发请求。Taxi 没有外挂独立 AXIS Mux，而是把**读实例 `rd_inst` 的 `m_axis_rq` 串接给写实例 `wr_inst` 的 `s_axis_rq`（L166, L245）**，让写实例内部自带 TLP 边界仲裁透传读请求！

**为什么双通道不会抢同一个硬件序列号反馈（`s_axis_rq_seq_num`）？**
- Xilinx 硬核把 `seq_num` 通过 `tuser` 送入，发完包后从 `s_axis_rq_seq_num_0/1` 原样吐回。
- **Taxi 的 MSB 分区魔法（L139, L473, L817/829）**：
  - 将 `RQ_SEQ_NUM_W` 最高位定义成 `SEQ_NUM_FLAG`（6-bit 下为 `6'b100000`）。
  - **读实例 `rd_inst`**：发包时 `seq_num` 最高位固定为 **`0`**；反馈口只认 `(seq_num & SEQ_NUM_FLAG) == 0` 的脉冲！
  - **写实例 `wr_inst`**：发包时把 `seq_num | SEQ_NUM_FLAG` 最高位强制置 **`1`**；反馈口只认 `(seq_num & SEQ_NUM_FLAG) != 0` 的脉冲！
  - 用 1 个 bit 就把同一条共享反馈总线完美拆成互不干扰的两半！

---

### 6.2 [taxi_dma_if_pcie_us_rd.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_rd.sv)（L18–1978）：五大致命工程难题的优雅解法

1. **128B RCB 对齐 + 4KB + MRRS 三重拆分（L590–649）**：
   - 不同于 AXI 只拆 4KB，当大读请求超过 `max_rd_req_size` 时，L637–647 刻意用 `req_pcie_addr_reg[6:0]` 把拆出来的每笔 `MRd` 起始/结束边界对齐到 **128 字节 RCB 边界**，这样 Root Complex 回包时可以规整地拆成整片 128B/64B Completion，大幅简化流控和效率。
2. **两级 Tag 池（`op_tag` × `pcie_tag`）与上电自灌池（L476–550 & L1554–1558）**：
   - `op_tag`（`OP_TAG_W` 位）：追踪“整个描述符请求”或“当前并发读片段”。
   - `pcie_tag`（最多 256 个）：**动态双池管理**！`pcie_tag_fifo_1` 存放 Tag `0..31`（基础 5-bit Tag），`pcie_tag_fifo_2` 存放 Tag `32..255`（扩展 8-bit Tag）。只有当 `ext_tag_en == 1` 时（L885），才允许从 `fifo_2` 取用扩展 Tag！
   - 复位释放后，内部计数器 `init_count_reg` 自动耗时 `max(PCIE_TAG_CNT, OP_TBL_SIZE)` 个周期把所有空闲 Tag 灌入对应 FIFO（`init_done_reg` 拉高前 `rd_desc_req.req_ready` 保持为 0）。
3. **尾地址减法寻址法（为什么存储 `ram_end_addr` 而不是 `ram_start_addr`？L663, L999）**：
   - 一笔 512B 的 `MRd` 可能被主机拆成 4 个 128B `CplD` 返回，甚至中途如果协议允许还可以按 RCB 乱序返回！如果我们在 `pcie_tag_table` 里存起始地址，那么每次收到一个分片就得根据已收字节数更新表项——万一前面还没处理完下一包又到就会出现写后读冒险。
   - **PCIe Completion 协议神助攻**：每个 `CplD` 包头里都自带 **`Byte Count`（从本包首字节开始算，本次读请求总共还剩多少字节没发完！）**！
   - 于是 Taxi 在发 `MRd` 时直接往 `pcie_tag_table_ram_addr[tag]` 里写入**本次读请求在 RAM 中的结束尾地址** `req_ram_addr_reg + req_tlp_count`（L663）！
   - 收到任何分片 `CplD` 时，**只读不写** `pcie_tag_table`，一行减法直接算出本分片精确的写入 RAM 起始地址（L999）：
     ```systemverilog
     addr_next = pcie_tag_table_ram_addr[pcie_tag_next] - RAM_ADDR_W'(byte_count_next);
     ```
     哪怕某笔 `MRd` 的 4 个分片完全乱序到达，每个分片都能各自独立算出分毫不差的 RAM 地址直接落盘！
4. **64-bit vs 128/256/512-bit RC 报文解析差异（L966–1350）**：
   - UltraScale+ RC 通道头固定 **3 DW（12 字节）**：
     - **64-bit 模式**：Header 占满第 0 拍（DW0~1）和第 1 拍的低 DW（DW2，含 `tag`），Data 从第 1 拍的高 32-bit（DW3）开始，需要 `TLP_STATE_IDLE` → `TLP_STATE_HEADER` 两拍才能拿齐 `tag` 和 `offset`（注意 L1223：`offset_next = addr_next - (4 + lower_addr[1:0])`）。
     - **128/256/512-bit 模式**：3 DW Header + 首批 Payload 全部在 **第 0 拍**（`TLP_STATE_IDLE`）同时到达，`offset_next` 减去 `12` 字节头长（L1002），单拍即可开始写入分段 RAM！
5. **乱序 Tag → 乱序或并发回收？看 `op_tbl_rd_count_start` vs `finish`（L1508 & L1716–1738）**：
   - 注意对比 `dma_if_axi_rd` 与 `dma_if_pcie_us_rd` 的差异：在 `dma_if_pcie_us_rd` 中，每收到一个 `op_tag` 所属的某个 `pcie_tag` 全部 `CplD`（`final_cpl`），就令 `op_tbl_rd_count_finish[op_tag]` 加 1（利用双指针相等对比与 `rd_init_a/b` 翻转位实现免清零计数！）；当 `op_tbl_rd_commit[op_tag] == 1`（所有 `MRd` 都发完了）且 `count_start == count_finish`（所有 `CplD` 都写完 RAM 了）时，**该 `op_tag` 立刻就能发 `rd_desc_sts.sts_valid`**——也就是说不同 `op_tag` 之间允许乱序完成并回传描述符状态（依靠 `sts_tag` 区分）。
6. **完备的 PCIe 异常处理（L1066–1129 & L1254–1317）**：
   - 非活跃 Tag（意外 Completion）→ `stat_err_cor`（Advisory Non-Fatal），丢弃 TLP；
   - `RC_ERR_MISMATCH`（格式/TC/Attr 不匹配，畸形包）→ `stat_err_uncor`，丢弃 TLP；
   - `RC_ERR_POISONED` / `RC_ERR_BAD_STATUS`（UR/CA）→ `stat_err_cor`，记录对应 `DMA_ERR_*` 并释放 Tag 报错；
   - `RC_ERR_TIMEOUT` → `stat_err_uncor`，记录 `DMA_ERR_TIMEOUT`；`RC_ERR_FLR` → 仅记录 `DMA_ERR_PCIE_FLR` 不触发 `stat_err`。

---

### 6.3 [taxi_dma_if_pcie_us_wr.sv](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_wr.sv)（L18–1416）：四级 FSM 与 RQ 合并

- **RQ 通道位宽对齐黑科技（L459–463 & L904–905）**：
  - 在 **64/128-bit** 模式下，UltraScale+ RQ 接口的 `MWr` 4-DW Header（16 字节）需要 2 拍（64b）或 1 拍（128b）单独发送，之后再进入 `TLP_OUTPUT_STATE_PAYLOAD` 发数据；
  - 而在 **256/512-bit** 模式下，UltraScale+ **非 straddle 模式**要求第 0 拍低 128-bit 放 Header、**高位紧接着放 Payload 的前 16B/48B**！因此 L460 预先把 `offset` 多加了 `16` 字节，在 `TLP_OUTPUT_STATE_IDLE`（L897–921）直接用 `{tlp_payload_data_reg[...:128], tlp_header_data_reg}` 把包头与首段载荷拼成同一拍发射！
- **多层级流控（L994 & L1251）**：
  - `TX_FC_EN=1` 时检查硬核信用 `pcie_tx_fc_ph_av > 4` 且 `pcie_tx_fc_pd_av > (max_payload_size_dw_reg >> 1)`；
  - `RQ_SEQ_NUM_EN=1` 时检查在途发射包数 `active_tx_count_av_reg < TX_LIMIT`，直到硬核从 `s_axis_rq_seq_num_0/1` 吐回带有 `SEQ_NUM_FLAG` 的序列号才释放 `op_tbl` 并拉高 `wr_desc_sts.sts_valid`。

---

### 6.4 全库 5 处源码排雷与工程集成注意事项汇总表

| 序号 | 模块与位置 | 真实问题现象 | 影响与应对建议 |
| :---: | :--- | :--- | :--- |
| **1** | [taxi_dma_psdpram_async.sv L110](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_psdpram_async.sv#L110) | `rd_cmd_ready` 写成了 `&rd_resp_valid_pipe_reg != 0`（应为 `== 0`） | 下游反压时必卡死/溢出；TB 因 `set_backpressure_generator` 为 `pass` 漏检。**使用前必须改为 `== 0`** |
| **2** | [taxi_dma_if_axi_wr.sv L391](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_axi_wr.sv#L391) | 写了 `m_axi.awvalid` / `m_axi.wvalid`（本模块端口叫 `m_axi_wr`） | 仅靠 TB 恰好有同名 `m_axi` 向上解析蒙混过关；实际集成换名即编译报错。**需改为 `m_axi_wr.*`** |
| **3** | [taxi_dma_if_pcie_us_rd.sv L387–393, L418](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_rd.sv#L387-L393) | ① `inc/dec_active_cplh/d_fc_count` 声明了但未驱动（`CPLH/D_FC_LIMIT` 门控形同虚设）；② `stat_rd_req_timeout_next` 未驱动（超时尚未实现） | 完成包信用流控与读请求硬超时计数目前为预留框架；需靠足够大的硬核 RC Buffer 或外围看门狗兜底 |
| **4** | [taxi_dma_if_pcie_us_wr.sv L333–344, L106](file:///home/chenye/learning/taxi/src/dma/rtl/taxi_dma_if_pcie_us_wr.sv#L333-L344) | ① `stat_wr_op_*`/`stat_wr_req_*` 的 `*_next` 均未在 `always_comb` 赋值（恒为 0）；② 提取了 `IMM_EN`/`IMM_W` 但主数据通路未接入立即数写 | 若业务需要向 Host 发 PCIe 立即数写或采集写统计信号，需参照 `taxi_dma_if_axi_wr` 自行补全 |
| **5** | `axi_dma_rd/wr`, `dma_if_axi_rd/wr`, `axi_dma_wr` | ① 突发上限计算用了 `AXI_MAX_BURST_LEN` 而非取小后的 `AXI_MAX_BURST_LEN_INT`；② `axi_dma_wr` / `client_axis_sink` 的 `abort` 端口未连入逻辑 | 配置参数时保证 `AXI_MAX_BURST_LEN <= m_axi.MAX_BURST_LEN`；切勿依赖 `abort` 端口热中止流 |

---

## 第七章：真实仿真实战手册（全部 12 个 Testbench 实测跑通与波形观测指南）

### 7.1 仿真环境与测试平台架构解析

`src/dma/tb/` 下共有 **12 个独立可运行的 Cocotb 测试平台**，覆盖了底层 RAM、客户端、直通式 AXI/CDMA、分段式 AXI 以及 UltraScale+ PCIe DMA 全部核心模块。测试架构核心如下：
1. **自定义分段 RAM BFM（[dma_psdp_ram.py](file:///home/chenye/learning/taxi/src/dma/tb/dma_psdp_ram.py)）**：
   - 在 Python 侧模拟多段 `PsdpRam` 从机模型（及测试 RAM 自身用的 `PsdpRamMasterWrite/Read`），支持任意 `SEGS`、随机 `pause` 反压，并自动把多段零散字节写入合并还原成连续 `Memory` 视图供 `assert` 比对。
2. **`cocotbext-axi` & `define_stream`**：
   - 使用 `AxiRam` 模拟外部 AXI4 主存、`AxiStreamSource`/`Sink` 驱动用户流，并通过 `define_stream` 动态构造 `DescSource`（下发描述符）与 `DescStatusSink`（采样 `sts_valid`）。
3. **`cocotbext-pcie`（`RootComplex` + `UltraScalePlusPcieDevice`）**：
   - 在 `taxi_dma_if_pcie_us*` 的 TB 中实例化完整的 Xilinx UltraScale+ 行为级模型，自动生成 `s_axis_rq_seq_num`、跟踪 `pcie_tx_fc_*` 信用、生成带 `CplD` 或错误状态（`UR`/`CA`/Poisoned/Timeout/FLR）的 `s_axis_rc` 报文！
4. **地狱级握手压力测试**：所有用例均通过 `@cocotb.parametrize` 组合注入 `idle_inserter=cycle_pause` 和 `backpressure_inserter=cycle_pause`（`[1, 1, 1, 0]` 周期性停顿）。

#### 本地实测仿真环境
- **Python / Cocotb / Pytest**：`.venv` 环境下 `Python 3.14.4`、`cocotb 2.1.0`、`cocotb-test 0.3.0`、`cocotbext-axi 0.1.28`、`cocotbext-pcie 0.2.16`、`pytest 9.2.0`。
- **仿真器**：`.venv/bin/verilator` 为 **Verilator 5.050**（注意系统 `/usr/bin/verilator` 版本较旧，运行前务必把 `.venv/bin` 置于 `PATH` 最前面）。

---

### 7.2 全部 12 组仿真原样实测结果汇总表

以下全部 **12 组** `Makefile` 仿真（以及 `pytest` 256-bit 参数化验证）均已在本地开启 `WAVES=1` 实测跑通（**全部 `FAIL=0, SKIP=0`，exit code 0**），并在对应目录生成了可用于 `gtkwave` 观察的 `dump.fst` 波形文件：

| DUT / Testbench | 实测命令（均在对应 `tb/<dut>` 目录，前加 `PATH="/home/chenye/learning/taxi/.venv/bin:$PATH"`） | 实测结果与耗时 | 核心覆盖点 | 波形产物与实测大小 |
| :--- | :--- | :--- | :--- | :--- |
| **taxi_dma_psdpram** | `make SIM=verilator WAVES=1` | **12/12 PASS**（2,186,620 ns / 107.57 s） | 64KB 2-seg RAM 边界读写、反压、16 协程并发压力测试 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_psdpram/dump.fst) (**352 KB**) |
| **taxi_dma_psdpram_async** | `make SIM=verilator WAVES=1` | **12/12 PASS**（2,329,760 ns / 112.61 s） | 10ns vs 11ns 异步双时钟读写、反压暂停、16 协程并发压力测试 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_psdpram_async/dump.fst) (**495 KB**) |
| **taxi_dma_client_axis_source** | `make SIM=verilator WAVES=1` | **4/4 PASS**（51,128 ns / 1.61 s） | 128b RAM → 64b AXIS 全偏移读、`tkeep`/`tlast`/`tid` 透传 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_client_axis_source/dump.fst) (**69 KB**) |
| **taxi_dma_client_axis_sink** | `make SIM=verilator WAVES=1` | **4/4 PASS**（312,356 ns / 10.52 s） | 64b AXIS → 128b RAM、长短帧差 `diff in [-8..8]`、截断与丢弃、`sts_len` | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_client_axis_sink/dump.fst) (**339 KB**) |
| **taxi_axi_dma** | `make SIM=verilator WAVES=1` | **8/8 PASS**（1,848,900 ns / 26.23 s） | 32b AXI/AXIS、`UNALIGNED_EN=1` 跨 4KB 边界、短补零拍/长丢弃 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_axi_dma/dump.fst) (**1.1 MB**) |
| **taxi_axi_cdma** | `make SIM=verilator WAVES=1` | **4/4 PASS**（5,043,850 ns / 78.92 s） | 32b AXI Mem-to-Mem 读写全偏移组合、`bubble_cycle` 与双侧跨 4KB | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_axi_cdma/dump.fst) (**2.2 MB**) |
| **taxi_dma_if_axi** | `make SIM=verilator WAVES=1` | **12/12 PASS**（1,731,940 ns / 53.05 s） | 64b AXI + 128b 2-seg RAM 读写、全偏移跨 4KB、`IMM_EN=1` 立即数写 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_axi/dump.fst) (**1.4 MB**) |
| **taxi_dma_if_axi_rd** | `make SIM=verilator WAVES=1 OFFSET_GROUP=0` | **4/4 PASS**（2,612,650 ns / 63.66 s） | 64b AXI Read → 128b RAM 任意双侧偏移组合、`USE_AXI_ID=1` | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_axi_rd/dump.fst) (**1.4 MB**) |
| **taxi_dma_if_axi_wr** | `make SIM=verilator WAVES=1 OFFSET_GROUP=0` | **8/8 PASS**（2,384,650 ns / 61.84 s） | 128b RAM → 64b AXI Write 任意双侧偏移组合 + 立即数写 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_axi_wr/dump.fst) (**1.3 MB**) |
| **taxi_dma_if_pcie_us** | `make SIM=verilator WAVES=1` | **12/12 PASS**（563,800 ns / 43.73 s） | 64b US+ RQ/RC 读写、128B RCB/4KB 拆分、UR/CA/Poisoned/Timeout 错误 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_pcie_us/dump.fst) (**1.2 MB**) |
| **taxi_dma_if_pcie_us_rd** | `make SIM=verilator WAVES=1 PCIE_OFFSET=0` | **4/4 PASS**（248,432 ns / 15.23 s） | 64b US+ 读、`ram_offset` 0..16 全遍历、PCIe 异常 Completion 错误注入 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_pcie_us_rd/dump.fst) (**539 KB**) |
| **taxi_dma_if_pcie_us_wr** | `make SIM=verilator WAVES=1 PCIE_OFFSET=0` | **2/2 PASS**（271,340 ns / 14.40 s） | 64b US+ 写、`ram_offset` 0..16 全遍历、流控信用与 `seq_num` 回收 | [dump.fst](file:///home/chenye/learning/taxi/src/dma/tb/taxi_dma_if_pcie_us_wr/dump.fst) (**361 KB**) |

#### `pytest` 多位宽参数化实测与提速技巧
各个 TB 的 `.py` 脚本还通过 `@pytest.mark.parametrize` 扫描 128/256/512-bit 等多位宽组合（如 256-bit PCIe 的 Header+Payload 首拍合并）。实测 256-bit `taxi_dma_if_pcie_us`（`RAM_DATA_W=512`, 2-seg × 256b）：
```bash
source /home/chenye/learning/taxi/.venv/bin/activate
WAVES=1 pytest "src/dma/tb/taxi_dma_if_pcie_us/test_taxi_dma_if_pcie_us.py::test_taxi_dma_if_pcie_us[256]" -v
# 实测结果：1 passed in 46.84s
```

> [!TIP]
> **实测仿真三大提速与避坑技巧**：
> 1. **善用分片环境变量避免长扫等待**：`taxi_dma_if_axi_rd/wr` 与 `taxi_dma_if_pcie_us_rd/wr` 内部嵌套了 `length × pcie/axi_offset × ram_offset` 三重循环，全量运行极耗时；学习时像上面一样加上 **`OFFSET_GROUP=0`** 或 **`PCIE_OFFSET=0`** 即可在几十秒内完成核心偏移回归。
> 2. **快速覆盖默认总线位宽**：例如想直接在 `Makefile` 里体验 512-bit UltraScale+ PCIe（4 段 256-bit RAM），直接覆盖参数：`make SIM=verilator WAVES=1 PARAM_AXIS_PCIE_DATA_W=512`（`Makefile` 会自动换算 `RQ_USER_W=137`、`RC_USER_W=161`、`RAM_SEGS=4`）。
> 3. **同一目录混用 `make WAVES=1` 与 `pytest`**：若先跑过 `make WAVES=1`（会在 `sim_build/` 下生成带 `-DVM_TRACE_FST=1` 的 `verilator.o`），再运行 `pytest` 时**务必同样加上 `WAVES=1`**（或先清理 `sim_build/`），否则会报 `undefined reference to VerilatedFst` 链接错误。

---

### 7.3 GTKWave 波形实战观察手册

下面 5 个实战案例的路径与信号名均已对照各 `test_*.sv` 顶层源码逐一核验，可直接用 `gtkwave` 打开对应 `dump.fst` 添加信号观察：

#### 实战一：看懂直通 AXI DMA 的非对齐 `bubble_cycle`、补零与丢弃（`taxi_axi_dma`）
- **打开命令**：`gtkwave src/dma/tb/taxi_axi_dma/dump.fst &`
- **推荐信号**：
  - 顶层接口：`test_taxi_axi_dma.wr_desc`, `s_axis_wr_data`, `rd_desc`, `m_axis_rd_data`, `m_axi` (`awvalid`, `awaddr`, `awlen`, `wvalid`, `wdata`, `wstrb`, `wlast`, `bvalid`, `arvalid`, `araddr`, `arlen`, `rvalid`, `rdata`, `rlast`)
  - 写核心（`test_taxi_axi_dma.uut.axi_dma_wr_inst`）：`state_reg`, `offset_reg`, `shift_axis_extra_cycle_reg`, `active_count_reg`
  - 读核心（`test_taxi_axi_dma.uut.axi_dma_rd_inst`）：`axi_state_reg`, `axis_state_reg`, `offset_reg`, `bubble_cycle_reg`, `save_axi_rdata_reg`
- **波形现象对照**：
  1. 在写测试前半段（`diff = -1` 或 `-2`，即输入流比描述符短），找一次 `state_reg` 从 `STATE_WRITE (2)` 跳到 `STATE_FINISH_BURST (3)` 的瞬间：可以看到 `m_axi.wvalid` 仍在继续发拍到 `wlast=1`，但期间 **`m_axi.wstrb` 变为了全 `4'h0`**，保证绝不写坏目的内存后续数据；而最后 `wr_desc.sts_len` 精准等于真实流长度！
  2. 在 `diff = +1` 或 `+8`（输入流更长）时，观察 `state_reg` 进入 `STATE_DROP_DATA (4)`：`s_axis_wr_data.tready` 拉高把剩余流吸干直到 `tlast=1`，但 AXI `W` 通道早已停止。
  3. 切换到波形后半段 `run_test_read`：找一个 `offset_reg != 0` 的突发，观察 `bubble_cycle_reg == 1` 的第一拍收到 `m_axi.rvalid` 时将其锁进 `save_axi_rdata_reg`，`m_axis_rd_data.tvalid` 保持低电平空等 1 拍，从第 2 拍开始连续拼接吐出！

#### 实战二：看懂双端 4KB 拆分与双端非对齐移位（`taxi_axi_cdma`）
- **打开命令**：`gtkwave src/dma/tb/taxi_axi_cdma/dump.fst &`
- **推荐信号**：
  - 接口：`test_taxi_axi_cdma.dma_desc`, `m_axi`
  - 内部（`test_taxi_axi_cdma.uut`）：`read_state_reg`, `axi_state_reg`, `read_addr_reg`, `write_addr_reg`, `axi_count_reg`, `tr_count_reg`, `offset_reg`, `bubble_cycle_reg`, `first_output_cycle_reg`, `status_fifo_wr_ptr_reg`, `status_fifo_rd_ptr_reg`
- **波形现象对照**：
  - 搜索 `m_axi.awaddr == 16'h9fff` 或 `read_addr_reg == 16'h1fff` 等跨 4KB 边界点（约 `5042 us` 附近）：观察 `read_state_reg` 如何先拆出一笔 `0x9fff` 的 1 字节写请求，同时又拆出一笔跨 `0x1fff -> 0x2000` 的读请求；观察 `bubble_cycle_reg` 仅在 `(src & 3) > (dst & 3)` 时才会拉高！

#### 实战三：看懂 2-seg PSDPRAM 冒泡读流水线与窄流切片（`taxi_dma_psdpram` & `taxi_dma_client_axis_sink`）
- **打开命令**：
  - `gtkwave src/dma/tb/taxi_dma_psdpram/dump.fst &`
  - `gtkwave src/dma/tb/taxi_dma_client_axis_sink/dump.fst &`
- **观察要点**：
  1. 在 `taxi_dma_psdpram` 中展开 `test_taxi_dma_psdpram.dma_ram` 及 `uut` 内的段逻辑：在 `cycle_pause` 期间观察当 `rd_resp_ready[0]==0` 时，`rd_resp_valid_pipe_reg[1:0]` 如何先允许填满第 1 级再填满第 0 级，随后同时拉低 `rd_cmd_ready[0]`。
  2. 在 `taxi_dma_client_axis_sink` 中展开 `test_taxi_dma_client_axis_sink.uut`：观察 64-bit `s_axis_wr_data` 如何交替把 `dma_ram.wr_cmd_valid` 打向段 0（`2'b01`）和段 1（`2'b10`），且 `desc_sts.sts_valid` 严格滞后于最后一拍 `dma_ram.wr_done` 才拉高。

#### 实战四：亲眼验证“零冲突单周期跨段回绕”（`taxi_dma_if_axi`）
- **打开命令**：`gtkwave src/dma/tb/taxi_dma_if_axi/dump.fst &`
- **推荐信号**：
  - 接口：`test_taxi_dma_if_axi.rd_desc`, `wr_desc`, `m_axi`, `dma_ram` (`wr_cmd_valid`, `wr_cmd_addr`, `wr_cmd_be`, `wr_cmd_data`, `rd_cmd_valid`, `rd_cmd_addr`, `rd_resp_data`)
  - 读引擎（`test_taxi_dma_if_axi.uut.dma_rd_inst`）：`req_state_reg`, `axi_state_reg`, `start_offset_reg`, `end_offset_reg`, `ram_wrap_reg`, `ram_mask_reg`, `op_tbl_start_ptr_reg`, `op_tbl_finish_ptr_reg`
  - 写引擎（`test_taxi_dma_if_axi.uut.dma_wr_inst`）：`req_state_reg`, `read_state_reg`, `axi_state_reg`, `axi_imm_en_reg`
- **波形现象对照**：
  1. 在读阶段（`run_test_read`）寻找 `ram_wrap_reg == 1` 的时刻：你会看到在同一拍中，`dma_ram.wr_cmd_valid` 等于 `2'b11`，且 **`dma_ram.wr_cmd_addr[0]` 恰好比 `dma_ram.wr_cmd_addr[1]` 大 1**！两段同时写完 8 字节，无任何气泡。
  2. 拉到波形末尾 `run_test_write_imm`（约 `1715 us` 以后）：观察 `axi_imm_en_reg == 1` 时，`dma_ram.rd_cmd_valid` 全程保持 `2'b00`，而 `m_axi.wdata` 直接写出 `wr_desc.req_imm` 并按非对齐目的地址生成精准的 `m_axi.wstrb`！

#### 实战五：剖析 UltraScale+ PCIe DMA 的 Tag 回收、尾地址减法与异常处理（`taxi_dma_if_pcie_us`）
- **打开命令**：`gtkwave src/dma/tb/taxi_dma_if_pcie_us/dump.fst &`
- **推荐信号**：
  - 接口：`test_taxi_dma_if_pcie_us.m_axis_rq`, `s_axis_rc`, `s_axis_rq_seq_num_0`, `s_axis_rq_seq_num_valid_0`, `rd_desc`, `wr_desc`, `stat_err_cor`, `stat_err_uncor`
  - 读引擎（`test_taxi_dma_if_pcie_us.uut.rd_inst`）：`req_state_reg`, `tlp_state_reg`, `req_pcie_tag_reg`, `pcie_tag_reg`, `byte_count_reg`, `addr_next`, `final_cpl_reg`, `op_tbl_rd_count_start`, `op_tbl_rd_count_finish`
  - 写引擎（`test_taxi_dma_if_pcie_us.uut.wr_inst`）：`tlp_state_reg`, `tlp_output_state_reg`, `tlp_seq_num_reg`, `active_tx_count_reg`
- **波形现象对照**：
  1. 在 `run_test_write` 前半段，观察 `wr_inst` 发出一个 `MWr` 写请求时 `tlp_seq_num_reg` 加上最高位 `SEQ_NUM_FLAG` 后送入 `m_axis_rq.tuser`；紧接着在 `s_axis_rq_seq_num_0` 回传后，`wr_desc.sts_valid` 才拉高。
  2. 在 `run_test_read` 中找一个 1024B 长包：观察 `rd_inst` 如何按 `max_rd_req_size` / 4KB 发出多笔 `MRd`（每笔分配不同 `req_pcie_tag_reg`），以及 `s_axis_rc` 收到多个 `CplD` 分片时，`byte_count_reg` 递减、`addr_next` 实时算出递增的 RAM 写入地址。
  3. 拉到波形最后 `~545 us ~ 564 us` 的 `run_test_read_errors` 区域：亲眼对照 4 种错误（Poisoned / Timeout / UR / CA）如何触发 `stat_err_cor` 或 `stat_err_uncor`，并在 `rd_desc.sts_error` 上精准输出 `4'd9`、`4'd1`、`4'd10`、`4'd11`！

---

## 附录：DMA RTL 常见缩写与关键概念速查表

| 缩写 | 英文全称 | 一句话解释 |
| :--- | :--- | :--- |
| **DMA / CDMA** | Direct Memory Access / Central DMA | 直接内存访问（外设↔主存）与中央 DMA（主存↔主存拷贝） |
| **H2C / C2H** | Host-to-Card / Card-to-Host | 宿主到加速卡（对应本库 **DMA Read**）与加速卡到宿主（对应 **DMA Write**） |
| **PIO** | Programmed Input/Output | CPU 逐字轮询读写外设寄存器的方式（高延迟、低吞吐） |
| **PSDPRAM** | Parallel Simple Dual-Port RAM | 并行分段式伪双口 RAM，通过 `2×` 总线位宽 + 多段独立字节使能消除非对齐冲突 |
| **RMW** | Read-Modify-Write | 读-改-写，传统单宽度 RAM 做非对齐写时被迫采用的低效方案 |
| **SG** | Scatter-Gather | 分散/聚集搬运，用多条物理地址描述符拼装或拆解逻辑连续的大数据包 |
| **BDP** | Bandwidth-Delay Product | 带宽延迟积，决定了填满总线流水线所需的最小并发在途请求数 |
| **OP_TBL** | Operation Table | 操作跟踪表，用环形指针或 Tag 管理并发在途的子请求并在完成时顺序/按序回收 |
| **RCB** | Read Completion Boundary | PCIe 读完成边界（64B 或 128B），控制读请求拆分与 Completion 切分对齐粒度 |
| **MPS / MRRS** | Max Payload Size / Max Read Request Size | PCIe 单次写包最大载荷与单次读请求最大字节数 |
| **RQ / RC** | Requester Request / Requester Completion | Xilinx UltraScale(+) PCIe 硬核作为 DMA 主机端发起请求与接收完成包的两条通道 |
| **BE / `wstrb`** | Byte Enable / Write Strobe | 字节有效掩码，用于实现非 4B/8B 对齐的精确局部字节写入 |
| **Skid Buffer** | 零气泡双缓冲滑动寄存器 | 由 `output` + `temp` 两套寄存器组成，消除 `ready` 反压链上的组合环路并维持 100% 吞吐 |
