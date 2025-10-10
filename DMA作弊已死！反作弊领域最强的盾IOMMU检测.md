<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU%E5%B0%81%E9%9D%A2.jpeg" width="100%" />
</p>

随着腾讯在2025年6月推出的CPU虚拟化功能（IOMMU检测）进一步的落实，标志着从2016年兴起的DMA作弊的落幕。笔者是非常乐意见到这一局面，非常拥护并支持腾讯在反作弊领域严厉打击的行为。这里，笔者仅在学术角度上，从攻击者的角度 ，探讨几种反制或者正常通过IOMMU检测的方案。

提前申明，本团队从未发布过任何涉及能通过游戏反作弊的软硬件，从未授权任何个人或第三方机构以本团队名义在网络平台售卖软硬件，也从未以任何形式宣传本团队的技术可以用于通过游戏反作弊，DC论坛中的任何行径均与本团队无关，我们只作学术性的技术分享。

---

## 第一种，DMA圈中经常提到的，支持双开不死号不踢的固件。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU1.jpeg" width="50%" />
</p>

实际上这种固件是完全不存在且不可能存在的。IOMMU/VT-d 的访问裁决在主机侧硬件完成（基于 Source ID/RID、PASID 等），设备固件既不能编程 IOMMU 上下文，也不能伪造由 Root Complex 分配的源标识。

DMA-Hunter 把关键页在IOMMU 页表上设为拒绝（并配合 EPT 做 CPU/VM 内视角的隔离与审计），任何设备发起的 DMA 访问都必须过这道硬件关，固件没有决定权。
说到这里，之前所谓的“ZeroLink二代全息”拉踩我们的主要观点——修改ACPI表一定能通过IOMMU/VT-d检测，是非常莫名其妙的指责，两者没有任何关联性。这在里警醒读者，不要相信有所谓能通过IOMMU/VT-d检测的固件，技术上压根不存在。

## 第二种，使用某种新型的透传硬件，通过IOMMU检测。

在DMA圈中比较风靡的某些加密板也被不法商户宣传过可以通过IOMMU/VT-d检测，例如某H2，某200T等。这里仅以某个品牌的，所谓透传板为例，以下是其在某鱼对外出售加密板的产品实拍图。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU2.jpeg" width="50%" />
</p>

如果其所有产品都如这块产品实拍图一样，那么其产品就并不是“中间人攻击”（透传）设备，无PLX/桥或重定时器，Artix-7仅PCIe2.0旁挂DMA；主链路金手指至x16直通，缺参考时钟/侧带与75W供电，无法承载RTX3090的PCIe4.0×16透明转发，实为延长+旁路DMA

再比如某产品，板上只有两颗核心芯片：银色的是桥接芯片，标注 XC7A200T 的只是做 DMA 的旁路器。从走线看，金手指的通道先直达银色桥接芯片，再“一分二”分别去 XC7A200T 和 NVMe 硬盘——数据并未串联经由 XC7A200T。也就是说它是桥接芯片做的透明桥接结构：下游挂了两个设备，一个处于静默（DMA）状态，另一个是正常 NVMe 硬盘，并非真正的 MITM，故而通过不了IOMMU/VT-d检测。当然，据笔者了解，其作者以及社区都未宣传其产品可以通过IOMMU/VT-d检测，大多数是二手或者三手的不法商贩在对外宣传中采用的夸大话术。

这也是DMA圈中最让人感到痛心的事情，充满各种诈骗的行为，较近发生的所谓某geX的跳票跑路等。笔者严厉控诉诸如此类欺骗消费者的诈骗行为！！！

## 第三种，实际意义上开启IOMMU，用各种办法干掉VT-d的功能，

清空/隐藏dram表头，例如某众无盘，某鱼上出售的某s软件。笔者对某众无盘不是特别了解，仅在之前听说可以通过清空/隐藏dram表头，这里不做过多展开。任何软件都会有主机留下的驱动痕迹，某鱼上出售的某s软件的多次拉闸无一证明了腾讯反作弊的决心与能力，通过软件清空/隐藏dram表头是行不通的。

利用某些主板的漏洞，篡改bios，篡改寄存器来实现VT-d无功能。这一点本在2025年9月16日之前的更新是可行，但随着新版本的更新，这一条路也被堵死。

研究主板排线，物理断开某些排线使IOMMU失效。原理上可行，但开发成本高昂，所以笔者没有深入研究，这里按下不表。但这里闲语几笔，某些品牌的主板实际不存在IOMMU/VT-d功能，且有人实践过，这可以证实物理断线的原理是有效的，感兴趣的读者可以自行去了解，这里不做推荐。

CPU屏蔽针脚(有效性存疑)，且被人说其屏蔽针脚后会出现数据漏读的情况，加上较高的设备风险，也是走不通的路。
但是，以上三种解决办法都被腾讯新的EPT内存标记所限制。在开启VTD/IOMMU检测后，核心内存被标记，禁止DMA，以下是笔者的研究简报，感兴趣的读者可以自行复刻。

>DMA-Hunter 研究简报

>工具

>• 三角洲行动DMA-Hunter（Hypervisor 级反作弊） 

>• VT-x / EPT、IOMMU（DMA 访问控制） 

>• RDMA 栈 

>平台

>• 主机：技嘉 X870 魔鹰 + Ryzen 9 9950X；Mellanox CX314A（MCX314A-BCCT，40 Gb） 

>• 下游 PC：技嘉 X870 魔鹰 + Ryzen 7 9700X；同款 CX314A 

>• 目标应用：游戏进程（人物位置信息等关键内存页） 

>流程

>1. 启用 VT-x/EPT 与 IOMMU，启动三角洲行动(DMA-Hunter)。 

>2. 三角洲行动进程自动将游戏关键页标记为 “DMA-不可访问”（CPU 仍可正常读写）。 

>3. 下游通过 RDMA 尝试注册/映射并读取上述页。 

>4. 监控 Hypervisor：捕获外设对受保护页的访问（EPT/IOMMU 触发异常→VM-Exit 记录）。 

>结果

>• 受保护页无法被 RDMA 注册/映射；RDMA 读写尝试被拦截。 

>• Hypervisor 成功捕获并审计对关键页的 DMA 访问企图。 

>• 游戏正常运行，CPU 侧访问不受影响。 

>结论

>DMA-Hunter 通过 EPT+IOMMU 的页级策略与 VM-Exit 监控，有效阻断 DMA 类外挂对关键游戏内存的 DMA/RDMA 读取。

## 第四种，实际上bios关闭IOMMU，通过各种办法欺骗反作弊已经开启IOMMU。

U盘，魔改bios，就是基于虚构一个表头，通过表头欺骗反作弊已经开启IOMMU。笔者目前了解的情况是，U盘，魔改bios已成冢中枯骨。无论是售价500元的U盘还是公益开源的U盘在2025年9月17日均被反作弊检测，意味着U盘，魔改bios这一条路的逐步封闭。在这里也请读者擦亮眼睛，别被所谓的技术大牛所骗。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU3.jpeg" width="50%" />
</p>

通过修改内存(直接修改/dma/rdma)，这一部分双关可过的都是软件，目前没听说一直稳定，都是你方唱罢我登场，不建议使用。

这里提一下通过副机过IOMMU/VT-d检测，基本和在主机过没有区别，数据最终都是要到主机里面去，和DMA作弊不一样，DMA作弊只是融合投影到屏幕和控制鼠标盒子，副机过IOMMU/VT-d检测最终一定是到主机，和主机内存或者其他的办法没有本质区别。

以下是某个通过副机过IOMMU/VT-d检测的开源方案。整个开源过程就更好笑了，免费的西格玛壳子被人破解后红温开源🤣现在较火的某Sa也是基于这个原理这个方案，同样的被人破解了🤣

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU4.png" width="50%" />
</p>

>https://github.com/kEv1nZ0/VTD-Bypass

>VT-d bypass github地址

## 第五种，跳出dma方案，改用监听方案。

pcie分析仪作为显卡和主板的中间设备，虽然有信息量大，有效信息量少，信息不全等缺点，但是原理实际可行。有FPGA开发能力的可以尝试，但是需要额外的软件，以及承担高昂的设备成本，10w人民币以上的设备成本，软件开发成本不计，基本不可能用于DMA作弊的商业化。

hmtt-计算机内存总线行为监测设备，也是基本实现不了，所谓的hptt与hmtt没有任何关联，名称属于硬蹭，这里也不做过多阐述。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU5.png" width="50%" />
</p>

从路由器监听数据并从游戏机获取密钥，路由器解密数据包的开发成本也非常高，基本不可能实现商业化。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU6.png" width="50%" />
</p>

## 第六种，目前比较火热的双机内存与双机转换。

无论其如何其名，都改变不了其主机使用驱动或其他手段，读取主机内存的行为，这一行为并非合法的DMA，而是涉及了侵入，非法控制计算机信息系统程序，是不合法的，这里不做多展开。

根据笔者了解，双机内存与双机转换能在反作弊面前存活的也不多，无论非法商贩怎么夸大宣传其的稳定性，都改不了最终被反作弊检测的事实。

双机转换整个项目都处于开源状态，这里贴一下这个项目的github，读者感兴趣可自行查看，也帮读者简单的汇总下信息，也提醒下读者，不要把这些技术想的很高大上，简单包装就可以伪装成技术大牛，海外作者，震撼上市，稳定拉闸🤣

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/IOMMU7.png" width="50%" />
</p>

LeechAgent/LeechCore 可以远程协调内存采集，常用的本地采集器之一是 WinPmem：它会把一个内核驱动（kernel driver）临时加载到系统，从内核态直接读取物理内存并导出给用户态工具或远程客户端。

>https://github.com/ufrisk/LeechCore/wiki/LeechAgent

>双击转化 github地址

絮叨了这么多，笔者自认为将目前已知DMA圈内通过IOMMU/VT-d检测的办法简述了一遍。当然还存在着通过火绒，剪切，cnc，断网，重置环境等办法通过IOMMU/VT-d检测，但这些办法并不能完全无风险的通过反作弊的探察，正如标题所说，DMA作弊已死！

 是非成败转头空。 青山依旧在，几度夕阳红。真的没有通过IOMMU/VT-d检测的方案吗？肯定是有的，但是市场和反作弊的大手注定不会让这种方案大众化，重新回到凭借你的坚强与毅力寻找完美方案的年代了

QuantumStealth团队

2025年9月18日