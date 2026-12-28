# 阶段二实战系统 2：全自动多总线 PCB 功能测试治具（FCT Fixture）

> **系统定位**：承接中小批量（50 ~ 5,000 片/月）电子产品 **PCBA 功能测试（FCT）代工业务**，最忌讳“每换一款产品就重画一套治具主板、重写一套上位机”。本系统以 **NUCLEO-C5A3ZG（STM32C5A3ZGT6，LQFP144 拥有高达 118 个 GPIO 与全栈工业通信总线）** 为核心，协同 **GPIO 光耦继电器矩阵 + 模拟开关巡检、I2C1/I3C1 器件探测、SPI2 Flash 校验、USART2/3 透传抓包、双路 FDCAN1/2 环回与节点诊断、TIM2 32 位精准测频、USB 2.0 FS (CDC+HID) 独立上位机通信及声光报警指示**，打造一套**“通用核心母板 + 可换针床载板”**的准商业级全自动 PCB FCT 通用测试平台。
>
> **硬件基准对齐声明**：所有外设数量、板载 LED 极性（`LD1/PA5` 高有效、`LD2/PG1` 低有效、`LD3/PG2` 低有效）、`B1/PC13` 按键与双模协议严格对齐 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [01-工具链、外购/自制 BOM 与统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。下位机固件采用 **C (STM32CubeC5 HAL2)**，上位机自动化测试平台采用 **C# / .NET 8+**。
>
> **前置单模块学习依赖（Stage 1）**：[Ch01 GPIO](../stage1-single-modules/ch01-gpio-led-button.md) · [Ch02 EXTI 急停](../stage1-single-modules/ch02-exti-interrupts.md) · [Ch03 串口透传](../stage1-single-modules/ch03-usart-vcp-lpdma-protocol.md) · [Ch05 TIM2 测频](../stage1-single-modules/ch05-timers-pwm-ic-encoder.md) · [Ch06 ADC 巡检](../stage1-single-modules/ch06-adc-lpdma-awd.md) · [Ch10 I2C](../stage1-single-modules/ch10-i2c-smbus-pmbus.md) · [Ch11 I3C](../stage1-single-modules/ch11-i3c-protocol.md) · [Ch12 SPI](../stage1-single-modules/ch12-spi-protocol.md) · [Ch16 USB CDC/HID](../stage1-single-modules/ch16-usb-fs-cdc-hid.md) · [Ch17 双路 FDCAN](../stage1-single-modules/ch17-fdcan-protocol.md) · [Ch19 看门狗](../stage1-single-modules/ch19-rtc-and-watchdogs.md)。

---

## 1. 设计概念（Design Concepts）

### 1.1 “通用母板 + 专用针床子卡”平台化 FCT 架构

真实 PCB 功能测试厂（EMS/测试治具商）的核心竞争力在于 **换线速度与复用率**。本系统将治具拆分为固定不变的 **通用控制母板（NUCLEO-C5A3ZG + 隔离调理底板）** 和按客户产品定制的 **Pogo-pin 针床载板（通过 40-pin 牛角座/金手指快拆对接）**：

1. **热插拔零损伤时序管理（Power-Before-Signal）**：
   - 被测板（DUT）未供电前，治具所有通往 DUT 的数字通信线（UART/I2C/SPI/CAN）均通过**继电器矩阵或带高阻使能的电平隔离缓冲器（如 `TXS0104E`、`PCA9517A`）彻底断开**，防止治具 3.3 V 上拉电阻向未上电 DUT 产生“寄生倒灌供电（Back-Powering）”导致测试逻辑错乱或芯片栓锁。
2. **一芯覆盖全主流板级与工业总线**：
   - **I2C FM+ (`I2C1`) & I3C (`I3C1`)**：自动扫描 DUT 板上挂接的 EEPROM、温湿度传感器、PMIC 电源管理芯片、加速度计，并支持新一代 I3C `ENTDAA` 动态地址分配与 IBI 带内中断验证。
   - **SPI (`SPI2`，刻意避开与 `LD1/PA5` 冲突的 `SPI1`)**：自动读取 DUT 板载 NOR Flash 的 JEDEC ID（如 W25Q64 的 `0xEF4017`），并执行安全测试扇区的“擦除 → 写入随机伪码 → 回读比对”闭环验证，彻底排查虚焊、连锡或料号贴错。
   - **UART 透传与开机日志自动审计 (`USART2` + `USART3` + `LPDMA2`)**：自动捕获被测板上电后的 Bootloader/应用启动日志，匹配关键字（如 `[BOOT OK]`、`FW_VER=2.1`），并下发 DUT 自检指令验证其收发双向链路。
   - **双路 `FDCAN1` + `FDCAN2` 诊断与自环回**：支持 500 kbps 经典 CAN 2.0B 与 2~5 Mbps CAN-FD；治具开机先通过继电器短接 `FDCAN1 ↔ FDCAN2` 做**治具自检（Self-Test）** 证明自身收发器完好，再切入 DUT 进行多节点帧收发与总线错误计数器（TEC/REC）评估。
   - **32 位定时器高精度测频 (`TIM2`)**：直接测量 DUT 外部有源晶振（如 8 MHz/12 MHz 分频输出）、RTC 32.768 kHz 校准方波或 PWM 驱动输出的频率精度（ppm 级）与占空比。
3. **脱离 ST-LINK 的独立 USB 2.0 FS 双接口**：
   - 通过板载用户 USB Type-C 接口（`PA11/PA12`）枚举为 **USB CDC 虚拟串口（跑 SCPI/Binary 协议）**（或复合 HID 控制接口），产线部署时只需一根普通 Type-C 线直连工控机，无需安装 ST-LINK 驱动，抗干扰与即插即用体验大幅提升。

### 1.2 无冲突多模块资源分配矩阵

| 资源类别 | 实例 / 通道 | 分配功能 | 工作参数与仲裁说明 |
| :--- | :--- | :--- | :--- |
| **USB 通信** | `USB_FS` (`PA11/PA12`) | 上位机主通信通道（CDC 虚拟串口） | 12 Mbps 全速，零驱动部署；ST-LINK VCP 保留作工程调试口 |
| **继电器与开关** | `GPIOF[0..7]` + `GPIOE[0..3]` | 8 路光耦继电器控制 + `CD74HC4067` 4-bit 地址线 | 推挽输出，经 ULN2803/光耦驱动，开机默认全断开（安全态，避开 `PD0/1` FDCAN1） |
| **多路模拟巡检** | `ADC1` (`PA0`) + `CD74HC4067` | 16 路 DUT 关键测试点直流电压分时巡检 | `LPDMA1_CH0` 搬运，每切通道延时 2 ms 稳定后取 16 次均值 |
| **I2C / I3C 总线** | `I2C1` + `I3C1` | DUT I2C 传感器扫描 / 新一代 I3C 器件枚举 | I2C 支持 100/400 kHz；内置超时与 9-Clock 总线解锁防死锁 |
| **SPI 总线** | **`SPI2`**（避开 `SPI1/PA5`） | DUT SPI Flash ID 与扇区校验 | 最高 18 MHz，`LPDMA2_CH0/CH1` 负责 TX/RX，不干扰绿灯 `LD1` |
| **DUT 串口审计** | `USART2` + `USART3` | 双路被测板串口透传与启动日志抓取 | `LPDMA2_CH2/CH3` 循环缓冲 + `IDLE` 中断不定长帧接收 |
| **双路 CAN-FD** | `FDCAN1` + `FDCAN2` | 治具双路自环回 + DUT CAN 节点全自动诊断 | 仲裁段 500 kbps / 数据段 2 Mbps，独立硬件接收 FIFO0/1 |
| **频率/脉宽测量** | `TIM2` (32-bit 通用定时器) | DUT 晶振时钟/PWM 频率与占空比双通道输入捕获 | 144 MHz 计数时钟，单周期分辨率 6.94 ns，32 位防溢出 |
| **人机与夹具传感** | `B1(PC13)` + `PE4(压合微动)` + `LD1/2/3` + 蜂鸣器 | 气动/手压治具到位检测 + 三色工业塔灯 + 蜂鸣器 | 压合到位消抖 50 ms 自动触发测试；抬起夹具立即急停断电 |
| **看门狗** | `IWDG` | 2 秒超时守护 | 防止任意总线死锁导致治具卡死 |

### 1.3 任务调度与 NVIC 优先级仲裁表

在复杂多总线 FCT 治具中，推荐采用 **FreeRTOS 4 任务 + 队列/事件组** 架构（也可裁剪为带超时的非阻塞状态机），确保通信永不卡顿、安全急停永远最优先：

| 抢占优先级 | 中断 / FreeRTOS 任务 | 职责说明 |
| :---: | :--- | :--- |
| **ISR 0（最高）** | `EXTI4_IRQn` (针床抬起/急停开关) | 夹具一经松开立即关断全部继电器与 DUT 供电，防止带电拉弧 |
| **ISR 2** | `TIM2_IRQn` (输入捕获) | 捕获上升/下降沿计数差值，快速计算频率与占空比 |
| **ISR 3** | `FDCAN1_IT0_IRQn` / `FDCAN2_IT0_IRQn` | 将收到的 CAN 帧推入 FreeRTOS 队列 |
| **ISR 4** | `USART2_IRQn` / `USART3_IRQn` + `LPDMA2` | 串口 `IDLE` 中断唤醒日志匹配任务 |
| **ISR 5** | `USB_IRQn` | 接收 PC 上位机 SCPI / Binary 指令帧 |
| **Task High (P3)** | `Task_FctSequencer` | 按 JSON/表驱动测试序列依次调度电源、总线、CAN、测频等测试项 |
| **Task Med (P2)** | `Task_ProtocolHost` | 解析 USB CDC 协议帧、下发指令至测试引擎、回传实时进度与报告 |
| **Task Low (P1)** | `Task_UiTowerLight` | 刷新三色信号灯、蜂鸣器短鸣/长鸣节奏、喂狗 `IWDG` |

### 1.4 商业价值与吞吐量（UPH）测算

- **传统人工测板**：插排线 → 测电压 → 接串口看日志 → 接 CAN 盒发报文 → 示波器看晶振，平均 **90 ~ 120 秒/片**，日产能约 280 片且极易漏测。
- **本多总线 FCT 治具**：放板压合自动触发 → 并行采集启动日志与电源电压 → 自动枚举 I2C/I3C/SPI → CAN 双向通信 → 频率精度验证 → 自动断电亮灯，平均 **6 ~ 10 秒/片（含人工上下料约 15 秒/片，UPH ≥ 240 片/小时）**，单工位效率提升 **6 倍以上**，可直接承接中小批量客户 PCBA 测试外包订单。

---

## 2. 使用场景（Use Cases）

1. **工业物联网网关 / 智能家电主控板 PCBA 全检**：
   - 被测板通常包含 3.3 V/5 V 电源、1 个 STM32/ESP32 主控、1 颗 W25Q64 SPI Flash、2 个 I2C 传感器（温湿度 + EEPROM）、1 路调试 UART、1 路 RS485/CAN 工业接口和 1 路 PWM 电机控制口。本治具一次压合即可实现 **100% 功能节点覆盖**。
2. **车载/农机/储能 BMS 从控板测试**：
   - 利用双路 `FDCAN1/2` 模拟整车网关与相邻从板，测试 DUT 的 CAN-FD 高速报文响应、ID 过滤、总线唤醒以及 120 Ω 终端电阻是否漏贴（通过继电器切入测量差分阻抗）。
3. **治具出班前一键自检（Fixture Self-Test / Golden Verification）**：
   - 每天产线开工前，无需放被测板，发送 `FCT:SELFTEST?`：治具自动闭合内部自环回继电器，让 `FDCAN1 ↔ FDCAN2` 对发、`USART2 ↔ USART3` 对发、`TIM3 PWM → TIM2 IC` 自测频，3 秒确认治具自身 100% 健康，避免“坏治具误杀整批好板”。

---

## 3. 原理图（Schematic）

### 3.1 多总线 FCT 通用测试平台系统架构图

```mermaid
flowchart TB
    subgraph HOST["产线工控机 / 上位机"]
        CS["C# .NET 8+ FCT Runner / 扫码枪"]
        CSV["MES / 本地 CSV & JSON 报表"]
    end

    subgraph CORE["通用控制母板 (NUCLEO-C5A3ZG @ 144 MHz)"]
        USB["USB 2.0 FS (CDC 上位机接口)"]
        SEQ["表驱动 FCT 测试序列引擎 (FreeRTOS)"]
        IO["GPIO 继电器矩阵 & 16路模拟开关控制"]
        BUS_SER["I2C1 / I3C1 / SPI2 / USART2-3"]
        CAN_DUAL["双路 FDCAN1 + FDCAN2"]
        TIM_IC["TIM2 32位高精度测频 + ADC1 巡检"]
        UI_IND["压合到位传感 + 三色信号塔 + 蜂鸣器"]
    end

    subgraph ISOLATION["隔离与切换调理层"]
        RLY["8路光耦继电器 (供电/总线切换/自环回)"]
        MUX["CD74HC4067 16路模拟巡检开关"]
        BUF["热插拔总线隔离 (PCA9517 / TXS0104 / TJA1051x2)"]
    end

    subgraph BED["可换 Pogo-Pin 针床载板 (按 DUT 定制)"]
        DUT["待测 PCBA (DUT: 电源/传感器/Flash/UART/CAN/PWM)"]
    end

    CS <-->|"USB Type-C (SCPI / Binary)"| USB
    CS --> CSV
    USB <--> SEQ
    SEQ <--> IO
    SEQ <--> BUS_SER
    SEQ <--> CAN_DUAL
    SEQ <--> TIM_IC
    SEQ <--> UI_IND

    IO --> RLY
    IO --> MUX
    TIM_IC <--> MUX
    BUS_SER <--> BUF
    CAN_DUAL <--> BUF
    RLY <--> DUT
    MUX <--> DUT
    BUF <--> DUT
```

### 3.2 多总线自动测试流水线时序图

```mermaid
sequenceDiagram
    participant OP as 操作员 / 扫码枪
    participant PC as C# .NET 8+ ATE 上位机
    participant FIX as NUCLEO-C5A3ZG 治具
    participant DUT as 待测 PCBA (DUT)

    OP->>FIX: 压合针床 (PE4 夹具微动开关触发)
    FIX-->>PC: EVENT:FIXTURE_CLOSED
    PC->>FIX: FCT:RUN PROFILE=IOT_GW_V2 SN=GW260401001
    FIX->>DUT: Step1: 闭合供电继电器 K1, ADC1+MUX 巡检 6 路测试点电压
    FIX->>DUT: Step2: 接通 I2C1/I3C1 缓冲器, 扫描从机地址 (期望 0x3C, 0x50)
    FIX->>DUT: Step3: SPI2 读取板载 Flash JEDEC ID & 末扇区校验
    FIX->>DUT: Step4: USART2 抓取 DUT 启动日志并验证指令回显
    FIX->>DUT: Step5: FDCAN1 发送 2Mbps CAN-FD 诊断帧, 校验 DUT 响应帧
    FIX->>DUT: Step6: TIM2 输入捕获测量 DUT 1kHz PWM 与 32.768kHz 时钟精度
    FIX->>DUT: Step7: 断开信号隔离器 → 断开供电继电器 (先断信号后断电!)
    FIX->>OP: 亮绿色信号塔 + 蜂鸣器短鸣 1 声 (PASS)
    FIX-->>PC: Binary TLV 详细分项结果帧
    PC->>PC: 汇总写入 CSV/JSON 报表
```

---

## 4. 电路图（Circuit Diagram）

### 4.1 治具隔离载板核心电路（ASCII 原理图）

```text
================================================================================
模块 A: 光耦隔离继电器矩阵 + 16 路模拟电压巡检 (CD74HC4067)
================================================================================
  NUCLEO GPIO (PF0..PF7)
       │
       ├──[R: 330Ω]──► [PC817 光耦] ──► [ULN2803A] ──► [5V 继电器线圈 K1..K8]
       │                                (外部独立 5V_RLY 供电, 内置续流二极管!)
       │  K1: DUT 主供电开关     K2: DUT 复位控制      K3/K4: FDCAN 自环回切换
       │  K5/K6: UART 环回切换   K7: 120Ω CAN终端切换  K8: 备用大电流负载切换

  16 路测试点 (TP1..TP16, 经 10kΩ/10kΩ 分压适应 0~6.6V)
       │                                    ┌─────────────────────┐
       └──[R_lim: 1kΩ]──[BAT54S 3.3V钳位]──►│ Y0..Y15   CD74HC4067│
                                            │                     ├──► Z ──► PA0 (ADC1_IN)
  PE0..PE3 (S0..S3) ───────────────────────►│ S0..S3    VCC=3.3V  │
  PE5 (MUX_EN_N)    ───────────────────────►│ /E        GND=AGND  │
                                            └─────────────────────┘

================================================================================
模块 B: 双路 CAN-FD 收发器 + 程控终端电阻 & 自环回网络
================================================================================
  STM32C5A3                        TJA1051T/3 (3.3V IO + 5V 供电, 支持 5Mbps FD)
  PD1 (FDCAN1_TX) ────────────────► TXD      CANH ──┬──[K7: 120Ω]──┐
  PD0 (FDCAN1_RX) ◄──────────────── RXD      CANL ──┼──────────────┼──► DUT_CANH/L
  PE6 (CAN1_SILENT) ──────────────► S (静默模式)    │              │     (经 PESD1CAN)
                                                    ▼ K3/K4 自环回继电器
  PB6 (FDCAN2_TX) ────────────────► TXD      CANH ──┴──[120Ω]──────┐
  PB5 (FDCAN2_RX) ◄──────────────── RXD      CANL ─────────────────┘
                                   TJA1051T/3 (#2)

================================================================================
模块 C: 热插拔总线缓冲 (I2C/SPI/UART 防倒灌) + 三色塔灯/蜂鸣器驱动
================================================================================
  PB8/PB9 (I2C1) ◄──► [PCA9517A 热插拔 I2C 缓冲器] ◄──► [2.2kΩ 上拉至 DUT_3V3] ──► DUT_I2C
                       ▲ EN ◄── PE7 (仅在 DUT 供电稳定后拉高使能!)

  SPI2 (PB13/PB14/PB15/PB12) ◄──► [TXS0104E 双向电平转换/高阻隔离] ◄──► DUT_SPI_FLASH
                                   ▲ OE ◄── PE8 (未上电时 OE=0 高阻态!)

  工业 24V/12V 三色信号塔 + 蜂鸣器 (严禁直连 GPIO!):
  PG10 (TOWER_GREEN) ─[1kΩ]─► G [Q_G: AO3400 NMOS] ──► 绿灯负极 (正极接 12V)
  PG11 (TOWER_RED)   ─[1kΩ]─► G [Q_R: AO3400 NMOS] ──► 红灯负极
  PG12 (TOWER_YEL)   ─[1kΩ]─► G [Q_Y: AO3400 NMOS] ──► 黄灯负极
  PG14 (BUZZER_EN)   ─[1kΩ]─► G [Q_B: AO3400 NMOS] ──► 有源蜂鸣器负极 (并接 1N4148)
```

### 4.2 外购成品模块 vs 自制电路/夹具 BOM 与制作工艺说明

| 序号 | 来源标签 | 器件/模块名称与推荐型号 | 关键规格 / 采购关键词 | 参考价 (CNY) | 工程选型与工艺要点 |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | **`[外购成品模块]`** | **8 路 5 V 光耦隔离继电器模块** | 独立 `JD-VCC` 5 V 线圈供电，光耦隔离，内置续流二极管；关键词：`8路光耦隔离继电器模块 5V` | ¥25 | 严禁从 NUCLEO USB 5V 取电，必须使用独立 5 V 电源驱动线圈防 USB 瞬断 |
| 2 | **`[外购成品模块]`** | **16 路模拟多路复用器模块 (`CD74HC4067`)** | 3.3 V 供电，16 选 1 双向模拟开关，导通阻抗约 70 Ω；关键词：`CD74HC4067 16路模拟开关模块` | ¥8 | 配合 `ADC1` 实现 16 路 DUT 测试点电压低成本分时巡检 |
| 3 | **`[外购成品模块]`** | **双路 CAN-FD 高速收发器模块 ×2 (`TJA1051T/3`)** | 3.3 V VIO + 5 V VCC，支持 5 Mbps CAN-FD（勿买老款 TJA1050）；关键词：`TJA1051T/3 CANFD 模块` | ¥28 | 支持治具开班前 `FDCAN1 ↔ FDCAN2` 自环回自检与 DUT 节点诊断 |
| 4 | **`[外购成品模块]`** | **热插拔总线隔离/电平转换模块套件** | `PCA9517A` I2C 缓冲器 + `TXS0104E` 4 路双向电平转换（带 OE 高阻使能）；关键词：`PCA9517A 模块`、`TXS0104E 模块` | ¥26 | 彻底阻断 DUT 未供电时的寄生倒灌（Back-Powering） |
| 5 | **`[外购成品模块]`** | **工业 12 V 三色信号塔 + 有源蜂鸣器** | 红/黄/绿 LED 指示塔灯 + 12 V 有源蜂鸣器；关键词：`工业三色灯 12V` | ¥35 | 产线远距离声光辨识 Pass/Fail/Busy |
| 6 | **`[自制电路/夹具]`** | **通用 FCT 母板接口载板（带塔灯 NMOS 驱动与分压钳位）** | 2 层 FR-4 PCB（100×120 mm）或双面洞洞板 + 2×19 pin Morpho 排母 + 16 路 `10kΩ/10kΩ` 分压+`BAT54S` 钳位 + 4 路 `AO3400` 塔灯/蜂鸣器低边驱动 + 40-pin 牛角座快拆母座 | ~¥45（打样+散件） | 见下方**自制工艺 1**（实现母板 100% 复用、5 分钟换线） |
| 7 | **`[自制电路/夹具]`** | **按 DUT 定制的 Pogo-pin 弹簧针床测试架** | 5 mm 亚克力/防静电电木上下板 + `GH-301-AM` 快速下压夹钳 + `P75-E2` 镀金梅花头探针与 `R75-3W` 针套 + 压合到位微动开关（常闭接 `PE4`） | ~¥85（单套） | 见下方**自制工艺 2**（高速总线旁紧邻加 GND 回流针） |

#### 自制母板与针床夹具制作及上电前自检

1. **自制工艺 1（通用控制母板载板）**：
   - **电源分区**：在母板入口部署独立的 `12 V → 5 V (2 A)` 降压模块，专供继电器线圈与 CAN 收发器 5 V；12 V 直接给三色塔灯正极，`AO3400` NMOS 低边驱动栅极均加 `10 kΩ` 下拉电阻防上电误响。
   - **牛角座快拆接口**：将 16 路分压输入、I2C/I3C/SPI/UART/CAN 隔离后信号与继电器输出统一汇总至标准 **40-pin IDC 牛角座（或航空插头）**，每换一款待测板只需插拔排线更换针床子卡。
   - **接入 NUCLEO 前自检**：先给母板通 12 V 独立电源，确认 5 V 轨输出正常且未倒灌至 NUCLEO 3.3 V 排针；用 3.3 V 触碰 `PG10/11/12/14` 确认三色灯与蜂鸣器正常动作，触碰 `PF0..7` 逐一听继电器清脆吸合声。
2. **自制工艺 2（Pogo-pin 弹簧针床夹具）**：
   - **高速信号回流设计**：SPI2、I3C1 与 TIM2 测频探针的导线长度控制在 **< 15 cm**，并与相邻 GND 探针组成双绞线，大幅降低边沿过冲与串扰；微动开关（`PE4`）采用**常闭（NC）接法**（压合到位闭合接地、松开或断线拉高触发急停），确保开关损坏时默认安全断电。
   - **机械与通断自检**：压合空针床确认所有探针垂直压缩 `1/2 ~ 2/3` 行程；用万用表通断档逐针核对 40-pin 排座到每一根探针的导通阻值 `< 0.5 Ω` 且相邻针间绝缘。

### 4.3 NUCLEO-C5A3ZG 零冲突引脚分配总表（Sys02）

> **核实说明**：本系统**不启用板载以太网 RMII**，因此除板载调试与晶振脚外资源极为充裕；同时刻意将 SPI 分配至 **`SPI2`** 避开 `PA5/LD1 (SB8)` 冲突。表中扩展外设引脚复用号与排针位置 `[请以官方 DS15137 引脚表及 UM3616 原理图核对，且若复用原 ETH 焊桥关联引脚需确认对应 SB 断开状态]`。

| MCU 引脚 | 功能模块 | 信号名称 | 冲突校验与工程备注 |
| :--- | :--- | :--- | :--- |
| `PA11` / `PA12` | `USB_FS` | `USB_DM / USB_DP` | 板载用户 USB-C 口，主上位机通信通道 |
| `PA0` | `ADC1` | `MUX_VOLT_IN` | 经 `CD74HC4067` 分时巡检 16 路 DUT 电压 |
| `PB8` / `PB9` | `I2C1` | `DUT_I2C_SCL / SDA` | 经 `PCA9517A` 热插拔隔离接 DUT |
| `PB10` / `PB11` | `I3C1` | `DUT_I3C_SCL / SDA` | `[I3C1 具体可选引脚以 DS15137 核对]`，支持动态地址分配 |
| `PB12/PB13/PB14/PB15` | `SPI2` | `CS/SCK/MISO/MOSI` | 避开 `SPI1/PA5`；注 `PB13` 若原连 ETH_TXD1 需确认 UM3616 焊桥或改至 `SPI3 (PC10/11/12)` |
| `PD5` / `PD6` | `USART2` | `DUT1_UART_TX / RX` | 接被测板主串口，LPDMA2 循环接收日志 |
| `PD8` / `PD9` | `USART3` | `DUT2_UART_TX / RX` | 第二路被测板串口或与 USART2 环回自检 |
| `PD0` / `PD1` | `FDCAN1` | `CAN1_RX / TX` | 接 1# `TJA1051T/3` CAN-FD 收发器 |
| `PB5` / `PB6` | `FDCAN2` | `CAN2_RX / TX` | 接 2# `TJA1051T/3` CAN-FD 收发器 |
| `PA15` | `TIM2_CH1` | `DUT_FREQ_IC_IN` | 32 位高精度频率/占空比输入捕获（避开 SWD `PA13/14`） |
| `PF0..PF7` | `GPIO_OUT` | `RLY_CTRL_1..8` | 8 路光耦继电器控制（避开 PD0/1 CAN1） |
| `PE0..PE3`, `PE5` | `GPIO_OUT` | `MUX_S0..S3`, `MUX_EN_N` | 16 路模拟开关选址与使能 |
| `PE4` | `EXTI4` | `JIG_CLOSED_SW` | 针床压合到位微动开关（常闭接法防断线失效，上拉输入） |
| `PE7` / `PE8` | `GPIO_OUT` | `I2C_BUF_EN` / `SPI_OE` | 总线隔离缓冲器使能（未供电前保持低电平高阻态） |
| `PA5` / `PG1` / `PG2` | `BSP_LED` | `LD1(PASS)`/`LD2(FAIL)`/`LD3(BUSY)` | 板载状态指示；`PG10/11/12/14` 同步驱动外部三色塔灯与蜂鸣器 |
| `PC13` | `EXTI13` | `B1_MANUAL_START` | 手动启动或单步复测按钮 |

---

## 5. 单片机 FW 开发（MCU Firmware Development）

### 5.1 STM32CubeMX2（HAL2）多总线配置摘要

- **Clock**：48 MHz HSE → PLL1 = 144 MHz；`FDCAN` 内核时钟配置为 **48 MHz**（或 PLLQ = 80 MHz，便于精确分频 500 kbps / 2 Mbps / 5 Mbps CAN-FD 比特率）；`USB` 独立使用 **48 MHz** 时钟。
- **Middleware**：启用 **USB Device (CDC Class)** 与 **FreeRTOS (CMSIS-RTOS v2)**，堆空间 `configTOTAL_HEAP_SIZE = 32768`（256 KB SRAM 极为充裕）。
- **DMA 隔离**：`LPDMA1` 服务 `ADC1`（CH0）与 `TIM2` 捕获（CH1）；`LPDMA2` 服务 `USART2 RX`（CH0）、`USART3 RX`（CH1）、`SPI2 TX/RX`（CH2/CH3）。

### 5.2 分层固件与表驱动 FCT 测试引擎设计

为了实现**换测一款新 PCB 无需重写底层 C 代码**，应用层采用**表驱动测试序列器（Table-Driven Test Sequencer）**，每个测试步骤实现统一接口 `fct_step_rc_t (*run)(const fct_step_cfg_t *cfg, fct_step_res_t *res)`。

#### 核心多总线协同 C 代码（`app_fct_sequencer.c`）

```c
#include "stm32c5xx_hal.h"
#include "bsp_nucleo_c5a3zg.h"
#include <string.h>
#include <stdio.h>

extern hal_i2c_handle_t   hi2c1;
extern hal_spi_handle_t   hspi2;
extern hal_fdcan_handle_t hfdcan1;
extern hal_fdcan_handle_t hfdcan2;
extern hal_tim_handle_t   htim2;

/* 单项 FCT 测试结果 */
typedef struct {
    uint8_t  step_id;
    uint16_t err_code;      /* 0x0000 = PASS */
    float    measured_val;
    char     detail[48];
} fct_item_result_t;

/* 全局急停标记：针床抬起 EXTI4 中断置位 */
static volatile uint8_t s_jig_opened_abort = 0U;

/* 1. 安全上电/断电顺序控制（严格保证：先供电后开信号；先关信号后断电） */
void FCT_Bus_SafePowerSequence(uint8_t power_on)
{
    if (power_on) {
        /* 闭合主供电继电器 K1 (PF0) */
        HAL_GPIO_WritePin(GPIOF, GPIO_PIN_0, HAL_GPIO_PIN_SET);
        HAL_Delay(120); /* 等待 DUT 电源轨与 MCU 复位稳定 */
        /* 再使能 I2C/SPI 热插拔隔离缓冲器 (PE7/PE8) */
        HAL_GPIO_WritePin(GPIOE, GPIO_PIN_7 | GPIO_PIN_8, HAL_GPIO_PIN_SET);
    } else {
        /* 先彻底隔离所有数字信号线，防倒灌 */
        HAL_GPIO_WritePin(GPIOE, GPIO_PIN_7 | GPIO_PIN_8, HAL_GPIO_PIN_RESET);
        HAL_Delay(5);
        /* 再断开所有继电器 */
        HAL_GPIO_WritePin(GPIOF, 0x00FFU, HAL_GPIO_PIN_RESET);
    }
}

/* EXTI4 夹具打开保护回调：最高优先级立刻切断供电 */
void FCT_JigSafety_OnOpenISR(void)
{
    s_jig_opened_abort = 1U;
    HAL_GPIO_WritePin(GPIOE, GPIO_PIN_7 | GPIO_PIN_8, HAL_GPIO_PIN_RESET);
    HAL_GPIO_WritePin(GPIOF, 0x00FFU, HAL_GPIO_PIN_RESET);
}

/* 2. I2C1 自动总线探测（带超时与总线上拉异常检测） */
uint16_t FCT_Test_I2cProbe(const uint8_t *expected_addrs, uint8_t count, fct_item_result_t *res)
{
    uint8_t found = 0U;
    for (uint8_t i = 0U; i < count; i++) {
        uint16_t dev_addr = (uint16_t)(expected_addrs[i] << 1);
        if (HAL_I2C_IsDeviceReady(&hi2c1, dev_addr, 2U, 20U) == HAL_OK) {
            found++;
        }
    }
    res->measured_val = (float)found;
    snprintf(res->detail, sizeof(res->detail), "FOUND=%u/%u", found, count);
    res->err_code = (found == count) ? 0x0000U : 0x0201U; /* ERR_BUS_NACK */
    return res->err_code;
}

/* 3. SPI2 Flash JEDEC ID 读取校验（如 W25Q64 -> 0xEF4017） */
uint16_t FCT_Test_SpiFlashId(uint32_t expected_jedec, fct_item_result_t *res)
{
    uint8_t tx[4] = { 0x9FU, 0xFFU, 0xFFU, 0xFFU };
    uint8_t rx[4] = { 0 };

    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, HAL_GPIO_PIN_RESET); /* CS Low */
    hal_status_t st = HAL_SPI_TransmitReceive(&hspi2, tx, rx, 4U, 50U);
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_12, HAL_GPIO_PIN_SET);   /* CS High */

    uint32_t jedec = ((uint32_t)rx[1] << 16) | ((uint32_t)rx[2] << 8) | rx[3];
    res->measured_val = (float)jedec;
    snprintf(res->detail, sizeof(res->detail), "JEDEC=0x%06lX", (unsigned long)jedec);
    if (st != HAL_OK) {
        res->err_code = 0x0006U; /* ERR_TIMEOUT */
    } else {
        res->err_code = (jedec == expected_jedec) ? 0x0000U : 0x0201U;
    }
    return res->err_code;
}

/* 4. 双路 FDCAN 环回自检 / DUT CAN-FD 节点诊断 */
uint16_t FCT_Test_FdcanDiag(uint32_t tx_id, uint32_t expect_rx_id, fct_item_result_t *res)
{
    uint8_t tx_data[8] = { 0x55U, 0xAAU, 0x01U, 0x02U, 0x03U, 0x04U, 0xC5U, 0xA3U };
    uint8_t rx_data[8] = { 0 };
    uint32_t t0 = HAL_GetTick();

    /* 发送诊断请求帧（HAL2 FDCAN 封装发送函数，参数见 CubeMX2 生成定义） */
    if (!BSP_FDCAN_SendStdFrame(&hfdcan1, tx_id, tx_data, 8U)) {
        res->err_code = 0x0202U; /* ERR_CAN_BUSOFF */
        snprintf(res->detail, sizeof(res->detail), "CAN1_TX_FAIL");
        return res->err_code;
    }

    /* 等待 100 ms 内收到回包（自检时由 FDCAN2 收，测 DUT 时由 FDCAN1 收回包） */
    while ((HAL_GetTick() - t0) < 100U) {
        uint32_t rx_id = 0U;
        if (BSP_FDCAN_TryReadFrame(&hfdcan1, &rx_id, rx_data, 8U) && rx_id == expect_rx_id) {
            uint32_t rtt = HAL_GetTick() - t0;
            res->measured_val = (float)rtt;
            snprintf(res->detail, sizeof(res->detail), "RX=0x%03lX,RTT=%lums",
                     (unsigned long)rx_id, (unsigned long)rtt);
            res->err_code = 0x0000U;
            return 0x0000U;
        }
    }
    res->err_code = 0x0006U; /* ERR_TIMEOUT */
    snprintf(res->detail, sizeof(res->detail), "CAN_NO_RESP");
    return res->err_code;
}

/* 5. 三色信号塔 + 板载 LED + 蜂鸣器结果指示 */
void FCT_Ui_IndicateResult(uint8_t is_pass)
{
    /* 先清除全部状态灯（注意 LD2/PG1, LD3/PG2 低有效） */
    HAL_GPIO_WritePin(BSP_LED1_PORT, BSP_LED1_PIN, HAL_GPIO_PIN_RESET);
    HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_SET);
    HAL_GPIO_WritePin(BSP_LED3_PORT, BSP_LED3_PIN, HAL_GPIO_PIN_SET);
    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10 | GPIO_PIN_11 | GPIO_PIN_12, GPIO_PIN_RESET);

    if (is_pass) {
        HAL_GPIO_WritePin(BSP_LED1_PORT, BSP_LED1_PIN, HAL_GPIO_PIN_SET); /* LD1 绿亮 */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_10, HAL_GPIO_PIN_SET);          /* 外部绿塔灯 */
        /* 蜂鸣器清脆短鸣 1 声 (120 ms) */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_14, HAL_GPIO_PIN_SET);
        HAL_Delay(120);
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_14, HAL_GPIO_PIN_RESET);
    } else {
        HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_RESET); /* LD2 红亮 */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_11, HAL_GPIO_PIN_SET);            /* 外部红塔灯 */
        /* 蜂鸣器告警短鸣 3 声 */
        for (uint8_t i = 0U; i < 3U; i++) {
            HAL_GPIO_WritePin(GPIOG, GPIO_PIN_14, HAL_GPIO_PIN_SET);
            HAL_Delay(150);
            HAL_GPIO_WritePin(GPIOG, GPIO_PIN_14, HAL_GPIO_PIN_RESET);
            HAL_Delay(100);
        }
    }
}
```

---

## 6. 通讯协议设计（Communication Protocol Design）

### 6.1 多总线治具标准 SCPI 指令集（经 USB CDC 承载）

| 指令 | 功能描述 | 响应示例 |
| :--- | :--- | :--- |
| `FCT:SELFTEST?` | 治具开班前自环回自检（CAN1↔CAN2, UART2↔3, TIM 测频） | `OK PASS,CAN=0.3ms,UART=OK,FREQ=1000.01Hz` |
| `GPIO:RELAY 0x01` | 置位 8 路继电器掩码（调试单步控制） | `OK MASK=0x01` |
| `MEAS:MUX? 0 5` | 巡检 `CD74HC4067` 通道 0~5 电压 | `OK CH0=5.01,CH1=3.30,CH2=1.80,CH3=3.29,CH4=0.01,CH5=2.50` |
| `BUS:I2C:SCAN 1` | 扫描 DUT I2C1 在线地址 | `OK ADDR=0x3C,0x50` |
| `BUS:I3C:ENTDAA` | 执行 I3C 动态地址分配枚举 | `OK COUNT=1,DA=0x08` |
| `BUS:SPI:ID? 2` | 读取 SPI2 连接的 Flash JEDEC ID | `OK JEDEC=0xEF4017` |
| `CAN:DIAG 1 0x100 0x101` | 向 DUT 发送 `0x100` 诊断帧并校验 `0x101` 回复 | `OK RX=0x101,RTT=1ms` |
| `MEAS:FREQ? TIM2` | 测量 DUT 时钟/PWM 频率与占空比 | `OK FREQ=32768.2Hz,DUTY=50.01%` |
| `FCT:RUN ALL` | 执行完整多总线 FCT 测试序列并返回总结果 | `OK PASS,ITEMS=7/7,TIME=4.12s` |

### 6.2 产线多总线 C# / .NET 8+ 自动测试运行器（支持配置化 JSON 规格书）

在 `FctHostRunner` 工程中直接运行以下 C# 代码，通过 `System.Text.Json` 加载产品测试规格书（换线测试新产品只需替换 JSON 配置，零代码改动）：

```csharp
// Sys02MultiBusFctRunner.cs - 通用多总线 PCB FCT 自动测试引擎 (.NET 8+)
using System.Diagnostics;
using System.Globalization;
using System.Text;
using System.Text.Json;
using FctHost;

namespace FctHost.Sys02;

public sealed record FctStepSpec(string Name, string Cmd, string ExpectContains);
public sealed record DutProfile(string Model, List<FctStepSpec> Steps);
public sealed record StepResult(string Step, string Response, bool Pass);
public sealed record MultiBusReport(
    string Timestamp,
    string Model,
    string Sn,
    string Result,
    double ElapsedSeconds,
    List<StepResult> Details);

public static class Sys02MultiBusFctRunner
{
    // 换线时可改为 File.ReadAllText("profiles/iot_gw_v2.json") 动态加载，无需重新编译！
    private const string DefaultProfileJson = """
    {
      "Model": "IOT_GATEWAY_REV2",
      "Steps": [
        { "Name": "POWER_MUX",  "Cmd": "MEAS:MUX? 0 2",          "ExpectContains": "CH1=3.3" },
        { "Name": "I2C_SCAN",   "Cmd": "BUS:I2C:SCAN 1",         "ExpectContains": "0x50" },
        { "Name": "SPI_FLASH",  "Cmd": "BUS:SPI:ID? 2",          "ExpectContains": "0xEF4017" },
        { "Name": "FDCAN_DIAG", "Cmd": "CAN:DIAG 1 0x100 0x101", "ExpectContains": "OK RX=0x101" },
        { "Name": "CLK_FREQ",   "Cmd": "MEAS:FREQ? TIM2",        "ExpectContains": "FREQ=3276" }
      ]
    }
    """;

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM5"; // 用户 USB CDC 端口号
        DutProfile profile = JsonSerializer.Deserialize<DutProfile>(DefaultProfileJson)!;

        using var client = new FctClient(port, 115200, timeoutMs: 3000);
        Console.WriteLine($"Self-Test: {await client.SendScpiAsync("FCT:SELFTEST?")}");

        Console.Write("扫描 DUT 条码 (SN): ");
        string sn = (Console.ReadLine()?.Trim() is { Length: > 0 } s) ? s : "GW20260001";

        MultiBusReport report = await ExecuteProfileAsync(client, sn, profile);
        Console.WriteLine($"==> [{report.Sn}] {report.Result} ({report.ElapsedSeconds:F2}s)");

        await AppendCsvAsync("sys02_multibus_fct_report.csv", report);
    }

    private static async Task<MultiBusReport> ExecuteProfileAsync(FctClient client, string sn, DutProfile profile)
    {
        var sw = Stopwatch.StartNew();
        var stepResults = new List<StepResult>();
        bool allPass = true;

        await client.SendScpiAsync("FCT:POWER ON"); // 安全顺序：先供电，后使能总线隔离器
        try
        {
            foreach (FctStepSpec step in profile.Steps)
            {
                string resp = await client.SendScpiAsync(step.Cmd);
                bool ok = resp.StartsWith("OK", StringComparison.OrdinalIgnoreCase)
                          && resp.Contains(step.ExpectContains, StringComparison.OrdinalIgnoreCase);
                stepResults.Add(new StepResult(step.Name, resp, ok));
                if (!ok)
                {
                    allPass = false;
                    break; // 遇关键项失败快速中止 (Fail-Fast) 提升节拍
                }
            }
        }
        finally
        {
            await client.SendScpiAsync("FCT:POWER OFF"); // 无论成败，务必先断信号再断电!
        }

        await client.SendScpiAsync($"FCT:IND {(allPass ? "PASS" : "FAIL")}");
        sw.Stop();

        return new MultiBusReport(
            Timestamp: DateTime.Now.ToString("yyyy-MM-ddTHH:mm:ss"),
            Model: profile.Model,
            Sn: sn,
            Result: allPass ? "PASS" : "FAIL",
            ElapsedSeconds: Math.Round(sw.Elapsed.TotalSeconds, 2),
            Details: stepResults);
    }

    private static async Task AppendCsvAsync(string path, MultiBusReport rep)
    {
        bool writeHeader = !File.Exists(path) || new FileInfo(path).Length == 0;
        var sb = new StringBuilder();
        if (writeHeader)
            sb.AppendLine("Timestamp,Model,SN,Result,Elapsed_s,DetailsJson");

        string detailsJson = JsonSerializer.Serialize(rep.Details).Replace("\"", "\"\"");
        sb.AppendLine(string.Create(CultureInfo.InvariantCulture,
            $"{rep.Timestamp},{rep.Model},{rep.Sn},{rep.Result},{rep.ElapsedSeconds:F2},\"{detailsJson}\""));
        await File.AppendAllTextAsync(path, sb.ToString(), Encoding.UTF8);
    }
}
```

---

## 7. 调试（Debugging）

### 7.1 系统级多总线集成排错重点

1. **Pogo-pin 接触阻抗与针床抖动**：普通尖头探针在氧化焊盘上易产生 > 2 Ω 接触阻抗，导致 SPI 20 MHz 边沿畸变或 I2C NACK。**调试技巧**：用逻辑分析仪（24 MHz 8 通道）同时抓取治具侧与 DUT 侧波形，对比上升沿时间（$t_r$）与过冲，针对高频 SPI/I3C 探针务必选用**梅花头/皇冠头镀金大弹力探针**，并在每组高速总线旁紧邻放置一根 **GND 回流探针**。
2. **继电器吸合电磁干扰（EMI）复位 USB**：继电器线圈断电反电动势若直接串入 NUCLEO 5 V 电源，会导致 PC 端 USB CDC 瞬断重枚举。**解决**：继电器驱动板严格采用独立 5 V 电源 + 光耦隔离，继电器线圈两端反向并联续流二极管，并在 USB-C 数据线上靠近接口处确认板载 ESD 完好。

### 7.2 常见故障排查表

| 故障现象 | 根因定位 | 解决措施 |
| :--- | :--- | :--- |
| 某块坏板 I2C SDA 被拉死为低电平后，后续所有好板全报 `ERR_BUS_NACK` | STM32 `I2C1` 外设进入 `BUSY` 挂死状态未恢复 | 在每次 I2C 探测失败后执行 **9 个 SCL 脉冲总线解锁程序** 并软件复位 `I2C1` 外设；同时确认 `PCA9517A` 在换板期间拉低 `EN` 隔离 |
| `SPI2` 读回 Flash ID 全为 `0xFF` 或 `0x00` | 探针未压到位、隔离芯片 `TXS0104E` 驱动能力弱导致 18 MHz 波形衰减，或 DUT 主控正在占用 SPI 总线 | 先将治具 `K2` 继电器拉低 **DUT 的 `NRST` 引脚使被测 MCU 保持复位高阻态**，再由治具接管 SPI 总线校验 Flash；将 SPI 时钟降至 4~8 MHz 提高探针余量 |
| `FDCAN` 自环回通过，但接被测板始终超时 | DUT 侧未焊 120 Ω 终端电阻导致差分反射，或波特率采样点不匹配 | 闭合治具 `K7` 程控接入 120 Ω 终端电阻，用示波器测 `CANH-CANL` 差分幅值（应 ≈ 2.0 V），确认双方仲裁/数据段采样点均在 75%~80% |
| 针床压合瞬间误触发两次测试 | 微动开关机械弹跳（5~15 ms）触发多次 `EXTI4` | 在软件中做 50 ms 持续低电平消抖，且只有状态机处于 `IDLE` 时才响应新触发 |

---

## 8. 步骤手册（Step-by-Step Lab Manual）

1. **治具底板搭建**：在通用洞洞板或定制转接板上焊接 8 路继电器接口、16 路 `CD74HC4067` 模拟开关、2 颗 `TJA1051T/3` CAN 收发器及 `PCA9517A`/`TXS0104E` 缓冲器，使用独立 5 V/12 V 电源供电并与 NUCLEO 共地。
2. **USB CDC 与自环回验证**：使用两根 USB-C 线分别连 `CN1`（烧录调试）和用户 USB-C 口（产线通信）。烧录工程后，向用户 USB CDC 口发送 `FCT:SELFTEST?`，确认内部自环回（CAN1↔CAN2、UART2↔3、测频）全部返回 `OK PASS`。
3. **搭建“黄金模拟 DUT（Golden Sample）”**：在另一块面包板上放置 W25Q64 Flash、AT24C02 EEPROM、1 个 1 kHz 方波源（或另一块单片机）模拟被测板，用杜邦线/排针接入治具载板接口。
4. **全自动 C# / .NET 8+ 测试验收**：
   - 运行 `dotnet run -- COM5`，观察三色灯（测试中亮蓝/黄灯，完成后绿灯亮+短鸣 1 声）与生成的 `sys02_multibus_fct_report.csv`。
   - **故障注入测试**：拔掉 AT24C02（模拟漏焊）→ 精确报 `I2C_SCAN FAIL` 并亮红灯三连鸣；测试中途松开压合微动开关 → 立即急停切断供电。

---

## 9. 总结（Summary）

### 9.1 核心收获

- 掌握了 **“供电与信号严格隔离（Power-Before-Signal）”** 这一商业 FCT 治具最底层的硬件工程规范。
- 掌握了如何将 **NUCLEO-C5A3ZG 的 118 GPIO + I2C/I3C/SPI/UART/双 FDCAN/32-bit TIM/USB FS** 编排为一套零冲突、表驱动、可自检的工业级通用测试平台。

### 9.2 商业化治具与夹具升级路径

- **机械结构**：将通用母板装入金属屏蔽机箱（后板引出 USB-B/网口/24V 电源/塔灯航插），顶部采用快速卡扣式亚克力/电木针床套件，不同客户项目只需加工低成本的针床上下板（成本 ¥600~¥1500/套），**母板 100% 复用**。
- **多工位并行（一拖二/一拖四）**：得益于 STM32C5A3 144 MHz 算力与丰富的串口/模拟通道，可将本系统升级为双穴（Dual-Site）同步测板，单工位产能翻倍。

### 9.3 系统验收自查表

- [ ] 治具未接 DUT 时，`FCT:SELFTEST?` 100% 通过。
- [ ] 供电与总线隔离严格遵守“先供电后开信号、先关信号后断电”，实测无寄生电压倒灌。
- [ ] 针床微动开关松开时 `< 1 ms` 切断全部继电器与电源。
- [ ] 依次验证 I2C 探测、SPI Flash ID、UART 日志、FDCAN 诊断、TIM2 测频 5 大功能项，故障注入拦截率 100%。
- [ ] 脱离 ST-LINK 仅接用户 USB-C 口时，C# / .NET 8+ 上位机连续运行 50 轮测试零断连、零误码。
