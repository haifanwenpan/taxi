# Taxi 以太网（Ethernet）RTL 零基础系统学习与精读指南

> [!NOTE]
> 本文档专为**具备数字逻辑/SystemVerilog 基础、但缺乏 Ethernet 协议与高速接口背景**的工程师编写，围绕 `/home/chenye/learning/taxi/src/eth` 下的开源以太网 MAC 与 PHY/PCS RTL 设计展开。文档包含**零基础协议速成**、**4 个核心模块的逐行源码精读**，以及在本地环境中**实测跑通的 Cocotb + Verilator 仿真指南与波形观测手册**。

---

## 目录与五阶段学习路线图

1. **阶段一：1G GMII MAC 入门（含精读一）** —— 理解字节级以太网帧封装、CRC-32、Padding、IFG 与 5 级延迟去 FCS 技巧。
   - 精读：[taxi_axis_gmii_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_gmii_tx.sv) → [taxi_axis_gmii_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_gmii_rx.sv) → [taxi_eth_mac_1g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g.sv)
2. **阶段二：外置 PHY 接口与跨时钟域 FIFO（含精读二）** —— 理解 MII/GMII/RGMII 引脚差异、DDR 采样、双计数器自动测速与帧模式异步 FIFO。
   - 精读：[taxi_rgmii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_rgmii_phy_if.sv) → [taxi_gmii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_gmii_phy_if.sv) → [taxi_mii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mii_phy_if.sv) → [taxi_eth_mac_1g_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_fifo.sv)
3. **阶段三：10G/25G XGMII MAC 进阶（含精读三）** —— 攻克 64-bit 并行成帧、Lane 0/4 对齐、DIC 间隙补偿与单实例变宽并行 CRC。
   - 精读：[taxi_axis_xgmii_tx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_tx_64.sv) → [taxi_axis_xgmii_rx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_rx_64.sv) → [taxi_axis_xgmii_tx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_tx_32.sv) → [taxi_eth_mac_10g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_10g.sv)
4. **阶段四：流控、PTP 与统计子系统** —— 掌握 LFC/PFC 暂停帧、IEEE 1588 硬件打戳与 RMON 流式计数。
   - 精读：[taxi_mac_ctrl_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_ctrl_tx.sv) / [taxi_mac_ctrl_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_ctrl_rx.sv) → [taxi_mac_pause_ctrl_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_pause_ctrl_tx.sv) / [taxi_mac_pause_ctrl_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_pause_ctrl_rx.sv) → [taxi_eth_mac_stats.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_stats.sv)
5. **阶段五：PCS 编码、Fused 融合架构与器件封装（含精读四）** —— 掌握 8b/10b、64b/66b、加扰器、帧同步（bitslip）、Fused 旁路 XGMII 设计以及 UltraScale GT/CMAC 封装。
   - 精读：[taxi_eth_phy_10g_rx_frame_sync.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_frame_sync.sv) → [taxi_eth_phy_10g_rx_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_if.sv) → [taxi_axis_baser_tx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_baser_tx_64.sv) → [taxi_eth_mac_25g_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_25g_us.sv)

---

### `src/eth/rtl` 全量模块分类索引表

下表列出 [src/eth/rtl](file:///home/chenye/learning/taxi/src/eth/rtl) 下全部 59 个 `.sv` 文件及 [src/eth/rtl/us](file:///home/chenye/learning/taxi/src/eth/rtl/us) 器件封装文件，方便检索：

| 所属层次 | 文件名 | 核心职责 |
| :--- | :--- | :--- |
| **1G MAC 核心** | [taxi_axis_gmii_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_gmii_tx.sv), [taxi_axis_gmii_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_gmii_rx.sv) | 8-bit AXI-Stream ↔ GMII/MII 帧收发、CRC-32、前导码、PTP 打戳 |
| **1G MAC 顶层与封装** | [taxi_eth_mac_1g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g.sv), [taxi_eth_mac_1g_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_fifo.sv) | 集成 Padding、流控、统计及异步帧 FIFO 封装 |
| **外置 PHY 接口** | [taxi_mii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mii_phy_if.sv), [taxi_gmii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_gmii_phy_if.sv), [taxi_rgmii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_rgmii_phy_if.sv) | MII/GMII/RGMII IOB 时序、DDR 转换、自动速率检测与分频门控 |
| **低速完整 MAC 套件** | [taxi_eth_mac_mii.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_mii.sv), [taxi_eth_mac_mii_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_mii_fifo.sv), [taxi_eth_mac_1g_gmii.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_gmii.sv), [taxi_eth_mac_1g_gmii_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_gmii_fifo.sv), [taxi_eth_mac_1g_rgmii.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_rgmii.sv), [taxi_eth_mac_1g_rgmii_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_rgmii_fifo.sv) | 1G/100M/10M MAC + 对应 PHY_IF (+ 异步 FIFO) 开箱即用组合 |
| **10G/25G MAC 核心** | [taxi_axis_xgmii_tx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_tx_64.sv), [taxi_axis_xgmii_rx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_rx_64.sv), [taxi_axis_xgmii_tx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_tx_32.sv), [taxi_axis_xgmii_rx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_rx_32.sv) | 64-bit / 32-bit AXI-Stream ↔ XGMII、DIC、并口 CRC、Gearbox/PTP |
| **10G/25G MAC 顶层** | [taxi_eth_mac_10g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_10g.sv), [taxi_eth_mac_10g_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_10g_fifo.sv) | 集成 Padding、PTP TD Leaf/CDC、流控、统计及异步帧 FIFO |
| **流控与统计** | [taxi_mac_ctrl_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_ctrl_tx.sv), [taxi_mac_ctrl_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_ctrl_rx.sv), [taxi_mac_pause_ctrl_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_pause_ctrl_tx.sv), [taxi_mac_pause_ctrl_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_pause_ctrl_rx.sv), [taxi_eth_mac_stats.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_stats.sv) | LFC/PFC 暂停帧生成解析、Quanta 定时器、TX 门控、RMON 统计收集 |
| **1G BASE-X / SGMII PHY** | [taxi_gmii_basex_enc.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_gmii_basex_enc.sv), [taxi_gmii_basex_dec.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_gmii_basex_dec.sv), [taxi_eth_phy_1g_basex_tx_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex_tx_if.sv), [taxi_eth_phy_1g_basex_rx_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex_rx_if.sv), [taxi_eth_phy_1g_basex_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex_tx.sv), [taxi_eth_phy_1g_basex_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex_rx.sv), [taxi_eth_phy_1g_basex_an.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex_an.sv), [taxi_eth_phy_1g_basex.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex.sv) | 1000BASE-X 8b/10b 有序集与极性控制、PRBS31、Clause 37 AN 与 SGMII 自协商 |
| **10G/25G BASE-R PHY** | [taxi_xgmii_baser_enc.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_xgmii_baser_enc.sv), [taxi_xgmii_baser_dec.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_xgmii_baser_dec.sv), [taxi_eth_phy_10g_tx_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_tx_if.sv), [taxi_eth_phy_10g_rx_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_if.sv), [taxi_eth_phy_10g_rx_frame_sync.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_frame_sync.sv), [taxi_eth_phy_10g_rx_ber_mon.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_ber_mon.sv), [taxi_eth_phy_10g_rx_watchdog.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_watchdog.sv), [taxi_eth_phy_10g_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_tx.sv), [taxi_eth_phy_10g_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx.sv), [taxi_eth_phy_10g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g.sv), [taxi_eth_phy_10g_usxgmii_an.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_usxgmii_an.sv) | 64b/66b 编解码、58 位自同步加扰/解扰、帧同步（bitslip）、BER 监视、看门狗、USXGMII 自协商 |
| **Fused 1G BASE-X MAC+PHY** | [taxi_axis_basex_tx_8.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_basex_tx_8.sv), [taxi_axis_basex_rx_8.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_basex_rx_8.sv), [taxi_axis_basex_tx_16.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_basex_tx_16.sv), [taxi_axis_basex_rx_16.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_basex_rx_16.sv), [taxi_eth_mac_phy_1g_basex_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_1g_basex_tx.sv), [taxi_eth_mac_phy_1g_basex_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_1g_basex_rx.sv), [taxi_eth_mac_phy_1g_basex.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_1g_basex.sv), [taxi_eth_mac_phy_1g_basex_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_1g_basex_fifo.sv) | 旁路 GMII，AXI-Stream 直连 8b/10b 符号与 SGMII 复制 |
| **Fused 10G/25G MAC+PHY** | [taxi_axis_baser_tx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_baser_tx_64.sv), [taxi_axis_baser_rx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_baser_rx_64.sv), [taxi_axis_baser_tx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_baser_tx_32.sv), [taxi_axis_baser_rx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_baser_rx_32.sv), [taxi_eth_mac_phy_10g_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_10g_tx.sv), [taxi_eth_mac_phy_10g_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_10g_rx.sv), [taxi_eth_mac_phy_10g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_10g.sv), [taxi_eth_mac_phy_10g_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_phy_10g_fifo.sv) | 旁路 XGMII，AXI-Stream 直出 64b/66b 块 + USXGMII + 低延迟优化 |
| **Xilinx 器件与 GT/CMAC 封装** | `rtl/us/`: [taxi_eth_mac_1g_basex_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_1g_basex_us.sv), [taxi_eth_mac_25g_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_25g_us.sv), [taxi_eth_mac_100g_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_100g_us.sv), [taxi_eth_phy_25g_us_gt_apb.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_phy_25g_us_gt_apb.sv) 等 16 个 `.sv` | 7-series/US/US+ GTX/GTH/GTY 收发器、QPLL 共享、APB DRP 控制、100G CMACE3/CMACE4 |

---

## 第一章：Ethernet 零基础速成（写给 RTL 工程师）

### 1.1 IEEE 802.3 硬件分层全景图

写以太网 RTL 必须理解 **IEEE 802.3 数据链路层与物理层（PHY）的分层边界**，因为每一层都对应一块硬件模块与时钟域：

```mermaid
flowchart LR
    U["用户逻辑 / DMA (taxi_axis_if)"] <--> MC["MAC Control (LFC / PFC 暂停帧)"]
    MC <--> MAC["MAC 核心 (前导码 / Padding / CRC-32 / IFG)"]
    MAC <--> RS["调和子层 RS (MII / GMII / RGMII / XGMII)"]
    RS <--> PCS["PCS 子层 (8b/10b 或 64b/66b / 加扰 / 同步 / AN)"]
    PCS <--> PMA["PMA / PMD (FPGA GT SerDes 或 外置 PHY 芯片)"]
    PMA <--> MED["物理介质 (网线 / 光纤)"]
```

芯片内外的物理边界有两种经典形态：
1. **外置 PHY 方案（10M/100M/1G）**：FPGA 内部只实现 **MAC + MII/GMII/RGMII 接口**，通过普通 IO 连到板载外部 PHY 芯片（如 Marvell/Realtek），PCS/PMA 在外部芯片内。
2. **集成 SerDes 方案（1G 光口 / 10G / 25G / 100G）**：FPGA 直接使用高速收发器 **GT（GTX/GTH/GTY）** 作为 PMA/PMD，因此 **PCS 逻辑必须在 FPGA 内部用 RTL 实现**，直连光模块或 DAC 铜缆。

---

### 1.2 以太网物理层帧结构（Wire Format）

用户在 AXI-Stream 上送给 MAC 的数据，只包含 **目的 MAC 地址到 Payload（载荷）**；真正发送到网线/光纤上的物理帧结构如下：

| 字段名称 | 字节数 | 物理层/MAC 典型值与含义 | 谁负责生成/剥离？ |
| :--- | :---: | :--- | :--- |
| **前导码（Preamble）** | 7 B | 连续 7 个 `0x55`（`01010101` 交替，供接收端时钟同步） | MAC TX 生成 / MAC RX 剥离 |
| **帧起始定界符（SFD）** | 1 B | 固定 `0xD5`（最后两位 `11` 打破交替，下一字节即目的 MAC） | MAC TX 生成 / MAC RX 剥离 |
| **目的 MAC 地址（Dst MAC）** | 6 B | 如广播 `FF:FF:FF:FF:FF:FF`；字节 0 的 bit 0 为 `1` 表示组播 | 用户逻辑提供 |
| **源 MAC 地址（Src MAC）** | 6 B | 发送方硬件地址 | 用户逻辑提供 |
| **EtherType / Length** | 2 B | 大端序。`0x0800`=IPv4、`0x86DD`=IPv6、`0x8100`=VLAN、`0x8808`=MAC Control | 用户逻辑提供（MAC 嗅探 `0x8100` 统计） |
| **Payload（载荷）** | 46 ~ 1500 B | 上层数据。若不足 46B，需用 `0x00` 补齐至 **64B 最小帧长（含 FCS）** | 不足时由 MAC/`taxi_axis_pad` 自动补零 |
| **FCS（帧校验序列）** | 4 B | **IEEE 802.3 CRC-32**（覆盖 Dst MAC 到 Payload 含 Padding），小端序发射 | MAC TX 计算附加 / MAC RX 校验剥离 |
| **帧间隙（IFG / IPG）** | ≥ 12 B | 两帧之间最小空闲（96 bit times），用于状态机复位与时钟频偏吸收 | MAC TX 强制插入空闲符号 |

---

### 1.3 xMII 与串行接口速查对比表

| 接口名称 | 目标速率 | 每次传输位宽 | 参考时钟与边沿 | 控制信号 | 物理介质/编码特点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **MII** | 10M / 100M | 4 bit (Nibble) | 2.5 MHz / 25 MHz SDR | `tx_en`, `tx_er`, `rx_dv`, `rx_er` | 外置 PHY，引脚较多 |
| **GMII** | 1G (兼容 10M/100M) | 8 bit (1 Byte) | 125 MHz SDR (低速降频) | `tx_en`, `tx_er`, `rx_dv`, `rx_er` | 1G 经典并行接口，RTL 教学最佳起点 |
| **RGMII** | 10M / 100M / 1G | 4 bit **DDR** (双沿=8b) | 125 / 25 / 2.5 MHz DDR | `tx_ctl`/`rx_ctl` 复用 `en` 与 `en^er` | 引脚减半，需 90° 相移时钟 |
| **1000BASE-X / SGMII** | 1G (SGMII 兼容低速) | 8b/10b (线上 1.25 Gbps) | 125 MHz (8b) / 62.5 MHz (16b) | 10b 控制字符 (`/S/`, `/T/`, `/I1/`, `/I2/`) | 编码开销 **25%**；`K28.5` 对齐 |
| **XGMII** | 10G (Taxi 扩展至 25G) | 64 bit (8 Lanes) / 32 bit | 156.25 MHz / 312.5 MHz | `txc`/`rxc`（每字节 1 bit 控制标志） | 内部逻辑接口；`0xFB` 启动、`0xFD` 结束、`0x07` 空闲 |
| **10G/25G BASE-R / USXGMII** | 10G / 25G (及 10M~10G) | **64b/66b** (10.3125 / 25.78125 Gbps) | 156.25 / 390.625 MHz (64b) | 2-bit Sync Header + Block Type | 编码开销仅 **3.125%**，58 位加扰 |

---

### 1.4 物理层编码直觉：为什么高速串口不能直接发原始比特？

1. **防长连 0/1 丢失时钟**：高速串行线靠 **CDR（时钟数据恢复）** 从跳变沿恢复时钟，长连 0/1 会失锁。
2. **直流平衡（DC Balance）**：交流耦合链路要求长周期内 `0` 和 `1` 数量均衡。

- **8b/10b（1G）**：8 bit 映为 10 bit（25% 开销），游程不超过 5，用 **Running Disparity (RD)** 维持正负电荷平衡，并用特殊 **K 码**（如 `K28.5`）定界。
- **64b/66b（10G/25G）**：每 64 bit 加 **2 bit 同步头**（开销仅 3.125%），确保每 66 bit 必有一次跳变，再用 **58 位自同步加扰器** 打乱载荷消除长连 0/1。

---

### 1.5 Taxi 的用户侧标准接口：`taxi_axis_if`

所有 Taxi MAC 均使用 [taxi_axis_if.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_if.sv) 接口（支持 `src`/`snk`/`mon` modport），在模块内部通过 `s_axis.DATA_W` 等自动检查参数：

- `tdata` / `tkeep` / `tlast` / `tvalid` / `tready`：标准 AXI4-Stream 数据与握手。注意除 `tlast=1` 的尾拍外，其余拍 `tkeep` 必须全为 `1`。
- `tid`（`s_axis_tx.tid`）：用户分配的 **TX Tag**。发射完成后 MAC 通过单拍完成流 `m_axis_tx_cpl`（`tdata`=时间戳，`tid`=原 Tag）回传，用于关联发送包与硬件时间戳。
- `tuser` 语义：
  - `s_axis_tx.tuser[0]`：拉高表示**毒化/中止当前帧**（发送错误字符让对端丢弃）。
  - `s_axis_tx.tuser[1]`：当 `TX_CPL_CTRL_IN_TUSER = 1` 且该位为 `1` 时，**抑制产生 `m_axis_tx_cpl`**（用于内部发送 Pause 控制帧）。
  - `m_axis_rx.tuser[0]`：**坏帧标志（Bad Frame）**（CRC 错、线错误或超长帧时在 `tlast` 拍置 `1`）。
  - `m_axis_rx.tuser[1 +: PTP_TS_W]`：开启 `PTP_TS_EN=1` 时携带 RX SFD 时刻的 64/96-bit 时间戳。

> [!WARNING]
> **为什么 MAC RX 口（`m_axis_rx`）没有 `tready` 反压？**
> 物理网线上的比特流由对端驱动，无法按暂停键让正在飞来的光/电信号停住。因此 MAC RX 核心无视反压直接输出；后级若速率不匹配，必须外接 **帧模式异步 FIFO**（`taxi_eth_mac_*_fifo`），在溢出时整帧丢弃。

---

## 第二章：1G MAC、外置 PHY 接口与 FIFO 架构 + 精读（一、二）

### 2.1 1G MAC 模块层次总览

```mermaid
flowchart TD
    TOP1["taxi_eth_mac_1g_rgmii"] --> RGMII["taxi_rgmii_phy_if (IO/DDR/自动测速)"]
    TOP1 --> MAC1G["taxi_eth_mac_1g"]
    TOP2["taxi_eth_mac_1g_fifo"] --> TXF["taxi_axis_async_fifo_adapter (TX Frame FIFO)"]
    TOP2 --> CPLF["taxi_axis_async_fifo (TX CPL FIFO)"]
    TOP2 --> RXF["taxi_axis_async_fifo_adapter (RX Frame FIFO)"]
    TOP2 --> MAC1G
    MAC1G --> CTRL["taxi_mac_ctrl_tx/rx + pause_ctrl (可选流控)"]
    MAC1G --> PAD["taxi_axis_pad (动态最小帧长 Padding)"]
    MAC1G --> GTX["taxi_axis_gmii_tx (8b TX 组帧 + CRC)"]
    MAC1G --> GRX["taxi_axis_gmii_rx (8b RX 解帧 + 校验)"]
    MAC1G --> STAT["taxi_eth_mac_stats (可选 RMON 统计)"]
```

---

### 2.2 【精读一】1G 发送与接收核心：`taxi_axis_gmii_tx.sv` 与 `taxi_axis_gmii_rx.sv`

#### A. 发送核心 [taxi_axis_gmii_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_gmii_tx.sv) 逐行剖析

1. **CRC-32 计算器例化（L189–204）**：
   ```systemverilog
   taxi_lfsr #(
       .LFSR_W(32), .LFSR_POLY(32'h4c11db7), .LFSR_GALOIS(1),
       .LFSR_FEED_FORWARD(0), .REVERSE(1), .DATA_W(DATA_W),
       .DATA_IN_EN(1'b1), .DATA_OUT_EN(1'b0)
   ) eth_crc_8 (
       .data_in(s_tdata_reg), .state_in(crc_state_reg),
       .data_out(), .state_out(crc_state)
   );
   ```
   - `32'h04c11db7` 是 IEEE 802.3 标准生成多项式；`REVERSE(1)` 表示每个字节先处理 LSB（符合以太网比特序）。在 `STATE_IDLE` 时 `crc_state_reg` 复位为全 `1`（`32'hffffffff`），在 `STATE_PAYLOAD` / `STATE_PAD` 时逐字节更新，最后在 `STATE_FCS`（L472–477）按小端字节序取反发射：`~crc_state_reg[7:0]` → `[15:8]` → `[23:16]` → `[31:24]`。

2. **多速率与 MII 4-bit 拆分机制（L268–280, L514–517）**：
   ```systemverilog
   if (!clk_enable) begin
       gmii_txd_next = gmii_txd_reg; // 冻结状态机与输出（用于 RGMII 10M/100M 降频门控）
       gmii_tx_en_next = gmii_tx_en_reg;
       gmii_tx_er_next = gmii_tx_er_reg;
       state_next = state_reg;
   end else if (mii_select && mii_odd_reg) begin
       mii_odd_next = 1'b0;          // MII 奇拍：冻结状态机，仅把上拍暂存的高4位输出
       gmii_txd_next = {4'd0, mii_msn_reg};
       ...
   end
   ```
   而在组合逻辑末尾（L514–517），只要 `mii_select == 1`，就会顺手把下一字节的高 4 位存入 `mii_msn_next = gmii_txd_next[7:4]`，只留低 4 位在 `gmii_txd_next[3:0]` 上，巧妙实现了 **8-bit 状态机零修改兼容 4-bit MII**！

3. **提前 1 拍预取（Pre-fetch）与帧抽干（Drain）（L374–416）**：
   - `STATE_PREAMBLE` 共发 7 个 `0x55`（`pre_cnt_reg` 从 `6` 递减到 `0`）。当 `pre_cnt_reg == 1`（L374）时拉高 `s_axis_tx_tready_next = 1'b1`，提前把第 0 字节数据锁入 `s_tdata_next`；下一拍 `pre_cnt_reg == 0` 发出 `ETH_SFD`（`0xD5`）并切入 `STATE_PAYLOAD`，数据零气泡衔接。
   - 在 `STATE_PAYLOAD`（L409–416），若遇到 `!s_axis_tx.tvalid`（下溢）、`s_axis_tx.tuser[0]`（毒化）或 `frame_len_lim_reg < 6`（超长），立即转 `STATE_LAST` 并拉高 `frame_error_next`。注意 `s_axis_tx_tready_next = frame_next`：如果用户包的 `tlast` 还没来（超长截断），状态机在 `STATE_LAST` / `STATE_FCS` / `STATE_IFG`（L502 `|| frame_reg`）期间会持续拉高 `tready` 把残余数据“抽干”，避免残留半个包污染下一帧！
   - 顶层 [taxi_eth_mac_1g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g.sv) 例化时故意传入 `.PADDING_EN(1'b0)`，因为前置 `taxi_axis_pad` 模块已支持动态 `cfg_tx_min_pkt_len`。

**1G TX 逐拍时序推演表（以 1 字节 Payload `0xAA`、`PADDING_EN=1`、`MIN_FRAME_LEN=8` 为例）**：

| 拍序 | `state_reg` | `pre_cnt` / `fcs_ptr` | `s_axis_tx` 动作 | `gmii_tx_en` | `gmii_txd` (线上) | CRC 动作 |
| :---: | :--- | :--- | :--- | :---: | :--- | :--- |
| T0 | `STATE_IDLE` | `pre_cnt=6` | 见 `tvalid=1`，锁 `tid` | `0 → 1` | `0x55` (第1个PRE) | `reset_crc=1` (`0xffffffff`) |
| T1..T5 | `STATE_PREAMBLE` | `6 → 2` | `tready=0` | `1` | `0x55` (第2..6个PRE) | `reset_crc=1` |
| T6 | `STATE_PREAMBLE` | `1` | **`tready_next=1` 预取 `0xAA`** | `1` | `0x55` (第7个PRE) | `reset_crc=1` |
| T7 | `STATE_PREAMBLE` | `0` | 见 `tlast=1`，取完包 | `1` | **`0xD5` (SFD)** | `reset_crc=1` |
| T8 | `STATE_PAYLOAD` | `frame_min_cnt` | `s_tdata_reg=0xAA` | `1` | `0xAA` (Payload) | `update_crc=1` |
| T9 | `STATE_LAST` | `frame_min_cnt=1` | 装填 Pad `8'd0` | `1` | ... (尾字节) | `update_crc=1` |
| T10 | `STATE_PAD` | `frame_min_cnt=0` | — | `1` | `0x00` (Pad) | `update_crc=1` |
| T11..14 | `STATE_FCS` | `fcs_ptr = 0..3` | — | `1` | `~crc[7:0]`..`[31:24]` | 保持输出 |
| T15.. | `STATE_IFG` | `ifg_cnt = 12 → 0` | — | `0` | `0x00` | 准备下帧 |

---

#### B. 接收核心 [taxi_axis_gmii_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_gmii_rx.sv) 逐行剖析

1. **MII 半字节相位锁定与 5 级延迟线（L450–509）**：
   ```systemverilog
   if (mii_select) begin
       mii_odd_reg <= !mii_odd_reg || !gmii_rx_dv;
       if (in_frame_reg) begin
           in_frame_reg <= gmii_rx_dv;
       end else if (gmii_rx_dv && {gmii_rxd[3:0], gmii_rxd_d0_reg[7:4]} == ETH_SFD) begin
           in_frame_reg <= 1'b1;
           start_packet_int_reg <= 1'b1;
           mii_odd_reg <= 1'b1; // 检测到 0xD5 的瞬间强制锁定位相！
       end
       gmii_rxd_d0_reg <= {gmii_rxd[3:0], gmii_rxd_d0_reg[7:4]};
       if (mii_odd_reg) begin // 仅在奇拍推动 d1..d4 流水线
           gmii_rxd_d1_reg <= gmii_rxd_d0_reg; ... gmii_rxd_d4_reg <= gmii_rxd_d3_reg;
       end ...
   end
   ```
   **为什么非要在 `0xD5` 重新锁一次 `mii_odd_reg`？** 因为 MII 接口没有字节边界信号，外部 PHY 送来的 `0x55` 前导码可能被截掉1个半字节或奇数半字节到达，只有识别出 `0xD5`（`SFD`）的那一刻才能绝对确定高低 4 位的字节边界！

2. **5 级延迟流水线天然剥离 4 字节 FCS（L337–413）**：
   假设线上收到 `0xD5(SFD), D0, D1, ..., Dn(最后Payload), F0, F1, F2, F3(4字节FCS)`，紧接着 `gmii_rx_dv` 变 `0`。观察 `d0..d4` 寄存器随拍移动的过程：

| 时刻 | 线上输入 `gmii_rxd` | `d0` | `d1` | `d2` | `d3` | `d4` | 状态机与输出行为 |
| :---: | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| S0 | `0xD5` (SFD) | `0x55` | `0x55` | `0x55` | `0x55` | `0x55` | `STATE_IDLE`: 准备收 SFD |
| S1 | `D0` (CRC算D0) | **`0xD5`** | `0x55` | `0x55` | `0x55` | `0x55` | `d0==0xD5` → 进入 `STATE_PIPE` |
| S2..S4 | `D1..D3` | `D2..` | ... | ... | ... | `0x55` | `STATE_PIPE`: 等待 SFD 流到 `d4` |
| S5 | `D4` | `D3` | `D2` | `D1` | `D0` | **`0xD5`** | `d4==0xD5` (L352) → 进入 `STATE_PAYLOAD`！ |
| ... | `F3` (最后FCS) | `F2` | `F1` | `F0` | `Dn` | `Dn-1` | `PAYLOAD`: 吐出 `Dn-1`，CRC 刚吃进 `F2` |
| **End** | **`dv = 0`!** | **`F3`** | **`F2`** | **`F1`** | **`F0`** | **`Dn`** | **`!gmii_rx_dv` (L372)：`d4` 恰好是 `Dn`！吐出 `Dn` 并拉高 `tlast=1`，检查 `crc_state == ~32'h2144df1c`，丢弃 `d0..d3` 的4B FCS！** |

   在 `STATE_PAYLOAD` 结束拍（L389–408），`crc_valid` 检查的就是 `crc_state == ~32'h2144df1c`（即 `32'hdebb20e3`）。这是 IEEE 802.3 CRC-32 连同 FCS 4 字节一起算完后的数学恒等残余值；若不匹配则置 `m_axis_rx.tuser[0] = 1'b1` 并累加 `stat_rx_err_bad_fcs`。

---

### 2.3 【精读二】RGMII 接口与自动测速：[taxi_rgmii_phy_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_rgmii_phy_if.sv)

1. **双计数器赛跑自动检测 PHY 速率（L66–125）**：
   - `rx_clk` 域每 8 拍翻转一轮 `rx_prescale[2]`（即每 4 个 RX 时钟边沿跳变一次），经 `taxi_sync_signal` 跨到 125 MHz `gtx_clk` 域。
   - `gtx_clk` 域内：`rx_speed_count_1[6:0]`（计满 127 个 125 MHz 周期）与 `rx_speed_count_2[1:0]`（计满 3 次翻转 = 12 个 RX 周期）同时开跑：
     - **10M（2.5 MHz）**：12 个 RX 周期需 $12 \times 50 = 600$ 个 125 MHz 周期，故 `rx_speed_count_1` 在 127 处先溢出（L100）→ 判为 `2'b00`；
     - **100M（25 MHz）**：12 个 RX 周期需 $12 \times 5 = 60$ 个 125 MHz 周期，`rx_speed_count_2` 先溢出，此时 `rx_speed_count_1` 约为 60，`rx_speed_count_1[6:5] != 0`（≥ 32，L111）→ 判为 `2'b01`；
     - **1000M（125 MHz）**：12 个 RX 周期仅需 12 个 125 MHz 周期，`rx_speed_count_1[6:5] == 0`（L114）→ 判为 `2'b10`。

2. **精妙的 100M 50% 占空比 ODDR 时钟合成（L157–239）**：
   在 125 MHz `gtx_clk` 下分频出 **25 MHz（5 分频）** 的 RGMII TX 时钟，奇数分频怎么做到完美 **50% 占空比（高 2.5 拍、低 2.5 拍）**？看 L172–183 与 L241–252：
   `clk_oddr_inst` 的 `d1` 在上升沿输出、`d2` 在下降沿输出，且每拍先执行 `rgmii_tx_clk_1_reg <= rgmii_tx_clk_2_reg`：

| `count_reg` | `rgmii_tx_clk_1` (上升沿) | `rgmii_tx_clk_2` (下降沿) | `rgmii_tx_clk_en` | `rgmii_tx_ctl_1/2` 输出 | 物理 `phy_rgmii_tx_clk` 波形 |
| :---: | :---: | :---: | :---: | :--- | :--- |
| **0** | `0` | `0` | `0` | `tx_en` | 低电平 (前半拍+后半拍 = 1.0 拍低) |
| **1** | `0` | `0` | `0` | `tx_en` | 低电平 (累计 2.0 拍低) |
| **2** | `0` (赋 `1` 下拍生效? 不，阻塞覆盖：L177 **`1`**!) | `1` | `0` | 见下拍 | 注：`count==2` 时 L177 置 `clk_1<=1, clk_2<=1` → 在 **count=3** 生效！ |
| **3** | `1` | `1` | `0` | `tx_en ^ tx_er` | 高电平 (1.0 拍高) |
| **4** | `1` | **`0`** (L180) | **`1`** (L181) | 上沿 `tx_en^tx_er` | **高 0.5 拍 + 低 0.5 拍（总计 2.5 高 + 2.5 低）！下拍取新半字节** |

   由于 `count==2` 置 `clk_1<=1, clk_2<=1`，`count==4` 只置 `clk_2<=0`（而 `clk_1` 继承上一拍的 `clk_2=1`），在 `count==0` 时由 `clk_1<=clk_2=0` 落回低电平，借由 ODDR 下降沿切半拍，完美合成 **2.5 周期高 + 2.5 周期低 = 5.0 周期（25 MHz 50% 占空比）**，同时在低电平期间输出 `tx_en`，高电平期间输出 `tx_en ^ tx_er`，完全符合 RGMII 100M 规范！

---

### 2.4 FIFO 跨时钟域封装（`taxi_eth_mac_1g_fifo.sv` 与 `taxi_eth_mac_10g_fifo.sv`）

- **位宽适配与异步 CDC**：TX/RX 各使用一个 `taxi_axis_async_fifo_adapter`，完成 `logic_clk ↔ tx/rx_clk` 跨时钟域及总线位宽转换。
- **帧模式丢包（`FRAME_FIFO=1`）**：配置 `USER_BAD_FRAME_VALUE=1`、`USER_BAD_FRAME_MASK=1`。`tlast=1` 时若 `tuser[0]==1`（CRC 错、对齐错或未转发控制帧）或超长，写指针直接回滚丢弃整帧。TX 设 `DROP_WHEN_FULL=0`（反压 `s_axis_tx.tready`），RX 设 `DROP_WHEN_FULL=1`（溢出丢帧并计入 `stat_rx_fifo_drop`）。
- **单周期脉冲 CDC**：错误脉冲采用**翻转同步器（Toggle-CDC）**：源域 `sync_reg_1 <= sync_reg_1 ^ pulse` → 目的域 3 级 FF → `sync_reg_3 ^ sync_reg_4` 边沿还原。
- *源码细节提示*：[taxi_eth_mac_1g_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_1g_fifo.sv#L274) 中 `.rx_error_bad_frame(rx_error_bad_frame_int)` 目前被注释掉（未接出），而 [taxi_eth_mac_10g_fifo.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_10g_fifo.sv#L392) 正常连接了 `.stat_rx_pkt_bad(rx_error_bad_frame_int)`。

---

## 第三章：10G/25G XGMII MAC 架构与核心模块精读（三）

### 3.1 XGMII 控制字符与单拍前导码

64-bit XGMII 每拍吞吐 8 字节（`xgmii_txd[63:0]`），配合 `xgmii_txc[7:0]` 标记控制字节：`XGMII_IDLE=8'h07`、`XGMII_START=8'hFB`、`XGMII_TERM=8'hFD`、`XGMII_ERROR=8'hFE`、`XGMII_SEQ_OS=8'h9C`、`XGMII_SIG_OS=8'h5C`。由于 `0xFB` 取代第 1 个前导码 `0x55`，1 拍即可完成整个前导码与 SFD 发送：`{8'hD5, {6{8'h55}}, 8'hFB}`（`txc = 8'b0000_0001`）。

---

### 3.2 【精读三】64-bit XGMII 收发核心：`taxi_axis_xgmii_tx_64.sv` 与 `taxi_axis_xgmii_rx_64.sv`

#### A. 发送核心 [taxi_axis_xgmii_tx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_tx_64.sv) 逐行剖析

1. **只用 1 个 LFSR 实现 1~8 字节变宽并行 CRC（L238–255, L459–468）**：
   ```systemverilog
   taxi_lfsr #(
       .LFSR_W(32), .LFSR_POLY(32'h4c11db7), .LFSR_GALOIS(1),
       .LFSR_FEED_FORWARD(0), .REVERSE(1),
       .DATA_W(DATA_W+24), // 64 + 24 = 88 bit!
       .STATE_SHIFT_PRE(0), .STATE_SHIFT_POST(-24) // 计算完状态往回退 3 字节！
   ) eth_crc (
       .data_in(crc_data_reg), .state_in('0), .state_out(crc_state)
   );
   ```
   配合组合逻辑（L459–468）：
   ```systemverilog
   casez (s_axis_tx.tkeep)
       8'b11111111: crc_data_next = {24'd0, s_axis_tx.tdata}              ^ {56'd0, crc_state};
       8'b01111111: crc_data_next = {24'd0, s_axis_tx.tdata[55:0], 8'd0}  ^ {48'd0, crc_state, 8'd0};
       ...
       default:     crc_data_next = {24'd0, s_axis_tx.tdata[7:0],  56'd0} ^ {crc_state, 56'd0};
   endcase
   ```
   **原理拆解**：因为 CRC 是线性运算，$CRC(S, D) = CRC(0, D \oplus S_{\text{对齐}})$。当某拍有 $k$ 个有效字节（$1 \le k \le 8$）时，Taxi 把数据与当前 `crc_state` 一起左移 $(8-k)$ 个字节（紧贴 64-bit 高位，相当于把有效数据前移了 $k$ 字节之后再补 $8-k$ 个零）。如果 `DATA_W` 是 64，这样算完正好相当于后面多进了 $8-k$ 字节零（只有满 8 字节时才是想要的）。而 `DATA_W = 64+24`（多加 3 字节=24 bit 高位零）配 `STATE_SHIFT_POST(-24)` 的作用，正是在数学矩阵上允许一次最多吞入 11 字节后再回退 3 字节——使得 **不论尾拍是 1~8 个字节，只需要这 1 个固定 88-bit LFSR 就能直接得到精确 CRC**！而且 `crc_data_reg` 在输入端打了一拍，大幅缓解 64-bit 组合路径时序压力。

2. **尾拍 FCS 拼接表与 DIC / Lane 0-4 换道实战推演（L257–310, L551, L592–617, L648–671）**：
   - `keep2empty(tkeep)` 计算尾拍空字节数 `s_empty`（0=8字节有效，7=1字节有效）：
     - `s_empty = 7, 6, 5`（有效 1~3B）：剩余数据 + 4B FCS + `TERM` + `0..2B IDLE` **1 拍装完**（`extra_cycle = 0`，`ifg_offset = 3, 2, 1`）；
     - `s_empty = 4, 3, 2, 1, 0`（有效 4~8B）：需要 **2 拍**（`extra_cycle = 1`，第 2 拍自带 `ifg_offset = 8, 7, 6, 5, 4`）。
   - 核心 IFG 与 DIC 公式（L551 / L592）：
     $$\text{ifg\_cnt\_next} = \max(\text{cfg\_tx\_ifg}, 12) - \text{ifg\_offset} + (\text{swap\_lanes\_reg} ? 4 : 0) + \text{deficit\_idle\_cnt\_reg}$$
   - **具体数值推演（连续发送 65 字节包，`cfg_tx_ifg = 12`，`DIC_EN = 1`）**：
     - **第 1 帧（65B）**：从 Lane 0 发（`swap=0, dic=0`）。尾拍有效 1B → `s_empty=7`，`extra_cycle=0`，`ifg_offset=3`。
       $\text{ifg\_cnt} = 12 - 3 + 0 + 0 = 9$。进 `STATE_IFG` 减 8 → 剩 `1`（$0 \le 1 \le 3$）。
       判定：`swap_lanes_next = 0`（下帧仍从 Lane 0 发），**`deficit_idle_cnt_next = 1`**（实际 IFG=11B，欠 1B）！
     - **第 2 帧（65B）**：从 Lane 0 发（`swap=0, dic=1`）。尾拍 `s_empty=7, ifg_offset=3`。
       $\text{ifg\_cnt} = 12 - 3 + 0 + 1 = 10$。进 `STATE_IFG` 减 8 → 剩 `2`（$0 \le 2 \le 3$）。
       判定：`swap_lanes_next = 0`，**`deficit_idle_cnt_next = 2`**（累计欠 2B）。
     - **第 3 帧（65B）**：同理 $\text{ifg\_cnt} = 11$ → 减 8 剩 `3` → `swap=0, dic=3`。
     - **第 4 帧（65B）**：$\text{ifg\_cnt} = 12 - 3 + 0 + 3 = 12$ → 减 8 剩 **`4`**（$4 \le 4 \le 7$）！
       判定：**`swap_lanes_next = 1`（下帧切到 Lane 4 启动，物理多插 4B IDLE！）**，`deficit_idle_cnt_next = 4 - 4 = 0`（欠账全部还清！）。
     - 完美闭环：4 个包总 IDLE = $11 + 11 + 11 + 15 = 48$ 字节，**平均每包精确等于 12.0 字节，零带宽浪费**！

#### B. 接收核心 [taxi_axis_xgmii_rx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_rx_64.sv) 逐行剖析

1. **反向优先级 `TERM` 定位与 Lane 解除偏移（L580–612）**：
   - 若 `XGMII_START` 在 Lane 4（`rxc[4] && rxd[39:32]==8'hFB`），置 `lanes_swapped_reg <= 1'b1`，随后用 `{xgmii_rxd_masked[31:0], swap_rxd_reg}` 将全部数据重新拼接回 Lane 0 对齐。
   - 扫描 `TERM` 时采用 `for (i = 7; i >= 0; i = i - 1)`，从高 Lane 往低 Lane 覆盖赋值，确保即使单拍内出现多个 `TERM` 也能取最靠前的合法结束点；并设定 `term_first_cycle_reg <= (i <= 4)`（若 `TERM` 在 Lane 0..4，减去 4 字节 FCS 后本帧结束点已落在前一拍 `d1` 中，无需进 `STATE_LAST`）。
2. **Lane-4 CRC 预初值与 8 残余常数（L201–208, L615–632）**：
   - 在 `L254` 先将所有控制字符（除 Lane 0）掩码清零：`xgmii_rxd_masked`。
   - 当 `START` 在 Lane 0 时初值为 `32'hffffffff`（L622）；当 `START` 在 Lane 4 时，`xgmii_start_swap_reg` 使下一拍以 `{rxd[63:32], 32'd0}` 喂入 LFSR（前 4 字节为 0），因此提前把初值设成倒推 4 个零字节的 **`~32'h6dd90a9d`**（L629），吃进前 4 字节零后正好还原为 `32'hffffffff`！
   - 因为尾部的 `TERM` 和 `IDLE` 也被清零继续送进 64-bit LFSR，代码在 L201–208 并行比对 8 个零扩展残余常量：`crc_valid[7]`（`~32'h2144df1c`, 0 个尾随零）至 `crc_valid[0]`（`~32'h6b87b1ec`, 7 个尾随零）。
3. **PTP 半周期插值与 96-bit ToD 秒进位处理（L571–577, L635–640）**：
   - 当 `xgmii_start_swap_reg`（Lane 4 启动）时，在 `ptp_ts[45:0]` 上叠加半个时钟周期 `ts_inc_reg >> 1`（约 3.2 ns）；随后在下一拍执行 `$signed({1'b0, ptp_ts_reg[45:16]}) - $signed(31'd1000000000)` 检查纳秒是否跨越 10 亿进位到秒字段 `[95:48]`，用最高位借位 `ptp_ts_borrow_reg` 二选一。

---

### 3.3 32-bit vs 64-bit XGMII 核对比

当 `DATA_W = 32` 时，[taxi_eth_mac_10g.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_10g.sv) 切换到 [taxi_axis_xgmii_tx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_tx_32.sv) 与 [taxi_axis_xgmii_rx_32.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_xgmii_rx_32.sv)：

| 对比维度 | 64-bit XGMII 核 (`_64`) | 32-bit XGMII 核 (`_32`) |
| :--- | :--- | :--- |
| **适用速率与时钟** | 10G (156.25 MHz) / 25G (390.625 MHz) | **仅 10G** (312.5 MHz；7 系列 FPGA 的唯一选择) |
| **Lane 0/4 对齐** | 必须支持 `swap_lanes` 与半字移位 | 总线就是 4 字节宽，`START` **永远在 Lane 0**，无需换道 |
| **前导码周期** | 1 拍发完（`STATE_IDLE` 直接发完 8B） | 2 拍发完（`STATE_IDLE` + `STATE_PREAMBLE`） |
| **RX 流水线与 CRC** | 2 拍流水线 `d0..d1`，8 个残余值 | 3 拍流水线 `d0..d2`（剥离 4B FCS），4 个残余值 |
| **PTP 时间戳补偿** | Lane 4 启动时需叠加半周期 `ts_inc >> 1` | 永远在拍头启动，无需半周期插值 |

---

## 第四章：高级 MAC 特性——流控（LFC/PFC）、PTP 时间戳与统计收集

### 4.1 MAC Control 与 LFC / PFC 硬件流控

**背景知识**：当接收端缓存紧张时，IEEE 802.3 定义了固定 60 字节载荷（加 4B FCS = 64B）的 **MAC Control 帧**来请求对端暂停发包：
- **目的 MAC**：默认组播控制地址 `01:80:C2:00:00:01`；**EtherType**：`0x8808`。
- **Opcode**：`0x0001` 为 **LFC（802.3x 链路级 Pause）**，后跟 2 字节暂停时间（Quanta）；`0x0101` 为 **PFC（802.1Qbb 优先级流控）**，后跟 2 字节 8-class 使能掩码 + 8×2 字节各优先级独立 Quanta。

核心 RTL 实现机制（[taxi_mac_ctrl_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_ctrl_tx.sv), [taxi_mac_ctrl_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_ctrl_rx.sv), [taxi_mac_pause_ctrl_tx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_pause_ctrl_tx.sv), [taxi_mac_pause_ctrl_rx.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_mac_pause_ctrl_rx.sv)）：
1. **TX 暂停门控与 MCF 旁路**：`taxi_mac_ctrl_tx` 在包边界检查 `tx_pause_req` 并拉低用户侧 `s_axis_tready`，但内部生成的 Pause 帧（`send_mcf_reg`）**旁路 `tx_pause_req` 优先发往底层**，避免死锁。同时顶层配置 `.mcf_user(2'b10)` 并启用 `TX_CPL_CTRL_IN_TUSER=1`，使内部 Pause 帧不会产生虚假的 `m_axis_tx_cpl`。
2. **RX 过滤与 FIFO 自动丢弃**：`taxi_mac_ctrl_rx` 直通嗅探 `0x8808` 控制帧。若 `cfg_mcf_rx_forward == 0`，在 `tlast` 时强制将 `m_axis_tuser_int[0]` 置 `1`，让下游帧模式 RX FIFO 自动回滚丢弃该控制帧。
3. **定点数 Quanta 引擎（`QW=16, QFB=8`）**：1 Pause Quantum = 512 bit times。10-bit Q2.8 累加器每拍加 `cfg_quanta_step`（10G 64b 为 `32`、10G 32b 为 `16`、1G GMII 为 `4`、MII 为 `2`）。RX 端仅在 `rx_lfc_ack == 1`（确认 TX 已实际暂停）时才递减 Quanta；LFC 模式下 `taxi_eth_mac_1g`/`10g` 内部用 `taxi_sync_signal` 自动完成 `rx_clk ↔ tx_clk` 闭环握手。

---

### 4.2 IEEE 1588 PTP 硬件时间戳

- **TX 闭环**：用户在 `s_axis_tx.tid` 写入 Tag；MAC TX 在发出 SFD/Start 时捕获 `ptp_ts`，通过单拍完成流 `m_axis_tx_cpl`（`tdata`=时间戳，`tid`=原 Tag）回传。
- **RX 随路**：捕获的 RX SFD 时间戳附着在 `m_axis_rx.tuser[1 +: PTP_TS_W]` 上（支持 64-bit 相对时间或 96-bit ToD）。
- **64-bit 半周期插值与时间分发**：64-bit 156.25 MHz 周期长达 6.4 ns，Lane 4 启动时由 `ts_inc_reg >> 1` 叠加 3.2 ns 并做 96-bit ToD 纳秒跨秒进位检测。顶层 `taxi_eth_mac_10g` 支持单线串行时间分发叶节点 `taxi_ptp_td_leaf`（`PTP_TD_EN=1`），`taxi_eth_mac_10g_fifo` 支持 `taxi_ptp_clock_cdc`。

---

### 4.3 流式统计收集子系统（`taxi_eth_mac_stats.sv`）

[taxi_eth_mac_stats.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_mac_stats.sv) 在 `tx_clk` 与 `rx_clk` 域分别例化 `taxi_stats_collect`（本地小 RAM 累加增量，每 `STAT_UPDATE_PERIOD=1024` 拍通过 32 深异步 FIFO 吐给 `stat_clk` 域的 `taxi_axis_arb_mux`），并支持可选 ASCII 标签字符串（`STAT_STR_EN=1`）。通过 `STAT_TX_LEVEL` / `STAT_RX_LEVEL` 裁剪：**Level 0**（8 计数器：字节/包/错/下溢/溢出/控制等）、**Level 1**（16 计数器：增加 RMON 包长分布直方图）、**Level 2**（32 计数器：增加巨型帧、单播/组播/广播/VLAN、LFC/PFC 与残片/Jabber）。

---

## 第五章：PCS/PHY 层深度解析与精读（四）

### 5.1 1G 1000BASE-X / SGMII PCS（8b/10b 世界）

[taxi_eth_phy_1g_basex.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex.sv) 封装了 [taxi_gmii_basex_enc.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_gmii_basex_enc.sv)、[taxi_gmii_basex_dec.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_gmii_basex_dec.sv) 与自协商模块 [taxi_eth_phy_1g_basex_an.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_1g_basex_an.sv)（注意 Xilinx GT 硬核已内置 8b/10b 查表，故 `ENC_8B10B_EN=0`，RTL 通过 `txchardispmode`/`txchardispval` 控制极性）：

| 有序集 / 符号 | 编码构成 | 含义与作用 |
| :--- | :--- | :--- |
| **`/C1/`** / **`/C2/`** | `{D(21,5), K(28,5)}` / `{D(2,2), K(28,5)}` | 自协商配置集 1/2（交替发送 + 2B `an_cfg`） |
| **`/I1/`** / **`/I2/`** | `{D(5,6), K(28,5)}` / `{D(16,2), K(28,5)}` | 空闲集：`K28.5` 前极性为 RD+ 用 `/I1/`，为 RD− 用 `/I2/`，确保空闲集**永远以 RD− 结束** |
| **`/S/`** / **`/T/`** | `K(27,7)` (`0xFB`) / `K(29,7)` (`0xFD`) | 帧起始（仅偶边界）与帧结束 |
| **`/R/`** / **`/V/`** | `K(23,7)` (`0xF7`) / `K(30,7)` (`0xFE`) | 载波扩展填充（保持 `K28.5` 偶对齐）与错误传播 |

Clause 37 自协商共 7 个状态（`STATE_START` → `STATE_AN_RESTART` → `STATE_ABILITY_DET` → `STATE_ACK_DET` → `STATE_ACK_CPL` → `STATE_IDLE_DET` → `STATE_DONE`），需连续 3 个匹配 `/C/` 或 `/I/`；1000BASE-X 链路定时器为 **10 ms**，SGMII 为 **1.6 ms**，并通过配置字 `bit 0`（SGMII=1, 1000BASE-X=0）在 4 次不匹配后自动切换模式。

---

### 5.2 10G/25G BASE-R / USXGMII PCS（64b/66b 世界）

```mermaid
flowchart LR
    subgraph TX["发送方向 (tx_clk)"]
        XTX["XGMII 输入 (64b/32b)"] --> ENC["taxi_xgmii_baser_enc (64b/66b 块编码)"]
        ENC --> TXIF["taxi_eth_phy_10g_tx_if (58位加扰器 / PRBS31)"]
    end
    subgraph RX["接收方向 (rx_clk)"]
        RXIF["taxi_eth_phy_10g_rx_if (帧同步bitslip / BER / 看门狗 / 58位解扰)"] --> DEC["taxi_xgmii_baser_dec (64b/66b 块解码)"]
        DEC --> XRX["XGMII 输出"]
    end
```

1. **64b/66b 同步头 LSB-first 陷阱**：[taxi_xgmii_baser_enc.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_xgmii_baser_enc.sv) 中 `SYNC_DATA = 2'b10`、`SYNC_CTRL = 2'b01`，因为线上先发 `hdr[0]`，所以实际上线是 `01`（数据）与 `10`（控制）；`2'b00` 和 `2'b11` 为非法头。
2. **15 种 Block Type 的高 4 位唯一性**：`0x1e, 0x2d, 0x33, 0x4b, 0x55, 0x66, 0x78, 0x87, 0x99, 0xaa, 0xb4, 0xcc, 0xd2, 0xe1, 0xff` —— 高 4 位 `[7:4]` 为 `1..f` 互不重复，解码器只看 `[7:4]` 做数据通路多路选择，旁路并行验全 8 位，极大降低高频路径扇出！
3. **RX 链路健康与 USXGMII**：BER 监视器（[taxi_eth_phy_10g_rx_ber_mon.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_ber_mon.sv)）在 125 µs 窗口内计满 16 个错头报 `rx_high_ber`；看门狗（[taxi_eth_phy_10g_rx_watchdog.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_watchdog.sv)）连续 16 个坏 125 µs 窗口触发 `serdes_rx_reset_req`，16 个好窗口拉高 `rx_status`。USXGMII（[taxi_eth_phy_10g_usxgmii_an.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_usxgmii_an.sv)）在 `O_SEQ_OS` 特征字节 `8'h03` 上跑 1.6 ms 自协商，并按 1×~1000× 复制列（不复制 `Start`/`Term`，且 5G 基准 1G 的 5× 奇数倍率用 `rep_split_reg` 跨块拆分）。

---

### 5.3 【精读四】64b/66b 同步、解扰与 Fused 编码核：`rx_frame_sync`、`rx_if` 与 `taxi_axis_baser_tx_64`

#### A. 帧同步状态机：[taxi_eth_phy_10g_rx_frame_sync.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_frame_sync.sv)（L72–108）

```systemverilog
if (bitslip_count_reg != 0) begin
    bitslip_count_next = bitslip_count_reg-1;        // 等待 bitslip 高电平或冷却期结束
end else if (serdes_rx_bitslip_reg) begin
    serdes_rx_bitslip_next = 1'b0;
    bitslip_count_next = BITSLIP_COUNT_W'(BITSLIP_LOW_CYCLES); // 默认冷却 7 拍，等 GT 滑动稳定
end else if (!serdes_rx_hdr_valid) begin
    // Gearbox 停顿拍跳过
end else if (serdes_rx_hdr == SYNC_CTRL || serdes_rx_hdr == SYNC_DATA) begin
    sh_count_next = sh_count_reg + 1;
    if (&sh_count_reg) begin // 收满 64 个同步头
        sh_count_next = '0; sh_invalid_count_next = '0;
        if (sh_invalid_count_reg == 0) rx_block_lock_next = 1'b1; // 64/64 全合法才锁定！
    end
end else begin
    sh_count_next = sh_count_reg + 1;
    sh_invalid_count_next = sh_invalid_count_reg + 1;
    if (!rx_block_lock_reg || &sh_invalid_count_reg) begin // 未锁定见错即滑；已锁定容忍 <16 个错
        sh_count_next = '0; sh_invalid_count_next = '0;
        rx_block_lock_next = 1'b0;
        serdes_rx_bitslip_next = 1'b1; // 触发 1 bit 滑动
        bitslip_count_next = BITSLIP_COUNT_W'(BITSLIP_HIGH_CYCLES);
    end else if (&sh_count_reg) begin
        sh_count_next = '0; sh_invalid_count_next = '0;
    end
end
```
这段不到 40 行的逻辑完美实现了 IEEE 802.3 Clause 49 Lock 状态机：**未锁定时零容忍**（只要碰到 `00`/`11` 立刻 `bitslip` 滑 1 bit 并冷却 7 拍），**锁定后具备迟滞抗噪能力**（必须 64 块窗口内累计出现 16 个非法同步头才失锁重滑，防止单比特误码引起链路震荡）。

#### B. 58 位自同步解扰器：[taxi_eth_phy_10g_rx_if.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_eth_phy_10g_rx_if.sv)（L156–177）

```systemverilog
taxi_lfsr #(
    .LFSR_W(58), .LFSR_POLY(58'h8000000001),
    .LFSR_GALOIS(0), .LFSR_FEED_FORWARD(1), .REVERSE(1),
    .DATA_W(DATA_W), .DATA_IN_EN(1'b1), .DATA_OUT_EN(1'b1)
) descrambler_inst (
    .data_in(serdes_rx_data_int), .state_in(scrambler_state_reg),
    .data_out(descrambled_rx_data), .state_out(scrambler_state)
);
always_ff @(posedge clk) begin
    if (!GBX_IF_EN || serdes_rx_data_valid_int) scrambler_state_reg <= scrambler_state;
end
```
注意这里的两个关键细节：(1) 只有 64-bit `serdes_rx_data_int` 送入解扰器，2-bit `serdes_rx_hdr_int` **绝不解扰**；(2) 低延迟 Gearbox 停顿拍（`serdes_rx_data_valid_int == 0`）必须冻结 `scrambler_state_reg`，否则移位寄存器会被无效拍冲乱！

#### C. Fused 发送直接块编码：[taxi_axis_baser_tx_64.sv](file:///home/chenye/learning/taxi/src/eth/rtl/taxi_axis_baser_tx_64.sv)（L870–976）

对比普通 XGMII TX，Fused 核彻底省去了 `xgmii_txd`/`txc`：
1. 在 **L870–898**，`swap_lanes_reg` 直接重映射 4-bit 紧凑枚举 `output_type_reg` 为 `output_type_remap`（例如将 `OUT_TYPE_START_0` 变成 `OUT_TYPE_START_4`、将 `OUT_TYPE_TERM_0..3` 变成 `OUT_TYPE_TERM_4..7`）。
2. 在 **L900–976**，如果遇到 `GBX_IF_EN && tx_gbx_req_stall`（GT 同步 Gearbox 停顿请求），直接冻结 `encoded_tx_data_reg` 与 `encoded_tx_hdr_reg`；否则一个平铺 `case (output_type_remap)` 直接查表拼出 `SYNC_CTRL`/`SYNC_DATA` 与 `BLOCK_TYPE_*`（包括在 `OUT_TYPE_IDLE` 时顺带发送 `tx_os` 有序集）。

---

## 第六章：Fused MAC+PHY 融合架构对比与 `rtl/us/` FPGA 器件封装

### 6.1 分离式（Separate）vs 融合式（Fused）MAC+PHY

```mermaid
flowchart LR
    subgraph SEP["传统分离式架构 (Separate)"]
        A1["AXI-Stream"] --> M1["taxi_eth_mac_10g"]
        M1 -- "XGMII (txd/txc)" --> P1["taxi_xgmii_baser_enc/dec"]
        P1 -- "64b/66b 块" --> IF1["tx_if / rx_if"]
    end
    subgraph FUS["Taxi 融合式架构 (Fused)"]
        A2["AXI-Stream"] --> B2["taxi_axis_baser_tx/rx_64 (直出直入 64b/66b 块)"]
        B2 -- "64b/66b 块 (无 XGMII)" --> IF2["tx_if / rx_if"]
    end
```

- **融合式优势**：彻底旁路 XGMII，消除两次控制字符编解码逻辑与 2 拍流水线延迟；10G 通道仅需约 **2000 LUTs / 2100 FFs**，25G 仅约 **2700 LUTs / 2500 FFs**；原生集成 USXGMII 自协商/列复制与低延迟 Gearbox 确定性相移 PTP 补偿（`ptp_ts_cor_val`）。
- **32-bit vs 64-bit**：7 系列仅支持 32-bit（312.5/322.27 MHz）；UltraScale/UltraScale+ 推荐 64-bit（10G/25G）。

### 6.2 FPGA 器件级封装概览（`src/eth/rtl/us/`）

- **Quad 共享与 `SIM=1`**：[taxi_eth_mac_25g_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_25g_us.sv)、[taxi_eth_mac_1g_basex_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_1g_basex_us.sv) 等通过通道 0 `HAS_COMMON=1` 共享 QPLL0/QPLL1；`SIM=1` 时旁路 GT/CMAC 黑盒原语以便 Verilator 仿真。
- **APB 控制面**：[taxi_eth_phy_25g_us_gt_apb.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_phy_25g_us_gt_apb.sv) 通过 `taxi_apb_interconnect_1s` 统一暴露 DRP 读写、极性、摆幅、环回、PRBS 与 Eyescan。
- **常规 (`CFG_LOW_LATENCY=0`) vs 低延迟 (`1`)**：常规模式使用 `64B66B_ASYNC` 与弹性缓冲（156.25/312.5 MHz，无 Gearbox 停顿）；低延迟模式开启 Buffer Bypass 与同步 `64B66B` Gearbox（161.13/322.27/402.83 MHz），由封装驱动 `serdes_tx_gbx_req_stall` / `gt_txsequence` 并计算 `tx/rx_ts_cor_val`。
- **100G 封装（[taxi_eth_mac_100g_us.sv](file:///home/chenye/learning/taxi/src/eth/rtl/us/taxi_eth_mac_100g_us.sv)）**：4×25G GTY + 硬核 CMAC IP（UltraScale 用 `CMACE3`，UltraScale+ 用带硬核 **RS-FEC** 的 `CMACE4`）+ 外围 `taxi_axis_pad` 与 `taxi_eth_mac_stats`。

---

## 第七章：真实仿真实战记录（实测通过！）与 Example 工程导读

### 7.1 本地仿真环境与依赖实录

`src/eth/tb/` 下的测试平台由三部分构成：
- `test_<dut>.sv`：将 `taxi_axis_if` 等 SystemVerilog 接口信号展开为扁平顶层端口供 Cocotb 驱动；
- `test_<dut>.py`：基于 `cocotbext-axi`、`cocotbext-eth`、`scapy` 及 `src/eth/tb/` 自带的 SERDES/PTP 模型（如 `baser.py`、`basex.py`、`ptp_td.py`）编写的自动化回归；
- `Makefile`：解析 `.f` 文件列表并直接调用 Verilator / Icarus 仿真。

在当前工作区 `/home/chenye/learning/taxi` 中，实测验证通过的软件环境如下（依赖清单见 [tox.ini](file:///home/chenye/learning/taxi/tox.ini)）：
- **Python / Pytest / Cocotb**：`Python 3.14.4`（`.venv`）、`pytest 9.2.0`、`cocotb 2.1.0`、`cocotb-test 0.3.0`、`cocotbext-axi 0.1.28`、`scapy 2.8.0`
- **补充安装命令**（`.venv` 原本缺少 `cocotbext-eth`，已执行安装）：
  ```bash
  .venv/bin/pip install cocotbext-eth==0.1.28
  ```
- **仿真器**：`.venv/bin/verilator` 为 **Verilator 5.050**（系统路径 `/usr/bin/verilator` 为 5.032）。

---

### 7.2 实测通过的三组核心仿真详情

我们在本地实际编译并跑通了涵盖 **1G GMII/MII**、**三速 RGMII DDR** 与 **10G/25G Fused MAC+PHY** 的三组渐进式仿真，全部 **0 失败（exit code 0）**：

| 仿真目标 | 实测命令 | 回归结果与耗时 | 测试覆盖内容 | 波形产物 |
| :--- | :--- | :--- | :--- | :--- |
| **1G MAC (Pytest)** | `source .venv/bin/activate && WAVES=1 pytest "src/eth/tb/taxi_eth_mac_1g/test_taxi_eth_mac_1g.py::test_taxi_eth_mac_1g[1]" -v` | **32/32 PASS**（回归 48.46s，含编译总计 71.73s） | GMII/MII (`mii_sel=False/True`) × `clk_enable` (`None`/`cycle_en`) × RX/TX/下溢/错包/超长/LFC/PFC | *见下方注（旧版 `cocotb-test` 未直接导出）* |
| **1G MAC (Makefile FST)** | `cd src/eth/tb/taxi_eth_mac_1g && PATH="/home/chenye/learning/taxi/.venv/bin:$PATH" make SIM=verilator WAVES=1 PARAM_PFC_EN=0 PARAM_PAUSE_EN=0` | **24 PASS, 8 SKIP**（21.32s，`PFC_EN=0` 跳过 LFC/PFC） | 同上除 LFC/PFC 外全部 24 项功能 | **[dump.fst](file:///home/chenye/learning/taxi/src/eth/tb/taxi_eth_mac_1g/dump.fst)（仅 3.8 MB）** |
| **1G RGMII MAC** | `source .venv/bin/activate && WAVES=1 pytest "src/eth/tb/taxi_eth_mac_1g_rgmii/test_taxi_eth_mac_1g_rgmii.py::test_taxi_eth_mac_1g_rgmii[1]" -v` | **18/18 PASS**（回归 328.05s，含编译总计 350.78s） | 1000M / 100M / 10M 三速率 × RX/TX/下溢/错包/LFC/PFC（含 `RgmiiPhy` 模型与自动速率切换） | *同 `cocotb-test`（未启用波形参数）* |
| **10G Fused MAC+PHY** | `source .venv/bin/activate && WAVES=1 pytest "src/eth/tb/taxi_eth_mac_phy_10g/test_taxi_eth_mac_phy_10g.py::test_taxi_eth_mac_phy_10g[64-1-0-1-0]" -v` | **9 PASS, 2 SKIP**（回归 17.97s，含编译总计 33.22s） | 64-bit 数据通路、IFG=12/0、TX Lane 0/4 DIC 对齐、下溢/错包、64b/66b 帧同步、USXGMII AN（`PFC_EN=0` 跳过 LFC/PFC） | **[dump.vcd](file:///home/chenye/learning/taxi/src/eth/tb/taxi_eth_mac_phy_10g/sim_build/test_taxi_eth_mac_phy_10g-64-1-0-1-0/dump.vcd)（475 MB）** |

> [!TIP]
> **实测总结出的三大仿真避坑经验**：
> 1. **Pytest 参数名写法**：参数化后在 Pytest 中的完整节点名分别是 `test_taxi_eth_mac_1g[1]`、`test_taxi_eth_mac_1g_rgmii[1]` 和 `test_taxi_eth_mac_phy_10g[64-1-0-1-0]`（依次对应 `data_w`, `ptp_td_en`, `gbx_en`, `dic_en`, `pfc_en`；若要跑 LFC/PFC，选 `[64-1-0-1-1]`）。
> 2. **FST（3.8 MB）vs VCD（475 MB）波形体积相差百倍**：旧版基于 `cocotb-test` 的测试（如 `taxi_eth_mac_1g`）直接跑 `pytest` 不会传递波形标志，改用目录内 `Makefile`（`make SIM=verilator WAVES=1`）即可生成极其紧凑的 `--trace-fst` 波形 `dump.fst`；而新版基于 Cocotb 2 `get_runner` 的测试（如 `taxi_eth_mac_phy_10g`）传入 `WAVES=1` 默认生成的是文本格式 `dump.vcd`（9 个用例即可达 475 MB）。建议抓 10G 长回归波形时配合 `COCOTB_TEST_FILTER=run_test_tx_alignment` 只跑单个子用例，或直接走 `Makefile` 导出 `.fst`！
> 3. **为什么 1G RGMII 跑了近 6 分钟？** 在 `10M` 速率下时钟仅有 `2.5 MHz`（每字节 800 ns），比 1000M 慢 100 倍，其中 `run_test_lfc/...speed=10000000.0` 单项就占了 86.29s。学习阶段若只想快速看 100M 或 1000M 波形，可在 `Makefile` 执行时加上 `COCOTB_TEST_FILTER="100000000"` 只跑 100M 用例。

---

### 7.3 GTKWave 波形实战观察指南

你可以直接用 `gtkwave` 打开上面实测生成的波形文件，按以下 **真实 RTL 层次路径** 添加信号观察：

1. **打开 1G MAC 波形**（`gtkwave src/eth/tb/taxi_eth_mac_1g/dump.fst &`）：
   - **TX 状态机与前导码/FCS**：展开 `test_taxi_eth_mac_1g.uut.axis_gmii_tx_inst`
     - 观察：`state_reg`, `pre_cnt_reg`, `s_tdata_reg`, `gmii_tx_en`, `gmii_txd`, `gmii_tx_er`, `mii_select`, `mii_odd_reg`, `crc_state_reg`
     - 现象对照：进入 `STATE_PREAMBLE` 后 `gmii_txd` 连续输出 7 个 `0x55` + 1 个 `0xD5`；切换到 `mii_select=1` 用例时观察 `mii_odd_reg` 如何在 0/1 间翻转拆出高低半字节。
   - **RX 5 级延迟线去 FCS**：展开 `test_taxi_eth_mac_1g.uut.axis_gmii_rx_inst`
     - 观察：`gmii_rx_dv`, `gmii_rxd`, `gmii_rxd_d0_reg`..`gmii_rxd_d4_reg`, `state_reg`, `crc_state_reg`, `crc_valid`, `m_axis_rx.tvalid`, `m_axis_rx.tlast`, `m_axis_rx.tuser`
     - 现象对照：在 `gmii_rx_dv` 跌落为 `0` 的那拍，`d4_reg` 吐出最后一个有效字节同时 `m_axis_rx.tlast=1`，且此时 `crc_state == 32'hdebb20e3`、`crc_valid=1`。

2. **打开 10G Fused MAC+PHY 波形**（`gtkwave src/eth/tb/taxi_eth_mac_phy_10g/sim_build/test_taxi_eth_mac_phy_10g-64-1-0-1-0/dump.vcd &`）：
   - **Fused TX（Lane 0/4 换道 + DIC + 64b/66b 编码）**：展开 `test_taxi_eth_mac_phy_10g.uut.eth_mac_phy_10g_tx_inst.axis_baser_tx_inst`
     - 观察：`state_reg`, `swap_lanes_reg`, `deficit_idle_cnt_reg`, `ifg_cnt_reg`, `output_type_reg`, `output_type_remap`, `encoded_tx_hdr`, `encoded_tx_data`
     - 现象对照：定位到 `run_test_tx_alignment` 时段，观察连续小包发射时 `swap_lanes_reg` 在 `0` 和 `1` 间切换、`deficit_idle_cnt_reg` 在 `0..3` 动态积累与归零，以及 `encoded_tx_hdr`（`2'b01` 控制 / `2'b10` 数据）与 `encoded_tx_data[7:0]` 的块类型编码（`0x78` Start0 / `0x33` Start4）。
   - **PCS RX 帧同步（Bitslip + 锁相）**：展开 `test_taxi_eth_mac_phy_10g.uut.eth_mac_phy_10g_rx_inst.eth_phy_10g_rx_if_inst.eth_phy_10g_rx_frame_sync_inst`
     - 观察：`serdes_rx_hdr`, `serdes_rx_bitslip`, `sh_count_reg`, `sh_invalid_count_reg`, `rx_block_lock`
     - 现象对照：定位到 `run_test_rx_frame_sync` 时段，看非对齐状态下每逢 `00`/`11` 非法头立刻触发 `serdes_rx_bitslip` 脉冲，对齐后 `sh_count_reg` 连续数到 63（64 个合法头）拉高 `rx_block_lock`。

---

### 7.4 推荐精读的两个板级 Example 工程

1. **入门级：[example/Arty/fpga/](file:///home/chenye/learning/taxi/src/eth/example/Arty/fpga/README.md)**（Digilent Arty A7, XC7A35T, 100M MII）
   - [fpga_core.sv](file:///home/chenye/learning/taxi/src/eth/example/Arty/fpga/rtl/fpga_core.sv) 例化了 `taxi_eth_mac_mii_fifo` 做 L2 环回（交换源/目的 MAC 后回发），并接出 3 Mbaud `taxi_xfcp_if_uart` → `taxi_xfcp_switch` → `taxi_xfcp_mod_stats` 通过串口实时读取统计计数器。附带 [test_fpga_core.py](file:///home/chenye/learning/taxi/src/eth/example/Arty/fpga/tb/fpga_core/test_fpga_core.py)。
2. **进阶级：[example/KC705/fpga_10g/](file:///home/chenye/learning/taxi/src/eth/example/KC705/fpga_10g/README.md)**（Xilinx KC705, XC7K325T, 10G SFP+ + 1G GMII/RGMII）
   - [fpga_core.sv](file:///home/chenye/learning/taxi/src/eth/example/KC705/fpga_10g/rtl/fpga_core.sv) 同时例化了 32-bit 低延迟融合核 `taxi_eth_mac_25g_us`（`FAMILY="kintex7"`, `CFG_LOW_LATENCY=1`, `COMBINED_MAC_PCS=1`, `MAC_DATA_W=32` 收敛于 322.265625 MHz）与 `taxi_eth_mac_1g_gmii_fifo` / `rgmii_fifo`，配合 `si5324_i2c_init.sv` 和 XFCP 调试总线。

---

## 附录：以太网 RTL 常见缩写速查表

| 缩写 | 英文全称 | 一句话解释 |
| :--- | :--- | :--- |
| **MAC** | Media Access Control | 媒体访问控制层（管前导码、Padding、CRC-32、IFG 与地址过滤） |
| **PCS** | Physical Coding Sublayer | 物理编码子层（管 8b/10b、64b/66b、加扰解扰、块对齐与自协商） |
| **PMA / PMD** | Physical Medium Attachment / Dependent | 物理介质连接/相关层（对应 FPGA GT SerDes 串并转换与光/电驱动） |
| **MII / GMII / RGMII / XGMII** | (Gigabit / Reduced / 10G) Media Independent Interface | MAC 与 PHY 之间的标准并行接口（4b / 8b / 4b-DDR / 32b或64b） |
| **SFD** | Start Frame Delimiter | 帧起始定界符（`0xD5`） |
| **FCS** | Frame Check Sequence | 帧校验序列（4 字节 IEEE 802.3 CRC-32） |
| **IFG / IPG** | Inter-Frame Gap / Inter-Packet Gap | 帧间隙（协议规定平均至少 12 字节） |
| **DIC** | Deficit Idle Count | 缺额空闲计数（64b XGMII 借用空闲字节维持 12B 平均 IFG 的无损算法） |
| **RD** | Running Disparity | 8b/10b 编码中维持直流平衡的累计极性状态（RD+ / RD−） |
| **LFC / PFC** | Link Flow Control / Priority-based Flow Control | 链路级暂停帧（802.3x）与基于 8 优先级的暂停帧（802.1Qbb） |
| **PTP** | Precision Time Protocol | IEEE 1588 精确时间同步协议（提供亚微秒/纳秒级硬件时间戳） |
| **SGMII / USXGMII** | Serial GMII / Universal Serial XGMII | 串行接口协议，分别在 1000BASE-X 与 10GBASE-R 通道上通过符号复制兼容低速率 |
| **GT / QPLL / DRP** | Gigabit Transceiver / Quad PLL / Dynamic Reconfiguration Port | Xilinx 高速串行收发器、Quad 共享锁相环与动态重配置接口 |
| **CMAC** | 100G Integrated Ethernet MAC | Xilinx UltraScale(+) 硬核 100G 以太网 MAC+PCS（CMACE3/CMACE4） |
