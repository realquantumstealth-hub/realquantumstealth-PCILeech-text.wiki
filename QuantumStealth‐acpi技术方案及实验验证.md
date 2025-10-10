# 引言
现代计算平台通过DMA（直接内存访问）提供高性能外设互联，但这也带来了严重的安全隐患。PCIe热插拔设备（如Thunderbolt）具有独立进行内存读写的能力，可绕过CPU直接访问系统内存，成为“旁路DMA攻击”的来源。为了防范此类攻击，系统通常依赖Intel VT-d或AMD IOMMU对DMA进行重映射保护，需要固件在ACPI中提供DMAR（Intel DMA重映射表）或IVRS（AMD IOMMU信息表）来描述各IOMMU单元与PCI设备的对应关系。

然而，已有研究指出在系统早期启动阶段（IOMMU尚未启用时），这些表格所在的内存区域并未受保护，恶意设备可以趁机篡改DMAR/IVRS表，使DMA保护失效。传统的操作系统和工具仅依赖固件枚举结果（如PCIe配置空间扫描、驱动加载等）来识别外设，难以及时检测这类硬件级隐蔽攻击。针对此，我们提出QuantumStealth-acpi(以下简称acpi)方案：在UEFI固件执行完成后、Bootloader加载前，通过DMA方式动态篡改ACPI表结构，彻底隐藏目标设备，从而实现硬件层级的通信隐匿。

提前声明，QuantumStealth团队郑重声明：本团队从未发布过任何涉及能通过游戏反作弊的软硬件，从未授权任何个人或第三方机构以本团队名义在网络平台售卖软硬件，也从未以任何形式宣传本团队的技术可以用于通过游戏反作弊。

---

# QuantumStealth-acpi原理详解
acpi攻击利用一个恶意的PCIe DMA设备（如定制固件的DMA插卡），在固件完成设备枚举后立即发起内存写操作，直接修改系统的ACPI IOMMU表格。以Intel平台为例，UEFI固件加载完成时会安装并公布DMAR表，表中DRHD条目与DEVICE_SCOPE字段定义了各DMA Remapping单元对应的PCI设备。acpi通过DMA写内存，删除或清零DMAR表中目标设备的映射条目，使操作系统在启动时根本不知该设备存在。

根据Intel VT-d规范，如果PCI设备未在DMAR中声明，其DMA映射表项将默认为无效；相应地，操作系统对该设备既不加载驱动，也不创建DMA映射。已有研究者也指出，只要在UEFI阶段损坏DMAR表，就可关闭VT-d的保护，而系统仍可正常启动。acpi正是利用这一特性，在UEFI引导后、OS内核加载前完成攻击：此阶段内存和ACPI表已就绪但OS尚未介入，DMA设备可无障碍地修改DMAR（或对于AMD平台的IVRS）结构，从而从根本上抹除目标外设在系统中的映射信息。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/acpi1.png" width="100%" />
</p>

# 多维隐匿优势解析

• PCIe配置空间与总线不可枚举：  由于DMAR/IVRS表中已删除目标设备的信息，操作系统在启动时扫描PCIe总线时不会将其包括在内。根据VT-d设计，未在DMAR中声明的设备将没有有效的DMA映射，因此系统不会为其分配PCI资源，也无法在PCIe总线列表中发现它。 

• DMAR/IVRS表级“结构性抹除”：  acpi直接从ACPI层面抹掉设备关联条目，相当于对DMAR/IVRS表做结构性清除。对于Intel平台，这意味着对应DRHD的DEVICE_SCOPE字段移除；对于AMD平台，同理移除IVRS表中的设备信息。表中无记录即代表设备在IOMMU视角下“不存在”，也就无法执行任何DMA。 

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/acpi2.png" width="100%" />
</p>

• 无需驱动/无设备句柄/无Syscall触发：  攻击发生在操作系统加载前，因此OS完全不知目标设备存在，不会为其加载任何驱动或分配设备句柄。这意味着系统调用级别也不会产生任何与该设备相关的交互；即便存在恶意软件，也无法通过常规API检测到或访问该设备。 

• 常用工具检测结果空白：  由于设备被“移除”，常见的硬件扫描或诊断工具均无法探测到它。比如使用 acpidump 查看ACPI表、使用HWiNFO或Windows设备管理器查询PCI设备，都只会列出固件报告的合法设备信息，目标设备完全“隐形”，结果一片空白。此时，工具（如ARBOR、HWiNFO）所读到的系统拓扑中不会出现任何异常硬件。 

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/acpi3.jpeg" width="100%" />
</p>

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/acpi4.jpeg" width="100%" />
</p>

• 冷启动一次介入兼容SecureBoot/VTX/HVCI：  acpi攻击仅在系统冷启动时执行一次，并在操作系统加载前完成所有篡改，运行时无任何痕迹留下。同时，攻击不修改固件映像或加载不签名代码，因此与UEFI Secure Boot、CPU虚拟化（Intel VT-x）及Windows的HVCI（Hypervisor Code Integrity）等安全机制完全兼容。正如Intel文档所述，启用Secure Boot时UEFI DXE阶段会验证固件签名，acpi仅在内存中修改ACPI表，不破坏签名或固件结构，因此不会触发安全检查。 

# 技术架构简述

1. Boot阶段：  系统固件完成自检和PCIe枚举，并安装ACPI表（包括DMAR/IVRS），准备加载操作系统。 

2. DMA突入：  恶意DMA卡在UEFI固件执行结束后立即介入PCIe总线，通过Bus Master方式向系统内存发起写操作。 

3. ACPI表修改：  DMA卡将目标设备在DMAR/IVRS表中的条目删除或清零，即时篡改内存中的ACPI表数据。 

4. OS加载阶段：  操作系统启动时读取被修改的ACPI表，由于目标设备信息已被抹除，系统不会识别或初始化该设备。 

5. 用户层：  目标设备在OS中无任何驱动和句柄，应用程序和管理工具均无法感知其存在，从而实现设备的全局隐匿。 

# 实验平台与验证工具

• 测试平台：  采用AMD 9700X处理器、X870系列主板以及一张CAP75T型号的PCIe DMA注入卡。 

• 验证工具：  通过硬件枚举与ACPI分析工具进行检测，包括AcpiDump（导出ACPI表）、HWiNFO（硬件信息读取）、Windows设备管理器以及PCI扫描工具（如ARBOR等）等。 

• 可见性测试结果：  在acpi攻击实施后，使用上述工具均未检测到任何异常设备或目标设备信息。即便在OS层运行扫描程序，所有结果显示正常、无新增外设条目。这一实验验证了目标设备在系统中的完全“消失”状态。 

# 当前限制与兼容性说明
• IOMMU/VTD支持：  目前acpi方案假定BIOS已关闭DMA重映射功能（VT-d/IOMMU）。正如研究所述，如果系统在启动时启用了IOMMU保护且DMAR表被破坏，系统可能无法正常启动。因此，如果你要进行正常的测速，acpi要求首先在BIOS中关闭相关IOMMU功能，否则DMA卡将无法修改ACPI表，或者打开IOMMU功能，关闭DMA保护。 

• 安全启动与虚拟化兼容性：  由于acpi仅对运行时内存中的ACPI表进行修改，不改变固件签名或操作系统核心设置，因此不会影响Secure Boot、Intel VT-x或Windows HVCI等安全特性。Intel官方指出，启用UEFI Secure Boot时UEFI DXE阶段会验证固件签名；acpi攻击没有修改任何签名映像，因此与这些硬件安全机制完全兼容，系统可在启用Secure Boot/VTX/HVCI的模式下正常运行。 

Quantumstealth团队

2025年6月11日