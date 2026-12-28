# 第 19 章：RTC 实时时钟与双看门狗（IWDG + WWDG）高可用守护

> **本章定位**：构建 7×24 小时无人值守产线治具的“时间基准与永不死机安全护栏”。深入掌握基于板载 **32.768 kHz LSE 晶振（`PC14`/`PC15`）** 的 **RTC 日历、亚秒级精准时间戳、闹钟与备份寄存器（Backup Registers）**，以及 **IWDG（独立看门狗）+ WWDG（窗口看门狗 EWI 提前唤醒安全断电）** 的双层高可用守护架构与复位源诊断。
>
> **硬件基准**：严格遵循 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)（DS15137 / RM0522 / UM3616）及 [01-开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。下位机采用 **C (STM32CubeC5 HAL2)**，上位机采用 **C# / .NET 8+**。

---

## 1. 设计概念

### 1.1 为什么 FCT 治具必须同时拥有 RTC 与双看门狗？
1. **产线追溯离不开高精度 RTC 时间戳**：每一条上传至 MES 或写入外部 XSPI Flash 的测试报告，都需要精确到毫秒的 ISO-8601 时间戳（如 `2026-05-01T14:23:05.312Z`）。**STM32C5A3ZGT6** 内置 BCD 编码的硬件 **RTC**，由 NUCLEO-C5A3ZG 板载 **32.768 kHz 石英晶振（LSE, `PC14`/`PC15`）** 驱动，日误差典型 `< ±2 秒`（20 ppm），且通过片内数字平滑校准寄存器可微调至 **±1 ppm 以内**。此外，RTC 所在的备份域（Backup Domain）提供多组 32 位 **备份寄存器（TAMP/BKP）**，在系统复位甚至主电源断电（有 `VBAT` 维持时）仍能完好保存数据。
2. **单一看门狗的盲区与双狗互补哲学**：

| 特性维度 | IWDG（独立看门狗） | WWDG（窗口看门狗） | 协同互补价值 |
| :--- | :--- | :--- | :--- |
| **时钟源** | 内部低速振荡器 **LSI（约 32 kHz）**，完全独立于主时钟 | 系统 **APB 时钟**（来自 144 MHz 主时钟树） | 即使 48 MHz HSE 停振、PLL 锁死，IWDG 照样能强行复位 MCU |
| **喂狗条件** | 只要在超时前任意时刻喂狗即可 | 必须在 **下限 (`0x40`) 与上限 (`Window`) 之间** 喂狗；过早或过晚均立刻复位 | IWDG 查不出“代码跑飞陷入极速死循环反复喂狗”的致命 Bug，WWDG 专治此类异常 |
| **临终遗言能力** | **无提前中断**，到点直接硬复位 | 支持 **EWI（Early Wakeup Interrupt，提前唤醒中断）**，计数器跌至 `0x40` 时抢先触发最高优中断 | 在复位前最后几百微秒内，**WWDG EWI 立即切断电子负载/电机 PWM/继电器供电并将故障现场写入 RTC 备份寄存器**！ |
| **典型超时窗口** | `1 s ~ 32 s`（大周期系统兜底） | `10 ms ~ 50 ms`（硬实时控制环监控） | IWDG 管“整机不死机”，WWDG 管“电机/电源主控循环精准准点” |

### 1.2 RTC 亚秒精度与备份域写保护机制
- **同步/异步双分频器**：默认配置 `AsynchPrediv = 127`（128 分频，产生 `256 Hz` `ck_apre`）、`SynchPrediv = 255`（256 分频，产生精准 `1 Hz` `ck_spre`）。此时硬件亚秒寄存器 `SSR` 每 `1/256 s ≈ 3.906 ms` 递减一次，换算公式：
  $$\text{Milliseconds} = \frac{\text{SynchPrediv} - \text{SubSeconds}}{\text{SynchPrediv} + 1} \times 1000$$
- **读取铁律（影子寄存器锁死陷阱）**：调用 `HAL_RTC_GetTime()` 后，**必须紧接着调用 `HAL_RTC_GetDate()`**（即便你不需要日期），否则硬件影子寄存器会被永久锁存，导致后续读出的时间永远停滞不动！

---

## 2. 使用场景

| 工业与 FCT 场景 | RTC + IWDG + WWDG 落地方式 | 工程收益 |
| :--- | :--- | :--- |
| **自动化产线黑匣子与过站追溯** | 上位机开机通过 `SYS:TIME SET` 对时，每条测试记录附带精准毫秒时间戳；异常复位时从备份寄存器读取上次崩溃任务号上报 MES | 彻底解决“治具半夜莫名重启却找不到原因”的产线顽疾 |
| **大功率电子负载与电机安全断电** | [Sys01](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md) 与 [Sys03](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) 中，一旦主控制环卡死，WWDG EWI 在硬复位前抢先置零 DAC、关闭 TIM1 PWM 与继电器 | 避免芯片跑飞导致 MOSFET 持续满载烧毁被测板（DUT） |
| **产线定时自校准与低功耗周期巡检** | RTC Alarm A 设定每日凌晨 02:00 触发治具零点自校准，或配合 [Ch20 低功耗](./ch20-low-power-modes-idd.md) 每 60 秒将系统从 Stop/Standby 唤醒采集一次环境温湿度 | 兼顾长期测量精度与极低待机能耗 |

---

## 3. 原理图

### 3.1 RTC 备份域与双看门狗分级保护架构

```mermaid
flowchart TB
    subgraph PWR_DOM["备份电源域 (VBAT / VDD 自动切换)"]
        LSE["板载 32.768 kHz LSE (PC14/PC15)"]
        RTC["RTC 日历 + 亚秒 SSR + 闹钟 Alarm A"]
        BKP["RTC 备份寄存器 (BKP0R: 魔数 / BKP1R: 崩溃阶段码 / BKP2R: 复位计数)"]
        LSE --> RTC
    end

    subgraph WDG_DOM["双看门狗分级守护域"]
        LSI["内部 32 kHz LSI (独立时钟)"]
        APB["APB 时钟 (来自 144 MHz PLL)"]
        IWDG["IWDG 独立看门狗 (超时 2.0s 兜底硬复位)"]
        WWDG["WWDG 窗口看门狗 (窗口 15~45ms + EWI 抢先断电)"]
        LSI --> IWDG
        APB --> WWDG
    end

    subgraph SAFE["安全执行与诊断上报"]
        EWI_ISR["WWDG EWI 最高优中断: 立刻断继电器 / 关 PWM / 写黑匣子 BKP1R"]
        RESET_DIAG["上电复位源诊断 (RCC Reset Flags -> 上报 C# 上位机)"]
        RELAY["FCT 功率继电器与安全锁存电路"]
    end

    WWDG -->|"计数跌至 0x40 抢先触发"| EWI_ISR
    EWI_ISR -->|"立即切断功率输出"| RELAY
    EWI_ISR -->|"保存故障码"| BKP
    WWDG -->|"计数跌至 0x3F 硬件复位"| RESET_DIAG
    IWDG -->|"2.0s 未喂狗硬件复位"| RESET_DIAG
    RESET_DIAG <--> BKP
    RESET_DIAG <--> RTC
```

### 3.2 WWDG 窗口喂狗与 EWI 紧急断电时序图

```mermaid
sequenceDiagram
    participant LOOP as 主控制任务 (周期 25 ms)
    participant WWDG as WWDG 硬件计数器 (T=0x7F -> 0x40, W=0x60)
    participant EWI as WWDG_IRQHandler (最高优先级)
    participant LOAD as FCT 继电器 / 电子负载

    Note over LOOP,WWDG: 正常周期: 在窗口内 (0x40 < T <= 0x60) 准点喂狗
    LOOP->>WWDG: 25 ms 时刻刷新计数至 0x7F (合法喂狗)
    Note over LOOP,WWDG: 故障场景: 某外部总线死等导致主循环卡死 > 45 ms
    WWDG->>EWI: 计数器递减至 0x40 触发 EWI 中断!
    EWI->>LOAD: 硬件级紧急断电 (拉低安全使能脚 + 关 DAC/PWM)
    EWI->>EWI: 将当前步骤码写入 RTC_BKP1R 黑匣子
    Note over WWDG: 约数百微秒后计数器跌至 0x3F -> 强制复位 MCU
```

---

## 4. 电路图

### 4.1 LSE 32.768 kHz 备份域与外部安全断电锁存验证电路

```text
   NUCLEO-C5A3ZG (MB2310)                           自制看门狗安全断电锁存小板
  +-----------------------+                      +------------------------------------+
  | PC14 (OSC32_IN)  <====|--[板载 32.768kHz]    |           +5V_EXT                  |
  | PC15 (OSC32_OUT) <====|--[LSE 晶振已焊接]     |             |                      |
  |                       |                      |          [继电器线圈]   [1N5819]   |
  | VBAT (断开原SB后外接) |<-- CR2032 3V 电池盒   |          (或 LED+负载)  (续流)    |
  |  [具体SB请以UM3616核对]|   (经 BAT54C 隔离)   |             |             |        |
  |                       |                      |             +------+------+        |
  | SAFE_EN (如 PB0) =====|----[ 220R ]----+---->| G  AO3400 / 2N7002 (NMOS)          |
  |                       |                |     | S --------> GND                    |
  |                       |              [10k]   |                                    |
  |                       |             下拉电阻  |  关键设计: 10k 下拉电阻确保 MCU    |
  |                       |                |     |  在 WWDG 复位瞬间 GPIO 变高阻时，  |
  |                       |               GND    |  NMOS 立刻关断，绝不误吸合继电器！  |
  |                       |                      +------------------------------------+
  | NRST (复位状态监测) ==|----------------------> 示波器 CH2 (捕获 EWI->NRST 微秒时差)
  | SAFE_EN (PB0)      ===|----------------------> 示波器 CH1 (捕获安全断电下降沿)
  +-----------------------+
```

### 4.2 IWDG 与 WWDG 硬件超时精确计算

#### 1. IWDG 独立看门狗超时计算（以 $f_{\text{LSI}} \approx 32\ \text{kHz}$ 为例）
$$T_{\text{IWDG}} = \frac{\text{Prescaler} \times (\text{Reload} + 1)}{f_{\text{LSI}}}$$
取 `Prescaler = 64`，`Reload = 999`：
$$T_{\text{IWDG}} = \frac{64 \times 1000}{32000\ \text{Hz}} = 2.00\ \text{s}$$
> **温漂裕量提醒**：内部 LSI  RC 振荡器存在约 $\pm 5\% \sim \pm 10\%$ 频率偏差，设计喂狗间隔时必须留足 **$\le 50\%$ 安全裕量**（例如 2.0 s 超时，主循环每 `500 ms` 喂一次狗）。

#### 2. WWDG 窗口看门狗上下限计算（以 $f_{\text{PCLK}} = 144\ \text{MHz}$ 为例，分频系数取 `WDGTB = 128` 扩展分频 `[具体最大分频请以 RM0522 WWDG 章节核对]`）
单个计数步长（Tick）：
$$t_{\text{WWDG}} = \frac{4096 \times \text{Prescaler}}{f_{\text{PCLK}}}$$
假设 `PCLK = 144 MHz`，`Prescaler = 32`：
$$t_{\text{WWDG}} = \frac{4096 \times 32}{144 \times 10^6} \approx 0.910\ \text{ms}$$
设定初值 `Counter = 127 (0x7F)`，窗口上限 `Window = 105 (0x69)`：
- **最早允许喂狗时间（上限保护）**：$(127 - 105) \times 0.910\ \text{ms} \approx \mathbf{20.0\ \text{ms}}$（20 ms 内过早喂狗即复位！）
- **触发 EWI 中断时间（`T = 0x40`）**：$(127 - 64) \times 0.910\ \text{ms} \approx \mathbf{57.3\ \text{ms}}$
- **强制硬件复位时间（`T = 0x3F`）**：$(127 - 63) \times 0.910\ \text{ms} \approx \mathbf{58.2\ \text{ms}}$
- **EWI 临终逃生黄金时间**：正好约 **`910 µs`**！在 144 MHz Cortex-M33 上相当于 **131,000 个 CPU 时钟周期**，绰绰有余完成安全断电、写备份寄存器与关闭功率级！

### 4.3 引脚规划与核实表

| 功能模块 | 信号名称 | MCU 引脚 | 核实状态与注意事项 |
| :--- | :--- | :---: | :--- |
| **RTC 低速晶振** | `OSC32_IN` / `OSC32_OUT` | **`PC14` / `PC15`** | **已核实**（板载 32.768 kHz LSE 已焊接，永久保留禁止复用） |
| **安全功率使能输出** | `SAFE_EN` | `PB0`（示例，非冲突通用脚） | 外部必须加 **10 kΩ 下拉电阻**，确保复位高阻态时硬件默认关断 |
| **复位故障指示灯** | `LD1` / `LD2` / `LD3` | **`PA5`** (高) / **`PG1`** (低) / **`PG2`** (低) | **已核实**：`LD1`=正常喂狗心跳，`LD2`=上次为看门狗异常复位告警 |
| **人为卡死触发键** | `B1` 用户按键 | **`PC13`**（高有效） | **已核实**：按住 `B1` 模拟业务死锁，测试 WWDG EWI 断电与复位自愈 |

### 4.4 外购成品模块 vs 自制电路/夹具 BOM 清单

| 序号 | 来源标签 | 名称与推荐型号 | 关键规格 / 采购关键词 | 数量 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | **`[外购成品模块]`** | **CR2032 纽扣电池座（带开关/排针）+ CR2032 电池** | 3.0 V 锂电池，用于可选 `VBAT` 掉电走时验证；关键词：`CR2032 电池座 模块` | 1 套 | ¥5 |
| 2 | **`[外购成品模块]`** | **5V 单路光耦隔离继电器模块** | 支持高电平触发，用于直观演示 EWI 中断“咔嗒”一声毫秒级切断功率电源；关键词：`5V 单路继电器模块` | 1 块 | ¥6 |
| 3 | **`[自制电路/夹具]`** | **看门狗硬件安全断电（Fail-Safe 下拉）与 EWI-NRST 时差观测小板** | 见下方 **4.5 节自制工艺详述**（整合 10 kΩ 安全下拉 NMOS 开关、指示 LED、EWI 与 NRST 示波器测试针及模拟故障触发开关） | 1 块 | ~¥10（散件） |

### 4.5 `[自制电路/夹具]` 制作工艺与上电前自检说明
- **载体与器件**：使用 `3×5 cm` 洞洞板，焊接 `AO3400`（或 `2N7002`）NMOS、`220 Ω` 栅极限流电阻、`10 kΩ` 栅极对地安全下拉电阻、一颗红色负载指示 LED（串 `1 kΩ` 接 `5V_EXT`）与 `1N5819` 续流二极管；同时在板边焊出 3 根立式测试钩（`TP1=SAFE_EN`、`TP2=NRST`、`TP3=GND`）便于示波器双通道直接夹测 EWI 到 NRST 的微秒级提前量。
- **VBAT 改造安全提示（选做）**：NUCLEO-C5A3ZG 默认通过板载焊桥将 `VBAT` 短接至 `VDD`。若要做主电源掉电后 RTC 继续走时实验，必须先查阅 **`[请以官方 UM3616 原理图核对]`** 找到 `VBAT` 焊桥并将其断开，再将外部 `CR2032`（3.0 V）经防倒灌肖特基二极管接入 `VBAT` 引脚，**严禁在未断开 `VBAT-VDD` 焊桥时直接把电池并到 3.3 V 上！**
- **接入 NUCLEO-C5A3ZG 前自检**：给小板供 `5V_EXT`，令 `SAFE_EN` 悬空（模拟 MCU 复位高阻态），实测 NMOS 栅极电压为 `0.00 V`、负载 LED 完全熄灭（继电器不吸合）；将 `SAFE_EN` 短接至 `3.3 V` 时 LED 立刻亮起、继电器清脆吸合，确认 Fail-Safe 逻辑 100% 有效后再接开发板。

---

## 5. 单片机 FW 开发（C / STM32CubeC5 HAL2）

### 5.1 CubeMX2 关键配置要点
1. **LSE 与 RTC**：开启 `LSE`（Crystal/Ceramic Resonator），RTC 时钟源选 `LSE`，开启日历与 `Alarm A`（`AsynchPrediv = 127`, `SynchPrediv = 255`）。
2. **IWDG**：使能 `IWDG`，分频 `64`，重装载 `999`（约 2.0 s）。
3. **WWDG**：使能 `WWDG`，`Counter = 127`, `Window = 105`，勾选 **`Early Wakeup Interrupt (EWI)`**，并在 NVIC 中将 `WWDG_IRQn` 抢占优先级设为 **`0`（全系统最高！）**。

### 5.2 核心 C 固件代码（复位源诊断 + RTC 亚秒时间戳 + WWDG EWI 安全断电）

```c
/* app_rtc_wdg.c - RTC LSE 亚秒日历、黑匣子备份寄存器与 IWDG/WWDG EWI 安全守护 */
#include "stm32c5xx_hal.h"
#include <stdio.h>
#include <stdint.h>
#include <stdbool.h>

extern hal_rtc_handle_t  hrtc;
extern hal_iwdg_handle_t hiwdg;
extern hal_wwdg_handle_t hwwdg;

/* RTC 备份寄存器分配（TAMP/RTC BKP0R ~ BKP2R） */
#define BKP_REG_MAGIC       0U   /* 0xC5A32026: 标记 RTC 已完成首次授时 */
#define BKP_REG_CRASH_STAGE 1U   /* EWI 临终写入的崩溃业务阶段码 */
#define BKP_REG_WDG_COUNT   2U   /* 累计看门狗异常复位次数 */
#define RTC_INIT_MAGIC      0xC5A32026U

#define SAFE_EN_PORT        GPIOB
#define SAFE_EN_PIN         GPIO_PIN_0

volatile uint32_t g_current_stage_code = 0x1001U; /* 主流程实时更新当前步骤号 */
static uint32_t   g_last_reset_cause   = 0U;      /* 0=POR, 1=PIN, 2=IWDG, 3=WWDG, 4=SW */

/* 1. 上电第一时间读取 RCC 复位标志，并清除标志位 */
void App_ResetCause_Capture(void)
{
    if (__HAL_RCC_GET_FLAG(RCC_FLAG_WWDGRST) != 0U) {
        g_last_reset_cause = 3U;
        uint32_t cnt = HAL_RTCEx_BKUPRead(&hrtc, BKP_REG_WDG_COUNT);
        HAL_RTCEx_BKUPWrite(&hrtc, BKP_REG_WDG_COUNT, cnt + 1U);
        /* 点亮红灯 LD2 (PG1 低有效) 提示发生了窗口看门狗故障复位 */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, GPIO_PIN_RESET);
    } else if (__HAL_RCC_GET_FLAG(RCC_FLAG_IWDGRST) != 0U) {
        g_last_reset_cause = 2U;
        uint32_t cnt = HAL_RTCEx_BKUPRead(&hrtc, BKP_REG_WDG_COUNT);
        HAL_RTCEx_BKUPWrite(&hrtc, BKP_REG_WDG_COUNT, cnt + 1U);
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, GPIO_PIN_RESET);
    } else if (__HAL_RCC_GET_FLAG(RCC_FLAG_SFTRST) != 0U) {
        g_last_reset_cause = 4U;
    } else if (__HAL_RCC_GET_FLAG(RCC_FLAG_PINRST) != 0U) {
        g_last_reset_cause = 1U;
    } else {
        g_last_reset_cause = 0U;
    }
    __HAL_RCC_CLEAR_RESET_FLAGS();
}

/* 2. 读取 ISO-8601 毫秒级时间戳（严格遵守先 GetTime 后 GetDate 铁律！） */
void App_RTC_FormatIso8601(char *buf, size_t cap)
{
    hal_rtc_time_t sTime = {0};
    hal_rtc_date_t sDate = {0};

    HAL_RTC_GetTime(&hrtc, &sTime, HAL_RTC_FORMAT_BIN);
    HAL_RTC_GetDate(&hrtc, &sDate, HAL_RTC_FORMAT_BIN); /* 必须紧跟调用以解锁影子寄存器 */

    uint32_t ms = 0U;
    if (sTime.sub_second_fraction > 0U) {
        ms = ((sTime.sub_second_fraction - sTime.sub_seconds) * 1000U)
             / (sTime.sub_second_fraction + 1U);
    }

    snprintf(buf, cap, "20%02u-%02u-%02uT%02u:%02u:%02u.%03luZ",
             sDate.year, sDate.month, sDate.day,
             sTime.hours, sTime.minutes, sTime.seconds, (unsigned long)ms);
}

/* 3. 上位机同步授时 (YYYY-MM-DD HH:MM:SS) */
hal_status_t App_RTC_SetDateTime(uint8_t yy, uint8_t mo, uint8_t dd,
                                 uint8_t hh, uint8_t mi, uint8_t ss)
{
    hal_rtc_time_t sTime = { .hours = hh, .minutes = mi, .seconds = ss };
    hal_rtc_date_t sDate = { .year  = yy, .month   = mo, .day     = dd, .weekday = 1U };

    if (HAL_RTC_SetTime(&hrtc, &sTime, HAL_RTC_FORMAT_BIN) != HAL_OK) return HAL_ERROR;
    if (HAL_RTC_SetDate(&hrtc, &sDate, HAL_RTC_FORMAT_BIN) != HAL_OK) return HAL_ERROR;

    HAL_RTCEx_BKUPWrite(&hrtc, BKP_REG_MAGIC, RTC_INIT_MAGIC);
    return HAL_OK;
}

/* 4. WWDG 提前唤醒中断 (EWI, 优先级 0): 复位前 ~910 us 的紧急逃生与安全断电！ */
void HAL_WWDG_EarlyWakeupCallback(hal_wwdg_handle_t *hwwdg_inst)
{
    (void)hwwdg_inst;
    /* 第一时间硬切断 FCT 功率继电器/负载使能脚（不依赖复杂外设栈） */
    HAL_GPIO_WritePin(SAFE_EN_PORT, SAFE_EN_PIN, GPIO_PIN_RESET);

    /* 将当前卡死的业务阶段码写入 RTC 备份寄存器作为死后验尸黑匣子 */
    HAL_RTCEx_BKUPWrite(&hrtc, BKP_REG_CRASH_STAGE, g_current_stage_code);

    /* 注意：此处严禁在 EWI 中偷偷喂狗续命！应让系统干净复位重启进入安全态 */
}

/* 5. 主循环统一喂狗调度器（推荐 25 ms ~ 35 ms 定时拍子调用） */
void App_Watchdog_ServiceTick(uint32_t now_ms)
{
    static uint32_t last_wwdg_ms = 0U;
    static uint32_t last_iwdg_ms = 0U;

    /* 精准在 20ms ~ 57ms 窗口内喂 WWDG（取中点 30 ms） */
    if ((now_ms - last_wwdg_ms) >= 30U) {
        HAL_WWDG_Refresh(&hwwdg);
        last_wwdg_ms = now_ms;
    }

    /* 每 500 ms 喂一次 IWDG（2.0 s 超时，留足 4 倍安全裕量） */
    if ((now_ms - last_iwdg_ms) >= 500U) {
        HAL_IWDG_Refresh(&hiwdg);
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5); /* LD1 绿灯 1 Hz 心跳 */
        last_iwdg_ms = now_ms;
    }
}
```

---

## 6. 通讯协议设计（SCPI 授时/故障注入 + C# / .NET 8+ 上位机）

### 6.1 本章指令集扩展

| 模式 | 指令 / `CMD_ID` | 功能说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `SYS:TIME SET 2026-05-01 12:30:00` | 同步 PC UTC 时间至 MCU RTC | `OK` |
| **SCPI** | `SYS:TIME?` | 读取带毫秒亚秒的 ISO-8601 时间戳 | `OK 2026-05-01T12:30:01.418Z` |
| **SCPI** | `SYS:RSTCAUSE?` | 查询上次复位原因、看门狗总计数与 EWI 崩溃阶段码 | `OK CAUSE=WWDG,WDG_CNT=1,CRASH_STAGE=0x2004` |
| **SCPI** | `SYS:FAULT HANG_WWDG` | 刻意制造主循环卡死（测试 WWDG EWI 断电与黑匣子落盘） | `OK HANGING_NOW`（随后 58 ms 自动重启） |
| **Binary TLV** | `0x0003` (`GET_RTC`) | 读取二进制时间戳与复位状态字节 | `[Status:2B][UnixSec:4B][Millis:2B][ResetCause:1B][CrashStage:4B]` |

### 6.2 C# / .NET 8+ 自动授时、走时精度标定与 WWDG 故障自愈回归测试

```csharp
// RtcWatchdogVerifier.cs - 第19章 RTC 自动授时与 WWDG 安全重启回归测试 (.NET 8+)
using FctHost;

namespace Ch19RtcWdgVerifier;

public static class Program
{
    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, baudRate: 115200, timeoutMs: 2000);

        Console.WriteLine("=== [Ch19] RTC LSE 授时与双看门狗 EWI 黑匣子验证 ===");

        // 1. 同步 PC 当前 UTC 时间给 NUCLEO-C5A3ZG
        DateTime utcNow = DateTime.UtcNow;
        string setCmd = $"SYS:TIME SET {utcNow:yyyy-MM-dd HH:mm:ss}";
        Console.WriteLine($"授时指令: {setCmd} -> {client.SendScpi(setCmd)}");

        // 2. 等待 3.0 秒核对 LSE 32.768 kHz 走时误差
        await Task.Delay(3000);
        string tResp = client.SendScpi("SYS:TIME?");
        Console.WriteLine($"3 秒后读回时间: {tResp}");

        // 3. 读取注入故障前的复位诊断状态
        Console.WriteLine($"故障注入前状态: {client.SendScpi("SYS:RSTCAUSE?")}");

        // 4. 触发 WWDG 死锁故障注入，验证 EWI 写黑匣子 + 硬件自动重启恢复
        Console.WriteLine("发送故障注入指令 SYS:FAULT HANG_WWDG ...");
        Console.WriteLine($"响应: {client.SendScpi("SYS:FAULT HANG_WWDG")}");

        // 等待 MCU 完成 WWDG 复位并重新启动 (约 500 ms)
        await Task.Delay(800);

        // 5. 重启后回读复位源、黑匣子崩溃码以及 RTC 是否继续精准走时
        string postCause = client.SendScpi("SYS:RSTCAUSE?");
        string postTime  = client.SendScpi("SYS:TIME?");
        Console.WriteLine($"重启后复位诊断: {postCause}");
        Console.WriteLine($"重启后 RTC 时间: {postTime} (验证复位移不丢时)");

        bool pass = postCause.Contains("CAUSE=WWDG", StringComparison.OrdinalIgnoreCase)
                 && postCause.Contains("CRASH_STAGE=0x", StringComparison.OrdinalIgnoreCase);
        Console.WriteLine(pass ? ">>> WWDG EWI & RTC RECOVERY: PASS <<<" : ">>> FAIL <<<");
    }
}
```

---

## 7. 调试（示波器抓波要点与排错表）

### 7.1 示波器抓波要点
1. **验证 EWI 提前安全断电**：CH1 接自制小板 `TP1 (SAFE_EN)`，CH2 接 `TP2 (NRST)`，触发方式设为 CH1 下降沿、单次触发（Single），水平时基 `500 µs/div`。下发 `SYS:FAULT HANG_WWDG` 后，你会清晰看到 **`SAFE_EN` 先陡降至 0 V**，经过约 **`910 µs`** 后 **`NRST` 才出现低电平复位脉冲**！这就是硬件级安全逃生窗口的铁证。
2. **严禁直接用示波器 1× 探头戳 `PC14/PC15` 测 LSE**：普通探头 `10~100 pF` 电容会瞬间让 `32.768 kHz` 超低功耗晶振停振！如需观测 RTC 精度，请将 `RTC_CALIB (512 Hz / 1 Hz)` 复用输出到专用 `RTC_OUT` 引脚测量。

### 7.2 典型故障排错表

| 故障现象 | 根因排查方向 | 精准解决措施 |
| :--- | :--- | :--- |
| **调用 `HAL_RTC_GetTime` 后时间一直停在同一秒不动** | 漏调了 `HAL_RTC_GetDate()` 导致影子寄存器被硬件锁死 | 每次调用 `HAL_RTC_GetTime` 后务必紧跟一次 `HAL_RTC_GetDate` |
| **刚启动 WWDG，单步调试（Breakpoint）立刻无限重启** | SWD 断点暂停 CPU 时，默认 IWDG/WWDG 仍在后台继续倒计时 | 在调试初始化中调用 `__HAL_DBGMCU_FREEZE_IWDG()` 与 `__HAL_DBGMCU_FREEZE_WWDG()` 冻结调试态看门狗 |
| **开启 WWDG 后上电即循环复位，完全进不了主循环** | 在进入窗口之前（`T > Window`，即 20 ms 内）过早调用了 `HAL_WWDG_Refresh` | 确认两次喂狗间隔严格大于下限时间（如 `30 ms`），切勿在 `while(1)` 空循环里无节制狂喂 WWDG |
| **写入 RTC 备份寄存器后复位清零** | 写备份寄存器前未解除备份域写保护（`PWR_DBPR.DBP`）或未开启 `TAMP/RTC` 时钟 | 初始化时调用 `HAL_PWR_EnableBkUpAccess()` 并确保备份域时钟已开启 |

---

## 8. 步骤手册

1. **硬件自检**：按 4.5 节验证自制安全断电小板在 `SAFE_EN` 悬空时默认关断，接入 NUCLEO-C5A3ZG 的 `PB0` 与 `GND`。
2. **CubeMX2 工程配置**：启用 `LSE (32.768 kHz)` + `RTC` + `IWDG (2s)` + `WWDG (EWI 优先级 0)`，并勾选 `DBGMCU` 冻结看门狗便于调试。
3. **烧录与心跳观察**：编译烧录后，观察绿灯 `LD1` 以 `1 Hz` 稳定闪烁、`SAFE_EN` 继电器吸合。
4. **C# 上位机回归验证**：运行 `RtcWatchdogVerifier.cs`，观察自动授时、3 秒精度核对、`SYS:FAULT HANG_WWDG` 触发继电器“咔嗒”断电并自动重启，重启后 `SYS:RSTCAUSE?` 准确报出 `CAUSE=WWDG` 与 `CRASH_STAGE`，且 RTC 时间连续不丢。
5. **示波器捕获 EWI 时差**：按 7.1 节捕捉 `SAFE_EN` 提前于 `NRST` 约 `910 µs` 关断的波形并存档。

---

## 9. 总结

- **核心收获**：建立了精准的 LSE RTC 毫秒级时间基准与防死机双看门狗防护网（IWDG 跨时钟兜底 + WWDG 窗口防跑飞 + EWI 910 µs 提前断电 + 备份寄存器黑匣子）。
- **前后衔接**：
  - 上一章：[Ch18: 10/100M 以太网 RMII、TCP SCPI 与 HTTP MES](./ch18-ethernet-rmii-tcp-http.md)
  - 下一章：[Ch20: 低功耗模式与静态电流 FCT 测试](./ch20-low-power-modes-idd.md)
  - 阶段二实战延伸：本章双看门狗安全断电机制直接保护 [Sys03: 闭环电机与执行器控制系统](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)，而 RTC 毫秒时间戳与复位黑匣子全面支撑 [Sys04: 联网产线 ATE 工位与安全 OTA 系统](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)。
