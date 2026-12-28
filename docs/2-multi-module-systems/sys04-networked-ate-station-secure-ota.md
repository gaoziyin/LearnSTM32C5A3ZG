# 阶段二实战系统 4：网络化产线 ATE 测试工作站与硬件安全密钥灌装/固件管理系统

> **系统定位**：当电子制造从“手工作坊小批量”迈向“规模化工厂量产（数万~数十万片/年）”时，单机串口治具会遭遇三大瓶颈：**① 数据孤岛**（人工拷 CSV 易造假漏传，无法与工厂 MES/ERP 实时联动拦截不良品）；**② 产线断网停线风险**（工厂内网抖动时测试机不能丢数据）；**③ 抄板盗版与固件篡改风险**（核心产品发往代工厂贴片烧录，如何防止黑工厂多烧 5000 片偷卖或逆向提取固件？）。
> 本系统充分释放 **NUCLEO-C5A3ZG（STM32C5A3ZGT6）** 的旗舰联网与硬件加密特性，协同 **10/100M Ethernet MAC（RMII + 板载 LAN8742A + `CN14`）+ LwIP TCP/HTTP MES 客户端、XSPI（Octo-SPI，M.2 Key A 插槽）外扩高速离线缓存 Flash、RTC（32.768 kHz LSE）SNTP 精准时间戳、硬件安全子系统（SAES 抗 DPA 加密 / PKA 非对称签名 / HASH SHA-256 / TRNG / HUK / 1 MB 双 Bank Flash 安全 OTA）、低功耗待机（含 PHY 断电管理）及 IWDG/WWDG 高可用守护**，打造面向现代电子工厂的**工业级网络化 ATE 与安全量产工作站**。
>
> **硬件架构严格核实声明**：依据 **DS15137 / RM0522 / UM3616** 与 [00-硬件参考手册](../00-hardware-and-environment/00-nucleo-c5a3zg-hardware-reference.md)、[01-工具链、外购/自制 BOM 与统一 FCT 协议基线](../00-hardware-and-environment/01-toolchain-and-testbench-setup.md)：
> 1. STM32C5A3ZGT6 **无 Arm TrustZone（无 `TZEN`）**，其企业级防抄板与密钥隔离完全依靠**片内独立硬件安全引擎（抗 DPA 侧信道攻击的 `SAES`、`PKA`、`HASH`、`TRNG`、硬件唯一密钥 `HUK`、4.5 KB OTP 以及 OEMiRoT / 读保护生命周期机制）**实现；
> 2. 启用板载 **Ethernet RMII** 将固定占用 **`PA1, PA2, PA7, PC1, PC4, PC5, PB13, PG11, PG13`** 共 9 根引脚；其中 **`PA2 (ETH_MDIO)` 与默认 ST-LINK VCP (`LPUART1`) 存在冲突**！因此本系统明确采用 **独立用户 USB Type-C (`PA11/PA12`, USB CDC)** 作为本地工程维护与扫码口，以太网 `CN14` 专责工厂 MES 联网，彻底消除引脚冲突。下位机固件采用 **C (STM32CubeC5 HAL2)**，工厂端模拟 MES 与安全配额服务采用 **C# / .NET 8+**。
>
> **前置单模块学习依赖（Stage 1）**：[Ch14 双 Bank Flash 与 OTP](../stage1-single-modules/ch14-internal-flash-eeprom-otp.md) · [Ch15 XSPI 与 M.2 接口](../stage1-single-modules/ch15-xspi-octospi-m2.md) · [Ch16 USB CDC 本地终端](../stage1-single-modules/ch16-usb-fs-cdc-hid.md) · [Ch18 以太网 RMII 与 HTTP MES](../stage1-single-modules/ch18-ethernet-rmii-tcp-http.md) · [Ch19 RTC 与双看门狗](../stage1-single-modules/ch19-rtc-and-watchdogs.md) · [Ch20 低功耗与 JP5 测流](../stage1-single-modules/ch20-low-power-modes-idd.md) · [Ch21 硬件安全加密与防抄板](../stage1-single-modules/ch21-hardware-crypto-security.md)。

---

## 1. 设计概念（Design Concepts）

### 1.1 “边缘缓存 + MES 闭环 + 芯片级防抄板”工业 ATE 架构

本系统同时具备两大核心工业能力：**高可靠网络化产线测试工作站（Networked ATE）** 与 **防盗版产线安全密钥灌装器（Secure Key Provisioning & Signed Dual-Bank OTA）**：

1. **永不丢数据的“边端同步（Store-and-Forward）”机制**：
   - 测试工位通过板载 `CN14` 100 Mbps 以太网接入工厂内网，上电后自动通过 **DHCP + SNTP** 校准内置 **`RTC`（32.768 kHz LSE）**，保证每条测试日志具备毫秒/秒级统一绝对时间戳。
   - 测试完成后优先通过 **LwIP HTTP POST JSON** 实时上报工厂 MES（携带 SN、工位号、测试明细、RTC 时间戳与 SHA-256 摘要）；一旦工厂交换机重启或 MES 维护断网，系统**无缝降级为离线模式**，将测试序列脚本与未上传的 JSON/CSV 记录安全写入 **M.2 Key A 插槽上的 `XSPI` 外扩 NOR Flash（例如 16 MB Octal/Quad Flash）环形日志区**；待心跳检测到网络恢复后，后台低优先级任务自动按序补传（断网续传），保障产线 0 秒停线。
2. **防黑工厂抄板的“一机一密”安全灌装与验签流水线**：
   - **硬件根信任**：利用 STM32C5A3 片内 **`TRNG`** 生成真随机数作为挑战值（Challenge）与会话密钥；利用抗 DPA 侧信道攻击的 **`SAES`（配合硬件不可读出的 `HUK`）** 加密保存产线根签名密钥或灌装凭证，杜绝物理探针偷取。
   - **产线授权与配额管控**：MES 服务器按订单配额下发签名授权令牌 → ATE 工作站使用 **`PKA`（ECDSA P-256）+ `HASH`（SHA-256）** 核验 MES 合法性 → 读取被测板（DUT）的 96-bit 芯片唯一 ID（UID）→ 协同生成该片 DUT 专属的**设备身份证书（Device Certificate）与加密配置密钥**，经安全串口/SWD 灌入 DUT 的 OTP/受保护 Flash 区。即使代工厂偷复制 100% 相同的 PCB 与固件，没有经过 MES 授权的合法数字证书，云端或产品开机自检会立即拒服，彻底粉碎盗版抄板产业链。
3. **1 MB 双 Bank Flash 无缝安全 OTA 升级**：
   - 利用 STM32C5A3 原生 **1 MB 双 Bank Flash（Bank 1 = 512 KB, Bank 2 = 512 KB，带硬件 ECC 与 Read-While-Write 能力）**，ATE 站点本身支持从工厂内网服务器远程拉取新版本测试固件写入非活动 Bank，由硬件 `HASH` + `PKA` 验证 ECDSA 固件签名通过后，切换启动 Bank 复位生效；若新固件启动后 30 秒内未收到 `WWDG/IWDG` 确认提交标志，自动回滚至旧 Bank，实现产线“零变砖”远程运维。
4. **班后节能低功耗与 7×24 小时看门狗守护**：
   - 产线换班或 15 分钟无测试请求时，系统可进入 **Stop 低功耗待机模式**（通过 MDIO 寄存器将 **`LAN8742A` 置入 Power-Down 模式**，并由 `RTC` 定时唤醒或按键/串口事件唤醒；在 `JP5` IDD 跳线处实测即可验收微安级待机电流），同时 `IWDG` 与任务健康监控器确保全天候高可用运行。

### 1.2 无冲突多模块资源分配矩阵

| 资源类别 | 实例 / 通道 | 分配功能 | 冲突检查与仲裁要点 |
| :--- | :--- | :--- | :--- |
| **以太网 MAC** | `ETH` (RMII + 专用 DMA) | 10/100M 工厂内网连接（LwIP TCP/HTTP/SNTP） | 独占 **已核实 9 根 RMII 脚**：`PA1, PA2, PA7, PC1, PC4, PC5, PB13, PG11, PG13`（避开 `PA2` VCP！） |
| **外部高速存储** | `XSPI1` (M.2 Key A 插槽) | 外扩 16 MB QSPI/Octal Flash（存放离线测试序列 + 断网日志环形队列 + OTA 镜像缓存） | 使用 `LPDMA1_CH0` 加速大块日志搬运；支持 XIP 内存映射只读查表 |
| **硬件安全引擎** | `SAES` + `PKA` + `HASH` + `TRNG` + `HUK` | MES 通信认证、DUT 证书签发、OTA 固件 ECDSA-P256 + SHA-256 验签 | 纯片内总线外设，零外部引脚占用；`SAES` 防功耗差分攻击（DPA） |
| **双 Bank 主 Flash** | Bank 1 (512 KB) / Bank 2 (512 KB) | 活动运行区 + 安全 OTA 备份区 | 支持 Read-While-Write，下载 OTA 时不阻塞以太网和当前测试 |
| **本地交互接口** | `USB_FS` (`PA11/PA12`) | 本地工程师维护终端 / USB 扫码枪接入（CDC） | **替代被 `PA2` 占用的默认 VCP**，与以太网零冲突 |
| **被测板灌装口** | `USART3` (`PD8/PD9`) + `GPIOD` | 向 DUT 下发挑战-应答认证指令与加密证书灌装 | 使用 `LPDMA2_CH0/CH1`，独立于以太网与 USB |
| **精准时钟源** | `RTC` (板载 32.768 kHz LSE `PC14/15`) | 亚秒级测试时间戳、SNTP 同步、闲时休眠定时唤醒 | 断电可由 VBAT 保持走时 |
| **高可用守护** | `IWDG` + `WWDG` | 双看门狗防协议栈死锁、OTA 失败自动回滚保护 | 配合 FreeRTOS 任务心跳位图（Watchdog Task）统一喂狗 |
| **人机与状态** | `LD1(PA5)` / `LD2(PG1)` / `LD3(PG2)` + `B1(PC13)` | `LD1` 联网正常、`LD2` 故障/验签失败、`LD3` 数据同步中 | 避开 `SPI1`；严格遵守 `LD2/LD3` 低有效极性 |

### 1.3 FreeRTOS 任务与 NVIC 优先级架构

| 优先级 | 线程 / 中断 | 栈空间 (SRAM 256 KB) | 核心职责 |
| :---: | :--- | :---: | :--- |
| **ISR 1** | `ETH_IRQn` | — | 接收以太网 DMA 描述符并唤醒 LwIP `tcpip_thread` |
| **ISR 2** | `PKA_IRQn` / `SAES_IRQn` / `HASH_IRQn` | — | 硬件加解密完成信号量释放（避免 CPU 死等 15 ms 的 ECC 运算） |
| **ISR 3** | `USART3_IRQn` / `USB_IRQn` | — | DUT 灌装串口与本地维护 USB CDC 收发 |
| **Task P4** | `Task_NetLwIP_MES` | 8 KB | 运行 LwIP 协议栈、SNTP 对时、HTTP POST 实时上传与 OTA 分片拉取 |
| **Task P3** | `Task_AteSecProvision` | 6 KB | 执行 DUT FCT 汇总、调用 `TRNG/HASH/PKA/SAES` 完成一机一密灌装与验签 |
| **Task P2** | `Task_XspiOfflineSync` | 4 KB | 管理 `XSPI` Flash 离线日志环形队列，网络恢复后自动补传 MES |
| **Task P1** | `Task_HealthPowerMgr` | 2 KB | 收集各任务心跳位图喂 `IWDG`，闲时控制 `LAN8742A` Power-Down 进入低功耗 |

---

## 2. 使用场景（Use Cases）

1. **EMS 大批量 SMT 产线全自动 MES 联动测试**：
   - 操作员扫描 PCBA 二维码 → ATE 站点通过以太网向 MES 发送 `GET /api/v1/check_route?sn=XXX`（**防跳站检查**：确认前道 AOI/ICT 已 PASS，未过前站的板子直接拒绝测试） → 执行功能测试 → 测试通过后由 `PKA/TRNG` 为该片板子灌装唯一加密身份证书 → `POST /api/v1/upload_result` 实时回传 MES 绑定 SN 与证书指纹，全过程零人工介入，杜绝不良品混入出货箱。
2. **防代工厂偷产抄板（配额制安全授权量产）**：
   - 品牌方给代工厂下达 10,000 片订单，并在 MES 云端仅签发 10,000 个加密灌装额度。每灌装 1 片，ATE 站点必须联网校验配额并消耗 1 个唯一签名凭证（或在断网授权包模式下受 `XSPI` 加密配额计数器严格限制，耗尽即锁死），彻底杜绝代工厂私自多生产“白牌尾货”。
3. **跨车间 50 台测试机一键安全 OTA 升级**：
   - 当被测产品发布新版 FCT 测试项或修复协议 Bug 时，工艺工程师只需将带 ECDSA 签名的固件包上传至工厂内网文件服务器，所有 NUCLEO-C5A3ZG ATE 站点自动完成校验、双 Bank 后台写入与平滑切换，告别拿着 U 盘逐台拆机烧录的噩梦。

---

## 3. 原理图（Schematic）

### 3.1 网络化 ATE 与硬件安全灌装系统架构图

```mermaid
flowchart TB
    subgraph FACTORY["工厂内网与 MES / 安全密钥服务器"]
        MES["工厂 MES 系统 (HTTP JSON / 防跳站 / 报表追溯)"]
        KMS["安全密钥与 OTA 签名服务器 (ECDSA-P256 / 生产配额)"]
        NTP["内网 SNTP 时间服务器"]
    end

    subgraph ATE["NUCLEO-C5A3ZG 网络化 ATE 工作站 (STM32C5A3ZGT6)"]
        ETH["10/100M Ethernet RMII + LAN8742A + CN14"]
        LWIP["LwIP TCP/IP + HTTP Client + SNTP"]
        XSPI["XSPI (M.2 Key A) 外扩 16MB NOR Flash 离线缓存"]
        RTC["RTC (32.768kHz LSE) 精准时间戳"]
        SEC["片内硬件安全引擎 (SAES / PKA / HASH / TRNG / HUK)"]
        OTA["1MB 双 Bank Flash 安全 OTA 管理器"]
        PWR["低功耗待机控制器 + IWDG/WWDG 高可用守护"]
        IFACE["USART3 (DUT 灌装口) + USB CDC (本地维护/扫码)"]
    end

    subgraph LINE["被测产品产线工位"]
        DUT["待测电子产品 (DUT: 唯一 UID + 安全证书区)"]
        SCAN["条码扫描枪 / 本地调试终端"]
    end

    MES <-->|"100M 以太网 (RJ45 CN14)"| ETH
    KMS <-->|"签名配额与 OTA 固件包"| ETH
    NTP -->|"UDP 123 对时"| ETH

    ETH <--> LWIP
    LWIP <--> XSPI
    LWIP --> RTC
    LWIP <--> SEC
    LWIP <--> OTA
    SEC <--> OTA
    SEC <--> IFACE
    RTC --> PWR
    IFACE <-->|"挑战-应答 & 证书灌装"| DUT
    SCAN <-->|"USB Type-C CDC"| IFACE
```

### 3.2 产线防跳站 → 一机一密灌装 → 断网续传交互时序图

```mermaid
sequenceDiagram
    participant MES as 工厂 MES / KMS 服务器
    participant ATE as NUCLEO-C5A3ZG ATE 站点
    participant XSPI as XSPI 外扩 Flash 缓存
    participant DUT as 待测板 (DUT)

    ATE->>MES: HTTP GET /api/v1/route?sn=SN26040088 (防跳站检查)
    MES-->>ATE: 200 OK {allowed: true, quota_token: "..."}
    ATE->>ATE: 硬件 PKA + HASH 验签 quota_token 合法性
    ATE->>DUT: 请求 DUT 96-bit 硬件 UID 并执行功能测试
    DUT-->>ATE: 返回 UID + 测试数据
    ATE->>ATE: TRNG 生成随机数 + SAES(HUK)/PKA 生成 DUT 唯一证书
    ATE->>DUT: 灌装设备唯一证书并执行挑战-应答复核
    DUT-->>ATE: 返回有效签名应答 (PASS)
    ATE->>ATE: 读取 RTC 精准时间戳并组装 JSON 测试记录
    alt 工厂网络正常
        ATE->>MES: HTTP POST /api/v1/fct_report (JSON + SHA-256)
        MES-->>ATE: 200 OK {saved: true}
    else 工厂网络中断 (降级边端容灾)
        ATE->>XSPI: 顺序写入离线环形日志扇区 (带 CRC32)
        Note over ATE,XSPI: 产线继续测试不停线; 网络恢复后后台任务自动补传并标记已同步
    end
```

---

## 4. 电路图（Circuit Diagram）

### 4.1 产线联网、M.2 XSPI 扩展与安全灌装隔离接口（ASCII 原理图）

```text
================================================================================
模块 A: 板载 Ethernet RMII (LAN8742A-CZ-TR + CN14) 固定物理连接参考
================================================================================
  STM32C5A3ZGT6 (已核实 9 根 RMII 引脚, 切勿复作他用!)      LAN8742A-CZ-TR (板载)
  PA1  (ETH_REF_CLK) ◄──────────────────────────────────── REF_CLK (50 MHz)
  PA2  (ETH_MDIO)    ◄───────────────────────────────────► MDIO  (注: 与默认 VCP 冲突!)
  PC1  (ETH_MDC)     ────────────────────────────────────► MDC
  PA7  (ETH_CRS_DV)  ◄──────────────────────────────────── CRS_DV
  PC4  (ETH_RXD0)    ◄──────────────────────────────────── RXD0
  PC5  (ETH_RXD1)    ◄──────────────────────────────────── RXD1
  PG11 (ETH_TX_EN)   ────────────────────────────────────► TXEN
  PG13 (ETH_TXD0)    ────────────────────────────────────► TXD0
  PB13 (ETH_TXD1)    ────────────────────────────────────► TXD1
                                                           └──► 集成网络变压器 + CN14 RJ45

================================================================================
模块 B: 板载 M.2 Key A (XSPI / Octo-SPI) 外扩高速日志 Flash 与 DUT 安全隔离口
================================================================================
  STM32C5A3 XSPI1 ──► [板载 M.2 Key A 插槽] ──► 外扩 16MB Octal/Quad NOR Flash (如 MX25LM51245G / W25Q128JV)
                       * 直接插接兼容卡, 走线等长短距, 最高支持 100MHz+ 高速读写!
                       * 具体 M.2 针脚映射 [请以官方 UM3616 原理图核对]

  DUT 安全灌装电气隔离口 (防产线接地环路干扰损坏工位主机):
  STM32C5A3                         ADuM1201 (2.5kV 数字隔离器)         DUT 灌装口
  PD8 (USART3_TX) ─────────────────► VIA         VOA ──[220Ω]──► DUT_RX (带 PESD3V3 保护)
  PD9 (USART3_RX) ◄───────────────── VOB         VIB ◄─[220Ω]─── DUT_TX
  3V3_ATE / GND_ATE ───────────────► VDD1/GND1   VDD2/GND2 ◄──── DUT_3V3 / DUT_GND

================================================================================
模块 C: 低功耗待机 IDD 电流验收接法 (板载 JP5)
================================================================================
  3V3_BOARD ──[JP5 Pin1]──► (拔掉跳线帽, 串入四位半万用表 µA/mA 档) ──►[JP5 Pin2]──► VDD_MCU
  * 关键步骤: 进入 Stop 休眠前必须通过 ETH MDIO 向 LAN8742A 寄存器 0 (BCR) 写入 bit11=1
    (Power-Down), 否则板载 PHY 静态功耗 (~30mA) 会干扰整板功耗评估!
```

### 4.2 外购成品模块 vs 自制电路/夹具 BOM 与制作工艺说明

| 序号 | 来源标签 | 器件/模块名称与推荐型号 | 关键规格 / 采购关键词 | 参考价 (CNY) | 工程选型与工艺要点 |
| :---: | :--- | :--- | :--- | :---: | :--- |
| 1 | **`[外购成品模块]`** | **M.2 Key A / QSPI-Octal NOR Flash 扩展模块** | 16 MB~64 MB 3.3 V 串行 Flash（如 `MX25LM51245G` 评估卡或 `W25Q128JV` QSPI 扩展板）；关键词：`W25Q128JV QSPI 模块` / `M.2 Key A Octal Flash` | ¥25 ~ ¥45 | 承担产线断网时最多 4096 片测试记录的边端持久化缓存与离线脚本存储 |
| 2 | **`[外购成品模块]`** | **2.5 kV 数字磁隔离串口模块 (`ADuM1201`)** | 双通道单向磁隔离（TX+RX），最高 10 Mbps，3.3 V 逻辑；关键词：`ADuM1201 隔离模块` | ¥18 | 彻底切断 ATE 工位网口大地与被测板电源之间的接地环路，保护主控与交换机 |
| 3 | **`[外购成品模块]`** | **超五类/六类屏蔽网线 + 千兆交换机/路由器** | 成品 RJ45 网线，接入板载 `CN14`；关键词：`六类屏蔽网线 2米` | ¥12 | 工业车间强干扰环境优先选用带屏蔽层的超五类/六类网线 |
| 4 | **`[外购成品模块]`** | **四位半数字万用表（带 µA 微安档）** | 如 UT61E+ / VC8145 等，用于串入 `JP5` 验收 Stop 模式微安级电流 | ¥150 | 配合 `LAN8742A` MDIO Power-Down 验收低功耗指标 |
| 5 | **`[自制电路/夹具]`** | **DUT 安全密钥灌装隔离保护小板** | 3×5 cm 洞洞板 + `ADuM1201` 模块插座 + DUT 侧 `220 Ω` 串阻 + `PESD3V3L4UG` TVS + 4-pin 防呆防反接接插件（XH2.54/PH2.0 或 4 针弹簧测试夹） | ~¥18（散件） | 见下方**自制工艺 1**（防止被测板带电热插拔或反接打坏隔离器/MCU） |
| 6 | **`[自制电路/夹具]`** | **`JP5` IDD 低功耗测流防断电切换线束** | 2-pin 2.54 mm 杜邦母头 + 单刀双掷微动开关（并联短接/串联仪表切换）+ 4 mm 香蕉插头（直插万用表 mA/µA 孔） | ~¥12（散件） | 见下方**自制工艺 2**（避免切换量程时 MCU 瞬断复位） |

#### 自制安全灌装接口板与测流线束制作及上电前自检

1. **自制工艺 1（DUT 隔离灌装小板）**：
   - **隔离沟槽保持**：洞洞板上将 ATE 侧（`VDD1/GND1`）与 DUT 侧（`VDD2/GND2`）物理分开至少 **3 mm 净空区**，禁止跨区走铜线；DUT 侧 `TX/RX` 均串接 `220 Ω` 限流电阻并就近焊 `PESD3V3` TVS 至 `GND2`。
   - **接入 NUCLEO 前自检**：先用独立 3.3 V 电源同时给两侧供电，短接 DUT 侧的 `TX-RX` 做环回，从 ATE 侧发送 `0x55 0xAA` 波形用逻辑分析仪核对延迟 `< 50 ns` 且波形干净，并用万用表确认 `GND1` 与 `GND2` 间完全绝缘（阻值无穷大）。
2. **自制工艺 2（`JP5` IDD 测流切换线束）**：
   - **先合后断防复位**：将旁路开关并联在 `JP5` 两端、万用表串联在回路中。上电启动阶段保持旁路开关闭合（保证以太网启动峰值电流不受微安表内阻压降影响）；待下发 `SYS:SLEEP` 进入 Stop 模式后，再断开旁路开关让电流平稳切入万用表 µA 档读数，**彻底杜绝切换档位导致 MCU 掉电复位**。

### 4.3 NUCLEO-C5A3ZG 零冲突引脚分配总表（Sys04）

| MCU 引脚 | 功能模块 | 信号名称 | 冲突校验与硬件备注 |
| :--- | :--- | :--- | :--- |
| `PA1, PA2, PA7, PC1, PC4, PC5, PB13, PG11, PG13` | `ETH (RMII)` | `LAN8742A` 全部 9 线 | **已核实严格锁定**；因 `PA2` 被 `ETH_MDIO` 占用，本系统禁用 `PA2/PA3` 默认 VCP |
| `PA11` / `PA12` | `USB_FS` | `USB_DM / USB_DP` | 板载用户 USB-C 口，替代 VCP 作为本地 SCPI 运维与扫码口 |
| `M.2 Key A (XSPI1)` | `XSPI1` | `CLK / NCS / IO0..IO7` | 外扩离线日志与测试脚本 Flash `[引脚号以 DS15137 & UM3616 核对]` |
| `PD8` / `PD9` | `USART3` | `DUT_PROV_TX / RX` | 经 `ADuM1201` 隔离对接被测板安全灌装接口 |
| `PC14` / `PC15` | `LSE (32.768 kHz)` | `OSC32_IN / OUT` | 专供 `RTC` 精准时间戳与休眠唤醒 |
| `PH0` / `PH1` | `HSE (48 MHz)` | `OSC_IN / OUT` | 主 PLL 144 MHz 与 USB 48 MHz 基准 |
| `PA5` / `PG1` / `PG2` | `BSP_LED` | `LD1(ETH_UP)`/`LD2(ERR)`/`LD3(SYNC)` | `LD1` 高有效，`LD2/LD3` 低有效 |
| `PC13` | `EXTI13` | `B1_WAKE_OR_TEST` | 唤醒休眠工位或手动触发单次灌装测试 |

---

## 5. 单片机 FW 开发（MCU Firmware Development）

### 5.1 STM32CubeMX2（HAL2）关键配置摘要

- **`ETH` + `LwIP`**：Mode = `RMII`，PHY 选 `LAN8742`，PHY Address = `0`，开启 DHCP（或产线固定静态 IP 便于 MES 白名单管控），配置 `MEM_SIZE = 16 KB` 与专用无缓存/对齐的 DMA 描述符区域（利用 MPU 将 ETH DMA 描述符区配置为 `Device` 或 `Non-Cacheable`，防止总线一致性异常）。
- **`XSPI1`**：Mode = `Octo-SPI` / `Quad-SPI`（依实际外扩 Flash 型号），Clock Prescaler 设为输出 48~72 MHz，先采用间接模式（Indirect Mode）擦写日志，支持按需切内存映射模式（Memory-Mapped）读取只读测试剧本。
- **`Crypto Peripherals`**：勾选 `HASH`（SHA-256）、`PKA`（ECDSA P-256 签名/验签）、`SAES`（CBC/GCM，密钥源选 `HUK` 硬件唯一密钥）、`TRNG`（开启时钟安全检查与健康自检）。
- **`RTC` + `IWDG`**：`RTC` 时钟源选 `LSE`，开启亚秒（SubSecond）；`IWDG` 设为 4 秒超时，由 `Task_HealthPowerMgr` 在核对全部任务心跳位图完整后统一喂狗。

### 5.2 核心硬件安全验签、XSPI 断网缓存与 PHY 低功耗 C 代码

#### 1. 硬件 SHA-256 + PKA ECDSA 验签与 SAES(HUK) 密钥解封（`drv_sec_provision.c`）

```c
#include "stm32c5xx_hal.h"
#include <stdint.h>
#include <stdbool.h>
#include <string.h>

extern hal_hash_handle_t hhash;
extern hal_pka_handle_t  hpka;
extern hal_rng_handle_t  hrng;
extern hal_cryp_handle_t hsaes; /* 抗 DPA 侧信道攻击 SAES 句柄 (HAL2 命名以 CubeMX2 为准) */

/* 1. 使用片内 TRNG 生成 32 字节真随机挑战数 / 会话密钥 */
bool SEC_GenTrueRandom(uint8_t *out_buf, size_t len)
{
    size_t offset = 0U;
    while (offset < len) {
        uint32_t rnd = 0U;
        if (HAL_RNG_GenerateRandomNumber(&hrng, &rnd) != HAL_OK) {
            return false;
        }
        size_t chunk = (len - offset >= 4U) ? 4U : (len - offset);
        memcpy(&out_buf[offset], &rnd, chunk);
        offset += chunk;
    }
    return true;
}

/* 2. 使用片内 HASH(SHA-256) + PKA(ECDSA P-256) 验证 OTA 固件或 MES 配额令牌签名 */
bool SEC_VerifyEcdsaP256(const uint8_t *msg, size_t msg_len,
                         const uint8_t pub_x[32], const uint8_t pub_y[32],
                         const uint8_t sig_r[32], const uint8_t sig_s[32])
{
    uint8_t digest[32] = { 0 };

    /* 硬件加速计算 SHA-256 摘要 */
    if (HAL_HASH_SHA256_Start(&hhash, (uint8_t *)msg, (uint32_t)msg_len, digest, 200U) != HAL_OK) {
        return false;
    }

    /* 调用片内抗 DPA PKA 硬件协处理器执行 NIST P-256 ECDSA 验签 */
    /* 注：具体结构体字段名请对照 STM32CubeMX2 生成的 stm32c5xx_hal_pka.h 核对 */
    hal_pka_ecdsa_verify_in_t in_cfg = { 0 };
    in_cfg.hash       = digest;
    in_cfg.r_sign     = sig_r;
    in_cfg.s_sign     = sig_s;
    in_cfg.pub_key_x  = pub_x;
    in_cfg.pub_key_y  = pub_y;

    if (HAL_PKA_ECDSAVerify(&hpka, &in_cfg, 500U) != HAL_OK) {
        return false;
    }
    /* PKA 返回 0 表示签名 100% 合法，防篡改通过 */
    return (HAL_PKA_ECDSAVerify_IsValidSignature(&hpka) == 1U);
}

/* 3. 利用 HUK + SAES 对存储在 XSPI 外部 Flash 中的敏感产线配额密文进行加密/解密 */
bool SEC_WrapWithHuk(const uint8_t *plain, uint8_t *cipher, size_t len_bytes)
{
    if ((len_bytes % 16U) != 0U) {
        return false;
    }
    /* SAES 配置为使用片内不可软件读取的硬件唯一密钥 (HUK)，即便拆下外部 Flash 也无法还原明文 */
    return (HAL_CRYP_Encrypt(&hsaes, (uint32_t *)plain, (uint16_t)(len_bytes / 4U),
                             (uint32_t *)cipher, 200U) == HAL_OK);
}
```

#### 2. XSPI 断网日志环形队列 + LAN8742A 低功耗管理 + 双 Bank OTA 切换（`app_ate_net_ota.c`）

```c
#include "stm32c5xx_hal.h"
#include "bsp_nucleo_c5a3zg.h"
#include <stdio.h>
#include <string.h>

extern hal_eth_handle_t  heth;
extern hal_rtc_handle_t  hrtc;

#define XSPI_LOG_BASE_ADDR   0x00100000U  /* 外部 Flash 1MB 偏移后为断网日志区 */
#define XSPI_LOG_SLOT_SIZE   512U         /* 每条 JSON 日志固定占 512 字节槽位 */
#define XSPI_LOG_MAX_SLOTS   4096U        /* 共可离线缓存 4096 片 PCB 的完整测试记录 */

typedef struct {
    uint32_t magic;                       /* 0x4C4F4731 = 'LOG1' */
    uint32_t crc32;
    uint16_t json_len;
    uint8_t  uploaded_flag;               /* 0xFF=未上传, 0x00=已补传 (利用NOR Flash 1->0特性免擦除标记!) */
    uint8_t  reserved;
    char     json_body[496];
} ate_offline_log_slot_t;

extern void     SystemClock_Config(void);
extern uint32_t BSP_CRC32_Compute(const uint8_t *buf, size_t len); /* 封装片内硬件 CRC 外设计算 IEEE 802.3 CRC32 */
extern bool     BSP_XSPI_Write(uint32_t addr, const uint8_t *data, uint32_t len);
extern bool     BSP_XSPI_Read(uint32_t addr, uint8_t *data, uint32_t len);
extern bool     NET_MesHttpPost(const char *json_body, size_t len);

/* 边端同步核心：联网直传，断网无感落盘 XSPI Flash */
void ATE_Report_UploadOrCache(const char *json_str)
{
    size_t len = strlen(json_str);
    if (NET_MesHttpPost(json_str, len)) {
        /* 直传成功：短闪绿灯 LD1 */
        HAL_GPIO_TogglePin(BSP_LED1_PORT, BSP_LED1_PIN);
        return;
    }

    /* 断网容灾：将记录封包写入 XSPI 环形槽位 */
    static uint32_t s_wr_idx = 0U;
    ate_offline_log_slot_t slot;
    memset(&slot, 0xFF, sizeof(slot));
    slot.magic         = 0x4C4F4731U;
    slot.json_len      = (uint16_t)((len < sizeof(slot.json_body) - 1U) ? len : (sizeof(slot.json_body) - 1U));
    slot.uploaded_flag = 0xFFU; /* 待补传 */
    memcpy(slot.json_body, json_str, slot.json_len);
    slot.json_body[slot.json_len] = '\0';
    slot.crc32 = BSP_CRC32_Compute((const uint8_t *)slot.json_body, slot.json_len);

    uint32_t addr = XSPI_LOG_BASE_ADDR + (s_wr_idx % XSPI_LOG_MAX_SLOTS) * XSPI_LOG_SLOT_SIZE;
    BSP_XSPI_Write(addr, (const uint8_t *)&slot, sizeof(slot));
    s_wr_idx++;

    /* 点亮蓝灯 LD3 (PG2 低有效) 提示本地有待补传离线缓存 */
    HAL_GPIO_WritePin(BSP_LED3_PORT, BSP_LED3_PIN, HAL_GPIO_PIN_RESET);
}

/* 低功耗待机控制：通过 MDIO 关闭 LAN8742A PHY 后进入 Stop 模式，支持 JP5 实测微安级电流 */
void ATE_Power_EnterStandbyIdle(void)
{
    uint32_t phy_bcr = 0U;
    /* 读取 LAN8742A Basic Control Register (Reg 0)，置位 Bit 11 (POWER_DOWN) */
    if (HAL_ETH_ReadPHYRegister(&heth, 0U, 0x00U, &phy_bcr) == HAL_OK) {
        phy_bcr |= (1UL << 11);
        HAL_ETH_WritePHYRegister(&heth, 0U, 0x00U, phy_bcr);
    }

    /* 熄灭全部板载 LED 降低漏电 (LD1=0, LD2=1, LD3=1) */
    HAL_GPIO_WritePin(BSP_LED1_PORT, BSP_LED1_PIN, HAL_GPIO_PIN_RESET);
    HAL_GPIO_WritePin(BSP_LED2_PORT, BSP_LED2_PIN, HAL_GPIO_PIN_SET);
    HAL_GPIO_WritePin(BSP_LED3_PORT, BSP_LED3_PIN, HAL_GPIO_PIN_SET);

    /* 暂停 SysTick 避免 1ms 立即唤醒，进入 Stop 模式，等待 B1(PC13) 或 RTC 闹钟唤醒 */
    HAL_SuspendTick();
    HAL_PWR_EnterSTOPMode(HAL_PWR_LOWPOWERREGULATOR_ON, HAL_PWR_STOPENTRY_WFI);

    /* 唤醒后 Stop 模式已退回内部 HSI：必须先恢复 144MHz PLL 系统时钟，再恢复 SysTick 与 PHY */
    SystemClock_Config();
    HAL_ResumeTick();
    if (HAL_ETH_ReadPHYRegister(&heth, 0U, 0x00U, &phy_bcr) == HAL_OK) {
        phy_bcr &= ~(1UL << 11);
        HAL_ETH_WritePHYRegister(&heth, 0U, 0x00U, phy_bcr);
    }
}
```

---

## 6. 通讯协议设计（Communication Protocol Design）

### 6.1 MES RESTful HTTP JSON 协议 + 统一 SCPI 运维接口

1. **ATE → MES 测试与灌装上报接口 (`POST /api/v1/fct_report`)**：
   ```json
   {
     "station_id": "ATE-LINE2-ST04",
     "timestamp_utc": "2026-05-01T08:15:32.410Z",
     "sn": "PROD202605010088",
     "dut_uid": "003A001F3432510935383931",
     "result": "PASS",
     "cert_sha256": "8f9a1c3b...42e0",
     "metrics": { "v3v3": 3.304, "i_standby_ma": 1.42, "can_rtt_ms": 0.48 },
     "offline_replay": false
   }
   ```
2. **本地 USB CDC 维护 SCPI 指令（兼容统一协议 v1.0）**：
   - `ETH:STAT?` → `OK LINK=UP,100M,IP=192.168.10.54,MES=ONLINE,CACHE_PENDING=0`
   - `SYS:TIME?` → `OK 2026-05-01T08:15:32Z`
   - `SEC:PROVISION SN20260088` → `OK CERT_ISSUED,SHA256=8F9A...`
   - `MEM:XSPI:SYNC` → `OK FLUSHED=12_RECORDS`
   - `SYS:SLEEP 60` → 熄灯、关闭 LAN8742A 并休眠 60 秒（用于低功耗验收）

### 6.2 工厂端模拟 MES 与安全配额签发服务器（C# / .NET 8+ 零第三方依赖）

无需部署重型 ERP 或安装任何第三方包，仅用 .NET 8+ 内置的 `System.Net.HttpListener`、`System.Text.Json` 与 `System.Security.Cryptography.ECDsa` 即可在 30 秒内跑起一套支持 **防跳站、生产配额管控、ECDSA P-256 令牌签名与离线补传 CSV 持久化** 的工厂 MES 服务端：

```csharp
// MockMesServer.cs - 工厂 MES 接收、ECDSA-P256 安全配额签发与 CSV 持久化服务 (.NET 8+ 零外部依赖)
using System.Net;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;

namespace FctHost.Sys04;

public sealed record FctReportDto(
    string? station_id,
    string? timestamp_utc,
    string? sn,
    string? dut_uid,
    string? result,
    string? cert_sha256,
    bool offline_replay);

public static class MockMesServer
{
    private static int s_quotaRemaining = 100; // 模拟防抄板订单生产配额
    private static readonly object s_fileLock = new();
    private static readonly ECDsa s_kmsKey = ECDsa.Create(ECCurve.NamedCurves.nistP256);

    public static async Task Main()
    {
        // 打印本次运行的 KMS 公钥（可预置到 ATE 站点用于硬件 PKA 验签测试）
        ECParameters pub = s_kmsKey.ExportParameters(includePrivateParameters: false);
        Console.WriteLine($"KMS ECDSA-P256 PubX: {Convert.ToHexString(pub.Q.X!)}");
        Console.WriteLine($"KMS ECDSA-P256 PubY: {Convert.ToHexString(pub.Q.Y!)}");

        using var listener = new HttpListener();
        listener.Prefixes.Add("http://+:8080/"); // 若无管理员权限，测试时可改为 http://localhost:8080/ 或放行 netsh urlacl
        listener.Start();
        Console.WriteLine("Mock Factory MES Server (.NET 8+) listening on port 8080 ...");

        while (true)
        {
            HttpListenerContext ctx = await listener.GetContextAsync();
            _ = Task.Run(() => HandleRequestAsync(ctx));
        }
    }

    private static async Task HandleRequestAsync(HttpListenerContext ctx)
    {
        try
        {
            string path = ctx.Request.Url?.AbsolutePath ?? "/";
            if (ctx.Request.HttpMethod == "GET" && path.Equals("/api/v1/route", StringComparison.OrdinalIgnoreCase))
            {
                string sn = ctx.Request.QueryString["sn"] ?? "UNKNOWN";
                int left = Interlocked.Decrement(ref s_quotaRemaining);
                bool allowed = left >= 0;
                if (!allowed) Interlocked.Increment(ref s_quotaRemaining);

                // 生成带 NIST P-256 ECDSA (IEEE P1363 原始 r||s 大端 64B) 签名的配额令牌，直连 STM32 PKA 验签！
                string utc = DateTime.UtcNow.ToString("yyyy-MM-ddTHH:mm:ssZ");
                string tokenBody = $"{sn}|{utc}|ALLOW={(allowed ? 1 : 0)}";
                byte[] sigRs = s_kmsKey.SignData(Encoding.UTF8.GetBytes(tokenBody), HashAlgorithmName.SHA256, DSASignatureFormat.IeeeP1363FixedFieldConcatenation);

                await WriteJsonAsync(ctx.Response, 200, new
                {
                    allowed,
                    quota_left = Math.Max(0, left),
                    server_utc = utc,
                    token_body = tokenBody,
                    ecdsa_rs_hex = Convert.ToHexString(sigRs) // 前 32B 为大端 r，后 32B 为大端 s
                });
                return;
            }

            if (ctx.Request.HttpMethod == "POST" && path.Equals("/api/v1/fct_report", StringComparison.OrdinalIgnoreCase))
            {
                using var reader = new StreamReader(ctx.Request.InputStream, Encoding.UTF8);
                string rawBody = await reader.ReadToEndAsync();
                FctReportDto? dto = JsonSerializer.Deserialize<FctReportDto>(rawBody);

                if (dto is null)
                {
                    await WriteJsonAsync(ctx.Response, 400, new { error = "invalid_json" });
                    return;
                }

                Console.WriteLine($"[MES RX] SN={dto.sn} RESULT={dto.result} REPLAY={dto.offline_replay} TIME={dto.timestamp_utc}");
                SaveReportCsv("factory_mes_database.csv", dto);
                await WriteJsonAsync(ctx.Response, 200, new { saved = true });
                return;
            }

            await WriteJsonAsync(ctx.Response, 404, new { error = "not_found" });
        }
        catch (Exception ex)
        {
            Console.WriteLine($"[MES ERR] {ex.Message}");
            await WriteJsonAsync(ctx.Response, 500, new { error = ex.Message });
        }
    }

    private static void SaveReportCsv(string path, FctReportDto d)
    {
        lock (s_fileLock)
        {
            bool writeHeader = !File.Exists(path) || new FileInfo(path).Length == 0;
            var sb = new StringBuilder();
            if (writeHeader)
                sb.AppendLine("timestamp_utc,station_id,sn,dut_uid,result,cert_sha256,offline_replay");

            sb.AppendLine($"{d.timestamp_utc},{d.station_id},{d.sn},{d.dut_uid},{d.result},{d.cert_sha256},{d.offline_replay}");
            File.AppendAllText(path, sb.ToString(), Encoding.UTF8);
        }
    }

    private static async Task WriteJsonAsync(HttpListenerResponse resp, int statusCode, object payload)
    {
        byte[] bytes = Encoding.UTF8.GetBytes(JsonSerializer.Serialize(payload));
        resp.StatusCode = statusCode;
        resp.ContentType = "application/json; charset=utf-8";
        resp.ContentLength64 = bytes.Length;
        await resp.OutputStream.WriteAsync(bytes);
        resp.Close();
    }
}
```

---

## 7. 调试（Debugging）

### 7.1 联网与硬件安全联调关键排查手段

1. **Wireshark + ICMP Ping 分层定位以太网故障**：
   - 先验证物理层（`CN14` 网口绿灯常亮、黄灯闪烁，且 `HAL_ETH_ReadPHYRegister` 读出 `LAN8742A` PHY ID = `0x0007C13x`）；
   - 再验证 ARP 与 ICMP Ping；最后用 Wireshark 过滤 `http.port == 8080` 查看 JSON 请求头与响应体。
2. **MPU 与以太网 DMA 缓存一致性检查**：
   - 若发包成功但收包全零、或偶发丢包重传，90% 是 **ETH DMA 描述符与 RX/TX 缓冲区地址未对齐或未正确配置内存属性**；务必在链接脚本（`.ld`）中划定独立对齐的 `.RxDecripSection` / `.TxDecripSection` 并配置 MPU 区域。
3. **验证低功耗电流不偏高的诀窍**：
   - 测量 Stop 模式电流时，不仅要拔掉 `JP5` 串入微安表，还要**拔掉 ST-LINK 调试器线或退出调试会话**（避免 SWD 内核保持 Debug 供电域唤醒），并确认 `LAN8742A` 已被写入 Power-Down。

### 7.2 常见故障排查表

| 故障现象 | 根因定位 | 解决措施 |
| :--- | :--- | :--- |
| 启用以太网后，原来好用的 ST-LINK VCP 串口突然没输出或以太网无法读 PHY 寄存器 | **`PA2` (`ETH_MDIO`) 与默认 `LPUART1` VCP 焊桥引脚冲突** | 严格按本文档方案关闭冲突的 `LPUART1`，改用用户 USB Type-C (`PA11/PA12`) CDC 或按 UM3616 核对 VCP 切换焊桥 |
| `PKA` ECDSA 验签对同一份合法签名始终返回失败 | 输入给 PKA 的大整数（SHA-256 摘要、`r`、`s`、公钥坐标）**字节序（大端/小端）或签名编码格式（ASN.1 DER vs IEEE P1363 原始 `r||s`）** 不一致 | 上位机 `.NET ECDsa.SignData()` 指定 `DSASignatureFormat.IeeeP1363FixedFieldConcatenation` 直接输出 64 字节大端 `r||s`，与 STM32 PKA 输入格式 100% 原生对齐 |
| 拔掉网线测试 10 片板子后再插上网线，部分日志缺失 | XSPI NOR Flash 写新槽位前跨越了 4 KB 扇区边界但未预先擦除（NOR Flash 只能 1→0 不能 0→1） | 当 `(addr % 4096) == 0` 时自动先执行 4 KB Sector Erase，并确保已上传标记采用 `0xFF → 0x00` 覆写避免额外擦除 |
| 双 Bank OTA 切换复位后无法启动 | 新固件编译链接地址与 Bank 映射不匹配，或写入过程中未关闭看门狗/未等 ECC 写入完成 | STM32 双 Bank 硬件映射切换（Bank Swap）会将目标 Bank 映射到统一 `0x08000000` 执行，无需重新编译不同起始地址；务必整行对齐写入并校验整包 SHA-256 后再置位 Swap 选项位 |

---

## 8. 步骤手册（Step-by-Step Lab Manual）

1. **网络与硬件连接**：用成品网线将 NUCLEO-C5A3ZG 的 **`CN14` RJ45** 接入局域网路由器（或直连 PC 网口并配同网段静态 IP）；用户 USB-C 口连接 PC（作为本地维护串口）；如有 M.2 Key A XSPI Flash 模块则断电插入主板插槽。
2. **启动工厂 MES 模拟服务器**：在 PC 终端运行 `dotnet run` 启动 `MockMesServer`（Windows 下若绑定 `http://+:8080/` 需以管理员运行一次 `netsh http add urlacl url=http://+:8080/ user=Everyone` 并在防火墙放行 TCP `8080` 端口）。
3. **网络连通与 SNTP 对时验收**：
   - 烧录固件后打开用户 USB CDC 终端，发送 `ETH:STAT?` 确认 `LINK=UP` 且获取到局域网 IP；发送 `SYS:TIME?` 确认 RTC 已同步为准确 UTC 时间。
4. **“防跳站 + 安全证书灌装 + 实时上报”联调**：
   - 发送 `SEC:PROVISION SN20260501001`，观察 PC 端 `MockMesServer` 控制台实时打印 `[MES RX] SN=SN20260501001 RESULT=PASS REPLAY=False`，并检查 `factory_mes_database.csv` 已自动落盘且配额减 1。
5. **断网续传容灾压力测试（核心验收项）**：
   - **直接拔掉 `CN14` 网线！** 连续执行 5 次测试指令，观察蓝灯 `LD3` 亮起（表示日志已写入 XSPI Flash 缓存，测试流程完全不卡顿）；
   - **重新插上网线**：等待 5~10 秒，观察蓝灯自动熄灭，同时 MES 控制台连续收到 5 条带有 `REPLAY=True` 且保留原始 RTC 精准时间戳的补传记录，**零丢包、零重复**！
6. **低功耗待机与双看门狗验收**：
   - 拔掉 `JP5` 跳线帽串入万用表电流档，发送 `SYS:SLEEP 30`，观察 PHY 指示灯熄灭、整板电流骤降，30 秒后 `RTC` 自动唤醒并恢复以太网连接。

---

## 9. 总结（Summary）

### 9.1 工程核心收获

- 完成了从“单机嵌入式开发”向 **“工业级联网边缘设备（Edge ATE）+ 硬件级防抄板安全体系”** 的跨越。
- 深度掌握了 STM32C5A3ZGT6 在 **无 TrustZone 架构下如何利用 `SAES + HUK + PKA + HASH + TRNG + 双 Bank Flash` 构建同样坚不可摧的商业量产安全闭环**，并彻底吃透了板载 `LAN8742A` RMII 引脚冲突避让与低功耗管理细节。

### 9.2 商业产品化与整厂部署建议

- **融合升级（终极全能 ATE 平台）**：至此，你已完整掌握阶段二全部 4 大系统。在实际承接高附加值电子制造测试项目时，可将 **Sys01（电源与电子负载）+ Sys02（多总线针床控制）+ Sys03（机电负载驱动）+ Sys04（MES 联网、XSPI 边端容灾与硬件安全灌装）** 按模块化插卡架构整合进标准 19 英寸机柜或桌面铝合金测试箱，一套平台通吃研发验证、中小批量 FCT 代工与大厂联网量产交付！
- **安全合规进阶**：正式面向客户交付防抄板方案时，结合 ST 官方 **STM32CubeProgrammer CLI** 与 **OEMiRoT / 生命周期锁死（Product State 推进）** 流程，在最后一道工序关闭外部 SWD 调试访问，确保产线安全闭环无短板。

### 9.3 系统验收自查表

- [ ] 严格遵守 9 根 RMII 引脚分配，无 `PA2` VCP 冲突；连续 1000 次 HTTP 请求零死机、零内存泄漏。
- [ ] `HASH (SHA-256)` + `PKA (ECDSA-P256)` 成功拦截人为篡改哪怕 1 比特的虚假配额令牌或 OTA 固件包。
- [ ] 断网测试 5~20 片后插回网线，XSPI 缓存数据 100% 自动补传至 `factory_mes_database.csv` 且时间戳准确。
- [ ] `LAN8742A` Power-Down + Stop 休眠唤醒后，以太网链路能在 3 秒内自动重连恢复。
- [ ] 人工触发任务死循环，`IWDG` 在 4 秒内可靠复位恢复系统在线。
