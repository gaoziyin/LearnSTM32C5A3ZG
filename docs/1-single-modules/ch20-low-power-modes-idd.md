# 第 20 章：低功耗模式（Sleep / Stop / Standby）与 JP5 静态电流 FCT 测试

> **本章定位**：攻克嵌入式硬件与产线 FCT 测试中最容易“翻车”的微安级功耗关卡。系统掌握 STM32C5A3ZGT6 的 **Sleep / Stop / Standby** 三级低功耗模式、**Stop 唤醒后“先恢复 `SystemClock_Config()` 再 `HAL_ResumeTick()`”的黄金铁律**、**板载 `LAN8742A` 以太网 PHY 通过 MDIO 强制进入 Power-Down 消除毫安级漏电干扰**，以及利用板载 **`JP5 (IDD)` 跳线 + 自制旁路防烧保险丝测流夹具** 精准测量微安级静态电流。
>
> **硬件基准**：严格遵循 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)（DS15137 / RM0522 / UM3616）及 [01-开发环境、外购/自制 BOM 与统一协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)。下位机采用 **C (STM32CubeC5 HAL2)**，上位机采用 **C# / .NET 8+**。

---

## 1. 设计概念

### 1.1 STM32C5A3ZGT6 三级低功耗模式对比
现代电池供电电子产品（IoT 传感节点、智能表计、手持仪表）与节能型产线 FCT 治具，往往 99% 的时间处于休眠态。STM32C5A3ZGT6 提供三级由浅入深的低功耗模式（具体各温度/电压档精确典型电流值以官方 **DS15137 电气特性表** 为准）：

| 模式等级 | 关闭的硬件域 | SRAM 与寄存器保留 | 典型唤醒源 | 唤醒延时 | 典型电流数量级（MCU 本体） |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Sleep（睡眠）** | 仅停止 Cortex-M33 CPU 时钟；所有外设（LPDMA/ADC/TIM/USART）照常运转 | **100% 保留** | 任意 NVIC 中断或事件 | 数个时钟周期（`< 1 µs`） | 数毫安级（`mA`） |
| **Stop（停止）** | 停止 CPU 及所有高速时钟（48 MHz HSE / 144 MHz PLL）；保留 LSE/LSI、LPTIM、LPUART、RTC | **SRAM 与寄存器全保留** | EXTI（如 `B1/PC13`）、RTC Alarm、LPTIM、LPUART | 数十微秒级 | **数十微安级（`µA`）** |
| **Standby（待机）** | 关闭主核心电压域 `VCORE` 供电；仅备份域与 WKUP 电路供电 | **主 SRAM 丢失**（仅保留 RTC 备份寄存器） | WKUP 引脚、RTC Alarm/Wakeup、IWDG/NRST | 毫秒级（等同硬件复位冷启动） | **亚微安至数微安级（`~1 µA`）** |

### 1.2 Stop 模式唤醒的“两大核心生死律”
1. **进 Stop 前必须暂停 SysTick**：若不调用 `HAL_SuspendTick()`，1 ms 的 SysTick 中断会在进入 Stop 后不到 1 ms 就把 MCU 立刻踢醒，导致根本睡不着！
2. **醒来后必须“先恢复 `SystemClock_Config()`，再调用 `HAL_ResumeTick()`”**：
   - 从 Stop 模式被 `EXTI13` 或 `RTC Alarm` 唤醒瞬间，硬件自动切换回内部低速默认时钟（如 HSI），**48 MHz HSE 与 144 MHz PLL 均处于关闭状态**！
   - 若错误地先调用 `HAL_ResumeTick()` 或立刻操作 UART/SPI/USB，SysTick 重装载值仍按 144 MHz 计算，会导致 `HAL_Delay(100)` 实际卡死长达数秒，且串口波特率彻底乱码！
   - **正确顺序永远是**：`HAL_PWR_EnterSTOPMode()` 返回 → **第一步立即调用 `SystemClock_Config()` 重新锁定 48 MHz HSE + 144 MHz PLL** → **第二步调用 `HAL_ResumeTick()`** → **第三步恢复外设**。

### 1.3 NUCLEO-C5A3ZG 板级测流“三大隐藏漏电刺客”
很多初学者把代码改成 Stop 模式，一拔 `JP5` 测流却发现电流高达 **20~50 mA** 或数百微安，根本降不下去。原因在于以下三个板级硬件漏电路径：
1. **第一大刺客：`LAN8742A` 以太网 PHY 持续耗电**！即使没插网线，板载 PHY 默认处于活跃状态仍会消耗数十毫安电流或通过 RMII 引脚倒灌。**必须在进入 Stop/Standby 前通过 MDIO 向 LAN8742A Basic Control 寄存器（`0x00`）写入 `bit 11 = 1` (`0x0800`, Power-Down)**，或在精密微安评估时对照 **`[请以官方 UM3616 原理图核对]`** 断开 PHY 供电/焊桥。
2. **第二大刺客：悬空数字 GPIO 施密特触发器直通漏电**：未使用的 GPIO 若保持浮空输入模式，受空间静电感应停留在 `1.5 V` 中间电平会导致上下 CMOS 管同时半导通，单引脚即可漏电 `50~200 µA`。**进入 Stop 前必须将所有非唤醒引脚统一配置为 `HAL_GPIO_MODE_ANALOG`（高阻模拟态，彻底关断施密特输入缓冲）**，并关闭 `LD1/LD2/LD3`（切记 `LD2/PG1` 和 `LD3/PG2` 输出**高电平 `1`** 才是熄灭，设成 `0` 反而倒灌点亮红/蓝灯！）。
3. **第三大刺客：ST-LINK SWD 调试线与 VCP 反向电流**：进入极低功耗测量前，需禁用调试态低功耗维持位，并在最终微安级验收时断开 SWD 调试会话（通过复位独立运行）。

---

## 2. 使用场景

| 应用领域 | 典型工程场景 | 低功耗与 FCT 测流价值 |
| :--- | :--- | :--- |
| **产线 PCB 静态电流 FCT 必测项** | 电池类消费电子 / 车载控制器出厂 FCT 中，下发指令令 DUT 进入 Stop/Standby，治具通过微安级检流通道判定静态电流是否 `< 50 µA` | 一秒筛查出贴片电容微短路、助焊剂残留漏电、外围传感器未关断等隐性不良品 |
| **产线 ATE 治具空闲自动节能** | [Sys04](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) 治具夜间无工单时自动关闭外围继电器、PHY Power-Down 并进入 Stop 模式，操作员按下 `B1` 或到达排班闹钟瞬间秒级唤醒 | 延长治具电源与继电器寿命，降低车间待机发热 |
| **无线传感终端电池续航评估** | 周期性由 RTC/LPTIM 每 10 s 唤醒采一次 ADC，2 ms 完成发送后再睡 9.998 s，用 `JP5` 核算平均电流预估 5 年电池寿命 | 精准量化每一行代码与每一个外设的能耗贡献 |

---

## 3. 原理图

### 3.1 NUCLEO-C5A3ZG 低功耗状态切换与唤醒时序图

```mermaid
stateDiagram-v2
    [*] --> RUN_144MHz: 上电初始化 (HSE 48MHz 倍频至 PLL 144MHz)
    RUN_144MHz --> SLEEP_MODE: WFI (外设与 LPDMA 照常运行)
    SLEEP_MODE --> RUN_144MHz: 任意 NVIC 中断 (< 1 us 唤醒)

    RUN_144MHz --> PREP_STOP: 收到 Stop 休眠指令
    PREP_STOP --> STOP_MODE: 1.LAN8742A MDIO PowerDown / 2.GPIO转ANALOG / 3.SuspendTick / 4.EnterSTOP
    STOP_MODE --> RESTORE_CLK: EXTI13(B1) 或 RTC Alarm 唤醒 (此时在内部 HSI)
    RESTORE_CLK --> RUN_144MHz: 黄金顺序 先 SystemClock_Config 再 HAL_ResumeTick

    RUN_144MHz --> STANDBY_MODE: 收到 Standby 待机指令 (清唤醒标志 + EnterSTANDBY)
    STANDBY_MODE --> RUN_144MHz: RTC/WKUP 唤醒 (硬件冷启动, 检查 PWR_FLAG_SBF)
```

### 3.2 `JP5 (IDD)` 旁路开关防烧表测流系统架构

```mermaid
flowchart LR
    VDD_SRC["板载 3.3V LDO 输出 (JP5 Pin 1)"]
    subgraph JIG["自制 JP5 防烧表旁路测流夹具"]
        SW_BYPASS["低阻旁路拨动开关 S1 (上电/跑全速时闭合)"]
        DMM["外购 4.5位万用表 uA 档 / X-NUCLEO-LPM01A"]
    end
    VDD_MCU["STM32C5A3ZGT6 VDD_MCU (JP5 Pin 2)"]
    PHY["板载 LAN8742A (须 MDIO 写入 PDOWN=1)"]
    HOST["PC 上位机 (C# / .NET 8+ 自动化下发休眠与读表判定)"]

    VDD_SRC --> SW_BYPASS
    VDD_SRC --> DMM
    SW_BYPASS --> VDD_MCU
    DMM --> VDD_MCU
    VDD_MCU <-->|"MDIO (PA2/PC1) 休眠前下发 0x0800"| PHY
    HOST <-->|"VCP / 唤醒响应"| VDD_MCU
```

---

## 4. 电路图

### 4.1 `JP5 (IDD)` 跳线与自制“防烧保险丝 / 防欠压重启”旁路测流夹具电路

> **血泪工程经验**：四位半万用表的 `µA` 档内阻高达 **`100 Ω ~ 1 kΩ`**！如果直接把万用表打到 `µA` 档串入 `JP5` 后给开发板上电，启动瞬间 30~50 mA 浪涌电流会在 `100 Ω` 内阻上产生 **`3~5 V` 压降**，导致 STM32 供电跌至 `0 V` 反复欠压复位（BOR）甚至直接烧断昂贵的万用表 `400 mA` 陶瓷保险丝！
> **正确解法**：在 `JP5` 两脚之间串联如下**旁路短路开关夹具**——**上电和运行 144 MHz 时保持 `S1` 闭合（电流全走 `S1`，表头 0 压降）→ 待 MCU 进入 Stop/Standby 后，轻拨断开 `S1` 令微安电流平滑切入万用表 `µA` 档读数 → 唤醒前再次闭合 `S1`！**

```text
   NUCLEO-C5A3ZG 主板 (拔掉原装 JP5 跳线帽)
  +-----------------------------------------+
  |                                         |
  |  3.3V_BOARD ---> [ JP5 Pin 1 ] ----+----+---------> 接自制夹具 J1-1 (红线)
  |                                    |    |
  |                   (原跳线帽已拔除)  |    |   +---[ S1: 低阻旁路拨动开关 ]---+
  |                                    |    |   |   (上电/唤醒时务必闭合!)      |
  |                                    |    +---+                             +---+
  |                                    |        |   +----[ 4mm 香蕉座 (+) ]   |   |
  |                                    |        +---+     接万用表 uA 档       |   |
  |                                    |            |     或 10 Ohm 采样电阻   |   |
  |                                    |            +----[ 4mm 香蕉座 (-) ]---+   |
  |                                    |                                      |   |
  |  VDD_MCU    <--- [ JP5 Pin 2 ] <---+--------------------------------------+---+
  |                                         |               接自制夹具 J1-2 (黑线)
  +-----------------------------------------+
                                        （可选并联：正向 1N5819 + 反向 1N5819 双向钳位，
                                          将表头最大压降死锁在 0.35V 以防忘记闭合 S1 时 MCU 掉电复位！）
```

### 4.2 功耗与电池续航核算公式
1. **平均电流与电池寿命估算**：设周期 $T = 10\ \text{s}$，每次唤醒工作时间 $t_{\text{run}} = 5\ \text{ms}$（工作电流 $I_{\text{run}} = 25\ \text{mA}$），其余 $t_{\text{stop}} = 9.995\ \text{s}$ 处于 Stop 模式（测得静态电流 $I_{\text{stop}} = 35\ \mu\text{A}$）：
   $$I_{\text{avg}} = \frac{I_{\text{run}} \cdot t_{\text{run}} + I_{\text{stop}} \cdot t_{\text{stop}}}{T} = \frac{25000\ \mu\text{A} \times 0.005 + 35\ \mu\text{A} \times 9.995}{10} \approx \mathbf{47.5\ \mu\text{A}}$$
   使用一节 `2400 mAh` 锂亚硫酰氯电池（按 80% 有效容量计）：
   $$\text{Life} = \frac{2400\ \text{mAh} \times 0.8}{0.0475\ \text{mA} \times 24 \times 365} \approx \mathbf{4.6\ \text{年}}$$
2. **万用表压降（Burden Voltage）校验**：若万用表 `µA` 档满量程压降 `100 µV/µA`（等效内阻 $100\ \Omega$），在 $I_{\text{stop}} = 50\ \mu\text{A}$ 时压降仅 $5\ \text{mV}$，对 `3.3 V` 系统影响不足 `0.15%`。

### 4.3 关键板级跳线与唤醒引脚表

| 功能模块 | 编号 / 信号 | MCU 引脚 / 板级位置 | 核实状态与低功耗注意事项 |
| :--- | :--- | :---: | :--- |
| **IDD 测流跳线** | **`JP5` (IDD)** | 主板 `VDD_MCU` 串联跳线 | **已核实**（默认短接，拔帽后串入自制旁路夹具与微安表） |
| **按键唤醒源** | **`B1` (USER)** | **`PC13`** (`EXTI13`，高有效) | **已核实**：在 Stop 模式下保持 `EXTI13` 上升沿中断使能，按一下秒醒 |
| **LED 熄灭防漏电** | `LD1` / `LD2` / `LD3` | **`PA5`** / **`PG1`** / **`PG2`** | **已核实**：睡前务必熄灭（`PA5=0`，`PG1=1`，`PG2=1`）或统一切为 `ANALOG` 态！ |
| **以太网 PHY 休眠** | `LAN8742A` SMI | **`PA2`** (`MDIO`) / **`PC1`** (`MDC`) | **已核实**：睡前必须先写入 PHY Reg `0x00` = `0x0800` (`PDOWN=1`) 再将 RMII 脚置低功耗态 |

### 4.4 外购成品模块 vs 自制电路/夹具 BOM 清单

| 序号 | 来源标签 | 名称与推荐型号 | 关键规格 / 采购关键词 | 数量 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :---: | :---: |
| 1 | **`[外购成品模块]`** | **四位半数字万用表（含 `µA` 档，如 UT61E+ / 胜利 VC890D）** | 最小分辨 `0.01 µA` 或 `0.1 µA`，直流电流精度 `±0.5%`；关键词：`UT61E+ 四位半万用表` | 1 台 | ¥150~¥320 |
| 2 | **`[外购成品模块]`** | **高精度功率分析仪（进阶选配：ST `X-NUCLEO-LPM01A` 或 Nordic `PPK2`）** | 支持 100 nA ~ 50 mA 宽动态无缝采样与 PC 实时功耗曲线绘制；关键词：`PPK2 功耗分析仪` | 1 台 | ¥550（选配） |
| 3 | **`[自制电路/夹具]`** | **`JP5 (IDD)` 防烧表旁路开关与双肖特基防欠压测流转接夹具** | 见下方 **4.5 节自制工艺详述**（2.54 mm 2P 防脱排母 + 低阻拨动开关 + 双向 1N5819 防欠压钳位 + 4 mm 香蕉插孔） | 1 套 | ~¥12（散件） |

### 4.5 `[自制电路/夹具]` 制作工艺与上电前自检说明
- **载体与选材**：取 `3×5 cm` 洞洞板，一端焊出 `10 cm` 短粗双绞硅胶线配 `2.54 mm 2P 杜邦母头`（直插拔掉跳线帽后的 `JP5`），板载焊接 1 颗低接触电阻（`< 30 mΩ`）拨动开关 `S1`、一对红/黑 `4 mm` 香蕉母座（接万用表表笔）、以及两颗反向并联的 `1N5819` 肖特基二极管（并联在香蕉座两端，仅用于防护忘记闭合 `S1` 时的浪涌压降，**注意：若需测量 `< 5 µA` 的极限 Standby 电流，因肖特基存在微安级反向漏电流，可通过跳线帽临时断开这两颗二极管，仅依赖手动操作 `S1`！**）。
- **清洁工艺（极关键）**：焊完后必须用**无水酒精 + 牙刷彻底洗净松香助焊剂残留**并吹干！潮湿松香在 3.3 V 下可形成数微安级表面漏电，直接污染 `Standby` 测量读数。
- **接入 NUCLEO-C5A3ZG 前自检**：不接开发板，闭合 `S1` 测 `J1-1` 与 `J1-2` 间阻值应 `< 0.2 Ω`；断开 `S1`（且拔掉二极管保护跳线）用万用表 `20 MΩ` 档测 `J1-1` 与 `J1-2` 间应显示 `OL`（完全开路），确认无助焊剂漏电后方可插上 `JP5`。

---

## 5. 单片机 FW 开发（C / STM32CubeC5 HAL2）

### 5.1 核心 C 固件代码（PHY MDIO Power-Down + 全 GPIO 模拟防漏电 + Stop 唤醒时钟恢复铁律）

```c
/* app_low_power.c - STM32C5A3ZGT6 Sleep / Stop / Standby 完整低功耗与 LAN8742A 断电控制 */
#include "stm32c5xx_hal.h"
#include <stdbool.h>

extern hal_eth_handle_t heth;
extern hal_rtc_handle_t hrtc;
extern void SystemClock_Config(void); /* CubeMX2 生成的 HSE 48MHz -> PLL 144MHz 配置函数 */

/* LAN8742A Basic Control Register (0x00), Bit 11 = Power Down */
#define LAN8742A_SMI_ADDR       0U
#define PHY_REG_BCR             0x00U
#define PHY_BCR_POWER_DOWN      (1U << 11)

/* 1. 关键防漏电步骤：通过 MDIO 将板载 LAN8742A 以太网 PHY 置入 Power-Down */
void App_LP_PhyPowerDown(void)
{
    uint32_t bcr = 0U;
    if (HAL_ETH_ReadPHYRegister(&heth, LAN8742A_SMI_ADDR, PHY_REG_BCR, &bcr) == HAL_OK) {
        bcr |= PHY_BCR_POWER_DOWN;
        HAL_ETH_WritePHYRegister(&heth, LAN8742A_SMI_ADDR, PHY_REG_BCR, bcr);
    }
}

void App_LP_PhyWakeUp(void)
{
    uint32_t bcr = 0U;
    if (HAL_ETH_ReadPHYRegister(&heth, LAN8742A_SMI_ADDR, PHY_REG_BCR, &bcr) == HAL_OK) {
        bcr &= ~PHY_BCR_POWER_DOWN;
        HAL_ETH_WritePHYRegister(&heth, LAN8742A_SMI_ADDR, PHY_REG_BCR, bcr);
    }
}

/* 2. 将非唤醒 GPIO 统一切换为高阻模拟态 (Analog) 并关闭板载 LED，消除浮空漏电 */
static void App_LP_ConfigUnusedGpioAnalog(void)
{
    /* 先熄灭所有板载 LED (注意 LD2/PG1, LD3/PG2 为低电平点亮，须拉高或直接置 Analog) */
    HAL_GPIO_WritePin(GPIOA, GPIO_PIN_5, GPIO_PIN_RESET);
    HAL_GPIO_WritePin(GPIOG, GPIO_PIN_1 | GPIO_PIN_2, GPIO_PIN_SET);

    hal_gpio_config_t analog_cfg = {
        .mode = HAL_GPIO_MODE_ANALOG,
        .pull = HAL_GPIO_PULL_NO
    };

    /* 示例：保留 PC13 (B1 唤醒键)、PC14/PC15 (LSE 晶振)，其余端口按需置为 Analog
     * 注意：若仍需在线 SWD 调试，请勿把 PA13/PA14 设为 Analog；最终脱机测微安时可一并关闭 */
    HAL_GPIO_Init(GPIOB, GPIO_PIN_ALL, &analog_cfg);
    HAL_GPIO_Init(GPIOD, GPIO_PIN_ALL, &analog_cfg);
    HAL_GPIO_Init(GPIOE, GPIO_PIN_ALL, &analog_cfg);
    HAL_GPIO_Init(GPIOF, GPIO_PIN_ALL, &analog_cfg);
    HAL_GPIO_Init(GPIOG, GPIO_PIN_ALL, &analog_cfg);
}

/* 3. 进入 Sleep 模式（任意中断微秒级唤醒） */
void App_LP_EnterSleep(void)
{
    HAL_SuspendTick();
    HAL_PWR_EnterSLEEPMode(HAL_PWR_MAINREGULATOR_ON, HAL_PWR_SLEEPENTRY_WFI);
    HAL_ResumeTick();
}

/* 4. 进入 Stop 模式（带定时 RTC Wakeup 或按键 PC13 EXTI 唤醒） */
void App_LP_EnterStop(uint32_t wakeup_seconds)
{
    /* 步骤 A：先令板载 LAN8742A PHY 断电休眠，杜绝数十毫安级漏电！ */
    App_LP_PhyPowerDown();

    /* 步骤 B：配置 RTC 周期唤醒定时器（如 10 秒后自动唤醒用于 FCT 测流） */
    if (wakeup_seconds > 0U) {
        HAL_RTCEx_DeactivateWakeUpTimer(&hrtc);
        HAL_RTCEx_SetWakeUpTimer_IT(&hrtc, wakeup_seconds - 1U, HAL_RTC_WAKEUPCLOCK_CK_SPRE_16BITS);
    }

    /* 步骤 C：闲置引脚切为 Analog 态防漏电 */
    App_LP_ConfigUnusedGpioAnalog();

    /* 步骤 D：暂停 SysTick 防止 1 ms 后立刻被踢醒 */
    HAL_SuspendTick();

    /* 步骤 E：进入 Stop 低功耗模式（等待 EXTI13 或 RTC 中断唤醒） */
    HAL_PWR_EnterSTOPMode(HAL_PWR_LOWPOWERREGULATOR_ON, HAL_PWR_STOPENTRY_WFI);

    /* ==================== 唤醒后黄金恢复顺序（切勿颠倒！） ==================== */
    /* 第一步：必须先恢复 HSE 48MHz -> PLL 144MHz 主时钟树！ */
    SystemClock_Config();

    /* 第二步：时钟锁稳 144 MHz 后，再恢复 SysTick 1 ms 节拍！ */
    HAL_ResumeTick();

    /* 第三步：按需重新初始化串口/LED/PHY 等外设 */
    if (wakeup_seconds > 0U) {
        HAL_RTCEx_DeactivateWakeUpTimer(&hrtc);
    }
    /* 若业务需要重新联网再唤醒 PHY */
    /* App_LP_PhyWakeUp(); */
}

/* 5. 进入 Standby 极致待机模式（唤醒等同冷启动，需在 main() 开头检测 SBF 标志） */
void App_LP_EnterStandby(uint32_t wakeup_seconds)
{
    App_LP_PhyPowerDown();

    /* 清除旧的待机与唤醒标志，否则刚进 Standby 就会被历史标志瞬间踢醒 */
    __HAL_PWR_CLEAR_FLAG(PWR_FLAG_SB | PWR_FLAG_WU);

    if (wakeup_seconds > 0U) {
        HAL_RTCEx_DeactivateWakeUpTimer(&hrtc);
        HAL_RTCEx_SetWakeUpTimer_IT(&hrtc, wakeup_seconds - 1U, HAL_RTC_WAKEUPCLOCK_CK_SPRE_16BITS);
    }

    HAL_PWR_EnterSTANDBYMode();
    /* 永不返回此行；唤醒后芯片从 Reset_Handler 重新启动 */
}
```

---

## 6. 通讯协议设计（低功耗 FCT 自动化调度 + C# / .NET 8+ 测流验收程序）

### 6.1 本章指令集扩展

| 模式 | 指令 / `CMD_ID` | 参数说明 | 响应示例 |
| :--- | :--- | :--- | :--- |
| **SCPI** | `PWR:MODE STOP <SEC>` | 命令 MCU 执行 PHY Power-Down 并进入 Stop 模式 `<SEC>` 秒，醒来后自动上报 `WAKEUP` | 下发回 `OK ENTER_STOP`；醒来主动吐出 `EVENT WAKEUP_STOP,SYSCLK=144000000` |
| **SCPI** | `PWR:MODE STANDBY <SEC>` | 进入 Standby 待机 `<SEC>` 秒，冷启动后通过 `PWR:LASTWAKE?` 查证 | `OK ENTER_STANDBY` |
| **SCPI** | `PWR:LASTWAKE?` | 查询是否从 Standby 标志（`SBF`）冷启动及当前核心主频 | `OK SBF=1,SYSCLK=144000000` |
| **SCPI** | `PWR:PHY OFF\|ON` | 单独控制板载 LAN8742A 通过 MDIO 断电/恢复（便于对比测流差异） | `OK PHY=PDOWN` |

### 6.2 C# / .NET 8+ 低功耗电流 FCT 引导测试与唤醒主频校验工具

```csharp
// LowPowerIddFct.cs - 第20章低功耗模式切换、唤醒主频核验与 IDD 判定 (.NET 8+)
using System.Diagnostics;
using FctHost;

namespace Ch20LowPowerVerifier;

public static class Program
{
    public static async Task Main(string[] args)
    {
        string port = args.Length > 0 ? args[0] : "COM3";
        using var client = new FctClient(port, baudRate: 115200, timeoutMs: 5000);

        Console.WriteLine("=== [Ch20] NUCLEO-C5A3ZG 低功耗模式与 JP5 IDD 静态电流 FCT 测试 ===");
        Console.WriteLine($"设备信息: {client.SendScpi("SYS:IDN?")}");

        // 1. 确认进入 Stop 前已闭合 JP5 旁路开关 S1
        Console.WriteLine("步骤 1: 请确认 JP5 旁路开关 S1 处于 [闭合] 状态，按回车下发 10 秒 Stop 休眠...");
        Console.ReadLine();

        var sw = Stopwatch.StartNew();
        string ack = client.SendScpi("PWR:MODE STOP 10");
        Console.WriteLine($"MCU 应答: {ack}");
        Console.WriteLine(">>> MCU 即将进入 10 秒 Stop 休眠！请于 1 秒后 [断开] S1 读取万用表 uA 档稳态电流...");

        // 2. 等待 MCU 完整度过 10 秒 Stop 窗口（休眠期高速时钟已停，严禁提前发指令导致丢包/超时！）
        await Task.Delay(7500);
        Console.WriteLine(">>> [注意] 距离自动唤醒还剩约 2.5 秒，请立即重新 [闭合] 旁路开关 S1 防止唤醒浪涌欠压！");
        await Task.Delay(3000); // 总等待 10.5 秒，确保 MCU 已由 RTC Wakeup 唤醒并完成 144 MHz 时钟恢复

        // 3. MCU 唤醒且时钟锁稳后，查询主频与唤醒状态（SendScpi 内部会自动清掉缓冲区中异步上报的 EVENT 行）
        string wakeMsg = client.SendScpi("PWR:LASTWAKE?");
        sw.Stop();
        Console.WriteLine($"唤醒后查询响应 ({sw.Elapsed.TotalSeconds:F2}s): {wakeMsg}");

        bool clkRestored = wakeMsg.Contains("SYSCLK=144000000", StringComparison.OrdinalIgnoreCase);
        if (!clkRestored)
        {
            Console.WriteLine("FAIL: Stop 唤醒后主频未恢复到 144 MHz! 请检查 SystemClock_Config() 调用顺序!");
            Environment.Exit(1);
        }

        // 3. 录入实测静态电流并按产线规格书自动判标（例如要求 <= 100 uA）
        Console.Write("请输入万用表实测 Stop 静态电流 (uA): ");
        if (double.TryParse(Console.ReadLine(), out double iddUa))
        {
            const double upperLimitUa = 100.0;
            bool iddPass = iddUa > 0.1 && iddUa <= upperLimitUa;
            Console.WriteLine($"[IDD 判定] 实测={iddUa:F2} uA | 上限={upperLimitUa:F1} uA -> {(iddPass ? "PASS" : "FAIL")}");
            Console.WriteLine(iddPass && clkRestored ? ">>> CH20 LOW-POWER FCT: PASS <<<" : ">>> FAIL <<<");
        }
    }
}
```

---

## 7. 调试（测流对比法与排错表）

### 7.1 逐层剥离测流法（3 分钟定位微安漏电源头）
面对静态电流偏大，不要盲猜，采用**四步对比实测记录法**即可一眼抓出元凶：
1. **基准态（Run 144 MHz）**：全速运行空循环，记录 `JP5` 电流（典型数十 mA）。
2. **仅进 Stop（未关 PHY、未改 GPIO）**：往往仍高达数 mA ~ 数十 mA，验证 PHY/IO 漏电影响。
3. **执行 `PWR:PHY OFF` + 全闲置 GPIO 转 `ANALOG` + 进 Stop**：电流骤降至微安级！
4. **拔掉 USB 调试器会话（按键冷复位后独立进 Stop/Standby）**：消除 SWD 调试器 `DBGMCU` 供电维持漏电，逼近数据手册 **DS15137** 标称极限值。

### 7.2 典型故障排错表

| 故障现象 | 根因排查方向 | 精准解决措施 |
| :--- | :--- | :--- |
| **Stop 唤醒后串口输出全是乱码，且 `HAL_Delay(100)` 卡死好几秒** | 唤醒后未调用 `SystemClock_Config()`，MCU 跑在低速内部时钟而非 144 MHz，或者先调了 `HAL_ResumeTick()` | 严格遵守 **先 `SystemClock_Config()` → 再 `HAL_ResumeTick()`** 的唤醒恢复顺序 |
| **调用 `EnterSTOPMode` 后不到 1 ms 就自己醒来** | ① 进入前漏调 `HAL_SuspendTick()`；② 存在未清除的悬挂 EXTI 或 RTC 标志 | 睡前先 `HAL_SuspendTick()` 并清除所有 EXTI/RTC Pending Flag |
| **Stop 电流死活下不了 10 mA 以上** | ① 忘记通过 MDIO 将板载 `LAN8742A` 写入 Power-Down (`0x0800`)；② `LD2 (PG1)` 或 `LD3 (PG2)` 误设成低电平点亮；③ 调试器在线保持了 `DBGMCU_CR` | ① 执行 `App_LP_PhyPowerDown()`；② 确认三颗 LED 全灭并置 `ANALOG`；③ 断开调试会话、按黑色 Reset 脱机测流 |
| **万用表切 `µA` 档一接 `JP5`，开发板就彻底死机或反复重启** | `µA` 档内阻过大导致上电峰值电流压降触发欠压复位（BOR） | 务必使用 4.5 节自制的 **旁路开关 `S1` 测流夹具**，先闭合启动、睡稳后再断开 `S1` 读数 |

---

## 8. 步骤手册

1. **制作并洗净旁路测流夹具**：按 4.5 节焊接并酒精清洗干净，自检开路阻值为 `OL`。
2. **接入 `JP5`**：开发板断电，拔掉 `JP5` 原装跳线帽，插上自制旁路夹具并**确保旁路开关 `S1` 处于闭合位置**，万用表红黑表笔接好香蕉座并旋至 `mA/µA` 档。
3. **烧录固件**：编译烧录 5.2 节代码（确认已按 [Ch18](./ch18-ethernet-rmii-tcp-http.md) 配置好 MDIO 引脚以控制 LAN8742A）。
4. **对比实验 1（验证 PHY Power-Down 威力）**：在正常运行态下发 `PWR:PHY OFF`，直接观察电流显著下降，亲眼验证以太网 PHY 静态耗电占比。
5. **自动化 Stop 测流与主频核验**：运行 6.2 节 `LowPowerIddFct.cs`，在 MCU 进入 10 秒 Stop 休眠后断开 `S1` 记录微安电流，8 秒内闭合 `S1`，验证 10 秒整唤醒后 `SYSCLK` 精准回到 `144000000 Hz` 且通讯恢复零乱码。
6. **极限 Standby 测试（脱机）**：按住 `B1` 触发脱机 Standby（无调试器连接），断开 `S1` 实测极限待机电流并记录至实验日志。

---

## 9. 总结

- **核心收获**：掌握了 STM32C5A3ZGT6 Sleep / Stop / Standby 深度节能设计、Stop 唤醒后“先恢复 `SystemClock_Config()` 再 `HAL_ResumeTick()`”的关键时序、`LAN8742A` MDIO 断电技巧、GPIO 模拟态防漏电以及 `JP5` 防烧表旁路微安测流工程方法。
- **前后衔接**：
  - 上一章：[Ch19: RTC 实时时钟与 IWDG/WWDG 双看门狗](./ch19-rtc-and-watchdogs.md)
  - 下一章：[Ch21: 硬件安全加密与量产防抄板](./ch21-hardware-crypto-security.md)
  - 阶段二实战延伸：本章低功耗休眠与唤醒恢复架构将融入 [Sys04: 联网产线 ATE 自动化工位与安全 OTA 系统](../stage2-multi-module-systems/sys04-networked-ate-station-secure-ota.md) 的产线空闲节能管理模块。
