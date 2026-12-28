# 第 7 章：12-bit DAC 精密直流基准与波形激励

> **前置依赖**：请先确认已核对 [硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [第 6 章：ADC、LPDMA 双缓冲与 AWD](./ch06-adc-lpdma-awd.md)。
>
> **硬件架构红线声明（DS15137 核实）**：STM32C5A3ZGT6 内置 **1 × 12-bit DAC**（带片内输出缓冲器，但**片内无独立通用 OPAMP**）。片内输出缓冲虽然能降低输出阻抗，但其线性输出摆幅在靠近 `0 V` 与 $V_{DDA}$ 约 `0.2 V` 处存在非线性死区，且驱动电流极小（推荐负载电阻 $\ge 5\text{ k}\Omega$、容性负载 $\le 50\text{ pF}$）。在真实 FCT 程控电子负载、音频/传感器激励与长线输出场景中，**必须通过外置轨到轨精密运放（如 OPA2376 / LMV358）进行电压跟随缓冲或比例放大**。

---

## 1. 设计概念

数模转换器（DAC）负责将数字量精准还原为连续模拟电压。在电子产品研发与 PCB FCT 测试中，DAC 承担两大核心职责：**高精度直流设定源（Setpoint）**与**可控交流激励波形发生器（Excitation）**。

1. **12-bit DAC 输出特性与数据对齐**
   - 满量程码值 `0 ~ 4095`（12-bit 右对齐 `DAC_ALIGN_12B_R`），理论输出电压：
     $$V_{DAC} = V_{DDA} \times \frac{\text{DHR12R}}{4095}$$
   - 在 $V_{DDA} = 3.300\text{ V}$ 下，最小步进 $1\text{ LSB} \approx 0.806\text{ mV}$。
   - **输出缓冲器（Output Buffer）的取舍**：
     - **使能片内缓冲**：输出阻抗低（几 $\text{k}\Omega$ 级），适合直连一般 ADC 环回或高阻运放，但 `0 ~ 0.2 V` 和 `3.1 ~ 3.3 V` 存在轨边饱和非线性；
     - **关闭片内缓冲 + 外置高精度轨到轨运放跟随（推荐用于 0 V 起调电子负载）**：DAC 输出直连高输入阻抗的 `OPA2376` 同相端，既可获得真正低至 `< 5 mV` 的零点精度，又能提供 $\pm 30\text{ mA}$ 强驱动能力，隔绝后级功率电路对 MCU 引脚的冲击。
2. **定时器触发（TIM7 TRGO）+ LPDMA1 零 CPU 波形发生器**
   - 若靠软件 `for` 循环写 DAC 寄存器，不仅会被中断打断造成波形相位抖动（Jitter），还会耗尽 CPU。
   - 最佳实践是：**在 SRAM 预建一个周期的波形查找表（LUT，如 $N = 128$ 点正弦波/三角波/阶跃波）→ `TIM7` 按精准频率发出 `TRGO` 硬件触发脉冲 → `DAC` 每次受触发自动向 `LPDMA1` 发起搬运请求 → `LPDMA1` 循环链表无休止地将 LUT 推送至 `DAC_DHR12R`**。
   - 输出波形基频严格由定时器触发频率 $f_{\text{trig}}$ 与点数 $N$ 决定：
     $$f_{\text{wave}} = \frac{f_{\text{trig}}}{N}$$
3. **重构低通滤波器（Reconstruction Filter）**
   - DAC 输出本质上是“零阶保持（ZOH）”阶梯波，会在采样率 $f_{\text{trig}}$ 及其倍频处产生高频镜像谐波。在 DAC 后端加一阶或二阶 RC/有源低通滤波（截止频率 $f_c \approx 5 f_{\text{wave}} \sim \frac{1}{10} f_{\text{trig}}$），即可将阶梯波平滑为纯净正弦波。

---

## 2. 使用场景

| 典型应用场景 | 核心技术组合 | 工程价值 |
| :--- | :--- | :--- |
| **程控恒流电子负载基准源（Sys01 核心）** | `DAC` 直流输出 + 外置 `OPA2376` 缓冲 + 功率 MOSFET（`IRFP250N`）闭环 | 通过上位机一条 SCPI 指令精确设定 `0.00 A ~ 3.00 A` 恒流拉载，测试 DUT 电源带载能力 |
| **COMP1 动态过流保护门限（Ch08 联动）** | `DAC` 内部直连 `COMP1` 反相端（无需占用额外外部跳线） | 运行时软件动态调整硬件过流急停阈值，适配不同功率规格的被测板 |
| **被测板（DUT）ADC/音频链路线性度激励** | `TIM7 TRGO + LPDMA1 + DAC` 输出 1 kHz 精准正弦波或 0~3 V 斜坡扫描波 | 替代昂贵台式函数信号发生器，自动完成 DUT 模拟前端增益、偏置与 THD 产线筛查 |
| **电源动态负载阶跃响应测试** | `LPDMA1 + DAC` 输出 100 Hz 方波基准（0.2 A ↔ 1.5 A 切换） | 联动 Ch06 ADC 捕获 DUT 电源在突加/突卸负载瞬间的下冲（Undershoot）与恢复时间 |

---

## 3. 原理图

```mermaid
flowchart LR
    subgraph MCU["STM32C5A3ZGT6 (144 MHz)"]
        CMD["SCPI / Binary 指令解析 (DC / Sine / Step)"]
        LUT["SRAM 波形查找表 (128 点 uint16_t)"]
        TIM7["TIM7 TRGO 硬件定时触发"]
        DMA["LPDMA1_CH1 循环链表搬运"]
        DAC1["12-bit DAC (DHR12R)"]
        ADC_FB["ADC1 自环回通道 (Ch06 闭环校准)"]
        COMP_REF["内部路由 -> COMP1 门限 (Ch08)"]
    end

    subgraph EXT["外置缓冲与功率级 (弥补无片内 OPAMP)"]
        LPF["RC 重构低通滤波器 (1k + 10nF)"]
        OPAMP["外置轨到轨运放 OPA2376 / LMV358"]
        LOAD["自制 MOSFET 恒流负载级 / DUT 激励端口"]
    end

    HOST["C# / .NET 8+ 上位机 (设定值与扫频校验)"]

    HOST <--> CMD
    CMD -->|"DC 模式直接写 / 波形模式生成 LUT"| LUT
    CMD -->|"调频"| TIM7
    TIM7 -->|"TRGO"| DAC1
    LUT --> DMA
    DMA -->|"硬件 DMA 请求"| DAC1
    DAC1 --> COMP_REF
    DAC1 --> LPF
    LPF --> OPAMP
    OPAMP --> LOAD
    OPAMP -.->|"环回校验"| ADC_FB
```

---

## 4. 电路图

### 4.1 DAC 重构滤波 + 外置轨到轨运放缓冲 + 程控恒流设定电路（ASCII）

```text
                       +5V (外接低噪电源, 勿用有纹波负载电源)
                        |
                      [100nF] 退耦
                        |
MCU DAC1_OUT1 (PA4) ----+---[R1 1.0k]---+---[3 (+)]
                                        |    |\
                                       [C1]  | \  OPA2376 / LMV358
                                      10nF   |  \__[1 OUT]---+---> V_BUF_OUT (低阻波形/基准输出)
                                        |    |  /            |     (或直连电子负载控制端)
                                       AGND  | /             |
                                        +---[2 (-)]----------+ (单位增益电压跟随)
                                        |
                       (如需 0~3.3V -> 0~6.6V 2倍放大,
                        在 OUT->IN(-) 接 10k, IN(-)->GND 接 10k)


附：连接至电子负载恒流闭环示意（用于 Sys01 与本章直流基准验证）：

V_BUF_OUT (0~0.30V) ---[R2 10k]---(+)
                                   |\   U1B (OPA2376 第二路)
                                   | \___[R3 47R]---> Gate (IRFP250N 功率 MOSFET)
                          +-------(-)                  | Drain <--- DUT_VBUS (+)
                          |        |                   | Source
                          |   [C2 220pF 跨接 OUT-IN(-)] +---[R_shunt 0.1R 5W]--- PGND
                          |                            |
                          +---[R4 1k Kelvin 采样线]----+ (I_load = V_BUF_OUT / 0.1R)
```

### 4.2 关键硬件参数计算

1. **重构低通滤波器设计**：
   - 假设生成 `1 kHz` 正弦波，LUT 点数 $N = 128$，则 `TIM7` 触发频率 $f_{\text{trig}} = 128\text{ kHz}$。
   - 取 $R_1 = 1.0\text{ k}\Omega$、$C_1 = 10\text{ nF}$（C0G/NP0），一阶截止频率：
     $$f_c = \frac{1}{2\pi R_1 C_1} = \frac{1}{2\pi \times 1000 \times 10^{-8}} \approx 15.9\text{ kHz}$$
   - 在 `1 kHz` 基频处幅值衰减仅 $-0.017\text{ dB}$（误差 $< 0.2\%$），而在 `128 kHz` 采样阶梯频率处衰减达 $-18.2\text{ dB}$，示波器可看到极其光滑的正弦波。
2. **闭环恒流设定换算（电子负载应用）**：
   - 当 $R_{\text{shunt}} = 0.100\ \Omega$ 且 DAC 经 10:1 衰减或直接输出 `0.000 ~ 0.300 V` 时：
     $$I_{\text{set}} = \frac{V_{\text{set}}}{R_{\text{shunt}}}$$
   - 为充分利用 12-bit DAC 的全部 4096 级分辨率（避免仅用低 370 码造成步进粗糙），工程中常在 DAC 输出端加一组 **10:1 精密衰减电阻**（DAC 满量程 `0~3.00 V` 对应运放同相端 `0~0.300 V`），此时每 1 LSB 电流分辨率高达：
     $$\Delta I_{\text{LSB}} = \frac{3.00\text{ V} / 10}{4095 \times 0.1\ \Omega} \approx 0.73\text{ mA}$$
3. **两点线性校准公式（消除失调与增益误差）**：
   - 分别输出码值 $D_1 = 500$ 与 $D_2 = 3500$，用四位半万用表测得实测电压 $V_1, V_2$，计算真实斜率与截距：
     $$k = \frac{V_2 - V_1}{D_2 - D_1}, \qquad b = V_1 - k \cdot D_1, \qquad D_{\text{target}} = \text{round}\!\left(\frac{V_{\text{target}} - b}{k}\right)$$

### 4.3 核实引脚分配表

| 逻辑信号 | MCU 引脚 | 复用外设 | 冲突避让与核对说明 |
| :--- | :--- | :--- | :--- |
| `DAC1_OUT1` | `PA4` | `DAC1` 输出通道 1 `[请以官方 DS15137 引脚表核对]` | 设为模拟模式（无上下拉）；未与 RMII/SWD/LD1 冲突 |
| `ADC_LOOP_IN` | `PA0` | `ADC1` 环回检测通道 | 将 `V_BUF_OUT` 环回接至 `PA0` 实现无仪表闭环自检 |
| `VCP_TX / RX` | 板载 ST-LINK VCP | `LPUART1` / 备用 USART | 与 C# 上位机通信 `[焊桥以 UM3616 核对]` |
| `STAT_LED` | `PG2` (`LD3`) | GPIO 输出（**低电平点亮**） | 波形运行指示灯（已核实） |

### 4.4 本章硬件物料清单（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与推荐型号 | 规格参数 / 采购关键词 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **OPA2376 / LMV358 双路轨到轨运放模块** | 供电 3.3~5.5 V，低失调（OPA2376 典型 $5\ \mu\text{V}$），弥补 C5A3 无片内 OPAMP；关键词：`OPA2376 运放模块` / `LMV358 模块` | ¥15 |
| 2 | **`[外购成品模块]`** | **基础阻容套件** | `1.0 kΩ` / `10 kΩ` 1% 金属膜电阻、`10 nF` C0G 电容、`220 pF` 补偿电容 | 已有 / 散件 |
| 3 | **`[外购成品模块]`** | **双通道示波器 + 四位半万用表** | 观测 1 kHz 波形光滑度、THD 与直流线性度校准 | 已有 / 公用仪表 |
| 4 | **`[自制电路/夹具]`** | **DAC 重构滤波与 10:1 精密衰减缓冲小板** | **自制详情见下方 4.5 节**（洞洞板焊接 RC 重构滤网 + 运放插座 + 可切换 1:1 / 10:1 跳线） | ~¥12（散件） |

### 4.5 `[自制电路/夹具]` 制作与上电前自检工艺

1. **洞洞板/PCB 制作**：在 `5×7 cm` 双面洞洞板上焊装 8-pin IC 插座（便于直接插拔测试 LMV358 或 SOP8-to-DIP8 转接的 OPA2376）。输入侧布置 `1.0 kΩ + 10 nF C0G` 低通滤网；运放供电脚 `VCC` 紧贴引脚并联 `100 nF + 10 µF` 退耦电容。可选增加一颗 3-pin 跳线帽，用于切换“1:1 波形直通模式（0~3.3 V）”与“10:1 精密电子负载基准模式（0~0.33 V）”。
2. **焊接与抗干扰要点**：运放反相端 `IN(-)` 走线必须尽可能短（$< 1\text{ cm}$），避免引入寄生电容导致单位增益跟随器自激振荡；若使用杜邦线接示波器探头，建议在运放输出端串联一颗 `47 Ω` 隔离电阻，防止长线容性负载引起振铃。
3. **接入 NUCLEO-C5A3ZG 前上电自检（必做）**：
   - 仅给运放小板通 `5.0 V` 电源（不接开发板），输入端短接到 `GND`，万用表测输出端应 `< 10 mV`（LMV358）或 `< 1 mV`（OPA2376）；
   - 输入端接 `1.500 V`（可用电位器或干电池），测输出端在 1:1 模式下等于 `1.500 V ± 2 mV`，10:1 模式下等于 `0.150 V ± 2 mV`；
   - 示波器 AC 耦合观察输出端无高频自激正弦波（$> 100\text{ kHz}$ 杂波），确认正常后再接入 NUCLEO-C5A3ZG `PA4`。

---

## 5. 单片机 FW 开发（C 语言 / STM32CubeC5 HAL2 + LPDMA1）

### 5.1 接口定义（`app_dac.h`）

```c
#ifndef APP_DAC_H
#define APP_DAC_H

#include "stm32c5xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

#define DAC_LUT_LEN         128U
#define DAC_TIMER_CLK_HZ    144000000UL /* 144 MHz APB 定时器时钟（以 CubeMX2 时钟树核对） */

typedef enum {
    DAC_WAVE_DC = 0,
    DAC_WAVE_SINE,
    DAC_WAVE_TRIANGLE,
    DAC_WAVE_SQUARE_STEP
} app_dac_wave_t;

void App_DAC_Init(void);
void App_DAC_SetCalibration(float slope_v_per_lsb, float offset_v);
bool App_DAC_SetDcVoltage(float target_v);
bool App_DAC_StartWaveform(app_dac_wave_t type, float freq_hz, float v_low, float v_high);
void App_DAC_StopWaveform(void);

#endif /* APP_DAC_H */
```

### 5.2 DAC 直流校准 + TIM7 触发 LPDMA1 波形发生器实现（`app_dac.c`）

```c
#include "app_dac.h"
#include <math.h>

#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif

static uint16_t s_dac_lut[DAC_LUT_LEN] __attribute__((aligned(4)));
static float s_cal_slope  = 3.300f / 4095.0f; /* 默认理想斜率 */
static float s_cal_offset = 0.000f;           /* 默认零偏 */
static bool  s_dma_running = false;

extern hal_dac_handle_t hdac1;
extern hal_tim_handle_t htim7;

static uint16_t dac_volt_to_code(float v)
{
    if (v < 0.0f) v = 0.0f;
    if (v > 3.3f) v = 3.3f;
    float code_f = (v - s_cal_offset) / s_cal_slope;
    if (code_f < 0.0f) code_f = 0.0f;
    if (code_f > 4095.0f) code_f = 4095.0f;
    return (uint16_t)(code_f + 0.5f);
}

void App_DAC_Init(void)
{
    /* 默认上电输出安全 0 V，防止直接拉载 DUT */
    (void)HAL_DAC_StartChannel(&hdac1, HAL_DAC_CHANNEL_1);
    (void)HAL_DAC_SetChannelData(&hdac1, HAL_DAC_CHANNEL_1, 0U);
}

void App_DAC_SetCalibration(float slope_v_per_lsb, float offset_v)
{
    if (slope_v_per_lsb > 0.0005f && slope_v_per_lsb < 0.0012f) {
        s_cal_slope  = slope_v_per_lsb;
        s_cal_offset = offset_v;
    }
}

void App_DAC_StopWaveform(void)
{
    if (s_dma_running) {
        (void)HAL_TIM_Stop(&htim7);
        (void)HAL_DAC_StopChannel_DMA(&hdac1, HAL_DAC_CHANNEL_1);
        s_dma_running = false;
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_2, HAL_GPIO_PIN_SET); /* LD3 熄灭 */
    }
}

bool App_DAC_SetDcVoltage(float target_v)
{
    if (target_v < 0.0f || target_v > 3.30f) {
        return false;
    }
    App_DAC_StopWaveform();
    /* 切换为软件触发或无触发直写模式（以 CubeMX2 配置一致） */
    (void)HAL_DAC_StartChannel(&hdac1, HAL_DAC_CHANNEL_1);
    (void)HAL_DAC_SetChannelData(&hdac1, HAL_DAC_CHANNEL_1, dac_volt_to_code(target_v));
    return true;
}

bool App_DAC_StartWaveform(app_dac_wave_t type, float freq_hz, float v_low, float v_high)
{
    /* 限制频率在 1 Hz ~ 5 kHz（5kHz * 128 = 640 kHz 触发率，留足建立时间余量） */
    if (freq_hz < 1.0f || freq_hz > 5000.0f || v_low < 0.0f || v_high > 3.30f || v_high <= v_low) {
        return false;
    }

    App_DAC_StopWaveform();

    /* 1. 构造一周期 128 点查找表 */
    float mid = 0.5f * (v_high + v_low);
    float amp = 0.5f * (v_high - v_low);
    for (uint32_t i = 0U; i < DAC_LUT_LEN; i++) {
        float phase = (float)i / (float)DAC_LUT_LEN;
        float v = mid;
        switch (type) {
            case DAC_WAVE_SINE:
                v = mid + amp * sinf((float)(2.0 * M_PI) * phase);
                break;
            case DAC_WAVE_TRIANGLE:
                v = (phase < 0.5f)
                    ? (v_low + (v_high - v_low) * (2.0f * phase))
                    : (v_high - (v_high - v_low) * (2.0f * (phase - 0.5f)));
                break;
            case DAC_WAVE_SQUARE_STEP:
                v = (phase < 0.5f) ? v_low : v_high;
                break;
            default:
                v = v_low;
                break;
        }
        s_dac_lut[i] = dac_volt_to_code(v);
    }

    /* 2. 动态重算 TIM7 ARR，使触发率 f_trig = freq_hz * DAC_LUT_LEN */
    uint32_t trig_hz = (uint32_t)(freq_hz * (float)DAC_LUT_LEN + 0.5f);
    uint32_t arr = (DAC_TIMER_CLK_HZ / trig_hz);
    if (arr < 10U) arr = 10U;
    uint32_t psc = 0U;
    while (arr > 65535U) {
        psc = (psc + 1U) * 2U - 1U;
        arr = (DAC_TIMER_CLK_HZ / ((psc + 1U) * trig_hz));
    }
    (void)HAL_TIM_SetPrescaler(&htim7, psc);
    (void)HAL_TIM_SetAutoReload(&htim7, arr - 1U);

    /* 3. 启动 LPDMA1 循环搬运至 DAC1，再开启 TIM7 TRGO 触发 */
    (void)HAL_DAC_StartChannel_DMA(&hdac1, HAL_DAC_CHANNEL_1,
                                   (const uint32_t *)s_dac_lut, DAC_LUT_LEN);
    (void)HAL_TIM_Start(&htim7);
    s_dma_running = true;
    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_2, HAL_GPIO_PIN_RESET); /* LD3 低电平点亮 */
    return true;
}
```

---

## 6. 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机）

### 6.1 本章指令集定义

1. **模式 A：类 SCPI ASCII 文本指令**

| 指令 | 响应示例 | 说明 |
| :--- | :--- | :--- |
| `DAC:SET 1 1.650` | `OK V=1.650V,CODE=2048` | 输出精密直流电压（自动停止正在运行的波形 DMA） |
| `DAC:WAVE SINE 1000 0.30 2.90` | `OK WAVE=SINE,FREQ=1000Hz` | 启动 1 kHz、0.30 V ~ 2.90 V 硬件定时正弦激励 |
| `DAC:WAVE STEP 100 0.20 1.50` | `OK WAVE=STEP,FREQ=100Hz` | 启动 100 Hz 动态阶跃激励（用于电源瞬态响应测试） |
| `DAC:STOP` | `OK` | 停止波形并将输出归零至安全 `0.000 V` |
| `DAC:CAL 0.0008059 0.0012` | `OK` | 注入两点标定后的斜率与零偏（可写入 Ch14 数据 Flash） |

2. **模式 B：Binary TLV 指令（`CMD_ID = 0x0303 SET_DAC`）**
   - 请求负载（Little-Endian，共 14 字节）：
     - `0`: `mode` (`0=DC`, `1=SINE`, `2=TRI`, `3=STEP`)
     - `1`: `reserved` (`0`)
     - `2..5`: `freq_hz` (`float32`)
     - `6..9`: `v_low` (`float32`, DC 模式下为目标电压)
     - `10..13`: `v_high` (`float32`)
   - 响应负载：`[status_code: uint16_t]` (`0x0000 = OK`, `0x0004 = ERR_INVALID_ARG`)。

### 6.2 C# / .NET 8+ 上位机自动化线性度扫描与激励脚本（`Ch07DacVerifier.cs`）

```csharp
// Ch07DacVerifier.cs - 第 7 章 DAC 直流线性度闭环扫描 + 波形激励上位机 (.NET 8+)
using System.Buffers.Binary;
using System.Globalization;
using System.Text.Json;
using FctHost;

namespace Ch07DacLab;

public sealed record DacSweepPoint(double SetVoltageV, string AdcReadbackRaw, double ErrorMv);

public static class Program
{
    private const ushort CmdSetDac = 0x0303;

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, 115200, timeoutMs: 1500);

        Console.WriteLine($"IDN -> {await client.SendScpiAsync("SYS:IDN?")}");

        // 1. 直流 5 点线性度扫描（DAC PA4 经运放缓冲环回至 Ch06 ADC 进行自动核验）
        double[] setPoints = { 0.30, 0.90, 1.50, 2.10, 2.70 };
        var results = new List<DacSweepPoint>();

        foreach (double targetV in setPoints)
        {
            string setCmd = string.Format(CultureInfo.InvariantCulture, "DAC:SET 1 {0:F3}", targetV);
            string setResp = await client.SendScpiAsync(setCmd);
            if (!setResp.StartsWith("OK"))
                throw new InvalidOperationException($"DAC 设置失败: {setResp}");

            await Task.Delay(50); // 等待低通滤网与 ADC 双缓冲稳定
            string measResp = await client.SendScpiAsync("MEAS:VOLT? CH1");
            double measuredV = ParseVoltFromScpi(measResp);
            double errMv = Math.Round((measuredV - targetV) * 1000.0, 2);

            results.Add(new DacSweepPoint(targetV, measResp, errMv));
            Console.WriteLine($"Set={targetV:F3}V | Meas={measuredV:F3}V | Err={errMv:+0.00;-0.00} mV");
        }

        // 2. 通过 Binary TLV (0x0303) 启动 1 kHz 正弦波形激励（0.30V ~ 2.90V）
        byte[] payload = new byte[14];
        payload[0] = 1; // SINE
        BinaryPrimitives.WriteSingleLittleEndian(payload.AsSpan(2, 4), 1000.0f);
        BinaryPrimitives.WriteSingleLittleEndian(payload.AsSpan(6, 4), 0.30f);
        BinaryPrimitives.WriteSingleLittleEndian(payload.AsSpan(10, 4), 2.90f);

        FctBinaryResponse binResp = await client.SendBinaryAsync(CmdSetDac, payload);
        Console.WriteLine($"Binary Start 1kHz Sine -> Status=0x{binResp.StatusCode:X4} (请用示波器观察 PA4 与运放输出)");

        await File.WriteAllTextAsync(
            "ch07_dac_linearity.json",
            JsonSerializer.Serialize(results, new JsonSerializerOptions { WriteIndented = true }));
    }

    private static double ParseVoltFromScpi(string reply)
    {
        // 解析类似 "OK VRAIL=1.498V,..." 中的数值
        int eq = reply.IndexOf('=');
        int vIdx = reply.IndexOf('V', eq + 1);
        if (eq > 0 && vIdx > eq &&
            double.TryParse(reply.AsSpan(eq + 1, vIdx - eq - 1), CultureInfo.InvariantCulture, out double val))
        {
            return val;
        }
        return double.NaN;
    }
}
```

---

## 7. 调试（示波器抓波要点与排错表）

### 7.1 关键抓波要点
1. **滤波前后对比**：示波器 CH1 接 `PA4`（DAC 原始引脚），CH2 接 `OPA2376` 缓冲输出，放大时间轴至 `5 µs/div`，可直观对比 CH1 明显的 128 kHz 阶梯波与 CH2 经 RC 滤波后的平滑正弦曲线。
2. **轨边非线性核验**：输出 `0.000 V` 与 `3.300 V` 时，分别测片内缓冲“开启 vs 关闭+外置运放”的实测值，验证开启片内缓冲时零点卡在 `~120 mV` 而关闭后外置 `OPA2376` 可低至 `< 5 mV`。

### 7.2 常见问题排错表

| 故障现象 | 高概率根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| 输出永远卡在 `0.15~0.20 V` 下不去 | 启用了 DAC 片内输出缓冲器（轨边存在 0.2 V 死区），或选用非轨到轨运放（如老款 LM358 在单电源下低端虽能近 0 V，但高端只能到 $V_{CC}-1.5\text{ V}$） | 电子负载零点应用**关闭片内缓冲 + 外置 `OPA2376`（5 V 供电）** |
| 正弦波频率比设定值慢了一倍或完全无波形 | ① `TIM7` 实际时钟源与 `DAC_TIMER_CLK_HZ` 宏不符；② `DAC` 触发源未选 `TIM7_TRGO`；③ LPDMA 搬运宽度选了 Byte 而非 HalfWord | 核对 CubeMX2 时钟树 APB 定时器倍频；确认 DAC Trigger=`TIM7 TRGO` 且 LPDMA1 源/目的宽度均为 16-bit HalfWord |
| 示波器见正弦波上叠加了数百 kHz 高频毛刺 | 外置运放驱动长杜邦线/示波器探头容性负载发生相位裕度不足自激 | 在运放输出端串联 `47 Ω` 隔离电阻，并在供电脚就近焊 `100 nF` 退耦 |
| DAC 直流输出带负载后电压掉了一半 | 未加外置运放缓冲，直接用片内 DAC 驱动了 $< 2\text{ k}\Omega$ 的低阻负载 | 必须经过外置运放电压跟随器隔离驱动 |

---

## 8. 步骤手册（可复现操作清单）

1. **硬件自检与接线**：完成 4.5 节运放缓冲小板自检后，将 `PA4` 接入缓冲板输入，缓冲板输出引至示波器（同时可经跳线环回至 `PA0` 供 ADC 自检）。
2. **CubeMX2 配置**：
   - 使能 `DAC1` 通道 1（`PA4`），触发源设为 `TIM7 TRGO`（如需兼顾纯 DC，可随时软件触发或直接写 DHR），按实验需求开启或关闭 Output Buffer；
   - 配置 `TIM7` 为内部时钟，Master Trigger Output 选 `Update Event`；
   - 配置 `LPDMA1_CH1` 为 `Memory-to-Peripheral`、HalfWord、Circular Linked-List 模式指向 `DAC1_CH1`。
3. **编译与直流精度标定**：烧录固件，用 C# 上位机依次下发 `DAC:SET 1 0.500` 与 `DAC:SET 1 2.800`，用四位半万用表实测并算出真实斜率/截距，发送 `DAC:CAL <slope> <offset>` 后复测全量程误差（目标 $< \pm 2\text{ mV}$）。
4. **波形激励验证**：运行 `dotnet run -- COM3`，确认线性度扫描通过并输出 `1 kHz` 正弦波；用示波器 FFT 功能观察二次/三次谐波抑制效果。
5. **动态阶跃激励验证**：在终端发送 `DAC:WAVE STEP 100 0.20 1.50`，观察示波器上升沿无过冲且周期严格等于 `10.00 ms`，最后发送 `DAC:STOP` 确认安全归零。

---

## 9. 总结

本章掌握了 STM32C5A3ZGT6 的 **12-bit DAC + TIM7 TRGO + LPDMA1 循环链表**，结合外置轨到轨运放（`OPA2376`/`LMV358`）补齐驱动力与轨边线性度，实现了：
- **零 CPU 占用的波形发生引擎**：128 点 LUT 硬件定时推送，支持正弦/三角/动态阶跃激励；
- **毫伏级直流设定源**：两点校准消除零偏与参考漂移，可直接作为程控电子负载的精准设定输入。

**下一章衔接**：有了 DAC 产生的精准模拟门限，下一步我们将其直接送入片内模拟比较器 `COMP1`，打造不经过 CPU、**微秒级响应的硬件过流/过压急停保护回路**——请继续学习 [第 8 章：COMP1 片内模拟比较器与硬件微秒级过流/过压保护](./ch08-comp-overcurrent-protection.md)。
