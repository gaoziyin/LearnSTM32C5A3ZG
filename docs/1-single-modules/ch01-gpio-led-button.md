# 第 1 章：入门破冰 — GPIO 基础输入输出、板载 LED 极性、按键扫描与 FCT 治具安全 IO 驱动

> **学习定位**：本章是整个 **NUCLEO-C5A3ZG（STM32C5A3ZGT6）** 嵌入式系统与 PCB 功能测试（FCT）学习路径的**零门槛破冰第一课**。我们专注吃透最核心的 **GPIO（通用输入输出）** 单一模块：从硬件内部推挽/开漏/上下拉结构讲起，攻克 NUCLEO-C5A3ZG 板载三色灯正反相极性差异、非阻塞定时按键状态扫描，再到 PCB FCT 治具中防烧板输入保护与大电流继电器/蜂鸣器安全驱动，并配齐 **C (STM32CubeC5 HAL2)** 固件与 **C# / .NET 8+** 上位机自动化巡检程序。
>
> **前置阅读**：请先完成 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [01-开发环境、外购/自制 BOM 与统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 的双端环境自检。

---

## 1. 设计概念 (Design Concepts)

### 1.1 GPIO 是什么？—— 单片机与物理世界交互的“触手”

**GPIO（General-Purpose Input/Output，通用输入输出口）** 是微控制器最直接的数字引脚接口。根据官方 `DS15137`，**STM32C5A3ZGT6（LQFP144 封装）** 最多提供 **118 个快速 I/O**（分布于 `GPIOA` ~ `GPIOH` 等端口），每个引脚均可独立配置为 4 种基础工作模式：

1. **输入模式（Input）**：通过内部施密特触发器将外部模拟电压量化为逻辑 `0`（低电平，接近 0 V）或 `1`（高电平，接近 3.3 V），供 CPU 读取 `GPIOx->IDR` 寄存器。
   - **上拉（Pull-Up，典型 ~40 kΩ）**：外部开关悬空时默认拉高为 `1`，开关接地闭合时变为 `0`（工业最常用，抗干扰强）。
   - **下拉（Pull-Down，典型 ~40 kΩ）**：悬空时默认拉低为 `0`，外部接 3.3 V 时变为 `1`。
   - **浮空（No Pull）**：仅用于外部电路已有确定强驱动或外部上下拉的场合；**绝不可让输入引脚悬空浮空**，否则人体静电与 50 Hz 工频耦合会导致读数乱跳并增大芯片静态功耗。
2. **输出模式（Output）**：由软件写 `GPIOx->BSRR`（原子置位/复位寄存器，单指令无竞态）控制引脚电平：
   - **推挽输出（Push-Pull, PP）**：内部 P-MOS 与 N-MOS 交替导通，既能强劲拉高到 `3.3 V`，又能强劲拉低到 `0 V`，边沿陡峭，适用于 LED、MOSFET 栅极驱动、数字使能脚（`EN`）。
   - **开漏输出（Open-Drain, OD）**：仅 N-MOS 能主动拉低到 `0 V`，写 `1` 时呈高阻态（靠外部上拉电阻拉高）。适用于多路故障信号**线与（Wired-AND）**汇总、3.3 V MCU 控制 5 V 逻辑（配合 FT 5V 容忍脚与 5 V 上拉），也是第 10 章 I2C 总线的电气基础。
3. **复用功能模式（Alternate Function, AF）**：将引脚连接至片内串口、定时器、SPI、FDCAN、以太网等专用外设。
4. **模拟模式（Analog）**：彻底断开内部数字输入缓冲器，消除漏电流，专供 ADC/DAC/COMP 及第 20 章低功耗休眠未用引脚配置。

### 1.2 输出压摆率（Speed）与原子操作 `BSRR`

- **输出速度档位（Low / Medium / High / Very High）**：决定引脚高低翻转的边沿斜率（压摆率）。**新手常见误区**是把所有普通 LED/继电器 GPIO 全设成 `Very High`，这反而会产生严重的电磁辐射（EMI）和长排线振铃！**工程原则**：LED/继电器/静态控制脚一律选 **`Low`**，仅 SPI/XSPI/ETH 等高速总线才选 `High / Very High`。
- **为什么 HAL2 底层用 `BSRR` 而非读-改-写 `ODR`？** `BSRR` 高 16 位写 `1` 原子清零对应引脚，低 16 位写 `1` 原子置位对应引脚，单条写操作不受中断打断，彻底避免多任务/中断同时改写同一端口不同引脚时发生数据覆盖。

### 1.3 NUCLEO-C5A3ZG 板载 LED 与按键的“正反相陷阱”

根据官方 `UM3616`（见 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 第 5.1 节），板载 3 颗用户 LED 的驱动极性**并不一致**：
- **`LD1`（绿灯）= `PA5`**：**高电平点亮（Active High）**；且经焊桥 `SB8` 与 ARDUINO `D13` / `SPI1_SCK` 共用。
- **`LD2`（红灯）= `PG1`**：**低电平点亮（Active Low）**，输出 `0` 亮、`1` 灭！
- **`LD3`（蓝灯）= `PG2`**：**低电平点亮（Active Low）**，输出 `0` 亮、`1` 灭！
- **`B1`（蓝色 USER 按键）= `PC13`**：**高电平有效（Active High）**，板载自带下拉网络，按下时读到高电平 `1`。

> **零门槛工程好习惯**：从第 1 行代码起就编写薄 **BSP（板级支持包）抽象层**，业务层只调用 `BSP_LED_Set(BSP_LED_FAIL, true)`，把底层高低电平差异永久隐藏在 `bsp_gpio.c` 中。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发场景
1. **三色状态指示与组合按键交互**：充电桩、路由器、医疗监测仪通过绿/红/蓝灯不同闪烁节奏指示“待机 / 运行 / 故障”，配合周期性非阻塞按键状态机区分短按（切换界面）与长按 2 秒（恢复出厂或软关机）。
2. **多电源轨时序上电控制（Power Sequencing）**：工业主板按毫秒级顺序依次拉高 `EN_3V3` → `EN_1V8` → `EN_DDR`，并逐一轮询读取各 DC-DC 芯片的 `PGOOD`（开漏输出）确认供电健康后再释放主控复位 `RESET#`。

### 2.2 PCB 功能测试（FCT / ATE）业务场景
1. **三色报警灯塔与蜂鸣器分拣指示**：产线工位上，操作员无需反复抬头看 PC 屏幕，依据绿灯（`PASS`）、红灯+蜂鸣（`FAIL`）、蓝灯常亮（`TESTING`）即可实现高效盲操分拣。
2. **继电器/模拟开关通道切换与安全联锁**：通过 GPIO 经 NMOS 驱动外部光耦继电器，实现被测板（DUT）程控上电、断开/切入测试负载，以及读取治具压合微动开关与 DUT 状态脚（`PGOOD` / `FAULT#` / `BOOT_OK`），快速筛出虚焊、连锡与错料不良板。

---

## 3. 原理图 (Schematic)

### 3.1 GPIO 驱动与 FCT IO 状态检测系统框图

```mermaid
flowchart LR
    subgraph INPUTS["外部数字状态输入"]
        B1["板载按键 B1 (PC13 高有效)"]
        DUT_PG["被测板状态点 (DUT_PGOOD / FAULT)"]
        SW_DET["治具在位微动开关 (DUT_PRESENT)"]
    end

    subgraph PROTECT["自制防烧板保护前端"]
        IN_PROT["330Ω~1kΩ 限流 + BAT54S 钳位 + RC 滤波"]
    end

    subgraph MCU["STM32C5A3ZGT6 (Cortex-M33 @ 144 MHz)"]
        GPIO_IN["GPIO 输入寄存器 (IDR) + 10ms 非阻塞状态机扫描"]
        APP["FCT 逻辑控制与 BSP 极性抽象层"]
        GPIO_OUT["GPIO 推挽输出 (BSRR 原子置位/复位)"]
        VCP["LPUART1 VCP (SCPI / Binary 上位机接管)"]
    end

    subgraph OUTPUTS["板载指示与外部执行级"]
        LEDS["板载三色灯 LD1(PA5绿) / LD2(PG1红) / LD3(PG2蓝)"]
        MOS_DRV["NMOS 开关驱动 + 100kΩ 下拉 + 续流二极管"]
        ACT["5V 光耦继电器 / 有源蜂鸣器"]
    end

    B1 --> GPIO_IN
    DUT_PG --> IN_PROT
    SW_DET --> IN_PROT
    IN_PROT --> GPIO_IN
    GPIO_IN --> APP
    APP <--> VCP
    APP --> GPIO_OUT
    GPIO_OUT --> LEDS
    GPIO_OUT --> MOS_DRV
    MOS_DRV --> ACT
```

### 3.2 STM32 GPIO 内部推挽输出与输入保护拓扑（ASCII）

```text
                      VDD (3.3V)
                          |
                     [R_PU ~40k] (软件可选)
                          |
 外部引脚 o-----+---------+----+------> [施密特触发器] ---> GPIOx_IDR (软件读状态)
                |              |
            [ESD钳位]      [R_PD ~40k] (软件可选)
                |              |
               GND            GND
                |
 GPIOx_BSRR ---> [输出控制] ---> [P-MOS (仅推挽启用) / N-MOS (推挽与开漏均启用)] ---> 外部引脚
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 电路 A：FCT 防烧板数字输入检测电路（限流 + 肖特基钳位 + RC 滤波）

在 PCB FCT 场景中，探针接触未知好坏的被测板可能误碰 `5 V / 12 V` 或带入人体静电，必须经过以下保护电路接入 MCU：

```text
                       3.3V_MCU               3.3V_MCU
                          |                      |
                       [R1: 10k]              ---|<--- D1 (BAT54S 上管)
                          |                      |
 治具探针/微动开关 o------+---[R2: 1k]-----------+----------> MCU GPIO 输入 (如 PB0)
 (开关闭合对 GND 导通)                           |      |
                                              [C1: 100nF] ---|<--- D2 (BAT54S 下管)
                                                 |      |
                                                GND    GND
```

**参数计算**：
- **过压限流安全核算**：若探针意外触碰 `12 V` 电源轨，`BAT54S` 上管将 MCU 引脚电压钳位在 $3.3\text{ V} + 0.3\text{ V} = 3.6\text{ V}$（低于芯片绝对上限 $4.0\text{ V}$），流过 $R_2$ 的电流仅：
  $$I_{\text{clamp}} = \frac{12\text{ V} - 3.6\text{ V}}{1\ \text{k}\Omega} = 8.4\text{ mA}, \quad P_{R2} = I^2 R_2 \approx 70.6\ \text{mW} < 250\ \text{mW}$$
  MCU 引脚与限流电阻均处于绝对安全区！
- **抗高频毛刺 RC 时间常数**：$\tau = R_2 \cdot C_1 = 1\ \text{k}\Omega \times 100\ \text{nF} = 0.1\ \text{ms}$，滤除探针接触瞬间的纳秒~微秒级火花毛刺，再配合软件 `20 ms` 连续稳定判定实现零误触。

### 4.2 电路 B：FCT 继电器 / 有源蜂鸣器安全低边开关电路（NMOS + 下拉防误动 + 续流）

STM32 GPIO 单脚建议持续输出电流 $\le 4 \sim 8\text{ mA}$，**严禁直驱 5 V 继电器线圈（典型 50~70 mA）**，必须加装外置逻辑电平 NMOS 驱动级：

```text
                                      5V_EXT (独立外部 5V 电源, 勿取自板载 3.3V!)
                                        |
                                  +-----+-----+
                                  |           |
                             [继电器线圈]    === D3 (1N5819 / 1N4148 续流二极管, 阴极朝5V)
                                  |           |
                                  +-----+-----+
                                        |  D (漏极)
 MCU GPIO 输出 (如 PB1) o---[R3: 100Ω]--+--||  Q1 (2N7002 或 AO3400 逻辑电平 NMOS)
                           |            G  ||-> S (源极)
                       [R4: 100k]             |
                           |                  |
                          GND                GND (与 NUCLEO-C5A3ZG 共地)
```

**关键参数说明**：
- **$R_4 = 100\ \text{k}\Omega$ 栅极下拉电阻（防上电炸板必备！）**：MCU 复位瞬间 GPIO 默认高阻输入态，无下拉时 MOSFET 栅极悬空可能自发导通，导致治具一通电继电器就误吸合给未检查的 DUT 强行供电！
- **$D_3$ 续流二极管**：吸收继电器断开瞬间的感性反电动势（无续流管时尖峰超 40 V 会击穿 Q1 漏极），优先选快恢复肖特基管 `1N5819` 或 `SS14`。

### 4.3 NUCLEO-C5A3ZG 引脚连接表

| 信号名 | MCU 引脚 | GPIO 模式 | 有效电平 | 核实状态 / 说明 |
| :--- | :--- | :--- | :--- | :--- |
| **`LD1` (PASS 绿灯)** | `PA5` | 推挽输出 (Low Speed) | **高有效** | **已核实 (UM3616)**；经 `SB8` 与 `D13`/`SPI1_SCK` 共用 |
| **`LD2` (FAIL 红灯)** | `PG1` | 推挽输出 (Low Speed) | **低有效** | **已核实 (UM3616)**；初始化默认写 `SET` (熄灭) |
| **`LD3` (BUSY 蓝灯)** | `PG2` | 推挽输出 (Low Speed) | **低有效** | **已核实 (UM3616)**；初始化默认写 `SET` (熄灭) |
| **`B1` (USER 按键)** | `PC13` | 输入 (No Pull) | **高有效** | **已核实 (UM3616)**；板载已有外部下拉 |
| **`FCT_DUT_PRESENT`** | `PB0` | 输入 (Pull-Up) | 低有效 | 接电路 A 微动开关 `[Morpho/ARDUINO 针脚请以官方 UM3616 核对]` |
| **`FCT_RELAY_EN`** | `PB1` | 推挽输出，初始低 | 高有效 | 接电路 B 继电器驱动 `[Morpho/ARDUINO 针脚请以官方 UM3616 核对]` |
| **`FCT_DUT_PGOOD`** | `PB2` | 输入 (Pull-Up) | 高有效 | 接电路 A 读 DUT 电源就绪脚 `[Morpho/ARDUINO 针脚请以官方 UM3616 核对]` |

### 4.4 硬件物料来源表（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与型号 | 关键规格 / 采购关键词 / 工艺要点 | 参考价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **NUCLEO-C5A3ZG 开发板 + USB-C 线** | STM32C5A3ZGT6 (LQFP144)，带数据功能的 USB-C 线接 `CN1` | 已有 / ~¥220 |
| 2 | **`[外购成品模块]`** | **5 V 单路光耦隔离继电器模块（选配）** | 若暂不自焊继电器功率级，可先买现成支持 3.3 V 高电平触发的 5 V 继电器模块；关键词：`5V 1路光耦继电器模块 3.3V触发` | ¥6 |
| 3 | **`[外购成品模块]`** | **面包板 + 杜邦线 + 电阻电容三极管散件盒** | 含 `100 Ω / 1 kΩ / 10 kΩ / 100 kΩ` 1% 电阻、`100 nF` 电容、`BAT54S`、`2N7002/AO3400`、`1N5819`、微动开关 | ¥45 |
| 4 | **`[自制电路/夹具]`** | **4 路 FCT IO 防烧板保护与 NMOS 开关小板** | **自制工艺详述见下方**（5×7 cm 洞洞板或 2 层 PCB，复用至整个 Stage 1 Ch01–Ch08） | ~¥15（散件） |

> **`[自制电路/夹具]` 制作与上电前自检说明（FCT IO 保护与开关小板）**：
> 1. **制作方法**：取一块 `5×7 cm` 双面喷锡玻璃纤维洞洞板（2.54 mm 孔距），按第 4.1 节焊出 2~4 路“输入保护通道”（`1 kΩ` 串联 + `BAT54S` 钳位至 3.3V/GND + `100 nF` 瓷片电容）与第 4.2 节的 2 路“NMOS 低边开关通道”（`AO3400` + `100 Ω` + `100 kΩ` 下拉 + `1N5819` 续流）。对外侧使用 `KF301` 绿色接线端子接入被测开关/继电器，对 MCU 侧焊标准 2.54 mm 单排针便于杜邦线直插。
> 2. **接地与防错工艺**：板载 `5V_EXT` 仅供给继电器线圈端，与 `3.3V_MCU` 物理分区隔离、**仅在公共 `GND` 排针处汇接**，焊盘背面用丝印或记号笔清晰标出 `3V3`、`5V_EXT`、`GND` 防插反。
> 3. **接入 NUCLEO-C5A3ZG 前自检**：**切勿直接插开发板！** ① 用万用表蜂鸣档确认 `3V3`、`5V_EXT`、`GND` 三者两两无短路；② 给保护板供 `3.3 V`，用可调电源向输入端施加 `5.0 V`（限流 10 mA），万用表测 MCU 侧电压应被稳稳钳位在 `≤ 3.60 V`；③ 给开关板供 `5V_EXT`，控制脚悬空时继电器必须保持断开（验证 `100 kΩ` 下拉有效），控制脚轻触 `3.3 V` 时继电器清脆吸合。全部通过后再连开发板！

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2 配置清单（STM32CubeC5 HAL2）

| 配置模块 | 参数项 | 推荐设置 | 说明 |
| :--- | :--- | :--- | :--- |
| **SYS / Debug** | Debug Interface | `Serial Wire (SWD)` | 永久保留 `PA13/PA14` |
| **RCC / Clock** | HSE → PLL → SYSCLK | 48 MHz HSE → **144 MHz** | SysTick 默认 1 ms 时基 |
| **GPIO 输出** | `PA5`, `PG1`, `PG2`, `PB1` | `Output Push-Pull`, `No Pull`, `Speed = Low` | `PA5/PB1` 初始 `Low`；**`PG1/PG2` 初始 `High`（灭灯）** |
| **GPIO 输入** | `PC13` (`B1`) | `Input`, `No Pull` | 板载外部下拉，按下为高 |
| **GPIO 输入** | `PB0`, `PB2` | `Input`, `Pull-Up` | 分别检测在位开关与 `PGOOD` |

### 5.2 分层固件架构
- **HAL2 驱动层**：`stm32c5xx_hal.h`（CubeMX2 自动生成时钟与端口初始化）。
- **BSP 板级抽象层 (`bsp_gpio.h` / `bsp_gpio.c`)**：统一三色灯正反相接口、继电器防呆开关、以及基于 `HAL_GetTick()` 的 **10 ms 周期非阻塞按键消抖扫描器**（0 阻塞、`HAL_Delay` 零使用）。
- **App 业务层 (`app_gpio_fct.c`)**：演示“待机慢闪 → 按键启动 → 检查 DUT 在位 → 继电器上电 → 检测 `PGOOD` 判 `PASS/FAIL`”的完整 FCT 状态机。

### 5.3 核心 C 代码实现（STM32CubeC5 HAL2 风格）

```c
/* bsp_gpio.h - NUCLEO-C5A3ZG 板载 LED/按键与 FCT IO 抽象层 */
#ifndef BSP_GPIO_H
#define BSP_GPIO_H

#include <stdbool.h>
#include <stdint.h>
#include "stm32c5xx_hal.h"

typedef enum {
    BSP_LED_PASS = 0,   /* LD1: PA5, Active High */
    BSP_LED_FAIL = 1,   /* LD2: PG1, Active Low  */
    BSP_LED_BUSY = 2    /* LD3: PG2, Active Low  */
} bsp_led_t;

typedef enum {
    BTN_EVT_NONE = 0,
    BTN_EVT_SHORT_PRESS,
    BTN_EVT_LONG_PRESS
} btn_event_t;

void        BSP_GPIO_InitSafeState(void);
void        BSP_LED_Set(bsp_led_t led, bool on);
void        BSP_LED_Toggle(bsp_led_t led);
void        BSP_FCT_RelaySet(bool enable);
bool        BSP_FCT_IsDutPresent(void);
bool        BSP_FCT_IsDutPgood(void);
btn_event_t BSP_Btn_ScanTick10ms(uint32_t now_ms);

#endif /* BSP_GPIO_H */
```

```c
/* bsp_gpio.c - 零阻塞 GPIO BSP 实现 (STM32CubeC5 HAL2) */
#include "bsp_gpio.h"

#define BSP_LED1_PORT       GPIOA
#define BSP_LED1_PIN        GPIO_PIN_5
#define BSP_LED2_PORT       GPIOG
#define BSP_LED2_PIN        GPIO_PIN_1
#define BSP_LED3_PORT       GPIOG
#define BSP_LED3_PIN        GPIO_PIN_2
#define BSP_BTN1_PORT       GPIOC
#define BSP_BTN1_PIN        GPIO_PIN_13

#define FCT_PRESENT_PORT    GPIOB
#define FCT_PRESENT_PIN     GPIO_PIN_0
#define FCT_RELAY_PORT      GPIOB
#define FCT_RELAY_PIN       GPIO_PIN_1
#define FCT_PGOOD_PORT      GPIOB
#define FCT_PGOOD_PIN       GPIO_PIN_2

#define SCAN_PERIOD_MS      10U
#define DEBOUNCE_TICKS      2U     /* 2 * 10ms = 20ms 稳定消抖 */
#define LONG_PRESS_TICKS    150U   /* 150 * 10ms = 1.5s 长按 */

void BSP_GPIO_InitSafeState(void)
{
    /* 上电强制进入安全默认态：三灯全灭、继电器绝对断开 */
    BSP_LED_Set(BSP_LED_PASS, false);
    BSP_LED_Set(BSP_LED_FAIL, false);
    BSP_LED_Set(BSP_LED_BUSY, false);
    BSP_FCT_RelaySet(false);
}

void BSP_LED_Set(bsp_led_t led, bool on)
{
    switch (led) {
        case BSP_LED_PASS: /* LD1 (PA5) 高电平点亮 */
            HAL_GPIO_WritePin(BSP_LED1_PORT, BSP_LED1_PIN,
                              on ? HAL_GPIO_PIN_SET : HAL_GPIO_PIN_RESET);
            break;
        case BSP_LED_FAIL: /* LD2 (PG1) 低电平点亮 */
            HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN,
                              on ? HAL_GPIO_PIN_RESET : HAL_GPIO_PIN_SET);
            break;
        case BSP_LED_BUSY: /* LD3 (PG2) 低电平点亮 */
            HAL_GPIO_WritePin(BSP_LED3_PORT, BSP_LED3_PIN,
                              on ? HAL_GPIO_PIN_RESET : HAL_GPIO_PIN_SET);
            break;
        default:
            break;
    }
}

void BSP_LED_Toggle(bsp_led_t led)
{
    switch (led) {
        case BSP_LED_PASS: HAL_GPIO_TogglePin(BSP_LED1_PORT, BSP_LED1_PIN); break;
        case BSP_LED_FAIL: HAL_GPIO_TogglePin(BSP_LED2_PORT, BSP_LED2_PIN); break;
        case BSP_LED_BUSY: HAL_GPIO_TogglePin(BSP_LED3_PORT, BSP_LED3_PIN); break;
        default: break;
    }
}

void BSP_FCT_RelaySet(bool enable)
{
    HAL_GPIO_WritePin(FCT_RELAY_PORT, FCT_RELAY_PIN,
                      enable ? HAL_GPIO_PIN_SET : HAL_GPIO_PIN_RESET);
}

bool BSP_FCT_IsDutPresent(void)
{
    return (HAL_GPIO_ReadPin(FCT_PRESENT_PORT, FCT_PRESENT_PIN) == HAL_GPIO_PIN_RESET);
}

bool BSP_FCT_IsDutPgood(void)
{
    return (HAL_GPIO_ReadPin(FCT_PGOOD_PORT, FCT_PGOOD_PIN) == HAL_GPIO_PIN_SET);
}

/* 10ms 定时轮询消抖状态机（完全非阻塞，主循环随意高频调用） */
btn_event_t BSP_Btn_ScanTick10ms(uint32_t now_ms)
{
    static uint32_t s_last_scan_ms = 0U;
    static uint16_t s_press_ticks  = 0U;
    static bool     s_long_sent    = false;

    if ((now_ms - s_last_scan_ms) < SCAN_PERIOD_MS) {
        return BTN_EVT_NONE;
    }
    s_last_scan_ms = now_ms;

    bool pressed = (HAL_GPIO_ReadPin(BSP_BTN1_PORT, BSP_BTN1_PIN) == HAL_GPIO_PIN_SET);
    if (pressed) {
        if (s_press_ticks < 0xFFFFU) {
            s_press_ticks++;
        }
        if (!s_long_sent && s_press_ticks >= LONG_PRESS_TICKS) {
            s_long_sent = true;
            return BTN_EVT_LONG_PRESS;
        }
    } else {
        btn_event_t evt = BTN_EVT_NONE;
        if (!s_long_sent && s_press_ticks >= DEBOUNCE_TICKS) {
            evt = BTN_EVT_SHORT_PRESS;
        }
        s_press_ticks = 0U;
        s_long_sent   = false;
        return evt;
    }
    return BTN_EVT_NONE;
}
```

```c
/* app_gpio_fct.c - 主循环非阻塞 FCT IO 上电自检状态机 */
#include "bsp_gpio.h"

typedef enum {
    ST_IDLE = 0,
    ST_PWR_WAIT,
    ST_PASS,
    ST_FAIL
} fct_gpio_state_t;

static fct_gpio_state_t s_st = ST_IDLE;
static uint32_t s_enter_ms = 0U;
static uint32_t s_blink_ms = 0U;

void App_GpioFct_Poll(void)
{
    uint32_t now = HAL_GetTick();
    btn_event_t btn = BSP_Btn_ScanTick10ms(now);

    if (btn == BTN_EVT_LONG_PRESS) {
        BSP_GPIO_InitSafeState();
        s_st = ST_IDLE;
        return;
    }

    switch (s_st) {
        case ST_IDLE:
            if ((now - s_blink_ms) >= 500U) {
                s_blink_ms = now;
                BSP_LED_Toggle(BSP_LED_BUSY); /* 蓝灯 1 Hz 心跳 */
            }
            if (btn == BTN_EVT_SHORT_PRESS) {
                if (BSP_FCT_IsDutPresent()) {
                    BSP_LED_Set(BSP_LED_PASS, false);
                    BSP_LED_Set(BSP_LED_FAIL, false);
                    BSP_LED_Set(BSP_LED_BUSY, true);
                    BSP_FCT_RelaySet(true);
                    s_enter_ms = now;
                    s_st = ST_PWR_WAIT;
                } else {
                    BSP_LED_Set(BSP_LED_FAIL, true); /* 未放板防呆报警 */
                    s_st = ST_FAIL;
                }
            }
            break;

        case ST_PWR_WAIT:
            if ((now - s_enter_ms) >= 150U) {
                BSP_LED_Set(BSP_LED_BUSY, false);
                if (BSP_FCT_IsDutPgood()) {
                    BSP_LED_Set(BSP_LED_PASS, true);
                    s_st = ST_PASS;
                } else {
                    BSP_FCT_RelaySet(false); /* 超时未就绪立即断电 */
                    BSP_LED_Set(BSP_LED_FAIL, true);
                    s_st = ST_FAIL;
                }
            }
            break;

        case ST_PASS:
            if (!BSP_FCT_IsDutPresent()) {
                BSP_GPIO_InitSafeState(); /* 抬起治具自动安全断电 */
                s_st = ST_IDLE;
            }
            break;

        case ST_FAIL:
            if (btn == BTN_EVT_SHORT_PRESS) {
                BSP_LED_Set(BSP_LED_FAIL, false);
                s_st = ST_IDLE;
            }
            break;
    }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

按照 [01-统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 第 4 节，本章规划好 `GPIO` 域的 SCPI 文本与 Binary 帧规范（待第 3 章打通 VCP 串口引擎后即刻生效）：

### 6.1 SCPI 文本指令与 Binary 帧定义

| 模式 | 指令 / `CMD_ID` | 格式 / 负载说明 | 正常响应示例 | 异常响应 |
| :--- | :--- | :--- | :--- | :--- |
| **SCPI** | `GPIO:SET <PIN> <0\|1>` | 控制 `LD1/LD2/LD3/RELAY` 或 `PA5/PG1/PG2/PB1` | `OK` | `ERR 0x0004 ERR_INVALID_ARG` |
| **SCPI** | `GPIO:GET? <PIN>` | 查询 `PC13/PB0/PB2` 当前数字电平 | `OK 1` | `ERR 0x0004 ERR_INVALID_ARG` |
| **SCPI** | `GPIO:MASK <HEX16>` | 批量设置 16 位继电器/IO 掩码（供 Sys02 复用） | `OK MASK=0x0003` | `ERR 0x0002 ERR_FMT` |
| **Binary** | `0x0101` (`WRITE_PIN`) | `[port_id: u8 (0=A..6=G)] [pin: u8] [state: u8]` | `[status=0x0000]` | `[status=0x0004]` |
| **Binary** | `0x0102` (`READ_PIN`) | `[port_id: u8] [pin: u8]` | `[status=0x0000] [level: u8]` | `[status=0x0004]` |

### 6.2 C# / .NET 8+ 上位机自动化巡检程序（`Ch01GpioTest.cs`）

复用第 0 阶段基线的 `FctHost.FctClient`（`dotnet run` 即可执行）：

```csharp
// Ch01GpioTest.cs - C# / .NET 8+ FCT GPIO 三色灯与状态引脚自动化巡检
using FctHost;

namespace FctTests;

public static class Ch01GpioTest
{
    public static async Task RunAsync(string comPort = "COM3")
    {
        using var cli = new FctClient(comPort, 115200);

        string idn = await cli.SendScpiAsync("SYS:IDN?");
        if (!idn.StartsWith("OK ST,NUCLEO-C5A3ZG", StringComparison.Ordinal))
            throw new InvalidOperationException($"设备身份不匹配: {idn}");
        Console.WriteLine($"[INFO] 已连接治具: {idn}");

        // 1. SCPI 依次点亮 LD1(绿) -> LD2(红) -> LD3(蓝) 校验极性封装
        foreach (string led in new[] { "LD1", "LD2", "LD3" })
        {
            AssertOk(await cli.SendScpiAsync($"GPIO:SET {led} 1"), $"点亮 {led}");
            await Task.Delay(250);
            AssertOk(await cli.SendScpiAsync($"GPIO:SET {led} 0"), $"熄灭 {led}");
        }

        // 2. Binary 帧 (CMD_ID = 0x0102) 读取 PC13 (PortC=2, Pin=13) 按键状态
        var resp = await cli.SendBinaryAsync(0x0102, new byte[] { 2, 13 });
        if (resp.StatusCode != 0x0000 || resp.Body.Length < 1)
            throw new InvalidOperationException($"读取 PC13 失败: 0x{resp.StatusCode:X4}");
        Console.WriteLine($"[PASS] PC13 当前电平 = {resp.Body[0]}");

        // 3. 查询 DUT 在位与 PGOOD 电平
        string present = await cli.SendScpiAsync("GPIO:GET? PB0");
        string pgood = await cli.SendScpiAsync("GPIO:GET? PB2");
        Console.WriteLine($"[FCT-IO] DUT_PRESENT={present}, DUT_PGOOD={pgood}");
    }

    private static void AssertOk(string resp, string step)
    {
        if (resp != "OK")
            throw new InvalidOperationException($"步骤 [{step}] 失败，响应: {resp}");
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 SWD Live Expressions 与外设寄存器直查
- 在 STM32CubeIDE Debug 模式打开 **`Live Expressions`**，监视全局变量 `s_st`（状态机枚举），无需打断点暂停 CPU 即可实时观察状态流转。
- 打开 **`SFRs`（特殊功能寄存器）视图**，展开 `GPIOG -> ODR` 与 `GPIOC -> IDR`：按住 `B1` 时若 `GPIOC->IDR` 第 13 位从 `0` 变 `1`，证明硬件与时钟 100% 正常；若不变，优先排查时钟使能。

### 7.2 示波器观测要点
- **继电器反电动势抓波**：探头夹在 NMOS 漏极（D 极），在继电器由吸合转为断开瞬间设上升沿 `6 V` 单次触发。装有 `1N5819` 续流管时，电压平稳钳位在约 `5.5 V`；若缺失续流管将瞬间飙升至 `> 40 V`！

### 7.3 常见坑与故障排查表

| 故障现象 | 可能根因 | 排查与修复方案 |
| :--- | :--- | :--- |
| **`LD2(PG1)` / `LD3(PG2)` 亮灭完全反了** | 忽略 `UM3616` 中 `LD2/LD3` 为**低电平点亮** | 统一经 `BSP_LED_Set()` 操作，CubeMX2 中 `PG1/PG2` 初始电平设为 `High` |
| **操作 `GPIOG` 端口无电平变化** | 未开启 `GPIOG` 时钟，或未使能对应 I/O 电源域（如 `VDDIO2`） | 确认 CubeMX2 正确配置了 `GPIOG` 时钟与电源域使能 |
| **刚插电瞬间外接继电器“咔哒”误吸合** | NMOS 栅极漏焊 `100 kΩ` 下拉电阻，复位高阻态引起栅极感应导通 | 按电路 B 补焊 `R4 = 100 kΩ` 栅极下拉电阻 |
| **按键按一下触发两三次** | 直接读电平无消抖，或机械抖动超 15 ms | 使用本章 `BSP_Btn_ScanTick10ms()` 的 20 ms 连续稳定计数法 |
| **开启 `SPI1` 后绿灯 `LD1` 疯狂乱闪** | `PA5` 经 `SB8` 与 `SPI1_SCK` 共用 | 硬件复用属正常；第 12 章与系统 2 统一将 SPI 迁至 `SPI2` 彻底避让 |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

### 步骤 1：分级接线
- **Level 1（零外接件破冰）**：仅将 USB-C 数据线插入 `CN1`，确认 `JP5` 跳线帽插紧。
- **Level 2（外接自制保护小板）**：先完成第 4.4 节“接入前自检”，再将保护小板接 `PB0`（微动开关）、`PB1`（继电器驱动）、`PB2`（杜邦线接 3.3V/GND 模拟 `PGOOD`）与共地 `GND`。

### 步骤 2：CubeMX2 建工程与代码集成
1. 打开 STM32CubeMX2 → `Board Selector` 选 **`NUCLEO-C5A3ZG`** → 选默认板载引脚初始化。
2. 核对 `PA5/PG1/PG2/PC13`，手动将 `PB0/PB2` 设为 `GPIO_Input (Pull-Up)`、`PB1` 设为 `GPIO_Output (Low)`，确认主频 `144 MHz`，生成 HAL2 工程。
3. 将 `bsp_gpio.h`、`bsp_gpio.c`、`app_gpio_fct.c` 加入工程；在 `main.c` 初始化调用 `BSP_GPIO_InitSafeState();`，在 `while (1)` 调用 `App_GpioFct_Poll();`（Level 1 暂未接小板时，可临时让 `BSP_FCT_IsDutPresent()` 与 `BSP_FCT_IsDutPgood()` 返回 `true` 体验三色灯逻辑）。
4. 编译（0 错 0 警告）并烧录运行。

### 步骤 3：Pass / Fail 验收用例表

| 用例编号 | 操作动作 | 预期现象（PASS 标准） |
| :--- | :--- | :--- |
| **TC1-01** | 上电复位静置 | `LD3` 蓝灯 1 Hz 均匀闪烁，`LD1/LD2` 全灭，继电器断开 |
| **TC1-02** | `PB0` 断开（无 DUT），短按 `B1` | 继电器拒绝吸合，`LD2` 红灯点亮防呆报警 |
| **TC1-03** | `PB0` 闭合且 `PB2=3.3 V`，短按 `B1` | `LD3` 常亮 150 ms → 继电器吸合 → `LD1` 绿灯点亮 |
| **TC1-04** | `PB0` 闭合且 `PB2=0 V`，短按 `B1` | 150 ms 后继电器自动断开，`LD2` 红灯锁存 |
| **TC1-05** | 任意状态长按 `B1` 超 1.5 秒 | 继电器立即切断，恢复 `IDLE` 闪烁态 |

---

## 9. 总结 (Summary)

### 核心收获
- 掌握了 STM32C5A3ZGT6 GPIO 推挽/开漏/上下拉电气本质与 `BSRR` 原子操作，彻底理解 NUCLEO-C5A3ZG 板载三色灯的正反相差异。
- 建立了 **薄 BSP 层 + 10 ms 非阻塞状态机** 编码规范，学会了自制 FCT 防烧板保护与 NMOS 继电器驱动电路。

### 自检清单
- [ ] 我能清晰解释为什么继电器驱动 MOSFET 必须焊 `100 kΩ` 下拉电阻与续流二极管。
- [ ] 我已跑通 `TC1-01 ~ TC1-05`，工程零 `HAL_Delay()` 阻塞。
- [ ] 我记住了 `PA5` 与 `SPI1_SCK` 共用 `SB8`，后续项目会主动规避。

### 通往下一章与阶段二实战
用 10 ms 轮询读取按键已经很稳，但如果外部出现**几十微秒的急停脉冲**或 CPU 正在休眠，轮询就会漏检！接下来请进入 **[第 2 章：EXTI 外部中断、NVIC 优先级与硬件急停状态机](./ch02-exti-interrupts.md)**。本章的 IO 驱动与继电器安全设计也将直接用于 **[系统 2：全自动多总线 PCB FCT 测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)**。
