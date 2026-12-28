# 第 21 章：硬件安全加密与量产防抄板（TRNG / HASH / SAES / HUK / PKA / OEMiRoT）

> **本章定位**：深入剖析 STM32C5A3ZGT6 的旗舰级片上硬件安全子系统，**首先明确其架构级事实：STM32C5 系列无 TrustZone（无 `TZEN` 选项位）**，随后系统实战 **TRNG（真随机数）、HASH（SHA-256 / HMAC）、AES 与抗 DPA 侧信道攻击 SAES + HUK（硬件唯一密钥）、PKA（抗 DPA 椭圆曲线 ECDSA P-256 验签）**，以及面向工厂量产的 **RDP / 产品生命周期 / OEMiRoT 安全启动与一机一密产线密钥灌装流程**。
>
> **硬件基准**：严格遵循 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)（DS15137 / RM0522 / UM3616）及 [01-开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。下位机采用 **C (STM32CubeC5 HAL2)**，上位机签名工具与防抄板认证程序采用 **C# / .NET 8+ (`System.Security.Cryptography`)**。

---

## 1. 设计概念

### 1.1 关键架构澄清：为什么 STM32C5A3ZGT6 没有 TrustZone 却依然具备工业级顶级安全？
根据官方 **DS15137** 与 **RM0522**（详见 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md) 第 2.1 节）：
- **STM32C5A3ZGT6 未启用 Arm® TrustZone®（无 `TZEN` 选项字节，不区分 Secure / Non-Secure 双工程）**。
- ST 为何这样取舍？大量工业控制、电机驱动与 FCT 仪表项目不需要复杂的双世界上下文切换开销，但极度需要**防止固件被抄板复制、防止 OTA 被刷入恶意代码、防止产线密钥被功耗侧信道（DPA）破解**。
- 因此，STM32C5A3 将硅片面积精准投入到 **六大独立硬件安全引擎 + 不可逆生命周期保护**：

| 硬件安全外设 | 核心标准与规格（DS15137 / RM0522） | 解决的核心安全痛点 |
| :--- | :--- | :--- |
| **TRNG** | 符合 **NIST SP800-90B** 的硬件真随机数发生器 | 生成不可预测的挑战随机数（Nonce）、会话密钥与 ECDSA 签名随机数，彻底杜绝伪随机重放攻击 |
| **HASH** | 硬件 **SHA-1 / SHA-224 / SHA-256 / SHA-512 / HMAC** | 毫秒级计算数百 KB 固件镜像的 SHA-256 摘要，校验固件完整性 |
| **AES + 抗 DPA SAES** | **2 × AES（128/256-bit，ECB/CBC/CTR/GCM/CCM）**，其中 **SAES** 具备硬件掩码与随机延时抗差分功耗分析（DPA）攻击 | 即使黑客用示波器采集芯片供电电流波形，也无法逆推出芯片内部加密密钥 |
| **HUK（硬件唯一密钥）** | 每颗芯片出厂熔丝固化的唯一根密钥，通过**片内硬件隐藏总线直连 SAES，CPU 软件永远读不到明文！** | 实现“**一机一密**”密钥封装（Wrapped Key）：就算 Flash 密文被整片拷贝到另一块板子，因 HUK 不同也彻底无法解密运行！ |
| **PKA（公钥加速器）** | 抗 DPA 硬件 **ECC（如 NIST P-256 ECDSA/ECDH）与 RSA** 加速 | **非对称安全启动与安全 OTA**：芯片里只存**公钥**（不怕泄露），只有掌握工厂离线**私钥**的固件包才能通过验签 |
| **OTP / 生命周期 / OEMiRoT** | **4.5 KB 一次性可编程 OTP** + 多级读保护/产品生命周期（如 Open → Provisioned → Closed/Locked）+ 不可变根信任 **OEMiRoT** | 锁定 SWD 调试接口禁止读出 Flash；将厂商根公钥哈希烧入 OTP 永久防篡改 |

### 1.2 工业量产防抄板“三重铁锁”原理
1. **第一重锁（防直接读片）**：出厂前将产品生命周期/读保护（RDP/Product State）推进至锁定态，禁用 SWD 对内部 1 MB Flash 与 64 KB 数据 Flash 的任意读取。
2. **第二重锁（防拷贝固件到空白芯片：HUK 绑定）**：产线 FCT 工位为每块板子生成唯一设备密钥或授权证书，利用芯片内部 **`SAES + HUK`** 加密包装后存入 64 KB 用户数据 Flash。即使竞争对手拿到明文固件烧到另一颗 STM32C5A3 中，因 HUK 不一致，启动自检立刻报错锁机。
3. **第三重锁（防逆向通信伪造设备：PKA ECDSA 挑战-应答 + 安全 OTA）**：上位机/云端随机发 32 字节 Challenge，MCU 硬件签发回应或校验固件 ECDSA P-256 签名，确保只有原厂正版硬件与正版固件能接入系统。

---

## 2. 使用场景

| 应用场景 | 硬件安全模块组合 | 工程价值 |
| :--- | :--- | :--- |
| **安全 OTA 固件防篡改升级** | `HASH (SHA-256)` + `PKA (ECDSA P-256)` + [Ch14 双 Bank Flash](./ch14-internal-flash-eeprom-otp.md) | [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) 中下载新固件至非活动 Bank 后，必须 PKA 硬件验签通过才允许切换启动 Bank，杜绝变砖与恶意固件注入 |
| **产线一机一密密钥灌装** | `TRNG` + `SAES (HUK Key Wrap)` + `4.5 KB OTP` + `64 KB Data Flash` | 产线烧录站无需保存百万台设备明文密钥库；每颗芯片在本地用自身 HUK 封装密钥，安全等级对标金融终端 |
| **耗材/配件防伪认证（挑战-应答）** | `TRNG` + `HASH (HMAC-SHA256)` / `PKA (ECDSA)` | 医疗耗材、电动工具电池包、工业传感器防山寨克隆 |
| **防抄板敏感算法与校准参数加密** | `SAES (GCM-256 + HUK)` | 核心 PID/FOC 专利参数与标定表以密文落盘，运行期硬件透明解密 |

---

## 3. 原理图

### 3.1 STM32C5A3ZGT6 片上硬件安全子系统数据流（无 TrustZone，纯硬件总线隔离）

```mermaid
flowchart TB
    subgraph MCU["STM32C5A3ZGT6 硬件安全子系统 (无 TrustZone)"]
        HUK["HUK 硬件唯一根密钥 (每片唯一, CPU 不可读)"]
        TRNG["TRNG 真随机数 (NIST SP800-90B)"]
        SAES["抗 DPA SAES-256 (AES-GCM / Key Wrap)"]
        HASH["硬件 HASH (SHA-256 / HMAC)"]
        PKA["抗 DPA PKA 公钥加速器 (ECDSA P-256 验签)"]
        OTP["4.5 KB OTP (厂商公钥哈希 / UID 绑定)"]
        DFLASH["64 KB 数据 Flash (存放 HUK 封装后的密文密钥)"]
        CPU["Cortex-M33 @ 144 MHz (应用主逻辑 + OEMiRoT)"]
    end

    HUK -->|"片内隐藏硬件密钥总线 (软件不可见)"| SAES
    TRNG -->|"真随机 Nonce / 会话盐值"| CPU
    SAES <-->|"硬件封装/解封密文"| DFLASH
    CPU -->|"镜像数据流"| HASH
    HASH -->|"32B SHA-256 摘要"| PKA
    OTP -->|"不可篡改公钥锚点"| PKA
    PKA -->|"PASS / FAIL 验签结果"| CPU
```

### 3.2 产线“固件签名 + PKA 验签 + HUK 密钥封装”端到端时序

```mermaid
sequenceDiagram
    participant PC as 产线 C# 密钥灌装与签名站 (.NET 8+)
    participant MCU as NUCLEO-C5A3ZG (待灌装目标板)
    participant HW as 片内硬件 (TRNG / HASH / PKA / SAES+HUK)

    Note over PC,MCU: 阶段 1: 设备真随机挑战与身份提取
    PC->>MCU: "SEC:RAND? 16" + "SEC:UID?"
    MCU->>HW: 读取 TRNG 16B 真随机数 + 96-bit 芯片 UID
    MCU-->>PC: 返回 UID 与真随机 Nonce

    Note over PC,MCU: 阶段 2: C# 离线私钥签名固件镜像 -> MCU PKA 硬件验签
    PC->>PC: ECDsa (NIST P-256) 对固件 SHA-256 生成 (r, s) 64B 签名
    PC->>MCU: Binary 0x0803 VERIFY_ECDSA [Hash32B + SigR32B + SigS32B]
    MCU->>HW: PKA 硬件执行 ECDSA P-256 Verify (使用内置厂商公钥)
    HW-->>MCU: 返回 VALID (0x0000)
    MCU-->>PC: "OK VERIFY_PASS"

    Note over PC,MCU: 阶段 3: 一机一密 HUK 密钥封装落盘 (仅首次量产)
    PC->>MCU: Binary 0x0802 PROVISION_KEY [下发产线设备密钥密文]
    MCU->>HW: SAES 使用本芯片 HUK 自动加密封装 (Key Wrap)
    HW-->>MCU: 输出绑定本芯片 HUK 的密文 Blob 写入 64KB 数据 Flash
    MCU-->>PC: "OK PROVISIONED"
```

---

## 4. 电路图

### 4.1 产线安全灌装（Provisioning）与生命周期切换物理隔离工装示意

> **防变砖最高警告（研发学习红线）**：
> 在学习阶段请**务必先充分演练 TRNG / HASH / SAES / PKA 功能代码，切勿随意将 Option Bytes 生命周期（Product State / RDP）直接写死为不可逆的最高锁死等级（Locked / RDP Level 2）**！一旦写入最高永久锁定态，SWD 调试口将永久物理熔断，开发板再也无法通过 ST-LINK 烧录学习新例程！演练生命周期保护时，仅建议先在可回退状态（或查阅 RM0522 确认支持密码/全片擦除回退的状态）下按官方文档严格操作。

```text
   PC 产线灌装与签名主机 (C# / .NET 8+ 离线私钥库)
        |
        +---[USB-C CN1]---> STLINK-V3EC (SWD 烧录 + VCP/Binary 密钥交互)
        |
        +---[可选隔离保护]---> 自制产线安全灌装夹具小板
                              +----------------------------------------+
                              | 1. BOOT0 / NRST 程控切换开关 (防误操作) |
                              |    (独立控制进入系统 Bootloader 救砖)    |
                              | 2. VREF/VDD 稳定度监控与去耦电容阵列    |
                              |    (10uF + 100nF 防 Option Bytes 烧写   |
                              |     瞬间电源跌落导致芯片锁死变砖!)       |
                              | 3. 声光指示: 绿灯=验签通过 红灯=鉴权失败 |
                              | 4. Pogo-pin 6P 烧录探针 (供量产 DUT 用) |
                              +----------------------------------------+
```

### 4.2 硬件加密性能与资源开销评估
- **TRNG**：每 4 个时钟周期级别即可产出 32-bit 真随机熵源，满足 NIST SP800-90B 健康自检（Health Test）在线监测。
- **HASH (SHA-256)**：配合 LPDMA 自动喂数，计算 `256 KB` 固件镜像的 SHA-256 仅需约 **`1~3 ms`**（远快于纯软件实现）。
- **PKA (ECDSA P-256 验签)**：硬件执行一次完整的 256 位椭圆曲线签名验证典型仅需 **`数毫秒至十余毫秒`**，且全程抗侧信道功耗分析，非常适合在 Bootloader / OEMiRoT 启动阶段实现无感秒级验签。
- **SAES + HUK**：硬件内置加密掩码（Masking），256-bit 密钥由硬件隐藏总线直接加载，杜绝内存 Dump 窃密。

### 4.3 引脚与调试接口规划表

| 功能模块 | 信号名称 | MCU 引脚 / 硬件位置 | 核实状态与安全注意 |
| :--- | :--- | :---: | :--- |
| **安全状态指示** | `LD1` / `LD2` / `LD3` | **`PA5`** (高) / **`PG1`** (低) / **`PG2`** (低) | **已核实**：`LD1`=PKA 验签通过，`LD2`=非法签名/篡改告警，`LD3`=加密运算忙 |
| **Bootloader 救砖脚** | `BOOT0` / `NRST` | 板载 `Boot` 键 / `Reset` 键 | **已核实**：研发阶段修改安全选项前确认 `BOOT0` 进 DFU/UART Bootloader 可用 |
| **SWD / MIPI20 调试** | `SWDIO` / `SWCLK` | **`PA13`** / **`PA14`** | **已核实**：产线进入 Closed/Locked 生命周期前必须先通过 SWD 完成所有测试 |

### 4.4 外购成品模块 vs 自制电路/夹具 BOM 清单

| 序号 | 来源标签 | 名称与推荐型号 | 关键规格 / 采购关键词 | 数量 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | **`[外购成品模块]`** | **独立离线脱机烧录器 / STLINK-V3SET（产线量产选配）** | 支持 STM32C5 SWD + Option Bytes 批量加密烧录与产线自动化触发；关键词：`STLINK-V3SET` | 1 台 | ¥260（选配；学习用板载 STLINK-V3EC 即可） |
| 2 | **`[外购成品模块]`** | **防静电 ESD 垫与接地手环** | 产线灌装与插拔被测板防静电击穿 MCU OTP 熔丝；关键词：`防静电桌垫 手环` | 1 套 | ¥35 |
| 3 | **`[自制电路/夹具]`** | **量产安全烧录探针转接板（6P Pogo-pin + 稳压去耦防变砖保护）** | 见下方 **4.5 节自制工艺详述**（用于批量压测目标板执行 SWD + BOOT0 自动化灌装，附带大容量去耦防写 Option Bytes 掉电变砖） | 1 块 | ~¥22（散件） |

### 4.5 `[自制电路/夹具]` 制作工艺与上电前自检说明
- **设计目的**：在量产写入 OTP（4.5 KB 一次性熔丝）与 Option Bytes（生命周期状态）的瞬间，一旦 `VDD` 因接触不良发生抖动跌落，极易造成熔丝半熔断导致整颗芯片永久报废！
- **制作工艺**：
  1. 在 `4×6 cm` 双面洞洞板（或 2 层 PCB）上焊接 10P/20P `1.27 mm` 调试座对接 ST-LINK，前端引出 6 根 `P75-E2` 弹簧探针（`VDD_SENSE / SWDIO / SWCLK / NRST / BOOT0 / GND`）。
  2. 在 `VDD` 与 `GND` 之间紧靠探针根部并联 **`100 µF 低 ESR 固态电容 + 10 µF MLCC + 100 nF MLCC`** 组成掉电缓冲储能池，并在 `SWDIO`/`SWCLK`/`NRST` 上串联 `22 Ω` 电阻 + `PESD3V3` 低电容 TVS 防产线热插拔静电。
  3. 增设一颗带防护盖的拨动开关控制 `BOOT0` 上拉（`10 kΩ` 至 `3.3 V`），避免日常测试误触进入 Bootloader。
- **接入前自检**：用万用表核对 6 根探针引脚顺序与 ST-LINK 定义 100% 对应，相邻探针间无桥接短路，且在 `VDD` 端接入 3.3 V 后纹波 `< 20 mVpp`。

---

## 5. 单片机 FW 开发（C / STM32CubeC5 HAL2）

### 5.1 CubeMX2 关键配置要点
1. **开启安全外设**：在 `Security` 分类下使能 **`RNG` (TRNG)**、**`HASH`**、**`SAES`** 与 **`PKA`**（注意确认系统未启用不存在的 TrustZone 选项）。
2. **RNG 时钟源**：配置 `RNG` 内核时钟为 `48 MHz`（来自 HSE/PLL），确保满足 TRNG 熵源采集频率要求 `[具体时钟范围以 RM0522 RNG 章节核对]`。

### 5.2 核心 C 固件代码（TRNG + HASH SHA-256 + SAES HUK 密钥封装 + PKA ECDSA P-256 验签）

> 注：以下代码严格体现 STM32CubeC5 **HAL2** 硬件安全外设调用范式，结构体字段命名请以 CubeMX2 实际生成的 `stm32c5xx_hal_rng.h` / `hal_hash.h` / `hal_pka.h` / `hal_cryp.h` 为准。

```c
/* app_crypto_sec.c - STM32C5A3ZGT6 (无 TrustZone) 硬件安全套件驱动 */
#include "stm32c5xx_hal.h"
#include <string.h>
#include <stdbool.h>

extern hal_rng_handle_t  hrng;
extern hal_hash_handle_t hhash;
extern hal_pka_handle_t  hpka;
extern hal_cryp_handle_t hsaes; /* 抗 DPA SAES 实例 */

/* NIST P-256 (secp256r1) 标准椭圆曲线常数（大端序，32 字节） */
static const uint8_t P256_PRIME[32] = {
    0xFF,0xFF,0xFF,0xFF,0x00,0x00,0x00,0x01,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,
    0x00,0x00,0x00,0x00,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF
};
static const uint8_t P256_ORDER[32] = {
    0xFF,0xFF,0xFF,0xFF,0x00,0x00,0x00,0x00,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,0xFF,
    0xBC,0xE6,0xFA,0xAD,0xA7,0x17,0x9E,0x84,0xF3,0xB9,0xCA,0xC2,0xFC,0x63,0x25,0x51
};
static const uint8_t P256_A_ABS[32] = { /* |a| = 3, a_sign = 1 (负号) */
    0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,
    0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x00,0x03
};
static const uint8_t P256_GX[32] = {
    0x6B,0x17,0xD1,0xF2,0xE1,0x2C,0x42,0x47,0xF8,0xBC,0xE6,0xE5,0x63,0xA4,0x40,0xF2,
    0x77,0x03,0x7D,0x81,0x2D,0xEB,0x33,0xA0,0xF4,0xA1,0x39,0x45,0xD8,0x98,0xC2,0x96
};
static const uint8_t P256_GY[32] = {
    0x4F,0xE3,0x42,0xE2,0xFE,0x1A,0x7F,0x9B,0x8E,0xE7,0xEB,0x4A,0x7C,0x0F,0x9E,0x16,
    0x2B,0xCE,0x33,0x57,0x6B,0x31,0x5E,0xCE,0xCB,0xB6,0x40,0x68,0x37,0xBF,0x51,0xF5
};

/* 厂商根公钥（量产时其 SHA-256 应烧录进 4.5KB OTP 锁死防替换；此处由 C# 签名工具导出） */
static uint8_t g_vendor_pubkey_x[32];
static uint8_t g_vendor_pubkey_y[32];

/* 1. 硬件真随机数获取 (NIST SP800-90B TRNG) */
hal_status_t App_Sec_GetRandomBytes(uint8_t *out, size_t len)
{
    size_t idx = 0U;
    while (idx < len) {
        uint32_t rnd = 0U;
        if (HAL_RNG_GenerateRandomNumber(&hrng, &rnd) != HAL_OK) {
            return HAL_ERROR;
        }
        for (uint8_t b = 0U; b < 4U && idx < len; b++) {
            out[idx++] = (uint8_t)((rnd >> (b * 8U)) & 0xFFU);
        }
    }
    return HAL_OK;
}

/* 2. 硬件 SHA-256 摘要计算 (用于固件镜像与消息防篡改) */
hal_status_t App_Sec_Sha256(const uint8_t *msg, uint32_t msg_len, uint8_t digest32[32])
{
    return HAL_HASH_SHA256_Start(&hhash, msg, msg_len, digest32, 1000U);
}

/* 3. 抗 DPA SAES + HUK（硬件唯一密钥）加密封装用户密钥（明文根密钥永不经过 CPU） */
hal_status_t App_Sec_WrapKeyWithHuk(const uint8_t plain_key32[32], uint8_t wrapped_blob32[32])
{
    /* 配置 SAES 密钥源为片内隐藏硬件唯一密钥 HUK (KeySelect = DHUK / BHK)
     * 模式：AES-256-CBC 或 AES-GCM，抗 DPA 掩码默认硬件使能 */
    hal_cryp_config_t cfg = {0};
    cfg.algorithm   = HAL_CRYP_AES_CBC;
    cfg.key_size    = HAL_CRYP_KEYSIZE_256B;
    cfg.key_select  = HAL_CRYP_KEYSEL_DHUK; /* 硬件直连 HUK，无需传入软件密钥指针！ */
    cfg.data_width  = HAL_CRYP_DATAWIDTHUNIT_BYTE;
    if (HAL_CRYP_SetConfig(&hsaes, &cfg) != HAL_OK) {
        return HAL_ERROR;
    }

    /* 封装后的密文可安全存入 64 KB 用户数据 Flash，拷贝到另一颗芯片绝对无法解封 */
    return HAL_CRYP_Encrypt(&hsaes, (uint32_t *)plain_key32, 32U,
                            (uint32_t *)wrapped_blob32, 1000U);
}

/* 4. 抗 DPA PKA 硬件执行 ECDSA P-256 固件签名验证 */
bool App_Sec_VerifyEcdsaP256(const uint8_t hash32[32],
                             const uint8_t sig_r32[32],
                             const uint8_t sig_s32[32])
{
    hal_pka_ecdsa_verif_in_t in = {0};
    in.prime_order_size = 32U;
    in.modulus_size     = 32U;
    in.coef_sign        = 1U; /* a = -3 */
    in.coef             = P256_A_ABS;
    in.modulus          = P256_PRIME;
    in.base_pt_x        = P256_GX;
    in.base_pt_y        = P256_GY;
    in.prime_order      = P256_ORDER;
    in.pub_key_x        = g_vendor_pubkey_x;
    in.pub_key_y        = g_vendor_pubkey_y;
    in.r_sign           = sig_r32;
    in.s_sign           = sig_s32;
    in.hash             = hash32;

    if (HAL_PKA_ECDSAVerif(&hpka, &in, 2000U) != HAL_OK) {
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, GPIO_PIN_RESET); /* 亮红灯 LD2 */
        return false;
    }

    bool valid = (HAL_PKA_ECDSAVerif_IsValidSignature(&hpka) == 1U);
    if (valid) {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_SET);   /* 亮绿灯 LD1 */
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, GPIO_PIN_SET);   /* 灭红灯 LD2 */
    } else {
        HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
        HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1, GPIO_PIN_RESET);
    }
    return valid;
}
```

---

## 6. 通讯协议设计（安全产线指令集 + C# / .NET 8+ 固件签名与防抄板验签工具）

### 6.1 本章指令集扩展（对齐 01 号统一协议基线）

| 模式 | 指令 / `CMD_ID` | 参数说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `SEC:UID?` | 读取 STM32C5A3 96-bit 出厂唯一 ID（UID） | `OK UID=003A001F3234510938363532` |
| **SCPI** | `SEC:RAND? <LEN>` | 从硬件 TRNG 提取 `<LEN>` 字节真随机数（Hex 编码） | `OK 9A3F8C12...` |
| **Binary TLV** | `0x0802` (`PROVISION_KEY`) | Payload: `[PubKeyX:32B][PubKeyY:32B][DeviceKey:32B]`（MCU 用 HUK 封装后落盘） | `[Status:2B][WrappedBlobSha256Prefix:8B]` |
| **Binary TLV** | `0x0803` (`VERIFY_ECDSA`) | Payload: `[Hash:32B][SigR:32B][SigS:32B]`（大端原始 IEEE P1363 签名） | `[Status:2B]`（`0x0000`=PASS / `0x0301`=`ERR_SEC_AUTH`） |

### 6.2 C# / .NET 8+ 产线固件签名工具 & PKA 硬件验签 / 防篡改回归测试

利用 `.NET 8+` 内置的 `System.Security.Cryptography.ECDsa`（`NIST P-256`）与 `SHA256` 生成工业级签名并驱动 NUCLEO-C5A3ZG 执行硬件 PKA 真假签名双向验证：

```csharp
// SecurityProvisioner.cs - 第21章产线密钥灌装、ECDSA P-256 签名与硬件 PKA 验签测试 (.NET 8+)
using System.Security.Cryptography;
using System.Text;
using FctHost;

namespace Ch21CryptoVerifier;

public static class Program
{
    private const ushort CmdProvisionKey = 0x0802;
    private const ushort CmdVerifyEcdsa  = 0x0803;

    public static void Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, baudRate: 115200, timeoutMs: 3000);

        Console.WriteLine("=== [Ch21] NUCLEO-C5A3ZG 硬件安全 (TRNG / SAES+HUK / PKA) 产线验证 ===");

        // 1. 读取 96-bit 芯片唯一 ID 与硬件 TRNG 真随机数（检测连续两次绝不重复）
        Console.WriteLine($"芯片 UID  : {client.SendScpi("SEC:UID?")}");
        string r1 = client.SendScpi("SEC:RAND? 16");
        string r2 = client.SendScpi("SEC:RAND? 16");
        Console.WriteLine($"TRNG #1   : {r1}");
        Console.WriteLine($"TRNG #2   : {r2}");
        if (r1 == r2) throw new InvalidOperationException("TRNG 异常：连续两次随机数相同!");

        // 2. 在 C# 产线端生成厂商 NIST P-256 密钥对（真实量产应从 HSM/加密狗加载离线私钥）
        using ECDsa vendorKey = ECDsa.Create(ECCurve.NamedCurves.nistP256);
        ECParameters pubParams = vendorKey.ExportParameters(includePrivateParameters: false);
        byte[] pubX = pubParams.Q.X!; // 32 Bytes Big-Endian
        byte[] pubY = pubParams.Q.Y!; // 32 Bytes Big-Endian

        // 生成 32 字节设备会话密钥，交给 MCU 用片内 HUK 进行 SAES 硬件封装
        byte[] deviceKey = RandomNumberGenerator.GetBytes(32);

        Console.WriteLine($"切换二进制协议: {client.SendScpi("SYS:MODE BIN")}");

        // 3. 下发厂商公钥 + 设备密钥触发 SAES+HUK 封装 (CMD 0x0802)
        byte[] provPayload = new byte[96];
        pubX.CopyTo(provPayload, 0);
        pubY.CopyTo(provPayload, 32);
        deviceKey.CopyTo(provPayload, 64);

        FctBinaryResponse provResp = client.SendBinary(CmdProvisionKey, provPayload);
        Console.WriteLine($"[HUK 密钥封装] Status=0x{provResp.StatusCode:X4} 指纹={Convert.ToHexString(provResp.Body)}");
        if (provResp.StatusCode != 0x0000) Environment.Exit(1);

        // 4. 模拟对一份固件镜像计算 SHA-256 并使用 C# 生成 64B IEEE P1363 原始签名 (r || s)
        byte[] fakeFirmware = Encoding.UTF8.GetBytes("STM32C5A3ZG_FCT_FW_v2.0.0_SIGNED_PAYLOAD");
        byte[] fwHash = SHA256.HashData(fakeFirmware);
        byte[] sigRs = vendorKey.SignHash(fwHash, DSASignatureFormat.IeeeP1363FixedFieldConcatenation);
        if (sigRs.Length != 64) throw new InvalidOperationException("P-256 原始签名长度必须为 64 字节");

        // 4.1 正向测试：发送正版哈希 + 签名 -> MCU PKA 必须返回 0x0000 (PASS)
        byte[] verifyOkPayload = [.. fwHash, .. sigRs];
        FctBinaryResponse okResp = client.SendBinary(CmdVerifyEcdsa, verifyOkPayload);
        Console.WriteLine($"[PKA 正版固件验签] Status=0x{okResp.StatusCode:X4} (期望 0x0000)");

        // 4.2 反向防篡改测试：故意翻转哈希中的 1 个比特 -> MCU PKA 必须精准拒签 (0x0301)
        byte[] tamperedPayload = (byte[])verifyOkPayload.Clone();
        tamperedPayload[0] ^= 0x01;
        FctBinaryResponse badResp = client.SendBinary(CmdVerifyEcdsa, tamperedPayload);
        Console.WriteLine($"[PKA 篡改固件拒签] Status=0x{badResp.StatusCode:X4} (期望 0x0301 ERR_SEC_AUTH)");

        bool verdict = (okResp.StatusCode == 0x0000) && (badResp.StatusCode == 0x0301);
        Console.WriteLine(verdict ? ">>> CH21 HARDWARE CRYPTO & ANTI-CLONING: PASS <<<" : ">>> FAIL <<<");
    }
}
```

---

## 7. 调试（安全验证要点与排错表）

### 7.1 核心验证与抓包要点
1. **IEEE P1363 vs ASN.1 DER 签名格式核对**：STM32 硬件 **PKA** 接收的是固定长度、大端序的原始 `(r, s)` 字节数组（P-256 为 `32B + 32B = 64B`），而 OpenSSL 或旧式库默认常输出 `ASN.1 DER`（长度 70~72 字节，以 `0x30 0x45...` 开头）。C# `.NET 8+` 中明确指定 `DSASignatureFormat.IeeeP1363FixedFieldConcatenation` 即可零转换直接喂给 STM32 PKA！
2. **HUK 唯一性交叉验证**：如果有两块 NUCLEO-C5A3ZG 开发板，向两块板子下发**完全相同的 32 字节明文 `deviceKey`**，分别记录 `0x0802` 返回的封装密文指纹——两块板子的密文必定**截然不同**，直观证明片内 HUK 每片唯一！

### 7.2 典型故障排错表

| 故障现象 | 根因排查方向 | 精准解决措施 |
| :--- | :--- | :--- |
| **PKA 验签永远返回失败（`0x0301`），但 C# 本地验签能过** | ① 签名格式用了 ASN.1 DER 而非 IEEE P1363 原始 64B；② 字节序反了（误将大端转为小端）；③ 曲线参数 `coef_sign` 未设为 `1`（$a = -3$ 为负） | ① C# 端指定 `IeeeP1363FixedFieldConcatenation`；② 公钥 `X/Y`、哈希与 `r/s` 全程保持 Big-Endian；③ 核对 `P256` 参数表 |
| **调用 `HAL_RNG_GenerateRandomNumber` 返回超时或 `SEED_ERROR`** | ① RNG 内核时钟未开启或时钟频率超出规格；② 发生硬件健康检测时钟错误（CECS/SECS）未复位恢复 | 在 CubeMX2 确认 `RNG` 时钟源为精准 48 MHz，遇 `SECS` 错误按 RM0522 序列清除标志并重试 |
| **试图查找 TrustZone (`TZEN`) 勾选框但 CubeMX2 里找不到** | **架构特性**：STM32C5A3ZGT6 **无 TrustZone**，切勿按 STM32U5/L5 教程强行找 `TZEN` 选项 | 遵循本章架构，直接使用片上 `SAES + HUK + PKA + OEMiRoT/生命周期` 构建防抄板体系 |
| **写完 Option Bytes 读保护后 ST-LINK 再也连不上开发板** | 误操作进入了不可逆最高锁死状态，或烧写 Option Bytes 瞬间电源跌落 | 研发学习阶段严禁勾选永久锁死；若处于可回退等级，通过 **STM32CubeProgrammer** + 按住板载 `Boot` 键进入 Bootloader 按官方 RM0522 流程执行全片擦除回退 |

---

## 8. 步骤手册

1. **安全红线确认**：确认 STM32CubeProgrammer 中当前芯片处于默认开发态（`Open`），**本实验全程不修改不可逆锁死 Option Bytes**。
2. **CubeMX2 外设使能**：在 `NUCLEO-C5A3ZG` 工程中启用 `RNG`、`HASH`、`SAES` 与 `PKA`，配置 `RNG` 48 MHz 时钟并生成 HAL2 代码。
3. **集成驱动与烧录**：加入 5.2 节 `app_crypto_sec.c` 并接入统一协议分发器（支持 `SEC:UID?`、`SEC:RAND?`、`0x0802`、`0x0803`），编译烧录。
4. **运行 C# 产线签名与防篡改测试**：在 `FctHostRunner` 目录运行 `SecurityProvisioner.cs`，亲眼见证：
   - 硬件 TRNG 产出不可重复的真随机数；
   - `SAES + HUK` 完成免明文密钥封装；
   - 正版固件 PKA 硬件验签通过并点亮绿灯 **`LD1`**；
   - 故意篡改 1 比特后 PKA 立即拒签并返回 `0x0301`、点亮红灯 **`LD2`**。
5. **延伸演练（进阶选做）**：下载 ST 官方 `STM32CubeC5` 固件包中的 `OEMiRoT` 例程，在完整阅读官方安全引导文档（AN/RM0522）后再按标准产线流程演练双区安全启动。

---

## 9. 总结

- **核心收获**：厘清了 STM32C5A3ZGT6 **无 TrustZone** 的核心架构定位，完整掌握了 **TRNG、HASH (SHA-256)、抗 DPA SAES + HUK 一机一密硬件封装、抗 DPA PKA (ECDSA P-256) 验签** 以及 C#/.NET 8+ 产线离线签名与防抄板认证全链路。
- **阶段一收官与阶段二启航**：
  - 上一章：[Ch20: 低功耗模式与静态电流 FCT 测试](./ch20-low-power-modes-idd.md)
  - 恭喜你完成 **阶段一全部 21 章单模块/单协议精讲**！现在你已手握 NUCLEO-C5A3ZG 全部外设的底层驾驭能力，请立即进入 **阶段二：4 套工业级多模块综合实战系统**：
    1. [Sys01: 智能多路电源监控与程控电子负载 FCT 仪](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)
    2. [Sys02: 多总线 PCB FCT 自动化测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)
    3. [Sys03: 闭环电机与执行器控制系统（FOC/PID）](../stage2-multi-module-systems/sys03-closed-loop-motor-actuator-system.md)
    4. [Sys04: 联网产线 ATE 自动化工位与安全 OTA 系统](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md)（直接综合整合本章硬件安全 + Ch14 双 Bank Flash + Ch18 以太网 MES + Ch19 RTC/看门狗 + Ch20 低功耗！）
