# Taxi AXI / AXI-Lite RTL 零基础系统学习与精读指南

> [!NOTE]
> 本文档专为**具备数字逻辑与 SystemVerilog 基础、但缺乏 AMBA AXI 总线背景**的硬件工程师编写，围绕 `/home/chenye/learning/taxi/src/axi` 下的开源工程级 AXI4 / AXI4-Lite / APB4 RTL 库展开。文档包含**零基础 AXI/APB 协议全景速成**、**全部 63 个 RTL 文件的分类索引与六大家族源码精读**、**经过逐行核实的真实源码隐患排雷**，以及在本地环境中**实测跑通的全部 20 组 Cocotb + Verilator 仿真、参数化 `pytest` 扩展验证与 GTKWave 波形观测手册**。

---

## 目录与六阶段学习路线图

`src/axi/rtl/` 共有 **63 个 SystemVerilog 文件**（总计 **18,432 行**代码），覆盖了片上互连所需的全套基础设施：**接口定义与参数桥（Interface & Tie）**、**时序切片与缓冲（Register & FIFO）**、**片上存储控制器（RAM & DP-RAM）**、**位宽与协议转换桥（5 大 Adapter 家族）**，以及**共享总线型 Interconnect 与全并行非阻塞 Crossbar**。推荐按以下六个阶段循序渐进学习：

1. **阶段一：协议背景筑基 + 接口抽象与参数桥（Tie）**
   - 吃透第一章的五通道解耦、`VALID`/`READY` 防死锁铁律、突发寻址/4KB 边界/`WSTRB` 非对齐计算、ID 保序规则与 `AxCACHE[1]`/`AxPROT[1]`。
   - 精读：[taxi_axi_if.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_if.sv)、[taxi_axil_if.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_if.sv) → [taxi_axi_tie.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_tie.sv) / [taxi_axil_tie.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_tie.sv)
2. **阶段二：时序收敛底座 —— Register Slice 与 AXI FIFO**
   - 攻克三模式切片（Bypass / Simple 50% 吞吐 / Skid Buffer 零气泡双缓冲）以及 `FIFO_DELAY=0/1`（Cut-through vs Store-and-Forward）。
   - 精读：[taxi_axi_register_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register_rd.sv) / [taxi_axi_register_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register_wr.sv) → [taxi_axi_fifo_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_rd.sv) / [taxi_axi_fifo_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_wr.sv)
3. **阶段三：片上存储器控制器 —— 单口与真双口异步 RAM**
   - 掌握突发拍数拆解、`PIPELINE_OUTPUT`（BRAM `DO_REG`）、`INTERLEAVE` 读写仲裁与 SDP/TDP BRAM 映射。
   - 精读：[taxi_axi_ram_if_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_rd.sv) / [taxi_axi_ram_if_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_wr.sv) / [taxi_axi_ram_if_rdwr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_rdwr.sv) → [taxi_axi_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram.sv) / [taxi_axi_dp_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_dp_ram.sv)
4. **阶段四：位宽与跨协议转换 —— 五大 Adapter 家族**
   - 攻克升降位宽（Upsize 合并 / Downsize 256 拍拆分公式）、AXI4 ↔ AXI4-Lite 桥接以及 AXI4-Lite → APB4 两拍状态机。
   - 精读：[taxi_axi_adapter_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_rd.sv) / [taxi_axi_adapter_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_wr.sv) → [taxi_axi_axil_adapter_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_axil_adapter_rd.sv) / `_wr.sv` → [taxi_axil_apb_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_apb_adapter.sv)
5. **阶段五：片上互连织网 —— Interconnect vs Crossbar**
   - 理解“面积优先共享总线”与“性能优先全交叉开关”的本质权衡，重点攻克 `taxi_axi_crossbar_addr.sv` 的 CAM 式 ID Thread 追踪表与写通道 1-slot 锁步路由。
   - 精读：[taxi_axi_interconnect_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_rd.sv) / `_wr.sv` → [taxi_axi_crossbar_addr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_addr.sv) → [taxi_axi_crossbar_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_rd.sv) / `_wr.sv`
6. **阶段六：仿真回归与 GTKWave 波形实战**
   - 运行全部 20 组 Verilator + Cocotb 仿真与 `pytest` 多位宽测试，结合 `src/axi/lab/` 纯 SV 实验，用 GTKWave 亲眼观察关键时序现象并对照第六章源码避坑清单。

---

### `src/axi/rtl` 全量 63 个文件分类索引表

| 所属类别 | 文件名（可点击直达） | 行数 | 协议体系 | 核心职责 | 配套 Testbench |
| :--- | :--- | :---: | :--- | :--- | :--- |
| **接口定义** | [taxi_axi_if.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_if.sv) | 261 | AXI4 | 完整 AXI4 五通道接口与 6 种 Modport（`wr/rd_{mst,slv,mon}`） | 全库 AXI4 TB 共用 |
| **接口定义** | [taxi_axil_if.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_if.sv) | 175 | AXI4-Lite | AXI4-Lite 五通道接口与 6 种 Modport | 全库 AXIL TB 共用 |
| **参数桥 (Tie)** | [taxi_axi_tie.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_tie.sv) | 61 | AXI4 | 组合逻辑参数适配桥顶层（包装 `_wr` + `_rd`） | 被 `_1s` 模块复用 |
| **参数桥 (Tie)** | [taxi_axi_tie_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_tie_rd.sv) | 78 | AXI4 | 读通道参数桥（高位地址截断、ID 零扩展、`*USER_EN` 交集） | 被 `_1s_rd` 复用 |
| **参数桥 (Tie)** | [taxi_axi_tie_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_tie_wr.sv) | 85 | AXI4 | 写通道参数桥（高位地址截断、ID 零扩展、`*USER_EN` 交集） | 被 `_1s_wr` 复用 |
| **参数桥 (Tie)** | [taxi_axil_tie.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_tie.sv) | 61 | AXI4-Lite | AXI-Lite 组合逻辑参数适配桥顶层 | 被 `_1s` 模块复用 |
| **参数桥 (Tie)** | [taxi_axil_tie_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_tie_rd.sv) | 64 | AXI4-Lite | AXI-Lite 读通道参数桥（高位地址截断、`*USER_EN` 交集） | 被 `_1s_rd` 复用 |
| **参数桥 (Tie)** | [taxi_axil_tie_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_tie_wr.sv) | 72 | AXI4-Lite | AXI-Lite 写通道参数桥（高位地址截断、`*USER_EN` 交集） | 被 `_1s_wr` 复用 |
| **寄存器切片** | [taxi_axi_register.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register.sv) | 94 | AXI4 | AXI4 时序寄存器切片顶层（默认 `AW/B/AR=1`, `W/R=2`） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_register/test_taxi_axi_register.py) |
| **寄存器切片** | [taxi_axi_register_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register_rd.sv) | 472 | AXI4 | AR/R 通道寄存器切片（支持 0=Bypass / 1=Simple / 2=Skid） | 由 `taxi_axi_register` 覆盖 |
| **寄存器切片** | [taxi_axi_register_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register_wr.sv) | 623 | AXI4 | AW/W/B 通道寄存器切片（支持 0 / 1 / 2 三模式） | 由 `taxi_axi_register` 覆盖 |
| **寄存器切片** | [taxi_axil_register.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_register.sv) | 94 | AXI4-Lite | AXI-Lite 寄存器切片顶层（默认全 5 通道 `=1`） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_register/test_taxi_axil_register.py) |
| **寄存器切片** | [taxi_axil_register_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_register_rd.sv) | 371 | AXI4-Lite | AXI-Lite AR/R 通道寄存器切片（支持 0 / 1 / 2 三模式） | 由 `taxi_axil_register` 覆盖 |
| **寄存器切片** | [taxi_axil_register_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_register_wr.sv) | 522 | AXI4-Lite | AXI-Lite AW/W/B 通道寄存器切片（支持 0 / 1 / 2 三模式） | 由 `taxi_axil_register` 覆盖 |
| **数据 FIFO** | [taxi_axi_fifo.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo.sv) | 86 | AXI4 | AXI4 读写数据通道同步 FIFO 顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_fifo/test_taxi_axi_fifo.py) |
| **数据 FIFO** | [taxi_axi_fifo_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_rd.sv) | 361 | AXI4 | R 通道深度缓冲（`READ_FIFO_DELAY=1` 时带 AR 计数防溢出门控） | 由 `taxi_axi_fifo` 覆盖 |
| **数据 FIFO** | [taxi_axi_fifo_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_wr.sv) | 397 | AXI4 | W 通道深度缓冲（`WRITE_FIFO_DELAY=1` 时 Store-and-Forward） | 由 `taxi_axi_fifo` 覆盖 |
| **片上 RAM** | [taxi_axi_ram_if_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_rd.sv) | 243 | AXI4 → SRAM | AXI4 读突发转单口 SRAM 读命令（支持 `PIPELINE_OUTPUT`） | 被 `dp_ram` 复用 |
| **片上 RAM** | [taxi_axi_ram_if_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_wr.sv) | 257 | AXI4 → SRAM | AXI4 写突发转单口 SRAM 写命令与 `B` 响应生成 | 被 `dp_ram` 复用 |
| **片上 RAM** | [taxi_axi_ram_if_rdwr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_rdwr.sv) | 236 | AXI4 → SRAM | 将读写合并到单个物理 RAM 口（`INTERLEAVE` 仲裁） | 被 `dp_ram` 复用 |
| **片上 RAM** | [taxi_axi_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram.sv) | 321 | AXI4 | 单口 AXI4 同步片上 RAM（内部映射为 SDP BRAM，无读写冲突） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_ram/test_taxi_axi_ram.py) |
| **片上 RAM** | [taxi_axi_dp_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_dp_ram.sv) | 244 | AXI4 | 双时钟真双口 AXI4 RAM（TDP BRAM，Port A/B 独立时钟与仲裁） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_dp_ram/test_taxi_axi_dp_ram.py) |
| **片上 RAM** | [taxi_axil_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_ram.sv) | 157 | AXI4-Lite | 单口 AXI-Lite 同步片上 RAM（SDP BRAM） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_ram/test_taxi_axil_ram.py) |
| **片上 RAM** | [taxi_axil_dp_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_dp_ram.sv) | 278 | AXI4-Lite | 双时钟真双口 AXI-Lite RAM（TDP BRAM，每口内部轮询读写） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_dp_ram/test_taxi_axil_dp_ram.py) |
| **适配器** | [taxi_axi_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter.sv) | 82 | AXI4 ↔ AXI4 | AXI4 数据位宽适配器顶层（`CONVERT_BURST`, `CONVERT_NARROW_BURST`） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_adapter/test_taxi_axi_adapter.py) |
| **适配器** | [taxi_axi_adapter_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_rd.sv) | 815 | AXI4 ↔ AXI4 | AXI4 读位宽转换（Bypass / Upsize / Downsize 256 拍拆分） | 由 `taxi_axi_adapter` 覆盖 |
| **适配器** | [taxi_axi_adapter_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_wr.sv) | 906 | AXI4 ↔ AXI4 | AXI4 写位宽转换（Bypass / Upsize 合并 / Downsize 拆分） | 由 `taxi_axi_adapter` 覆盖 |
| **适配器** | [taxi_axil_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter.sv) | 70 | AXIL ↔ AXIL | AXI-Lite 数据位宽适配器顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_adapter/test_taxi_axil_adapter.py) |
| **适配器** | [taxi_axil_adapter_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter_rd.sv) | 334 | AXIL ↔ AXIL | AXI-Lite 读位宽转换（Upsize 切片 / Downsize 分段读） | 由 `taxi_axil_adapter` 覆盖 |
| **适配器** | [taxi_axil_adapter_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter_wr.sv) | 403 | AXIL ↔ AXIL | AXI-Lite 写位宽转换（Upsize 选通移位 / Downsize 分段写） | 由 `taxi_axil_adapter` 覆盖 |
| **适配器** | [taxi_axi_axil_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_axil_adapter.sv) | 82 | AXI4 → AXIL | AXI4 转 AXI-Lite 协议+位宽适配器顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_axil_adapter/test_taxi_axi_axil_adapter.py) |
| **适配器** | [taxi_axi_axil_adapter_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_axil_adapter_rd.sv) | 666 | AXI4 → AXIL | AXI4 读突发拆解/合并为单拍 AXI-Lite 读 | 由 `taxi_axi_axil_adapter` 覆盖 |
| **适配器** | [taxi_axi_axil_adapter_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_axil_adapter_wr.sv) | 776 | AXI4 → AXIL | AXI4 写突发拆解/合并为单拍 AXI-Lite 写与 `bresp` 汇聚 | 由 `taxi_axi_axil_adapter` 覆盖 |
| **适配器** | [taxi_axil_axi_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter.sv) | 70 | AXIL → AXI4 | AXI-Lite 转 AXI4 协议+位宽适配器顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_axi_adapter/test_taxi_axil_axi_adapter.py) |
| **适配器** | [taxi_axil_axi_adapter_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter_rd.sv) | 359 | AXIL → AXI4 | AXI-Lite 读转单拍 AXI4 读（`arlen=0`, `arcache=4'b0011`） | 由 `taxi_axil_axi_adapter` 覆盖 |
| **适配器** | [taxi_axil_axi_adapter_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter_wr.sv) | 431 | AXIL → AXI4 | AXI-Lite 写转单拍 AXI4 写（`awlen=0`, `wlast=1`） | 由 `taxi_axil_axi_adapter` 覆盖 |
| **适配器** | [taxi_axil_apb_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_apb_adapter.sv) | 747 | AXIL → APB4 | AXI-Lite 转 APB4/APB5-user 桥（读写轮询 + 三位宽分支） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_apb_adapter/test_taxi_axil_apb_adapter.py) |
| **Interconnect** | [taxi_axi_interconnect.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect.sv) | 115 | AXI4 | 面积优先 N×M 共享总线互连顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_interconnect/test_taxi_axi_interconnect.py) |
| **Interconnect** | [taxi_axi_interconnect_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_rd.sv) | 633 | AXI4 | 单在途事务读总线互连（含 `DECERR` 丢弃与 R Skid Buffer） | 由 `taxi_axi_interconnect` 覆盖 |
| **Interconnect** | [taxi_axi_interconnect_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_wr.sv) | 669 | AXI4 | 单在途事务写总线互连（含 `DECERR` 丢弃与 W Skid Buffer） | 由 `taxi_axi_interconnect` 覆盖 |
| **Interconnect** | [taxi_axi_interconnect_1s.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_1s.sv) | 103 | AXI4 | `S_COUNT=1` 标量接口包装器（1-to-M 扇出） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_interconnect_1s/test_taxi_axi_interconnect_1s.py) |
| **Interconnect** | [taxi_axi_interconnect_1s_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_1s_rd.sv) | 105 | AXI4 | 标量读口转 1 元素数组包装器（内嵌 `taxi_axi_tie_rd`） | 由 `_1s` 覆盖 |
| **Interconnect** | [taxi_axi_interconnect_1s_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_1s_wr.sv) | 105 | AXI4 | 标量写口转 1 元素数组包装器（内嵌 `taxi_axi_tie_wr`） | 由 `_1s` 覆盖 |
| **Interconnect** | [taxi_axil_interconnect.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_interconnect.sv) | 117 | AXI4-Lite | 面积优先 N×M AXI-Lite 共享总线互连顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_interconnect/test_taxi_axil_interconnect.py) |
| **Interconnect** | [taxi_axil_interconnect_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_interconnect_rd.sv) | 440 | AXI4-Lite | AXI-Lite 单在途事务读总线互连 | 由 `taxi_axil_interconnect` 覆盖 |
| **Interconnect** | [taxi_axil_interconnect_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_interconnect_wr.sv) | 505 | AXI4-Lite | AXI-Lite 单在途事务写总线互连 | 由 `taxi_axil_interconnect` 覆盖 |
| **Interconnect** | [taxi_axil_interconnect_1s.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_interconnect_1s.sv) | 107 | AXI4-Lite | `S_COUNT=1` AXI-Lite 标量接口包装器 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_interconnect_1s/test_taxi_axil_interconnect_1s.py) |
| **Interconnect** | [taxi_axil_interconnect_1s_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_interconnect_1s_rd.sv) | 106 | AXI4-Lite | AXI-Lite 标量读口包装器 | 由 `_1s` 覆盖 |
| **Interconnect** | [taxi_axil_interconnect_1s_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_interconnect_1s_wr.sv) | 106 | AXI4-Lite | AXI-Lite 标量写口包装器 | 由 `_1s` 覆盖 |
| **Crossbar** | [taxi_axi_crossbar.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar.sv) | 165 | AXI4 | 高性能全并行 N×M Crossbar 顶层（包装 `_wr` + `_rd`） | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_crossbar/test_taxi_axi_crossbar.py) |
| **Crossbar** | [taxi_axi_crossbar_addr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_addr.sv) | 400 | AXI4 | 地址译码 + 权限检查 + CAM 式 AXI ID Thread 并发准入控制 | 由 `taxi_axi_crossbar` 覆盖 |
| **Crossbar** | [taxi_axi_crossbar_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_rd.sv) | 521 | AXI4 | N×M 非阻塞读矩阵（ID 高位路由、`M_ISSUE` 限流、DECERR 合成） | 由 `taxi_axi_crossbar` 覆盖 |
| **Crossbar** | [taxi_axi_crossbar_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_wr.sv) | 607 | AXI4 | N×M 非阻塞写矩阵（W 通道 1-slot 锁步、ID 前缀与 B 解复用） | 由 `taxi_axi_crossbar` 覆盖 |
| **Crossbar** | [taxi_axi_crossbar_1s.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_1s.sv) | 152 | AXI4 | `S_COUNT=1` 标量从口 Crossbar 包装器 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_crossbar_1s/test_taxi_axi_crossbar_1s.py) |
| **Crossbar** | [taxi_axi_crossbar_1s_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_1s_rd.sv) | 130 | AXI4 | 标量读口转 1 元素数组 Crossbar 包装器 | 由 `_1s` 覆盖 |
| **Crossbar** | [taxi_axi_crossbar_1s_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_1s_wr.sv) | 137 | AXI4 | 标量写口转 1 元素数组 Crossbar 包装器 | 由 `_1s` 覆盖 |
| **Crossbar** | [taxi_axil_crossbar.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar.sv) | 160 | AXI4-Lite | 高性能 N×M AXI-Lite Crossbar 顶层 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_crossbar/test_taxi_axil_crossbar.py) |
| **Crossbar** | [taxi_axil_crossbar_addr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_addr.sv) | 302 | AXI4-Lite | AXI-Lite 地址译码与有序指令派发 | 由 `taxi_axil_crossbar` 覆盖 |
| **Crossbar** | [taxi_axil_crossbar_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_rd.sv) | 444 | AXI4-Lite | N×M AXI-Lite 读矩阵（双分布式 RAM FIFO 保证无 ID 严格保序） | 由 `taxi_axil_crossbar` 覆盖 |
| **Crossbar** | [taxi_axil_crossbar_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_wr.sv) | 546 | AXI4-Lite | N×M AXI-Lite 写矩阵（W 锁步 + 双分布式 RAM FIFO 保序） | 由 `taxi_axil_crossbar` 覆盖 |
| **Crossbar** | [taxi_axil_crossbar_1s.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_1s.sv) | 148 | AXI4-Lite | `S_COUNT=1` AXI-Lite 标量 Crossbar 包装器 | [有](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_crossbar_1s/test_taxi_axil_crossbar_1s.py) |
| **Crossbar** | [taxi_axil_crossbar_1s_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_1s_rd.sv) | 124 | AXI4-Lite | AXI-Lite 标量读口 Crossbar 包装器 | 由 `_1s` 覆盖 |
| **Crossbar** | [taxi_axil_crossbar_1s_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_1s_wr.sv) | 131 | AXI4-Lite | AXI-Lite 标量写口 Crossbar 包装器 | 由 `_1s` 覆盖 |

> [!NOTE]
> **跨目录共享依赖（不在 `src/axi/rtl` 内但被 `.f` 文件直接引用）**：
> 1. [taxi_arbiter.sv](file:///home/chenye/learning/taxi/src/prim/rtl/taxi_arbiter.sv) 与 [taxi_penc.sv](file:///home/chenye/learning/taxi/src/prim/rtl/taxi_penc.sv)：位于 `src/prim/rtl/`，为所有 Interconnect 与 Crossbar 提供带 `ARB_BLOCK_ACK` 的轮询/优先级仲裁器与树形优先编码器。
> 2. [taxi_apb_if.sv](file:///home/chenye/learning/taxi/src/apb/rtl/taxi_apb_if.sv)：位于 `src/apb/rtl/`，为 `taxi_axil_apb_adapter` 提供 APB4 + APB5-user 主机接口。

---

### 系统级 AXI 组件生态全景图

```mermaid
flowchart TB
    subgraph MST["主设备群 (Masters: CPU / DMA / PCIe)"]
        M0["AXI4 Master 0 (宽/高并发)"]
        M1["AXI4-Lite Master 1 (控制面)"]
    end

    subgraph COND["时序隔离与适配层 (Conditioning & Adaptation)"]
        REG["taxi_axi_register / taxi_axil_register\n(0=Bypass / 1=Simple / 2=Skid)"]
        FIFO["taxi_axi_fifo (_rd / _wr)\n(Cut-through 或 Store-and-Forward)"]
        ADP["位宽与协议适配器\ntaxi_axi_adapter / axi_axil / axil_axi"]
    end

    subgraph FAB["片上互连矩阵 (Fabric)"]
        XBAR["taxi_axi_crossbar / taxi_axil_crossbar\n(全并行非阻塞, ID 前缀, CAM Thread 表)"]
        IC["taxi_axi_interconnect / taxi_axil_interconnect\n(单事务共享总线, 面积极简)"]
    end

    subgraph SLV["从设备群 (Slaves: 片上存储与外设)"]
        RAM["taxi_axi_ram / taxi_axil_ram\n(SDP BRAM 单端口)"]
        DPRAM["taxi_axi_dp_ram / taxi_axil_dp_ram\n(TDP BRAM 双时钟异步)"]
        APB_B["taxi_axil_apb_adapter"]
        APB_P["APB4 外设 (UART / SPI / CSR)"]
    end

    M0 --> REG --> FIFO --> ADP --> XBAR
    M1 --> IC
    XBAR --> RAM
    XBAR --> DPRAM
    XBAR --> APB_B --> APB_P
    IC --> RAM
```

---

## 第一章：AXI4 / AXI4-Lite / APB4 零基础全景速成（写给 RTL 工程师）

### 1.1 为什么需要 AXI？五通道完全解耦与全双工并发

早期的片上总线（如 AHB）采用**单套共享的地址/数据总线**，读写只能轮流占线，且从机慢速响应会阻塞整个总线。ARM 在 AMBA 4 中推广的 **AXI4（Advanced eXtensible Interface 4）** 将事务彻底拆分为 **5 条完全独立、自带握手的单向通道**，从而实现三大突破：
1. **读写完全分离、全双工并发**：读地址（`AR`）和读数据（`R`）独立于写地址（`AW`）、写数据（`W`）和写响应（`B`），主机可在同一拍同时发读请求与写突发。
2. **地址与数据相位解耦（Outstanding）**：主机发完一个 `AR` 或 `AW` 地址后，无需等上一笔数据传完，即可连续发出下一笔地址请求，把片上互连和 DDR 延迟藏进流水线。
3. **突发传输（Burst）**：只需给出 1 次首地址，即可连续传输最多 256 拍数据，地址线带宽开销趋近于零。

```mermaid
flowchart LR
    subgraph MST["Master (发起方)"]
        M_WR["写引擎"]
        M_RD["读引擎"]
    end

    subgraph SLV["Slave (响应方)"]
        S_WR["写引擎"]
        S_RD["读引擎"]
    end

    M_WR -- "1. AW 写地址通道 (AWADDR, AWLEN, AWID...)" --> S_WR
    M_WR -- "2. W 写数据通道 (WDATA, WSTRB, WLAST)" --> S_WR
    S_WR -- "3. B 写响应通道 (BID, BRESP)" --> M_WR

    M_RD -- "1. AR 读地址通道 (ARADDR, ARLEN, ARID...)" --> S_RD
    S_RD -- "2. R 读数据通道 (RID, RDATA, RRESP, RLAST)" --> M_RD
```

> [!IMPORTANT]
> **新手视角方向约定（极易搞反！）**：
> 在总线模块命名中，**`s_axi_*`（Slave Port）是“从机口”，连接上游 Master；`m_axi_*`（Master Port）是“主机口”，连接下游 Slave**。
> 以 `taxi_axi_register` 为例：数据请求从左边的 `s_axi` 进来，经过寄存器切片后从右边的 `m_axi` 出去；而响应（`B` 和 `R`）则是从右边的 `m_axi` 进来，回到左边的 `s_axi`。

---

### 1.2 核心铁律：`VALID`/`READY` 握手与防死锁依赖法则

AXI 全部 5 条通道均采用相同的双线握手机制：**发送方驱动 `VALID` 与负载信号，接收方驱动 `READY`**。当且仅当**时钟上升沿采样到 `VALID == 1 && READY == 1`** 时，该拍数据才算成功完成一次传输（称为 1 个 **Beat**）。

#### AXI4 规范（Section A3.3.1）的三大防死锁铁律
1. **`VALID` 一旦拉高，在完成握手（`READY == 1`）之前绝对不能撤销或改变负载信号**。
2. **禁止组合依赖死锁（源端 `VALID` 绝不能组合等待宿端 `READY`！）**：
   - 发送方**不允许**写 `assign valid = ready && ...;`（先等对方给 `READY` 我才出 `VALID`）。如果接收方也在等 `VALID` 才给 `READY`，双方就会永久互相干等——既**逻辑死锁**，又会造成**纯组合环路（Combinational Loop）**（Verilator 报 `UNOPTFLAT`）。
   - 反之，接收方的 `READY` **允许**组合依赖 `VALID`（比如默认 `READY=0`，看到 `VALID=1` 再拉高 `READY=1`），但更推荐的工程做法是像 `taxi_axi_register` 的 Skid Buffer 一样，让 `READY` 寄存输出以彻底切断反向时序关键路径。
3. **跨通道时序先后依赖（确保写数据真落盘、读请求真收到）**：
   - **读通道**：Slave 必须等到 `ARVALID && ARREADY` 握手发生**之后**，才能发出对应的 `RVALID`（不允许未收到读请求就提前出 `RVALID`）。
   - **写通道**：Slave 必须等到 **写地址（`AW`）握手** 且 **最后一拍写数据（`WVALID && WREADY && WLAST`）握手** 都完成**之后**，才能拉高 `BVALID`。注意：**`W` 通道本身可以在 `AW` 之前到来（Write Data Before Address）**，也可以同拍或滞后到来！

---

### 1.3 突发传输（Burst）全解：`AxLEN` / `AxSIZE` / `AxBURST` 与 `WSTRB` 手算

在 AXI4 中，一次突发传输（Transaction）的数据量与地址走法由 4 个核心字段共同定义：

| 字段 | 位宽 | 编码与含义 | 计算公式 / 工程铁律 |
| :--- | :---: | :--- | :--- |
| **`AxADDR`** | `ADDR_W` | 突发第 0 拍的**首字节地址** | 可以是非对齐地址，但受 **4KB 边界铁律** 约束 |
| **`AxLEN`** | 8 bit | 突发包含的总拍数减 1 | $\text{Beats} = \text{AxLEN} + 1$（范围 **1 ~ 256 拍**；AXI3 仅 4 bit / 1~16 拍） |
| **`AxSIZE`** | 3 bit | 每拍最多传输的字节数（指数编码） | $\text{Bytes/Beat} = 2^{\text{AxSIZE}}$（`0`→1B, `1`→2B, `2`→4B, `3`→8B... 必须 $\le$ 总线字节宽 `DATA_W/8`） |
| **`AxBURST`** | 2 bit | 突发地址递增模式 | `2'b00`=**FIXED**（固定地址，如访问 FIFO）；`2'b01`=**INCR**（递增，最常用）；`2'b10`=**WRAP**（回绕，用于 Cache Line 填充） |

#### 三大核心概念与实战手算
1. **4KB 地址边界铁律**：
   AXI4 规定**单次突发传输绝对不允许跨越 4KB（`0x1000`）地址边界**。原因很简单：大多数 SoC 的外设地址译码最小粒度为 4KB，如果一笔突发从 `0x0FFC` 横跨到 `0x1004`，Slave 0 收前半段而地址已越界进 Slave 1 的地盘，整个互连将瞬间混乱。
2. **Narrow Transfer（窄突发）**：
   当总线物理位宽为 32-bit（4 字节，`STRB_W=4`），但 Master 发起 `AxSIZE = 3'd0`（每拍只传 1 字节）或 `3'd1`（每拍 2 字节）时，称为窄突发。每拍只使用对应地址位置的字节通道（Byte Lane），其余字节通道在写操作中必须将 `WSTRB` 置 0。
3. **Unaligned Transfer（非对齐突发）与标准地址推进规则**：
   假设 32-bit 总线（4B/拍），Master 发起一笔 `AWADDR = 0x1001`、`AWSIZE = 3'd2`（4 字节满宽）、`AWLEN = 8'd2`（共 3 拍）、`AWBURST = INCR` 的写突发：
   - **第 0 拍**：首地址 `0x1001` 未按 4 字节对齐！只在第 0 拍丢弃低 1 字节，因此地址落在 `0x1000` 字窗口内，但**有效字节选通 `WSTRB = 4'b1110`**（仅写字节 1、2、3）。
   - **第 1 拍**：按 AXI4 规则，从第 1 拍起地址**向下对齐到 `2^AxSIZE` 边界后再递增**，即 `0x1000 + 4 = 0x1004`，**`WSTRB = 4'b1111`**（满 4 字节）。
   - **第 2 拍**：地址 `0x1008`，**`WSTRB = 4'b1111`**，同时拉高 **`WLAST = 1`**。

> [!TIP]
> **字节通道对齐公式（小端序 Little-Endian）**：
> 若总线字节宽度为 $B = \text{DATA\_W}/8$，某拍地址为 $\text{addr}$，则该拍使用的起始字节通道下标为 $\text{addr} \bmod B$，而该拍最多包含的合法字节区间是 $[\text{addr}, \; \lfloor \text{addr} / 2^{\text{AxSIZE}} \rfloor \cdot 2^{\text{AxSIZE}} + 2^{\text{AxSIZE}} - 1]$。

---

### 1.4 事务 ID、Outstanding 并发与乱序/保序规则

为了允许 Master 连续发多笔未完成的突发（Outstanding），AXI4 为写地址/响应引入了 `AWID`/`BID`，为读地址/数据引入了 `ARID`/`RID`：
- **不同 ID（`ID_A != ID_B`）**：Slave 或互连可以**完全乱序（Out-of-Order）**返回响应，比如高速片上 SRAM 的读结果先于慢速 DDR 返回。
- **相同 ID（`ID_A == ID_A`）**：**必须严格保序（In-Order）**！同一 ID 的所有请求，响应返回的顺序必须与地址发出的顺序完全一致。
- **写通道禁止交织（No Write Interleaving in AXI4）**：AXI3 曾有过 `WID` 信号允许不同写突发的 `WDATA` 交错发送，但极易引起互连死锁与缓冲膨胀；**AXI4 彻底取消了 `WID`**，强制要求**所有写数据拍必须严格按照 `AW` 发出的先后顺序一整笔接一整笔地传输**！这也是后面 `taxi_axi_crossbar_wr` 采用 1-slot 写数据锁步路由的根本依据。

---

### 1.5 响应码与核心控制信号（`AxCACHE` / `AxPROT` / `xUSER`）

1. **4 种响应码（`BRESP` / `RRESP`，2 bit）**：
   - `2'b00` (`OKAY`)：正常读写成功（或独占访问失败的普通成功）。
   - `2'b01` (`EXOKAY`)：独占访问（Exclusive Access，依赖 `AxLOCK=1`）成功。
   - `2'b10` (`SLVERR`)：从机内部错误（如越界写只读寄存器、奇偶校验错、APB `pslverr=1`）。
   - `2'b11` (`DECERR`)：译码错误（互连/Crossbar 找不到对应地址的 Slave，或安全检查不通过，由互连代为合成该错误响应）。
2. **`AxCACHE[3:0]`（特别是 `AxCACHE[1]` Modifiable 位）**：
   - **`AxCACHE[1] == 1`（Modifiable）**：允许中间桥梁（如 `taxi_axi_adapter`）把多个窄突发**合并（Merge）**成更少的宽突发，或把大突发**拆分（Split）**。
   - **`AxCACHE[1] == 0`（Non-modifiable）**：绝对禁止合并或改变拍数（例如访问有副作用的硬件 FIFO/外设状态寄存器，读一次弹一个数，绝对不能多读或合并！）。在本库的 `taxi_axi_adapter` 和 `taxi_axi_axil_adapter` Upsize 分支中，你可以看到明确判断了 `CONVERT_BURST && a*cache[1]`。
3. **`AxPROT[2:0]`（特别是 `AxPROT[1]` 安全位）**：
   - `AxPROT[0]`：0=非特权，1=特权访问。
   - **`AxPROT[1]`**：**`0` = Secure（安全访问），`1` = Non-Secure（非安全访问）**（注意极性是低电平有效！）。在 `taxi_axi_crossbar_addr` 中，若某个 Master 端口配置了 `M_SECURE[i] == 1` 且 `s_axi_aprot[1] == 1`，译码会直接拒绝命中并返回 `DECERR`。
   - `AxPROT[2]`：0=数据访问，1=指令访问。
4. **`*USER` 侧带信号**：AXI4 允许在每个通道上附带用户自定义位宽的 `awuser`/`wuser`/`buser`/`aruser`/`ruser`。本库所有模块通过 `*USER_EN` 与 `*USER_W` 参数化开关裁剪这部分逻辑。

---

### 1.6 AXI4 vs AXI4-Lite vs APB4 全维度对比表

| 维度 | **AXI4 (Full)** | **AXI4-Lite** | **APB4** |
| :--- | :--- | :--- | :--- |
| **定位与场景** | 高速主存、DMA、DDR 控制器、高性能互联 | 外设 CSR 控制寄存器配置、低带宽控制面 | 极简低功耗慢速外设（UART/I2C/GPIO/Timer） |
| **通道数量** | 5 条全双工通道（AW/W/B + AR/R） | 5 条全双工通道（仅保留核心信号） | **单组半双工共享总线**（`PWRITE` 区分读写） |
| **突发支持** | 支持（1~256 拍，`FIXED`/`INCR`/`WRAP`） | **不支持**（固定单拍，无 `AxLEN`/`AxBURST`/`xLAST`） | **不支持**（固定单拍） |
| **并发与 ID** | 支持多 ID（`AxID`/`BID`/`RID`）与乱序返回 | **无 ID**，同一通道必须严格保序 | **无 ID**，严格串行单事务 |
| **缓存/属性** | 完整 `AxSIZE`, `AxLOCK`, `AxCACHE`, `AxQOS`, `AxREGION` | 仅保留 `AxPROT`（无尺寸/突发/缓存属性） | APB4 支持 `PPROT` 和写字节选通 `PSTRB` |
| **标准传输周期** | 零等待可每拍 1 数据（100% 吞吐） | 至少 1~2 拍（取决于寄存器切片） | **固定至少 2 拍（SETUP 1 拍 + ACCESS $\ge 1$ 拍）** |

#### APB4 两拍状态机速览（`IDLE` → `SETUP` → `ACCESS`）
- **IDLE**：`PSEL = 0, PENABLE = 0`，总线空闲。
- **SETUP（固定 1 拍）**：Master 拉高 **`PSEL = 1, PENABLE = 0`**，同时给出稳定的 `PADDR`、`PWRITE`、`PWDATA`、`PSTRB`、`PPROT`。
- **ACCESS（至少 1 拍）**：下一拍 Master 拉高 **`PENABLE = 1`** 保持其他信号不变，直到采样到 Slave 的 **`PREADY == 1`** 时完成传输（此时读取 `PRDATA` 与 `PSLVERR`）。若还有连续传输则 `PSEL` 保持 `1` 并退回 `PENABLE = 0`（SETUP），否则拉低 `PSEL = 0` 回到 `IDLE`。

---

## 第二章：模块精讲一 —— 接口抽象、Tie 参数桥、寄存器切片与数据 FIFO

### 2.1 `taxi_axi_if.sv` 与 `taxi_axil_if.sv`：SystemVerilog 接口与自省设计

`taxi` 架构库的一大工程亮点是**高度利用 SystemVerilog `interface` 的参数自省能力**：模块端口列表不再需要冗长的 `DATA_W`/`ADDR_W`/`ID_W` 重复声明，只需接收 `taxi_axi_if.wr_slv s_axi_wr` 等 Modport，内部即可直接通过 `localparam DATA_W = s_axi_wr.DATA_W;` 提取参数并在编译/Elaborate 期执行 `$fatal` 合法性校验。

两份接口均提供 **6 种 Modport**：
- `wr_mst` / `rd_mst`：驱动 `AW`/`W`（或 `AR`），接收 `B`（或 `R`）——供发起请求的主机端或互连下游口使用。
- `wr_slv` / `rd_slv`：接收 `AW`/`W`（或 `AR`），驱动 `B`（或 `R`）——供响应请求的从机端或互连上游口使用。
- `wr_mon` / `rd_mon`：全部信号均为 `input`，供仿真 Monitor 或 SVA 协议断言挂载。

---

### 2.2 `taxi_axi_tie*` 与 `taxi_axil_tie*`：破除“Unused Tie-off”命名误区

> [!IMPORTANT]
> **常见误解澄清**：在许多芯片代码中 `tie` 意味着“把未使用的空闲接口绑死到 0 或返回 `DECERR`”；但在 Taxi 库中，**`taxi_axi_tie*`（61~85 行）与 `taxi_axil_tie*`（61~72 行）是纯粹的组合逻辑“接口参数适配直通桥”**（把 `s_axi` 和 `m_axi` “绑/连”在一起），内部不含任何时钟、复位或状态机！

以 [taxi_axi_tie_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_tie_rd.sv#L41-L75) 为例，其核心适配逻辑只有 4 条：
1. **地址空间向下截断**：`$fatal` 要求 `m_axi_rd.ADDR_W <= s_axi_rd.ADDR_W`（L42），通过 `m_axi_rd.ADDR_W'(s_axi_rd.araddr)` 自动丢弃高位地址（例如将 32-bit 互连总线的地址接到仅需 16-bit 地址的片上从机上）。
2. **ID 位宽向上零扩展**：`$fatal` 要求 `m_axi_rd.ID_W >= s_axi_rd.ID_W`（L51），前向做零扩展 `m_axi_rd.ID_W'(s_axi_rd.arid)`（L54），后向响应截断回原宽度 `s_axi_rd.ID_W'(m_axi_rd.rid)`（L68）。
3. **DATA_W / STRB_W 严格相等校验**：不等直接报 `$fatal`（L45–49）。
4. **`*USER` 信号取交集**：`ARUSER_EN = s_axi_rd.ARUSER_EN && m_axi_rd.ARUSER_EN`（L36），仅当两端均开启时才透传，否则驱动 `'0`（L64, L72）。（*注意源码缺口：未检查 `*USER_W` 是否相等*，见第六章）。

---

### 2.3 `taxi_axi_register*` 与 `taxi_axil_register*`：三模式寄存器切片深度拆解

在高速 FPGA/ASIC 设计中，长线布线延迟会导致互连两侧出现严重的建立时间违例（Setup Violation）。由于 `VALID` 是前向路径而 `READY` 是反向路径，普通打一拍会导致要么 `READY` 仍有组合长链、要么吞吐率腰斩。本系列模块对 **5 条独立通道（AW/W/B/AR/R）各自提供 3 种可配置模式 `*_REG_TYPE`**：

| `REG_TYPE` 值 | 模式名称 | 寄存器级数 | 峰值吞吐率 | 切断前向 `VALID/DATA` 组合链 | 切断反向 `READY` 组合链 | 典型适用场景 |
| :---: | :--- | :---: | :---: | :---: | :---: | :--- |
| **`0` (`<= 0`)** | **Bypass（旁路）** | 0 级 | 100% | 否 | 否 | 距离很近、时序极宽裕的通道 |
| **`1` (`== 1`)** | **Simple Buffer（单缓冲）** | 1 级（`output`） | **50%（每 2 拍 1 笔）** | **是** | **是** | **地址/控制/响应通道（AW/AR/B）**及 AXI-Lite 全通道 |
| **`2` (`> 1`)** | **Skid Buffer（双缓冲滑窗）** | 2 级（`output` + `temp`） | **100%（零气泡背靠背）** | **是** | **是** | **高带宽数据流通道（AXI4 W/R）** |

#### 工程默认参数背后的面积/带宽权衡
- 在 [taxi_axi_register.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register.sv#L21-L34) 中：默认 `AW_REG_TYPE = 1`, `B_REG_TYPE = 1`, `AR_REG_TYPE = 1`，而 **`W_REG_TYPE = 2`, `R_REG_TYPE = 2`**。因为对于多拍突发（如 16~256 拍），`AW`/`AR`/`B` 整个突发才传 1 拍，用 50% 速率的 Simple Buffer 根本不会成为瓶颈，却能省下一半宽地址/控制触发器；而 `W` 与 `R` 需要连续背靠背满载打拍，必须用 Skid Buffer！
- 在 [taxi_axil_register.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_register.sv#L21-L34) 中：因为 AXI-Lite 全是单拍事务且面向低带宽控制面，默认 **5 个通道全部为 `1`**（注：该文件注释漏写了 `2 for skid buffer`，但底层 RTL 完整支持 `REG_TYPE > 1`）。

#### Skid Buffer 核心方程与零气泡奥秘（以 [taxi_axi_register_rd.sv L113–141](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_register_rd.sv#L113-L141) 为例）
Skid Buffer 的精髓在于维护两套寄存器——主输出级 `m_axi_*_reg`（及 `m_axi_*valid_reg`）和防撞暂存级 `temp_m_axi_*_reg`（及 `temp_m_axi_*valid_reg`），以及一个**提前一拍计算好的寄存版 `s_axi_arready_reg`**：
```systemverilog
wire s_axi_arready_early = m_axi_rd.arready || (!temp_m_axi_arvalid_reg && (!m_axi_arvalid_reg || !s_axi_rd.arvalid));
```
这条看似简短的逻辑完美覆盖了所有情况：
1. **直通状态（`s_ready_reg == 1`）**：
   - 若下游接受（`m_ready == 1`）或当前主级空（`!m_valid_reg`）：新数据直接锁入主输出级（`store_*_input_to_output = 1`），`s_ready_early` 下拍依然保持 `1`，实现零气泡全速流水。
   - **刹停滑行（Skid）瞬间**：如果下游突然拉低 `m_ready == 0` 且主输出级已经占满（`m_valid_reg == 1`），由于上一拍我们给了上游 `s_ready_reg == 1`，上游在当前拍已经把新数据送出来了！此时本拍必须把它紧急接进备用槽（`store_*_input_to_temp = 1`，`temp_valid_next = s_valid`）；同时，因为 `m_ready==0`、`m_valid_reg==1`、`s_valid==1`，`s_ready_early` 立即变 `0`，在**下一拍**通知上游停发！
2. **排空恢复（`s_ready_reg == 0`）**：
   - 只要上游停住，`temp` 槽稳稳护住那拍滑行数据，直到下游重新拉高 `m_ready == 1`，主输出级数据被下游取走，`temp` 槽无缝补位进主输出级（`store_*_temp_to_output = 1`），同时 `s_ready_early` 立刻变回 `1`，吞吐毫无损失！

---

### 2.4 `taxi_axi_fifo*`（`_rd` / `_wr`）：环形 BRAM 缓冲与 `FIFO_DELAY`

[taxi_axi_fifo.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo.sv)（包装 `_wr` 与 `_rd`）是专门针对 **AXI4 数据通道（W 与 R）** 设计的同步环形 FIFO，内部并未调用通用 `taxi_fifo`，而是直接内嵌了带 `(* ramstyle = "no_rw_check" *)` 属性的块 RAM 数组（深度向上对齐到 $2^{\lceil \log_2(\text{FIFO\_DEPTH}) \rceil}$）以及两级 FWFT（First-Word Fall-Through）输出流水寄存器（`mem_read_data_reg` → `s_axi_r_reg`/`m_axi_w_reg`），总容积为 `2**FIFO_AW + 2` 拍。

最核心的设计差异体现在 **`FIFO_DELAY`（默认为 `0`）**：
- **读方向 [taxi_axi_fifo_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_rd.sv#L98-L254)**：
  - `READ_FIFO_DELAY = 0`：`AR` 通道纯组合旁路，`R` 通道经过 FIFO（Cut-through 模式）。
  - `READ_FIFO_DELAY = 1`：增加 `count_reg` 计数器实时跟踪“**所有已发出 `AR` 尚未被下游取走的预测总拍数**”（每次放行 `AR` 加 `arlen + 1`，下游每次握手 `R` 减 1）。只有当 **`count_reg == 0 || (count_reg + arlen + 1 <= 2**FIFO_AW)`** 时才放行下一笔 `AR`（`count_reg == 0` 保证即使突发大于 FIFO 深度也不会死锁），彻底防止上游多发读请求把下游反压下的读 FIFO 撑爆导致总线阻塞。
- **写方向 [taxi_axi_fifo_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_wr.sv#L99-L280)**：
  - `WRITE_FIFO_DELAY = 0`：`AW` 与 `B` 通道纯组合旁路，`W` 数据流式穿过 FIFO。
  - `WRITE_FIFO_DELAY = 1`：**Store-and-Forward（存储转发）保护模式**！三状态机（`STATE_IDLE` → `STATE_TRANSFER_IN` → `STATE_TRANSFER_OUT`）首先通过 `hold_reg = 1` 挡住 `W` 数据直到 `AW` 握手；进入 `STATE_TRANSFER_IN` 后把所有 `W` 拍先收进 FIFO 而不发出 `m_axi_awvalid`，直到收到 `wlast` 才放出 `m_axi_awvalid`（确保下游慢速内存不会因慢速主设备停顿被长期占线）。而万一突发长度超过 FIFO 深度（`FIFO_AW < 8 && count_next == 2**FIFO_AW`），状态机自动提前放行 `m_axi_awvalid` 并切入 `STATE_TRANSFER_OUT` 转为 Cut-through 防止死锁！
  - *(注：该模块存在 `STATE_TRANSFER_OUT` 接口名笔误及复位指针未清零缺陷，详见第六章)*。

---

## 第三章：模块精讲二 —— 片上 RAM 接口控制器与单/双口 SRAM

### 3.1 `taxi_axi_ram_if_rd.sv` & `taxi_axi_ram_if_wr.sv`：AXI4 突发转简易 SRAM

片上 BRAM/SRAM 只有简单的单拍 `addr` + `en` + `wr_data/strb`（以及 1 拍固定延迟的 `rd_data`），没有突发状态概念。`taxi_axi_ram_if_rd` 与 `_wr` 就是负责把 AXI4 突发拆解成逐拍 SRAM 读写脉冲的协议翻译器：
1. **地址递推与突发支持**：
   - 在 `STATE_IDLE` 锁存 `a*id`、`a*addr`、`a*len`、`a*burst`，并将 `a*size` 钳位到 `$clog2(STRB_W)`。
   - 在 `STATE_BURST` 每拍推进地址：`if (*_burst_reg != 2'b00) *_addr_next = *_addr_reg + (1 << *_size_reg);`。
   - 支持 **`FIXED (2'b00)`**（地址保持不变）与 **`INCR (2'b01)`**（按传输尺寸递增）；**注意：`WRAP (2'b10)` 未实现**，会被当作 `INCR` 处理！且 `addr_reg + (1 << size_reg)` 在非对齐突发第 1 拍之后未做低位向下对齐，虽不影响字索引 `addr >> $clog2(STRB_W)`，但对外导出的字节低位地址偏离 AXI4 规范。
2. **`PIPELINE_OUTPUT`（对应 FPGA BRAM 内嵌输出寄存器 `DO_REG`）**：
   - 同步 BRAM 读出数据在下一拍才有效。当 `PIPELINE_OUTPUT = 0` 时，直接把 BRAM 的输出寄存器接到 `s_axi_rd.rdata`（总计 1 级输出缓冲）；当 `PIPELINE_OUTPUT = 1` 时，[taxi_axi_ram_if_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_rd.sv#L219-L238) 在外部再多加一级流水线寄存器 `s_axi_r*_pipe_reg`，并将内部就绪信号设为 `s_axi_rd.rready || (PIPELINE_OUTPUT && !s_axi_rvalid_pipe_reg)`，完美匹配 Xilinx/Intel BRAM 开启 `DO_REG=1` 改善时序的同时维持 **100% 满带宽无气泡读出**！

---

### 3.2 `taxi_axi_ram_if_rdwr.sv`：单物理口读写仲裁器（`INTERLEAVE`）

在真双口 BRAM（TDP BRAM）中，每个物理端口 A 或 B 只有**一套地址线**，同一拍只能做读**或者**写。因此 [taxi_axi_ram_if_rdwr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram_if_rdwr.sv#L175-L232) 在一个 `taxi_axi_ram_if_wr` 和一个 `taxi_axi_ram_if_rd` 之间做二选一仲裁：
- **`INTERLEAVE = 1'b1`（逐拍交织模式）**：每拍严格轮询（`last_read_reg` 记录上一拍是读还是写），读突发与写突发的单拍数据逐拍交替访问物理 RAM，响应延迟低。
- **`INTERLEAVE = 1'b0`（突发锁步模式，默认）**：利用 `transaction_reg` 锁住方向，一旦某个读（或写）突发开始，另一方向必须等待直到当前突发的最后一拍（`ram_*_cmd_last == 1`）完成后，才按轮询切换给另一方向，避免频繁读写切换带来的物理总线/DRAM 气泡开销。

---

### 3.3 四大片上 RAM 模块对比（SDP vs TDP BRAM）

| 模块名 | 接口类型 | 物理端口与 BRAM 映射 | 读写并发能力 | 核心参数与特性 | 源码留意点 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| [taxi_axi_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_ram.sv) | 单 AXI4 从口 | 内联独立读写 FSM → **伪双口 SDP BRAM** | **1 读 + 1 写真并行**（零仲裁冲突） | 支持读写不同 `ID_W`、`PIPELINE_OUTPUT` | 不检查 `wlast`，按 `awlen` 计数 |
| [taxi_axi_dp_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_dp_ram.sv) | 双 AXI4 从口（`a_clk`/`b_clk`） | 2 个 `ram_if_rdwr` → **真双口 TDP BRAM** | Port A/B 间真并行；同口内部 R/W 仲裁 | 每口可独立配 `PIPELINE_OUTPUT` 与 `INTERLEAVE`；支持异步跨时钟 | 组合 `wvalid`→`wready` 链；`rready` 反压会阻塞同口写 |
| [taxi_axil_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_ram.sv) | 单 AXI4-Lite 从口 | 内联读写逻辑 → **伪双口 SDP BRAM** | 1 读 + 1 写并行 | 极简 CSR/小缓存；`PIPELINE_OUTPUT` | `BVALID`/`RVALID` 与 `READY` 同拍拉高（见第六章），峰值 50% 吞吐 |
| [taxi_axil_dp_ram.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_dp_ram.sv) | 双 AXI4-Lite 从口（`a_clk`/`b_clk`） | 内联 Port A/B 轮询 → **真双口 TDP BRAM** | Port A/B 异步并行；同口 `last_read` 轮询 | 双时钟域共享控制区/信箱 | **L61 `$fatal` 复制粘贴漏检 `s_axil_rd_a`/`wr_b`（见第六章）** |

---

## 第四章：模块精讲三 —— 位宽与协议适配器（五大 Adapter 家族）

当高速 128-bit DMA 需要访问 32-bit DDR，或者 64-bit CPU AXI4 总线需要配置 32-bit APB 定时器时，就需要适配器在**数据位宽**与**协议语义**之间搭桥。本库共有 5 套适配器，**全部采用 `generate if (M_BYTE_LANES == S_BYTE_LANES) ... else if (M > S) upsize ... else downsize` 三分支架构**，且非旁路分支均为**单事务串行（同一时间仅 1 笔在途请求）**。

```mermaid
flowchart LR
    AXI_S["AXI4 Slave"] --> AXI_ADP["taxi_axi_adapter\n(位宽缩放 + 256拍拆分/合并)"] --> AXI_M["AXI4 Master"]
    AXI_S2["AXI4 Slave"] --> AXI_AXIL["taxi_axi_axil_adapter\n(突发拆解成单拍 + 位宽转换)"] --> AXIL_M1["AXI4-Lite Master"]
    AXIL_S1["AXI4-Lite Slave"] --> AXIL_ADP["taxi_axil_adapter\n(单拍位宽缩放)"] --> AXIL_M2["AXI4-Lite Master"]
    AXIL_S2["AXI4-Lite Slave"] --> AXIL_AXI["taxi_axil_axi_adapter\n(补全 awlen=0/INCR/cache 属性)"] --> AXI_M2["AXI4 Master"]
    AXIL_S3["AXI4-Lite Slave"] --> APB_ADP["taxi_axil_apb_adapter\n(R/W 轮询 + SETUP/ACCESS 两拍)"] --> APB_M["APB4 Master"]
```

---

### 4.1 `taxi_axi_adapter`（`_rd` / `_wr`）：全功能 AXI4 位宽转换核心

[taxi_axi_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter.sv)（包装 `_rd` 815 行 + `_wr` 906 行）是全库最复杂的位宽转换器，注意**本库已移除了旧 `verilog-axi` 中的 `FORWARD_ID` 参数**：在 `upsize` 和 `downsize` 分支中，下游 `m_axi.*.a*id` 一律固定驱动 `'0`，上游 `s_axi.*.a*id` 暂存在 `id_reg` 并在回包时原样贴回 `rid`/`bid`。

#### 1. Upsize（升宽：`M_BYTE_LANES > S_BYTE_LANES`，例如 32-bit → 128-bit）
- **合并条件**：必须同时满足 **`CONVERT_BURST == 1` && `s_axi.*.a*cache[1] == 1`（Modifiable） && (`CONVERT_NARROW_BURST == 1` || `a*size == S_BURST_SIZE`)**。
  - **满足合并条件**：将多个连续窄拍打包成少量的宽拍（`m_axi.a*size = M_BURST_SIZE`）：
    - 写合并（`STATE_DATA_2`）：若 `CONVERT_NARROW_BURST=1`，则按字节 `wstrb[i]` 精细拼装宽字；否则按整个 `SEG_DATA_W` 段写入暂存寄存器 `data_next`/`strb_next`，直到跨越宽字边界或遇到 `wlast` 时打出 1 拍宽写。
    - 读拆包（`STATE_DATA_READ` → `STATE_DATA_SPLIT`）：先向宽从机读回 1 拍宽数据锁入 `data_reg`/`resp_reg`，再逐段切出多个窄 `rdata` 发给上游（注意：此分支在 `CONVERT_NARROW_BURST=0` 时的 `len` 计算存在 8-bit 溢出 Bug，见第六章）。
  - **不满足合并条件**（如设备寄存器 `cache[1]=0` 或未开 `CONVERT_NARROW_BURST` 的窄突发）：进入 `STATE_DATA` 1:1 透传拍数，写侧把 `wdata` 复制填满所有通道并移位 `wstrb`，读侧直接切片选出对应段。

#### 2. Downsize（降宽：`M_BYTE_LANES < S_BYTE_LANES`，例如 128-bit → 32-bit）
当上游宽主设备发来 1 笔 `arlen = 200`（201 拍 × 16 字节 = 3216 字节）的突发时，下游 32-bit 总线需要 **804 拍**才能读完——这远远超过了 AXI4 单次突发最大 **256 拍**的上限！因此，Downsize 引擎必须完成**两件事**：**单拍拆多段** + **超 256 拍自动切分成多笔子突发（Sub-Burst）**。

以 [taxi_axi_adapter_rd.sv L594–605](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_rd.sv#L594-L605) 为例，第一笔子突发长度的计算公式堪称精妙：
```systemverilog
if (s_axi_rd.arlen >> (8 + M_BURST_SIZE - s_axi_rd.arsize) != 0) begin
    master_burst_next = 8'(8'd255 << 3'(s_axi_rd.arsize - M_BURST_SIZE))
                      | 8'((8'(~s_axi_rd.araddr) & 8'(8'hff >> (8 - s_axi_rd.arsize))) >> M_BURST_SIZE);
end else begin
    master_burst_next = 8'(s_axi_rd.arlen << 3'(s_axi_rd.arsize - M_BURST_SIZE))
                      | 8'((8'(~s_axi_rd.araddr) & 8'(8'hff >> (8 - s_axi_rd.arsize))) >> M_BURST_SIZE);
end
```
**手算推导这个公式的巧妙之处**：
假设 128-bit（`size = 4`, 16B）降宽到 32-bit（`M_BURST_SIZE = 2`, 4B），每 1 拍宽数据对应 $2^{4-2} = 4$ 拍窄数据。若总长超过 $256 / 4 = 64$ 拍宽数据（即 `arlen >> (8 + 2 - 4) = arlen >> 6 != 0`），**如果第 1 笔非对齐从 `addr = 0x1004` 开始，绝不能傻傻发满 `master_burst = 255`（256 拍）**——因为第 0 个宽字只剩 3 个窄拍（`0x1004, 0x1008, 0x100C`），如果发 256 拍就会变成 $3 + 63 \times 4 + 1 = 256$ 拍，把第 64 个宽字切碎在两笔突发里！
公式中：
- `8'd255 << (4-2) = 8'b1111_1100`（代表 63 组完整宽字减 1 的整对齐基数 = 252）；
- `(8'(~0x04) & 8'h0f) >> 2 = 8'b1011 >> 2 = 2`（代表首宽字还剩 2+1=3 拍）；
- 按位或得到 **`8'd254`（共 255 拍 = 3 + 63 × 4）**——既最大化接近 256 拍上限，又**严格保证每笔拆分突发结束在完整的上游宽拍边界上**！后续子突发从对齐边界出发即可安全发满 `8'd255`（256 拍）。
- 在写侧 `STATE_RESP` 中，多笔子突发返回多个 `B` 响应，通过 `if (first_transfer_reg || m_axi.bresp != 0) s_axi_bresp_next = m_axi.bresp;` 汇聚（只要任意一笔子突发出错，最终向上游返回的 `bresp` 就保留非零错误码）。

---

### 4.2 ~ 4.4 AXI4-Lite 与 AXI4 互转适配器家族

1. **[taxi_axil_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter.sv)（AXIL ↔ AXIL）**：
   - 无突发概念，逻辑极简洁。Upsize 时写直接按 `awaddr` 低位偏移移位 `wstrb` 并组合透传 `B` 通道；Downsize 时通过 `current_seg_reg` 从起始段号循环发往 `SEG_COUNT - 1`，读侧逐段拼回 `s_axil_rdata_reg`，写侧每写一段在 `STATE_RESP` 等一拍 `B` 并汇聚非零 `bresp`。
2. **[taxi_axi_axil_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_axil_adapter.sv)（AXI4 → AXIL）**：
   - 将可能长达 256 拍、任意位宽的 AXI4 突发拆解/合并为**严格串行、逐笔等响应的单拍 AXI-Lite 事务**。
   - **重要差异**：Downsize 读侧使用 **16-bit `master_burst_reg`**（L501），因此不再受 256 拍拆分限制，可一口气将 256 拍×128-bit 突发拆成 1024 笔甚至 32768 笔单拍 AXI-Lite 读并在末端统一产生 1 次 `rlast = 1`。
3. **[taxi_axil_axi_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter.sv)（AXIL → AXI4）**：
   - 负责把缺省信息的 AXI-Lite 单拍事务“升格”为合法的 AXI4 突发属性，所有分支均静态填充：
     - `a*id = '0`、`a*len = '0`（1 拍）、`a*size = 3'(AXI_BURST_SIZE)`（注意：Upsize 读会发满宽 `arsize`，访问有读副作用的宽寄存器外设时需留心）、`a*burst = 2'b01`（INCR）、`a*lock = 1'b0`、`a*cache = 4'b0011`（Normal Non-cacheable Bufferable）、`wlast = 1'b1`。
   - **即使在 Downsize 分支**（如 64-bit AXI-Lite 转 32-bit AXI4），它也是发出 `SEG_COUNT` 笔独立的单拍（`len=0`）AXI4 事务，而不是合成一笔 `len=1` 的 2 拍突发。

---

### 4.5 `taxi_axil_apb_adapter.sv`：AXI4-Lite → APB4/APB5-user 桥

[taxi_axil_apb_adapter.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_apb_adapter.sv)（747 行）将全双工五通道的 AXI4-Lite 桥接到半双工共享总线的 `taxi_apb_if`（包含 APB3 `pready`/`pslverr`、APB4 `pprot`/`pstrb` 以及 APB5 `pauser`/`pwuser`/`pruser`/`pbuser`）：
- **读写仲裁（`last_read_reg` 公平轮询）**：由于 APB 同一时刻只能读或写，模块在 `STATE_IDLE` 同时检查 `write_eligible`（要求 **`awvalid && wvalid` 同时有效**才算写就绪）和 `read_eligible`，用 `if (write_eligible && (!read_eligible || last_read_reg))` 实现读写严格交替公平调度。
- **标准 SETUP → ACCESS 两拍时序**：
  1. `STATE_IDLE` 接收请求后，锁存 `paddr`/`pprot`/`pwrite`/`pwdata`/`pstrb`，拉高 **`m_apb_psel_next = 1`**（`penable` 为 `0`），并同时拉高 `s_axil` 侧的 `awready`/`wready`（或 `arready`）跳入 `STATE_DATA`。
  2. 在 `STATE_DATA` 首拍即为 APB **SETUP 相**，当拍驱动 `m_apb_penable_next = 1`。
  3. 下一拍起进入 APB **ACCESS 相**（`psel=1, penable=1`），等待 `m_apb.pready == 1` 后采样 `prdata`/`pslverr`（映射 `pslverr ? 2'b10 [SLVERR] : 2'b00 [OKAY]`），拉高 `bvalid`/`rvalid` 返回 `STATE_IDLE`。
  4. **Downsize 背靠背连续传输**：当宽 AXI-Lite 拆成多段窄 APB 传输时，中间段完成后**保持 `m_apb_psel_next = 1` 且拉低 `m_apb_penable_next = 0`**，直接无缝进入下一段的 SETUP 相，节省 1 个 IDLE 空拍。
- *(注：该模块存在多处跨通道与 `pslverr` 源码 Bug，详见第六章)*。

---

## 第五章：模块精讲四 —— 片上互连织网（Interconnect vs Crossbar）

### 5.1 架构选型对比与 `*_1s` 单从口包装器解析

在 Taxi 库中，“多对多”矩阵被明确划分为两套截然不同的架构家族——选型时必须先分清 **Interconnect** 与 **Crossbar** 的本质区别：

| 对比维度 | **Interconnect（`taxi_axi*_interconnect*`）** | **Crossbar（`taxi_axi*_crossbar*`）** |
| :--- | :--- | :--- |
| **核心拓扑与并发度** | **共享单事务总线（面积极简）**。整个读网络共享 1 套中心 FSM，写网络共享 1 套中心 FSM；全网同时**最多只有 1 笔读 + 1 笔写**在途。 | **全并行非阻塞矩阵（性能极高）**。每个 S 口有独立译码器+切片，每个 M 口有独立仲裁器+切片；最多支持 $\min(S, M)$ 对主从**同时并发传输**，且支持深度 Outstanding 流水。 |
| **AXI4 ID 处理** | **无需扩展 `M_ID_W`**。因全网单事务串行，内部直接锁存 1 个 `axi_id_reg` 并在回包时原样返回（甚至忽略下游 `m_axi.rid/bid`）。 | **强制扩展 `M_ID_W >= S_ID_W + $clog2(S_COUNT)`**。每个 M 口把获批的 S 口索引 `a_grant_index` 拼接到 `arid`/`awid` 高位发往下游，回包时按高位剥离路由回原 S 口。 |
| **保序与并发管理** | 天然全局严格串行保序。 | **AXI4**：每 S 口配 CAM 式 ID Thread 表（`S_THREADS`/`S_ACCEPT`）+ 每 M 口 `M_ISSUE` 限流。<br>**AXI-Lite**：无 ID，每 S 口/M 口各配一只分布式 RAM FIFO 保证严格按序返回。 |
| **时序寄存器切片** | 仅内部 R/W 数据路径有固定 Skid Buffer，端口不可配置。 | 支持全部 S 侧与 M 侧 5 通道独立配置 `*_REG_TYPE`（注：M 侧参数传递存在 Wrapper 漏传 Bug，见第六章）。 |
| **`AxREGION` 输出** | 声明了 `axi_region_reg` 但未驱动输出。 | `taxi_axi_crossbar_addr` 计算 4-bit 命中区域号 `m_axi_aregion` 并驱动输出。 |

```mermaid
flowchart LR
    subgraph IC["Interconnect: 共享单事务总线 (低面积)"]
        direction LR
        IS0["S[0]"] --> ARB_IC["全局 1 个仲裁器\n+ 单中心 FSM"]
        IS1["S[1]"] --> ARB_IC
        ARB_IC --> IM0["M[0]"]
        ARB_IC --> IM1["M[1]"]
    end

    subgraph XB["Crossbar: 全并行矩阵 (高吞吐)"]
        direction LR
        XS0["S[0] + Addr/Thread CAM"] --> XM0["M[0] 独立仲裁器"]
        XS0 --> XM1["M[1] 独立仲裁器"]
        XS1["S[1] + Addr/Thread CAM"] --> XM0
        XS1 --> XM1
    end
```

#### 为什么存在 `*_1s`（`taxi_axi_crossbar_1s` 等）文件？
**`_1s` 并非“Single Slave（单下游）”，而是“Single Slave-Interface（1 个上行输入口，即 `S_COUNT = 1`，1-to-M 扇出）”的标量端口包装器！**
在 SystemVerilog 中，单端口标量接口（`taxi_axi_if.rd_slv s_axi_rd`）**无法**直接连接到 1 元素接口数组端口（`taxi_axi_if.rd_slv s_axi_rd[1]`）。因此所有 `*_1s_rd/wr` 模块都在内部声明了一个 1 元素数组 `s_axi_*_int[1]()`，用 `taxi_axi_tie_rd/wr` 把外部标量端口桥接到 `[0]` 号槽位，再以 `.S_COUNT(1)` 例化标准多口矩阵（此时底层会自动把多口 `taxi_arbiter` 退化为 1 个极简触发器，且 Crossbar 跳过 ID 高位拼接）。

---

### 5.2 统一地址译码、自动排布与安全连接控制

所有 Interconnect 与 Crossbar 共享一套参数化地址译码体系（`M_REGIONS` 1~16、`M_BASE_ADDR`、`M_ADDR_W`、`M_CONNECT`、`M_SECURE`）：
1. **自动地址排布 `calcBaseAddrs(0)`**：当 `M_BASE_ADDR == '0` 时，模块在编译/Elaborate 期自动按 `M_ADDR_W` 中声明的各区域位宽（如 24-bit = 16MB），从 `0` 开始依次对齐并紧邻排布所有不重叠区间，同时在 `initial` 块中校验地址对齐、区间非重叠及最小位宽（AXI4 Crossbar 要求 $\ge 12$ bit 即 4KB，Interconnect/AXIL 要求 $\ge \log_2(\text{STRB\_W})$），出错立即 `$finish`。
2. **命中条件表达式**：
   ```systemverilog
   M_ADDR_W_INT[i*M_REGIONS+j] != 0
   && (!M_SECURE_INT[i] || !aprot[1])       // 若 M_SECURE[i]=1，则拒绝 Non-Secure(aprot[1]=1) 访问
   && M_CONNECT_INT[i][s]                   // 稀疏拓扑连接矩阵：屏蔽掉无物理连线的 (s, i) 路径
   && (addr >> M_ADDR_W_INT[i*M_REGIONS+j]) == (M_BASE_ADDR_INT[i*M_REGIONS+j] >> M_ADDR_W_INT[i*M_REGIONS+j])
   ```
   若没有任何 `(i, j)` 命中，则判定为**译码错误（Decode Error）**，绝不发往下游，而是直接合成 **`DECERR (2'b11)`** 返回给发起方。

---

### 5.3 `taxi_axi_interconnect` & `taxi_axil_interconnect`：单事务共享总线状态机

- **AXI4 读互连 [taxi_axi_interconnect_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_rd.sv)**（5 状态：`IDLE` → `DECODE` → `READ` | `READ_DROP` → `WAIT_IDLE`）：
  - `STATE_IDLE`：通过 `taxi_arbiter`（`ARB_ROUND_ROBIN=1, ARB_BLOCK_ACK=1`）轮询选中一个 `arvalid=1` 的 S 口，锁存所有 AR 字段。
  - `STATE_DECODE`：查表译码。命中则进 `STATE_READ`，通过 `m_axi_arvalid_next[m_select_next]` 发出下游请求，并将返回的多拍 R 数据经一个 **2-entry Skid Buffer** 送回原 S 口直到 `rlast`；未命中则进 `STATE_READ_DROP`，依据锁存的 `axi_len_reg` 自行生成 `axi_len_reg + 1` 拍假数据（`rdata='0, rresp=2'b11 [DECERR], rlast=(cnt==0)`）填满上游突发规约，避免主设备死等读数据卡死。
- **AXI4 写互连 [taxi_axi_interconnect_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_wr.sv)**（6 状态：`IDLE` → `DECODE` → `WRITE` → `WRITE_RESP` | `WRITE_DROP` → `WAIT_IDLE`）：
  - 命中时在 `STATE_WRITE` 经 2-entry W Skid Buffer 将整笔突发送到 `m_select_reg`，遇到 `wlast` 后进 `STATE_WRITE_RESP` 等回 `B` 响应；未命中时进 `STATE_WRITE_DROP` **拉高 `s_axi_wready=1` 把该笔写突发的全部 `W` 拍吞掉直到 `wlast`**，然后返回 `bresp = 2'b11`。
- **AXI-Lite 互连**：去掉了 ID、`len` 与 Skid Buffer（单拍直接寄存），并在 `WAIT_IDLE` 严格等待 `s_axil_rvalid_reg && s_axil_rready`（或 `bvalid && bready`）后才释放仲裁器 `ack`。

---

### 5.4 `taxi_axi_crossbar_addr.sv`：全库最精妙的 CAM 式 ID Thread 准入表

> [!IMPORTANT]
> **Crossbar 最难且最核心的问题：为什么同 ID 访问不同 Slave 必须停等？**
> 假设 Master 0 使用 **`ARID = 3`** 先向 **Slave 0（慢速 DDR）** 发了一笔读，紧接着又用相同的 **`ARID = 3`** 向 **Slave 1（极速片上 SRAM）** 发了一笔读。如果 Crossbar 全部放行，Slave 1 的数据会抢在 Slave 0 之前返回给 Crossbar，Crossbar 为了遵守 AXI4 “同 ID 必须保序”铁律，在 S 口响应仲裁处必须卡死 Slave 1 等待 Slave 0——万一后续通路存在背压或跨区域依赖，轻则乱序违规，重则系统级死锁！

[taxi_axi_crossbar_addr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_addr.sv#L255-L368) 用极少量的触发器（默认仅 `S_THREADS = 2` 组表项，最多并发 `S_ACCEPT = 16` 笔操作）设计了一个类似 **CAM（内容寻址存储器）的硬件线程追踪表**，一举解决“不同 ID 全并发 + 同 ID 同目标流水 + 同 ID 跨目标保序防死锁”三大目标：

```systemverilog
// 每个硬件线程槽 n (0 .. S_INT_THREADS-1) 实时做并行匹配：
assign thread_active[n]     = (thread_count_reg[n] != 0);
assign thread_match[n]      = thread_active[n] && (thread_id_reg[n] == s_axi_aid);
assign thread_match_dest[n] = thread_match[n] && (thread_m_reg[n] == m_select_next)
                              && (M_REGIONS < 2 || thread_region_reg[n] == m_axi_aregion_next);
assign thread_cpl_match[n]  = thread_active[n] && (thread_id_reg[n] == s_cpl_id);
// 若未命中已有活跃 ID，则通过优先级链自动分配索引最低的空闲槽位：
assign thread_trans_start[n] = (thread_match[n] || (!thread_active[n] && thread_match == 0
    && (thread_trans_start & ({S_INT_THREADS{1'b1}} >> (S_INT_THREADS-n))) == 0)) && trans_start;
```

第 332 行的**准入判决方程**就是整个并发控制的灵魂：
```systemverilog
if (!trans_limit && (thread_match_dest != 0 || (!(&thread_active) && thread_match == 0)))
```
翻译成硬件行为即以下三种情况：
1. **命中已有线程且目标（Master + Region）完全相同**（`thread_match_dest != 0`）：同 ID 访问同一从机，下游本身会按序返回，**直接放行流水**，该线程计数器 `thread_count_reg[n]` 加 1！
2. **完全是个新 ID，且还有空闲线程槽**（`thread_match == 0 && !(&thread_active)`）：分配一个新线程槽记录 `(aid, m_select, aregion)`，**全并行放行**，不同 ID 之间可同时访问不同 Slave 并允许乱序返回！
3. **命中已有活跃 ID，但目标不同**（`thread_match != 0 && thread_match_dest == 0`），或者线程槽/总在途数（`S_ACCEPT`）已满：**在 `STATE_IDLE` 主动阻塞 `s_axi_aready = 0`**，直到先前的那个旧请求完成（`s_cpl_valid` 携带 `s_cpl_id` 将对应 `thread_count_reg[n]` 减归零）后才放行！

---

### 5.5 Crossbar 数据路径与 AXI-Lite 双 FIFO 保序

在 [taxi_axi_crossbar_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_rd.sv) 与 [taxi_axi_crossbar_wr.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_wr.sv) 中：
1. **S 侧与 M 侧流水化**：两端均可经 `taxi_axi_register_rd/wr` 切分时序。
2. **ID 高位前缀路由**：在 M 口 `n` 仲裁选出源 S 口 `a_grant_index` 后，将源索引拼入高 `CL_S_COUNT` 位发出（`m_axi.a*id = {a_grant_index, int_s_axi_a*id}`）；当下游返回 `rid`/`bid` 时，M 口直接右移 `>> S_ID_W` 还原出源 S 口编号 `r_select`/`b_select` 并做 1-to-S 独热路由，实现真正的多从机同时回包无阻塞！
3. **写数据通道 `W` 严防交织（1-Slot 锁步路由）**：
   - S 侧配 1 级写指令寄存器（`w_select_reg`, `w_select_valid_reg`, `w_drop_reg`），把 W 拍送往目标 M 口（或丢弃 `DECERR` 数据）。
   - M 侧 `n` 配 1 级锁步追踪器（`w_select_reg`, `w_select_valid_reg`, `w_select_new_reg`，[L524–565](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_wr.sv#L524-L565)）：**M 口的 `a_req[m]` 严格受 `!w_select_valid_next` 门控**——也就是说，同一 M 口在前一笔写突发的 `WLAST` 尚未传输完毕前，绝不仲裁放行下一笔 `AW`（防止两个 S 口的写数据在 M 口发生 AXI4 严禁的 Write Interleaving）；但一旦 `WLAST` 走完，即使 `B` 响应还没回来，M 口就可以立刻接收下一个写突发（最多挂起 `M_ISSUE` 笔等待 `B`）。
4. **AXI-Lite Crossbar（[taxi_axil_crossbar_rd.sv](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_rd.sv) / `_wr.sv`）**：
   - 因 AXI-Lite **没有 ID**，无法用高位 ID 追踪来源与保序。设计者在每个 S 口例化一只深度为 $2^{\lceil\log_2(\text{S\_ACCEPT})\rceil + 1}$ 的分布式 RAM FIFO 按发起顺序记录 `(m_select, decerr)`，并在每个 M 口例化一只记录 `a_grant_index` 的 FIFO，从而无需线程 CAM 和响应仲裁器即可保证绝对保序返回！

---

## 第六章：全库真实源码排雷与工程集成避坑汇总表

以下全部 **16 处真实源码问题与工程限制**均已对照对应 `.sv` 源码行号逐一核实（按风险等级分为 **P0 致命级 / P1 协议功能级 / P2 已知限制**）：

### P0 致命级（死锁 / 数据吞没 / 编译失败 / 参数静默丢失）

| 序号 | 模块与精确位置 | 真实问题现象 | 影响机制与修复建议 |
| :---: | :--- | :--- | :--- |
| **1** | [taxi_axi_crossbar_rd.sv L366–367](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_rd.sv#L366-L367)<br>[taxi_axi_crossbar_wr.sv L411–412](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_wr.sv#L411-L412) | **Crossbar 发生 `DECERR` 导致 S 口永久死锁**：`s_cpl_valid` 未屏蔽 DECERR 伪端口（`r/b_grant_index == M_COUNT_P1-1`） | `addr_inst` 在 `!match` 时不加 `trans_count_reg`；若 DECERR 完成时 `trans_count_reg == 0`，`trans_count_reg - 1` **下溢成最大值 `>= S_ACCEPT`**，永久拉高 `trans_limit=1` 锁死该 S 口！修复：`&& (r_grant_index != M_COUNT)`。 |
| **2** | [taxi_axi_crossbar_rd.sv L353](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_rd.sv#L353)<br>[taxi_axi_crossbar_wr.sv L398](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_wr.sv#L398) | **Crossbar 发生 `DECERR` 时误吞 Master 0 真实响应**：`int_axi_*ready[m][grant_index[CL_M_COUNT_INT-1:0]]` 未排除 DECERR 端口 | 对任何 2 的幂次 `M_COUNT >= 2`（含默认 `M_COUNT=4`），DECERR 端口下标 `4`（`3'b100`）截断低 2 位恰好等于 **`2'b00`（Master 0）**！导致 DECERR 回包时错误拉高 Master 0 的 `ready`，凭空吞掉 Master 0 正在等待的真实响应。 |
| **3** | [taxi_axil_crossbar_rd.sv L289](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_rd.sv#L289)<br>[taxi_axil_crossbar_wr.sv L350](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_crossbar_wr.sv#L350) | **AXIL Crossbar 发生 `DECERR` 时误吞真实 Master 响应**：`int_axil_*ready[m][select]` 缺少 `&& !*_decerr` | 当 `r_decerr`/`b_decerr == 1` 时，会向过时的 `r_select`/`b_select` 所指 M 口拉高 `ready`，吞掉该 M 口的真实数据并打乱 FIFO 同步。 |
| **4** | [taxi_axi_interconnect_wr.sv L424, L455, L515, L524](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_wr.sv#L424) | **AXI4 写互连 `B` 通道未等 `bready` 提前覆写**：`ack = (state_reg == STATE_WAIT_IDLE)` 未等待 `s_axi_bvalid_reg == 0` | 因写互连无 B Skid Buffer，若旧主设备暂时 `bready=0` 反压，状态机已跳回 `IDLE`→`DECODE` 接收新事务，直接覆盖 `axi_id_reg` 与 `axi_bresp_reg = 2'b11` 破坏旧响应！ |
| **5** | [taxi_axi_interconnect_rd.sv L63](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_interconnect_rd.sv#L63) | **非法 SV 数组接口语法**：写了 `m_axi_rd.ID_W` 漏了 `[0]`（应为 `m_axi_rd[0].ID_W`） | 部分严格商用综合/仿真器会直接在 Elaborate 阶段报错退出（Verilator 5.050 宽容放行）。 |
| **6** | **6 处未声明接口名编译报错隐患**：<br>① [taxi_axi_fifo_wr.sv L216–217](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_wr.sv#L216-L217)（`FIFO_DELAY=1` 时写了 `s_axi.*`）<br>② [taxi_axi_adapter_wr.sv L730–757](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_wr.sv#L730-L757)（Downsize 写了 `s_axi`/`m_axi`）<br>③ [taxi_axil_adapter_rd.sv L284](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter_rd.sv#L284) & [\_wr.sv L340](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter_wr.sv#L340)<br>④ [taxi_axil_axi_adapter_rd.sv L309](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter_rd.sv#L309) & [\_wr.sv L368](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter_wr.sv#L368) | **接口名写错却被 TB 向上解析（Upward Name Resolution）掩盖！** | 本应写 `s_axi_wr`/`m_axi_wr` 或 `m_axil_rd`/`m_axi_rd`，却写成了 `s_axi`/`m_axi`/`m_axil`。**惊人真相**：官方 TB 顶层恰好声明了同名 `s_axi`/`m_axi` 实例（我们在第 7 章 `pytest` 实测中亲眼见到 `taxi_axi_adapter[32-8]` 与 `taxi_axi_fifo[32-1]` 居然都能编译通过并跑通！），但一旦集成到实际 SoC 换了接口实例名，立即编译报错！ |
| **7** | 全部 **8 个 Crossbar 顶层包装器**：<br>`taxi_axi_crossbar.sv`、`taxi_axil_crossbar.sv` 及全部 `*_1s*.sv` | **暴露了 `M_*_REG_TYPE` 参数却未往下传递**：顶层均声明了 `M_AW/W/B/AR/R_REG_TYPE`，但例化 `wr_inst`/`rd_inst` 时全部漏传 | 用户在顶层修改 M 侧寄存器切片类型时会被静默忽略，永远退回子模块默认值。 |

### P1 协议与功能级（数据损坏 / 复位异常 / 响应串扰）

| 序号 | 模块与精确位置 | 真实问题现象 | 影响机制与修复建议 |
| :---: | :--- | :--- | :--- |
| **8** | [taxi_axi_fifo_rd.sv L285–294, L320–332](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_rd.sv#L285-L294)<br>[taxi_axi_fifo_wr.sv L321–330, L356–368](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_fifo_wr.sv#L321-L330) | **FIFO 复位指针失配**：`wr_addr_reg` 与 `rd_addr_reg` 未在 `if (rst)` 中复位 | 若复位期间上游 `rvalid`/`wvalid` 为高，或仅拉高 1 拍短脉冲复位，会导致 `wr_ptr_reg=0` 而 `wr_addr_reg=1`，复位后第一拍写进 `mem[1]` 而读从 `mem[0]` 取数，造成静默数据错位。 |
| **9** | [taxi_axi_adapter_rd.sv L234](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_rd.sv#L234)<br>[taxi_axi_adapter_wr.sv L259](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_adapter_wr.sv#L259) | **Upsize 8-bit `len` 溢出**：`CONVERT_NARROW_BURST=0` 时 `(arlen + seg_offset) >> CL_SEG_COUNT` 全按 8-bit 运算 | 当 `arlen = 255` 且首地址未按宽字对齐（`seg_offset >= 1`）时，8-bit 加法模 256 回绕为 `0`（截断发成 1 拍），直接导致状态机永久等待后续数据死锁！ |
| **10** | [taxi_axil_apb_adapter.sv L53, L188, L223–225, L423–429](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_apb_adapter.sv#L423-L429) | **AXI-Lite → APB 桥 4 处缺陷**：<br>① Upsize 写忽略 `pslverr`（写进 `else` 读分支了）；<br>② 读写共用单个 `s_axil_resp_reg` 互踩响应；<br>③ 读事务未把 `m_apb.pstrb` 清零（违反 APB4）；<br>④ L53 `PAUSER_EN` 误查 `s_axil_wr.ARUSER_EN` | 若下游 APB 从机返回 `pslverr=1` 或并发读写碰到反压，会返回错误响应码甚至串扰另一通道的 `rdata`/`buser`；建议在集成前拆分 `bresp`/`rresp` 寄存器并修正 L423 及读 `pstrb`。 |
| **11** | [taxi_axil_adapter_rd.sv L144, L269](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_adapter_rd.sv#L144)<br>[taxi_axil_axi_adapter_rd.sv L161, L294](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_axi_adapter_rd.sv#L161) | **`!m_*.rvalid` 笔误导致覆写数据**：本应检查 `!s_axil_rd.rvalid` | 若上一笔读响应正被上游 `rready=0` 反压滞留，新读请求会提前打开 `m_*.rready` 覆写尚未被取走的 `s_axil_rdata_reg`。 |
| **12** | [taxi_axil_dp_ram.sv L61](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axil_dp_ram.sv#L61) | **复制粘贴 `$fatal` 漏检**：重复写了两次 `s_axil_wr_a.ADDR_W` 与 `s_axil_rd_b.ADDR_W` | 从未校验 `s_axil_rd_a.ADDR_W` 与 `s_axil_wr_b.ADDR_W`。 |
| **13** | [taxi_axi_crossbar_addr.sv L344–351](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_addr.sv#L344-L351)<br>[taxi_axi_crossbar_wr.sv L304–312](file:///home/chenye/learning/taxi/src/axi/rtl/taxi_axi_crossbar_wr.sv#L304-L312) | **Crossbar DECERR 协议违规与复位缺陷**：<br>① 写 DECERR 时 `BVALID` 未等 `WLAST` 提前拉高，且绕过 `thread_match` 同 ID 保序检查；<br>② `w_drop_reg` 未在 `if (rst)` 中复位 | 若在写丢弃期间触发复位，复位后 `w_drop_reg` 保持 `1`，会直接吞掉紧随其后的首笔合法写数据。 |
| **14** | 5 个 Downsize 读/写模块 | ① `taxi_axi(l)_*_rd` 降宽时 `resp_next` 仅在 `IDLE` 清零（错误黏滞到后续拍）且部分未清 `rresp` 于 `VALID && !READY`；<br>② `taxi_axi_axil_adapter` `*user` 信号未驱动输出；<br>③ `taxi_axi_interconnect_rd.sv:429` 用了 `m_select_reg` 而非 `m_select_next` | 实际工程若依赖非零 `RRESP`/`BRESP` 错误恢复或 `*USER` 透传，需先修补对应行。 |

### P2 已知功能限制（设计边界，使用前须知）
1. **不支持 `WRAP (2'b10)` 突发**：`taxi_axi_ram*` 与各 `adapter` 均未实现回绕地址边界逻辑；`taxi_axi_adapter` 与 `taxi_axi_axil_adapter` 对 `FIXED (2'b00)` 突发也会按递增地址错误拆包。
2. **`taxi_axil_ram.sv` & `taxi_axil_dp_ram.sv` 提前拉高响应与 50% 吞吐上限**：在 `ready=0` 同拍采样数据并置位 `bvalid`/`rvalid`，与 `awready`/`wready`（或 `arready`）**同拍拉高**，偏离 AXI4-Lite“请求握手后再出响应”的严格依赖法则。
3. **`test_taxi_axil_axi_adapter.sv` L23, L25 默认参数引用错误**：写了 `S_DATA_W/8` 与 `M_DATA_W/8`（应为 `AXIL_DATA_W/8` 与 `AXI_DATA_W/8`），脱离 Makefile `-G` 覆写单独编译会报错。

---

## 第七章：真实仿真实战手册（全部 20 组 Testbench 实测跑通与波形观测指南）

### 7.1 仿真环境与测试平台架构解析

`src/axi/tb/` 下共有 **20 个独立可运行的 Cocotb 测试平台**，全部遵循统一的工程化验证架构：
1. **为什么必须用 Verilator（不能用 `SIM=icarus`）？**
   虽然每个 `Makefile` 里保留了 `icarus` 分支，但全部 63 个 RTL 与 20 个 `test_*.sv` 广泛使用了 SystemVerilog `interface` 和 `modport`，**Icarus Verilog 12.0 尚不支持带 Modport 的 SV Interface 数组绑定**，因此本地实测统一使用 **Verilator 5.050**。
2. **`cocotbext-axi` BFM 驱动与校验体系**：
   - 使用 `AxiMaster` / `AxiLiteMaster` 充当发起方，使用 `AxiRam` / `AxiLiteRam` / `ApbRam` 充当从机内存模型（`ram` / `dp_ram` TB 则由 `AxiMaster` 直接对 RTL 内部的物理内存数组读写自校验）。
   - **全覆盖压测策略**：
     - **AXI4 读写测试**：遍历全部 Narrow `size`、多拍与超 256 拍（`length=1024`）拆分、非对齐偏移与 **4KB 跨边界（`4096 - byte_lanes .. 4095`）**，并在目标地址前后填充 `0xaa` 保护字节（Guard Bytes）验证 `wstrb` 零越界。
     - **地狱级并发与反压**：`run_stress_test` 启动 **16 个并发 Python 协程**随机向多口发射突发并读回比对，再通过 `@cocotb.parametrize` 正交注入 `cycle_pause`（`[1, 1, 1, 0]` 周期性停顿，每 4 拍强行插停顿 3 拍！）。
   - **现存 TB 覆盖盲区提示**：对照 20 份 `test_*.py` 源码可见，官方默认回归 **未测试 `DECERR`/`SLVERR` 错误注入、`*USER_EN=1`、`FIXED`/`WRAP` 突发、RAM `PIPELINE_OUTPUT=1`/`INTERLEAVE=1` 以及 Adapter `CONVERT_BURST=0`**——这正是第六章多处 Bug 长期潜伏未被发现的原因，也建议读者在学习后自己动手补充几个 `DECERR` 用例验证！

#### 本地实测仿真环境
- **Python / Cocotb / Pytest**：`/home/chenye/learning/taxi/.venv`（Python `3.14.4`、`cocotb 2.1.0`、`cocotb-test 0.3.0`、`cocotbext-axi 0.1.28`、`pytest 9.2.0`）。
- **仿真与看波工具**：`Verilator 5.050`（位于 `/home/chenye/.local/bin/verilator` 及 `.venv/bin`）、`gtkwave`。

---

### 7.2 全部 20 组 `Makefile` 与参数化 `pytest` 实测结果汇总

以下全部 **20 组 `make SIM=verilator WAVES=1` 仿真**均已在本地实测跑通（**20/20 模块全部 `FAIL=0, SKIP=0`，退出码 `0`**），并在对应目录生成了可用于 `gtkwave` 观测的 `dump.fst` 波形文件：

| 所属类别 | DUT / Testbench（均在 `src/axi/tb/<dut>` 运行） | 实测结果（`make SIM=verilator WAVES=1`） | 仿真时间 / 真实耗时 | 核心覆盖点 | 波形文件与实测大小 |
| :--- | :--- | :--- | :---: | :--- | :--- |
| **切片与缓冲** | `taxi_axi_register` | **28/28 PASS**（FAIL=0） | 6,552,870 ns / 55.12 s | 32b 默认切片（AW/B/AR=1, W/R=2）、Narrow+4KB+反压 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_register/dump.fst) (**318K**) |
| **切片与缓冲** | `taxi_axil_register` | **12/12 PASS**（FAIL=0） | 199,090 ns / 6.34 s | 32b AXIL 全 5 通道 Simple Buffer、非对齐与并发 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_register/dump.fst) (**121K**) |
| **切片与缓冲** | `taxi_axi_fifo` | **28/28 PASS**（FAIL=0） | 6,169,360 ns / 53.78 s | 32b 同步 FIFO（`DELAY=0` Cut-through）、1024B 长突发 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_fifo/dump.fst) (**1.9M**) |
| **片上 RAM** | `taxi_axi_ram` | **28/28 PASS**（FAIL=0） | 7,237,060 ns / 36.51 s | 64KB 单口 SDP BRAM、Narrow 字节选通、16 协程并发 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_ram/dump.fst) (**1.7M**) |
| **片上 RAM** | `taxi_axi_dp_ram` | **56/56 PASS**（FAIL=0） | 10,839,848 ns / 69.11 s | **8ns vs 10ns 双异步时钟**、Port A/B 同址并发 `run_test_arb` | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_dp_ram/dump.fst) (**4.8M**) |
| **片上 RAM** | `taxi_axil_ram` | **12/12 PASS**（FAIL=0） | 222,050 ns / 2.28 s | 64KB AXIL 单口 BRAM、非对齐写 `wstrb` 与并发 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_ram/dump.fst) (**106K**) |
| **片上 RAM** | `taxi_axil_dp_ram` | **24/24 PASS**（FAIL=0） | 173,280 ns / 3.16 s | 8ns vs 10ns AXIL 真双口 BRAM、同址仲裁 `run_test_arb` | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_dp_ram/dump.fst) (**138K**) |
| **适配器** | `taxi_axi_adapter` | **28/28 PASS**（FAIL=0） | 5,369,620 ns / 48.55 s | 32b↔32b Bypass、Narrow 突发、`length=1024` 压测 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_adapter/dump.fst) (**137K**) |
| **适配器** | `taxi_axil_adapter` | **12/12 PASS**（FAIL=0） | 185,940 ns / 5.70 s | 32b↔32b AXIL 旁路、非对齐单/多字读写 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_adapter/dump.fst) (**61K**) |
| **适配器** | `taxi_axi_axil_adapter` | **28/28 PASS**（FAIL=0） | 8,543,470 ns / 77.03 s | 32b AXI4 突发转单拍 AXIL、`length=1024` 拆拍 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_axil_adapter/dump.fst) (**3.4M**) |
| **适配器** | `taxi_axil_axi_adapter` | **12/12 PASS**（FAIL=0） | 188,980 ns / 3.62 s | 32b AXIL 升格转 AXI4 单拍事务、反压与并发 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_axi_adapter/dump.fst) (**61K**) |
| **适配器** | `taxi_axil_apb_adapter` | **12/12 PASS**（FAIL=0） | 690,550 ns / 4.02 s | 32b AXIL → APB4（`ApbRam`）、SETUP/ACCESS 两拍时序 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_apb_adapter/dump.fst) (**177K**) |
| **Interconnect** | `taxi_axi_interconnect` | **100/100 PASS**（FAIL=0） | 18,214,460 ns / 270.84 s | 4×4 AXI4 共享总线、多主竞争轮询与 4KB 跨界 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_interconnect/dump.fst) (**1.6M**) |
| **Interconnect** | `taxi_axi_interconnect_1s` | **52/52 PASS**（FAIL=0） | 10,221,450 ns / 129.38 s | 1×4 标量从口 AXI4 总线互连、随机跨 M 口访问 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_interconnect_1s/dump.fst) (**830K**) |
| **Interconnect** | `taxi_axil_interconnect` | **36/36 PASS**（FAIL=0） | 549,370 ns / 18.19 s | 4×4 AXIL 共享总线、多主单拍竞争 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_interconnect/dump.fst) (**583K**) |
| **Interconnect** | `taxi_axil_interconnect_1s` | **20/20 PASS**（FAIL=0） | 588,130 ns / 12.71 s | 1×4 标量从口 AXIL 总线互连 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_interconnect_1s/dump.fst) (**289K**) |
| **Crossbar** | `taxi_axi_crossbar` | **100/100 PASS**（FAIL=0） | 16,884,930 ns / 268.77 s | 4×4 全并行 AXI4 Crossbar、ID 前缀与并发压测 | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_crossbar/dump.fst) (**2.8M**) |
| **Crossbar** | `taxi_axi_crossbar_1s` | **52/52 PASS**（FAIL=0） | 10,080,780 ns / 120.47 s | 1×4 标量从口 AXI4 Crossbar | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axi_crossbar_1s/dump.fst) (**1.5M**) |
| **Crossbar** | `taxi_axil_crossbar` | **36/36 PASS**（FAIL=0） | 219,570 ns / 7.15 s | 4×4 全并行 AXIL Crossbar（对比共享互连提速 **2.5×**） | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_crossbar/dump.fst) (**1021K**) |
| **Crossbar** | `taxi_axil_crossbar_1s` | **20/20 PASS**（FAIL=0） | 263,410 ns / 7.06 s | 1×4 标量从口 AXIL Crossbar（对比共享互连提速 **2.2×**） | [dump.fst](file:///home/chenye/learning/taxi/src/axi/tb/taxi_axil_crossbar_1s/dump.fst) (**475K**) |

#### `pytest` 多位宽升降宽与关键参数化实测结果
由于各 `Makefile` 默认把适配器设为 `32->32` 旁路、把 `taxi_axi_fifo` 设为 `DELAY=0`，我们进一步在本地用 `pytest` 实测了**真正触发 Upsize（8→32）、Downsize（32→8）、Skid Buffer（`REG_TYPE=2`）与 Store-and-Forward（`FIFO_DELAY=1`）**的参数组合：

```bash
source /home/chenye/learning/taxi/.venv/bin/activate
WAVES=1 pytest \
  "src/axi/tb/taxi_axi_adapter/test_taxi_axi_adapter.py::test_taxi_axi_adapter[8-32]" \
  "src/axi/tb/taxi_axi_adapter/test_taxi_axi_adapter.py::test_taxi_axi_adapter[32-8]" \
  "src/axi/tb/taxi_axil_apb_adapter/test_taxi_axil_apb_adapter.py::test_taxi_axil_apb_adapter[8-32]" \
  "src/axi/tb/taxi_axil_apb_adapter/test_taxi_axil_apb_adapter.py::test_taxi_axil_apb_adapter[32-8]" \
  "src/axi/tb/taxi_axi_register/test_taxi_axi_register.py::test_taxi_axi_register[32-2]" \
  "src/axi/tb/taxi_axi_fifo/test_taxi_axi_fifo.py::test_taxi_axi_fifo[32-1]" \
  -v
# 实测结果：6 passed in 266.94s (0:04:26)
```

> [!TIP]
> **实测仿真三大实用技巧与 `src/axi/lab/` 纯 SV 实验**：
> 1. **直接用 `make` 命令行覆盖参数抓升降位宽波形**：`make SIM=verilator WAVES=1 PARAM_S_DATA_W=8 PARAM_M_DATA_W=32`（注意必须作为 `make` 参数传入，因为 `Makefile` 用的是 `:=` 而非 `?=`；若是 `taxi_axi_register`，可直接传 `REG_TYPE=2`）。
> 2. **混用 `make WAVES=1` 与 `pytest`**：若同目录之前用 `make WAVES=1` 生成过 `sim_build/`（含 `-DVM_TRACE_FST=1`），运行 `pytest` 时**务必同样加 `WAVES=1`**（或先 `make clean`），防止 Verilator FST 链接报错。
> 3. **本地已有纯 SystemVerilog 入门实验（`src/axi/lab/`）**：除了全自动化 Cocotb 平台外，目录 `src/axi/lab/` 与 `src/axi/lab/vsim/` 下已预先准备了多份纯 SV 微型实验台（如 [tb_axi_ram_trace.sv](file:///home/chenye/learning/taxi/src/axi/lab/tb_axi_ram_trace.sv)、[tb_reg.sv](file:///home/chenye/learning/taxi/src/axi/lab/vsim/tb_reg.sv) 对比三种 `REG_TYPE` 吞吐率、[tb_adapter_wr.sv](file:///home/chenye/learning/taxi/src/axi/lab/vsim/tb_adapter_wr.sv) 演示 32→128 写合并、[tb_xbar1s.sv](file:///home/chenye/learning/taxi/src/axi/lab/vsim/tb_xbar1s.sv) 演示命中与 `DECERR`），适合初学者对照单步打印学习。

---

### 7.3 GTKWave 波形实战观察手册

以下 5 个精选看波实战的层级与信号名均已逐一对照 `test_*.sv` 与对应 RTL 源码核验，可直接使用 `gtkwave` 打开刚跑出的 `dump.fst` 观测：

#### 实战一：亲眼验证 Simple Buffer（50% 吞吐）vs Skid Buffer（100% 吞吐滑窗）（`taxi_axi_register`）
- **打开命令**：`gtkwave src/axi/tb/taxi_axi_register/dump.fst &`
- **推荐信号**：
  - 顶层接口：`test_taxi_axi_register.clk`, `s_axi` (`awvalid`, `awready`, `wvalid`, `wready`, `wdata`, `wlast`, `arvalid`, `arready`, `rvalid`, `rready`, `rdata`), `m_axi` (同名信号)
  - 写通道 W 切片（Skid 模式，`test_taxi_axi_register.uut.wr_inst`): `s_axi_wready_reg`, `m_axi_wvalid_reg`, `temp_m_axi_wvalid_reg`, `store_axi_w_input_to_temp`, `store_axi_w_temp_to_output`
  - 写通道 AW 切片（Simple 模式，`test_taxi_axi_register.uut.wr_inst`): `s_axi_awready_reg`, `m_axi_awvalid_reg`
- **波形现象对照**：
  1. 在 `cycle_pause` 反压阶段，找一段 `m_axi.wready` 从 `1` 突然跌为 `0` 的时刻：紧接着那一拍可以看到 `store_axi_w_input_to_temp` 拉高 1 拍、`temp_m_axi_wvalid_reg` 变 `1` 把“刹不住车的滑行数据”安全接住，下一拍 `s_axi.wready` 才跌 `0`；等 `m_axi.wready` 恢复为 `1` 时，`store_axi_w_temp_to_output` 瞬间将暂存拍补进主级，毫无吞吐气泡！
  2. 对比 `AW` 通道的 Simple Buffer：`s_axi.awready` 与 `m_axi.awvalid` 永远交替为 `1`（互斥），最多每 2 拍传 1 笔。

#### 实战二：双异步时钟真双口 RAM 的同址仲裁（`taxi_axi_dp_ram`）
- **打开命令**：`gtkwave src/axi/tb/taxi_axi_dp_ram/dump.fst &`
- **推荐信号**：
  - 顶层接口：`test_taxi_axi_dp_ram.a_clk`, `b_clk`, `s_axi_a`, `s_axi_b`
  - Port A 仲裁器（`test_taxi_axi_dp_ram.uut.a_if`）：`ram_wr_cmd_en`, `ram_rd_cmd_en`, `write_en`, `read_en`, `last_read_reg`, `transaction_reg`
  - 物理双口信号（`test_taxi_axi_dp_ram.uut`）：`ram_a_cmd_addr`, `ram_a_cmd_wr_en`, `ram_a_cmd_rd_en`, `ram_b_cmd_addr`, `ram_b_cmd_wr_en`, `ram_b_cmd_rd_en`
- **波形现象对照**：
  - 观察 `a_clk`（8 ns 周期，125 MHz）与 `b_clk`（10 ns 周期，100 MHz）各自独立驱动物理 RAM 的 A/B 口；当 Port A 同时收到写突发和读突发时，因默认 `A_INTERLEAVE = 0`，`transaction_reg` 保持为 `1` 锁住当前突发直到 `ram_cmd_last == 1` 后才反转 `last_read_reg` 切换方向！

#### 实战三：亲手抓取 8→32 升宽合并与 32→8 降宽 256 拍拆分（`taxi_axi_adapter`）
- **生成升降位宽波形命令**（推荐先跑一轮 `8->32` 写入波形）：
  `PATH="/home/chenye/learning/taxi/.venv/bin:$PATH" make -C src/axi/tb/taxi_axi_adapter SIM=verilator WAVES=1 PARAM_S_DATA_W=8 PARAM_M_DATA_W=32`
- **打开命令**：`gtkwave src/axi/tb/taxi_axi_adapter/dump.fst &`
- **推荐信号**：
  - 顶层接口：`test_taxi_axi_adapter.s_axi` (`awaddr`, `awlen`, `awsize`, `awcache`, `wdata`, `wstrb`, `wlast`, `arlen`, `rdata`, `rlast`), `m_axi` (同名信号)
  - 内部写/读路径：`test_taxi_axi_adapter.uut.wr_inst.upsize`（或 `downsize`）, `state_reg`, `addr_reg`, `burst_reg`, `master_burst_reg`
- **波形现象对照**：
  - 在 `8->32`（`S_DATA_W=8, M_DATA_W=32`）波形中，可以看到上游 `s_axi.wvalid` 连续打出 4 拍 8-bit 数据后，下游 `m_axi.wvalid` 才汇总输出 1 拍完整的 32-bit 数据与合并后的 4-bit `m_axi.wstrb`，且 `m_axi.awlen` 精确缩小为原来的 $1/4$！
  - 若改为 `PARAM_S_DATA_W=32 PARAM_M_DATA_W=8` 重跑：在 `length=1024` 长突发测试处，能清晰看到下游 `m_axi.arvalid`/`awvalid` 连续发出多笔 `arlen/awlen = 8'd255`（或 `254`）的子突发来无缝拼接上游大突发。

#### 实战四：看懂 AXI4-Lite 到 APB4 的读写轮询与两拍时序（`taxi_axil_apb_adapter`）
- **打开命令**：`gtkwave src/axi/tb/taxi_axil_apb_adapter/dump.fst &`
- **推荐信号**：
  - AXI-Lite 接口：`test_taxi_axil_apb_adapter.s_axil` (`awvalid`, `awready`, `wvalid`, `wready`, `bvalid`, `bresp`, `arvalid`, `arready`, `rvalid`, `rdata`)
  - APB4 接口：`test_taxi_axil_apb_adapter.m_apb` (`paddr`, `psel`, `penable`, `pwrite`, `pwdata`, `pstrb`, `pready`, `prdata`, `pslverr`)
  - 内部控制（`test_taxi_axil_apb_adapter.uut.translate`）：`state_reg`, `last_read_reg`, `write_eligible`, `read_eligible`
- **波形现象对照**：
  - 拉到 `run_stress_test` 区域（约 `40 us` 以后），观察 `write_eligible` 与 `read_eligible` 同时为 `1` 时，`last_read_reg` 如何在 `0` 和 `1` 之间严格乒乓翻转实现读写公平交替；每笔 APB 传输均严格呈现 **1 拍 `psel=1, penable=0`（SETUP）紧接至少 1 拍 `psel=1, penable=1`（ACCESS）直至 `pready=1`** 的标准波形。

#### 实战五：对比 Crossbar 多主全并行并发与 ID 前缀路由（`taxi_axi_crossbar` vs `taxi_axi_interconnect`）
- **打开命令**：`gtkwave src/axi/tb/taxi_axi_crossbar/dump.fst &`
- **推荐信号**：
  - 4 个 S 口与 4 个 M 口：`test_taxi_axi_crossbar.s_axi[0..3]` (`awid`, `awaddr`, `awvalid`, `arid`, `rid`, `rdata`), `test_taxi_axi_crossbar.m_axi[0..3]` (`awid`, `awaddr`, `awvalid`, `arid`, `rid`, `rdata`)
  - S0 地址译码与线程表（`test_taxi_axi_crossbar.uut.rd_inst.s_ifaces[0].addr_inst`）：`state_reg`, `m_select`, `trans_count_reg`, `thread_id_reg`, `thread_m_reg`, `thread_count_reg`
  - M0 写锁步路由（`test_taxi_axi_crossbar.uut.wr_inst.m_ifaces[0]`）：`a_grant_index`, `w_select_reg`, `w_select_valid_reg`
- **波形现象对照**：
  1. 在 `run_stress_test` 区域（波形后半段），可以看到 `m_axi[0].awvalid/arvalid` 与 `m_axi[1..3].awvalid/arvalid` **在同一时间完全并行活动**（而打开 `taxi_axi_interconnect/dump.fst` 对照，同一时刻全网永远只有一个 M 口和 S 口在传数据）。
  2. 观察 `m_axi[0].awid`（10-bit）与上游 `s_axi[k].awid`（8-bit）：其高 2 位 `[9:8]` 精确编码着发起该请求的源 Slave 端口编号 `k`（`00`/`01`/`10`/`11`），正是凭这 2 位前缀把 `bid`/`rid` 无阻塞路由回原主设备！

---

## 附录：AXI4 / AXI4-Lite / APB4 核心信号与术语速查表

| 术语 / 信号 | 英文全称 | 一句话工程解释 |
| :--- | :--- | :--- |
| **`AxVALID` / `AxREADY`** | Valid / Ready Handshake | 双向流控握手；`VALID` 绝不能组合等待 `READY`，且拉高后不可撤销 |
| **`AxLEN` / `AxSIZE` / `AxBURST`** | Burst Length / Size / Type | 突发拍数（`LEN+1`）、每拍字节数（`2^SIZE`）与寻址模式（`FIXED`/`INCR`/`WRAP`） |
| **`WSTRB`** | Write Strobe | 写字节选通掩码（每 bit 管 1 个字节），实现非对齐写与窄写的核心 |
| **4KB Boundary** | 4 Kilobyte Boundary Rule | 单次 AXI4 突发禁止跨越 `0x1000` 地址边界，防止跨从机译码越界 |
| **Narrow / Unaligned** | 窄突发 / 非对齐突发 | 每拍传输小于总线宽的突发 / 首地址未对齐 `2^SIZE` 的突发（靠 `WSTRB` 屏蔽首拍无效字节） |
| **Outstanding** | 在途并发事务 | 地址已发出但数据/响应尚未返回的请求，依赖 `AxID` 区分并发流 |
| **`AxCACHE[1]`** | Modifiable Bit | 决定 Adapter 能否把多个窄突发合并成宽突发的开关位（设备寄存器必须置 `0`） |
| **`AxPROT[1]`** | Non-Secure Bit | `0`=安全访问、`1`=非安全访问；Crossbar 通过 `M_SECURE` 据此拦截非法访问 |
| **`SLVERR` / `DECERR`** | Slave Error / Decode Error | `2'b10`（从机内部出错）与 `2'b11`（互连找不到地址映射或越权而合成的错误） |
| **Skid Buffer** | 零气泡双缓冲滑窗切片 | `output` + `temp` 两级寄存 + 提前一拍 `ready_early`，实现 100% 吞吐且切断时序长链 |
| **Cut-through / Store-and-Forward** | 直通转发 / 存储转发 | FIFO 的两种模式：前者来一拍发一拍低延迟；后者攒够整包（`wlast`）再发 `awvalid` 防占线 |
| **SDP / TDP BRAM** | Simple / True Dual-Port RAM | 伪双口（1 读口 + 1 写口并行）vs 真双口（2 独立口，每口内部需仲裁 R/W） |
| **CAM Thread Table** | 内容寻址线程追踪表 | `taxi_axi_crossbar_addr` 用来实现“异 ID 并行、同 ID 同目标流水、同 ID 跨目标保序”的核心表 |
| **Write Interleaving** | 写数据交织 | 不同突发的 W 拍穿插发送；**AXI4 严禁交织**，Crossbar 通过 1-slot `w_select_reg` 强制串行化 |
