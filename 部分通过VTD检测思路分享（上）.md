<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A%E5%B0%81%E9%9D%A2.jpeg" width="100%" />

上篇文章《DMA已死！反作弊领域最强的盾IOMMU检测》中，笔者罗列了部分通过VT-d/IOMMU检测的思路，今天收集了部分读者之间的问题进行回答，回应一些争议性的言论以及最重要的部分——分享通过VTD检测思路。

提前申明，本团队从未发布过任何涉及能通过游戏反作弊的软硬件，从未授权任何个人或第三方机构以本团队名义在网络平台售卖软硬件，也从未以任何形式宣传本团队的技术可以用于通过游戏反作弊，DC论坛中的任何行径均与本团队无关，我们只作学术性的技术分享。

---

首先是回应昨天笔者在评论区回应读者的一个争议性言论，关于E某I新框架的具体情况。这里向E某I道歉，发言确实武断了，后续我们在复现Ept内存标记时，发现只有部分加密账号才会有这种情况，反作弊对于内存标记还在进行灰度测试，所以大规模的掉效果还没有出现。万一真的有通过其他途径绕过VT-d/IOMMU检测读取本机数据呢？所以在这里郑重道歉🖐️😭🖐️再也不乱说了。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A1.png" width="50%" />

这里也得再回应下，无论从历史文件还是技术原理上，外面流程的所谓开源“全息隐藏”固件与本团队无任何关联，仅是名字上的雷同,技术原理以及所烧录的bin文件无任何共同点，这一点可以参考历史文章申明中给出的举证。我们的技术从发布至今，没有任何被破解，被开源，被反制的情况。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A2.webp" width="50%" />

2025年5月3日 Logo落地聊天记录

基于主板侧对内存进行“旁路采集”的思路，对应学术界常见的 HMTT（Hybrid Memory Trace Tool） 等 DIMM-snooping 方案。从理论机理上，它能在内存条与内存控制器之间捕获访问轨迹，用于研究与性能分析；但从工程与产业角度，HMTT 属于学术原型/研究平台，缺乏可规模供货的商业化生态与作弊所需的软件土壤，因此并不现实作为商业化作弊途径。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8B%E9%85%8D%E5%9B%BE1.jpeg" width="50%" />

更关键的是，这类“总线侧监听”并非绕过“内存加密”的方法：当前主流平台提供 AMD SME/SEV 与 Intel TME/MKTME/TME-MK 等硬件级内存加密能力，当这些能力被启用时，内存控制器会对写入DRAM的数据加密、读出时解密，因此 DIMM 总线侧只能看到密文，并不能直接获取可用明文数据。

>https://zhuanlan.zhihu.com/p/429055957

>Intel TME和AMD SME相关科普

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A3.png" width="50%" />

该读者所叙述的使用不带VT-d/IOMMU功能的CPU通过VT-d/IOMMU检测是有理论依据的。但是现实很残忍，即使使用了无功能的CPU，也不能通过VT-d/IOMMU检测。笔者使用Z97与i7-4770k作为测试平台，在bios打开虚拟化且bios没有VT-d选项的情况下，反作弊默认未开启VT-d/IOMMU，仍然跳弹窗阻止进入游戏。令人感到非常好笑的是，Z97与i7-4770k是满足该游戏的最低运行配置🤡🤡🤡难道我们穷哥们不配玩游戏嘛？

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A5.jpeg" width="50%" />

花开两朵，各表一枝，言论回应与读者回答的内容到此结束，接下来继续讨论通过VTD检测思路。


上篇文章中提到了售价500元的U盘通过VT-d/IOMMU检测，其群主在被检测后仍然在找各方面的理由。这里笔者也分享一下U盘的基本做法，以笔者粗鄙的见解以及收集对比了4份此类售卖500元U盘的文件，笔者认为，U盘被反作弊检测的原因仅是其rba（Register Base Address）被反作弊所特征，更改rba应该就能通过VT-d/IOMMU检测。以下是制作U盘教程以及基本思路。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A6.jpeg" width="50%" />

第一步，用rw-everything 采集工具，选择 ACPI

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A7.png" width="50%" />

第二步，INTEL选DMAR ，AMD选IVRS,选择保存bin文件

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A8.png" width="50%" />

第三步，把保存的bin文件拖到iasl或开源的工具里生成dsl文件

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A9.png" width="50%" />

第四步，用记事本或其他软件打开你的.dsl文件 修改Register Base Address （后三位000不要改）

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A10.png" width="50%" />

第五步，将改好的dsl文件拖进去

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A11.png" width="50%" />

第六步，其会自动生产一个.aml

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A12.png" width="50%" />

最后，用aml文件配合一些其他工具生成U盘引导文件。如果算的上关键可能是U盘引导文件的形成，但这个也是基本开源，很容易找到，所以笔者不太理解售卖500元且不限制名额的原因。

这里再探讨一种通过显卡通过VT-d/IOMMU检测的方案，通过扩展卡转接显卡和DMA。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A13.png" width="50%" />

这类“过 VTD”的扩展卡串接论点的根本问题在于：即便个别主板上看似有效，也只是因固件/ACPI 将 CPU 直连的 PEG 端口漏纳入 IOMMU 重映射（或直通、缺 ACS）造成的实现缺陷，而不是“反作弊无法分辨显卡与 DMA”。
而且在开启VTD时，不可能存在显卡和DMA走一个数据。下游每个交换机端口是一个下游节点，显卡和DMA设备id都不一致，不可能整合到一起，整合到一起链路都协商不来，且DMA设备id是2.0X1，显卡设备id是5.0X16， 不可能挤占同一个id。

现在有一种可行性很大的通过显卡通过VT-d/IOMMU检测的方案，这里分享一下。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A14.jpeg" width="50%" />

红色为CPU直连，蓝色为ASM4242转接。这里因为有些平台在架构与固件上把 CPU 直连的 PEG 端口（显卡插槽）未纳入 IOMMU 的重映射路径（或在 DMAR/IVRS 中被漏标/直通），再叠加端口或分线器缺少 ACS，使该槽位的 DMA 事务可直达内存而不经 IOMMU 管控。思路说的很简洁，但是笔者相信有聪明才智的你一定可以理解我的意思。验证这个想法也非常简单，拆下你的显卡，使DMA直插显卡卡槽，在使用核显的情况下，进行测试。

<p align="center">
  <img src="https://github.com/realquantumstealth-hub/realquantumstealth-images/blob/main/%E6%80%9D%E8%B7%AF%E4%B8%8A15.png" width="50%" />

这里对这俩种显卡方案都做一个提醒，任何涉及显卡的方案均看主板策略，到底有没有把显卡卡槽划归IOMMU管理。同样的，之前提到过，部分主板可以双开不受VT-d/IOMMU影响也是这个原理，该卡槽未划归IOMMU管理。

还有更多方案这里就按下不表了，例如我们团队之前提到过的ntb(Non-Transparent Bridge)方案等等，包括开发一个Type-1 Hypervisor虚拟机云云，都是目前已经可以通过VT-d/IOMMU检测，落到实际的方案。

以上，就是本期的内容，之后的内容会是部分通过VTD检测思路分享的续篇以及如何部署属于你自己的双击转换，感兴趣的可以点点关注，我们一起探讨学术内容。

苍山如海，残阳如血，事务总是从低级向高级、从简单向复杂、从旧质向新质发展，这是事务内在矛盾运动的必然结果。加油吧！有聪明才智的读者们，你们一定也能找到属于你的方案！

QuantumStealth团队

2025年9月21日
