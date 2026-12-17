# 电台广播系统：FM 与 AM 的技术原理

> **文档角色**：详情文档（电台主题的内容主体，FM/AM 原理在此唯一详述）
> **返回导航**：[电台知识图谱](电台知识图谱.md) · [知识图谱总览](知识图谱-总览.md)
> **关键词**：广播 · 电磁波 · FM · AM · 调制 · 解调 · 频谱分配

本文档完整梳理调幅（AM）与调频（FM）广播的核心原理，涵盖频率单位、调制方式、波段划分、信号收发链路、解调实现、立体声编码与带宽计算。相关的概念导航见[电台知识图谱](电台知识图谱.md)，数字广播与接收技术见[数字广播与接收技术](数字广播与接收技术.md)。

---

## 1. 概述

AM 与 FM 是两种模拟调制广播方式，其根本差异在于**被调制的载波参数不同**：AM 改变载波的**振幅**，FM 改变载波的**频率**。这一差异进一步决定了两者在音质、抗干扰能力、传播距离、立体声支持等方面的表现。[-1](https://cloud.kepuchina.cn/newSearch/imgText?from=1&id=6921838168773246976&is_self=2#1)[-3](https://iopscience.iop.org/book/mono/978-0-7503-5212-3/chapter/bk978-0-7503-5212-3ch13.pdf#2)

| 特性 | AM（调幅） | FM（调频） |
| --- | --- | --- |
| 调制对象 | 载波振幅 | 载波频率（振幅恒定） |
| 典型波段 | 中波，约 535 kHz – 1.7 MHz | 甚高频，约 88 – 108 MHz |
| 音质 | 带宽窄，适合语音/谈话 | 带宽宽，适合音乐 |
| 抗幅度干扰 | 弱，易受电气噪声影响 | 强，对幅度噪声免疫 |
| 传播方式 | 地波 + 绕射，覆盖范围大 | 视距传播，覆盖范围小 |
| 立体声 | 通常为单声道 | 支持立体声 |
| 夜间干扰 | 易受远处同频台干扰 | 基本无此问题 |

---

## 2. 基础概念

### 2.1 频率与 Hz

**Hz（赫兹）是频率的单位**，表示每秒钟周期性变化的次数：1 Hz = 每秒 1 次振动或循环。常用倍率单位为 kHz（10³ Hz）、MHz（10⁶ Hz）、GHz（10⁹ Hz）。

广播电台所说的“频率”即以 Hz 的倍数表示：

- AM 波段：535 kHz – 1.7 MHz，每秒振动几十万至上百万次。
- FM 波段：88 – 108 MHz，每秒振动约一亿次。

### 2.2 波长与传播特性

频率与波长成反比。FM 的波长比 AM 短得多，由此产生不同的传播特性：AM 波长长、绕射能力强、覆盖远；FM 波长短、接近视距传播、覆盖范围小但音质好。

---

## 3. 调制方式

### 3.1 AM（调幅）

使高频载波的**幅度**随音频信号变化，工作于中频波段（中波），通常为 535 kHz – 1.7 MHz。[-4](https://gxt.hunan.gov.cn/gxt/wxd_ycl/hyzx_ycl/kpyd_ycl/201202/t20120222_8127999.html#1)

- **音质**：带宽较窄，频率响应有限，适合谈话类节目。[-5](https://www.acma.gov.au/sites/default/files/2019-06/future_delivery_of_radio_services_docx.docx#2)[-7](https://www.crms.go.kr/lay1/S1T456C458/contents.do#1)
- **覆盖**：波长较长，可绕过建筑物与山丘等障碍，并通过地波传播，覆盖范围广，适合大范围或偏远地区广播。[-3](https://iopscience.iop.org/book/mono/978-0-7503-5212-3/chapter/bk978-0-7503-5212-3ch13.pdf#2)[-5](https://www.acma.gov.au/sites/default/files/2019-06/future_delivery_of_radio_services_docx.docx#2)[-8](https://www.ofcom.org.uk/__data/assets/pdf_file/0023/71762/july16_invitation_for_cr_applications_on_am.pdf#1)
- **抗干扰**：易受电器火花、闪电等幅度噪声污染；夜间易受远处电台同频干扰。[-3](https://iopscience.iop.org/book/mono/978-0-7503-5212-3/chapter/bk978-0-7503-5212-3ch13.pdf#2)[-8](https://www.ofcom.org.uk/__data/assets/pdf_file/0023/71762/july16_invitation_for_cr_applications_on_am.pdf#1)

### 3.2 FM（调频）

使高频载波的**频率**随音频信号变化，幅度保持不变，工作于甚高频波段，通常为 88 – 108 MHz。[-4](https://gxt.hunan.gov.cn/gxt/wxd_ycl/hyzx_ycl/kpyd_ycl/201202/t20120222_8127999.html#1)

- **音质**：带宽更大、频率响应更宽，适合音乐节目。[-5](https://www.acma.gov.au/sites/default/files/2019-06/future_delivery_of_radio_services_docx.docx#2)[-7](https://www.crms.go.kr/lay1/S1T456C458/contents.do#1)
- **抗干扰**：对幅度噪声有很强免疫力，接收更干净。[-3](https://iopscience.iop.org/book/mono/978-0-7503-5212-3/chapter/bk978-0-7503-5212-3ch13.pdf#2)[-5](https://www.acma.gov.au/sites/default/files/2019-06/future_delivery_of_radio_services_docx.docx#2)[-9](https://www.taylorfrancis.com/chapters/mono/10.4324/9780240824628-19/engineering-john-hendricks-bruce-mims?context=ubx#1)
- **覆盖**：波长较短，以视距传播为主，覆盖范围通常局限于城市及周边；发射天线可做得很小，便于架设在屋顶等位置。[-2](https://www.sciencedirect.com/science/chapter/bookseries/abs/pii/S0065253908611087#1)[-3](https://iopscience.iop.org/book/mono/978-0-7503-5212-3/chapter/bk978-0-7503-5212-3ch13.pdf#2)[-5](https://www.acma.gov.au/sites/default/files/2019-06/future_delivery_of_radio_services_docx.docx#2)
- **立体声**：更容易实现立体声广播。[-7](https://www.crms.go.kr/lay1/S1T456C458/contents.do#1)[-8](https://www.ofcom.org.uk/__data/assets/pdf_file/0023/71762/july16_invitation_for_cr_applications_on_am.pdf#1)

---

## 4. 波段划分与频率指配

### 4.1 划分机制

波段并非按节目类型分配，而是先由国际电信联盟（ITU）划定广播业务的频率区间，再由各国在区间内按频道间隔分配给具体电台。节目内容与频段之间不存在绑定规则，音质差异是后续自然匹配的结果：FM 音质好，多承载音乐；AM 覆盖远，多承载谈话与新闻。[-4](https://gxt.hunan.gov.cn/gxt/wxd_ycl/hyzx_ycl/kpyd_ycl/201202/t20120222_8127999.html#1)

从历史与技术角度看，AM 广播出现远早于 FM。受早期技术限制，AM 被安排在较低的中频波段（约 535–1705 kHz）；FM 由埃德温·阿姆斯特朗发明，初衷是获得高保真、无静电干扰的音乐广播，因此被安排到更高的甚高频波段（88–108 MHz）。

### 4.2 频道间隔与频率指配（以美国 FCC 规则为例）

**FM 波段**

- 范围：88.0 – 108.0 MHz，共 100 个频道。
- 每个频道带宽 200 kHz。
- 中心频率自 88.1 MHz 起以 0.2 MHz 递增，台标频率以 .1、.3、.5、.7、.9 结尾（如 88.1、88.3、88.5）。[-1](https://www.fcc.gov/media/radio/fm-frequencies-end-odd-decimal#1)
- 其他国家可能采用偶数小数（如 106.2 MHz）。[-1](https://www.fcc.gov/media/radio/fm-frequencies-end-odd-decimal#1)

**AM 波段**

- 范围：540 – 1700 kHz，以 10 kHz 为步进分配（540、550、560……）。[-1](https://www.fcc.gov/media/radio/fm-frequencies-end-odd-decimal#1)
- 每个电台最大带宽 10 kHz（中心频率上下各 5 kHz）。[-1](https://www.fcc.gov/media/radio/fm-frequencies-end-odd-decimal#1)
- 欧洲及部分亚洲国家使用 9 kHz 间隔。[-1](https://www.fcc.gov/media/radio/fm-frequencies-end-odd-decimal#1)

具体频率由各国无线电管理机构（如美国 FCC、中国工信部无线电管理局）通过**频率指配**确定，规划时需考虑：

- **同频与邻频干扰**：同一或邻近地区电台不得使用相同或过近的频率。
- **覆盖范围与功率**：AM 电台按覆盖类型（城市、区域、广域）分配不同功率和频率。[-13](https://www.itu.int/dms_pub/itu-r/md/15/wrs16/c/R15-WRS16-C-0023!!PDF-C.pdf#1)
- **国际协调**：无线电波跨国传播，相邻国家需协调频率，例如中美洲与加勒比地区的 AM 规划协议 RJ81。[-13](https://www.itu.int/dms_pub/itu-r/md/15/wrs16/c/R15-WRS16-C-0023!!PDF-C.pdf#1)

### 4.3 中国的波段范围

中国采用的波段范围与国际常见标准略有差异：

- **AM（中波）**：526.5 – 1606.5 kHz，频道间隔 9 kHz（不同于美国等地区的 10 kHz）。[-3](https://patentimages.storage.googleapis.com/c1/f7/52/f5a91dadd88819/CN112104100A.pdf#2)[-6](http://www.srrc.org.cn/srrc/pdf/%e5%b7%a5%e4%bf%a1%e9%83%a8%e6%97%a02016379%e5%8f%b7-2%e8%b0%83%e5%b9%85%e5%b9%bf%e6%92%ad%e7%9b%91%e6%b5%8b%e6%96%b9%e6%b3%95.pdf#1)
- **FM**：87 – 108 MHz（部分资料记作 87.5 – 108 MHz），频道间隔同为 200 kHz。[-1](https://gbdsj.gd.gov.cn/dawenku/gb/content/post_4883698.html#1)[-2](https://cloud.kepuchina.cn/h5/detail?id=6969029918801186816#1)[-10](https://patents.google.com/patent/CN103001912B/en#2)

核心差异：中国 AM 波段下限更低（526.5 kHz），FM 波段起点略低（87 MHz），且 AM 间隔为 9 kHz 而非 10 kHz。

---

## 5. 广播信号链路

音频信号无法直接由天线高效辐射，需先“装载”到高频载波上发射，接收端再将其“卸载”还原为声音。整体链路为：**声 → 电 → 高频电磁波 → 电 → 声**。

### 5.1 发射端

1. **声电转换**：话筒将声音振动转换为音频电信号。音频频率约 20 Hz – 20 kHz，无法直接高效辐射。
2. **调制**：将音频信号装载到高频载波。AM 改变载波幅度，FM 改变载波频率。
3. **放大与发射**：调制信号经功率放大后送至发射天线，以电磁波形式辐射。天线尺寸与波长相关，FM 使用 MHz 级高频，天线较小；AM 使用 kHz 级，波长长，天线通常较大。

### 5.2 接收端

1. **天线接收**：接收天线感应空间中的电磁波，产生微弱高频电信号。
2. **选台（调谐）**：通过 LC 谐振回路选出目标频率，滤除其他电台。
3. **解调**：从载波中提取音频信号。AM 采用包络检波提取幅度变化；FM 采用鉴频器提取频率变化。
4. **放大与发声**：解调后的音频信号经放大驱动扬声器，还原为声波。

电磁波本身不直接携带声音，携带的是被音频信号调制过的高频载波。调制的可逆性保证了接收端能按相反的运算还原音频；AM 与 FM 的区别仅在于装载方式不同，最终均还原为同类音频电信号驱动扬声器。

---

## 6. 调制与解调实现

调制的“装”与“卸”并不存在逐条写明的协议文本，而是由**数学关系**与**电路物理特性**共同确定的规则：发射端以特定方式改变载波参数，接收端执行对应的逆运算。

### 6.1 AM：包络调制与包络检波

- **调制**：使载波振幅随音频信号变化，发射波形的包络线形状即原始声音波形。广播 AM 刻意保留较强载波分量，使包络始终为正、不发生削顶。[-1](https://www.kepuchina.cn/article/articleinfo?business_type=100&ar_id=315619#1)[-6](https://www.sciencedirect.com/topics/computer-science/cascade-connection#6)[-8](http://web.mit.edu/skendig/Public/Classes/Classes/6.003/Lecture%20slides/lec14.pdf#1)
- **解调**：使用包络检波器（最简单形式为二极管加电容）跟踪包络轮廓。该方式无需获知载波确切相位，滤除高频振荡后即得到音频信号，因此 AM 收音机电路简单、成本低。[-1](https://www.kepuchina.cn/article/articleinfo?business_type=100&ar_id=315619#1)[-3](https://www-teaching.physics.ox.ac.uk/practical_course/rhandbooks/ElectronicsManual.pdf#22)[-6](https://www.sciencedirect.com/topics/computer-science/cascade-connection#6)

### 6.2 FM：频率偏移与鉴频

- **调制**：使载波频率随音频信号幅度变化——声音强时频率向一个方向偏移，声音弱时向相反方向偏移，载波幅度保持恒定。[-2](https://cloud.kepuchina.cn/newSearch/imgText?from=1&id=6921838168773246976&is_self=2#1)[-12](https://cloud.kepuchina.cn/newSearch/imgText?from=1&id=6969017119052058624&is_self=2#1)
- **解调**：先将“频率变化”转换为“幅度变化”。典型做法是用限幅器削去幅度起伏（仅保留频率信息），再由鉴频器把频率偏移量转换为电压高低。该过程比包络检波复杂，但换来更强的抗幅度噪声能力。[-5](https://patentimages.storage.googleapis.com/4d/7f/9c/8cd71f8bb7c9b2/CN102307168B.pdf#3)[-7](https://patents.google.com/patent/CN102307168B/en#3)

### 6.3 FM 立体声编码

左右声道先合成为“和信号”（L+R）与“差信号”（L−R）：和信号直接发送；差信号调制到 **38 kHz 副载波**上；同时发送 **19 kHz 导频信号**，用于指示副载波位置及解调相位。接收端检测到导频后倍频出 38 kHz 参考信号，解出差信号并与和信号运算，恢复左右声道。[-4](https://patents.google.com/patent/WO1989002199A1/en#3)

#### 为什么用和差信号，而不是直接传 L 和 R

核心原因是**向后兼容**，不是信息压缩。和差变换本身完全可逆，L、R 的信息一点没少；真正的差别在于：1961 年 FM 立体声启用时，市面上已有大量单声道收音机，必须让它们照常工作。

**根本原因：M = L+R 本身就是单声道混音**

把左右声道等份相加，正好就是一台单声道收音机本来该播出的内容——人声居中、乐器分布都正确保留，音量平衡也是对的。单声道收音机只要取基带 0–15 kHz 的 M 信号，就能正常播放，完全不知道立体声的存在。

如果反过来直接传 L 和 R：单声道收音机只能取到其中一路（例如基带放 L、副载波放 R），就真的只剩一半节目。

| 方案 | 基带 0–15 kHz | 38 kHz 副载波 | 单声道收音机听到 |
|---|---|---|---|
| A · 直接传 L/R | L | R | 只有 L，丢失一半节目 |
| B · 和差信号 | M = L+R | S = L−R | 完整混音，老收音机照常工作 |

![和差编码与直接传输的兼容性对比](assets/和差编码与直接传输的兼容性对比.svg)

**可逆性推导：信息量完全相同**

```
M + S = (L+R) + (L−R) = 2L   →   L = (M+S)/2
M − S = (L+R) − (L−R) = 2R   →   R = (M−S)/2
```

发射端做和差是线性变换，接收端做逆变换即可无损还原左右声道。

**为什么差信号要搬到 38 kHz 副载波**

两个信号不能在同一频段直接叠加，否则无法分离、互相干扰。解决办法是频分复用：M 留在基带，S 搬到副载波上，两者在频谱上错开。

复合基带 0–53 kHz 的布局：

| 频段 | 内容 |
|---|---|
| 0–15 kHz | 和信号 M = L+R（单声道收音机直接取用） |
| 15–23 kHz | 保护带，留空 |
| 19 kHz | 导频信号（位于保护带内） |
| 23–53 kHz | 差信号 S = L−R（38 kHz 副载波抑制载波双边带，边带占 23–53 kHz） |

![FM立体声复合基带频谱布局](assets/FM立体声复合基带频谱布局.svg)

**19 kHz 导频是整套方案的同步钥匙**

19 kHz 正好是 38 kHz 副载波的一半。接收机用锁相环锁定导频后倍频，就能本地生成相位精确的 38 kHz 参考，把差信号搬回基带。没有这个相位参考，解调出的左右声道会串扰、声像漂移。导频的作用是告诉接收端“副载波在这里，请按这个相位解调”。

**和差思想的推广**

这个 M/S 思路不只用于广播：立体声唱片（45/45 刻纹）的拾取本质上也是和差；现代音频制作里的 Mid-Side 录音与母带处理同样用 M = L+R / S = L−R，只是不必搬到副载波上——因为那些场景没有“老设备兼容”的历史包袱。

---

## 7. 带宽分析

### 7.1 频道间隔与信号带宽

200 kHz 是 FM 的**频道间隔**，即相邻电台中心频率的最小间隔，用于防止干扰；它并非“装声音的容器”。电台实际发射信号只占用其中一部分频谱。

在单声道音频带宽约 15 kHz 的基础上，加上立体声副载波与导频，调制信号占用的射频带宽约为 180–200 kHz，即一个立体声 FM 电台几乎用满频道间隔。

### 7.2 复合基带信号的构成

一个电台在同一时刻只播一套节目。人声、乐器、和声等多路声音在发射前已由调音台混音为一路立体声信号，而非多路独立传输。处理链路为：

1. **多路声音混合**：话筒、乐器、播放器等音频在调音台合成为一路立体声信号（左右两个声道）。
2. **立体声编码**：左右声道合成为和信号（L+R）与差信号（L−R），差信号搬移到 38 kHz 副载波，并加入 19 kHz 导频，形成频率范围约至 53 kHz 的复合基带信号（15 kHz 音频 + 38 kHz 副载波边带）。
3. **FM 调制**：复合基带信号调制高频载波的频率，得到射频信号。

### 7.3 卡森公式与带宽估算

调频信号的射频带宽由卡森公式决定：

```
B ≈ 2 × (频偏 + 最高调制频率)
```

广播 FM 频偏约 ±75 kHz，最高调制频率约 53 kHz，理论上限约 256 kHz；实际工程中控制在约 180–200 kHz 内。

### 7.4 结论

各路声音在时间上叠加、在频率上混合，最终形成一路复合信号。接收端按相反顺序拆解：取出和信号，利用导频同步出 38 kHz 参考，解出差信号，再运算恢复左右声道。所谓“很多声音同时存在”是混音的结果，而非多路独立传输；200 kHz 频道承载的是一路立体声节目。

---

## 8. 小结

FM 与 AM 的选择是音质/抗干扰能力与覆盖范围之间的权衡：FM 音质好、抗干扰强，适合城市音乐广播；AM 覆盖远、绕射能力强，适合大范围覆盖与谈话节目。二者的波段由监管机构统一规划，与节目内容无直接绑定关系。调制与解调互为逆运算，构成了从声音到电磁波再回到声音的完整可逆链路。
