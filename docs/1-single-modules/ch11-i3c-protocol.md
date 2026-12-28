# 第 11 章：I3C 总线协议 — MIPI I3C 动态地址分配 (ENTDAA) 与带内中断 (IBI)

> **所属阶段**：阶段一 · 单模块/单协议精讲（21 章之第 11 章）
> **对应芯片与板卡**：STM32C5A3ZGT6（LQFP144，DS15137 / RM0522）· NUCLEO-C5A3ZG（MB2310 / UM3616）
> **前置基准**：请先阅读 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md) 及上一章 [第 10 章：I2C FM+/SMBus/PMBus](./ch10-i2c-smbus-pmbus.md)。

---

## 1. 设计概念 (Design Concepts)

随着便携设备、传感器融合模组及服务器主板上挂接的芯片越来越多，传统 I2C 总线逐渐暴露出三大瓶颈：**速度上限低**（纯开漏拉升慢，即使 FM+ 仅 1 MHz）、**7-bit 静态地址极易冲突**（多颗同型号传感器需外加多路开关）、**必须为每颗传感器额外拉一根外部 `INT` 中断线**。

为此，MIPI 联盟推出了新一代 **I3C（Improved Inter Integrated Circuit）** 协议，而 **STM32C5A3ZGT6 内置了 1 路独立硬件 I3C 控制器（`I3C1`）**，让你在两根走线（`SCL`、`SDA`）上即可获得逼近 SPI 的高速性能与远超 I2C 的智能总线管理能力。

### 1.1 I3C 与传统 I2C 核心机制对比

| 特性维度 | 传统 I2C / FM+（第 10 章） | **MIPI I3C（本章 `I3C1`）** | 工程价值 |
| :--- | :--- | :--- | :--- |
| **驱动模式** | 全程纯开漏（Open-Drain），依赖外部强上拉 | **开漏 / 推挽动态切换**：广播与仲裁期开漏，寻址后立刻切换推挽（Push-Pull） | 无需大功耗外部强上拉，边沿陡峭，速率飙升 |
| **最高通信速率** | 100 kHz / 400 kHz / 1 MHz (FM+) | **SDR 单倍速率最高 12.5 MHz**（有效数据吞吐 > 10 Mbps） | 12.5 倍于 I2C FM+，高采样率 IMU 数据瞬间读完 |
| **设备寻址机制** | 静态 7-bit 硬件引脚编码，同型号易冲突 | **ENTDAA 动态地址分配**：依据每颗芯片独一无二的 **48-bit PID** 线与仲裁并由主机分配 7-bit 动态地址 | 同总线上可并联 8 颗完全相同的传感器而零地址冲突 |
| **中断上报方式** | 需额外拉出物理 `INT` / `DRDY` 引脚 | **IBI（In-Band Interrupt 带内中断）**：总线空闲时从机主动拉低 `SDA` 申请主机服务并附带数据字节（MDB） | 大幅削减 PCB 走线与 FCT 测试治具探针数 |
| **热插拔与错误检测** | 无原生热插拔；普通 I2C 无奇偶校验 | 支持 **Hot-Join（热加入）**、每字节自带 **T-Bit 奇偶校验**、**CCC（Common Command Codes）** 公共命令码 | 工业与服务器热插拔背板原生友好 |
| **向下兼容性** | — | **兼容传统 I2C 器件**（前提：传统 I2C 从机内置 50 ns 毛刺滤波器） | 过渡期允许同一总线混挂旧 I2C 与新 I3C 芯片 |

### 1.2 STM32C5A3ZGT6 `I3C1` 内部架构与 LPDMA 协作

- **双 FIFO + 控制器状态机**：STM32C5A3 `I3C1` 内置独立的**控制 FIFO（Control FIFO）**、**状态 FIFO（Status FIFO）** 以及 **Tx/Rx 数据 FIFO**，硬件自动完成广播头 `0x7E + W` 发送、开漏/推挽切换、T-bit 校验与 IBI 响应仲裁。
- **LPDMA 联动**：STM32C5A3 无独立 GPDMA，统一通过 **`LPDMA2`** 为 `I3C1` 提供控制字与数据流的链表式零拷贝搬运（大批量读取 IMU FIFO 波形数据时 CPU 几乎零干预）。
- **核心 CCC 命令流程**：
  1. `RSTDAA (0x06)`：复位所有已分配的动态地址，令总线上所有 I3C 从机回到未分配态；
  2. `ENTDAA (0x07)`：启动动态地址分配流程，各从机逐比特竞争输出 64-bit 仲裁载荷（`48-bit PID + 8-bit BCR + 8-bit DCR`），胜出者获得主机赋予的新动态地址并退出后续仲裁，直至所有 I3C 从机枚举完毕；
  3. `ENEC (0x00)` / `DISEC (0x01)`：全局或定向使能/禁用从机 IBI 带内中断与 Hot-Join 事件。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发

- **高集成穿戴与无人机飞控**：单颗主控仅用 2 根线以 12.5 MHz SDR 速率同时挂接 ST 新一代 I3C 六轴 IMU（`LSM6DSV16X`）、气压计（`LPS22DF`）与磁力计，利用 **IBI 带内中断**实现数据就绪唤醒与自由落体告警，省掉 3~5 根外部中断走线，缩小主控封装与 PCB 面积。
- **服务器 DDR5 内存条与电源管理背板**：JEDEC DDR5 规范已全面用 I3C 取代传统 SMBus 管理 SPD Hub、温度传感器与 PMIC，支持更高带宽遥测与热插拔（Hot-Join）维护。

### 2.2 PCB 功能测试（FCT / ATE）核心业务

1. **新一代 I3C 传感器小板全自动枚举与唯一溯源**：
   - 被测传感器模组压入针床后，FCT 治具先发 `RSTDAA` 清零状态，再发 `ENTDAA` 捕获每颗 I3C 芯片的 **48-bit Provisioned ID（含厂商码、型号与实例序号）**、**BCR（总线能力寄存器）** 及 **DCR（器件类型码）**，自动比对 BOM 清单，毫秒级检出漏贴、错料、反贴与 `SCL/SDA` 虚焊。
2. **推挽高速信号完整性压力测试**：
   - 在开漏低速枚举通过后，治具自动切换至 6~12.5 MHz 推挽模式连续读取 `WHO_AM_I` 及内部自检数据 1000 帧，统计 `T-bit` 奇偶校验错误与 NACK 次数，暴露出普通 100 kHz I2C 测试测不出来的虚焊高阻焊点与过长寄生电容缺陷。
3. **IBI 带内中断功能闭环验证**：
   - FCT 治具通过 CCC `ENEC` 打开被测传感器 IBI，并配置其内部 FIFO 水位阈值或软件触发中断，验证从机能否在规定超时（如 `< 10 ms`）内主动拉低 `SDA` 向主机上报带内中断及正确的 `MDB`（Mandatory Data Byte）。

---

## 3. 原理图 (Schematic)

### 3.1 STM32C5A3ZGT6 I3C 控制器与 FCT 探测系统架构图

```mermaid
flowchart LR
    HOST["PC 上位机 (C# / .NET 8+ FctClient)"] <-->|"ST-LINK VCP (SCPI + Binary TLV)"| MCU

    subgraph MCU["STM32C5A3ZGT6 (144 MHz Cortex-M33)"]
        PROTO["统一 FCT 协议解析器 (BUS:I3C / 0x0402)"]
        I3C1["I3C1 硬件控制器 (开漏/推挽自动切换 + IBI 仲裁)"]
        FIFO["Control / Status / TX / RX 硬件 FIFO"]
        LPDMA2["LPDMA2 通信通道 (高速批量读取)"]
        PROTO <--> I3C1
        I3C1 <--> FIFO
        FIFO <--> LPDMA2
    end

    subgraph PROTECT["自制 I3C 低电容保护转接板"]
        ESD["超低结电容 ESD (< 0.5 pF)"]
        DAMP["22 欧姆源端阻尼电阻 + 可切换高阻上拉"]
    end

    subgraph DUT["被测板 (DUT) 混合总线器件"]
        S1["I3C 传感器 #1 (如 LSM6DSV16X, 48-bit PID)"]
        S2["I3C 传感器 #2 (如 LPS22DF, 支持 IBI)"]
        LEGACY["传统 I2C 器件 (选配, 须内置 50ns 滤波器)"]
    end

    I3C1 <-->|"I3C1_SCL / I3C1_SDA"| DAMP
    DAMP <--> ESD
    ESD <-->|"SCL / SDA (<= 10 cm 短线)"| S1
    ESD <--> S2
    ESD <--> LEGACY
```

### 3.2 I3C ENTDAA 动态地址分配与 IBI 状态切换时序拓扑（ASCII）

```text
  [阶段 1: Open-Drain 开漏仲裁 (1~2 MHz)]      [阶段 2: Push-Pull 推挽高速 (6~12.5 MHz)]
  +--------------------------------------+     +-----------------------------------------+
  | START -> 0x7E+W -> CCC RSTDAA (0x06) |     | START -> 0x7E+W -> Private Write/Read   |
  | Sr    -> 0x7E+W -> CCC ENTDAA (0x07) | ==> | 切为推挽驱动, 读写 WHO_AM_I / 传感器数据 |
  | Sr    -> 0x7E+R -> 从机输出 64b 载荷  |     |                                         |
  |          (48b PID + 8b BCR + 8b DCR) |     | [总线空闲期间: IBI 带内中断]             |
  | 主机回写 7-bit Dynamic Addr + Parity |     | 从机拉低 SDA -> 主机发 SCL 读从机地址+MDB |
  | 重复直至无从机应答 (NACK) -> STOP     |     | -> 触发 HAL_I3C_NotifyCallback()        |
  +--------------------------------------+     +-----------------------------------------+
```

---

## 4. 电路图 (Circuit Diagram)

### 4.1 I3C 超低电容保护与可切换阻尼电路（ASCII）

```text
                             +3.3V_I3C
                                 |
                         +-------+-------+
                         |               |
                     [R1: 4.7k]      [R2: 4.7k]    <-- 弱上拉仅用于极端长线或兼容传统 I2C;
                       (JP_PU)         (JP_PU)         纯 I3C 建议断开 JP_PU，直接使用 STM32C5A3
                         |               |             I3C1 内部可控高阻保持器 (High-Keeper)!
MCU I3C1_SCL ---[R3: 22R]+---------------+---o Pogo_I3C_SCL ---> DUT SCL
                                         |
MCU I3C1_SDA ---[R4: 22R]+---------------+---o Pogo_I3C_SDA ---> DUT SDA
                                         |
                           [D1: TPD2E2U06 / USBLC6] <-- 必须选超低结电容 ESD (Cj <= 0.5~0.8 pF)!
                                         |              严禁使用普通 > 10 pF TVS，否则 12.5 MHz 波形塌陷!
                                        GND

  * 布线与探针物理硬约束：
    1. I3C 推挽模式上升/下降沿极快 (tr < 5 ns)，所有连接线严禁超过 10 cm，优先使用等长带地双绞排线；
    2. 严禁像传统 I2C FM+ 那样并接 1 kΩ 外部强上拉！强上拉会显著增加开漏阶段灌电流并破坏 I3C 推挽驱动对称性。
```

### 4.2 关键硬件参数工程计算

1. **最大允许总线总电容 $C_{\text{bus}}$ 核算（12.5 MHz SDR 目标）**：
   - MIPI I3C 规范要求全速 12.5 MHz（周期 $T = 80\text{ ns}$，高/低电平各 $40\text{ ns}$）下，总线上总负载电容 $C_{\text{bus}} \le 50\text{ pF}$。
   - 估算电容构成：$C_{\text{MCU\_pin}}(\approx 5\text{ pF}) + C_{\text{ESD}}(0.5\text{ pF}) + C_{\text{sensor}\times 2}(8\text{ pF}) + C_{\text{cable}}(10\text{ cm} \times 1.2\text{ pF/cm} = 12\text{ pF}) \approx 25.5\text{ pF} < 50\text{ pF}$，留足近 50% 余量。若用 25 cm 普通杜邦线（寄生电容 + 电感超标），则需将 SDR 推挽时钟降至 4~6 MHz。
2. **源端串联阻尼电阻计算**：
   - MCU 推挽高速输出阻抗 $R_{\text{out}} \approx 25\sim 30\ \Omega$，短排线特征阻抗 $Z_0 \approx 50\sim 60\ \Omega$，串联 $R_s = 22\ \Omega$ 可有效吸收反射振铃而不影响开漏低电平（开漏灌电流 3 mA 时 $22\ \Omega$ 仅产生 $66\text{ mV}$ 压降，远低于 $V_{IL}$ 阈值）。

### 4.3 NUCLEO-C5A3ZG 引脚连接参考表

| 信号名 | NUCLEO-C5A3ZG 引脚规划 | 硬件避让与核实说明 |
| :--- | :--- | :--- |
| **`I3C1_SCL`** | 在 CubeMX2 中选择无 RMII/VCP/SWD 冲突的 `I3C1_SCL` 复用脚 | 避让 `PA1/PA2/PA7/PC1/PC4/PC5/PB13/PG11/PG13`（RMII）与 `PA11/PA12`（USB）；**`[具体复用引脚与 Morpho/ARDUINO 排针号请以 DS15137 引脚表及官方 UM3616 原理图核对]`** |
| **`I3C1_SDA`** | 与 `I3C1_SCL` 成对的 `I3C1_SDA` 复用脚 | 同上，**`[请以 DS15137 引脚表与官方 UM3616 原理图核对]`** |
| **电源与地** | `3V3` / `GND`（就近 Morpho 地针） | 每根信号线尽量紧邻一根 `GND` 返回线构成微带回流，抑制 12.5 MHz 串扰 |
| **上位机通信口** | ST-LINK VCP (`LPUART1` via `CN1`) | 本章不启用以太网 RMII，默认 VCP 无 `PA2` 冲突 |

### 4.4 外部硬件物料来源表：`[外购成品模块]` vs `[自制电路/夹具]`

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 参考单价 |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **ST I3C 传感器评估模块（二选一或全选）** | **LSM6DSV16X**（6 轴 IMU，支持 I3C + IBI）或 **LPS22DF**（气压计，支持 I3C）扩展小板；关键词：`LSM6DSV16X 模块` / `STEVAL-MKI240KA` | ¥45 |
| 2 | **`[外购成品模块]`** | **高速 USB 逻辑分析仪** | 推荐 $\ge 50\sim 100\text{ MHz}$ 采样率（入门 24 MHz 逻辑分析仪需将 I3C 推挽降至 4~6 MHz 以便 4× 过采样解码）；关键词：`Logic 16 100M 逻辑分析仪` | ¥40 ~ ¥180 |
| 3 | **`[自制电路/夹具]`** | **I3C 超低电容保护与短线转接小板** | 见下方详尽自制工艺说明（阻尼电阻 + 超低结电容 ESD + 可选跳线弱上拉） | ~¥8（散件） |

#### `[自制电路/夹具]` 详细制作工艺与上电前自检
- **制作方法**：取 `3×4 cm` 双面喷锡洞洞板（或 2 层 FR-4 打样），焊接 4-pin 2.54 mm 弯排母（直插 NUCLEO-C5A3ZG 排针，最大限度缩短走线长度），串接两颗 `0603` 或轴向 `22 Ω (1%)` 金属膜电阻至输出排针，紧贴输出端焊接 `TPD2E2U06`（0.5 pF 结电容 ESD 保护管）到地，并预留 2 组跳线排针 `JP_PU` 串联 `4.7 kΩ` 到 `3.3 V`（纯 I3C 实验时**拔掉跳线帽**，混挂传统 I2C 模块时再插上）。
- **接地与线缆要求**：转接板到传感器小板的连接线务必用 `< 8 cm` 的 4 芯短杜邦线或手工双绞线（`SCL` 与 `GND` 轻绞，`SDA` 与 `3V3` 轻绞）。
- **接入 NUCLEO-C5A3ZG 前自检**：
  1. 断电用万用表蜂鸣档测 `3V3-GND`、`SCL-GND`、`SDA-GND`、`SCL-SDA` 均无短路；
  2. 测量输入端到输出端阻值，`SCL`/`SDA` 通道均精准为 `22 Ω ± 1 Ω`；
  3. 拔掉 `JP_PU` 跳线帽确认 `SCL/SDA` 对 `3V3` 呈高阻态（$> 1\text{ M}\Omega$），自检通过后方可插接开发板。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2（HAL2）关键配置表

| 外设 / 参数 | CubeMX2 配置值 | 工程说明 |
| :--- | :--- | :--- |
| **SYSCLK / I3C 时钟源** | SYSCLK = **144 MHz**；I3C1 内核时钟 = **144 MHz**（或 PLL 72/144 MHz，以 RM0522 推荐范围为准） | 高内核时钟可生成精准的开漏/推挽占空比时序 |
| **I3C1 Mode** | `Controller`（主机模式） | 支持主动发起 `RSTDAA`、`ENTDAA`、私有读写与接收 IBI |
| **I3C1 Timing** | Open-Drain SCL: `1 MHz`（低速稳健仲裁）；Push-Pull SCL: `6 MHz`（面包板/短线起步，2 层 PCB 可提至 `12.5 MHz`） | 先用 6 MHz 跑通验证，再用示波器确认眼图后提频至 12.5 MHz |
| **Bus Characteristics** | 使能内部 SDA/SCL 上拉（或 High-Keeper）；`Stall Time` 按默认配置 | 纯 I3C 场景下省去外部强上拉 |
| **NVIC 中断** | 使能 `I3C1_EV_IRQn`（事件/IBI）与 `I3C1_ER_IRQn`（错误），优先级设为 `5` | 确保 IBI 到达时毫秒内响应并入队 |

### 5.2 分层固件架构

```text
app_fct_i3c.c            <-- 响应统一 FCT 协议 (BUS:I3C:ENTDAA / BUS:I3C:READ? / BUS:I3C:IBI? 与 Binary 0x0402)
  └── drv_i3c_ctrl.c     <-- 封装 HAL2 I3C1 RSTDAA、ENTDAA 动态枚举表、私有高速读写、CCC ENEC 与 IBI 环形事件队列
```

### 5.3 核心 C 语言实现代码（STM32CubeC5 HAL2 风格）

> **HAL2 提示**：STM32CubeC5 采用新一代 **HAL2（HAL-on-LL）** 架构（`stm32c5xx_hal.h`）。以下代码展示完整的 I3C 枚举、私有高速读写与 IBI 中断队列管理逻辑，**精确结构体字段名与枚举宏请以 CubeMX2 实际生成头文件核对**。

```c
/* drv_i3c_ctrl.c - STM32C5A3ZGT6 I3C1 动态地址分配 (ENTDAA)、高速读写与 IBI 驱动 */
#include "stm32c5xx_hal.h"
#include <stddef.h>
#include <stdint.h>
#include <string.h>

extern hal_i3c_handle_t hi3c1;

#define I3C_MAX_TARGETS   8U
#define I3C_IBI_Q_SIZE    16U

typedef struct {
    uint64_t pid;       /* 48-bit Provisioned ID */
    uint8_t  bcr;       /* Bus Characteristics Register (bit1=1 表示支持 IBI) */
    uint8_t  dcr;       /* Device Characteristics Register */
    uint8_t  dyn_addr;  /* 主机分配的 7-bit 动态地址 */
} i3c_target_desc_t;

typedef struct {
    uint32_t tick_ms;
    uint8_t  target_addr;
    uint8_t  mdb;       /* Mandatory Data Byte */
} i3c_ibi_event_t;

static i3c_target_desc_t g_targets[I3C_MAX_TARGETS];
static uint8_t           g_target_cnt = 0U;

static i3c_ibi_event_t   g_ibi_q[I3C_IBI_Q_SIZE];
static volatile uint8_t  g_ibi_head = 0U;
static volatile uint8_t  g_ibi_tail = 0U;

/* 避开 I3C 保留地址的合法 7-bit 动态地址池 */
static const uint8_t k_dyn_addr_pool[I3C_MAX_TARGETS] = {
    0x08U, 0x09U, 0x0AU, 0x0BU, 0x0CU, 0x0DU, 0x0EU, 0x0FU
};

/**
 * @brief  广播 RSTDAA (0x06) 复位全总线动态地址，再执行 ENTDAA (0x07) 逐一分配新地址
 * @return 成功发现的 I3C 从机数 (>=0)，负数表示总线错误
 */
int32_t drv_i3c_reset_and_entdaa(void)
{
    uint64_t payload64 = 0U;
    g_target_cnt = 0U;
    memset(g_targets, 0, sizeof(g_targets));

    /* 1. 先发广播 CCC RSTDAA (0x06) 清除残留动态地址（允许热重复枚举） */
    hal_i3c_ccc_def_t ccc_rst = {0};
    ccc_rst.ccc_id    = 0x06U; /* RSTDAA */
    ccc_rst.direction = HAL_I3C_DIRECTION_WRITE;
    (void)HAL_I3C_Ctrl_TransmitCCC(&hi3c1, &ccc_rst, 1U, 20U);

    /* 2. 执行 ENTDAA 循环：每次 HAL_BUSY 表示仲裁胜出一颗从机 */
    while (g_target_cnt < I3C_MAX_TARGETS) {
        hal_status_t st = HAL_I3C_Ctrl_DynAddrAssign(&hi3c1, &payload64,
                                                     HAL_I3C_ONLY_ENTDAA, 50U);
        if (st == HAL_BUSY) {
            uint8_t da = k_dyn_addr_pool[g_target_cnt];
            g_targets[g_target_cnt].pid      = (payload64 >> 16) & 0xFFFFFFFFFFFFULL;
            g_targets[g_target_cnt].bcr      = (uint8_t)((payload64 >> 8) & 0xFFU);
            g_targets[g_target_cnt].dcr      = (uint8_t)(payload64 & 0xFFU);
            g_targets[g_target_cnt].dyn_addr = da;

            if (HAL_I3C_Ctrl_SetDynAddr(&hi3c1, da) != HAL_OK) {
                return -1;
            }
            g_target_cnt++;
        } else if (st == HAL_OK) {
            break; /* 全部 I3C 器件已分配完毕 */
        } else {
            return -2; /* 超时或硬件错误 */
        }
    }
    return (int32_t)g_target_cnt;
}

/**
 * @brief  推挽 SDR 高速模式读取指定动态地址从机的寄存器（如 WHO_AM_I）
 */
hal_status_t drv_i3c_private_read_reg(uint8_t dyn_addr, uint8_t reg_addr,
                                      uint8_t *rx_buf, uint16_t rx_len)
{
    hal_i3c_xfer_type_t xfer = {0};
    xfer.target_addr = dyn_addr;
    xfer.tx_buf      = &reg_addr;
    xfer.tx_size     = 1U;
    xfer.rx_buf      = rx_buf;
    xfer.rx_size     = rx_len;
    xfer.mode        = HAL_I3C_PRIVATE_WITHOUT_ARB_STOP;
    return HAL_I3C_Ctrl_TransmitReceive(&hi3c1, &xfer, 20U);
}

/**
 * @brief  读取当前枚举表条目
 */
uint8_t drv_i3c_get_targets(i3c_target_desc_t *out_list, uint8_t max_cnt)
{
    uint8_t n = (g_target_cnt < max_cnt) ? g_target_cnt : max_cnt;
    if (n > 0U) {
        memcpy(out_list, g_targets, n * sizeof(i3c_target_desc_t));
    }
    return n;
}

/**
 * @brief  主循环非阻塞取出 1 条 IBI 带内中断事件
 */
int drv_i3c_pop_ibi(i3c_ibi_event_t *out_ev)
{
    if (g_ibi_tail == g_ibi_head) {
        return 0;
    }
    *out_ev = g_ibi_q[g_ibi_tail];
    g_ibi_tail = (uint8_t)((g_ibi_tail + 1U) % I3C_IBI_Q_SIZE);
    return 1;
}

/* HAL2 I3C 异步通知中断回调：捕获 IBI 并写入环形队列 */
void HAL_I3C_NotifyCallback(hal_i3c_handle_t *hi3c, uint32_t event_id)
{
    if ((event_id & HAL_I3C_EVENT_IBI) != 0U) {
        hal_i3c_notify_info_t info = {0};
        if (HAL_I3C_GetNotifyInfo(hi3c, &info) == HAL_OK) {
            uint8_t next = (uint8_t)((g_ibi_head + 1U) % I3C_IBI_Q_SIZE);
            if (next != g_ibi_tail) {
                g_ibi_q[g_ibi_head].tick_ms     = HAL_GetTick();
                g_ibi_q[g_ibi_head].target_addr = info.target_addr;
                g_ibi_q[g_ibi_head].mdb         = info.ibi_payload[0];
                g_ibi_head = next;
            }
        }
    }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

本章遵循统一 FCT 协议基线的 **`BUS` 域**（SCPI）与 **`CMD_ID = 0x0402`**（Binary TLV）。

### 6.1 SCPI 文本指令集与 Binary TLV 帧定义

| 模式 | 指令 / CMD_ID | 请求参数 | 响应格式示例 | 错误码 |
| :--- | :--- | :--- | :--- | :--- |
| **SCPI** | `BUS:I3C:ENTDAA` | 无 | `OK COUNT=1,DA=0x08,PID=0x0208006C100B,BCR=0x07,DCR=0x44` | `ERR 0x0006 ERR_TIMEOUT` |
| **SCPI** | `BUS:I3C:REG? <da_hex> <reg_hex> <len>` | 动态地址、寄存器、字节数 | `OK DATA=70`（如 LSM6DSV16X WHO_AM_I=`0x70`） | `ERR 0x0201 ERR_BUS_NACK` |
| **SCPI** | `BUS:I3C:IBI?` | 查询最近一次捕获的 IBI 事件 | `OK ADDR=0x08,MDB=0x01,TICK=12480` 或 `OK NONE` | — |
| **Binary** | **`0x0402` (`I3C_SCAN`)** | 空负载（触发 ENTDAA） | `[status:2B]` + 每个器件 1 组 10B 固定结构 `[DA:1B][BCR:1B][DCR:1B][Reserved:1B][PID:6B LE]` | `0x0201` / `0x0006` |

### 6.2 C# / .NET 8+ 上位机自动化 FCT 校验程序（`Ch11I3cVerifier.cs`）

```csharp
// Ch11I3cVerifier.cs - 基于 .NET 8+ FctClient 验证 I3C ENTDAA 动态枚举、高速寄存器读取与 IBI
using System.Buffers.Binary;
using FctHost;

namespace FctTests;

public static class Ch11I3cVerifier
{
    private const ushort CmdI3cScan = 0x0402;

    public static async Task<int> RunAsync(string comPort, CancellationToken ct = default)
    {
        using var client = new FctClient(comPort, baudRate: 115200, timeoutMs: 2000);

        Console.WriteLine($"[1] 治具握手: {await client.SendScpiAsync("SYS:IDN?", ct)}");

        // 2. SCPI 模式执行 ENTDAA 动态枚举
        string daaResp = await client.SendScpiAsync("BUS:I3C:ENTDAA", ct);
        Console.WriteLine($"[2] SCPI ENTDAA: {daaResp}");
        if (!daaResp.StartsWith("OK COUNT=") || daaResp.Contains("COUNT=0"))
        {
            Console.WriteLine("[FAIL] 未检测到任何 I3C 器件，请检查 3.3V 供电与短线连接！");
            return 1;
        }

        // 3. 高速推挽模式连续读取 100 次 WHO_AM_I 寄存器 (例如 DA=0x08, Reg=0x0F) 验证零误码
        int errCount = 0;
        string? firstVal = null;
        for (int i = 0; i < 100; i++)
        {
            string regResp = await client.SendScpiAsync("BUS:I3C:REG? 0x08 0x0F 1", ct);
            if (!regResp.StartsWith("OK DATA="))
            {
                errCount++;
                continue;
            }
            firstVal ??= regResp;
            if (regResp != firstVal) errCount++;
        }
        Console.WriteLine($"[3] 推挽 SDR 100 次连读结果: {firstVal ?? "N/A"}, 误码次数={errCount}");

        // 4. 切入 Binary TLV 模式解析结构化 48-bit PID
        string modeResp = await client.SendScpiAsync("SYS:MODE BIN", ct);
        Console.WriteLine($"[4] 切换 Binary 模式: {modeResp}");
        FctBinaryResponse binResp = await client.SendBinaryAsync(CmdI3cScan, ct: ct);

        if (binResp.StatusCode != 0x0000 || binResp.Body.Length < 10)
        {
            Console.WriteLine($"[FAIL] Binary I3C_SCAN 失败: Status=0x{binResp.StatusCode:X4}");
            return 2;
        }

        int devCount = binResp.Body.Length / 10;
        for (int idx = 0; idx < devCount; idx++)
        {
            ReadOnlySpan<byte> item = binResp.Body.AsSpan(idx * 10, 10);
            byte da  = item[0];
            byte bcr = item[1];
            byte dcr = item[2];
            // 解析 6 字节小端 48-bit PID
            ulong pid = (ulong)BinaryPrimitives.ReadUInt32LittleEndian(item.Slice(4, 4))
                      | ((ulong)BinaryPrimitives.ReadUInt16LittleEndian(item.Slice(8, 2)) << 32);
            Console.WriteLine($"    -> 器件#{idx + 1}: DA=0x{da:X2}, BCR=0x{bcr:X2}, DCR=0x{dcr:X2}, PID=0x{pid:X12}");
        }

        bool pass = (errCount == 0 && devCount >= 1);
        Console.WriteLine($"\n=== 第 11 章 I3C 协议 FCT 判定: {(pass ? "PASS" : "FAIL")} ===");
        return pass ? 0 : 3;
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 逻辑分析仪与示波器抓波要点

1. **逻辑分析仪抓 I3C 协议帧**：
   - 将采样率设为推挽 SCL 速率的 **$\ge 4\sim 8$ 倍**（6 MHz 推挽至少设 50 MSPS；若仅手头有 24 MHz 分析仪，请先在 CubeMX2 将推挽频率临时降为 2~3 MHz 以便清晰解码）。
   - 核查特征序列：`START` → `0x7E + W (ACK)` → `0x07 (ENTDAA)` → `Repeated START` → `0x7E + R (ACK)` → 64 位仲裁数据 → 8 位动态地址 + 奇偶校验位（`ACK`）。
2. **示波器观察开漏转推挽边沿**：
   - 触发设为 `SCL` 上升沿，带宽全开、探头用短接地弹簧。应能直观看到开漏阶段上升沿略带圆弧，而进入私有读写推挽阶段后，上升/下降沿陡峭对称（$t_r < 8\text{ ns}$）且无严重回勾。

### 7.2 常见坑与故障排查表

| 故障现象 | 根本原因分析 | 精准排查与修复方案 |
| :--- | :--- | :--- |
| **`ENTDAA` 始终返回 `COUNT=0`（无器件应答）** | ① 传感器模块处于 SPI 模式（`CS` 引脚被接地或悬空，如 ST IMU 需将 `CS` 接 `3.3 V` 才启用 I2C/I3C 模式！）；② 之前已分配过动态地址未发 `RSTDAA` | 检查传感器 `CS` 脚必须上拉至 `3.3 V`；确保每次枚举前先发广播 `RSTDAA (0x06)` |
| **开漏 `ENTDAA` 成功，但一到推挽高速读写就频繁报 `NACK` / 奇偶错误** | ① 外接了 1~2.2 kΩ 强上拉电阻或高结电容 TVS 管拖垮高速边沿；② 杜邦线过长（> 15 cm）振铃严重 | 拔掉外部强上拉跳线 `JP_PU`，改用短排线（< 10 cm）+ `22 Ω` 串联阻尼，或在 CubeMX2 先降至 4~6 MHz 验证 |
| **从机未产生预期 IBI 带内中断** | 未通过 CCC 命令 **`ENEC (0x00)`** 打开从机 IBI 许可，或传感器内部中断使能寄存器未配置 | 枚举完动态地址后先发送 `ENEC`（Payload `0x01` 表示允许 IBI），并在 CubeMX2 开启 `I3C1_EV_IRQn` |
| **混挂传统 I2C 器件后，传统器件死机锁死总线** | 传统老款 I2C 芯片不含 **50 ns 尖峰滤波器**，被 I3C 高速推挽脉冲误识别为非法 START/STOP | 仅允许内置 50 ns 滤波器的 I2C 器件与 I3C 混挂；否则将传统 I2C 器件分流至独立的 `I2C1`/`I2C2` 总线 |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

1. **自制保护小板与上电前自检**：按第 4.4 节完成 I3C 超低电容转接小板焊接并测量 `22 Ω` 通断与无短路，拔掉 `JP_PU` 跳线帽。
2. **硬件接线（断电）**：将 `LSM6DSV16X`（或 `LPS22DF`）模块的 `SCL`/`SDA`/`3V3`/`GND` 经短线接入转接小板并对接 NUCLEO-C5A3ZG 的 `I3C1` 引脚，确认传感器 `CS` 脚接 `3.3 V`。
3. **CubeMX2 配置**：新建 `NUCLEO-C5A3ZG` 工程，48 MHz HSE → 144 MHz SYSCLK，启用 `I3C1 (Controller, OD=1MHz, PP=6MHz)` 与 `LPUART1 (VCP 115200)`，生成 HAL2 代码。
4. **固件集成与烧录**：添加 `drv_i3c_ctrl.c`，注册 `BUS:I3C:*` SCPI 指令与 `0x0402` Binary 处理函数，编译并通过 `CN1` 下载。
5. **运行 C# / .NET 8+ 自动化验证**：
   - 在 `FctHostRunner` 中调用 `await Ch11I3cVerifier.RunAsync("COMx")` 并执行 `dotnet run`。
   - **通过判定标准（Pass/Fail Criteria）**：
     - `ENTDAA` 成功分配动态地址 `0x08` 并打印完整 48-bit 唯一 `PID`、`BCR`、`DCR`；
     - 推挽高速连续读取 100 次 `WHO_AM_I` 误码率为 `0`；
     - Binary `0x0402` 响应 CRC16 校验通过，控制台输出 `PASS`。

---

## 9. 总结 (Summary)

### 核心要点回顾
- 深入掌握了新一代 **MIPI I3C** 协议相对传统 I2C 的三大革命性升级：**开漏/推挽动态切换高速传输**、**48-bit PID `ENTDAA` 动态地址分配**以及**免外部中断线的 `IBI` 带内中断**。
- 明确了 I3C 高速布线的“三忌”（忌强外部上拉、忌高结电容 TVS、忌超长杜邦线），并利用 **C# / .NET 8+** 完成了结构化 48-bit PID 解析与高速连读压测。

### 自检清单 (Acceptance Checklist)
- [ ] 已独立自制并通过上电前自检验证 I3C 低电容保护转接小板。
- [ ] 已成功获取目标传感器的 48-bit PID、动态地址与推挽高速零误码读取结果。
- [ ] 清楚何时该用 `RSTDAA`、何时启用 `ENEC` 接收 IBI。

### 上下衔接与阶段二联动
- **上一章**：[第 10 章：I2C FM+ / SMBus / PMBus 总线协议](./ch10-i2c-smbus-pmbus.md)
- **下一章**：[第 12 章：SPI 高速全双工通信协议与 LPDMA](./ch12-spi-protocol.md)
- **阶段二联动**：本章驱动与 C# 解析逻辑将直接集成于 [系统 2：全自动多总线 PCB 功能测试治具](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md) 的 I3C 产线探测工序。
