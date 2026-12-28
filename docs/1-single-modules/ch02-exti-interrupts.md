# 第 2 章：EXTI 外部中断与 NVIC 优先级 — 硬件边沿捕获、非阻塞消抖与 FCT 急停/压合联锁状态机

> **学习定位**：在第 1 章我们用 10 ms 周期轮询读取了按键，但面对**微秒级硬件故障脉冲（如电源芯片 `FAULT#`、治具急停按钮 `E-STOP`）**或 **Stop 低功耗唤醒**，轮询远远不够。本章单独精讲 **EXTI（扩展中断与事件控制器）** 与 **Cortex-M33 NVIC 优先级仲裁机制**，掌握“微秒级中断打标 + 主循环安全处理”的工业黄金范式，并配套 **C# / .NET 8+** 上位机实时事件监听验证。
>
> **前置阅读**：[第 1 章：GPIO、板载 LED 与按键](./ch01-gpio-led-button.md)。

---

## 1. 设计概念 (Design Concepts)

### 1.1 EXTI 硬件架构与“同号引脚互斥”铁律

**EXTI（Extended Interrupt and Event Controller）** 是独立于 CPU 主循环运行的硬件边沿侦测器。每当外部引脚发生预设的**上升沿（Rising）**、**下降沿（Falling）**或**双边沿（Rising & Falling）**跳变时，EXTI 硬件会在数个系统时钟周期（144 MHz 下仅几十纳秒）内拉起挂起标志位（Pending Flag），直接向 Cortex-M33 的 **NVIC（嵌套向量中断控制器）** 发起中断请求！

> **新手最常踩的 EXTI 架构坑（Pin 线复用互斥）**：
> STM32C5A3ZGT6 的 GPIO 外部中断线按引脚号分为 **`EXTI0` ~ `EXTI15`** 共 16 条线。每一条线前端都有一个多路选择器（MUX），例如 `EXTI13` 同一时刻**只能连接 `PA13`、`PB13`、`PC13`... 中的某一个**！
> 因为 NUCLEO-C5A3ZG 板载按键 `B1` 已经固定占用了 **`PC13` (`EXTI13`)**，所以你在设计 FCT 治具时，**绝不能再把 `PB13`、`PD13` 或 `PE13` 配成外部中断**！请务必为不同的外部中断源分配不同的引脚编号（如 `PC13`、`PB0`、`PD4`）。

### 1.2 中断（Interrupt）vs 事件（Event）与 NVIC 优先级

1. **中断模式（Interrupt Mode）**：触发 NVIC，打断 CPU 当前代码，跳转执行 `EXTIx_IRQHandler()` → HAL2 回调函数。适合软件响应急停、按键唤醒、上报故障。
2. **事件模式（Event Mode）**：不打断 CPU，直接通过芯片内部脉冲总线唤醒处于 WFE 休眠的内核或硬件联动其他外设，零压栈开销。
3. **Cortex-M33 NVIC 抢占优先级（Preemption Priority）规划原则**：
   数字**越小优先级越高**（0 为最高）。在 FCT 治具固件中必须遵守严格的分层铁律：
   - **Priority 0**：`SysTick`（系统心跳）与硬件安全急停（如 `E-STOP` / 第 8 章 `COMP1` 过流中断），确保任何时候都能毫秒前切电源。
   - **Priority 3~4**：高频通信与实时采样（LPDMA、TIM、UART/FDCAN）。
   - **Priority 5~6**：普通按键 `B1` (`EXTI13`) 与治具在位开关 (`EXTI0`)。

### 1.3 ISR 黄金戒律：快进快出、绝不阻塞！

- **绝对禁令**：严禁在 EXTI 中断回调函数中调用 `HAL_Delay()`、`printf()` 或长耗时阻塞串口发送！尤其是如果 EXTI 抢占优先级数值 $\le$ `SysTick`，在 ISR 里调 `HAL_Delay()` 会导致 `SysTick` 永远无法抢占，系统当场永久死锁！
- **工业标准范式**：
  - **高危急停 (`E-STOP` 下降沿)**：在 ISR 内**仅用 1 条寄存器指令原子切断继电器输出**（`LL_GPIO_ResetOutputPin`），置位 `volatile bool g_estop_latched = true;` 并记录时间戳，总耗时 **< 1 µs** 即刻退出 ISR，后续报警灯与向上位机发送 `ERR 0x0101` 交由主循环完成！
  - **普通机械开关 (`B1` / 治具微动开关)**：在 ISR 内仅记录 `s_exti_tick_ms = HAL_GetTick()` 与置标志位，由主循环延时 20 ms 复核稳定电平，兼顾**微秒级响应**与**零机械抖动误触发**。

---

## 2. 使用场景 (Use Cases)

### 2.1 商业电子产品开发场景
1. **芯片级故障引脚实时拦截**：电源管理芯片（PMIC）、电池保护芯片或电机驱动芯片的 `INT#` / `nFAULT` 引脚接至 EXTI 下降沿，一旦芯片报过温/欠压，MCU 微秒级响应保护现场并写故障日志。
2. **电池产品低功耗外部唤醒**：电子门锁触摸唤醒、蓝牙遥控器任意按键通过 EXTI 将处于 Stop 深度休眠（微安级）的 STM32C5A3 瞬间唤醒投入工作（第 20 章联动）。

### 2.2 PCB 功能测试（FCT / ATE）业务场景
1. **产线红色蘑菇头急停开关（E-STOP）硬件联锁**：FCT 测试台前方必装常闭型（NC）急停按钮。平时闭合接地，拍下急停按钮（或线缆断线！）瞬间拉高/产生跳变触发最高优先级 EXTI，微秒内切断所有 DUT 供电与电子负载，防止人身与设备事故。
2. **气动针床压合双开关安全启动**：操作员双手按下启动键且针床下压到位微动开关触发双边沿 EXTI，系统精准捕获压合/抬起事件：一旦测试中途针床意外抬起，EXTI 立即中止测试并瞬间断电防止探针拉弧打火！

---

## 3. 原理图 (Schematic)

### 3.1 EXTI 多源优先级仲裁与安全急停架构图

```mermaid
flowchart LR
    subgraph EXT_SRC["外部中断事件源 (严禁同号引脚冲突)"]
        ESTOP["产线急停按钮 E-STOP (PD4 / EXTI4, 常闭断线保护)"]
        CLAMP["治具压合微动开关 (PB0 / EXTI0, 双边沿)"]
        BTN1["板载蓝色按键 B1 (PC13 / EXTI13, 上升沿)"]
    end

    subgraph COND["自制 RC 抗扰 + 钳位保护"]
        RC["1kΩ + 100nF + BAT54S 钳位"]
    end

    subgraph MCU["STM32C5A3ZGT6 EXTI & NVIC 硬件内核"]
        MUX["EXTI 多路选择器 (EXTI4 / EXTI0 / EXTI13 独立不冲突)"]
        NVIC["Cortex-M33 NVIC (Prio 1: 急停 > Prio 5: 压合/按键)"]
        ISR_FAST["急停 ISR (<1us): 原子切断继电器 + 锁存故障"]
        ISR_FLAG["普通 ISR: 仅记录时间戳与事件标志"]
        MAIN_FSM["主循环安全状态机 + 20ms 消抖复核 + VCP 主动上报"]
    end

    ESTOP --> RC
    CLAMP --> RC
    RC --> MUX
    BTN1 --> MUX
    MUX --> NVIC
    NVIC --> ISR_FAST
    NVIC --> ISR_FLAG
    ISR_FAST --> MAIN_FSM
    ISR_FLAG --> MAIN_FSM
```

### 3.2 常闭型（NC）急停开关“断线即安全”拓扑（ASCII）

```text
                       3.3V_MCU               3.3V_MCU
                          |                      |
                       [R1: 4.7k]             ---|<--- BAT54S 上管
                          |                      |
 E-STOP (常闭 NC 触点) o--+---[R2: 1k]-----------+----------> MCU PD4 (EXTI4 上升沿触发!)
   |                      |                      |      |
  GND                 (平时闭合=0V;          [C1: 10nF] ---|<--- BAT54S 下管
                       拍下或断线=3.3V!)         |      |
                                                GND    GND
```
> **工业安全精髓（Fail-Safe）**：急停开关绝不可用常开（NO）接法！如果用常开开关，一旦电线被压断，操作员拍急停毫无反应；采用**常闭（NC）接法**后，正常时引脚被拉低为 `0 V`，无论是拍下急停还是线缆意外松脱，引脚立刻跳升为 `3.3 V` 触发 `EXTI4` 上升沿急停，实现真正的失效安全（Fail-Safe）！

---

## 4. 电路图 (Circuit Diagram)

### 4.1 完整双通道 EXTI 接线图（急停 `PD4` + 治具压合 `PB0` + 板载 `PC13`）

```text
  [通道1: 常闭急停 E-STOP -> PD4 (EXTI4)]
  3.3V ---[4.7k]---+---[1k]---+---> PD4 (EXTI4 Rising Edge, Prio=1)
                   |          |
             [NC急停开关]   [10nF] + [BAT54S 钳位]
                   |          |
                  GND        GND

  [通道2: 治具压合微动开关 -> PB0 (EXTI0)]
  3.3V ---[10k]----+---[1k]---+---> PB0 (EXTI0 Rising/Falling, Prio=5)
                   |          |
             [NO压合开关]  [100nF] + [BAT54S 钳位]
                   |          |
                  GND        GND
```
- **急停通道 RC 延迟核算**：$\tau_{\text{estop}} = 1\ \text{k}\Omega \times 10\ \text{nF} = 10\ \mu\text{s}$，既滤除工业变频器/继电器纳秒级电磁脉冲，又保证急停响应速度控制在 **< 25 µs** 内！

### 4.2 NUCLEO-C5A3ZG EXTI 引脚分配表（零 EXTI 线冲突）

| EXTI 线 | 绑定引脚 | 触发边沿 | NVIC 抢占优先级 | 用途与核实状态 |
| :--- | :--- | :--- | :---: | :--- |
| **`EXTI4`** | `PD4` | 上升沿（常闭断开） | **`1`（最高业务级）** | 产线急停 `E-STOP` 硬件联锁 `[Morpho 针脚请以官方 UM3616 核对]` |
| **`EXTI0`** | `PB0` | 上升沿 + 下降沿 | `5` | 治具压合与中途意外抬起实时侦测 `[Morpho 针脚请以官方 UM3616 核对]` |
| **`EXTI13`** | `PC13` | 上升沿 | `5` | **已核实 (UM3616)** 板载蓝色按键 `B1`（切勿再启用其他端口的 Pin13 中断！） |
| 输出执行 | `PB1` / `PA5` / `PG1` / `PG2` | 推挽输出 | — | 继电器急停切断与三色状态灯（沿用第 1 章已核实引脚） |

### 4.3 硬件物料来源表（外购成品模块 vs 自制电路/夹具）

| 序号 | 来源标签 | 物料名称与型号 | 关键规格 / 采购关键词 / 工艺要点 | 参考价 (CNY) |
| :---: | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **LA38 红色蘑菇头自锁急停按钮（1NC+1NO）** | 22 mm 安装孔，带独立常闭（NC）触点；关键词：`LA38 急停开关 1常闭` | ¥8 |
| 2 | **`[外购成品模块]`** | **KW12 带滚轮行程微动开关** | 模拟 FCT 针床下压限位开关；关键词：`KW12 微动限位开关` | ¥2 |
| 3 | **`[外购成品模块]`** | **24 MHz 8 通道 USB 逻辑分析仪** | 实测 `E-STOP` 触发到继电器引脚拉低的微秒级响应延迟；关键词：`24MHz 8通道 逻辑分析仪` | ¥40 |
| 4 | **`[自制电路/夹具]`** | **双通道 EXTI 保护与急停联锁小板** | **直接复用第 1 章自制的 4 路 IO 保护小板**，将其中 1 路电容替换为 `10 nF` 专供急停 `PD4` | 复用第 1 章（新增约 ¥2） |

> **`[自制电路/夹具]` 制作与上电前自检说明（急停通道改造）**：
> 1. **制作方法**：在第 1 章自制的洞洞板保护小板中，预留一路专用于 `E-STOP`：串联电阻 `1 kΩ`，并联 `10 nF` 瓷片电容（确保微秒级响应）与 `BAT54S` 钳位，外侧通过带锁扣的 `XH2.54-2P` 插座引出双绞线接 `LA38` 急停按钮的 **常闭（NC，通常标号 1-2）** 端子。
> 2. **防松脱工艺**：双绞线可有效抑制外部电磁干扰；`XH2.54` 插座一旦拔掉相当于开路，立即触发断线保护。
> 3. **接入开发板前自检**：不接 NUCLEO，给保护小板供 `3.3 V`，急停按钮旋起复位状态测 `PD4` 输出端应为 **`< 0.05 V`**；拍下蘑菇头按钮（或拔掉 XH2.54 插头），输出端应立刻跳变至 **`3.30 V`**，确认 Fail-Safe 机制 100% 可靠后再接入开发板。

---

## 5. 单片机 FW 开发 (MCU Firmware Development)

### 5.1 STM32CubeMX2 配置清单

| 模块 | 参数项 | 推荐设置 | 说明 |
| :--- | :--- | :--- | :--- |
| **`PD4`** | Mode / Pull | `GPIO_EXTI4`, Rising Edge, `Pull-Up` | 即使外部上拉虚焊，内部上拉依然保证断线高电平急停！ |
| **`PB0`** | Mode / Pull | `GPIO_EXTI0`, Rising & Falling Edge, `Pull-Up` | 捕获压合（下降沿）与抬起（上升沿） |
| **`PC13`** | Mode / Pull | `GPIO_EXTI13`, Rising Edge, `No Pull` | 板载 `B1` 按键 |
| **NVIC** | `EXTI4_IRQn` | Enable, **Preemption Priority = `1`** | 仅次于 `SysTick (0)`，可抢占串口与普通业务中断 |
| **NVIC** | `EXTI0_IRQn`, `EXTI13_IRQn` | Enable, Preemption Priority = `5` | 普通用户与治具事件级 |

### 5.2 核心 C 代码实现（STM32CubeC5 HAL2 风格）

```c
/* app_exti_safety.h / app_exti_safety.c - 硬件急停与压合联锁 EXTI 引擎 */
#include <stdbool.h>
#include <stdint.h>
#include "stm32c5xx_hal.h"
#include "bsp_gpio.h"

#define ESTOP_PORT        GPIOD
#define ESTOP_PIN         GPIO_PIN_4
#define CLAMP_PORT        GPIOB
#define CLAMP_PIN         GPIO_PIN_0
#define RELAY_PORT        GPIOB
#define RELAY_PIN         GPIO_PIN_1

typedef struct {
    volatile bool     estop_latched;
    volatile uint32_t estop_count;
    volatile bool     clamp_changed;
    volatile uint32_t clamp_edge_ms;
    volatile bool     btn_triggered;
    volatile uint32_t btn_edge_ms;
} exti_ctx_t;

static exti_ctx_t s_exti = {0};

/* HAL2 EXTI 上升沿回调（具体函数名与参数以 CubeMX2 生成的 stm32c5xx_hal_exti.h 核对） */
void HAL_EXTI_RisingCallback(hal_exti_handle_t *hexti)
{
    uint32_t line = HAL_EXTI_GetLine(hexti);

    if (line == HAL_EXTI_LINE_4) {
        /* 最高优先级急停：直接寄存器级原子关断继电器，响应 < 1 us！ */
        LL_GPIO_ResetOutputPin(RELAY_PORT, RELAY_PIN);
        s_exti.estop_latched = true;
        s_exti.estop_count++;
    } else if (line == HAL_EXTI_LINE_0) {
        /* 治具压合开关弹起（上升沿）：防探针拉弧，瞬间同步断电！ */
        LL_GPIO_ResetOutputPin(RELAY_PORT, RELAY_PIN);
        s_exti.clamp_changed = true;
        s_exti.clamp_edge_ms = HAL_GetTick();
    } else if (line == HAL_EXTI_LINE_13) {
        /* 板载 B1 按下：仅打标记时间戳，严禁在此延时 */
        s_exti.btn_triggered = true;
        s_exti.btn_edge_ms   = HAL_GetTick();
    }
}

/* HAL2 EXTI 下降沿回调：处理治具压合到位 (PB0 拉低) */
void HAL_EXTI_FallingCallback(hal_exti_handle_t *hexti)
{
    if (HAL_EXTI_GetLine(hexti) == HAL_EXTI_LINE_0) {
        s_exti.clamp_changed = true;
        s_exti.clamp_edge_ms = HAL_GetTick();
    }
}

/* 查询急停是否处于物理安全态（NC 闭合为低电平） */
bool App_Exti_IsEstopPhysicalClear(void)
{
    return (HAL_GPIO_ReadPin(ESTOP_PORT, ESTOP_PIN) == HAL_GPIO_PIN_RESET);
}

/* 软件清除急停锁存（必须先物理旋起急停按钮才允许复位！） */
bool App_Exti_ClearEstopLatch(void)
{
    if (!App_Exti_IsEstopPhysicalClear()) {
        return false; /* 按钮仍处于拍下或断线状态，拒绝解除保护 */
    }
    s_exti.estop_latched = false;
    BSP_LED_Set(BSP_LED_FAIL, false);
    return true;
}

/* 主循环非阻塞轮询处理 EXTI 延迟消抖与报警状态 */
void App_ExtiSafety_Poll(void)
{
    uint32_t now = HAL_GetTick();

    /* 1. 若发生急停锁存，红灯 5Hz 急促闪烁警示 */
    if (s_exti.estop_latched) {
        static uint32_t s_alarm_ms = 0U;
        BSP_LED_Set(BSP_LED_PASS, false);
        BSP_LED_Set(BSP_LED_BUSY, false);
        if ((now - s_alarm_ms) >= 100U) {
            s_alarm_ms = now;
            BSP_LED_Toggle(BSP_LED_FAIL);
        }
        return;
    }

    /* 2. 治具压合开关 20ms 稳定消抖确认 */
    if (s_exti.clamp_changed && ((now - s_exti.clamp_edge_ms) >= 20U)) {
        s_exti.clamp_changed = false;
        bool present = BSP_FCT_IsDutPresent();
        BSP_LED_Set(BSP_LED_BUSY, present);
    }

    /* 3. B1 按键 20ms 消抖确认后仅在安全前提下吸合继电器 */
    if (s_exti.btn_triggered && ((now - s_exti.btn_edge_ms) >= 20U)) {
        s_exti.btn_triggered = false;
        if (HAL_GPIO_ReadPin(GPIOC, GPIO_PIN_13) == HAL_GPIO_PIN_SET) {
            if (BSP_FCT_IsDutPresent() && App_Exti_IsEstopPhysicalClear()) {
                BSP_FCT_RelaySet(true);
                BSP_LED_Set(BSP_LED_PASS, true);
            }
        }
    }
}
```

---

## 6. 通讯协议设计 (Communication Protocol Design)

在统一 FCT 协议的 `GPIO` / `EXTI` 域中定义事件查询与急停解除指令：

### 6.1 SCPI 与 Binary 帧定义

| 模式 | 指令 / `CMD_ID` | 说明 | 正常响应示例 | 故障/拒绝响应 |
| :--- | :--- | :--- | :--- | :--- |
| **SCPI** | `GPIO:EXTI?` | 查询急停锁存状态、累计触发次数与压合状态 | `OK ESTOP=0,CNT=0,CLAMP=1` | `OK ESTOP=1,CNT=2,CLAMP=0` |
| **SCPI** | `GPIO:ESTOP:CLEAR` | 解除急停故障锁存（需先物理复位按钮） | `OK` | `ERR 0x0101 ERR_HW_OCP`（物理仍处于急停态） |
| **Binary** | `0x0104` (`EXTI_EVENT`) | MCU 主动上报事件或上位机轮询：`[status: u16] [event_mask: u8] [estop_cnt: u32 LE]` | `event_mask bit0=ESTOP, bit1=CLAMP` | — |

### 6.2 C# / .NET 8+ 上位机急停联锁实时监控程序（`Ch02ExtiMonitor.cs`）

```csharp
// Ch02ExtiMonitor.cs - C# / .NET 8+ 急停联锁实时监控与自动复位验收
using System.Buffers.Binary;
using FctHost;

namespace FctTests;

public static class Ch02ExtiMonitor
{
    public static async Task RunAsync(string comPort = "COM3", CancellationToken ct = default)
    {
        using var cli = new FctClient(comPort, 115200);
        Console.WriteLine("[INFO] 开始监控 FCT 急停与针床压合事件，请拍下急停开关测试...");

        for (int i = 0; i < 40 && !ct.IsCancellationRequested; i++)
        {
            string stat = await cli.SendScpiAsync("GPIO:EXTI?", ct);
            Console.WriteLine($"[{DateTime.Now:HH:mm:ss.fff}] {stat}");

            if (stat.Contains("ESTOP=1", StringComparison.Ordinal))
            {
                Console.WriteLine("[WARN] 侦测到急停锁存！尝试未旋起前软复位（预期应被拒绝）...");
                string reject = await cli.SendScpiAsync("GPIO:ESTOP:CLEAR", ct);
                Console.WriteLine($"[INFO] 拒绝响应 -> {reject}");

                // 同时验证 Binary 0x0104 事件查询帧解析
                var bin = await cli.SendBinaryAsync(0x0104, ct: ct);
                if (bin.StatusCode == 0x0000 && bin.Body.Length >= 5)
                {
                    byte mask = bin.Body[0];
                    uint cnt = BinaryPrimitives.ReadUInt32LittleEndian(bin.Body.AsSpan(1, 4));
                    Console.WriteLine($"[BIN ] EventMask=0x{mask:X2}, EstopCount={cnt}");
                }
                break;
            }
            await Task.Delay(250, ct);
        }
    }
}
```

---

## 7. 调试 (Debugging)

### 7.1 逻辑分析仪精准测量急停硬件响应时间
1. 将逻辑分析仪 `CH0` 夹在 `PD4`（急停输入），`CH1` 夹在 `PB1`（继电器驱动脚），采样率设为 `24 MHz`，对 `CH0` 设上升沿触发。
2. 先让继电器吸合（`CH1 = High`），再瞬间拍下 `E-STOP` 按钮。
3. 在 Saleae Logic 2 / PulseView 中用游标卡尺测量 `CH0` 上升沿过阈值到 `CH1` 拉低的时间差 $\Delta t$：**典型值应为 `0.4 µs ~ 1.5 µs`**（不含机械开关抖动与外部 RC 充电时间）！

### 7.2 常见坑与故障排查表

| 故障现象 | 可能根因 | 排查与修复方案 |
| :--- | :--- | :--- |
| **拍下急停后系统彻底卡死不再闪烁** | 在 `HAL_EXTI_RisingCallback` 中误调了 `HAL_Delay()`，且 `EXTI4` 抢占优先级与 `SysTick` 冲突 | 严禁在 ISR 中延时，保证 `SysTick` 优先级 `0`、`EXTI4` 优先级 `1` |
| **按 `B1 (PC13)` 会误触发自己新增的 `PB13` 中断** | 同号引脚共用 `EXTI13` 硬件线导致互斥覆盖 | 严格遵守“不同外部中断源必须分配不同引脚号（0~15）”原则 |
| **没有按按钮但 `EXTI4` 上电就反复乱进中断** | ① 急停开关误接了常开（NO）触点；② 未开启 `PD4` 上拉或外部地线虚接 | 核对万用表导通确认接入常闭（NC）触点，紧固 GND 回路 |
| **中断只触发 1 次之后再也不进了** | 手写寄存器 ISR 时忘了清除 `EXTI` 挂起标志位（Pending Bit），或 HAL2 句柄未在 `stm32c5xx_it.c` 正确路由 | 检查 `stm32c5xx_it.c` 中 `EXTI4_IRQHandler()` 是否调用了 `HAL_EXTI_IRQHandler(&hexti4)` |

---

## 8. 步骤手册 (Step-by-Step Lab Manual)

### 步骤 1：硬件接线
1. 按第 4.3 节完成急停保护通道自检后，将 `LA38` 急停常闭触点经保护板接入 `PD4`；微动开关接 `PB0`；继电器驱动接 `PB1`。

### 步骤 2：CubeMX2 配置与代码烧录
1. 按第 5.1 节配置 `PD4` (`EXTI4` Rising, Prio=1)、`PB0` (`EXTI0` Both, Prio=5)、`PC13` (`EXTI13` Rising, Prio=5)，生成工程。
2. 将 `app_exti_safety.c` 加入工程并在 `while (1)` 调用 `App_ExtiSafety_Poll();`，编译烧录。

### 步骤 3：Pass / Fail 验收标准

| 测试用例 | 操作方法 | 验收标准（PASS） |
| :--- | :--- | :--- |
| **TC2-01 正常压合吸合** | 急停旋起复位，按住 `PB0` 压合开关，短按 `B1` | `PB1` 继电器吸合，`LD1` 绿灯点亮 |
| **TC2-02 急停微秒断电** | 继电器吸合状态下拍下 `E-STOP` 按钮（或拔掉急停插头） | 逻辑分析仪实测 `PB1` 在 `< 2 µs` 内拉低切断，`LD2` 红灯 5 Hz 急闪锁存 |
| **TC2-03 防误复位校验** | 保持急停拍下状态，尝试清除锁存或按 `B1` | 系统坚决拒绝吸合继电器，保持故障锁存 |
| **TC2-04 针床中途抬起断电** | 恢复正常并吸合继电器后，突然松开 `PB0` 压合开关 | `PB1` 在 `< 5 µs` 内自动切断，杜绝探针带电拉弧 |

---

## 9. 总结 (Summary)

### 核心收获
- 彻底掌握了 STM32C5A3ZGT6 的 `EXTI0~15` 硬件互斥规则、NVIC 抢占优先级分层与“ISR 微秒级硬关断 + 主循环消抖处理”工业范式。
- 学会了产线级**常闭（NC）断线即安全（Fail-Safe）急停电路**设计与逻辑分析仪延迟实测方法。

### 自检清单
- [ ] 我能清晰解释为什么不能同时把 `PC13` 和 `PB13` 都配置成 EXTI 中断。
- [ ] 我已用逻辑分析仪（或示波器）实测到急停触发到继电器引脚拉低的微秒级响应。
- [ ] 我清楚绝不在 ISR 里调用 `HAL_Delay()` 的底层原因。

### 通往下一章与阶段二实战
本地硬件按钮与急停联锁已经坚不可摧，下一步该让开发板与 **C# / .NET 8+ 上位机** 建立高速、不定长、零丢包的双向通信大脑！请进入 **[第 3 章：串口通信、ST-LINK VCP、LPDMA2+IDLE 与双模协议引擎](./ch03-usart-vcp-lpdma-protocol.md)**。本章的急停与压合联锁机制也将直接集成到 **[系统 1](../stage2-multi-module-systems/sys01-smart-power-monitor-and-fct-load.md)** 与 **[系统 2](../stage2-multi-module-systems/sys02-multi-bus-pcb-fct-test-fixture.md)** 中。
