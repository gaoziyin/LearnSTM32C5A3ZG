# NUCLEO-C5A3ZG（STM32C5A3ZGT6）硬件参考手册与外设映射总览

> **定位**：本文档是整个学习路径（阶段一单模块/单协议 21 章 + 阶段二多模块实战系统 4 章）的**唯一硬件事实基准（Single Source of Truth）**。所有后续章节的芯片参数、引脚分配、跳线设置、外设数量与电气安全边界均以本文档为准。
>
> **工程严谨性声明**：本文档所有硬件规格均依据 STMicroelectronics 官方文档核实。对于尚未在公开摘要中逐针完全确认的特定板级焊桥（Solder Bridge）或次级排针映射，均以 **`[请以官方 UM3616 原理图核对]`** 显式标注，**绝不编造未经核实的引脚编号**。

---

## 1. 官方技术文档索引

在开展硬件设计、CubeMX 配置或底层寄存器排错时，请务必从 ST 官网下载并备查以下四份核心原始资料：

| 文档类别 | 官方编号 / 名称 | 核心用途 |
| :--- | :--- | :--- |
| **芯片数据手册 (Datasheet)** | **DS15137**（STM32C5Axxx） | 电气绝对最大额定值、封装引脚复用表（AF 表）、外设实例数量、功耗指标与封装机械尺寸 |
| **芯片参考手册 (Reference Manual)** | **RM0522**（STM32C5 系列） | 内部总线矩阵、存储器映射、时钟树、LPDMA、各外设寄存器位域及工作原理详解 |
| **开发板用户手册 (User Manual)** | **UM3616**（STM32C5 Nucleo-144） | NUCLEO-C5A3ZG（PCB 编号 **MB2310**）板载电路、供电跳线、焊桥（SB）、ARDUINO/Morpho/M.2 接口引脚表 |
| **官方固件与驱动包** | **STM32CubeC5**（GitHub: `STMicroelectronics/STM32CubeC5`） | 原生 **HAL2（HAL-on-LL）** 与 LL 驱动库、板级 BSP、FreeRTOS/LwIP/USB 等中间件及官方例程 |

---

## 2. STM32C5A3ZGT6 核心架构与完整外设清单

**STM32C5A3ZGT6** 是 ST 主流高性能 40 nm 工艺 **STM32C5** 系列的旗舰高配型号（LQFP144 封装，1 MB Flash，256 KB SRAM），主打高性价比实时控制、工业以太网/双 CAN-FD 联网与硬件级防抄板安全能力。

### 2.1 内核、存储器与系统总线

| 子系统 | 核实规格（基于 DS15137 / RM0522） | 工程说明与 FCT 价值 |
| :--- | :--- | :--- |
| **CPU 内核** | **Arm® Cortex®-M33 @ 最高 144 MHz**（约 593 CoreMark） | 内置单精度 **FPU**、完整 **DSP** 指令集、**MPU** 内存保护单元 |
| **TrustZone 状态** | **无 TrustZone（无 `TZEN` 选项位）** | **关键架构差异**：STM32C5 系列为精简实时开发复杂度，未启用 Arm TrustZone；安全隔离与防抄板由独立硬件加密外设与 OEMiRoT/生命周期机制实现 |
| **主 Flash 存储** | **1 MB 双 Bank Flash（带 ECC）** | 支持 Read-While-Write（读写并行），极利于双区安全 OTA 与在线参数更新 |
| **数据 Flash / OTP** | **64 KB 用户数据 Flash（双 Bank）+ 4.5 KB OTP** | 天然适合 EEPROM 仿真、保存 FCT 治具 ADC/DAC 校准系数、序列号与密钥指纹 |
| **片上 SRAM** | **256 KB 嵌入式 SRAM（支持 ECC）** | 足以同时承载 LwIP 以太网缓冲、双缓冲高频 ADC 采集队列与 FreeRTOS 多任务栈 |
| **DMA 引擎** | **2 × LPDMA**（LPDMA1 + LPDMA2，共 **16 通道**，8+8） | 集成于多 AHB 总线矩阵，支持**链表（Linked-List）**自动搬运，**无独立 GPDMA**，LPDMA 即主 DMA 引擎 |
| **数学协处理器** | **1 × CORDIC 加速器** | 硬件单周期级计算 $\sin/\cos/\text{atan2}/\sqrt{x}$ 与模长，加速电机 FOC 与交流纹波/相位 FFT 分析 |
| **时钟源** | 内部 HSI / LSI / CSI + 外部 **HSE（板载 48 MHz）** + **LSE（板载 32.768 kHz）** + PLL | 板载 48 MHz HSE 兼顾 USB 精准时钟与 144 MHz 主频倍频；32.768 kHz LSE 为 RTC 与 LPTIM 提供精准时基 |

### 2.2 全量外设资源统计表

> **硬件架构重要勘误（OPAMP 与 COMP 数量说明）**：
> 根据官方 **DS15137**，**STM32C5A3ZGT6 内部不集成 OPAMP（运算放大器）**（OPAMP 仅分布于 STM32C5 部分其他子系列，C5A3 将硅片面积重点分配给了 Ethernet、双 FDCAN、XSPI 与 DPA 加密引擎）；同时内置 **1 个超低功耗模拟比较器（COMP1）** 与 **1 个 12-bit DAC**。
> 因此，在本学习路径的精密模拟与电流采样实战（Ch06/Ch07/Ch08、Sys01、Sys03）中，我们**采用工业级外置精密电流检测运放/仪表运放（如 INA240 / INA180 / OPA2376 / LMV358）配合片内 3×12-bit ADC 与 1×COMP1**；如需第 2 路硬件保护，则结合 **ADC 模拟看门狗（AWD）** 或外置高速比较器（LM393/TLV3501）。这不仅严格忠于芯片实情，更贴合真实 PCB FCT 治具对高共模耐压与高 CMRR 的工程需求。

| 外设分类 | 实例数量与关键指标（DS15137） | 典型电子产品与 PCB FCT 应用 |
| :--- | :--- | :--- |
| **通用 I/O (GPIO/EXTI)** | 最多 **118 个快速 I/O**（LQFP144），全端口支持 EXTI 外部中断 | FCT 继电器矩阵驱动、DUT 在位检测、按键/急停中断捕获 |
| **串口通信** | 最多 **4 × USART**（支持 ISO7816/LIN/IrDA/Modem）、**3 × UART**、**1 × LPUART** | ST-LINK VCP 指令交互、RS485/Modbus、被测板（DUT）串口透传与日志抓包 |
| **定时器全家桶** | 共多达 **17 个定时器**：**2 × 16-bit 高级电机控制定时器**（TIM1/TIM8 类，互补 PWM+死区+硬件刹车）、**4 × 32-bit 通用定时器**、**4~5 × 16-bit 通用定时器**、**2 × 16-bit 基本定时器**（TIM6/TIM7）、**1~2 × 16-bit LPTIM**（Stop 模式下持续运行）`[具体实例号以 DS15137 封装表核对]` | 无刷/直流电机 FOC 驱动、程控风扇调速、DUT 晶振/PWM 频率与占空比精密测量、正交编码器解码、ADC/DAC 定时触发 |
| **系统时钟与看门狗** | **1 × RTC**（日历/闹钟/亚秒时间戳）、**1 × IWDG**、**1 × WWDG**、**1 × SysTick** | 产线测试报告精准时间戳、7×24 小时治具防死机守护、低功耗定时唤醒 |
| **模数/数模与比较器** | **3 × 12-bit SAR ADC**（最多 28 外部+2 内部通道，单路 2.25 MSPS，双路交错 **4.5 MSPS**，硬件过采样 2×~1024×）、**1 × 12-bit DAC**（带输出缓冲）、**1 × 超低功耗 COMP**（注：**无内置 OPAMP**） | 多路电源轨电压/纹波高速采集、程控电子负载基准电压设定、过流微秒级硬件急停（COMP 联动高级定时器 BKIN 刹车） |
| **板级串行总线** | 最多 **2 × I2C FM+**（支持 SMBus/PMBus，最高 1 MHz）、**1 × I3C**（支持动态地址分配与 IBI 带内中断）、**3 × SPI**（复用全双工 **I2S**） | PCB 在板 I2C 传感器/PMIC 探测、新一代 I3C 器件评估、SPI Flash/ADC 读写、I2S 音频链路闭环测试 |
| **高速外部存储接口** | **1 × XSPI（Octo-SPI）**，支持 SPI/Dual/Quad/Octal NOR Flash、PSRAM、HyperBus 及 XIP 内存映射 | 外扩高速 Flash 存放离线 FCT 测试序列与海量 CSV 测试日志（板载 M.2 Key A 插槽） |
| **USB 通信** | **1 × USB 2.0 Full-Speed**（12 Mbps，Device/Host 控制器） | PC 免驱 USB CDC 高速虚拟串口与 Custom HID 治具控制、脱离 ST-LINK 独立运行 |
| **工业车载总线** | **2 × FDCAN**（兼容经典 CAN 2.0B 与最高 5~8 Mbps CAN-FD） | 双路 CAN 环回自检、车载/工控 PCB 通信节点全自动诊断、电机实时高速波形遥测 |
| **以太网 MAC** | **1 × 10/100 Mbps Ethernet MAC**（IEEE-802.3-2002，专用 DMA，RMII 接口，支持 PTP 硬件时间戳） | 产线多工位 ATE 联网、HTTP 状态监控、对接工厂 MES 上传 SN 与 Pass/Fail 测试数据 |
| **硬件安全与加密** | **2 × AES**（含抗 DPA 侧信道攻击 **SAES**，128/256-bit）、**PKA**（抗 DPA 非对称公钥加速，ECC/RSA）、**HASH**（SHA-1/224/256/512/HMAC）、**TRNG**（NIST SP800-90B）、**HUK**（硬件唯一密钥）、**OEMiRoT / 生命周期与读保护** | 产线安全密钥灌装、设备唯一证书签发、固件签名验签 OTA、量产防抄板加密认证 |
| **低功耗模式** | **Sleep / Stop / Standby**（配合 LPTIM / LPUART / RTC / EXTI 唤醒） | 电池供电电子产品超低功耗设计、FCT 治具自动休眠与 DUT 待机静态电流测控 |

---

## 3. STM32C5A3ZGT6 与 NUCLEO-C5A3ZG 系统架构框图

```mermaid
flowchart TB
    subgraph CORE["STM32C5A3ZGT6 核心与存储 (LQFP144)"]
        CPU["Arm Cortex-M33 @ 144 MHz (FPU / DSP / MPU, 无 TrustZone)"]
        MATH["CORDIC 数学加速引擎"]
        FLASH["1 MB 双 Bank Flash (ECC) + 64 KB 数据 Flash + 4.5 KB OTP"]
        SRAM["256 KB SRAM (ECC)"]
        DMA["2 x LPDMA (16 通道链表式 DMA)"]
        SEC["硬件安全子系统 (AES/SAES / PKA / HASH / TRNG / HUK)"]
    end

    subgraph ANALOG["模拟与定时控制域"]
        ADC["3 x 12-bit ADC (最高 4.5 MSPS 交错)"]
        DAC_COMP["1 x 12-bit DAC + 1 x COMP1 (外置运放调理)"]
        TIM["17 x 定时器 (2x高级电机 / 4x32位 / 通用 / 基本 / LPTIM)"]
        SYS["RTC / IWDG / WWDG / 电源管理 (Sleep/Stop/Standby)"]
    end

    subgraph COMM["高速通信与存储接口域"]
        SER["4xUSART / 3xUART / 1xLPUART"]
        BUS["2xI2C FM+ / 1xI3C / 3xSPI(I2S)"]
        XSPI["1 x XSPI (Octo-SPI / HyperBus)"]
        USB_CAN["1 x USB 2.0 FS + 2 x FDCAN"]
        ETH["10/100M Ethernet MAC (RMII + DMA)"]
    end

    subgraph BOARD["NUCLEO-C5A3ZG 板载资源 (MB2310 / UM3616)"]
        STLINK["STLINK-V3EC (CN1 USB-C: SWD + VCP)"]
        PHY["LAN8742A Ethernet PHY + CN14 RJ45"]
        USBC["用户 USB Type-C FS 接口"]
        UI["LD1(PA5) / LD2(PG1) / LD3(PG2) + B1(PC13) / Reset / Boot"]
        EXP["ARDUINO Uno V3 + ST morpho + M.2 Key A (XSPI) + MIPI20"]
        PWR["供电管理 + JP5 (IDD 电流测量跳线) + 48MHz HSE / 32.768kHz LSE"]
    end

    CPU <--> FLASH
    CPU <--> SRAM
    CPU <--> DMA
    CPU <--> MATH
    CPU <--> SEC
    DMA <--> ADC
    DMA <--> SER
    DMA <--> BUS
    DMA <--> XSPI

    SER <--> STLINK
    ETH <--> PHY
    USB_CAN <--> USBC
    XSPI <--> EXP
    ANALOG <--> EXP
    BUS <--> EXP
    TIM <--> UI
    PWR --> CORE
```

---

## 4. 全外设 → 21 章单模块与 4 套系统完整映射总表

为实现 **“一章吃透一个独立模块或通信协议”** 的极致颗粒度，阶段一已细化拆分为 **21 章单模块/单协议精讲**，确保 NUCLEO-C5A3ZG（STM32C5A3ZGT6）的**每一项硬件特性 100% 覆盖、无一遗漏**：

| 硬件模块 / 协议 | 阶段一单模块精讲章节（Ch01–Ch21） | 阶段二多模块系统实战应用（Sys01–Sys04） |
| :--- | :--- | :--- |
| **硬件基准、时钟树、引脚仲裁、防烧板红线** | [00-硬件参考手册](./00-nucleo-c5a3zg-hardware-reference.md) | 全部 4 套系统（资源零冲突仲裁表） |
| **CubeMX2 / HAL2 / C# .NET 8+ 工具链 / 统一协议 / BOM** | [01-工具链、BOM 与统一协议基线](./01-toolchain-and-testbench-setup.md) | 全部 4 套系统（SCPI + Binary TLV + C# 上位机） |
| **GPIO 输入输出 / 板载 LED (LD1~3) / 按键扫描 / 治具 IO** | [Ch01: GPIO、板载 LED 与按键](../stage1-single-modules/ch01-gpio-led-button.md) | [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（继电器矩阵、三色塔灯） |
| **EXTI 外部中断 / NVIC 优先级 / 硬件急停触发** | [Ch02: EXTI 外部中断与急停状态机](../stage1-single-modules/ch02-exti-interrupts.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（在位触发/急停） |
| **USART / UART / LPUART / ST-LINK VCP / LPDMA+IDLE** | [Ch03: 串口、VCP、LPDMA+IDLE 与双模协议引擎](../stage1-single-modules/ch03-usart-vcp-lpdma-protocol.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（SCPI 上报）、[Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（DUT 透传） |
| **基本定时器 (TIM6/7) / 16&32 位通用定时器 / LPTIM / TRGO** | [Ch04: 基本/通用定时器与 LPTIM 低功耗定时](../stage1-single-modules/ch04-timers-basic-gp-lptim.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（采样触发/风冷）、[Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（低功耗唤醒） |
| **高级电机 TIM (互补 PWM+死区+BKIN) / 输入捕获测频 / 正交编码器** | [Ch05: 高级 PWM、输入捕获测频与正交编码器](../stage1-single-modules/ch05-timers-pwm-ic-encoder.md) | [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（32 位测频）、[Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)（互补 PWM+编码器） |
| **3×12-bit ADC + LPDMA1 双缓冲 + VREFINT 校准 + AWD（配外置运放）** | [Ch06: 3×ADC、LPDMA 双缓冲与模拟看门狗](../stage1-single-modules/ch06-adc-lpdma-awd.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（多电源轨采集）、[Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)（三相检流） |
| **1×12-bit DAC 精密直流基准与定时器触发波形激励** | [Ch07: 12-bit DAC 精密基准与波形激励](../stage1-single-modules/ch07-dac-waveform-excitation.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（程控恒流电子负载基准源） |
| **COMP1 超低功耗模拟比较器与硬件微秒级过流/过压急停** | [Ch08: COMP1 比较器与微秒级硬件过流保护](../stage1-single-modules/ch08-comp-overcurrent-protection.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)（COMP1→TIM1_BKIN 硬关断） |
| **CORDIC 硬件数学加速器（Q1.31 三角/双曲/幅相）** | [Ch09: CORDIC 硬件数学加速器](../stage1-single-modules/ch09-cordic-math-accel.md) | [Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)（FOC 硬件 Park/逆 Park 加速） |
| **2×I2C FM+ / SMBus / PMBus（9 脉冲防死锁与 PEC）** | [Ch10: I2C FM+ / SMBus / PMBus 总线协议](../stage1-single-modules/ch10-i2c-smbus-pmbus.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（OLED）、[Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（在板传感器/PMIC 探测） |
| **1×I3C v3.0（ENTDAA 动态地址分配与 IBI 带内中断）** | [Ch11: I3C 总线协议（ENTDAA 与 IBI）](../stage1-single-modules/ch11-i3c-protocol.md) | [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（新一代 I3C 器件产线探测） |
| **3×SPI 高速全双工 + LPDMA（避让 PA5/LD1）** | [Ch12: SPI 高速全双工通信与 LPDMA](../stage1-single-modules/ch12-spi-protocol.md) | [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（SPI Flash JEDEC 校验） |
| **全双工 I2S 音频/同步串行流与 1 kHz 链路测试** | [Ch13: I2S 音频同步协议与链路 FCT 测试](../stage1-single-modules/ch13-i2s-audio-protocol.md) | 音频/消费电子 PCB 产线音频环回 FCT 扩展 |
| **1 MB 双 Bank Flash (RWW+ECC) / 64 KB 数据 Flash EEPROM 仿真 / OTP** | [Ch14: 内部双 Bank Flash、EEPROM 仿真与 OTP](../stage1-single-modules/ch14-internal-flash-eeprom-otp.md) | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（校准参数存储）、[Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（双区安全 OTA） |
| **1×XSPI (Octo-SPI/Quad-SPI/XIP) + 板载 M.2 Key A 插槽** | [Ch15: XSPI / OCTOSPI 与板载 M.2 接口](../stage1-single-modules/ch15-xspi-octospi-m2.md) | [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（断网 CSV/JSON 日志缓存与离线测试序列） |
| **USB 2.0 FS (Type-C, PA11/PA12) CDC 虚拟串口与 Custom HID** | [Ch16: USB 2.0 FS (CDC 与 Custom HID)](../stage1-single-modules/ch16-usb-fs-cdc-hid.md) | [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)、[Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)、[Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（独立高速上位机通道） |
| **2×FDCAN（经典 CAN 2.0B 与 CAN-FD 2~5 Mbps BRS）** | [Ch17: 双路 FDCAN 协议与环回诊断](../stage1-single-modules/ch17-fdcan-protocol.md) | [Sys02](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)（双路自检诊断）、[Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)（1 kHz 实时遥测） |
| **10/100M Ethernet MAC (RMII + LAN8742A + CN14) / LwIP TCP & HTTP** | [Ch18: 以太网 RMII、TCP SCPI 与 HTTP MES](../stage1-single-modules/ch18-ethernet-rmii-tcp-http.md) | [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（产线联网 ATE 与工厂 MES 交互） |
| **32.768 kHz LSE RTC 日历时间戳 + IWDG / WWDG 双看门狗** | [Ch19: RTC 实时时钟与 IWDG/WWDG 双看门狗](../stage1-single-modules/ch19-rtc-and-watchdogs.md) | [Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)、[Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（时间戳与 7×24h 守护） |
| **Sleep / Stop / Standby 低功耗模式 + JP5 IDD 测流 + PHY Power-Down** | [Ch20: 低功耗模式与 JP5 静态电流 FCT 测试](../stage1-single-modules/ch20-low-power-modes-idd.md) | [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（产线空闲节能休眠与时钟恢复） |
| **TRNG / HASH / AES / 抗 DPA SAES / HUK / PKA / OEMiRoT & RDP** | [Ch21: 硬件安全加密与量产防抄板](../stage1-single-modules/ch21-hardware-crypto-security.md) | [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（一机一密密钥灌装与防抄板安全量产） |

---

## 5. NUCLEO-C5A3ZG（MB2310 / UM3616）板载引脚与跳线参考

### 5.1 已核实的板载用户外设引脚（基于 UM3616 与 Zephyr `nucleo_c5a3zg.dts` 双重核对）

| 板载元件 | 颜色 / 功能 | MCU 引脚 | 有效电平 | 冲突与硬件注意事项 |
| :--- | :--- | :--- | :--- | :--- |
| **LD1** | 绿色用户 LED | **`PA5`** | **高电平点亮（Active High）** | 经焊桥 `SB8` 与 ARDUINO `D13` / `SPI1_SCK` 共用！启用 `SPI1` 时 LD1 会随 SCK 闪烁，如需彻底隔离请参考 UM3616 断开 `SB8` |
| **LD2** | 红色用户 LED | **`PG1`** | **低电平点亮（Active Low）** | **注意反相逻辑！** 输出 `0`（Reset）点亮，输出 `1`（Set）熄灭；适合作为 FCT `FAIL` / 故障报警指示灯 |
| **LD3** | 蓝色用户 LED | **`PG2`** | **低电平点亮（Active Low）** | **注意反相逻辑！** 输出 `0`（Reset）点亮，输出 `1`（Set）熄灭；适合作为通信活动或 `BUSY` 状态指示灯 |
| **B1** | 蓝色用户按键（USER） | **`PC13`** | **高电平有效（Active High）** | 按下为高电平，连接至 `EXTI13`；FCT 中常用作手动启动单次测试（Trigger） |
| **Reset 按键** | 黑色复位按键 | `NRST` | 低电平复位 | 硬件复位 MCU（不复位 STLINK-V3EC） |
| **Boot 按键** | 启动模式按键 | `BOOT0` | 按住上电进入系统 Bootloader | 配合 STM32CubeProgrammer 实现串口/USB DFU 救砖或产线烧录 |

### 5.2 板载通信、时钟与调试接口引脚

| 功能模块 | 信号名称 | MCU 引脚 / 硬件器件 | 核实状态与注意事项 |
| :--- | :--- | :--- | :--- |
| **板载调试器** | STLINK-V3EC（`CN1` USB Type-C） | `PA13` (SWDIO), `PA14` (SWCLK), `PB3` (SWO) | 支持 SWD、VCP 虚拟串口、拖拽烧录；另有 **MIPI20** 接口支持 JTAG/4-bit Trace |
| **虚拟串口 (VCP)** | ST-LINK VCP UART | 默认连接 **`LPUART1`**（UM3616 支持 `PA2`/`PA3` 及 `LPUART_CR2.SWAP` 互换） | **重要冲突警告**：当启用板载以太网 RMII 时，`PA2` 被 `ETH_MDIO` 占用！请在使用前对照 **`[请以官方 UM3616 原理图核对]`** 确认 VCP 对应焊桥（SB）与备用 USART（如 PD8/PD9 等）路由状态 |
| **以太网 PHY (RMII)** | 芯片：**LAN8742A-CZ-TR**，网口：**`CN14` (RJ45)** | `PA1` (`ETH_REF_CLK`, 50 MHz)<br>`PA2` (`ETH_MDIO`)<br>`PA7` (`ETH_RMII_CRS_DV`)<br>`PC1` (`ETH_MDC`)<br>`PC4` (`ETH_RMII_RXD0`)<br>`PC5` (`ETH_RMII_RXD1`)<br>`PB13` (`ETH_RMII_TXD1`)<br>`PG11` (`ETH_RMII_TX_EN`)<br>`PG13` (`ETH_RMII_TXD0`) | 以上 9 根 RMII 信号经板载焊桥连接至 LAN8742A；**低功耗测流提醒**：测量 Stop/Standby 电流时，必须先通过 MDIO 将 LAN8742A 写入 Power-Down 模式（或断开对应供电/焊桥），否则 PHY 静态电流会掩盖 MCU 的微安级功耗；如需将这 9 根引脚改作普通 GPIO，需按 UM3616 断开对应焊桥 |
| **用户 USB 2.0 FS** | USB Type-C（Sink 设备口） | `PA11` (`USB_DM`), `PA12` (`USB_DP`) | VBUS 检测引脚与 USB-C CC 引脚具体编号 **`[请以官方 UM3616 原理图核对]`** |
| **高速晶振 (HSE)** | 48 MHz 无源晶振 | `PH0` (OSC_IN), `PH1` (OSC_OUT) | 专用于主 PLL 倍频至 144 MHz 及 USB 48 MHz 精准时钟 |
| **低速晶振 (LSE)** | 32.768 kHz 晶振 | `PC14` (OSC32_IN), `PC15` (OSC32_OUT) | 专用于 RTC 精准日历时钟与 LPTIM 低功耗定时 |
| **扩展接口** | ARDUINO® Uno V3 / ST morpho / M.2 Key A | 见 UM3616 排针总表 | M.2 Key A 插槽引出 **XSPI (Octo-SPI)** 信号，可直接插接 ST 官方或第三方 QSPI/Octal Flash 扩展卡；具体 ARDUINO/Morpho/M.2 针脚号 **`[请以官方 UM3616 原理图核对]`** |

### 5.3 关键跳线（Jumpers）与电源配置

| 跳线位号 | 功能说明 | 默认状态 | 工程操作要点 |
| :--- | :--- | :--- | :--- |
| **`JP5` (IDD)** | **`VDD_MCU` 电流测量跳线**（已核实） | **短接（ON）** | 测量 MCU 运行/休眠电流时，**拔掉 JP5 跳线帽**，在 1-2 脚之间串入高精度数字万用表（mA/µA 档）、电流探头或 ST `X-NUCLEO-LPM01A` 功耗分析仪 |
| **供电选择跳线 (`JP1` / `JP2` 等)** | 选择 `5V_STLK`（`CN1` 供电）、`5V_EXT` 或 `VIN`（7~12 V 外部直流输入） | 默认 `5V_STLK`（USB-C `CN1` 供电） | STLINK-V3EC 通过 `PWR_EN` 电源开关向主板提供限流保护的 5 V；外接大功率 FCT 继电器/负载时，**严禁从板载 5V/3.3V 取大电流**，必须独立外接电源并共地；具体针脚位置 **`[请以官方 UM3616 Section 7 原理图核对]`** |
| **`JP3` (`STLK_NRST` 等)** | 禁用/复位板载 STLINK-V3EC 隔离跳线 | 断开（默认启用板载 ST-LINK） | 短接可将板载 STLINK-V3EC 置于复位高阻态，便于通过 `MIPI20` 接外部 J-Link / STLINK-V3SET 仿真器 **`[具体位号请以官方 UM3616 核对]`** |

---

## 6. 核心引脚冲突与资源仲裁规则（全项目约定）

在阶段二构建多模块系统或设计 FCT 扩展底板（Shield）时，**必须遵守以下 6 条硬性引脚避让原则**：

1. **禁止占用调试与晶振脚**：`PA13`、`PA14`（SWD）、`PC14`、`PC15`（LSE）、`PH0`、`PH1`（HSE）永久保留，禁止分配给 FCT IO。
2. **以太网 RMII 与 VCP 冲突仲裁**：一旦启用 `ETH (RMII)`（如 Ch18、Sys04），`PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13` 全部锁定给 LAN8742A；此时若 VCP 默认走 `PA2/PA3`，需改用未冲突的 USART 端口（或通过焊桥重路由至专用 VCP USART），或者直接改用 **USB CDC / 以太网 TCP** 作为上位机指令通道。
3. **LD1 (`PA5`) 与 `SPI1_SCK` 冲突**：若系统同时需要高速 `SPI1` 和绿色 `PASS` 指示灯，优先将 SPI 外设移至 `SPI2`/`SPI3`（见 Ch12、Sys02），或使用外部 GPIO 驱动三色信号塔，避免 SPI 通信导致 LD1 误闪烁。
4. **LD2 (`PG1`) / LD3 (`PG2`) 反相驱动**：编写 BSP 宏时统一封装 `BSP_LED_On()` / `BSP_LED_Off()`，屏蔽 `LD1`（高有效）与 `LD2/LD3`（低有效）的硬件极性差异。
5. **模拟与数字分区布线**：ADC/DAC/COMP 模拟输入通道优先集中在 Morpho/ARDUINO 的独立模拟区域（如 `PA0/PA3/PA4/PA6/PB0/PB1/PC0/PC2/PC3` 等非以太网占用脚，具体通道号以 DS15137 引脚表与 CubeMX2 引脚视图为准），远离 `ETH_REF_CLK`（50 MHz）和 `XSPI` 高速开关信号。
6. **LPDMA 通道静态规划**：STM32C5A3 共 16 个 LPDMA 通道（`LPDMA1_CH0~7`、`LPDMA2_CH0~7`）。在多模块系统中建议划分：`LPDMA1` 分配给高实时性模拟/控制流（ADC1/2/3、DAC、TIM PWM），`LPDMA2` 分配给通信外设（UART/LPUART TX/RX、SPI/I2C、XSPI）。

---

## 7. 电气极限与 PCB FCT 治具防烧板保护准则

从事电子产品开发与 **PCB 功能测试（FCT）** 时，开发板经常需要通过探针（Pogo-pin）直接接触**尚未验证、可能存在焊接短路或供电异常的被测板（DUT）**。如果不加保护直连 MCU 引脚，极易一次性烧毁 STM32C5A3ZGT6。

### 7.1 STM32C5A3ZGT6 关键电气边界（典型参考，最终以 DS15137 为准）

| 参数项 | 推荐工作范围 | 绝对最大极限（切勿触碰） | FCT 治具设计红线 |
| :--- | :--- | :--- | :--- |
| 数字供电 $V_{DD}$ | 1.71 V ~ 3.6 V（板载默认 3.3 V） | -0.3 V ~ +4.0 V | 严禁将 5 V 电源直连任何 `VDD` 或非 FT 引脚 |
| 模拟供电 $V_{DDA}$ | 2.7 V ~ 3.6 V（满足 ADC/DAC/COMP 全指标） | -0.3 V ~ +4.0 V | 模拟电源加磁珠与 100 nF + 1 µF 退耦电容 |
| 普通 GPIO / 模拟引脚耐压 | $0 \sim V_{DD}$ (3.3 V) | $V_{SS}-0.3\text{ V} \sim V_{DD}+0.3\text{ V}$ | **所有复用 ADC/DAC/COMP 的 `TTa` 引脚均不耐 5 V！** 超过 3.6 V 即可能击穿 |
| 5 V 容忍（FT）数字引脚 | 逻辑输入最高 5 V（需查 DS15137 标注 `FT`） | 最高约 $V_{DD} + 3.6\text{ V}$（不超过 5.5 V） | 即使标为 `FT`，在 FCT 场景仍建议串接限流电阻或电平转换芯片 |
| 单引脚灌/拉电流 $I_{IO}$ | $\le 8\text{ mA}$（推荐 $\le 4\text{ mA}$ 保精度） | 典型 $\pm 20\text{ mA}$（总端口电流受限） | **严禁 GPIO 直接驱动继电器线圈、蜂鸣器或电机！** 必须经 NPN/NMOS（如 2N7002/AO3400）或 ULN2003 驱动 |

### 7.2 PCB FCT 治具“五道防烧板”黄金法则

1. **第一道防线（输入串联限流 + 肖特基钳位）**：所有通往 DUT 测试点的 GPIO 与 ADC 采样线，串联 $220\ \Omega \sim 1\ \text{k}\Omega$ 限流电阻，并在靠近 MCU 端加装低结电容双向 ESD/TVS 管（如 `PESD3V3L4UG` / `USBLC6-2SC6`）或双肖特基钳位二极管（`BAT54S` 钳位至 3.3 V / GND）。
2. **第二道防线（总线隔离与热插拔缓冲）**：DUT 的 I2C、UART、CAN 接口在测试针床压合瞬间存在接触抖动与上电时序差，强烈建议使用带热插拔保护的电平转换/隔离器（如 `TXS0104E`、`PCA9517A`、`ADuM1201`、`ISO1042`）。
3. **第三道防线（先查短路、后给 DUT 上电）**：FCT 治具给 DUT 供电必须经过**程控电源开关（PMOS 高边开关 + 检流电阻 + 硬件比较器 COMP1 过流关断）**。标准测试流程永远是：**先开路测 DUT 电源轨对地阻抗/微电流 → 确认无短路 → 缓启动上电 → 再打开数字信号通道**，防止“寄生供电（Back-powering）”倒灌烧毁 DUT 或 MCU。
4. **第四道防线（模拟与大电流单点星形接地）**：继电器回流地、程控电子负载大电流地（PGND）必须与 NUCLEO-C5A3ZG 模拟信号地（AGND）分开走线，最终在电源入口处**单点汇接**，否则 1 A 负载电流在 100 mΩ 杜邦线上就会产生 100 mV 压降，彻底毁掉 ADC 毫伏级测量精度。
5. **第五道防线（断电放电泄放回路）**：当被测板含大容量电解电容时，测试结束后应通过泄放电阻将 DUT 电源轨放电至 $< 0.3\text{ V}$ 再抬起测试针床，避免探针拉弧打火损坏针头与芯片。

---

## 8. 下一步指引

核实完硬件规格与引脚红线后，请继续阅读 [01-开发环境、外购/自制 BOM 与统一 FCT 通信协议基线](./01-toolchain-and-testbench-setup.md)，完成 STM32CubeIDE / CubeMX2（C HAL2）与 **.NET 8+ / C#** 上位机环境搭建、按「外购成品模块 vs 自制电路/夹具」备齐物料，并掌握贯穿全书的 **SCPI + Binary TLV 统一通信协议**。
