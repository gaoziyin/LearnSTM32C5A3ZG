# 第 15 章：外部高速存储 — XSPI (Octo-SPI / Quad-SPI)、XIP 内存映射与板载 M.2 Key A 接口

> **所属阶段**：阶段一 · 单模块/单协议精讲（21 章之第 15 章）
> **对应芯片与板卡**：STM32C5A3ZGT6（LQFP144，DS15137 / RM0522）· NUCLEO-C5A3ZG（MB2310 / UM3616）
> **前置基准**：请先阅读 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及上一章 [第 14 章：内部双 Bank Flash、EEPROM 仿真与 OTP](./ch14-internal-flash-eeprom-otp.md)。

---

## 1. 设计概念 (Design Concepts)

上一章我们掌握了片内 1 MB Flash 与 64 KB 数据 Flash，但在以下场景中片内容量依然捉襟见肘：存储数十万条带时间戳的产线离线 FCT CSV/JSON 测试记录、保存多款 PCB 机型的离线测试脚本、存放工业 HMI 的中文字库与高分辨率图片，或者外扩高速外部 RAM（PSRAM/HyperRAM）。

STM32C5A3ZGT6 内置了 **1 × XSPI（Extended SPI / Octo-SPI）高速外部存储控制器**，并且 **NUCLEO-C5A3ZG 板载了专用的 M.2 Key A 扩展插槽**直出 XSPI 总线，无需繁杂飞线即可插接高速存储扩展卡。

### 1.1 XSPI 相比普通 SPI 的三大代际跃升

| 特性维度 | 传统单线 SPI（第 12 章） | **XSPI / Octo-SPI（本章 `XSPI1`）** | 工程收益 |
| :--- | :--- | :--- | :--- |
| **数据位宽与时钟沿** | 仅 1 线单向（MOSI/MISO），单沿 SDR | 支持 **1 / 2 / 4 (Quad) / 8 (Octal) 线**双向，并支持 **DTR/DDR 双沿采样** + `DQS` 选通时钟 | 同等时钟下带宽暴涨 **4 ~ 16 倍**（Quad @ 48 MHz = 24 MB/s；Octal DDR 可达数十至上百 MB/s） |
| **状态等待机制** | CPU 死循环不断发 `0x05` 轮询 `BUSY` 位 | **Automatic Status Polling（硬件自动状态轮询）**：硬件后台自动查 `WIP` 位，擦写完毕才发 1 次中断 | 彻底释放 144 MHz CPU，消除几十毫秒的擦除阻塞 |
| **内存访问方式** | 必须调用驱动函数按扇区读写到 SRAM | **Memory-Mapped（XIP 内存映射模式）**：直接映射到 MCU 线性地址空间（典型基址 `0x9000_0000`，以 RM0522 核对） | CPU 像访问内部 `const` 数组一样直接指针读取、甚至**就地执行代码（eXecute-In-Place）** |

### 1.2 XSPI 五阶段可编程帧引擎

XSPI 的每一次命令事务都被硬件拆解为 5 个独立可配线宽的阶段：
1. **Instruction（指令阶段）**：如 `0xEB`（Quad I/O Fast Read），1/4/8 线可选；
2. **Address（地址阶段）**：24-bit（最大 16 MB）或 32-bit（支持 32 MB~256 MB 大容量 Flash），1/4/8 线可选；
3. **Alternate Bytes（交替字节）**：用于连续读模式控制位（如 W25Q128JV 的 `M7..M0`）；
4. **Dummy Cycles（空等待周期）**：给 Flash 内部阵列寻址留出稳定时间（例如 W25Q128JV `0xEB` 合计 6 个周期 = 2 个 Alt + 4 个 Dummy）；
5. **Data（数据阶段）**：4 线/8 线高速突发搬运，配合 **`LPDMA2`** 实现零拷贝吞吐。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发

- **工业触控屏 / 智能仪表 GUI 资源库**：将 16 MB~64 MB QSPI/Octal Flash 设为 XIP 内存映射模式，LVGL / TouchGFX 图形引擎直接以指针地址渲染矢量字库、高彩图标与开机动画，1 MB 片内 Flash 全留给业务算法。
- **高速数据记录仪（示波器/振动记录仪）**：通过 XSPI 外挂 Octal PSRAM 或 NOR Flash，结合 `LPDMA2` 缓存海量传感器采样波形。

### 2.2 PCB 功能测试（FCT / ATE）核心业务

1. **断网容灾与离线 CSV/JSON 日志环形缓存（直通阶段二 Sys04）**：
   - 电子工厂产线 MES 网络偶发维护或断网时，FCT 治具将每块被测 PCB 的完整测试明细（`SN + RTC 时间戳 + 全通道实测值 + PASS/FAIL + CRC32`）顺序写入外扩 16 MB QSPI/Octal Flash 环形槽位（可存 **> 16,000 条**完整记录），网络恢复后后台自动补传并标记已同步，确保产线永不停线。
2. **多机型脱机 FCT 测试序列与门限配方库**：
   - 车间换线测试不同型号 PCB 时，利用 XSPI XIP 内存映射直接读取预存在外部 Flash 的 JSON/二进制测试门限表（电压上下限、预期 I2C 地址表、预期 JEDEC ID），扫码即刻切换配方，无需重新烧写治具固件。

---

## 3. 原理图 (Schematic)

### 3.1 STM32C5A3ZGT6 XSPI 三模式协同与板载 M.2 Key A 系统框图

```mermaid
flowchart LR
    HOST["PC 上位机 (C# / .NET 8+ 离线日志拉取与测速)"] <-->|"VCP / USB CDC (MEM:XSPI / 0x0503)"| MCU

    subgraph MCU["STM32C5A3ZGT6 (144 MHz Cortex-M33)"]
        PROTO["统一协议引擎 (MEM 域 / 0x0503 XSPI_LOG_DUMP)"]
        XSPI["XSPI1 控制器 (Indirect / Auto-Polling / XIP)"]
        DMA["LPDMA2 高速搬运通道"]
        XIP_BUS["AHB 内存映射窗口 (0x9000_0000 区域, 以 RM0522 核对)"]
        PROTO <--> XSPI
        DMA <--> XSPI
        XIP_BUS <--> XSPI
    end

    subgraph CONN["NUCLEO-C5A3ZG 硬件扩展路径 (二选一)"]
        M2["板载 M.2 Key A 插槽 (原生直连 Octal/Quad XSPI + DQS)"]
        ADP["自制 4 线 QSPI 22 欧姆等长短线转接小板 (Morpho 排针)"]
    end

    subgraph FLASH_DEV["外部高速非易失存储器件"]
        OCTAL["M.2 Octal Flash 扩展卡 (MX25LM512, 8线 + DQS)"]
        QSPI["W25Q128JV QSPI Flash 模块 (16 MB, 4线 IO0~IO3)"]
    end

    XSPI <-->|"CLK / NCS / IO0..IO7 / DQS"| M2 <--> OCTAL
    XSPI <-->|"CLK / NCS / IO0..IO3"| ADP <--> QSPI
```

### 3.2 XSPI 模式切换状态机（写入前必退 XIP，读完再切回 XIP）（ASCII）

```text
  [上电初始化: Indirect Mode]
       |  1. 1 线发 0x9F 校验 JEDEC ID
       |  2. 写状态寄存器 SR2 bit1 (QE=1) 开启 4 线模式
       v
  +-----------------------+     写日志 / 擦扇区请求     +----------------------------+
  | Memory-Mapped (XIP)   | --------------------------> | HAL_XSPI_Abort() 退出 XIP  |
  | CPU 直接读 0x90000000 |                             | -> Indirect 擦除/页编程     |
  | (读速高达 24+ MB/s)   | <-------------------------- | -> Auto-Polling 等 WIP=0   |
  +-----------------------+     写完自动切回 XIP        +----------------------------+
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 外部 Quad-SPI（W25Q128JV）高速等长端接电路（ASCII）

```text
                              +3.3V_XSPI
                                  |
                        +---------+---------+
                        |         |         |
                     [100nF]   [4.7uF]   [R_CS: 10k]  <-- 紧靠 Flash 芯片 VCC 脚放置，
                        |         |         |             并在复位期间拉高 NCS 防误写
                       GND       GND        |
MCU XSPI_NCS  ---[22R]----------------------+---> Pin 1: CS#    +---------------------+
MCU XSPI_CLK  ---[22R]--------------------------> Pin 6: CLK    |                     |
MCU XSPI_IO0  ---[22R]--------------------------> Pin 5: IO0/DI |   W25Q128JV (16 MB) |
MCU XSPI_IO1  ---[22R]--------------------------> Pin 2: IO1/DO |   Quad-SPI Flash    |
MCU XSPI_IO2  ---[22R]--------------------------> Pin 3: IO2/WP |   (若经板载 M.2 Key A|
MCU XSPI_IO3  ---[22R]--------------------------> Pin 7: IO3/HD |    接 Octal Flash 则|
                                                  Pin 8: VCC    |    另含 IO4~7 + DQS)|
                                                  Pin 4: GND    +---------------------+
                                                                          |
                                                                         GND
  * 高速设计红线：
    1. 与第 12 章不同，Quad 模式下 IO2 (WP#) 与 IO3 (HOLD#) 是高速双向数据线，**严禁将其硬焊死到 3.3 V！**
    2. 如自制转接板连线至 W25Q128JV，走线长度必须 <= 6 cm 且 6 根线尽量等长，串接 22 欧姆源端电阻。
```

### 4.2 关键硬件参数与吞吐率计算

1. **Quad-SPI 48 MHz SDR 理论与实测带宽核算**：
   - 在 `SYSCLK = 144 MHz`、XSPI 分频器设为 `3` 时，$f_{\text{XSPI\_CLK}} = \frac{144\text{ MHz}}{3} = \mathbf{48\text{ MHz}}$；
   - 4 线单沿传输每时钟搬运 4 bit（0.5 字节），峰值数据速率 $= 48\text{ MHz} \times 0.5\text{ B} = \mathbf{24.0\text{ MB/s}}$；扣除片选与指令/空周期开销，XIP 连续读 64 KB 实测轻松可达 **18 ~ 22 MB/s**；若通过板载 **M.2 Key A** 接入 Octal DDR Flash（每时钟沿 1 字节 × 双沿 = 2 字节），吞吐率更可再翻 4 倍！
2. **离线日志容量核算**：
   - 使用 16 MB（`W25Q128JV`）外扩 Flash，每条 FCT JSON/CSV 记录按 512 字节定长槽位存储（含头部与 CRC32），全片可容纳 $\frac{16 \times 1024 \times 1024}{512} = \mathbf{32,768\text{ 条}}$ 产线测试记录；即便以每 10 秒测试 1 块板的高强度节拍连续断网，也能安全缓冲近 **4 天** 数据不丢失！

### 4.3 NUCLEO-C5A3ZG 引脚连接参考表

| 接口路径 | 信号线 | NUCLEO-C5A3ZG 硬件位置 | 核实说明 |
| :--- | :--- | :--- | :--- |
| **方案 A（推荐免飞线）：板载 M.2 Key A 插槽** | `XSPI_CLK`, `NCS`, `IO0~IO7`, `DQS`, `3V3`, `GND` | NUCLEO-C5A3ZG（MB2310）板载专用 **M.2 Key A** 接口 | 原生等长阻抗受控，支持 Octal/Quad Flash 扩展卡直插；**`[具体 M.2 Key A 各针脚对应 MCU 引脚号请以官方 UM3616 原理图与 DS15137 核对]`** |
| **方案 B（低成本学习）：ST morpho 排针外接 QSPI** | `XSPI_CLK`, `NCS`, `IO0~IO3` | 引出至 ST morpho 排针（须避开 RMII 9 根脚与调试脚） | **`[具体 Morpho 排针号与 AF 复用请以 DS15137 引脚表及 UM3616 原理图核对]`** |

### 4.4 外部硬件物料来源表：`[外购成品模块]` vs `[自制电路/夹具]`

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 参考单价 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **方案 A：兼容 M.2 Key A 的 Octal/Quad Flash 扩展卡**（或 ST 官方内存扩展板） | 支持 3.3 V Octal/Quad NOR Flash（如 MX25LM512 / W25Q128）；关键词：`M.2 Key A XSPI Flash 扩展板` | ¥45 ~ ¥90 |
| 2 | **`[外购成品模块]`** | **方案 B：W25Q128JV QSPI Flash 独立小板（低成本入门首选）** | 16 MB（128 Mbit），必须引出全部 **6 根线**（`CS/CLK/IO0/IO1/IO2/IO3`，不可买把 WP/HOLD 焊死的单线版！）；关键词：`W25Q128JV QSPI 6线 模块` | ¥12 |
| 3 | **`[自制电路/夹具]`** | **QSPI 22 Ω 等长直插转接小板（采用方案 B 时自制）** | 见下方详尽自制工艺说明（消除 48 MHz 高速杜邦线串扰与反射） | ~¥8（散件） |

#### `[自制电路/夹具]` 详细制作工艺与上电前自检（方案 B：W25Q128JV 直插转接板）
- **制作方法**：切取 `4×5 cm` 双面喷锡洞洞板（强烈推荐立创 EDA 画 2 层小板，背面整面铺完整 `GND` 地平面），一侧焊 2.54 mm 排母直接贴合 NUCLEO-C5A3ZG 对应 XSPI 排针（零长杜邦线！），6 根信号线分别串入 `22 Ω (0603/1%)` 匹配电阻，紧靠 W25Q128JV 芯片焊盘放置 `100 nF + 4.7 µF` 陶瓷电容与 `CS#` `10 kΩ` 上拉电阻，特别确认 **`IO2 (WP#)` 与 `IO3 (HOLD#)` 严禁短接到 `3.3 V`**。
- **接入 NUCLEO-C5A3ZG 前自检**：
  1. 断电测 `3V3` 对 `GND` 无短路，测 `IO2`、`IO3` 对 `3V3` 阻值应为高阻（确认未被错误硬接高电平）；
  2. 测量 `CLK/NCS/IO0~IO3` 每路输入到 Flash 焊盘阻值均为 `22 Ω ± 1 Ω`；
  3. 用万用表确认 `CS#` 对 `3V3` 为 `10 kΩ`，确认无邻脚连锡后方可插接上电。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2（HAL2）关键配置表

| 外设 / 参数 | CubeMX2 配置值 | 工程说明 |
| :--- | :--- | :--- |
| **XSPI1** | Mode: `Quad SPI`（方案 B W25Q128JV）或 `Octal SPI`（方案 A M.2 卡）；Memory Type: `Standard`；Memory Size: `16 MB (2^24)`；Clock Prescaler: 起步设为 `6`（24 MHz），实测稳定后改 `3`（48 MHz）；Sample Shifting: `Half Cycle` | 开启 `Half Cycle` 半周期采样偏移，显著放大高速读数据窗口裕量 |
| **GPIO Speed** | 所有 `XSPI_*` 引脚均设为 **`Very High`** | 确保 48 MHz 边沿满足建立/保持时间 |
| **LPDMA2** | 绑定 1 个 `LPDMA2` 通道给 `XSPI1`，用于大块离线日志页写/读 | 遵循全项目 DMA 分区规范 |

### 5.2 分层固件架构

```text
app_fct_xspi.c           <-- 响应统一 FCT 协议 (MEM:XSPI:TEST? 与 Binary 0x0503 XSPI_LOG_DUMP)
  └── drv_xspi_nor.c     <-- 封装 1 线启 QE=1、Auto-Polling 硬件判忙、4KB 擦除、4 线页编程与 XIP 内存映射切换
```

### 5.3 核心 C 语言实现代码（STM32CubeC5 HAL2 风格）

```c
/* drv_xspi_nor.c - STM32C5A3ZGT6 XSPI 驱动 W25Q128JV (Indirect + Auto-Polling + XIP 内存映射) */
#include "stm32c5xx_hal.h"
#include <stddef.h>
#include <stdint.h>

extern hal_xspi_handle_t hxspi1;

#define XSPI_XIP_BASE_ADDR   0x90000000UL /* [精确映射基址请核对官方 RM0522 存储器映射表] */

static hal_status_t xspi_write_enable(void)
{
    hal_xspi_regular_cmd_t cmd = {0};
    cmd.instruction_mode = HAL_XSPI_INSTRUCTION_1_LINE;
    cmd.instruction      = 0x06U; /* WREN */
    return HAL_XSPI_Command(&hxspi1, &cmd, 50U);
}

/* 硬件 Auto-Polling：自动后台轮询 SR1.BUSY(bit0) == 0，不占用 CPU */
static hal_status_t xspi_auto_poll_ready(uint32_t timeout_ms)
{
    hal_xspi_regular_cmd_t  cmd = {0};
    hal_xspi_auto_polling_t cfg = {0};

    cmd.instruction_mode = HAL_XSPI_INSTRUCTION_1_LINE;
    cmd.instruction      = 0x05U; /* Read SR1 */
    cmd.data_mode        = HAL_XSPI_DATA_1_LINE;
    cmd.data_length      = 1U;
    if (HAL_XSPI_Command(&hxspi1, &cmd, timeout_ms) != HAL_OK) {
        return HAL_ERROR;
    }

    cfg.match_value    = 0x00U;
    cfg.match_mask     = 0x01U; /* bit0 = WIP */
    cfg.match_mode     = HAL_XSPI_MATCH_MODE_AND;
    cfg.interval_time  = 0x10U;
    cfg.automatic_stop = HAL_XSPI_AUTOMATIC_STOP_ENABLE;
    return HAL_XSPI_AutoPolling(&hxspi1, &cfg, timeout_ms);
}

/**
 * @brief  置位 W25Q128JV 状态寄存器 SR2.QE (bit1 = 1)，激活 4 线 Quad 模式
 */
hal_status_t drv_xspi_enable_quad_mode(void)
{
    hal_xspi_regular_cmd_t cmd = {0};
    uint8_t sr2 = 0U;

    /* 先读 SR2 (0x35) */
    cmd.instruction_mode = HAL_XSPI_INSTRUCTION_1_LINE;
    cmd.instruction      = 0x35U;
    cmd.data_mode        = HAL_XSPI_DATA_1_LINE;
    cmd.data_length      = 1U;
    if (HAL_XSPI_Command(&hxspi1, &cmd, 50U) != HAL_OK) { return HAL_ERROR; }
    if (HAL_XSPI_Receive(&hxspi1, &sr2, 50U) != HAL_OK) { return HAL_ERROR; }

    if ((sr2 & 0x02U) != 0U) {
        return HAL_OK; /* QE 已置位，无需重复擦写非易失状态位 */
    }
    if (xspi_write_enable() != HAL_OK) { return HAL_ERROR; }

    sr2 |= 0x02U;
    cmd.instruction = 0x31U; /* Write SR2 */
    if (HAL_XSPI_Command(&hxspi1, &cmd, 50U) != HAL_OK) { return HAL_ERROR; }
    if (HAL_XSPI_Transmit(&hxspi1, &sr2, 50U) != HAL_OK) { return HAL_ERROR; }
    return xspi_auto_poll_ready(100U);
}

/**
 * @brief  切入 XIP 内存映射只读模式（0xEB Fast Read Quad I/O）
 */
hal_status_t drv_xspi_enter_xip(void)
{
    hal_xspi_regular_cmd_t   cmd = {0};
    hal_xspi_memory_mapped_t mm  = {0};

    cmd.instruction_mode      = HAL_XSPI_INSTRUCTION_1_LINE;
    cmd.instruction           = 0xEBU;
    cmd.address_mode          = HAL_XSPI_ADDRESS_4_LINES;
    cmd.address_width         = HAL_XSPI_ADDRESS_24_BITS;
    cmd.alternate_bytes_mode  = HAL_XSPI_ALT_BYTES_4_LINES;
    cmd.alternate_bytes_width = HAL_XSPI_ALT_BYTES_8_BITS;
    cmd.alternate_bytes       = 0x00U;
    cmd.dummy_cycles          = 4U; /* 2 Alt + 4 Dummy = 6 空周期 (详查 W25Q128JV 数据手册) */
    cmd.data_mode             = HAL_XSPI_DATA_4_LINES;

    if (HAL_XSPI_Command(&hxspi1, &cmd, 100U) != HAL_OK) { return HAL_ERROR; }
    mm.timeout_activation = HAL_XSPI_TIMEOUT_COUNTER_DISABLE;
    return HAL_XSPI_MemoryMapped(&hxspi1, &mm);
}

/**
 * @brief  在 XIP 映射状态下，直接以指针计算 64 KB 校验和并测算读取带宽 (MB/s)
 */
float drv_xspi_xip_benchmark_64kb(uint32_t offset, uint32_t *out_xor)
{
    const volatile uint32_t *p = (const volatile uint32_t *)(XSPI_XIP_BASE_ADDR + offset);
    uint32_t sum = 0U;
    uint32_t t0 = HAL_GetTick(); /* 如需微秒精度改读 DWT->CYCCNT */
    for (uint32_t rep = 0; rep < 16U; rep++) { /* 连读 16 * 64KB = 1 MB 降低计时粒度误差 */
        for (uint32_t i = 0; i < (65536U / 4U); i++) {
            sum ^= p[i];
        }
    }
    uint32_t dt_ms = HAL_GetTick() - t0;
    *out_xor = sum;
    return (dt_ms > 0U) ? (1000.0f / (float)dt_ms) : 0.0f; /* 1 MB / dt_s = 1000 / dt_ms (MB/s) */
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

本章遵循统一 FCT 协议基线的 **`MEM` 域**（SCPI）与 **`CMD_ID = 0x0503` (`XSPI_LOG_DUMP`)**（Binary TLV）。

### 6.1 SCPI 与 Binary TLV 帧规范

| 模式 | 指令 / CMD_ID | 请求参数 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `MEM:XSPI:ID?` | 查询外扩 XSPI Flash JEDEC ID 与容量 | `OK JEDEC=0xEF4018,SIZE=16MB,MODE=QUAD_XIP` |
| **SCPI** | `MEM:XSPI:TEST?` | 退出 XIP → 擦写测试扇区 → 回 XIP 测 1 MB 读取带宽并校验 | `OK PASS,16MB,20.4MBPS` |
| **Binary** | **`0x0503` (`XSPI_LOG_DUMP`)** | 请求 `[start_addr:4B LE][chunk_len:2B LE (<=1024)]` | 响应 `[status:2B][raw_bytes:chunk_len B]`（直接从 XIP 映射区零拷贝分包导出产线离线 CSV/JSON 日志） |

### 6.2 C# / .NET 8+ 上位机 XSPI 吞吐验收与离线日志拉取程序（`Ch15XspiVerifier.cs`）

```csharp
// Ch15XspiVerifier.cs - 基于 .NET 8+ FctClient 验证 XSPI XIP 带宽并分包拉取外部 Flash 离线日志
using System.Buffers.Binary;
using System.Text;
using FctHost;

namespace FctTests;

public static class Ch15XspiVerifier
{
    private const ushort CmdXspiLogDump = 0x0503;

    public static async Task<int> RunAsync(string comPort, CancellationToken ct = default)
    {
        using var client = new FctClient(comPort, baudRate: 115200, timeoutMs: 3000);

        Console.WriteLine($"[1] XSPI 器件识别: {await client.SendScpiAsync("MEM:XSPI:ID?", ct)}");

        string bench = await client.SendScpiAsync("MEM:XSPI:TEST?", ct);
        Console.WriteLine($"[2] XSPI 擦写 + XIP 测速: {bench}");
        bool benchOk = bench.StartsWith("OK PASS");

        // 3. 切入 Binary 模式分 4 包拉取外部 Flash 起始 2 KB 离线日志区
        await client.SendScpiAsync("SYS:MODE BIN", ct);
        const int totalBytes = 2048;
        const ushort chunkSize = 512;
        byte[] dumped = new byte[totalBytes];
        bool dumpOk = true;

        for (uint offset = 0; offset < totalBytes; offset += chunkSize)
        {
            byte[] req = new byte[6];
            BinaryPrimitives.WriteUInt32LittleEndian(req.AsSpan(0, 4), offset);
            BinaryPrimitives.WriteUInt16LittleEndian(req.AsSpan(4, 2), chunkSize);

            FctBinaryResponse resp = await client.SendBinaryAsync(CmdXspiLogDump, req, ct: ct);
            if (resp.StatusCode != 0x0000 || resp.Body.Length != chunkSize)
            {
                Console.WriteLine($"[FAIL] 偏移 0x{offset:X} 拉取失败: Status=0x{resp.StatusCode:X4}");
                dumpOk = false;
                break;
            }
            resp.Body.CopyTo(dumped, (int)offset);
        }

        if (dumpOk)
        {
            string preview = Encoding.ASCII.GetString(dumped, 0, Math.Min(64, dumped.Length));
            Console.WriteLine($"[3] 成功导出 2048 B 日志，前 64B 预览: {preview.Replace("\r", "").Replace("\n", " ")}");
        }

        bool pass = benchOk && dumpOk;
        Console.WriteLine($"\n=== 第 15 章 XSPI / M.2 外部存储判定: {(pass ? "PASS" : "FAIL")} ===");
        return pass ? 0 : 1;
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 Memory Browser 直观验收 XIP 与逻辑分析仪抓 4 线时序

- **Memory Browser 黄金校验**：进入 `drv_xspi_enter_xip()` 后，在 STM32CubeIDE 的 `Memory Browser` 直接输入 `0x90000000`（按 RM0522 核对），若界面像看片内代码区一样流畅显示写入的测试文本/特征字节，说明 XSPI 硬件与 XIP 映射已彻底打通！
- **逻辑分析仪抓 Dummy Cycles**：若 1 线 JEDEC ID 正常，4 线读回的字节呈现半字节错位（如 `0x12 0x34` 读成 `0x23 0x45`），100% 是 `dummy_cycles` 多设或少设了 1 个周期。

### 7.2 常见坑与故障排查表

| 故障现象 | 根本原因分析 | 精准排查与修复方案 |
| :--- | :--- | :--- |
| **1 线读 JEDEC ID 正常，切 4 线 `0xEB` 全读出 `0xFF` 或乱码** | ① 忘记置位 Flash 的 `SR2.QE=1`；② 模块把 `WP# (IO2)` 或 `HOLD# (IO3)` 焊死在了 `3.3 V`！ | 调用 `drv_xspi_enable_quad_mode()` 并回读确认 `SR2 & 0x02`；用万用表确认 `IO2/IO3` 未被短接至 `3.3 V` |
| **处于 XIP 模式时直接调用擦除/页编程接口导致 `HAL_BUSY` 或卡死** | XIP 是纯只读映射状态，硬件不允许在 XIP 下直接发间接写命令 | 任何擦写操作前**必须先调用 `HAL_XSPI_Abort(&hxspi1)` 退出 XIP**，擦写并 Auto-Polling 完毕后再重新进入 XIP |
| **在 48 MHz 高频下偶发位错，降到 12 MHz 完全正常** | 未开启 `Sample Shifting = Half Cycle`，或使用了超过 10 cm 的飞线未做 `22 Ω` 匹配 | 在 CubeMX2 开启 `Half Cycle`；优先采用板载 M.2 Key A 插槽或自制直插短线转接板 |
| **XIP 擦写新数据后，CPU 通过指针读回的还是旧数据** | STM32C5A3 片内缓存（ICACHE/预取）保留了旧页缓存行 | 每次退出 XIP 擦写后、重新读取前执行缓存失效操作（如 `HAL_ICACHE_Invalidate()`，若涉及数据缓存则同步清理） |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

1. **硬件安装**：
   - **方案 A**：断电将 M.2 Key A XSPI 扩展卡插入 NUCLEO-C5A3ZG 板载 M.2 插槽并锁紧固定柱；
   - **方案 B**：按第 4.4 节完成 W25Q128JV 直插转接板制作与 `IO2/IO3` 高阻自检，再插接至 NUCLEO-C5A3ZG 对应 Morpho 排针。
2. **CubeMX2 配置与烧录**：启用 `XSPI1`（先配 24 MHz 稳健起步，开 `Half Cycle`）与 `LPDMA2`，集成 `drv_xspi_nor.c` 与协议命令，编译下载。
3. **Memory Browser 验证 XIP**：在 IDE 调试窗口查看 `0x90000000` 确认可直接读取外部 Flash 内容。
4. **运行 C# / .NET 8+ 自动化验证**：
   - 运行 `Ch15XspiVerifier.RunAsync("COMx")`；稳定后再将时钟提升至 48 MHz 复测对比吞吐提升。
   - **通过判定标准（Pass/Fail Criteria）**：
     - 准确识别外部 Flash JEDEC ID 与容量；
     - `MEM:XSPI:TEST?` 擦写与 1 MB XIP 读校验全部 `PASS` 且实测带宽 $> 10\text{ MB/s}$；
     - Binary `0x0503` 导出 2048 字节日志零校验错误，控制台输出 `PASS`。

---

## 9. 总结 (Summary)

### 核心要点回顾
- 掌握了 STM32C5A3ZGT6 **XSPI（Octo-SPI / Quad-SPI）五阶段命令帧、硬件 Auto-Polling 判忙、XIP 内存映射**以及板载 **M.2 Key A** 扩展架构。
- 彻底排除了 Quad 模式中 `QE=1` 启用、`IO2/IO3` 不可硬接电源、写入前必退 XIP 等经典深坑，并用 **C# / .NET 8+** 验证了外部大容量日志零拷贝分包导出。

### 自检清单 (Acceptance Checklist)
- [ ] 已在 Memory Browser 中直接浏览 XIP 映射地址空间数据。
- [ ] 掌握退出 XIP → 擦写 → Auto-Polling → 重进 XIP 的标准安全状态机。
- [ ] `Ch15XspiVerifier` 运行通过并输出 `PASS`。

### 上下衔接与阶段二联动
- **上一章**：[第 14 章：内部双 Bank Flash、EEPROM 仿真与 OTP](./ch14-internal-flash-eeprom-otp.md)
- **下一章**：[第 16 章：USB 2.0 Full-Speed 协议 — CDC 虚拟串口与 Custom HID 免驱通信](./ch16-usb-fs-cdc-hid.md)
- **阶段二联动**：本章 XSPI 驱动与 `0x0503` 日志导出机制将直接支撑 [系统 4：网络化产线 ATE 工作站与安全 OTA](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) 的断网容灾环形日志缓存。
