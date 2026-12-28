# 阶段二实战系统 3：精密闭环电机/执行器驱动与产线老化测试系统

> **系统定位**：在电动工具、机器人关节、医疗精密泵阀、智能窗帘/门锁以及工业伺服执行器等机电电子产品中，**高响应闭环磁场定向控制（FOC）** 与 **出厂前的自动化负载老化测试（Burn-in & EOL Test）** 决定了产品的静音性、能效与失效率。本系统基于 **NUCLEO-C5A3ZG（STM32C5A3ZGT6，144 MHz Cortex-M33 + FPU + CORDIC）**，协同 **高级电机控制定时器 `TIM1`（6 路互补 PWM + 死区 + 硬件刹车）、32 位编码器 `TIM2`、外置三相/母线精密检流运放（INA240）、双路同步 `ADC1/ADC2` 中心对齐采样、`CORDIC` 硬件三角加速、`COMP1` 硬件过流锁存、`FDCAN1` + `USB CDC` 实时波形遥测与 `IWDG/WWDG` 双看门狗守护**，打通“单板精密驱控 → 双机对拖产线老化测试”完整工程闭环。
>
> **硬件基准对齐声明**：依据官方 **DS15137 / RM0522** 与 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)，STM32C5A3ZGT6 **片内无 OPAMP**，内置 **3×12-bit ADC、1×COMP1、1×CORDIC 与 2×16-bit 高级电机定时器**。因此三相相电流与母线总电流采样严格采用**外置高频 PWM 抑制型检流运放（INA240A2，Gain=50 V/V，双向 1.65 V 偏置）**，其出色的 PWM 共模瞬变抑制（CMRR 132 dB）在真实电机驱动板上远优于普通片内运放。下位机固件采用 **C (STM32CubeC5 HAL2)**，上位机波形遥测与老化 EOL 引擎采用 **C# / .NET 8+**。
>
> **前置单模块学习依赖（Stage 1）**：[Ch04 基本定时器](../stage1-single-modules/ch04-timers-basic-gp-lptim.md) · [Ch05 高级互补 PWM 与编码器](../stage1-single-modules/ch05-timers-pwm-ic-encoder.md) · [Ch06 同步双 ADC](../stage1-single-modules/ch06-adc-lpdma-awd.md) · [Ch08 COMP1 硬件过流刹车](../stage1-single-modules/ch08-comp-overcurrent-protection.md) · [Ch09 CORDIC 硬件三角加速](../stage1-single-modules/ch09-cordic-math-accel.md) · [Ch16 USB CDC 遥测](../stage1-single-modules/ch16-usb-fs-cdc-hid.md) · [Ch17 FDCAN 控制网](../stage1-single-modules/ch17-fdcan-protocol.md) · [Ch19 双看门狗](../stage1-single-modules/ch19-rtc-and-watchdogs.md)。

---

## 1. 设计概念（Design Concepts）

### 1.1 20 kHz 硬实时 FOC 电流环与硬件保护架构

精密无刷直流/永磁同步电机（BLDC/PMSM）驱动的核心难点在于 **“微秒级硬实时确定性”**：在 20 kHz PWM 载波周期（仅 **50 µs**）内，系统必须精准完成“**PWM 中点触发 ADC 同步采样 → 读取编码器电角度 → CORDIC 硬件算 $\sin/\cos$ → Clarke/Park 变换 → $I_d/I_q$ PI 调节 → SVPWM 占空比更新**”，同时不能被 CAN/USB 遥测通信打断，且任何相间短路必须由纯硬件在 **< 1.5 µs** 内关断全部 6 颗功率 MOSFET。

本系统如何发挥 **STM32C5A3ZGT6** 的硬件协同优势：

1. **中心对齐 PWM 与精准中点触发（避开开关毛刺）**：
   - `TIM1` 工作于 **Center-Aligned Mode 1**（20 kHz，向上/向下对称计数），利用硬件死区生成器（DTG）在 `CH1/1N`、`CH2/2N`、`CH3/3N` 三对互补输出间插入 **500 ns ~ 1 µs 硬件死区**，从物理上杜绝上下桥臂直通炸管。
   - 在 `TIM1` 计数器到达波谷（`CNT == 0`，此时下桥臂三颗 MOSFET 全部导通）的瞬间，硬件自动发出 **`TIM1_TRGO2`** 脉冲，同步触发 **`ADC1`（采样 $I_a$ 与 $V_{bus}$）** 和 **`ADC2`（同步采样 $I_b$ 与驱动板温度）** 注入通道转换（Injected Group），完美避开 MOS 开关边沿的强烈振铃干扰！根据基尔霍夫定律，$I_c = -(I_a + I_b)$，仅需 2 路同步电流采样即可重构完整三相电流。
2. **CORDIC 硬件协处理器提速 FOC 核心计算**：
   - 在 50 µs 周期内，若用软件泰勒展开计算 `sinf/cosf`，耗时约 4~6 µs；启用 STM32C5A3 片内 **`CORDIC`**（Q1.31 定点格式，6 周期高精度模式），单次同步计算 $(\cos\theta, \sin\theta)$ 仅耗时 **< 0.2 µs**，将整个 FOC 电流环中断执行时间压低至 **< 12 µs（CPU 占用率 < 24%）**，留出充裕算力跑速度外环、振动 FFT 诊断与实时波形上传。
3. **两级硬保护 + 双看门狗防飞车**：
   - **第一级（µs 级）**：母线总电流经 `INA240` 输出直连片内 **`COMP1_INP`**，超过过流门限（如 15 A）时，硬件直驱 **`TIM1_BKIN`** 瞬间将 6 路 PWM 拉至高阻/安全关断态并硬锁存。
   - **第二级（ms 级）**：`ADC1` 模拟看门狗（AWD1）监控母线泵升过压（如制动能量回馈导致 $V_{bus} > 30\text{ V}$），触发急停并投入制动泄放电阻；同时启用 **`WWDG`（窗口看门狗，监控 20 kHz 电流环节拍不卡死也不紊乱）+ `IWDG`（独立看门狗，防主循环死机）**。

### 1.2 无冲突多模块资源分配矩阵

| 资源类别 | 实例 / 通道 | 分配功能 | 触发源 / 关键参数 | 冲突与仲裁说明 |
| :--- | :--- | :--- | :--- | :--- |
| **高级电机 TIM** | `TIM1` | 6 路互补 PWM (`CH1/1N, CH2/2N, CH3/3N`) + `BKIN` 刹车 | 144 MHz，中心对齐 20 kHz（ARR=3600），死区 800 ns | 硬件 `TRGO2` 在下溢点触发 ADC1/2 注入采样 |
| **正交编码器** | `TIM2` (32-bit) | 电机 AB 相正交编码器计数（4 倍频） | Encoder Mode TI12，硬件数字滤波 `ICFilter = 6` | 32 位计数器连续运转数周不溢出，Z 相零点接 `EXTI` |
| **同步双 ADC** | `ADC1` + `ADC2` | 双路同步注入采样：`ADC1` 采 $I_a$ / $V_{bus}$；`ADC2` 采 $I_b$ / 温度 | Dual Injected Simultaneous Mode，由 `TIM1_TRGO2` 触发 | 仅在 `ADC1/2 JEOC` 中断执行 FOC 电流环 |
| **硬件保护** | `COMP1` | 母线/总相电流硬件过流急停 | 输出直连 `TIM1_BKIN`，滞回 20 mV | 独立于 CPU，软件跑飞仍可 < 1.5 µs 保护 MOSFET |
| **数学加速** | `CORDIC` | 硬件计算 $\sin\theta / \cos\theta$（FOC Park/逆 Park） | 轮询零等待（Q1.31，约 10~15 时钟周期） | 仅在 FOC 中断内独占访问，无多线程竞态 |
| **高速通信** | `FDCAN1` + `USB_FS` | `FDCAN1` 接入工业控制网/对拖负载台；`USB CDC` 1 kHz 遥测 | FDCAN 500k/2M bps；USB 12 Mbps (`LPDMA2` 协助) | 本系统不启用以太网，无引脚冲突 |
| **调速外环时基** | `TIM6` | 1 kHz 速度环/位置环 PID & 老化曲线状态机节拍 | 1 ms 周期中断 | 与 20 kHz 电流环严格分层解耦 |
| **双看门狗** | `WWDG` + `IWDG` | `WWDG` 守护实时控制节拍；`IWDG` 守护系统总存活 | 任意异常复位后 `TIM1` 引脚默认高阻态（外置下拉保安全） | 彻底杜绝电机失控飞车 |

### 1.3 NVIC 中断优先级仲裁表

| 抢占优先级 | 中断源 | 周期 / 触发事件 | 严格执行约束 |
| :---: | :--- | :--- | :--- |
| **0（最高）** | `TIM1_BRK_IRQn` / `COMP1_IRQn` | 硬件过流/外部急停按钮 | 硬件已关管；ISR 置位 `MOTOR_FAULT_OCP`，亮红灯 `LD2 (PG1=0)` |
| **1** | `ADC1_2_IRQn` (注入转换完成 JEOC) | **20 kHz (50 µs 周期)** | **唯一高实时核心**：读取 $I_a, I_b$、读 `TIM2`、调 `CORDIC`、执行 FOC + SVPWM 更新，**严禁调用任何阻塞 API 或 printf**，总耗时控制在 `< 12 µs` |
| **2** | `TIM6_IRQn` (速度外环与遥测抽样) | **1 kHz (1 ms 周期)** | M/T 法测速、速度 PI 调节输出 $I_q^*$、每 1 ms 将 1 帧快照写入无锁环形遥测队列 |
| **3** | `FDCAN1_IT0_IRQn` | 外部 CAN 速度/转矩指令 | 解析指令更新目标值（原子变量写入） |
| **4** | `USB_IRQn` / `LPUART1_IRQn` | PC 上位机控制与波形上传 | 主循环从无锁环形队列批量打包 Binary TLV 发送至 USB CDC |

---

## 2. 使用场景（Use Cases）

1. **电子产品核心机电控制器研发（如无刷电动工具、机器人协作关节、精密恒压水泵）**：
   - 利用 20 kHz 正弦波 FOC 替代传统六步方波换向，转矩脉动降低 **> 70%**，电机运行噪音直降 10~15 dB；通过 USB 1 kHz 实时遥测 $I_d/I_q$ 阶跃响应曲线，研发工程师无需购买昂贵的 CANoe 或功率分析仪即可精准整定 PI 参数。
2. **产线电机/执行器双机对拖 EOL 与老化测试台（End-of-Line & Burn-in Test）**：
   - 将 **待测驱动板/电机（DUT）** 与 **本系统驱动的陪测负载电机（Load Motor）** 通过联轴器刚性对拖：
     - **Step 1 空载正反转体检（5 s）**：自动阶梯调速 ±500 / ±1500 / ±3000 RPM，监测三相电流平衡度（排查功率管虚焊或电机绕组匝间短路）与编码器脉冲完整性（排查霍尔/光电码盘丢脉冲）。
     - **Step 2 额定负载对拖与效率评估（15 s）**：负载电机工作在**恒转矩制动（发电）模式**，施加精准反拖力矩，测试 DUT 驱动板在满载下的温升、母线电流与转速跌落。
     - **Step 3 堵转保护验证（2 s）**：负载电机锁轴，验证 DUT 能否在规定时间内正确触发限流保护而不烧毁。
     - **Step 4 批量老化日志追溯**：多台测试台通过 **`FDCAN1`** 串联至一台产线工控机，实时记录每台电机的 SN、空载电流、满载效率、最大温升并生成 Pass/Fail 报告。

---

## 3. 原理图（Schematic）

### 3.1 FOC 闭环驱控与产线老化测试系统框图

```mermaid
flowchart LR
    subgraph HOST["PC 上位机 / 产线老化监控站"]
        PLOT["C# .NET 8+ 实时遥测与老化 EOL 引擎"]
    end

    subgraph MCU["NUCLEO-C5A3ZG (STM32C5A3ZGT6 @ 144 MHz)"]
        TELEM["USB CDC / FDCAN1 遥测与指令引擎"]
        SPD_PI["1kHz 速度/位置外环 & 老化状态机 (TIM6)"]
        FOC_LOOP["20kHz 硬实时 FOC 电流环 (ADC1/2 JEOC ISR)"]
        CORDIC_HW["CORDIC 硬件三角协处理器 (sin/cos)"]
        TIM1_PWM["TIM1 6路互补 PWM + 死区 + BKIN 刹车"]
        TIM2_ENC["TIM2 32位正交编码器解码"]
        COMP_HW["COMP1 硬件母线过流保护"]
        WDG["WWDG + IWDG 双看门狗"]
    end

    subgraph PWR_STAGE["外置三相逆变与精密检流驱动板 (24V / 15A)"]
        DRV["三相栅极驱动器 (DRV8301 / FD6288) + 6xNMOS"]
        SENSE["外置双相 + 母线检流运放 (INA240A2 x3, G=50)"]
        MOTOR["BLDC / PMSM 电机 + ABZ 正交编码器"]
    end

    PLOT <-->|"USB CDC (Binary TLV 1kHz) / FDCAN1"| TELEM
    TELEM <--> SPD_PI
    SPD_PI -->|"目标 Iq_ref"| FOC_LOOP
    FOC_LOOP <-->|"Q1.31 角度 -> sin/cos"| CORDIC_HW
    TIM2_ENC -->|"实时电角度 & 转速"| FOC_LOOP
    TIM2_ENC --> SPD_PI
    FOC_LOOP -->|"SVPWM 占空比 CCR1..3"| TIM1_PWM
    TIM1_PWM -->|"TIM1_TRGO2 中点同步触发"| FOC_LOOP
    TIM1_PWM -->|"6路互补PWM"| DRV
    DRV --> MOTOR
    MOTOR -->|"ABZ 脉冲"| TIM2_ENC
    DRV -->|"Ia / Ib / Ibus 采样电阻"| SENSE
    SENSE -->|"ADC1/2 同步注入采样"| FOC_LOOP
    SENSE -->|"Ibus 硬件直连"| COMP_HW
    COMP_HW -->|"微秒级硬件刹车 BKIN"| TIM1_PWM
```

### 3.2 20 kHz 中心对齐 PWM 中点采样与 FOC 中断时序图

```mermaid
sequenceDiagram
    participant TIM1 as TIM1 (20kHz 中心对齐)
    participant ADC as ADC1+ADC2 (双路同步注入)
    participant CPU as Cortex-M33 + CORDIC (ISR)
    participant COMP as COMP1 (硬件过流保护)

    TIM1->>TIM1: 计数器下溢至 CNT=0 (下桥臂全导通时刻)
    TIM1->>ADC: 硬件发出 TRGO2 同步触发脉冲 (t = 0 µs)
    ADC->>ADC: 并行采样 Ia(ADC1) 与 Ib(ADC2) (耗时 ~0.6 µs)
    ADC->>CPU: 触发 JEOC 注入转换完成中断 (t ≈ 0.8 µs)
    CPU->>CPU: 读取 Ia/Ib & TIM2 编码器电角度 θ
    CPU->>CPU: CORDIC 硬件计算 sin(θ), cos(θ) (耗时 <0.2 µs)
    CPU->>CPU: Clarke -> Park -> Id/Iq PI -> 逆Park -> SVPWM
    CPU->>TIM1: 写入预装载寄存器 CCR1/CCR2/CCR3 (t ≈ 10 µs)
    Note over TIM1,CPU: 下一次更新事件平滑生效, 剩余 ~40 µs 供速度环/CAN/USB 使用
    opt 任意时刻发生相间短路或严重堵转
        COMP->>TIM1: COMP1 硬件直拉 BKIN 刹车 (延迟 <1.5 µs, 不经 CPU!)
        TIM1->>TIM1: 6 路 PWM 瞬间锁死关断并触发 BRK 中断
    end
```

---

## 4. 电路图（Circuit Diagram）

### 4.1 三相驱动级、外置 INA240 检流与硬件刹车接口（ASCII 原理图）

> **关键安全设计**：所有 6 路 PWM 栅极驱动输入端必须加装 **10 kΩ 下拉电阻至 GND**，确保 MCU 复位、烧录或看门狗重启瞬间引脚处于高阻态时，6 颗 MOSFET 绝对保持关断，防止开机瞬间直通炸板！

```text
================================================================================
模块 A: 三相逆变桥 + 外置双相/母线 INA240A2 精密检流电路
================================================================================
  DC_BUS (+24V, 并联 470µF/50V 低ESR电解 + 100nF 陶瓷电容 + TVS SMBJ33A)
       │
       ├──┬─────────────────┬─────────────────┐
       │  ▼ U相上管         ▼ V相上管         ▼ W相上管
       │ [Q1]              [Q3]              [Q5]     (6x NMOS, 如 HYG042N06 或集成 DRV8313)
       │  ├──► PHASE_U      ├──► PHASE_V      ├──► PHASE_W  ──► 接三相电机 U/V/W
       │ [Q2]              [Q4]              [Q6]
       │  │                 │                 │
       │ [Rs_a: 10mΩ 1%]  [Rs_b: 10mΩ 1%]    │        (下桥臂采相电流 Ia, Ib)
       │  ├──► INA240A2 #1  ├──► INA240A2 #2  │
       │  │    (G=50, REF=1.65V) (G=50, REF=1.65V)
       │  │    └─► PA0(ADC1_Ia) └─► PA6(ADC2_Ib)
       │  │                 │                 │
       └──┴─────────────────┴─────────────────┘
                            │
                    [Rs_bus: 10mΩ 2W] ──► INA240A2 #3 (G=50, 单向 REF=GND)
                            │              ├──► PC0 (ADC1_IBUS)
                          PGND             └──► PB1 (COMP1_INP -> 硬件直连 TIM1_BKIN!)
                                           * I_bus = 5.0A -> V_out = 5.0 * 0.01 * 50 = 2.50V
                                             触发 COMP1 硬件急停保护!

================================================================================
模块 B: 6 路互补 PWM 隔离缓冲 + 硬件急停按钮 + 编码器施密特滤波
================================================================================
  STM32C5A3 TIM1                      三相预驱芯片 (如 FD6288Q / DRV8323)
  PE9  (CH1)  ──[100Ω]──┬──► HIN1     (每路均挂 10kΩ 下拉电阻至 GND, 防上电直通!)
  PE8  (CH1N) ──[100Ω]──┼──► LIN1
  PE11 (CH2)  ──[100Ω]──┼──► HIN2     [VBUS 分压采样]:
  PE10 (CH2N) ──[100Ω]──┼──► LIN2     +24V ──[100kΩ 0.1%]──┬──[470Ω]──► PC1 (ADC1_VBUS)
  PE13 (CH3)  ──[100Ω]──┼──► HIN3                    [10kΩ 0.1%] + [BAT54S] + [10nF]
  PE12 (CH3N) ──[100Ω]──┴──► LIN3                          │
  PE15 (BKIN) ◄── 外部急停按钮(常闭接地, 按下/断线拉高刹车)  AGND

  电机正交编码器 (5V 集电极开路输出 -> 3.3V 电平安全匹配):
  ENC_A (5V) ──[R_up: 2.2kΩ至3.3V]──[R_lim: 470Ω]──[C: 100pF]──► PA15 (TIM2_CH1)
  ENC_B (5V) ──[R_up: 2.2kΩ至3.3V]──[R_lim: 470Ω]──[C: 100pF]──► PB3  (TIM2_CH2, 若用SWO则改PA1)
  * 注: 为保留 PB3 给 SWO 调试且避免冲突，推荐 TIM2_CH1/CH2 选 PA15 / PB3(不启用SWO) 或 PA0/PA1 以外的 TIM3/TIM4 编码器脚，具体以 DS15137 AF 表核对！
```

### 4.2 外购成品模块 vs 自制电路/夹具 BOM 与制作工艺说明

| 序号 | 来源标签 | 器件/模块名称与推荐型号 | 关键规格 / 采购关键词 | 参考价 (CNY) | 工程选型与工艺要点 |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | **`[外购成品模块]`** | **三相无刷功率驱动板** | SimpleFOC Mini / DRV8313 入门板（3 A）或 6-PWM 输入 FD6288/DRV8301 功率板（24 V / 15 A）；关键词：`DRV8313 无刷驱动板` / `6路PWM 三相逆变驱动板` | ¥35 ~ ¥95 | 支持 6 路独立互补 PWM 输入与下桥臂采样电阻接口 |
| 2 | **`[外购成品模块]`** | **无刷电机 + 正交编码器套件** | 12~24 V 2804/3508 无刷电机（配 1024 线 ABZ 光电/磁编码器）；关键词：`无刷电机 带编码器 FOC` | ¥85 | 若搭建产线对拖老化台需采购 2 套同轴联接 |
| 3 | **`[外购成品模块]`** | **PWM 抑制型检流运放模块 ×3 (`INA240A2`)** | 增益 50 V/V，双向 `REF=1.65 V`（相电流 $I_a/I_b$）与单向 `REF=GND`（母线 $I_{bus}$）；关键词：`INA240A2 电流检测模块` | ¥66 | 弥补 STM32C5A3 无内置 OPAMP；132 dB CMRR 抑制 20 kHz PWM 跳变 |
| 4 | **`[外购成品模块]`** | **CAN-FD 收发器模块 (`TJA1051T/3`)** | 3.3 V 逻辑，支持 2~5 Mbps CAN-FD；关键词：`TJA1051T/3 CANFD 模块` | ¥14 | 用于多台老化测试位并联组网与对拖转矩同步 |
| 5 | **`[自制电路/夹具]`** | **电机控制安全接口转接板（PWM 下拉 + 急停 + 母线分压 + 编码器调理）** | 5×7 cm 洞洞板或 2 层 PCB + 6 路 `100 Ω` 串阻 & `10 kΩ` 下拉 + `100 kΩ/10 kΩ 0.1%` 母线分压 + `BAT54S` 钳位 + 常闭红色急停蘑菇头按钮 + 编码器 `2.2 kΩ` 上拉/RC 滤波 | ~¥28（散件） | 见下方**自制工艺 1**（防止烧录/复位瞬间上下桥直通炸管） |
| 6 | **`[自制电路/夹具]`** | **双机对拖固定支架与母线制动泄放电路（Brake Chopper）** | 2020 铝型材机架 + 弹性梅花联轴器 + 10 Ω / 50 W 黄金铝壳泄放电阻 + `IRLZ44N` 斩波泄放开关 + `SMBJ33A` 母线 TVS | ~¥65（散件） | 见下方**自制工艺 2**（吸收对拖发电回馈能量防母线过压炸电容） |

#### 自制电机接口板与对拖夹具工艺及上电前自检

1. **自制工艺 1（电机安全接口转接板）**：
   - **6 路 PWM 物理防直通下拉**：`PE8~PE13` 经 `100 Ω` 串联阻尼电阻接驱动板 `HIN/LIN`，并在驱动板侧**全部焊死 `10 kΩ` 下拉至 GND**，确保 MCU 未启动或被仿真器复位期间 6 颗 MOSFET 绝对关断。
   - **功率地与信号地单点隔离**：三相逆变桥下桥臂采样电阻 `PGND` 与 `INA240` 参考地、`NUCLEO AGND` 在母线电容负极单点汇接，编码器屏蔽线单端接机壳/信号地。
   - **接入 NUCLEO 前自检**：先不插 NUCLEO，万用表测 6 路驱动输入对地阻值均应为 `10 kΩ ± 5%`；向 `VBUS` 施加 `24.00 V`（限流 0.1 A），确认 `PC1` 分压输出为 `2.182 V ± 1%`（安全 `< 3.3 V`）；按下急停按钮确认 `PE15` 从 `0 V` 跃升至 `3.3 V`。
2. **自制工艺 2（双机对拖测试架与制动泄放板）**：
   - **同轴度装调**：用 2020 铝型材将待测电机与陪测负载电机面对面固定，采用弹性梅花联轴器连接，手动盘车旋转 3 圈确认全程顺滑无偏心卡滞（同轴偏差会引起 2 倍频转矩波动与轴承过热）。
   - **防泵升泄放验证**：对拖发电测试前，给 24 V 母线并联 `470 µF / 50 V` 低 ESR 电解电容与 `10 Ω / 50 W` 铝壳电阻斩波支路，确保母线电压超过 `28.5 V` 时可靠泄放。

### 4.3 NUCLEO-C5A3ZG 零冲突引脚分配总表（Sys03）

> **核实说明**：本系统不启用以太网 RMII；板载 `PA5(LD1)`、`PG1(LD2低有效)`、`PG2(LD3低有效)`、`PC13(B1)`、`PA11/PA12(USB)` 均按 UM3616 严格核实。下方 `TIM1`/`ADC`/`FDCAN` 推荐映射 `[具体 AF 编号与排针位置请以官方 DS15137 引脚表及 UM3616 原理图核对]`。

| MCU 引脚 | 功能模块 | 信号名称 | 冲突校验与安全要点 |
| :--- | :--- | :--- | :--- |
| `PE9/PE8` | `TIM1_CH1/1N` | `PWM_UH / PWM_UL` | U 相互补 PWM，外置 10 kΩ 下拉 |
| `PE11/PE10` | `TIM1_CH2/2N` | `PWM_VH / PWM_VL` | V 相互补 PWM，外置 10 kΩ 下拉 |
| `PE13/PE12` | `TIM1_CH3/3N` | `PWM_WH / PWM_WL` | W 相互补 PWM，外置 10 kΩ 下拉 |
| `PE15` | `TIM1_BKIN` | `EXT_ESTOP_BKIN` | 外部物理急停输入，与片内 `COMP1` 输出或逻辑共同触发刹车 |
| `PA0` / `PA6` | `ADC1` / `ADC2` | `AIN_IA` / `AIN_IB` | 双路同步注入采样（中点 1.65 V 偏置） |
| `PC0` / `PC1` | `ADC1` | `AIN_IBUS` / `AIN_VBUS` | 母线电流与 24 V 母线电压（`ADC1 AWD1` 过压保护） |
| `PB0` | `ADC2` | `AIN_MOS_NTC` | 功率板 MOSFET 温升监测 |
| `PB1` | `COMP1_INP` | `COMP_IBUS_OCP` | 硬件过流比较器，直连内部 `TIM1_BKIN` 刹车源 |
| `PA15` / `PB3` | `TIM2_CH1/CH2` | `ENC_A / ENC_B` | 32 位正交编码器（若需 SWO 调试，`TIM3_CH1/2` 可改配 `PC6/PC7` 或 `PB4/PB5`） |
| `PD0` / `PD1` | `FDCAN1` | `CAN1_RX / TX` | 对接产线多台老化控制网 / 陪测对拖电机同步指令 |
| `PA11` / `PA12` | `USB_FS` | `USB_DM / USB_DP` | 1 kHz Binary TLV 波形高速遥测 |
| `PA5` / `PG1` / `PG2` | `BSP_LED` | `LD1(RUN)`/`LD2(FAULT)`/`LD3(CAN)` | 板载状态指示（`LD2/LD3` 低有效） |
| `PC13` | `EXTI13` | `B1_START_STOP` | 本地启停或故障复位键 |

---

## 5. 单片机 FW 开发（MCU Firmware Development）

### 5.1 STM32CubeMX2（HAL2）核心配置要点

- **`TIM1`**：Clock = 144 MHz，Counter Mode = `Center Aligned Mode 1`，`Prescaler = 0`，`Period (ARR) = 3600`（对称三角波频率 $f_{pwm} = \frac{144\text{ MHz}}{2 \times 3600} = 20\text{ kHz}$），`DeadTime` 计算值对应 800 ns，**Break Input = Enable**（同时勾选内部 `COMP1` 与外部 `PE15` 刹车源），`Trigger Output 2 (TRGO2)` = `Update`（配置 `RepetitionCounter = 1` 确保仅在波谷下溢点触发 ADC）。
- **`ADC1` + `ADC2`**：Dual Mode = `Injected Simultaneous Mode Only`，External Trigger = `TIM1_TRGO2`，采样时间 `6.5 Cycles`，使能 `ADC1_2_IRQn` 优先级设为 `1`。
- **`CORDIC`**：Function = `Cosine`（硬件同时输出 `Cos` 和 `Sin` 双结果），Precision = `6 Cycles`，Number of Arguments = `1`（默认模长 1.0），Number of Results = `2`，Data Size = `32-bit (Q1.31)`。
- **`WWDG` + `IWDG`**：`WWDG` 窗口设置为 1.5 ms ~ 5 ms，由 `TIM6 (1 kHz)` 每 2 ms 精确喂狗；`IWDG` 设为 500 ms，由主循环健康态喂狗。

### 5.2 核心 FOC + CORDIC + 硬件刹车 C 代码（`app_motor_foc.c`）

```c
#include "stm32c5xx_hal.h"
#include "bsp_nucleo_c5a3zg.h"
#include <stdint.h>
#include <limits.h>
#include <math.h>

extern hal_tim_handle_t    htim1;
extern hal_tim_handle_t    htim2;
extern hal_adc_handle_t    hadc1;
extern hal_adc_handle_t    hadc2;
extern hal_cordic_handle_t hcordic;

#define PWM_ARR             3600.0f
#define ENC_CPR             4096.0f     /* 1024线编码器 4倍频 = 4096 */
#define POLE_PAIRS          4.0f        /* 4对极无刷电机 */
#define INV_SQRT3           0.57735027f
#define Q31_SCALE           2147483648.0f
#define TELEM_RING_SIZE     256U

typedef struct {
    float ia, ib, ic;
    float id, iq;
    float id_ref, iq_ref;
    float vd, vq;
    float id_int, iq_int;
    float vbus;
    float elec_angle_rad;   /* [-PI, +PI] */
    float mech_rpm;
    uint16_t fault_flags;
    uint8_t  enabled;
} foc_ctrl_t;

/* 1 kHz 遥测快照结构 (20 字节，直接装入 Binary TLV 负载) */
typedef struct __attribute__((packed)) {
    uint32_t tick_ms;
    float    iq_meas;
    float    iq_ref;
    float    mech_rpm;
    float    vbus;
} motor_telem_sample_t;

static foc_ctrl_t s_foc = { .id_ref = 0.0f, .iq_ref = 0.0f };
static motor_telem_sample_t s_telem_ring[TELEM_RING_SIZE];
static volatile uint16_t s_ring_wr = 0U, s_ring_rd = 0U;

/* 使用 STM32C5A3 硬件 CORDIC 单次同步计算 cos(angle) 与 sin(angle) */
static inline void FOC_Cordic_SinCos(float rad, float *out_sin, float *out_cos)
{
    /* 将 [-PI, +PI] 归一化映射到 Q1.31 [-1.0, +1.0)，使用 double 避免单精度 2^31 舍入溢出 */
    double norm = (double)rad * 0.31830988618379067; /* 1 / PI */
    if (norm >= 1.0)  { norm -= 2.0; }
    if (norm < -1.0)  { norm += 2.0; }

    double scaled = norm * 2147483648.0;
    int32_t arg_q31;
    if (scaled >= (double)INT32_MAX) {
        arg_q31 = INT32_MAX;
    } else if (scaled <= (double)INT32_MIN) {
        arg_q31 = INT32_MIN;
    } else {
        arg_q31 = (int32_t)scaled;
    }

    /* 直接写 CORDIC WDATA 寄存器，硬件 6 周期出结果，零函数调用开销 */
    CORDIC->WDATA = (uint32_t)arg_q31;
    int32_t cos_q31 = (int32_t)CORDIC->RDATA;
    int32_t sin_q31 = (int32_t)CORDIC->RDATA;

    *out_cos = (float)((double)cos_q31 / 2147483648.0);
    *out_sin = (float)((double)sin_q31 / 2147483648.0);
}

/* 20 kHz 硬实时 FOC 电流环 (由 ADC1/2 注入转换完成 JEOC 中断调用，耗时 <12 us) */
void FOC_FastCurrentLoop_ISR(void)
{
    if (!s_foc.enabled || s_foc.fault_flags != 0U) {
        return;
    }

    /* 1. 读取双路同步注入 ADC 原始值 (1.65V 对应 2048，10mΩ * 50V/V = 0.5V/A) */
    int32_t raw_ia = (int32_t)HAL_ADCEx_InjectedGetValue(&hadc1, HAL_ADC_INJECTED_RANK_1) - 2048;
    int32_t raw_ib = (int32_t)HAL_ADCEx_InjectedGetValue(&hadc2, HAL_ADC_INJECTED_RANK_1) - 2048;
    uint32_t raw_vbus = HAL_ADCEx_InjectedGetValue(&hadc1, HAL_ADC_INJECTED_RANK_2);

    const float adc_to_amp = (3.3f / 4095.0f) / 0.50f;
    s_foc.ia = (float)raw_ia * adc_to_amp;
    s_foc.ib = (float)raw_ib * adc_to_amp;
    s_foc.ic = -(s_foc.ia + s_foc.ib);
    s_foc.vbus = ((float)raw_vbus * 3.3f / 4095.0f) * 11.0f; /* 100k/10k 分压 */

    /* 2. 读取 TIM2 32位编码器计数并换算电角度 [-PI, +PI] */
    uint32_t cnt = __HAL_TIM_GET_COUNTER(&htim2);
    float mech_rev = (float)(cnt % (uint32_t)ENC_CPR) / ENC_CPR;
    float elec_rad = fmodf(mech_rev * POLE_PAIRS * 6.2831853f, 6.2831853f);
    if (elec_rad > 3.1415926f) { elec_rad -= 6.2831853f; }
    s_foc.elec_angle_rad = elec_rad;

    /* 3. CORDIC 硬件计算 sin/cos */
    float sin_t, cos_t;
    FOC_Cordic_SinCos(elec_rad, &sin_t, &cos_t);

    /* 4. Clarke + Park 变换 */
    float i_alpha = s_foc.ia;
    float i_beta  = (s_foc.ia + 2.0f * s_foc.ib) * INV_SQRT3;
    s_foc.id =  i_alpha * cos_t + i_beta * sin_t;
    s_foc.iq = -i_alpha * sin_t + i_beta * cos_t;

    /* 5. Id / Iq 电流环 PI 调节 (带抗积分饱和限幅) */
    const float kp = 0.85f, ki_ts = 0.04f;
    float v_max = s_foc.vbus * 0.55f;

    float err_d = s_foc.id_ref - s_foc.id;
    s_foc.id_int += err_d * ki_ts;
    if (s_foc.id_int > v_max)  { s_foc.id_int = v_max; }
    if (s_foc.id_int < -v_max) { s_foc.id_int = -v_max; }
    s_foc.vd = kp * err_d + s_foc.id_int;

    float err_q = s_foc.iq_ref - s_foc.iq;
    s_foc.iq_int += err_q * ki_ts;
    if (s_foc.iq_int > v_max)  { s_foc.iq_int = v_max; }
    if (s_foc.iq_int < -v_max) { s_foc.iq_int = -v_max; }
    s_foc.vq = kp * err_q + s_foc.iq_int;

    /* 6. 逆 Park + 简化三次谐波注入 SVPWM */
    float v_alpha = s_foc.vd * cos_t - s_foc.vq * sin_t;
    float v_beta  = s_foc.vd * sin_t + s_foc.vq * cos_t;

    float va = v_alpha;
    float vb = -0.5f * v_alpha + 0.8660254f * v_beta;
    float vc = -0.5f * v_alpha - 0.8660254f * v_beta;

    float vmax = fmaxf(va, fmaxf(vb, vc));
    float vmin = fminf(va, fminf(vb, vc));
    float vcom = -0.5f * (vmax + vmin);

    float inv_vbus = (s_foc.vbus > 6.0f) ? (1.0f / s_foc.vbus) : (1.0f / 24.0f);
    uint32_t ccr1 = (uint32_t)((0.5f + (va + vcom) * inv_vbus) * PWM_ARR);
    uint32_t ccr2 = (uint32_t)((0.5f + (vb + vcom) * inv_vbus) * PWM_ARR);
    uint32_t ccr3 = (uint32_t)((0.5f + (vc + vcom) * inv_vbus) * PWM_ARR);

    /* 7. 更新 TIM1 三相占空比 (自动留出 5%~95% 下桥臂采样窗口) */
    __HAL_TIM_SET_COMPARE(&htim1, HAL_TIM_CHANNEL_1, (ccr1 > 3420U) ? 3420U : (ccr1 < 180U ? 180U : ccr1));
    __HAL_TIM_SET_COMPARE(&htim1, HAL_TIM_CHANNEL_2, (ccr2 > 3420U) ? 3420U : (ccr2 < 180U ? 180U : ccr2));
    __HAL_TIM_SET_COMPARE(&htim1, HAL_TIM_CHANNEL_3, (ccr3 > 3420U) ? 3420U : (ccr3 < 180U ? 180U : ccr3));
}

/* 最高优先级硬件过流刹车中断回调 (TIM1 Break / COMP1) */
void FOC_OnHardwareBrakeISR(void)
{
    s_foc.enabled = 0U;
    s_foc.fault_flags = 0x0101U; /* ERR_HW_OCP */
    s_foc.id_int = 0.0f;
    s_foc.iq_int = 0.0f;
    /* 点亮板载红灯 LD2 (PG1 低有效) */
    HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_RESET);
}

/* 1 kHz 速度环中断中调用：无锁压入遥测环形缓冲区供主循环 USB 上传 */
void FOC_Telemetry_Push1kHz(uint32_t now_ms)
{
    uint16_t next = (uint16_t)((s_ring_wr + 1U) % TELEM_RING_SIZE);
    if (next != s_ring_rd) {
        s_telem_ring[s_ring_wr].tick_ms  = now_ms;
        s_telem_ring[s_ring_wr].iq_meas  = s_foc.iq;
        s_telem_ring[s_ring_wr].iq_ref   = s_foc.iq_ref;
        s_telem_ring[s_ring_wr].mech_rpm = s_foc.mech_rpm;
        s_telem_ring[s_ring_wr].vbus     = s_foc.vbus;
        s_ring_wr = next;
    }
}
```

---

## 6. 通讯协议设计（Communication Protocol Design）

### 6.1 电机控制 SCPI 指令与 Binary TLV 实时流规范

- **SCPI 控制指令（单次调参/产线老化控制）**：
  - `MOTOR:ENABLE 1` / `MOTOR:ENABLE 0` → 使能/停机
  - `MOTOR:RPM 1500.0` → 闭环设定目标转速（RPM）
  - `MOTOR:TORQUE -0.80` → 设定负向 $I_q$ 进入**对拖恒转矩制动（加载）模式**
  - `MOTOR:STAT?` → `OK RPM=1499.6,IQ=1.24A,VBUS=24.02V,TEMP=41.5C,FAULT=0x0000`
  - `MOTOR:TELEM ON` → 切换至 Binary Stream 模式，每 10 ms 批量打包 10 组 1 kHz 采样帧上传
- **Binary Stream 遥测帧（`CMD_ID = 0x0904`, `FLAGS = 0x05` 响应+流）**：
  - 每包负载 = `2B status(0x0000)` + `10 × 20B motor_telem_sample_t` = `202 Bytes`，经 USB CDC 传输仅占带宽约 **22 KB/s**（不到 USB FS 理论带宽的 2%），PC 端可实现丝滑的 1000 Hz 实时曲线绘制！
- **FDCAN1 产线集群协议（CAN-FD 2 Mbps）**：
  - 节点 ID `0x200 + StationID` 接收工控机下发的转速/转矩指令（8 字节）；节点每 20 ms 广播 `0x280 + StationID`（16 字节 CAN-FD 帧：RPM、$I_q$、$V_{bus}$、温度、故障码）。

### 6.2 C# / .NET 8+ 自动化老化 EOL 测试与 1 kHz 遥测解码程序

在 `FctHostRunner` 工程中运行以下 C# 代码，同时完成**阶梯闭环转速 EOL 验收**与 **Binary Stream (`CMD_ID=0x0904`) 1 kHz 波形高速解码落盘**：

```csharp
// Sys03MotorEolRunner.cs - 电机闭环 EOL 验收与 Binary 遥测解析引擎 (.NET 8+)
using System.Buffers.Binary;
using System.Globalization;
using System.Text;
using System.Text.Json;
using FctHost;

namespace FctHost.Sys03;

public sealed record MotorTelemSample(uint TickMs, float IqMeas, float IqRef, float MechRpm, float Vbus);
public sealed record EolStepRecord(double TargetRpm, double MeasuredRpm, double IqAmp, string FaultHex, bool Pass);
public sealed record MotorEolReport(string Timestamp, string Sn, string Result, List<EolStepRecord> Steps);

public static class Sys03MotorEolRunner
{
    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM6";
        using var client = new FctClient(port, 115200, timeoutMs: 2000);

        Console.Write("输入电机/驱动板 SN: ");
        string sn = (Console.ReadLine()?.Trim() is { Length: > 0 } s) ? s : "MTR20260001";

        MotorEolReport report = await RunMotorEolAsync(client, sn);
        Console.WriteLine(JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }));

        await AppendCsvAsync("sys03_motor_eol_log.csv", report);
    }

    private static async Task<MotorEolReport> RunMotorEolAsync(FctClient client, string sn)
    {
        var records = new List<EolStepRecord>();
        bool allPass = true;

        await client.SendScpiAsync("MOTOR:ENABLE 1");
        try
        {
            double[] speedTargets = [500.0, 1500.0, -1500.0];
            foreach (double targetRpm in speedTargets)
            {
                await client.SendScpiAsync(string.Create(CultureInfo.InvariantCulture, $"MOTOR:RPM {targetRpm:F1}"));
                await Task.Delay(1200);

                string statResp = await client.SendScpiAsync("MOTOR:STAT?");
                Dictionary<string, string> kv = ParseStat(statResp);

                double measRpm = double.TryParse(kv.GetValueOrDefault("RPM"), CultureInfo.InvariantCulture, out double r) ? r : 0.0;
                double iqAmp = double.TryParse(kv.GetValueOrDefault("IQ"), CultureInfo.InvariantCulture, out double q) ? Math.Abs(q) : 99.0;
                string fault = kv.GetValueOrDefault("FAULT", "0xFFFF");

                // 验收判据：稳态转速误差 < 2%，空载 Iq < 1.5A，零硬件故障
                bool stepOk = Math.Abs(measRpm - targetRpm) < Math.Abs(targetRpm) * 0.02
                              && iqAmp < 1.5
                              && string.Equals(fault, "0x0000", StringComparison.OrdinalIgnoreCase);

                records.Add(new EolStepRecord(targetRpm, measRpm, iqAmp, fault, stepOk));
                if (!stepOk)
                {
                    allPass = false;
                    break;
                }
            }
        }
        finally
        {
            await client.SendScpiAsync("MOTOR:RPM 0.0");
            await Task.Delay(300);
            await client.SendScpiAsync("MOTOR:ENABLE 0");
        }

        return new MotorEolReport(
            Timestamp: DateTime.Now.ToString("yyyy-MM-ddTHH:mm:ss"),
            Sn: sn,
            Result: allPass ? "PASS" : "FAIL",
            Steps: records);
    }

    /// <summary>零拷贝解析下位机 1 kHz Binary 遥测包 (每样本 20 字节，对应 motor_telem_sample_t)</summary>
    public static List<MotorTelemSample> DecodeTelemetryBatch(ReadOnlySpan<byte> payloadBody)
    {
        const int sampleSize = 20;
        var list = new List<MotorTelemSample>(payloadBody.Length / sampleSize);
        for (int off = 0; off + sampleSize <= payloadBody.Length; off += sampleSize)
        {
            ReadOnlySpan<byte> s = payloadBody.Slice(off, sampleSize);
            list.Add(new MotorTelemSample(
                TickMs: BinaryPrimitives.ReadUInt32LittleEndian(s.Slice(0, 4)),
                IqMeas: BinaryPrimitives.ReadSingleLittleEndian(s.Slice(4, 4)),
                IqRef: BinaryPrimitives.ReadSingleLittleEndian(s.Slice(8, 4)),
                MechRpm: BinaryPrimitives.ReadSingleLittleEndian(s.Slice(12, 4)),
                Vbus: BinaryPrimitives.ReadSingleLittleEndian(s.Slice(16, 4))));
        }
        return list;
    }

    private static Dictionary<string, string> ParseStat(string resp)
    {
        var map = new Dictionary<string, string>(StringComparer.OrdinalIgnoreCase);
        foreach (string item in resp.Replace("OK ", "", StringComparison.OrdinalIgnoreCase)
                                    .Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries))
        {
            int eq = item.IndexOf('=');
            if (eq > 0)
                map[item[..eq]] = item[(eq + 1)..].TrimEnd('A', 'V', 'C');
        }
        return map;
    }

    private static async Task AppendCsvAsync(string path, MotorEolReport rep)
    {
        bool writeHeader = !File.Exists(path) || new FileInfo(path).Length == 0;
        var sb = new StringBuilder();
        if (writeHeader)
            sb.AppendLine("Timestamp,SN,Result,TraceJson");

        string traceJson = JsonSerializer.Serialize(rep.Steps).Replace("\"", "\"\"");
        sb.AppendLine($"{rep.Timestamp},{rep.Sn},{rep.Result},\"{traceJson}\"");
        await File.AppendAllTextAsync(path, sb.ToString(), Encoding.UTF8);
    }
}
```

---

## 7. 调试（Debugging）

### 7.1 四步防炸管安全调试法（电机研发铁律）

1. **第一步（零电压测死区）**：严禁接 24 V 母线！用双通道示波器分别夹 `PE9 (TIM1_CH1)` 与 `PE8 (TIM1_CH1N)`，确认两路信号严格反相且存在清晰可见的 **800 ns 死区**；同时测试拉高 `PE15 (BKIN)` 时 6 路 PWM 瞬间归零。
2. **第二步（限流开环 $V/f$ 强拖与编码器零偏校准）**：直流稳压电源设为 **12 V / 限流 1.0 A**，令 $V_d = 1.5\text{ V}, V_q = 0, \theta = 0$ 将转子吸合至电气零位，记录此时 `TIM2` 编码器零偏；再缓慢旋转开环角度，确认电机顺滑转动且 `TIM2` 计数方向与电角度增量方向**同号**（若反号则软件对换 AB 相极性）。
3. **第三步（极性检查与电流环阶跃整定）**：用手锁住转轴或轻载，观察 `ADC1/2` 采回的 $I_a, I_b$ 波形与占空比相位一致（正电流对应正增量）；通过 USB 1 kHz 遥测看 $I_q$ 阶跃响应，调至超调 `< 10%`、调节时间 `< 2 ms`。
4. **第四步（满压带载与双看门狗复位演练）**：升压至 24 V，人为用仿真器暂停 CPU（制造软件卡死假象），验证 `WWDG` 与 `TIM1` 调试冻结位（`DBGMCU_TIM1_STOP`）能否立刻停发 PWM 防止烧绕组！

### 7.2 电机驱动高频故障排查矩阵

| 故障现象 | 根因定位 | 解决措施 |
| :--- | :--- | :--- |
| 上电使能瞬间电机剧烈抖动或立即报 `ERR_HW_OCP` | 编码器电气零偏错误、极对数填错或 AB 相方向反了，导致正反馈飞车 | 重新执行零位对齐校准；检查三相线序与编码器计数方向是否一致 |
| 示波器看相电流波形毛刺极大，电机高频啸叫 | `ADC1/2` 触发点未对齐下桥臂导通中点，采到了 MOSFET 开关振铃 | 检查 `TIM1` `RepetitionCounter = 1` 及 `TRGO2` 极性；用空闲 GPIO 在 `ADC JEOC ISR` 进出翻转，配合示波器与 `CH1` 波形对齐核验触发相位 |
| 电机高速制动减速时突然烧毁母线电容或驱动芯片 | 电机发电能量回馈导致 24 V 直流母线泵升至 > 40 V（普通稳压电源无法吸收反向电流） | 在母线并联大电容 + **泄放斩波电阻（Brake Chopper）**，并开启 `ADC1 AWD1` 过压保护（> 29 V 投入泄放或自由滑行） |
| 调试器断点暂停 CPU 时，电机线圈瞬间冒烟 | 未配置 `DBGMCU` 冻结 `TIM1`，CPU 停在断点但定时器仍在输出固定 100% 直流电平！ | **必做**：在初始化中立即调用 `__HAL_DBGMCU_FREEZE_TIM1()`，确保仿真断点时硬件自动将 `TIM1` 置于安全刹车关闭态 |

---

## 8. 步骤手册（Step-by-Step Lab Manual）

1. **接线与安全限流**：将三相无刷驱动板（如 SimpleFOC Mini / DRV8313 套件）与 NUCLEO-C5A3ZG 按第 4 节引脚表连接，确保 6 路 PWM 均接下拉电阻，稳压电源设为 **12 V / 限流 1.0 A**。
2. **验证死区与 `COMP1` 硬件刹车**：烧录固件后暂不接电机，示波器确认 20 kHz 互补 PWM 死区 800 ns，模拟 `COMP1` 过流信号验证 `< 2 µs` 硬件关管。
3. **验证 CORDIC 与 20 kHz ISR 耗时**：在 `FOC_FastCurrentLoop_ISR()` 入口拉高某测试 GPIO、出口拉低，用示波器测高电平脉宽，确认 `< 12 µs`（远小于 50 µs 周期）。
4. **编码器对齐与闭环调速**：接上带编码器的无刷电机，执行零偏校准后，通过串口发 `MOTOR:RPM 1000`，听电机运转是否平顺静音，手捏转轴感受强抗扰刚性。
5. **产线 EOL 自动化验收**：运行 C# 上位机 `dotnet run -- COM6`，完成 ±500/±1500 RPM 闭环验收并生成 `sys03_motor_eol_log.csv`，同时将 `DecodeTelemetryBatch()` 输出的 1 kHz 遥测数据导出供上位机图表（如 ScottPlot / Avalonia / Excel）绘制阶跃响应曲线。

---

## 9. 总结（Summary）

### 9.1 工程核心收获

- 掌握了 **“定时器中点硬件同步 ADC + CORDIC 硬件加速 + 硬件比较器直连 BKIN 刹车”** 这一工业伺服级硬实时控制黄金铁三角。
- 深刻理解了电机驱动开发中 **外置高共模检流运放（INA240）**、**`DBGMCU` 调试冻结防烧管** 与 **母线能量回馈防泵升** 的实战防坑细节。

### 9.2 商业产品化与产线扩展建议

- **无感 FOC 降本**：对于风扇、水泵等低成本家电产品，可在现有 20 kHz 框架中将编码器替换为滑模观测器（SMO）或磁链观测器，保留 CORDIC 与外置双相检流，直接省去编码器硬件成本。
- **多轴老化柜集成**：利用 `FDCAN1` 工业总线，单台工控机可轻松串联 16~32 台 NUCLEO-C5A3ZG 驱动老化测试节点，实现 7×24 小时无人值守老化测试与异常自动断电隔离。

### 9.3 系统验收自查表

- [ ] 示波器实测 6 路互补 PWM 频率 20 kHz、死区清晰对称；`DBGMCU_FREEZE_TIM1` 已生效。
- [ ] `FOC_FastCurrentLoop_ISR()` 实测执行时间 `< 15 µs`，CORDIC 硬件加速正常工作。
- [ ] `COMP1 → TIM1_BKIN` 过流刹车与外部物理急停按钮均可微秒级锁死关管。
- [ ] ±500 ~ ±1500 RPM 闭环稳态误差 `< ±2%`，USB CDC 1 kHz 遥测波形连续无丢包。
- [ ] C# / .NET 8+ EOL 测试程序完整输出带 SN 与阶跃验收记录的 CSV 报表，并能无损解析 1 kHz Binary 遥测包。
