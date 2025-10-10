<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB%E5%B0%81%E9%9D%A2.jpeg" width="100%" />
</p>

## 各位用户和合作伙伴：

我们是 QuantumStealth 团队，长期专注于高性能 DMA 技术与系统安全防护领域的研究。近期 PCIe 非透明桥（Non-Transparent Bridge, NTB）技术因其卓越的设备隔离能力与数据隐匿潜力，引起了我们极大的兴趣。本文将详细介绍 NTB 技术原理与应用场景，着重阐述 NTB 在 DMA 隐匿与安全隔离领域的优势，并分享团队最新的研究成果与实验验证。

---

## 一、NTB 技术原理概述

PCI Express 非透明桥（NTB）是一种特殊的 PCIe 桥接设备，可将 PCIe 总线划分为多个逻辑上独立的域，各域之间在 PCIe 拓扑结构上相互隔离。简单来说，NTB 允许两个或多个系统通过 PCIe 交换芯片互联通信，却保持地址空间彼此独立，不直接枚举对方域内设备。

每个 NTB 端点设备都有两套 Base Address Register（BAR）映射寄存器，一套用于主域主机访问对端内存窗口，一套用于对端设备访问主域内存窗口。NTB 还提供门铃寄存器（Doorbell）实现跨域中断和消息传递机制，从而实现数据的隐蔽与安全传输。

---

## 二、QuantumStealth NTB 与 QuantumStealth ACPI 隐匿方案及盗版配置空间静默方案对比分析

在深入介绍 NTB 技术之前，我们首先回顾此前推出的 QuantumStealth ACPI 隐匿方案。QuantumStealth ACPI 隐匿方案通过在系统启动早期（UEFI阶段完成设备枚举后、Bootloader加载前），使用 DMA 技术对 ACPI 表（例如 Intel 平台的 DMAR 或 AMD 平台的 IVRS）进行结构性篡改，彻底抹除目标设备在操作系统中的映射信息。这种机制实现了设备在系统层面真正意义上的隐匿，操作系统及相关软件工具完全无法探测或识别设备存在。

然而，市面上近期流行的一些所谓“全息固件”（即所有非本工作室出品的盗版 QuantumStealth 产品），本质上仅是通过修改 PCIe 配置空间实现简单的“静默伪装”。这种技术并未真正删除设备在系统层面的记录，仅在 PCIe 配置空间内返回虚假的设备标识（如0xFFFF无效设备ID）或完全不回应配置请求，以欺骗系统认为该插槽无设备存在。这种方式虽然在传统软件扫描工具层面难以察觉，但却存在严重的安全缺陷，无法抵御高级安全分析技术的检测。

具体而言，这类盗版“静默”方案存在以下严重问题：

### 1. 物理链路电气信号残留明显
PCIe 配置空间静默技术仅是简单拒绝或伪造响应，但设备仍然处于物理联机状态，PCIe 总线链路依然完整建立。在高级安全检测环境下，专业人员可以轻易使用 PCIe 总线盲扫延迟分析（Blind-scan Timing Attack）来捕获这种静默设备存在的证据。简单讲，攻击者通过发送特殊的 PCIe TLP 包，监测事务层超时（Completion Timeout）情况，便能清晰地发现这种静默伪装设备的存在。这种电气信号特征根本无法通过简单的配置空间静默手段消除。

### 2. PCIe协议层的异常特征易被侦测
配置空间静默方案虽然拒绝提供有效的设备信息，但 PCIe 总线协议层的握手过程（如链路训练 Link Training、电气空闲状态退出 Electrical Idle Exit 等）仍然在正常进行。这种明显的 PCIe 事务特征会被专业的 PCIe 协议分析仪快速捕获并暴露出来。这种手段对任何专业的安全防护团队而言，都已属于非常基础的攻击检测范畴。

### 3. 抗检测能力弱，安全风险高
采用配置空间静默伪装的设备，本质上无法从 PCIe 总线物理层面真正隐匿，任何稍具深度的安全监控系统均可利用延迟分析、PCIe 链路事务监测、侧信道分析等手段，快速暴露这种“伪隐匿”设备，造成用户设备被检测甚至封禁的严重风险。

与上述盗版方案不同，QuantumStealth 官方团队开发的两套方案（ACPI隐匿与NTB隐匿）均具备显著的技术优势，特别是在专业安全对抗环境下展现了更高的稳健性和安全性：

### QuantumStealth ACPI 隐匿方案：
- 彻底的系统级设备隐匿：通过 DMA 主动篡改 ACPI 表结构，真正从系统底层完全抹除设备映射记录。由于操作系统启动阶段对 PCIe 设备的资源分配严格依赖 ACPI 描述信息，因此在 ACPI 层被彻底删除的设备，操作系统根本无法进行资源枚举或建立 DMA 映射关系，从而在软件层面完全消除任何暴露风险。
- 极限缩短PCIe暴露窗口：QuantumStealth ACPI 方案在系统冷启动阶段迅速完成 ACPI 修改后即刻进入静默状态，在后续运行过程中再无额外的 PCIe 总线事务产生，链路级事务的暴露时间窗口极短。即便通过物理 PCIe 协议分析仪进行侦测，捕获的时间窗口也极为有限，实际安全风险远低于配置空间静默方案。
- 软件级零侦测风险：由于设备彻底未在系统注册，普通安全工具、操作系统 API、设备管理器及 PCI 扫描工具根本无法发现其存在。

### QuantumStealth NTB 隐匿方案 ：

- **PCIe 总线的物理级完全隔离**：NTB 方案直接通过 PCIe 非透明桥机制，将主机与 DMA 设备划分为两个隔离的 PCIe 域，主机无法跨域枚举设备，从根本上完全规避了 PCIe 总线扫描和侧信道分析问题。
- **无任何固件篡改，安全稳健性高**：NTB 隐匿方案基于标准 PCIe 交换芯片（如 PLX8748）的硬件特性实现，不涉及主机固件修改或注入操作，避免了兼容性与稳定性风险。
- **极佳的平台兼容与灵活性**：NTB 方案允许主机与 DMA 设备端独立维护，支持异构平台之间的组合（例如 AMD/x86 主机与 ARM 嵌入式设备的组合），部署场景更广泛，适用性更强。

---

#### 综合对比来看：

| 方案                          | 隐匿彻底性 | 抗检测能力 | 兼容性 | 平台灵活性 |
|-------------------------------|------------|------------|--------|------------|
| **QuantumStealth NTB**         | ★★★★★     | ★★★★★     | ★☆☆☆☆ | ★★★☆☆     |
| **QuantumStealth ACPI**        | ★★★★☆     | ★★★★☆     | ★★★☆☆ | ★★★★☆     |
| **盗版配置空间静默**           | ★☆☆☆☆     | ★☆☆☆☆     | ★★★☆☆ | ★★☆☆☆     |

尽管部分配置空间静默方案（即所谓“盗版全息固件”）在兼容性方面表现出一定优势，能够在多数主板上实现即插即用，但其技术原理决定了其隐匿深度、安全分析能力以及系统层级一致性，均远远不及 QuantumStealth 官方推出的 ACPI 与 NTB 两大架构方案。

---

## 三、QuantumStealth NTB 架构原理与数据通路详解

QuantumStealth NTB 隐匿方案核心机制在于使用 PCIe 非透明桥 (NTB, Non-Transparent Bridge) 架构，在主机与 DMA 设备之间建立物理隔离域，彻底阻止主机对 DMA 设备的 PCIe 枚举，同时允许 DMA 设备通过 NTB 实现透明的数据访问。

本节以 QuantumStealth 团队的实际验证架构为基础，详细阐述 NTB 架构的原理、配置流程与数据通路实现过程。

### 1、架构硬件与软件配置环境：

**主机端（PC1）**
- 主板：技嘉 X870
- CPU：AMD 9950X
- GPU：NVIDIA RTX 5090
- 操作系统：Windows 10 22H2（无特殊修改）
- DMA设备：Xilinx XC7A75T FPGA 开发板
- 交换芯片：PLX PEX8749 PCIe 交换机芯片

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB1.png" width="50%" />
</p>

**DMA 测试端（PC2）**
- 测试工具：PCIEECH-DMA 测试工具包（负责执行 DMA 数据读取）
- 操作系统：Windows 10 22H2（无特殊修改）

**管理控制端（PC3）**
- 硬件平台：“魔改”树莓派（定制PCIe接口）
- 功能角色：通过定制固件和脚本控制 PLX8749 芯片的地址转换单元（ATU）映射与 NTB 配置

---

### 2、架构原理与 NTB 隔离域实现：

QuantumStealth NTB 架构的核心是利用 PLX PEX8749 PCIe 交换芯片实现 PCIe 拓扑的物理分割：

- **PLX8749 交换芯片的多个端口被划分为两个独立域：**
  - 主机域 (Host Domain)：连接主机PC1的 PCIe 根端口；
  - 设备域 (Device Domain)：连接 DMA 设备 FPGA 开发板 (XC7A75T)。

通过开启 NTB 功能，两个 PCIe 域之间物理隔离，主机根复合体 (Root Complex) 无法跨越 NTB 边界枚举到 FPGA 设备，从主机视角看，这一端 PCIe 总线完全不存在任何挂载设备。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB2.png" width="50%" />
</p>

---

### 3、NTB 地址映射 (ATU) 配置步骤（管理端 PC3）：

ATU 地址转换单元(Address Translation Unit) 配置由树莓派控制端 (PC3) 执行，具体流程为：

#### 3.1. 初始化 PCIe 域划分 

    ◦ 树莓派使用定制脚本通过 I2C/SPI接口初始化 PLX8749。 

    ◦ 配置芯片寄存器，将 PCIe 交换机物理端口划分为两域（主机域与设备域），并启用 NTB 功能。 

#### 3.2. 配置主机侧 NTB BAR（内存窗口） 

    ◦ 在主机侧 (PC1) 的 NTB 端点设备上配置 BAR 寄存器，定义一段64位连续 PCIe 地址窗口（例如 BAR0），供主机访问 FPGA 内存缓冲区。 

    ◦ 例如：主机 PCIe 地址空间 ` 0xC0000000~0xC00FFFFF`  (1MB 窗口) 映射到设备侧 FPGA 上特定的 DDR 缓冲区基址。
 
<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB3.jpeg" width="50%" />
</p>

3. 配置设备侧 ATU 映射（NTB DMA设备） 
    ◦ 树莓派在 PLX8749 设备域一侧配置地址翻译单元 (ATU)，建立从主机 NTB BAR 地址到 FPGA 缓冲区物理地址的映射关系。 
    ◦ FPGA DMA 控制器的物理缓冲区地址（例如`_0x40000000`起始的1MB物理地址空间）被映射到主机 NTB BAR 中定义的 PCIe 地址区间。 

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB4.png" width="50%" />
</p>

---

### 4、数据通路工作原理与流程：

数据通路具体的执行流程如下：

1. **FPGA 端 DMA 发起读取（PC2 → PC1）**：
   - PC2 使用 PCIEECH-DMA 测试套件，通过 FPGA 内部逻辑（预置 DMA 控制器 IP），发起 PCIe 总线 DMA 读请求（TLP读取请求包）。

2. **主机端主动访问 FPGA 缓冲区（PC1 → PC2）**：
   - 主机 PC1 上应用程序（用户态或内核态均可）直接访问 NTB 端点的 PCIe BAR 寄存器定义的内存地址窗口。

---

### 5、实际测试结果与验证方法：

本架构经过 QuantumStealth 团队严格实验验证：

• FPGA DMA 控制器（PC2）使用 PCIEECH-DMA 工具套件成功读取了主机端（PC1）Windows 10 系统运行时的内存数据，包括内核空间与用户态内存。 

• 测试过程主机端未安装任何特殊驱动、未对操作系统做任何篡改。 

• PC1 使用的各种主流安全监测软件（高级PCIe检测工具如 HWiNFO、ARBOR、专业PCIe分析仪等）均未能检测到 DMA 设备的 PCIe 总线事务或设备存在迹象,仅能扫描到PLX PEX8749 PCIe 交换机的NTB端口。 

• 充分证明 QuantumStealth NTB 架构方案在安全隐匿、抗检测能力、跨平台适配能力方面均达到设计预期。 

 <p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB5.png" width="100%" />
</p>

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB6.png" width="100%" />
</p>

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/NTB7.jpeg" width="100%" />
</p>

---
### 6、小结：

QuantumStealth NTB 架构依托 PLX8749 PCIe 交换芯片的非透明桥（NTB）特性，通过『魔改』树莓派精确的 ATU 地址映射与 PCIe 总线域划分，实现了：

• 物理级别的PCIe总线域隔离 ，从根本上阻止主机枚举 DMA 设备； 

• 可靠的数据通信链路 ，利用 ATU 地址映射确保 DMA 数据高效、透明地在隔离域之间传输； 

• 极高的隐匿性与抗检测性 ，确保主机端的安全监控软件和工具难以察觉任何异常访问与设备存在迹象。 

尽管 QuantumStealth NTB 架构具备显著优势，但当前方案仍存在一些明显局限：

• 部署成本较高 ： 方案依赖于 PLX8749 等高端 PCIe 交换芯片，搭配 FPGA 开发板以及额外的嵌入式控制器（如『魔改』树莓派），整体硬件成本远高于传统 PCIe DMA 直连方案。 

• 配置复杂、技术门槛高 ： NTB 地址映射、PCIe 域划分和跨域通信配置需要深入的 PCIe 底层专业知识，非专业工程师很难独立完成；部署过程中还可能涉及反复调试、调整与优化，过程繁琐且容易出错。 

• 需现场定制部署 ： 由于系统拓扑复杂，每次部署均需 QuantumStealth 团队专业人员现场针对客户主机、设备与特定需求进行个性化适配和调试，暂不具备规模化自动化部署能力。 

综合而言，尽管 NTB 方案技术优势突出，但短期内更适合预算充足、具备高安全需求的特定高端客户或敏感领域用户，而对成本敏感或期望快速部署的场景仍需审慎评估。QuantumStealth 团队也正积极探索方案的简化与成本优化，期待未来更大范围地推广与应用。

## 六、免责声明

QuantumStealth 团队郑重声明：

本报告旨在探讨 NTB 技术在数据隔离和安全隐匿场景中的应用潜力。本技术研究与应用仅面向合法合规用途，如内存取证、安全审计和授权的系统加速等场景。用户需确保在合法范围内使用相关技术，QuantumStealth 团队不承担任何因非授权或非法用途产生的责任。

QuantumStealth 团队不对外提供违规用途的技术支持。本文仅供技术交流和学术研究之用，不构成对具体实施效果的承诺或保证。

我们坚信，技术的价值在于为用户创造安全、可靠的使用体验。QuantumStealth 团队将继续秉承严谨的研发态度，推动安全技术的合规、健康发展。

---

感谢您对 QuantumStealth 团队的关注和支持。如您对报告内容或我们的技术方案感兴趣，欢迎随时联系我们，我们期待与您共同探索更多安全与隐匿技术的创新方案！

**QuantumStealth 技术团队**  

2025年7月26日
