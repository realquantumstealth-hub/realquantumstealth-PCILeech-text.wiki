<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E5%8F%8C%E5%87%BB%E8%BD%AC%E6%8D%A2%E5%B0%81%E9%9D%A2.jpeg" width="100%" />
</p>

随着VT-d/IOMMU检测的广泛应用，越来越多的不法商家将目光投向了狼头最新的开源项目LeechAgent，也就是大家常说的双机转换。本文将结合狼头项目的实际情况，并附上笔者自身的观点，深入探讨双机转换的部署方法以及反作弊如何进行双机转换的检测。希望通过这篇文章，读者可以获得更清晰的认识，避免被人用一个开源项目包装的内存产品所欺骗。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E5%8F%8C%E5%87%BB%E8%BD%AC%E6%8D%A21.png" width="100%" />
</p>

提前申明，本团队从未发布过任何涉及能通过游戏反作弊的软硬件，从未授权任何个人或第三方机构以本团队名义在网络平台售卖软硬件，也从未以任何形式宣传本团队的技术可以用于通过游戏反作弊，DC论坛中的任何行径均与本团队无关，我们只作学术性的技术分享。

---

先对LeechAgent作一个简单的介绍吧！LeechAgent 是 LeechCore 项目中的一款远程内存获取工具，替代传统的 DMA 方法。它通过在目标主机上加载内核驱动，利用 MS-RPC 或 gRPC 协议与控制机通信，允许远程执行内存获取和分析操作。也就是说，双机转换与内存其实没有多大的区别，仍然是主机需要留下驱动的项目，能通过VT-d/IOMMU检测也仅仅是因为其是内存项目。

以下是LeechAgent 双机转换部署教程，请辩证性学习，教学目的是让你们不要进行作弊！不要进行作弊！不要进行作弊！

>https://github.com/ufrisk/LeechCore/wiki/LeechAgent

>双击转化 github地址

### 1. 前期准备

在开始之前，确保你的系统满足以下要求：

• 操作系统 ：Windows 10（X86_64架构）。 

• 管理员权限 ：你需要具有管理员权限以进行安装和服务配置。 

### 2. 依赖工具安装

LeechAgent 依赖以下工具和库：

#### 2.1 Python 环境

LeechAgent 使用嵌入式 Python 环境。如果你没有特别需求，安装时可以使用自带的 Python。如果需要手动配置 Python 环境，请参考以下步骤：

• 确保你的机器上安装了 Python（版本 3.x，最好与 LeechAgent 自带的版本一致）。 

• 在  LeechAgent\Python  文件夹中，应该包含所需的 Python 运行时和依赖库。 

#### 2.2 WinPMEM（内存捕获工具）

• WinPMEM  是默认用于服务模式下的内存捕获工具。你可以通过以下链接下载它： 

    ◦ WinPMEM ：WinPMEM 下载链接 

• 将其放置在合适的文件夹内，通常是  LeechAgent\  或  Windows\System32 。 

#### 2.3 DumpIt（交互式内存转储工具）

• DumpIt  是另一个用于内存捕获的工具，适用于交互模式。你可以从 Comae DumpIt 官方网站 下载。 

#### 2.4 其他依赖文件

• 如果你的 LeechAgent 使用 FPGA 设备，则需要  `FTD3XX.dll` 。 

• 如果需要使用 Hyper-V 的保存状态文件，则需要  `vmsavedstatedumpprovider.dll `。 

### 3. LeechAgent 安装

#### 3.1 解压并安装 LeechAgent

1. 将上传的  `LeechAgent_files_and_binaries_v2.22.3-win_x64-20250913.zip`  解压到一个目录，推荐路径为  `C:\LeechAgent` 。 

2. 解压后，目录中会包含以下重要文件： 

    ◦ leechagent.exe ：主程序 

    ◦ leechagent_config.txt ：配置文件 

    ◦ leechcore.dll ：核心库 
 
   ◦ 以及多个依赖文件和插件 

#### 3.2 配置文件修改

在解压的文件中，找到 leechagent_config.txt，这是 LeechAgent 的配置文件。你需要根据自己的需求进行修改：

• 启用  gRPC ：如果你需要启用 gRPC，修改配置文件如下： 
• `_-grpc -grpc-tls-p12 <tls_server_cert_p12_pfx_file> -grpc-tls-p12-password <p12_password> -grpc-client-ca <client_cert_ca_file>`
其中  `<tls_server_cert_p12_pfx_file> ` 和  `<client_cert_ca_file> ` 是你在使用 mTLS 时需要配置的证书文件路径。 

#### 3.3 安装为服务

如果你想将 LeechAgent 安装为 Windows 服务，可以使用以下命令：`leechagent.exe -install`

这将会将 LeechAgent 安装为服务，并在系统启动时自动启动。

#### 3.4 启动 LeechAgent
你可以通过以下命令启动` LeechAgent：leechagent.exe -start`

此命令会启动 LeechAgent，并开始运行内存捕获工作。

### 4. PCILeech 主机端配置和 LeechAgent 连接（软件方式）

#### 4.1 概述

在 软件方式 下，PCILeech 不依赖硬件设备，而是通过软件工具（如 WinPMEM 或 DumpIt）来进行内存捕获。通过 LeechCore 库，PCILeech 可以使用这些软件工具在主机端和目标系统之间进行内存捕获。

#### 4.2 安装 PCILeech

##### 4.2.1 解压文件并准备工具

1. 将上传的  `pcileech-master.zip`  文件解压到适当的目录，例如 `C:\PCILeech` 。 

2. 解压后，你会看到以下文件和文件夹： 
   
 ◦ pcileech.exe ：主程序文件，用于内存捕获。 
   
 ◦ pcileech.sln ：Visual Studio 解决方案文件，用于构建 PCILeech（如果需要自定义或编译）。 
   
 ◦ readme.md ：项目说明文件。 
   
 ◦ 其他文件：包括必要的库和插件。 

##### 4.2.2 配置 WinPMEM 或 DumpIt

• WinPMEM ：这是在 Windows 环境下进行内存捕获的工具。下载并配置 WinPMEM： 

    ◦ WinPMEM 下载链接 

• DumpIt ：如果你选择使用 DumpIt 作为内存捕获工具，可以从以下链接获取： 

    ◦ DumpIt 下载链接 

这两种工具将作为内存捕获工具与 LeechAgent 和 PCILeech 配合使用。

##### 4.2.3 配置命令行参数

使用 WinPMEM 或 DumpIt 时，不需要额外的硬件支持。通过配置命令行参数来启动内存捕获。

#### 4.3 配置 PCILeech 与 LeechAgent 的连接

#####4.3.1 连接方式

• WinPMEM 或 DumpIt ：在目标系统上运行  LeechAgent ，并启用相应的内存捕获方法。LeechAgent 将通过 gRPC 或其他通信方式与主机端的  PCILeech  进行连接。 

##### 4.3.2 配置 LeechAgent

1. 编辑 LeechAgent 配置文件 `leechagent_config.txt` ： 
  
  ◦ 配置文件需要启用  WinPMEM  或  DumpIt  作为内存捕获方法。 
  
  ◦ 如果启用  gRPC ，可以通过以下配置指定： 
 
   ◦ `-grpc -grpc-tls-p12 <tls_server_cert_p12_pfx_file> -grpc-tls-p12-password <p12_password> -grpc-client-ca <client_cert_ca_file>`
2. 启动 LeechAgent ： 在目标系统上运行  LeechAgent ，并指定内存捕获模式。确保 LeechAgent 配置文件已正确设置并启动。 

#### 4.3.3 启动 PCILeech

1. 启动 PCILeech ： 在主机端，运行以下命令启动  `PCILeech ：pcileech.exe -start `

2. PCILeech 将连接到目标系统上的  LeechAgent ，并启动内存捕获。通过软件方式， PCILeech  会触发  WinPMEM  或  DumpIt  在目标系统上执行内存转储操作。 

#### 5. 内存捕获与数据处理

#### 5.1 内存捕获模式

• WinPMEM 模式 ：如果选择  WinPMEM ，PCILeech 将通过  LeechAgent  启动该工具并进行内存捕获。此模式适用于远程内存捕获。 

• DumpIt 模式 ：如果选择  DumpIt ，PCILeech 将启动该工具，并进行内存捕获。该模式适用于没有硬件支持的环境。 

#### 5.2 内存转储文件格式

PCILeech 支持多种内存转储文件格式，如 RAW 或 EWF。可以通过以下命令指定文件格式：pcileech.exe -format raw -dumpfile memory.raw内存转储文件将保存在指定路径，并可用于后续分析。

#### 5.3 查看捕获的内存

捕获的内存可以通过 memprocfs 或其他内存分析工具进行查看和分析。你可以使用 memprocfs 访问和分析内存转储文件：python memprocfs.py memory.raw

通过以上步骤，你应该能够通过 软件方式（使用 WinPMEM 或 DumpIt）配置并启动 PCILeech 和 LeechAgent，从目标系统中进行内存捕获，剩下与软件进行接入的步骤这里就不说了。

教程都很简单，但有一个关键点需要补充。LeechAgent 是需要通过加载内核驱动来访问目标机内存，如果你想做一个不一样的内核驱动来读取数据，那得自己多努努力力。这里不提供驱动编写的教程，这一点得再次说明，包括NTB在类的方案都需要你自己有能力获取，编写一些东西，不是单纯看教程能弄出来的。

许多读者认为笔者在撰写这些科普内容时是为了帮助作弊玩家。其实，笔者试想通过这个话题，希望大家能够更清晰地理解背后的原理，从而避免被类似FPGA-FANG之类的人骗钱，笔者从未在此公众号进行任何盈利行为，所以后台也不需要问笔者多少钱可以帮忙解决。

在 LeechAgent 部署和运行过程中，百分百会留下可被检测的痕迹，尤其是涉及内核驱动加载和内存操作的部分。首先，网络流量是一个关键的监控指标。LeechAgent 与控制机之间的通信通常通过特定端口进行，因此可以通过监控目标机与控制机之间的端口流量来发现异常活动。如果发现这种流量的波动或异常，基本上是 双机转换 运行的迹象，尤其是在使用 gRPC 等通信协议时，流量波动较为明显。

其次，系统日志也可以检测 双机转换 。定期审查系统日志，特别是与 内核驱动加载 相关的记录，可以直接识别是否有未经授权的驱动被加载。分析日志中有关驱动加载的事件，就能检测到 LeechAgent 启动时加载的 WinPMEM 等驱动痕迹，这些日志信息是非常显著的，甚至不需要专门的反作弊工具，使用常规的日志分析工具也能够轻松识别，某心查挂都可以做到。此外，还可以通过监测内存操作、进程行为以及异常驱动加载等方式来判断是否存在 双机转换。更多的方式方法就不在这里阐述，笔者个人都可以想出这几点，反作弊部门的解决方案会更加完善。

总而言之，双机转换没有拉闸的原因仅仅是反作弊的重心没有完全移至到这一方面。这么多年的反作弊与内存的对抗经验，他们只需要复用即可让炒作沸沸扬扬的双机转换集体拉闸。

说完了双机转换，这里再说一下，宣传依靠副机过VT-d/IOMMU检测的这些软件。然而，这种仿佛软件只在副机运行，通过pcileech传输就万事大吉的说法存在严重误导。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E5%8F%8C%E5%87%BB%E8%BD%AC%E6%8D%A22.jpeg" width="25%" />
</p>

首先，反作弊系统并不仅仅依赖 VT-d / IOMMU 检测来保护内存。虽然 VT-d / IOMMU 确实能够限制外部设备直接访问主机内存，但反作弊系统的监控不仅限于硬件层面的防护。它还使用内存完整性扫描、内存数据分析、进程行为监控和驱动程序检测等多层次的方式进行防护。因此，即使副机通过 PCILeech 等工具对主机内存进行篡改，反作弊系统依然能够通过实时监控内存内容和进程行为来发现异常，难以完全绕过这些软件层面的监控。

此外，内存篡改本身就是一种容易被检测的行为。反作弊系统能够识别不受信任进程或设备的内存写入操作，并通过防护措施进行拦截。同时，反作弊系统还会监控驱动程序的加载情况，若副机加载未经授权的驱动，系统会立刻检测并阻止。

关于 VT-d / IOMMU 绕过的可能性，攻击者或许可以通过硬件配置漏洞绕过 IOMMU，例如 IOMMU 配置错误 或未启用控制寄存器，从而使外部设备能够访问不应访问的内存区域。这类漏洞虽然存在，但现代平台和操作系统大多数已经修复了这些安全问题，因此这种攻击方式变得较为罕见。另外，攻击者也可能尝试修改 MMIO 或 I/O 映射表 来让设备访问不受保护的内存区域，但这同样受到现代系统防护机制的限制。

所以，也不要再简单地把 E某I新框架 当作内存软件来看待。软件开发领域同样存在技术高手，正如 R某Y 在第一时间成功实现了 CR3 解密一样。理论上的可能性一旦被揭示出来，就有可能在工程上落地，成为现实！

本期的内容就在这里，后续的内容笔者也不知道该写什么了，有什么感兴趣的内容可以后台私信或者评论区留言，谢谢大家！切记，科普文章只是给你们科普，而不是用于作弊，请不要作弊！请不要作弊！请不要作弊！