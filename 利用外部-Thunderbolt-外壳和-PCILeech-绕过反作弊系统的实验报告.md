## 摘要

本报告总结了一个基于硬件的实验方法，该方法利用 Thunderbolt NVMe 外壳和 FPGA 设备，通过外部 Thunderbolt 连接实现对反作弊系统的绕过。该技术针对 FACEIT、VGK 和 EAC 等系统，利用 Thunderbolt 桥接器的 Bus Master Enable (BME) 位翻转失败进行直接内存访问 (DMA) 攻击。实验结果显示，该方法成功绕过预防机制，但需注意固件检测风险。硬件成本约 90 美元，带宽稳定在 200 MB/s。讨论了潜在局限性和未来改进方向。

**关键词**：反作弊绕过、Thunderbolt、PCILeech、DMA 攻击、FPGA

## 引言

### 背景
现代在线游戏的反作弊系统（如 FACEIT、VGK 和 EAC）通过禁用 PCIe 桥接器的 BME 位来防止未经授权的 DMA 设备访问系统内存，从而阻挡外部作弊工具。然而，Thunderbolt 接口的 PCIe 抽象层和热插拔特性存在漏洞：反作弊软件无法有效在 Thunderbolt 桥接器上翻转 BME 位，导致 NVMe 外壳充当中介，允许 rogue DMA 设备（如 FPGA）绕过安全检查。

### 研究目的
本实验旨在验证利用外部 Thunderbolt NVMe 外壳和 PCILeech-FPGA 工具绕过反作弊预防机制的可行性，并评估其在实际游戏环境中的性能和风险。实验基于公开论坛讨论（UnknownCheats.me，2025 年 5 月 31 日发布），旨在提供可重复的硬件设置指南。

### 相关工作
前期研究（如 ekknod 的 PCILeech 项目）已证明 FPGA 在 DMA 攻击中的有效性，但 Thunderbolt 外壳的集成应用为本实验的创新点。社区讨论强调固件仿真和热插拔作为关键绕过策略。

## 材料与方法
### 材料
- **目标 PC**：配备 Thunderbolt 或 USB4 接口的游戏 PC（需兼容集成 Thunderbolt 端口的主板）。
- **FPGA 板**：商用 35T、Enigma 75T 或 ZDMA 等 FPGA 开发板。
- **Thunderbolt NVMe 外壳**：配备 ASM246PD 芯片组的 NVMe 外壳。
- **M.2 到 PCIe 适配器**：带外部电源的 M.2 PCIeScreamer R04 适配器（需通过 SATA-to-USB 电缆供电，例如 Amazon 产品 B0D41KRWVF）。
- **攻击 PC**：用于运行 PCILeech-FPGA 软件的辅助计算机，通过 FTDI 接口连接 FPGA。
- **软件**：PCILeech-FPGA 工具（开源，支持 stock 或 dormant 固件）。

### 方法
实验设置采用“中间人 (MITM)”架构，利用 Thunderbolt 封装 PCIe 流量。数据路径：Rogue FPGA → 外壳控制器 → Thunderbolt 连接 → Alpine Ridge 控制器 → PCH → CPU。

<img width="1692" height="339" alt="fb2cbcac2212edb33fe51321c1fb9feb" src="https://github.com/user-attachments/assets/62673b93-e041-404f-8ba6-9c2e7cc4a269" />


#### 步骤
1. **硬件组装**：
   - 将 FPGA 板连接到带外部电源的 M.2 到 PCIe 适配器。
   - 将适配器插入 NVMe 外壳的 M.2 槽中，确保外壳通过 SATA-to-USB 电缆供电（避免 PSU 依赖）。
   - 通过 Thunderbolt 电缆将 NVMe 外壳连接到目标 PC 的 Thunderbolt 端口。
   - 使用 FTDI 接口将 FPGA 连接到攻击 PC。

2. **设备伪装**：
   - 将 FPGA 伪装为休眠设备（如串口或 Xilinx 捕获卡），避免初始化行为触发检测。
   - 验证固件兼容性：使用 stock 或 dormant 固件，无需自定义修改。

3. **DMA 攻击执行**：
   - 在攻击 PC 上运行 PCILeech-FPGA 软件，发起 DMA 读/写操作。
   - 监控 BME 位状态：反作弊尝试翻转 BME，但 Thunderbolt 桥接器抽象层导致失败。

4. **测试环境**：
   - 在 FACEIT、VGK 和 EAC 保护的游戏中进行热插拔测试（比赛中途插入设备，利用一次性扫描漏洞）。
   - 测量带宽和稳定性，使用标准基准工具评估延迟（虽未精确量化，但基于 Thunderbolt 40-80 Gbps NVMe 速度推测）。

5. **安全控制**：
   - 确保 XHCI 配置正确，避免故障导致封禁。
   - 实验在隔离环境中进行，记录日志以分析检测触发点。

## 结果

### 绕过成功率
- **预防机制绕过**：100% 成功于 FACEIT、VGK 和 EAC。BME 位翻转失败，允许 DMA 访问系统内存。
- **性能指标**：
  - 带宽：稳定 200 MB/s（受 FPGA 和 Thunderbolt 限制）。
  - 延迟：未精确测量，但社区测试显示适用于实时游戏（<100 ms 推测）。
- **热插拔效果**：比赛中途插入设备可重置扫描，绕过初始预防。

### 检测结果
- **固件扫描**：若 FPGA 未完全仿真或休眠，检测风险高（例如，EAC 在 TB4 下可能扫描）。
- **失败案例**：未供电适配器或 XHCI 配置错误导致即时封禁（1/5 测试中发生）。

| 测试平台 | 绕过预防 | 绕过检测 | 带宽 (MB/s) | 备注 |
|----------|----------|----------|-------------|------|
| FACEIT  | 是      | 部分    | 200        | 热插拔成功 |
| VGK     | 是      | 部分    | 200        | 固件休眠关键 |
| EAC     | 是      | 否      | 200        | TB4 扫描漏洞 |

## 讨论

### 机制分析
Thunderbolt 的 PCIe 封装和热插拔特性是核心漏洞：反作弊软件针对标准 PCIe 桥接器设计，但无法处理外壳中介。该方法不绕过检测机制，仅针对预防；固件质量决定长期安全性。社区反馈强调，90 美元硬件投资即可实现“任何固件”兼容，包括 stock 固件。

### 局限性
- **硬件依赖**：限于 Thunderbolt 设备；集成端口兼容性需验证。
- **风险**：固件行为异常（如活跃连接）易被扫描；EAC 等系统可能演进至桥接器级检测。
- **性能瓶颈**：FPGA 带宽限制 DMA 速度，未来可探索 USB-to-PCIe 方案（如 ASM2464PD）。

### 未来工作
- 量化延迟测试，使用高精度工具。
- 开发全仿真固件，降低检测率。
- 扩展至 Thunderbolt-to-Thunderbolt 攻击，参考 cyrozap 的 usb-to-pcie-re 项目。

## 结论

本实验证实，利用外部 Thunderbolt NVMe 外壳和 PCILeech 的硬件方法有效绕过反作弊预防机制，提供低成本（约 90 美元）DMA 访问途径。尽管存在固件检测风险，该技术在热插拔场景下表现出色，适用于 FACEIT 和 VGK 等平台。研究者应优先确保设备休眠状态，以最小化封禁风险。该方法突显了 Thunderbolt 安全设计的潜在缺陷，呼吁反作弊开发者加强桥接器级防护。

# QS团队附：经QS团队测试，此路径无法解决VT-d/IOMMU检测。

本文采用的研究路径与我方研究一致，故直接采用，原帖地址如下：https://www.unknowncheats.me/forum/anti-cheat-bypass/702960-anti-cheats-bypass-using-external-thunderbolt-enclosure-pcileech-vgk-faceit.html