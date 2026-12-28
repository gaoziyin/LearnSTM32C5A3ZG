# 第 17 章：双路 FDCAN 总线协议（经典 CAN 2.0B 与 CAN-FD BRS）

> **本章定位**：全面掌握 STM32C5A3ZGT6 片内 **双路 FDCAN（FDCAN1 + FDCAN2）** 的控制器架构、位定时（Nominal + Data Phase BRS）精确计算、共享 Message RAM 硬件过滤器与 FIFO 管理，搭建 **分裂 120 Ω 终端（Split Termination）** 物理层电路，并通过 **双路物理环回 + 产线节点 FCT 诊断** 验证经典 CAN 2.0B 与 2~5 Mbps CAN-FD 零丢帧通信。
>
> **硬件基准**：严格遵循 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)（DS15137 / RM0522 / UM3616）及 [01-开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。下位机采用 **C (STM32CubeC5 HAL2)**，上位机采用 **C# / .NET 8+**。

---

## 1. 设计概念

### 1.1 为什么工业与汽车电子离不开 FDCAN？
与 UART/SPI/I2C 不同，**CAN（Controller Area Network）** 是一种具备**差分抗干扰、非破坏性逐位仲裁（CSMA/CR）、硬件 CRC 与自动故障隔离（Error Passive / Bus-Off）**能力的多主现场总线。在强电磁干扰（EMI）的电机驱动、BMS 电池管理与工业 PLC 环境中，传统单端串口极易误码，而差分 CAN 总线可在数十米线缆下稳定运行。

**STM32C5A3ZGT6** 内置 **2 路独立的 Bosch M_CAN 架构 FDCAN 控制器（FDCAN1 与 FDCAN2）**，完整兼容：
- **经典 CAN 2.0A/2.0B**：11 位标准 ID / 29 位扩展 ID，最高 1 Mbps，单帧数据区最大 **8 字节**。
- **CAN-FD（Flexible Data-Rate，ISO 11898-1:2015）**：
  1. **可变比特率（BRS, Bit Rate Switch）**：仲裁段保持低速稳健（如 **500 kbps**），进入数据段后硬件瞬时切换至高速（如 **2 Mbps ~ 5 Mbps**），结束 CRC 后自动切回仲裁速率。
  2. **超长数据载荷**：单帧 DLC 最大支持 **64 字节**（`DLC=9..15` 映射为 `12/16/20/24/32/48/64 B`），大幅减少协议分包开销，有效吞吐量提升 6~8 倍。
  3. **更强硬件校验**：17 位（≤16 B）或 21 位（>16 B）CRC 校验并计入填充位计数（Stuff Bit Count）。

### 1.2 FDCAN 核心架构与关键机制
1. **独立内核时钟（`FDCAN_CK`）**：STM32C5 的 FDCAN 内核时钟可由 `HSE`（板载 48 MHz）或 `PLL` 分频提供（典型 **48 MHz** 或 **80 MHz**，`[具体时钟源 mux 请以 RM0522 RCC 章节核对]`）。**强烈建议时钟源必须来自外部石英晶振 HSE（或其 PLL），严禁使用温漂大的 HSI 跑 CAN-FD 2~5 Mbps**，否则采样点偏移会引发大量格式错误（Form Error）。
2. **专用 Message RAM**：STM32C5 FDCAN 控制器使用片上专用静态 Message RAM 存放标准/扩展滤波器、Rx FIFO0 / Rx FIFO1、Tx Event FIFO 与 Tx FIFO/Queue（无需软件手工搬运每个寄存器）。双路 FDCAN 各自拥有独立的 Message RAM 分区。
3. **硬件滤波器与零 CPU 负担**：通过配置标准 ID 滤波器（Range 范围 / Dual 双 ID / Classic 掩码模式），可直接在硬件层丢弃无关总线报文，仅将目标 FCT 诊断 ID 路由至 `RX_FIFO0`（高优指令）或 `RX_FIFO1`（周期遥测）。
4. **收发器延时补偿（TDC, Transceiver Delay Compensation）**：当 CAN-FD 数据段速率 ≥ 2 Mbps 时，位时间短至 `200 ns ~ 500 ns`，而外部 CAN 收发器环路延时（`t_LOOP`）可达 `100 ~ 250 ns`，必须开启 FDCAN 硬件 TDC 自动测量 `TXD -> BUS -> RXD` 延时并偏移次级采样点（SSP）。
5. **错误状态机与 Bus-Off 自恢复**：控制器内部维护 `TEC`（发送错误计数器）与 `REC`（接收错误计数器）。当总线上出现短路或波特率失配导致 `TEC > 255` 时进入 **Bus-Off** 状态自动离线以防拖垮全网；固件应通过 Protocol Status 中断监测 Bus-Off 并按策略受控恢复。

---

## 2. 使用场景

| 应用领域 | 典型工程场景 | FDCAN 核心优势体现 |
| :--- | :--- | :--- |
| **汽车/工业 PCB FCT 治具** | **双路自检 + DUT CAN 节点全自动诊断**（如 [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)） | 利用板载 FDCAN1 对发 FDCAN2 验证治具自身收发器完好，再切入 DUT 进行 500k/2M BRS 握手、错误帧注入与波特率容差测试 |
| **电机与执行器高速遥测** | **1 kHz FOC 实时波形上传与多轴同步控制**（如 [Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)） | 单帧 64 字节 CAN-FD 在 2~5 Mbps 下仅需约 150~300 µs，一次打包三相电流、角度、转速与状态字 |
| **新能源 BMS / 储能柜** | 主控板与数十块从控采样板菊花链通信 | 差分抗共模噪声、硬件过滤只接收本组电芯 ID、自动重传与故障隔离 |
| **产线网关与协议桥接** | PC 通过 USB/VCP 下发统一 FCT 指令，由 NUCLEO-C5A3ZG 桥接为 CAN-FD 报文下发至被测 ECU | 利用 STM32C5 144 MHz 算力实现毫秒级协议转换与 Bus-Off 监控统计 |

---

## 3. 原理图

### 3.1 双路 FDCAN 硬件互连与协议状态架构

```mermaid
flowchart LR
    subgraph MCU["STM32C5A3ZGT6 (144 MHz, HSE 48 MHz)"]
        CLK["HSE 48 MHz / PLL -> FDCAN_CK (48 MHz)"]
        subgraph CAN1["FDCAN1 控制器"]
            F1["Message RAM: 滤波器 / RxFIFO0 / TxFIFO"]
            TDC1["位定时 + BRS + TDC 延时补偿"]
        end
        subgraph CAN2["FDCAN2 控制器"]
            F2["Message RAM: 滤波器 / RxFIFO0 / TxFIFO"]
            TDC2["位定时 + BRS + TDC 延时补偿"]
        end
        PROTO["统一 FCT 协议分发器 (SCPI + Binary TLV)"]
        VCP["ST-LINK VCP / USB CDC"]
    end

    subgraph PHY["外置 3.3V CAN-FD 物理层"]
        XCVR1["TJA1051T/3 #1 (5 Mbps, VIO=3.3V)"]
        XCVR2["TJA1051T/3 #2 (5 Mbps, VIO=3.3V)"]
        TERM["自制分裂 120 Ohm 终端 + 故障注入开关"]
    end

    subgraph EXT["外部对象"]
        DUT["被测板 DUT CAN 节点 (可选接入)"]
        PC["PC 上位机 (C# / .NET 8+ FctCanTester)"]
    end

    CLK --> CAN1
    CLK --> CAN2
    CAN1 <--> XCVR1
    CAN2 <--> XCVR2
    XCVR1 <--> TERM
    XCVR2 <--> TERM
    TERM <--> DUT
    PROTO <--> CAN1
    PROTO <--> CAN2
    PROTO <--> VCP
    VCP <--> PC
```

### 3.2 CAN-FD 帧结构与 BRS 速率切换时序

```mermaid
sequenceDiagram
    participant N1 as FDCAN1 (发送节点/治具主站)
    participant BUS as 差分总线 CANH / CANL
    participant N2 as FDCAN2 (接收节点/DUT)

    Note over N1,N2: 仲裁段 (Nominal: 500 kbps, 强抗干扰逐位仲裁)
    N1->>BUS: SOF + 11-bit ID (0x123) + FDF=1 + BRS=1
    BUS->>N2: 硬件滤波器命中 (ID 0x123 -> RxFIFO0)
    Note over N1,N2: 硬件在 BRS 位采样点瞬时切换至 2 Mbps (启用 TDC)
    N1->>BUS: ESI + DLC=15 (64 Bytes Payload) + 21-bit CRC
    BUS->>N2: 高速接收 64 字节 + 校验 CRC21
    Note over N1,N2: CRC Delimiter 切回 500 kbps
    N2-->>BUS: ACK 显性位应答
    BUS-->>N1: Tx 确认完成 (TEC 清零倾向)
```

---

## 4. 电路图

### 4.1 双路 FDCAN + 分裂 120 Ω 终端（Split Termination）与 ESD 防护电路

> **核心电气陷阱警告**：
> 1. 绝不可把两路 MCU 的 `FDCAN_TX` 与 `FDCAN_RX` 直接交叉短接！CAN 协议要求发送器在发送显性位（`0`）的同时能回读自身总线电平以完成仲裁，必须经过 **CAN 收发器** 或**开漏显性合成二极管电路**；真实高速 CAN-FD（2~5 Mbps）**必须使用支持 5 Mbps 与 `VIO = 3.3 V` 的收发器（如 `TJA1051T/3` 或 `TCAN1042`）**。
> 2. 老旧的 `TJA1050` / `MCP2551` 不仅仅支持 1 Mbps，而且 `RXD` 输出 5 V 会**直接烧毁 STM32C5A3 非 FT 引脚**！务必选带 `/3` 后缀或独立 `VIO=3.3V` 引脚的芯片。

```text
          +5V_EXT (收发器总线上电)             +3.3V (逻辑电平 VIO)
             |                                    |
        +----+----+                          +----+----+
        |  100nF  |                          |  100nF  |
        |   VCC   |                          |   VIO   |
        |         |                          |         |
  MCU   |   TJA1051T/3 (#1)            MCU   |   TJA1051T/3 (#2)
FDCAN1  |  TXD <---- 22R ---- TX1    FDCAN2  |  TXD <---- 22R ---- TX2
        |  RXD ----> 22R ----> RX1           |  RXD ----> 22R ----> RX2
        |  S   ---- 10k ----> GND            |  S   ---- 10k ----> GND
        |  GND ---- GND                      |  GND ---- GND
        |  CANH        CANL                  |  CANH        CANL
        +---+-----------+--------------------+---+-----------+----+
            |           |                        |           |
            |    [CMC 共模电感 51uH 可选]        |           |
            +-----+-----+------------------------+-----+-----+------> 至 DUT CANH
                  |     |                              |     |
                 [R1]   |    (双绞线 120 Ohm 特性阻抗) [R3]  |
                 60.4R  |                             60.4R  |
                  |     |                              |     |
                  +--+--+  <-- 分裂终端中点            +--+--+
                  |  |                                 |  |
                 [C1]|                                [C2]|
                4.7nF|                               4.7nF|
                  | [R2]                               | [R4]
                 GND 60.4R                            GND 60.4R
                     |                                    |
            +--------+--+------------------------+--------+--+------> 至 DUT CANL
            |           |                        |
       +----+-----------+----+              +----+-----------+----+
       |  PESD2CAN / NUP2105 |              |   SW1 (故障注入跳线) |
       |  (低结电容 CAN TVS)  |              |  CANH-CANL 短路/断阻 |
       +----------+----------+              +---------------------+
                  |
                 GND (星形汇接)
```

### 4.2 关键硬件参数与位定时精确计算

#### 1. 分裂终端（Split Termination）RC 参数计算
标准 CAN 总线两端各需一个 $120\ \Omega$ 终端电阻以匹配双绞线 $Z_0 = 120\ \Omega$ 特性阻抗。将其拆分为两个 $60.4\ \Omega$（1% 精度，0.25 W）串联，中点经 $C_{\text{split}} = 4.7\ \text{nF}$（耐压 $\ge 50\ \text{V}$，X7R/NP0）接参考地，可为高频共模噪声提供低阻泄放通道：
$$f_{c,\text{CM}} = \frac{1}{2\pi \cdot (R_1 \parallel R_2) \cdot C_{\text{split}}} = \frac{1}{2\pi \cdot 30.2\ \Omega \cdot 4.7\ \text{nF}} \approx 1.12\ \text{MHz}$$
同时，共模总线偏置电压在隐性态稳固钳位于 $V_{\text{CC}}/2 \approx 2.5\ \text{V}$，显著降低 2~5 Mbps CAN-FD 边沿振铃与辐射 EMI。

#### 2. 位定时（Bit Timing）与采样点公式（以 `FDCAN_CK = 48 MHz` 为例）
每个位时间由 $1 + T_{\text{seg1}} + T_{\text{seg2}}$ 个时间份额（TQ）构成：
$$\text{BitRate} = \frac{f_{\text{FDCAN\_CK}}}{\text{Prescaler} \times (1 + T_{\text{seg1}} + T_{\text{seg2}})}, \qquad \text{SamplePoint} = \frac{1 + T_{\text{seg1}}}{1 + T_{\text{seg1}} + T_{\text{seg2}}}$$

针对 **`FDCAN_CK = 48 MHz`** 的推荐产线黄金参数表（满足 CiA 601-3 规范：仲裁段采样点 80%~87.5%，数据段采样点 75%~80%）：

| 相位 | 目标速率 | Prescaler | Total TQ | `SyncJumpWidth (SJW)` | `TimeSeg1` | `TimeSeg2` | 实际采样点 | TDC 设置 |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: | :---: | :--- |
| **仲裁段 (Nominal)** | **500 kbps** | `2` | `48` | `6` | `39` | `8` | **83.33%** | 不适用 |
| **数据段 (Data, 方案A)** | **2 Mbps** | `1` | `24` | `4` | `18` | `5` | **79.17%** | `Offset=18`, `Filter=2` |
| **数据段 (Data, 方案B)** | **4 Mbps** | `1` | `12` | `2` | `8` | `3` | **75.00%** | `Offset=8`, `Filter=1` |

> **工程提醒**：若采用 `FDCAN_CK = 80 MHz`（从主 PLL 分频，需确保 `80 MHz` 可精确整除 500k / 2M / 5M），可轻松支持 **5 Mbps**（`Prescaler=1, Total TQ=16, Seg1=11, Seg2=4`, 采样点 `75.0%`）。

### 4.3 已核实引脚规划与冲突避让表

> **避让红线核对**：避开 `PA13/PA14` (SWD)、`PH0/PH1` (HSE)、`PC14/PC15` (LSE)、`PA5` (LD1)、`PG1/PG2` (LD2/LD3)、`PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13`（9 根板载 RMII 以太网脚）。

| 功能模块 | 信号名称 | 推荐 MCU 引脚 | 复用功能与核实状态 | 硬件注意 |
| :--- | :--- | :--- | :--- | :--- |
| **FDCAN1** | `FDCAN1_RX` / `FDCAN1_TX` | `PD0` / `PD1`（或 `PB8` / `PB9`） | `[具体 AF 编号与 Morpho 针脚号请以官方 DS15137 / UM3616 原理图核对]` | 避开 RMII 与 LED；串联 `22 Ω` 阻尼电阻防高速边沿振铃 |
| **FDCAN2** | `FDCAN2_RX` / `FDCAN2_TX` | `PB5` / `PB6`（或 `PB12` / `PB13` 注意 `PB13` 已被 ETH 占用！） | **`PB13` 被 `ETH_RMII_TXD1` 占用，严禁选用 `PB13`！** 优先选用 `PB5`/`PB6` 等非冲突脚 `[以 DS15137 核对]` | 避免与板载 LAN8742A 焊桥冲突 |
| **状态指示** | `LD1` / `LD2` / `LD3` | `PA5` (高有效) / `PG1` (低有效) / `PG2` (低有效) | **已核实**（见 00 号基准文档） | `LD1`=回环 PASS，`LD2`=Bus-Off/错误告警，`LD3`=报文收发活动闪烁 |
| **调试通道** | ST-LINK VCP | `LPUART1` (`PA2`/`PA3`) | **已核实**（未启用 ETH 时可直接用 VCP） | 115200 8N1 承载统一 FCT 协议 |

### 4.4 外购成品模块 vs 自制电路/夹具 BOM 清单

| 序号 | 来源标签 | 名称与推荐型号 | 关键规格 / 采购关键词 | 数量 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | **`[外购成品模块]`** | **CAN-FD 高速收发器模块（TJA1051T/3 或 TCAN1042）** | 支持 5 Mbps CAN-FD、带独立 `VIO=3.3V` 引脚与 `VCC=5V` 供电；关键词：`TJA1051T/3 CANFD 模块` | 2 块 | ¥14 / 块 |
| 2 | **`[外购成品模块]`** | **USB-CANFD 协议分析仪（选配/进阶推荐）** | 支持 5 Mbps CAN-FD 抓包与 DBC 解析（如 CANable 2.0 / 致远 USBCANFD-Mini）；关键词：`CANable 2.0 CANFD` | 1 个 | ¥85（选配） |
| 3 | **`[外购成品模块]`** | **双绞屏蔽线（RVSP 2×0.5 mm²）** | 特性阻抗约 120 Ω，用于连接两个模块与 DUT 测试夹具 | 1 米 | ¥6 |
| 4 | **`[自制电路/夹具]`** | **CAN-FD 分裂终端与总线故障注入转接小板** | 见下方 **4.5 节自制工艺详述**（整合 2 组可切分裂 120 Ω 终端、PESD2CAN ESD 防护、CANH/CANL 短路与断阻拨码开关、示波器差分探头测试钩） | 1 块 | ~¥18（散件） |

### 4.5 `[自制电路/夹具]` 制作工艺与上电前自检说明
- **载体与布局**：使用 `5×7 cm` 双面洞洞板（或立创 EDA 绘制 2 层 FR-4 PCB），布局 3 组 `KF301-3P` 接线端子（`CH1-FDCAN1`、`CH2-FDCAN2`、`DUT-PORT`，每组 3 脚分别为 `CANH / CANL / GND`）。
- **核心器件与焊接工艺**：
  1. 两路 `TJA1051T/3` 模块插在母排针上，模块自带的普通单颗 `120 Ω` 贴片终端电阻**务必用烙铁拆掉**（或断开跳线），统一交由小板上的 **分裂终端网络**（2 × `60.4 Ω 1% 0.25W` + `4.7 nF / 50V NP0` 对地）接管。
  2. 两组分裂终端前各串一颗 `2P 拨码开关`，用于在“单节点双端 60 Ω 闭环测试”与“接入已有终端的 DUT 测试”之间快速切换。
  3. 额外增设 1 颗 `瞬态微动按钮开关` 并联在 `CANH-CANL` 之间，用于 FCT 调试阶段人为制造“总线短路”故障，验证固件 Bus-Off 告警与恢复机制。
  4. `CANH` 与 `CANL` 走线必须**紧贴并行等长**，分支桩线（Stub Length）在 2~5 Mbps CAN-FD 下严格控制在 **< 10 cm** 以内；在板边焊接 `PESD2CAN`（低结电容 `< 15 pF`）并留出测试针（Test Point）方便示波器挂探头。
- **接入 NUCLEO-C5A3ZG 前自检**：
  1. **掉电阻值自检**：不接电源、不插开发板，拨通两端分裂终端开关，用万用表电阻档测量 `CANH` 与 `CANL` 间阻值应为 **`60.4 Ω ± 2%`**（两路 `120.8 Ω` 并联）；断开一端开关应为 **`120.8 Ω ± 2%`**。
  2. **供电与电平自检**：单独给收发器模块供 `5V (VCC)` 与 `3.3V (VIO)`，不连 MCU，测 `RXD` 静态输出应为 **`3.30 V ± 0.1 V`**（若测得 5 V 说明买错型号或 `VIO` 未接 3.3 V，**严禁接入 STM32**）；测隐性态 `CANH` 与 `CANL` 对地电压均应约为 **`2.50 V`**，差分电压 $|V_{\text{CANH}} - V_{\text{CANL}}| < 50\ \text{mV}$。

---

## 5. 单片机 FW 开发（C / STM32CubeC5 HAL2）

### 5.1 CubeMX2 关键配置要点
1. **时钟树**：启用板载 **48 MHz HSE**，SYSCLK 配置为 **144 MHz**；将 `FDCAN` 内核时钟源选择为 `HSE`（48 MHz）或 `PLL` 分频（80 MHz）。
2. **FDCAN1 & FDCAN2 基础配置**：
   - `FrameFormat`: `HAL_FDCAN_FRAME_FD_BRS`（使能 CAN-FD 与可变速率切换）
   - `Mode`: `HAL_FDCAN_MODE_NORMAL`（首次无收发器软件冒烟可先用 `HAL_FDCAN_MODE_INTERNAL_LOOPBACK`）
   - `AutoRetransmission`: `ENABLE`、`ProtocolException`: `DISABLE`
   - `Nominal`: `Prescaler=2, SJW=6, Seg1=39, Seg2=8`（500 kbps @ 48 MHz）
   - `Data`: `Prescaler=1, SJW=4, Seg1=18, Seg2=5`（2 Mbps @ 48 MHz）
3. **中断配置**：使能 `FDCAN1_IT0` / `FDCAN2_IT0`（分配给 `RX_FIFO0_NEW_MESSAGE` 与 `BUS_OFF` 状态变化）。

### 5.2 核心 C 固件代码（HAL2 风格，双路初始化 + 滤波 + TDC + Bus-Off 监控）

> 注：以下代码采用 STM32CubeC5 **HAL2** 规范风格编写，具体结构体字段名称请以你当前版本 STM32CubeMX2 生成的 `stm32c5xx_hal_fdcan.h` 为准。

```c
/* app_fdcan.c - STM32C5A3ZGT6 双路 FDCAN (CAN 2.0B + CAN-FD 2Mbps BRS) 驱动与 FCT 环回诊断 */
#include "stm32c5xx_hal.h"
#include <string.h>
#include <stdbool.h>

extern hal_fdcan_handle_t hfdcan1;
extern hal_fdcan_handle_t hfdcan2;

typedef struct {
    uint32_t id;
    uint8_t  is_fd;
    uint8_t  is_brs;
    uint8_t  len;
    uint8_t  data[64];
    uint32_t rx_tick_us;
} can_msg_t;

static volatile uint32_t g_can1_rx_cnt = 0;
static volatile uint32_t g_can2_rx_cnt = 0;
static volatile bool     g_can2_rx_ready = false;
static volatile uint32_t g_busoff_cnt = 0;
static can_msg_t         g_last_rx_msg;

/* 字节长度转 CAN-FD DLC 编码辅助函数 */
static uint32_t len_to_fdcan_dlc(uint8_t len)
{
    if (len <= 8U)  return (uint32_t)len;
    if (len <= 12U) return HAL_FDCAN_DLC_BYTES_12;
    if (len <= 16U) return HAL_FDCAN_DLC_BYTES_16;
    if (len <= 20U) return HAL_FDCAN_DLC_BYTES_20;
    if (len <= 24U) return HAL_FDCAN_DLC_BYTES_24;
    if (len <= 32U) return HAL_FDCAN_DLC_BYTES_32;
    if (len <= 48U) return HAL_FDCAN_DLC_BYTES_48;
    return HAL_FDCAN_DLC_BYTES_64;
}

static uint8_t fdcan_dlc_to_len(uint32_t dlc)
{
    static const uint8_t lut[16] = {
        0, 1, 2, 3, 4, 5, 6, 7, 8, 12, 16, 20, 24, 32, 48, 64
    };
    return lut[dlc & 0x0FU];
}

/* 1. 配置 FDCAN 滤波器、TDC 延时补偿并启动 */
hal_status_t App_FDCAN_Start(hal_fdcan_handle_t *hfdcan, uint32_t filter_id_start, uint32_t filter_id_end)
{
    /* 配置标准 ID 范围滤波器 -> 命中后写入 RX FIFO0 */
    hal_fdcan_filter_t sfilter = {0};
    sfilter.id_type       = HAL_FDCAN_STANDARD_ID;
    sfilter.filter_index  = 0U;
    sfilter.filter_type   = HAL_FDCAN_FILTER_RANGE;
    sfilter.filter_config = HAL_FDCAN_FILTER_TO_RXFIFO0;
    sfilter.filter_id1    = filter_id_start; /* 例如 0x100 */
    sfilter.filter_id2    = filter_id_end;   /* 例如 0x1FF */
    if (HAL_FDCAN_SetFilter(hfdcan, &sfilter) != HAL_OK) {
        return HAL_ERROR;
    }

    /* 未命中滤波器的标准/扩展帧全部硬件拒绝，保护 CPU 不被总线噪声淹没 */
    if (HAL_FDCAN_SetGlobalFilter(hfdcan,
                                  HAL_FDCAN_REJECT, HAL_FDCAN_REJECT,
                                  HAL_FDCAN_FILTER_REMOTE, HAL_FDCAN_FILTER_REMOTE) != HAL_OK) {
        return HAL_ERROR;
    }

    /* 关键：2 Mbps+ CAN-FD 必须使能收发器延时补偿 (TDC)
     * 48 MHz / Prescaler=1, DataSeg1=18 -> TdcOffset 推荐设为 DataSeg1 (=18) */
    HAL_FDCAN_SetTxDelayCompensation(hfdcan, 18U, 2U);
    HAL_FDCAN_EnableTxDelayCompensation(hfdcan);

    /* 开启 RX FIFO0 新消息中断与 Bus-Off 异常告警中断 */
    HAL_FDCAN_ActivateNotification(hfdcan,
                                   HAL_FDCAN_IT_RX_FIFO0_NEW_MESSAGE | HAL_FDCAN_IT_BUS_OFF,
                                   0U);

    return HAL_FDCAN_Start(hfdcan);
}

/* 2. 发送经典 CAN 2.0B 或 CAN-FD BRS 报文 */
hal_status_t App_FDCAN_Send(hal_fdcan_handle_t *hfdcan, uint32_t std_id,
                            const uint8_t *payload, uint8_t len,
                            bool is_fd, bool is_brs)
{
    hal_fdcan_tx_header_t tx_hdr = {0};
    tx_hdr.identifier          = std_id & 0x7FFU;
    tx_hdr.id_type             = HAL_FDCAN_STANDARD_ID;
    tx_hdr.tx_frame_type       = HAL_FDCAN_DATA_FRAME;
    tx_hdr.data_length         = len_to_fdcan_dlc(is_fd ? len : (len > 8U ? 8U : len));
    tx_hdr.error_state_indicator = HAL_FDCAN_ESI_ACTIVE;
    tx_hdr.bit_rate_switch     = (is_fd && is_brs) ? HAL_FDCAN_BRS_ON : HAL_FDCAN_BRS_OFF;
    tx_hdr.fd_format           = is_fd ? HAL_FDCAN_FD_CAN : HAL_FDCAN_CLASSIC_CAN;
    tx_hdr.tx_event_fifo_ctrl  = HAL_FDCAN_NO_TX_EVENTS;

    return HAL_FDCAN_AddMessageToTxFifoQ(hfdcan, &tx_hdr, payload);
}

/* 3. RX FIFO0 接收回调：捕获报文并置位完成标志 */
void HAL_FDCAN_RxFifo0Callback(hal_fdcan_handle_t *hfdcan, uint32_t rx_fifo0_its)
{
    if ((rx_fifo0_its & HAL_FDCAN_IT_RX_FIFO0_NEW_MESSAGE) == 0U) {
        return;
    }

    hal_fdcan_rx_header_t rx_hdr = {0};
    uint8_t rx_buf[64] = {0};
    if (HAL_FDCAN_GetRxMessage(hfdcan, HAL_FDCAN_RX_FIFO0, &rx_hdr, rx_buf) == HAL_OK) {
        if (hfdcan == &hfdcan1) {
            g_can1_rx_cnt++;
        } else if (hfdcan == &hfdcan2) {
            g_can2_rx_cnt++;
            g_last_rx_msg.id     = rx_hdr.identifier;
            g_last_rx_msg.is_fd  = (rx_hdr.fd_format == HAL_FDCAN_FD_CAN) ? 1U : 0U;
            g_last_rx_msg.is_brs = (rx_hdr.bit_rate_switch == HAL_FDCAN_BRS_ON) ? 1U : 0U;
            g_last_rx_msg.len    = fdcan_dlc_to_len(rx_hdr.data_length);
            memcpy(g_last_rx_msg.data, rx_buf, g_last_rx_msg.len);
            g_can2_rx_ready = true;
        }
    }
}

/* 4. Bus-Off 异常监控与安全恢复（禁止在 ISR 中死等） */
void HAL_FDCAN_ErrorStatusCallback(hal_fdcan_handle_t *hfdcan, uint32_t error_status_its)
{
    if ((error_status_its & HAL_FDCAN_IT_BUS_OFF) != 0U) {
        g_busoff_cnt++;
        /* 点亮 LD2 红灯 (PG1 低有效) 提示总线故障 */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_RESET);
        /* 清除 INIT 位触发控制器重新同步 128 x 11 隐性位恢复总线 */
        HAL_FDCAN_Stop(hfdcan);
        HAL_FDCAN_Start(hfdcan);
    }
}

/* 5. FCT 双路物理环回诊断（FDCAN1 发送 64B CAN-FD BRS -> FDCAN2 接收逐字节校验） */
bool App_FDCAN_FctLoopbackTest(uint32_t *rtt_us_out)
{
    uint8_t tx_pattern[64];
    for (uint8_t i = 0; i < 64U; i++) {
        tx_pattern[i] = (uint8_t)(0xA0U ^ i);
    }

    g_can2_rx_ready = false;
    uint32_t t0 = DWT->CYCCNT; /* 利用 Cortex-M33 DWT 周期计数器精准测微秒 RTT */

    if (App_FDCAN_Send(&hfdcan1, 0x123U, tx_pattern, 64U, true, true) != HAL_OK) {
        return false;
    }

    uint32_t start_ms = HAL_GetTick();
    while (!g_can2_rx_ready) {
        if ((HAL_GetTick() - start_ms) > 20U) {
            return false; /* 超时无应答：排查终端电阻或收发器 */
        }
    }

    uint32_t cycles = DWT->CYCCNT - t0;
    *rtt_us_out = cycles / (SystemCoreClock / 1000000U);

    return (g_last_rx_msg.id == 0x123U) &&
           (g_last_rx_msg.len == 64U) &&
           (memcmp(g_last_rx_msg.data, tx_pattern, 64U) == 0);
}
```

---

## 6. 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机）

### 6.1 本章指令集扩展（对齐 01 号统一协议基线）

| 模式 | 指令 / `CMD_ID` | 参数说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `CAN:LOOPBACK?` | 执行 FDCAN1→FDCAN2 64B CAN-FD 2Mbps BRS 物理环回校验 | `OK PASS,RTT=348us,TEC=0,REC=0` |
| **SCPI** | `CAN:SEND <CH> <HEX_ID> <HEX_DATA>` | 指定通道（`1`/`2`）发送 CAN-FD 报文 | `OK TX_DONE` |
| **SCPI** | `CAN:STAT? <CH>` | 查询 TEC/REC 错误计数器、Bus-Off 次数与收发统计 | `OK RX=1024,TEC=0,REC=0,BUSOFF=0` |
| **Binary TLV** | `0x0601` (`CAN_TX`) | Payload: `[Ch:1B][Flags:1B(bit0=FD,bit1=BRS)][Id:4B LE][Len:1B][Data:Len B]` | `[Status:2B][TxResult:1B]` |
| **Binary TLV** | `0x0603` (`CAN_LOOPBACK_TEST`) | Payload: `[Count:2B LE][PayloadLen:1B][EnableBrs:1B]` | `[Status:2B][PassCnt:2B][FailCnt:2B][AvgRttUs:4B][MaxTec:1B]` |

### 6.2 C# / .NET 8+ 自动化压力测试与环回诊断程序

本程序复用 [01-工具链基准](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 中的 `FctClient.cs`，执行 SCPI 快速环回 + Binary TLV 1000 帧 CAN-FD 2 Mbps BRS 吞吐与误码压力测试，并输出产线判定报告：

```csharp
// CanFctVerifier.cs - 第17章双路 FDCAN 2Mbps BRS 产线自动化诊断 (.NET 8+)
using System.Buffers.Binary;
using FctHost;

namespace Ch17FdcanVerifier;

public static class Program
{
    private const ushort CmdCanLoopbackTest = 0x0603;

    public static void Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, baudRate: 115200, timeoutMs: 5000);

        Console.WriteLine("=== [Ch17] NUCLEO-C5A3ZG 双路 FDCAN FCT 诊断 ===");
        Console.WriteLine($"设备身份: {client.SendScpi("SYS:IDN?")}");

        // 1. SCPI 单次物理环回冒烟验证
        string loopbackResp = client.SendScpi("CAN:LOOPBACK?");
        Console.WriteLine($"单次 CAN-FD 64B BRS 环回: {loopbackResp}");
        if (!loopbackResp.StartsWith("OK PASS", StringComparison.OrdinalIgnoreCase))
        {
            Console.WriteLine("FAIL: 单次环回失败，请检查 TJA1051T/3 接线与 120 Ohm 分裂终端！");
            Environment.Exit(1);
        }

        // 2. 切换至 Binary TLV 模式执行 1000 帧 CAN-FD 64B 2Mbps BRS 压力测试
        Console.WriteLine($"切换二进制协议: {client.SendScpi("SYS:MODE BIN")}");

        Span<byte> reqPayload = stackalloc byte[4];
        BinaryPrimitives.WriteUInt16LittleEndian(reqPayload[0..2], 1000); // 连续 1000 帧
        reqPayload[2] = 64;                                               // 单帧 64 字节
        reqPayload[3] = 1;                                                // 开启 BRS 2 Mbps

        FctBinaryResponse resp = client.SendBinary(CmdCanLoopbackTest, reqPayload);
        if (resp.StatusCode != 0x0000 || resp.Body.Length < 9)
        {
            Console.WriteLine($"FAIL: 二进制测试返回错误码 0x{resp.StatusCode:X4}");
            Environment.Exit(2);
        }

        ushort passCnt = BinaryPrimitives.ReadUInt16LittleEndian(resp.Body.AsSpan(0, 2));
        ushort failCnt = BinaryPrimitives.ReadUInt16LittleEndian(resp.Body.AsSpan(2, 2));
        uint avgRttUs  = BinaryPrimitives.ReadUInt32LittleEndian(resp.Body.AsSpan(4, 4));
        byte maxTec    = resp.Body[8];

        Console.WriteLine($"[压测统计] 通过: {passCnt}/1000 | 失败: {failCnt} | 平均 RTT: {avgRttUs} us | 最大 TEC: {maxTec}");
        bool verdict = (passCnt == 1000) && (failCnt == 0) && (maxTec == 0) && (avgRttUs < 600);
        Console.WriteLine(verdict ? ">>> FCT FINAL VERDICT: PASS <<<" : ">>> FCT FINAL VERDICT: FAIL <<<");
    }
}
```

---

## 7. 调试（示波器抓波要点与排错表）

### 7.1 示波器与逻辑分析仪抓波要点
1. **差分电压与共模基准**：使用示波器两路探头分别测 `CANH`（CH1）和 `CANL`（CH2），开启数学通道 `MATH = CH1 - CH2`。隐性态 `CANH ≈ CANL ≈ 2.5 V`（`MATH ≈ 0 V`）；显性态 `CANH ≈ 3.5 V`、`CANL ≈ 1.5 V`（`MATH ≈ 2.0 V`）。
2. **肉眼识别 BRS 速率跳变**：触发 `CANH` 上升沿，水平时基设为 `5 µs/div`，可清晰看到帧头仲裁段每个位宽为 **`2.0 µs`**（500 kbps），紧接着 BRS 位之后密集压缩为 **`500 ns`**（2 Mbps）的 64 字节高速脉冲群，最后 ACK 位恢复为 `2.0 µs`。
3. **眼图与振铃检查**：展开高速数据段单个位（`200 ns/div`），边沿过冲应 `< 15%`；若见剧烈衰减振铃，检查两端 60.4 Ω 分裂终端是否都已拨通、Stub 分支线是否过长。

### 7.2 典型故障排错表

| 故障现象 | 根因排查方向 | 精准解决措施 |
| :--- | :--- | :--- |
| **发送第一帧后立刻进入 Bus-Off 或 `TEC` 飙升至 128** | 总线上没有其他应答节点（ACK 错误），或 CANH/CANL 反接，或缺少终端电阻 | 确认 FDCAN2 已调用 `HAL_FDCAN_Start()` 且工作在 `NORMAL` 模式；万用表核对 `CANH-CANL` 间电阻约 `60 Ω` |
| **经典 CAN 500k 正常，开启 CAN-FD 2M/4M BRS 立刻报 Form/CRC Error** | ① 未开启硬件 TDC 延时补偿；② FDCAN 时钟用了内部 HSI 温漂过大；③ 收发器错用了老款 TJA1050 | ① 调用 `HAL_FDCAN_EnableTxDelayCompensation()`；② 切回 **48 MHz HSE** 时钟源；③ 更换 `TJA1051T/3` |
| **发送正常但 RX FIFO0 始终收不到中断** | ① 全局过滤器拒绝了未匹配 ID 且滤波器 ID 范围填错；② 未使能 NVIC 中断或未调用 `ActivateNotification` | 检查 `filter_id1 <= 目标ID <= filter_id2`，核对 `HAL_FDCAN_IT_RX_FIFO0_NEW_MESSAGE` 通知是否开启 |
| **插入网线启用以太网后 FDCAN2 失效** | FDCAN2 误选了与板载 LAN8742A RMII 冲突的引脚（如 `PB13`） | 严格遵循 4.3 节引脚避让表，将 FDCAN2 迁移至未冲突引脚 |

---

## 8. 步骤手册

1. **硬件制备与掉电自检**：按 4.5 节焊好自制分裂终端小板，拆掉成品模块原装单颗 120 Ω 电阻，实测 `CANH-CANL = 60.4 Ω` 且两块 `TJA1051T/3` 的 `RXD` 静态输出均为 `3.3 V`。
2. **连接开发板**：断电状态下将 `FDCAN1`/`FDCAN2` 信号线经 `22 Ω` 电阻接入 NUCLEO-C5A3ZG，确保 `GND` 共地可靠，通过 `CN1` 连接 PC。
3. **软件内环回冒烟（0 硬件依赖）**：在 CubeMX2 中配置 `FDCAN1` 为 `INTERNAL_LOOPBACK`，编译烧录后发送测试帧，确认时钟、滤波器与中断链路完全正常。
4. **双路物理环回验证**：将 `FDCAN1` 和 `FDCAN2` 均切为 `NORMAL` 模式并烧录 5.2 节固件。
5. **运行 C# 自动化诊断**：在 `FctHostRunner` 目录执行 `dotnet run -- COM3`，观察 1000 帧 CAN-FD 64B 2Mbps BRS 零误码通过。
6. **人为故障注入测试**：按下自制小板上的 `CANH-CANL 短路按钮` 1 秒后松开，验证红灯 `LD2` 亮起告警，随后执行 `CAN:STAT? 1` 确认 Bus-Off 计数加 1 且通信已自动自愈。

---

## 9. 总结

- **核心收获**：掌握了 STM32C5A3ZGT6 双路 FDCAN 在 48 MHz HSE 下的精确位定时计算、Message RAM 硬件滤波、CAN-FD 2~5 Mbps BRS 与 TDC 延时补偿机制、分裂 120 Ω 终端与 Bus-Off 自愈工程实践。
- **前后衔接**：
  - 上一章：[Ch16: USB 2.0 FS (CDC 与 Custom HID)](./ch16-usb-fs-cdc-hid.md)
  - 下一章：[Ch18: 10/100M 以太网 RMII、TCP SCPI 与 HTTP MES](./ch18-ethernet-rmii-tcp-http.md)
  - 阶段二实战延伸：本章驱动与诊断架构将直接复用于 [Sys02: 多总线 PCB FCT 自动化测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) 的双路 CAN 节点诊断与 [Sys03: 闭环电机与执行器控制系统](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) 的 1 kHz 实时 FOC 遥测链路。
