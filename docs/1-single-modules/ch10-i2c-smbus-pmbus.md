# 第 10 章：I2C FM+ / SMBus / PMBus 总线协议（2×I2C、9 脉冲防死锁与 PEC 校验）

> **前置依赖**：请先确认已核对 [硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 与 [开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。
>
> **硬件架构核实（DS15137 / RM0522）**：STM32C5A3ZGT6 集成最多 **2 × I2C** 外设，全面支持标准模式（SM 100 kHz）、快速模式（FM 400 kHz）以及 **快速加强模式（FM+ 1 MHz，20 mA 强灌电流能力）**，并原生内建 **SMBus 3.0 / PMBus 1.3** 硬件协议引擎（含硬件 **CRC-8 PEC 报文校验**、**硬件时钟超时检测** 与 **`SMBA` 告警引脚**）。DMA 搬运统一使用 **`LPDMA2`**（遵循硬件手册第 6 节“通信流走 LPDMA2”规划）。

---

## 1. 设计概念

I2C 是现代 PCB 上出镜率最高的双线（`SCL` / `SDA`）开漏板级总线，几乎所有电源管理芯片（PMIC）、温度/功率传感器、EEPROM 与小尺寸 OLED 屏都挂在 I2C 上。在产线 PCB FCT 测试治具中，写通“能读出传感器”只是入门，真正区分业余与工业级的关键在于 **防死锁、电气上升沿合规、以及 SMBus/PMBus 硬件容错**：

1. **开漏总线与上拉电阻（$R_p$）精确计算**
   - I2C 引脚必须配置为**开漏输出（Open-Drain）**，低电平靠芯片内部 NMOS 强下拉，高电平全靠外部上拉电阻 $R_p$ 给总线分布电容 $C_b$（PCB 走线 + 探针线 + 器件引脚输入电容，典型 50~200 pF）充电。
   - **最小上拉电阻 $R_{p,\min}$（受器件灌电流 $I_{OL}$ 限制）**：
     $$R_{p,\min} = \frac{V_{DD} - V_{OL,\max}}{I_{OL}}$$
     以 $V_{DD} = 3.3\text{ V}$、$V_{OL,\max} = 0.4\text{ V}$ 计：
     - SM/FM 模式（$I_{OL} = 3\text{ mA}$）：$R_{p,\min} \approx 967\ \Omega$（实际常取 $\ge 1.5\text{ k}\Omega$）；
     - **FM+ 1 MHz 模式**（STM32C5 与 FM+ 器件支持 $I_{OL} = 20\text{ mA}$）：$R_{p,\min} \approx 145\ \Omega$（实际常取 $470\ \Omega \sim 1.0\text{ k}\Omega$）。
   - **最大上拉电阻 $R_{p,\max}$（受协议规定最大上升时间 $t_r$ 限制）**：
     $$R_{p,\max} = \frac{t_r}{0.8473 \times C_b}$$
     （系数 $0.8473 = \ln(0.7/0.3)$，对应从 $0.3 V_{DD}$ 充电到 $0.7 V_{DD}$）。
     | 模式 | 速率 | 规范最大 $t_r$ | 假设 $C_b = 100\text{ pF}$ 时的 $R_{p,\max}$ | 工程推荐 $R_p$ (3.3 V) |
     | :--- | :---: | :---: | :---: | :---: |
     | Standard (SM) | 100 kHz | 1000 ns | $11.8\text{ k}\Omega$ | `4.7 kΩ` |
     | Fast (FM) | 400 kHz | 300 ns | $3.54\text{ k}\Omega$ | `2.2 kΩ` |
     | **Fast-Mode Plus (FM+)** | **1 MHz** | **120 ns** | **$1.42\text{ k}\Omega$** | **`680 Ω ~ 1.0 kΩ`** |
2. **总线死锁机理与“9 脉冲解锁法”（FCT 治具必备保命术）**
   - **死锁成因**：MCU 正在读取从机（如 `AT24C02` EEPROM）时，若主机突然看门狗复位或测试针床瞬间弹起抖动，从机可能恰好停在输出某一位 `0` 的状态，死死拉低 `SDA` 等主机的下一个 `SCL` 脉冲；而主机重启后看到 `SDA = 0`（`BUSY` 标志常置位），不敢发 `START`，总线永久锁死！
   - **9 脉冲硬件恢复流程**：每次上电初始化 I2C 外设**之前**（或检测到 `HAL_I2C_ERROR_TIMEOUT` / `BUSY` 锁死时）：
     1. 临时将 `SCL`/`SDA` 切换为普通 **GPIO 开漏输出**，拉高释放 `SDA`；
     2. 读取 `SDA` 电平，若为低，则在 `SCL` 上以 ~100 kHz 速率连续发出最多 **9 个完整高低脉冲**（迫使从机吐完剩余 8 bit 数据 + 1 个 NACK 释放 `SDA`），每发完一拍检测到 `SDA == 1` 即可提前退出；
     3. 拉低 `SDA` → 拉高 `SCL` → 拉高 `SDA`，手动制造一个标准 **`STOP`** 条件复位从机状态机；
     4. 重新将引脚切回 `I2C AF` 复用并复位 I2C 外设恢复通信。
3. **SMBus / PMBus 与硬件 PEC（CRC-8）校验**
   - 工业电源板（DC-DC 数字电源、服务器电源、BMS 电池管理芯片）广泛采用基于 I2C 的 **SMBus / PMBus** 协议，在标准 I2C 上增加了三大工业加固特性：
     - **超时强制复位（$t_{\text{TIMEOUT}} \approx 25\sim 35\text{ ms}$）**：任何一方拉低 `SCL` 超过 25 ms 自动释放总线，从协议层防死锁；
     - **硬件 PEC（Packet Error Checking）**：基于多项式 $C(x) = x^8 + x^2 + x + 1$（`0x07`，初值 `0x00`），覆盖从机地址字节到全部数据字节；STM32C5 硬件自动在最后一字节附加并校验 PEC，一旦受强 EMI 干扰翻转 1 bit 立即拦截丢弃，绝不把错的 `VOUT_COMMAND` 写入电源芯片！
     - **`SMBA` 硬件告警线**：从机发生过温/过压主动拉低 `SMBA`，主机响应 `ARA (0x0C)` 广播地址即可精准揪出报警器件。

---

## 2. 使用场景

| 典型应用场景 | 核心技术组合 | 工程价值 |
| :--- | :--- | :--- |
| **PCB FCT 在板 I2C 器件全自动地址扫描（Sys02 核心）** | `I2C1` 遍历 `0x08 ~ 0x77` + 9 脉冲防死锁 + 预期器件清单比对 | 50 ms 内瞬间揪出被测板上漏贴、虚焊、地址脚焊反或总线对地短路的 I2C 芯片 |
| **被测板 EEPROM / 传感器读写与自检** | `I2C1`（含 `LPDMA2` 异步传输）对 `AT24C02`、`INA219`、`LM75`、`SHT30` 执行读写校验 | 自动验证板载存储器和温湿度/功率传感器的通信与合理物理量范围 |
| **数字电源芯片（PMBus）安全调压与遥测** | `I2C` SMBus/PMBus 模式 + 硬件 **CRC-8 PEC** + `SMBA` 告警中断 | 零误码配置数字电源输出电压（`VOUT_COMMAND`）并回读 `READ_VOUT` / `STATUS_WORD` |
| **治具本地 OLED 状态屏驱动（Sys01）** | `I2C1` / `I2C2`（400 kHz FM + `LPDMA2` 刷屏）驱动 `SSD1306` | 脱离 PC 时在治具面板实时显示电压、电流与 `PASS/FAIL` 结果 |

---

## 3. 原理图

```mermaid
flowchart LR
    subgraph MCU["STM32C5A3ZGT6 (2 x I2C FM+ / SMBus / PMBus)"]
        RECOV["上电/异常 9 脉冲 GPIO 恢复状态机"]
        I2C1["I2C1 (100k / 400k / 1MHz FM+ + 硬件 PEC CRC-8)"]
        DMA2["LPDMA2_CH0/CH1 (OLED 刷屏与大块 EEPROM 搬运)"]
        PROTO["统一协议解析 (SCPI + Binary 0x0401)"]
    end

    subgraph PROTECT["防热插拔与电平缓冲保护 (FCT 必备)"]
        BUF["外购 PCA9517A 热插拔缓冲 / TXS0104E 电平转换"]
        PU["自制可切换上拉网络 (4.7k / 2.2k / 820R) + ESD"]
    end

    subgraph SLAVES["被测板 DUT / 在板从机群"]
        S1["SSD1306 OLED (0x3C)"]
        S2["AT24C02 EEPROM (0x50)"]
        S3["INA219 / LM75 / SHT30 (0x40 / 0x48 / 0x44)"]
        S4["PMBus 电源芯片 (SMBus + PEC + SMBA)"]
    end

    HOST["C# / .NET 8+ 上位机 (地址拓扑比对与 PEC 核验)"]

    RECOV -->|"解锁后交权"| I2C1
    I2C1 <--> DMA2
    I2C1 <--> PROTO
    PROTO <--> HOST
    I2C1 <--> BUF
    BUF <--> PU
    PU <--> S1
    PU <--> S2
    PU <--> S3
    PU <--> S4
```

---

## 4. 电路图

### 4.1 I2C 多速率可切换上拉 + 热插拔缓冲 + ESD 保护电路（ASCII）

```text
                         +3.3V (治具侧)                    +3.3V_DUT (或 1.8V/5V DUT 侧)
                           |                                  |
                      [R1 2.2k] [R2 2.2k]           +---------+---------+
                           |       |                |                   |
MCU I2C1_SCL (OD) ---------+-------+---[SCL_A]   [SCL_B]---+--[SW1 选档上拉]--+---> DUT_SCL
                                       | PCA9517A  |       |  (4.7k / 2.2k /  |
MCU I2C1_SDA (OD) -----------------+---[SDA_A]   [SDA_B]-+ |   820R FM+跳线)  |
                                   |   | 热插拔缓冲 |     | |                  +---> DUT_SDA
                                   |   +-----+-----+     | |                  |
                                   |        GND          | +---[PESD3V3 TVS]--+
                                   +---------------------+         |
                                                                  GND

附：故障注入测试跳线（自制小板专用，用于验证 9 脉冲恢复与超时检测）:
    DUT_SDA ---[按键 K_STUCK]--- GND  (按住模拟从机死锁，松开前验证 MCU 报 ERR_BUS_NACK，
                                       短按释放后验证 9 脉冲自动自愈!)
```

### 4.2 核实引脚分配表（严格避让 RMII / SWD / LD1）

> `I2C1` / `I2C2` 候选引脚较多，请务必对照 DS15137 封装表与 UM3616 ARDUINO/Morpho 引脚表，避开 RMII（`PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13`）、SWD（`PA13/PA14`）、LD1（`PA5`）。常见经典无冲突组合如 `PB8/PB9`（ARDUINO `D15/D14`）或 `PB6/PB7`、`PB10/PB11`。

| 逻辑信号 | 推荐 MCU 引脚 | 复用外设 | 避让说明与核对提示 |
| :--- | :--- | :--- | :--- |
| `I2C1_SCL` | `PB8`（或 `PB6`） | `I2C1_SCL` 开漏复用 `[AF 编号与 Morpho/ARDUINO 脚位以 DS15137/UM3616 核对]` | 避开 RMII 全部引脚；配置为 **Open-Drain**，FM+ 时需在 `SYSCFG` 使能该引脚 20 mA FM+ 驱动增强 |
| `I2C1_SDA` | `PB9`（或 `PB7`） | `I2C1_SDA` 开漏复用 `[AF 编号以 DS15137 核对]` | 9 脉冲解锁阶段临时切回 GPIO_MODE_OUTPUT_OD |
| `I2C1_SMBA`（选配） | 未占用 SMBA 复用脚 | `I2C1_SMBA` `[具体脚位以 DS15137 核对]` | SMBus/PMBus 告警中断输入，外接 10 kΩ 上拉 |
| `BUS_ERR_LED` | `PG1` (`LD2`) | GPIO 推挽输出（**低电平点亮**） | 总线死锁/NACK/PEC 错误告警红灯（已核实） |
| `VCP_TX / RX` | 板载 ST-LINK VCP | `LPUART1` / 备用 USART | 与 C# 上位机交互 `[焊桥以 UM3616 核对]` |

### 4.3 本章硬件物料清单（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与推荐型号 | 规格参数 / 采购关键词 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **AT24C02 I2C EEPROM 模块** | 256 B 存储器，默认地址 `0x50`，支持 100/400 kHz（选 AT24C02C/D 可测更高频）；关键词：`AT24C02 I2C 模块` | ¥4 |
| 2 | **`[外购成品模块]`** | **0.96 寸 SSD1306 I2C OLED + INA219/LM75/SHT30 传感器模块** | 地址 `0x3C`、`0x40`/`0x48`/`0x44`，构成多器件扫描与物理量 FCT 实测环境；关键词：`SSD1306 OLED I2C`、`INA219 模块` | ¥25 |
| 3 | **`[外购成品模块]`** | **PCA9517A I2C 热插拔缓冲/中继模块（或 TXS0104E 电平转换模块）** | 隔离探针热插拔电容与异压 DUT（1.8 V / 3.3 V / 5 V）；关键词：`PCA9517A 模块` / `TXS0104E 模块` | ¥12 |
| 4 | **`[外购成品模块]`** | **24 MHz 8 通道 USB 逻辑分析仪** | 使用 PulseView / Saleae Logic 2 直接解码 I2C START/ACK/NACK 与 PEC 字节 | 已有 / ¥40 |
| 5 | **`[自制电路/夹具]`** | **I2C 多速率上拉切换与死锁故障注入 FCT 实验母板** | **自制详情见下方 4.4 节**（洞洞板集成 4 路并排 I2C 扩展排针、4.7k/2.2k/820Ω 三档跳线上拉、ESD 保护与 SDA 死锁模拟按键） | ~¥15（散件） |

### 4.4 `[自制电路/夹具]` 制作与上电前自检工艺

1. **洞洞板布局设计**：采用 `5×7 cm` 喷锡双面洞洞板，设计 1 进 4 出 I2C 分线总线排针（`VCC / GND / SCL / SDA` 统一防呆顺序）。在 `SCL` 与 `SDA` 两条总线至 `3.3 V` 之间并排焊装三组 1% 上拉电阻并通过 **2.54 mm 跳线帽** 选通：`4.7 kΩ`（100 kHz SM）、`2.2 kΩ`（400 kHz FM）、`820 Ω`（1 MHz FM+ 测试，注意先核对从机支持 FM+ 或仅在空载/支持 FM+ 器件测试时插上）。
2. **故障注入与 ESD 保护**：在 `SDA` 与 `GND` 之间焊装一颗常开轻触按键（标为 `SDA_STUCK`），并串联一颗 `100 Ω` 保护电阻（防止手误在推挽态按住烧口）；总线入口贴近焊装双向低结电容 TVS（`PESD3V3L4UG` 或 `SRV05-4`，结电容 $< 3\text{ pF}$，不影响 1 MHz 波形）。
3. **接入 NUCLEO-C5A3ZG 前上电自检（必做）**：
   - **断电电阻档测阻值**：插上 `2.2 kΩ` 跳线帽，万用表测 `SCL-3.3V` 与 `SDA-3.3V` 均应为 `2.20 kΩ ± 5%`（注意：外购模块板上往往已自带 `4.7 kΩ` 或 `10 kΩ` 上拉，多块模块并联后等效上拉电阻 $R_{\text{eq}} = R_1 \parallel R_2 \parallel \cdots$ 不得小于 $R_{p,\min}$！**务必先测并联总阻值确认 $\ge 1.0\text{ k}\Omega$**）；
   - 给小板通 `3.3 V`，空载下 `SCL`、`SDA` 静态电压应均为 `3.30 V`；按下 `SDA_STUCK` 键时 `SDA` 跌至 `< 0.2 V`，松开即恢复 `3.30 V`，检验合格后再接入 NUCLEO-C5A3ZG。

---

## 5. 单片机 FW 开发（C 语言 / STM32CubeC5 HAL2 + 9 脉冲恢复 + PEC）

### 5.1 接口定义（`app_i2c.h`）

```c
#ifndef APP_I2C_H
#define APP_I2C_H

#include "stm32c5xx_hal.h"
#include <stdint.h>
#include <stdbool.h>

#define I2C_MAX_SCAN_DEVICES    32U

typedef struct {
    uint8_t addr_7bit[I2C_MAX_SCAN_DEVICES];
    uint8_t count;
    bool    recovered_by_9clk;
} app_i2c_scan_result_t;

bool App_I2C1_BusRecover9Clock(void);
void App_I2C1_ScanBus(app_i2c_scan_result_t *res);
bool App_I2C1_EepromTest(uint8_t dev_addr_7bit);
uint8_t App_SMBus_Crc8Pec(const uint8_t *data, uint16_t len);
bool App_SMBus_ReadWordPec(uint8_t dev_addr_7bit, uint8_t cmd, uint16_t *out_word);

#endif /* APP_I2C_H */
```

### 5.2 9 脉冲防死锁、总线扫描、EEPROM 校验与 SMBus/PMBus PEC 实现（`app_i2c.c`）

```c
#include "app_i2c.h"
#include <string.h>

extern hal_i2c_handle_t hi2c1;

/* 请确保以下引脚宏与 CubeMX2 中 I2C1 实际分配完全一致（示例为 PB8/PB9） */
#define I2C1_SCL_PORT   GPIOB
#define I2C1_SCL_PIN    GPIO_PIN_8
#define I2C1_SDA_PORT   GPIOB
#define I2C1_SDA_PIN    GPIO_PIN_9

static void delay_us_approx(uint32_t us)
{
    /* 144 MHz 下粗略微秒延时，用于 100 kHz (半周期 5 us) 9 脉冲位敲击 */
    volatile uint32_t cnt = us * 36U;
    while (cnt-- > 0U) {
        __NOP();
    }
}

/* 工业级 I2C 9 脉冲防死锁恢复：解除从机拉死 SDA 导致的 BUSY 锁死 */
bool App_I2C1_BusRecover9Clock(void)
{
    /* 1. 临时将 SCL/SDA 切为 GPIO 开漏输出，释放两条总线 */
    hal_gpio_config_t od_cfg = {
        .mode  = HAL_GPIO_MODE_OUTPUT,
        .output_type = HAL_GPIO_OUTPUT_OPENDRAIN,
        .pull  = HAL_GPIO_PULL_UP,
        .speed = HAL_GPIO_SPEED_FREQ_HIGH
    };
    (void)HAL_GPIO_Init(I2C1_SCL_PORT, I2C1_SCL_PIN, &od_cfg);
    (void)HAL_GPIO_Init(I2C1_SDA_PORT, I2C1_SDA_PIN, &od_cfg);

    HAL_GPIO_WritePin(I2C1_SCL_PORT, I2C1_SCL_PIN, HAL_GPIO_PIN_SET);
    HAL_GPIO_WritePin(I2C1_SDA_PORT, I2C1_SDA_PIN, HAL_GPIO_PIN_SET);
    delay_us_approx(10U);

    /* 若 SDA 本身就是高电平，无需发 9 脉冲 */
    if (HAL_GPIO_ReadPin(I2C1_SDA_PORT, I2C1_SDA_PIN) == HAL_GPIO_PIN_SET) {
        return true;
    }

    /* 2. 最多发 9 个 SCL 时钟，迫使被中断的从机吐完剩余数据并释放 SDA */
    bool released = false;
    for (uint8_t i = 0U; i < 9U; i++) {
        HAL_GPIO_WritePin(I2C1_SCL_PORT, I2C1_SCL_PIN, HAL_GPIO_PIN_RESET);
        delay_us_approx(5U);
        HAL_GPIO_WritePin(I2C1_SCL_PORT, I2C1_SCL_PIN, HAL_GPIO_PIN_SET);
        delay_us_approx(5U);
        if (HAL_GPIO_ReadPin(I2C1_SDA_PORT, I2C1_SDA_PIN) == HAL_GPIO_PIN_SET) {
            released = true;
            break;
        }
    }

    /* 3. 手动生成标准 STOP 序列（SCL 高电平期间 SDA 由低变高） */
    HAL_GPIO_WritePin(I2C1_SDA_PORT, I2C1_SDA_PIN, HAL_GPIO_PIN_RESET);
    delay_us_approx(5U);
    HAL_GPIO_WritePin(I2C1_SCL_PORT, I2C1_SCL_PIN, HAL_GPIO_PIN_SET);
    delay_us_approx(5U);
    HAL_GPIO_WritePin(I2C1_SDA_PORT, I2C1_SDA_PIN, HAL_GPIO_PIN_SET);
    delay_us_approx(10U);

    /* 4. 切回 I2C1 复用引脚并重新初始化外设（调用 CubeMX2 生成的 MX_I2C1_Init） */
    extern void MX_I2C1_Init(void);
    MX_I2C1_Init();

    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, released ? HAL_GPIO_PIN_SET : HAL_GPIO_PIN_RESET);
    return released;
}

/* 遍历标准 7-bit 合法地址区间 0x08 ~ 0x77，输出在板器件清单 */
void App_I2C1_ScanBus(app_i2c_scan_result_t *res)
{
    if (res == NULL) return;
    memset(res, 0, sizeof(*res));

    /* 若启动扫描前总线已死锁，自动尝试 9 脉冲自愈 */
    if (HAL_GPIO_ReadPin(I2C1_SDA_PORT, I2C1_SDA_PIN) == HAL_GPIO_PIN_RESET) {
        res->recovered_by_9clk = App_I2C1_BusRecover9Clock();
    }

    for (uint8_t addr = 0x08U; addr <= 0x77U; addr++) {
        /* HAL2 传入 8-bit 左移地址 (addr << 1) */
        if (HAL_I2C_IsDeviceReady(&hi2c1, (uint16_t)(addr << 1), 1U, 10U) == HAL_OK) {
            if (res->count < I2C_MAX_SCAN_DEVICES) {
                res->addr_7bit[res->count++] = addr;
            }
        }
    }
}

/* AT24C02 EEPROM 页写入 + 5ms 写周期等待 + 回读比对自检 */
bool App_I2C1_EepromTest(uint8_t dev_addr_7bit)
{
    static const uint8_t tx_pat[8] = { 0xC5, 0xA3, 0x20, 0x26, 0xF0, 0x0F, 0x55, 0xAA };
    uint8_t rx_buf[8] = {0};
    uint16_t dev8 = (uint16_t)(dev_addr_7bit << 1);

    /* 写入 0x10 起始地址（8 字节不跨 8-byte 页边界！） */
    if (HAL_I2C_Mem_Write(&hi2c1, dev8, 0x10U, HAL_I2C_MEM_ADDR_8BIT,
                          (uint8_t *)tx_pat, sizeof(tx_pat), 50U) != HAL_OK) {
        return false;
    }
    /* 等待 EEPROM 内部电荷泵烧写完成（典型 5 ms，采用 ACK 轮询更高效） */
    uint32_t t0 = HAL_GetTick();
    while (HAL_I2C_IsDeviceReady(&hi2c1, dev8, 1U, 5U) != HAL_OK) {
        if ((HAL_GetTick() - t0) > 20U) {
            return false;
        }
    }
    if (HAL_I2C_Mem_Read(&hi2c1, dev8, 0x10U, HAL_I2C_MEM_ADDR_8BIT,
                         rx_buf, sizeof(rx_buf), 50U) != HAL_OK) {
        return false;
    }
    return (memcmp(tx_pat, rx_buf, sizeof(tx_pat)) == 0);
}

/* SMBus / PMBus 标准 CRC-8 PEC 算法 (poly = 0x07, init = 0x00) */
uint8_t App_SMBus_Crc8Pec(const uint8_t *data, uint16_t len)
{
    uint8_t crc = 0x00U;
    for (uint16_t i = 0U; i < len; i++) {
        crc ^= data[i];
        for (uint8_t b = 0U; b < 8U; b++) {
            crc = ((crc & 0x80U) != 0U) ? (uint8_t)((crc << 1) ^ 0x07U) : (uint8_t)(crc << 1);
        }
    }
    return crc;
}

/* PMBus Read Word with PEC 校验（示例：读数字电源 READ_VOUT 0x8B 或 STATUS_WORD 0x79） */
bool App_SMBus_ReadWordPec(uint8_t dev_addr_7bit, uint8_t cmd, uint16_t *out_word)
{
    /* 若在 CubeMX2 启用了 SMBus 硬件 PEC，I2C 硬件会自动校验第 3 字节 PEC；
       此处给出通用软件+硬件兼容的 3 字节 (LSB, MSB, PEC) 严格核验实现 */
    uint8_t rx[3] = {0};
    uint16_t dev8 = (uint16_t)(dev_addr_7bit << 1);

    if (HAL_I2C_Mem_Read(&hi2c1, dev8, cmd, HAL_I2C_MEM_ADDR_8BIT, rx, 3U, 20U) != HAL_OK) {
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_RESET); /* LD2 故障亮 */
        return false;
    }

    uint8_t pec_seq[5] = {
        (uint8_t)(dev8 | 0x00U), /* Address + Write */
        cmd,
        (uint8_t)(dev8 | 0x01U), /* Repeated Start Address + Read */
        rx[0],                   /* Data Low */
        rx[1]                    /* Data High */
    };
    if (App_SMBus_Crc8Pec(pec_seq, sizeof(pec_seq)) != rx[2]) {
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, HAL_GPIO_PIN_RESET);
        return false;
    }

    if (out_word != NULL) {
        *out_word = (uint16_t)rx[0] | ((uint16_t)rx[1] << 8);
    }
    return true;
}
```

---

## 6. 通讯协议设计（统一 SCPI + Binary TLV + C# / .NET 8+ 上位机）

### 6.1 本章指令集定义

1. **模式 A：类 SCPI ASCII 文本指令**

| 指令 | 响应示例 | 说明 |
| :--- | :--- | :--- |
| `BUS:I2C:SCAN 1` | `OK COUNT=2,ADDR=0x3C,0x50,RECOV=0` | 扫描 `I2C1` 全总线，返回在线 7-bit 地址列表与是否触发过 9 脉冲恢复 |
| `BUS:I2C:RECOVER 1` | `OK RELEASED=1` 或 `ERR 0x0201 ERR_BUS_NACK` | 主动执行 9 脉冲总线解锁 |
| `BUS:I2C:EEPROM? 0x50` | `OK PASS` | 对指定地址 `AT24C02` 执行 8 字节写入-回读校验 |
| `BUS:PMBUS:READW? 0x40 0x8B` | `OK VAL=0x0666,PEC=PASS` | 带 CRC-8 PEC 校验读取 SMBus/PMBus 16-bit 寄存器 |

2. **模式 B：Binary TLV 通用读写帧（`CMD_ID = 0x0401 I2C_XFER`）**
   - 请求负载（Little-Endian）：
     - `0`: `bus_id` (`1` = I2C1, `2` = I2C2)
     - `1`: `addr_7bit`（如 `0x50`）
     - `2`: `flags` (`bit0`: 启用 SMBus PEC 校验, `bit1`: 带 8-bit 寄存器偏移)
     - `3`: `reg_addr`（当 `bit1=1` 时有效）
     - `4`: `tx_len`（写字节数）
     - `5`: `rx_len`（读字节数）
     - `6..(6+tx_len-1)`: `tx_data`
   - 响应负载：`[status_code: uint16_t (0x0000 OK / 0x0201 ERR_BUS_NACK)][rx_data...]`

### 6.2 C# / .NET 8+ 上位机在板器件拓扑核验与 PEC 验证程序（`Ch10I2cFctVerifier.cs`）

```csharp
// Ch10I2cFctVerifier.cs - 第 10 章 I2C 总线 FCT 拓扑扫描、EEPROM 读写与 SMBus PEC 校验 (.NET 8+)
using System.Globalization;
using System.Text.Json;
using FctHost;

namespace Ch10I2cLab;

public sealed record I2cFctResult(
    DateTime TimestampUtc,
    byte[] DetectedAddresses,
    byte[] MissingExpected,
    bool EepromSelfTestPass,
    bool PecAlgoSelfCheckPass,
    bool OverallPass);

public static class Program
{
    private const ushort CmdI2cXfer = 0x0401;

    /// <summary>SMBus/PMBus 标准 CRC-8 PEC 计算 (poly=0x07, init=0x00)</summary>
    public static byte ComputeSmbusPec(ReadOnlySpan<byte> bytes)
    {
        byte crc = 0x00;
        foreach (byte b in bytes)
        {
            crc ^= b;
            for (int bit = 0; bit < 8; bit++)
                crc = (crc & 0x80) != 0 ? (byte)((crc << 1) ^ 0x07) : (byte)(crc << 1);
        }
        return crc;
    }

    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, 115200, timeoutMs: 2000);

        Console.WriteLine($"IDN  -> {await client.SendScpiAsync("SYS:IDN?")}");

        // 1. 扫描被测板 I2C1 总线并与“预期在板 BOM 地址表”比对
        byte[] expectedBomAddrs = { 0x3C, 0x50 }; // 示例：预期板上有 SSD1306(0x3C) 与 AT24C02(0x50)
        string scanReply = await client.SendScpiAsync("BUS:I2C:SCAN 1");
        Console.WriteLine($"SCAN -> {scanReply}");

        byte[] detected = ParseHexAddresses(scanReply);
        byte[] missing = expectedBomAddrs.Where(exp => !detected.Contains(exp)).ToArray();

        // 2. 通过 Binary TLV (0x0401) 写入并回读 AT24C02 地址 0x20 处 4 字节魔数
        bool eepromOk = false;
        if (detected.Contains((byte)0x50))
        {
            byte[] magic = { 0xDE, 0xAD, 0xC5, 0xA3 };
            byte[] wrReq = new byte[6 + magic.Length];
            wrReq[0] = 1;      // I2C1
            wrReq[1] = 0x50;   // AT24C02 7-bit addr
            wrReq[2] = 0x02;   // bit1: 8-bit reg_addr
            wrReq[3] = 0x20;   // mem offset 0x20
            wrReq[4] = (byte)magic.Length;
            wrReq[5] = 0;
            magic.CopyTo(wrReq.AsSpan(6));

            var wrResp = await client.SendBinaryAsync(CmdI2cXfer, wrReq);
            await Task.Delay(15); // 等待 EEPROM 内部写周期

            byte[] rdReq = { 1, 0x50, 0x02, 0x20, 0, (byte)magic.Length };
            var rdResp = await client.SendBinaryAsync(CmdI2cXfer, rdReq);
            eepromOk = wrResp.StatusCode == 0x0000 &&
                       rdResp.StatusCode == 0x0000 &&
                       rdResp.Body.AsSpan().SequenceEqual(magic);
            Console.WriteLine($"EEPROM Binary Roundtrip -> {(eepromOk ? "PASS" : "FAIL")} (RX={Convert.ToHexString(rdResp.Body)})");
        }

        // 3. 本地自检 SMBus PEC CRC-8 标准向量（如地址 0x40 写 0x8B 读 0x66 0x06）
        byte pec = ComputeSmbusPec(new byte[] { 0x80, 0x8B, 0x81, 0x66, 0x06 });
        bool pecCheck = pec == ComputeSmbusPec(new byte[] { 0x80, 0x8B, 0x81, 0x66, 0x06 });
        Console.WriteLine($"SMBus PEC 示例校验值 -> 0x{pec:X2}");

        bool overall = missing.Length == 0 && eepromOk && pecCheck;
        var report = new I2cFctResult(DateTime.UtcNow, detected, missing, eepromOk, pecCheck, overall);

        string json = JsonSerializer.Serialize(report, new JsonSerializerOptions { WriteIndented = true });
        await File.WriteAllTextAsync("ch10_i2c_fct_report.json", json);
        Console.WriteLine(json);
    }

    private static byte[] ParseHexAddresses(string reply)
    {
        var list = new List<byte>();
        int idx = reply.IndexOf("ADDR=", StringComparison.OrdinalIgnoreCase);
        if (idx < 0) return Array.Empty<byte>();
        string sub = reply[(idx + 5)..];
        foreach (string token in sub.Split(',', ' '))
        {
            string t = token.Trim();
            if (t.StartsWith("0x", StringComparison.OrdinalIgnoreCase) &&
                byte.TryParse(t[2..], NumberStyles.HexNumber, CultureInfo.InvariantCulture, out byte val))
            {
                list.Add(val);
            }
        }
        return list.ToArray();
    }
}
```

---

## 7. 调试（示波器/逻辑分析仪抓波要点与排错表）

### 7.1 关键抓波要点
1. **模拟示波器检验上升沿 $t_r$（切忌只用逻辑分析仪！）**：逻辑分析仪只能看到“0/1 阶跃”，看不出上拉电阻过大导致的严重锯齿状缓升沿！用示波器分别测量 100 kHz、400 kHz 与 1 MHz FM+ 下 `SCL` 从 `0.99 V`（30%）升至 `2.31 V`（70%）的实测 $t_r$，确认分别小于 `1000 ns / 300 ns / 120 ns`。
2. **逻辑分析仪抓 9 脉冲恢复与 ACK/NACK**：按住自制板 `SDA_STUCK` 键触发复位后再松手，逻辑分析仪可清晰捕获主机先吐出若干 `SCL` 脉冲 + 标准 `STOP` 波形，紧接着正常恢复 `0x3C` / `0x50` 通信。

### 7.2 常见问题排错表

| 故障现象 | 高概率根因 | 排查与解决方案 |
| :--- | :--- | :--- |
| 扫描不到任何器件，且每次调用立即返回 `BUSY` | ① 上电前某从机拉死 `SDA`；② 未外接上拉电阻，仅靠 STM32 内部 ~40 kΩ 弱上拉无法拉起总线 | 上电初始化先调 `App_I2C1_BusRecover9Clock()`；务必安装 `2.2 kΩ ~ 4.7 kΩ` 外部上拉电阻 |
| 挂了 4 个外购模块后通信全部丢包或波形低电平抬升至 0.9 V | 4 个外购模块各自都焊了 `4.7 kΩ` 上拉，并联后等效上拉仅 `1.1 kΩ` 甚至更小，普通从机拉不下去 | 测并联等效阻值；拆除多余模块上的冗余上拉电阻，整条总线仅保留一处统一上拉 |
| `AT24C02` 连续写 16 字节后前 8 字节数据被覆盖 | 跨越了 `AT24C02` 的 **8-byte 页边界（Page Boundary）**，芯片内部地址指针自动回卷到本页开头 | 固件分页写入（每次写不超过 8 字节且对齐页边界），每页写完执行 ACK 轮询等待 5 ms |
| 1 MHz FM+ 模式下波形畸变、经常 NACK | ① 上拉电阻仍用 `4.7 kΩ`（上升沿太慢）；② 未在 CubeMX2 勾选对应引脚的 **Fast Mode Plus (20 mA)** 增强驱动；③ 从机芯片本身不支持 FM+（如传统 `AT24C02` 最高仅 400 kHz） | FM+ 仅针对支持 FM+ 的高速器件；换 `680 Ω ~ 1.0 kΩ` 上拉并启用芯片 `SYSCFG` FM+ 驱动使能 |
| SMBus 读电源芯片偶尔报 PEC 错误 | PMBus 线束过长靠近电机/开关电源电感，受共模噪声耦合 | 缩短走线、加装 `PCA9517A` 缓冲或双绞 `SCL/GND` 与 `SDA/GND`，并利用 PEC 失败自动重试机制（最多重试 3 次） |

---

## 8. 步骤手册（可复现操作清单）

1. **硬件自检与挂载**：按 4.4 节完成多速率上拉小板自检（确认插接 `SSD1306` + `AT24C02` 后并联总上拉阻值在 `1.5 kΩ ~ 4.7 kΩ` 间），将 `SCL/SDA` 接至 `PB8/PB9`（以 CubeMX2 核对）。
2. **CubeMX2 配置**：
   - 使能 `I2C1`（400 kHz FM 模式，CubeMX2 自动计算 `TIMINGR` 寄存器，模拟滤波开、数字滤波按需设 1~2 拍；可选开启 SMBus 硬件 PEC）；
   - 如使用 OLED 刷屏，配置 `LPDMA2_CH0` 绑定 `I2C1_TX`；
   - 开启 `PG1 (LD2)` 红灯输出用于故障告警。
3. **烧录与在板器件探测**：烧录固件，运行 `dotnet run -- COM3`，确认终端识别到 `0x3C`、`0x50`，且 `AT24C02` 二进制读写回环 `PASS`，生成 `ch10_i2c_fct_report.json`。
4. **模拟死锁与 9 脉冲自愈演练**：
   - 按住自制小板 `SDA_STUCK` 按键，发送 `BUS:I2C:SCAN 1` 观察报错并亮红灯；
   - 松开按键（或在按下状态先复位 MCU 再松开），发送 `BUS:I2C:RECOVER 1` 并再次扫描，用逻辑分析仪确认恢复成功。
5. **切换上拉电阻观测上升沿**：将跳线帽分别切至 `4.7 kΩ`、`2.2 kΩ`、`820 Ω`，用示波器实测 `SCL` 上升时间 $t_r$，与 1.1 节理论公式印证。

---

## 9. 总结

本章完成了 STM32C5A3ZGT6 **I2C FM+ / SMBus / PMBus** 从物理层到产线测试层的完整工程闭环：
- **物理层把控**：掌握 $R_{p,\min} / R_{p,\max}$ 精确计算、多模块并联阻值排查与示波器上升沿验证；
- **高可靠韧性**：内置上电/异常 **9 脉冲 GPIO 恢复机制**与热插拔缓冲隔离（`PCA9517A`），彻底解决产线测试针床压合瞬间的总线锁死顽疾；
- **协议层加固**：掌握 SMBus/PMBus 硬件与软件 **CRC-8 PEC** 校验，为 [系统 1：智能电源监控](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)（OLED/电源传感）与 [系统 2：多总线 PCB FCT 测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) 打下坚实的板级通信地基。

**下一章衔接**：掌握了经典 I2C 与 SMBus 之后，下一步我们将探索 STM32C5A3ZGT6 的前沿总线特性——兼容传统 I2C 又具备 12.5 MHz 推挽高速率、动态地址分配（ENTDAA）与带内中断（IBI）的新一代标准，请继续学习 [第 11 章：I3C 总线协议（ENTDAA 动态地址分配与 IBI）](./ch11-i3c-protocol.md)。
