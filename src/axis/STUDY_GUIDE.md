# taxi AXI4-Stream (`src/axis`) 精读与实战指南

> **本文定位**：面向 [src/axis/](file:///home/chenye/learning/taxi/src/axis) 全套 **AXI4-Stream (`AXIS`) RTL、打包清单（`.f`）、Vivado CDC 约束（`.tcl`）与 cocotb 测试平台** 的系统化学习手册，涵盖**逐模块原理解析、时序与公式推导、实测仿真流程、以及源码逐行审计确认的上游 RTL/Tcl 勘误清单**。
>
> **工具链前提**：本机已升级至 **Verilator `5.050` + `liblz4 v1.10.0` + cocotb `2.1.0` + pytest + Python `3.14.4`**（与仓库 CI 一致）；文中所有 `pytest` 与 `WAVES=1` 命令均已在本机实测通过。

---

## 目录

- [§1 学习路线、环境配置与测试运行指南](#1-学习路线环境配置与测试运行指南)
- [§2 接口规范与端接基础模块](#2-接口规范与端接基础模块)
- [§3 握手不变量与寄存器切片家族](#3-握手不变量与寄存器切片家族)
- [§4 同步与异步 FIFO 家族及 Vivado CDC 约束](#4-同步与异步-fifo-家族及-vivado-cdc-约束)
- [§5 位宽转换与跨时钟适配器](#5-位宽转换与跨时钟适配器)
- [§6 多路复用、仲裁与交叉交换家族](#6-多路复用仲裁与交叉交换家族)
- [§7 帧级变形与 COBS 编解码家族](#7-帧级变形与-cobs-编解码家族)
- [§8 共享原语与 `.f` 文件清单依赖体系](#8-共享原语与-f-文件清单依赖体系)
- [§9 上游 RTL 与 Tcl 已确认勘误清单（必读）](#9-上游-rtl-与-tcl-已确认勘误清单必读)
- [§10 动手实验与 FST 波形对照](#10-动手实验与-fst-波形对照)
- [附录 A：全量模块与测试总表](#附录-a全量模块与测试总表)
- [附录 B：与 AXI4 (`src/axi`) 设计模式对照](#附录-b与-axi4-srcaxi-设计模式对照)

---

## §1 学习路线、环境配置与测试运行指南

### 1.1 工具链现状与仿真器选择（重要）

早期系统 apt 源默认带的是 `verilator 5.032`，会触发 `cocotb 2.1.0` 的硬拦截错误（`Makefile.verilator` 要求 `VLT_MIN := 5.036`）。本机现已完成如下用户态工具链配置：

- **Verilator `5.050`**：源码编译安装于 `~/.local/bin/verilator`，并已软链至 `.venv/bin/verilator`。
- **liblz4 `v1.10.0`**：安装于 `~/.local/lib` 并已打入 `~/.local/share/verilator/include/verilated.mk`，使 `WAVES=1` 可直接生成高速压缩的 `.fst` 波形文件。
- **Icarus Verilog (`iverilog 12.0`) 为什么不能跑本库**：`src/axis/rtl/` 全部模块端口使用 SystemVerilog `interface modport`（例如 `taxi_axis_if.slv s_axis`、`taxi_axis_if.mst m_axis`），`iverilog` 会直接报 `syntax error / Errors in port declarations`。因此 `src/axis` 与 `src/axi` 一样，统一使用 **`SIM=verilator`**。

确认环境就绪：

```bash
export PATH="$HOME/.local/bin:$PWD/.venv/bin:$PATH"
verilator --version   # 应输出 Verilator 5.050 ...
.venv/bin/pytest --version
```

### 1.2 正确使用 `pytest` 参数化筛选（纠正常见误区）

`src/axis/tb/*/*.py` 使用 `@pytest.mark.parametrize(...)` 生成用例矩阵，其真实 pytest node id **不带参数名**，而是以连字符拼接参数值，例如 `[8-2]`（对应 `data_w=8, reg_type=2`）或 `[4-4-8]`。

> ⚠️ **错误写法**：`-k "DATA_W=8 and REG_TYPE=2"` 会 0 matched deselected。
> ✅ **正确习惯**：先用 `--collect-only -q` 看真实 ID，再用 `-k` 精确匹配！

以下命令均已在本机实测 **`PASSED [100%]`**：

```bash
# 1. 先列出某模块所有参数组合的真实 node id
.venv/bin/pytest src/axis/tb/taxi_axis_register/test_taxi_axis_register.py --collect-only -q

# 2. 运行 taxi_axis_register (DATA_W=8, REG_TYPE=2 skid buffer)
.venv/bin/pytest src/axis/tb/taxi_axis_register/test_taxi_axis_register.py -k "8-2" -v

# 3. 运行 taxi_axis_fifo (特定参数组合)
.venv/bin/pytest src/axis/tb/taxi_axis_fifo/test_taxi_axis_fifo.py -k "8-1-0-0-0-0-0-0" -v

# 4. 运行 taxi_axis_switch (4x4, 8-bit)
.venv/bin/pytest src/axis/tb/taxi_axis_switch/test_taxi_axis_switch.py -k "4-4-8" -v
```

如果某套 testbench 包含多个测试函数（如 `run_test_stress`、`run_test_overflow` 等），还可配合 `COCOTB_TEST_FILTER=<测试函数名>` 只跑单一项，大幅缩短等待时间。

### 1.3 使用 `WAVES=1` 生成 `.fst` 波形

进入任意模块测试目录用 `make` 直接跑并打开 FST Trace：

```bash
cd src/axis/tb/taxi_axis_register
make SIM=verilator WAVES=1
ls -lh dump.fst     # 可直接用 gtkwave dump.fst 或 surfer dump.fst 打开
```

> ⚠️ 养成习惯：跑完实验后清理测试目录下生成的 `sim_build/`、`dump.fst` 与 `results.xml`，保持仓库工作区干净。

### 1.4 推荐 6 步渐进学习路线

| 阶段 | 核心模块 | 掌握目标 |
|---|---|---|
| 第 1 步 | `taxi_axis_if` + `tie` / `null_src` / `null_snk` | 理解全库统一的 SV 接口传参骨架与 `KEEP`/`STRB` 语义 |
| 第 2 步 | `register` + `pipeline_register` + `pipeline_fifo` | 彻底吃透 `REG_TYPE=0/1/2` 三级反压与气泡代价 |
| 第 3 步 | `fifo` + `async_fifo` + `syn/vivado/taxi_axis_async_fifo.tcl` | 掌握 `FRAME_FIFO` 提交指针回滚与 Gray 码 CDC 约束 |
| 第 4 步 | `adapter` + `fifo_adapter` + `async_fifo_adapter` | 掌握宽窄位宽打包/切片、早到 `tlast` 与跨时钟位宽拓扑 |
| 第 5 步 | `mux` + `arb_mux` + `demux` + `switch` + `broadcast` | 掌握流级多对一仲裁锁包、路由与多路广播同步 |
| 第 6 步 | `concat` + `pad` + `cobs_encode` + `cobs_decode` | 掌握字节级错位拼接、0-based 帧填充与流式状态机设计 |

---

## §2 接口规范与端接基础模块

### 2.1 [taxi_axis_if.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_if.sv)（82 行）全信号表

`taxi_axis_if.sv` 是整个 `src/axis/` 唯一的接口定义文件，对外暴露 `mst`、`slv`、`mon` 三个 `modport`。所有控制信号与数据信号全都在单一时钟域内以 `(tvalid && tready)` 成立的一拍作为有效传输拍（beat）：

| 信号 / 参数 | 典型参数默认值与规则 | 核心含义与工程注意 |
|---|---|---|
| `tdata` (`DATA_W`) | 数据宽度（通常为 `8 * KEEP_W`） | 负载数据总线 |
| `tvalid` / `tready` | 1 bit | 前向有效指示 / 后向反压就绪 |
| `tkeep` (`KEEP_EN`, `KEEP_W`) | 每字节（lane）1 bit | **决定字节是否有效且属于数据包**；若 `tkeep[i]=0` 代表该空洞字节应被忽略或剥离（`adapter`/`concat`/`pad` 严重依赖它） |
| `tstrb` (`STRB_EN`, `STRB_W`) | 每字节 1 bit | 区分有效数据字节（1）与位置占位字节（0）；按 AXI-Stream 协议有效传输通常 `tstrb` 是 `tkeep` 的子集 |
| `tlast` (`LAST_EN`) | 1 bit | 包（Packet/Frame）边界指示，与本包最后一个有效拍同拍为 1 |
| `tid` (`ID_EN`, `ID_W`) | 流/源标识 | 多路交织汇聚时用于区分来源流（`mux` / `arb_mux` / `switch` 用它路由或重写） |
| `tdest` (`DEST_EN`, `DEST_W`) | 目标端口标识 | 路由目的地字段（`demux` / `switch` 可用 `TDEST_ROUTE` 直接译码） |
| `tuser` (`USER_EN`, `USER_W`) | 边带信息 | 随拍携带或包尾携带标志位（如 bad frame / overflow mark、`cobs_decode` 错误标志） |

### 2.2 全库统一的“接口参数自省与一致性校验”模式

打开任意 `src/axis/rtl/*.sv`，开头都有一致的参数提取逻辑：

```systemverilog
localparam DATA_W = s_axis.DATA_W;
localparam KEEP_EN = s_axis.KEEP_EN && m_axis.KEEP_EN;
localparam KEEP_W = KEEP_EN ? s_axis.KEEP_W : 1;
// ... 随后跟一组 generate-if $fatal 自检：
if (s_axis.DATA_W != m_axis.DATA_W)
    $fatal(0, "Error: AXIS interface configuration mismatch (instance %m)");
```

- **优雅之处**：模块**不再重复声明上十个位宽参数**，例化时只需正确例化两端的 `taxi_axis_if`，DUT 会自动对齐端口宽度；若只在一侧关掉 `USER_EN`/`ID_EN` 等边带特性，模块会自动通过逻辑与 `&&` 裁剪掉无用寄存器。
- **对比 AXI4 (`src/axi`)**：`src/axis/rtl/` 全套 21 个文件经过完整静态审计，**0 处**存在 `src/axi` 那样的隐式跨层次引用缺陷（即所有信号都严格经由端口 `s_axis.*` / `m_axis.*` 访问）。

### 2.3 空接与端接三剑客

| 模块 | 行数 | 作用 | 为什么没有 `tb/` |
|---|---|---|---|
| [taxi_axis_tie.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_tie.sv) | 64 | 对齐并钳位未使用的 `mst` 或 `slv` 端口，可分别配置默认拉高 `tready` 或拉低 `tvalid` | 纯静态连线，无状态机 |
| [taxi_axis_null_src.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_null_src.sv) | 37 | 空源端接：驱动 `m_axis.tvalid = 1'b0` 及各 payload 归零 | 纯常量驱动 |
| [taxi_axis_null_snk.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_null_snk.sv) | 30 | 空汇端接（黑洞吞包器）：固定驱动 `s_axis.tready = 1'b1` | 纯常量驱动 |

---

## §3 握手不变量与寄存器切片家族

### 3.1 AXI-Stream 握手的 3 条铁律

1. **`tvalid` 不可撤回**：一旦 `tvalid == 1` 且当前拍 `tready == 0`，下一个时钟周期必须继续维持 `tvalid == 1` 且 **`tdata`/`tkeep`/`tlast`/`tid`/`tdest`/`tuser` 全部冻结不变**，直到 `tvalid && tready` 成功握手。
2. **只准 `tready` 依赖 `tvalid`，绝不准 `tvalid` 依赖 `tready`**：若写端看到 `tready==1` 才拉高 `tvalid`，而读端看到 `tvalid==1` 才拉高 `tready`，就会立刻形成组合环路并死锁。
3. **打拍的根本目的**：把下游冗长的反压组合链（`tready`）与上游冗长的数据产生链（`tvalid`/`tdata`）隔离开来。

### 3.2 [taxi_axis_register.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_register.sv)（256 行）：三种 `REG_TYPE` 深度对比

| `REG_TYPE` | 结构名称 | 前向（`tvalid`/`data`）是否打拍 | 后向（`tready`）是否打拍 | 理论最高吞吐 | 寄存器开销 |
|---|---|---|---|---|---|
| **`0`** | Bypass（直通） | 否（纯 `assign` 组合） | 否（纯 `assign` 组合） | 100%（0 拍延迟） | 0 |
| **`1`** | Simple Buffer（单级缓冲） | **是**（1 拍延迟） | 否（需输出空闲才接） | **50%（每 2 拍至多传 1 拍）** | 1 份 payload |
| **`2`**（默认） | Skid Buffer（弹性全打拍） | **是**（1 拍延迟） | **是**（`s_axis_tready_reg` 寄存输出） | **100%（每拍连续传 1 beat）** | **2 份 payload**（主输出 + `temp` 备存） |

**为什么 `REG_TYPE = 1` 最高只有 50% 吞吐？**
在 Simple Buffer 中，为了彻底隔断 `tvalid` 的组合路径，输出端 `m_axis_tvalid_reg` 是寄存器；同时输入端为了不覆写还没被下游拿走的数据，常见写法是 `s_axis_tready_next = !m_axis_tvalid_next && ...` —— 也就是说，只有在确认当前输出寄存器为空（或刚被清掉并允许等下一周期空出来）时才敢接收下一拍。**收一拍 → `tvalid_reg=1` 导致 `tready_reg=0` 堵一拍 → 下游抓走后才重新拉高 `tready_reg`**，严格形成“1 拍数据 + 1 拍气泡”的 50% 吞吐上限！

> ⚠️ 勘误提醒：切勿把 `REG_TYPE=1` 用在需要满带宽的数据流通道上；同时注意 `taxi_axis_register.sv` 在 `STRB_EN=1` 时存在将 `tkeep` 错赋给 `tstrb` 的上游笔误（详见 §9）。

**为什么 `REG_TYPE = 2`（Skid Buffer）能既有寄存器输出 `s_axis.tready` 又能 100% 满带宽？**
关键在于它准备了**第 2 槽位（`temp_m_axis_*_reg`）**来接住“因为 `s_axis.tready` 晚一拍撤回而多溢进来的一拍（skid beat）”：

```
时钟沿   T0      T1(下游突降 rdy=0)   T2(上游看到 rdy 晚了一拍, 仍合法交出一拍)   T3(下游恢复 rdy=1)
s_ready   1           1 ──▶ next=0             0                                 0 ──▶ next=1
主槽      D0          D1 (valid=1)             D1 (仍滞留等 rdy)                 吐完 D1, 立刻载入 D2
备槽      空          空                       存入溢出的 D2 (temp_valid=1)       清空备槽 (temp_valid=0)
```

正因**备槽替主槽兜了 1 拍反压惯性**，`s_axis.tready` 才敢直接做纯寄存器输出且常态保持高电平；当无反压时数据直进主槽（仅 1 拍流水延迟），实现背靠背零气泡全速转发。

### 3.3 流水线级联家族：`pipeline_register` vs `pipeline_fifo`

| 模块 | 行数 | 实现架构 | 适用场景 |
|---|---|---|---|
| [taxi_axis_pipeline_register.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_pipeline_register.sv) | 119 | `generate for (n = 0; n < LENGTH; n++)` 串联 `LENGTH` 个 `taxi_axis_register`（当 `LENGTH==0` 时直通） | 跨大芯片长物理距离打拍（如跨 FPGA SLR / Die），每级物理离散布局布线（每级占 `1` 拍延迟，`REG_TYPE=2` 下占 2 倍寄存器面积） |
| [taxi_axis_pipeline_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_pipeline_fifo.sv) | 235 | `LENGTH` 级移位/地址控制结构或紧凑多拍流水缓存 | 当需要深达数拍的“流水线气泡弹性”，且希望用比级联 `LENGTH` 个 `REG_TYPE=2` Skid Buffer（需要 `2*LENGTH` 份 payload 触发器）更少触发器实现等效缓冲深度时使用 |

---

## §4 同步与异步 FIFO 家族及 Vivado CDC 约束

### 4.1 公共核心参数：`DEPTH` 与 `FIFO_AW` 的真实计算

不管是 [taxi_axis_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo.sv) 还是 [taxi_axis_async_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo.sv)，深度都不直接当作字数无脑取对数，而是随 `KEEP_W` 自适应换算成按当前总线宽度能装下的条数：

```systemverilog
localparam CL_DEPTH = $clog2(DEPTH);
localparam FIFO_AW = (KEEP_EN && KEEP_W > 1) ? $clog2(DEPTH/KEEP_W) : CL_DEPTH;
```

- **务必记住整数除法截断行为**：当 `KEEP_EN=1 && KEEP_W > 1` 时，`DEPTH` 代表的是**总字节数预算**，内部先算整数商 `DEPTH / KEEP_W` 再取 `$clog2`，最终实际存储字数为 `2**FIFO_AW` 条。例如 64-bit 总线（`KEEP_W=8`）、配 `DEPTH=4096`，则存储阵列地址位宽 `FIFO_AW = $clog2(4096/8) = 9`（即 `512` words × 8 bytes = 4KB）。
- **整字拼装存储**：模块根据 `DATA_W`、`KEEP_W`、`STRB_W`、`LAST_EN`、`ID_W`、`DEST_W`、`USER_W` 动态算出 `STRB_OFFSET`、`KEEP_OFFSET`、`ID_OFFSET`、`DEST_OFFSET`、`USER_OFFSET`、`LAST_OFFSET` 和总字宽 `WIDTH`，把所有信号并进**同一块存储阵列 `mem`**，极大节省 FPGA BRAM 例化个数。

### 4.2 [taxi_axis_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo.sv)（566 行）：帧模式与输出流水

1. **`RAM_PIPELINE`（读流水线输出寄存器）**：
   BRAM 读操作通常自带至少 1 拍输出延迟。通过 `RAM_PIPELINE` 配置多级输出数据流水线寄存器 + 背压级联状态追踪（`rd_ptr_reg` 超前发射读请求到 `mem_rd_data_reg` 流水线），既满足 BRAM 同步读取时序，又能做到 **100% 满吞吐无气泡出队**。
2. **`FRAME_FIFO` 三模式精华（网络/DMA 必备）**：
   普通流式 FIFO 只要有 1 个空槽就收写数据、只要有 1 拍数据就往外吐。但在以太网、PCIe/DMA 等场合，一旦上游写到半截突然因为网络拥塞溢出或错包丢弃，如果不回滚，残缺帧就会污染下游协议栈！开启 `FRAME_FIFO = 1` 后，模块引入**提交指针 `wr_ptr_commit_reg`**：
   - **平时写拍只推进瞬时写指针 `wr_ptr_reg`**，并不更新 `wr_ptr_commit_reg`；只有写完包尾（`s_axis.tlast == 1`）且本包未触发丢包标志时，才把 `wr_ptr_commit_reg` 一举推进到帧尾！
   - **读侧只被允许读取到 `wr_ptr_commit_reg` 之前的数据** —— 这在底层实现了天然的 **Store-and-Forward（存储转发）** 效果，绝不放出半个残包。
   - **三种溢出与异常策略**：
     - **`DROP_WHEN_FULL` / `DROP_OVERSIZE_FRAME`**：当帧写到一半 FIFO 满，或者单帧总拍数已占满整个 FIFO 仍未看到 `tlast` 时，置位丢帧状态把 `wr_ptr_reg` **直接重置回退到 `wr_ptr_commit_reg`**，瞬间抹除这半帧污染！
     - **`MARK_WHEN_FULL`**：如果不支持整帧丢弃（例如已经开始透传或需要上报统计），则在包尾强行把出队 `tuser` 标记位拉高，提醒下游“本帧被截断/异常”（注意 `MARK_WHEN_FULL` 的前置 `USER_EN` 检查细节见 §9）。
     - **`DROP_BAD_FRAME`**：配合上游 `tuser` 指示错误，若帧尾来临时 `bad_frame` 为高，同样直接回滚 `wr_ptr_reg` 丢弃坏包。
3. **流控扩展 (`PAUSE_EN` / `FRAME_PAUSE`)**：支持拉高暂停端口阻止出队；使用前请留意 §9 关于 `FRAME_PAUSE=0` 可能撤销已拉高 `tvalid` 的协议注意项。

### 4.3 [taxi_axis_async_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo.sv)（891 行）与 [taxi_axis_async_fifo.tcl](file:///home/chenye/learning/taxi/src/axis/syn/vivado/taxi_axis_async_fifo.tcl)（80 行）

`async_fifo` 把上述同步架构完整搬到了双时钟域（`s_clk` / `s_rst` ↔ `m_clk` / `m_rst`），核心难点在于**既要跨时钟 CDC，又要支持 `FRAME_FIFO` 的指针回滚**：

1. **复位协同 (`taxi_sync_reset.sv`)**：只要写侧或读侧任意一端复位（`s_rst || m_rst`）或同步复位链路生效，读写双域就会同步协调清零指针，防止单侧复位导致假空/假满。
2. **Gray 码提交指针 CDC**：
   - 普通模式下：写侧 `wr_ptr_gray_reg` 用 `taxi_sync_signal` 多级同步到读侧判空；读侧 `rd_ptr_gray_reg` 同步到写侧判满。
   - **`FRAME_FIFO = 1` 时**：读侧用于判空的不是瞬时 `wr_ptr_gray_reg`，而是**经过两拍及以上同步后的已提交写指针 Gray 码（`wr_ptr_commit_sync_reg` / `wr_ptr_gray_reg` 切换机制）**！因此写侧在帧写坏、发生 `wr_ptr` 回退回滚时，**`wr_ptr_commit` 根本没动，读侧时钟域完全不受回滚毛刺影响** —— 这是整个 RTL 里非常漂亮的无锁跨时钟存储转发设计。
3. **Vivado XDC/Tcl 约束解析 (`syn/vivado/taxi_axis_async_fifo.tcl`)**：
   - 为什么要专门写 scoped Tcl 而不是依赖工具全局 `set_false_path`？因为对多比特 Gray 码同步链如果简单 `set_false_path`，布线器可能让不同 bit 走线延迟差好几个周期，造成采样时刻多 bit 同时跳变（失去 Gray 码单 bit 跳变免疫亚稳态的性质）！
   - 因此 `.tcl` 获取读写时钟周期 `$write_clk_period` / `$read_clk_period` 后，对 Gray 码跨时钟寄存器施加 **`set_max_delay -from ... -to ... -datapath_only <period>`**（限制最大偏移不超过 1 个源/目的周期）及 `set_bus_skew`，同时对同步链触发器打上 `ASYNC_REG TRUE` 属性让布局器把同步级触发器紧紧放在同一个 Slice 邻近位置。
   - ⚠️ 注意：该 `.tcl` 第 72/77 行对 `status_sync_regs` 存在 `sync[123]` 与周期变量混用的小疏漏，使用前务必对照 §9 勘误核对。

---

## §5 位宽转换与跨时钟适配器

### 5.1 [taxi_axis_adapter.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_adapter.sv)（290 行）

按输入接口 `S_BYTE_LANES` 与输出接口 `M_BYTE_LANES` 的大小比值在编译期生成三条完全独立的电路：

| 分支 | 条件 | 数据通路核心难点 |
|---|---|---|
| `bypass` | `S_BYTE_LANES == M_BYTE_LANES` | 零周期直连透传 |
| `upsize` | `M_BYTE_LANES > S_BYTE_LANES` | 将多个连续窄拍逐段填入宽寄存器 `temp_tdata_reg[cycle_reg]`：遇到普通满拍自然凑齐发出；一旦某窄拍提前拉高 **`tlast == 1`**，必须**立刻中断凑满过程并提前发出宽拍**，同时把未填充高位字节的 `tkeep` 全清 0，保证包尾零多余字节！ |
| `downsize` | `M_BYTE_LANES < S_BYTE_LANES` | 锁存 1 拍宽数据后逐段索引切片输出：若开启 `KEEP_EN`，必须检测剩余高位段是否全为无效字节（即后续 segment 的 `tkeep == '0`），**提前结束切片循环并在最后一块有效段准确挂上 `m_axis.tlast`**，不能多吐出空包尾拍！ |

> 约束前提：`taxi_axis_adapter.sv` 默认假设宽窄字节道为整数倍关系（见 §9 缺少整除 `$fatal` 检查提醒），且每字节长度 `S_BYTE_W == M_BYTE_W`（常见同为 8 bit）。

### 5.2 [taxi_axis_fifo_adapter.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo_adapter.sv)（228 行）与 [taxi_axis_async_fifo_adapter.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo_adapter.sv)（244 行）

这两个封装解决了一个经典的系统级问题：**如果既要跨位宽（如 64b ↔ 512b），又要做 FIFO（含可选异步 CDC），Adapter 应该放 FIFO 前还是 FIFO 后？**

`fifo_adapter` 与 `async_fifo_adapter` 自动替你做出最优结构选择 —— **永远把 FIFO 放在宽总线（wider bus）那一侧**：

```
窄进宽出 (Upsize):   s_axis (窄) ──▶ [ Adapter (upsize) ] ──▶ [ (Async) FIFO (宽) ] ──▶ m_axis (宽)
宽进窄出 (Downsize): s_axis (宽) ──▶ [ (Async) FIFO (宽) ] ──▶ [ Adapter (downsize) ] ──▶ m_axis (窄)
```

- **为什么要让 FIFO 永远吃宽口？**
  1. 跨时钟或低频宽总线处理场景下，宽侧频率可以低至窄侧的 `1/N`，FIFO 更容易满足时序收敛；
  2. 同一字节容量下宽 FIFO 的地址深度只有窄 FIFO 的 `1/N`，地址计数器、Gray 码位宽和比较器逻辑都更瘦身；
  3. 配合 `FRAME_FIFO` 时，宽侧写入更容易跑在最高吞吐效率下，Adapter 无需在非完整字边界上跟异步时钟打交道。

---

## §6 多路复用、仲裁与交叉交换家族

| 模块 | 行数 | 拓扑 | 路由控制机制 | 关键特性与注意 |
|---|---|---|---|---|
| [taxi_axis_mux.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_mux.sv) | 271 | $S \to 1$ | 外部指定 `select` + `enable` | 纯受控切道，`select` 在无活跃传输或包结束后切换；支持 `UPDATE_TID` 用端口号覆写或拼接 `tid`；含 `select` 锁包逻辑防止包半截切换撕裂（注意 §9 的 `LAST_EN` 细节） |
| [taxi_axis_arb_mux.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_arb_mux.sv) | 310 | $S \to 1$ | 内置 `taxi_arbiter` + `taxi_penc` | 最常用的流合并器！核心参数：**`ARB_ROUND_ROBIN`**（`1` 轮询 / `0` 固定优先）、`ARB_LSB_HIGH_PRIO`、`ARB_BLOCK`（默认按 `tlast` 锁定整包，确保多通道绝不交错撕裂），同样支持 `UPDATE_TID` |
| [taxi_axis_demux.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_demux.sv) | 304 | $1 \to M$ | 外部 `select` / `enable` 或 `drop` | 将一路按端口切换分发到多路，包进行中锁死当前出口避免中途切流；`drop` 置高时原地吃掉当前输入并拉高 `s_axis.tready` |
| [taxi_axis_switch.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_switch.sv) | 371 | $S \times M$ | **`TDEST_ROUTE`** + `M_BASE`/`M_TOP` / `AUTO_ADDR` + `M_CONNECT` | 完整交叉开关矩阵：S 侧按 `tdest` 范围译码出目标 `M`（支持 `DROP_ERROR` 处理越界目标）并发起请求；每个 M 侧独立例化 `taxi_arbiter` 仲裁与 `tlast` 锁包，两端可配 `S_REG_TYPE`/`M_REG_TYPE`。<br>🚨 **部署前必看 §9：本文件存在 `M_REG_TYPE` 被错传、unmatched drop 死锁及漏连 `tstrb` 等上游 Bug！** |
| [taxi_axis_broadcast.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_broadcast.sv) | 179 | $1 \to M$ | 一对多无条件镜像复制 | **精准的独立分支完成 Mask 同步**：内部为所有 `M_COUNT` 个输出维护一份全局共享 payload 寄存器和逐位独立的 `m_axis_tvalid_reg`（初始化为全 `1`）。哪个下游接口 `tready` 为高先拉走，就**只清掉对应的那 1 bit valid**（`m_axis_tvalid_next = m_axis_tvalid_reg & ~m_axis_tready`，见 `taxi_axis_broadcast.sv:106,110,119`），防止快分支重复吃同一个 beat；直到 `(m_axis_tready & m_axis_tvalid) == m_axis_tvalid`（全部分支都已握完手），才允许输入端装载下一拍新数据！ |

> ✅ 纠正旧版文档对 `taxi_axis_broadcast` 的笔误：旧版写成了“仅当 `m_axis_tvalid_next == 0`”，但实际完成整拍向下一拍推进的条件由 `(m_axis_tready & m_axis_tvalid) == m_axis_tvalid`（结合未完成端口掩码消除 `m_axis_tvalid_reg & ~m_axis_tready`）控制，保证即使快慢分支速率相差很大也不会丢拍或重复发拍。

---

## §7 帧级变形与 COBS 编解码家族

### 7.1 [taxi_axis_concat.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_concat.sv)（407 行）：任意字节数零缝隙拼接

把 `S_COUNT` 条输入端口上的独立帧按顺序前后无缝**拼接成一条大帧**（比如把第 0 路的 MAC/IP 协议头包和第 1 路的变长应用数据 payload 包无缝粘成单帧发送，仅在第 `S_COUNT-1` 路的 `tlast` 且最后一拍数据走完时拉高 `m_axis.tlast=1`）。

- **难点在于“非总线位宽整倍数的包尾偏移对齐”**：假设总线宽 64 bit（`8` 字节），输入端口 0 的包总长 14 字节（最后 1 拍 `tkeep = 8'b0011_1111`，只有 6 字节有效，留下 `2` 字节空位）。进入输入端口 1 时，端口 1 的首字节**不能从 byte lane 0 输出，而必须左移 6 字节无缝贴进前一帧残留的那 2 字节空位里**，跨两拍组装后再持续按新对齐偏移量移位拼接！
- **`concat` 内部自带一套移位缓冲（shift/align register）+ 首尾合并 FSM**，支持端口级动态对齐，甚至允许部分输入为空包或任意有效 `tkeep` 组合。

### 7.2 [taxi_axis_pad.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_pad.sv)（302 行）：最小包长自动补零

用于满足物理链路最小帧长约束（典型场景：以太网 MAC 送信要求去掉 FCS 至少 60 字节，不足部分全填 `0x00`）。

1. **极其关键的参数与端口编码细节（必须看清！）**：
   控制端口 **`cfg_min_pkt_len`（或等价最小长度配置信号）是 0-based 计数，表示 `最小字节数 - 1`**！这一点已在官方 testbench [test_taxi_axis_pad.py](file:///home/chenye/learning/taxi/src/axis/tb/taxi_axis_pad/test_taxi_axis_pad.py#L40) 中明确验证（60 字节最小包长传入的是 `60 - 1 = 59`）。直接按 `60` 传就会多补 1 个字节变成 61 字节。
2. **零周期前向透传 + 尾拍劫持补零 FSM**：
   - 包数据正常到来且字节计数尚未结束时，数据可以低延迟经过；
   - 一旦检测到上游送出 **`s_axis.tlast == 1`**，模块立刻比对当前累计字节数是否已经达到目标最小包长：
     - **已达标**：直接透传该拍及 `tlast=1`；
     - **未达标**：**临时屏蔽/扣住这拍的 `tlast`（先将剩余空余 lane 用 `0` 补满并点亮对应 `tkeep`）**，随后进入 Padding 状态一拍一拍地吐出全 `0` 字节同时递减剩余待补字节计数器，直到最后一拍才把补出的有效 `tkeep` 与 `m_axis.tlast=1` 一并放出（支持 `UNDERFLOW_DROP_EN` 等配置控制特殊欠载/空包行为）。

### 7.3 [taxi_axis_cobs_encode.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_cobs_encode.sv)（471 行）与 [taxi_axis_cobs_decode.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_cobs_decode.sv)（322 行）

**COBS（Consistent Overhead Byte Stuffing）** 协议把任意二进制包里的所有 `0x00` 字节消除掉，从而可以把真实的 `0x00` 专留作物理链路最可靠的**硬件级包分隔符**（Packet Framing，哪怕链路丢字重同步也绝对明确）。

| 模块 | 内部结构差异 | 算法与硬件直觉 |
|---|---|---|
| **`taxi_axis_cobs_encode`** (471L) | **必须依赖 `taxi_axis_fifo.sv`**（见 `taxi_axis_cobs_encode.f`） | **为什么编码必须用 FIFO？** 因为 COBS 每段段头（Overhead/Code Byte，1 字节）的值等于“从自己往后数几个字节才撞见下一个 `0x00`（或到达包尾 / 满 254 个非零字节即插 `0xFF`）”。**在遇到 `0x00` 之前，编码器根本无法预知这一段的第 1 个字节应该填几！** 所以编码器只能先把输入流里连续的字节**先写入内部 `taxi_axis_fifo` 攒着同时计数器 `+1`**；等终于遇到 `0x00`、数满 254、或收到 `tlast`，再立刻向输出发 `code_byte`，随后把刚才攒进 FIFO 的这一小段纯非零字节原封不动排干，循环往复（支持 `APPEND_ZERO` 在每帧结束追加真实 `0x00` 分隔符）。 |
| **`taxi_axis_cobs_decode`** (322L) | **纯流式在线状态机，无需 FIFO！** | 解码正相反：**段头永远跑在前面**。收到第 1 个非零字节就是本段距离计数器 `cnt`，接下来每收 1 字节就把 `cnt--` 直传输出，等 `cnt` 减到 `0` 时（若上一个段头不是 `0xFF`），原地插入还原回一个 `0x00` 并把紧接着的字节重新加载成下一段 `cnt`。若解码中途意外提前碰到物理 `0x00` 定界符或包中断，直接触发帧错误标志并经 `tuser` 上报！ |

---

## §8 共享原语与 `.f` 文件清单依赖体系

`src/axis/rtl/` 下共有 7 个 `.f` 文件清单，把模块自身以及跨子目录依赖的底层基础原语组织在一起（部分工具脚本按工程顶层目录约定使用 `../lib/taxi/src/...` 相对路径，集成到独立工程时请注意按实际库路径映射）：

| `.f` 文件名 | 直接包含的 AXIS RTL | 引用的共享基础库模块（`prim` / `sync`） |
|---|---|---|
| `taxi_axis_pipeline_register.f` | `taxi_axis_pipeline_register.sv`, `taxi_axis_register.sv`, `taxi_axis_if.sv` | 无 |
| `taxi_axis_fifo_adapter.f` | `taxi_axis_fifo_adapter.sv`, `taxi_axis_fifo.sv`, `taxi_axis_adapter.sv`, `taxi_axis_if.sv` | 无 |
| `taxi_axis_async_fifo.f` | `taxi_axis_async_fifo.sv`, `taxi_axis_if.sv` | `src/sync/rtl/taxi_sync_reset.sv` (46L)、`src/sync/rtl/taxi_sync_signal.sv` (46L) |
| `taxi_axis_async_fifo_adapter.f` | `taxi_axis_async_fifo_adapter.sv`, `taxi_axis_adapter.sv` + `taxi_axis_async_fifo.f` | 同上（传递依赖 `sync`） |
| `taxi_axis_arb_mux.f` | `taxi_axis_arb_mux.sv`, `taxi_axis_if.sv` | `src/prim/rtl/taxi_arbiter.sv` (155L)、`src/prim/rtl/taxi_penc.sv` (76L) |
| `taxi_axis_switch.f` | `taxi_axis_switch.sv`, `taxi_axis_register.sv`, `taxi_axis_if.sv` | `src/prim/rtl/taxi_arbiter.sv` (155L)、`src/prim/rtl/taxi_penc.sv` (76L) |
| `taxi_axis_cobs_encode.f` | `taxi_axis_cobs_encode.sv`, `taxi_axis_fifo.sv`, `taxi_axis_if.sv` | 无 |

**关于两个 `prim` 核心模块**（同样也被 `src/axi` crossbar/interconnect 大量复用）：
- [taxi_penc.sv](file:///home/chenye/learning/taxi/src/prim/rtl/taxi_penc.sv)（76 行）：可参数化高速优先级编码器（输出独热 `onehot`、二进制索引 `enc` 及全零无输入判定 `none`）。
- [taxi_arbiter.sv](file:///home/chenye/learning/taxi/src/prim/rtl/taxi_arbiter.sv)（155 行）：支持 `ARB_ROUND_ROBIN`（基于上次授权结果屏蔽高位生成两套并行的优先级编码，从而在零停顿下完成 O(1) 轮询指针推进）、`ARB_BLOCK` / `ARB_BLOCK_ACK`（由外设用 `ack` 或撤销 `req` 显式放锁，撑起整个 `arb_mux`/`switch`/`crossbar` 的多拍包级锁定）。

---

## §9 上游 RTL 与 Tcl 已确认勘误清单（必读）

> 说明：以下所有问题均通过逐行审计源码或实测确认，为了保持上游库原汁原味并未改动 `.sv` 源码；当你把 `taxi/src/axis` 用于实际项目集成时，请逐项对照规避！

### 9.1 高危缺陷：`taxi_axis_switch.sv` 的三大陷阱

1. **M 端寄存器类型参数错接（[taxi_axis_switch.sv:350](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_switch.sv#L350)）**：
   输出端例化 `taxi_axis_register` 时写成了 `.REG_TYPE(S_REG_TYPE)` 而非 `M_REG_TYPE`！结果是顶层传入的 **`M_REG_TYPE` 参数完全不起作用**，输出端永远被迫套用输入端的寄存器类型。
2. **未命中路由时 `drop` 通道反卡死（[taxi_axis_switch.sv:215-216, 260](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_switch.sv#L215-L260)）**：
   当 S 口收到的包地址/目的地未命中任何区域或 `M_CONNECT` 断开且配置抛弃时，译码状态设 `select_valid_next = 0, drop_next = 1`；但数据通道的 ready 驱动是 `assign int_axis.tready = (int_axis_tready[select_reg][m] || drop_reg) && select_valid_reg;`。一旦 `select_valid_reg == 0`，括号外的 **`&& select_valid_reg` 会把整个 `tready` 强行拉死成 `0`** —— 非但没有成功吃掉抛弃错包，反而直接把上游永远卡死！
3. **`tstrb` 未参与路由 + 非数组风格下标缺失 + 复位遗漏**：
   - `tstrb` 在 switch 内部从输入到内部通道再到输出全程未布线（开启 `STRB_EN=1` 时信息丢失）；
   - 多处参数查询写成 `m_axis.DATA_W` / `m_axis.KEEP_W` / `s_axis.DATA_W` 漏掉了接口数组下标 `[0]`（如 L87、L90、L153-163、L269-279；Verilator 5.050 宽容通过，部分严格商用综合/仿真器会报错）；
   - L241-243 `if (rst)` 未显式复位 `drop_reg`；`frame_reg` 声明未实际使用。

### 9.2 中危：`tstrb` 被 `tkeep` 静默覆盖（仅 `STRB_EN=1` 且传稀疏 strobe 时踩中）

以下三处源码直接把 `tkeep` 连给了 `tstrb` 通道（若你的设计只用 `tkeep` 而 `STRB_EN=0`，不受影响；若同时开了 `STRB_EN=1` 并区分 null byte 与 position byte，数据属性会错乱）：
- [taxi_axis_register.sv:92, 193, 243](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_register.sv#L92)：bypass / output 寄存器路径把 `s_axis.tkeep` / `m_axis.tkeep` 错赋给 `m_axis.tstrb`；`REG_TYPE=1` 在 L193 组合路径也存在同样串线。
- [taxi_axis_fifo.sv:182](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo.sv#L182)：`if (STRB_EN) assign mem_wr_data[STRB_OFFSET +: KEEP_W] = s_axis.tkeep;` —— 写进存储阵列的 `tstrb` 槽位的竟然是 `s_axis.tkeep`！
- [taxi_axis_async_fifo.sv:759](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo.sv#L759)：`output_fifo` 输出赋值使用了 `m_axis_tkeep_reg` 而不是 `m_axis_tstrb_reg`。

### 9.3 中危：异步 FIFO 跨时钟与 Vivado Tcl 约束瑕疵

- [taxi_axis_async_fifo.sv:576-578](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo.sv#L576-L578)：当 `FRAME_FIFO=1` 且仅 `m_rst_sync` 复位时，清零了 `wr_ptr_gray_sync1_reg` 却漏清 `wr_ptr_commit_sync_reg`；如果工程里只对单侧单独脉冲复位而不同步重启双侧，读侧会读到残留旧提交指针。另 L25/L32 定义的 `FIFO_RAMSTYLE` 与 `OUTPUT_FIFO_RAMSTYLE` 参数未在内部声明处绑定综合属性（如 `(* ram_style = ... *)`）。
- [taxi_axis_async_fifo.tcl:72, 77](file:///home/chenye/learning/taxi/src/axis/syn/vivado/taxi_axis_async_fifo.tcl#L72-L77)：`status_sync_regs` 使用正则 `sync[123]` 匹配同步级，误把发射时钟域 `s_clk` 的第 1 级源寄存器 `sync1` 也标成了 `ASYNC_REG TRUE`；并且第 77 行写方向状态同步 `set_max_delay` 约束误用了 `$read_clk_period` 而不是 `$write_clk_period`。

### 9.4 低危：`LAST_EN=0`、`adapter` 非整除、`MARK_WHEN_FULL` 与 `PAUSE` 边界

| 文件与行号 | 具体表现与触发条件 |
|---|---|
| [taxi_axis_adapter.sv:218](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_adapter.sv#L218) / [mux.sv:192](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_mux.sv#L192) / [demux.sv:222](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_demux.sv#L222) | `m_axis.tlast` 未用 `LAST_EN ? ... : 1'b1` 门控，若接口设 `LAST_EN=0` 时输出 `tlast` 行为未归一化；`adapter` 还缺少 `M_BYTE_LANES % S_BYTE_LANES == 0`（或反向整除）的编译期 `$fatal` 拦截（配非 2 的幂次或非整数比时会悄然错位）。 |
| [taxi_axis_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo.sv) / [async_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo.sv) | 开启 `MARK_WHEN_FULL` 时的参数 `$fatal` 仅检查了 `m_axis.USER_EN` 而没有同时检查 `s_axis.USER_EN`（内部 `USER_EN` 依赖两者相与，如果忘了开 `s_axis.USER_EN` 则错误标记会静默消失）。 |
| `fifo` / `async_fifo` (`PAUSE_EN=1, FRAME_PAUSE=0`) | 开启逐拍暂停而非整帧暂停时，若下游未就绪时突然拉高 `pause`，可能违背“已拉高 `tvalid` 不能在未握手前撤销”的 AXI-Stream 规则，导致部分严格总线监测器（如 cocotbext-axi）报错；需严格协议合规则请设 **`FRAME_PAUSE = 1`**（整包结束后再挂起下一包 `tvalid`）。 |

---

## §10 动手实验与 FST 波形对照

确保终端当前在 `/home/chenye/learning/taxi` 且 `PATH` 包含 `~/.local/bin` 与 `.venv/bin`。

### 实验一：`taxi_axis_register` 三种 `REG_TYPE` 实操与波形对比

```bash
# 分别跑通 bypass (8-0) / simple (8-1) / skid (8-2)
.venv/bin/pytest src/axis/tb/taxi_axis_register/test_taxi_axis_register.py -k "8-0 or 8-1 or 8-2" -v

# 生成 8-2 (或其它参数组合) 的 FST 波形观测
cd src/axis/tb/taxi_axis_register
make SIM=verilator WAVES=1
gtkwave dump.fst   # 或 surfer dump.fst
```

**波形观察清单**：
1. 对比 `REG_TYPE=1` 与 `REG_TYPE=2` 在无反压背靠背发送时 `s_axis_tready` 与 `m_axis_tvalid` 波形：`REG_TYPE=1` 必然呈方波交替（50% 占空比），而 `REG_TYPE=2` 可以持续保持 `1` 全速传输；
2. 人工找到某段 `m_axis_tready` 突降为 `0` 的拍子，观察 `REG_TYPE=2` 如何在下一拍把多收来的那个 beat 存入 `temp_m_axis_tdata_reg`，并在 `m_axis_tready` 拉高回补时零气泡无缝接力输出。

### 实验二：`taxi_axis_fifo` 与 `FRAME_FIFO` 实测

```bash
.venv/bin/pytest src/axis/tb/taxi_axis_fifo/test_taxi_axis_fifo.py -k "8-1-0-0-0-0-0-0" -v
```

在 `test_taxi_axis_fifo.py` 中用 `--collect-only -q` 找出 `frame_fifo=1` / `drop_when_full=1` 对应用例的 ID 单独重跑并抓取 `WAVES=1`，观察 `wr_ptr_reg` 已经前进数拍、发生溢出后一拍直接回弹对齐 `wr_ptr_commit_reg` 的全过程。

### 实验三：`taxi_axis_switch` 4×4 矩阵验证与问题定位体验

```bash
.venv/bin/pytest src/axis/tb/taxi_axis_switch/test_taxi_axis_switch.py -k "4-4-8" -v
```

然后打开 [taxi_axis_switch.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_switch.sv#L215-L355) 对照 §9.1 逐行检查：
1. L350 的 `.REG_TYPE(S_REG_TYPE)` 为什么只有当测试参数恰巧让 `S_REG_TYPE == M_REG_TYPE` 或测试配置恰好没撞到不同寄存器类型时才不会暴露？
2. 打开 `src/axis/tb/taxi_axis_switch/test_taxi_axis_switch.py`，看官方 pytest 参数是如何避开 `DROP` 和异构 `REG_TYPE` 组合的 —— 这和 `src/axi` README_DEEP_DIVE §11.7 讲的“测试绿灯不代表未覆盖分支没 bug”完全互为印证！

### 实验四：`taxi_axis_pad` 与 `taxi_axis_cobs` 算法实测

```bash
# 收集并运行 pad 与 cobs_encode / cobs_decode 测试
.venv/bin/pytest src/axis/tb/taxi_axis_pad/test_taxi_axis_pad.py --collect-only -q
.venv/bin/pytest src/axis/tb/taxi_axis_cobs_encode/test_taxi_axis_cobs_encode.py --collect-only -q
.venv/bin/pytest src/axis/tb/taxi_axis_cobs_decode/test_taxi_axis_cobs_decode.py --collect-only -q
```

结合实验阅读 [test_taxi_axis_pad.py](file:///home/chenye/learning/taxi/src/axis/tb/taxi_axis_pad/test_taxi_axis_pad.py#L40) 验证 `cfg_min_pkt_len = min_len - 1` 的设定，并在波形中对照 `cobs_encode` 先写 FIFO 后吐 code byte、`cobs_decode` 在线倒计时插入 `0x00` 的完全不同微架构。

---

## 附录 A：全量模块与测试总表

`src/axis/rtl/` 共 **21 个 `.sv`（5,979 行）**、**7 个 `.f` 清单**、**1 个 Vivado `.tcl`**、**17 个 `tb/` 验证目录**：

| 分组 | RTL 文件（行数） | 测试目录（`src/axis/tb/`） | 核心依赖 |
|---|---|---|---|
| **接口/端接** | [taxi_axis_if.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_if.sv) (82)<br>[taxi_axis_tie.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_tie.sv) (64)<br>[taxi_axis_null_src.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_null_src.sv) (37)<br>[taxi_axis_null_snk.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_null_snk.sv) (30) | —（无独立 TB） | 无 |
| **寄存器/流水** | [taxi_axis_register.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_register.sv) (256)<br>[taxi_axis_pipeline_register.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_pipeline_register.sv) (119)<br>[taxi_axis_pipeline_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_pipeline_fifo.sv) (235) | `taxi_axis_register`<br>`taxi_axis_pipeline_register`<br>`taxi_axis_pipeline_fifo` | `pipeline_register` 复用 `register`（见 `.f`） |
| **FIFO** | [taxi_axis_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo.sv) (566)<br>[taxi_axis_async_fifo.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo.sv) (891)<br>[taxi_axis_async_fifo.tcl](file:///home/chenye/learning/taxi/src/axis/syn/vivado/taxi_axis_async_fifo.tcl) (80) | `taxi_axis_fifo`<br>`taxi_axis_async_fifo` | `async_fifo` 依赖 `taxi_sync_reset` + `taxi_sync_signal` |
| **位宽适配** | [taxi_axis_adapter.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_adapter.sv) (290)<br>[taxi_axis_fifo_adapter.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_fifo_adapter.sv) (228)<br>[taxi_axis_async_fifo_adapter.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_async_fifo_adapter.sv) (244) | `taxi_axis_adapter`<br>`taxi_axis_fifo_adapter`<br>`taxi_axis_async_fifo_adapter` | 组合 `adapter` + `fifo` / `async_fifo` |
| **路由/交换** | [taxi_axis_mux.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_mux.sv) (271)<br>[taxi_axis_arb_mux.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_arb_mux.sv) (310)<br>[taxi_axis_demux.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_demux.sv) (304)<br>[taxi_axis_switch.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_switch.sv) (371)<br>[taxi_axis_broadcast.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_broadcast.sv) (179) | `taxi_axis_mux`<br>`taxi_axis_arb_mux`<br>`taxi_axis_demux`<br>`taxi_axis_switch`<br>`taxi_axis_broadcast` | `arb_mux`、`switch` 依赖 `taxi_arbiter` + `taxi_penc`；`switch` 复用 `register` |
| **帧变形/编码** | [taxi_axis_concat.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_concat.sv) (407)<br>[taxi_axis_pad.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_pad.sv) (302)<br>[taxi_axis_cobs_encode.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_cobs_encode.sv) (471)<br>[taxi_axis_cobs_decode.sv](file:///home/chenye/learning/taxi/src/axis/rtl/taxi_axis_cobs_decode.sv) (322) | `taxi_axis_concat`<br>`taxi_axis_pad`<br>`taxi_axis_cobs_encode`<br>`taxi_axis_cobs_decode` | `cobs_encode` 依赖 `taxi_axis_fifo` |

---

## 附录 B：与 AXI4 (`src/axi`) 设计模式对照

如果你同时在学习 [README_DEEP_DIVE.md](file:///home/chenye/learning/taxi/src/axi/README_DEEP_DIVE.md)，可以快速建立两者的横向映射：

| 设计模式 / 概念 | 在 AXI4 (`src/axi`) 中的体现 | 在 AXI4-Stream (`src/axis`) 中的体现 |
|---|---|---|
| **Skid Buffer** | `taxi_axi_register(_wr/_rd)` 各通道独立配置 `REG_TYPE=0/1/2` | `taxi_axis_register` 单流配置 `REG_TYPE=0/1/2`（`REG_TYPE=2` = 2 槽 100% 吞吐） |
| **位宽适配** | 需结合 `awsize`/`awlen`/`awcache[1]` 拆合突发及返回最差 `bresp`/`rresp` | `taxi_axis_adapter` 无地址突发概念，专攻 `tkeep` 稀疏字节段、`upsize` 早到 `tlast` 与 `downsize` 空段剥离 |
| **全连接交换** | `taxi_axi_crossbar` 靠 `S_ID_W` 拼接与 `M_ISSUE` 实现乱序并发返回 | `taxi_axis_switch` 无应答回程通道，重点是按 `tdest` 译码、目标端 `taxi_arbiter` 锁包仲裁 |
| **端接工具** | `taxi_axi_tie_*` / `taxi_axil_tie_*`（从口需合理返回 DECERR） | `taxi_axis_tie` / `taxi_axis_null_src` / `taxi_axis_null_snk`（单向无应答） |
| **跨层次引用隐患** | 有 11 处 `s_axi.`/`m_axi.`/`m_axil.` 漏后缀隐式跨层引用 | **0 处**，但有 §9 所示的 `switch`/`tstrb`/`.tcl` 功能类缺陷 |
