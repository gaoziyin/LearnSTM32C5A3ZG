# 开发环境搭建、外购/自制 BOM 与统一 FCT 通信协议基线

> **定位**：本文档指导你从零搭建 **NUCLEO-C5A3ZG（STM32C5A3ZGT6）** 嵌入式固件（**C / STM32CubeC5 HAL2**）与工业自动化上位机（**C# / .NET 8+**）双端开发环境，提供清晰标注 **`[外购成品模块]`** 与 **`[自制电路/夹具]`**（含详尽自制工艺）的分级 BOM 清单，并正式定义贯穿全套 25 篇实战文档（阶段一 21 章 + 阶段二 4 套系统）的 **统一 FCT 通信协议基线（Unified FCT Protocol v1.0）**。

---

## 1. 双端软件工具链安装与配置步骤

本项目严格采用工业产线最稳健的双端技术栈：
- **下位机单片机固件（MCU FW）**：**C 语言（STM32CubeC5 HAL2 / LL + LPDMA）** —— 实时性极高、贴近硬件寄存器；
- **PC 上位机与产线 ATE 测试软件（Host PC）**：**C# / .NET 8+（兼容 .NET 8 / 9 / 10）** —— 原生强类型、异步高并发（`async/await`）、`Span<byte>` 零拷贝二进制解析，轻松从控制台自动化测试工具演进为 WPF / Avalonia 产线 GUI 客户端或 ASP.NET Core MES 服务。

### 1.1 核心软件清单

| 角色 | 软件名称 | 推荐版本 | 核心作用 | 获取渠道 |
| :--- | :--- | :--- | :--- | :--- |
| **MCU 固件开发** | **STM32CubeIDE**（或 VS Code + STM32Cube 插件） | 最新正式版（支持 STM32C5） | 集成 `arm-none-eabi-gcc` 编译链、SWD 单步调试与 Live Expressions 实时变量监视 | ST 官网搜索 `STM32CubeIDE` |
| **MCU 图形配置** | **STM32CubeMX2** | 最新版（支持 STM32C5A3ZGT6） | 引脚复用分配、144 MHz 时钟树配置、LPDMA/外设初始化与 **HAL2** 工程代码生成 | ST 官网搜索 `STM32CubeMX` |
| **MCU 驱动包** | **STM32CubeC5 MCU Package** | 最新版 | STM32C5 原生 **HAL2 / LL** 驱动、板级 BSP 与 FreeRTOS/LwIP/USB 示例 | CubeMX2 内置管理器或 `github.com/STMicroelectronics/STM32CubeC5` |
| **烧录与产线工具** | **STM32CubeProgrammer** | 最新正式版 | STLINK-V3EC 固件升级、Flash 擦写、Option Bytes（RDP/生命周期）与产线 CLI 批量烧录 | ST 官网搜索 `STM32CubeProg` |
| **上位机 SDK** | **.NET 8 SDK**（或 .NET 10 LTS） | `.NET 8.0+` | 编译运行全书所有 C# 上位机控制程序、自动化测试引擎与模拟 MES 服务 | `dotnet.microsoft.com` |
| **上位机 IDE** | **Visual Studio 2022 Community** 或 **VS Code + C# Dev Kit** | 最新版 | 编写、断点调试与发布单文件 Windows/Linux 上位机 `.exe` | 微软官网免费获取 |
| **抓包与辅助工具** | Tera Term / SSCOM + Wireshark + Saleae Logic 2 / PulseView | 最新版 | 人工串口调试 SCPI 指令、以太网抓包、逻辑分析仪协议解码 | 开源/免费 |

### 1.2 分步搭建流程

1. **安装 ST-LINK 驱动并升级 STLINK-V3EC 固件**：
   - 使用一根**支持数据传输的 USB Type-C 线**，将 PC 连接到 NUCLEO-C5A3ZG 的 **`CN1`（ST-LINK 接口）**。
   - 打开 Windows 设备管理器，确认同时识别到 `STM32 STLink` 与 `STMicroelectronics STLink Virtual COM Port (COMx)`。
   - 打开 **STM32CubeProgrammer** → 右侧点击 **Firmware upgrade** → **Open in update mode** → **Upgrade**，确保 STLINK-V3EC 固件支持 STM32C5 系列。
2. **安装 STM32CubeC5 固件包**：
   - 打开 **STM32CubeMX2** → `Manage Embedded Software Packages` → 安装最新 **STM32CubeC5**，确认可检索到 **`NUCLEO-C5A3ZG`** 与 **`STM32C5A3ZGT6`**。
3. **初始化全书通用 C# / .NET 8+ 上位机工程**：
   ```powershell
   # 验证 .NET SDK 已安装（8.0 或更高版本）
   dotnet --version

   # 创建全书共享的上位机控制台工程（各章测试脚本均基于此模板）
   mkdir FctHostRunner
   cd FctHostRunner
   dotnet new console -n FctHostRunner --framework net8.0
   cd FctHostRunner

   # 安装串口通信与 USB HID 常用 NuGet 包
   dotnet add package System.IO.Ports
   dotnet add package HidSharp
   ```
   > **说明**：`TcpClient`、`HttpClient`、`HttpListener`、`System.Text.Json`、`System.Buffers.Binary.BinaryPrimitives`、`System.Security.Cryptography` 均内置于 `.NET 8+` 标准运行时，**无需额外安装任何 NuGet 包**。

---

## 2. STM32CubeC5 HAL2（HAL-on-LL）编码规范速查

**STM32C5** 原生采用 ST 新一代 **HAL2（HAL-on-LL）** 架构，直接构建在 LL 寄存器内联函数之上，代码体积更小、执行更快，且全面符合 MISRA C:2012。

### 2.1 HAL2 与经典 HAL1 关键差异对照表

| 特性维度 | 经典 STM32 HAL (HAL1) | STM32CubeC5 **HAL2** | 本项目 MCU 固件约定 |
| :--- | :--- | :--- | :--- |
| **头文件** | `stm32f4xx_hal.h` | `stm32c5xx_hal.h`（及分模块 `stm32c5xx_hal_<ppp>.h`） | 统一 `#include "stm32c5xx_hal.h"` |
| **API 函数命名** | `HAL_<PPP>_<Action>()` | 保持 `HAL_<PPP>_<Action>()`，新增批量/高频接口如 `HAL_GPIO_WriteMultipleStatePin()` | 全部章节使用标准 `HAL_<PPP>_*` 与 `LL_<PPP>_*` |
| **配置结构体/枚举命名** | `GPIO_InitTypeDef` / `UART_HandleTypeDef` | 小写蛇形命名，如 `hal_gpio_config_t`、`hal_gpio_mode_t`、`hal_gpio_pull_t`、`hal_uart_handle_t` | 各章代码遵循 HAL2 命名风格，精确字段以 CubeMX2 实际生成头文件为准 |
| **时钟使能模型** | 手动调用 `__HAL_RCC_GPIOA_CLK_ENABLE()` | 支持 `USE_HAL_<PPP>_CLK_ENABLE_MODEL` 配置自动/显式使能 | 建议在初始化函数中显式开启外设时钟，便于排错 |
| **DMA 驱动体系** | 传统 DMA1/DMA2 Stream/Channel | **2 × LPDMA（LPDMA1/LPDMA2，共 16 通道链表架构）** | 串口不定长收发、ADC 双缓冲扫描统一采用 LPDMA 链表/循环模式 |

### 2.2 统一板级 BSP 抽象约定

因 NUCLEO-C5A3ZG 板载三颗 LED 极性不同（`LD1/PA5` 高有效，`LD2/PG1` 和 `LD3/PG2` 低有效），全项目固件统一通过薄 BSP 层操作：

```c
/* bsp_nucleo_c5a3zg.h - 全项目统一板级宏约定 */
#define BSP_LED1_PORT   GPIOA
#define BSP_LED1_PIN    GPIO_PIN_5   /* Green, Active High */
#define BSP_LED2_PORT   GPIOG
#define BSP_LED2_PIN    GPIO_PIN_1   /* Red,   Active Low  */
#define BSP_LED3_PORT   GPIOG
#define BSP_LED3_PIN    GPIO_PIN_2   /* Blue,  Active Low  */
#define BSP_BTN1_PORT   GPIOC
#define BSP_BTN1_PIN    GPIO_PIN_13  /* Blue User Button, Active High */
```

---

## 3. 分级测试台物料清单：外购成品模块 vs 自制电路/夹具

为避免学习与制作 FCT 治具时出现“哪些该直接买现成、哪些必须自己动手焊”的困惑，全项目（本文档及全部 25 篇实战文档第 4 节）强制使用统一标签区分外部硬件来源：
- **`[外购成品模块]`**：市场上成熟量产的标准模块、传感器、收发器或测量仪表，直接采购即可省时提效（注明推荐型号/主控 IC、关键规格、参考单价与电商搜索关键词）。
- **`[自制电路/夹具]`**：无法买到完全贴合 NUCLEO-C5A3ZG 引脚或被测板（DUT）需求的保护板、载板、电子负载功率级与探针夹具，必须由工程师自行用洞洞板或 2 层 PCB 制作（均给出完整工艺参数与上电前自检方法）。

### 3.1 阶段一（Ch01–Ch21）单模块外设学习物料总表

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 适用章节 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **NUCLEO-C5A3ZG 开发板 + USB-C 数据线 ×2** | STM32C5A3ZGT6 (LQFP144)，带数据传输功能的 Type-C 线（CN1 + 用户 USB 口） | Ch01–Ch21 | 已有 / ~¥220 |
| 2 | **`[外购成品模块]`** | **面包板 + 杜邦线 + 常用元器件盒** | 830 孔面包板、1% 金属膜电阻包（100Ω~100kΩ）、电容包（100nF/1µF/10µF）、10kΩ 多圈精密电位器 ×2、轻触按键、NPN/NMOS（2N7002/AO3400/S8050）、BAT54S 钳位二极管、PESD3V3 TVS 管 | Ch01–Ch21 | ¥60 |
| 3 | **`[外购成品模块]`** | **USB-TTL 3.3V 串口模块** | CP2102N 或 FT232RL（须可切换 3.3 V 电平），关键词：`CP2102N 3.3V USB转TTL` | Ch03, Sys02 | ¥18 |
| 4 | **`[外购成品模块]`** | **EC11 正交旋转编码器模块** | 带 AB 相上拉电阻与按键，或 12 V 带 AB 霍尔编码器减速小电机；关键词：`EC11 编码器模块` | Ch05, Sys03 | ¥15 |
| 5 | **`[外购成品模块]`** | **精密电流检测运放模块** | **INA240A1/A2** 或 **INA180A1** 电流检测模块（含 50mΩ/100mΩ 采样电阻）+ **OPA2376 / LMV358** 轨到轨双运放模块（**关键：弥补 C5A3 无片内 OPAMP**）；关键词：`INA240 电流检测模块` | Ch06, Ch07, Ch08, Sys01, Sys03 | ¥35 |
| 6 | **`[外购成品模块]`** | **I2C / SMBus 常用模块套件** | 0.96 寸 SSD1306 I2C OLED + AT24C02 EEPROM + INA219/LM75 或 SHT30 模块；关键词：`SSD1306 OLED I2C`、`AT24C02 模块` | Ch10, Sys01, Sys02 | ¥30 |
| 7 | **`[外购成品模块]`** | **I3C 传感器评估模块** | ST **LSM6DSO16IS / LSM6DSV16X** 或 **LPS22DF** 评估小板（支持 I3C ENTDAA & IBI）；关键词：`LSM6DSV16X I3C 模块` | Ch11, Sys02 | ¥45 |
| 8 | **`[外购成品模块]`** | **SPI NOR Flash 模块** | W25Q64JV / W25Q128JV 模块（3.3 V，标准 SPI 排针）；关键词：`W25Q64 SPI Flash 模块` | Ch12, Sys02 | ¥10 |
| 9 | **`[外购成品模块]`** | **I2S 音频收发模块** | MAX98357A I2S 功放模块 + INMP441 I2S MEMS 麦克风模块（+ 8Ω 1W 小喇叭）；关键词：`MAX98357A`、`INMP441` | Ch13 | ¥22 |
| 10 | **`[外购成品模块]`** | **QSPI / Octal Flash 扩展模块** | W25Q128JV QSPI 扩展板，或兼容 **M.2 Key A** 的 Octal NOR Flash 模块（如 MX25LM51245G 评估卡）；关键词：`Octal SPI Flash 模块` | Ch15, Sys04 | ¥35 |
| 11 | **`[外购成品模块]`** | **FDCAN 高速收发器模块 ×2** | **TJA1051T/3** 或 **TCAN1042**（**须选 3.3 V VIO 且支持 5 Mbps CAN-FD**，勿选仅支持 1 Mbps 的老款 TJA1050）；关键词：`TJA1051T/3 CANFD 模块` | Ch17, Sys02, Sys03 | ¥28 |
| 12 | **`[外购成品模块]`** | **超五类/六类成品网线** | 1~2 米标准 RJ45 网线，直连 PC 或接入交换机/路由器 | Ch18, Sys04 | ¥10 |
| 13 | **`[自制电路/夹具]`** | **通用 FCT 防烧板保护与分压调理小板** | 见下方 **3.3.1 节自制工艺详述**（用于 Ch01–Ch08：输入限流+BAT54S 钳位、10:1 精密分压、MOSFET 继电器驱动与 RC 消抖测试回路） | Ch01–Ch08 | ~¥20（散件） |

### 3.2 阶段二（Sys01–Sys04）商用 FCT 治具与仪器物料总表

| 序号 | 来源标签 | 物料名称与推荐型号 | 关键规格 / 采购关键词 | 适用系统 | 参考单价 (CNY) |
| :---: | :--- | :--- | :--- | :--- | :---: |
| 1 | **`[外购成品模块]`** | **8 路光耦隔离继电器模块 + 模拟开关模块** | 5 V 低电平/高电平触发光耦隔离继电器板 + 2×`CD74HC4067` 16 路模拟多路复用器模块 + 工业 24V/5V 三色塔灯与有源蜂鸣器 | Sys02 | ¥75 |
| 2 | **`[外购成品模块]`** | **总线热插拔隔离/电平转换模块** | `TXS0104E` 4 路双向转换 + `PCA9517A` I2C 缓冲器 + `ADuM1201` 磁隔离 UART 模块 | Sys02 | ¥45 |
| 3 | **`[外购成品模块]`** | **三相无刷/直流电机驱动与带编码器电机套件** | DRV8313 / SimpleFOC Mini 驱动板（含 3 路独立上下桥臂或 6-PWM 输入）+ 12 V 2804/3508 无刷电机或带霍尔正交编码器直流电机 | Sys03 | ¥130 |
| 4 | **`[外购成品模块]`** | **基础测试仪表四件套** | ① 24 MHz 8 通道 USB 逻辑分析仪（¥40）<br>② 四位半万用表含 µA 档（测 `JP5` IDD，¥150）<br>③ 0~30 V / 5 A 可调恒压恒流稳压电源（¥220）<br>④ 50~100 MHz 双通道示波器（¥450~¥1500） | 全程必备/选配 | ¥410 ~ ¥1900 |
| 5 | **`[自制电路/夹具]`** | **程控电子负载功率级与高边防短路开关板** | 见下方 **3.3.2 节自制工艺详述**（IRFP250N + 铝散热片 + 12V 4 线 PWM 风扇 + 0.1Ω/5W 检流电阻 + PMOS 缓启动高边开关） | Sys01 | ~¥55（散件） |
| 6 | **`[自制电路/夹具]`** | **NUCLEO-C5A3ZG Morpho 载板与 Pogo-pin 弹簧针床测试架** | 见下方 **3.3.3 节自制工艺详述**（2 层沉金/喷锡 PCB 或双面洞洞板载板 + P75-E2 弹簧针与针套 + 亚克力/电木压合测试架） | Sys01–Sys04 | ~¥90（打样+散件） |

### 3.3 典型 `[自制电路/夹具]` 详尽制作工艺规范

> **设计原则**：凡是涉及**大电流负载、防烧板保护、探针机械接触、以及直插 NUCLEO-C5A3ZG Morpho 排针的接口转接**，市面没有现成通用模块，必须按以下工艺自制并在接入 NUCLEO-C5A3ZG 前通过上电自检。

#### 3.3.1 自制 1：通用 FCT 防烧板 IO 保护与精密分压小板（用于 Ch01–Ch08）
- **载体选择**：5×7 cm 双面喷锡玻璃纤维洞洞板（2.54 mm 间距），或使用立创 EDA 绘制 2 层 1.6 mm FR-4 PCB（免费打样）。
- **核心电路布局**：
  1. **4 路数字 IO 保护通道**：每路串联 `330 Ω / 0.25 W` 限流电阻 + `BAT54S` 双肖特基二极管（阳极接 GND，阴极接 3.3 V，中点接 MCU 侧），将外部瞬态浪涌死锁在 `-0.3 V ~ +3.6 V` 内。
  2. **2 路 10:1 精密电压分压通道**：上臂 `9.0 kΩ (0.1% 低温漂，或 9.09 kΩ 1% E96)` + 下臂 `1.0 kΩ (0.1%)`，下臂并联 `10 nF C0G/NP0` 抗混叠滤波电容 + `PESD3V3` TVS 保护，将 `0~30 V` 被测电源轨安全缩放至 `0~3.0 V` 接入 STM32 ADC。
  3. **2 路低边开关驱动通道**：`2N7002`（或 `AO3400`）NMOS，栅极串 `100 Ω`、对地并 `10 kΩ` 下拉防上电误动作，漏极接续流二极管 `1N5819` 驱动外部继电器/蜂鸣器。
- **焊接与接地工艺**：模拟分压地线集中汇接到板边单独标注的 `AGND` 排针；禁止使用廉价劣质长杜邦线走模拟地。
- **接入 NUCLEO-C5A3ZG 前自检**：先不插开发板，用可调电源向分压输入端施加 `10.00 V`，万用表实测输出端应精准等于 `1.000 V ± 1%`；再向保护输入端施加 `5.0 V`（限流 10 mA），实测 MCU 侧电压不超过 `3.60 V`，合格后方可接板。

#### 3.3.2 自制 2：程控电子负载功率级与散热模组（用于 Sys01）
- **核心器件**：`IRFP250N`（200 V / 30 A，TO-247 封装，线性区 SOA 宽裕，**切勿使用小封装开关型超低 $R_{DS(on)}$ MOSFET 跑线性恒流，极易热击穿**）+ `0.1 Ω / 5 W` 四线开尔文无感康铜/合金检流电阻 + `80×40×20 mm` 铝制散热片 + 硅胶绝缘导热垫片与塑料绝缘垫圈 + 12 V 4 线 PWM 风扇 + `NTC 10k B3950` 贴片/带线测温探头。
- **焊接与走线工艺**：
  - MOSFET 漏极（D）、源极（S）与检流电阻构成的大电流回路（最高 2.5~3 A）必须使用 **1.5 mm² 以上镀锡铜线或 PCB 顶底层双面铺铜开窗加锡**；
  - 检流电阻两端引出**独立的一对双绞微弱采样线（Kelvin Sense）**直连 `INA240` / `OPA2376`，严禁与大电流回流地共用导线！
  - MOSFET 背板（与漏极导通）固定到散热片时**必须加装导热绝缘片与绝缘粒**，锁紧后用万用表蜂鸣档确认漏极与散热片之间完全绝缘（阻值 $> 10\ \text{M}\Omega$）。
- **上电前自检**：将恒流电源调至 `5 V / 0.2 A` 限流模式接入负载端，运放控制端接地（0 V），确认漏电流 $< 1\ \text{mA}$；缓慢向运放同相端施加 `0.10 V`（对应 `1.0 A` 设定），逐步放开电源限流，观察电流平稳线性跟随且无自激振荡（若示波器见高频震荡，在运放输出与反相端补焊 `100 pF ~ 1 nF` 米勒补偿电容与栅极 `47 Ω` 电阻）。

#### 3.3.3 自制 3：NUCLEO-C5A3ZG Morpho 载板与 Pogo-pin 探针测试架（用于 Sys01–Sys04）
- **载板设计**：绘制一块 2 层 PCB（约 `100×120 mm`）作为扩展母板，布置两组 2×19 pin（2.54 mm）排母直接反扣对接 NUCLEO-C5A3ZG 的 **ST morpho** 排针（注意避开 `CN1`/`CN14`/按键与 `JP5` 区域），板载整合独立 12 V → 5 V 降压模块（专供继电器与风扇，**不抢占开发板 USB 5V**）、星形接地铜皮（`AGND`/`DGND`/`PGND` 在 12 V 入口 `0 Ω` 磁珠单点汇接）与 `KF301` 接线端子/牛角座引出至针床。
- **简易 FCT 探针架制作**：
  - 小批量 DIY 可采用 `5 mm` 透明亚克力板（或 `8 mm` 防静电电木板）+ 4 根 M4 铜柱 + 快速夹钳（`GH-301-AM` 推拉式下压夹具，约 ¥12）；
  - 按被测板（DUT）测试点坐标在底板钻孔（`P75-E2` 探针配套 `R75-3W` 针套孔径约 `1.30 mm`），垂直压入针套并插入弹簧探针（梅花头测焊盘、尖头测过孔），针套尾部用热缩管绝缘后焊接耐弯折特氟龙硅胶线引至载板端子。
- **机械与电气自检**：压合夹具空载检查所有探针下压行程一致（压缩量占总行程 `1/2 ~ 2/3` 为最佳接触压力），并用万用表逐根核对针头到载板端子的通断与相邻探针间绝无短路。

---

## 4. 统一 FCT 通信协议基线规范（Unified FCT Protocol v1.0）

为避免每一章各自发明不兼容的指令格式，同时兼顾**“初学者敲敲终端就能调通”**与**“产线 ATE 高速批量零误码通信”**两大目标，本学习路径全部 25 篇实战文档统一采用 **双模同构通信协议（SCPI 文本模式 + Binary TLV 二进制帧模式）**。

```mermaid
flowchart LR
    HOST["PC 上位机 (C# / .NET 8+ ATE 引擎 / MES 服务)"]
    subgraph TRANSPORT["统一传输承载层"]
        T1["ST-LINK VCP (LPUART1 / USART)"]
        T2["用户 USB 2.0 FS (CDC / Custom HID)"]
        T3["Ethernet (TCP Socket / HTTP)"]
        T4["工业总线 (FDCAN 经典/CAN-FD)"]
    end
    subgraph PROTO["协议解析分发层 (Protocol Dispatcher)"]
        P1["模式 A: Text/CLI (类 SCPI ASCII)"]
        P2["模式 B: Binary/TLV (0xAA55 + CRC16)"]
    end
    subgraph APP["FCT 业务与外设执行层"]
        A1["SYS / GPIO / PWM / MEAS / BUS / MEM / CAN / ETH / SEC"]
    end

    HOST <--> TRANSPORT
    TRANSPORT <--> P1
    TRANSPORT <--> P2
    P1 <--> A1
    P2 <--> A1
```

---

### 4.1 模式 A：Text / CLI 模式（类 SCPI ASCII 协议）

**适用场景**：阶段一各单模块人工终端交互调试、中低速率 C# 自动化测试脚本（VCP UART / USB CDC / TCP Socket）。

#### 1. 语法规范
- **编码与行尾**：纯 ASCII 字符，每条指令以 **`\r\n`**（CRLF）结束；解析器需兼容仅 `\n` 结尾，且命令关键字**大小写不敏感**（统一大写规范）。
- **指令结构**：`<DOMAIN>:<ACTION>[?] [ARG1] [ARG2] ...`
  - 带问号 `?` 表示**查询指令**（如 `SYS:IDN?`、`MEAS:VOLT? CH1`）；
  - 不带问号表示**设置/动作指令**（如 `GPIO:SET PA5 1`、`PWM:SET TIM1 1 20000 50.0`）。
  - 参数之间使用单个空格分隔（或兼容逗号 `,`）。
- **统一响应格式**：
  - 成功无返回值：`OK\r\n`
  - 成功带返回值：`OK <KEY=VAL 或 CSV数据>\r\n`（例如：`OK 3.302V` 或 `OK CH1=3.302,CH2=5.011`）
  - 执行失败：`ERR <HEX_CODE> <SHORT_REASON>\r\n`（例如：`ERR 0x0004 ERR_INVALID_ARG`）

#### 2. 全项目标准 SCPI 指令命名空间

| 指令域 | 标准指令示例 | 响应示例 | 主要所属章节 |
| :--- | :--- | :--- | :--- |
| **`SYS`** | `SYS:IDN?`<br>`SYS:PING?`<br>`SYS:TIME?`<br>`SYS:MODE BIN` | `OK ST,NUCLEO-C5A3ZG,FCT-FW,v1.0.0`<br>`OK PONG`<br>`OK 2026-05-01T12:00:00Z`<br>`OK SWITCH_TO_BIN` | 全章节通用、Ch03、Ch19 |
| **`GPIO`** | `GPIO:SET PA5 1`<br>`GPIO:GET? PC13`<br>`GPIO:MASK 0x00FF` | `OK`<br>`OK 1`<br>`OK` | Ch01、Ch02、Sys02 |
| **`PWM` / `TIM`** | `PWM:SET TIM1 1 20000 50.0`<br>`MEAS:FREQ? TIM2` | `OK`<br>`OK FREQ=1000.02Hz,DUTY=49.98%` | Ch04、Ch05、Sys01、Sys02、Sys03 |
| **`MEAS` / `DAC`** | `MEAS:VOLT? CH1`<br>`MEAS:CURR? CH1`<br>`DAC:SET 1 1.650`<br>`COMP:LIMIT 2.500` | `OK 3.304V`<br>`OK 0.498A`<br>`OK`<br>`OK` | Ch06、Ch07、Ch08、Ch09、Sys01、Sys03 |
| **`BUS`** | `BUS:I2C:SCAN 1`<br>`BUS:I3C:ENTDAA`<br>`BUS:SPI:ID? 2`<br>`BUS:I2S:TONE 1000` | `OK ADDR=0x3C,0x50`<br>`OK COUNT=1,DA=0x08`<br>`OK JEDEC=0xEF4017`<br>`OK THD=0.12%` | Ch10、Ch11、Ch12、Ch13、Sys02 |
| **`MEM`** | `MEM:CAL:SET GAIN1 1.0025`<br>`MEM:CAL:GET? GAIN1`<br>`MEM:XSPI:TEST?` | `OK`<br>`OK 1.0025`<br>`OK PASS,8MB,48MBPS` | Ch14、Ch15、Sys01、Sys04 |
| **`CAN`** | `CAN:SEND 1 0x123 11223344`<br>`CAN:LOOPBACK?` | `OK`<br>`OK PASS,RTT=0.42ms` | Ch17、Sys02、Sys03 |
| **`ETH`** | `ETH:STAT?`<br>`ETH:MES:PUSH SN001 PASS` | `OK LINK=UP,100M,IP=192.168.1.50`<br>`OK HTTP=200` | Ch18、Sys04 |
| **`SEC`** | `SEC:RAND? 16`<br>`SEC:SIGN? <HEX_HASH>`<br>`SEC:UID?` | `OK 9A3F...`<br>`OK SIG=3045...`<br>`OK UID=...` | Ch21、Sys04 |
| **`FCT`** | `FCT:RUN ALL`<br>`FCT:LOAD:CC 1.500`<br>`FCT:STOP` | `OK PASS,TIME=1.84s`<br>`OK CC=1.500A`<br>`OK EMERGENCY_OFF` | Sys01–Sys04 |

---

### 4.2 模式 B：Binary / TLV 高速可靠帧协议

**适用场景**：高频 ADC 波形流上传（LPDMA 双缓冲）、电机 FOC 实时遥测、FDCAN 大吞吐量测试、产线高干扰环境下的零误码自动化测试。

#### 1. 帧格式字节布局（除 SOF 外，所有多字节整数统一 **Little-Endian 小端序**）

| 偏移 (Byte) | 字段名 | 长度 (Byte) | 数值 / 说明 |
| :--- | :--- | :--- | :--- |
| `0..1` | **`SOF`** | 2 | 固定帧头同步字：**`0xAA`, `0x55`**（按字节顺序先发 `0xAA` 后发 `0x55`） |
| `2` | **`VER`** | 1 | 协议版本号，固定 **`0x01`** |
| `3` | **`FLAGS`** | 1 | 位标志：`bit0`=方向（`0`请求/`1`响应），`bit1`=需要 ACK，`bit2`=分片流（Stream），`bit3`=负载加密（SAES），`bit4..7`=保留 `0` |
| `4..5` | **`SEQ`** | 2 | 帧序号 `uint16_t`（`0~65535` 循环递增），响应帧原样回填请求帧的 `SEQ` 以便异步匹配 |
| `6..7` | **`CMD_ID`** | 2 | 命令编号 `uint16_t`（高字节表示模块域，低字节表示子指令，见下表） |
| `8..9` | **`LEN`** | 2 | `PAYLOAD` 字节长度 `uint16_t`（`0 ~ 1024`，单帧最大建议不超过 1024 B 便于静态缓冲） |
| `10..(10+LEN-1)` | **`PAYLOAD`** | `LEN` | 原始二进制结构体或 **TLV 列表**（响应帧前 2 字节固定为 `uint16_t status_code`） |
| `10+LEN..11+LEN` | **`CRC16`** | 2 | **CRC-16/CCITT-FALSE**（多项式 `0x1021`，初始值 `0xFFFF`，无反转，异或输出 `0x0000`），校验范围覆盖 **`VER` 到 `PAYLOAD` 末尾**（不含 `SOF` 与 `CRC16` 本身） |

> **TLV 子项格式（用于可扩展多参数/多通道测试结果）**：
> `[Tag: uint8_t (1B)] + [Length: uint16_t (2B, LE)] + [Value: Length Bytes]`
> 例如一次返回 3 路电压和 1 路电流，可连续拼接 4 个 TLV，上位机无需硬编码偏移即可向前兼容。

#### 2. 统一 `CMD_ID` 命名空间分配表

| `CMD_ID` 范围 | 模块域 | 典型指令示例 |
| :--- | :--- | :--- |
| `0x0000 ~ 0x00FF` | **SYS 系统控制** | `0x0001` PING、`0x0002` GET_IDN、`0x0003` GET_RTC、`0x0004` SWITCH_MODE |
| `0x0100 ~ 0x01FF` | **GPIO / EXTI / 继电器** | `0x0101` WRITE_PIN、`0x0102` READ_PIN、`0x0103` SET_RELAY_MATRIX、`0x0104` EXTI_EVENT |
| `0x0200 ~ 0x02FF` | **TIM / PWM / 测频** | `0x0201` SET_PWM、`0x0202` GET_FREQ_DUTY、`0x0203` GET_ENCODER、`0x0204` SET_LPTIM |
| `0x0300 ~ 0x03FF` | **ANALOG (ADC/DAC/COMP/CORDIC)** | `0x0301` READ_ADC_SINGLE、`0x0302` STREAM_ADC_DMA、`0x0303` SET_DAC、`0x0304` COMP_FAULT_EVENT、`0x0305` CORDIC_CALC |
| `0x0400 ~ 0x04FF` | **BUS (I2C/I3C/SPI/I2S)** | `0x0401` I2C_XFER、`0x0402` I3C_SCAN、`0x0403` SPI_XFER、`0x0404` I2S_LOOPBACK |
| `0x0500 ~ 0x05FF` | **MEM (Flash/EEPROM/XSPI)** | `0x0501` CAL_WRITE、`0x0502` CAL_READ、`0x0503` XSPI_LOG_DUMP |
| `0x0600 ~ 0x06FF` | **FDCAN / USB** | `0x0601` CAN_TX、`0x0602` CAN_RX_EVENT、`0x0603` CAN_LOOPBACK_TEST、`0x0604` USB_HID_REPORT |
| `0x0700 ~ 0x07FF` | **ETH / MES 联网** | `0x0701` ETH_STATUS、`0x0702` MES_REPORT_UPLOAD |
| `0x0800 ~ 0x08FF` | **SEC 硬件安全与 OTA** | `0x0801` GET_TRNG、`0x0802` PROVISION_KEY、`0x0803` VERIFY_ECDSA、`0x0804` OTA_CHUNK |
| `0x0900 ~ 0x09FF` | **FCT 综合任务与电机闭环** | `0x0901` FCT_SEQ_START、`0x0902` LOAD_SET_CC、`0x0903` MOTOR_SET_RPM、`0x0904` MOTOR_TELEMETRY_STREAM |

#### 3. 全局统一状态码 / 错误码表（SCPI 与 Binary 共用）

| 错误码 (Hex) | 助记符 | 含义 |
| :--- | :--- | :--- |
| `0x0000` | `OK` | 执行成功 |
| `0x0001` | `ERR_CRC` | 二进制帧 CRC16 校验失败 |
| `0x0002` | `ERR_FMT` | 帧格式/SCPI 语法错误或长度越界 |
| `0x0003` | `ERR_UNKNOWN_CMD` | 未定义的命令或 `CMD_ID` |
| `0x0004` | `ERR_INVALID_ARG` | 参数超范围（如电压 > 3.3 V、通道号非法） |
| `0x0005` | `ERR_BUSY` | 外设或 FCT 测试序列正忙 |
| `0x0006` | `ERR_TIMEOUT` | 总线应答或 DMA 传输超时 |
| `0x0101` | `ERR_HW_OCP` | 硬件过流保护触发（COMP1 急停锁存） |
| `0x0102` | `ERR_HW_OVP` | 过压保护触发 |
| `0x0103` | `ERR_HW_SHORT` | 上电前短路自检不通过（禁止给 DUT 上电） |
| `0x0201` | `ERR_BUS_NACK` | I2C/I3C 器件无应答或总线锁死 |
| `0x0202` | `ERR_CAN_BUSOFF` | FDCAN 进入 Bus-Off 状态 |
| `0x0301` | `ERR_SEC_AUTH` | 硬件签名验签（PKA/HASH）或密钥校验失败 |

---

### 4.3 跨平台参考实现代码（下位机 C + 上位机 C# / .NET 8+）

#### 1. MCU 下位机核心协议库（`fct_proto.h`）

```c
/* fct_proto.h - 统一 FCT Binary/TLV 帧定义与 CRC16-CCITT (MCU C 语言端) */
#ifndef FCT_PROTO_H
#define FCT_PROTO_H

#include <stdint.h>
#include <stddef.h>

#define FCT_SOF_0          0xAAU
#define FCT_SOF_1          0x55U
#define FCT_PROTO_VER      0x01U
#define FCT_FLAG_RESP      (1U << 0)
#define FCT_FLAG_ACK_REQ   (1U << 1)
#define FCT_FLAG_STREAM    (1U << 2)
#define FCT_MAX_PAYLOAD    1024U

typedef struct __attribute__((packed)) {
    uint8_t  sof0;      /* 0xAA */
    uint8_t  sof1;      /* 0x55 */
    uint8_t  ver;       /* 0x01 */
    uint8_t  flags;
    uint16_t seq;       /* Little-Endian */
    uint16_t cmd_id;    /* Little-Endian */
    uint16_t len;       /* Payload length */
} fct_frame_hdr_t;

/* 标准 CRC-16/CCITT-FALSE (poly=0x1021, init=0xFFFF) */
static inline uint16_t fct_crc16_ccitt(const uint8_t *data, size_t len)
{
    uint16_t crc = 0xFFFFU;
    for (size_t i = 0; i < len; i++) {
        crc ^= ((uint16_t)data[i] << 8);
        for (uint8_t b = 0; b < 8; b++) {
            crc = (crc & 0x8000U) ? (uint16_t)((crc << 1) ^ 0x1021U) : (uint16_t)(crc << 1);
        }
    }
    return crc;
}

/* 打包响应帧，返回总字节数（0 表示缓冲区不足） */
static inline size_t fct_pack_frame(uint8_t *out_buf, size_t buf_cap,
                                    uint8_t flags, uint16_t seq, uint16_t cmd_id,
                                    const uint8_t *payload, uint16_t len)
{
    size_t total = sizeof(fct_frame_hdr_t) + len + 2U;
    if (total > buf_cap || len > FCT_MAX_PAYLOAD) {
        return 0U;
    }
    fct_frame_hdr_t *hdr = (fct_frame_hdr_t *)out_buf;
    hdr->sof0   = FCT_SOF_0;
    hdr->sof1   = FCT_SOF_1;
    hdr->ver    = FCT_PROTO_VER;
    hdr->flags  = flags;
    hdr->seq    = seq;
    hdr->cmd_id = cmd_id;
    hdr->len    = len;

    for (uint16_t i = 0; i < len; i++) {
        out_buf[sizeof(fct_frame_hdr_t) + i] = payload[i];
    }
    /* CRC 校验范围：从 ver 到 payload 末尾 */
    uint16_t crc = fct_crc16_ccitt(&out_buf[2], (sizeof(fct_frame_hdr_t) - 2U) + len);
    out_buf[sizeof(fct_frame_hdr_t) + len]     = (uint8_t)(crc & 0xFFU);
    out_buf[sizeof(fct_frame_hdr_t) + len + 1] = (uint8_t)(crc >> 8);
    return total;
}

#endif /* FCT_PROTO_H */
```

#### 2. PC 上位机通用 C# / .NET 8+ 协议客户端（`FctClient.cs`）

后续全部 25 篇实战文档第 6 节的上位机测试程序均以此公共客户端类为基础构建：

```csharp
// FctClient.cs - 统一 FCT 上位机通信客户端 (.NET 8+, 支持 SCPI + Binary TLV)
using System.Buffers.Binary;
using System.IO.Ports;
using System.Text;

namespace FctHost;

public sealed record FctBinaryResponse(ushort StatusCode, byte[] Body);

public sealed class FctClient : IDisposable
{
    private const byte Sof0 = 0xAA;
    private const byte Sof1 = 0x55;
    private const byte ProtoVer = 0x01;
    private const int HeaderSize = 10;

    private readonly SerialPort _port;
    private ushort _seq;

    public FctClient(string portName, int baudRate = 115200, int timeoutMs = 1000)
    {
        _port = new SerialPort(portName, baudRate, Parity.None, 8, StopBits.One)
        {
            Encoding = Encoding.ASCII,
            NewLine = "\r\n",
            ReadTimeout = timeoutMs,
            WriteTimeout = timeoutMs
        };
        _port.Open();
    }

    /// <summary>CRC-16/CCITT-FALSE (poly=0x1021, init=0xFFFF)</summary>
    public static ushort ComputeCrc16Ccitt(ReadOnlySpan<byte> data)
    {
        ushort crc = 0xFFFF;
        foreach (byte b in data)
        {
            crc ^= (ushort)(b << 8);
            for (int bit = 0; bit < 8; bit++)
            {
                crc = (crc & 0x8000) != 0
                    ? (ushort)((crc << 1) ^ 0x1021)
                    : (ushort)(crc << 1);
            }
        }
        return crc;
    }

    /// <summary>发送类 SCPI 文本指令并返回去除换行的单行响应</summary>
    public string SendScpi(string command)
    {
        _port.DiscardInBuffer();
        _port.WriteLine(command.Trim());
        return _port.ReadLine().Trim();
    }

    /// <summary>异步发送类 SCPI 文本指令</summary>
    public Task<string> SendScpiAsync(string command, CancellationToken ct = default) =>
        Task.Run(() =>
        {
            ct.ThrowIfCancellationRequested();
            return SendScpi(command);
        }, ct);

    /// <summary>发送 Binary/TLV 请求帧并完成帧头、序号与 CRC16 校验</summary>
    public FctBinaryResponse SendBinary(ushort cmdId, ReadOnlySpan<byte> payload = default, byte flags = 0x02)
    {
        if (payload.Length > 1024)
            throw new ArgumentOutOfRangeException(nameof(payload), "单帧负载不可超过 1024 字节");

        ushort seq = ++_seq;
        byte[] frame = new byte[HeaderSize + payload.Length + 2];
        frame[0] = Sof0;
        frame[1] = Sof1;
        frame[2] = ProtoVer;
        frame[3] = flags;
        BinaryPrimitives.WriteUInt16LittleEndian(frame.AsSpan(4, 2), seq);
        BinaryPrimitives.WriteUInt16LittleEndian(frame.AsSpan(6, 2), cmdId);
        BinaryPrimitives.WriteUInt16LittleEndian(frame.AsSpan(8, 2), (ushort)payload.Length);
        payload.CopyTo(frame.AsSpan(HeaderSize));

        ushort txCrc = ComputeCrc16Ccitt(frame.AsSpan(2, HeaderSize - 2 + payload.Length));
        BinaryPrimitives.WriteUInt16LittleEndian(frame.AsSpan(HeaderSize + payload.Length, 2), txCrc);

        _port.DiscardInBuffer();
        _port.Write(frame, 0, frame.Length);

        // 读取固定 10 字节帧头
        byte[] rxHdr = ReadExact(HeaderSize);
        if (rxHdr[0] != Sof0 || rxHdr[1] != Sof1 || rxHdr[2] != ProtoVer)
            throw new InvalidDataException($"无效响应帧头: {Convert.ToHexString(rxHdr)}");

        ushort rxSeq = BinaryPrimitives.ReadUInt16LittleEndian(rxHdr.AsSpan(4, 2));
        ushort rxLen = BinaryPrimitives.ReadUInt16LittleEndian(rxHdr.AsSpan(8, 2));
        if (rxLen > 1024)
            throw new InvalidDataException($"响应负载长度越界: {rxLen}");

        byte[] rxRest = ReadExact(rxLen + 2);
        byte[] crcBuf = new byte[(HeaderSize - 2) + rxLen];
        rxHdr.AsSpan(2).CopyTo(crcBuf);
        rxRest.AsSpan(0, rxLen).CopyTo(crcBuf.AsSpan(HeaderSize - 2));

        ushort expectedCrc = ComputeCrc16Ccitt(crcBuf);
        ushort actualCrc = BinaryPrimitives.ReadUInt16LittleEndian(rxRest.AsSpan(rxLen, 2));
        if (expectedCrc != actualCrc)
            throw new InvalidDataException($"CRC16 校验失败: 期望 0x{expectedCrc:X4}, 实测 0x{actualCrc:X4}");
        if (rxSeq != seq)
            throw new InvalidDataException($"帧序号不匹配: 期望 {seq}, 收到 {rxSeq}");

        ushort status = rxLen >= 2
            ? BinaryPrimitives.ReadUInt16LittleEndian(rxRest.AsSpan(0, 2))
            : (ushort)0xFFFF;
        byte[] body = rxLen > 2 ? rxRest.AsSpan(2, rxLen - 2).ToArray() : Array.Empty<byte>();
        return new FctBinaryResponse(status, body);
    }

    public Task<FctBinaryResponse> SendBinaryAsync(
        ushort cmdId, byte[]? payload = null, byte flags = 0x02, CancellationToken ct = default) =>
        Task.Run(() =>
        {
            ct.ThrowIfCancellationRequested();
            return SendBinary(cmdId, payload is null ? ReadOnlySpan<byte>.Empty : payload, flags);
        }, ct);

    private byte[] ReadExact(int count)
    {
        byte[] buffer = new byte[count];
        int offset = 0;
        while (offset < count)
        {
            int n = _port.Read(buffer, offset, count - offset);
            if (n <= 0)
                throw new TimeoutException("串口读取提前结束");
            offset += n;
        }
        return buffer;
    }

    public void Dispose()
    {
        if (_port.IsOpen) _port.Close();
        _port.Dispose();
    }
}
```

#### 3. 快速冒烟测试入口（`Program.cs`）

```csharp
// Program.cs - 5 秒验证串口连通与 SCPI 指令交互
using FctHost;

string comPort = args.Length > 0 ? args[0] : "COM3"; // 请改为设备管理器中的实际端口号
using var client = new FctClient(comPort, 115200);

Console.WriteLine($"IDN  -> {client.SendScpi("SYS:IDN?")}");
Console.WriteLine($"PING -> {client.SendScpi("SYS:PING?")}");
```

---

## 5. 环境验证冒烟测试清单

在进入 [第 1 章：GPIO 基础输入输出、板载 LED 与按键](../stage1-single-modules/ch01-gpio-led-button.md) 之前，请逐项勾选以下 5 项环境自检，全部通过即表示双端软硬件基座完全就绪：

- [ ] **硬件连接**：USB Type-C 接入 `CN1`（ST-LINK），主板电源指示灯常亮，`JP5`（IDD）跳线帽处于默认短接状态。
- [ ] **驱动识别**：PC 设备管理器正常识别 `STM32 STLink` 与 `STLink Virtual COM Port (COMx)`，无黄色感叹号。
- [ ] **烧录连通**：STM32CubeProgrammer 点击 **Connect** 能正确读出 `STM32C5A3ZG` 芯片 ID、1 MB Flash 大小与 `STLINK-V3EC` 版本。
- [ ] **MCU 工具链就绪**：STM32CubeMX2 已安装 `STM32CubeC5` 固件包，能够新建 `NUCLEO-C5A3ZG` 工程并在 STM32CubeIDE 中零报错编译通过。
- [ ] **C# / .NET 8+ 上位机就绪**：在 `FctHostRunner` 目录运行 `dotnet build` 零警告通过，并成功引用 `System.IO.Ports`。
