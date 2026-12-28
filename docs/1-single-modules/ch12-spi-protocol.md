# 第 12 章：SPI 高速全双工通信协议 — 多从机、LPDMA 零拷贝与避让 PA5/LD1 实战

> **所属阶段**：阶段一 · 单模块/单协议精讲（21 章之第 12 章）
> **对应芯片与板卡**：STM32C5A3ZGT6（LQFP144，DS15137 / RM0522）· NUCLEO-C5A3ZG（MB2310 / UM3616）
> **前置基准**：请先阅读 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及上一章 [第 11 章：I3C 总线协议](./ch11-i3c-protocol.md)。

---

## 1. 设计概念 (Design Concepts)

**SPI（Serial Peripheral Interface）** 是嵌入式系统中结构最简洁、全双工带宽最高的板级同步串行总线。STM32C5A3ZGT6 集成了 **3 路增强型 SPI 控制器（`SPI1`、`SPI2`、`SPI3`，均支持复用 I2S）**，具备独立硬件 Tx/Rx FIFO、4~32 bit 可变帧宽、硬件 CRC 校验与无缝 `LPDMA` 对接能力。

### 1.1 SPI 核心工作机制与 4 种时序模式

SPI 由 4 根推挽信号线组成：**`SCK`（时钟）**、**`MOSI`（主机发/从机收）**、**`MISO`（主机收/从机发）** 与低有效片选 **`NSS / CS#`**。主从双方在每一个时钟周期**同时完成 1 bit 的发送与接收（环形移位寄存器交换）**。

决定主从能否正确采样的核心参数是 **`CPOL`（时钟空闲极性）** 与 **`CPHA`（采样相位边沿）**：

| SPI 模式 | `CPOL`（空闲电平） | `CPHA`（采样边沿） | 数据采样时机 | 常见代表器件 |
| :---: | :---: | :---: | :--- | :--- |
| **Mode 0** | `0`（低） | `0`（第 1 沿） | **上升沿采样**，下降沿移位 | **W25Q64/128 NOR Flash**、SD 卡、多数 TFT 屏（最常用） |
| **Mode 1** | `0`（低） | `1`（第 2 沿） | 下降沿采样，上升沿移位 | 部分高精度外置 ADC（如 ADS1256）、DAC |
| **Mode 2** | `1`（高） | `0`（第 1 沿） | 下降沿采样，上升沿移位 | 少数工业隔离传感器 |
| **Mode 3** | `1`（高） | `1`（第 2 沿） | **上升沿采样**，下降沿移位 | W25Q 系列亦兼容、多数 MEMS 加速度计/陀螺仪 |

### 1.2 NUCLEO-C5A3ZG 硬件避坑重点与 LPDMA 架构

1. **必须避让 `PA5 (LD1)` 与以太网 RMII 冲突**：
   - 根据 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 第 5.1 节与第 6 节：板载绿色 LED **`LD1` 直接连接至 `PA5`** 并经焊桥 `SB8` 与 `D13` / `SPI1_SCK` 共用；同时 `PA7`（`SPI1_MOSI` 常见脚）与 `PB13`（`SPI2_SCK` 常见脚）被以太网 RMII 占用！
   - **最佳工程实践**：本章选用**无 `LD1`、无 RMII 冲突的 `SPI2` 或 `SPI3` 引脚复用组**（具体封装复用脚以 **DS15137** 引脚表核对），既彻底消除 `LD1` 误闪与负载拖累，又能直接平滑迁移至阶段二多模块系统（Sys02）零冲突复用。
2. **软件 `NSS` vs. 硬件 `NSS`**：
   - 工业项目（尤其是操作 W25Q64 Flash 等需要“1 字节指令 + 3 字节地址 + 256 字节页数据”全程保持 `CS#` 持续拉低的多段事务）**强烈推荐使用普通 GPIO 软件控制 `CS#`**，可轻松通过多根 GPIO 挂载多颗 SPI 从机，避免硬件 NSS 在帧间隙意外自动拉高导致命令中断。
3. **`LPDMA2` 全双工零拷贝搬运**：
   - 使用 `HAL_SPI_TransmitReceive_DMA()` 绑定 `LPDMA2` 双通道（1 路 TX + 1 路 RX），在 18~36 MHz 高速读写 4 KB Flash 扇区或刷新 LCD 显存时，CPU 利用率可从 95% 骤降至 $< 2\%$。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发

- **大容量本地存储与参数/日志读写**：通过 SPI 挂载低成本 8 MB / 16 MB SPI NOR Flash（W25Q64JV / W25Q128JV）或铁电存储器 FRAM（MB85RS64）保存黑匣子数据。
- **高精度测控与显示人机交互**：驱动 24-bit Sigma-Delta ADC（ADS1256）、16-bit 精密 DAC（DAC8563）、高速 TFT LCD（ST7789/ILI9341）以及 LoRa/Sub-GHz/CAN 外部射频与扩展芯片。

### 2.2 PCB 功能测试（FCT / ATE）核心业务

1. **在板 SPI NOR Flash 贴片与高速信号完整性 FCT**：
   - 治具压合针床后，自动读取被测板 Flash 的 **24-bit JEDEC ID（`0x9F`）** 与 **64-bit 唯一序列号（`0x4B`）** 核对芯片型号与防假料；随后对预留测试扇区执行 **“4 KB 擦除 → LPDMA 写入伪随机序列 → 高速回读 CRC16 校验”**，精准暴露 `SCK/MOSI/MISO/CS#` 虚焊、连锡与高频振铃误码。
2. **多通道外置 ADC/传感器菊花链校验**：
   - 通过治具多路 `CS#` 依次选通被测板上的 SPI 传感器与数字电位器，验证片选独立性（选通器件 A 时确认器件 B 无总线争用）。
3. **量产测试中顺带预烧外部 SPI Flash 资源包**：
   - 借助 `LPDMA` 全双工高速通道，在 FCT 治具上直接将中文字库、校准表或 FPGA 配置文件以高吞吐率写入被测板 SPI Flash，省去单独离线烧录工序。

---

## 3. 原理图 (Schematic)

### 3.1 STM32C5A3ZGT6 SPI + LPDMA2 全双工 FCT 架构框图

```mermaid
flowchart LR
    HOST["PC 上位机 (C# / .NET 8+ FctClient)"] <-->|"VCP / USB CDC (SCPI + Binary 0x0403)"| MCU

    subgraph MCU["STM32C5A3ZGT6 (144 MHz Cortex-M33)"]
        PROTO["统一 FCT 协议解析器 (BUS:SPI / 0x0403)"]
        SPI_M["SPI2 / SPI3 主机 (Mode 0, 8-bit, 18~36 MHz)"]
        CS_IO["软件片选 GPIO (CS0# / CS1#)"]
        DMA_TX["LPDMA2 CH_TX (内存 -> SPI_TXDR)"]
        DMA_RX["LPDMA2 CH_RX (SPI_RXDR -> 内存)"]
        PROTO --> SPI_M
        PROTO --> CS_IO
        DMA_TX --> SPI_M
        SPI_M --> DMA_RX
    end

    subgraph PROTECT["自制 SPI 高速端接与防烧板保护板"]
        RS["33 欧姆源端串联匹配电阻"]
        TVS["低结电容 TVS 保护阵列 + CS# 10k 上拉"]
    end

    subgraph DUT["被测板 (DUT) SPI 器件"]
        FLASH["W25Q64JV / W25Q128JV NOR Flash (CS0#)"]
        SENS["可选第 2 颗 SPI 从机 / 环回短接跳帽 (CS1#)"]
    end

    SPI_M <-->|"SCK / MOSI / MISO"| RS
    CS_IO -->|"CS0# / CS1#"| RS
    RS <--> TVS
    TVS <--> FLASH
    TVS <--> SENS
```

### 3.2 SPI Mode 0 读取 W25Q64 JEDEC ID（`0x9F`）四线时序拓扑（ASCII）

```text
  CS#  -----\___________________________________________________________/-----
              |<-- Byte 0: Cmd 0x9F -->|<-- Byte 1 -->|<-- Byte 2 -->|<-- Byte 3 -->|
  SCK  _______/-\_/-\_/-\_/-\_/-\_/-\__/-\_/-\_...____/-\_/-\_...____/-\_/-\_...____
  MOSI =======[ 1   0   0   1   1   1   1   1 ][ 0x00 Dummy ][ 0x00 Dummy ][ 0x00  ]
  MISO -------[ Hi-Z / Dummy                  ][ Mfr: 0xEF  ][ Type: 0x40 ][ Cap:0x17]
                                                ^-- Winbond    ^-- SPI      ^-- 64Mbit(8MB)
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 SPI 源端匹配、防悬空下拉与 FCT 防烧板保护电路（ASCII）

```text
                                      +3.3V_SPI
                                          |
                                     +----+----+
                                     |         |
                                  [100nF]   [R5: 10k]  <-- 保证 MCU 复位高阻期间 CS# 恒为高电平，
                                     |         |           绝不误触发 Flash 写入/擦除！
                                    GND        |
MCU SPI_NSS(GPIO) ---[R1: 33R]-----------------+---o Pogo_CS#  ---> Pin 1: CS#   +------------+
MCU SPI_SCK       ---[R2: 33R]---------------------+---o Pogo_SCK  ---> Pin 6: CLK   |            |
MCU SPI_MOSI      ---[R3: 33R]---------------------+---o Pogo_MOSI ---> Pin 5: DI    |  W25Q64JV  |
MCU SPI_MISO      ---[R4: 33R]---+-----------------+---o Pogo_MISO <--- Pin 2: DO    | (SPI Flash)|
                                 |                 |                                 | WP#/HOLD#  |
                             [R6: 10k]      [D1: PESD3V3L4UG]                        | 均接 +3.3V |
                                 |                 |                                 +------------+
                                GND               GND
  说明：
  1. R1~R4 (33 欧姆) 紧贴源端（SCK/MOSI/CS# 靠 MCU 侧，MISO 靠接入侧），消除杜邦线/探针线反射振铃；
  2. R6 (10k 下拉) 防止空载未插 DUT 时 MISO 悬空引入随机噪声，使空载测试稳定读回 0x000000 便于程序识别“未接器件”。
```

### 4.2 关键硬件参数与吞吐率计算

1. **传输线反射与串联阻尼电阻计算**：
   - 当 SPI `SCK` 频率达 18~36 MHz，信号上升时间 $t_r \approx 2\text{ ns}$，临界走线长度 $L_{\text{crit}} \approx \frac{t_r \cdot v_p}{6} \approx \frac{2\text{ ns} \times 15\text{ cm/ns}}{6} = 5\text{ cm}$。
   - 一旦连线超过 5 cm（杜邦线或 FCT 探针线通常 10~15 cm），必须视为传输线处理：在驱动端串联 $R_s = Z_0 - R_{\text{out}} \approx 55\ \Omega - 22\ \Omega = 33\ \Omega$ 阻尼电阻，可将过冲从 $+1.2\text{ V}$ 压制到 $< 0.2\text{ V}$，防止时钟双沿毛刺导致位偏移。
2. **SPI + LPDMA 实测带宽估算**：
   - 设 `SCK = 18 MHz`（单线全双工），理论峰值速率 $= \frac{18\text{ Mbps}}{8} = 2.25\text{ MB/s}$；读取 1 个 4 KB 扇区仅需 $\frac{4096}{2.25 \times 10^6} \approx 1.82\text{ ms}$。

### 4.3 NUCLEO-C5A3ZG 引脚连接参考表

| 信号名 | 推荐引脚规划与冲突避让 | 核实说明 |
| :--- | :--- | :--- |
| **`SPI2` / `SPI3` (`SCK/MOSI/MISO`)** | **严禁默认选 `SPI1`（因 `PA5` 与板载绿灯 `LD1` 共用 `SB8`，`PA7` 与 `ETH_CRS_DV` 冲突）**；优先选用无 RMII 冲突的 `SPI3`（或避开 `PB13` 的 `SPI2` 复用组） | **`[具体封装复用引脚与 Morpho/ARDUINO 排针号请以 DS15137 引脚表及官方 UM3616 原理图核对]`** |
| **软件片选 `CS0#`** | 任意空闲无冲突普通 GPIO（如 `PD14` / `PB12` 等，配置为推挽输出、初始高电平 `SET`） | 避开调试脚、晶振脚、LED 脚及 RMII 9 脚 |
| **上位机通信口** | ST-LINK VCP (`LPUART1` via `CN1`) | 本章不启用 ETH，无 `PA2` 冲突 |

### 4.4 外部硬件物料来源表：`[外购成品模块]` vs `[自制电路/夹具]`

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 参考单价 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **SPI NOR Flash 模块（W25Q64JV / W25Q128JV）** | 3.3 V 供电，标准 6~8 pin 排针（已内建 `WP#`/`HOLD#` 上拉）；关键词：`W25Q64 SPI Flash 模块` | ¥10 |
| 2 | **`[外购成品模块]`** | **24 MHz 8 通道 USB 逻辑分析仪** | 用于解码 `CS#/SCK/MOSI/MISO` 核验 Mode 0 时序；关键词：`24M 逻辑分析仪` | ¥40 |
| 3 | **`[自制电路/夹具]`** | **SPI 高速 33 Ω 阻尼匹配与防烧板转接板** | 见下方详尽自制工艺说明（33 Ω 源端匹配 + TVS 保护 + `CS#` 10 kΩ 上拉 + `MISO` 10 kΩ 下拉 + 环回测试短接针） | ~¥10（散件） |

#### `[自制电路/夹具]` 详细制作工艺与上电前自检
- **制作方法**：使用 `4×6 cm` 双面洞洞板，输入端焊 6-pin 排母对接 NUCLEO-C5A3ZG（`3V3/GND/CS#/SCK/MOSI/MISO`），4 根信号线各串一颗 `33 Ω (1%)` 电阻；在输出端紧靠 `CS#` 焊 `10 kΩ` 上拉至 `3.3 V`、紧靠 `MISO` 焊 `10 kΩ` 下拉至 `GND`，并联 `PESD3V3L4UG` ESD 阵列至 `GND`，电源处加 `100 nF + 10 µF` 退耦电容；另在 `MOSI` 与 `MISO` 间预留 2-pin **环回自检跳线针 `JP_LOOP`**（无 Flash 模块时插上跳线帽即可直接验证 MCU SPI 收发）。
- **上电前自检**：
  1. 断电测 `3V3` 对 `GND` 阻值应 $> 10\text{ k}\Omega$（绝无短路）；
  2. 测量 4 路信号输入到输出串联阻值均为 `33 Ω ± 1 Ω`；
  3. 测输出端 `CS#` 对 `3V3` 约 `10 kΩ`，`MISO` 对 `GND` 约 `10 kΩ`，`JP_LOOP` 保持断开状态后方可接板。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2（HAL2）关键配置表

| 外设 / 参数 | CubeMX2 配置值 | 工程说明 |
| :--- | :--- | :--- |
| **SPI3 (或 SPI2)** | Mode: `Full-Duplex Master`；Data Size: `8-bit`；First Bit: `MSB`；`CPOL=Low`, `CPHA=1Edge` (**Mode 0**)；Baudrate: 起步 `9~18 Mbps`；NSS: `Software` | 引脚速度设为 `High` 或 `Very High`（配合板外 `33 Ω` 匹配防过冲） |
| **LPDMA2** | 分配 `LPDMA2_CH0` → `SPI_TX`，`LPDMA2_CH1` → `SPI_RX`；Mode: `Normal`；Data Width: `Byte` | 统一归口 `LPDMA2`（遵循全项目 DMA 通道分区规范） |
| **GPIO (`CS0#`)** | Output Push-Pull，默认输出 **`HIGH`**，Speed: `High` | 保证上电初始化完成前片选绝不误拉低 |

### 5.2 分层固件架构

```text
app_fct_spi.c            <-- 响应统一 FCT 协议 (BUS:SPI:ID? / BUS:SPI:TEST? 与 Binary 0x0403)
  └── drv_spi_w25q.c     <-- 封装软件 CS# 管理、LPDMA2 非阻塞收发、W25Q64 JEDEC ID、4KB 擦除、256B 页编程与 CRC 校验
```

### 5.3 核心 C 语言实现代码（STM32CubeC5 HAL2 风格）

```c
/* drv_spi_w25q.c - STM32C5A3ZGT6 SPI + LPDMA2 驱动 W25Q64 NOR Flash 与 FCT 扇区校验 */
#include "stm32c5xx_hal.h"
#include "fct_proto.h" /* 复用统一 fct_crc16_ccitt() */
#include <stddef.h>
#include <stdint.h>
#include <string.h>

extern hal_spi_handle_t hspi3; /* 避让 PA5/LD1 与 RMII，引脚按 CubeMX2 实际核对 */

#define W25Q_CS_PORT     GPIOD
#define W25Q_CS_PIN      GPIO_PIN_14 /* [示例软件片选引脚，按 CubeMX2 配置修改] */
#define W25Q_CS_LOW()    HAL_GPIO_WritePin(W25Q_CS_PORT, W25Q_CS_PIN, HAL_GPIO_PIN_RESET)
#define W25Q_CS_HIGH()   HAL_GPIO_WritePin(W25Q_CS_PORT, W25Q_CS_PIN, HAL_GPIO_PIN_SET)

static volatile uint8_t g_spi_dma_done = 0U;

/* HAL2 LPDMA 收发完成中断回调 */
void HAL_SPI_TxRxCpltCallback(hal_spi_handle_t *hspi)
{
    if (hspi == &hspi3) {
        g_spi_dma_done = 1U;
    }
}

/* 封装带超时的 LPDMA 全双工传输（避免死等导致 FCT 治具假死） */
static hal_status_t spi_xfer_dma_wait(const uint8_t *tx, uint8_t *rx, uint16_t len, uint32_t timeout_ms)
{
    g_spi_dma_done = 0U;
    if (HAL_SPI_TransmitReceive_DMA(&hspi3, (uint8_t *)tx, rx, len) != HAL_OK) {
        return HAL_ERROR;
    }
    uint32_t t0 = HAL_GetTick();
    while (g_spi_dma_done == 0U) {
        if ((HAL_GetTick() - t0) > timeout_ms) {
            (void)HAL_SPI_Abort(&hspi3);
            return HAL_TIMEOUT;
        }
    }
    return HAL_OK;
}

/**
 * @brief  读取 W25Q64 24-bit JEDEC ID (0x9F)，W25Q64JV 应返回 0xEF4017
 */
uint32_t drv_w25q_read_jedec_id(void)
{
    uint8_t tx[4] = { 0x9FU, 0x00U, 0x00U, 0x00U };
    uint8_t rx[4] = { 0 };

    W25Q_CS_LOW();
    hal_status_t st = HAL_SPI_TransmitReceive(&hspi3, tx, rx, 4U, 20U);
    W25Q_CS_HIGH();
    if (st != HAL_OK) {
        return 0U;
    }
    return ((uint32_t)rx[1] << 16) | ((uint32_t)rx[2] << 8) | (uint32_t)rx[3];
}

static hal_status_t w25q_write_enable(void)
{
    uint8_t cmd = 0x06U;
    W25Q_CS_LOW();
    hal_status_t st = HAL_SPI_Transmit(&hspi3, &cmd, 1U, 10U);
    W25Q_CS_HIGH();
    return st;
}

static hal_status_t w25q_wait_busy(uint32_t timeout_ms)
{
    uint8_t tx[2] = { 0x05U, 0x00U };
    uint8_t rx[2] = { 0 };
    uint32_t t0 = HAL_GetTick();
    do {
        W25Q_CS_LOW();
        hal_status_t st = HAL_SPI_TransmitReceive(&hspi3, tx, rx, 2U, 10U);
        W25Q_CS_HIGH();
        if (st != HAL_OK) { return st; }
        if ((rx[1] & 0x01U) == 0U) { return HAL_OK; }
    } while ((HAL_GetTick() - t0) < timeout_ms);
    return HAL_TIMEOUT;
}

/**
 * @brief  对指定 4 KB 测试扇区执行：擦除 -> LPDMA 写 256B 测试页 -> LPDMA 读回 CRC16 校验
 * @return 0=PASS, 负数=错误阶段编号
 */
int drv_w25q_fct_sector_verify(uint32_t sector_addr)
{
    static uint8_t tx_page[4U + 256U];
    static uint8_t rx_page[4U + 256U];

    /* 1. 4 KB 扇区擦除 (0x20) */
    if (w25q_write_enable() != HAL_OK) { return -1; }
    uint8_t erase_cmd[4] = {
        0x20U, (uint8_t)(sector_addr >> 16), (uint8_t)(sector_addr >> 8), (uint8_t)sector_addr
    };
    W25Q_CS_LOW();
    hal_status_t st = HAL_SPI_Transmit(&hspi3, erase_cmd, 4U, 20U);
    W25Q_CS_HIGH();
    if (st != HAL_OK || w25q_wait_busy(500U) != HAL_OK) { return -2; }

    /* 2. 构造伪随机测试页并执行 Page Program (0x02) */
    tx_page[0] = 0x02U;
    tx_page[1] = (uint8_t)(sector_addr >> 16);
    tx_page[2] = (uint8_t)(sector_addr >> 8);
    tx_page[3] = (uint8_t)sector_addr;
    for (uint16_t i = 0; i < 256U; i++) {
        tx_page[4U + i] = (uint8_t)((i * 37U) ^ 0xA5U);
    }
    uint16_t expected_crc = fct_crc16_ccitt(&tx_page[4], 256U);

    if (w25q_write_enable() != HAL_OK) { return -3; }
    W25Q_CS_LOW();
    st = spi_xfer_dma_wait(tx_page, rx_page, sizeof(tx_page), 50U);
    W25Q_CS_HIGH();
    if (st != HAL_OK || w25q_wait_busy(50U) != HAL_OK) { return -4; }

    /* 3. 通过 LPDMA 高速读回 (0x03) 并比对 CRC16 */
    uint8_t rd_tx[4U + 256U];
    memset(rd_tx, 0, sizeof(rd_tx));
    rd_tx[0] = 0x03U;
    rd_tx[1] = (uint8_t)(sector_addr >> 16);
    rd_tx[2] = (uint8_t)(sector_addr >> 8);
    rd_tx[3] = (uint8_t)sector_addr;

    W25Q_CS_LOW();
    st = spi_xfer_dma_wait(rd_tx, rx_page, sizeof(rd_tx), 50U);
    W25Q_CS_HIGH();
    if (st != HAL_OK) { return -5; }

    uint16_t actual_crc = fct_crc16_ccitt(&rx_page[4], 256U);
    return (actual_crc == expected_crc) ? 0 : -6;
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

本章严格遵循统一 FCT 协议基线的 **`BUS` 域**（SCPI）与 **`CMD_ID = 0x0403` (`SPI_XFER`)**（Binary TLV）。

### 6.1 SCPI 与 Binary TLV 帧规范

| 模式 | 指令 / CMD_ID | 请求参数 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `BUS:SPI:ID? <bus_id>` | `bus_id`: `2` 或 `3` | `OK JEDEC=0xEF4017` |
| **SCPI** | `BUS:SPI:TEST? <bus_id> <hex_addr>` | 对指定地址执行擦写+LPDMA回读校验 | `OK PASS,CRC=0x4B21,TIME=46ms` |
| **Binary** | **`0x0403` (`SPI_XFER`)** | `[spi_id:1B][cs_idx:1B][len:2B LE][tx_bytes:len B]` | `[status:2B][rx_bytes:len B]` |

### 6.2 C# / .NET 8+ 上位机自动化 FCT 验证程序（`Ch12SpiVerifier.cs`）

```csharp
// Ch12SpiVerifier.cs - 基于 .NET 8+ FctClient 验证 SPI Flash JEDEC ID、扇区擦写与 Binary 透传
using System.Buffers.Binary;
using System.Diagnostics;
using FctHost;

namespace FctTests;

public static class Ch12SpiVerifier
{
    private const ushort CmdSpiXfer = 0x0403;
    private const string ExpectedJedec = "0xEF4017"; // W25Q64JV

    public static async Task<int> RunAsync(string comPort, CancellationToken ct = default)
    {
        using var client = new FctClient(comPort, baudRate: 115200, timeoutMs: 3000);

        Console.WriteLine($"[1] 治具握手: {await client.SendScpiAsync("SYS:IDN?", ct)}");

        // 2. SCPI 读取 JEDEC ID
        string idResp = await client.SendScpiAsync("BUS:SPI:ID? 3", ct);
        Console.WriteLine($"[2] SPI Flash JEDEC: {idResp}");
        bool idOk = idResp.Contains(ExpectedJedec, StringComparison.OrdinalIgnoreCase);

        // 3. SCPI 触发 4KB 擦除 + LPDMA 写入回读校验（使用末尾测试扇区 0x7FF000）
        var sw = Stopwatch.StartNew();
        string testResp = await client.SendScpiAsync("BUS:SPI:TEST? 3 0x7FF000", ct);
        sw.Stop();
        Console.WriteLine($"[3] 扇区擦写校验 ({sw.ElapsedMilliseconds} ms): {testResp}");
        bool sectorOk = testResp.StartsWith("OK PASS");

        // 4. 切换 Binary 模式直接发送原始 SPI 命令 0x9F 演示透明总线代理能力
        await client.SendScpiAsync("SYS:MODE BIN", ct);
        byte[] req = new byte[4 + 4];
        req[0] = 3; // SPI3
        req[1] = 0; // CS0#
        BinaryPrimitives.WriteUInt16LittleEndian(req.AsSpan(2, 2), 4);
        req[4] = 0x9F; // Read JEDEC ID

        FctBinaryResponse binResp = await client.SendBinaryAsync(CmdSpiXfer, req, ct: ct);
        bool binOk = binResp.StatusCode == 0x0000
                  && binResp.Body.Length == 4
                  && binResp.Body[1] == 0xEF
                  && binResp.Body[2] == 0x40
                  && binResp.Body[3] == 0x17;
        Console.WriteLine($"[4] Binary 透传 0x9F: Status=0x{binResp.StatusCode:X4}, RX={Convert.ToHexString(binResp.Body)}");

        bool overall = idOk && sectorOk && binOk;
        Console.WriteLine($"\n=== 第 12 章 SPI 协议 FCT 判定: {(overall ? "PASS" : "FAIL")} ===");
        return overall ? 0 : 1;
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 逻辑分析仪与示波器关键测点

1. **逻辑分析仪四线解码**：
   - 同时接入 `CS#`、`SCK`、`MOSI`、`MISO` 与 `GND`，协议解析器设为 `Mode 0 (CPOL=0, CPHA=0), MSB First`。
   - 核实 `CS#` 下降沿早于第 1 个 `SCK` 上升沿，且在最后 1 个 `SCK` 下降沿之后才拉高；读取 `0x9F` 时 `MISO` 第 2~4 字节应清晰译出 `EF 40 17`。
2. **示波器检查高频过冲与回勾**：
   - 切至 10× 探头直接点测 Flash 引脚侧 `SCK`，确保上升沿单调平滑、过冲 $< 3.6\text{ V}$；若见明显台阶或振铃，检查串联 `33 Ω` 电阻位置并缩短地线。

### 7.2 常见坑与故障排查表

| 故障现象 | 根本原因分析 | 精准排查与修复方案 |
| :--- | :--- | :--- |
| **读回 JEDEC ID 全为 `0x000000`** | ① `MISO` 断线或未插 Flash（被保护板 10 kΩ 稳定下拉）；② 忘记将 `CS#` 拉低 | 检查连线与 Flash 3.3 V 供电；用逻辑分析仪确认 `CS#` 确有低电平脉冲 |
| **读回 JEDEC ID 全为 `0xFFFFFF`** | ① `MOSI`/`MISO` 接反；② `HOLD#` 或 `WP#` 被拉低导致 Flash 忽略指令；③ 误选了与 `PA5 (LD1)` 冲突的 `SPI1` | 核对 `MOSI->DI`、`MISO<-DO`；确认模块 `HOLD#/WP#` 接 `3.3 V`；使用 `SPI2`/`SPI3` 避开 `PA5` |
| **低速 4 MHz 正常，提至 18~36 MHz 读取数据错位 1 bit（如 `0xEF` 变 `0xDE`）** | 杜邦线过长无阻尼引起时钟双沿触发，或 `CPOL/CPHA` 配成 Mode 1/2 导致建立时间不足 | 核对为 **Mode 0**；接入自制 `33 Ω` 串联匹配保护板并将连线缩短至 `< 12 cm` |
| **扇区擦除后写入看似成功，但读回仍是 `0xFF`** | 发送 `Page Program (0x02)` 前忘记再次发送 **`Write Enable (0x06)`**（擦除完成后芯片会自动清零 `WEL` 位！） | 每一次擦除或页编程前都必须单独调用一次 `w25q_write_enable()` 并独立拉高一次 `CS#` |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

1. **自制保护板与无模块环回自检**：
   - 按第 4.4 节完成 SPI 33 Ω 保护转接板焊接并完成通断自检；
   - **可选零器件先导测试**：插上 `JP_LOOP` 跳线帽短接 `MOSI-MISO`，确认 MCU 发送 `0xA5 0x5A` 能精准收回到 `0xA5 0x5A`。
2. **接入 W25Q64 模块**：拔掉 `JP_LOOP`，将 W25Q64 模块接入转接板并连至 NUCLEO-C5A3ZG 的 `SPI3`（或无冲突 `SPI2`）引脚与 `3V3/GND`。
3. **CubeMX2 与固件烧录**：配置 `SPI3`（Mode 0, 9~18 MHz, Software NSS）与 `LPDMA2` 收发通道，集成 `drv_spi_w25q.c`，编译并经 `CN1` 下载。
4. **C# / .NET 8+ 自动化验收**：
   - 在 `FctHostRunner` 运行 `Ch12SpiVerifier.RunAsync("COMx")`。
   - **通过判定标准（Pass/Fail Criteria）**：
     - 稳定读出 `JEDEC=0xEF4017`（若用 W25Q128 则为 `0xEF4018`）；
     - 4 KB 擦除 + LPDMA 256 字节页写入 + 回读 CRC16 校验 `PASS`；
     - Binary `0x0403` 透传测试零误码，控制台输出 `PASS`。

---

## 9. 总结 (Summary)

### 核心要点回顾
- 彻底掌握了 STM32C5A3ZGT6 **SPI 4 种时序模式、`LPDMA2` 全双工零拷贝搬运、软件多片选管理**，以及避让板载 `PA5 (LD1)` 与 RMII 引脚的硬件仲裁实践。
- 掌握了 18~36 MHz 高速 SPI 传输线 `33 Ω` 源端匹配与 `CS#` 上拉防误写保护电路，并用 **C# / .NET 8+** 构建了透明 SPI 代理测试程序。

### 自检清单 (Acceptance Checklist)
- [ ] 已验证避让 `PA5 (LD1)` 后 `LD1` 在 SPI 高速通信期间保持可控不误闪。
- [ ] 能用逻辑分析仪清晰抓出 `0x9F` 与 `0x02` 页编程四线波形。
- [ ] `Ch12SpiVerifier` 全部 4 项验证通过并输出 `PASS`。

### 上下衔接与阶段二联动
- **上一章**：[第 11 章：I3C 总线协议](./ch11-i3c-protocol.md)
- **下一章**：[第 13 章：I2S 音频/同步串行协议与 1 kHz 链路 FCT 测试](./ch13-i2s-audio-protocol.md)
- **阶段二联动**：本章驱动将直接用于 [系统 2：全自动多总线 PCB 功能测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) 的在板 SPI Flash 自动化校验。
