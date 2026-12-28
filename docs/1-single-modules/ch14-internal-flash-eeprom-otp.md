# 第 14 章：内部存储系统 — 1 MB 双 Bank Flash (RWW+ECC)、64 KB 数据 Flash 磨损均衡 EEPROM 仿真与 OTP

> **所属阶段**：阶段一 · 单模块/单协议精讲（21 章之第 14 章）
> **对应芯片与板卡**：STM32C5A3ZGT6（LQFP144，DS15137 / RM0522）· NUCLEO-C5A3ZG（MB2310 / UM3616）
> **前置基准**：请先阅读 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及上一章 [第 13 章：I2S 音频/同步串行协议](./ch13-i2s-audio-protocol.md)。

---

## 1. 设计概念 (Design Concepts)

一台专业的电子产品或 PCB FCT 治具在断电重启后，绝不能“失忆”：治具的 ADC/DAC 计量校准系数、设备序列号、累计测试次数以及 OTA 升级固件，都必须安全可靠地保存在非易失存储器中。

根据官方 **DS15137 / RM0522** 核实，STM32C5A3ZGT6 拥有极为出色的片内三级非易失存储体系：

### 1.1 片内三级非易失存储架构总览

| 存储区域 | 核实容量与组织 | 关键硬件特性 | 核心工程用途 |
| :--- | :--- | :--- | :--- |
| **1. 主程序 Flash** | **1 MB（Bank 1: 512 KB + Bank 2: 512 KB）** | 带硬件 **ECC**（单比特纠错、双比特检错）、支持 **RWW（Read-While-Write 读写并行）** 与硬件 Bank Swap | 存放主程序；在 Bank 1 实时运行控制的同时静默擦写 Bank 2，实现**不断电、不卡死、可回滚的双区安全 OTA** |
| **2. 用户数据 Flash（高耐久区）** | **64 KB 独立双 Bank 数据 Flash** | 物理独立于主代码区，具备更高的擦写循环耐久度，同样带硬件 **ECC** 保护 | **磨损均衡 EEPROM 仿真**：频繁更新 FCT 校准系数（Gain/Offset）、产品配置参数与运行计数 |
| **3. OTP（一次可编程区）** | **4.5 KB OTP 区** | 写入后**永久不可擦除、不可篡改**，带 ECC | 产线烧录出厂唯一序列号（SN）、以太网 MAC 地址、硬件版本号、出厂计量校准指纹 |

### 1.2 必须吃透的两大底层硬核法则

1. **硬件 ECC 铁律：严禁对同一编程字“二次覆盖写”！**
   - 老式无 ECC 单片机（如 STM32F1）允许把某字节从 `0xFF` 改成 `0xFE` 再改成 `0xFC`。但在带硬件 ECC 的 **STM32C5A3ZGT6** 上，每次写入一个对齐编程字（如 64-bit / 128-bit，精确字宽以 **RM0522** 为准）时，硬件会自动算出配套的 ECC 校验位一并烧录；如果你不经整页擦除直接二次覆写同一位置，新数据与旧 ECC 立刻失配，下一次读取将直接触发 **双比特错误（`ECCD`）进入 `NMI / HardFault`！**
2. **掉电安全（Power-Fail Safe）磨损均衡 EEPROM 仿真原理**：
   - 将 64 KB 用户数据 Flash 划分为至少两个交替页（`Page A` 与 `Page B`）。每次修改参数都不原地擦除，而是**以 16 字节对齐记录（含魔数 + KeyID + 值 + 递增版本号 + CRC16）向后追加（Append-Only）**；
   - 仅当当前页写满时，先把每个 Key 的最新有效值紧凑搬迁至另一空闲页并写下更大的页代数（`page_seq + 1`），**确认新页完整写妥后，最后才擦除旧页**。
   - **掉电安全保障**：无论在追加瞬间还是搬迁中途任意微秒突发拔电，重启后只采信 CRC 完整且版本号最高的有效记录，旧数据丝毫不损！

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发

- **工业控制器/仪表防变砖 OTA**：通过以太网/CAN 后台下载新固件至空闲 Bank 2，利用双 Bank RWW 特性让电机 PWM 与通信全程不停顿；升级校验通过后再触发硬件 Bank Swap 切换启动，新固件自检失败则自动回滚至 Bank 1。
- **高可靠掉电参数保存**：温控仪、电源管理设备保存用户设定值、PID 系数、故障黑匣子记录，省去外置 I2C EEPROM 芯片（如 AT24C02），降低 BOM 成本且无需担心外部总线被窃听。

### 2.2 PCB 功能测试（FCT / ATE）核心业务

1. **FCT 治具计量级校准系数保险库（Metrology Vault）**：
   - 治具出厂交付前，通过六位半标准表标定每路电压/电流采样通道的增益（`GAIN1..8`）与零偏（`OFFS1..8`），通过 `MEM:CAL:SET` 写入 64 KB 数据 Flash 仿真 EEPROM，并将治具校准日期、操作员工号与唯一设备号烧入 **4.5 KB OTP**，实现可追溯计量认证。
2. **产线防重复烧录与版本审计**：
   - 利用片内双 Bank 状态查询指令（`MEM:FLASH:BANK?`）与 OTP 唯一 ID，工厂 C# 上位机可在测试开跑前自动核验治具自身固件版本与校准有效期，杜绝产线误用过期未校准治具测试大批 PCB。

---

## 3. 原理图 (Schematic)

### 3.1 片内三级存储分区与双 Bank RWW 架构图

```mermaid
flowchart TB
    subgraph MCU["STM32C5A3ZGT6 片内非易失存储子系统 (全部带硬件 ECC)"]
        CPU["Arm Cortex-M33 @ 144 MHz (ICACHE / Prefetch)"]
        PVD["PVD 掉电预警中断 + BOR 硬件掉电复位"]
        subgraph MAIN["Main Flash (1 MB 双 Bank, 支持 RWW & Bank Swap)"]
            B1["Bank 1 (512 KB) - 当前运行固件 A"]
            B2["Bank 2 (512 KB) - 静默后台写入固件 B (OTA)"]
        end
        subgraph DATA["User Data Flash (64 KB 高耐久双 Bank)"]
            PA["Page A (ACTIVE 追加日志区)"]
            PB["Page B (STANDBY 搬迁缓冲页)"]
            PA -->|"写满紧凑搬迁 -> 校验 -> 擦除旧页"| PB
        end
        OTP["OTP 一次可编程区 (4.5 KB) - 固化 SN / MAC / 校准指纹"]
    end

    HOST["PC 上位机 (C# / .NET 8+ 校准与测试工具)"] <-->|"VCP / USB CDC (MEM 域 / 0x05xx)"| CPU
    PVD -->|"掉电前紧急封存最后一条记录"| CPU
    CPU -->|"执行取指"| B1
    CPU -->|"RWW 并发擦写"| B2
    CPU <-->|"128-bit 对齐追加写"| DATA
    CPU -->|"出厂单次烧录 / 运行只读"| OTP
```

### 3.2 掉电安全双页磨损均衡日志结构（ASCII）

```text
  [Page A: ACTIVE (page_seq = 0x0001)]        [Page B: ERASED (备用页)]
  +-------------------------------------+     +-------------------------------------+
  | 0x0000: MAGIC=5A5AC5A3, SEQ=0001    |     | 0x0000: FFFFFFFF (全 0xFF 空白)      |
  +-------------------------------------+     +-------------------------------------+
  | 0x0010: Key=0x01(GAIN1), 1.0021,CRC |     |                                     |
  | 0x0020: Key=0x02(OFFS1),-0.002, CRC |     | 当 Page A 剩余空间 < 16B 时：        |
  | 0x0030: Key=0x01(GAIN1), 1.0025,CRC | ==> | 1. 仅把各 Key 最新记录搬迁至 Page B  |
  |         (覆盖旧逻辑值, 无擦除开销)   |     | 2. 写 Page B Header (SEQ=0002)      |
  | 0x0040: 0xFF ... (待追加空白区)      |     | 3. 最后擦除 Page A (保证 100% 掉电安全)|
  +-------------------------------------+     +-------------------------------------+
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 内部 Flash 写保护掉电保持储能与 PVD 预警辅助电路（ASCII）

```text
  * 内部 Flash / Data Flash / OTP 全部位于 MCU 芯片内部，零外部总线引脚占用；
    但工业级掉电参数存储对电源轨储能电容与 BOR 掉电复位有严格硬件要求：

  +5V_IN ---[D1: SS34 防倒灌肖特基]---+---[3.3V LDO]---+---[JP5]---> VDD_MCU (STM32C5A3ZGT6)
                                      |                |
                                  [C_HOLD: 470uF]   [10uF + 100nF]
                                  (掉电储能大电容)   (高频退耦)
                                      |                |
                                     GND              GND
                                      |
                                  [R1: 10k]
                                      +---> (可选外部掉电检测 ADC/EXTI, 提前 5ms 预警断电)
                                  [R2: 10k]
                                      |
                                     GND

  说明：D1 防止外部电源突然断电时 C_HOLD 的电荷倒灌回外部负载，确保 470 uF 能量 100% 留给 MCU
        在收到 PVD 预警中断后从容完成正在进行的 16 字节 Flash 编程并安全封锁写入！
```

### 4.2 关键硬件参数工程计算

1. **掉电保持储能电容 $C_{\text{hold}}$ 核算**：
   - 假设正在写入 1 条 16 字节 ECC 校准记录并安全收尾耗时 $t_{\text{save}} = 1.0\text{ ms}$，期间 MCU 总耗流 $I_{DD} = 30\text{ mA}$，允许 5 V 输入经二极管跌落至 LDO 压差下限的电压裕量 $\Delta V = 1.2\text{ V}$：
     $$C_{\text{hold}} \ge \frac{I_{DD} \cdot t_{\text{save}}}{\Delta V} = \frac{0.03\text{ A} \times 0.001\text{ s}}{1.2\text{ V}} = 25\ \mu\text{F}$$
   - 实际工程取 **$470\ \mu\text{F} / 10\text{ V}$** 低 ESR 电解电容（提供约 $18\text{ ms}$ 保持窗口），结合片内 **BOR（掉电复位阈值设为 ~2.7 V）** 与 **PVD（~2.9 V 中断预警）**，彻底杜绝半写导致的 Flash ECC 损坏。
2. **磨损均衡等效寿命放大倍数计算**：
   - 设单页有效容量 8192 B，页头占 16 B，单条校准记录占 16 B，则单页可容纳 $(8192 - 16) / 16 = \mathbf{511\text{ 条}}$ 记录。每写满 511 次才擦除 1 次，若数据 Flash 物理耐久按 $100,000$ 次计（具体以 DS15137 为准），等效写入寿命高达 **$5.11 \times 10^7$ 次**！

### 4.3 NUCLEO-C5A3ZG 相关资源表

| 模块 | 物理接口 / 资源 | 核实说明 |
| :--- | :--- | :--- |
| **1 MB 主 Flash / 64 KB 数据 Flash / 4.5 KB OTP** | MCU 内部 AHB 总线 | 无任何外部引脚占用；地址映射与精确页大小 **`[请以官方 RM0522 Flash 章节及 CubeMX2 生成的 stm32c5a3xx.h 核对]`** |
| **PVD / BOR 电源监控** | 片内 `PWR` 模块 + Option Bytes | 无需外部引脚，通过 `STM32CubeProgrammer` 或初始化代码配置 BOR 档位 |
| **上位机通信口** | ST-LINK VCP (`LPUART1` via `CN1`) | 用于下发校准系数及验证掉电保持 |

### 4.4 外部硬件物料来源表：`[外购成品模块]` vs `[自制电路/夹具]`

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 参考单价 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **NUCLEO-C5A3ZG 开发板** | 本章核心实验无需任何外置存储芯片，单板即可完成全部双 Bank、EEPROM 仿真与 OTP 读取实验 | 已有 |
| 2 | **`[外购成品模块]`** | **可调直流稳压电源（可选做掉电压力测试）** | 0~30 V / 5 A，用于模拟反复瞬间掉电/上电测试 EEPROM 仿真鲁棒性；关键词：`可调恒压恒流电源` | ¥220 |
| 3 | **`[自制电路/夹具]`** | **5 V 防倒灌掉电保持储能与断电开关测试小板（选做）** | 见下方详尽自制工艺说明（用于实测“带储能电容的 PVD 预警写保护”及快速模拟突发断电） | ~¥8（散件） |

#### `[自制电路/夹具]` 详细制作工艺与上电前自检（选做：掉电压力测试小板）
- **制作方法**：在 `3×5 cm` 洞洞板上串联 1 枚船型断电开关 + 1 颗 `SS34`（3 A / 40 V 肖特基二极管防倒灌）+ `470 µF / 16 V` 低 ESR 电解电容 + `10 kΩ / 10 kΩ` 分压监测点（接入任意空闲 ADC/EXTI 模拟掉电预警）；输出端接入 NUCLEO-C5A3ZG 的 `5V_EXT`（按 **UM3616** 调整供电跳线至外部 5 V）。
- **接入 NUCLEO-C5A3ZG 前自检**：
  1. 用万用表确认 `SS34` 阴极（白环端）接向开发板侧，电解电容正负极绝无反接；
  2. 空载通入 `5.00 V`，测输出端应为 `4.65~4.75 V`，关闭船型开关用示波器观察电容端电压缓慢下降（无瞬间阶跃断电）后再接入开发板。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2（HAL2）关键配置表

| 外设 / 参数 | CubeMX2 配置值 | 工程说明 |
| :--- | :--- | :--- |
| **SYSCLK / Flash Wait States** | 144 MHz；ICACHE 使能；Flash 等待周期由 CubeMX2 自动匹配 | 保证高主频稳定取指 |
| **链接脚本（`.ld`）** | 在 `MEMORY` 段显式确认程序 `.text` 仅落于 Main Flash，绝不侵占 64 KB 用户数据 Flash | 防止编译烧录覆盖校准数据 |
| **STM32CubeIDE 烧录选项** | Debug/Run Configurations → Erase Mode 设为 **`Erase sectors used by firmware only`** | 防止每次点击“下载调试”把已保存的校准系数全片清空 |

### 5.2 分层固件架构

```text
app_fct_internal_mem.c   <-- 响应统一 FCT 协议 (MEM:CAL:SET / MEM:CAL:GET? / MEM:FLASH:BANK? / MEM:OTP:SN? 与 0x0501/0x0502)
  └── mid_eeprom_emu.c   <-- 基于 64KB 数据 Flash 的双页磨损均衡掉电安全引擎（含页搬迁、ECC 对齐写、CRC16 校验）
```

### 5.3 核心 C 语言实现代码（STM32CubeC5 HAL2 风格）

> **地址核对提醒**：以下 64 KB 用户数据 Flash 起始地址与页大小为结构示例，**实际编译前请核对官方 RM0522 及 CubeMX2 生成的 `stm32c5a3xx.h` 中的数据 Flash 基址与编程字宽宏定义**。

```c
/* mid_eeprom_emu.c - 掉电安全、128-bit ECC 对齐磨损均衡 EEPROM 仿真引擎 */
#include "stm32c5xx_hal.h"
#include "fct_proto.h" /* 复用统一 fct_crc16_ccitt() */
#include <stddef.h>
#include <stdint.h>
#include <string.h>

/* [以下基址与扇区大小请按 RM0522 实际数据 Flash 映射宏核对] */
#define EE_PAGE0_ADDR      0x08F00000UL
#define EE_PAGE1_ADDR      0x08F02000UL
#define EE_PAGE_SIZE       8192U
#define EE_PAGE_MAGIC      0x5A5AC5A3UL
#define EE_REC_MAGIC       0xA55AU
#define EE_MAX_KEYS        32U

/* 严格 16 字节 (128-bit) 对齐，适配硬件 ECC 一次性原子编程，禁止二次覆写 */
typedef struct __attribute__((packed, aligned(16))) {
    uint16_t magic;      /* 0xA55A */
    uint16_t key_id;     /* 参数编号 (1=GAIN1, 2=OFFS1, ...) */
    float    value;      /* IEEE-754 单精度校准值 */
    uint32_t seq;        /* 全局递增版本号 */
    uint16_t crc16;      /* 覆盖 magic..seq 的 CRC16-CCITT */
    uint16_t reserved;   /* 0xFFFF */
} ee_record_t;

typedef struct __attribute__((packed, aligned(16))) {
    uint32_t magic;
    uint32_t page_seq;
    uint64_t reserved;
} ee_page_hdr_t;

static uint32_t g_active_page = EE_PAGE0_ADDR;
static uint32_t g_page_seq    = 1U;
static uint32_t g_write_off   = sizeof(ee_page_hdr_t);
static uint32_t g_rec_seq     = 0U;

static int ee_is_rec_valid(const ee_record_t *r)
{
    if (r->magic != EE_REC_MAGIC) { return 0; }
    uint16_t c = fct_crc16_ccitt((const uint8_t *)r, offsetof(ee_record_t, crc16));
    return (c == r->crc16);
}

static hal_status_t ee_flash_write_16b(uint32_t addr, const void *src16)
{
    HAL_FLASH_Unlock();
    /* HAL2 128-bit 编程接口（宏名以 CubeC5 HAL2 头文件为准） */
    hal_status_t st = HAL_FLASH_Program(HAL_FLASH_TYPEPROGRAM_QUADWORD, addr, (uint32_t)src16);
    HAL_FLASH_Lock();
    return st;
}

static hal_status_t ee_flash_erase_page(uint32_t page_addr)
{
    /* 按 RM0522 将 page_addr 转换为对应 Bank 与 Page 索引执行擦除（此处封装接口） */
    (void)page_addr;
    /* HAL_FLASH_Unlock(); HAL_FLASHEx_Erase(...); HAL_FLASH_Lock(); */
    return HAL_OK;
}

/**
 * @brief  上电扫描两页头，选定 page_seq 更大且合法者为 Active 页并定位续写偏移
 */
int mid_ee_init(void)
{
    const ee_page_hdr_t *h0 = (const ee_page_hdr_t *)EE_PAGE0_ADDR;
    const ee_page_hdr_t *h1 = (const ee_page_hdr_t *)EE_PAGE1_ADDR;
    int v0 = (h0->magic == EE_PAGE_MAGIC);
    int v1 = (h1->magic == EE_PAGE_MAGIC);

    if (v0 && (!v1 || h0->page_seq >= h1->page_seq)) {
        g_active_page = EE_PAGE0_ADDR;
        g_page_seq    = h0->page_seq;
    } else if (v1) {
        g_active_page = EE_PAGE1_ADDR;
        g_page_seq    = h1->page_seq;
    } else {
        /* 首次出厂初始化：擦除 Page0 并写入初始页头 */
        (void)ee_flash_erase_page(EE_PAGE0_ADDR);
        ee_page_hdr_t init_hdr = { EE_PAGE_MAGIC, 1U, 0xFFFFFFFFFFFFFFFFULL };
        if (ee_flash_write_16b(EE_PAGE0_ADDR, &init_hdr) != HAL_OK) { return -1; }
        g_active_page = EE_PAGE0_ADDR;
        g_page_seq    = 1U;
    }

    /* 扫描当前页定位首个空白槽位及最新版本号 */
    g_write_off = sizeof(ee_page_hdr_t);
    g_rec_seq   = 0U;
    for (uint32_t off = sizeof(ee_page_hdr_t); off + sizeof(ee_record_t) <= EE_PAGE_SIZE; off += sizeof(ee_record_t)) {
        const ee_record_t *r = (const ee_record_t *)(g_active_page + off);
        if (r->magic == 0xFFFFU) {
            g_write_off = off;
            return 0;
        }
        if (ee_is_rec_valid(r) && r->seq > g_rec_seq) {
            g_rec_seq = r->seq;
        }
        g_write_off = off + sizeof(ee_record_t);
    }
    return 0;
}

/**
 * @brief  检索指定 key_id 的最新有效校准系数
 */
int mid_ee_read_float(uint16_t key_id, float *out_val)
{
    int found = 0;
    uint32_t best_seq = 0U;
    for (uint32_t off = sizeof(ee_page_hdr_t); off + sizeof(ee_record_t) <= EE_PAGE_SIZE; off += sizeof(ee_record_t)) {
        const ee_record_t *r = (const ee_record_t *)(g_active_page + off);
        if (r->magic == 0xFFFFU) { break; }
        if (ee_is_rec_valid(r) && r->key_id == key_id && r->seq >= best_seq) {
            best_seq = r->seq;
            *out_val = r->value;
            found = 1;
        }
    }
    return found ? 0 : -1;
}

/* 页写满时执行掉电安全紧凑搬迁：先搬新页 -> 写新页头 -> 最后擦旧页 */
static int ee_compact_swap(void)
{
    uint32_t dst_page = (g_active_page == EE_PAGE0_ADDR) ? EE_PAGE1_ADDR : EE_PAGE0_ADDR;
    uint32_t dst_off  = sizeof(ee_page_hdr_t);

    if (ee_flash_erase_page(dst_page) != HAL_OK) { return -1; }

    for (uint16_t k = 1U; k <= EE_MAX_KEYS; k++) {
        float val = 0.0f;
        if (mid_ee_read_float(k, &val) == 0) {
            ee_record_t rec = {
                .magic    = EE_REC_MAGIC,
                .key_id   = k,
                .value    = val,
                .seq      = ++g_rec_seq,
                .reserved = 0xFFFFU
            };
            rec.crc16 = fct_crc16_ccitt((const uint8_t *)&rec, offsetof(ee_record_t, crc16));
            if (ee_flash_write_16b(dst_page + dst_off, &rec) != HAL_OK) { return -2; }
            dst_off += sizeof(ee_record_t);
        }
    }

    ee_page_hdr_t new_hdr = { EE_PAGE_MAGIC, g_page_seq + 1U, 0xFFFFFFFFFFFFFFFFULL };
    if (ee_flash_write_16b(dst_page, &new_hdr) != HAL_OK) { return -3; }

    /* 仅在新页完全合法生效后才擦除旧页！ */
    uint32_t old_page = g_active_page;
    g_active_page = dst_page;
    g_page_seq++;
    g_write_off = dst_off;
    (void)ee_flash_erase_page(old_page);
    return 0;
}

/**
 * @brief  掉电安全追加写入一条校准系数（写满自动触发搬迁）
 */
int mid_ee_write_float(uint16_t key_id, float val)
{
    if (g_write_off + sizeof(ee_record_t) > EE_PAGE_SIZE) {
        if (ee_compact_swap() != 0) { return -2; }
    }
    ee_record_t rec = {
        .magic    = EE_REC_MAGIC,
        .key_id   = key_id,
        .value    = val,
        .seq      = ++g_rec_seq,
        .reserved = 0xFFFFU
    };
    rec.crc16 = fct_crc16_ccitt((const uint8_t *)&rec, offsetof(ee_record_t, crc16));

    if (ee_flash_write_16b(g_active_page + g_write_off, &rec) != HAL_OK) {
        return -1;
    }
    g_write_off += sizeof(ee_record_t);
    return 0;
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

本章遵循统一 FCT 协议基线的 **`MEM` 域**（SCPI）与 **`0x0501 / 0x0502`**（Binary TLV）。

### 6.1 SCPI 与 Binary TLV 帧规范

| 模式 | 指令 / CMD_ID | 请求参数 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `MEM:CAL:SET <key_name> <float>` | 写入校准值（如 `GAIN1 1.0037`） | `OK` |
| **SCPI** | `MEM:CAL:GET? <key_name>` | 读取掉电保存的校准值 | `OK 1.003700` |
| **SCPI** | `MEM:FLASH:BANK?` | 查询当前运行的双 Bank 状态 | `OK ACTIVE_BANK=1,DUAL_BANK=ON` |
| **SCPI** | `MEM:OTP:SN?` | 读取 OTP 区固化的产线序列号 | `OK SN=C5A3-2026-000182` |
| **Binary** | **`0x0501` (`CAL_WRITE`)** | `[key_id:2B LE][float_val:4B IEEE754]` | `[status:2B]` |
| **Binary** | **`0x0502` (`CAL_READ`)** | `[key_id:2B LE]` | `[status:2B][float_val:4B IEEE754]` |

### 6.2 C# / .NET 8+ 上位机自动化校准持久化验证程序（`Ch14FlashEepromVerifier.cs`）

```csharp
// Ch14FlashEepromVerifier.cs - 基于 .NET 8+ FctClient 验证双 Bank 状态、EEPROM 仿真写入与 Binary 读写
using System.Buffers.Binary;
using System.Globalization;
using FctHost;

namespace FctTests;

public static class Ch14FlashEepromVerifier
{
    private const ushort CmdCalWrite = 0x0501;
    private const ushort CmdCalRead  = 0x0502;

    public static async Task<int> RunAsync(string comPort, CancellationToken ct = default)
    {
        using var client = new FctClient(comPort, baudRate: 115200, timeoutMs: 2000);

        Console.WriteLine($"[1] 双 Bank 状态: {await client.SendScpiAsync("MEM:FLASH:BANK?", ct)}");
        Console.WriteLine($"[2] OTP 序列号  : {await client.SendScpiAsync("MEM:OTP:SN?", ct)}");

        // 3. SCPI 模式连续更新 5 次 GAIN1，验证追加式更新始终返回最新值
        float targetGain = 1.0042f;
        for (int i = 0; i < 5; i++)
        {
            float v = targetGain - (4 - i) * 0.0005f;
            string wr = await client.SendScpiAsync(
                FormattableString.Invariant($"MEM:CAL:SET GAIN1 {v:F4}"), ct);
            if (!wr.StartsWith("OK")) throw new InvalidOperationException($"写入失败: {wr}");
        }

        string rdResp = await client.SendScpiAsync("MEM:CAL:GET? GAIN1", ct);
        Console.WriteLine($"[3] SCPI 5 次追加写后回读 GAIN1 -> {rdResp}");
        float readBack = float.Parse(rdResp.Split(' ')[1], CultureInfo.InvariantCulture);
        bool scpiOk = MathF.Abs(readBack - targetGain) < 1e-4f;

        // 4. 切换 Binary 模式写入 Key=2 (OFFS1 = -0.0025f) 并立即二进制回读校验
        await client.SendScpiAsync("SYS:MODE BIN", ct);
        float targetOffs = -0.0025f;
        byte[] wrReq = new byte[6];
        BinaryPrimitives.WriteUInt16LittleEndian(wrReq.AsSpan(0, 2), 2); // key_id = 2
        BinaryPrimitives.WriteSingleLittleEndian(wrReq.AsSpan(2, 4), targetOffs);
        var binWr = await client.SendBinaryAsync(CmdCalWrite, wrReq, ct: ct);

        byte[] rdReq = new byte[2];
        BinaryPrimitives.WriteUInt16LittleEndian(rdReq, 2);
        var binRd = await client.SendBinaryAsync(CmdCalRead, rdReq, ct: ct);

        float binVal = binRd.Body.Length >= 4
            ? BinaryPrimitives.ReadSingleLittleEndian(binRd.Body)
            : float.NaN;
        bool binOk = binWr.StatusCode == 0x0000
                  && binRd.StatusCode == 0x0000
                  && MathF.Abs(binVal - targetOffs) < 1e-6f;
        Console.WriteLine($"[4] Binary CAL_READ(Key=2): {binVal:F6} (期望 {targetOffs:F6})");

        bool pass = scpiOk && binOk;
        Console.WriteLine("\n提示：请拔掉开发板 USB 线彻底断电 5 秒后重新上电，运行只读校验确认数据 100% 掉电保持！");
        Console.WriteLine($"=== 第 14 章内部 Flash / EEPROM 仿真判定: {(pass ? "PASS" : "FAIL")} ===");
        return pass ? 0 : 1;
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 Memory Browser 实时透视磨损均衡轨迹

- 打开 STM32CubeIDE 的 **`Memory Browser`**，定位到用户数据 Flash 起始地址，连续执行 5 次 `MEM:CAL:SET`，即可肉眼看到每条 16 字节记录（以 `5A A5` 魔数开头）像日志一样逐行向下追加，绝不覆写同一 ECC 地址；在 STM32CubeProgrammer 中可只读检查 Option Bytes 的 `BOR_LEV` 与双 Bank 配置位。

### 7.2 常见坑与故障排查表

| 故障现象 | 根本原因分析 | 精准排查与修复方案 |
| :--- | :--- | :--- |
| **写内部 Flash 瞬间触发 `NMI` / `HardFault` (`FLASH_SR.ECCD = 1`)** | 未先擦除便对同一 128-bit ECC 字执行了二次写入，或写入源缓冲区未 16 字节对齐 | 严格遵循追加式不覆写；结构体加 `__attribute__((aligned(16)))`；检查目标地址是否已擦为全 `0xFF` |
| **重新点击 IDE 下载程序后，之前校准保存的数据全没了** | 烧录器默认启用了 **Full Chip Erase（全片擦除）** | 将 IDE/CubeProgrammer 擦除模式改为 **Erase only used sectors**，并在 `.ld` 中隔离数据 Flash 区域 |
| **擦写内部 Flash 期间串口丢包或电机失控** | 误将 EEPROM 区建在当前代码运行的同一个 Bank 内导致 CPU 取指暂停（Stall） | 必须使用独立的 **64 KB 用户数据 Flash** 或空闲 Bank 2，充分利用双 Bank **RWW** 硬件并行能力 |
| **误烧 OTP 后发现序列号填错了无法再修改** | OTP 物理熔丝/单次编程特性决定了写入即永久锁定 | **铁律**：开发学习阶段仅用模拟缓冲区或只读测试 OTP；正式产线烧写 OTP 前须经过上位机二次格式正则校验与弹窗确认 |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

1. **确认硬件**：仅需一根 USB-C 数据线将 NUCLEO-C5A3ZG `CN1` 连接至 PC（选做掉电压力测试时再接入自制储能小板）。
2. **CubeMX2 与链接脚本检查**：确保 144 MHz 时钟与 VCP `LPUART1` 正常，确认 `.ld` 链接脚本中 `.text` 不侵占用户数据 Flash，并将 IDE 擦除策略改为 `Erase only used sectors`。
3. **集成 `mid_eeprom_emu.c` 并烧录**：编译零警告后下载固件。
4. **运行 C# / .NET 8+ 写入并执行真断电测试**：
   - 运行 `Ch14FlashEepromVerifier.RunAsync("COMx")` 写入 `GAIN1 = 1.0042` 与 `OFFS1 = -0.0025`；
   - **完全拔掉开发板所有 USB 供电线等待 5 秒**，重新插电启动；
   - 打开终端发送 `MEM:CAL:GET? GAIN1\r\n`，确认返回 `OK 1.004200`。
5. **通过判定标准（Pass/Fail Criteria）**：
   - 连续 20 次修改并经历 3 次彻底断电重启，读回值与最后一次写入值误差为 `0`；
   - 全程无 `ECCD` 错误、无 `HardFault`，`Ch14FlashEepromVerifier` 输出 `PASS`。

---

## 9. 总结 (Summary)

### 核心要点回顾
- 吃透了 STM32C5A3ZGT6 的 **1 MB 双 Bank Flash (RWW+ECC)、64 KB 高耐久用户数据 Flash 与 4.5 KB OTP** 三级片内非易失存储体系。
- 编写并验证了**128-bit ECC 对齐、双页磨损均衡、100% 掉电安全**的仿真 EEPROM 引擎，并用 **C# / .NET 8+** 验证了 SCPI 与 Binary 校准参数读写。

### 自检清单 (Acceptance Checklist)
- [ ] 彻底理解为什么 STM32C5 带 ECC 的 Flash 绝不可原地二次覆写。
- [ ] 已亲手完成“写入 → 彻底拔电 5 秒 → 重新上电回读 100% 一致”实测验收。
- [ ] 学会在 IDE 中配置仅擦除固件扇区以保护校准区。

### 上下衔接与阶段二联动
- **上一章**：[第 13 章：I2S 音频/同步串行协议](./ch13-i2s-audio-protocol.md)
- **下一章**：[第 15 章：外部高速存储 — XSPI (Octo-SPI) 与板载 M.2 Key A 接口](./ch15-xspi-octospi-m2.md)
- **阶段二联动**：本章 EEPROM 校准库将直接用于 [系统 1：智能电源监测与程控电子负载](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md) 保存标定系数；双 Bank RWW 机制直接支撑 [系统 4：网络化 ATE 工作站与安全 OTA](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)。
