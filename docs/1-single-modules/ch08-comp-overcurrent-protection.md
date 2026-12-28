# 第 8 章：COMP1 片内模拟比较器与硬件微秒级过流/过压保护

> **前置依赖**：请先确认已学习 [第 5 章：高级 PWM 与 BKIN 刹车](./ch05-timers-pwm-ic-encoder.md)、[第 6 章：ADC 与 AWD](./ch06-adc-lpdma-awd.md) 以及 [第 7 章：12-bit DAC 精密基准](./ch07-dac-waveform-excitation.md)。
>
> **硬件架构红线声明（DS15137 核实）**：STM32C5A3ZGT6 片内集成 **1 × 超低功耗模拟比较器（`COMP1`）** 与 **1 × 12-bit DAC**（**无片内 OPAMP**）。因为片内只有 **1 个** 比较器，工程规划中必须把 **`COMP1`** 留给响应速度要求最苛刻的**第 1 路微秒级过流保护（OCP）**；若系统同时需要**第 2 路保护**（如过压 OVP 或第二相过流），本章明确给出两种工业标准扩展方案：① 复用片内 **`ADC` 模拟看门狗 `AWD1/2`**（响应数微秒，见 Ch06）；② 外置高速低价比较器（如 **`LM393`** 或 **`TLV3501`**）经逻辑“线与”接入 `TIM1_BKIN` 或 `EXTI`。

---

## 1. 设计概念

在电机驱动、开关电源与 PCB FCT 程控上电治具中，当被测板（DUT）发生焊锡桥接短路时，短路电流会在 **10 µs ~ 100 µs** 内飙升至数十安培，直接击穿功率 MOSFET 或烧断 PCB 铜箔。依赖软件轮询或普通 ADC DMA 中断（毫秒级）根本来不及救场。**片内模拟比较器 `COMP1` 直连高级定时器刹车输入 `TIM1_BKIN`** 构成了**纯硬件、零 CPU 介入、亚微秒级关断**的终极安全防线：

1. **COMP1 内部架构与三大核心配置**
   - **同相输入端 `INP`**：接来自外置检流运放（`INA180`/`INA240`，见 Ch06）放大后的实时电流电压信号 $V_{\text{isense}}$。
   - **反相输入端 `INM`（门限参考源）**：STM32C5 的 `COMP1` 支持内部灵活选择多种参考电压，无需外部跳线：
     - **方案 A（动态程控门限，最推荐）**：直连片内 **`DAC1_OUT1`**，上位机可随时在 `0 ~ 3.3 V` 间按 0.8 mV 步进修改过流门槛（适配不同功率 DUT）；
     - **方案 B（免 DAC 固定分压门限）**：直连内部 `VREFINT`（约 1.2 V）或其 `1/4`、`1/2`、`3/4` 硬件分压，适合 DAC 已被其他波形占用时使用。
   - **硬件迟滞（Hysteresis）防抖动**：检流信号上常叠加 PWM 开关噪声，若比较器无迟滞，信号在阈值附近会高频来回翻转（Chattering）。启用 `COMP1` 片内可编程迟滞（如中档/高档，典型 15~50 mV，具体档位以 DS15137 为准）可彻底杜绝临界误触发。
   - **硬件消隐窗（Blanking Source）**：在电机或开关电源 PWM 开通瞬间，寄生电容会产生数百纳秒尖峰电流（Leading-Edge Spike）。`COMP1` 支持将 `TIM1_OCx` 设为硬件消隐源，自动屏蔽开通前几百纳秒尖峰，只对真实持续过流动作。
2. **COMP1 → TIM1_BKIN 硬连线急停（即使 CPU 跑飞也能保命）**
   - 在芯片内部路由矩阵中，可将 `COMP1_OUT` 直接选作 `TIM1`（或 `TIM8`）的内部刹车输入 `BKIN` 源（同时可在外部 `BKIN` 引脚并联急停按钮）。
   - 一旦 $V_{\text{isense}} > V_{\text{ref}}$，`COMP1` 在 **$< 1\ \mu\text{s}$** 内直接拉高内部刹车信号，硬件锁死 `TIM1` 全部主输出 `MOE = 0`，将 PWM 通道强制置为预设安全空闲电平（如全部关断低电平），并触发 `TIM1 Break` 中断通知 CPU 上报 `ERR_HW_OCP (0x0101)`。**即便此时 CPU 正在死循环或被高优先级中断阻塞，硬件依然会瞬间切断功率级！**
3. **第 2 路保护扩展架构（应对单 `COMP1` 限制）**
   - **方案一（零额外硬件成本）：`ADC AWD1` 做第 2 路过压（OVP）/ 过温保护**。对于大电容母线过压（变化率受电容限制，时间常数通常 $> 50\ \mu\text{s}$），Ch06 的 `ADC1 AWD1`（20~500 kHz 连续扫描）足以在几十微秒内可靠拦截。
   - **方案二（纳秒级硬并联）：外置高速比较器 `LM393`（双路开漏）或 `TLV3501`（4.5 ns 轨到轨）**。因为 `LM393` 输出为开漏（Open-Drain），可将过压比较器输出与物理急停开关直接“线与”后接入外部 `TIM1_BKIN` 引脚（低电平有效），实现多路纯硬件硬关断。

---

## 2. 使用场景

| 典型应用场景 | 核心技术组合 | 工程价值 |
| :--- | :--- | :--- |
| **FCT 治具高边程控电源短路急停（Sys01）** | 外置 `INA240` → `COMP1_INP` + `DAC1` → `COMP1_INM` → `TIM1_BKIN` 关断高边 MOSFET | DUT 发生焊接短路时 `< 2 µs` 内切断供电，防止烧毁昂贵被测板与治具探针 |
| **无刷/直流电机相电流硬件限流/堵转保护（Sys03）** | 检流运放 → `COMP1`（开 PWM 消隐窗）→ `TIM1_BKIN` 强制 `MOE=0` | 电机堵转或驱动桥直通前微秒级锁死 6 路互补 PWM，保护三相半桥 MOSFET 不炸管 |
| **双保险“过流 + 过压”复合保护系统** | 第 1 路 `COMP1`（过流 `< 1 µs`）+ 第 2 路 `ADC AWD1` 或外置 `LM393`（过压） | 在 STM32C5A3 仅 1 个片内比较器的前提下，低成本达成工业双维度硬件安全等级 |

---

## 3. 原理图

```mermaid
flowchart LR
    subgraph SENS["外部电流与电压传感层"]
        SHUNT["检流电阻 50mR -> INA180/INA240 (1.0 V/A)"]
        OVP_EXT["第2路扩展: 外置 LM393 过压比较器 / 急停开关"]
    end

    subgraph MCU["STM32C5A3ZGT6 微秒级纯硬件保护路径 (零 CPU 延迟)"]
        DAC1["DAC1_OUT1 (软件动态过流门限)"]
        COMP1["COMP1 片内比较器 (含迟滞 + TIM1 消隐窗)"]
        TIM1_BK["TIM1 硬件刹车单元 BKIN (MOE 自动清零)"]
        TIM1_PWM["TIM1_CH1 功率驱动 PWM (急停瞬间强制低电平)"]
        AWD["第2路片内扩展: ADC1 AWD1 (过压/超温监视)"]
        CPU["Cortex-M33 Break 中断 (置锁存 / 亮红灯 LD2 / 报上位机)"]
    end

    PWR["功率 MOSFET 高边开关 / 电机驱动级"]
    HOST["C# / .NET 8+ 上位机 (设置阈值 / 监控急停 / 人工复位)"]

    SHUNT -->|"INP (V_isense)"| COMP1
    DAC1 -->|"INM (内部直连 V_limit)"| COMP1
    COMP1 -->|"纯硬件内部信号 (<1 us)"| TIM1_BK
    OVP_EXT -.->|"外部 BKIN 引脚线与"| TIM1_BK
    TIM1_BK -->|"硬件锁死 MOE=0"| TIM1_PWM
    TIM1_PWM --> PWR
    TIM1_BK -.->|"Break IRQ"| CPU
    AWD -.->|"第2路过压中断"| CPU
    CPU <--> HOST
```

---

## 4. 电路图

### 4.1 COMP1 过流急停 + 外置 LM393 第 2 路过压线与扩展电路（ASCII）

```text
1) 第 1 路核心过流保护（片内 COMP1 + 内部 DAC1 门限，微秒级响应）:

INA180/INA240 OUT (1.0 V/A) ---[R1 100R]---+---> MCU COMP1_INP (e.g. PB0/PA0 等, 以 DS15137 核对)
                                           |
                                          [C1] 1nF C0G (滤除开关高频尖峰, tau = 100ns)
                                           |
                                         AGND

说明：COMP1 反相端 INM 在芯片内部直连 DAC1_OUT1，无需任何外部连线！
      当设定过流门限 I_ocp = 2.00 A 时，固件写入 DAC1 = 2.000 V。
      COMP1 输出通过内部矩阵直连 TIM1_BKIN，并在 TIM1_CH1 控制下驱动外置 MOSFET 开关。


2) 第 2 路硬件过压保护扩展（外置 LM393 开漏线与至外部 TIM1_BKIN 低有效引脚）:

                                            +3.3V
                                              |
                                           [R5 4.7k] (上拉至 3.3V)
                                              |
DUT_VRAIL(10:1分压) ---[R2 1k]---(IN+)        +---+---> MCU TIM1_BKIN (低电平有效刹车)
                                  |\  LM393   |   |
  TL431 2.50V 基准 ---[R3 1k]---(IN-)  OUT ---+   |
                                  |/ (Open-Drain) |
                                                  +--[急停轻触开关]-- GND
                                                     (按下或过压均拉低 BKIN!)
```

### 4.2 关键硬件参数与响应时间核算

1. **前端抗毛刺 RC 滤波时间常数**：
   - 取 $R_1 = 100\ \Omega$、$C_1 = 1\text{ nF}$（C0G），时间常数 $\tau = R_1 C_1 = 100\text{ ns}$。
   - 既能滤除 MOS 开关瞬态辐射的几十 MHz 射频振铃，又将硬件延迟严格压制在 **$0.3\ \mu\text{s}$** 以内。
2. **迟滞窗口与实测跳变点核算**：
   - 设 `DAC1` 门限为 $V_{\text{ref}} = 2.000\text{ V}$（对应 $2.00\text{ A}$），开启片内中档迟滞 $V_{\text{hyst}} \approx 30\text{ mV}$（以 DS15137 实测档位为准），则：
     - 触发过流点：$V_{\text{trip+}} \approx 2.015\text{ V}$；
     - 恢复释放点：$V_{\text{trip-}} \approx 1.985\text{ V}$。
   - 即使信号上存在 $20\text{ mV}_{pp}$ 纹波，也不会在阈值边缘产生误抖动。
3. **总急停关断时间预算**：
   $$t_{\text{total}} = t_{\text{INA240}}(\sim 0.4\ \mu\text{s}) + t_{RC}(0.1\ \mu\text{s}) + t_{\text{COMP1,prop}}(\text{高速模式 } < 0.2\ \mu\text{s}) + t_{\text{TIM\_BKIN}}(\sim 2\text{ clk} = 14\text{ ns}) < 1.0\ \mu\text{s}$$
   比纯软件中断轮询快 **100 倍以上**！

### 4.3 核实引脚分配表（严格避让 RMII / SWD / LD1）

| 逻辑信号 | MCU 引脚 | 复用外设 | 避让说明与核对提示 |
| :--- | :--- | :--- | :--- |
| `COMP1_INP` | 模拟复用引脚（如 `PB0` / `PC5` 需避开 RMII，推荐选未占用脚） | `COMP1_INP` `[具体可用 INP 候选脚请以官方 DS15137 核对]` | **特别提醒**：`PC5` 已被板载 `ETH_RMII_RXD1` 占用，务必在 CubeMX2 中选择不与 RMII 冲突的 `COMP1_INP` 引脚（如 `PB0` 或 `PA0` 等） |
| `COMP1_INM` | 芯片内部路由 | `DAC1_OUT1`（内部直连） | 无需占用外部 GPIO |
| `TIM1_CH1` | 高级定时器输出脚（如 `PE9` / `PA8`） | `TIM1_CH1` `[AF 编号以 DS15137 核对]` | 驱动功率开关/示波器观察急停关断瞬间 |
| `TIM1_BKIN_EXT` | 外部刹车引脚（如 `PE15` / `PA6`） | `TIM1_BKIN` `[AF 编号以 DS15137 核对]` | 接第 2 路外置 `LM393` 开漏输出或机械急停按钮（低有效） |
| `OCP_FAULT_LED` | `PG1` (`LD2`) | GPIO 推挽输出（**低电平点亮**） | 过流急停锁存红灯（已核实） |
| `SYS_RUN_LED` | `PA5` (`LD1`) | GPIO 推挽输出（**高电平点亮**） | PWM 正常运行绿灯（已核实） |

### 4.4 本章硬件物料清单（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与推荐型号 | 规格参数 / 采购关键词 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **INA180A1 / INA240A1 电流检测模块** | 增益 20 V/V，提供高速模拟电流信号（复用 Ch06 物料） | 已有 / ¥18 |
| 2 | **`[外购成品模块]`** | **LM393 双路电压比较器模块（或 TLV3501 高速模块）** | 3.3~5 V 供电，开漏输出（带电位器调阈值），用于第 2 路硬件过压扩展演示；关键词：`LM393 比较器模块` | ¥6 |
| 3 | **`[外购成品模块]`** | **10 kΩ 多圈精密电位器 ×1 + 自锁/轻触急停开关 ×1** | 台架验证时可先用电位器模拟过流电压从 0 V 缓慢升至 2.5 V，零风险测试急停 | ¥5 |
| 4 | **`[自制电路/夹具]`** | **COMP1 过流前端滤波 + LM393 线与急停保护测试小板** | **自制详情见下方 4.5 节**（洞洞板集成 100Ω+1nF C0G 滤波器、4.7kΩ 线与上拉、TL431 2.5V 基准与急停按钮） | ~¥10（散件） |

### 4.5 `[自制电路/夹具]` 制作与上电前自检工艺

1. **制作布局**：在 `5×7 cm` 洞洞板上划出两个独立区域：
   - **左区（COMP1 模拟滤波）**：焊接 `100 Ω 1%` 电阻与 `1 nF C0G` 贴片/插件电容（紧靠输出排针），并留出 2-pin 探针测试点方便示波器直接夹测 `COMP1_INP` 与 `TIM1_CH1`。
   - **右区（第 2 路 BKIN 线与扩展）**：将 `LM393` 模块开漏输出与一颗常开轻触急停按钮并联，通过 `4.7 kΩ` 上拉至 `3.3 V`（**严禁上拉至 5 V**，确保与 MCU `3.3 V` 电平绝对兼容）。
2. **焊接与抗噪要点**：`1 nF` 滤波电容接地脚直接焊到星形 `AGND` 排针，引线长度 $< 5\text{ mm}$；示波器抓急停时间差时必须使用短接地弹簧，避免地环路电感把 `TIM1_CH1` 开关沿耦合进比较器输入。
3. **接入 NUCLEO-C5A3ZG 前上电自检（必做）**：
   - 给 `LM393` 小板单独通 `3.3 V`，调节参考基准为 `2.50 V`，用万用表确认正常态 `BKIN_EXT` 引脚电压为 `3.30 V`；
   - 按下急停按钮或给 `LM393` 输入端加 `2.60 V`，确认 `BKIN_EXT` 立即跌落至 `< 0.10 V`；
   - 确认 `COMP1_INP` 通道在最大模拟输入下绝不超过 `3.30 V`（可并联 `BAT54S` 钳位）后，再接入开发板。

---

## 5. 单片机 FW 开发（C 语言 / STM32CubeC5 HAL2）

### 5.1 接口定义（`app_comp_ocp.h`）

```c
#ifndef APP_COMP_OCP_H
#define APP_COMP_OCP_H

#include "stm32c5xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

typedef struct {
    float    ocp_limit_v;    /* 当前 DAC 设定的 COMP1 过流电压门限 (V) */
    uint32_t trip_count;     /* 累计硬件急停触发次数 */
    bool     fault_latched;  /* 急停锁存状态（锁存后 PWM 保持关断直至人工清障） */
    bool     pwm_enabled;    /* TIM1 主输出 MOE 状态 */
} app_ocp_state_t;

void App_OCP_Init(float init_limit_v);
bool App_OCP_SetLimitVoltage(float limit_v);
bool App_OCP_RearmAndStartPwm(void);
void App_OCP_ForceStop(void);
void App_OCP_GetState(app_ocp_state_t *out);

#endif /* APP_COMP_OCP_H */
```

### 5.2 COMP1 + DAC1 动态门限 + TIM1_BKIN 硬件急停实现（`app_comp_ocp.c`）

```c
#include "app_comp_ocp.h"

extern hal_comp_handle_t hcomp1;
extern hal_dac_handle_t  hdac1;
extern hal_tim_handle_t  htim1;

static app_ocp_state_t s_ocp = {
    .ocp_limit_v   = 2.000f,
    .trip_count    = 0U,
    .fault_latched = false,
    .pwm_enabled   = false
};

static uint16_t ocp_volt_to_dac(float v)
{
    if (v < 0.05f) v = 0.05f;
    if (v > 3.20f) v = 3.20f;
    return (uint16_t)((v / 3.300f) * 4095.0f + 0.5f);
}

void App_OCP_Init(float init_limit_v)
{
    /* 1. 先启动 DAC1 输出过流比较门限（内部直连 COMP1_INM），防止 COMP1 初始误触发 */
    (void)HAL_DAC_StartChannel(&hdac1, HAL_DAC_CHANNEL_1);
    (void)App_OCP_SetLimitVoltage(init_limit_v);

    /* 2. 启动片内模拟比较器 COMP1（CubeMX2 已配好迟滞、高速模式与内部连线至 TIM1_BKIN） */
    (void)HAL_COMP_Start(&hcomp1);

    /* 3. 初始化板载状态灯：LD1(PA5 高亮)灭，LD2(PG1 低亮)灭 */
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, HAL_GPIO_PIN_RESET);
    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_SET);

    /* 4. 默认先不开启功率 PWM，等待确认无故障后再通过 Rearm 启动 */
    (void)App_OCP_RearmAndStartPwm();
}

bool App_OCP_SetLimitVoltage(float limit_v)
{
    if (limit_v < 0.05f || limit_v > 3.20f) {
        return false;
    }
    s_ocp.ocp_limit_v = limit_v;
    (void)HAL_DAC_SetChannelData(&hdac1, HAL_DAC_CHANNEL_1, ocp_volt_to_dac(limit_v));
    return true;
}

/* TIM1 硬件刹车中断回调：进入此函数时，硬件早在几百纳秒前已将 TIM1_CH1 强制拉低！ */
void HAL_TIM_BreakCallback(hal_tim_handle_t *htim)
{
    if (htim == &htim1) {
        s_ocp.fault_latched = true;
        s_ocp.pwm_enabled   = false;
        s_ocp.trip_count++;

        /* 亮红灯 LD2(PG1 Active Low)，灭绿灯 LD1(PA5 Active High) */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_RESET);
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, HAL_GPIO_PIN_RESET);
    }
}

/* 安全复位与重新上电：必须先检查当前 COMP1 输出仍非过流状态，才允许恢复 PWM */
bool App_OCP_RearmAndStartPwm(void)
{
    /* 读取 COMP1 实时电平：若电流仍然超限，严禁强行合闸！ */
    if (HAL_COMP_GetOutputLevel(&hcomp1) == HAL_COMP_OUTPUT_LEVEL_HIGH) {
        s_ocp.fault_latched = true;
        return false;
    }

    s_ocp.fault_latched = false;
    /* 清除 TIM1 Break 标志并重新启动 PWM 主输出（精确 API 以 CubeMX2 HAL2 头文件核对） */
    (void)HAL_TIM_OC_StartChannel(&htim1, HAL_TIM_CHANNEL_1);
    (void)HAL_TIM_EnableMainOutput(&htim1);
    s_ocp.pwm_enabled = true;

    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_SET);   /* 红灯灭 */
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, HAL_GPIO_PIN_SET);   /* 绿灯亮 */
    return true;
}

void App_OCP_ForceStop(void)
{
    (void)HAL_TIM_DisableMainOutput(&htim1);
    s_ocp.pwm_enabled = false;
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, HAL_GPIO_PIN_RESET);
}

void App_OCP_GetState(app_ocp_state_t *out)
{
    if (out != NULL) {
        *out = s_ocp;
    }
}
```

---

## 6. 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机）

### 6.1 本章指令集定义

1. **模式 A：类 SCPI ASCII 文本指令**

| 指令 | 响应示例 | 说明 |
| :--- | :--- | :--- |
| `COMP:LIMIT 2.000` | `OK LIMIT=2.000V` | 动态更新 `DAC1 → COMP1_INM` 过流门限 |
| `COMP:STAT?` | `OK LATCHED=1,PWM=0,TRIPS=1,LIMIT=2.000V` | 查询急停锁存状态、PWM 使能与累计跳闸次数 |
| `COMP:REARM` | `OK PWM=1` 或 `ERR 0x0101 ERR_HW_OCP` | 清除急停锁存并重新使能 PWM（若故障未解除则拒绝合闸并报 `0x0101`） |
| `COMP:STOP` | `OK` | 上位机主动软急停关闭 `TIM1` 主输出 |

2. **模式 B：Binary TLV 事件/查询帧（`CMD_ID = 0x0304 COMP_FAULT_EVENT`）**
   - 请求负载：空（查询当前快照）或 `[action: uint8_t (0=QUERY, 1=REARM, 2=SET_LIMIT)][limit_mv: uint16_t LE]`。
   - 响应负载（Little-Endian）：
     - `0..1`: `status_code` (`0x0000 = OK`, `0x0101 = ERR_HW_OCP`)
     - `2`: `fault_latched` (`0` 或 `1`)
     - `3`: `pwm_enabled` (`0` 或 `1`)
     - `4..5`: `limit_mv` (`uint16_t`)
     - `6..9`: `trip_count` (`uint32_t`)

### 6.2 C# / .NET 8+ 上位机自动化过流急停与安全防重入验证程序（`Ch08CompOcpVerifier.cs`）

```csharp
// Ch08CompOcpVerifier.cs - 第 8 章 COMP1 硬件微秒级急停与防误合闸验证 (.NET 8+)
using System.Buffers.Binary;
using FctHost;

namespace Ch08CompLab;

public static class Program
{
    private const ushort CmdCompFault = 0x0304;
    private const ushort ErrHwOcp = 0x0101;

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, 115200, timeoutMs: 1500);

        Console.WriteLine($"IDN   -> {await client.SendScpiAsync("SYS:IDN?")}");
        Console.WriteLine($"LIMIT -> {await client.SendScpiAsync("COMP:LIMIT 1.500")}");
        Console.WriteLine($"REARM -> {await client.SendScpiAsync("COMP:REARM")}");
        Console.WriteLine("请缓慢调高电位器使 COMP1_INP > 1.50V（或按下急停开关），程序正在轮询急停事件...");

        using var cts = new CancellationTokenSource(TimeSpan.FromSeconds(30));
        while (!cts.IsCancellationRequested)
        {
            byte[] queryPayload = { 0x00, 0x00, 0x00 }; // action=0 QUERY
            FctBinaryResponse resp = await client.SendBinaryAsync(CmdCompFault, queryPayload, ct: cts.Token);

            ReadOnlySpan<byte> body = resp.Body;
            bool latched = body[0] != 0;
            bool pwmOn = body[1] != 0;
            ushort limitMv = BinaryPrimitives.ReadUInt16LittleEndian(body.Slice(2, 2));
            uint trips = BinaryPrimitives.ReadUInt32LittleEndian(body.Slice(4, 4));

            if (latched || resp.StatusCode == ErrHwOcp)
            {
                Console.ForegroundColor = ConsoleColor.Red;
                Console.WriteLine($"[OCP 急停触发!] Status=0x{resp.StatusCode:X4}, PWM={pwmOn}, Limit={limitMv}mV, Trips={trips}");
                Console.ResetColor();

                // 验证“故障未解除时禁止强行合闸”安全机制
                string rearmWhileFault = await client.SendScpiAsync("COMP:REARM");
                Console.WriteLine($"带故障强行 REARM 应被拒绝 -> {rearmWhileFault}");

                Console.WriteLine("请将电位器调回 0.5V 以下后按回车键执行恢复合闸...");
                Console.ReadLine();

                string rearmClean = await client.SendScpiAsync("COMP:REARM");
                Console.WriteLine($"排障后 REARM -> {rearmClean}");
                break;
            }

            await Task.Delay(100, cts.Token);
        }
    }
}
```

---

## 7. 调试（示波器抓波要点与排错表）

### 7.1 关键抓波要点（验证真·微秒级硬关断）
1. **双通道传播延迟实测**：
   - 示波器 CH1 接 `COMP1_INP`（用方波源或快速阶跃将电压从 `0.5 V` 跳至 `2.5 V`，上升沿触发）；
   - 示波器 CH2 接 `TIM1_CH1`（20 kHz 50% PWM 正常输出中）；
   - 将水平时基缩至 `500 ns/div`，使用双光标测量从 CH1 跨越 `1.50 V` 门限到 CH2 PWM 强制归零的时间差 $\Delta t$，实测应 **`< 1.0 µs`**。
2. **CPU 挂起压力测试（终极验证）**：在调试器中于主循环打断点暂停 CPU（或临时写 `while(1){}` 且关闭全局中断 `__disable_irq()`），再调高电位器超过 `1.50 V`，用示波器观察 `TIM1_CH1` **依然瞬间熄灭归零**！这证明保护链完全不依赖 CPU 执行。

### 7.2 常见问题排错表

| 故障现象 | 高概率根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| 超过阈值后 PWM 没停，但 `COMP1` 输出已经变高 | ① `TIM1` Break 功能未使能，或未在 `TIM1_AF1` 寄存器中将 `COMP1_OUT` 勾选为 BKIN 源；② `Automatic Output Enable (AOE)` 被误开启，导致下个周期自动复活 | 在 CubeMX2 中启用 `TIM1` Break Input、勾选内部 `COMP1` 源，并**务必保持 `AOE = Disable`**（强制锁存，仅允许人工 `REARM` 恢复） |
| 一启动电机 PWM 就误报 OCP 跳闸 | 功率开关开通瞬间产生几百纳秒尖峰电流，直接冲穿 `COMP1` 门限 | 开启 `COMP1` **Blanking 消隐窗**（绑定 `TIM1_OCx` 前沿 300~500 ns），并在前端保留 `100 Ω + 1 nF` RC 滤波 |
| 调低电压后按 `REARM` 仍无法恢复 PWM | 外部 `LM393` 线与引脚忘接上拉电阻处于浮空低电平，导致外部 `BKIN` 持续有效 | 检查外部 `BKIN` 引脚电压是否为 `3.3 V` 高电平（若不用外部 `BKIN` 则在 CubeMX2 仅启用内部 `COMP1` 刹车源） |
| 选了 `PC5` 做 `COMP1_INP` 后电压异常拉偏 | `PC5` 在 NUCLEO-C5A3ZG 板载已被焊桥连至 `LAN8742A` 的 `ETH_RMII_RXD1` | 严格遵循 `00-硬件参考手册` 第 6 节避让 RMII 全部 9 根引脚，改选其他未占用 `COMP1_INP` 引脚 |

---

## 8. 步骤手册（可复现操作清单）

1. **硬件连线与自检**：按 4.5 节完成小板检验；先用电位器中心抽头经 `100 Ω + 1 nF` 接至 `COMP1_INP`，将 `TIM1_CH1` 接入示波器 CH2。
2. **CubeMX2 配置**：
   - 使能 `DAC1` 通道 1（内部输出模式或同步输出以便监测）；
   - 使能 `COMP1`（高速模式、中档迟滞、`INM` 选 `DAC1_OUT1`、`INP` 选避开 RMII 的模拟脚）；
   - 使能 `TIM1` 通道 1（20 kHz PWM，50% 占空比）、启用 **Break Input** 并将内部刹车源勾选 **`COMP1`**、设置 `Break Polarity` 与 `OSSI/OSSR` 空闲低电平、**关闭 `AOE`**、开启 `TIM1 Break` NVIC 中断。
3. **烧录与正常态确认**：烧录固件，确认绿灯 `LD1` 亮、红灯 `LD2` 灭，示波器看到稳定的 `20 kHz` PWM。
4. **过流急停与带故障防合闸验证**：运行 `dotnet run -- COM3`，缓慢旋高电位器超过 `1.50 V`，验证示波器 PWM 瞬间归零、红灯 `LD2` 亮、C# 控制台立即告警并验证带故障执行 `COMP:REARM` 返回 `ERR 0x0101`。
5. **排障恢复与第 2 路扩展验证**：将电位器调回 `0.5 V` 后回车执行 `COMP:REARM`，确认 PWM 恢复；再按下外部 `LM393`/急停按钮，验证第 2 路外部 `BKIN` 同样瞬间锁死 PWM。

---

## 9. 总结

本章充分挖掘了 STM32C5A3ZGT6 唯一片内比较器 `COMP1` 的黄金价值，构建了工业级“零 CPU 依赖”安全急停架构：
- **硬件联动**：`INA180/240 → COMP1（迟滞+消隐）→ TIM1_BKIN` 达成 $< 1\ \mu\text{s}$ 硬关断，并强制 `AOE=Disable` 锁存防二次打火；
- **灵活门限**：内部直连 `DAC1` 免外部飞线，C# 上位机可随不同 DUT 动态改写过流门槛；
- **双路扩展**：清晰界定了单 `COMP1` 下的第 2 路扩展路线（慢速过压用 `ADC AWD1`，纳秒级硬并联用外置开漏 `LM393` 线与 `BKIN`）。

**下一章衔接**：至此 ADC、DAC、COMP 模拟铁三角已全部打通！下一步进入芯片独有的高速数学协处理器，为电机 FOC 坐标变换与交流信号谐波分析装上硬件涡轮——请继续学习 [第 9 章：CORDIC 硬件数学加速器](./ch09-cordic-math-accel.md)。
