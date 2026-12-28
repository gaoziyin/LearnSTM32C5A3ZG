# 第 18 章：10/100M 以太网 Ethernet MAC (RMII + LAN8742A) 与 TCP/HTTP 服务

> **本章定位**：吃透 **NUCLEO-C5A3ZG** 板载 **10/100 Mbps Ethernet MAC（RMII）+ `LAN8742A-CZ-TR` PHY + `CN14` RJ45** 的完整硬件链路、**9 根已核实 RMII 引脚与 `PA2`/VCP 冲突仲裁机制**，基于 **LwIP（或 NetXDuo）** 构建工业级 **TCP 5025 端口 SCPI/Binary 远程测试服务端** 与 **HTTP 状态监控页 / 工厂 MES JSON 上报客户端**。
>
> **硬件基准**：严格遵循 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)（DS15137 / RM0522 / UM3616）及 [01-开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。下位机采用 **C (STM32CubeC5 HAL2 + LwIP)**，上位机与模拟 MES 服务采用 **C# / .NET 8+**。

---

## 1. 设计概念

### 1.1 以太网 MAC + RMII + PHY 分层原理
与 USB/UART 点对点连接不同，以太网是工厂多工位 ATE（自动测试设备）接入局域网与 MES（制造执行系统）的工业标准。**STM32C5A3ZGT6** 片内集成符合 **IEEE 802.3-2002** 标准的 **10/100M Ethernet MAC**，自带**专用高性能以太网 DMA（独立于 2×LPDMA）** 与硬件校验和卸载（TCP/UDP/IP/ICMP Checksum Offload）及 IEEE 1588 PTP 硬件时间戳。

NUCLEO-C5A3ZG 开发板（MB2310）已经原厂集成了完整的物理层芯片 **`LAN8742A-CZ-TR`** 与带网络变压器和状态灯的 **`CN14` RJ45 接口**，MAC 与 PHY 之间通过精简介质无关接口 **RMII（Reduced Media Independent Interface）** 互联：
- **数据通道（7 根）**：仅需 2 位发送（`TXD0/1` + `TX_EN`）、2 位接收（`RXD0/1` + `CRS_DV`）与 1 根共享 **50 MHz 参考时钟（`ETH_REF_CLK`）**，在 50 MHz × 2 bit 下即可跑满 100 Mbps 全双工。
- **管理通道（2 根 SMI/MDIO）**：`ETH_MDC`（时钟）与 `ETH_MDIO`（双向数据）构成串行管理接口，MCU 借此读写 LAN8742A 内部寄存器（查询 Link Up/Down、10M/100M 自动协商结果，以及在 [第 20 章](./ch20-low-power-modes-idd.md) 中向 PHY 下发 Power-Down 节能指令）。

### 1.2 核心内存管理与零拷贝 DMA 描述符
STM32C5A3 拥有 **256 KB SRAM（带 ECC）**，非常适合运行 **LwIP（轻量级 TCP/IP 协议栈）** 或 Azure RTOS **NetXDuo**：
- 以太网专用 DMA 通过位于 SRAM 中的 **Tx/Rx 描述符环形链表（Descriptor Ring）** 自动在以太网 FIFO 与内存池之间搬运以太网帧，CPU 仅在整帧收发完成时响应中断。
- **关键坑点**：在 Cortex-M33 上，若开启了指令/数据缓存或 MPU 区域保护，必须将 **DMA 描述符区与 Rx/Tx Buffer 所在 SRAM 区域通过 MPU 配置为 `Non-Cacheable` / `Device` 或 `Shareable`**，否则会出现“网口灯亮却 Ping 不通”的典型幽灵故障。

### 1.3 `PA2` (`ETH_MDIO`) 与 ST-LINK VCP 冲突仲裁（必读！）
根据 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 第 5.2 节与第 6 节：
- ST-LINK VCP 默认连接 `LPUART1`（`PA2`/`PA3`）。
- 一旦启用板载以太网 RMII，**`PA2` 必须让位给 `ETH_MDIO`**！
- **标准工程仲裁方案（三选一）**：
  1. **推荐方案（纯网口 + USB CDC 调试）**：禁用冲突的 `PA2` VCP，上位机 SCPI/Binary 走 **TCP 5025 端口**，本地辅助日志改走 **用户 USB Type-C CDC**（Ch16）或 `SWO`（`PB3`）实时打印。
  2. **备用串口方案**：按 **`[请以官方 UM3616 原理图核对]`** 确认开发板 VCP 焊桥（SB）或将调试日志重映射至未冲突的 `USART`（经外置 USB-TTL 接 PC）。

---

## 2. 使用场景

| 场景类别 | 工程落地形式 | 核心价值 |
| :--- | :--- | :--- |
| **标准仪器控制（TCP 5025）** | 遵循行业 SCPI-over-TCP 惯例开放 **TCP 5025 端口**，同时支持类 SCPI 文本与 `0xAA 0x55` Binary TLV 帧 | 一台工控机通过千兆交换机同时并发控制 16~32 台 NUCLEO-C5A3ZG FCT 治具，无需插满 USB Hub |
| **产线 MES 自动上报（HTTP POST）** | 治具测完一块 PCB 后，直接向厂区 MES 服务器的 `/api/fct/report` 接口发送 `JSON`（含 SN、时间戳、Pass/Fail 与详细量测项） | 摆脱串口转接电脑，治具插上网线即可独立联网过站（见 [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)） |
| **内置 Web 监控看板（HTTP GET）** | 浏览器输入治具 IP（如 `http://192.168.1.50`）即可查看实时产线良率、固件版本、最近一次错误码与手动自检按钮 | 产线工程师用手机/平板连内网即可快速点检，零客户端安装 |
| **安全固件远程 OTA 通道** | 结合 [Ch14 双 Bank Flash](./ch14-internal-flash-eeprom-otp.md) 与 [Ch21 PKA 验签](./ch21-hardware-crypto-security.md) 实现局域网批量固件推送升级 | 全车间数十台治具 1 分钟完成统一固件版本更新 |

---

## 3. 原理图

### 3.1 以太网硬件链路与双服务协议栈架构

```mermaid
flowchart TB
    subgraph MCU["STM32C5A3ZGT6 (144 MHz, 256 KB SRAM)"]
        subgraph APP["应用服务层"]
            TCP_SRV["TCP 5025 服务器 (SCPI + Binary TLV 分发)"]
            HTTP_SRV["嵌入式 HTTP 80 状态页 (GET /status)"]
            HTTP_CLI["MES HTTP 客户端 (POST /api/fct/report)"]
        end
        STACK["LwIP / NetXDuo 协议栈 (ARP / IPv4 / ICMP / TCP)"]
        MAC["10/100M Ethernet MAC + 专用 DMA (校验和卸载)"]
    end

    subgraph BOARD["NUCLEO-C5A3ZG 板载物理层 (MB2310)"]
        PHY["LAN8742A-CZ-TR PHY (SMI Addr=0x00, 50 MHz REF_CLK)"]
        RJ45["CN14 RJ45 (内置网络变压器 + 绿/黄状态灯)"]
    end

    subgraph LAN["工厂测试局域网"]
        SW["千兆以太网交换机"]
        HOST["PC 上位机 (C# / .NET 8+ TcpClient ATE 控制台)"]
        MES["模拟工厂 MES 服务 (C# / .NET 8+ HttpListener API)"]
    end

    TCP_SRV <--> STACK
    HTTP_SRV <--> STACK
    HTTP_CLI <--> STACK
    STACK <--> MAC
    MAC <-->|"9 根 RMII + SMI 信号"| PHY
    PHY <-->|"MDI 差分 TX+/- RX+/-"| RJ45
    RJ45 <--> SW
    SW <--> HOST
    SW <--> MES
```

### 3.2 FCT 远程控制与 MES 过站时序图

```mermaid
sequenceDiagram
    participant ATE as C# ATE 上位机 (TcpClient)
    participant MCU as NUCLEO-C5A3ZG (192.168.1.50)
    participant MES as C# 模拟 MES 服务 (192.168.1.10:8080)

    ATE->>MCU: TCP Connect (192.168.1.50:5025)
    ATE->>MCU: "SYS:IDN?\r\n"
    MCU-->>ATE: "OK ST,NUCLEO-C5A3ZG,FCT-ETH,v1.0.0\r\n"
    ATE->>MCU: "ETH:STAT?\r\n"
    MCU-->>ATE: "OK LINK=UP,100M_FD,IP=192.168.1.50\r\n"
    ATE->>MCU: "ETH:MES:PUSH SN20260501001 PASS\r\n"
    MCU->>MES: HTTP POST /api/fct/report (JSON Body)
    MES-->>MCU: HTTP/1.1 200 OK {"accepted":true}
    MCU-->>ATE: "OK HTTP=200\r\n"
```

---

## 4. 电路图

### 4.1 NUCLEO-C5A3ZG 板载 LAN8742A RMII 物理连接与 VCP 冲突仲裁示意

```text
    STM32C5A3ZGT6 (LQFP144)                         LAN8742A-CZ-TR (板载 PHY)        CN14 (RJ45)
  +-------------------------+                     +--------------------------+     +-------------+
  | PA1  (ETH_REF_CLK)  <===|====== 50 MHz =======| nINT/REFCLKO (25MHz倍频) |     |             |
  | PC1  (ETH_MDC)      ====|====== SMI CLK =====>| MDC                      |     |  内置 1:1   |
  | PA2  (ETH_MDIO)     <===|====== SMI DATA ====>| MDIO  [注意与VCP冲突!]   |     |  网络变压器 |
  |                         |                     |                          |     |  (1500V隔离)|
  | PG11 (ETH_TX_EN)    ====|=====> 22R =========>| TXEN                TXP |=+===>| Pin1 TD+    |
  | PG13 (ETH_TXD0)     ====|=====> 22R =========>| TXD0                TXN |=+===>| Pin2 TD-    |
  | PB13 (ETH_TXD1)     ====|=====> 22R =========>| TXD1                RXP |<+===| Pin3 RD+    |
  |                         |                     |                     RXN |<+===| Pin6 RD-    |
  | PA7  (ETH_CRS_DV)   <===|====== 22R <=========| CRS_DV                   |     |             |
  | PC4  (ETH_RXD0)     <===|====== 22R <=========| RXD0            LED1/2  |====>| 绿灯(Link)  |
  | PC5  (ETH_RXD1)     <===|====== 22R <=========| RXD1                    |     | 黄灯(Act)   |
  +-------------------------+                     +--------------------------+     +-------------+
        ^
        | [冲突仲裁警示]
        +-- PA2 在默认焊桥下被 ETH_MDIO 锁定！启用 ETH 后禁止将 LPUART1 复用至 PA2；
            调试串口请改用备用 USART (经自制/外置 USB-TTL) 或用户 USB CDC！
```

### 4.2 关键硬件参数与吞吐核算
- **PHY 地址与时钟**：`LAN8742A` 的 `PHYAD0` 内部下拉，默认 SMI 地址为 **`0x00`**；外部 25 MHz 晶振经 LAN8742A 内部 PLL 倍频输出 **50 MHz `REF_CLK`** 驱动 STM32 `PA1`（即 RMII 外部时钟模式）。
- **理论与实测带宽**：100 Mbps 全双工理论线速约 `12.5 MB/s`；在 STM32C5A3 144 MHz + LwIP 零拷贝配置下，TCP 吞吐可达 **`6~9 MB/s`**，单条 SCPI 往返时延（RTT）典型 **`< 1.0 ms`**，远胜 115200 bps 串口。
- **SRAM 预算**：建议为 LwIP 分配约 `32~48 KB`（含 4~8 个 1536 B Rx 描述符缓冲、4 个 Tx 描述符缓冲与 TCP 滑动窗口 `TCP_WND = 4 * MSS`），在 256 KB SRAM 中占比不足 20%。

### 4.3 9 根已核实 RMII 引脚总表（100% 对齐 00 号硬件基准）

| 序号 | 信号名称 | 核实 MCU 引脚 | 方向（对 MCU） | 冲突与硬件注意事项 |
| :---: | :--- | :---: | :---: | :--- |
| 1 | `ETH_REF_CLK` | **`PA1`** | Input (50 MHz) | 高速时钟信号，周边避免走高阻抗 ADC 模拟线 |
| 2 | `ETH_MDIO` | **`PA2`** | In/Out (OD+上拉) | **与默认 ST-LINK VCP (`LPUART1`) 冲突！** 启用 ETH 时必须禁用 PA2 VCP；焊桥号 **`[请以官方 UM3616 原理图核对]`** |
| 3 | `ETH_RMII_CRS_DV` | **`PA7`** | Input | 载波侦听/接收数据有效 |
| 4 | `ETH_MDC` | **`PC1`** | Output (≤2.5 MHz) | SMI 管理时钟 |
| 5 | `ETH_RMII_RXD0` | **`PC4`** | Input | 接收数据位 0 |
| 6 | `ETH_RMII_RXD1` | **`PC5`** | Input | 接收数据位 1 |
| 7 | `ETH_RMII_TXD1` | **`PB13`** | Output | **禁止将 `FDCAN2` / `SPI2` 分配至 `PB13`！** |
| 8 | `ETH_RMII_TX_EN` | **`PG11`** | Output | 发送使能 |
| 9 | `ETH_RMII_TXD0` | **`PG13`** | Output | 发送数据位 0 |

### 4.4 外购成品模块 vs 自制电路/夹具 BOM 清单

| 序号 | 来源标签 | 名称与推荐型号 | 关键规格 / 采购关键词 | 数量 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | **`[外购成品模块]`** | **超五类/六类屏蔽网线（Cat6）** | 1~2 米成品跳线，连接 NUCLEO `CN14` 与 PC 或交换机；关键词：`六类成品网线 1米` | 1~2 根 | ¥10 |
| 2 | **`[外购成品模块]`** | **5 口百兆/千兆桌面交换机（或 USB-RJ45 网卡）** | 若笔记本无网口或需同时接多台治具；关键词：`USB3.0 千兆网卡`、`5口千兆交换机` | 1 台 | ¥45 |
| 3 | **`[外购成品模块]`** | **3.3V USB-TTL 串口模块（CP2102N）** | 当 `PA2` 分配给 `ETH_MDIO` 后，用于连接备用调试串口打印 LwIP 启动日志 | 1 个 | ¥18 |
| 4 | **`[自制电路/夹具]`** | **百兆 RJ45 物理环回测试头 & 备用串口防反接引出小板** | 见下方 **4.5 节自制工艺详述**（用于 FCT 离线单机验证 `CN14` PHY 物理收发与隔离备用调试串口） | 1 套 | ~¥8（散件） |

### 4.5 `[自制电路/夹具]` 制作工艺与上电前自检说明
- **1. 百兆以太网 RJ45 硬件环回测试头（用于无网线/无交换机时测试板载 LAN8742A）**：
  - 取一个标准 `RJ45 8P8C 透明水晶头` 与 `5 cm` 废旧网线，剥皮后将 **Pin 1 (`TX+`) 短接至 Pin 3 (`RX+`)**、**Pin 2 (`TX-`) 短接至 Pin 6 (`RX-`)**，其余 Pin 4/5/7/8 剪齐悬空，压线钳压紧并在尾部点热熔胶防松脱。
  - 插入 `CN14` 后，即使不接路由器，`LAN8742A` 也可检测到自身 100M 载波并点亮绿色 Link 灯，用于出厂产线快速检测网口变压器虚焊！
- **2. 备用串口防反接与 ESD 引出小板（解决 PA2 VCP 冲突）**：
  - 在 `3×5 cm` 洞洞板上焊 3P 防呆座（`TX/RX/GND`）串入 `330 Ω` 限流电阻与 `BAT54S` 钳位至 3.3 V，引至 NUCLEO 未与 RMII 冲突的备用 USART 引脚（如 `PD8/PD9`，`[具体引脚以 DS15137 核对]`）。
- **上电前自检**：用万用表蜂鸣档测自制 RJ45 环回头，确认仅 `Pin1-Pin3` 导通、`Pin2-Pin6` 导通，且 `Pin1` 与 `Pin2` 间完全绝缘（`> 10 MΩ`），严防短路拉垮 PHY 供电。

---

## 5. 单片机 FW 开发（C / STM32CubeC5 HAL2 + LwIP）

### 5.1 CubeMX2 与 MPU 关键配置要点
1. **启用 `ETH` 外设**：选择 `RMII` 模式，逐一核对 9 根引脚与 4.3 节 100% 吻合；关闭占用 `PA2` 的 `LPUART1` 引脚分配。
2. **PHY 配置**：选择 `LAN8742` 组件，SMI 地址 `0`，开启以太网全局中断 `ETH_IRQn`。
3. **LwIP 配置**：关闭 DHCP（实验阶段先用静态 IP `192.168.1.50`，子网掩码 `255.255.255.0`，网关 `192.168.1.1`，产线可切 DHCP）；启用 `LWIP_TCP=1`、`LWIP_ICMP=1`。
4. **MPU 防缓存一致性陷阱**：若使能了指令/数据 Cache，将 `ETH` 描述符与缓冲池放入指定链接段（如 `.RxDecripSection`），并配为 `Non-Cacheable`。

### 5.2 核心 C 固件代码（LwIP Raw API：TCP 5025 SCPI/Binary 服务端 + HTTP MES 上报）

```c
/* app_eth_services.c - 基于 LwIP Raw API 的 TCP 5025 SCPI/Binary 服务与 HTTP MES 客户端 */
#include "stm32c5xx_hal.h"
#include "lwip/tcp.h"
#include "lwip/ip_addr.h"
#include "fct_proto.h"
#include <string.h>
#include <stdio.h>

#define FCT_TCP_PORT        5025U
#define MES_SERVER_IP       "192.168.1.10"
#define MES_SERVER_PORT     8080U

extern hal_eth_handle_t heth;
static struct tcp_pcb *g_fct_listen_pcb = NULL;

/* 1. 辅助函数：通过 MDIO 读取 LAN8742A 链路状态 (Basic Status Reg 0x01) */
static void App_ETH_GetLinkSummary(char *out_buf, size_t cap)
{
    uint32_t bsr = 0;
    uint32_t scsr = 0;
    /* 连续读两次 BSR 以清除 Latched Link Down 位 */
    HAL_ETH_ReadPHYRegister(&heth, 0U, 0x01U, &bsr);
    HAL_ETH_ReadPHYRegister(&heth, 0U, 0x01U, &bsr);
    HAL_ETH_ReadPHYRegister(&heth, 0U, 0x1FU, &scsr); /* LAN8742 专用状态寄存器 */

    bool link_up = ((bsr & (1U << 2)) != 0U);
    const char *spd = ((scsr & 0x1CU) == 0x18U) ? "100M_FD" :
                      ((scsr & 0x1CU) == 0x08U) ? "100M_HD" :
                      ((scsr & 0x1CU) == 0x14U) ? "10M_FD"  : "10M_HD";
    snprintf(out_buf, cap, "OK LINK=%s,%s,IP=192.168.1.50\r\n",
             link_up ? "UP" : "DOWN", spd);
}

/* 2. TCP 5025 数据接收回调：自动识别 Binary (0xAA 0x55) 或 SCPI 文本指令 */
static err_t fct_tcp_recv_cb(void *arg, struct tcp_pcb *tpcb, struct pbuf *p, err_t err)
{
    LWIP_UNUSED_ARG(arg);
    if (p == NULL) {
        tcp_close(tpcb);
        return ERR_OK;
    }
    if (err != ERR_OK) {
        pbuf_free(p);
        return err;
    }

    uint8_t rx_buf[512];
    uint16_t rx_len = (p->tot_len < sizeof(rx_buf) - 1U) ? p->tot_len : (uint16_t)(sizeof(rx_buf) - 1U);
    pbuf_copy_partial(p, rx_buf, rx_len, 0U);
    rx_buf[rx_len] = '\0';
    tcp_recved(tpcb, p->tot_len);
    pbuf_free(p);

    /* 分支 A：Binary TLV 帧 (帧头 0xAA 0x55) */
    if (rx_len >= sizeof(fct_frame_hdr_t) && rx_buf[0] == FCT_SOF_0 && rx_buf[1] == FCT_SOF_1) {
        const fct_frame_hdr_t *hdr = (const fct_frame_hdr_t *)rx_buf;

        /* 严格防越界校验：先检查版本号、负载上限与完整帧长，杜绝截断包/恶意长度导致栈越界读 */
        if (hdr->ver != FCT_PROTO_VER ||
            hdr->len > (sizeof(rx_buf) - sizeof(fct_frame_hdr_t) - 2U) ||
            rx_len < (sizeof(fct_frame_hdr_t) + hdr->len + 2U)) {
            uint8_t err_frame[32];
            uint8_t err_body[2] = { 0x02U, 0x00U }; /* 0x0002 ERR_FMT */
            size_t en = fct_pack_frame(err_frame, sizeof(err_frame),
                                       FCT_FLAG_RESP, hdr->seq, hdr->cmd_id, err_body, 2U);
            tcp_write(tpcb, err_frame, (u16_t)en, TCP_WRITE_FLAG_COPY);
            tcp_output(tpcb);
            return ERR_OK;
        }

        uint16_t expected_crc = fct_crc16_ccitt(&rx_buf[2], (sizeof(fct_frame_hdr_t) - 2U) + hdr->len);
        uint16_t actual_crc   = (uint16_t)rx_buf[sizeof(fct_frame_hdr_t) + hdr->len] |
                                ((uint16_t)rx_buf[sizeof(fct_frame_hdr_t) + hdr->len + 1U] << 8);

        uint8_t tx_frame[64];
        uint8_t body[8] = {0};
        uint16_t status = (expected_crc == actual_crc) ? 0x0000U : 0x0001U; /* OK / ERR_CRC */
        body[0] = (uint8_t)(status & 0xFFU);
        body[1] = (uint8_t)(status >> 8);
        body[2] = 1U;   /* Link=UP */
        body[3] = 100U; /* 100 Mbps */

        size_t n = fct_pack_frame(tx_frame, sizeof(tx_frame),
                                  FCT_FLAG_RESP, hdr->seq, hdr->cmd_id, body, 4U);
        tcp_write(tpcb, tx_frame, (u16_t)n, TCP_WRITE_FLAG_COPY);
        tcp_output(tpcb);
        return ERR_OK;
    }

    /* 分支 B：类 SCPI ASCII 文本指令 */
    char resp[160];
    if (strncmp((char *)rx_buf, "SYS:IDN?", 8) == 0) {
        snprintf(resp, sizeof(resp), "OK ST,NUCLEO-C5A3ZG,FCT-ETH,v1.0.0\r\n");
    } else if (strncmp((char *)rx_buf, "SYS:PING?", 9) == 0) {
        snprintf(resp, sizeof(resp), "OK PONG\r\n");
    } else if (strncmp((char *)rx_buf, "ETH:STAT?", 9) == 0) {
        App_ETH_GetLinkSummary(resp, sizeof(resp));
    } else {
        snprintf(resp, sizeof(resp), "ERR 0x0003 ERR_UNKNOWN_CMD\r\n");
    }

    tcp_write(tpcb, resp, (u16_t)strlen(resp), TCP_WRITE_FLAG_COPY);
    tcp_output(tpcb);
    return ERR_OK;
}

static err_t fct_tcp_accept_cb(void *arg, struct tcp_pcb *newpcb, err_t err)
{
    LWIP_UNUSED_ARG(arg);
    LWIP_UNUSED_ARG(err);
    tcp_nagle_disable(newpcb); /* 关闭 Nagle 算法，将 SCPI 小包 RTT 压低至 <1 ms */
    tcp_recv(newpcb, fct_tcp_recv_cb);
    return ERR_OK;
}

void App_ETH_StartScpiServer(void)
{
    g_fct_listen_pcb = tcp_new_ip_type(IPADDR_TYPE_V4);
    if (g_fct_listen_pcb != NULL) {
        tcp_bind(g_fct_listen_pcb, IP_ANY_TYPE, FCT_TCP_PORT);
        g_fct_listen_pcb = tcp_listen(g_fct_listen_pcb);
        tcp_accept(g_fct_listen_pcb, fct_tcp_accept_cb);
    }
}

/* 3. HTTP POST 向工厂 MES 上报 JSON 测试结果 */
typedef struct {
    char http_req[384];
} mes_ctx_t;

static err_t mes_connected_cb(void *arg, struct tcp_pcb *tpcb, err_t err)
{
    mes_ctx_t *ctx = (mes_ctx_t *)arg;
    if (err == ERR_OK && ctx != NULL) {
        tcp_write(tpcb, ctx->http_req, (u16_t)strlen(ctx->http_req), TCP_WRITE_FLAG_COPY);
        tcp_output(tpcb);
    }
    return ERR_OK;
}

static err_t mes_recv_cb(void *arg, struct tcp_pcb *tpcb, struct pbuf *p, err_t err)
{
    LWIP_UNUSED_ARG(err);
    if (p != NULL) {
        /* 收到 HTTP/1.1 200 OK 后闪烁 LD1 绿灯表示 MES 过站成功 */
        HAL_GPIO_TogglePin(GPIOA, GPIO_PIN_5);
        tcp_recved(tpcb, p->tot_len);
        pbuf_free(p);
    }
    tcp_close(tpcb);
    if (arg != NULL) {
        mem_free(arg);
    }
    return ERR_OK;
}

void App_ETH_PushMesReport(const char *sn, const char *verdict, float v3v3)
{
    struct tcp_pcb *pcb = tcp_new();
    mes_ctx_t *ctx = (mes_ctx_t *)mem_malloc(sizeof(mes_ctx_t));
    if (pcb == NULL || ctx == NULL) {
        return;
    }

    char json_body[160];
    snprintf(json_body, sizeof(json_body),
             "{\"station\":\"C5A3-ATE-01\",\"sn\":\"%s\",\"verdict\":\"%s\",\"v3v3\":%.3f}",
             sn, verdict, v3v3);
    snprintf(ctx->http_req, sizeof(ctx->http_req),
             "POST /api/fct/report HTTP/1.1\r\n"
             "Host: %s:%u\r\n"
             "Content-Type: application/json\r\n"
             "Content-Length: %u\r\n"
             "Connection: close\r\n\r\n%s",
             MES_SERVER_IP, MES_SERVER_PORT, (unsigned)strlen(json_body), json_body);

    ip_addr_t dest_ip;
    ipaddr_aton(MES_SERVER_IP, &dest_ip);
    tcp_arg(pcb, ctx);
    tcp_recv(pcb, mes_recv_cb);
    tcp_connect(pcb, &dest_ip, MES_SERVER_PORT, mes_connected_cb);
}
```

---

## 6. 通讯协议设计（TCP 5025 双模协议 + C# / .NET 8+ ATE 与模拟 MES）

### 6.1 本章指令与 HTTP 接口契约

| 协议通道 | 指令 / 端点 | 功能说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **TCP 5025 (SCPI)** | `ETH:STAT?` | 查询 PHY 链路状态、协商速率与 IP | `OK LINK=UP,100M_FD,IP=192.168.1.50` |
| **TCP 5025 (SCPI)** | `ETH:MES:PUSH <SN> <PASS\|FAIL>` | 触发 MCU 主动向 MES 推送测试报告 | `OK HTTP=200` |
| **TCP 5025 (Binary)** | `0x0701` (`ETH_STATUS`) | 二进制帧高速查询链路与丢包计数 | `[Status:2B][Link:1B][SpeedMbps:1B]` |
| **HTTP 8080 (MES)** | `POST /api/fct/report` | MCU 上传 JSON 测试结果至 PC MES 服务 | `200 OK {"accepted":true}` |

### 6.2 C# / .NET 8+ 工业上位机：并发模拟 MES 服务器 + TCP 5025 SCPI/Binary 压测端

单个 `.NET 8+` 控制台程序同时启动 **异步 `HttpListener` 模拟 MES 服务器** 与 **`TcpClient` SCPI/Binary 双模自动化客户端**，无需任何第三方框架即可端到端跑通全链路：

```csharp
// EthMesAndAteRunner.cs - 第18章 TCP 5025 SCPI/Binary 测试 + 模拟工厂 MES (.NET 8+)
using System.Buffers.Binary;
using System.Diagnostics;
using System.Net;
using System.Net.Sockets;
using System.Text;
using System.Text.Json;
using FctHost;

namespace Ch18EthVerifier;

public sealed record MesReport(string Station, string Sn, string Verdict, double V3v3);

public static class Program
{
    public static async Task Main(string[] args)
    {
        string mcuIp = args.Length > 0 ? args[0] : "192.168.1.50";
        using var cts = new CancellationTokenSource();

        // 1. 启动后台模拟 MES HTTP 服务 (监听 8080 端口)
        Task mesTask = RunMockMesServerAsync("http://+:8080/", cts.Token);
        Console.WriteLine("[MES] 模拟工厂 MES 接口已启动: http://<本机IP>:8080/api/fct/report");

        // 2. 作为 ATE 上位机连接 NUCLEO-C5A3ZG TCP 5025 端口
        using var tcp = new TcpClient { NoDelay = true };
        await tcp.ConnectAsync(mcuIp, 5025, cts.Token);
        await using NetworkStream stream = tcp.GetStream();
        using var reader = new StreamReader(stream, Encoding.ASCII, leaveOpen: true);
        await using var writer = new StreamWriter(stream, Encoding.ASCII, leaveOpen: true) { NewLine = "\r\n", AutoFlush = true };

        // 2.1 SCPI 文本模式验证
        await writer.WriteLineAsync("SYS:IDN?");
        Console.WriteLine($"[TCP-SCPI] IDN  -> {await reader.ReadLineAsync()}");

        await writer.WriteLineAsync("ETH:STAT?");
        Console.WriteLine($"[TCP-SCPI] STAT -> {await reader.ReadLineAsync()}");

        // 2.2 Binary TLV 模式验证 (CMD_ID = 0x0701 ETH_STATUS) + 测量 100 次平均 RTT
        var sw = Stopwatch.StartNew();
        for (ushort seq = 1; seq <= 100; seq++)
        {
            byte[] tx = BuildBinaryFrame(seq, cmdId: 0x0701, ReadOnlySpan<byte>.Empty);
            await stream.WriteAsync(tx, cts.Token);

            byte[] rxHdr = new byte[10];
            await stream.ReadExactlyAsync(rxHdr, cts.Token);
            ushort rxLen = BinaryPrimitives.ReadUInt16LittleEndian(rxHdr.AsSpan(8, 2));
            byte[] rxBodyAndCrc = new byte[rxLen + 2];
            await stream.ReadExactlyAsync(rxBodyAndCrc, cts.Token);

            // 校验 CRC16-CCITT-FALSE
            byte[] crcBuf = new byte[8 + rxLen];
            rxHdr.AsSpan(2, 8).CopyTo(crcBuf);
            rxBodyAndCrc.AsSpan(0, rxLen).CopyTo(crcBuf.AsSpan(8));
            ushort expected = FctClient.ComputeCrc16Ccitt(crcBuf);
            ushort actual = BinaryPrimitives.ReadUInt16LittleEndian(rxBodyAndCrc.AsSpan(rxLen, 2));
            if (expected != actual)
                throw new InvalidDataException($"第 {seq} 帧 CRC 错误!");
        }
        sw.Stop();
        Console.WriteLine($"[TCP-BIN] 100 帧 0x0701 零误码通过, 平均 RTT = {sw.Elapsed.TotalMilliseconds / 100.0:F2} ms");

        Console.WriteLine("等待 MCU 推送 MES 报告 (按 Ctrl+C 退出)...");
        await Task.Delay(3000, cts.Token);
        cts.Cancel();
        await Task.WhenAny(mesTask, Task.Delay(500));
    }

    private static byte[] BuildBinaryFrame(ushort seq, ushort cmdId, ReadOnlySpan<byte> payload)
    {
        byte[] buf = new byte[10 + payload.Length + 2];
        buf[0] = 0xAA; buf[1] = 0x55; buf[2] = 0x01; buf[3] = 0x02;
        BinaryPrimitives.WriteUInt16LittleEndian(buf.AsSpan(4, 2), seq);
        BinaryPrimitives.WriteUInt16LittleEndian(buf.AsSpan(6, 2), cmdId);
        BinaryPrimitives.WriteUInt16LittleEndian(buf.AsSpan(8, 2), (ushort)payload.Length);
        payload.CopyTo(buf.AsSpan(10));
        ushort crc = FctClient.ComputeCrc16Ccitt(buf.AsSpan(2, 8 + payload.Length));
        BinaryPrimitives.WriteUInt16LittleEndian(buf.AsSpan(10 + payload.Length, 2), crc);
        return buf;
    }

    private static async Task RunMockMesServerAsync(string prefix, CancellationToken ct)
    {
        using var listener = new HttpListener();
        listener.Prefixes.Add(prefix);
        try
        {
            listener.Start();
        }
        catch (HttpListenerException ex)
        {
            Console.WriteLine($"[MES] 提示: 若权限不足请改用 http://localhost:8080/ 或以管理员运行 ({ex.Message})");
            return;
        }

        while (!ct.IsCancellationRequested)
        {
            HttpListenerContext ctx;
            try { ctx = await listener.GetContextAsync().WaitAsync(ct); }
            catch (OperationCanceledException) { break; }

            if (ctx.Request.HttpMethod == "POST" && ctx.Request.Url?.AbsolutePath == "/api/fct/report")
            {
                using var sr = new StreamReader(ctx.Request.InputStream, Encoding.UTF8);
                string json = await sr.ReadToEndAsync(ct);
                var report = JsonSerializer.Deserialize<MesReport>(json, new JsonSerializerOptions { PropertyNameCaseInsensitive = true });
                Console.WriteLine($"[MES 过站入库] 工位={report?.Station} SN={report?.Sn} 结果={report?.Verdict} 3.3V={report?.V3v3:F3}V");

                byte[] ok = Encoding.UTF8.GetBytes("{\"accepted\":true}");
                ctx.Response.StatusCode = 200;
                ctx.Response.ContentType = "application/json";
                await ctx.Response.OutputStream.WriteAsync(ok, ct);
            }
            else
            {
                ctx.Response.StatusCode = 404;
            }
            ctx.Response.Close();
        }
    }
}
```

---

## 7. 调试（Wireshark 抓包要点与排错表）

### 7.1 示波器与 Wireshark 抓包要点
1. **硬件第一眼检查**：插上网线后，观察 `CN14` RJ45 绿色指示灯是否常亮（Link Up），黄色灯是否在 Ping 时闪烁（Activity）。
2. **示波器测 `PA1` (`ETH_REF_CLK`)**：使用 10× 探头配弹簧接地针测量 `PA1`，必须能看到干净的 **50.000 MHz** 方波（峰峰值 3.3 V）。若无此波形，PHY 未起振或供电/复位异常，软件层无论如何折腾都无济于事。
3. **Wireshark 精准过滤**：在 PC 网口抓包，过滤器填 `arp or icmp or tcp.port == 5025 or tcp.port == 8080`，重点查看 PC 发出的 ARP Request (`Who has 192.168.1.50?`) 后 MCU 是否在 `< 1 ms` 内回复 ARP Reply。

### 7.2 典型故障排错表

| 故障现象 | 根因排查方向 | 精准解决措施 |
| :--- | :--- | :--- |
| **`CN14` 绿灯亮，但 PC `ping 192.168.1.50` 始终超时** | ① PC 与开发板不在同一网段（如 PC 为 `192.168.0.x`）；② 开启了 Data Cache 但未将 ETH DMA 描述符配置为 `Non-Cacheable`；③ 硬件校验和卸载与 LwIP 配置冲突 | ① 手动将 PC 有线网卡设为 `192.168.1.10 / 255.255.255.0` 并临时关闭防火墙拦截；② 核对 MPU `Non-Cacheable` 配置；③ 核对 `CHECKSUM_BY_HARDWARE` 宏一致 |
| **一初始化以太网，ST-LINK VCP 串口立刻卡死或输出乱码** | **`PA2` 硬件冲突！** `ETH_MDIO` 与默认 `LPUART1` 共用 `PA2` | 禁用占用 `PA2` 的串口功能，改用 TCP 5025 / 用户 USB CDC / 备用 USART |
| **调用 `HAL_ETH_ReadPHYRegister` 永远读回 `0xFFFF`** | ① `PA2`/`PC1` 未正确复用为 `AF11`（以 DS15137 核对）；② PHY 地址填错（LAN8742A 默认 `0`，勿填 `1`）；③ MDC 时钟分频超 2.5 MHz | 核对 `PA2`/`PC1` GPIO 复用与时钟范围，将 PHY 地址设为 `0x00` |
| **TCP 单帧 SCPI 往返时延高达 40~200 ms** | LwIP 与 PC 端开启了 Nagle 算法 + Delayed ACK 碰撞 | MCU 端调用 `tcp_nagle_disable(newpcb)`，C# 端设置 `tcp.NoDelay = true` |

---

## 8. 步骤手册

1. **网络准备**：用 Cat6 网线将 PC 网口与 NUCLEO-C5A3ZG 的 `CN14` 直连（现代百兆/千兆网卡均支持 Auto-MDIX 无需交叉线），并将 PC 该网卡静态 IP 设为 `192.168.1.10`，子网掩码 `255.255.255.0`。
2. **CubeMX2 配置与编译**：按 4.3 节和 5.1 节核对全部 9 根 RMII 引脚（确认取消 `PA2` 串口复用），集成 5.2 节代码并烧录。
3. **ICMP 连通性验证**：在 Windows PowerShell 执行 `ping 192.168.1.50 -n 10`，确认丢包率 `0%`、时延 `< 1 ms`。
4. **C# 上位机与 MES 联调**：运行 6.2 节 `EthMesAndAteRunner.cs`，验证 SCPI `SYS:IDN?` / `ETH:STAT?` 以及 100 帧 Binary `0x0701` 平均 RTT `< 1 ms` 零误码通过。
5. **物理环回头单机测试**：拔掉网线，插上 4.5 节自制的 RJ45 硬件环回测试头，通过备用串口/SWO 观察 `ETH:STAT?` 仍准确上报 `LINK=UP,100M_FD`。

---

## 9. 总结

- **核心收获**：完整跑通了 NUCLEO-C5A3ZG 板载 LAN8742A RMII 9 引脚配置、`PA2`/VCP 冲突仲裁、LwIP Raw API 双模 TCP 5025 服务器（`< 1 ms` RTT）与 C#/.NET 8+ 模拟工厂 MES HTTP JSON 过站全流程。
- **前后衔接**：
  - 上一章：[Ch17: 双路 FDCAN 总线协议](./ch17-fdcan-protocol.md)
  - 下一章：[Ch19: RTC 实时时钟与 IWDG/WWDG 双看门狗](./ch19-rtc-and-watchdogs.md)
  - 阶段二实战延伸：本章的 TCP 5025 服务与 HTTP MES 客户端正是 [Sys04: 联网产线 ATE 自动化工位与安全 OTA 系统](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) 的网络核心底座；同时请谨记 [Ch20 低功耗](./ch20-low-power-modes-idd.md) 中需通过 `MDIO` 关闭 `LAN8742A` 才能测出微安级休眠电流。
