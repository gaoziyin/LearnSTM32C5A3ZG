# 第 4 章：定时基准全家桶 — 基本定时器 (TIM6/TIM7)、16/32 位通用定时器、TRGO 硬件触发与 LPTIM 超低功耗定时

> **学习定位**：STM32C5A3ZGT6 内部集成了多达 **17 个定时器**。为了让你彻底吃透不混杂，我们将其拆为两章精讲：本章聚焦**“时间基准、硬件触发节拍与超低功耗定时”**——涵盖基本定时器（`TIM6/TIM7` 的 `TRGO` 精准拍子器）、32 位通用定时器（微秒级全局高精度时间戳 + 无抖动周期任务调度）以及低功耗定时器（`LPTIM1`，32.768 kHz LSE 异步时钟，Stop 休眠仍能滴答唤醒）；下一章（第 5 章）则专注电机互补 PWM、测频输入捕获与正交编码器。
>
> **前置阅读**：[第 3 章：串口、VCP、LPDMA2+IDLE 与双模协议引擎](./ch03-usart-vcp-lpdma-protocol.md)。

---

## 1. 设计概念 (Design Concepts)

### 1.1 STM32C5A3ZGT6 的三大定时基准梯队

根据官方 `DS15137` 与 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)，在 17 个定时器中，承担“精密时基与触发拍子”的核心梯队如下（具体实例号与复用脚以 `DS15137` / `CubeMX2` 核对）：

1. **基本定时器（Basic Timers, 2×：`TIM6`, `TIM7`）**：
   - 16 位向上计数器，**没有外部 GPIO 引脚**，结构最纯净。
   - **最大价值不是软件定时，而是硬件 `TRGO`（Trigger Output）内部直连！** 每次计数器溢出（Update Event）都会向芯片内部触发总线输出一个零抖动硬件脉冲，直接触发第 6 章的 **ADC 等间隔采样**（如精确 `10.000 kHz`）与第 7 章的 **DAC 波形输出**——完全绕过 CPU 中断，采样抖动低至纳秒级！
2. **32 位 / 16 位通用定时器（General-Purpose Timers：4×32-bit + 4~5×16-bit）**：
   - 将一颗 32 位通用定时器（如 `TIM5`）预分频到 **`1 MHz`（每滴答 = `1 µs`）** 且 `ARR = 0xFFFFFFFF` 自由运行，无需任何中断，即可获得长达 **`4294.96 秒`（约 71.5 分钟）才溢出一次的微秒级硬件秒表**！在测量 FCT 测试项耗时、评估代码执行周期（如第 9 章对比 CORDIC 与软件 `sinf` 耗时）时极其好用。
   - 16 位通用定时器（如 `TIM4`）则常用于 `1 ms` 周期调度节拍或与主从定时器级联产生超长精准门控时间。
3. **低功耗定时器（LPTIM, 1~2×：`LPTIM1` 等）**：
   - 16 位异步定时器，**时钟源可完全脱离主系统 PLL，直接由板载 32.768 kHz LSE（或 LSI）驱动**！
   - 当 MCU 在第 20 章进入 **Stop 深度低功耗睡眠**（144 MHz 主时钟与普通 TIM 全部停摆）时，`LPTIM1` 依然以极低微安电流持续计数，既能定时唤醒 CPU 执行巡检，也能在休眠状态下持续输出低频 PWM 或统计外部脉冲（如水表/电表脉冲计量）！

### 1.2 核心时基与 `ARPE` 预装载公式

在系统定时器时钟 $f_{\text{TIM\_CLK}} = 144\ \text{MHz}$ 下：
$$f_{\text{CNT}} = \frac{f_{\text{TIM\_CLK}}}{\text{PSC} + 1}, \qquad f_{\text{Update}} = \frac{f_{\text{TIM\_CLK}}}{(\text{PSC} + 1) \times (\text{ARR} + 1)}$$
- **例如配置 `TIM6` 为 `10 kHz` 硬件 `TRGO` 拍子**（对齐第 6 章 ADC 采样率）：取 `PSC = 143`（得 $f_{\text{CNT}} = 1\ \text{MHz}$），`ARR = 99`（得 $f_{\text{Update}} = 10,000\ \text{Hz}$，周期精确 `100 µs`）。
- **必须开启 `ARPE`（Auto-Reload Preload Enable）**：动态修改定时周期 `ARR` 时，开启 `ARPE` 可确保新周期在当前周期结束后才平滑切换，避免计数器 `CNT` 突然超过新 `ARR` 导致“跑飞一整圈 65535 拍”的经典 Bug。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发场景
1. **精密仪表等间隔采样拍子器**：电能表、示波器、音频采集卡使用 `TIM6 TRGO` 硬触发 ADC/DAC，确保 FFT 频谱分析的时间间隔绝对均匀，杜绝软件定时器中断抖动造成的频谱泄露。
2. **电池供电 IoT 设备的超低功耗周期唤醒**：无线温湿度记录仪在 99.9% 时间处于 Stop 睡眠态，依靠 `LPTIM1`（32.768 kHz LSE）每 5 秒唤醒一次采集传感器并上报，纽扣电池可续航数年。

### 2.2 PCB 功能测试（FCT / ATE）业务场景
1. **FCT 测试节拍分析与性能剖析（Microsecond Profiler）**：产线单板 FCT 节拍（Cycle Time）每省 0.5 秒就能提升 20% 产能。利用 32 位 `TIM5` 微秒硬件秒表精确统计每一测试步（上电稳定、I2C 探测、ADC 采样、Flash 校验）的真实耗时，精准定位瓶颈并回传 C# 上位机写入报表。
2. **模拟被测板低频心跳与休眠唤醒激励**：利用 `LPTIM1` 输出精准 `1 Hz / 32 Hz` 低频脉冲（`LPTIM1_CH1`）注入被测板外部唤醒脚或 RTC 校验脚，检验 DUT 唤醒电流与低频计数精度。

---

## 3. 原理图 (Schematic)

### 3.1 多梯队定时基准与内部 TRGO / 低功耗协同架构

```mermaid
flowchart LR
    subgraph CLKS["板载双高精度时钟源"]
        HSE["48 MHz HSE -> PLL -> 144 MHz APB TIM 时钟"]
        LSE["32.768 kHz LSE 低速晶振 (PC14/PC15)"]
    end

    subgraph TIMS["STM32C5A3ZGT6 定时基准矩阵"]
        TIM6["TIM6 (16位基本定时器: 10kHz 硬件 TRGO)"]
        TIM5["TIM5 (32位通用定时器: 1MHz 自由运行微秒秒表)"]
        LPTIM1["LPTIM1 (16位低功耗异步定时器: Stop 模式下持续运行)"]
    end

    subgraph TARGETS["片内联动与外部输出"]
        ADC_DAC["片内 ADC1 / DAC1 (第 6~7 章零抖动硬件触发)"]
        PROF["微秒级 FCT 耗时统计与软件定时调度器"]
        LP_OUT["LPTIM1_CH1 精准低频测试脉冲 / Stop 定时唤醒"]
        VCP["LPUART1 VCP (向 C# 上位机上报精确耗时与心跳)"]
    end

    HSE --> TIM6
    HSE --> TIM5
    LSE --> LPTIM1
    TIM6 --> ADC_DAC
    TIM5 --> PROF
    LPTIM1 --> LP_OUT
    PROF --> VCP
    LP_OUT --> VCP
```

### 3.2 基本定时器 `TIM6` 硬件 `TRGO` 零抖动触发路径（ASCII）

```text
  144 MHz TIM_CLK ---> [/ (PSC+1=144)] ---> 1 MHz 计数 ---> [CNT: 0..99 (ARR=99)]
                                                                   |
                                                             溢出 Update Event
                                                              /          \
                                          [内部硬件 TRGO 总线]            [可选 NVIC 中断]
                                                 |
                                                 v
                                  直接触发 ADC1 启动采样 / DAC1 刷新
                                  (全程 0 CPU 指令干预, 抖动 < 10 ns!)
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 电路：`LPTIM1` 低频脉冲隔离输出与示波器观测测试电路

`TIM6` 与 `TIM5` 均为纯内部使用（零外接连线）；如需将 `LPTIM1_CH1` 的精准低频脉冲（例如 `1 Hz` 或 `1024 Hz`）引出供给被测板（DUT）或接示波器校准晶振精度，推荐串联阻尼电阻与 ESD 保护后输出：

```text
 MCU LPTIM1_CH1 o---[R1: 220Ω]---+---o 测试输出端子 / 示波器探头 / DUT 唤醒脚
                                 |
                           [PESD3V3 TVS]
                                 |
                                GND (共地)
```
- **为什么串 `220 Ω`？** 防止测试探头意外短地烧毁引脚（限流 $3.3\text{ V}/220\ \Omega = 15\ \text{mA}$），且对低频方波（$\le 32.768\ \text{kHz}$）边沿几乎无影响。

### 4.2 NUCLEO-C5A3ZG 定时基准与时钟引脚表

| 定时器 / 时钟 | 信号名 | MCU 引脚 | 核实状态 / 说明 |
| :--- | :--- | :--- | :--- |
| **板载 HSE (48 MHz)** | `OSC_IN` / `OSC_OUT` | `PH0` / `PH1` | **已核实 (UM3616)**；永久保留，驱动 144 MHz 主 PLL 与 `TIM5/TIM6` |
| **板载 LSE (32.768 kHz)** | `OSC32_IN` / `OSC32_OUT` | `PC14` / `PC15` | **已核实 (UM3616)**；永久保留，驱动 `LPTIM1` 与第 19 章 `RTC` |
| **`TIM6` (10 kHz TRGO)** | 内部触发源 | 无外部引脚 | 内部直连 ADC/DAC 触发矩阵 |
| **`TIM5` (1 MHz 微秒秒表)** | 自由运行计数器 | 无外部引脚 | 32 位向上计数，零溢出中断开销 |
| **`LPTIM1` (低功耗脉冲)** | `LPTIM1_CH1`（可选输出） | 具体引脚依封装 | `[具体 AF 复用引脚与 Morpho 排针请以官方 DS15137 / UM3616 / CubeMX2 核对]` |
| **心跳可视化指示** | `LD1` (`PA5`, 高有效) | `PA5` | **已核实 (UM3616)**；由 `LPTIM1` 1 Hz 周期翻转直观验证 LSE 精度 |

### 4.3 硬件物料来源表（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与型号 | 关键规格 / 采购关键词 / 工艺要点 | 参考价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **NUCLEO-C5A3ZG 开发板 + USB-C 线** | 板载已焊接高精度 48 MHz HSE 与 32.768 kHz LSE，**零外接件即可完成核心定时基准与微秒剖析实验** | 已有 / ~¥220 |
| 2 | **`[外购成品模块]`** | **24 MHz 逻辑分析仪 或 50 MHz 示波器** | 用于实测 `LPTIM1_CH1` 1 Hz / 1024 Hz 脉冲与 `TIM6` 翻转测试脚的精确周期与抖动；关键词：`24MHz 逻辑分析仪` | ¥40（已有） |
| 3 | **`[自制电路/夹具]`** | **通用信号阻尼输出与探测引出排针（复用第 1 章保护小板）** | **自制工艺详述见下方**：在洞洞板保护小板上预留 2 路 `220 Ω + PESD3V3` 通用测试输出口，便于示波器安全夹持而不误碰相邻 Morpho 针脚 | 复用第 1 章（新增约 ¥2） |

> **`[自制电路/夹具]` 制作与上电前自检说明（防短接示波器探测引出端子）**：
> 1. **制作方法**：直接在第 1 章自制洞洞板空余区域焊 2 组 `220 Ω (0805/直插)` + `PESD3V3` TVS，外侧焊带塑料护套的测试钩环（Test Point Loop，红色为信号、黑色为 GND），极大降低示波器探头夹持 NUCLEO 密集排针时手滑短接 5V/3.3V 的风险。
> 2. **接入开发板前自检**：万用表测输入排针与输出钩环间电阻严格等于 **`220 Ω ± 2%`**，输出钩环对 `GND` 电阻 **`> 1 MΩ`** 无短路。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2 配置清单

| 定时器 | 工作模式 | 关键参数 | 工程目的 |
| :--- | :--- | :--- | :--- |
| **`TIM6`** | Basic Timer, Activated | `PSC = 143`, `ARR = 99`, `Auto-Reload Preload = Enable`, **`Master TRGO = Update Event`** | 产生精确 **`10.000 kHz`** (`100 µs`) 硬件触发信号，直接衔接第 6 章 ADC |
| **`TIM5`** | 32-bit Internal Clock | `PSC = 143` ($1\ \text{MHz}$), `ARR = 0xFFFFFFFF`, `Counter Mode = Up` | 全局 `1 µs` 硬件自由秒表（71.5 分钟无溢出），不开中断 |
| **`LPTIM1`** | Count Internal Clock (`LSE = 32.768 kHz`) | `Clock Prescaler = /32` ($1024\ \text{Hz}$), `Period = 1023` (1 Hz), NVIC Enable (Prio=6) | LSE 精准 1 Hz 异步节拍，Stop 模式下仍持续运行并可唤醒 MCU |

### 5.2 核心 C 代码实现（STM32CubeC5 HAL2 风格）

```c
/* drv_timebase.h / drv_timebase.c - 32位微秒秒表 + TIM6 10kHz TRGO + LPTIM1 LSE心跳 */
#include <stdint.h>
#include <stdbool.h>
#include "stm32c5xx_hal.h"
#include "bsp_gpio.h"

extern hal_tim_handle_t   htim5;    /* 32位 1MHz 微秒自由计数器 */
extern hal_tim_handle_t   htim6;    /* 16位 10kHz TRGO 基本定时器 */
extern hal_lptim_handle_t hlptim1;  /* 32.768kHz LSE 1Hz 低功耗定时器 */

static volatile uint32_t s_lptim_sec_ticks = 0U;

void Drv_Timebase_Init(void)
{
    /* 1. 启动 32 位微秒硬件秒表（无中断开销） */
    (void)HAL_TIM_Base_Start(&htim5);

    /* 2. 启动 TIM6 10kHz 硬件 TRGO 触发器 */
    (void)HAL_TIM_Base_Start(&htim6);

    /* 3. 启动 LPTIM1 (1024Hz / 1024 = 1Hz 精确 LSE 秒中断) */
    (void)HAL_LPTIM_TimeOut_Start_IT(&hlptim1, 1023U, 512U);
}

/* 读取当前 32 位微秒时间戳（单条寄存器读取，< 50 ns！） */
uint32_t Drv_GetMicros(void)
{
    return LL_TIM_GetCounter(TIM5);
}

/* 安全计算两次微秒时间戳之差（无符号减法自动免疫 32 位回绕） */
uint32_t Drv_ElapsedMicros(uint32_t start_us)
{
    return (uint32_t)(LL_TIM_GetCounter(TIM5) - start_us);
}

/* 非阻塞高精度微秒忙等（仅用于 I2C/1-Wire 等极短 <100us 硬件时序建立） */
void Drv_DelayMicros(uint32_t us)
{
    uint32_t t0 = Drv_GetMicros();
    while ((uint32_t)(LL_TIM_GetCounter(TIM5) - t0) < us) {
        /* wait */
    }
}

/* 动态调整 TIM6 TRGO 触发频率 (100Hz ~ 100kHz)，开启 ARPE 无毛刺切换 */
bool Drv_Tim6_SetTriggerFreq(uint32_t freq_hz)
{
    if (freq_hz < 100U || freq_hz > 100000U) {
        return false;
    }
    /* f_CNT = 1 MHz (PSC=143) -> ARR = (1,000,000 / freq_hz) - 1 */
    uint32_t arr = (1000000U / freq_hz) - 1U;
    LL_TIM_SetAutoReload(TIM6, arr);
    return true;
}

uint32_t Drv_Lptim_GetSeconds(void)
{
    return s_lptim_sec_ticks;
}

/* HAL2 LPTIM1 周期溢出回调（每秒由 32.768kHz LSE 精准触发一次） */
void HAL_LPTIM_AutoReloadMatchCallback(hal_lptim_handle_t *hlptim)
{
    if (hlptim == &hlptim1) {
        s_lptim_sec_ticks++;
        BSP_LED_Toggle(BSP_LED_PASS); /* LD1 精确 0.5Hz (亮1秒灭1秒) */
    }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

在统一 FCT 协议的 `TIM` 域扩展定时基准查询与动态触发调频指令：

### 6.1 SCPI 与 Binary 帧定义

| 模式 | 指令 / `CMD_ID` | 说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `TIM:US?` | 读取 `TIM5` 32 位硬件微秒计数与 `LPTIM1` 累计秒数 | `OK US=12548320,LP_SEC=12` |
| **SCPI** | `TIM:TRGO TIM6 10000` | 动态设定 `TIM6` 硬件 `TRGO` 频率（`100~100000 Hz`） | `OK` / `ERR 0x0004 ERR_INVALID_ARG` |
| **Binary** | `0x0204` (`GET_TIMEBASE`) | 返回 `[status: u16] [tim5_us: u32 LE] [lptim_sec: u32 LE]` | 10 字节固定响应 |

### 6.2 C# / .NET 8+ 晶振漂移与微秒精度校核程序（`Ch04TimebaseTest.cs`）

通过 C# 高精度 `Stopwatch` 与 MCU `TIM5`/`LPTIM1` 对比 5 秒区间，即可自动检验板载 48 MHz HSE 与 32.768 kHz LSE 是否正常起振且时钟树配置无倍频偏差！

```csharp
// Ch04TimebaseTest.cs - C# / .NET 8+ 检验 TIM5 微秒秒表与 LPTIM1 LSE 精度
using System.Buffers.Binary;
using System.Diagnostics;
using FctHost;

namespace FctTests;

public static class Ch04TimebaseTest
{
    public static async Task RunAsync(string comPort = "COM3")
    {
        using var cli = new FctClient(comPort, 115200);

        // 1. 测试动态配置 TIM6 TRGO = 10 kHz
        string trgoResp = await cli.SendScpiAsync("TIM:TRGO TIM6 10000");
        if (trgoResp != "OK") throw new InvalidOperationException($"TIM6 设置失败: {trgoResp}");

        // 2. 读取起始时间快照 (Binary 0x0204)
        var (us1, sec1) = await ReadTimebaseAsync(cli);
        var sw = Stopwatch.StartNew();
        await Task.Delay(5000);
        var (us2, sec2) = await ReadTimebaseAsync(cli);
        sw.Stop();

        double pcMs = sw.Elapsed.TotalMilliseconds;
        double mcuMs = (uint)(us2 - us1) / 1000.0;
        double errPct = Math.Abs(mcuMs - pcMs) / pcMs * 100.0;

        Console.WriteLine($"PC 耗时 = {pcMs:F2} ms | MCU TIM5 = {mcuMs:F2} ms (误差 {errPct:F3}%) | LPTIM1 增量 = {sec2 - sec1} s");
        if (errPct > 0.5 || (sec2 - sec1) < 4 || (sec2 - sec1) > 6)
            throw new InvalidOperationException("时钟树分频或 LSE 起振异常！");

        Console.WriteLine("[PASS] HSE 144MHz -> TIM5 微秒时基与 LSE 32.768kHz -> LPTIM1 校验全部通过！");
    }

    private static async Task<(uint Us, uint LpSec)> ReadTimebaseAsync(FctClient cli)
    {
        var resp = await cli.SendBinaryAsync(0x0204);
        if (resp.StatusCode != 0x0000 || resp.Body.Length < 8)
            throw new InvalidOperationException($"读取时基失败: 0x{resp.StatusCode:X4}");
        uint us = BinaryPrimitives.ReadUInt32LittleEndian(resp.Body.AsSpan(0, 4));
        uint lpSec = BinaryPrimitives.ReadUInt32LittleEndian(resp.Body.AsSpan(4, 4));
        return (us, lpSec);
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 示波器 / 逻辑分析仪观测要点
- **核验时钟树无倍频错误**：如果 `Ch04TimebaseTest` 发现 MCU 耗时刚好是 PC 的 **2 倍** 或 **0.5 倍**，几乎 100% 是 APB 定时器倍频器（×2）计算错位！打开 CubeMX2 `Clock Configuration` 核对对应 APB 的 `Timer Clocks` 真实数值并据此修正 `PSC`。
- **LSE 起振核验**：若 `LPTIM1` 计数器纹丝不动，在 CubeIDE `SFRs` 查看 `RCC->BDCR` 的 `LSERDY` 位是否置 1，确认已在 `Clock Configuration` 中将 `LPTIM1` 时钟源由默认 `PCLK` 切换为 **`LSE`**！

### 7.2 常见坑与故障排查表

| 故障现象 | 可能根因 | 排查与修复方案 |
| :--- | :--- | :--- |
| **`TIM5` 微秒计数比真实快 1 倍或慢 1 倍** | `PSC` 误按 HCLK 算，未核对所在 APB 的 `Timer Clocks` 频率 | 对照 CubeMX2 时钟树，若时钟为 144 MHz 则 `PSC = 143`（`f / (PSC+1) = 1 MHz`） |
| **`LPTIM1` 启动后完全不进中断** | ① 未将 `LPTIM1` 独立时钟源选为 `LSE`；② 忘记开 `LSE` 晶振或忘记开 `LPTIM1` NVIC | 在 CubeMX2 `RCC` 启用 `LSE (Crystal)`，在时钟树选 `LPTIM1 -> LSE`，开 NVIC |
| **动态改小 `TIM6 ARR` 后突然卡顿几十毫秒才触发一次** | 未开启 `ARPE` 预装载，`CNT` 已经大于新 `ARR`，不得不一路数到 65535 才回绕 | 在 CubeMX2 中勾选 `Auto-Reload Preload = Enable` |
| **在微秒延时 `Drv_DelayMicros()` 中误用 `>` 判断导致 71 分钟回绕卡死** | 未用无符号减法 `(uint32_t)(now - t0) < us` | 始终使用无符号模运算差值，天然免疫 32 位计数器溢出回绕 |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

### 步骤 1：CubeMX2 配置
1. 在第 3 章工程基础上，于 `RCC` 启用 `LSE (Crystal/Ceramic Resonator)`；在 `Clock Configuration` 将 `LPTIM1` 时钟源切换至 `LSE (32.768 kHz)`。
2. 按第 5.1 节配置 `TIM5`（1 MHz, 32-bit）、`TIM6`（10 kHz, `TRGO = Update Event`, `ARPE = Enable`）、`LPTIM1`（`/32`, `Period = 1023`, 开 NVIC）。生成代码。

### 步骤 2：集成代码与烧录
1. 加入 `drv_timebase.c`，在 `fct_proto_engine.c` 中注册 `TIM:US?`、`TIM:TRGO` 及 Binary `0x0204`。
2. 在 `main.c` 初始化阶段调用 `Drv_Timebase_Init();`，编译烧录。

### 步骤 3：Pass / Fail 验收标准

| 测试用例 | 执行方法 | 验收标准（PASS） |
| :--- | :--- | :--- |
| **TC4-01 LSE 精确心跳** | 观察板载 `LD1` 绿灯 | 严格亮 1 秒、灭 1 秒（1 Hz 翻转），与手机秒表对比 60 秒无明显偏移 |
| **TC4-02 C# 5 秒双时基核验** | 运行 `Ch04TimebaseTest.RunAsync("COMx")` | `TIM5` 相对 PC 误差 `< 0.5%`，`LPTIM1` 增量精准为 `5 s`（±1 s 采样对齐） |
| **TC4-03 动态调频无毛刺** | 连续下发 `TIM:TRGO TIM6 1000` → `TIM:TRGO TIM6 10000` | 均返回 `OK`，系统零卡顿 |

---

## 9. 总结 (Summary)

### 核心收获
- 掌握了 STM32C5A3ZGT6 的三大定时基准组件：**`TIM6` 零抖动硬件 `TRGO`**、**`TIM5` 32 位零开销微秒秒表** 与 **`LPTIM1` 32.768 kHz LSE 低功耗异步定时**。
- 学会了通过 C#/.NET `Stopwatch` 跨端标定 MCU 晶振时钟树是否精准起振与分频无误。

### 自检清单
- [ ] 我已掌握 `f = f_CLK / ((PSC+1)*(ARR+1))` 及 `ARPE` 预装载防跑飞原理。
- [ ] 我已成功跑通 `Ch04TimebaseTest`，确认板载 48 MHz HSE 与 32.768 kHz LSE 均正常工作。
- [ ] 我理解为什么第 6 章 ADC 等间隔采样必须由 `TIM6 TRGO` 硬触发而不是在 `while(1)` 里写软件延时。

### 通往下一章与阶段二实战
基础时基与内部触发已经就位，下一章将释放 STM32 定时器的终极威力——**[第 5 章：高级电机互补 PWM/死区/刹车、32 位输入捕获测频与正交编码器](./ch05-timers-pwm-ic-encoder.md)**！本章的 `TIM6 TRGO` 与 `LPTIM1` 还将直接服务于 **[第 6 章 ADC](../stage1-single-modules/ch06-adc-lpdma-awd.md)**、**[第 20 章低功耗](../stage1-single-modules/ch20-low-power-modes-idd.md)** 以及 **[系统 1](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)** / **[系统 4](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)**。
