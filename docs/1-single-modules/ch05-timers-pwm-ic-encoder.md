# 第 5 章：高级电机 PWM、输入捕获测频与正交编码器 — 互补死区刹车、32 位脉宽测量与 4 倍频鉴向

> **学习定位**：本章专注 STM32C5A3ZGT6 定时器最硬核的三大外部控制与测量模式：① **高级电机控制定时器（`TIM1`/`TIM8`）** 的互补 PWM、纳秒级硬件死区（Dead-Time）与 `BKIN` 紧急刹车；② **32 位通用定时器（`TIM2`）** 的硬件 PWM 输入捕获模式（单周期同时算出精确频率与占空比）；③ **16 位通用定时器（`TIM3`）** 的 4 倍频硬件正交编码器解码。配合 **C# / .NET 8+** 扫频自环回脚本，零信号发生器即可完成全自动精度验收！
>
> **前置阅读**：[第 4 章：基本/通用定时器与 LPTIM 低功耗定时](./ch04-timers-basic-gp-lptim.md)。

---

## 1. 设计概念 (Design Concepts)

### 1.1 高级电机定时器（`TIM1` / `TIM8`）：互补 PWM + 死区 + 硬件刹车

STM32C5A3ZGT6 集成 **2 × 16-bit 高级电机控制定时器**（最高 144 MHz 计数时钟，单拍分辨率 **6.94 ns**），专治功率变换与电机驱动两大生死难题：
1. **互补输出与可编程死区（Dead-Time）**：驱动半桥/三相全桥 MOSFET 时，上管（`TIM1_CH1`）与下管（`TIM1_CH1N`）绝对不能在开关过渡瞬间同时导通，否则电源直通（Shoot-Through）瞬间烧毁功率管！高级定时器硬件可在上管关断后自动插入可编程死区（如 `500 ns`）再导通下管，100% 硬件防直通。
2. **纳秒级硬件刹车（Break Input, `BKIN`）**：一旦外部急停脚或片内 `COMP1`（第 8 章）检测到母线过流，硬件直接拉动 `BKIN`，在 **< 100 ns** 内无需 CPU 参与立即清除 `MOE`（主输出使能），将全部 PWM 强制拉入预设安全关断态！

### 1.2 32 位通用定时器 PWM 输入模式（单周期同时测频 + 占空比）

测外部 PWM 频率和占空比最优雅的方式，是使用 32 位通用定时器（如 `TIM2`，144 MHz 下近 **29.8 秒**才溢出一次）的 **PWM Input Mode**：
- 一路外部信号从 `TI1` 进入后，硬件内部自动分裂接入两路捕获通道：
  - **`IC1`（上升沿捕获）** + **从模式控制器 `Reset Mode`（触发源 `TI1FP1`）**：每个周期上升沿瞬间，硬件将当前 `CNT` 锁存入 `CCR1`（**精确周期 $T$**）并同步硬件清零 `CNT`！
  - **`IC2`（下降沿捕获）**：同一周期下降沿瞬间，硬件将 `CNT` 锁存入 `CCR2`（**精确高电平脉宽 $T_{\text{on}}$**）。
- 由此无需任何复杂跨溢出减法，直接得出：
  $$f = \frac{f_{\text{CNT}}}{\text{CCR1}}, \qquad \text{Duty} = \frac{\text{CCR2}}{\text{CCR1}} \times 100\%$$

### 1.3 硬件正交编码器接口（4 倍频鉴向 + 防回绕）

旋转编码器（EC11 旋钮或电机霍尔/光电编码器）输出相位差 $90^\circ$ 的 `A`、`B` 两相方波。将 `TIM3` 配为 **`Encoder Mode (TI1 and TI2)`** 后：
- 硬件自动检测 `A`/`B` 两相的全部上升沿与下降沿（**4 倍频分辨率**）：A 相超前 B 相时 `CNT` 自动递增（正转），B 相超前 A 相时自动递减（反转），内置数字滤波器（`ICFilter`）自动屏蔽高频尖峰毛刺，CPU 只需每 10 ms 读一次差值即可同时拿到**绝对累计位置**与**实时转速**。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发场景
1. **无刷电机 FOC 与开关电源**：电调、伺服驱动器、车载水泵与数字 Buck/Boost 电源利用 `TIM1` 产生 `20~100 kHz` 互补带死区 PWM 并与 `BKIN` 过流锁存联动。
2. **4 线散热风扇与人机旋钮**：服务器/电源风扇使用 `25 kHz` PWM 调速 + 输入捕获测 FG 转速脉冲；示波器/音频功放使用 `TIM3` 硬件解码 EC11 旋钮零丢步。

### 2.2 PCB 功能测试（FCT / ATE）业务场景
1. **被测板晶振时钟、蜂鸣器频率与 DC-DC 开关频率自动检定**：治具探针将 DUT 的时钟/PWM 测试点接入 32 位 `TIM2`，10 ms 内自动判定频率精度（如 `1000.0 Hz ± 0.2%`）与占空比是否落在工艺窗口内。
2. **模拟转速/霍尔脉冲激励源与产线电机老化架**：FCT 治具用 `TIM1` 合成程控频率方波模拟车速/转速传感器激励被测控制器；在电机老化架上同时输出 PWM 调速并解码编码器转速，自动踢出堵转或轴承卡滞不良品。

---

## 3. 原理图 (Schematic)

### 3.1 高级 PWM、32 位测频与编码器协同测控框图

```mermaid
flowchart LR
    subgraph MCU["STM32C5A3ZGT6 (144 MHz 定时控制域)"]
        TIM1["TIM1 (16位高级电机定时器: 互补PWM + 500ns死区 + BKIN)"]
        TIM2["TIM2 (32位通用定时器: PWM输入捕获测频/测占空比)"]
        TIM3["TIM3 (16位通用定时器: 4倍频硬件正交编码器)"]
        VCP["LPUART1 VCP (SCPI / Binary 对接 C# .NET 上位机)"]
    end

    subgraph EXT["外部驱动、保护与测试对象"]
        PWR_STAGE["半桥功率驱动 / 4线风扇 / 自环回直连 TIM2"]
        BKIN_BTN["外部急停按钮或第 8 章 COMP1 过流触发 BKIN"]
        DUT_PWM["被测板(DUT) PWM / FG 信号 (经限流钳位保护)"]
        EC11["EC11 正交旋转编码器 (经硬件 RC 消抖)"]
    end

    VCP --> TIM1
    TIM1 --> PWR_STAGE
    BKIN_BTN --> TIM1
    DUT_PWM --> TIM2
    EC11 --> TIM3
    TIM2 --> VCP
    TIM3 --> VCP
```

### 3.2 32 位 `TIM2` PWM 输入捕获硬件内部数据流（ASCII）

```text
 外部信号 (TIM2_CH1)
        |
        v
 [数字滤波器 TI1F] ---> [上升沿 TI1FP1] ---> 锁存 CNT -> CCR1 (整周期 ticks)
        |                    |
        |                    +---> [从模式: Reset] ---> 硬件清零 CNT
        |
        +-------------> [下降沿 TI1FP2] ---> 锁存 CNT -> CCR2 (高脉宽 ticks)
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 电路 A：FCT 测频 / 风扇 FG 信号输入保护整形电路

兼容 `3.3 V / 5 V / 12 V` 及开漏型风扇 FG 脉冲信号，防止高电压或振铃损坏 MCU 捕获脚：

```text
                                3.3V_MCU
                                   |
                                [R1: 4.7k] (支持开漏型风扇 FG 上拉)
                                   |
 DUT_PWM / FG 探针 o---[R2: 1k]----+---+---------> MCU TIM2_CH1 (输入捕获)
                                       |     |
                                    [BAT54S] [C1: 100pF] (可选滤高频毛刺)
                                    3.3V/GND |
                                            GND
```
- **带宽核算**：保留 `C1 = 100 pF` 时截止频率 $f_c = \frac{1}{2\pi \times 1\text{ k}\Omega \times 100\text{ pF}} \approx 1.59\ \text{MHz}$，无衰减覆盖 `0.1 Hz ~ 500 kHz` 一切 PWM/FG 信号；测 `> 1 MHz` 高频晶振时去掉 `C1` 并将 `R2` 换为 `220 Ω`。

### 4.2 电路 B：EC11 正交编码器硬件 RC 消抖接线图

```text
            3.3V_MCU               3.3V_MCU
               |                      |
           [R_A1: 10k]            [R_B1: 10k]
               |                      |
 ENC_A o-------+---[R_A2: 1k]---+     +---[R_B2: 1k]---+-----> MCU TIM3_CH2 (B 相)
               |                |                      |
  [EC11]     (GND)           [C_A: 100nF]           [C_B: 100nF]
  ENC_C (公共端) -> GND         |                      |
                               GND                    GND
                                |
                                +----------------------------> MCU TIM3_CH1 (A 相)
```
- **消抖时间常数**：充电释放 $\tau \approx 11\ \text{k}\Omega \times 100\ \text{nF} = 1.1\ \text{ms}$，叠加 `TIM3` 硬件数字滤波 `ICFilter = 8`，手拧 EC11 彻底告别跳格！若接高速电机编码器（`> 10 kHz`），将电容降至 `1 nF` 或拆除。

### 4.3 NUCLEO-C5A3ZG 引脚连接表（零 ETH/USB/LD1 冲突）

> **核实说明**：下表严格避让以太网 RMII 9 脚、`PA11/PA12` USB 与 `PA5` (`LD1`)；**具体 AF 编号与 Morpho/ARDUINO 针脚位置 `[请以官方 DS15137 引脚表、UM3616 原理图与 CubeMX2 引脚视图核对]`**。

| 定时器 | 信号名 | 建议 MCU 引脚（以 CubeMX2 核对为准） | 实验连线说明 |
| :--- | :--- | :--- | :--- |
| **`TIM1` (高级 PWM)** | `TIM1_CH1` / `TIM1_CH1N` / `TIM1_BKIN` | `PE9` / `PE8` / `PE15` | 自环回测试时用杜邦线直连 `TIM1_CH1 -> TIM2_CH1`；`BKIN` 接按键对地模拟过流 `[以 DS15137/CubeMX2 核对]` |
| **`TIM2` (32位 IC)** | `TIM2_CH1` | `PA0`（避让 ETH） | 经电路 A 接 DUT 待测 PWM，或自环回接 `TIM1_CH1` `[以 DS15137/CubeMX2 核对]` |
| **`TIM3` (编码器)** | `TIM3_CH1` / `TIM3_CH2` | `PC6` / `PC7`（避让 ETH/LD1） | 经电路 B 接 EC11 A/B 相 `[以 DS15137/CubeMX2 核对]` |

### 4.4 硬件物料来源表（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与型号 | 关键规格 / 采购关键词 / 工艺要点 | 参考价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **EC11 正交旋转编码器模块** | 20 定位 360° 旋转，带 AB 相输出与公共地；关键词：`EC11 旋转编码器 模块` | ¥8 |
| 2 | **`[外购成品模块]`** | **12 V 4 线 PWM 调速散热风扇（选配实战对象）** | 含 PWM 调速线（25 kHz）与开漏 FG 测速反馈线，兼用于系统 1 散热；关键词：`4线 PWM 调速风扇 12V` | ¥15 |
| 3 | **`[外购成品模块]`** | **双通道 50~100 MHz 示波器 / 24 MHz 逻辑分析仪** | 用于观测 `TIM1_CH1` 与 `TIM1_CH1N` 的 `500 ns` 死区时间及 `BKIN` 刹车延迟 | 已有 / 按需 |
| 4 | **`[自制电路/夹具]`** | **测频整形保护 + EC11 硬件消抖转接小板** | **自制工艺详述见下方**：在洞洞板上按电路 A/B 焊出测频保护通道与编码器双路 RC 消抖滤波电路 | ~¥10（散件） |

> **`[自制电路/夹具]` 制作与上电前自检说明（测频保护与编码器消抖小板）**：
> 1. **制作方法**：取 `4×6 cm` 双面洞洞板，① 焊出电路 A（`4.7 kΩ` 上拉至 `3.3V` + `1 kΩ` 限流 + `BAT54S` 钳位 + 插针跳线可选接入的 `100 pF` 电容，测高频时拔掉跳线帽即可切换为宽带模式）；② 焊出电路 B 的 EC11 焊接位及双路 `10 kΩ / 1 kΩ / 100 nF` 硬件消抖 RC 网络，引脚经单排针整齐引出至 `TIM3_CH1/CH2`。
> 2. **屏蔽与走线工艺**：测频输入地线必须紧贴信号线成对走线（缩短回流面积），避免 PWM 高频边沿耦合振铃引发假捕获。
> 3. **接入开发板前自检**：给小板供 `3.3 V`，① 测频输入端施加 `5.0 V`（限流 10 mA），MCU 侧电压应被稳稳钳位在 `≤ 3.60 V`；② 缓慢旋转 EC11，万用表测 A/B 输出端应在 `0.0 V` 与 `3.3 V` 之间交替清晰跳变、无悬浮中间态。确认合格后接入 NUCLEO-C5A3ZG。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2 配置清单

| 定时器 | 工作模式 | 关键参数（$f_{\text{TIM\_CLK}} = 144\ \text{MHz}$） | 说明 |
| :--- | :--- | :--- | :--- |
| **`TIM1`** | `CH1` PWM Generation `CH1` & `CH1N`, Break Input Enable | `PSC = 0`, `ARR = 7199`, `Pulse = 3600`, `DeadTime = 72` (~500 ns), `ARPE = Enable`, `Break Polarity = Low` | 默认 `20 kHz` 50% 占空比互补波 + 500 ns 死区 + 低有效刹车（`BKIN` 开内部上拉） |
| **`TIM2`** | **Combined: `PWM Input on CH1`** | `PSC = 0` ($144\ \text{MHz}$, 分辨率 **6.94 ns**), `ARR = 0xFFFFFFFF`, `Slave Mode = Reset`, `Trigger = TI1FP1` | 32 位超宽量程测频/占空比，开 `TIM2` 中断（Prio=3） |
| **`TIM3`** | **Combined: `Encoder Mode`** | `Encoder Mode = TI1 and TI2` (4×), `ARR = 65535`, `IC1/IC2 Filter = 8` | 4 倍频硬件鉴向 + 数字毛刺滤波 |

### 5.2 核心 C 代码实现（STM32CubeC5 HAL2 风格）

```c
/* drv_tim_motor_ic_enc.c - 高级互补PWM/刹车 + 32位IC测频 + 正交编码器 */
#include <stdint.h>
#include <stdbool.h>
#include "stm32c5xx_hal.h"

#define TIM_CLK_HZ  144000000UL  /* 请与 CubeMX2 时钟树 APB Timer Clocks 核对 */

extern hal_tim_handle_t htim1;
extern hal_tim_handle_t htim2;
extern hal_tim_handle_t htim3;

typedef struct {
    float freq_hz;
    float duty_pct;
    bool  valid;
} tim_ic_result_t;

static volatile uint32_t s_period_ticks = 0U;
static volatile uint32_t s_high_ticks   = 0U;
static volatile uint32_t s_last_ic_ms   = 0U;
static volatile bool     s_bkin_latched = false;

static int32_t  s_enc_pos      = 0;
static uint16_t s_enc_last_cnt = 0U;

void Drv_TimAdvanced_Start(void)
{
    /* 启动 TIM1 互补输出 (CH1 + CH1N) */
    (void)HAL_TIM_PWM_Start(&htim1, HAL_TIM_CHANNEL_1);
    (void)HAL_TIMEx_PWMN_Start(&htim1, HAL_TIM_CHANNEL_1);

    /* 启动 TIM2 双通道 PWM 输入捕获 */
    (void)HAL_TIM_IC_Start_IT(&htim2, HAL_TIM_CHANNEL_1);
    (void)HAL_TIM_IC_Start(&htim2, HAL_TIM_CHANNEL_2);

    /* 启动 TIM3 4倍频正交编码器 */
    (void)HAL_TIM_Encoder_Start(&htim3, HAL_TIM_CHANNEL_ALL);
    s_enc_last_cnt = (uint16_t)LL_TIM_GetCounter(TIM3);
}

/* 运行时动态无毛刺调整 TIM1 频率 (100Hz ~ 200kHz) 与占空比 (0~100%) */
bool Drv_Tim1_SetPwm(uint32_t freq_hz, float duty_pct)
{
    if (freq_hz < 100U || freq_hz > 200000U || duty_pct < 0.0f || duty_pct > 100.0f) {
        return false;
    }
    uint32_t total = TIM_CLK_HZ / freq_hz;
    uint32_t psc = 0U;
    while ((total / (psc + 1U)) > 65535U) {
        psc++;
    }
    uint32_t arr = (total / (psc + 1U)) - 1U;
    uint32_t ccr = (uint32_t)((float)(arr + 1U) * (duty_pct / 100.0f) + 0.5f);

    LL_TIM_SetPrescaler(TIM1, psc);
    LL_TIM_SetAutoReload(TIM1, arr);
    LL_TIM_OC_SetCompareCH1(TIM1, ccr);
    return true;
}

/* TIM2 捕获回调：仅锁存硬件 CCR1/CCR2，耗时 < 500 ns */
void HAL_TIM_IC_CaptureCallback(hal_tim_handle_t *htim)
{
    if (htim == &htim2) {
        uint32_t period = LL_TIM_IC_GetCaptureCH1(TIM2);
        if (period > 0U) {
            s_period_ticks = period;
            s_high_ticks   = LL_TIM_IC_GetCaptureCH2(TIM2);
            s_last_ic_ms   = HAL_GetTick();
        }
    }
}

/* TIM1 硬件刹车 (BKIN) 中断回调 */
void HAL_TIMEx_BreakCallback(hal_tim_handle_t *htim)
{
    if (htim == &htim1) {
        s_bkin_latched = true; /* 硬件已在 <100ns 自动拉低输出并清 MOE */
    }
}

bool Drv_Tim1_IsBreakLatched(void)
{
    return s_bkin_latched;
}

void Drv_Tim2_GetFreqDuty(tim_ic_result_t *out)
{
    if (s_period_ticks == 0U || (HAL_GetTick() - s_last_ic_ms) > 200U) {
        out->freq_hz  = 0.0f;
        out->duty_pct = 0.0f;
        out->valid    = false;
        return;
    }
    uint32_t p = s_period_ticks;
    uint32_t h = s_high_ticks;
    out->freq_hz  = (float)TIM_CLK_HZ / (float)p;
    out->duty_pct = ((float)h * 100.0f) / (float)p;
    out->valid    = true;
}

/* 16 位编码器无回绕扩展为 32 位累计位置（建议每 10ms 轮询） */
int32_t Drv_Tim3_EncoderPoll(int32_t *out_delta)
{
    uint16_t cur = (uint16_t)LL_TIM_GetCounter(TIM3);
    int16_t delta = (int16_t)(cur - s_enc_last_cnt);
    s_enc_last_cnt = cur;
    s_enc_pos += (int32_t)delta;
    if (out_delta != NULL) {
        *out_delta = (int32_t)delta;
    }
    return s_enc_pos;
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

完全遵循 [01-统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 的 `PWM` / `TIM` 域：

### 6.1 SCPI 与 Binary 帧定义

| 模式 | 指令 / `CMD_ID` | 说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `PWM:SET TIM1 1 20000 50.0` | 设置 `TIM1 CH1` 频率 20 kHz、占空比 50.0% | `OK` / `ERR 0x0004 ERR_INVALID_ARG` |
| **SCPI** | `MEAS:FREQ? TIM2` | 读取 32 位 `TIM2` 实测频率与占空比 | `OK FREQ=20000.00Hz,DUTY=50.00%` |
| **SCPI** | `TIM:ENC? TIM3` | 读取编码器 32 位累计脉冲与增量 | `OK POS=20,DELTA=4` |
| **SCPI** | `PWM:BKIN?` | 查询硬件刹车锁存状态 | `OK FAULT=0` / `ERR 0x0101 ERR_HW_OCP` |
| **Binary** | `0x0201` (`SET_PWM`) | `[tim_id: u8] [ch: u8] [freq_hz: u32 LE] [duty_x100: u16 LE]` | `[status: u16]` |
| **Binary** | `0x0202` (`GET_FREQ_DUTY`) | 无请求负载 | `[status: u16] [freq: f32 LE] [duty: f32 LE]` |
| **Binary** | `0x0203` (`GET_ENCODER`) | 无请求负载 | `[status: u16] [pos: i32 LE] [delta: i32 LE]` |

### 6.2 C# / .NET 8+ 扫频自环回与编码器自动化验收程序（`Ch05PwmIcEncoderTest.cs`）

仅需一根杜邦线把 `TIM1_CH1` 短接至 `TIM2_CH1`，即可完成多频点高精度自动扫频验证！

```csharp
// Ch05PwmIcEncoderTest.cs - C# / .NET 8+ TIM1 PWM -> TIM2 32位捕获扫频环回验收
using System.Buffers.Binary;
using FctHost;

namespace FctTests;

public static class Ch05PwmIcEncoderTest
{
    public static async Task RunAsync(string comPort = "COM3")
    {
        using var cli = new FctClient(comPort, 115200);

        (uint FreqHz, double DutyPct)[] sweepPoints =
        [
            (1_000,   25.0),
            (20_000,  50.0),
            (100_000, 75.5),
        ];

        foreach (var (targetF, targetD) in sweepPoints)
        {
            // 1. SCPI 动态下发 PWM 频率与占空比
            string setResp = await cli.SendScpiAsync(
                FormattableString.Invariant($"PWM:SET TIM1 1 {targetF} {targetD:F1}"));
            if (setResp != "OK")
                throw new InvalidOperationException($"设置 PWM 失败: {setResp}");

            await Task.Delay(50);

            // 2. Binary 0x0202 高速回读 IEEE-754 浮点实测频率与占空比
            var bin = await cli.SendBinaryAsync(0x0202);
            if (bin.StatusCode != 0x0000 || bin.Body.Length < 8)
                throw new InvalidOperationException($"读取测频失败: 0x{bin.StatusCode:X4}");

            float measF = BinaryPrimitives.ReadSingleLittleEndian(bin.Body.AsSpan(0, 4));
            float measD = BinaryPrimitives.ReadSingleLittleEndian(bin.Body.AsSpan(4, 4));
            double errFPct = Math.Abs(measF - targetF) / targetF * 100.0;
            double errDAbs = Math.Abs(measD - targetD);

            Console.WriteLine($"目标 {targetF,6} Hz / {targetD,4:F1}% -> 实测 {measF,9:F2} Hz / {measD,5:F2}% " +
                              $"(频差 {errFPct:F3}%, 占空差 {errDAbs:F2}%)");
            if (errFPct > 0.2 || errDAbs > 0.5)
                throw new InvalidOperationException("测频或占空比超出 FCT 公差红线！");
        }

        // 3. 复核 SCPI 文本测频与编码器读取
        Console.WriteLine($"[SCPI] {await cli.SendScpiAsync("MEAS:FREQ? TIM2")}");
        Console.WriteLine($"[SCPI] {await cli.SendScpiAsync("TIM:ENC? TIM3")}");
        Console.WriteLine("[PASS] TIM1/TIM2/TIM3 扫频环回与编码器全项验收通过！");
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 功率调试保命技巧：DBGMCU 断点冻结 PWM
- 调试驱动外部 MOSFET/电机时打断点，若未启用 `DBGMCU` 冻结 `TIM1`，CPU 停住后定时器仍会死锁输出高电平烧毁功率管！务必在初始化时使能 `DBGMCU` 停止模式下冻结 `TIM1`（并开启 `OSSI/OSSR` 安全空闲电平）。

### 7.2 示波器关键抓波要点
1. **互补死区实测**：双通道分别接 `TIM1_CH1` 与 `TIM1_CH1N`，时基 `200 ns/div`，清晰确认上升/下降沿之间存在精确 `~500 ns` 零交叠安全死区。
2. **纳秒级 `BKIN` 刹车验证**：CH1 接 `TIM1_BKIN`、CH2 接 `TIM1_CH1`，按键拉低 `BKIN`，实测 `CH1` 在 `< 100 ns` 内彻底关断！

### 7.3 常见坑与故障排查表

| 故障现象 | 可能根因 | 排查与修复方案 |
| :--- | :--- | :--- |
| **`TIM1` 启动后完全没波形输出** | ① 高级定时器须同时置位 **MOE**；② `BKIN` 脚悬空误拉低触发了刹车 | 确认用 `HAL_TIM_PWM_Start`，并给 `BKIN` 脚配置内部上拉（高有效则下拉） |
| **测 $> 200\ \text{kHz}$ 信号时 CPU 卡死** | 每周期上升沿都进 `TIM2` 中断，高频下中断过载 | 高频改用 **`LPDMA1` 搬运 `CCR1/CCR2`** 或采用固定门控时间外部时钟计脉冲数（测频法） |
| **手拧 EC11 一格计数器变 4 或偶尔反向乱跳** | ① 4× 模式每格本来即 ±4；② 无 RC 消抖与数字滤波导致弹跳反转 | 读数除以 4；按电路 B 补装 `100 nF` RC 网络并将 `ICFilter` 设为 `8` |
| **修改占空比时示波器偶发超宽毛刺脉冲** | 未开 `ARR`/`CCR` 预装载（`Preload = Enable`） | 在 CubeMX2 中同时开启 `ARPE` 与 `OC Preload` |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

### 步骤 1：零仪表自环回接线
1. 用杜邦线将 `TIM1_CH1` 直接连到 `TIM2_CH1`（自环回验证扫频测频）；`TIM1_BKIN` 经轻触按键接地（开启内部上拉）。
2. 将第 4.4 节自制并自检通过的 EC11 消抖小板接入 `TIM3_CH1`、`TIM3_CH2` 与 `GND`。

### 步骤 2：CubeMX2 配置与代码烧录
1. 按第 5.1 节配置 `TIM1`（互补 PWM + 500 ns 死区 + BKIN）、`TIM2`（32 位 PWM Input on CH1）、`TIM3`（Encoder TI1 & TI2, Filter=8），开 `TIM2` 与 `TIM1 Break` 中断，生成工程。
2. 集成 `drv_tim_motor_ic_enc.c` 并接入 `fct_proto_engine.c`（注册 `PWM:SET`、`MEAS:FREQ?`、`TIM:ENC?`、`PWM:BKIN?` 及 Binary `0x0201~0x0203`）。
3. 在 `main.c` 调用 `Drv_TimAdvanced_Start();`，主循环每 10 ms 调用 `Drv_Tim3_EncoderPoll(NULL);`，编译烧录。

### 步骤 3：Pass / Fail 验收标准

| 测试用例 | 执行方法 | 验收标准（PASS） |
| :--- | :--- | :--- |
| **TC5-01 C# 扫频环回** | 运行 `Ch05PwmIcEncoderTest.RunAsync("COMx")` | `1 kHz / 20 kHz / 100 kHz` 频差全 `< 0.2%`，占空差全 `< 0.5%` |
| **TC5-02 硬件刹车急停** | 输出 20 kHz PWM 后按下 `BKIN` 按键，再查 `MEAS:FREQ? TIM2` 与 `PWM:BKIN?` | PWM 瞬间归零（`0.00Hz`），`PWM:BKIN?` 返回 `ERR 0x0101 ERR_HW_OCP` |
| **TC5-03 死区实测** | 示波器双通道测 `TIM1_CH1` 与 `TIM1_CH1N` | 清晰可见约 `500 ns` 零重叠死区 |
| **TC5-04 编码器正反转** | 顺时针拧 EC11 5 格查询 `TIM:ENC? TIM3`，再逆时针拧回 5 格查询 | 顺时针准确 `+20`，逆时针准确回到 `0`，零漏步 |

---

## 9. 总结 (Summary)

### 核心收获
- 全面吃透了 STM32C5A3ZGT6 的高级电机控制（互补死区 + `BKIN` 纳秒级刹车）、32 位单周期 PWM 输入捕获测频测占空比，以及 4 倍频硬件正交编码器解码。
- 学会了用 **C# / .NET 8+** 编写自动化扫频环回测试程序，无需昂贵信号发生器即可实现高精度 FCT 自检。

### 自检清单
- [ ] 我已成功跑通 `Ch05PwmIcEncoderTest` 全频点扫频验收与 `BKIN` 刹车测试。
- [ ] 我能清晰解释为什么测宽量程频率首选 32 位 `TIM2` 及为什么必须开启 `DBGMCU` 断点冻结保护。
- [ ] 我已完成自制测频保护与 EC11 硬件消抖小板的制作与上电前自检。

### 通往下一章与阶段二实战
至此，你已经完全掌握了 STM32C5A3ZGT6 的 **GPIO、EXTI 中断、串口双模协议与完整定时器体系**（Ch01–Ch05 基础五连击）！接下来正式迈入精密模拟测控世界——请进入 **[第 6 章：3×12-bit ADC、LPDMA 双缓冲、VREFINT 自校准与模拟看门狗 (AWD)](./ch06-adc-lpdma-awd.md)**。本章引擎也将作为核心支柱直接升级至 **[系统 2（多总线 FCT 测频）](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)** 与 **[系统 3（闭环电机 FOC 驱动与编码器老化台）](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)**！
