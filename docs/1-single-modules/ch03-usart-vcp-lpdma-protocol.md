# 第 3 章：串口通信与协议大脑 — USART/UART/LPUART、ST-LINK VCP、LPDMA2+IDLE 不定长收发与双模协议引擎

> **学习定位**：打通高速可靠的串口通信，你的 NUCLEO-C5A3ZG 就从“孤立单片机”升级成了**受 C#/.NET 上位机全面程控的自动化测试仪器**。本章聚焦异步串行通信单一模块，深入 STM32C5A3ZGT6 的 **4×USART / 3×UART / 1×LPUART** 家族、板载 STLINK-V3EC 虚拟串口（VCP）与 `PA2/ETH_MDIO` 冲突预警，手把手落地 **LPDMA2 循环链表 + IDLE 空闲中断 + 无锁 RingBuffer** 零丢包架构，并完整实现贯穿全书的 **SCPI ASCII + Binary TLV 双模协议引擎** 与 **C# / .NET 8+ 千次压测程序**。
>
> **前置阅读**：[第 1 章：GPIO](./ch01-gpio-led-button.md)、[第 2 章：EXTI 中断](./ch02-exti-interrupts.md)、[01-统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。

---

## 1. 设计概念 (Design Concepts)

### 1.1 STM32C5A3ZGT6 的 8 路串口家族分工

根据官方 `DS15137`，STM32C5A3ZGT6 集成多达 **8 路串口外设**：
- **4 × USART**：全功能同步/异步收发器，支持硬件 RS-485 方向控制（`DE`）、Modbus 接收超时（`RTO`）、LIN、IrDA 与 ISO7816。
- **3 × UART**：标准异步串口，极适合多工位 FCT 治具同时连接多块被测板（DUT）抓取启动日志或做透传校验。
- **1 × LPUART（Low-Power UART）**：低功耗异步串口，可在 Stop 休眠模式下由 32.768 kHz LSE 或 HSI 驱动监听并唤醒 MCU。**NUCLEO-C5A3ZG 的板载 STLINK-V3EC 虚拟串口（VCP）默认即连接至 `LPUART1`**！

### 1.2 异步帧结构与高精度 48 MHz HSE 时钟优势

UART 仅靠 `TX`、`RX`、`GND` 通信，经典格式 **`115200-8-N-1`**：
```text
空闲(高)  起始位(低)  D0  D1  D2  D3  D4  D5  D6  D7  停止位(高)  空闲(高)
-------+          +---+---+---+---+---+---+---+---+          +---------
       |   1bit   |       8-bit 数据 (LSB 先发)    |   1bit   |
       +----------+                                +----------+
```
收发双方累积波特率偏差超过 **±3%** 即会产生帧错误（Framing Error）。NUCLEO-C5A3ZG 板载高精度 **48 MHz HSE 晶振**，即使在 `921600 bps` 甚至 `2 Mbps` 高速通信下波特率误差也趋近于 0%。

### 1.3 工业级核心机制：LPDMA2 循环链表 + IDLE 总线空闲中断

| 接收策略 | 921600 bps 中断频率 | 丢包与粘包风险 | CPU 占用率 |
| :--- | :--- | :--- | :--- |
| **轮询阻塞** | 0（死等卡死主循环） | 极高 | 100% |
| **逐字节中断** | ~92,160 次/秒 | 高（频繁打断电机/ADC 实时任务） | 较高 |
| **LPDMA2 循环 + IDLE 中断** | **每包仅 1 次中断！** | **近乎 0（支持任意不定长）** | **< 0.5%** |

**数据零拷贝流转原理**：
1. 按项目总资源仲裁规则，STM32C5A3 的 **`LPDMA2`**（2×LPDMA 共 16 通道，无独立 GPDMA）专供通信外设。
2. `LPDMA2_CH0` 配置为 **Linked-List Circular（循环链表）**，静默把 `LPUART1->RDR` 来的每一个字节搬入 `s_dma_rx_buf[256]`。
3. 当上位机发完一条不定长指令（无论 8 字节还是 100 字节）且总线静默超过 1 个字节传输时间时，串口硬件自动触发 **`IDLE` 中断**；配合 DMA **半满（HT）/ 全满（TC）** 中断，无论发送包多长或多短，回调只需计算新增区间并快速写入无锁环形缓冲区（`RingBuffer`），主循环再按字节流状态机同时解析 **SCPI 文本行** 与 **Binary TLV (`0xAA 0x55`)** 帧，天然免疫粘包与拆包！

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发场景
1. **产线校准与诊断 CLI**：BMS、光伏逆变器、工业网关通过调试串口提供标准化 CLI，实现固件查询、SN 写入、参数校准与黑匣子日志导出。
2. **蜂窝/无线模组与 RS-485 仪表对接**：借助多路 USART 高速解析 4G/Wi-Fi 模组不定长 AT 响应或 Modbus RTU 工业传感器报文。

### 2.2 PCB 功能测试（FCT / ATE）业务场景
1. **C#/.NET 上位机 ATE 主控链路（VCP）**：仅插一根 USB-C 线至 `CN1`，C# 测试软件即可通过虚拟串口下发全套 SCPI / Binary 指令驱动 FCT 治具并毫秒级回收测试结果。
2. **被测板（DUT）串口启动日志自动校验与环回测试（独立 `USART3`）**：FCT 治具用独立一路串口直连 DUT 的调试/通信口，自动捕获 DUT 上电打印的 `"BOOT_OK"` 字符串或收发校验帧，自动判定 DUT 串口焊接与主控固件健康。

---

## 3. 原理图 (Schematic)

### 3.1 双串口（PC 上位机 VCP + DUT 防倒灌测试通道）系统框图

```mermaid
flowchart LR
    PC["PC 上位机 (C# / .NET 8+ FctClient / Tera Term)"]
    STLINK["板载 STLINK-V3EC (CN1 USB-C 转 VCP)"]

    subgraph MCU["STM32C5A3ZGT6 (144 MHz)"]
        LPUART["LPUART1 (VCP 通道)"]
        LPDMA2["LPDMA2 (CH0 RX 循环链表 + CH1 TX 异步发送)"]
        RB["SPSC 无锁 RingBuffer (1024 B)"]
        PARSER["双模协议引擎 (自动识别 SCPI ASCII / Binary 0xAA55)"]
        EXEC["外设命令分发器 (SYS / GPIO / 后续 Ch04~Ch21)"]
        USART_DUT["USART3 (独立 DUT 透传/日志抓包通道)"]
    end

    ISO["防掉电倒灌电平转换 (SN74AXC2T245 + 220Ω + TVS)"]
    DUT["被测 PCB (DUT UART 1.8V / 3.3V / 5V)"]

    PC <--> STLINK
    STLINK <--> LPUART
    LPUART <--> LPDMA2
    LPDMA2 --> RB
    RB --> PARSER
    PARSER <--> EXEC
    PARSER --> LPDMA2
    EXEC <--> USART_DUT
    USART_DUT <--> ISO
    ISO <--> DUT
```

### 3.2 LPDMA2 + IDLE + 双模解析数据流（ASCII）

```text
 PC 发送 "SYS:IDN?\r\n" 或 Binary [AA 55 01 ...]
         |
         v
 [LPUART1->RDR] ==(LPDMA2_CH0 循环搬运)==> [s_dma_rx_buf[256]]
                                                  |
                  IDLE / HT / TC 中断回调 ---------+
                                                  v
                                  线性/回绕分段写入 [RingBuffer 1024B]
                                                  |
                            主循环 FctProto_Poll() 逐字节消费
                                 /                      \
                        首字节 == 0xAA?               ASCII 可打印字符?
                               /                          \
                    [Binary TLV 状态机]             [行缓冲至 '\r' / '\n']
                    (长度守卫 + CRC16-CCITT)        (大小写无关 SCPI 分发)
                               \                          /
                                +---> 执行业务 ---> LPDMA2_CH1 异步发送响应
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 板载 VCP 冲突预警（必看）

板载 `STLINK-V3EC` VCP 默认连接 **`LPUART1`**（`PA2`/`PA3`，支持 `LPUART_CR2.SWAP`），无需外部连线即可直接使用；但 **`PA2` 与板载以太网 PHY `LAN8742A` 的 `ETH_MDIO` 冲突**！当你在第 18 章或系统 4 启用以太网时，请按 **`[请以官方 UM3616 原理图核对]`** 切换备用 USART 焊桥，或直接改用用户 USB Type-C (`PA11/PA12`) / 以太网 TCP 传输协议。

### 4.2 电路：FCT 被测板（DUT）防寄生倒灌串口电平转换电路

被测 PCB 在尚未上电前，若治具串口 TX 保持 `3.3 V` 高电平直连 DUT RX，电流会经 DUT ESD 二极管倒灌（Back-powering）导致 DUT 异常！标准工程方案采用带 **`I_off` 掉电高阻保护** 的双向/定方向转换器（如 `SN74AXC2T245`）：

```text
  3.3V_MCU (治具侧)                                    VDD_DUT (1.8V / 3.3V / 5V)
      |                                                    |
   [100nF]                                              [100nF]
      |         +--------------------------------+         |
      +---------| VCCA                      VCCB |---------+
                |                                |
 MCU_USART3_TX -| A1      SN74AXC2T245       B1 |---[R1: 220Ω]---+---o DUT_RX (探针)
                |         (带 Ioff 防倒灌)       |               |
 MCU_USART3_RX -| A2                         B2 |---[R2: 220Ω]---+---o DUT_TX (探针)
                |                                |               |
  3.3V_MCU -----| DIR1(A->B)          DIR2(B->A) |--- GND    [PESD5V0 TVS]
  MCU_EN_GPIO --| OE# (DUT上电稳定后再拉低使能)  |               |
                |              GND               |              GND (与 DUT 共地)
                +---------------+----------------+
                                |
                               GND
```

**阻尼与带宽计算**：串联 $R_1 = R_2 = 220\ \Omega$ 既把对地短路电流限制在 $3.3\text{ V}/220\ \Omega = 15\ \text{mA}$ 安全区，又与 20 pF 排线电容构成 $f_c = \frac{1}{2\pi \times 220 \times 20\text{ pF}} \approx 36\ \text{MHz}$ 阻尼，对 `2 Mbps` 高速串口波形零衰减！

### 4.3 NUCLEO-C5A3ZG 串口引脚连接表

| 通道 | 信号名 | MCU 引脚 | 核实状态 / 说明 |
| :--- | :--- | :--- | :--- |
| **VCP 上位机口** | `LPUART1_TX` / `LPUART1_RX` | 默认 `PA2` / `PA3`（视板载 `SWAP`/焊桥） | 板载直连 `STLINK-V3EC` (`CN1`)；**注意 `PA2` 与 `ETH_MDIO` 冲突** `[焊桥号请以官方 UM3616 核对]` |
| **DUT 测试口 (选配)** | `USART3_TX` / `USART3_RX` | 如 `PD8` / `PD9` 或 `PB10` / `PB11` | 接外置 USB-TTL 模拟被测 PCB `[具体 AF 与 Morpho 排针请以官方 DS15137 / UM3616 核对]` |
| **通信指示灯** | `LD3` (`PG2`, 低有效) | `PG2` | **已核实 (UM3616)**；每解析一帧合法命令翻转一次 |

### 4.4 硬件物料来源表（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与型号 | 关键规格 / 采购关键词 / 工艺要点 | 参考价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **NUCLEO-C5A3ZG 开发板 + USB-C 数据线** | 利用板载 STLINK-V3EC VCP（`CN1`）即可零外接件完成全部主协议实验 | 已有 / ~¥220 |
| 2 | **`[外购成品模块]`** | **CP2102N / FT232RL 3.3V USB-TTL 模块（选配）** | 用于模拟被测 PCB 串口接入 `USART3` 测试透传；关键词：`CP2102N 3.3V USB转TTL` | ¥18 |
| 3 | **`[外购成品模块]`** | **TXS0104E / SN74AXC4T774 电平转换模块（选配）** | 4 路双向/定方向电平转换（支持 1.8V/3.3V/5V）；关键词：`SN74AXC4T774 电平转换模块` | ¥10 |
| 4 | **`[自制电路/夹具]`** | **DUT 串口热插拔保护转接小板** | **自制工艺详述见下方**（串联 `220 Ω` 阻尼 + `PESD5V0` ESD 防护 + `OE#` 联锁排针，用于多电压 DUT 串口 FCT） | ~¥12（散件） |

> **`[自制电路/夹具]` 制作与上电前自检说明（DUT 串口保护转接小板）**：
> 1. **制作方法**：可将现成 `SN74AXC4T774` / `TXS0104E` 邮票孔模块焊接在 `4×5 cm` 洞洞板上，在 `VCCB`（DUT 侧）与 `VCCA`（MCU 侧）引脚紧贴放置 `100 nF` 0805 退耦电容；DUT 侧 `TX/RX` 串接 `220 Ω` 金属膜电阻并在 `XH2.54` 探针接口边对地焊双向 TVS（如 `PESD5V0S1BA`）；将转换芯片的 `OE#` 引脚加 `10 kΩ` 上拉至 `VCCA`（默认上电禁用隔离），引出至 MCU 控制脚。
> 2. **接入开发板前自检**：不接 DUT（`VCCB = 0 V`），给 `VCCA` 加 `3.3 V` 并向 `A1` 加 `3.3 V` 高电平，实测 `B1` 输出电压应 **`< 0.05 V`**（验证零寄生倒灌！）；再给 `VCCB` 加 `1.8 V` 并拉低 `OE#`，测 `B1` 精准输出 `1.80 V`，合格后即可上板联调。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2 配置清单

| 模块 | 参数项 | 推荐设置 | 说明 |
| :--- | :--- | :--- | :--- |
| **`LPUART1`** | Mode / BaudRate | `Asynchronous`, `115200-8-N-1` | 若选用板级模板会自动对齐 UM3616 VCP 引脚与 `SWAP` 位 |
| **`LPDMA2_CH0`** | Direction / Mode | `LPUART1_RX`, **Linked-List Circular**, Byte 递增 | 循环搬运接收字节至 256 B 静态缓冲 |
| **`LPDMA2_CH1`** | Direction / Mode | `LPUART1_TX`, Standard/Normal, Byte 递增 | 异步发送响应包，不卡死主循环 |
| **NVIC** | `LPUART1_IRQn`, `LPDMA2_CH0/CH1_IRQn` | 全部 Enable，优先级设为 `4` | 必须开 `LPUART1` 中断以捕获 `IDLE` 与 `ORE` 错误自愈 |

### 5.2 核心 C 代码实现（STM32CubeC5 HAL2 风格）

#### 1. 串口 LPDMA2 + IDLE + 无锁环形缓冲区驱动（`drv_vcp_uart.c`）

```c
/* drv_vcp_uart.c - LPUART1 + LPDMA2 循环接收 + IDLE + ORE 自动恢复 */
#include <stdint.h>
#include <stdbool.h>
#include <string.h>
#include "stm32c5xx_hal.h"

#define VCP_DMA_RX_SIZE   256U
#define VCP_RING_SIZE     1024U  /* 须为 2 的幂，位掩码高速回绕 */
#define VCP_RING_MASK     (VCP_RING_SIZE - 1U)
#define VCP_TX_BUF_SIZE   512U

extern hal_uart_handle_t hlpuart1;

static uint8_t           s_dma_rx_buf[VCP_DMA_RX_SIZE];
static uint16_t          s_dma_old_pos = 0U;

static uint8_t           s_ring_buf[VCP_RING_SIZE];
static volatile uint32_t s_ring_head = 0U;
static volatile uint32_t s_ring_tail = 0U;
static volatile uint32_t s_ring_drop_cnt = 0U;

static uint8_t           s_tx_buf[VCP_TX_BUF_SIZE];
static volatile bool     s_tx_busy = false;

static void ring_push_bytes(const uint8_t *data, size_t len)
{
    for (size_t i = 0; i < len; i++) {
        uint32_t next = (s_ring_head + 1U) & VCP_RING_MASK;
        if (next == s_ring_tail) {
            s_ring_drop_cnt++;
            break;
        }
        s_ring_buf[s_ring_head] = data[i];
        s_ring_head = next;
    }
}

bool VCP_ReadByte(uint8_t *out_byte)
{
    if (s_ring_tail == s_ring_head) {
        return false;
    }
    *out_byte = s_ring_buf[s_ring_tail];
    s_ring_tail = (s_ring_tail + 1U) & VCP_RING_MASK;
    return true;
}

void VCP_StartRx(void)
{
    s_dma_old_pos = 0U;
    (void)HAL_UART_ReceiveToIdle_DMA(&hlpuart1, s_dma_rx_buf, VCP_DMA_RX_SIZE);
}

/* HAL2 串口 IDLE / DMA HT / TC 统一接收事件回调 */
void HAL_UART_RxEventCallback(hal_uart_handle_t *huart, uint32_t pos)
{
    if (huart != &hlpuart1) {
        return;
    }
    if (pos != s_dma_old_pos) {
        if (pos > s_dma_old_pos) {
            ring_push_bytes(&s_dma_rx_buf[s_dma_old_pos], pos - s_dma_old_pos);
        } else {
            ring_push_bytes(&s_dma_rx_buf[s_dma_old_pos], VCP_DMA_RX_SIZE - s_dma_old_pos);
            if (pos > 0U) {
                ring_push_bytes(&s_dma_rx_buf[0], pos);
            }
        }
        s_dma_old_pos = (uint16_t)(pos % VCP_DMA_RX_SIZE);
    }
}

/* 串口溢出/噪声错误自愈回调（防调试打断点后 ORE 导致永久哑火） */
void HAL_UART_ErrorCallback(hal_uart_handle_t *huart)
{
    if (huart == &hlpuart1) {
        VCP_StartRx();
    }
}

bool VCP_SendAsync(const uint8_t *data, uint16_t len)
{
    if (len == 0U || len > VCP_TX_BUF_SIZE) {
        return false;
    }
    uint32_t t0 = HAL_GetTick();
    while (s_tx_busy) {
        if ((HAL_GetTick() - t0) > 20U) {
            return false;
        }
    }
    memcpy(s_tx_buf, data, len);
    s_tx_busy = true;
    if (HAL_UART_Transmit_DMA(&hlpuart1, s_tx_buf, len) != HAL_OK) {
        s_tx_busy = false;
        return false;
    }
    return true;
}

void HAL_UART_TxCpltCallback(hal_uart_handle_t *huart)
{
    if (huart == &hlpuart1) {
        s_tx_busy = false;
    }
}
```

#### 2. 双模同构协议引擎（`fct_proto_engine.c`，含越界防护）

```c
/* fct_proto_engine.c - 自动共存 SCPI ASCII + Binary TLV 协议分发引擎 */
#include <stdio.h>
#include <string.h>
#include <ctype.h>
#include "fct_proto.h"  /* 第 0 阶段基线中的 CRC16-CCITT 与 fct_pack_frame */
#include "bsp_gpio.h"

extern bool VCP_ReadByte(uint8_t *out_byte);
extern bool VCP_SendAsync(const uint8_t *data, uint16_t len);

static void handle_scpi_line(char *line)
{
    char resp[128];
    for (char *p = line; *p != '\0'; p++) {
        *p = (char)toupper((unsigned char)*p);
    }

    if (strcmp(line, "SYS:IDN?") == 0) {
        int n = snprintf(resp, sizeof(resp), "OK ST,NUCLEO-C5A3ZG,FCT-FW,v1.0.0\r\n");
        VCP_SendAsync((const uint8_t *)resp, (uint16_t)n);
    } else if (strcmp(line, "SYS:PING?") == 0) {
        VCP_SendAsync((const uint8_t *)"OK PONG\r\n", 9U);
    } else if (strncmp(line, "GPIO:SET ", 9U) == 0) {
        char pin[16] = {0};
        int val = -1;
        if (sscanf(line + 9, "%15s %d", pin, &val) == 2 && (val == 0 || val == 1)) {
            if (strcmp(pin, "LD1") == 0 || strcmp(pin, "PA5") == 0) {
                BSP_LED_Set(BSP_LED_PASS, val != 0);
                VCP_SendAsync((const uint8_t *)"OK\r\n", 4U);
            } else if (strcmp(pin, "LD2") == 0 || strcmp(pin, "PG1") == 0) {
                BSP_LED_Set(BSP_LED_FAIL, val != 0);
                VCP_SendAsync((const uint8_t *)"OK\r\n", 4U);
            } else if (strcmp(pin, "LD3") == 0 || strcmp(pin, "PG2") == 0) {
                BSP_LED_Set(BSP_LED_BUSY, val != 0);
                VCP_SendAsync((const uint8_t *)"OK\r\n", 4U);
            } else if (strcmp(pin, "RELAY") == 0 || strcmp(pin, "PB1") == 0) {
                BSP_FCT_RelaySet(val != 0);
                VCP_SendAsync((const uint8_t *)"OK\r\n", 4U);
            } else {
                VCP_SendAsync((const uint8_t *)"ERR 0x0004 ERR_INVALID_ARG\r\n", 28U);
            }
        } else {
            VCP_SendAsync((const uint8_t *)"ERR 0x0002 ERR_FMT\r\n", 20U);
        }
    } else if (strcmp(line, "GPIO:GET? PC13") == 0) {
        int lvl = (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == HAL_GPIO_PIN_SET) ? 1 : 0;
        int n = snprintf(resp, sizeof(resp), "OK %d\r\n", lvl);
        VCP_SendAsync((const uint8_t *)resp, (uint16_t)n);
    } else {
        VCP_SendAsync((const uint8_t *)"ERR 0x0003 ERR_UNKNOWN_CMD\r\n", 28U);
    }
}

static void handle_bin_frame(const fct_frame_hdr_t *hdr, const uint8_t *payload)
{
    uint8_t  tx_frame[128];
    uint8_t  resp_pl[32];
    uint16_t resp_len = 2U;
    uint16_t status   = 0x0000U;

    switch (hdr->cmd_id) {
        case 0x0001U: /* SYS PING */
            memcpy(&resp_pl[2], "PONG", 4U);
            resp_len = 6U;
            break;
        case 0x0101U: /* GPIO_WRITE_PIN: [port_id, pin, state] */
            if (hdr->len == 3U && payload[0] == 0U && payload[1] == 5U) {
                BSP_LED_Set(BSP_LED_PASS, payload[2] != 0U);
            } else {
                status = 0x0004U;
            }
            break;
        case 0x0102U: /* GPIO_READ_PIN: [port_id, pin] */
            if (hdr->len == 2U && payload[0] == 2U && payload[1] == 13U) {
                resp_pl[2] = (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == HAL_GPIO_PIN_SET) ? 1U : 0U;
                resp_len = 3U;
            } else {
                status = 0x0004U;
            }
            break;
        default:
            status = 0x0003U;
            break;
    }

    resp_pl[0] = (uint8_t)(status & 0xFFU);
    resp_pl[1] = (uint8_t)(status >> 8);
    size_t n = fct_pack_frame(tx_frame, sizeof(tx_frame),
                              FCT_FLAG_RESP, hdr->seq, hdr->cmd_id, resp_pl, resp_len);
    if (n > 0U) {
        VCP_SendAsync(tx_frame, (uint16_t)n);
    }
}

void FctProto_Poll(void)
{
    static enum { ST_IDLE, ST_ASCII, ST_BIN_SOF1, ST_BIN_BODY } st = ST_IDLE;
    static char    ascii_buf[128];
    static uint8_t bin_buf[sizeof(fct_frame_hdr_t) + FCT_MAX_PAYLOAD + 2U];
    static size_t  idx = 0U;
    static size_t  bin_expected = 0U;

    uint8_t b;
    while (VCP_ReadByte(&b)) {
        switch (st) {
            case ST_IDLE:
                if (b == FCT_SOF_0) {
                    bin_buf[0] = b;
                    idx = 1U;
                    st = ST_BIN_SOF1;
                } else if (b >= 0x20U && b <= 0x7EU) {
                    ascii_buf[0] = (char)b;
                    idx = 1U;
                    st = ST_ASCII;
                }
                break;

            case ST_ASCII:
                if (b == '\n' || b == '\r') {
                    if (idx > 0U) {
                        ascii_buf[idx] = '\0';
                        BSP_LED_Toggle(BSP_LED_BUSY);
                        handle_scpi_line(ascii_buf);
                    }
                    st = ST_IDLE;
                } else if (idx < (sizeof(ascii_buf) - 1U)) {
                    ascii_buf[idx++] = (char)b;
                } else {
                    st = ST_IDLE;
                }
                break;

            case ST_BIN_SOF1:
                if (b == FCT_SOF_1) {
                    bin_buf[idx++] = b;
                    bin_expected = sizeof(fct_frame_hdr_t);
                    st = ST_BIN_BODY;
                } else {
                    st = ST_IDLE;
                }
                break;

            case ST_BIN_BODY:
                bin_buf[idx++] = b;
                if (idx == sizeof(fct_frame_hdr_t)) {
                    const fct_frame_hdr_t *hdr = (const fct_frame_hdr_t *)bin_buf;
                    if (hdr->ver != FCT_PROTO_VER || hdr->len > FCT_MAX_PAYLOAD) {
                        st = ST_IDLE; /* 非法版本号或超长，立即中止防止越界访问 */
                        break;
                    }
                    bin_expected = sizeof(fct_frame_hdr_t) + hdr->len + 2U;
                }
                if (idx == bin_expected) {
                    const fct_frame_hdr_t *hdr = (const fct_frame_hdr_t *)bin_buf;
                    uint16_t rx_crc = (uint16_t)bin_buf[idx - 2U] |
                                      ((uint16_t)bin_buf[idx - 1U] << 8);
                    uint16_t calc_crc = fct_crc16_ccitt(&bin_buf[2],
                                        (sizeof(fct_frame_hdr_t) - 2U) + hdr->len);
                    if (rx_crc == calc_crc) {
                        BSP_LED_Toggle(BSP_LED_BUSY);
                        handle_bin_frame(hdr, &bin_buf[sizeof(fct_frame_hdr_t)]);
                    } else {
                        uint8_t err_pl[2] = {0x01U, 0x00U}; /* ERR_CRC */
                        uint8_t tx_err[32];
                        size_t n = fct_pack_frame(tx_err, sizeof(tx_err),
                                                  FCT_FLAG_RESP, hdr->seq, hdr->cmd_id, err_pl, 2U);
                        if (n > 0U) VCP_SendAsync(tx_err, (uint16_t)n);
                    }
                    st = ST_IDLE;
                }
                break;
        }
    }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

### 6.1 报文交互对照示例
- **SCPI 文本交互**：
  ```text
  TX -> SYS:IDN?\r\n
  RX <- OK ST,NUCLEO-C5A3ZG,FCT-FW,v1.0.0\r\n
  TX -> BAD:CMD\r\n
  RX <- ERR 0x0003 ERR_UNKNOWN_CMD\r\n
  ```
- **Binary 帧交互（`0x0001` PING，`SEQ=1`）**：
  - 请求（12 B）：`AA 55 01 02 01 00 01 00 00 00 <CRC_L> <CRC_H>`
  - 响应（18 B）：`AA 55 01 01 01 00 01 00 06 00 00 00 50 4F 4E 47 <CRC_L> <CRC_H>`（`0x0000` + `"PONG"`）

### 6.2 C# / .NET 8+ 双模协议压测程序（`Ch03ProtocolStressTest.cs`）

```csharp
// Ch03ProtocolStressTest.cs - C# / .NET 8+ SCPI + Binary 500次零丢包压测
using System.Diagnostics;
using System.Text;
using FctHost;

namespace FctTests;

public static class Ch03ProtocolStressTest
{
    public static async Task RunAsync(string comPort = "COM3", int loops = 500)
    {
        using var cli = new FctClient(comPort, 115200);

        // 1. 验证 SCPI 正常命令与异常错误码
        string ping = await cli.SendScpiAsync("SYS:PING?");
        if (ping != "OK PONG")
            throw new InvalidOperationException($"PING 失败: {ping}");

        string err = await cli.SendScpiAsync("UNKNOWN:CMD");
        if (!err.StartsWith("ERR 0x0003", StringComparison.Ordinal))
            throw new InvalidOperationException($"未返回预期错误码: {err}");

        // 2. Binary 500 次高频往返压测 + RTT 统计
        var sw = Stopwatch.StartNew();
        for (int i = 0; i < loops; i++)
        {
            var resp = await cli.SendBinaryAsync(0x0001);
            if (resp.StatusCode != 0x0000 || Encoding.ASCII.GetString(resp.Body) != "PONG")
                throw new InvalidOperationException($"第 {i} 次 Binary PING 失败: 0x{resp.StatusCode:X4}");
        }
        sw.Stop();
        Console.WriteLine($"[PASS] Binary PING {loops} 次 0 丢包 0 CRC 错，平均 RTT = {sw.Elapsed.TotalMilliseconds / loops:F2} ms");

        // 3. Binary 控制 LD1 (PA5) 闪烁验证
        var onResp = await cli.SendBinaryAsync(0x0101, new byte[] { 0, 5, 1 });
        if (onResp.StatusCode != 0x0000) throw new InvalidOperationException("LD1 点亮失败");
        await Task.Delay(200);
        var offResp = await cli.SendBinaryAsync(0x0101, new byte[] { 0, 5, 0 });
        if (offResp.StatusCode != 0x0000) throw new InvalidOperationException("LD1 熄灭失败");
        Console.WriteLine("[PASS] 双模协议全项压测通过！");
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 SWD 实时观察与波特率实测
- 在 CubeIDE `Live Expressions` 中添加 `s_ring_head`、`s_ring_tail`、`s_ring_drop_cnt`。正常运行时 `s_ring_drop_cnt` 必须始终为 `0`。
- 用逻辑分析仪抓取发送字符 `'U'`（`0x55`，完美 01010101 方波），在 `115200 bps` 下单个位宽应精确等于 $8.68\ \mu\text{s} \pm 1\%$。

### 7.2 常见坑与故障排查表

| 故障现象 | 可能根因 | 排查与修复方案 |
| :--- | :--- | :--- |
| **终端收到全屏乱码** | 波特率不匹配，或 `LPUART1` 时钟源频率设置与实际不一致 | 核对 CubeMX2 时钟树 `LPUART1` 时钟，用逻辑分析仪测 `'U'` 位宽校验 |
| **发一条正常，第二条再无响应** | `LPDMA2_CH0` 错配为单次 Normal 模式，或断电/断点触发 `ORE` 溢出未自愈 | 确认改为 Circular 链表模式，并保留本章 `HAL_UART_ErrorCallback()` 自动重启接收 |
| **连续无间隔发两条命令粘连漏解** | 误将 DMA 缓冲当单行直接 `strcmp` | 本章“RingBuffer + 逐字节状态机”天然免疫粘包与拆包 |
| **启用以太网后 VCP 彻底失效** | `PA2` 被 `ETH_MDIO` 占用与 `LPUART1` 冲突 | 按 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 第 6 节切换备用 USART 或改用 USB CDC / TCP |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

### 步骤 1：硬件连接与端口确认
1. USB-C 线连接 `CN1`，在 Windows 设备管理器记下 `STLink Virtual COM Port (COMx)` 端口号。

### 步骤 2：CubeMX2 配置与烧录
1. 启用 `LPUART1` (`115200-8-N-1`)，在 `LPDMA2` 配置 `CH0`（RX 循环链表）与 `CH1`（TX 正常模式），开启对应 NVIC 中断。
2. 加入 `fct_proto.h`、`drv_vcp_uart.c`、`fct_proto_engine.c`；`main.c` 启动调用 `VCP_StartRx();`，主循环调用 `FctProto_Poll();`，编译烧录。

### 步骤 3：C#/.NET 上位机验收标准

| 测试用例 | 执行方法 | 验收标准（PASS） |
| :--- | :--- | :--- |
| **TC3-01 终端手工握手** | Tera Term 连 COMx 发 `SYS:IDN?` | 返回 `OK ST,NUCLEO-C5A3ZG,FCT-FW,v1.0.0`，`LD3` 闪烁 |
| **TC3-02 错误码一致性** | 发 `GPIO:SET PA99 1` | 返回 `ERR 0x0004 ERR_INVALID_ARG`，不死机 |
| **TC3-03 C# 500 次压测** | 关闭终端，在 `FctHostRunner` 运行 `Ch03ProtocolStressTest.RunAsync("COMx")` | 500 次 Binary PING **0 丢包、0 CRC 错误**，平均 RTT `< 5 ms` |
| **TC3-04 异常长包抗毁** | 故意发送 `LEN=2000` 非法 Binary 帧头 | 状态机立刻复位回 `ST_IDLE`，无 HardFault 且后续正常帧立即可通 |

---

## 9. 总结 (Summary)

### 核心收获
- 攻克了工业嵌入式最核心的 **LPDMA2 循环链表 + IDLE 空闲中断 + 无锁 RingBuffer** 不定长串口接收架构。
- 建成并验证了贯穿全书 25 篇文档的 **SCPI ASCII + Binary TLV 双模协议引擎** 与 **C# / .NET 8+ `FctClient`** 双端通信基座。

### 自检清单
- [ ] 我已成功跑通 C#/.NET `Ch03ProtocolStressTest` 500 次 0 丢包压测。
- [ ] 我理解 `ST_BIN_BODY` 发现超长 `hdr->len` 时必须立即 `break` 的越界防御原理。
- [ ] 我清楚 `LPUART1 (PA2)` 与第 18 章 `ETH_MDIO` 的冲突规避策略。

### 通往下一章与阶段二实战
现在我们拥有了坚固的“大脑与嘴巴”，接下来给系统装上最精准的“节拍器与秒表”！请进入 **[第 4 章：基本/通用定时器与 LPTIM 低功耗定时](./ch04-timers-basic-gp-lptim.md)**。本章的双模协议引擎也将贯穿全部阶段二 **[系统 1](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)** ~ **[系统 4](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)**。
