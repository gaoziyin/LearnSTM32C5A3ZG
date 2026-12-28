# 第 9 章：CORDIC 硬件数学加速器（Q1.31 定点、幅相计算与 FOC/波形预处理）

> **前置依赖**：请先确认已核对 [硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [第 6 章：ADC](./ch06-adc-lpdma-awd.md) / [第 7 章：DAC](./ch07-dac-waveform-excitation.md)。
>
> **硬件架构亮点（DS15137 / RM0522 核实）**：STM32C5A3ZGT6 不仅内置 144 MHz Cortex-M33 单精度 FPU，更额外集成了一颗专用 **CORDIC（坐标旋转数字计算机）硬件数学协处理器**，并支持与 **LPDMA1** 直连批量加速。在电机 FOC 磁场定向控制（每 50 µs 计算一次 $\sin\theta / \cos\theta$ 与电流矢量模长）及 FCT 交流阻抗/正交解调（`I/Q` 幅相计算）中，CORDIC 可将核心三角与开方耗时从软件库的数十/上百周期压缩至 **数个时钟周期**，为 144 MHz 主核腾出宝贵的控制裕量。

---

## 1. 设计概念

CORDIC（COordinate Rotation DIgital Computer）的核心思想是用纯硬件**移位与加减迭代**代替昂贵的乘法与泰勒级数展开，从而在一个极简数字硬件模块内统一完成圆函数（三角）、双曲函数、对数与平方根运算。

1. **Q1.31 / Q1.15 定点格式与防溢出铁律（初学者最易踩坑）**
   - STM32 CORDIC 硬件寄存器默认处理 **Q1.31 有符号定点数**（32-bit `int32_t`），其数学表达范围严格为：
     $$x \in \left[-1,\; 1 - 2^{-31}\right] \approx [-1.0,\; +0.999999999534]$$
   - **角度映射规则**：输入角度 $\theta \in [-\pi, +\pi]$ 必须**先除以 $\pi$** 归一化到 $[-1, +1)$，再乘以 $2^{31}$ 转为 Q1.31：
     $$\text{arg}_{\text{q31}} = \text{clamp}\!\left(\frac{\theta}{\pi} \times 2^{31},\; -2147483648,\; +2147483647\right)$$
   - **防溢出铁律**：如果直接把浮点 `+1.0f` 乘以 `2147483648.0f` 强转 `(int32_t)`，会因超过 `INT32_MAX (0x7FFFFFFF)` 而**回卷溢出成 `-1.0` (`0x80000000`)**！因此所有浮点转 Q1.31 封装必须带**饱和钳位（Saturation Clamp）**；角度输入必须先折叠到 $[-\pi, +\pi]$（如通过 `fmodf` 或加减 $2\pi$）。
2. **一写两读（Zero-Overhead Dual Output）与精度迭代档位**
   - 调用 `COSINE` 功能时，向 `CORDIC_WDATA` 写入 1 次角度 $\theta$（若模长默认 $m=1$），硬件一次迭代即可同时产出 $\cos\theta$（第 1 次读 `RDATA`）和 $\sin\theta$（第 2 次读 `RDATA`），完美契合电机 FOC 的 Park / 逆 Park 变换。
   - 调用 `PHASE` 功能时，写入正交分量 `(x, y)`，一次即可同时产出相位 $\text{atan2}(y, x)/\pi$ 与模长 $\sqrt{x^2 + y^2}$（注意必须保证 $\sqrt{x^2 + y^2} \le 1.0$，否则模长溢出饱和，必要时先将 `x, y` 同步右移缩放到单位圆内）。
   - **迭代精度 `PRECISION` 权衡**：每 4 次迭代约消耗 1 个系统时钟周期、提升约 3~4 bit 精度。工程甜点为 **6 个周期（24 次迭代，约 20-bit 精度，绝对误差 $< 10^{-6}$）**，精度已远超 12-bit ADC/DAC 与常规单精度 FOC 需求，同时耗时极低。
3. **缩放因子（Scale Factor）与特殊函数域约束**
   - 平方根 $\sqrt{x}$ 与自然对数 $\ln(x)$ 输入必须落在特定收敛区间（例如 `SQRT` 在 `SCALE=0` 时要求 $x \in [0.027, 0.75)$，`SCALE=1` 时扩大输入范围并需把结果左移 $2^n$ 还原；精确区间详见 **RM0522 CORDIC 章节**），软件封装层必须自动完成归一化缩放与结果还原。
4. **DWT 周期计数器精准基准测试**
   - 利用 Cortex-M33 内核的 `DWT->CYCCNT` 硬件周期计数器（每 tick = $1/144\text{ MHz} \approx 6.94\text{ ns}$），可精准对比：
     - `arm-none-eabi-gcc` 标准浮点 `sinf`/`cosf`/`atan2f`/`hypotf`（FPU）；
     - CORDIC 寄存器级零等待直驱（Zero-Overhead 模式，读 `RDATA` 自动硬件插入几拍等待状态，无需轮询标志位）；
     - `LPDMA1` 批量流式喂数（将一整帧 128 点信号零 CPU 干预送入 CORDIC 完成幅相批处理）。

---

## 2. 使用场景

| 典型应用场景 | 核心技术组合 | 工程价值 |
| :--- | :--- | :--- |
| **电机 FOC 磁场定向控制（Sys03 核心）** | `CORDIC COSINE`（单次写入同时得 $\cos\theta, \sin\theta$）+ `MODULUS` 矢量幅值限幅 | 20 kHz FOC 电流环内把三角变换耗时从 ~150 周期压至 ~25 周期，杜绝中断超时 |
| **PCB FCT 正交锁相解调（I/Q 幅相分析）** | Ch06 `ADC` 采入受激响应 → 软件乘参考正余弦 → `CORDIC PHASE/MODULUS` 算幅值与相移 | 无需完整浮点 FFT，几微秒即可测出 DUT 滤波器/音频通道的增益（dB）与相移（°） |
| **在线动态高质量波形合成（Ch07 联动）** | `CORDIC` 批量经 `LPDMA1` 实时生成多频叠加正弦表 → 推送至 `DAC1` | 节省 Flash 中存储大尺寸查找表，支持上位机任意频率/谐波比例实时合成 |
| **电源 RMS 有效值与双曲曲线校准** | `CORDIC SQRT` / `HYPERBOLIC` / `LN`（用于 NTC Steinhart-Hart 温度方程） | 用硬件快速求解 $\ln(R_{NTC})$ 与 $\sqrt{\frac{1}{N}\sum v_i^2}$，大幅降低主核负载 |

---

## 3. 原理图

```mermaid
flowchart LR
    subgraph APP["应用算法与激励源"]
        FOC["FOC 电角度 theta / 正交采样 (I, Q)"]
        BENCH["DWT->CYCCNT 周期基准测试器"]
    end

    subgraph CORDIC_HW["STM32C5A3ZGT6 CORDIC 硬件加速器 (AHB 总线)"]
        CONV_IN["浮点 -> Q1.31 饱和钳位转换 (防 +1.0 溢出)"]
        CSR["CORDIC_CSR (Function / Precision / Scale / ArgSize)"]
        WDATA["CORDIC_WDATA (32-bit 输入寄存器)"]
        ENGINE["硬件移位加减迭代内核 (4 iter / cycle)"]
        RDATA["CORDIC_RDATA (Zero-Overhead 自动等待读取)"]
        CONV_OUT["Q1.31 -> 浮点还原 (含 Scale 还原)"]
    end

    DMA["LPDMA1 批量通道 (可选大批量向量搬运)"]
    GPIO_DBG["PB0 耗时测量脉冲脚 (接示波器/逻辑分析仪)"]
    HOST["C# / .NET 8+ 上位机 (双精度 Math 真值比对与报告)"]

    FOC --> CONV_IN
    CONV_IN --> WDATA
    DMA -.->|"批量流模式"| WDATA
    CSR --> ENGINE
    WDATA --> ENGINE
    ENGINE --> RDATA
    RDATA -.->|"批量写回 SRAM"| DMA
    RDATA --> CONV_OUT
    BENCH <--> ENGINE
    BENCH --> GPIO_DBG
    CONV_OUT <--> HOST
```

---

## 4. 电路图

### 4.1 CORDIC 耗时硬件抓波与 FCT 闭环验证接线图（ASCII）

> CORDIC 为纯片内 AHB 硬件外设，本身无需外部模拟芯片即可独立运行；在工程验证阶段，我们引出 2 根 GPIO 脉宽探针用于示波器/逻辑分析仪直观对比“软件 FPU vs 硬件 CORDIC”耗时差，并可选闭环连接 Ch07 `DAC1` → Ch06 `ADC1` 进行真实 1 kHz 正交幅相（I/Q）解调实验。

```text
1) 硬件耗时实测探针（示波器 CH1 vs CH2 直观对比软件 FPU 与 CORDIC 脉宽）:

NUCLEO-C5A3ZG
  PB0 (GPIO_BENCH_SW)   ---[R1 220R]---> 示波器 CH1 (软件 FPU sinf+cosf 高电平脉宽)
  PB1 (GPIO_BENCH_HW)   ---[R2 220R]---> 示波器 CH2 (硬件 CORDIC COS+SIN 高电平脉宽)
  GND                   ---------------> 示波器共地探头夹

2) 选配闭环 I/Q 幅相验证（复现真实 FCT 滤波器幅频/相频测量）:

  PA4 (DAC1 1kHz 激励) ---[R3 1.0k]---+---> PA0 (ADC1 响应采样 -> CORDIC PHASE/MODULUS 解调)
                                      |
                                     [C1] 100nF (一阶 RC 被测网络: f_c = 1.59 kHz,
                                      |          理论 1kHz 幅值比 0.847, 相移 -32.1 deg!)
                                     AGND
```

### 4.2 理论值与定量精度核算

1. **一阶 RC 被测网络（选配闭环验证）理论真值**：
   - 取 $R_3 = 1.0\text{ k}\Omega$、$C_1 = 100\text{ nF}$，在 $f = 1.000\text{ kHz}$ 正弦激励下：
     $$f_c = \frac{1}{2\pi R_3 C_1} = 1591.5\text{ Hz}$$
     $$|H(j\omega)| = \frac{1}{\sqrt{1 + (f/f_c)^2}} \approx 0.8467, \qquad \angle H(j\omega) = -\arctan\!\left(\frac{f}{f_c}\right) \approx -32.14^\circ$$
   - 利用 CORDIC `PHASE/MODULUS` 解调实测出的幅值与相移，应与上述理论公式误差 $< 1\%$。
2. **Q1.31 量化与迭代误差核算**：
   - Q1.31 最低有效位 $1\text{ LSB} = 2^{-31} \approx 4.66 \times 10^{-10}$；
   - 选用 `PRECISION = 6`（24 次迭代），理论最大逼近误差约 $\le 2^{-20} \approx 9.5 \times 10^{-7}$，相比单精度 `float`（24-bit 尾数）几乎无损，而单次同时求解 $\cos\theta$ 与 $\sin\theta$ 仅需约 **6 个 CORDIC 迭代周期 + 少量读写开销**。

### 4.3 核实引脚分配表（严格避让 RMII / SWD / LD1）

| 逻辑信号 | MCU 引脚 | 复用外设 | 避让与说明 |
| :--- | :--- | :--- | :--- |
| `GPIO_BENCH_SW` | `PB0` | GPIO 推挽输出（高速） | 软件 FPU 耗时包络脉冲，避开 RMII/SWD/LD1 |
| `GPIO_BENCH_HW` | `PB1` | GPIO 推挽输出（高速） | 硬件 CORDIC 耗时包络脉冲 |
| `DAC_EXCIT`（选配） | `PA4` | `DAC1_OUT1` `[以 DS15137 核对]` | 发送 1 kHz 激励信号至 RC 被测网络 |
| `ADC_RESP`（选配） | `PA0` | `ADC1` 外部通道 `[以 DS15137 核对]` | 采入 RC 响应做 CORDIC 幅相解调 |
| `VCP_TX / RX` | 板载 ST-LINK VCP | `LPUART1` / 备用 USART | 与 C# 上位机核验真值 `[焊桥以 UM3616 核对]` |

### 4.4 本章硬件物料清单（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与推荐型号 | 规格参数 / 采购关键词 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **NUCLEO-C5A3ZG 开发板** | 片内集成 CORDIC 与 144 MHz Cortex-M33 FPU（纯片内运算无需额外购买芯片） | 已有 |
| 2 | **`[外购成品模块]`** | **24 MHz 8 通道逻辑分析仪 或 双通道示波器** | 用于直观测量 `PB0`（软件）与 `PB1`（CORDIC）高电平脉宽加速比 | 已有 / ¥40 |
| 3 | **`[自制电路/夹具]`** | **标准 RC 移相网络与计时探针转接小板（选配闭环）** | **自制详情见下方 4.5 节**（洞洞板焊装 1% 1.0 kΩ + 1% 100 nF C0G/薄膜标准 RC 移相网络 + 220 Ω 探针隔离电阻） | ~¥8（散件） |

### 4.5 `[自制电路/夹具]` 制作与上电前自检工艺

1. **制作要点**：在 `3×5 cm` 迷你洞洞板上焊接两路 `220 Ω` 串阻分别引出 `PB0`、`PB1` 至 2.54 mm 测试钩环（防止示波器探针误碰短接烧毁 GPIO）；旁边焊装由 `1.00 kΩ (0.1%~1%)` 电阻与 `100 nF (薄膜电容 CBB 或 1% 聚苯乙烯电容，勿用误差 ±20% 的廉价陶瓷电容)` 构成的标准一阶 RC 移相网络，作为可重复标定的“模拟黄金 DUT”。
2. **接入 NUCLEO-C5A3ZG 前自检（必做）**：用数字万用表电阻档与电容档实测 RC 网络的真实 $R_{\text{real}}$ 与 $C_{\text{real}}$（例如实测 $0.998\text{ k}\Omega$、$99.2\text{ nF}$），代入理论公式算出精确相移基准；确认探针通道间无短路后再插接开发板。

---

## 5. 单片机 FW 开发（C 语言 / STM32CubeC5 HAL2 + 零等待加速）

### 5.1 Q1.31 安全转换与 CORDIC 接口（`app_cordic.h`）

```c
#ifndef APP_CORDIC_H
#define APP_CORDIC_H

#include "stm32c5xx_hal.h"
#include <stdint.h>

typedef struct {
    uint32_t sw_cycles_1000;  /* 软件 FPU 算 1000 次 sinf+cosf 耗时 (CPU 周期) */
    uint32_t hw_cycles_1000;  /* 硬件 CORDIC 算 1000 次 cos+sin 耗时 (CPU 周期) */
    float    speedup_ratio;   /* 加速比 */
    float    max_abs_err;     /* 与双精度/单精度参考的最大绝对误差 */
} app_cordic_bench_t;

void App_CORDIC_Init(void);
void App_CORDIC_SinCos(float angle_rad, float *out_sin, float *out_cos);
void App_CORDIC_PhaseModulus(float x, float y, float *out_angle_rad, float *out_modulus);
float App_CORDIC_Sqrt(float x);
void App_CORDIC_RunBenchmark(app_cordic_bench_t *out);

#endif /* APP_CORDIC_H */
```

### 5.2 防溢出 Q1.31 转换、多函数封装与 DWT 周期对比实现（`app_cordic.c`）

```c
#include "app_cordic.h"
#include <math.h>

#ifndef M_PI
#define M_PI 3.14159265358979323846
#endif

extern hal_cordic_handle_t hcordic;

/* 安全浮点 -> Q1.31 饱和转换：彻底杜绝 +1.0f 溢出回卷为 -1.0 */
static inline int32_t f32_to_q31_sat(float val)
{
    if (val >= 0.99999994f) {
        return INT32_MAX;   /* 0x7FFFFFFF */
    }
    if (val <= -1.0f) {
        return INT32_MIN;   /* 0x80000000 */
    }
    return (int32_t)(val * 2147483648.0f);
}

static inline float q31_to_f32(int32_t q31)
{
    return (float)q31 * 4.6566128730773926e-10f; /* 2^-31 */
}

/* 将任意弧度折叠到 [-PI, +PI] 区间 */
static inline float wrap_angle_pi(float rad)
{
    const float two_pi = (float)(2.0 * M_PI);
    rad = fmodf(rad, two_pi);
    if (rad > (float)M_PI)  rad -= two_pi;
    if (rad < -(float)M_PI) rad += two_pi;
    return rad;
}

static void dwt_cycle_counter_enable(void)
{
    CoreDebug->DEMCR |= CoreDebug_DEMCR_TRCENA_Msk;
    DWT->CYCCNT = 0U;
    DWT->CTRL  |= DWT_CTRL_CYCCNTENA_Msk;
}

void App_CORDIC_Init(void)
{
    dwt_cycle_counter_enable();
}

/* 一次写入，同时高速获得 cos(theta) 与 sin(theta)（FOC 黄金原语） */
void App_CORDIC_SinCos(float angle_rad, float *out_sin, float *out_cos)
{
    hal_cordic_config_t cfg = {
        .function  = HAL_CORDIC_FUNCTION_COSINE,
        .precision = HAL_CORDIC_PRECISION_6CYCLES, /* 24 次迭代，误差 < 1e-6 */
        .scale     = HAL_CORDIC_SCALE_0,
        .nb_write  = HAL_CORDIC_NBWRITE_1,         /* 仅写角度，默认模长=1 */
        .nb_read   = HAL_CORDIC_NBREAD_2,          /* 连续读 cos 与 sin */
        .in_size   = HAL_CORDIC_INWIDTH_32BITS,
        .out_size  = HAL_CORDIC_OUTWIDTH_32BITS
    };
    (void)HAL_CORDIC_SetConfig(&hcordic, &cfg);

    int32_t in_q31 = f32_to_q31_sat(wrap_angle_pi(angle_rad) / (float)M_PI);
    int32_t out_q31[2] = {0, 0};

    /* 零等待批量/单次计算（精确 API 名以 CubeMX2 HAL2 头文件为准） */
    (void)HAL_CORDIC_CalculateZeroOverhead(&hcordic, &in_q31, out_q31, 1U, 10U);

    if (out_cos != NULL) *out_cos = q31_to_f32(out_q31[0]);
    if (out_sin != NULL) *out_sin = q31_to_f32(out_q31[1]);
}

/* 正交向量 (x, y) 一次求相位 atan2(y,x) 与模长 sqrt(x^2+y^2)，自动缩放防单位圆溢出 */
void App_CORDIC_PhaseModulus(float x, float y, float *out_angle_rad, float *out_modulus)
{
    /* 找最大绝对值并统一缩放到 <= 0.5，确保 sqrt(x^2+y^2) <= 0.707 < 1.0 绝不溢出 */
    float ax = fabsf(x);
    float ay = fabsf(y);
    float peak = (ax > ay) ? ax : ay;
    if (peak < 1e-12f) {
        if (out_angle_rad != NULL) *out_angle_rad = 0.0f;
        if (out_modulus   != NULL) *out_modulus   = 0.0f;
        return;
    }
    float gain = 0.5f / peak;

    hal_cordic_config_t cfg = {
        .function  = HAL_CORDIC_FUNCTION_PHASE,
        .precision = HAL_CORDIC_PRECISION_6CYCLES,
        .scale     = HAL_CORDIC_SCALE_0,
        .nb_write  = HAL_CORDIC_NBWRITE_2, /* 写入 x, y */
        .nb_read   = HAL_CORDIC_NBREAD_2,  /* 读出 phase/pi, modulus */
        .in_size   = HAL_CORDIC_INWIDTH_32BITS,
        .out_size  = HAL_CORDIC_OUTWIDTH_32BITS
    };
    (void)HAL_CORDIC_SetConfig(&hcordic, &cfg);

    int32_t in_q31[2]  = { f32_to_q31_sat(x * gain), f32_to_q31_sat(y * gain) };
    int32_t out_q31[2] = { 0, 0 };
    (void)HAL_CORDIC_CalculateZeroOverhead(&hcordic, in_q31, out_q31, 1U, 10U);

    if (out_angle_rad != NULL) *out_angle_rad = q31_to_f32(out_q31[0]) * (float)M_PI;
    if (out_modulus   != NULL) *out_modulus   = q31_to_f32(out_q31[1]) / gain;
}

/* 硬件平方根：利用二进制指数归一化将任意正数 x 映射入 CORDIC 收敛区 [0.25, 0.75) */
float App_CORDIC_Sqrt(float x)
{
    if (x <= 0.0f) return 0.0f;
    int exp2 = 0;
    float m = frexpf(x, &exp2); /* x = m * 2^exp2, m in [0.5, 1.0) */
    if ((exp2 & 1) != 0) {
        m *= 0.5f;              /* 保证指数为偶数，m 落入 [0.25, 0.5) 完美收敛区 */
        exp2 += 1;
    } else {
        m *= 0.25f;             /* 落在 [0.125, 0.25) 同样在 SCALE_0 有效区 [0.027, 0.75) 内 */
        exp2 += 2;
    }

    hal_cordic_config_t cfg = {
        .function  = HAL_CORDIC_FUNCTION_SQRT,
        .precision = HAL_CORDIC_PRECISION_6CYCLES,
        .scale     = HAL_CORDIC_SCALE_0,
        .nb_write  = HAL_CORDIC_NBWRITE_1,
        .nb_read   = HAL_CORDIC_NBREAD_1,
        .in_size   = HAL_CORDIC_INWIDTH_32BITS,
        .out_size  = HAL_CORDIC_OUTWIDTH_32BITS
    };
    (void)HAL_CORDIC_SetConfig(&hcordic, &cfg);

    int32_t in_q31 = f32_to_q31_sat(m);
    int32_t out_q31 = 0;
    (void)HAL_CORDIC_CalculateZeroOverhead(&hcordic, &in_q31, &out_q31, 1U, 10U);

    return ldexpf(q31_to_f32(out_q31), exp2 / 2);
}

/* 1000 点连续基准对比：软件 FPU vs 硬件 CORDIC（零重配循环，直击真实 FOC/FFT 吞吐） */
void App_CORDIC_RunBenchmark(app_cordic_bench_t *out)
{
    static int32_t s_angles_q31[1000];
    static float   s_angles_rad[1000];
    static float   s_sw_sin[1000], s_sw_cos[1000];
    static int32_t s_hw_out[2000];

    for (int i = 0; i < 1000; i++) {
        float rad = -((float)M_PI) + ((float)(2.0 * M_PI) * (float)i) / 1000.0f;
        s_angles_rad[i] = rad;
        s_angles_q31[i] = f32_to_q31_sat(rad / (float)M_PI);
    }

    /* 1. 测软件 FPU 1000 次 sinf + cosf（PB0 拉高供示波器观测） */
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_SET);
    uint32_t t0 = DWT->CYCCNT;
    for (int i = 0; i < 1000; i++) {
        s_sw_sin[i] = sinf(s_angles_rad[i]);
        s_sw_cos[i] = cosf(s_angles_rad[i]);
    }
    uint32_t sw_cyc = DWT->CYCCNT - t0;
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_0, GPIO_PIN_RESET);

    /* 2. 测硬件 CORDIC 一次配置后连续计算 1000 次 cos+sin（PB1 拉高供示波器观测） */
    hal_cordic_config_t cfg = {
        .function  = HAL_CORDIC_FUNCTION_COSINE,
        .precision = HAL_CORDIC_PRECISION_6CYCLES,
        .scale     = HAL_CORDIC_SCALE_0,
        .nb_write  = HAL_CORDIC_NBWRITE_1,
        .nb_read   = HAL_CORDIC_NBREAD_2,
        .in_size   = HAL_CORDIC_INWIDTH_32BITS,
        .out_size  = HAL_CORDIC_OUTWIDTH_32BITS
    };
    (void)HAL_CORDIC_SetConfig(&hcordic, &cfg);

    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_1, GPIO_PIN_SET);
    uint32_t t1 = DWT->CYCCNT;
    (void)HAL_CORDIC_CalculateZeroOverhead(&hcordic, s_angles_q31, s_hw_out, 1000U, 100U);
    uint32_t hw_cyc = DWT->CYCCNT - t1;
    HAL_GPIO_WritePin(GPIOB, GPIO_PIN_1, GPIO_PIN_RESET);

    /* 3. 计算最大绝对误差 */
    float max_err = 0.0f;
    for (int i = 0; i < 1000; i++) {
        float hw_cos = q31_to_f32(s_hw_out[2 * i + 0]);
        float hw_sin = q31_to_f32(s_hw_out[2 * i + 1]);
        float e1 = fabsf(hw_cos - s_sw_cos[i]);
        float e2 = fabsf(hw_sin - s_sw_sin[i]);
        if (e1 > max_err) max_err = e1;
        if (e2 > max_err) max_err = e2;
    }

    if (out != NULL) {
        out->sw_cycles_1000 = sw_cyc;
        out->hw_cycles_1000 = hw_cyc;
        out->speedup_ratio  = (hw_cyc > 0U) ? ((float)sw_cyc / (float)hw_cyc) : 0.0f;
        out->max_abs_err    = max_err;
    }
}
```

---

## 6. 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机）

### 6.1 本章指令集定义

1. **模式 A：类 SCPI ASCII 文本指令**

| 指令 | 响应示例 | 说明 |
| :--- | :--- | :--- |
| `MATH:SINCOS? 1.047197` | `OK SIN=0.866025,COS=0.500000` | 单点调用 CORDIC 计算 $\sin/\cos$ |
| `MATH:PHASE? 3.0 4.0` | `OK ANG=0.927295,MOD=5.000000` | 自动防溢出缩放求解 $\text{atan2}(y,x)$ 与模长 |
| `MATH:SQRT? 12.25` | `OK SQRT=3.500000` | 自动 `frexpf/ldexpf` 归一化求硬件平方根 |
| `MATH:BENCH?` | `OK SW=148200,HW=26400,SPEEDUP=5.61x,MAXERR=6.2e-7` | 执行 1000 点 DWT 基准对比并输出脉宽至 `PB0/PB1` |

2. **模式 B：Binary TLV 运算帧（`CMD_ID = 0x0305 CORDIC_CALC`）**
   - 请求负载（Little-Endian，9 字节）：`[op: uint8_t (0=SINCOS, 1=PHASE_MOD, 2=SQRT)][arg1: float32][arg2: float32]`
   - 响应负载（Little-Endian，10 字节）：`[status: uint16_t][res1: float32][res2: float32]`

### 6.2 C# / .NET 8+ 上位机双精度真值交叉验证与性能基准报告（`Ch09CordicVerifier.cs`）

```csharp
// Ch09CordicVerifier.cs - 第 9 章 CORDIC 精度真值核验与加速比压测上位机 (.NET 8+)
using System.Buffers.Binary;
using System.Text.Json;
using FctHost;

namespace Ch09CordicLab;

public sealed record CordicCheckItem(
    string Operation,
    double Arg1,
    double Arg2,
    double McuRes1,
    double RefRes1,
    double AbsErr1,
    double McuRes2,
    double RefRes2,
    double AbsErr2,
    bool Pass);

public static class Program
{
    private const ushort CmdCordicCalc = 0x0305;
    private const double Tolerance = 2.0e-6; // 24-iter CORDIC 严格精度门限

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, 115200, timeoutMs: 2000);

        Console.WriteLine($"IDN   -> {await client.SendScpiAsync("SYS:IDN?")}");
        string benchReply = await client.SendScpiAsync("MATH:BENCH?");
        Console.WriteLine($"BENCH -> {benchReply}");

        var items = new List<CordicCheckItem>();

        // 1. 测试边界角度（含 -PI、0、+PI/3、+PI 防溢出临界点）
        double[] angles = { -Math.PI, -Math.PI / 2.0, 0.0, Math.PI / 3.0, Math.PI * 0.9999 };
        foreach (double rad in angles)
        {
            var (sinMcu, cosMcu) = await CallCordicAsync(client, 0, (float)rad, 0f);
            double sinRef = Math.Sin(rad);
            double cosRef = Math.Cos(rad);
            double err1 = Math.Abs(sinMcu - sinRef);
            double err2 = Math.Abs(cosMcu - cosRef);
            items.Add(new CordicCheckItem(
                "SINCOS", rad, 0, sinMcu, sinRef, err1, cosMcu, cosRef, err2,
                err1 < Tolerance && err2 < Tolerance));
        }

        // 2. 测试大动态范围幅相解调（验证单位圆外自动缩放防饱和逻辑）
        (double x, double y)[] vectors = { (3.0, 4.0), (-12.5, 5.0), (0.001, -0.002) };
        foreach (var (x, y) in vectors)
        {
            var (angMcu, modMcu) = await CallCordicAsync(client, 1, (float)x, (float)y);
            double angRef = Math.Atan2(y, x);
            double modRef = Math.Hypot(x, y);
            double errAng = Math.Abs(angMcu - angRef);
            double errMod = Math.Abs(modMcu - modRef) / Math.Max(1.0, modRef);
            items.Add(new CordicCheckItem(
                "PHASE_MOD", x, y, angMcu, angRef, errAng, modMcu, modRef, errMod,
                errAng < 5e-6 && errMod < 5e-6));
        }

        // 3. 测试跨数量级硬件平方根
        double[] sqrts = { 0.0025, 2.0, 12.25, 10240.0 };
        foreach (double v in sqrts)
        {
            var (sqrtMcu, _) = await CallCordicAsync(client, 2, (float)v, 0f);
            double sqrtRef = Math.Sqrt(v);
            double relErr = Math.Abs(sqrtMcu - sqrtRef) / sqrtRef;
            items.Add(new CordicCheckItem(
                "SQRT", v, 0, sqrtMcu, sqrtRef, relErr, 0, 0, 0, relErr < 5e-6));
        }

        bool allPass = items.All(i => i.Pass);
        Console.WriteLine($"总核验项: {items.Count}, 全部通过: {allPass}");

        var report = new { TimestampUtc = DateTime.UtcNow, BenchSummary = benchReply, AllPass = allPass, Details = items };
        await File.WriteAllTextAsync(
            "ch09_cordic_verify.json",
            JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true }));
    }

    private static async Task<(float r1, float r2)> CallCordicAsync(
        FctClient client, byte op, float arg1, float arg2)
    {
        byte[] payload = new byte[9];
        payload[0] = op;
        BinaryPrimitives.WriteSingleLittleEndian(payload.AsSpan(1, 4), arg1);
        BinaryPrimitives.WriteSingleLittleEndian(payload.AsSpan(5, 4), arg2);

        FctBinaryResponse resp = await client.SendBinaryAsync(CmdCordicCalc, payload);
        if (resp.StatusCode != 0x0000)
            throw new InvalidOperationException($"CORDIC 计算失败: 0x{resp.StatusCode:X4}");

        float r1 = BinaryPrimitives.ReadSingleLittleEndian(resp.Body.AsSpan(0, 4));
        float r2 = BinaryPrimitives.ReadSingleLittleEndian(resp.Body.AsSpan(4, 4));
        return (r1, r2);
    }
}
```

---

## 7. 调试（示波器抓波要点与排错表）

### 7.1 关键抓波要点
1. **硬件加速比可视化**：执行 `MATH:BENCH?`，用示波器或逻辑分析仪同时抓 `PB0`（软件 FPU 1000 点）与 `PB1`（CORDIC 1000 点）的高电平宽度：在 144 MHz 下，可直观看到 `PB0` 脉宽约 `~1.0 ms`，而 `PB1` 仅约 `~0.18 ms`（**实测加速约 4~6 倍**；若改用 `LPDMA1` 异步搬运，CPU 占用率甚至趋近于 0）。
2. **临界点 `±π` 跳变排查**：在逻辑验证中重点观察 `rad = +3.14159` 时 `cos` 是否稳定输出 `-1.000000` 而非错误翻转成 `+1.0`。

### 7.2 常见问题排错表

| 故障现象 | 高概率根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| 输入角度 $+\pi$ 时结果瞬间反向或符号突变 | `val = +1.0f` 乘以 $2^{31}$ 后强转 `int32_t` 发生有符号整数溢出，变成 `0x80000000 (-1.0)` | 必须使用带饱和钳位的 `f32_to_q31_sat()`，将上限锁死在 `INT32_MAX (0x7FFFFFFF)` |
| `PHASE` 计算模长永远卡在 `1.0` | 输入的 `(x, y)` 满足 $\sqrt{x^2+y^2} > 1.0$，超出 CORDIC 单位圆动态范围导致结果饱和 | 调用前先找出 $\max(|x|,|y|)$，按 `gain = 0.5f / peak` 等比例缩放进单位圆，读出模长后再除以 `gain` |
| 单次调用 CORDIC 反而比直接算 `sinf()` 还慢 | 每次算 1 个点都重新调用 `HAL_CORDIC_SetConfig()` 写 CSR 寄存器，配置开销抵消了加速收益 | 在 FOC 或批量处理中，**仅初始化配置一次 CSR**，循环内直接连续读写 `WDATA/RDATA`（或上 `LPDMA1`） |
| `SQRT(0.95)` 结果严重偏错 | `SCALE=0` 时硬件 `SQRT` 仅在 $[0.027, 0.75)$ 内收敛 | 使用 `frexpf()` 将尾数缩放至 `[0.125, 0.5)` 且保持指数为偶数，算完后用 `ldexpf()` 还原 |

---

## 8. 步骤手册（可复现操作清单）

1. **CubeMX2 工程配置**：
   - 在 `Computing` 分类下使能 **`CORDIC`** 外设（无需分配任何外部专用引脚）；
   - 配置 `PB0`、`PB1` 为高速推挽输出（默认 Low）；保持 ST-LINK VCP 串口连通。
2. **集成固件与编译**：加入 `app_cordic.c`，在主循环或 SCPI 解析器中绑定 `MATH:*` 与 `0x0305` 指令，编译烧录（开启 `-O2` 优化以公平对比软件 FPU 性能）。
3. **运行精度与加速比验证**：连接逻辑分析仪/示波器至 `PB0/PB1`，运行 `dotnet run -- COM3`，检查：
   - 终端打印的 `SPEEDUP` 是否达 `4x ~ 6x` 且 `MAXERR < 2e-6`；
   - `ch09_cordic_verify.json` 中全部 12 组测试点 `AllPass = true`。
4. **选配 RC 移相闭环实验**：接入 4.5 节自制的 `1 kΩ + 100 nF` RC 小板，联调 Ch07 `DAC` 1 kHz 激励与 Ch06 `ADC` 采样，用 `App_CORDIC_PhaseModulus()` 实测相移是否接近理论值 `-32.1°`。

---

## 9. 总结

本章深挖了 STM32C5A3ZGT6 的 **CORDIC 硬件数学协处理器**，攻克了定点数落地工程的三大关卡：
- **安全定点转换**：饱和钳位 Q1.31、单位圆自动缩放与 `frexpf/ldexpf` 动态量程归一化，彻底消灭溢出和收敛域陷阱；
- **真实性能红利**：单次配置 + Zero-Overhead 连续计算（或 `LPDMA1` 流水），使 1000 点三角变换提速 4~6 倍，直接服务于 [系统 3：闭环电机与执行器控制系统](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) 的 20 kHz FOC 实时环路；
- **自动化真值校验**：用 C#/.NET 8+ 双精度标准库对下位机进行全边界自动化回归测试。

**下一章衔接**：至此，STM32C5A3ZGT6 的整个模拟与数学加速子系统（ADC/DAC/COMP/CORDIC）全部通关！下一步正式进入板级串行通信总线家族的第一站——请继续学习 [第 10 章：I2C FM+ / SMBus / PMBus 总线协议](./ch10-i2c-smbus-pmbus.md)。
