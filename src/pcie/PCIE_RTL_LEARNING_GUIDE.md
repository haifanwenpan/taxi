# Taxi PCIe RTL 零基础系统学习与精读指南

> [!NOTE]
> 本文档专为**具备数字逻辑/SystemVerilog 基础、但缺乏 PCIe 协议与 FPGA 高速总线背景**的工程师编写，围绕 `/home/chenye/learning/taxi/src/pcie` 下的开源 PCIe RTL 设计展开。文档包含**零基础 PCIe 协议速成**、**全部 12 个 RTL 文件的全景索引与逐行源码精读**、**真实源码隐患排雷**，以及在本地环境中**实测跑通的全部 6 组 Cocotb + Verilator 仿真与 GTKWave 波形观测手册**。

---

## 目录与四阶段学习路线图

`src/pcie/rtl/` 共有 12 个 SystemVerilog 文件（总计 4,664 行代码），它们不是一个从 PHY 到事务层的完整 PCIe IP，而是一套**紧贴 FPGA 工程实战的 PCIe Endpoint（端点）事务层外设与硬核桥接组件库**。推荐按以下四阶段循序渐进学习：

1. **阶段一：PCIe 协议基础 + 通用 TLP 接口与最简 BAR→AXI-Lite 桥**
   - 先吃透第一章的 TLP 报文头、Posted/Non-Posted、Tag 保序与 Byte Enable 规则。
   - 精读：[taxi_pcie_tlp_if.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_tlp_if.sv) → [taxi_pcie_axil_master_minimal.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master_minimal.sv)
2. **阶段二：多 DW 突发拆分、128B RCB 分片与 Xilinx UltraScale(+) 原生 CQ/CC 桥接**
   - 对比通用分片接口与 Xilinx 硬核内嵌 Descriptor 接口的差异，攻克宽拍切片/拼拍与 Zero-Bubble Skid Buffer。
   - 精读：[taxi_pcie_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master.sv) → [taxi_pcie_us_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_axil_master.sv)
3. **阶段三：PCIe 中断体系（MSI-X 控制器、硬件中断限流合并、UltraScale MSI）**
   - 理解“写内存即发中断”的本质、MSI-X Table/PBA 双口组织、跳步扫描以及 17-bit 时间轮回绕安全比较算法。
   - 精读：[taxi_pcie_msix_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_msix_axil.sv) / [taxi_pcie_msix_apb.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_msix_apb.sv) → [taxi_irq_rate_limit.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_irq_rate_limit.sv) → [taxi_pcie_us_msi.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_msi.sv)
4. **阶段四：UltraScale 配置空间管理与带外 VPD/VSEC 寄存器访问**
   - 掌握配置空间 Capability 链表、SR-IOV PF/VF 枚举读取以及无需 BAR 驱动的带外 Flash 烧录通道。
   - 精读：[taxi_pcie_us_cfg.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_cfg.sv) → [taxi_pcie_us_vpd.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vpd.sv) → [taxi_pcie_us_vsec_apb.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_apb.sv) / [taxi_pcie_us_vsec_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_axil.sv)

---

### `src/pcie/rtl` 全量 12 个文件分类索引表

| 所属层次 | 文件名（可点击） | 行数 | 接口体系 | 核心职责 | 是否有配套 TB |
| :--- | :--- | :---: | :--- | :--- | :---: |
| **通用事务接口** | [taxi_pcie_tlp_if.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_tlp_if.sv) | 74 | `taxi_pcie_tlp_if` | Header 与 Data 解耦的通用多段 TLP 流接口定义 | 被多 TB 共用 |
| **通用 BAR 桥** | [taxi_pcie_axil_master_minimal.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master_minimal.sv) | 680 | TLP ↔ AXI-Lite | 极简 BAR→AXIL 桥（仅支持 1DW 对齐读写，含保序 FIFO） | [有](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_axil_master_minimal/test_taxi_pcie_axil_master_minimal.py) |
| **通用 BAR 桥** | [taxi_pcie_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master.sv) | 1022 | TLP ↔ AXI-Lite | 全功能 BAR→AXIL 桥（多 DW 拆分/拼拍、128B RCB 分片） | [有](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_axil_master/test_taxi_pcie_axil_master.py) |
| **US(+) BAR 桥** | [taxi_pcie_us_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_axil_master.sv) | 829 | US CQ/CC ↔ AXI-Lite | 直连 Xilinx UltraScale(+) 硬核 CQ/CC（64~512b，含 IO 读写） | [有](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_us_axil_master/test_taxi_pcie_us_axil_master.py) |
| **中断控制器** | [taxi_pcie_msix_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_msix_axil.sv) | 508 | AXIL + AXIS → TLP | MSI-X 中断发生器（AXI-Lite 配表，内建 Table + PBA 与跳步扫描） | [有](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_msix_axil/test_taxi_pcie_msix_axil.py) |
| **中断控制器** | [taxi_pcie_msix_apb.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_msix_apb.sv) | 460 | APB + AXIS → TLP | MSI-X 中断发生器（APB 配表版，供低面积控制总线使用） | [有](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_msix_apb/test_taxi_pcie_msix_apb.py) |
| **中断限流器** | [taxi_irq_rate_limit.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_irq_rate_limit.sv) | 253 | AXIS → AXIS | 每向量独立冷却计时器，合并突发中断防中断风暴 | [有](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_irq_rate_limit/test_taxi_irq_rate_limit.py) |
| **US(+) MSI 垫片** | [taxi_pcie_us_msi.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_msi.sv) | 149 | US `cfg_interrupt_msi_*` | 将 32-bit 脉冲中断仲裁、屏蔽并握手送入 UltraScale 硬核 MSI | 见 `cndm` 集成 |
| **US(+) 配置管理** | [taxi_pcie_us_cfg.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_cfg.sv) | 164 | US `cfg_mgmt_*` | 周期轮询 PF/VF 的 Device Control，输出 `ext_tag_en`/`mps`/`mrrs` | 见 `cndm` 集成 |
| **US(+) 带外 VPD** | [taxi_pcie_us_vpd.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vpd.sv) | 160 | US `cfg_ext_*` → APB | 在配置空间注入 VPD Capability（32KB 地址空间，支持 Flash 烧录） | 见 `pyrite` 集成 |
| **US(+) 带外 VSEC** | [taxi_pcie_us_vsec_apb.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_apb.sv) | 179 | US `cfg_ext_*` → APB | 在扩展配置空间注入 VSEC（2GB 地址空间 + 字节写使能 → APB） | 见 `pyrite` 集成 |
| **US(+) 带外 VSEC** | [taxi_pcie_us_vsec_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_axil.sv) | 186 | US `cfg_ext_*` → AXIL | 在扩展配置空间注入 VSEC（→ AXI-Lite；*注：源码含 2 处拷贝笔误*） | 见第四章排雷 |

### 系统级架构全景图

在典型 FPGA 网卡/加速卡中，上述模块分布在主机和用户逻辑之间的控制面与中断面：

```mermaid
flowchart TB
    Host["主机 Host / Root Complex (CPU + 内存)"] <== "PCIe 链路 (物理层/链路层/TLP)" ==> HIP["FPGA PCIe Hard IP (如 Xilinx UltraScale+ PCIE4)"]

    subgraph CTRL["BAR 控制面 (MMIO / IO 访问 FPGA 内部寄存器)"]
        direction LR
        HIP -- "CQ (Completer Request)" --> US_AXIL["taxi_pcie_us_axil_master"]
        US_AXIL -- "CC (Completer Completion)" --> HIP
        HIP_TLP["其他 PCIe 软核/适配层"] -- "rx_req_tlp (taxi_pcie_tlp_if)" --> AXIL_M["taxi_pcie_axil_master / _minimal"]
        AXIL_M -- "tx_cpl_tlp" --> HIP_TLP
    end

    subgraph IRQ["中断面 (FPGA 主动通知 Host)"]
        direction LR
        DMA_EVT["DMA / MAC 事件脉冲"] --> RL["taxi_irq_rate_limit (限流合并)"]
        RL --> MSIX["taxi_pcie_msix_axil / _apb"]
        MSIX -- "tx_wr_req_tlp (1DW MWr)" --> HIP
        DMA_EVT -. "若用传统 MSI" .-> US_MSI["taxi_pcie_us_msi"]
        US_MSI -- "cfg_interrupt_msi_*" --> HIP
    end

    subgraph CFG["配置与带外通道 (绕过 BAR, 直接走配置空间)"]
        direction LR
        HIP -- "cfg_mgmt_*" --> US_CFG["taxi_pcie_us_cfg (读取 MPS/MRRS/ExtTag)"]
        HIP -- "cfg_ext_*" --> VPD["taxi_pcie_us_vpd / vsec_apb / vsec_axil"]
        VPD -- "APB / AXI-Lite" --> FLASH["QSPI / BPI Flash 烧录器 (pyrite)"]
    end

    US_AXIL -- "m_axil_wr/rd" --> REG["片上寄存器 / MSI-X Table / DMA CSR"]
    AXIL_M -- "m_axil_wr/rd" --> REG
```

---

## 第一章：PCIe 零基础速成（写给 RTL 工程师）

### 1.1 PCIe 拓扑、BDF 寻址与三层协议栈

与以太网“点对点平权发帧”不同，**PCIe（PCI Express）是一个树状分层总线**，所有读写事务都是**内存映射**或**消息路由**的：

1. **树状拓扑角色**：
   - **Root Complex（RC，根复合体）**：位于 CPU/芯片组侧，是整棵 PCIe 树的根节点。所有枚举、BAR 分配、MMIO 读写通常由 RC 发起，同时它也是系统主存（DDR）的门户。
   - **Switch（交换机）**：多口扇出路由节点（类似网络交换机）。
   - **Endpoint（EP，端点设备）**：即我们的 FPGA 加速卡/网卡/NVMe SSD。FPGA 作为 EP，既能**被动接收**主机读写请求（扮演 **Completer**），也能**主动发起** DMA 读写主机内存或发中断（扮演 **Requester**）。
2. **PF 与 VF（SR-IOV 虚拟化）**：
   - 一个物理设备最多可暴露多个 **PF（Physical Function，物理功能）**；开启 SR-IOV 后，每个 PF 下还可虚拟出几十上百个 **VF（Virtual Function，虚拟功能）** 直接透传给虚拟机。
3. **BDF 与 16-bit ID**：
   - PCIe 上每个 Function 都有唯一的 16-bit 硬件身份证（用于 Requester ID / Completer ID 路由返回包）：
     - `ID[15:8]` = **Bus Number**（8 bit，0~255）
     - `ID[7:3]` = **Device Number**（5 bit，0~31）
     - `ID[2:0]` = **Function Number**（3 bit，0~7；ARI 模式下合并为 8-bit Function 号）
   - 注意在 `taxi_pcie_axil_master` 等模块中，外部只需传入 8-bit `bus_num`，再拼上接口侧的 `func_num` 即可组成 16-bit Completer ID。
4. **PCIe 三层协议栈与 FPGA 硬件边界**：

```mermaid
flowchart LR
    APP["用户 RTL 逻辑 (src/pcie/rtl 所在位置)"] <--> TL["事务层 Transaction Layer (组装/解析 TLP, Tag 管理, 保序)"]
    TL <--> DLL["数据链路层 Data Link Layer (LCRC 校验, ACK/NAK 重传, 信用流控 DLLP)"]
    DLL <--> PHY["物理层 Physical Layer (8b/10b 或 128b/130b, LTSSM, SerDes Lane)"]
```

- **FPGA Hard IP 的价值**：Xilinx/Intel 的 PCIe 硬核已经包办了**物理层 + 数据链路层 + 事务层的底层（信用流控、ECRC/LCRC、重传队列、链路训练 LTSSM）**，用户逻辑直接以 **TLP（Transaction Layer Packet，事务层数据包）** 为粒度收发数据。

---

### 1.2 三大地址空间与 BAR 枚举机制

PCIe 设备暴露三类独立地址空间：

| 地址空间 | 典型用途 | 访问方式 | `src/pcie/rtl` 中的处理模块 |
| :--- | :--- | :--- | :--- |
| **Memory Space（内存空间）** | 设备寄存器、片上 SRAM、DMA 缓冲区映射（主流 MMIO） | `MRd` / `MWr` TLP | `taxi_pcie_axil_master*`、`taxi_pcie_us_axil_master`、`taxi_pcie_msix_*` |
| **IO Space（I/O 空间）** | 遗留 x86 `in`/`out` 端口（现代设备极少使用） | `IORd` / `IOWr` TLP | `us_axil_master` 支持；通用 `axil_master*` 返回 **UR** 拒绝 |
| **Configuration Space（配置空间）** | 设备识别（VID/DID）、BAR 分配、Capability 链表、中断使能 | `CfgRd0/1` / `CfgWr0/1` | 硬核内置 + `taxi_pcie_us_cfg` / `vpd` / `vsec_*` 扩展 |

**主机枚举与 BAR（Base Address Register）原理**：
1. 上电时，FPGA 寄存器不知道自己会被分配到主机物理内存的哪个地址。
2. BIOS/OS 枚举扫描每条 Bus，通过 `CfgRd0` 读取设备的 Vendor ID / Device ID，向设备的 **BAR0~BAR5** 写入全 `1`（`0xFFFFFFFF`）再读回，根据低位有多少个不可写的 `0` 判断该 BAR 需要多大空间（例如写全 1 读回 `0xFF000000` 表示需要 16 MB）。
3. OS 给 BAR0 写入分配好的基地址（如 `0xE000_0000`）并置位 Command 寄存器的 `Memory Space Enable`。此后 CPU 访问 `0xE000_0000 + offset` 时，RC 发出对应地址的 `MRd`/`MWr` TLP；FPGA 硬核做 BAR 译码后，把 TLP 送给 `taxi_pcie_axil_master` 转为 AXI-Lite 读写！

---

### 1.3 事务模型：Posted / Non-Posted、Split-Transaction 与保序规则

这是理解 `src/pcie/rtl` 源码架构（尤其是为什么有 `resp_fifo`）的**第一关键**：

1. **三类核心事务传输**：
   - **Posted（已提交/发后不管）**：如 **Memory Write (`MWr`)**、**Message (`Msg`)**。发送端发出去就认为事务结束，**接收端绝不能回传 Completion 包**！
   - **Non-Posted（未提交/需应答）**：如 **Memory Read (`MRd`)**、**IO Read/Write (`IORd`/`IOWr`)**、**Config Read/Write (`CfgRd`/`CfgWr`)**。发起方（Requester）发出请求后，接收方（Completer）**必须回传一个或多个 Completion TLP（`Cpl` 不带数据，或 `CplD` 带读回数据）**。
     - ⚠️ 注意细节：`IOWr`（IO 写）与 `MWr`（内存写）不同，**`IOWr` 是 Non-Posted，写完后必须返回一个无数据的 `Cpl` 包**！这正是 `taxi_pcie_us_axil_master.sv`（L607–621）专门区分 `REQ_MEM_WRITE` 和 `REQ_IO_WRITE` 的原因。
2. **Split-Transaction（分离事务）与 Tag**：
   - PCIe 不像 AXI 那样阻塞等待读返回，而是采用 Split-Transaction：Requester 发完 `MRd` 就释放总线，并在头里塞入一个 **Tag**（标准 **8-bit** 支持 256 个在途读；开启 **Extended Tag** 后为 **10-bit**：`{T9, T8, Tag[7:0]}`，支持 1024 个在途读）。
   - Completer 准备好数据后，把原请求的 `Requester ID` 和 `Tag` 原封不动填回 `CplD` 的报文头，Requester 凭此认出是哪笔读请求的数据回来了。
3. **PCIe 保序规则（Producer-Consumer Ordering）与 `resp_fifo` 的由来**：
   - PCIe 规范强制规定：**同一方向上，在先发出的 Posted 写（`MWr`）尚未在目标端生效前，后发出的 Non-Posted 读（`MRd`）的完成包（`CplD`）绝不能抢在它前面返回！**（典型场景：主机先写一段配置参数到 FPGA，紧接着读一个状态寄存器确认写已生效——如果读越过写先返回，软件会读到旧值。）
   - 因此在 `taxi_pcie_axil_master.sv` 和 `taxi_pcie_axil_master_minimal.sv` 中，你不仅会看到 Read 进入 `resp_fifo`，还会看到 **Write 也被压入 `resp_fifo` 等待 AXI-Lite `bvalid` 写响应完成**，只有前一笔写拿到 `bvalid` 出队，后续读的 `CplD` 才允许发出！

---

### 1.4 TLP 报文头逐位解剖（核心必背）

PCIe TLP Header 长度固定为 **3 DW（12 字节，用于 32-bit 地址或 Completion）** 或 **4 DW（16 字节，用于 64-bit 地址）**。在 Taxi 128-bit `hdr[127:0]` 总线中，**DW0 位于最高位 `[127:96]`（大端网络序映射），DW3 位于最低位 `[31:0]`**：

#### A. Memory Request TLP 头格式（`MRd` / `MWr`）

```text
  127 125 124  120 119 118:116 115 114 113 112 111 110 109:108 107:106 105        96
 +-------+--------+---+-------+---+---+---+---+---+---+-------+-------+-------------+
 |  Fmt  |  Type  |T9 |  TC   |T8 |A2 |LN |TH |TD |EP |A[1:0] |  AT   |  Length(DW) | DW0
 +-------+--------+---+-------+---+---+---+---+---+---+-------+-------+-------------+
  95                  80 79          72 71    68 67    64
 +----------------------+--------------+--------+--------+
 |     Requester ID     |   Tag[7:0]   |Last BE |First BE|                           DW1
 +----------------------+--------------+--------+--------+
  63                                                 34 33:32
 +-----------------------------------------------------+-----+
 |   3DW: Address[31:2]   |   4DW: Address[63:32]            |                       DW2
 +-----------------------------------------------------+-----+
  31                                                  2  1:0
 +-----------------------------------------------------+-----+
 |   3DW: (未使用/填0)    |   4DW: Address[31:2], PH         |                       DW3
 +-----------------------------------------------------+-----+
```

关键字段速记（对照源码 `taxi_pcie_axil_master.sv` L312–340）：
- **`Fmt[2:0]`（`hdr[127:125]`）**：
  - `3'b000` = 3DW 无数据（32 位地址读）
  - `3'b001` = 4DW 无数据（64 位地址读）
  - `3'b010` = 3DW 带数据（32 位地址写）
  - `3'b011` = 4DW 带数据（64 位地址写）
  - 巧记：`Fmt[0]` 表示是否 4DW（64 位地址），`Fmt[1]` 表示是否带 Payload 数据！
- **`Type[4:0]`（`hdr[124:120]`）**：`5'b00000` = Memory Read/Write；`5'b00010` = IO Read/Write；`5'b01010` = Completion；`5'b10xxx` = Message。
- **`Length[9:0]`（`hdr[105:96]`）**：以 **DW（4 字节）** 为单位的载荷长度。**特别注意：全零 `10'd0` 表示 `1024 DW`（4096 字节 = 4KB）！** 所以源码中写为 `{hdr[105:96] == 0, hdr[105:96]}`（11 bit）。
- **`First DW BE[3:0]` 与 `Last DW BE[3:0]`**：因为 PCIe 地址最低两位固定为 `2'b00`（DW 对齐），所以非对齐的字节访问靠这 8 个 Byte Enable 控制首 DW 和尾 DW 中哪几个字节有效。**规定：当 `Length == 1 DW` 时，`Last DW BE` 必须为 `4'b0000`**。
- **`T9` (`hdr[119]`) / `T8` (`hdr[115]`) / `Tag[7:0]` (`hdr[79:72]`)**：共同拼出 10-bit Extended Tag。
- **`TD` (`hdr[111]`) / `EP` (`hdr[110]`)**：分别表示带 ECRC 摘要 / Poisoned 毒化坏包。

#### B. Completion TLP 头格式（`Cpl` / `CplD`，永远是 3DW）

```text
  127:125  124:120   119 118:116 115 ... 105:96
 +--------+---------+---+-------+---+...+-------+
 |  Fmt   | 5'b01010|T9 |  TC   |T8 |...|Length | DW0  (Fmt=010为CplD带数据, 000为Cpl无数据)
 +--------+---------+---+-------+---+...+-------+
  95            80 79:77   76   75:64
 +----------------+------+----+-----------------+
 |  Completer ID  |Status|BCM |  Byte Count[11:0]| DW1
 +----------------+------+----+-----------------+
  63            48 47:40    39 38:32
 +----------------+--------+--+------------------+
 |  Requester ID  |Tag[7:0]|0 | Lower Addr[6:0]  | DW2
 +----------------+--------+--+------------------+
```

关键字段速记（对照源码 `taxi_pcie_axil_master.sv` L787–811）：
- **`Status[2:0]`**：
  - `3'b000` (**SC**)：Successful Completion，成功完成
  - `3'b001` (**UR**)：Unsupported Request，不支持的请求（如发了 IO 请求或未定义包）
  - `3'b010` (**CRS**)：Configuration Request Retry Status，配置重试
  - `3'b100` (**CA**)：Completer Abort，完成端中止（如请求长度非法、内部异常）
- **`Byte Count[11:0]`**：**本次 Completion 开始时，该笔读请求还剩余需要传输的总有效字节数**（`12'd0` 代表 4096 字节，注意在多包拆分的 Completion 中，第一个包填总字节数，第二个包填减去第一包后的剩余字节数！）。
  - 单 DW 读时根据 `First BE` 查表得 `1~4`（即使 `First BE == 4'b0000` 的零长度读，协议规定 `Byte Count` 也填 `1`）。
  - 多 DW 读时：`Byte Count = Length * 4 - First_BE_开头无效字节数 - Last_BE_结尾无效字节数`。
- **`Lower Address[6:0]`**：本次 Completion 首个有效字节的 7 位低地址（用于 Requester 从 128B 缓存行对齐）。仅首个 CplD 根据 `First BE` 低位连续 0 的个数取 `2'b00..2'b11`；其余字节全对齐 DW 边界，后继分片低两位为 `2'b00`。
- **RCB（Read Completion Boundary）拆分规则**：如果 Host 发来一个 1024B 大读请求，Completer 允许拆成多个 `CplD` 返回，但拆分的边界必须对齐 **RCB**（Endpoint 通常是 **64B** 或 **128B**，Taxi 中按 **128B = 32 DW** 对齐，见 `32 - req_addr_next[6:2]`）。另外单笔 PCIe 请求**不得跨越 4KB 边界**（为了防止跨越虚拟内存页边界）。

---

### 1.5 配置空间、Capability 链表、VPD 与 VSEC

每条 PCIe Function 拥有 **4KB（`0x000 ~ 0xFFF`）** 配置空间：
1. **标准配置空间（`0x000 ~ 0x0FF`，前 256B）**：
   - `0x00 ~ 0x3F`：Type 0 标准头（Vendor ID, Device ID, Command/Status, BAR0~5 等）。
   - `0x40 ~ 0xFF`：通过单向链表串联多个 **Standard Capability**（每项第 1 字节为 8-bit `Cap ID`，第 2 字节为 8-bit `Next Cap Pointer` 偏移，链尾为 `0x00`）。
     - `Cap ID = 0x10`：**PCIe Capability**（在偏移 `+0x08` 处是 **`Device Control` 寄存器**，含 `Max_Payload_Size [7:5]`、`Extended_Tag_Enable [8]`、`Max_Read_Request_Size [14:12]`）。MPS/MRRS 解码为 $128 \times 2^{\text{val}}$ 字节（`0`→128B，`1`→256B，`2`→512B，`3`→1024B 等）。
     - `Cap ID = 0x05`：MSI Capability；`Cap ID = 0x11`：MSI-X Capability。
     - `Cap ID = 0x03`：**VPD（Vital Product Data）Capability**，传统上用于读写板卡序列号 EEPROM，被 `taxi_pcie_us_vpd` 复用为一个通用的 **2-DW 间接总线访问口**（15-bit 地址 = 32KB）。
2. **扩展配置空间（`0x100 ~ 0xFFF`，后 3840B）**：
   - 通过 32-bit Extended Cap Header 链表串联（`[15:0]`=16-bit `Ext Cap ID`，`[19:16]`=Version，`[31:20]`=12-bit `Next Offset`）。
   - `Ext Cap ID = 0x000B`：**VSEC（Vendor-Specific Extended Capability）**，允许厂商自定义任意寄存器结构。`taxi_pcie_us_vsec_apb`/`axil` 用它提供了高达 **31-bit（2GB）** 地址空间的带外访问桥。
   - **为什么带外 VPD/VSEC 在 FPGA 工程中极受欢迎？** 当 FPGA 内部业务镜像损坏或主机尚未加载网卡驱动/未分配 BAR 时，PC 工具（如 `setpci` / `pyrite` 烧录工具）仍然可以通过**配置空间**读写 VPD/VSEC 寄存器，完成 QSPI/BPI Flash 重烧和救砖！

---

### 1.6 PCIe 中断演进与中断合并（Coalescing）

PCIe 取消了物理中断引脚，所有中断都跑在数据链路上：

| 中断机制 | 原理 | 优缺点与工程地位 |
| :--- | :--- | :--- |
| **INTx（Legacy）** | 发送带内 `Assert_INTA` / `Deassert_INTA` Message TLP 模拟电平中断 | 共享中断线、需写设备清中断后发 Deassert，延迟高，仅作兼容 |
| **MSI** | 在配置空间填入 1 个主机目标地址和起始 Data；EP 向上游发 1DW `MWr` 写该地址（最多 32 向量，共享同一地址，改低位 Data 区分向量） | 无需共享、边沿触发；受限于 32 个连续向量且无法各自绑定不同 CPU 核 |
| **MSI-X** | **核心本质仍是“向主机发一个 1DW 的 `MWr` TLP”**！但把中断向量表搬进了 **BAR 内存空间**：支持最多 **2048 个独立向量**，每个向量拥有独立的 64-bit `Message Address`、32-bit `Message Data` 和独立的 `Vector Control (Mask)` 位，外加只读 **PBA（Pending Bit Array）** | 现代高性能网卡/NVMe 标配，可将不同队列精确路由到不同 CPU 核心（RSS） |

**为什么需要中断限流（`taxi_irq_rate_limit`）？**
在 25G/100G 网卡场景下，每秒可能收发数千万个数据包；如果每个包都发一个 MSI-X `MWr` TLP，CPU 会陷入无休止的中断上下文切换（中断风暴）。硬件限流器在每个向量刚触发后开启冷却窗口，把窗口内涌入的多次同一向量中断**合并（Coalesce）为冷却期结束后的单次补偿中断**。

---

### 1.7 Taxi 中的两套 PCIe 接口体系对比

学习 `src/pcie/rtl` 前，必须分清它服务于**两套不同的下层 PCIe 接口**：

#### 1. Taxi 通用 TLP 接口：[taxi_pcie_tlp_if.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_tlp_if.sv)
- **核心哲学**：**控制（Header/边带）与数据（Payload）物理分离**。
- `hdr`（128-bit）独立于 `data`（64/128/256/512-bit），接收逻辑无需根据 3DW/4DW 头长去移位拼接 Payload；首拍（`sop=1`）的 `data[0]` 永远从 Payload 的第一个 DW 开始！
- 支持多段（`SEGS > 1` 以便在 512-bit 宽总线上单拍容纳多个短包，即 Straddling），但当前 `axil_master`/`msix` 均约束 `SEGS == 1`。

#### 2. Xilinx UltraScale / UltraScale+ Hard IP 四通道 AXI-Stream 接口
Xilinx 硬核（Gen3/Gen4 Integrated Block）把事务按角色和方向拆成了 **4 条独立的 AXI-Stream 通道**：

| 通道缩写 | 方向 | 角色与内容 |
| :--- | :--- | :--- |
| **CQ** (Completer Request) | 硬核 → 用户 (`s_axis_cq`) | **Host 发给 FPGA 的请求**（如 BAR 读写），`taxi_pcie_us_axil_master` 的输入 |
| **CC** (Completer Completion) | 用户 → 硬核 (`m_axis_cc`) | **FPGA 回给 Host 的完成包**，`taxi_pcie_us_axil_master` 的输出 |
| **RQ** (Requester Request) | 用户 → 硬核 | FPGA 主动发起 DMA 读写或 MSI-X MWr 请求的通道 |
| **RC** (Requester Completion) | 硬核 → 用户 | Host DDR 返回给 FPGA DMA 读的数据通道 |

- **与标准 TLP 最大的区别**：Xilinx CQ/CC **没有独立 `hdr` 端口**，而是定义了一套厂商自定义的 **128-bit Descriptor（CQ）或 96-bit Descriptor（CC）直接内嵌在 `tdata` 最前面**，同时把 `first_be`/`last_be`/`is_sop`/`is_eop` 塞进 `tuser`！不同数据位宽下，拍布局完全不同：

| `AXIS_PCIE_DATA_W` | CQ 收完 128b Descriptor + 1DW 写数据所需拍数 | CC 发出 96b Descriptor + 1DW 读数据所需拍数 | `CQ tuser` / `CC tuser` 宽度 |
| :---: | :--- | :--- | :---: |
| **64-bit** | **3 拍**：拍1=Addr[63:0]，拍2=Attr/Type/Len/ReqID，拍3=Data[31:0] | **2 拍**：拍1=Hdr[63:0]，拍2={Data[31:0], Hdr[95:64]} | `85或88` / `33` |
| **128-bit** | **2 拍**：拍1=128b Descriptor，拍2=Data[31:0] | **1 拍**：{Data[31:0], Hdr[95:0]} = 128b 一拍发完 | `85或88` / `33` |
| **256-bit** | **1 拍**：`tdata[127:0]`=Descriptor，`tdata[159:128]`=Data[31:0] | **1 拍**：同上（单拍完成） | `85或88` / `33` |
| **512-bit** | **1 拍**：同 256-bit，但 `last_be` 移至 `tuser[11:8]` | **1 拍**：需填 `tuser` 中的 `is_sop`/`is_eop0_ptr` | `183` / `81` |

---

## 第二章：模块精讲一 —— 通用 TLP 接口与 BAR→AXI-Lite 桥接演进

### 2.1 [taxi_pcie_tlp_if.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_tlp_if.sv)（L11–74）

该接口定义了 Taxi 内部标准的单周期多段 TLP 传输规范：
- **核心参数**：`SEGS`（默认 1）、`SEG_DATA_W`（默认 256，支持 64/128/256/512）、`SEG_EMPTY_W = $clog2(SEG_DATA_W/32)`、`HDR_W = 128`、`FUNC_NUM_W = 8`、`SEQ_NUM_W = 6`。
- **信号语义**：
  - `hdr` / `data` / `empty`：每个 Segment 携带独立 128-bit TLP 头与 `SEG_DATA_W` 数据；`empty` 表示 `eop=1` 尾拍中**尾部无效的 DW 个数**（例如 256-bit=8 DW 总线只发 1 DW 有效数据时，`empty = 7`）。
  - `sop` / `eop` / `valid` / `ready`：按段指示帧起止与有效性，`ready` 为全局反压信号。
  - 辅助属性：`bar_id[2:0]`（硬核译码命中的 BAR 编号）、`func_num`（目标 Function 号）、`seq`（序列号追踪）、`error[3:0]`（链路/校验错误标记）。

---

### 2.2 [taxi_pcie_axil_master_minimal.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master_minimal.sv)（L18–678）

`minimal` 版是一个“教学级黄金起点”：只支持**单 DW（`Length == 1`）对齐 Memory 读写**，代码结构极其干净，适合第一次吃透 **TLP 解析 → AXI-Lite 驱动 → 保序 FIFO → Completion 生成** 的完整闭环。

```mermaid
flowchart LR
    RX["rx_req_tlp (snk)"] --> REQ["请求状态机 req_state (IDLE / WAIT_END)"]
    REQ -- "1DW MRd: araddr/arvalid" --> AXIL_RD["m_axil_rd (AR/R)"]
    REQ -- "1DW MWr: aw/wvalid" --> AXIL_WR["m_axil_wr (AW/W/B)"]
    REQ -- "resp_fifo_we (Read/Write/CA/UR)" --> FIFO["32深分布式 RAM resp_fifo (保序核心)"]
    FIFO --> RESP["响应状态机 resp_state (IDLE / READ / WRITE / CPL)"]
    AXIL_RD -- "rdata/rvalid" --> RESP
    AXIL_WR -- "bvalid (确认写落盘)" --> RESP
    RESP --> TX["tx_cpl_tlp (src)"]
```

#### 关键源码逐段精读：
1. **TLP Header 解包与 3DW/4DW 地址自适应（L255–284）**：
   - 将 `rx_req_tlp.hdr[0]` 按大端位序拆出 `fmt`、`type`、`tag[9:0]`（拼接 `hdr[119]`、`hdr[115]`、`hdr[79:72]`）、`length`（`{hdr[105:96] == 0, hdr[105:96]}`）以及 `first_be`/`last_be`。
   - L274–284 判断 `rx_req_tlp_hdr_fmt[0] || TLP_FORCE_64_BIT_ADDR`：若为 4DW 取 `hdr[63:2]`，否则 3DW 取 `{32'd0, hdr[63:34], 2'b00}`（某些 FPGA 核即使收到 32-bit 寻址包也会统一按 4DW 位置对齐，此时可置 `TLP_FORCE_64_BIT_ADDR = 1`）。
2. **`First BE` 到 `Byte Count` 与 `Lower Address` 映射（L325–345）**：
   - 两个 `casez` 查找表直接对应 PCIe 规范单 DW 规则：例如 `4'b01z1`（字节 0 和字节 2 有效，中间跨过字节 1）跨越了 3 个字节范围，故 `byte_count = 3'd3`；而 `4'bzz10` 第一个有效字节在 Byte 1，故 `lower_addr[1:0] = 2'b01`。
3. **写请求为何也要进 `resp_fifo`？（L383–386, L554–566）**：
   - 在 `REQ_STATE_IDLE` 收到合法 `MWr`（`fmt[1]=1 && type=0 && length==1`）后，不仅发出 `m_axil_awvalid` 和 `m_axil_wvalid`，还把一条 `resp_fifo_wr_op_write = 1'b1` 写入 32 深分布式 RAM `resp_fifo`。
   - 响应侧状态机 `RESP_STATE_WRITE`（L554–566）会拉高 `m_axil_bready` **死等 `m_axil_wr.bvalid` 到来后才出队**，期间不生成任何 `tx_cpl_tlp`。这保证了：**如果紧跟着有一笔 `MRd`，它必须排在该笔 `MWr` 拿到 AXI-Lite `bvalid` 之后才能开始等待 `rvalid` 并返回 `CplD`**，天然满足 PCIe 强保序！
   - 并且 `REQ_STATE_IDLE` 的 `rx_req_tlp_ready_next`（L305）以 `!resp_fifo_half_full_reg`（半满 = 16 条，L653）作为反压门限，留足流水线余量绝不溢出。
4. **完备的 PCIe 错误分类与处理（L348–437）**：
   - **长读（`MRd` 且 `length != 1`）**：拉高 `stat_err_cor`（可纠正错误），向 `resp_fifo` 写入 `CPL_STATUS_CA`（Completer Abort），经 `RESP_STATE_CPL` 回发无数据 `Cpl(CA)`。
   - **长写（`MWr` 且 `length != 1`）**：因写是 Posted 无法回 Completion 通知主机，直接拉高 `stat_err_uncor`（不可纠正错误）并静默丢弃（L392）。
   - **Message TLP**（`fmt[0] && (type & 5'b11000) == 5'b10000`）：Posted 未知消息，报 `stat_err_uncor`（L406）。
   - **意外 Completion TLP**（`!fmt[0] && (type == 5'b01010 || 5'b01011)`）：协议规定的 Advisory Non-Fatal，报 `stat_err_cor`（L411）。
   - **其他 Non-Posted（如 `IORd`/`IOWr`）**：报 `stat_err_cor` 并回发 `CPL_STATUS_UR`（Unsupported Request，L420）。
   - 若以上非法 TLP 包含多拍数据（`!rx_req_tlp.eop`），状态机跳转至 `REQ_STATE_WAIT_END`（L442–461）把剩余拍全部吞掉丢弃，避免污染下一帧边界。

---

### 2.3 [taxi_pcie_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master.sv)（L18–1020）

在真实业务中，驱动/软件经常用 `memcpy` 对 BAR 空间发起几十字节甚至 1KB 的突发读写。`taxi_pcie_axil_master` 在 `minimal` 版架构上保留了双状态机 + `resp_fifo` 骨架，实现了四大核心升级：

1. **多 DW 读拆分与 128B RCB 对齐分片（L410–471, L556–651）**：
   - 首拍收到合法 `MRd`（`length` 可达 `1024 DW = 4KB`）时，用 `rx_req_first_be_offset` 计算精准字节起始地址 `req_addr_next`，并用通用公式计算总 `Byte Count`（L430）：
     `req_byte_count_next = {rx_req_tlp_hdr_length, 2'b00} - 13'(rx_req_first_be_offset) - 13'(rx_req_last_be_offset)`
   - **128B RCB 分片长度计算（L414–422, L560–568）**：若剩余 `req_op_dword_count_next <= 32`，本片就发完剩余所有 DW；若 `> 32`（即 > 128B），则截断到当前 128B 对齐边界：`req_dword_count_next = 32 - req_addr_next[6:2]`。
   - **状态流转**：首 DW 在 `REQ_STATE_IDLE` 发出（`resp_fifo_wr_first = 1`），后续 DW 进入 `REQ_STATE_READ_2` 逐拍递增 `req_addr_reg += 4` 发出 AXI-Lite `arvalid`，每笔都在 `resp_fifo` 占一项（其中记录了该包自己的 `dword_count`、实时递减的 `byte_count` 与 `lower_addr`）。当某个分片最后一个 DW 发出（`req_last_reg == 1`）且总 `req_op_dword_count_next != 0` 时，**跳回 `REQ_STATE_READ_1` 开启下一段 128B `CplD`**！
2. **多 DW 写拆拍与字节使能切换（L472–511, L652–726）**：
   - `TLP_DATA_W` 可能是 64/128/256/512-bit（即一拍 TLP 包含 `2/4/8/16` 个 32-bit DW），而 AXI-Lite 只有 32-bit 宽！
   - 模块利用 `req_chunk_reg`（位宽 `CHUNK_W = $clog2(TLP_DATA_W/32)`）在 `REQ_STATE_WRITE_2` 内**无须读新 TLP 拍**，连续切片 `req_data_reg[req_chunk_reg*32 +: 32]` 发出 `awvalid`/`wvalid`；直到 `&req_chunk_reg`（当前 TLP 宽拍最后一个 chunk 用完）才切到 `REQ_STATE_WRITE_1` 拉高 `rx_req_tlp.ready` 接收下一拍 TLP 数据！
   - `wstrb` 规则：首 DW 用 `req_first_be_reg`，中间 DW 全用 `4'b1111`，尾 DW（`req_last_reg == 1`）用 `req_last_be_reg`。
3. **响应侧宽拍拼装（L831–865）**：
   - `RESP_STATE_READ` 每收到一笔 32-bit `m_axil_rd.rdata`，就往 `tx_cpl_tlp_data_next[resp_chunk_reg*32 +: 32]` 填入对应槽位，并动态计算 `empty = TLP_DATA_W_DW - 1 - resp_chunk_reg`。
   - **只在凑满一整宽拍（`&resp_chunk_reg`）或到达当前 `CplD` 分片最后一 DW（`resp_fifo_rd_last_reg`）时**，才将 `tx_cpl_tlp_valid_next` 置 `1` 推给上游！

> [!CAUTION]
> **源码排雷（移植与独立 Lint 必看！）**：
> 在 [taxi_pcie_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_axil_master.sv#L559-L736) 的 L559、L610、L655–656、L694–695、L734–736 中，作者误将端口名 `m_axil_rd.arready` / `m_axil_wr.awready` / `m_axil_wr.wready` 简写成了 `m_axil.arready` / `m_axil.awready` / `m_axil.wready`（模块端口列表里根本没有叫 `m_axil` 的接口！）。
> - **为什么自带仿真居然全过了？** 因为 [test_taxi_pcie_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_axil_master/test_taxi_pcie_axil_master.sv#L47) 父模块正好声明了一个同名接口 `m_axil()`，SystemVerilog 允许向上层级作用域解析，意外穿透到顶层绑定成功！
> - **实际工程隐患**：若直接单独拿 `taxi_pcie_axil_master.sv` 做 Lint 或接入其他顶层，Verilator 会报 9 个 `%Error: Can't find definition of scope/variable: 'm_axil'`。工程使用时请务必把这 9 处 `m_axil.` 改为对应的 `m_axil_rd.` / `m_axil_wr.`。

---

## 第三章：模块精讲二 —— Xilinx UltraScale(+) 原生 CQ/CC 桥接

### [taxi_pcie_us_axil_master.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_axil_master.sv)（L18–827）

这是全库在真实 FPGA 工程中被引用最多的 BAR 桥模块（例如在 [cndm_lite_pcie_us.sv](file:///home/chenye/learning/taxi/src/cndm/rtl/cndm_lite_pcie_us.sv#L162-L190) 中直接用于挂接控制面寄存器）。它与通用版 `taxi_pcie_axil_master_minimal` 有三个本质区别：
1. **无 `resp_fifo`，采用单笔串行 FSM**：一笔请求未拿到 `bvalid`/`rvalid` 并把 CC 发完前，绝不拉高 `s_axis_cq.tready` 收下一笔（`STATE_IDLE` → 执行 → 发 CC → 回到 `STATE_IDLE`），因此面积极小且天然严格保序。
2. **原生支持 IO Read / IO Write**：`REQ_IO_READ`（`4'b0010`）和 `REQ_IO_WRITE`（`4'b0011`），其中 `REQ_IO_WRITE` 在 `STATE_WRITE_2` 收到 `bvalid` 后会回传无数据的 0-DW `Cpl`（L611–621）。
3. **单份代码兼容 64 / 128 / 256 / 512-bit 四种 UltraScale(+) 位宽**。

```mermaid
stateDiagram-v2
    [*] --> STATE_IDLE
    STATE_IDLE --> STATE_HEADER : "64b模式且非tlast"
    STATE_IDLE --> STATE_READ : "128/256/512b 1DW Read"
    STATE_IDLE --> STATE_WRITE_1 : "128b 1DW Write"
    STATE_IDLE --> STATE_WRITE_2 : "256/512b 1DW Write (同拍自带数据)"
    STATE_IDLE --> STATE_CPL_1 : "非Posted错包且单拍结束"
    STATE_IDLE --> STATE_WAIT_END : "错包且多拍未结束"
    STATE_HEADER --> STATE_READ : "64b 1DW Read"
    STATE_HEADER --> STATE_WRITE_1 : "64b 1DW Write"
    STATE_HEADER --> STATE_CPL_1 : "64b 非Posted错包且tlast"
    STATE_HEADER --> STATE_WAIT_END : "64b 错包且非tlast"
    STATE_WRITE_1 --> STATE_WRITE_2 : "收到写数据拍且tlast"
    STATE_WRITE_2 --> STATE_IDLE : "bvalid & MWr (Posted)"
    STATE_WRITE_2 --> STATE_IDLE : "bvalid & IOWr (128/256/512b)"
    STATE_WRITE_2 --> STATE_CPL_2 : "bvalid & IOWr (64b)"
    STATE_READ --> STATE_IDLE : "rvalid (128/256/512b)"
    STATE_READ --> STATE_CPL_2 : "rvalid (64b)"
    STATE_WAIT_END --> STATE_IDLE : "tlast & Posted"
    STATE_WAIT_END --> STATE_CPL_1 : "tlast & 非Posted且CC未就绪"
    STATE_WAIT_END --> STATE_CPL_2 : "tlast & 非Posted且64b"
    STATE_CPL_1 --> STATE_IDLE : "128/256/512b CC握手"
    STATE_CPL_1 --> STATE_CPL_2 : "64b CC第1拍握手"
    STATE_CPL_2 --> STATE_IDLE : "64b CC第2拍握手"
```

#### 核心细节精读：
1. **位宽自适应提取（L131–161）**：
   - `AXIS_PCIE_DATA_W == 64` 时，拍 1 仅提取 `addr = tdata[63:2]`（L132），跳到 `STATE_HEADER` 后才从第二拍的 `tdata[63:0]` 位置（对应 128b 头的高 64 位）提取 `length`、`type`、`requester_id`、`tag`、`tc`、`attr`（注意 L133–138 与 L141–146 位偏移相差 64！）。
   - `AXIS_PCIE_DATA_W >= 256` 时，`s_axis_cq.tdata[159:128]` 在第一拍就已经携带第一个 DW 的写数据，因此直接跳过 `STATE_WRITE_1` 一步进入 `STATE_WRITE_2`（L383–388）。
   - `AXIS_PCIE_DATA_W == 512` 时，`last_be` 从 `tuser[7:4]` 变为 `tuser[11:8]`（L151），CC 侧切换为 81-bit `cpl_tuser_2`（显式填 `is_sop=2'b01`、`is_eop=2'b01` 和 `is_eop0_ptr = cpl_data_reg ? 4'd3 : 4'd2`，即 4 DW 或 3 DW 结尾指针，L281–288）。
2. **零气泡 Skid Buffer 输出级（L737–825）**：
   - 注意状态机并不直接驱动端口 `m_axis_cc`，而是驱动内部信号 `m_axis_cc_*_int`。
   - L765–793 用两级寄存器（主输出 `m_axis_cc_*_reg` + 旁路暂存 `temp_m_axis_cc_*_reg`）构成标准 AXI-Stream Skid Buffer：当下游突然拉低 `m_axis_cc.tready` 时，允许状态机已经发出的当拍数据暂存进 `temp` 寄存器，同时下一拍才拉低 `m_axis_cc_tready_int_reg`；下游恢复 ready 时优先把 `temp` 倒出到主输出，实现**全打拍时序隔离 + 零气泡满吞吐**。

> [!WARNING]
> **64-bit 模式 `STATE_CPL_2` 的 AXI-Lite 时序前提（L566–568, L679）**：
> 在 64-bit 模式下，`STATE_READ` 拍完成 `m_axil_rd.rready && m_axil_rd.rvalid` 握手时仅发送 CC 第 1 拍（`cpl_tlp_hdr[63:0]`），并跳转至 `STATE_CPL_2` 在下一拍才发送 `{m_axil_rd.rdata, cpl_tlp_hdr[95:64]}`（L679）。这意味着它**组合逻辑假设 AXI-Lite Slave 在 `rvalid` 撤低后的下一拍依然保持 `rdata` 不变**（`cocotbext-axi` 的 `AxiLiteRam` 满足此行为，但如果对接在非 valid 周期把 `rdata` 清零或切换的 Slave，读回数据会出错，工程中建议锁存一级 `rdata_reg`）。

---

## 第四章：模块精讲三 —— 中断子系统（MSI-X、限流合并与 UltraScale MSI）

### 4.1 [taxi_pcie_msix_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_msix_axil.sv) 与 [taxi_pcie_msix_apb.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_msix_apb.sv)

MSI-X 的本质非常简单：**当内部模块从 `s_axis_irq` 送来一个中断号 `irq_index`，模块就去内部存储的 MSI-X Table 里查出对应的 64-bit 地址和 32-bit 数据，组装成一个 1DW 的 Memory Write (`MWr`) TLP 从 `tx_wr_req_tlp` 发给主机**。两者的核心控制引擎完全一致，区别仅在于主机配置 Table/PBA 的总线接口（AXI-Lite vs APB）。

#### 1. 地址空间划分与双分布式 RAM 组织（L69–76, L151–168）
- 支持最大 `IRQ_INDEX_W = 11`（即 $2^{11} = 2048$ 个 MSI-X 中断向量，刚好达到 PCIe 规范上限！）。
- 控制总线地址总宽 `IRQ_INDEX_W + 5`：最高位 `addr[IRQ_INDEX_W+4]`（11 位索引时为 bit 15，即偏移 `0x8000`）天然把空间一分为二：
  - **`addr[IRQ_INDEX_W+4] == 0`（低半区）：MSI-X Table**。每个向量占 **16 字节** = 2 个 64-bit 字（存于 `tbl_mem`，深度 `2^(IRQ_INDEX_W+1)`，宽度 64-bit）：
    - 偶行 `{index, 1'b0}`：`Message Addr[63:2]`（高/低 32-bit 物理地址，低两位强制归零）。
    - 奇行 `{index, 1'b1}`：低 32 位为 `Message Data[31:0]`，bit 32 为该向量的 **`Vector Mask`** 位（置 1 时屏蔽该向量）。
  - **`addr[IRQ_INDEX_W+4] == 1`（高半区）：PBA（Pending Bit Array，只读）**。每 64 个向量的挂起位打包成一个 64-bit 字存于 `pba_mem`（深度 `2^(IRQ_INDEX_W-6)`），写入高半区会被静默忽略。
- **32-bit / 64-bit 总线自适应**：通过 `RATIO = 64/DATA_W`、写掩码移位 `wstrb << (awaddr_word * STRB_W)`、写数据复制 `{RATIO{wdata}}` 与读移位 `rd_data_reg >> rd_data_shift_reg * DATA_W`，无需修改任何逻辑即可同时支持 32-bit 和 64-bit 主机总线！

#### 2. 中断发送与空闲 PBA 跳步扫描算法（L257–351）
- **实时中断路径**：`STATE_IDLE` 收到 `s_axis_irq` 后，依次经 `STATE_READ_TBL_1`（读地址）、`STATE_READ_TBL_2`（读数据与 `vec_mask`）：
  - 若 `msix_enable_reg && !msix_mask_reg && !vec_mask_next`（全局开启、未全局屏蔽且未单向量屏蔽）→ 进入 `STATE_SEND_TLP`，依据 `vec_addr_reg[63:32] != 0 || TLP_FORCE_64_BIT_ADDR` 自动选择 **4DW (`TLP_FMT_4DW_DATA`)** 或 **3DW (`TLP_FMT_3DW_DATA`)** 发出 1DW `MWr` TLP，并**清除 `pba_mem` 中对应位**。
  - 否则（被屏蔽）→ **将 `pba_mem` 对应 bit 置 `1`** 并回到 `STATE_IDLE` 暂存该中断。
- **精妙的 PBA 跳步扫描（L273–301）**：当 `s_axis_irq.tvalid == 0` 且处于非屏蔽使能状态时，状态机利用空闲周期扫描 `pba_mem` 以补发先前被屏蔽挂起的中断：
  - 如果当前 64-bit PBA 字中当前 bit 为 1 → 立即切入 `STATE_READ_TBL_1` 补发 TLP（发完后 `irq_index_next = irq_index_reg + 1` 防止原地重复）。
  - 如果当前 bit 为 0，但整组 64-bit 不全为 0 → `irq_index_next = irq_index_reg + 1` 逐个找那颗挂起的 bit。
  - **如果整组 64-bit 全为 0（`pba_mem_rd_data_reg == 0`）→ 直接跳过整组 64 个向量：`irq_index_next = (irq_index_reg & (~63)) + 64`！** 这让扫描 2048 个空表项的最坏延迟从 2048 拍骤降至 **32 拍**！

#### 3. AXI-Lite vs APB 从机实现差异
- **`taxi_pcie_msix_axil`（L392–461）**：因为 AXI-Lite 读写通道完全独立，若 `write_eligible` 和 `read_eligible` 同时为真，使用 1-bit `last_read_reg` 实现**严格读写交替公平仲裁**，避免单端口 `tbl_mem` 写口被读饥饿。
- **`taxi_pcie_msix_apb`（L374–426）**：利用 APB 天然的 Setup / Access 两拍协议：第 1 拍（`psel=1, pready=0`）读 `tbl_mem`/`pba_mem` 或完成写；第 2 拍拉高 `s_apb.pready` 输出 `prdata`，代码比 AXIL 版精简近 50 行。

---

### 4.2 [taxi_irq_rate_limit.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_irq_rate_limit.sv)（L18–251）

该模块前后均是 `taxi_axis_if`（宽度为 `IRQN_W`，如 11 bit 支持 2048 路），可直接串联在中断源和 `taxi_pcie_msix_*` 之间。

1. **单端口表结构与上电自清零**：
   - 使用一块深度 `2**IRQN_W`、宽度 `MEM_W = 19` bit 的分布式 RAM（MLAB）记录每个中断通道的状态：`{expire_tstamp[16:0], active_bit, pending_bit}`。
   - 复位后自动进入 `STATE_INIT`（L123–136），从 `0` 遍历到 `2^IRQN_W - 1` 清零整张表后进入 `STATE_IDLE`。
2. **双时间基准与核心“回绕安全比较”算法（L88–103, L147）**：
   - `prescale_count_reg` 每倒数 `prescale + 1` 个时钟周期，让 17-bit 全局时间戳 `time_count_reg` 加 1（例如仿真中 `clk=250MHz(4ns)`、`prescale=249` → `time_count_reg` 精确每 **1 μs** 递增 1；`min_interval=100` 即冷却时间 **100 μs**）。
   - **如何用 17-bit 比较解决 16-bit 定时器回绕？** 看 L147 这行极具巧思的表达式：
     ```systemverilog
     (mem_rd_data_reg[2 +: TSTAMP_W] - time_count_reg) >> (TSTAMP_W-1) != 0
     ```
     设 $D = \text{expire\_ts} = (\text{now} + \text{min\_interval}) \bmod 2^{17}$，由于 `min_interval` 位宽为 16 bit（最大 $65535 < 2^{16}$），在从启动到到期的整个等待期内，模 $2^{17}$ 差值 $(D - t) \bmod 2^{17}$ 始终落在 $[0, 2^{16}-1]$，其最高位 bit 16 为 `0`；一旦 `time_count_reg` 走过 $D$ 后的未来 $[1, 2^{16}]$ 个 tick 内，差值变成负数（无符号模 $2^{17}$ 下落在 $[2^{16}, 2^{17}-1]$），**最高位 bit 16 翻转成 `1`**！只要后台轮询速度远快于 $2^{16}$ 个时间 tick，就**绝对不会误判溢出**。
3. **状态机行为时序**：
   - **情况 A（首脉冲，`active == 0`）**：立即把中断号送到 `m_axis_irq` 输出，同时写入 `active = 1, pending = 0, expire_ts = time_count_reg + min_interval`（注意 `min_interval == 0` 时 `active` 直接置 `0`，即旁路不限流，L176）。
   - **情况 B（冷却期内重复脉冲，`active == 1`）**：不发 `m_axis_irq`，仅把 RAM 里对应通道的 `pending` 置 `1`（期间无论再来多少次脉冲，都只保持 `pending = 1`，实现**多合一**）。
   - **情况 C（空闲轮询到期，`STATE_IRQ_OUT`）**：`STATE_IDLE` 没收到新请求时按 `cur_index_reg` 逐拍轮询各通道，一旦发现某通道 `active == 1` 且上述差值最高位为 `1`（已到期）：
     - 若 `pending == 1` → 补发一次 `m_axis_irq`，清 `pending = 0` 并用当前时间重启 `expire_ts`（开始新一轮冷却）；
     - 若 `pending == 0` → 说明冷却期内没再产生中断，直接清 `active = 0` 归于静默。

---

### 4.3 [taxi_pcie_us_msi.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_msi.sv)（L18–147）

若目标系统不使用 MSI-X，而是用 UltraScale 硬核原生的 32 向量 MSI 接口，就需要这层垫片：
- **边沿锁存防丢包（L101, L131–133）**：对输入 `msi_irq[31:0]` 做上升沿检测 `msi_irq_reg & ~msi_irq_last_reg`，将瞬态脉冲锁存在 `msi_irq_active_reg` 中。
- **动态使能与掩码计算（L74, L103–107）**：将硬核给出的 3-bit `cfg_interrupt_msi_mmenable[2:0]`（表示 OS 分配了 $2^N$ 个向量，0→1个、5→32个）右移生成允许位掩码 `message_enable_mask`，再与 `~cfg_interrupt_msi_data`（PF0 向量屏蔽位）相与，同时把 `msi_irq_reg` 实时透传给 `cfg_interrupt_msi_pending_status`。
- **单脉冲轮询仲裁（L81–96, L113–126）**：通过 `taxi_arbiter`（Round-Robin + `ARB_BLOCK_ACK=1`）每次只挑一个未屏蔽的活跃向量打入 1 拍 `cfg_interrupt_msi_int`（one-hot），并置 `active_reg=1` 冻结仲裁器，直到硬核返回 `cfg_interrupt_msi_sent`（清除该位并 `ack`）或 `cfg_interrupt_msi_fail`（仅 `ack` 释放仲裁器以便下次重试）。

---

## 第五章：模块精讲四 —— UltraScale 配置管理与带外 VPD/VSEC 桥接

### 5.1 [taxi_pcie_us_cfg.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_cfg.sv)（L18–162）

主机枚举时可以通过配置写随时修改设备的 `MPS`、`MRRS`、`Extended Tag Enable`，但 Xilinx 硬核并不直接把这些位拉成独立引脚，需要用户逻辑通过 **`cfg_mgmt_*`** 管理接口自己去读。
- **工作原理（L101–126）**：内部用 8-bit `delay_reg` 定时（每 256 个时钟周期触发一轮读取），向 `cfg_mgmt_addr = 10'(DEV_CTRL_OFFSET >> 2)`（因为 `cfg_mgmt_addr` 是 **DW 地址**，字节偏移要右移 2 位！）发起读请求；收到 `cfg_mgmt_read_write_done_reg` 后，从返回 32-bit `Device Control` 寄存器切出：
  - `max_payload_size` ← `rdata[7:5]`
  - `ext_tag_en` ← `rdata[8]`
  - `max_read_req_size` ← `rdata[14:12]`
- **PF 与 SR-IOV VF 自动遍历（L113–122）**：遍历完 `0 .. PF_COUNT-1` 后，若开启了 `VF_COUNT > 0`，自动将 `cfg_mgmt_function_number` 跳变到 `VF_OFFSET`（UltraScale Gen3 核为 `64`，UltraScale+ 核为 `4`），并把结果打包进 `[F_COUNT-1:0]` / `[F_COUNT*3-1:0]` 向量。
- **实战对接参考**：见 [cndm_lite_pcie_us.sv](file:///home/chenye/learning/taxi/src/cndm/rtl/cndm_lite_pcie_us.sv#L468-L496)，根据硬核类型动态传入 `PCIE_CAP_OFFSET`（UltraScale 为 `12'h0C0`，UltraScale+ 为 `12'h070`）。*(注：源码 L55 定义的 `READ_REV_CTRL` 仅作占位未实际门控循环。)*

---

### 5.2 [taxi_pcie_us_vpd.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vpd.sv)（L18–158）

Xilinx 硬核提供了 **`cfg_ext_*`** 用户扩展配置空间旁路接口：当主机发来的 `CfgRd0`/`CfgWr0` 命中硬核内部未实现（或开启 User-Extended）的配置地址时，硬核把请求吐给用户 RTL，要求用户在几拍内通过 `cfg_ext_read_data_valid` 回应读数据。

`taxi_pcie_us_vpd` 利用这个机制在标准配置空间偏移 `CAP_OFFSET`（默认 `8'hB0`）虚拟出一个 **2-DW VPD Capability** 并转为 **32-bit APB Master**：
- **DW0 (`CAP_OFFSET + 0x0`)**：`[7:0]=8'h03 (VPD ID)`，`[15:8]=CAP_NEXT`，`[30:16]=15-bit Byte Addr`（最大 32KB），`[31]=Flag (F)`。
- **DW1 (`CAP_OFFSET + 0x4`)**：`32-bit Data`。
- **软件-硬件握手时序（L89–133）**：
  - **带外读**：主机向 DW0 写入 `{F=0, Addr}` → RTL 发起 APB 读（`m_apb.psel=1, pwrite=0`）→ APB 从机返回 `prdata` 后硬件将 `data_reg <= prdata` 并置 **`flag_reg <= 1`** → 主机轮询 DW0 直到看见 `F==1`，再去读 DW1 拿到数据。
  - **带外写**：主机先写 DW1 填入 `pwdata`，再写 DW0 `{F=1, Addr}` → RTL 发起 APB 写（`pstrb=4'hF`）→ APB 写完成后硬件清 **`flag_reg <= 0`** → 主机轮询 DW0 看见 `F==0` 即写成功。

---

### 5.3 [taxi_pcie_us_vsec_apb.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_apb.sv) 与 [taxi_pcie_us_vsec_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_axil.sv)

相比 VPD 仅有 15-bit 地址且不支持字节写使能，VSEC 把寄存器搬到**扩展配置空间 `EXT_CAP_OFFSET`（默认 `12'h480`）**，占用 **4 个 DW**：
- **DW0 (`+0x0`)**：`{EXT_CAP_NEXT[31:20], EXT_CAP_VERSION[19:16], EXT_CAP_ID=16'h000B[15:0]}`
- **DW1 (`+0x4`)**：`{VSEC_LEN[31:20], VSEC_REV[19:16], VSEC_ID[15:0]}`
- **DW2 (`+0x8`)**：`{Flag[31], Addr[30:0]}`（地址空间暴增至 **31-bit = 2GB**！）
- **DW3 (`+0xC`)**：`32-bit Data`（写 DW3 时同时把 `cfg_ext_write_byte_enable` 锁存进 `strb_reg`，实现字节级写入 `m_apb.pstrb` / `m_axil_wr.wstrb`！）。
- **真实工程应用**：见 [pyrite_pcie_us_vsec_qspi.sv](file:///home/chenye/learning/taxi/src/pyrite/rtl/pyrite_pcie_us_vsec_qspi.sv#L76-L109) 与 [pyrite_pcie_us_vpd_qspi.sv](file:///home/chenye/learning/taxi/src/pyrite/rtl/pyrite_pcie_us_vpd_qspi.sv#L73-L103)，两者仅用不到 200 行外围逻辑就把 QSPI Flash 控制器挂在 APB 空间，实现免驱动 PCIe 在线固件升级。

> [!CAUTION]
> **源码排雷（`taxi_pcie_us_vsec_axil.sv` 拷贝笔误！）**：
> 在 [taxi_pcie_us_vsec_axil.sv](file:///home/chenye/learning/taxi/src/pcie/rtl/taxi_pcie_us_vsec_axil.sv) 中存在两处从 APB 版复制修改时的遗留 Bug（由于 `src/pcie/tb` 没有它的单独 TB 尚未被 CI 拦截）：
> 1. **L18 模块名错误**：模块声明写成了 `module taxi_pcie_us_vsec_apb #`（与文件名 `taxi_pcie_us_vsec_axil` 不符，会与真正的 `vsec_apb` 冲突）；
> 2. **L88 信号端口错误**：写成了 `assign m_axil_wr.aruser = '0;`，而 `wr_mst` modport 下只有 `awuser`/`wuser`，应改为 `assign m_axil_rd.aruser = '0;`。
> 3. **工程细节提示（L140）**：发起 AXI-Lite 读/写前的忙保护只检查了 `!(m_axil_awvalid_reg || m_axil_wvalid_reg || m_axil_arvalid_reg)`，即只要地址/数据握手完成就允许接收下一笔，若 AXI-Lite 从机 `bvalid`/`rvalid` 延迟很长，软件侧必须严格轮询 DW2 的 `Flag` 位完成前不要发下一笔。

---

## 第六章：真实仿真实战手册（全部 6 个 Testbench 实测跑通）

### 6.1 仿真环境与测试平台架构解析

`src/pcie/tb/` 下共有 6 个完整可运行的 Cocotb 测试平台，测试架构围绕以下四个核心组件构建：

1. **虚拟主机根复合体（`cocotbext.pcie.core.RootComplex`）**：
   - 在 Python 侧模拟真实的 PCIe 主机芯片组，测试启动时调用 `await tb.rc.enumerate()` 自动执行标准 PCIe 枚举、配置 BAR0（16MB 内存空间）和 BAR1（16KB IO 空间）、分配 BDF 号；随后用例直接调用 `await dev_bar0.write(addr, data)` / `await dev_bar0.read(addr, len)` 即可自动封包成合规 TLP 发给 DUT！
2. **Taxi 通用 TLP 总线模型（[pcie_if.py](file:///home/chenye/learning/taxi/src/pcie/tb/pcie_if.py)）**：
   - 实现了 `PcieIfFrame`（在 `cocotbext.pcie.core.tlp.Tlp` 与 128-bit `hdr` + 32-bit 小端序 DW 列表间双向打包/解包）、`PcieIfSource`/`PcieIfSink`（驱动并采样 `taxi_pcie_tlp_if` 的 `valid`/`sop`/`eop`/`empty`/`ready` 握手），以及将上述收发器封装成标准 PCIe 设备的 `PcieIfDevice` 桥接到 `RootComplex`。
3. **UltraScale+ 硬核行为级模型（`cocotbext.pcie.xilinx.us.UltraScalePlusPcieDevice`）**：
   - 在 `test_taxi_pcie_us_axil_master.py` 中直接模拟 Xilinx UltraScale+ PCIe Hard IP 的 `s_axis_cq` 和 `m_axis_cc` AXI-Stream 时序、Descriptor 布局及 `user_clk`/`user_reset`。
4. **握手机制地狱级压力测试（`idle_inserter` & `backpressure_inserter`）**：
   - 每个测试都通过 `@cocotb.parametrize` 自动笛卡尔积遍历 `None` 与 `cycle_pause`（`[1, 1, 1, 0]` 周期性拉低 `valid` 或 `ready`），确保 DUT 状态机在任意拍气泡和反压下零丢包、零死锁。

#### 本地仿真环境与依赖安装实录
在 `/home/chenye/learning/taxi` 环境中，实测配置如下（依赖清单见 [tox.ini](file:///home/chenye/learning/taxi/tox.ini)）：
- **Python / Cocotb / 工具链**：`Python 3.14.4`（`.venv`）、`cocotb 2.1.0`、`cocotb-test 0.3.0`、`cocotbext-axi 0.1.28`、`pytest 9.2.0`
- **仿真器**：`.venv/bin/verilator` 为 **Verilator 5.050**（注意系统 `/usr/bin/verilator` 为 5.032，运行 `make` 时务必将 `.venv/bin` 放到 `PATH` 最前面）。
- **补充安装命令**（`.venv` 原本缺少 `cocotbext-pcie`，已实测安装成功）：
  ```bash
  /home/chenye/learning/taxi/.venv/bin/pip install cocotbext-pcie==0.2.16
  ```

---

### 6.2 全部 6 组仿真原样实测结果汇总表

以下全部 6 组仿真均在本地通过 `make SIM=verilator WAVES=1` 实测跑通（**全部 `FAIL=0, SKIP=0`，exit code 0**），并生成了紧凑的 `.fst` 波形文件：

| DUT / Testbench | 实测命令（均在对应 `tb/<dut>` 目录执行） | 回归结果与耗时 | 测试核心覆盖点 | 生成波形产物与大小 |
| :--- | :--- | :--- | :--- | :--- |
| **taxi_irq_rate_limit** | `PATH="/home/chenye/learning/taxi/.venv/bin:$PATH" make SIM=verilator WAVES=1` | **4/4 PASS**（仿真 1.75s，含编译总计 13.91s） | `prescale=249` (1us), `min_interval=100` (100us)：单发立即透传、5 轮突发被合并为首拍 + 100us 后单次补发 | [dump.fst](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_irq_rate_limit/dump.fst) (**432 KB**) |
| **taxi_pcie_axil_master_minimal** | 同上 | **12/12 PASS**（仿真 1.62s，含编译总计 5.86s） | 0~4B 全偏移对齐读写、IO 读写返回 `UR`、`32B` 长写报 `uncor`、长读报 `cor` + `CA` | [dump.fst](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_axil_master_minimal/dump.fst) (**18 KB**) |
| **taxi_pcie_axil_master** | 同上 | **12/12 PASS**（仿真 14.00s，含编译总计 18.31s） | 64-bit TLP 总线，长度 `0..15B` + `1024B` 跨 4KB 边界前偏移读写（含 **128B RCB 分片**）、IO 读写返 `UR` | [dump.fst](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_axil_master/dump.fst) (**417 KB**) |
| **taxi_pcie_us_axil_master** | 同上 | **20/20 PASS**（仿真 2.56s，含编译总计 6.07s） | 64-bit CQ/CC 2拍收头/2拍发CC、Mem 读写、**IO 读写正常执行且 IOWr 返 0-DW `Cpl`**、长包报错 | [dump.fst](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_us_axil_master/dump.fst) (**24 KB**) |
| **taxi_pcie_msix_axil** | 同上 | **12/12 PASS**（仿真 10.89s，含编译总计 14.66s） | 32-bit AXI-Lite 读写 2048 项表、非屏蔽 `MWr` 发射、**全局/单向量屏蔽置 PBA (`0xff`)、解屏蔽自动补发清零 (`0x00`)** | [dump.fst](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_msix_axil/dump.fst) (**330 KB**) |
| **taxi_pcie_msix_apb** | 同上 | **12/12 PASS**（仿真 6.54s，含编译总计 10.26s） | 32-bit APB 读写 2048 项表、非屏蔽/全局屏蔽/向量屏蔽与 PBA 补发全流程验证 | [dump.fst](file:///home/chenye/learning/taxi/src/pcie/tb/taxi_pcie_msix_apb/dump.fst) (**267 KB**) |

#### `pytest` 多位宽参数化实测与踩坑避坑总结
除了 `Makefile` 默认位宽外，各 TB 的 `.py` 脚本还通过 `@pytest.mark.parametrize` 测试 `64/128/256/512`-bit TLP 总线与 `32/64`-bit AXI-Lite/APB 总线。例如实测 256-bit UltraScale CQ/CC 单拍模式：
```bash
source .venv/bin/activate
WAVES=1 pytest "src/pcie/tb/taxi_pcie_us_axil_master/test_taxi_pcie_us_axil_master.py::test_taxi_pcie_us_axil_master[256]" -v
# 实测结果：1 passed in 3.86s（初次编译）/ 2.56s（复用编译）
```

> [!TIP]
> **实测总结出的两大仿真避坑经验**：
> 1. **为什么同一个目录先跑 `make WAVES=1` 后再跑无 `WAVES=1` 的 `pytest` 会报 `undefined reference to VerilatedFst`？**
>    `make WAVES=1` 会在 `tb/<dut>/sim_build/` 下生成开启了 `-DVM_TRACE_FST=1` 的 `verilator.o`；而 `cocotb-test`（`pytest`）在 `tb/<dut>/sim_build/test_...-256/` 下编译时，其生成的 `Vtop.mk` 会意外引用上层目录的 `../verilator.o`！**解决方法**：两者二选一清理 `sim_build/`，或者在 `pytest` 时同样加上 `WAVES=1`。
> 2. **快速抓单子用例波形 & 切换总线条宽**：
>    - 若只想看 `taxi_pcie_axil_master` 的坏包处理而不跑完 `1024B` 遍历，可加过滤：`make SIM=verilator WAVES=1 COCOTB_TEST_FILTER=run_test_bad_ops`。
>    - 若想在 `Makefile` 下直接体验 256-bit 或 512-bit 位宽（观察 `taxi_pcie_us_axil_master` 从 3 拍变 1 拍的差异），直接覆盖参数即可：
>      `make SIM=verilator WAVES=1 PARAM_AXIS_PCIE_DATA_W=512`（`Makefile` 会自动把 `CQ_USER_W`/`CC_USER_W` 切换为 `183`/`81`）。

---

### 6.3 GTKWave 波形实战观察手册

你可以直接用 `gtkwave` 打开上面实测生成的 `.fst` 波形（全部在 18 KB ~ 432 KB 之间，秒开不卡顿），按以下**真实编译验证的层次路径**添加信号观察：

#### 实战一：理解 1DW 请求、写保序与错误响应（`taxi_pcie_axil_master_minimal`）
- **打开命令**：`gtkwave src/pcie/tb/taxi_pcie_axil_master_minimal/dump.fst &`
- **关键信号层次**：
  - 接口：`test_taxi_pcie_axil_master_minimal.rx_req_tlp` (`valid`, `ready`, `sop`, `eop`, `hdr`, `data`)、`m_axil` (`awvalid`, `awready`, `awaddr`, `wvalid`, `wdata`, `wstrb`, `bvalid`, `bready`, `arvalid`, `rdata`, `rvalid`)、`tx_cpl_tlp`
  - 内部（展开 `test_taxi_pcie_axil_master_minimal.uut`）：`req_state_reg`, `resp_state_reg`, `rx_req_tlp_hdr_fmt`, `rx_req_tlp_hdr_type`, `rx_req_tlp_hdr_first_be`, `resp_fifo_we`, `resp_fifo_wr_ptr_reg`, `resp_fifo_rd_ptr_reg`, `stat_err_cor`, `stat_err_uncor`
- **波形现象对照**：
  1. 在 `run_test_write` 期间，观察每收到一笔 `MWr`（`rx_req_tlp_hdr_fmt=3'b010/011`），`resp_fifo_we` 脉冲拉高 1 拍，`resp_state_reg` 进入 `RESP_STATE_WRITE` 等待 `m_axil.bvalid`；紧随其后的确认读必须等写响应从 `resp_fifo` 弹出后才能在 `tx_cpl_tlp` 上回传 `CplD`。
  2. 拉到波形末尾（`~6000 ns` 附近）看 `run_test_bad_ops`：IO 写/读时 `stat_err_cor` 拉高 1 拍且 `tx_cpl_tlp.hdr[79:77]` 返回 `3'b001 (UR)`；32B 写时 `stat_err_uncor` 拉高 1 拍且**无** `tx_cpl_tlp` 发出；32B 读时 `stat_err_cor` 拉高且 `tx_cpl_tlp.hdr[79:77]` 返回 `3'b100 (CA)`。

#### 实战二：观察 1024B 大读的 128B RCB 分片与宽拍拼装（`taxi_pcie_axil_master`）
- **打开命令**：`gtkwave src/pcie/tb/taxi_pcie_axil_master/dump.fst &`
- **关键信号层次**：展开 `test_taxi_pcie_axil_master.uut`
  - `req_state_reg`, `req_op_dword_count_reg`, `req_dword_count_reg`, `req_byte_count_reg`, `req_chunk_reg`, `resp_state_reg`, `resp_chunk_reg`, `resp_fifo_rd_first_reg`, `resp_fifo_rd_last_reg`, `resp_fifo_rd_byte_count_reg`, `resp_fifo_rd_lower_addr_reg`
- **波形现象对照**：
  - 搜索 `req_op_dword_count_reg == 11'h100`（即 256 DW = 1024 字节长包）：观察 `req_state_reg` 如何在 `REQ_STATE_READ_1` 和 `REQ_STATE_READ_2` 之间每隔 32 DW（128B）循环切换一次；在 `tx_cpl_tlp` 上可以看到连续发出 **8 个（或跨边界 9 个）`CplD` 分片**，每个分片的 `Byte Count` 从 `1024` 依次递减 `128`，而 `resp_chunk_reg` 在 `0` 和 `1` 之间翻转把两拍 32-bit `rdata` 拼成 64-bit `tx_cpl_tlp.data`！

#### 实战三：对比 UltraScale+ 原生 64-bit CQ/CC 跨拍拆包与 Skid Buffer（`taxi_pcie_us_axil_master`）
- **打开命令**：`gtkwave src/pcie/tb/taxi_pcie_us_axil_master/dump.fst &`
- **关键信号层次**：
  - 接口：`test_taxi_pcie_us_axil_master.s_axis_cq`, `m_axis_cc`, `m_axil`
  - 内部（展开 `test_taxi_pcie_us_axil_master.uut`）：`state_reg`, `type_reg`, `cpl_data_reg`, `status_reg`, `m_axis_cc_tvalid_int`, `m_axis_cc_tready_int_reg`, `temp_m_axis_cc_tvalid_reg`
- **波形现象对照**：
  1. 观察 `s_axis_cq` 在 64-bit 位宽下，一次 1DW Mem Write 如何耗时 3 拍（`STATE_IDLE` → `STATE_HEADER` → `STATE_WRITE_1`），然后进入 `STATE_WRITE_2` 等待 `bvalid` 后直接回 `STATE_IDLE`。
  2. 对比 `run_test_io_write`（`type_reg == 4'b0011`）：在 `STATE_WRITE_2` 收到 `bvalid` 后**并不回 `IDLE`**，而是拉高 `m_axis_cc_tvalid_int` 并经 `STATE_CPL_2` 发出一个 `cpl_data_reg=0`（3 DW，`tkeep` 最后一拍为 `2'b01`）的 `Cpl` 完成包！
  3. 在 `backpressure_inserter=cycle_pause` 时段，观察 `m_axis_cc.tready == 0` 期间 `temp_m_axis_cc_tvalid_reg` 如何暂存状态机吐出的那一拍完成包。

#### 实战四：观察 MSI-X 屏蔽/PBA 补发与硬件中断限流合并（`taxi_pcie_msix_axil` & `taxi_irq_rate_limit`）
- **打开命令**：
  - `gtkwave src/pcie/tb/taxi_pcie_msix_axil/dump.fst &`
  - `gtkwave src/pcie/tb/taxi_irq_rate_limit/dump.fst &`
- **MSI-X 观察要点**（展开 `test_taxi_pcie_msix_axil.uut`）：
  - `msix_enable`, `msix_mask`, `state_reg`, `irq_index_reg`, `vec_addr_reg`, `vec_data_reg`, `vec_mask_reg`, `pba_mem_wr_en`, `pba_mem_wr_data`, `pba_mem_rd_data_reg`
  - 当 `msix_mask` 拉高后注入中断 0~7，观察 `state_reg` 停在 `STATE_READ_TBL_2` 后**不进 `STATE_SEND_TLP`**，而是拉高 `pba_mem_wr_en` 把 `pba_mem[0]` 逐步置成 `0x00FF`；一旦 `msix_mask` 回到 `0`，`STATE_IDLE` 立刻扫描到 `pba_mem_rd_data_reg != 0`，按 `0→7` 依次取出地址与数据连发 8 个 `MWr` TLP 并清零 PBA！
- **IRQ 限流观察要点**（展开 `test_taxi_irq_rate_limit.uut`）：
  - `prescale_count_reg`, `time_count_reg`, `state_reg`, `cur_index_reg`, `irqn_reg`, `mem_wr_en`, `mem_wr_data`
  - 定位到 `Test interrupts (multiple)` 时段：Testbench 向 0~7 号向量连续灌入 **5 轮共 40 次**中断，但 `m_axis_irq` **只在第 1 轮立刻吐出 0~7 号共 8 次**，随后第 2~5 轮全部被 `STATE_IRQ_IN` 吸收为 `pending=1`；整整等待 **100 μs**（`time_count_reg` 增加 100）后，后台扫描 `STATE_IDLE` → `STATE_IRQ_OUT` 集中把 0~7 号向量**各补发 1 次**，40 次中断被干净地合并为 16 次！

---

## 附录：PCIe RTL 常见缩写与关键位域速查表

| 缩写 | 英文全称 | 一句话解释 |
| :--- | :--- | :--- |
| **RC / EP** | Root Complex / Endpoint | 根复合体（CPU/主机侧）与端点设备（FPGA 卡侧） |
| **PF / VF** | Physical / Virtual Function | 物理功能与 SR-IOV 虚拟功能 |
| **BDF** | Bus : Device . Function | 16-bit PCIe 设备拓扑寻址坐标（`[15:8]:[7:3].[2:0]`） |
| **BAR** | Base Address Register | 基地址寄存器，OS 枚举时用于给设备分配 MMIO / IO 地址段 |
| **TLP / DLLP** | Transaction / Data Link Layer Packet | 事务层数据包（携带读写/完成/消息）与数据链路层数据包（ACK/NAK/流控） |
| **MRd / MWr** | Memory Read / Memory Write | 内存读（Non-Posted，须回 `CplD`）与内存写（Posted，无完成包） |
| **IORd / IOWr** | IO Read / IO Write | I/O 空间读写（**两者皆为 Non-Posted**，写完须回 `Cpl`） |
| **Cpl / CplD** | Completion / Completion with Data | 完成包（`Status`: `SC=000`, `UR=001`, `CRS=010`, `CA=100`） |
| **BE** | Byte Enable (`First BE` / `Last BE`) | 4-bit 字节有效掩码，用于实现非 4B 对齐的读写及计算 `Byte Count` |
| **RCB** | Read Completion Boundary | 读完成边界（通常 64B 或 128B），多包拆分 `CplD` 的地址对齐粒度 |
| **MPS / MRRS** | Max Payload Size / Max Read Request Size | 单包最大载荷（如 256B/512B）与单次读请求最大长度（如 512B/4KB） |
| **CQ / CC / RQ / RC** | Completer Req/Cpl & Requester Req/Cpl | Xilinx UltraScale(+) PCIe 硬核的四条用户侧 AXI-Stream 通道 |
| **MSI / MSI-X** | Message Signaled Interrupts (-Extended) | 基于 1DW `MWr` 写内存的带内中断；MSI-X 支持 2048 向量与独立 Table/PBA |
| **PBA** | Pending Bit Array | MSI-X 只读挂起位数组，记录被屏蔽期间到达的中断 |
| **VPD / VSEC** | Vital Product Data / Vendor-Specific Ext Cap | 配置空间内的标准/厂商扩展 Capability，常用于免 BAR 带外控制与 Flash 烧录 |
