# NUCLEO-C5A3ZG（STM32C5A3ZGT6）嵌入式系统开发与 PCB 功能测试（FCT）全栈学习路径

> **项目定位**：以 STMicroelectronics 新一代主流 144-pin 开发板 **NUCLEO-C5A3ZG（STM32C5A3ZGT6）** 为核心硬件载体，打造一套面向**个人电子产品研发**与 **PCB 功能测试（Functional Circuit Test, FCT）自动化治具业务**的渐进式工程学习体系。
>
> **全套文档共 28 篇**：本导航主页 + **2 篇**硬件/工具链/协议基准 + **21 篇**阶段一单模块/单协议精讲（一章吃透一个独立模块或通信协议）+ **4 篇**阶段二多模块商用实战系统。
>
> **双端技术栈与硬件严谨性承诺**：
> - **单片机固件（MCU FW）**：统一采用 **C 语言（STM32CubeC5 HAL2 / LL + LPDMA）**，所有规格严格对照 ST 官方 **DS15137 / RM0522 / UM3616（MB2310）** 核实；
> - **PC 上位机与产线 ATE 测试引擎**：100% 采用工业级 **C# / .NET 8+**（`System.IO.Ports`、`BinaryPrimitives`、`Span<byte>`、`TcpClient`、`HttpClient`、`HttpListener`、`HidSharp`、`System.Security.Cryptography`、`System.Text.Json`），轻松演进为 WPF / Avalonia 产线桌面端与 MES 服务端；
> - **硬件采购与动手清晰边界**：每一章均显式区分 **`[外购成品模块]`**（型号/规格/参考价/采购关键词）与 **`[自制电路/夹具]`**（洞洞板/双层 PCB 制法、阻容参数、接地隔离散热工艺与上电前自检）。

---

## 1. NUCLEO-C5A3ZG（STM32C5A3ZGT6）核实硬件亮点总览

| 维度 | 官方核实规格（DS15137 / RM0522 / UM3616） | 对电子产品研发与 PCB FCT 业务的直接价值 |
| :--- | :--- | :--- |
| **内核与算力** | **Arm® Cortex®-M33 @ 最高 144 MHz**（~593 CoreMark），内置单精度 **FPU**、**DSP**、**MPU** 及 **CORDIC** 硬件数学加速器 | 单芯片实时承担 FOC 电机闭环、高速信号处理与多通道 FCT 测序器 |
| **存储与 DMA** | **1 MB 双 Bank Flash (ECC)** + **64 KB 用户数据 Flash** + **4.5 KB OTP**；**256 KB SRAM (ECC)**；**2 × LPDMA**（共 **16 通道链表式 DMA**，无独立 GPDMA） | 双 Bank 支持无感安全 OTA；64 KB 数据 Flash 专存校准系数；16 通道 LPDMA 支撑高频采样与多总线并发零丢包 |
| **I/O 与定时器** | 最多 **118 个快速 I/O (EXTI)**；多达 **17 个定时器**（2×高级电机控制、4×32位通用、通用/基本、LPTIM） | 驱动多路光耦继电器矩阵、硬件急停联锁、单周期测频测占空比、正交编码器鉴向与电机互补 PWM |
| **模拟测控** | **3 × 12-bit SAR ADC**（2.25 MSPS / 交错 **4.5 MSPS** + 模拟看门狗 AWD）、**1 × 12-bit DAC**、**1 × 超低功耗 COMP1** | 多路电源轨电压/纹波高速监测、程控电子负载直流/波形基准源与微秒级硬件过流急停 |
| **全栈通信接口** | 4×USART / 3×UART / 1×LPUART、2×I2C FM+ (SMBus/PMBus)、1×I3C、3×SPI (复用全双工 I2S)、**1×XSPI (Octo-SPI + 板载 M.2 Key A 插槽)**、**1×USB 2.0 FS (Type-C)**、**2×FDCAN**、**10/100M Ethernet MAC (RMII + 板载 LAN8742A-CZ-TR + CN14 RJ45)** | 覆盖消费电子、工控、车载与工厂以太网全协议栈，一套治具母板通吃绝大多数被测板（DUT） |
| **安全与低功耗** | **2×AES（含抗 DPA SAES）**、**PKA**、**HASH**、**TRNG**、**HUK**、OEMiRoT / RDP 防抄板；RTC + IWDG/WWDG；Sleep/Stop/Standby（板载 **`JP5`** IDD 测流跳线） | 支撑一机一密密钥灌装、代工厂防多烧抄板、7×24 小时无人值守与微安级静态电流测试 |

> **4 条核心硬件事实与防踩坑提醒（务必先读 [00-硬件参考手册](./docs/00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)）**：
> 1. **无 TrustZone**：STM32C5 系列采用**无 TrustZone（无 `TZEN` 位）**的 Cortex-M33，安全防抄板由独立硬件加密引擎（SAES/PKA/HASH/TRNG/HUK）与 OEMiRoT/生命周期实现。
> 2. **片内不集成 OPAMP**：根据 **DS15137**，`STM32C5A3ZGT6` 内部**不含 OPAMP**（内置 3×ADC + 1×DAC + 1×COMP1）。凡需精密电流采样或信号放大（Ch06–Ch08、Sys01、Sys03），均采用**外置工业级检流/轨到轨运放（INA240 / INA180 / OPA2376 / LMV358）+ 片内 ADC/COMP1** 方案，高共模耐压且贴近工业量产实践。
> 3. **板载 LED 极性与按键（UM3616 已核实）**：`LD1`（绿=`PA5`，**高有效**，经 `SB8` 与 `D13/SPI1_SCK` 共用）、`LD2`（红=`PG1`，**低有效**）、`LD3`（蓝=`PG2`，**低有效**）、`B1`（蓝键=`PC13`，**高有效**）；外扩 SPI 优先使用 `SPI2`/`SPI3` 避开 `PA5`。
> 4. **以太网 RMII 与 VCP 冲突仲裁**：板载 9 根 RMII 信号（`PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13`）连接 `LAN8742A-CZ-TR`；启用以太网时 `PA2` 被 `ETH_MDIO` 占用，与默认 `LPUART1` VCP 冲突，需切换备用 USART 或改用独立 USB CDC / TCP 通信；做 `JP5` 低功耗测流前必须通过 MDIO 将 `LAN8742A` 写入 Power-Down。

---

## 2. 分阶段渐进式学习路线图（约 150 ~ 210 学时）

学习路线按 **“基座先行 → 基础破冰 → 模拟与中低速总线 → 高速总线与存储 → 工业通信/联网/安全 → 多模块商用 FCT 系统集成”** 六个递进波次推进：

```mermaid
flowchart TB
    S0["阶段 0: 硬件基准、HAL2 + C# .NET 8+ 工具链与统一 FCT 协议 (00-01, 约 8h)"]
    subgraph S1_A["波次 1A: 零门槛核心基础 (Ch01-Ch05, 约 30h)"]
        B1["Ch01 GPIO -> Ch02 EXTI -> Ch03 USART/VCP/LPDMA"]
        B2["Ch04 基本/通用/LPTIM 定时器 -> Ch05 高级 PWM/测频/编码器"]
    end
    subgraph S1_B["波次 1B: 模拟测控、数学加速与 I2C (Ch06-Ch10, 约 32h)"]
        A1["Ch06 3xADC+LPDMA+AWD -> Ch07 12-bit DAC -> Ch08 COMP1 硬件急停"]
        A2["Ch09 CORDIC 数学加速 -> Ch10 I2C FM+/SMBus/PMBus"]
    end
    subgraph S1_C["波次 1C: 高速总线、存储与 USB (Ch11-Ch16, 约 38h)"]
        H1["Ch11 I3C -> Ch12 SPI -> Ch13 I2S 音频"]
        H2["Ch14 双 Bank Flash/EEPROM -> Ch15 XSPI(M.2) -> Ch16 USB FS CDC/HID"]
    end
    subgraph S1_D["波次 1D: 工业通信、联网、低功耗与安全 (Ch17-Ch21, 约 36h)"]
        N1["Ch17 双路 FDCAN -> Ch18 Ethernet RMII(LAN8742A) TCP/HTTP"]
        N2["Ch19 RTC与双看门狗 -> Ch20 低功耗与 JP5 测流 -> Ch21 硬件安全防抄板"]
    end
    subgraph S2["阶段 2: 多模块商用电子产品与 PCB FCT 实战系统 (Sys01-Sys04, 约 56h)"]
        SYS1["Sys01: 智能电源轨监测与程控电子负载 FCT 仪"]
        SYS2["Sys02: 全自动多总线 PCB FCT 通用测试治具"]
        SYS3["Sys03: 精密闭环电机驱控与产线老化测试系统"]
        SYS4["Sys04: 联网产线 ATE 工作站与安全密钥灌装/OTA"]
    end

    S0 --> B1 --> B2 --> A1 --> A2 --> H1 --> H2 --> N1 --> N2
    A2 -.-> SYS1
    H2 -.-> SYS2
    N1 -.-> SYS3
    N2 --> SYS4
    SYS1 --> SYS2 --> SYS3 --> SYS4
```

### 全套 25 篇实战文档统一 9 大工程结构

阶段一（`ch01`–`ch21`）与阶段二（`sys01`–`sys04`）的每一篇文档均严格落地完整的 9 大工程章节：
**① 设计概念** → **② 使用场景（电子产品 & PCB FCT）** → **③ 原理图（Mermaid 架构与时序）** → **④ 电路图（ASCII 电路 + 参数计算 + 核实引脚表 + `[外购成品模块]`/`[自制电路/夹具]` 物料表与制作自检工艺）** → **⑤ 单片机 FW 开发（C 语言 HAL2 / LPDMA）** → **⑥ 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机验证程序）** → **⑦ 调试（示波器/逻辑分析仪/抓包与排错表）** → **⑧ 步骤手册（编号实操与 Pass/Fail 验收）** → **⑨ 总结（避坑复盘与进阶衔接）**。

---

## 3. 全套 27 篇技术文档完整导航目录

### 阶段 0：硬件基准、双端工具链与统一协议（必读起点，预计 8 学时）

| 序号 | 文档名称与直达链接 | 核心内容摘要 | 预计学时 |
| :---: | :--- | :--- | :---: |
| **00** | [NUCLEO-C5A3ZG（STM32C5A3ZGT6）硬件参考手册与外设映射总览](./docs/00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) | DS15137/RM0522/UM3616 核实规格、系统架构图、21 章+4 系统外设映射表、板载引脚与跳线 (`JP5`/`CN1`/`CN14`)、6 条冲突仲裁铁律与五道防烧板法则 | 3 h |
| **01** | [开发环境搭建、外购/自制 BOM 与统一 FCT 通信协议基线](./docs/00-hardware-and-environment/01-toolchain-and-testbench-setup.md) | STM32CubeIDE/CubeMX2/CubeC5（HAL2）+ **.NET 8+ / C#** 环境搭建、分级 `[外购成品模块]` vs `[自制电路/夹具]` 总表与制作工艺、**统一 SCPI + Binary TLV 协议与 `FctClient.cs` 公共库** | 5 h |

### 阶段 1A：核心基础单模块（零门槛破冰，Ch01–Ch05，预计 30 学时）

| 章节 | 文档名称与直达链接 | 覆盖模块 / 协议 | 难度与学时 |
| :---: | :--- | :--- | :---: |
| **Ch01** | [第 1 章：入门破冰 — GPIO 基础输入输出、板载 LED 极性、按键扫描与 FCT 治具安全 IO 驱动](./docs/stage1-single-modules/ch01-gpio-led-button.md) | GPIO、BSRR、板载 LD1(`PA5`)/LD2(`PG1`)/LD3(`PG2`)/B1(`PC13`) BSP、按键状态机与防烧板 IO 驱动 | ★☆☆☆☆ · 5 h |
| **Ch02** | [第 2 章：EXTI 外部中断与 NVIC 优先级 — 硬件边沿捕获、非阻塞消抖与 FCT 急停/压合联锁状态机](./docs/stage1-single-modules/ch02-exti-interrupts.md) | EXTI0~15 同号互斥、NVIC 优先级分层、常闭 (NC) 急停联锁与中断消抖 | ★★☆☆☆ · 5 h |
| **Ch03** | [第 3 章：串口通信与协议大脑 — USART/UART/LPUART、ST-LINK VCP、LPDMA2+IDLE 不定长收发与双模协议引擎](./docs/stage1-single-modules/ch03-usart-vcp-lpdma-protocol.md) | USART/UART/LPUART、STLINK-V3EC VCP、LPDMA2+IDLE+RingBuffer、SCPI/Binary TLV 协议引擎 | ★★☆☆☆ · 7 h |
| **Ch04** | [第 4 章：定时基准全家桶 — 基本定时器 (TIM6/TIM7)、16/32 位通用定时器、TRGO 硬件触发与 LPTIM 超低功耗定时](./docs/stage1-single-modules/ch04-timers-basic-gp-lptim.md) | 基本 TIM6/7 (10 kHz TRGO)、32 位 TIM5 微秒秒表、16 位通用 TIM、32.768 kHz LSE LPTIM1 | ★★☆☆☆ · 6 h |
| **Ch05** | [第 5 章：高级电机 PWM、输入捕获测频与正交编码器 — 互补死区刹车、32 位脉宽测量与 4 倍频鉴向](./docs/stage1-single-modules/ch05-timers-pwm-ic-encoder.md) | 高级电机 TIM1（互补 PWM/死区/BKIN + DBGMCU 冻结）、32 位 TIM2 PWM 输入捕获、TIM3 正交编码器 | ★★★☆☆ · 7 h |

### 阶段 1B：模拟测控、数学加速与 I2C（Ch06–Ch10，预计 32 学时）

| 章节 | 文档名称与直达链接 | 覆盖模块 / 协议 | 难度与学时 |
| :---: | :--- | :--- | :---: |
| **Ch06** | [第 6 章：3×12-bit ADC、LPDMA 双缓冲高速采样、VREFINT 校准与模拟看门狗 (AWD)](./docs/stage1-single-modules/ch06-adc-lpdma-awd.md) | 3×12-bit ADC + TIM6 触发 + LPDMA1 双缓冲 + VREFINT 自校准 + AWD1 + 外置 INA180/INA240 检流调理 | ★★★☆☆ · 7 h |
| **Ch07** | [第 7 章：12-bit DAC 精密直流基准与波形激励](./docs/stage1-single-modules/ch07-dac-waveform-excitation.md) | 1×12-bit DAC 两点校准、TIM7+LPDMA1 波形发生、RC 重构滤波与外置 OPA2376/LMV358 缓冲 | ★★★☆☆ · 6 h |
| **Ch08** | [第 8 章：COMP1 片内模拟比较器与硬件微秒级过流/过压保护](./docs/stage1-single-modules/ch08-comp-overcurrent-protection.md) | COMP1（迟滞/消隐/内部 DAC 门限）直连 TIM1_BKIN 锁存急停，及 AWD / 外置 LM393 双路扩展 | ★★★☆☆ · 6 h |
| **Ch09** | [第 9 章：CORDIC 硬件数学加速器（Q1.31 定点、幅相计算与 FOC/波形预处理）](./docs/stage1-single-modules/ch09-cordic-math-accel.md) | CORDIC 协处理器、Q1.31 饱和防溢出转换、sin/cos/atan2/模长/开方加速与 DWT 实测对比 | ★★★☆☆ · 6 h |
| **Ch10** | [第 10 章：I2C FM+ / SMBus / PMBus 总线协议（2×I2C、9 脉冲防死锁与 PEC 校验）](./docs/stage1-single-modules/ch10-i2c-smbus-pmbus.md) | 2×I2C FM+ (最高 1 MHz)、SMBus/PMBus CRC-8 PEC、上拉计算、9 脉冲总线防死锁与器件扫描 | ★★★☆☆ · 7 h |

### 阶段 1C：高速串行总线、存储与 USB（Ch11–Ch16，预计 38 学时）

| 章节 | 文档名称与直达链接 | 覆盖模块 / 协议 | 难度与学时 |
| :---: | :--- | :--- | :---: |
| **Ch11** | [第 11 章：I3C 总线协议 — MIPI I3C 动态地址分配 (ENTDAA) 与带内中断 (IBI)](./docs/stage1-single-modules/ch11-i3c-protocol.md) | 1×MIPI I3C（RSTDAA/ENTDAA 动态赋址、48-bit PID、推挽 SDR 高速传输与 IBI 带内中断） | ★★★☆☆ · 6 h |
| **Ch12** | [第 12 章：SPI 高速全双工通信协议 — 多从机、LPDMA 零拷贝与避让 PA5/LD1 实战](./docs/stage1-single-modules/ch12-spi-protocol.md) | 3×SPI（Mode 0~3、软件多片选、LPDMA2 零拷贝读写 W25Q64 Flash，明确避让 `PA5/LD1`） | ★★★☆☆ · 6 h |
| **Ch13** | [第 13 章：I2S 音频/同步串行协议 — LPDMA 乒乓流与 1 kHz 音频链路 FCT 测试](./docs/stage1-single-modules/ch13-i2s-audio-protocol.md) | 全双工 I2S（Philips 标准、48 kHz 高精度 PLL、LPDMA2 乒乓缓冲与 1 kHz 音频链路闭环测试） | ★★★☆☆ · 6 h |
| **Ch14** | [第 14 章：内部存储系统 — 1 MB 双 Bank Flash (RWW+ECC)、64 KB 数据 Flash 磨损均衡 EEPROM 仿真与 OTP](./docs/stage1-single-modules/ch14-internal-flash-eeprom-otp.md) | 1 MB 双 Bank Flash (RWW+ECC)、64 KB 用户数据 Flash 掉电安全磨损均衡 EEPROM 仿真、4.5 KB OTP | ★★★☆☆ · 6 h |
| **Ch15** | [第 15 章：外部高速存储 — XSPI (Octo-SPI / Quad-SPI)、XIP 内存映射与板载 M.2 Key A 接口](./docs/stage1-single-modules/ch15-xspi-octospi-m2.md) | 1×XSPI (Octo-SPI/Quad-SPI)、Auto-Polling、XIP 内存映射与板载 **M.2 Key A** 串行存储槽 | ★★★★☆ · 7 h |
| **Ch16** | [第 16 章：USB 2.0 Full-Speed 协议 — CDC 虚拟串口与 Custom HID 免驱工业通信](./docs/stage1-single-modules/ch16-usb-fs-cdc-hid.md) | USB 2.0 FS (`PA11/PA12` + 48 MHz HSE)、CDC 虚拟串口与 Custom HID（C# `HidSharp` 防 COM 口漂移） | ★★★★☆ · 7 h |

### 阶段 1D：工业总线、以太网、低功耗与硬件安全（Ch17–Ch21，预计 36 学时）

| 章节 | 文档名称与直达链接 | 覆盖模块 / 协议 | 难度与学时 |
| :---: | :--- | :--- | :---: |
| **Ch17** | [第 17 章：双路 FDCAN 总线协议（经典 CAN 2.0B 与 CAN-FD BRS）](./docs/stage1-single-modules/ch17-fdcan-protocol.md) | 2×FDCAN（经典 CAN 2.0B & CAN-FD 2~5 Mbps BRS、TDC、Message RAM 过滤、分裂 120 Ω 终端与环回压测） | ★★★★☆ · 7 h |
| **Ch18** | [第 18 章：10/100M 以太网 Ethernet MAC (RMII + LAN8742A) 与 TCP/HTTP 服务](./docs/stage1-single-modules/ch18-ethernet-rmii-tcp-http.md) | 10/100M Ethernet MAC + 9 根核实 RMII 引脚 + `LAN8742A-CZ-TR` + `CN14`、LwIP TCP 5025 SCPI 与 HTTP MES | ★★★★☆ · 8 h |
| **Ch19** | [第 19 章：RTC 实时时钟与双看门狗（IWDG + WWDG）高可用守护](./docs/stage1-single-modules/ch19-rtc-and-watchdogs.md) | 32.768 kHz LSE RTC 日历/亚秒时间戳/备份寄存器黑匣子、IWDG 与 WWDG（EWI 提前安全断电） | ★★★☆☆ · 6 h |
| **Ch20** | [第 20 章：低功耗模式（Sleep / Stop / Standby）与 JP5 静态电流 FCT 测试](./docs/stage1-single-modules/ch20-low-power-modes-idd.md) | Sleep/Stop/Standby、Stop 唤醒先恢复 `SystemClock_Config()` 再 `HAL_ResumeTick()`、`LAN8742A` Power-Down 与 `JP5` 微安测流 | ★★★★☆ · 7 h |
| **Ch21** | [第 21 章：硬件安全加密与量产防抄板（TRNG / HASH / SAES / HUK / PKA / OEMiRoT）](./docs/stage1-single-modules/ch21-hardware-crypto-security.md) | 无 TrustZone 下的安全架构、TRNG、HASH SHA-256、抗 DPA SAES + HUK、抗 DPA PKA ECDSA P-256 与 RDP/生命周期 | ★★★★☆ · 8 h |

### 阶段 2：多模块协同系统与商用 PCB FCT 实战（Sys01–Sys04，预计 56 学时）

| 系统 | 文档名称与直达链接 | 多模块协同架构与解决的商业痛点 | 预计学时 |
| :---: | :--- | :--- | :---: |
| **Sys01** | [阶段二实战系统 1：多通道智能电源轨监测与程控电子负载 FCT 仪](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md) | 3×ADC+LPDMA1 + 外置 INA240/OPA2376 + COMP1→TIM1_BKIN 急停 + DAC1 恒流电子负载 + TIM3 风冷 + I2C OLED + 64KB 数据 Flash 校准库 + `Sys01PwrFctRunner.cs`。**解决 PCB 上电防烧板、电源轨纹波与待机漏电自动化体检** | 13 h |
| **Sys02** | [阶段二实战系统 2：全自动多总线 PCB 功能测试治具（FCT Fixture）](./docs/stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) | 光耦继电器矩阵 + 16 路模拟开关 + 热插拔总线隔离 + I2C/I3C 探测 + SPI2 Flash 校验 + UART 透传 + 双 FDCAN 环回 + TIM2 测频 + USB CDC/HID + 三色塔灯 + 表驱动 JSON `Sys02MultiBusFctRunner.cs`。**打造中小批量 PCBA 代测通用母板平台** | 14 h |
| **Sys03** | [阶段二实战系统 3：精密闭环电机/执行器驱动与产线老化测试系统](./docs/stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) | TIM1 20 kHz 互补 PWM+死区+BKIN + TIM2 正交编码器 + 外置 INA240 三相检流 + ADC1/2 中点同步采样 + CORDIC Q1.31 硬件 FOC + COMP1 锁存 + FDCAN1/USB 1 kHz 遥测 + 双看门狗 + `Sys03MotorEolRunner.cs`。**打通机电产品闭环控制与双机对拖负载老化** | 14 h |
| **Sys04** | [阶段二实战系统 4：网络化产线 ATE 测试工作站与硬件安全密钥灌装/固件管理系统](./docs/stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) | Ethernet RMII (LAN8742A+CN14) + LwIP HTTP MES + SNTP/RTC 时间戳 + M.2 XSPI 断网缓存 + SAES/HUK/PKA/HASH/TRNG 一机一密灌装 + 1 MB 双 Bank 安全 OTA + PHY Power-Down + 零依赖 `MockMesServer.cs`。**面向规模化量产与代工厂防抄板安全交付** | 15 h |

---

## 4. 100% 全外设覆盖核验矩阵

| 硬件资源类别 | 具体片上 / 板载模块 | 阶段一单模块精讲 | 阶段二多模块实战系统 |
| :--- | :--- | :--- | :--- |
| **内核与总线** | Cortex-M33 @ 144 MHz (FPU/DSP/MPU, 无 TrustZone)、48 MHz HSE / 32.768 kHz LSE、2×LPDMA (16 通道) | [00](./docs/00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[Ch03](./docs/stage1-single-modules/ch03-usart-vcp-lpdma-protocol.md)、[Ch06](./docs/stage1-single-modules/ch06-adc-lpdma-awd.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md) ~ [Sys04](./docs/stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) |
| **GPIO 与 EXTI** | 118 GPIO、EXTI0~15、板载 LD1(`PA5`)/LD2(`PG1`)/LD3(`PG2`)/B1(`PC13`)/Reset/Boot | [Ch01](./docs/stage1-single-modules/ch01-gpio-led-button.md)、[Ch02](./docs/stage1-single-modules/ch02-exti-interrupts.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys02](./docs/stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) |
| **串口与 VCP** | 4×USART / 3×UART / 1×LPUART、STLINK-V3EC (`CN1`) VCP、SWD/MIPI20 | [01](./docs/00-hardware-and-environment/01-toolchain-and-testbench-setup.md)、[Ch03](./docs/stage1-single-modules/ch03-usart-vcp-lpdma-protocol.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys02](./docs/stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) |
| **17 路定时器** | 基本 TIM6/7、16&32 位通用 TIM、LPTIM、2×高级电机 TIM (互补 PWM+死区+BKIN/输入捕获/正交编码器) | [Ch04](./docs/stage1-single-modules/ch04-timers-basic-gp-lptim.md)、[Ch05](./docs/stage1-single-modules/ch05-timers-pwm-ic-encoder.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys02](./docs/stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)、[Sys03](./docs/stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) |
| **模拟与数学加速** | 3×12-bit ADC (+AWD)、1×12-bit DAC、1×COMP1、CORDIC（+ 外置工业级运放替代无片内 OPAMP） | [Ch06](./docs/stage1-single-modules/ch06-adc-lpdma-awd.md)、[Ch07](./docs/stage1-single-modules/ch07-dac-waveform-excitation.md)、[Ch08](./docs/stage1-single-modules/ch08-comp-overcurrent-protection.md)、[Ch09](./docs/stage1-single-modules/ch09-cordic-math-accel.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys03](./docs/stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) |
| **板级串行总线** | 2×I2C FM+ (SMBus/PMBus)、1×I3C (ENTDAA/IBI)、3×SPI、全双工 I2S | [Ch10](./docs/stage1-single-modules/ch10-i2c-smbus-pmbus.md)、[Ch11](./docs/stage1-single-modules/ch11-i3c-protocol.md)、[Ch12](./docs/stage1-single-modules/ch12-spi-protocol.md)、[Ch13](./docs/stage1-single-modules/ch13-i2s-audio-protocol.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys02](./docs/stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) |
| **片内外存储** | 1 MB 双 Bank Flash (RWW+ECC)、64 KB 数据 Flash EEPROM 仿真、4.5 KB OTP、1×XSPI (Octo-SPI + M.2 Key A) | [Ch14](./docs/stage1-single-modules/ch14-internal-flash-eeprom-otp.md)、[Ch15](./docs/stage1-single-modules/ch15-xspi-octospi-m2.md) | [Sys01](./docs/stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)、[Sys04](./docs/stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) |
| **USB 与 FDCAN** | USB 2.0 FS (Type-C, CDC/Custom HID)、2×FDCAN (经典 CAN & CAN-FD BRS) | [Ch16](./docs/stage1-single-modules/ch16-usb-fs-cdc-hid.md)、[Ch17](./docs/stage1-single-modules/ch17-fdcan-protocol.md) | [Sys02](./docs/stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)、[Sys03](./docs/stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)、[Sys04](./docs/stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) |
| **以太网 MAC** | 10/100M Ethernet MAC (RMII + LAN8742A-CZ-TR + CN14 RJ45)、LwIP TCP/HTTP | [Ch18](./docs/stage1-single-modules/ch18-ethernet-rmii-tcp-http.md) | [Sys04](./docs/stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) |
| **时钟/功耗/安全** | RTC、IWDG/WWDG、Sleep/Stop/Standby (`JP5` IDD)、TRNG/HASH/AES/SAES(DPA)/HUK/PKA、OEMiRoT/RDP | [Ch19](./docs/stage1-single-modules/ch19-rtc-and-watchdogs.md)、[Ch20](./docs/stage1-single-modules/ch20-low-power-modes-idd.md)、[Ch21](./docs/stage1-single-modules/ch21-hardware-crypto-security.md) | [Sys03](./docs/stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)、[Sys04](./docs/stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) |

---

## 5. 硬件物料策略总览：`[外购成品模块]` vs `[自制电路/夹具]`

为帮你把每一分钱与每一小时都花在刀刃上，全套学习路径将外部硬件清晰划分为两类（完整型号、价格、采购关键词与详细自制工艺请见 [01-工具链与分级 BOM 手册](./docs/00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及各章第 4 节）：

| 类别 | 核心原则 | 典型清单 | 参考投入 (CNY) |
| :--- | :--- | :--- | :---: |
| **`[外购成品模块]`** | **标准化、高密度芯片模组直接采购**，避免在重复造轮子上消耗精力 | NUCLEO-C5A3ZG、INA240/INA180 检流模块、OPA2376/LMV358 运放、TJA1051T/3 CAN-FD 收发器、W25Q64/128 Flash、SSD1306 OLED、LSM6DSV16X I3C 模块、MAX98357A/INMP441 I2S 模块、光耦继电器/CD74HC4067、逻辑分析仪/四位半万用表/限流稳压电源 | 阶段一约 ¥250~¥360（不含仪表）；阶段二按需选配 |
| **`[自制电路/夹具]`** | **防烧板保护、大电流功率级、机械探针与 Morpho 载板必须自制**，每章均附完整焊法、接地/散热与上电前自检 | ① 通用 IO 防烧板保护与 10:1 精密分压小板<br>② IRFP250N 程控电子负载功率级与散热模组<br>③ NUCLEO-C5A3ZG Morpho 扩展母板 + P75-E2 Pogo-pin 弹簧针床测试架<br>④ 专项功能治具（NC 急停板、JP5 防烧表旁路夹具、百兆 RJ45 物理环回测试头、6P 安全灌装探针板等） | 散件与 2 层免费/低价打样合计约 ¥150~¥220 |

---

## 6. 电子产品研发 & PCB 功能测试（FCT）业务演进路径

```mermaid
flowchart LR
    L1["台阶 1: 嵌入式全外设掌控与 C# 自动化基座 (Ch01-Ch21)"]
    L2["台阶 2: 实验室/试产防烧板电源体检仪 (Sys01)"]
    L3["台阶 3: 中小批量 PCBA 通用多总线 FCT 治具 (Sys02)"]
    L4["台阶 4: 精密机电闭环产品与负载老化台 (Sys03)"]
    L5["台阶 5: 联网 MES 产线工作站与防抄板安全量产 (Sys04)"]

    L1 --> L2 --> L3 --> L4 --> L5
```

1. **台阶 1（独立研发基座）**：通过 21 章单模块/单协议逐个击破，建立扎实的 C 语言 HAL2 + C# / .NET 8+ 双端工程能力。
2. **台阶 2（研发与试产止损利器 — Sys01）**：用极低 BOM 成本自制多电源轨监测与程控电子负载仪，彻底告别“新板首次上电冒烟”与隐性待机漏电。
3. **台阶 3（承接中小批量 PCBA 代测业务 — Sys02）**：以“NUCLEO-C5A3ZG 通用测试母板 + 可换 Pogo-pin 针床载板 + JSON 配置化 C# 测试引擎”模式，快速承接 50 ~ 5,000 片/月的 PCBA 功能测试治具定制与外协测试服务。
4. **台阶 4（切入高附加值机电产品 — Sys03）**：掌握 144 MHz Cortex-M33 + CORDIC 硬件 FOC 闭环驱动与双机对拖自动化老化台，覆盖工业伺服、智能执行器与医疗精密泵阀领域。
5. **台阶 5（规模化量产与防抄板交付 — Sys04）**：升级为以太网联网 ATE 工作站，打通工厂 MES 溯源、断网续传与硬件加密一机一密灌装，严防代工厂多烧盗版。

---

## 立即开始你的第一课

1. 核对芯片规格、引脚冲突与五道防烧板红线 → [00-NUCLEO-C5A3ZG 硬件参考手册](./docs/00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)
2. 搭建 CubeMX2（C HAL2）+ `.NET 8+`（C#）双端环境并备齐物料 → [01-开发环境、外购/自制 BOM 与统一 FCT 协议基线](./docs/00-hardware-and-environment/01-toolchain-and-testbench-setup.md)
3. 插上 USB-C 数据线，5 分钟完成破冰实操 → [第 1 章：GPIO 基础输入输出、板载 LED 与按键](./docs/stage1-single-modules/ch01-gpio-led-button.md)
