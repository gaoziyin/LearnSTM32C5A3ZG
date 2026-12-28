# 第 6 章：3×12-bit ADC、LPDMA 双缓冲高速采样、VREFINT 校准与模拟看门狗 (AWD)

> **前置依赖**：请先确认已核对 [硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。
>
> **硬件架构红线声明（DS15137 核实）**：STM32C5A3ZGT6 集成 **3 × 12-bit SAR ADC**（单路 2.25 MSPS，双路交错最高 **4.5 MSPS**，支持 2×~1024× 硬件过采样）与 **2 × LPDMA**（共 16 通道链表式 DMA），但**片内不集成 OPAMP（运算放大器）**。因此在测毫伏级检流压降或微弱传感器信号时，**必须采用外置精密电流检测运放（如 INA240 / INA180）或轨到轨运放（OPA2376 / LMV358）调理后再接入 ADC**。所有模拟输入引脚（`TTa`）均**不耐 5 V**，绝对禁止超过 $V_{DDA} + 0.3\text{ V}$。

---

## 1. 设计概念

在嵌入式测控与 PCB FCT（功能测试）治具中，ADC 是将物理世界的电压、电流、温度与电源纹波数字化的核心眼睛。为了在 144 MHz Cortex-M33 上实现“既准又快还不占 CPU”的采集，本章聚焦四大底层机制：

1. **SAR ADC 采样保持（S&H）与源阻抗约束**
   - 逐次逼近型（SAR）ADC 内部通过采样开关（阻值 $R_{ADC}$）向采样电容 $C_{ADC}$（典型几 pF）充电。
   - 若前端分压电阻阻值过大（如 $100\text{ k}\Omega$）且采样时间过短，电容在采样窗内充不满，导致读数系统性偏低并串扰相邻扫描通道。解决方法：① 降低分压等效源阻抗（$\le 2\text{ k}\Omega$）；② 前端加外置运放缓冲（如 OPA2376）或在 ADC 引脚并联 $10\text{ nF}$ 储能/抗混叠电容；③ 适当增大 `SamplingTime` 周期数。
2. **3×ADC 同步/交错与硬件过采样（Hardware Oversampling）**
   - STM32C5A3 具备 `ADC1/ADC2/ADC3`：多电源轨 FCT 可将母线电压与电流同步采样（消除相位差，精准计算瞬时功率 $P = V \times I$）；高频纹波抓拍可启用 `ADC1+ADC2` 双路交错达 **4.5 MSPS**；直流高精度测量（如 3.3 V / 5.0 V 基准检验）可开启硬件 **16×~256× 过采样 + 右移**，无需 CPU 介入即可将有效分辨率提升至 14~16 bit 级（噪声抑制约 $\sqrt{N}$ 倍）。
3. **VREFINT 实时基准校准（消除 $V_{DDA}$ 波动误差）**
   - NUCLEO-C5A3ZG 板载 $V_{DDA}$ 通常来自板载 LDO（约 3.30 V ± 2%），不同 USB 供电或负载变化会导致 $V_{DDA}$ 漂移几十毫伏，直接按“固定 3.300 V”换算会产生 1%~2% 绝对误差。
   - STM32 出厂时在系统存储区 OTP 固化了精准标定值 `VREFINT_CAL`（在 $V_{DDA}=3.0\text{ V}$、$T_A=30^\circ\text{C}$ 下测得，地址见 DS15137）。运行时每次扫描同时采入内部 `VREFINT` 通道，即可实时反推出精确 $V_{DDA}$：
     $$V_{DDA,\text{real}} = V_{REFINT\_CAL\_V} \times \frac{\text{VREFINT\_CAL}}{\text{ADC\_VREFINT\_RAW}}$$
     $$V_{\text{ch}} = V_{DDA,\text{real}} \times \frac{\text{ADC\_CH\_RAW}}{4095}$$
4. **LPDMA1 双缓冲/乒乓循环搬运 + 模拟看门狗（AWD）**
   - STM32C5 无独立 GPDMA，由 **LPDMA1** 链表循环模式接管 ADC 数据流：前半缓冲满触发 `Half-Transfer (HT)` 中断，后半缓冲满触发 `Transfer-Complete (TC)` 中断，CPU 始终处理“不正在被 DMA 写入的那一半”，实现零丢帧连续采集。
   - **ADC 模拟看门狗（AWD1/2/3）**：硬件在每次转换完成后实时比对上下限阈值 `[LT, HT]`，一旦越界立即置位中断（毫秒/微秒级响应），既可作电源轨超差实时告警，也可在 Ch08 中作为 `COMP1` 之外的**第 2 路硬件级越限保护**。

---

## 2. 使用场景

| 典型应用场景 | 核心技术组合 | 工程价值 |
| :--- | :--- | :--- |
| **PCB FCT 多路电源轨全自动巡检** | `ADC1` 多通道扫描 + `VREFINT` 校准 + `16×` 硬件过采样 + 10:1 精密分压小板 | 20 ms 内精准测完 DUT 的 `1.8V / 3.3V / 5.0V / 12V / 24V` 电源轨，精度达 $\pm 0.2\%$ |
| **电源纹波与瞬态跌落高速捕获** | `TIM6 TRGO`（50 kHz~500 kHz）触发 + `ADC1` + `LPDMA1` 双缓冲 + Binary TLV 流上传 | 无需昂贵程控示波器即可用 C# 上位机实时绘出负载跳变时的 $V_{pp}$ 纹波与跌落谷值 |
| **高边/低边精密电流检测** | 外置 **`INA240` / `INA180`** 电流检测运放（弥补无片内 OPAMP）+ `ADC1` | 支持高达 26 V~80 V 共模电压，精准测量 DUT 静态/满载电流与功率 |
| **第 2 路过压/过温越限保护** | `ADC` 模拟看门狗 `AWD1`（设定高/低门限） | 与 `COMP1`（微秒级过流急停）互补，实现散热器 NTC 超温或母线过压/欠压硬件监控 |

---

## 3. 原理图

```mermaid
flowchart LR
    subgraph EXT["外部调理前端 (弥补 C5A3 无片内 OPAMP)"]
        DUT_V["DUT 电源轨 (0~30V)"] --> DIV["自制 10:1 精密分压 + 10nF 滤波 + BAT54S 钳位"]
        DUT_I["DUT 负载电流 (0~3A)"] --> SHUNT["50 mOhm 检流电阻"]
        SHUNT --> INA["外置 INA240 / INA180 (Gain=20 V/V)"]
        NTC["NTC 10k 温度分压"] --> RC["RC 低通滤波 + TVS"]
    end

    subgraph MCU["STM32C5A3ZGT6 (144 MHz)"]
        TIM["TIM6 TRGO 精准节拍 (e.g. 20 kHz)"]
        ADC1["ADC1 12-bit 多通道扫描 (CH_V / CH_I / CH_T / VREFINT)"]
        AWD["ADC 模拟看门狗 AWD1 (硬件上下限比对)"]
        DMA["LPDMA1_CH0 链表循环双缓冲"]
        BUF["SRAM Ping-Pong 缓冲 (Half 0 / Half 1)"]
        CPU["Cortex-M33 FPU 校准与统计 (Mean / Vpp / RMS)"]
        VCP["LPUART1 / USART (SCPI + Binary TLV)"]
    end

    HOST["C# / .NET 8+ 上位机 (实时波形与 FCT 判据)"]

    DIV --> ADC1
    INA --> ADC1
    RC --> ADC1
    TIM -->|"硬件触发"| ADC1
    ADC1 -->|"硬件实时监视"| AWD
    AWD -.->|"越限立即报警/关断"| CPU
    ADC1 -->|"DR 请求"| DMA
    DMA --> BUF
    BUF -->|"HT / TC 中断"| CPU
    CPU <--> VCP
    VCP <--> HOST
```

---

## 4. 电路图

### 4.1 多路电压分压 + 外置 INA180/INA240 检流 + 防烧板钳位电路（ASCII）

```text
1) DUT 电源轨 10:1 精密分压与防烧板保护（自制小板，每路耐压 0~30V）:

                     +3.3V (VDD_MCU)
                          |
                         [D1] BAT54S (上管: 阴极接3.3V)
                          |
DUT_VRAIL (0~30V) ---[R1]--+--[R3 220R]--+----> MCU ADC1_INx (e.g. PA0)
                   9.0k 0.1%             |
                          |             [C1] 10nF C0G/NP0 (抗混叠+降动态源阻)
                         [R2]            |
                   1.0k 0.1%            [D2] BAT54S (下管: 阳极接GND)
                          |              |
AGND ---------------------+--------------+----- 星形单点接 NUCLEO AGND


2) 外置精密电流检测前端（INA180A1 / INA240A1, Gain = 20 V/V，弥补无片内 OPAMP）:

                                       +3.3V
                                         |
                                       [100nF] 退耦
                                         |
DUT_VIN(+) ---+---[ R_shunt 50mR ]---+---*---> DUT_LOAD(+)
              |     (1% 2W 合金)     |
              +----(IN+)       (IN-)-+
                     \           /
                   +---------------+
                   |  INA180A1 /   |   V_out = I_load * 0.05R * 20 = 1.000 V/A
                   |  INA240A1     |   (0~3.0A -> 0~3.00V, 留 0.3V 余量)
                   | (Gain=20 V/V) |
                   +-------+-------+
                           | OUT
                           +---[R4 100R]---+----> MCU ADC1_INy (e.g. PA6)
                                           |
                                         [C2] 10nF C0G
                                           |
AGND --------------------------------------+----- 单点汇接
```

### 4.2 关键硬件参数与精度计算

1. **分压比与安全上限**：
   $$V_{ADC} = V_{DUT} \times \frac{R_2}{R_1 + R_2} = V_{DUT} \times \frac{1.0\text{ k}\Omega}{9.0\text{ k}\Omega + 1.0\text{ k}\Omega} = 0.1 \times V_{DUT}$$
   当 $V_{DUT} = 30.0\text{ V}$ 时，$V_{ADC} = 3.00\text{ V} < 3.30\text{ V}$；等效戴维南输出阻抗 $R_{th} = R_1 \parallel R_2 = 900\ \Omega$，串联 $R_3 = 220\ \Omega$ 后总源阻 $1.12\text{ k}\Omega$，配合 $C_1 = 10\text{ nF}$ 构成低通截止频率：
   $$f_c = \frac{1}{2\pi (R_{th} + R_3) C_1} \approx 14.2\text{ kHz}$$
   （若需测高达 100 kHz 电源纹波，将 $C_1$ 改为 $1\text{ nF}$，对应 $f_c \approx 142\text{ kHz}$）。
2. **电流采样灵敏度与 LSB 分辨率**：
   - 选用 `INA180A1` 或 `INA240A1`（增益 $G = 20\text{ V/V}$）配合 $R_{\text{shunt}} = 50\text{ m}\Omega$：
     $$V_{\text{out}} = I_{\text{load}} \times 0.05\ \Omega \times 20 = 1.000\text{ V/A}$$
   - 在 12-bit ADC（$V_{DDA} = 3.30\text{ V}$）下，单 LSB 电流分辨率为：
     $$\Delta I_{\text{LSB}} = \frac{3.30\text{ V}}{4095 \times 1.0\text{ V/A}} \approx 0.806\text{ mA}$$
   - 开启 **16× 硬件过采样**后，有效噪声分辨可达 $\sim 0.2\text{ mA}$。
3. **满载检流电阻功耗校验**：
   $$P_{\text{shunt}} = I_{\max}^2 \times R_{\text{shunt}} = 3^2 \times 0.05 = 0.45\text{ W}$$
   选用 **2 W 2512 合金电阻**（降额 > 4 倍），温升低、温漂小（$\le 50\text{ ppm}/^\circ\text{C}$）。

### 4.3 核实引脚分配表（严格避让 RMII / SWD / LD1）

> 按 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 第 6 节规则，以下模拟通道避开了以太网 RMII（`PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13`）、SWD（`PA13/PA14`）、LD1（`PA5`）与 USB（`PA11/PA12`）。

| 逻辑信号 | MCU 引脚 | 复用外设与通道 | 避让说明与核对提示 |
| :--- | :--- | :--- | :--- |
| `ADC_VRAIL_IN` | `PA0` | `ADC1` 外部通道 `[通道号以 DS15137 核对]` | 模拟输入模式，无上拉下拉；接 10:1 分压小板输出 |
| `ADC_CURR_IN` | `PA6` | `ADC1` 外部通道 `[通道号以 DS15137 核对]` | 避开 `PA5(LD1)` 与 `PA7(ETH_CRS_DV)`；接 INA180/INA240 输出 |
| `ADC_TEMP_IN` | `PC0` | `ADC1` 外部通道 `[通道号以 DS15137 核对]` | 避开 `PC1(ETH_MDC)`；接 NTC 10k 温度分压电路 |
| `ADC_VREFINT` | 内部通道 | `ADC1` 内部 `VREFINT` 通道 | 芯片内部直连，无需外部引脚 |
| `AWD_FAULT_LED` | `PG1` (`LD2`) | GPIO 推挽输出（**低电平点亮**） | AWD 越限报警指示灯（已核实） |
| `VCP_TX / RX` | 板载 ST-LINK VCP | 默认 `LPUART1`（或备用 USART） | 与 C# 上位机通信 `[具体焊桥以 UM3616 核对]` |

### 4.4 本章硬件物料清单（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与推荐型号 | 规格参数 / 采购关键词 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **INA180A1 / INA240A1 精密电流检测模块** | 增益 20 V/V，支持高边/低边采样，配 50 mΩ 或 100 mΩ 合金采样电阻；关键词：`INA240 电流检测模块` / `INA180 模块` | ¥18 |
| 2 | **`[外购成品模块]`** | **10 kΩ 多圈精密电位器 ×1 + NTC 10k B3950 测温探头 ×1** | 3296W 10 kΩ 精密可调电阻（用于台架模拟电压激励与 AWD 触发测试）；关键词：`3296W 10k 电位器`、`NTC 10k B3950` | ¥6 |
| 3 | **`[外购成品模块]`** | **可调直流稳压电源（0~30 V / 5 A）+ 四位半万用表** | 基准校准源，验证 VREFINT 校准后的绝对电压误差 | 已有 / 公用仪表 |
| 4 | **`[自制电路/夹具]`** | **FCT 10:1 精密分压与防烧板模拟调理小板** | **自制详情见下方 4.5 节**（双面洞洞板或 2 层 PCB，0.1% 低温漂电阻 + BAT54S 钳位 + 10 nF C0G + 星形 AGND） | ~¥15（散件） |

### 4.5 `[自制电路/夹具]` 制作与上电前自检工艺

1. **基板与选材**：复用或制作 `5×7 cm` 喷锡玻璃纤维洞洞板（或 2 层 1.6 mm FR-4 PCB）。分压电阻选用 **0.1% 精度、25 ppm/°C 金属膜/低温漂贴片电阻**（`9.0 kΩ + 1.0 kΩ`，若买不到 9.0 kΩ 可用 `9.09 kΩ 1%` 并在固件宏中写入实测分压比 `DIV_RATIO = 10.09f`）；滤波电容必须选 **C0G/NP0 材质 `10 nF`**（避免 X7R 直流偏置压电效应引入非线性误差）。
2. **焊接与接地布线**：
   - 将 `BAT54S` 紧贴 MCU 侧输出排针焊接，先经 `220 Ω` 电阻再进排针；
   - 所有分压下臂电阻、滤波电容、`INA180/INA240` 的 `GND` 脚在洞洞板背面用 **0.8 mm 粗镀锡铜线汇聚到一个星形节点**，再通过一根短线（$< 10\text{ cm}$）直连 NUCLEO-C5A3ZG 的 `AGND/GND` 引脚；
   - **绝对禁止**把大电流负载回流地与 ADC 分压地串在同一根细杜邦线上。
3. **接入 NUCLEO-C5A3ZG 前上电自检（必做）**：
   - **断开开发板**，用台式稳压电源向分压输入端施加 `12.000 V`（限流 50 mA），四位半万用表实测输出排针应为 `1.200 V ± 0.005 V`；
   - 再施加极端误接测试电压 `35.0 V`（限流 10 mA），并在 3.3 V 轨接一个 3.3 V 模拟源或 3.3 V 稳压管，确认钳位后输出电压不高于 `3.55 V`；
   - 用万用表确认 `INA180/INA240` 输出端对地无短路、3.3 V 供电极性无反接后，方可连入 NUCLEO-C5A3ZG。

---

## 5. 单片机 FW 开发（C 语言 / STM32CubeC5 HAL2 + LPDMA1）

> **说明**：遵循 STM32CubeC5 **HAL2** 命名风格（`stm32c5xx_hal.h`、`hal_adc_handle_t`、`hal_dma_handle_t`），实际工程以 STM32CubeMX2 生成的精确结构体字段与 `VREFINT_CAL_ADDR` 宏为准。

### 5.1 核心数据结构与双缓冲定义（`app_adc.h`）

```c
#ifndef APP_ADC_H
#define APP_ADC_H

#include "stm32c5xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

#define ADC_NUM_CHANNELS        4U      /* CH0:VRAIL, CH1:CURR, CH2:TEMP, CH3:VREFINT */
#define ADC_SAMPLES_PER_HALF    64U     /* 半缓冲每通道采 64 点 -> 20kHz下每 3.2ms 刷新一次 */
#define ADC_DMA_BUF_WORDS       (ADC_NUM_CHANNELS * ADC_SAMPLES_PER_HALF * 2U)

#define ADC_DIV_RATIO_VRAIL     10.000f /* 10:1 精密分压比 */
#define ADC_CURR_GAIN_V_PER_A   1.000f  /* 50mR * 20V/V = 1.000 V/A */

typedef struct {
    float vdda_v;           /* 经 VREFINT 实时反推的精确 VDDA (V) */
    float vrail_mean_v;     /* 电源轨平均电压 (V) */
    float vrail_vpp_mv;     /* 电源轨峰峰值纹波 (mV) */
    float curr_mean_a;      /* 平均负载电流 (A) */
    float temp_raw_v;       /* NTC 节点电压 (V) */
    uint32_t awd_fault_cnt; /* AWD 硬件模拟看门狗触发累计次数 */
    bool awd_latched;       /* AWD 越限锁存标志 */
} app_adc_telemetry_t;

void App_ADC_Init(void);
void App_ADC_ProcessHalfBuffer(uint8_t half_idx);
void App_ADC_GetTelemetry(app_adc_telemetry_t *out);
void App_ADC_SetAwdWindowMv(uint16_t low_mv, uint16_t high_mv);
void App_ADC_ClearAwdFault(void);
const uint16_t *App_ADC_GetLastWaveFrame(uint16_t *out_count);

#endif /* APP_ADC_H */
```

### 5.2 ADC1 + TIM6 触发 + LPDMA1 乒乓缓冲 + VREFINT 校准 + AWD 实现（`app_adc.c`）

```c
#include "app_adc.h"
#include <string.h>

/* 位于常规 SRAM 的 LPDMA 双缓冲（4字节对齐，便于 LPDMA 高效搬运） */
static uint16_t s_adc_dma_buf[ADC_DMA_BUF_WORDS] __attribute__((aligned(4)));
static uint16_t s_wave_snapshot[ADC_SAMPLES_PER_HALF]; /* 最近一帧 VRAIL 原始波形 */

static volatile uint8_t s_half_ready_flag = 0U; /* bit0: Half0 ready, bit1: Half1 ready */
static app_adc_telemetry_t s_telem = { .vdda_v = 3.300f };

extern hal_adc_handle_t hadc1;
extern hal_tim_handle_t htim6;

/* VREFINT 出厂标定值读取（地址与参考电压见 DS15137，典型 VREFINT_CAL_VREF = 3000 mV） */
static inline float adc_calc_real_vdda(uint32_t vrefint_raw_avg)
{
    if (vrefint_raw_avg == 0U) {
        return 3.300f;
    }
    /* 使用芯片头文件提供的宏读取出厂标定值（若编译环境未定义则以 DS15137 查表填入） */
    uint16_t vref_cal = (uint16_t)(*VREFINT_CAL_ADDR);
    return ((float)VREFINT_CAL_VREF * 0.001f) * ((float)vref_cal / (float)vrefint_raw_avg);
}

void App_ADC_Init(void)
{
    /* 1. 上电执行片内自校准，消除 SAR 电容阵列的偏移与线性误差 */
    (void)HAL_ADC_Calibrate(&hadc1, HAL_ADC_CALIBRATION_SINGLE_ENDED);

    /* 2. 配置 AWD1 模拟看门狗默认门限（监视 VRAIL 通道：例如对应 0.5V ~ 2.8V） */
    App_ADC_SetAwdWindowMv(500U, 2800U);

    /* 3. 启动 LPDMA1 循环链表采集（TIM6 TRGO 硬件触发，20 kHz 扫描速率） */
    (void)HAL_ADC_REG_StartConv_DMA(&hadc1, (uint8_t *)s_adc_dma_buf,
                                    sizeof(s_adc_dma_buf));
    (void)HAL_TIM_Start(&htim6);
}

/* LPDMA1 半传输完成回调：前半缓冲 [0 .. HALF-1] 就绪，DMA 正在写后半缓冲 */
void HAL_ADC_REG_ConvHalfCpltCallback(hal_adc_handle_t *hadc)
{
    (void)hadc;
    s_half_ready_flag |= 0x01U;
}

/* LPDMA1 全传输完成回调：后半缓冲 [HALF .. FULL-1] 就绪，DMA 正在写前半缓冲 */
void HAL_ADC_REG_ConvCpltCallback(hal_adc_handle_t *hadc)
{
    (void)hadc;
    s_half_ready_flag |= 0x02U;
}

/* ADC 模拟看门狗 AWD1 越限硬件中断（微秒级响应） */
void HAL_ADC_AWD_OutOfWindowCallback(hal_adc_handle_t *hadc, hal_adc_awd_instance_t awd_id)
{
    (void)hadc;
    (void)awd_id;
    s_telem.awd_fault_cnt++;
    s_telem.awd_latched = true;
    /* LD2 (PG1) 为低电平点亮（Active Low） */
    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_RESET);
}

/* 主循环轮询调用，在非中断上下文执行浮点校准与纹波统计 */
void App_ADC_PollTask(void)
{
    if ((s_half_ready_flag & 0x01U) != 0U) {
        s_half_ready_flag &= (uint8_t)(~0x01U);
        App_ADC_ProcessHalfBuffer(0U);
    }
    if ((s_half_ready_flag & 0x02U) != 0U) {
        s_half_ready_flag &= (uint8_t)(~0x02U);
        App_ADC_ProcessHalfBuffer(1U);
    }
}

void App_ADC_ProcessHalfBuffer(uint8_t half_idx)
{
    const uint16_t *p = &s_adc_dma_buf[half_idx * ADC_SAMPLES_PER_HALF * ADC_NUM_CHANNELS];

    uint32_t sum_v = 0U, sum_i = 0U, sum_t = 0U, sum_vref = 0U;
    uint16_t v_min = 4095U, v_max = 0U;

    for (uint32_t k = 0U; k < ADC_SAMPLES_PER_HALF; k++) {
        uint16_t raw_v    = p[k * ADC_NUM_CHANNELS + 0U];
        uint16_t raw_i    = p[k * ADC_NUM_CHANNELS + 1U];
        uint16_t raw_t    = p[k * ADC_NUM_CHANNELS + 2U];
        uint16_t raw_vref = p[k * ADC_NUM_CHANNELS + 3U];

        sum_v    += raw_v;
        sum_i    += raw_i;
        sum_t    += raw_t;
        sum_vref += raw_vref;

        if (raw_v < v_min) v_min = raw_v;
        if (raw_v > v_max) v_max = raw_v;
        s_wave_snapshot[k] = raw_v;
    }

    float vdda = adc_calc_real_vdda(sum_vref / ADC_SAMPLES_PER_HALF);
    float lsb_v = vdda / 4095.0f;

    s_telem.vdda_v       = vdda;
    s_telem.vrail_mean_v = ((float)sum_v / (float)ADC_SAMPLES_PER_HALF) * lsb_v * ADC_DIV_RATIO_VRAIL;
    s_telem.vrail_vpp_mv = (float)(v_max - v_min) * lsb_v * ADC_DIV_RATIO_VRAIL * 1000.0f;
    s_telem.curr_mean_a  = (((float)sum_i / (float)ADC_SAMPLES_PER_HALF) * lsb_v) / ADC_CURR_GAIN_V_PER_A;
    s_telem.temp_raw_v   = ((float)sum_t / (float)ADC_SAMPLES_PER_HALF) * lsb_v;
}

void App_ADC_SetAwdWindowMv(uint16_t low_mv, uint16_t high_mv)
{
    uint32_t vdda_mv = (uint32_t)(s_telem.vdda_v * 1000.0f);
    if (vdda_mv < 2700U) vdda_mv = 3300U;

    uint32_t low_code  = ((uint32_t)low_mv  * 4095U) / vdda_mv;
    uint32_t high_code = ((uint32_t)high_mv * 4095U) / vdda_mv;
    if (high_code > 4095U) high_code = 4095U;

    /* 通过 HAL2 设置 AWD1 上下限寄存器（精确 API 名称以 CubeMX2 头文件为准） */
    (void)HAL_ADC_SetAWDThresholds(&hadc1, HAL_ADC_AWD1, high_code, low_code);
}

void App_ADC_ClearAwdFault(void)
{
    s_telem.awd_latched = false;
    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_SET); /* LD2 熄灭 */
}

void App_ADC_GetTelemetry(app_adc_telemetry_t *out)
{
    if (out != NULL) {
        *out = s_telem;
    }
}

const uint16_t *App_ADC_GetLastWaveFrame(uint16_t *out_count)
{
    if (out_count != NULL) {
        *out_count = ADC_SAMPLES_PER_HALF;
    }
    return s_wave_snapshot;
}
```

---

## 6. 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机）

严格遵循 [01-统一 FCT 通信协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 第 4 节规范：

### 6.1 本章指令集定义

1. **模式 A：类 SCPI ASCII 文本指令（人工调试 & 常规 FCT 巡检）**

| 指令 | 响应示例 | 说明 |
| :--- | :--- | :--- |
| `MEAS:VOLT? CH1` | `OK VRAIL=12.014V,VPP=18.2mV,VDDA=3.296V` | 返回经 `VREFINT` 校准后的平均电压与纹波峰峰值 |
| `MEAS:CURR? CH2` | `OK CURR=0.502A,PWR=6.031W` | 返回 INA180/INA240 电流与实时功率 |
| `MEAS:AWD:SET 500 2800` | `OK` | 动态设置 AWD1 ADC 端上下限（单位 mV，对应分压前 5 V~28 V） |
| `MEAS:AWD:STAT?` | `OK LATCHED=0,COUNT=0` | 查询模拟看门狗越限状态与累计次数 |
| `MEAS:AWD:CLR` | `OK` | 清除 AWD 越限锁存并熄灭 `LD2` |

2. **模式 B：Binary TLV 高速波形帧（`CMD_ID = 0x0302 STREAM_ADC_DMA`）**
   - 请求负载：`[ch_id: uint8_t][sample_cnt: uint16_t LE]`（如通道 `0x00`，采 `64` 点）。
   - 响应负载（Little-Endian）：
     - `0..1`: `status_code` (`0x0000 = OK`, `0x0102 = ERR_HW_OVP`)
     - `2..5`: `vdda_mv` (`float32` 精确基准电压，单位 mV)
     - `6..7`: `sample_cnt` (`uint16_t`, 64)
     - `8..(8 + 2*N - 1)`: `N` 个 `uint16_t` 原始 12-bit 采样点（共 136 字节，远小于 1024 B 上限）。

### 6.2 C# / .NET 8+ 上位机验证与纹波统计程序（`Ch06AdcVerifier.cs`）

> 复用 `01-toolchain-and-testbench-setup.md` 中的 `FctHost.FctClient`，支持 SCPI 校准核验、Binary TLV 波形高速拉取与 JSON FCT 报告导出。

```csharp
// Ch06AdcVerifier.cs - 第 6 章 ADC + VREFINT 校准 + Binary 波形抓拍上位机 (.NET 8+)
using System.Buffers.Binary;
using System.Text.Json;
using FctHost;

namespace Ch06AdcLab;

public sealed record AdcFctReport(
    DateTime TimestampUtc,
    string ScpiVoltReply,
    string ScpiCurrReply,
    float VddaMv,
    double MeanVoltageV,
    double RippleVppMv,
    double RmsRippleMv,
    bool Pass);

public static class Program
{
    private const ushort CmdStreamAdcDma = 0x0302;
    private const double DivRatio = 10.0;

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, 115200, timeoutMs: 1500);

        // 1. SCPI 文本指令核验与 AWD 门限配置（0.50V ~ 2.80V -> 对应 5V ~ 28V）
        Console.WriteLine($"IDN  -> {await client.SendScpiAsync("SYS:IDN?")}");
        Console.WriteLine($"AWD  -> {await client.SendScpiAsync("MEAS:AWD:SET 500 2800")}");

        string voltReply = await client.SendScpiAsync("MEAS:VOLT? CH1");
        string currReply = await client.SendScpiAsync("MEAS:CURR? CH2");
        Console.WriteLine($"VOLT -> {voltReply}");
        Console.WriteLine($"CURR -> {currReply}");

        // 2. Binary TLV 模式高速拉取 64 点 LPDMA 原始波形并计算 Vpp / RMS
        byte[] reqPayload = new byte[3];
        reqPayload[0] = 0x00; // CH0 = VRAIL
        BinaryPrimitives.WriteUInt16LittleEndian(reqPayload.AsSpan(1, 2), 64);

        FctBinaryResponse resp = await client.SendBinaryAsync(CmdStreamAdcDma, reqPayload);
        if (resp.StatusCode != 0x0000)
        {
            Console.Error.WriteLine($"采集失败，状态码: 0x{resp.StatusCode:X4}");
            return;
        }

        ReadOnlySpan<byte> body = resp.Body;
        float vddaMv = BinaryPrimitives.ReadSingleLittleEndian(body.Slice(0, 4));
        ushort count = BinaryPrimitives.ReadUInt16LittleEndian(body.Slice(4, 2));

        double[] volts = new double[count];
        double sum = 0.0, minV = double.MaxValue, maxV = double.MinValue;
        for (int i = 0; i < count; i++)
        {
            ushort raw = BinaryPrimitives.ReadUInt16LittleEndian(body.Slice(6 + i * 2, 2));
            double v = (raw / 4095.0) * (vddaMv / 1000.0) * DivRatio;
            volts[i] = v;
            sum += v;
            if (v < minV) minV = v;
            if (v > maxV) maxV = v;
        }

        double meanV = sum / count;
        double vppMv = (maxV - minV) * 1000.0;
        double sumSq = 0.0;
        for (int i = 0; i < count; i++)
        {
            double ac = volts[i] - meanV;
            sumSq += ac * ac;
        }
        double rmsRippleMv = Math.Sqrt(sumSq / count) * 1000.0;

        // FCT 判定：假定被测 12V 电源轨允许 ±3% 且纹波 < 80 mVpp
        bool pass = meanV is >= 11.64 and <= 12.36 && vppMv < 80.0;
        var report = new AdcFctReport(
            DateTime.UtcNow, voltReply, currReply, vddaMv,
            Math.Round(meanV, 4), Math.Round(vppMv, 2), Math.Round(rmsRippleMv, 2), pass);

        string json = JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true });
        await File.WriteAllTextAsync("ch06_adc_fct_report.json", json);
        Console.WriteLine(json);
    }
}
```

---

## 7. 调试（示波器抓波要点与排错表）

### 7.1 关键抓波要点
1. **ADC 输入节点“采样回踢（Kick-back）”检验**：将示波器 10× 探头接在 `PA0` 与 `AGND` 之间（短弹簧接地），放大至 `20 mV/div`，若发现每次采样瞬间存在 $> 50\text{ mV}$ 的负向毛刺，说明前端源阻抗过高或 $C_1$ 太小，需增大采样周期或补焊 `10 nF C0G`。
2. **LPDMA 乒乓中断节拍检验**：在 `HAL_ADC_REG_ConvHalfCpltCallback` 中翻转一个空闲测试 GPIO，示波器应测得严格等周期方波（如 20 kHz 采样、64 点半缓冲 → 每 3.2 ms 翻转一次，频率 `156.25 Hz`），无抖动即证明零丢帧。

### 7.2 常见问题排错表

| 故障现象 | 高概率根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| ADC 读数始终偏低 2%~5%，或两通道互相串扰 | ① 分压电阻过大（如 100 kΩ）且采样时间仅选 2.5 Cycles；② `VREFINT` 未给够手册要求的最小采样时间（通常需 $\ge 4\ \mu\text{s}$） | 降低分压等效阻值至 $\le 2\text{ k}\Omega$ 并加 `10 nF`；在 CubeMX2 中将 `VREFINT` 通道采样时间调至最大档位 |
| 读数与万用表差固定 30~80 mV | 未执行 `HAL_ADC_Calibrate()`，或按写死 `3.300 V` 换算而实际 USB 供电下 $V_{DDA}=3.24\text{ V}$ | 上电先调用单端校准；改用 `VREFINT` 实时反推 `vdda_v` |
| LPDMA 只采了一次就停住，不再进回调 | LPDMA 链表节点未指向自身（未配置 Circular 环形链表），或 `ADC` 未开启 `DMAContinuousRequests` | 在 CubeMX2 中将 `LPDMA1_CH0` 设为 **Circular Linked-List** 模式，同时在 ADC 参数中开启连续 DMA 请求 |
| 接大电流负载时 ADC 电压跳变 100 mV 以上 | 负载大电流回流地与 ADC 分压地共用了同一根长杜邦线（地弹压降 $I \times R_{\text{wire}}$） | 严格实施**单点星形接地**：模拟地独立走线回接开发板 `AGND`，严禁经过大电流路径 |
| AWD 刚一上电就误触发并点亮 `LD2` | `AWD1` 监视了全部通道（包括低电压的 `NTC` 或 `CURR` 通道）而非单通道 | 在 CubeMX2 将 `AWD1` 监视范围限定为 **Single Channel（仅 VRAIL 通道）** |

---

## 8. 步骤手册（可复现操作清单）

1. **制作并检验前端小板**：按 4.5 节完成 10:1 精密分压板焊接，断开 NUCLEO-C5A3ZG 独立用 12.000 V 电源验证分压输出为 1.200 V、钳位正常。
2. **CubeMX2 工程配置**：
   - 启用 `ADC1`（12-bit、硬件触发源选 `TIM6_TRGO`、Scan 4 通道：`PA0`、`PA6`、`PC0`、`VREFINT`、开 `DMAContinuousRequests`）；
   - 配置 `TIM6` 更新频率为 `20 kHz`，TRGO 选 `Update Event`；
   - 配置 `LPDMA1_CH0` 为 `Peripheral-to-Memory`、`HalfWord` 对齐、**Circular Linked-List** 模式并开启 NVIC 中断；
   - 开启 `ADC1` 模拟看门狗 `AWD1`（单通道绑定 `PA0`，开启中断）与 `PG1 (LD2)` 推挽输出（默认 High 熄灭）。
3. **集成固件与烧录**：加入 `app_adc.c` 与 `fct_proto.h`（Ch03 协议分发器），编译下载至 NUCLEO-C5A3ZG。
4. **SCPI 精度标定验证**：将可调电源调至 `5.000 V`、`12.000 V`、`24.000 V` 接入分压端，用 C# 程序发送 `MEAS:VOLT? CH1`，核对显示误差是否在 $\pm 0.3\%$ 内。
5. **AWD 越限触发测试**：将输入电源缓缓上调超过 `28.0 V`（ADC 端 `2.80 V`），观察板载红色 `LD2` 瞬间点亮，发送 `MEAS:AWD:STAT?` 确认 `LATCHED=1`；将电压回落至 12 V 后发送 `MEAS:AWD:CLR` 确认复位熄灭。
6. **Binary 波形抓拍与 JSON 归档**：运行 `dotnet run -- COM3`，确认生成 `ch06_adc_fct_report.json` 且 `MeanVoltageV`、`RippleVppMv` 与示波器实测吻合。

---

## 9. 总结

本章围绕 STM32C5A3ZGT6 的 **3×12-bit SAR ADC + LPDMA1 双缓冲 + VREFINT 校准 + AWD**，结合外置精密电流检测运放（`INA180`/`INA240`）补齐芯片无片内 OPAMP 的结构边界，构建了一套工业级高精度、零丢帧的模拟采集子系统：
- **精度闭环**：硬件自校准 + `VREFINT` 实时基准追踪 + 低源阻前端设计，消除 USB 供电漂移；
- **吞吐闭环**：`TIM6 → ADC1 → LPDMA1` 乒乓双缓冲配合 Binary TLV 帧，让 C#/.NET 8+ 上位机直接具备示波器级纹波分析能力；
- **安全闭环**：`BAT54S` 前端钳位 + `AWD1` 硬件越限看门狗，守住模拟端口绝不烧板的底线。

**下一章衔接**：有了精准的“眼睛”（ADC），下一步我们需要精准的“双手”去施加程控电压与波形激励——请继续学习 [第 7 章：12-bit DAC 精密直流基准与波形激励](./ch07-dac-waveform-excitation.md)，它们共同构成 [系统 1：智能程控电源监控与电子负载 FCT 系统](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md) 的核心模拟闭环。
