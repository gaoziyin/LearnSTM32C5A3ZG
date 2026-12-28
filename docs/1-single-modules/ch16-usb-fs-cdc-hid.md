# 第 16 章：USB 2.0 Full-Speed 协议 — CDC 虚拟串口与 Custom HID 免驱工业通信

> **所属阶段**：阶段一 · 单模块/单协议精讲（21 章之第 16 章）
> **对应芯片与板卡**：STM32C5A3ZGT6（LQFP144，DS15137 / RM0522）· NUCLEO-C5A3ZG（MB2310 / UM3616）
> **前置基准**：请先阅读 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及上一章 [第 15 章：外部高速存储 XSPI 与 M.2 接口](./ch15-xspi-octospi-m2.md)。

---

## 1. 设计概念 (Design Concepts)

在前 15 章中，我们一直借用板载调试器 STLINK-V3EC（`CN1`）自带的 VCP 虚拟串口与 PC 通信。但在真实电子产品量产和商用 PCB FCT 治具交付时，**不可能给每台产品都焊一颗昂贵的 ST-LINK 芯片**，且 ST-LINK VCP 受限于 UART 波特率瓶颈（常见 115200~921600 bps）以及在启用以太网时面临 `PA2 (ETH_MDIO)` 引脚冲突。

STM32C5A3ZGT6 内置 **1 × USB 2.0 Full-Speed（12 Mbps）控制器**，并且 **NUCLEO-C5A3ZG 板载独立用户 USB Type-C 接口（`PA11`/`PA12`）+ 48 MHz 高精度 HSE 晶振**，无需外挂 CH340/CP2102 转串口芯片即可直连 PC，提供极高吞吐率与工业级免驱体验。

### 1.1 USB 2.0 FS 核心概念：枚举、端点与四大传输类型

1. **枚举（Enumeration）**：设备插入 PC 后，主机通过默认控制端点 **EP0** 依次请求设备描述符（含 `VID`/`PID`）、配置描述符、接口描述符与端点描述符，并根据接口类代码（如 `0x02` = CDC、`0x03` = HID）自动加载操作系统内置免驱驱动。
2. **时钟精度要求**：USB 2.0 FS 要求时钟频率为 **$48\text{ MHz} \pm 0.25\%$**；NUCLEO-C5A3ZG 板载无源 **48 MHz HSE 晶振**（$\pm 20\sim 50\text{ ppm}$）远超该标准，枚举稳如磐石。
3. **CDC-ACM vs. Custom HID 工业选型深度对比**：

| 对比维度 | **USB CDC-ACM（虚拟串口）** | **USB Custom HID（自定义免驱接口）** |
| :--- | :--- | :--- |
| **底层传输类型** | **Bulk（批量传输）**，单包最大 64 B，单帧（1 ms）可连续传十几包 | **Interrupt（中断传输）**，固定 64 B 报文，每 1 ms 严格轮询一次 |
| **实测有效速率** | **600 ~ 900 KB/s**（等效 6~9 Mbps 串口，远超传统 UART！） | 确定性实时带宽：**最高 64 KB/s**（延迟严格 $\le 1\text{ ms}$） |
| **产线痛点与优势** | 吞吐极高，极易兼容串口助手与现有 `FctClient`；缺点是 Windows 换插口会变更 `COMx` 号（需按 `VID/PID` 自动检索） | **彻底免 COM 口号漂移！** Windows/Linux/macOS 全免驱，C# 通过 **`HidSharp`** 按 `VID/PID/SerialNumber` 直接绑定打开，拔插零配置 |
| **最佳应用场景** | 高频 ADC 波形流（Sys01）、1 kHz 电机 FOC 遥测（Sys03）、取代 VCP 避让 `PA2/ETH`（Sys04） | 产线多台并行 FCT 治具指令控制（Sys02）、低抖动继电器开关与按键触发上报 |

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发

- **脱离外置转串口芯片的低成本仪器仪表**：示波器、逻辑分析仪、程控电源、电池测试仪直接由 STM32C5A3 USB-C 连 PC，省去 CP2102/FT232 物料与 PCB 面积，同时支持高速波形上传与 USB DFU 一键固件升级。
- **免驱工控加密狗/烧录器/配置盒**：采用 Custom HID 类，产线工人电脑插上即可被公司自研的 C# WPF/Avalonia 软件瞬间识别，免去安装任何第三方串口驱动与管理员权限弹窗。

### 2.2 PCB 功能测试（FCT / ATE）核心业务

1. **多工位治具“一机多控”免漂移接入（Custom HID）**：
   - 一台工控机通过工业 USB Hub 同时挂接 4 台基于 NUCLEO-C5A3ZG 的 FCT 治具。使用 Custom HID + 芯片唯一 96-bit UID 作为 USB 字符串序列号，C# 上位机精准区分“工位 1~4”，即使车间工人拔错 USB 口顺序也不会串号！
2. **高频波形流高速直传（USB CDC）**：
   - 当治具需要将 100 kSPS 采样率的电源上电冲击波形或电机三相电流流实时传回 C# 上位机绘曲线时，115200 bps 串口完全卡爆，而 **USB CDC Bulk 通道（~800 KB/s）** 配合 Binary TLV 帧可丝滑承载实时波形流。
3. **解决以太网 `PA2` 冲突的完美本地控制台**：
   - 当阶段二 `Sys04` 启用板载 LAN8742A 以太网锁定 `PA2 (ETH_MDIO)` 时，用户 USB-C（`PA11/PA12`）与以太网零引脚重叠，是最佳本地调试与急停控制台通道。

---

## 3. 原理图 (Schematic)

### 3.1 USB 2.0 FS 双模（CDC + Custom HID）与 C# 上位机系统架构图

```mermaid
flowchart LR
    subgraph HOST["PC 上位机 (C# / .NET 8+)"]
        APP_CDC["CDC 高速通道 (System.IO.Ports + VID/PID 检索)"]
        APP_HID["Custom HID 免驱通道 (HidSharp 64B 报文)"]
    end

    subgraph USBLINE["USB Type-C 差分链路 (12 Mbps Full-Speed)"]
        CABLE["屏蔽 USB-C 数据线 (含 ESD 保护 + CC 5.1k 下拉)"]
    end

    subgraph MCU["STM32C5A3ZGT6 (48 MHz HSE -> 精准 USB 时钟)"]
        PHY_USB["片内 USB 2.0 FS PHY (PA11 DM / PA12 DP)"]
        STACK["USBX / USB Device 中间件 (EP0 控制 + EP1 Bulk + EP2 Int)"]
        RING["2 KB 非阻塞环形缓冲区 (ISR 与主循环解耦)"]
        PROTO["统一 FCT 协议引擎 (SCPI + Binary TLV 0x0604)"]
        PHY_USB <--> STACK <--> RING <--> PROTO
    end

    APP_CDC <--> CABLE
    APP_HID <--> CABLE
    CABLE <-->|"D+ / D- (90 欧姆差分)"| PHY_USB
```

### 3.2 USB 2.0 FS 64 字节 Custom HID 报文封装统一 FCT Binary 帧结构（ASCII）

```text
  USB Custom HID 固定 64 字节 Interrupt IN/OUT 报告布局（无缝兼容统一 FCT Binary 协议）：
  +----------+------+------+-----+-------+--------+--------+--------+--------------------+-------+
  | Byte 0   | B1   | B2   | B3  | B4    | B5..6  | B7..8  | B9..10 | B11 .. B(10+LEN)   | CRC16 |
  +----------+------+------+-----+-------+--------+--------+--------+--------------------+-------+
  | ReportID | 0xAA | 0x55 | VER | FLAGS |  SEQ   | CMD_ID |  LEN   | PAYLOAD (<= 51 B)  | 2 B   |
  | (0x00)   | SOF0 | SOF1 | 0x01|       | u16 LE | u16 LE | u16 LE |                    | LE    |
  +----------+------+------+-----+-------+--------+--------+--------+--------------------+-------+
  * 优势：直接复用第 01 基准文档的 fct_pack_frame() 与 C# ComputeCrc16Ccitt()，一套协议通吃 UART/CDC/HID/TCP！
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 NUCLEO-C5A3ZG 用户 USB-C 接口核心电路与产线隔离保护（ASCII）

```text
  [NUCLEO-C5A3ZG 板载已集成用户 USB Type-C Sink 电路 (参考 UM3616 原理图)]

  USB Type-C 插座                                             STM32C5A3ZGT6
  +----------------+     +--------------------+               +------------------+
  | D+ (A6/B6)     |---->| USBLC6-2SC6        |---[90R 差分]-->| PA12 (USB_DP)    |
  | D- (A7/B7)     |---->| (低电容 ESD 保护)   |---[90R 差分]-->| PA11 (USB_DM)    |
  | CC1 (A5)       |---[5.1k 1%]---> GND (声明 UFP Sink 角色) |                  |
  | CC2 (B5)       |---[5.1k 1%]---> GND                      | (内部集成 1.5k   |
  | VBUS           |---[分压/检测电路]------------------------>|  DP 上拉电阻)    |
  | GND / SHIELD   |--- GND                                   +------------------+
  +----------------+

  * 产线 FCT 治具防地环路烧电脑 USB 口强力建议：
    当治具测试大功率电源板或带市电/高压被测板时，在 PC 与用户 USB-C 之间串联外购
    [ADuM3160 / ADuM4160 USB 隔离器]（1500~2500 Vrms 隔离），彻底杜绝地环路炸毁工控机主板！
```

### 4.2 关键硬件参数与吞吐率核算

1. **USB 2.0 FS 差分阻抗与上拉机制**：
   - `D+` / `D-` 走线要求 **$90\ \Omega \pm 10\%$ 差分阻抗**；STM32C5A3 内部已集成软件可控的 `1.5 kΩ` 上拉电阻连接至 `DP`（用于向 PC 宣告 Full-Speed 设备插入及软件模拟热重连），无需在外部 PCB 额外焊接 `1.5 kΩ` 电阻！
   - Type-C 接口必须在 `CC1`、`CC2` 各自独立下拉 **`5.1 kΩ (1%)`** 电阻到地（板载已做好），否则用双头 C-to-C 线连接现代笔记本电脑时电脑根本不会给 `VBUS` 供电。
2. **USB CDC 实时流带宽核算**：
   - USB 2.0 FS 理论物理层 12 Mbps，单 1 ms 帧内最多可安排 19 个 64 B Bulk 包（理论上限 $19 \times 64\text{ KB/s} \approx 1.216\text{ MB/s}$）；扣除协议开销后 STM32C5A3 实测稳定连续吞吐 **600 ~ 900 KB/s**，足以无压缩实时传输 **200 kSPS × 16-bit × 双通道** 的高速 ADC 波形！

### 4.3 NUCLEO-C5A3ZG 已核实 USB 引脚表

| 信号名 | MCU 引脚 | 核实状态与冲突红线 |
| :--- | :--- | :--- |
| **`USB_DM`** | **`PA11`**（已核实） | **严禁复用冲突**：启用用户 USB 时不可将 `PA11` 分配给 `FDCAN1_RX` 或 `TIM1_CH4` |
| **`USB_DP`** | **`PA12`**（已核实） | **严禁复用冲突**：启用用户 USB 时不可将 `PA12` 分配给 `FDCAN1_TX` 或 `TIM1_ETR` |
| **VBUS 检测 / CC 监控** | 见板载用户 USB-C 电路 | **`[具体 VBUS 检测引脚号与焊桥请以官方 UM3616 原理图核对]`** |
| **48 MHz HSE 晶振** | **`PH0`** / **`PH1`**（已核实） | 为 USB 提供 $\le \pm 50\text{ ppm}$ 精准 48 MHz 时钟源 |

### 4.4 外部硬件物料来源表：`[外购成品模块]` vs `[自制电路/夹具]`

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 参考单价 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **第二根带屏蔽 USB Type-C 数据线** | 必须支持 **USB 2.0 高速数据传输**（不可买只有 2 芯的纯充电线），带磁环更佳；关键词：`屏蔽 Type-C 数据线 1米` | ¥12 |
| 2 | **`[外购成品模块]`** | **工业级 USB 隔离器（产线大功率测试强烈推荐）** | 基于 **ADuM3160 / ADuM4160**（支持 12 Mbps Full-Speed，1500 Vrms 隔离），保护 PC 主板；关键词：`ADuM3160 USB 隔离器` | ¥35 |
| 3 | **`[自制电路/夹具]`** | **USB-C VBUS 电流/枚举状态监控与手动热拔插测试夹具（选做）** | 见下方详尽自制工艺说明（用于开发期排查 VBUS 浪涌与模拟 USB 掉线重连鲁棒性测试） | ~¥15（散件） |

#### `[自制电路/夹具]` 详细制作工艺与上电前自检（选做：USB 调试断通与 VBUS 观测小板）
- **制作方法**：使用 1 对 16-pin USB Type-C 公头/母座转接小板焊于洞洞板，保持 `D+`/`D-` 最短直连且等长平行（长度 $< 2\text{ cm}$），在 `VBUS` 路径串联 1 枚拨动通断开关 + `0.1 Ω` 采样电阻引出测试针（方便示波器看插拔瞬间浪涌电流），在板侧留出 `D+`、`D-`、`GND` 高阻探针孔供示波器观察 12 Mbps 差分眼图。
- **接入 NUCLEO-C5A3ZG 前自检**：
  1. 断电用万用表确认 `VBUS`、`D+`、`D-`、`GND` 四线严格 1 对 1 直通，相邻引脚间电阻 $> 10\text{ M}\Omega$（绝无 `VBUS` 短到 `D+`/`D-` 烧毁 MCU 风险！）；
  2. 先插普通 U 盘验证电脑能正常读写该转接板后，再接入 NUCLEO-C5A3ZG 用户 USB-C 口。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2（HAL2）关键配置表

| 外设 / 参数 | CubeMX2 配置值 | 工程说明 |
| :--- | :--- | :--- |
| **时钟树** | HSE 48 MHz → SYSCLK **144 MHz**；USB 时钟源 = **48 MHz**（直连 HSE 或精准 PLL 分支） | 保证 USB 48 MHz 误差 $\ll 0.25\%$ |
| **USB_DRD_FS** | Mode: `Device_Only`；Speed: `Full Speed 12 MBit/s`；开启 `USB_IRQn`（优先级 `5`） | 核对 `PA11`/`PA12` 专属分配 |
| **USB 中间件（USBX / USB Device）** | 实验 A：选 **`CDC-ACM`**（虚拟串口）；实验 B：选 **`Custom HID`**（Report Size = 64 B, Polling Interval = 1 ms）；Heap/Memory Pool 设 $\ge 20\text{ KB}$ | STM32C5A3 拥有 256 KB SRAM，给 USBX 留足静态内存池避免枚举分配失败 |

### 5.2 分层固件架构

```text
app_fct_usb.c             <-- 统一协议适配层：自动识别 CDC 流式字节或 HID 64B 报文并分发至 SCPI / Binary 引擎
  ├── drv_usb_cdc_ring.c  <-- CDC-ACM 2 KB 环形缓冲区 + 发送非阻塞状态机（将 ISR 与业务彻底解耦）
  └── drv_usb_hid_io.c    <-- Custom HID 64 字节固定报文接收队列与回复发送封装
```

### 5.3 核心 C 语言实现代码（STM32CubeC5 HAL2 风格）

> **中间件提示**：STM32CubeC5 官方主推 **USBX**（Eclipse ThreadX USB 栈，支持无 RTOS 独立模式与 RTOS 模式）或经典 USB Device 库。以下驱动封装出极简的环形缓冲与 HID 报文抽象层，**底层回调挂接点请按 CubeMX2 实际生成的 `ux_device_cdc_acm.c` / `ux_device_customhid.c` 对接**。

```c
/* drv_usb_cdc_hid.c - USB 2.0 FS CDC-ACM 环形缓冲与 Custom HID 64B 报文统一桥接层 */
#include "stm32c5xx_hal.h"
#include "fct_proto.h"
#include <stddef.h>
#include <stdint.h>
#include <string.h>

/* ==================== 1. USB CDC-ACM 零阻塞 2 KB 环形接收缓冲 ==================== */
#define USB_CDC_RING_CAP   2048U
static uint8_t             g_cdc_ring[USB_CDC_RING_CAP];
static volatile uint16_t   g_cdc_head = 0U;
static volatile uint16_t   g_cdc_tail = 0U;
static volatile uint32_t   g_cdc_drop_cnt = 0U;

/* 由 USBX/CDC 接收回调调用：只做 O(n) 内存拷贝，绝不在中断内解析 SCPI */
void drv_usb_cdc_push_rx_isr(const uint8_t *data, uint32_t len)
{
    for (uint32_t i = 0; i < len; i++) {
        uint16_t next = (uint16_t)((g_cdc_head + 1U) % USB_CDC_RING_CAP);
        if (next != g_cdc_tail) {
            g_cdc_ring[g_cdc_head] = data[i];
            g_cdc_head = next;
        } else {
            g_cdc_drop_cnt++; /* 缓冲区满统计，便于调试排查上位机灌包过快 */
        }
    }
}

/* 主循环非阻塞拉取字节送入第 03 章统一双模协议解析器 */
int drv_usb_cdc_pop_byte(uint8_t *out_byte)
{
    if (g_cdc_tail == g_cdc_head) {
        return 0;
    }
    *out_byte = g_cdc_ring[g_cdc_tail];
    g_cdc_tail = (uint16_t)((g_cdc_tail + 1U) % USB_CDC_RING_CAP);
    return 1;
}

/* ==================== 2. USB Custom HID 64 字节固定报文队列 ==================== */
#define USB_HID_REPORT_LEN 64U
static uint8_t             g_hid_rx_pkt[USB_HID_REPORT_LEN];
static volatile uint8_t    g_hid_rx_ready = 0U;

/* 由底层 USB 发送层实现的钩子函数（具体对接 USBX ux_device_class_hid_event_set） */
extern int bsp_usb_hid_send_report64(const uint8_t report[USB_HID_REPORT_LEN]);

/* Custom HID OUT 端点收到主机 64B 报告时触发 */
void drv_usb_hid_on_out_report_isr(const uint8_t *report, uint32_t len)
{
    if (len >= USB_HID_REPORT_LEN && g_hid_rx_ready == 0U) {
        memcpy(g_hid_rx_pkt, report, USB_HID_REPORT_LEN);
        g_hid_rx_ready = 1U;
    }
}

/**
 * @brief  主循环轮询处理 Custom HID 封装的统一 FCT Binary 帧 (CMD_ID=0x0604 等)
 */
void drv_usb_hid_poll(void)
{
    if (g_hid_rx_ready == 0U) {
        return;
    }
    uint8_t local_rx[USB_HID_REPORT_LEN];
    memcpy(local_rx, g_hid_rx_pkt, USB_HID_REPORT_LEN);
    g_hid_rx_ready = 0U;

    /* 校验帧头 0xAA 0x55 与 CRC16-CCITT-FALSE */
    const fct_frame_hdr_t *hdr = (const fct_frame_hdr_t *)local_rx;
    if (hdr->sof0 != FCT_SOF_0 || hdr->sof1 != FCT_SOF_1 || hdr->ver != FCT_PROTO_VER) {
        return;
    }
    if (hdr->len > (USB_HID_REPORT_LEN - sizeof(fct_frame_hdr_t) - 2U)) {
        return;
    }
    uint16_t calc_crc = fct_crc16_ccitt(&local_rx[2], (sizeof(fct_frame_hdr_t) - 2U) + hdr->len);
    uint16_t rx_crc   = (uint16_t)local_rx[sizeof(fct_frame_hdr_t) + hdr->len]
                      | ((uint16_t)local_rx[sizeof(fct_frame_hdr_t) + hdr->len + 1U] << 8);

    uint8_t resp_payload[16] = {0};
    uint16_t resp_len = 2U;
    if (calc_crc != rx_crc) {
        resp_payload[0] = 0x01U; /* 0x0001 ERR_CRC */
        resp_payload[1] = 0x00U;
    } else if (hdr->cmd_id == 0x0604U) {
        /* 示例：CMD_ID=0x0604 (USB_HID_REPORT) 回传 OK + 芯片 Tick 毫秒数实现低延迟 Ping */
        uint32_t tick = HAL_GetTick();
        resp_payload[0] = 0x00U;
        resp_payload[1] = 0x00U;
        memcpy(&resp_payload[2], &tick, 4U);
        resp_len = 6U;
    } else {
        resp_payload[0] = 0x03U; /* 0x0003 ERR_UNKNOWN_CMD */
        resp_payload[1] = 0x00U;
    }

    uint8_t tx_pkt[USB_HID_REPORT_LEN] = {0};
    if (fct_pack_frame(tx_pkt, sizeof(tx_pkt), FCT_FLAG_RESP, hdr->seq,
                       hdr->cmd_id, resp_payload, resp_len) > 0U) {
        (void)bsp_usb_hid_send_report64(tx_pkt);
    }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

本章承载完整统一 FCT 协议基线（SCPI + Binary TLV），并新增 **`CMD_ID = 0x0604` (`USB_HID_REPORT`)** 用于免驱 Custom HID 低延迟控制。

### 6.1 USB CDC 与 Custom HID 协议映射表

| USB 设备类 | 传输承载协议 | 典型指令 / 帧 | 预期实测指标 |
| :--- | :--- | :--- | :--- |
| **USB CDC-ACM** | 原生透明承载 SCPI ASCII 与 Binary TLV（与 VCP 100% 兼容） | `SYS:IDN?` / `SYS:BENCH? 64KB` | 吞吐率 `>= 400 KB/s`，单次 SCPI RTT `< 1 ms` |
| **USB Custom HID** | 64 字节固定 Interrupt 报告封装统一 Binary 帧 | **`0x0604` (`USB_HID_REPORT`)** | 确定性 RTT `2~4 ms`，Windows/Linux 零驱动、零 COM 口号依赖 |

### 6.2 C# / .NET 8+ 上位机双模验收程序（CDC 吞吐压测 + `HidSharp` 免驱通信）

> 在 `FctHostRunner` 中已于文档 01 安装 `System.IO.Ports` 与 `HidSharp` 两个 NuGet 包，下面直接演示如何同时支持 **USB CDC** 与 **USB Custom HID**！

```csharp
// Ch16UsbFsVerifier.cs - 基于 .NET 8+ 验证用户 USB CDC 高速通道与 Custom HID 免驱通信
using System.Buffers.Binary;
using System.Diagnostics;
using FctHost;
using HidSharp;

namespace FctTests;

public static class Ch16UsbFsVerifier
{
    private const int StUsbVid = 0x0483; // STMicroelectronics 官方 VID
    private const int CustomHidPid = 0x5750; // 与 CubeMX2 Custom HID 描述符 PID 保持一致
    private const ushort CmdUsbHidReport = 0x0604;

    /// <summary>模式 A：验证用户 USB CDC-ACM 虚拟串口高频率收发零丢包</summary>
    public static async Task<int> RunCdcAsync(string userUsbComPort, CancellationToken ct = default)
    {
        // USB CDC 实际按 12 Mbps 全速传输，SerialPort 波特率参数仅作兼容占位
        using var client = new FctClient(userUsbComPort, baudRate: 921600, timeoutMs: 2000);
        Console.WriteLine($"[CDC-1] 用户 USB 口握手: {await client.SendScpiAsync("SYS:IDN?", ct)}");

        var sw = Stopwatch.StartNew();
        int okCnt = 0;
        for (int i = 0; i < 200; i++)
        {
            string pong = await client.SendScpiAsync("SYS:PING?", ct);
            if (pong.Contains("PONG")) okCnt++;
        }
        sw.Stop();
        Console.WriteLine($"[CDC-2] 200 次往返压测: 成功={okCnt}/200, 总耗时={sw.ElapsedMilliseconds} ms (均耗时 {sw.Elapsed.TotalMilliseconds / 200.0:F2} ms)");

        bool pass = (okCnt == 200);
        Console.WriteLine($"=== 第 16 章 USB CDC 验证判定: {(pass ? "PASS" : "FAIL")} ===");
        return pass ? 0 : 1;
    }

    /// <summary>模式 B：验证 Custom HID 按 VID/PID 免驱打开（彻底告别 COM 口号变化！）</summary>
    public static int RunCustomHid()
    {
        HidDevice? dev = DeviceList.Local.GetHidDevices(StUsbVid, CustomHidPid).FirstOrDefault();
        if (dev is null)
        {
            Console.WriteLine($"[FAIL] 未找到 VID=0x{StUsbVid:X4}, PID=0x{CustomHidPid:X4} 的 Custom HID 设备！");
            return 1;
        }
        Console.WriteLine($"[HID-1] 自动发现免驱设备: {dev.GetFriendlyName()} (SN={dev.GetSerialNumber()})");

        using HidStream stream = dev.Open();
        stream.ReadTimeout = 1000;
        stream.WriteTimeout = 1000;

        // HidSharp 要求第 0 字节为 Report ID (0x00)，后续 64 字节为实际 HID 报告载荷
        byte[] txBuf = new byte[1 + 64];
        txBuf[0] = 0x00; // Report ID
        Span<byte> frame = txBuf.AsSpan(1);
        frame[0] = 0xAA; frame[1] = 0x55; frame[2] = 0x01; frame[3] = 0x02;
        BinaryPrimitives.WriteUInt16LittleEndian(frame.Slice(4, 2), 1);               // SEQ=1
        BinaryPrimitives.WriteUInt16LittleEndian(frame.Slice(6, 2), CmdUsbHidReport); // CMD=0x0604
        BinaryPrimitives.WriteUInt16LittleEndian(frame.Slice(8, 2), 0);               // LEN=0
        ushort crc = FctClient.ComputeCrc16Ccitt(frame.Slice(2, 8));
        BinaryPrimitives.WriteUInt16LittleEndian(frame.Slice(10, 2), crc);

        var sw = Stopwatch.StartNew();
        stream.Write(txBuf);
        byte[] rxBuf = new byte[1 + 64];
        int n = stream.Read(rxBuf, 0, rxBuf.Length);
        sw.Stop();

        ReadOnlySpan<byte> rx = rxBuf.AsSpan(1);
        ushort status = BinaryPrimitives.ReadUInt16LittleEndian(rx.Slice(10, 2));
        uint mcuTick  = BinaryPrimitives.ReadUInt32LittleEndian(rx.Slice(12, 4));
        Console.WriteLine($"[HID-2] 收到 64B 响应 (n={n}, RTT={sw.Elapsed.TotalMilliseconds:F2} ms): Status=0x{status:X4}, MCU_Tick={mcuTick} ms");

        bool pass = (n >= 64 && rx[0] == 0xAA && rx[1] == 0x55 && status == 0x0000);
        Console.WriteLine($"=== 第 16 章 USB Custom HID 免驱验证判定: {(pass ? "PASS" : "FAIL")} ===");
        return pass ? 0 : 2;
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 设备管理器与 Wireshark + USBPcap 抓包定位

1. **枚举诊断**：插入用户 USB-C 线后打开 Windows 设备管理器（开启“按连接查看设备”），确认正确枚举出独立的 `USB 串行设备 (COMy)`（CDC）或 `符合 HID 标准的供应商定义设备`（Custom HID），且不带黄色叹号。
2. **Wireshark + USBPcap 深度抓包**：若枚举卡死或收发超时，安装 Wireshark 时勾选 `USBPcap`，捕获目标 USB 根集线器流量，直接查看主机发出的 `GET_DESCRIPTOR` 与 `BULK OUT/IN` / `INTERRUPT OUT/IN` 包是否出现 `STALL` 或 `NAK` 阻塞。

### 7.2 常见坑与故障排查表

| 故障现象 | 根本原因分析 | 精准排查与修复方案 |
| :--- | :--- | :--- |
| **插上用户 USB-C 线电脑毫无声响，设备管理器无刷新** | ① 用了只有电源线的充电 Type-C 线；② 48 MHz USB 时钟未正确使能；③ 忘记启动 USB 中间件 `Device_Start` | 换用确认能传数据的 Type-C 线；核查 CubeMX2 时钟树 USB 分支精确等于 **48 MHz**；检查 `PA11/PA12` 未被其他外设占用 |
| **设备管理器报“未知 USB 设备（设备描述符请求失败）”** | ① USBX 静态内存池或链接脚本 `Heap` 过小导致动态初始化失败；② 中断优先级配置冲突或进入 `HardFault` | 将 USBX 内存池调大至 $\ge 20\text{ KB}$；单步调试确认 `USB_IRQn` 能正常触发且未进 `HardFault` |
| **USB CDC 连续发恰好 64 字节整数倍（如 64 B / 128 B）数据包时，上位机一直卡住等超时** | **USB Bulk 传输经典 ZLP（Zero-Length Packet）机制**：满 64 B 包表示后面还有数据，主机等待短包或 0 字节包结束本次事务！ | 当待发数据长度恰好是 64 的整数倍时，固件末尾需补发 1 个 0 字节 ZLP，或直接让协议包长度包含不定长帧头/换行符 |
| **`HidSharp` 写入报长度异常或 MCU 始终收不到字节 0** | Windows HID API 强制在应用层缓冲区的 **第 0 字节前置 `Report ID`（未定义多 Report ID 时填 `0x00`）**，总长度须为 `1 + 64 = 65` 字节 | 参照第 6.2 节代码，`txBuf` 长度设为 `65`，`txBuf[0] = 0x00`，真实数据从 `txBuf[1]` 开始 |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

1. **硬件连接**：
   - 使用一根确认支持数据传输的 USB Type-C 线，将 NUCLEO-C5A3ZG 的**用户 USB-C 口**接入 PC（`CN1` 仍用于 SWD 烧录，烧录完毕后甚至可拔掉 `CN1` 由外部/用户口独立验证）。
2. **实验 A（USB CDC 虚拟串口）**：
   - 在 CubeMX2 中配置 48 MHz USB 时钟与 `USBX CDC-ACM`，挂接 `drv_usb_cdc_push_rx_isr()` 至统一 SCPI 引擎，编译烧录。
   - 在设备管理器记下新出现的**用户 USB 端口号（`COMy`，区别于 ST-LINK VCP）**，运行 `Ch16UsbFsVerifier.RunCdcAsync("COMy")`，验证 200 次往返压测 100% 通过且单次均耗时 $< 2\text{ ms}$。
3. **实验 B（USB Custom HID 免驱控制）**：
   - 切换工程中间件为 `Custom HID`（64 B Report, PID=`0x5750`），集成 `drv_usb_hid_poll()`，编译烧录。
   - 直接运行 `Ch16UsbFsVerifier.RunCustomHid()`（**无需传任何 COM 口号！**），确认自动按 `VID/PID` 打开设备并收到 `Status=0x0000` 与实时 `MCU_Tick`。
4. **通过判定标准（Pass/Fail Criteria）**：
   - 设备管理器无叹号，热拔插 5 次均能秒级重新枚举恢复；
   - CDC 模式 200 次连发零丢包；Custom HID 模式免驱按 `VID/PID` 直接收发 64 B 帧并校验 CRC16 通过，控制台输出 `PASS`。

---

## 9. 总结 (Summary)

### 核心要点回顾
- 彻底摆脱了板载调试器 VCP 依赖，掌握了利用 NUCLEO-C5A3ZG 板载 **用户 USB-C（`PA11/PA12`）+ 48 MHz HSE** 实现高速 **USB CDC-ACM**（600~900 KB/s）与免驱防漂移 **USB Custom HID**（64 B / 1 ms）两大工业通信方案。
- 学会使用 **C# / .NET 8+** 配合 `System.IO.Ports` 与 `HidSharp` 统一复用 `FctClient` 二进制帧协议，并掌握了 ZLP 零长包、HID Report ID 前置字节及产线 `ADuM3160` 隔离防烧机工程实践。

### 自检清单 (Acceptance Checklist)
- [ ] 已独立跑通用户 USB-C 口的 CDC 虚拟串口压测，且清楚其与 `PA11/PA12` 复用避让原则。
- [ ] 已使用 `HidSharp` 在不指定 COM 口号的情况下完成免驱 Custom HID 双向通信。
- [ ] 牢记大功率/高压 FCT 产线必须串联 `ADuM3160` USB 隔离器保护工控机。

### 上下衔接与阶段二联动
- **上一章**：[第 15 章：外部高速存储 XSPI 与 M.2 接口](./ch15-xspi-octospi-m2.md)
- **下一章**：[第 17 章：双路 FDCAN 工业车载总线协议](./ch17-fdcan-protocol.md)
- **阶段二联动**：本章 USB 2.0 FS 通道将成为 [系统 2：全自动多总线 FCT 治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)、[系统 3：闭环电机驱动系统](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md) 及 [系统 4：网络化产线 ATE 工作站](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（完美避让 `PA2/ETH_MDIO`）的核心本地上位机通道！
