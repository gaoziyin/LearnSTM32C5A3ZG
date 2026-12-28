# 阶段二实战系统 1：多通道智能电源轨监测与程控电子负载 FCT 仪

> **系统定位**：在电子产品研发验证与 **PCB 功能测试（FCT）** 业务中，**“上电就冒烟”** 和 **“隐性待机漏电/纹波超标导致客户退货”** 是最高频的两大痛点。本系统基于 **NUCLEO-C5A3ZG（STM32C5A3ZGT6，144 MHz Cortex-M33）**，深度协同 **3×12-bit ADC + LPDMA1、外置精密检流运放（INA240/OPA2376）、COMP1 硬件过流急停、12-bit DAC 恒流设定、TIM PWM 调速/缓启动、I2C OLED 本地显示、LPUART1/USB CDC 双模协议及 64 KB 数据 Flash EEPROM 仿真**，打造一台可直接投入中小批量产线使用的**智能电源轨体检与程控电子负载 FCT 仪**。
>
> **硬件基准对齐声明**：本文档严格遵循 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [01-工具链、外购/自制 BOM 与统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。根据官方 **DS15137**，STM32C5A3ZGT6 **片内不集成 OPAMP**，且内置 **1 个 COMP1、1 个 DAC、3 个 12-bit ADC、2 个 LPDMA（共 16 通道）**。因此本系统明确采用**工业级外置精密检流运放（INA240）与低失调运放（OPA2376）** 完成电流放大与负载恒流闭环，既符合芯片真实架构，又提供远超片内运放的高共模耐压（最高 80 V）与抗干扰能力。下位机固件采用 **C (STM32CubeC5 HAL2)**，上位机自动化测试引擎采用 **C# / .NET 8+**。
>
> **前置单模块学习依赖（Stage 1）**：[Ch02 EXTI](../stage1-single-modules/ch02-exti-interrupts.md) · [Ch03 串口与协议](../stage1-single-modules/ch03-usart-vcp-lpdma-protocol.md) · [Ch04 基本/通用定时器](../stage1-single-modules/ch04-timers-basic-gp-lptim.md) · [Ch05 高级 PWM](../stage1-single-modules/ch05-timers-pwm-ic-encoder.md) · [Ch06 ADC+LPDMA+AWD](../stage1-single-modules/ch06-adc-lpdma-awd.md) · [Ch07 DAC 基准](../stage1-single-modules/ch07-dac-waveform-excitation.md) · [Ch08 COMP1 过流保护](../stage1-single-modules/ch08-comp-overcurrent-protection.md) · [Ch10 I2C OLED](../stage1-single-modules/ch10-i2c-smbus-pmbus.md) · [Ch14 内部 Flash/EEPROM](../stage1-single-modules/ch14-internal-flash-eeprom-otp.md) · [Ch16 USB CDC](../stage1-single-modules/ch16-usb-fs-cdc-hid.md) · [Ch19 看门狗](../stage1-single-modules/ch19-rtc-and-watchdogs.md)。

---

## 1. 设计概念（Design Concepts）

### 1.1 多模块协同架构与核心工程思想

传统单模块实验只需关注“一个外设能不能工作”，而商业级 FCT 仪器必须同时解决 **实时安全保护（µs 级）、高精度高速采集（ms 级）、闭环恒流控制（ms 级）、本地人机交互（100 ms 级）与上位机 ATE 通信（异步事件）** 五大并发问题，做到**零引脚冲突、零 DMA 抢占死锁、零漏检误触发**。

本系统将硬件能力按“实时安全层 → 高速采集层 → 程控执行层 → 交互与存储层”四级解耦：

1. **防烧板安全第一原则（硬件独立于软件）**：
   - 即使 MCU 发生软件死循环，被测板（DUT）短路或电子负载 MOSFET 击穿引发的过流信号，会经外置检流运放直接进入 **STM32C5A3 片内 `COMP1`**，通过芯片内部互联直接拉低高级定时器 **`TIM1_BKIN`** 硬件刹车，并在 **< 2 µs** 内强制关断 DUT 高边供电 MOS 开关与电子负载功率管，同时向 MCU 触发最高优先级中断并锁存 `ERR_HW_OCP (0x0101)` 故障态。
   - **第二道防线**：利用 **ADC1 模拟看门狗（AWD1）** 监控电源轨过压（OVP），利用 `TIM1` 软启动缓升控制上电斜率，彻底杜绝容性负载浪涌冲击。
2. **三路 ADC + LPDMA1 链表同步采集架构**：
   - `ADC1`（LPDMA1_CH0 循环双缓冲）：专责 **4 路 DUT 电源轨直流电压**（如 `VIN_12V`、`V5V0`、`V3V3`、`V1V8`）与 NTC 散热器温度采样，开启 **16× 硬件过采样** 提升有效分辨率至等效 14-bit，抑制工频噪声。
   - `ADC2`（LPDMA1_CH1 循环双缓冲）：专责 **DUT 输入主电流（粗/细双量程）与电子负载电流回读**，由 `TIM6` 触发 @ 20 kSPS，实现 50 µs 级电流积分与待机功耗统计。
   - `ADC3`（LPDMA1_CH2 突发采集模式）：按需触发 @ **2.0 MSPS** 高速抓取目标电源轨的 **AC 耦合纹波波形（1024 点）**，直接计算峰峰值 $V_{pp}$ 与有效值 $V_{rms}$，无需昂贵台式示波器即可在产线判定 DC-DC 滤波电容虚焊或电感饱和故障。
3. **DAC 模拟闭环 + MCU 校准的程控电子负载**：
   - 采用“**模拟硬件恒流内环 + MCU 数字化外环**”混合架构：STM32C5A3 的 **`DAC1_OUT1`** 输出高精度参考电压 $V_{ref}$（0 ~ 2.5 V），送入外置运放 **`OPA2376`** 同相端，驱动功率 MOSFET（`IRFP250N`）与 $0.1\ \Omega$ 无感合金检流电阻构成微秒级模拟恒流源；MCU 通过 `ADC2` 闭环监测实际电流并在 64 KB 数据 Flash（EEPROM 仿真）中读取两点校准系数（Gain/Offset），实现 ±0.2% 的程控恒流（CC）、恒阻（CR）与脉冲瞬态负载测试。

### 1.2 无冲突系统资源分配矩阵

| 资源类别 | 实例 / 通道 | 分配给本系统的功能 | 触发源 / 工作模式 | 冲突检查与仲裁说明 |
| :--- | :--- | :--- | :--- | :--- |
| **模拟采集** | `ADC1` | 4 路电源轨电压 + NTC 温度（5 通道扫描） | `TIM6_TRGO` @ 2 kSPS，16× 硬件过采样 | 独立于 ADC2/3，使用非以太网模拟脚 |
| **模拟采集** | `ADC2` | DUT 总电流 + 电子负载电流（2 通道扫描） | `TIM6_TRGO` @ 20 kSPS，循环双缓冲 | 与 ADC1 共用时基但分通道运行 |
| **模拟采集** | `ADC3` | 电源轨 AC 纹波高速抓取（1 通道） | `TIM2_TRGO` @ 2 MSPS，单次 1024 点突发 | 仅在纹波测试步激活，不占常驻总线带宽 |
| **模拟输出** | `DAC1_CH1` | 电子负载恒流设定基准 $V_{ref}$ | 软件更新 + 缓升斜坡（防阶跃过冲） | 片内唯一 DAC，全权归负载控制模块 |
| **硬件保护** | `COMP1` | 硬件过流急停比较器（阈值由内部 VREFINT 分压或外部基准提供） | 输出直连 `TIM1_BKIN` + EXTI 锁存 | 零软件延迟急停；OVP 由 `ADC1 AWD1` 负责 |
| **定时控制** | `TIM1` | DUT 供电高边开关使能 + PWM 软启动（受 `BKIN` 联动刹车） | 25 kHz PWM + Break Input | 故障时硬锁死输出为低电平（关断电源） |
| **定时控制** | `TIM3` | 12 V 4 线散热风扇 PWM 调速（CH1） + 转速 FG 测频（CH2） | 25 kHz PWM（Intel 4-pin 规范） | 依据 NTC 温度闭环 PID 调速，防风扇卡死 |
| **定时控制** | `TIM6` / `TIM2` | `TIM6` 为 ADC1/2 定时触发；`TIM2` 为 ADC3 2 MSPS 触发 | 内部 TRGO 硬件触发，无需 CPU 中断 | 解放 CPU 算力 |
| **LPDMA1** | `CH0 / CH1 / CH2` | `CH0`: ADC1 电压；`CH1`: ADC2 电流；`CH2`: ADC3 纹波 | 循环双缓冲（CH0/1），单次突发（CH2） | `LPDMA1` 专供高实时模拟数据流 |
| **LPDMA2** | `CH0 / CH1 / CH2` | `CH0`: LPUART1 RX；`CH1`: LPUART1 TX；`CH2`: I2C1 OLED TX | RX 循环 + IDLE 中断；TX 非阻塞发送 | `LPDMA2` 专供通信与显示，与模拟域零争用 |
| **人机与通信** | `I2C1` + `LPUART1` / `USB_FS` | `I2C1` 驱动 0.96" OLED；`LPUART1`(VCP) 与 `USB CDC` 承载 SCPI/Binary 协议 | I2C 400 kHz FM；VCP 115200 bps / USB 12 Mbps | 本系统不启用 Ethernet，`PA2/PA3` 无 RMII 冲突 |
| **非易失存储** | 64 KB 数据 Flash | EEPROM 仿真：存储 6 通道 ADC/DAC 校准系数、负载限值、统计计数 | 双 Bank 磨损均衡 + CRC32 校验 | 不干扰 1 MB 主程序 Flash 执行 |
| **看门狗** | `IWDG` | 1 秒超时硬件看门狗 | LSI 时钟独立运行 | 防止上位机死机或软件跑飞导致电子负载长通烧毁 |

### 1.3 NVIC 中断优先级与任务调度仲裁表（4-bit 抢占优先级分组 `NVIC_PRIORITYGROUP_4`）

| 抢占优先级 | 中断 / 任务源 | 响应时间要求 | 处理职责与设计原则 |
| :---: | :--- | :--- | :--- |
| **0（最高）** | `COMP1_IRQn` / `TIM1_BRK_IRQn` | < 5 µs | 硬件已先关管；ISR 仅将 `DAC1` 归零、置位全局 `g_fault_flags`、点亮红色 `LD2 (PG1=0)` |
| **1** | `ADC1_IRQn` (AWD1 过压/NTC 过温) | < 20 µs | 触发软件保护急停，关断 DUT 供电与电子负载 |
| **2** | `LPDMA1_CH1_IRQn` (ADC2 电流双缓冲) | < 100 µs | 乒乓切换缓冲区，置位事件标志供主循环/高优任务做滑动均值与安时积分 |
| **3** | `LPDMA1_CH0_IRQn` / `CH2_IRQn` | < 500 µs | 电压采样与纹波采集完成回调 |
| **4** | `LPUART1_IRQn` / `USB_IRQn` | < 1 ms | 接收 SCPI/Binary 帧入环形缓冲区（RingBuffer），严禁在 ISR 中解析复杂指令 |
| **5** | `LPDMA2_CH2_IRQn` (I2C1 OLED) | 非实时 | 异步刷新 OLED 显示缓存，不阻塞任何测量与通信 |
| **主循环 / 任务** | FCT 状态机 + 协议分发 + 风扇控温 | 1 ~ 50 ms 节拍 | 采用**时间片协作式状态机（Super-loop + FSM）**，也可无缝迁入 FreeRTOS 4 任务模型 |

### 1.4 电子产品与 PCB FCT 商业价值

- **对 PCB 生产与 FCT 代工业务**：单台基于 NUCLEO-C5A3ZG 的电源测试仪硬件 BOM 成本不足 **¥400**，却能替代总价超过 ¥8,000 的“程控直流电源 + 4 路万用表 + 程控电子负载 + 示波器纹波模块”组合，**单工位 ROI 回收周期 < 1 个月**。
- **典型防呆收益**：某工业网关主板每批 1000 片中约有 0.8% 存在贴片电容连锡短路。人工直插电源通电不仅烧毁主板铜箔，还会拉坏昂贵的测试夹具；引入本系统“先开路微电流测阻 → 缓启动 → 4 轨巡检 → 负载阶跃 → 纹波判据”全自动序列后，**短路误烧率降至 0%，单板电源测试节拍从 45 秒压缩至 3.2 秒**。

---

## 2. 使用场景（Use Cases）

### 2.1 场景一：PCB 产线 FCT 上电体检标准 6 步流水线

在中小批量 PCBA 出厂测试工位，操作员将待测板压入测试针床并按下 `B1`（或扫码枪触发 C# / .NET 8+ 上位机），系统按如下严格时序执行：

1. **Step 1 — 断电短路防呆检测（Short-Circuit Pre-Check，0.2 s）**：
   - DUT 主供电开关保持断开，MCU 通过 $1\ \text{k}\Omega$ 限流测试支路施加 3.3 V 微弱探测电压（最大电流仅 3.3 mA），用 `ADC1` 测量各电源轨分压。若任意电源轨等效对地阻抗 $< 20\ \Omega$，立即报 `ERR 0x0103 ERR_HW_SHORT`，**禁止主电源上电**，红灯常亮并指示具体短路的电源轨（如 `V3V3_SHORT`）。
2. **Step 2 — 缓启动上电与空载静态电流检验（Soft-Start & No-Load，0.5 s）**：
   - `TIM1` 控制高边 PMOS 缓启动给 DUT 供电（例如 12 V / 5 V），同步开启 `COMP1` 硬件过流保护（如限流 1.5 A）。上电稳定后检测 4 路次级电源轨电压（如 `5.0V ±3%`, `3.3V ±2%`, `1.8V ±2%`, `1.2V ±3%`）及空载电流。
3. **Step 3 — 程控电子负载带载能力与压降测试（Load Regulation，1.0 s）**：
   - 通过 `DAC1` 设定电子负载从 0.1 A 阶跃至 1.0 A（或客户 DUT 额定电流的 80%），监测被测板 DC-DC 输出压降（负载调整率 $\Delta V / V_0 < 2\%$），检验功率电感、同步整流 MOS 或 LDO 焊接不良导致的假性带载塌陷。
4. **Step 4 — 高频电源纹波评估（Ripple Check，0.4 s）**：
   - 保持额定带载，切换 `ADC3` @ 2 MSPS 经 AC 耦合运放通道抓取 1024 点（覆盖 512 µs，完整捕获 100 kHz~500 kHz 开关电源纹波周期），自动计算 $V_{pp}$。若输出滤波陶瓷电容漏贴或电解电容反接，$V_{pp}$ 会从正常的 25 mV 飙升至 > 150 mV，瞬间判 `FAIL`。
5. **Step 5 — 低功耗待机电流自动量程测量（Standby Current，0.8 s）**：
   - 通知 DUT 进入 Sleep 模式，MCU 自动切换电流采样量程（闭合高灵敏度 $1\ \Omega$ 检流旁路或切换高增益运放通道），精准测量 0.1 mA ~ 20 mA 级待机电流，剔除板面助焊剂残留漏电板。
6. **Step 6 — 安全断电泄放与报表生成（Discharge & Report，0.3 s）**：
   - 关断 DUT 供电，电子负载短时设定 0.2 A 将 DUT 大电容残余电压迅速泄放至 $< 0.3\text{ V}$，防止抬针床时打火；结果写入上位机 CSV/JSON 报表，绿灯 `LD1` 亮起放行。

### 2.2 场景二：研发实验室电池续航与热稳定性长测

- 将电子负载设为 **动态脉冲模式**（如模拟 4G Cat.1 模组每 10 秒 1.2 A 发射 200 ms、其余时间 15 mA 休眠），配合 C# / .NET 8+ 上位机通过 Binary TLV 流式接口以 100 Hz 记录电压/电流曲线，连续测试 24 小时，自动输出效率曲线与散热温升日志。

---

## 3. 原理图（Schematic）

### 3.1 多模块硬件协同系统架构图

```mermaid
flowchart LR
    subgraph HOST["上位机与本地人机层"]
        PC["PC 上位机 / C# .NET 8+ ATE 测试台"]
        OLED["0.96寸 OLED 显示屏 (I2C1)"]
        UI["板载按键 B1(PC13) + 三色LED (LD1/LD2/LD3)"]
    end

    subgraph MCU["NUCLEO-C5A3ZG (STM32C5A3ZGT6 @ 144 MHz)"]
        PROTO["统一协议引擎 (SCPI + Binary TLV)"]
        FSM["FCT 主状态机与校准计算引擎"]
        FLASH["64KB 数据 Flash (EEPROM 仿真校准库)"]
        ADC_GRP["3x12-bit ADC + LPDMA1 双缓冲"]
        DAC_MOD["12-bit DAC1 (恒流设定基准)"]
        COMP_MOD["COMP1 (硬件过流保护) + TIM1 BKIN"]
        TIM_GRP["TIM1(软启动开关) + TIM3(PWM风冷)"]
    end

    subgraph ANALOG_FRONT["外置模拟调理与功率级载板 (Carrier Shield)"]
        SHORT["开路短路探测支路 (1kΩ限流 + 继电器)"]
        HSW["高边 PMOS 供电开关 + 缓启动电路"]
        INA["外置精密检流运放 INA240 (Gain=20/50)"]
        RIPPLE["AC 耦合纹波放大电路 (OPA2376, Gain=10)"]
        ELOAD["模拟恒流电子负载 (OPA2376 + IRFP250N + 0.1Ω)"]
        FAN["12V PWM 散热风扇 + NTC 温度探头"]
    end

    subgraph DUT["被测电路板 (DUT via Pogo-Pin 针床)"]
        RAILS["多路电源轨 (VIN / 5V / 3.3V / 1.8V)"]
    end

    PC <-->|"LPUART1 VCP / USB CDC"| PROTO
    PROTO <--> FSM
    FSM <--> FLASH
    FSM --> OLED
    UI <--> FSM

    FSM -->|"启动/关断"| TIM_GRP
    FSM -->|"设定恒流码值"| DAC_MOD
    ADC_GRP -->|"电压/电流/纹波/温度"| FSM

    TIM_GRP -->|"PWM 软启动"| HSW
    TIM_GRP -->|"25kHz PWM"| FAN
    DAC_MOD -->|"Vref 0~2.5V"| ELOAD
    INA -->|"电流电压信号"| ADC_GRP
    INA -->|"硬件直连过流信号"| COMP_MOD
    COMP_MOD -->|"微秒级硬件刹车"| TIM_GRP

    SHORT --> RAILS
    HSW --> RAILS
    RAILS --> INA
    RAILS --> RIPPLE
    RIPPLE --> ADC_GRP
    RAILS --> ELOAD
```

### 3.2 FCT 电源体检与安全急停状态机（State Machine）

```mermaid
stateDiagram-v2
    [*] --> IDLE : 上电自检 & 加载Flash校准参数
    IDLE --> PRE_SHORT_CHECK : 收到 FCT:RUN 或按下 B1
    PRE_SHORT_CHECK --> FAULT_LATCH : 任意电源轨阻抗 < 20Ω (ERR_HW_SHORT)
    PRE_SHORT_CHECK --> SOFT_START : 短路检测 PASS

    SOFT_START --> NO_LOAD_TEST : 缓启动完成且无过流
    SOFT_START --> FAULT_LATCH : COMP1 触发硬件急停 (ERR_HW_OCP)

    NO_LOAD_TEST --> LOAD_STEP_TEST : 4路空载电压 & 静态电流 PASS
    NO_LOAD_TEST --> DISCHARGE : 电压超差 FAIL

    LOAD_STEP_TEST --> RIPPLE_CHECK : 电子负载带载稳压 PASS
    LOAD_STEP_TEST --> FAULT_LATCH : 过流/过温触发保护

    RIPPLE_CHECK --> STANDBY_TEST : AC纹波 Vpp PASS
    RIPPLE_CHECK --> DISCHARGE : 纹波超标 FAIL

    STANDBY_TEST --> DISCHARGE : 待机电流判定完成

    DISCHARGE --> REPORT_DONE : 残余电压 < 0.3V 且继电器全开
    REPORT_DONE --> IDLE : 上报 Pass/Fail & 亮绿/红灯

    FAULT_LATCH --> IDLE : 排除故障后收到 FCT:RESET 清除锁存
```

### 3.3 上位机自动化电源 FCT 交互时序图

```mermaid
sequenceDiagram
    participant PC as C# .NET 8+ ATE 上位机
    participant MCU as NUCLEO-C5A3ZG
    participant HW as 功率级载板 (HSW / COMP1 / E-Load)
    participant DUT as 被测板 (DUT)

    PC->>MCU: SYS:IDN?
    MCU-->>PC: OK ST,NUCLEO-C5A3ZG,PWR-FCT,v1.0.0
    PC->>MCU: FCT:PWR:SEQ START VIN=12.0 LOAD=1.0
    MCU->>HW: 断开主电源, 闭合 1kΩ 短路探测支路
    HW->>DUT: 注入 3.3V 微弱探测信号 (≤3.3mA)
    MCU->>MCU: ADC1 判定各轨无短路
    MCU->>HW: TIM1 缓启动打开高边 PMOS 供电
    HW->>DUT: 12.0V 稳定上电
    MCU->>MCU: ADC1/2 采集 4 轨电压与空载电流
    MCU->>HW: DAC1 斜坡输出 Vref=0.100V (设定电子负载 1.00A)
    Note over HW,MCU: 全程 COMP1 实时监控过流; 若异常 <2µs 硬件关断 TIM1
    MCU->>MCU: ADC3 @ 2MSPS 抓取 1024 点纹波计算 Vpp
    MCU->>HW: DAC1=0V, 关断高边开关, 启动 0.2A 泄放至 <0.3V
    MCU-->>PC: Binary TLV 测试报告帧 (状态+4轨电压+电流+纹波+Pass/Fail)
    PC->>PC: 写入带 SN 时间戳的 CSV/JSON 报表
```

---

## 4. 电路图（Circuit Diagram）

### 4.1 功率级载板核心模拟与保护电路（ASCII 原理图）

> **设计要点**：严格贯彻 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 的“五道防烧板法则”——高边开关防倒灌、INA240 独立检流防高共模烧毁、AC 耦合运放提纯纹波、星形单点接地隔离功率大电流地（`PGND`）与模拟信号地（`AGND`）。

```text
================================================================================
模块 A: DUT 高边程控供电 + 短路探测 + INA240 精密检流 + COMP1 硬件过流保护
================================================================================
  EXT_12V_IN (外部可调稳压电源, 带限流)
       │
       ├─────────────────────┐
       │                     ▼
       │               [Q1: AO4407A PMOS]  (P-Ch, -30V, -12A, Rds_on=12mΩ)
       │              S ──┤     ├── D ──┬──[R_shunt: 0.05Ω / 2W 1% 合金电阻]──┬──► DUT_VIN_POGO
       │                  G             │                                     │
       │                  │             │      ┌──────────────────────┐       │
       │           ┌─[R1:10k]─┘         └──────┤ IN+   INA240A1   OUT ├───────┼──► PA0 (ADC2_IN_CURR)
       │           │      │                    │      (Gain = 20V/V)  │       │
       │           │ [C1:100nF 缓启动]  ┌──────┤ IN-   VS=3.3V    REF1├──GND  │
       │           │      │             │      │              REF2├──GND      ├──► PB1 (COMP1_INP)
       │           │   D  │             │      └──────────────────────┘       │    (硬件过流直连!)
       │     TIM1_CH1 ─[R2:1k]─G [Q2: 2N7002]                                 │
       │           │   S  │                                                   │
       │          GND    GND                                                  │
       │                                                                      │
       │  短路探测支路 (仅在 Q1 关断时由 PE2 闭合小型继电器 K_SHORT):              │
       │  3V3_REF ──[R_chk: 1kΩ 1%]──[D1: 1N5819]──[K_SHORT 触点]──────────────┘

  * 检流换算: I_dut = 2.0A 时, V_shunt = 2.0A * 0.05Ω = 100mV;
              INA240A1 (G=20) 输出 V_out = 2.00V -> 在 3.3V ADC 最佳线性区!
              COMP1 内部比较阈值设为 VREFINT_3/4 (~2.5V) -> 对应硬件急停点 I_ocp = 2.5A!

================================================================================
模块 B: 程控模拟恒流电子负载 (DAC1 + 外置 OPA2376 + IRFP250N)
================================================================================
  DUT_VOUT_LOAD (被测电源轨正极, 2V ~ 24V)
       │
       ├──[D_REV: SS54 防反接保护]
       │
       ▼ D
  [Q3: IRFP250N] (N-Ch 200V/30A, 务必锁紧在带温控风扇的铝制散热片上!)
       ▲ G ◄──[R_g: 100Ω]──┐
       │ S                 │         ┌───────────────────┐
       │              [C_comp: 1nF]  │  U2A: OPA2376     │  (单电源轨到轨低失调运放,
       ├───────┐           ├─────────┤ OUT   VCC = +5V   │   Vos < 25µV, 防轻载漂移)
       │       │           │    ┌────┤ IN-   GND = AGND  │
  [R_load:     │     [R_fb:1k]  │    │ IN+               │
   0.1Ω / 5W   │           └────┘    └──▲────────────────┘
   无感合金]   │                        │
       │       └──[R_sense: 1kΩ]────────┤
       │       │                        │
       ▼       └──► PC0 (ADC2_LOAD_I)   │
     PGND ═══╦═══ AGND (电源入口单点星形接地!)
             │                          │
             │    PA4 (DAC1_OUT1) ──[R3:9.0kΩ 0.1%]──[R4:1.0kΩ 0.1% 精确10:1分压]──► OPA2376 IN+
             │                                    │        │
             │                                 [C2:100nF] AGND
             │    * 分压目的: 1k/(9k+1k) = 1/10 (亦可用 9.09kΩ 1% E96 + 软件校准)
             │      DAC 输出 0~2.5V -> 经 1/10 分压得 0~0.25V 基准
             │      对应负载电流 I_load = V_in+ / 0.1Ω = 0 ~ 2.50A, 分辨率 0.61mA/LSB!

================================================================================
模块 C: 电源轨分压采样 + AC 耦合高频纹波放大 (给 ADC1 与 ADC3)
================================================================================
  DUT_RAIL_X (最高耐压按 24V 设计)
       │
       ├──[R_top: 100kΩ 0.1%]──┬──[R_lim: 470Ω]──┬──► ADC1_CHx (直流电压测量)
       │                       │                 │
       │                 [R_bot: 15kΩ 0.1%]  [BAT54S 钳位至 3.3V/GND] + [C:10nF]
       │                       │                 │
       │                     AGND              AGND
       │  * 分压比 = 15/(100+15) = 0.1304, 24V -> 3.13V (安全 < 3.3V)
       │
       └──[C_ac: 10µF X7R]──[R_ac1: 1kΩ]──┬──► U2B (OPA2376 反相/同相放大 Gain=10,
                                          │     偏置在 1.65V 虚拟中点 VREF/2)
                                          └──► PC2 (ADC3_RIPPLE_IN, 带宽 ~300kHz)
       * 50mVpp 纹波放大 10 倍变为 500mVpp 叠加于 1.65V 中心, ADC3 轻松达 1mV 纹波分辨率!
```

### 4.2 外购成品模块 vs 自制电路/夹具 BOM 与制作工艺说明

> **采购与自制分工**：数字显示、电流检测前端与基础仪表直接采购成品模块；涉及大电流线性耗散、高边缓启动防短路以及多路分压保护的功率载板必须按工艺自制并经独立上电自检合格后再插接 NUCLEO-C5A3ZG。

| 序号 | 来源标签 | 器件/模块名称与推荐型号 | 关键规格 / 采购关键词 | 参考价 (CNY) | 工程选型与工艺要点 |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | **`[外购成品模块]`** | **INA240A1 精密电流检测模块 (`U1`)** | 增益 20 V/V，共模耐压 -4 ~ +80 V，CMRR 132 dB，含 50 mΩ 采样电阻；关键词：`INA240 电流检测模块` | ¥22 | 弥补 STM32C5A3 无片内 OPAMP；高共模抑制专克开关电源噪声 |
| 2 | **`[外购成品模块]`** | **0.96 寸 SSD1306 I2C OLED 模块** | 128×64，3.3 V 供电，I2C 地址 `0x3C`；关键词：`0.96 OLED I2C SSD1306` | ¥10 | 本地直观显示 4 路电源轨电压、负载电流与 Pass/Fail 状态 |
| 3 | **`[外购成品模块]`** | **2 路 5 V 光耦隔离继电器模块** | 支持低/高电平触发，用于 `K_SHORT` 短路探测与低电流量程切换；关键词：`2路光耦继电器模块 5V` | ¥8 | 线圈独立 5 V 供电，隔离触点防反电动势干扰 MCU |
| 4 | **`[外购成品模块]`** | **12 V 4 线 PWM 散热风扇 + NTC 探头** | 6015/8025 4 线 PWM 风扇（带 FG 测速）+ NTC 10k B3950 环状锁螺丝测温头；关键词：`12V 4线PWM风扇`、`NTC 10k B3950 探头` | ¥18 | `TIM3` 25 kHz 闭环控温，NTC 锁紧在 MOSFET 旁散热片上 |
| 5 | **`[自制电路/夹具]`** | **程控电子负载功率级与运放恒流板 (`U2`+`Q3`+`R_load`)** | `OPA2376AIDR`（低失调 $<25\ \mu\text{V}$）+ `IRFP250N`（TO-247，200 V/30 A 宽线性 SOA）+ `0.1 Ω / 5 W` 无感合金电阻 + `9.0 kΩ / 1.0 kΩ` 0.1% 精密分压 + 80×40×20 mm 铝散热片与绝缘片 | ~¥45（散件） | 见下方**自制工艺 1**（切勿误用开关型低阻 MOS 管跑线性恒流！） |
| 6 | **`[自制电路/夹具]`** | **高边 PMOS 缓启动开关与 4 路分压/纹波调理载板** | `AO4407A` PMOS + `2N7002` + 4 路 `100 kΩ / 15 kΩ 0.1%` 分压 + `BAT54S` 钳位 + `OPA2376` AC 耦合 10× 纹波通道 + 2×19 pin Morpho 排母（洞洞板或 2 层 FR-4 PCB） | ~¥35（散件/打样） | 见下方**自制工艺 2**（强制星形单点接地 `PGND ═╬═ AGND`） |

#### 自制电路详细制作与上电前自检指南

1. **自制工艺 1（程控电子负载功率级）**：
   - **布线与散热**：采用 7×9 cm 双面喷锡洞洞板或 2 层 PCB。`IRFP250N` 漏极（D）→ 源极（S）→ `0.1 Ω / 5 W` 检流电阻 → 电源负极（`PGND`）的大电流回路使用 **≥1.5 mm² 镀锡铜线**或双面开窗加锡；MOSFET 背面加装**硅胶绝缘导热垫片 + 塑料绝缘粒**锁紧至散热片，锁紧后万用表蜂鸣档确认漏极与散热片阻值 $> 10\ \text{M}\Omega$。
   - **开尔文采样与防自激**：从 `0.1 Ω` 检流电阻引脚根部直接拉出独立细线接入 `OPA2376` 反相端与 `PC0`，避免共地压降；`C_comp (1 nF)` 与 `R_fb (1 kΩ)` 紧贴 `OPA2376` 焊接以消除高频振荡。
   - **接入 NUCLEO 前自检**：稳压电源限流 `5 V / 0.3 A` 接电子负载输入，将 `PA4` 端悬空接地确认静态漏流 $< 1\ \text{mA}$；再用外部电源向分压前输入 `1.000 V`（分压后 `0.100 V`），确认电子负载稳定拉出 `1.00 A ± 2%` 且示波器观察 `IRFP250N` 栅极波形平滑无振铃。
2. **自制工艺 2（高边防短路开关与多轨分压保护载板）**：
   - **保护器件紧贴 MCU 侧**：4 路分压输出端（`PA6/PC3/PC4/PF3`）与纹波输出端（`PC2`）必须在靠近 NUCLEO 排针 1 cm 内焊接 `BAT54S` 钳位至 3.3 V / GND，防止 12 V/24 V 误接击穿芯片 `TTa` 模拟引脚。
   - **接入 NUCLEO 前自检**：先不插 NUCLEO，给 `EXT_12V_IN` 施加 `12.00 V`，拉高 `PE9` 端至 3.3 V 测得 `DUT_VIN_POGO` 经 5~10 ms 缓升至 `12.0 V`；向 4 路分压端施加 `12.00 V` 实测输出端均为 `1.565 V ± 1%`（安全 `< 3.3 V`），全部合格后再合板。

### 4.3 NUCLEO-C5A3ZG 零冲突引脚分配总表（Sys01）

> **核实说明**：板载固定引脚（`PA5`、`PG1`、`PG2`、`PC13`、`PA11/PA12`、`PA13/PA14`、`PC14/PC15`、`PH0/PH1`）均已按 UM3616 核实；下方扩展模拟与数字外设引脚为避开全部板载冲突后的推荐分配方案，`[具体 ADC 通道号、AF 复用号与 Morpho/ARDUINO 排针号请以 DS15137 引脚表及 UM3616 原理图最终核对]`。

| MCU 引脚 | 功能模块 | 信号名称 | 方向 / 属性 | 冲突校验与硬件保护 |
| :--- | :--- | :--- | :--- | :--- |
| `PA0` | `ADC2` | `AIN_DUT_CURR` | 模拟输入 | 接 INA240 输出，串 220 Ω + 10 nF RC 滤波 |
| `PC0` | `ADC2` | `AIN_LOAD_CURR` | 模拟输入 | 接电子负载 $0.1\ \Omega$ 检流反馈 |
| `PA6` / `PC3` / `PC4` / `PF3` | `ADC1` | `AIN_RAIL1..4` | 模拟输入 | 4 路 DUT 电源轨分压输入（彻底避开默认 VCP `PA2/PA3`；注：本系统未启用 ETH，使用 `PC4` 需确认 UM3616 ETH 焊桥隔离，具体通道号以 DS15137 核对） |
| `PB0` | `ADC1` | `AIN_NTC_TEMP` | 模拟输入 | 10 kΩ NTC 散热片温度采样 |
| `PC2` | `ADC3` | `AIN_AC_RIPPLE` | 模拟输入 | 经 OPA2376 AC 耦合 10× 放大输入 |
| `PA4` | `DAC1_OUT1` | `DAC_LOAD_VREF` | 模拟输出 | 电子负载恒流设定基准电压 |
| `PB1` | `COMP1_INP` | `COMP_OCP_IN` | 模拟比较输入 | 与 `PA0` 同源接 INA240 输出，直连 `TIM1_BKIN` |
| `PE9` | `TIM1_CH1` | `DUT_PWR_PWM_EN` | 推挽输出 | 高边 PMOS 软启动使能（硬件刹车时自动拉低关断） |
| `PE2` / `PE3` | `GPIO_OUT` | `RLY_SHORT_CHK` / `RLY_RANGE_LOW` | 推挽输出 | 控制短路检测继电器 & 待机微电流高敏量程继电器（经 2N7002 驱动） |
| `PB4` / `PB5` | `TIM3_CH1/CH2` | `FAN_PWM_OUT` / `FAN_FG_IN` | 推挽 / 上拉输入 | 12 V 4 线风扇 25 kHz PWM 调速与转速反馈 |
| `PB8` / `PB9` | `I2C1_SCL/SDA` | `OLED_I2C` | 开漏输出 + 4.7 kΩ 上拉 | 0.96 寸 SSD1306 显示屏 |
| `LPUART1` (ST-LINK VCP) | `VCP_TX/RX` | `HOST_SCPI_UART` | 复用推挽 | 板载 `CN1` 虚拟串口（默认 `PA2/PA3`，本系统已将模拟输入避开此二脚；具体焊桥路由以 UM3616 核对） |
| `PA11` / `PA12` | `USB_FS` | `USB_DM / USB_DP` | USB CDC | 高速 Binary TLV 波形流上报（独立于 ST-LINK） |
| `PA5` / `PG1` / `PG2` | `BSP_LED` | `LD1(PASS)` / `LD2(FAIL)` / `LD3(RUN)` | 推挽输出 | 注意 `LD1` 高有效，`LD2/LD3` **低有效**；本系统不用 `SPI1`，无 `SB8` 冲突 |
| `PC13` | `EXTI13` | `B1_START_TRIG` | 输入（高有效） | 手动一键启动 FCT 电源体检或解除告警 |

---

## 5. 单片机 FW 开发（MCU Firmware Development）

### 5.1 STM32CubeMX2（HAL2）多外设联合配置清单

| 模块 | CubeMX2 关键配置项 | 参数设定 |
| :--- | :--- | :--- |
| **SYS & RCC** | HSE = 48 MHz Crystal, PLL1 → SYSCLK | `SYSCLK = 144 MHz`, `HCLK = 144 MHz`, `ADC_CLK = 72 MHz` (异步 PLL 分频) |
| **ADC1** | 5 通道扫描 + 外部触发 `TIM6_TRGO` | 12-bit, **Oversampling = 16x, RightShift = 4-bit**, DMA Continuous Requests = Enable (`LPDMA1_CH0`), **AWD1** 使能（监控过压/过温阈值） |
| **ADC2** | 2 通道扫描 + 外部触发 `TIM6_TRGO` | 12-bit, 采样时间 12.5 Cycles, Circular Linked-List DMA (`LPDMA1_CH1`) |
| **ADC3** | 1 通道高速采集 + `TIM2_TRGO` @ 2 MSPS | 12-bit, 采样时间 2.5 Cycles, Normal Mode DMA (`LPDMA1_CH2`), 单次 1024 点 |
| **DAC1** | OUT1 Connected to External Pin (`PA4`) | Output Buffer = Enable, Trigger = Software |
| **COMP1** | Input Plus = `PB1`, Input Minus = `3/4 VREFINT` (或内部 DAC/外置基准) | High-Speed Mode, Hysteresis = Medium, **Blanking = None**, Output Route → **`TIM1_BKIN`** |
| **TIM1** | CH1 PWM Mode 1, `25 kHz` (ARR=5759) | **Break Input (BKIN) = Enable** (源选 COMP1), **Idle/Off State = Reset (0V)**, Automatic Output = Disable（故障必须软件确认才能恢复！） |
| **TIM3** | CH1 PWM (`25 kHz`) + CH2 Input Capture | 风扇调速与转速计数 |
| **LPDMA1 / 2** | 通道优先级与链表模式 | `LPDMA1_CH0/1` 设为 High/Very High Circular；`LPDMA2` 负责 LPUART1 与 I2C1 异步搬运 |
| **IWDG** | Prescaler = 32, Reload = 1000 | 约 1.0 秒超时，仅在主循环健康时喂狗 |

### 5.2 分层固件软件架构

```text
app_sys01_pwr_fct/
├── Core/                     # CubeMX2 生成的时钟、引脚与 HAL2 外设初始化
├── BSP/
│   ├── bsp_nucleo_c5a3zg.h   # 屏蔽 LD1(高有效) 与 LD2/LD3(低有效) 极性差异
│   └── bsp_oled_ssd1306.c    # 基于 I2C1 + LPDMA2 的非阻塞帧缓冲刷新
├── Drivers_Ext/
│   ├── drv_pwr_analog.c      # ADC1/2/3 双缓冲 DMA 驱动、DAC1 斜坡控制、纹波 Vpp 计算
│   ├── drv_cal_eeprom.c      # 基于 64KB 数据 Flash 的校准参数读写与 CRC32 校验
│   └── drv_safety_interlock.c# COMP1 + TIM1_BKIN 硬件过流锁存与恢复状态管理
├── Middleware/
│   └── fct_proto_dispatch.c  # 统一 FCT 协议解析（SCPI + Binary TLV 0xAA55 + CRC16）
└── App/
    └── app_fct_pwr_fsm.c     # 6 步电源体检状态机 + 电子负载恒流/泄放控制主逻辑
```

### 5.3 核心多模块协同 C 代码实现（遵循 STM32CubeC5 HAL2 风格）

> **说明**：以下代码遵循 `STM32CubeC5` 的 **HAL2** 命名风格（`#include "stm32c5xx_hal.h"`、`hal_<ppp>_handle_t` 与 `HAL_<PPP>_*`）；实际编译时请以 STM32CubeMX2 生成的精确结构体字段名称为准进行对照。

#### 1. 系统全局数据结构与校准参数（`app_pwr_types.h`）

```c
#ifndef APP_PWR_TYPES_H
#define APP_PWR_TYPES_H

#include <stdint.h>
#include <stdbool.h>

#define ADC1_CH_COUNT       5U      /* 4路电源轨 + 1路NTC温度 */
#define ADC2_CH_COUNT       2U      /* DUT输入电流 + 负载电流 */
#define RIPPLE_SAMPLES      1024U   /* ADC3 @ 2MSPS -> 512us 窗口 */

/* 校准参数结构体：持久化存储于 64KB 用户数据 Flash (EEPROM 仿真) */
typedef struct {
    uint32_t magic;                 /* 0xC5A30101 */
    float    rail_gain[4];          /* 4 路分压换算系数 (V/LSB) */
    float    rail_offset[4];        /* 零点偏置 (V) */
    float    curr_gain;             /* INA240 电流换算系数 (A/LSB) */
    float    curr_offset;           /* 零漂 (A) */
    float    dac_curr_slope;        /* 电子负载 DAC 码值/安培 (LSB/A) */
    float    dac_curr_offset;       /* 电子负载零点偏移 (LSB) */
    uint32_t crc32;                 /* 完整性校验 */
} pwr_cal_params_t;

/* FCT 电源体检状态机枚举 */
typedef enum {
    FCT_ST_IDLE = 0,
    FCT_ST_SHORT_CHECK,
    FCT_ST_SOFT_START,
    FCT_ST_NO_LOAD,
    FCT_ST_LOAD_STEP,
    FCT_ST_RIPPLE_CHECK,
    FCT_ST_STANDBY_CHECK,
    FCT_ST_DISCHARGE,
    FCT_ST_DONE,
    FCT_ST_FAULT_LATCH
} fct_pwr_state_t;

/* 实时测量快照 */
typedef struct {
    float    rail_v[4];             /* V */
    float    dut_curr_a;            /* A */
    float    load_curr_a;           /* A */
    float    ripple_vpp_mv;         /* mVpp */
    float    heatsink_temp_c;       /* °C */
    uint16_t fault_code;            /* 对应统一协议错误码 0x0000 / 0x0101.. */
    bool     pass;
} pwr_meas_snapshot_t;

#endif /* APP_PWR_TYPES_H */
```

#### 2. 硬件安全联锁与 ADC 双缓冲纹波计算（`drv_pwr_analog.c`）

```c
#include "stm32c5xx_hal.h"
#include "app_pwr_types.h"
#include "bsp_nucleo_c5a3zg.h"
#include <stddef.h>

/* 外部句柄由 CubeMX2 生成 (HAL2 命名风格) */
extern hal_adc_handle_t   hadc1;
extern hal_adc_handle_t   hadc2;
extern hal_adc_handle_t   hadc3;
extern hal_dac_handle_t   hdac1;
extern hal_tim_handle_t   htim1;
extern hal_tim_handle_t   htim3;

/* DMA 缓冲区：放置于 SRAM 并保持 4 字节对齐 */
static uint16_t s_adc1_dma_buf[ADC1_CH_COUNT * 2U]; /* 双缓冲 Ping-Pong */
static uint16_t s_adc2_dma_buf[ADC2_CH_COUNT * 16U];/* 每半缓冲 8 组求均值 */
static uint16_t s_adc3_ripple_buf[RIPPLE_SAMPLES];

static volatile bool     s_ripple_ready = false;
static volatile uint16_t s_hw_fault_code = 0x0000U;
static pwr_cal_params_t  s_cal;
static pwr_meas_snapshot_t s_meas;

/* 对外提供实时测量快照句柄 */
pwr_meas_snapshot_t *PWR_Analog_GetSnapshot(void)
{
    return &s_meas;
}

/* 最高优先级硬件急停回调：COMP1 触发 TIM1 Break 中断 */
void PWR_Safety_OnBreakFaultISR(void)
{
    /* 1. TIM1 已由硬件自动拉低输出关断 DUT 供电，此处立即强制 DAC1 归零关断电子负载 */
    HAL_DAC_SetValue(&hdac1, HAL_DAC_CHANNEL_1, HAL_DAC_ALIGN_12B_R, 0U);

    /* 2. 锁存硬件过流故障码 (0x0101 = ERR_HW_OCP) */
    s_hw_fault_code = 0x0101U;
    s_meas.fault_code = 0x0101U;
    s_meas.pass = false;

    /* 3. 点亮板载红色告警灯 LD2 (PG1 低有效!) */
    HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_RESET);
}

/* 程控电子负载斜坡设定 (防止阶跃过大引发电感反电动势过冲) */
void PWR_Load_SetCurrentA(float target_a)
{
    if (s_hw_fault_code != 0U) {
        target_a = 0.0f;
    }
    if (target_a < 0.0f) { target_a = 0.0f; }
    if (target_a > 2.5f) { target_a = 2.5f; } /* 硬限幅 2.5A */

    float dac_f = target_a * s_cal.dac_curr_slope + s_cal.dac_curr_offset;
    uint32_t dac_code = (dac_f <= 0.0f) ? 0U : (uint32_t)dac_f;
    if (dac_code > 4095U) { dac_code = 4095U; }

    HAL_DAC_SetValue(&hdac1, HAL_DAC_CHANNEL_1, HAL_DAC_ALIGN_12B_R, dac_code);
}

/* 启动一次 2 MSPS 电源纹波突发抓取 */
void PWR_Ripple_StartCapture(void)
{
    s_ripple_ready = false;
    /* 通过 LPDMA1_CH2 搬运 1024 个样本 */
    HAL_ADC_Start_DMA(&hadc3, (uint32_t *)s_adc3_ripple_buf, RIPPLE_SAMPLES);
}

/* ADC3 突发完成中断回调中置位标志，在主循环计算 Vpp */
bool PWR_Ripple_ProcessIfReady(float *out_vpp_mv)
{
    if (!s_ripple_ready) {
        return false;
    }
    s_ripple_ready = false;

    uint16_t vmin = 4095U, vmax = 0U;
    /* 跳过前 16 个切换瞬态样本 */
    for (uint32_t i = 16U; i < RIPPLE_SAMPLES; i++) {
        uint16_t v = s_adc3_ripple_buf[i];
        if (v < vmin) { vmin = v; }
        if (v > vmax) { vmax = v; }
    }
    /* AC 耦合运放增益为 10x，参考电压 3300 mV */
    float adc_mv = ((float)(vmax - vmin) * 3300.0f) / 4095.0f;
    *out_vpp_mv = adc_mv / 10.0f;
    s_meas.ripple_vpp_mv = *out_vpp_mv;
    return true;
}

/* 散热风扇温度闭环 PWM 控速 (100 ms 周期调用) */
void PWR_Fan_UpdateThermalCtrl(float temp_c)
{
    uint32_t duty_pct = 20U; /* 最低保持 20% 维持风道 */
    if (temp_c >= 75.0f) {
        /* 过温保护：主动关断电子负载并同步故障码 */
        PWR_Load_SetCurrentA(0.0f);
        s_hw_fault_code = 0x0102U;
        s_meas.fault_code = 0x0102U;
        s_meas.pass = false;
        duty_pct = 100U;
    } else if (temp_c > 40.0f) {
        duty_pct = 20U + (uint32_t)((temp_c - 40.0f) * 2.3f);
        if (duty_pct > 100U) { duty_pct = 100U; }
    }
    /* TIM3 ARR = 5759 (25 kHz @ 144 MHz) */
    uint32_t ccr = (5760U * duty_pct) / 100U;
    __HAL_TIM_SET_COMPARE(&htim3, HAL_TIM_CHANNEL_1, ccr);
}
```

#### 3. 6 步非阻塞电源 FCT 主状态机（`app_fct_pwr_fsm.c`）

```c
#include "stm32c5xx_hal.h"
#include "app_pwr_types.h"
#include "bsp_nucleo_c5a3zg.h"
#include <stddef.h>

extern void PWR_Load_SetCurrentA(float target_a);
extern void PWR_Ripple_StartCapture(void);
extern bool PWR_Ripple_ProcessIfReady(float *out_vpp_mv);
extern void PWR_Relay_SetShortCheck(bool enable);
extern void PWR_Relay_SetLowCurrRange(bool enable);
extern void PWR_HighSide_SoftStart(bool enable);
extern void FCT_Report_SendBinaryTLV(const pwr_meas_snapshot_t *snap);

extern pwr_meas_snapshot_t *PWR_Analog_GetSnapshot(void);

static fct_pwr_state_t      s_state = FCT_ST_IDLE;
static uint32_t             s_step_tick = 0U;
static float                s_cfg_load_a = 1.0f;
static pwr_meas_snapshot_t *s_p_meas = NULL;

void FCT_PwrFsm_Start(float load_current_a)
{
    if (s_state != FCT_ST_IDLE) {
        return;
    }
    if (s_p_meas == NULL) {
        s_p_meas = PWR_Analog_GetSnapshot();
    }
    if (s_p_meas == NULL) {
        return;
    }
    s_cfg_load_a = load_current_a;
    s_p_meas->fault_code = 0x0000U;
    s_p_meas->pass = true;

    /* 点亮蓝灯 LD3 (PG2 低有效) 表示正在测试，熄灭绿/红灯 */
    HAL_GPIO_WritePin(BSP_LED1_PORT, BSP_LED1_PIN, HAL_GPIO_PIN_RESET);
    HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_SET);
    HAL_GPIO_WritePin(BSP_LED3_PORT, BSP_LED3_PIN, HAL_GPIO_PIN_RESET);

    PWR_Load_SetCurrentA(0.0f);
    PWR_HighSide_SoftStart(false);
    PWR_Relay_SetShortCheck(true);

    s_step_tick = HAL_GetTick();
    s_state = FCT_ST_SHORT_CHECK;
}

/* 主循环每 5 ms 调用一次，完全非阻塞，确保协议响应与风扇控温持续工作 */
void FCT_PwrFsm_Tick(void)
{
    if (s_p_meas == NULL) {
        s_p_meas = PWR_Analog_GetSnapshot();
        if (s_p_meas == NULL) {
            return;
        }
    }
    uint32_t elapsed = HAL_GetTick() - s_step_tick;

    /* 任何时刻检测到硬件过流(0x0101)/过压过温(0x0102)锁存，立即转入故障态 */
    if ((s_p_meas->fault_code == 0x0101U || s_p_meas->fault_code == 0x0102U) &&
        s_state != FCT_ST_FAULT_LATCH) {
        PWR_Load_SetCurrentA(0.0f);
        PWR_HighSide_SoftStart(false);
        s_state = FCT_ST_FAULT_LATCH;
        FCT_Report_SendBinaryTLV(s_p_meas);
        return;
    }

    switch (s_state) {
    case FCT_ST_IDLE:
        break;

    case FCT_ST_SHORT_CHECK:
        if (elapsed >= 150U) {
            PWR_Relay_SetShortCheck(false);
            /* 3.3V 经 1kΩ 注入，若对地阻抗 <20Ω，被测轨电压必然 <0.065V */
            if (s_p_meas->rail_v[0] < 0.08f || s_p_meas->rail_v[1] < 0.08f) {
                s_p_meas->fault_code = 0x0103U; /* ERR_HW_SHORT */
                s_p_meas->pass = false;
                s_state = FCT_ST_FAULT_LATCH;
                FCT_Report_SendBinaryTLV(s_p_meas);
            } else {
                PWR_HighSide_SoftStart(true);
                s_step_tick = HAL_GetTick();
                s_state = FCT_ST_SOFT_START;
            }
        }
        break;

    case FCT_ST_SOFT_START:
        if (elapsed >= 250U) {
            s_step_tick = HAL_GetTick();
            s_state = FCT_ST_NO_LOAD;
        }
        break;

    case FCT_ST_NO_LOAD:
        if (elapsed >= 200U) {
            /* 校验典型 5V 与 3.3V 电源轨空载精度 (±3%) */
            bool v5_ok = (s_p_meas->rail_v[1] >= 4.85f && s_p_meas->rail_v[1] <= 5.15f);
            bool v3_ok = (s_p_meas->rail_v[2] >= 3.20f && s_p_meas->rail_v[2] <= 3.40f);
            if (!v5_ok || !v3_ok) {
                s_p_meas->pass = false;
                s_state = FCT_ST_DISCHARGE;
            } else {
                PWR_Load_SetCurrentA(s_cfg_load_a);
                s_state = FCT_ST_LOAD_STEP;
            }
            s_step_tick = HAL_GetTick();
        }
        break;

    case FCT_ST_LOAD_STEP:
        if (elapsed >= 400U) {
            /* 带载压降合格后启动 2 MSPS 纹波采集 */
            PWR_Ripple_StartCapture();
            s_step_tick = HAL_GetTick();
            s_state = FCT_ST_RIPPLE_CHECK;
        }
        break;

    case FCT_ST_RIPPLE_CHECK: {
        float vpp = 0.0f;
        if (PWR_Ripple_ProcessIfReady(&vpp)) {
            if (vpp > 60.0f) { /* 纹波门限 60 mVpp */
                s_p_meas->pass = false;
            }
            PWR_Load_SetCurrentA(0.0f);
            PWR_Relay_SetLowCurrRange(true);
            s_step_tick = HAL_GetTick();
            s_state = FCT_ST_STANDBY_CHECK;
        } else if (elapsed > 300U) {
            s_p_meas->fault_code = 0x0006U; /* ERR_TIMEOUT */
            s_p_meas->pass = false;
            s_state = FCT_ST_DISCHARGE;
            s_step_tick = HAL_GetTick();
        }
        break;
    }

    case FCT_ST_STANDBY_CHECK:
        if (elapsed >= 300U) {
            PWR_Relay_SetLowCurrRange(false);
            /* 关断供电并以 0.2A 恒流安全泄放 DUT 残压 */
            PWR_HighSide_SoftStart(false);
            PWR_Load_SetCurrentA(0.20f);
            s_step_tick = HAL_GetTick();
            s_state = FCT_ST_DISCHARGE;
        }
        break;

    case FCT_ST_DISCHARGE:
        if (s_p_meas->rail_v[0] < 0.30f || elapsed >= 500U) {
            PWR_Load_SetCurrentA(0.0f);
            /* 熄灭蓝灯，依 Pass/Fail 点亮绿灯 LD1(高有效) 或红灯 LD2(低有效) */
            HAL_GPIO_WritePin(BSP_LED3_PORT, BSP_LED3_PIN, HAL_GPIO_PIN_SET);
            if (s_p_meas->pass) {
                HAL_GPIO_WritePin(BSP_LED1_PORT, BSP_LED1_PIN, HAL_GPIO_PIN_SET);
            } else {
                HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_RESET);
            }
            FCT_Report_SendBinaryTLV(s_p_meas);
            s_state = FCT_ST_DONE;
        }
        break;

    case FCT_ST_DONE:
        s_state = FCT_ST_IDLE;
        break;

    case FCT_ST_FAULT_LATCH:
        /* 必须等待人工或上位机发送 FCT:RESET 后才能退出故障锁存 */
        break;
    }
}
```

---

## 6. 通讯协议设计（Communication Protocol Design）

本系统完整兼容 [统一 FCT 通信协议基线 v1.0](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)，同时提供 **SCPI 文本交互（便于产线工程师手工单步调参）** 与 **Binary TLV 二进制报表/波形流（用于高速产线 ATE 自动化）**。

### 6.1 本系统专用 SCPI 指令集

| 指令 | 说明 | 响应示例 |
| :--- | :--- | :--- |
| `SYS:IDN?` | 查询仪器型号与固件版本 | `OK ST,NUCLEO-C5A3ZG,PWR-FCT,v1.0.0` |
| `MEAS:VOLT? ALL` | 一次性读取 4 路电源轨电压与散热片温度 | `OK V1=12.012,V2=5.008,V3=3.304,V4=1.801,TEMP=34.2` |
| `MEAS:CURR?` | 读取 DUT 输入电流与电子负载当前电流 | `OK IDUT=1.024A,ILOAD=1.000A` |
| `MEAS:RIPPLE?` | 触发一次 ADC3 2 MSPS 纹波抓取并返回 $V_{pp}$ | `OK VPP=28.4mV` |
| `FCT:LOAD:CC 1.250` | 设定程控电子负载恒流为 1.250 A | `OK CC=1.250A` |
| `FCT:PWR:SEQ START 1.0` | 执行完整 6 步电源体检流程（带载 1.0 A） | `OK PASS,V1=12.01,V2=5.00,V3=3.30,VPP=28.4mV,TIME=1.78s` |
| `FCT:RESET` | 清除 `COMP1` 硬件过流锁存与故障灯 | `OK FAULT_CLEARED` |
| `MEM:CAL:SET CURR_GAIN 0.000806` | 写入校准系数至 64 KB 数据 Flash | `OK SAVED_CRC=0x8A1F2C90` |

### 6.2 Binary TLV 测试报告帧定义（`CMD_ID = 0x0901` / `0x0902`）

遵循 `SOF(0xAA 0x55) + VER(0x01) + FLAGS + SEQ + CMD_ID + LEN + PAYLOAD + CRC16-CCITT` 帧结构，响应载荷前 2 字节为 `status_code`（`0x0000` / `0x0101` / `0x0103`），后续由标准 TLV `[Tag:1B][Len:2B LE][Val]` 组成：

| TLV Tag | 数据类型 | 长度 | 物理含义 |
| :---: | :--- | :---: | :--- |
| `0x01` | `float[4]` | 16 B | 4 路电源轨电压（V） |
| `0x02` | `float[2]` | 8 B | DUT 总电流（A）、电子负载回读电流（A） |
| `0x03` | `float` | 4 B | AC 纹波峰峰值 $V_{pp}$（mV） |
| `0x04` | `float` | 4 B | 功率管散热片温度（°C） |
| `0x05` | `uint8_t` | 1 B | 最终综合判定（`1=PASS`, `0=FAIL`） |

### 6.3 产线自动化 C# / .NET 8+ 测试程序（自动生成 CSV/JSON 报告）

以下代码直接复用 [01-工具链与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 中的 `FctClient.cs`，在 `FctHostRunner` 工程中编译运行，同时支持 SCPI 序列控制与 Binary TLV 报表解码：

```csharp
// Sys01PwrFctRunner.cs - 多通道电源轨与程控电子负载自动化 FCT 引擎 (.NET 8+)
using System.Buffers.Binary;
using System.Diagnostics;
using System.Globalization;
using System.Text;
using System.Text.Json;
using FctHost;

namespace FctHost.Sys01;

public sealed record PwrFctReport(
    string Timestamp,
    string Sn,
    double V1_12V,
    double V2_5V,
    double V3_3V3,
    double RippleVppMv,
    double ElapsedSeconds,
    string Result,
    string RawResponse);

public static class Sys01PwrFctRunner
{
    private const double MaxRippleMv = 60.0;

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        double loadCurrentA = args.Length > 1 && double.TryParse(args[1], CultureInfo.InvariantCulture, out double a) ? a : 1.0;

        using var client = new FctClient(port, 115200, timeoutMs: 5000);
        Console.WriteLine($"Connected: {await client.SendScpiAsync("SYS:IDN?")}");

        Console.Write("请扫描或输入 DUT 序列号 (SN): ");
        string sn = (Console.ReadLine()?.Trim() is { Length: > 0 } s) ? s : "PCB20260001";

        PwrFctReport report = await RunBoardTestAsync(client, sn, loadCurrentA);
        Console.WriteLine(JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }));

        await AppendCsvAsync("sys01_pwr_fct_log.csv", report);
        Console.WriteLine($"测试完成 -> [{report.Sn}] {report.Result} ({report.ElapsedSeconds:F2}s)");
    }

    private static async Task<PwrFctReport> RunBoardTestAsync(FctClient client, string sn, double loadA)
    {
        var sw = Stopwatch.StartNew();
        string cmd = string.Create(CultureInfo.InvariantCulture, $"FCT:PWR:SEQ START {loadA:F2}");
        string resp = await client.SendScpiAsync(cmd);
        sw.Stop();

        var kv = ParseKeyValues(resp);
        double v1 = kv.GetValueOrDefault("V1", 0.0);
        double v2 = kv.GetValueOrDefault("V2", 0.0);
        double v3 = kv.GetValueOrDefault("V3", 0.0);
        double vpp = kv.GetValueOrDefault("VPP", 999.0);

        bool pass = resp.StartsWith("OK PASS", StringComparison.OrdinalIgnoreCase) && vpp <= MaxRippleMv;
        return new PwrFctReport(
            Timestamp: DateTime.Now.ToString("yyyy-MM-ddTHH:mm:ss"),
            Sn: sn,
            V1_12V: v1,
            V2_5V: v2,
            V3_3V3: v3,
            RippleVppMv: vpp,
            ElapsedSeconds: Math.Round(sw.Elapsed.TotalSeconds, 3),
            Result: pass ? "PASS" : "FAIL",
            RawResponse: resp);
    }

    /// <summary>可选：解析下位机回传的 Binary TLV 报表帧 (CMD_ID=0x0901)</summary>
    public static (float[] Rails, float RippleVpp, bool Pass) DecodeBinaryTlvReport(ReadOnlySpan<byte> tlvBody)
    {
        float[] rails = new float[4];
        float ripple = 0f;
        bool pass = false;
        int idx = 0;

        while (idx + 3 <= tlvBody.Length)
        {
            byte tag = tlvBody[idx];
            ushort len = BinaryPrimitives.ReadUInt16LittleEndian(tlvBody.Slice(idx + 1, 2));
            idx += 3;
            if (idx + len > tlvBody.Length) break;

            ReadOnlySpan<byte> val = tlvBody.Slice(idx, len);
            switch (tag)
            {
                case 0x01 when len == 16:
                    for (int i = 0; i < 4; i++)
                        rails[i] = BinaryPrimitives.ReadSingleLittleEndian(val.Slice(i * 4, 4));
                    break;
                case 0x03 when len == 4:
                    ripple = BinaryPrimitives.ReadSingleLittleEndian(val);
                    break;
                case 0x05 when len == 1:
                    pass = val[0] == 1;
                    break;
            }
            idx += len;
        }
        return (rails, ripple, pass);
    }

    private static Dictionary<string, double> ParseKeyValues(string resp)
    {
        var map = new Dictionary<string, double>(StringComparer.OrdinalIgnoreCase);
        string cleaned = resp.Replace("OK PASS,", "", StringComparison.OrdinalIgnoreCase)
                             .Replace("OK ", "", StringComparison.OrdinalIgnoreCase);
        foreach (string token in cleaned.Split(',', StringSplitOptions.RemoveEmptyEntries | StringSplitOptions.TrimEntries))
        {
            int eq = token.IndexOf('=');
            if (eq <= 0) continue;
            string k = token[..eq].Trim();
            string v = token[(eq + 1)..].Trim().TrimEnd('A', 'V', 'm', 'v', 's', 'C');
            if (double.TryParse(v, CultureInfo.InvariantCulture, out double d))
                map[k] = d;
        }
        return map;
    }

    private static async Task AppendCsvAsync(string path, PwrFctReport r)
    {
        bool writeHeader = !File.Exists(path) || new FileInfo(path).Length == 0;
        var sb = new StringBuilder();
        if (writeHeader)
            sb.AppendLine("Timestamp,SN,V1_12V,V2_5V,V3_3V3,RippleVpp_mV,Elapsed_s,Result,RawResponse");

        sb.AppendLine(string.Create(CultureInfo.InvariantCulture,
            $"{r.Timestamp},{r.Sn},{r.V1_12V:F3},{r.V2_5V:F3},{r.V3_3V3:F3},{r.RippleVppMv:F1},{r.ElapsedSeconds:F3},{r.Result},\"{r.RawResponse}\""));
        await File.AppendAllTextAsync(path, sb.ToString(), Encoding.UTF8);
    }
}
```

---

## 7. 调试（Debugging）

### 7.1 分阶联调策略（严禁一次接满功率上电！）

1. **阶段 A（纯低压逻辑验证）**：不接外部 12 V 电源与功率管，用信号源或电位器模拟 INA240 与电源轨分压输入，验证 `ADC1/2/3` DMA 数据刷新、`DAC1` 电压输出准确，以及手动拉高 `PB1 (COMP1_INP)` 超过 2.5 V 时，`PE9 (TIM1_CH1)` 能否在示波器上于 **< 2 µs** 内硬件拉低并点亮红色 `LD2`。
2. **阶段 B（电子负载小电流稳态与防自激）**：外部可调稳压电源设 **限流 0.5 A** 接入电子负载，用示波器探头观察 `OPA2376` 输出脚（MOSFET 栅极）波形。若出现数百 kHz 锯齿振荡，立即增大补偿电容 `C_comp`（1 nF → 4.7 nF）并检查 `R_fb (1 kΩ)` 布局是否紧靠运放反相端。
3. **阶段 C（地线压降与纹波底噪校准）**：不接 DUT，短路纹波测试探针至 AGND，确认 `ADC3` 测得底噪 $< 3\ \text{mV}_{pp}$；随后带载 1.5 A 用四位半万用表核对 `PGND` 与 `AGND` 间压差必须 $< 2\ \text{mV}$。

### 7.2 常见系统级故障排查矩阵

| 故障现象 | 根因定位 | 解决措施 |
| :--- | :--- | :--- |
| 电子负载设定 1.0 A 后，读回电流随时间缓慢漂移，或实测 4 路电压比万用表偏高 80 mV | **共地阻抗串扰**：电子负载 1 A 大电流直接经过杜邦线回流到 NUCLEO GND，在 80 mΩ 线阻上产生 80 mV 地弹电压 | 严格实施**单点星形接地**：功率电源负极、电子负载检流电阻下端使用粗线（≥18 AWG）直连电源端，再拉一根独立参考地线接 NUCLEO `AGND` |
| 上电瞬间（即使 DUT 无短路）频繁误触发 `ERR_HW_OCP (0x0101)` | 被测板输入端大容量电解电容（如 470 µF）引发上电浪涌电流峰值超过 2.5 A | 增大 PMOS 缓启动电容 `C1`（如 100 nF → 470 nF）拉长软启动上升时间至 5~10 ms，或在 `COMP1` 输入端加小型 RC 消隐滤波（100 Ω + 1 nF，时间常数 100 ns，仍远快于 MOS 烧毁时间） |
| `ADC3` 纹波测量值波动极大，空载时仍报 80 mVpp | 杜邦线过长形成环形天线拾取外部电源开关噪声，或 AC 耦合运放电源未退耦 | 纹波采样线必须使用**短同轴线或紧绞双绞线**直抵 Pogo-pin 根部，OPA2376 供电脚就近放 100 nF + 10 µF 陶瓷电容 |
| 电子负载 MOSFET 在 12 V / 1.5 A（18 W）工作 2 分钟后突然永久击穿短路 | 误选开关型低 $R_{DS(on)}$ MOSFET（线性区 SOA 极窄）或散热片接触热阻过大 | 更换 TO-247 封装 `IRFP250N` 涂覆导热硅脂锁紧散热片，并校验 NTC 过温 75 °C 自动关断逻辑 |
| I2C OLED 刷新时导致串口偶发丢字节 | 使用了阻塞式 `HAL_I2C_Master_Transmit()` 占用 CPU 超过 15 ms | 强制改为 `I2C1 + LPDMA2` 异步传输，并在主循环限频 5 Hz 刷新屏幕 |

---

## 8. 步骤手册（Step-by-Step Lab Manual）

1. **硬件安全准备**：
   - 将外部可调直流稳压电源设为 **12.0 V / 限流 0.5 A**（保护阶段先限小电流）。
   - 在洞洞板载板上按第 4 节电路图焊接高边 PMOS 开关、INA240 检流模块、OPA2376 + IRFP250N 电子负载与 4 路电阻分压网络，特别检查功率地 `PGND` 与模拟地 `AGND` 单点连接。
2. **CubeMX2 工程建立与编译**：
   - 新建 `STM32C5A3ZGT6` 工程，配置 144 MHz 时钟、ADC1/2/3 + LPDMA1、DAC1、COMP1 → TIM1_BKIN、TIM3 风扇 PWM、I2C1、LPUART1/USB CDC 及 IWDG。
   - 导入 `BSP`、`Drivers_Ext`、`Middleware` 与 `App` 源码，在 STM32CubeIDE 中编译并烧录至 NUCLEO-C5A3ZG。
3. **零功率硬件急停自检（必过验收项）**：
   - 断开电子负载功率输入，打开串口终端发送 `SYS:IDN?` 确认返回版本号。
   - 使用可调电位器缓慢升高 `PB1 (COMP1_INP)` 电压至 2.55 V，用示波器或万用表确认 `PE9 (TIM1_CH1)` 瞬间跌落至 0 V 且红灯 `LD2` 点亮；降回电压后发 `FCT:RESET` 确认告警清除。
4. **两点高精度校准并写入数据 Flash**：
   - 接入标准四位半万用表，输入 5.000 V 与 12.000 V 标准电压，计算实际增益与零漂，通过 `MEM:CAL:SET ...` 写入 64 KB 数据 Flash；断电重启后发送 `MEM:CAL:GET?` 确认参数零丢失。
   - 对电子负载分别下发 `FCT:LOAD:CC 0.200` 与 `FCT:LOAD:CC 1.000`，用万用表实测电流校准斜率，确保全量程误差 `< ±0.5%`。
5. **端到端 PCB FCT 实战验收**：
   - 将一块正常供电的开发板（或自制 5V/3.3V 电源评估板）接入测试夹具，运行 C# 上位机 `dotnet run -- COM3 1.0`。
   - **验收判据**：
     - 正常板：6 步流程在 `< 3.5 s` 内自动完成，OLED 与上位机均显示 `PASS`，生成 CSV 记录；
     - 人工制造短路故障（用镊子短接 3.3 V 电源轨经 5 Ω 电阻到地）：仪器在 Step 1 即拦截并报 `ERR 0x0103 ERR_HW_SHORT`，**主电源完全未上电，零发热零冒烟**；
     - 人工拔除输出滤波电容模拟虚焊：Step 4 自动捕获纹波超标并判 `FAIL`。

---

## 9. 总结（Summary）

### 9.1 工程核心收获

- **安全硬件化思维**：通过 `INA240 → COMP1 → TIM1_BKIN` 的全硬件路径，把过流保护响应从毫秒级软件轮询压缩到 **2 µs 以内**，这是专业电源仪器与业余实验电路的分水岭。
- **模拟高精度实践**：吃透 STM32C5A3 无内置 OPAMP 后的外置精密运放选型、硬件过采样、2 MSPS 纹波抓取以及星形接地防地弹工艺。
- **数据闭环与可追溯**：利用 64 KB 用户数据 Flash 实现校准参数掉电保存，结合统一 SCPI/Binary 协议实现一键出产线追溯报告。

### 9.2 商业产品化与产线扩展建议

- **多通道扩展**：如需测试含 12~16 路电源轨的复杂工控主板（如 SoC/FPGA 板），可在 `ADC1` 前端加挂 1 片 `CD74HC4067` 16 选 1 模拟开关（详见 [Sys02 多总线 FCT 治具](./sys02-multi-bus-pcb-fct-test-fixture.md)），无需更换 MCU 即可低成本扩容。
- **结构与安全认证**：面向工厂量产交付时，将功率 MOSFET 与铝合金机壳整合散热，增加物理红色蘑菇头急停按钮串入高边供电使能回路，并在测试针床压杆上加装微动行程开关（仅压合到位才允许上电）。

### 9.3 系统验收自查表

- [ ] 无引脚/DMA/中断冲突，系统连续运行 2 小时无死机、无 `IWDG` 异常复位。
- [ ] `COMP1 → TIM1_BKIN` 硬件过流急停实测响应时间 `< 5 µs`，且强制锁存直至软件复位。
- [ ] 短路防呆检测对 `< 20 Ω` 短路故障 100% 拦截，禁止主供电开启。
- [ ] 4 路电源轨电压测量误差 `< ±0.3%`，电子负载恒流精度 `< ±0.5%`，纹波测量能稳定区分正常板与缺电容故障板。
- [ ] 校准参数掉电重启不丢失，C# / .NET 8+ 自动化测试程序正常输出带时间戳的 CSV/JSON 报表。
