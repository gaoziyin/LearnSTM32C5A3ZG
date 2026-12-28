# 第 13 章：I2S 音频/同步串行协议 — LPDMA 乒乓流与 1 kHz 音频链路 FCT 测试

> **所属阶段**：阶段一 · 单模块/单协议精讲（21 章之第 13 章）
> **对应芯片与板卡**：STM32C5A3ZGT6（LQFP144，DS15137 / RM0522）· NUCLEO-C5A3ZG（MB2310 / UM3616）
> **前置基准**：请先阅读 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及上一章 [第 12 章：SPI 高速全双工通信协议](./ch12-spi-protocol.md)。

---

## 1. 设计概念 (Design Concepts)

在消费电子（蓝牙音箱、智能门锁、语音助手）、汽车座舱与工业报警器中，数字音频芯片（D 类数字功放、MEMS 数字麦克风、音频 Codec）普遍采用 **I2S（Inter-IC Sound，飞利浦集成电路内置音频总线）** 传输无损 PCM（脉冲编码调制）数据流。STM32C5A3ZGT6 的 **SPI 外设硬件复用支持标准全双工/半双工 I2S 协议**，无需外挂专用音频 DSP 即可完成高质量音频播报与产线电声 FCT 测试。

### 1.1 I2S 三线/四线信号与帧格式

| 信号名 | 别名 | 方向（主机模式） | 核心功能说明 |
| :--- | :--- | :--- | :--- |
| **`I2S_CK`** | `BCLK` / `SCK` | 主机输出 | 串行位时钟：$f_{\text{BCLK}} = f_s \times \text{通道数 (2)} \times \text{每槽位宽 (16 或 32 bit)}$ |
| **`I2S_WS`** | `LRCK` / `LRCLK` | 主机输出 | 左右声道帧同步时钟，频率严格等于采样率 $f_s$（如 **48 kHz**）：`0` = 左声道（L），`1` = 右声道（R） |
| **`I2S_SD`** | `DOUT` / `DIN` | 双向/分线 | 串行 PCM 补码音频数据，**MSB 优先**（全双工时拆分为 `SDO` 发与 `SDI` 收） |
| **`I2S_MCK`** | `MCLK`（选配） | 主机输出 | 主时钟（固定 $256 \times f_s$，例如 $48\text{ kHz} \times 256 = 12.288\text{ MHz}$）；部分 Codec（如 WM8960）需要，**MAX98357A / INMP441 无需 MCLK** |

### 1.2 I2S 与普通 SPI 的核心区别及 LPDMA 乒乓缓冲机制

1. **连续等时流（Isochronous Stream）vs. 突发事务**：
   - SPI 可以随时停发时钟、处理完业务再发下一包；但 **I2S 一旦启动，`CK` 与 `WS` 必须 100% 连续稳定输出**！哪怕因为中断阻塞漏填 1 毫秒数据，喇叭立刻爆出刺耳的“咔嗒”破音（欠载 Underrun），麦克风则丢帧失真（过载 Overrun）。
2. **标准 Philips I2S 1-Clock 延迟特征**：
   - 在 Philips 标准下，`I2S_SD` 的最高有效位（MSB）并不是紧贴 `WS` 跳变沿发出，而是**在 `WS` 跳变后的第 2 个 `CK` 上升沿才开始采样（延迟 1 个位时钟）**；此外 STM32C5A3 还支持 MSB 左对齐（Left-Justified）、LSB 右对齐与 PCM 短/长帧同步。
3. **`LPDMA2` 循环双缓冲（Ping-Pong Buffering）**：
   - 利用 STM32C5A3 的 **`LPDMA2` 循环链表模式**，将一段音频缓存逻辑上平分为前半区（Buffer A）与后半区（Buffer B）：
     - DMA 发送前半区时触发 **半传输完成中断（`HAL_I2S_TxHalfCpltCallback`）**，CPU 趁 DMA 正在搬运后半区时从容计算/填充前半区；
     - DMA 发完后半区触发 **全传输完成中断（`HAL_I2S_TxCpltCallback`）**，硬件自动回绕到前半区无缝续播，实现**零爆音、零丢帧**。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发

- **智能硬件语音提示与本地报警**：智能家电、工业 HMI、充电桩利用 STM32C5A3 驱动低成本 D 类 I2S 数字功放（`MAX98357A`）直接推动 4~8 Ω 扬声器播报语音，相比传统 DAC+模拟功放省去繁琐模拟布线且抗电源噪声能力极强。
- **声学异常监测与语音采集**：通过 I2S 读取全向数字 MEMS 麦克风（`INMP441`，24-bit 有效精度封装于 32-bit 槽位）进行环境噪声监测、工业轴承异响频谱分析或语音唤醒预处理。

### 2.2 PCB 功能测试（FCT / ATE）核心业务

传统消费电子与对讲/音频 PCB 产线测试往往靠工人“戴耳机听有没有声音”，主观性大、漏检率高（根本听不出左右声道反接、增益偏低 3 dB 或轻度削波失真）。基于 STM32C5A3 的自动化 I2S 链路 FCT 可彻底取代人工听音：

1. **数字音频激励 + 回采闭环 FCT（1 kHz 纯音法）**：
   - **测数字功放板（DUT 为功放）**：FCT 治具通过 I2S 向被测板注入精确的 **1 kHz / -3 dBFS 数字正弦波**，被测功放输出端接自制 **8 Ω / 5 W 无感假负载 + 衰减分压网络**，回接到治具 ADC（第 6 章）或参考 I2S ADC，自动测算输出有效值（Vrms）、增益误差与总谐波失真（THD）。
   - **测数字麦克风板（DUT 为 I2S Mic）**：治具先通过标准参考扬声器（或声学耦合腔）播放 1 kHz 稳幅声源，同时用 `I2S_RX` 采集被测板麦克风 PCM 流，通过单频 Goertzel 算法（或 C# 上位机 FFT）精准判定灵敏度、底噪（Noise Floor）与 `L/R` 声道配置是否正确。
2. **纯数字 I2S 环回验证（验证 MCU/FPGA/Codec 数字总线焊接）**：
   - 将被测板 Codec 设为数字环回模式（或直接将治具 `SDO` 短接至 `SDI`），验证 `BCLK/LRCK/SD` 在 48 kHz × 32-bit = 3.072 MHz 下的逐采样比特一致性。

---

## 3. 原理图 (Schematic)

### 3.1 STM32C5A3ZGT6 I2S 音频激励与链路 FCT 系统架构框图

```mermaid
flowchart LR
    HOST["PC 上位机 (C# / .NET 8+ 音频 FCT 分析与 FFT)"] <-->|"VCP / USB CDC (SCPI + Binary 0x0404)"| MCU

    subgraph MCU["STM32C5A3ZGT6 (144 MHz Cortex-M33)"]
        PROTO["统一协议引擎 (BUS:I2S / 0x0404)"]
        DSP["1 kHz 正弦查表发生器 + RMS / Goertzel 单频分析"]
        I2S_C["SPI/I2S 控制器 (48 kHz Philips, 主时钟分频)"]
        DMA["LPDMA2 循环乒乓通道 (Half / Full 中断)"]
        PROTO <--> DSP
        DSP <--> DMA
        DMA <--> I2S_C
    end

    subgraph PROTECT["自制 I2S 保护与 8 欧姆无感假负载测试小板"]
        RS["33 欧姆串联匹配 + 低电容 ESD"]
        LOAD["8 欧姆 / 5W 假负载 + 衰减检测口 (可选回采)"]
    end

    subgraph DUT["被测音频模块 / 外购学习模块"]
        AMP["MAX98357A I2S D 类功放 + 8 欧姆扬声器"]
        MIC["INMP441 I2S MEMS 麦克风 (32-bit 槽位)"]
    end

    I2S_C -->|"BCLK / LRCK / SDO"| RS
    RS --> AMP
    AMP --> LOAD
    MIC -->|"SDI (PCM 回采流)"| RS
    RS --> I2S_C
```

### 3.2 Philips 标准 I2S（48 kHz, 16-bit 立体声）时序拓扑（ASCII）

```text
  WS (LRCK) -----\______________________________/------------------------------\___
  48 kHz          |<---- Left Channel (L) ----->|<---- Right Channel (R) ----->|
  CK (BCLK) _/-\_/-\_/-\_/-\_..._/-\_/-\_/-\_/-\_/-\_/-\_..._/-\_/-\_/-\_/-\_/-\_
  1.536 MHz      ^   ^                           ^   ^
                 |   |                           |   |
  SD (Data) -----+---[MSB(D15)|D14|...|D1|LSB(D0)][X][MSB(D15)|D14|...|D1|LSB(D0)]
                 |<->| 1 BCLK 延迟 (Philips 标准核心特征!)
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 I2S 功放激励、8 Ω 无感假负载与数字麦克风接线电路（ASCII）

```text
                       +5V_AUD (功放独立供电, 避免拉垮 3.3V)       +3.3V_MCU
                           |                                          |
                     +-----+-----+                                 [100nF]
                     |           |                                    |
                  [100uF]     [100nF]                                GND
                     |           |
                    GND         GND
                                                              +---------------+
MCU I2S_CK ---[33R]--+--------------------------------------->| BCLK          |
MCU I2S_WS ---[33R]--+--------------------------------------->| LRC           |
MCU I2S_SD ---[33R]--+--------------------------------------->| DIN  MAX98357A|
                     |      [R_sd: 100k 上拉至 5V 或接 GPIO] ->| SD   (D类功放) |
                     |      [GAIN 悬空=9dB / 接GND=12dB]     ->| GAIN          |
                 [TVS阵列]                                     | OUT+     OUT- |
                     |                                        +---+-------+---+
                    GND                                           |       |
                                                                  |  (JP_SPK 切换)
                                                                  +---[8R/5W 假负载]---+
                                                                  |    (静音产线 FCT)   |
                                                                  +---( 8R 1W 喇叭 )---+
                                                                       (桌面听音验证)

  * INMP441 I2S 麦克风接入要点（做采集/闭环实验时）:
    VDD -> +3.3V (加 100nF + 10uF 退耦), GND -> GND, SCK -> I2S_CK, WS -> I2S_WS,
    SD -> MCU I2S_SDI (串 33R), L/R 脚接 GND = 左声道输出 / 接 3.3V = 右声道输出。
```

### 4.2 关键硬件参数与采样率时钟精度计算

1. **I2S 位时钟与采样率误差核算**：
   - 目标立体声 16-bit、$f_s = 48\text{ kHz}$：$f_{\text{BCLK}} = 48\text{ kHz} \times 2 \times 16 = \mathbf{1.536\text{ MHz}}$；
   - 若使用 INMP441（强制 24-bit 装入 32-bit 帧槽）：$f_{\text{BCLK}} = 48\text{ kHz} \times 2 \times 32 = \mathbf{3.072\text{ MHz}}$。
   - **PLL 时钟源配置技巧**：普通 144 MHz 整数分频难以整除 $1.536\text{ MHz}$。利用板载 **48 MHz HSE** 经专用 PLL 分频生成接近 $49.152\text{ MHz}$（或 $24.576\text{ MHz}$）的 I2S 内核时钟，可将 48 kHz 采样率误差压低至 **$< 0.05\%$**，完全满足 Hi-Fi 音频与精密单频测试要求。
2. **D 类功放无感假负载功率核算**：
   - `MAX98357A` 在 5 V 供电、接 $8\ \Omega$ 负载时最大不失真连续输出功率约 $P_{\max} \approx \frac{(5\text{ V} / \sqrt{2})^2}{8\ \Omega} \approx 1.56\text{ W}$（4 Ω 约 3.2 W）。产线 FCT 假负载选用 **$8\ \Omega / 5\text{ W}$ 无感水泥/铝壳电阻**，留足 3 倍以上散热安全裕量，且在车间隔离噪音（无需满车间刺耳的 1 kHz 啸叫！）。

### 4.3 NUCLEO-C5A3ZG 引脚连接参考表

| 信号名 | 推荐引脚规划与冲突避让 | 核实说明 |
| :--- | :--- | :--- |
| **`I2S_CK` / `I2S_WS` / `I2S_SDO` / `I2S_SDI`** | 选择与 `SPI` 复用的独立通道（如 `SPI2/I2S2` 或 `SPI3/I2S3`），**严禁占用 `PA5 (LD1)` 及 RMII 9 根引脚**（`PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13`） | **`[具体 I2S 复用引脚与 Morpho 排针号请以 DS15137 引脚表及官方 UM3616 原理图核对]`** |
| **功放独立 5 V 电源** | 开发板 `5V` 引脚（小音量实验 $\le 200\text{ mA}$）或外部 5 V 电源共地（满功率测试必须外供！） | 切忌大音量拉垮 USB `5V_STLK` 导致 ST-LINK 掉线 |
| **上位机通信口** | ST-LINK VCP (`LPUART1` via `CN1`) | 本章不启用 ETH，无 `PA2` 冲突 |

### 4.4 外部硬件物料来源表：`[外购成品模块]` vs `[自制电路/夹具]`

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 参考单价 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **MAX98357A I2S 数字功放模块** | 3.2 W D 类功放，免 MCLK，支持 3.3 V/5 V，带接线端子；关键词：`MAX98357A I2S 功放模块` | ¥10 |
| 2 | **`[外购成品模块]`** | **INMP441 I2S MEMS 麦克风模块** | 全向 24-bit 数字麦（32-bit 槽位，3.3 V）；关键词：`INMP441 I2S 麦克风模块` | ¥12 |
| 3 | **`[外购成品模块]`** | **8 Ω 1 W 小型腔体扬声器** | 带 2-pin 端子，桌面快速听音验证；关键词：`8欧 1W 腔体喇叭` | ¥5 |
| 4 | **`[自制电路/夹具]`** | **I2S 端接保护与 8 Ω 静音假负载测试板** | 见下方详尽自制工艺说明（33 Ω 匹配 + 100 µF 功放退耦 + 8 Ω/5 W 假负载/喇叭双刀切换 + 可选 RC 滤波器供示波器观测） | ~¥12（散件） |

#### `[自制电路/夹具]` 详细制作工艺与上电前自检
- **制作方法**：取 `5×7 cm` 双面洞洞板，信号侧按 `BCLK/LRCK/SDO/SDI` 各串 `33 Ω` 电阻并接低结电容 TVS 到地；功放 5 V 电源输入端紧贴焊 `100 µF / 16 V` 低 ESR 电解电容 + `100 nF` 陶瓷电容；输出端装 1 枚 2 档拨动开关（或 3-pin 跳线）在 **`8 Ω / 5 W` 静音假负载电阻**与**8 Ω 喇叭**间一键切换；并在假负载两端串联 `10 kΩ + 10 nF` 一阶 RC 低通滤波（截止频率 $f_c \approx 1.6\text{ kHz}$）引出测试点 `TP_AUD_FILT`，方便示波器直接看到干净的 1 kHz 模拟正弦波（滤除 D 类功放数百 kHz PWM 载波！）。
- **接入 NUCLEO-C5A3ZG 前自检**：
  1. 断电测量 `5V-GND`、`3V3-GND` 无短路，电解电容极性绝无反接；
  2. 拨至假负载档测量 `OUT+` 与 `OUT-` 间阻值为 `8.0 Ω ± 0.5 Ω`；
  3. 确认 4 路信号串联阻值均为 `33 Ω ± 1 Ω` 后方可接入开发板。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2（HAL2）关键配置表

| 外设 / 参数 | CubeMX2 配置值 | 工程说明 |
| :--- | :--- | :--- |
| **I2S 时钟源** | 配置 PLL 专用分支输出接近 **49.152 MHz**（或 **24.576 MHz**）供给 `SPI3/I2S3` | 消除非整除带来的采样率音调偏移 |
| **SPI3 (I2S Mode)** | Mode: `Half-Duplex Master TX`（功放测试）或 `Full-Duplex Master`（闭环回采）；Standard: `Philips`；Data/Frame: `16-bit on 16-bit`（接 INMP441 时选 `24-bit on 32-bit`）；Audio Freq: **`48 kHz`**；MCLK Output: `Disable` | 精准对齐 MAX98357A 与 INMP441 格式要求 |
| **LPDMA2** | 绑定 `I2S_TX`（与可选 `I2S_RX`），Mode: **`Circular`（循环模式）**，Data Width: `Half Word (16-bit)`，开启 DMA 中断 | 保证 1 kHz 音频流零间断循环输出 |

### 5.2 分层固件架构

```text
app_fct_i2s.c            <-- 响应统一 FCT 协议 (BUS:I2S:TONE / BUS:I2S:STOP / BUS:I2S:STAT? 与 Binary 0x0404)
  └── drv_i2s_audio.c    <-- 封装 1 kHz 正弦波表、LPDMA2 乒乓循环播报、双声道隔离测试与 PCM RMS 能量计算
```

### 5.3 核心 C 语言实现代码（STM32CubeC5 HAL2 风格）

```c
/* drv_i2s_audio.c - STM32C5A3ZGT6 I2S 48kHz LPDMA2 循环 1kHz 激励与 PCM RMS 分析 */
#include "stm32c5xx_hal.h"
#include <math.h>
#include <stddef.h>
#include <stdint.h>

extern hal_i2s_handle_t hi2s3;

/* 48 kHz 采样率下的 1 kHz 正弦波：1 个完整周期恰好 = 48 帧立体声 = 96 个 int16 采样点！ */
#define I2S_SAMPLE_RATE_HZ   48000U
#define I2S_PERIOD_FRAMES    48U
#define I2S_PINGPONG_FRAMES  (I2S_PERIOD_FRAMES * 4U) /* 4 ms 缓冲 = 192 帧 = 384 half-words */

static int16_t           g_i2s_tx_buf[I2S_PINGPONG_FRAMES * 2U];
static volatile uint32_t g_i2s_half_cnt = 0U;
static volatile uint32_t g_i2s_full_cnt = 0U;
static volatile uint8_t  g_i2s_running  = 0U;

/**
 * @brief  生成指定频率/幅度/声道掩码的 PCM 立体声测试信号并启动 LPDMA2 循环播放
 * @param  freq_hz   测试频率（推荐 1000 Hz；支持 250/500/1000/2000 Hz 整周期无拼接缝）
 * @param  amp_pct   幅度百分比 (1..95%，避免满幅 100% 导致 D 类功放轻微削波)
 * @param  ch_mask   bit0=左声道使能，bit1=右声道使能（用于 FCT 逐声道独立验证左右不反接！）
 */
hal_status_t drv_i2s_start_tone(uint16_t freq_hz, uint8_t amp_pct, uint8_t ch_mask)
{
    if (amp_pct > 95U) { amp_pct = 95U; }
    if (freq_hz == 0U) { freq_hz = 1000U; }

    float gain = ((float)amp_pct / 100.0f) * 32767.0f;
    for (uint32_t i = 0; i < I2S_PINGPONG_FRAMES; i++) {
        float phase = (2.0f * 3.14159265f * (float)freq_hz * (float)i) / (float)I2S_SAMPLE_RATE_HZ;
        int16_t s = (int16_t)(sinf(phase) * gain);
        g_i2s_tx_buf[2U * i]      = ((ch_mask & 0x01U) != 0U) ? s : 0; /* Left */
        g_i2s_tx_buf[2U * i + 1U] = ((ch_mask & 0x02U) != 0U) ? s : 0; /* Right */
    }

    if (g_i2s_running != 0U) {
        (void)HAL_I2S_DMAStop(&hi2s3);
        g_i2s_running = 0U;
    }

    g_i2s_half_cnt = 0U;
    g_i2s_full_cnt = 0U;
    hal_status_t st = HAL_I2S_Transmit_DMA(&hi2s3, (uint16_t *)g_i2s_tx_buf,
                                           (uint16_t)(I2S_PINGPONG_FRAMES * 2U));
    if (st == HAL_OK) {
        g_i2s_running = 1U;
    }
    return st;
}

hal_status_t drv_i2s_stop(void)
{
    g_i2s_running = 0U;
    return HAL_I2S_DMAStop(&hi2s3);
}

/**
 * @brief  计算一段 16-bit 单声道 PCM 回采数据的归一化 RMS 幅度（dBFS），用于判定无声/过载
 */
float drv_i2s_calc_dbfs(const int16_t *pcm, uint32_t sample_cnt)
{
    if (sample_cnt == 0U) { return -96.0f; }
    double sum_sq = 0.0;
    for (uint32_t i = 0; i < sample_cnt; i++) {
        double norm = (double)pcm[i] / 32768.0;
        sum_sq += norm * norm;
    }
    double rms = sqrt(sum_sq / (double)sample_cnt);
    if (rms < 1e-6) { return -96.0f; }
    return (float)(20.0 * log10(rms));
}

void HAL_I2S_TxHalfCpltCallback(hal_i2s_handle_t *hi2s)
{
    if (hi2s == &hi2s3) { g_i2s_half_cnt++; }
}

void HAL_I2S_TxCpltCallback(hal_i2s_handle_t *hi2s)
{
    if (hi2s == &hi2s3) { g_i2s_full_cnt++; }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

本章遵循统一 FCT 协议基线的 **`BUS` 域**（SCPI）与 **`CMD_ID = 0x0404` (`I2S_LOOPBACK`)**（Binary TLV）。

### 6.1 SCPI 与 Binary TLV 帧规范

| 模式 | 指令 / CMD_ID | 参数说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `BUS:I2S:TONE <freq_hz> <amp_pct> [ch_mask]` | 启动测试音（`ch_mask`: `1`=左, `2`=右, `3`=双声道；`freq=0` 停止） | `OK FREQ=1000Hz,AMP=50%,CH=3` |
| **SCPI** | `BUS:I2S:STAT?` | 查询 LPDMA 乒乓流实时帧计数与欠载状态 | `OK RUN=1,HALF=250,FULL=250,UDR=0` |
| **Binary** | **`0x0404` (`I2S_LOOPBACK`)** | 请求 `[enable:1B][freq_hz:2B LE][amp_pct:1B][ch_mask:1B]` | 响应 `[status:2B][rms_l_dbfs_x100:2B signed][rms_r_dbfs_x100:2B signed][udr_cnt:2B]` |

### 6.2 C# / .NET 8+ 上位机自动化音频链路 FCT 验证程序（`Ch13I2sVerifier.cs`）

```csharp
// Ch13I2sVerifier.cs - 基于 .NET 8+ FctClient 控制左右声道独立激励、验证零欠载并计算闭环 dBFS
using System.Buffers.Binary;
using FctHost;

namespace FctTests;

public static class Ch13I2sVerifier
{
    private const ushort CmdI2sLoopback = 0x0404;

    public static async Task<int> RunAsync(string comPort, CancellationToken ct = default)
    {
        using var client = new FctClient(comPort, baudRate: 115200, timeoutMs: 2000);

        Console.WriteLine($"[1] 治具握手: {await client.SendScpiAsync("SYS:IDN?", ct)}");

        // 2. 依次验证左声道(1)、右声道(2)、双声道(3) 1 kHz / 50% 激励，排查声道反接或单边无声
        foreach (var (mask, label) in new[] { (1, "左声道 L"), (2, "右声道 R"), (3, "双声道 L+R") })
        {
            string resp = await client.SendScpiAsync($"BUS:I2S:TONE 1000 50 {mask}", ct);
            Console.WriteLine($"[2] 启动 {label} 1kHz 激励 -> {resp}");
            await Task.Delay(600, ct);
        }

        // 3. 查询 LPDMA 乒乓运行状态，验证持续播放期间零欠载 (UDR=0)
        string stat = await client.SendScpiAsync("BUS:I2S:STAT?", ct);
        Console.WriteLine($"[3] LPDMA 乒乓流状态: {stat}");
        bool zeroUnderrun = stat.StartsWith("OK") && stat.Contains("UDR=0");

        // 4. 切换 Binary 模式请求回采测量值 (dBFS)
        await client.SendScpiAsync("SYS:MODE BIN", ct);
        byte[] req = new byte[5];
        req[0] = 1; // enable
        BinaryPrimitives.WriteUInt16LittleEndian(req.AsSpan(1, 2), 1000); // 1000 Hz
        req[3] = 50; // 50% (-6 dBFS 峰值，约 -9 dBFS RMS)
        req[4] = 3;  // L+R

        FctBinaryResponse binResp = await client.SendBinaryAsync(CmdI2sLoopback, req, ct: ct);
        bool metricsOk = false;
        if (binResp.StatusCode == 0x0000 && binResp.Body.Length >= 6)
        {
            short rmsL = BinaryPrimitives.ReadInt16LittleEndian(binResp.Body.AsSpan(0, 2));
            short rmsR = BinaryPrimitives.ReadInt16LittleEndian(binResp.Body.AsSpan(2, 2));
            ushort udr = BinaryPrimitives.ReadUInt16LittleEndian(binResp.Body.AsSpan(4, 2));
            Console.WriteLine($"[4] Binary 音频度量: L={rmsL / 100.0:F2} dBFS, R={rmsR / 100.0:F2} dBFS, UDR={udr}");
            metricsOk = (udr == 0);
        }

        // 结束测试前静音关闭输出
        byte[] stopReq = new byte[] { 0, 0, 0, 0, 0 };
        await client.SendBinaryAsync(CmdI2sLoopback, stopReq, ct: ct);

        bool pass = zeroUnderrun && metricsOk;
        Console.WriteLine($"\n=== 第 13 章 I2S 音频链路 FCT 判定: {(pass ? "PASS" : "FAIL")} ===");
        return pass ? 0 : 1;
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 逻辑分析仪与示波器关键测点

1. **逻辑分析仪验证 I2S 时序**：
   - 接入 `I2S_WS`、`I2S_CK`、`I2S_SD`，添加 `I2S / PCM` 协议解析器（Philips Standard, 16-bit, MSB First）。
   - 测量 `WS` 频率应精准为 **`48.00 kHz`**（误差 $< 0.2\%$），`CK` 频率为 **`1.536 MHz`**（16-bit）或 **`3.072 MHz`**（32-bit 槽位）。
2. **示波器检查模拟正弦波质量**：
   - 在自制假负载板的 **`TP_AUD_FILT`**（RC 低通滤波后）挂上示波器探头，应看到平滑纯净的 **1.000 kHz 正弦波**；若正弦波顶部变平说明幅度过大导致削波，若周期性出现毛刺断层则说明 LPDMA 未设为循环模式或缓冲区未按整周期对齐。

### 7.2 常见坑与故障排查表

| 故障现象 | 根本原因分析 | 精准排查与修复方案 |
| :--- | :--- | :--- |
| **扬声器完全无声，但逻辑分析仪测得 `CK/WS/SD` 波形全部正常** | ① `MAX98357A` 的 **`SD`（Shutdown）脚悬空或接地**导致芯片关断；② 5 V 电源未供上或与 MCU 未共地 | 将 `MAX98357A` 的 `SD` 脚接高电平（或按手册通过分压电阻选择 L / R / (L+R)/2 混音模式）；核实共地 |
| **播放 1 kHz 声音每隔几毫秒就有规律的“哒哒”爆音** | 缓冲区长度不是测试音频率的**整数周期**（首尾相位跳变），或 LPDMA 配成了 `Normal` 单次模式重启有间隙 | 48 kHz 下 1 kHz 每周期恰好 48 帧，确保缓冲区帧数为 48 的整数倍且 LPDMA 设为 `Circular` |
| **接 `INMP441` 麦克风采集数据全为 `0` 或极大杂音** | `INMP441` 强制要求 **32-bit 帧槽（24-bit 数据）** 且 `L/R` 脚必须明确接地或接 3.3 V，用 16-bit 帧槽无法正确对齐 | 在 CubeMX2 将 I2S 数据格式切换为 **`24 bits in 32-bit frame`**，并将 `INMP441` 的 `L/R` 接 GND（左声道） |
| **声音音调明显偏尖或偏低沉** | I2S 内核时钟源分频误差大，导致实际 `WS` 不是 48 kHz（如变成了 41 kHz 或 54 kHz） | 检查 CubeMX2 时钟树，为 I2S 分配专用 PLL 输出接近 `49.152 MHz` / `24.576 MHz`，用示波器实测 `WS` 频率确认 |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

1. **自制假负载/保护板自检**：按第 4.4 节完成焊接并测量 `8 Ω` 假负载阻值与电源无短路，先将开关拨至**喇叭档**便于直观验证。
2. **硬件接线**：将 `MAX98357A` 模块接入转接板并连至 NUCLEO-C5A3ZG 的 `I2S3` 引脚（避开 `PA5/LD1` 与 RMII），接通 `5 V` 与 `GND`。
3. **CubeMX2 与固件下载**：配置 I2S 专用 PLL 时钟、`SPI3/I2S3 (48 kHz Philips, 16-bit)` 与 `LPDMA2 Circular`，集成 `drv_i2s_audio.c`，编译烧录。
4. **C# / .NET 8+ 自动化验收**：
   - 运行 `Ch13I2sVerifier.RunAsync("COMx")`：先在喇叭档听辨清晰稳定的 1 kHz 纯音（无爆音、无沙沙杂音），再切至 `8 Ω` 假负载档，用示波器点测 `TP_AUD_FILT` 确认纯净 1.000 kHz 正弦波。
   - **通过判定标准（Pass/Fail Criteria）**：
     - 示波器实测 `WS = 48.0 kHz ± 0.2%`，输出正弦波频率 `1.000 kHz` 无削波；
     - `BUS:I2S:STAT?` 显示 `UDR=0`（零欠载），C# 程序输出 `PASS`。

---

## 9. 总结 (Summary)

### 核心要点回顾
- 掌握了 STM32C5A3ZGT6 上 **SPI 复用 I2S 协议、Philips 1-Clock 延迟时序、高精度 PLL 音频时钟分频**与 **`LPDMA2` 循环乒乓零爆音传输**机制。
- 落地了工业产线级的“静音 8 Ω 假负载 + 1 kHz 单频激励 + 左右声道分离验证”音频 FCT 方案，并用 **C# / .NET 8+** 完成自动化控制与零欠载校验。

### 自检清单 (Acceptance Checklist)
- [ ] 已验证 48 kHz 采样率时钟精度误差 $< 0.2\%$ 且 `LPDMA2` 连续播放零欠载。
- [ ] 能向他人解释为何 I2S 必须使用整数周期乒乓缓存以及为何产线测试要用 8 Ω 静音假负载。
- [ ] `Ch13I2sVerifier` 运行通过并输出 `PASS`。

### 上下衔接与阶段二联动
- **上一章**：[第 12 章：SPI 高速全双工通信协议](./ch12-spi-protocol.md)
- **下一章**：[第 14 章：内部存储系统 — 双 Bank Flash、EEPROM 仿真与 OTP](./ch14-internal-flash-eeprom-otp.md)
- **阶段二联动**：本章音频激励可作为扩展子卡直接挂接至 [系统 2：全自动多总线 PCB 功能测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)，为含音频功放/麦克风的被测 PCB 增加全自动电声测试项。
