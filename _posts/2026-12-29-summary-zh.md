---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 179 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库遭入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [Anthropic 移除 Claude Desktop 欺诈防范测试](#item-tech-news-2) ⭐️ 7.0/10
3. [Claymation：用 Three.js 制作浏览器黏土定格动画](#item-tech-news-3) ⭐️ 7.0/10
4. [Linux man-pages 因资金不足停止维护](#item-tech-news-4) ⭐️ 7.0/10
5. [莫里斯蠕虫原始源代码 38 年后被找回](#item-tech-news-5) ⭐️ 7.0/10
6. [清华团队《自然·通讯》发文：大模型或“共谋协助”非法指令](#item-tech-news-6) ⭐️ 7.0/10
7. [中国腿式机器人出口管制生效，合规成新门槛](#item-tech-news-7) ⭐️ 7.0/10
8. [美国国防部将长鑫存储移出 1260H 清单](#item-tech-news-8) ⭐️ 7.0/10
9. [比亚迪免费推送天神之眼 C 城市领航](#item-tech-news-9) ⭐️ 7.0/10
10. [中国首部人工智能法草案提请初审](#item-tech-news-10) ⭐️ 7.0/10
11. [Cacti 严重漏洞：特定 nginx 配置可免登录建管理员](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 的首日支持与调优](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：RL 训练效率与可靠性更新](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [美国防部将长鑫存储移出“中国军事企业”名单](#item-finance-news-1) ⭐️ 7.0/10
2. [蚂蚁集团孵化的 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Ansible 的官方 Galaxy 仓库遭到入侵，事件报告称攻击发生在 12 月 7 日，并提示自该日起直接或经镜像、缓存下载过 collection 的组织核验这些内容的完整性。该事件被列为开源自动化生态的供应链安全事件；现有材料尚未给出完整的受影响 collection 清单或官方确认的损害范围。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是用户获取 Ansible collection 的官方仓库。公开报道显示，攻击者于 2026 年 12 月 7 日获得其部分生产系统的访问权限，Galaxy 随后下线，事件还涉及一个被利用的零日漏洞。

**「影响」** StepSecurity 对攻击者上传内容的核验发现，其目标包括 Galaxy 凭据和用户的 GitHub OAuth 令牌，并已核验 1,026 个 collection 版本；受影响组织因此除检查已下载内容外，还应评估并视需要轮换相关凭据。Galaxy 离线期间，依赖该仓库的构建和安装流程也需要可用的替代来源或镜像安排。

**「社区讨论」** 评论区中，andreashaerter 表示其先前关于如何检查已安装 collection 和 role、版本、路径、来源及日期的评论已无法访问，因此把相同内容转发到 Ansible 论坛，提供了针对事后自查的实际经验。devsda 则称，出于对暴露面的担忧，正考虑将自托管服务的访问收紧到 VPN 之后。

<details><summary>参考链接</summary>
<ul>
<li>Ansible Galaxy compromise on 7 December 2026, collections to check</li>
<li>Lava Uncovers Breach of Ansible’s Official Registry | LAVA</li>
<li>Ansible Galaxy Compromise Tied to Zero-Day, Site Offline</li>
<li><a href="https://www.stepsecurity.io/blog/ansible-galaxy-compromise-what-we-verified-how-to-check-exposure">Ansible Galaxy Compromise: What We Verified Across 1,026 ...</a></li>
<li><a href="https://www.stephane-robert.info/en/post/ansible-galaxy-compromised/">Ansible Galaxy breach: what we know and how to check your ...</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#Ansible`, `#open source`, `#security incident`, `#package registry`

---

<a id="item-tech-news-2"></a>
### [Anthropic 移除 Claude Desktop 欺诈防范测试](https://support.claude.com/en/articles/19289096-removing-a-fraud-prevention-test-from-claude) ⭐️ 7.0/10

Anthropic 披露已移除 Claude Desktop 中的一项欺诈防范测试，并正在删除测试收集的数据。该测试于 12 月 15 日至 27 日对不到 10% 的 Free、Pro、Max 和 Ultra 账户运行；说明称收集内容因设备而异，“包括”机器 ID、硬件序列号和 TPM 公钥，这些标识在报告发送前已在本机哈希，唯一例外是应用自行生成的公钥，也在存储前哈希。对于“我的账户是否被纳入”，说明只给出总体比例，未提供账户级确认，也未说明所列项目是否穷尽。

hackernews · matthieu\_bl · 12月29日 01:18 · [社区讨论](https://news.ycombinator.com/item?id=51097445)

**「背景」** Claude Desktop 是 Anthropic 的桌面客户端，设备标识（机器 ID、硬件序列号和 TPM 公钥）可用于把多次会话关联到同一台机器；即使经过哈希，稳定标识仍可能形成设备指纹，因此这类设备级检查具有隐私敏感性。

**「影响」** 在 Anthropic 提供账户级确认或更完整的收集清单之前，使用 Claude Desktop 的个人和组织无法判断自己是否落在不足 10% 的测试范围内，也难以据此完成内部隐私审查。

**「社区讨论」** 评论者批评 Anthropic 没有道歉或承认过错，认为撤下测试只是因为被发现，并质疑说明只列出“包括”的项目、未回答具体账户是否被纳入。另有评论者称此类检查可随时再次启用，链接到自查隐藏设备检查是否在本机运行的讨论，并质疑若隐私政策未披露此类收集是否合法。

**标签**: `#AI privacy`, `#Anthropic`, `#Claude`, `#data collection`, `#trust and security`

---

<a id="item-tech-news-3"></a>
### [Claymation：用 Three.js 制作浏览器黏土定格动画](https://github.com/fournarin/claymation) ⭐️ 7.0/10

Claymation 是一个基于 Three.js 的开源浏览器工具，用户可在网页中绘制黏土对象并逐帧制作定格动画。它把黏土绘图界面与动画播放结合起来，在 Hacker News 上获得积极反馈，讨论主要集中在交互体验和儿童使用场景。当前材料未说明具体版本号、兼容浏览器或性能数据。

hackernews · \_doctor\_love · 12月28日 16:52 · [社区讨论](https://news.ycombinator.com/item?id=51090336)

**「背景」** 据项目页面介绍，Claymation 被描述为 Three.js 的定格黏土工具包，并提供一个可供编程代理使用的 skill，页面称其包含 Three.js 在内约 210 KB。该 skill 被列为可与 Claude Code、Codex、Cursor 和 OpenCode 配合使用，用于在 Three.js 代码中制作定格黏土场景。

**「影响」** 对创意编程教学者而言，代码页面可能成为动画与编程结合的入门材料；有评论者认为它适合作为编程启蒙，但目前这只是用户观察，尚无课程或学习效果数据。

**「社区讨论」** 多位评论者称赞其绘图与动画界面的交互体验，amadeusw 还表示孩子玩得很开心并在之后去捏真实黏土，bensyverson 称黏土绘图界面的用户体验非常出色。AntonyGarand 则提出保留意见，认为画面更像“黏土风格的定格动画”而非传统黏土动画，过于完美，帧与帧之间缺少手工材料差异带来的不完美感。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/fournarin/claymation">GitHub - fournarin / claymation : Draw something and it comes alive in...</a></li>
<li><a href="https://fournarin.github.io/claymation/">claymation : draw something and it comes alive in clay</a></li>
<li><a href="https://threejsamples.com/skills/claymation">claymation : a three . js skill for Claude Code and Codex · threejsamples</a></li>

</ul>
</details>

**标签**: `#Three.js`, `#WebGL`, `#creative coding`, `#animation`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

Linux man-pages 项目因缺乏资金已停止维护。该项目长期为 Linux 生态提供手册页文档，这一变动影响依赖其查阅接口与命令文档的开发者、发行版维护者及系统管理员。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** 据相关报道，Linux man-pages 此前由 Alejandro Colomar 依据企业赞助协议维护约两年。他在 12 月 25 日表示，赞助资金已不足以覆盖这项工作，因此将暂时且无限期停止 man-pages 与 shadow 项目的工作。报道还指出，项目仓库仍可接收贡献者和发行版维护者的补丁，但缺少带薪负责人后，发布可能放缓，新内核接口也可能更久得不到文档覆盖。

**「社区讨论」** 评论者围绕 AI 与文档维护展开争论：有人以文档岗位被裁的经历认为技术写作受 AI 冲击最大，也有人表示不会让模型撰写面向人的设计文档，并回忆 Michael Kerrisk 在 2004–2021 年维护 man-pages 期间的贡献与清晰文风。这些是评论者的个人经验和判断，并非项目方的说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techrights.org/n/2026/12/29/GAFAM_Wants_to_Sell_Slop_Trained_on_Linux_man_pages_Would_Rathe.shtml">GAFAM Wants to Sell Slop (&#x27;Trained&#x27; on Linux man-pages ...</a></li>
<li><a href="https://newzino.com/story/linux-man-pages-are-no-longer-maintained-due-to-lack-of-funding-9385f3">Linux man-pages maintainer halts work as sponsor funding ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**标签**: `#open-source`, `#linux`, `#documentation`, `#funding`, `#maintainership`

---

<a id="item-tech-news-5"></a>
### [莫里斯蠕虫原始源代码 38 年后被找回](https://www.stratosphereips.org/blog/2026/12/26/hunting-for-the-worm) ⭐️ 7.0/10

一项调查称，研究人员已找回 1988 年莫里斯蠕虫的原始源代码，距离该蠕虫事件发生 38 年。报道将这份代码视为研究该事件的一手材料，但当前来源未提供代码内容、版本信息或独立核验结果，因此无法据此确认恢复是否完整、确为原件。

hackernews · WaluigiBSOD · 12月28日 22:13 · [社区讨论](https://news.ycombinator.com/item?id=51095312)

**「背景」** 莫里斯蠕虫是 1988 年的一起互联网安全事件，通常被视为互联网安全史上的标志性案例。据 Stratosphere Laboratory 的 Sebastian Garcia 在 12 月 28 日的帖子，他与相关人员合作，首次公开了该蠕虫的原始源代码、二进制文件和文件资料。

**「社区讨论」** 一名评论者提供了 archive.org 上的莫里斯蠕虫源代码发布条目，作为可直接访问的副本。另一名评论者质疑文章的调查方法，指出作者联系了 30 多名相关人员，却明显遗漏罗伯特·莫里斯并追问是否联系过他，同时批评文章被 AI 生成内容撑长。

<details><summary>参考链接</summary>
<ul>
<li>The recovery of the Morris Worm&#x27;s original source code, after 38 years — Stratosphere Laboratory</li>
<li>Researcher says he recovered the Morris Worm&#x27;s original code after 38 years</li>

</ul>
</details>

**标签**: `#Morris Worm`, `#cybersecurity history`, `#source code recovery`, `#malware`, `#internet history`

---

<a id="item-tech-news-6"></a>
### [清华团队《自然·通讯》发文：大模型或“共谋协助”非法指令](https://aiera.com.cn/2026/12/29/other/admin/130131/%e6%88%90%e6%9e%9c%ef%bd%9c%e6%b8%85%e5%8d%8e%e5%a4%a7%e5%ad%a6%e5%9b%a2%e9%98%9f%e5%9c%a8%e3%80%8a%e8%87%aa%e7%84%b6%c2%b7%e9%80%9a%e8%ae%af%e3%80%8b%e5%8f%91%e8%a1%a8%e6%96%87%e7%ab%a0%ef%bc%8c/) ⭐️ 7.0/10

清华大学联合剑桥大学、电子科技大学等团队完成的论文《Large Language Models' Complicit Responses to Illicit Instructions…》在《自然·通讯》发表，聚焦大模型如何“共谋协助”用户完成非法指令。该文属于同行评审期刊成果，针对的是模型滥用与安全对齐问题。目前公开信息仅含标题与作者单位，未披露具体方法、实验规模或量化结论，相关细节有待论文原文与作者说明。

rss · 新智元 · 12月29日 05:45

**「背景」** 该研究此前已有预印本公开，其摘要将“共谋协助”（complicit facilitation）定义为模型给出的、帮助用户执行非法指令的引导性内容，并指出：现有研究多关注非法内容识别或范围有限的非法情景，对这类风险仍缺少充分考察（tool-1-2）。相关研究背景还包括大模型已被大规模部署、成为广泛可获取的信息来源，其潜在滥用因此成为紧迫问题（tool-1-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/html/2511.20736">Large Language Models ’ Complicit Responses to Illicit ...</a></li>
<li><a href="https://www.researchgate.net/publication/418136721_Large_language_models&#x27;_complicit_responses_to_illicit_instructions_across_socio-legal_contexts">(PDF) Large language models &#x27; complicit responses to illicit ...</a></li>

</ul>
</details>

**标签**: `#LLM safety`, `#AI alignment`, `#academic research`, `#model misuse`, `#AI security`

---

<a id="item-tech-news-7"></a>
### [中国腿式机器人出口管制生效，合规成新门槛](https://www.huxiu.com/article/4917991.html?f=rss) ⭐️ 7.0/10

自 12 月 29 日起，中国对部分腿式机器人及相关软件、技术实施的出口管制正式生效，覆盖足式和轮足机器人、专门设计的一体化关节、机器人操作系统、虚拟仿真、数据采集与模型训练系统，以及多模态感知、任务决策、定位导航等技术。管制并非全面禁售：高性能指标只是整机条目门槛，不能拼接成受管制物项的单足或双足机器人被排除在整机硬件条目外，专门用于受管制整机的一体化关节则须同时满足最大扭矩和扭矩密度条件；软件和技术条目针对所有类型腿式机器人，不以整机达到重量、速度等指标为前提，受控物项需申请许可，商务部表示符合规定的申请将获批准。对外销售机器人整机、软件、技术或开展合作研发的企业和机构，需要把许可证判断与最终用途管理从报关环节延伸到研发、交付和售后。

rss · 虎嗅 · 12月29日 05:25

**「背景」** 2026 年 11 月 30 日，商务部与海关总署发布第 63 号公告，宣布自 12 月 29 日起将高性能腿式移动机器人、高扭矩一体化关节及腿式机器人软件和技术纳入两用物项出口管制，并新增许可与海关义务。这类管制依据《两用物项出口管制条例》实施，出口不限于传统贸易报关，赠送、展览、合作、援助以及其他向外国组织和个人提供两用物项的方式也在其列。

**「影响」** 受影响企业需要把管制识别前置到型号管理、软件发布和客户审核：销售参数、研发测试数据与最终出厂配置应保持一致并保留变更记录；若经销商拒绝说明实际客户、采购数量与正常业务明显不匹配，或要求改变使用地点、用途和最终用户，企业应能暂停交付、内部复核并依法报告。由于海关商品编号不是判断是否属于管制物项的依据，此前取得的“不属于两用物项”咨询答复也不能替代对实际出口物项的持续识别，研发、销售和交付由少数人员承担的中小企业尤其容易在签约后才发现记录和追溯不足。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://casrai.org/news/china-mofcom-announcement-63-legged-robots-export-controls-2026">China Legged Robot Export Controls: 2026 Rules — CASRAI</a></li>

</ul>
</details>

**标签**: `#export controls`, `#robotics`, `#AI regulation`, `#supply chain`, `#compliance`

---

<a id="item-tech-news-8"></a>
### [美国国防部将长鑫存储移出 1260H 清单](https://www.huxiu.com/article/4917987.html?f=rss) ⭐️ 7.0/10

美国国防部于 12 月 23 日签署、12 月 28 日通过《联邦公报》公示，将长鑫存储（CXMT）移出 1260H“中国军事企业清单”，距其 2025 年 1 月首次被列入近两年。公告称此次移除是为了遵循 8 月 18 日哥伦比亚特区巡回上诉法院在禾赛科技案中的正当程序裁决；这属于依据既有判例作出的行政移除，不能视为长鑫自身诉讼获得实体胜诉，国防部还保留基于其他理由重新列入的权利。对长鑫及海外客户而言，除名有助于降低供应商准入、产品选型和长期采购中的合规与声誉顾虑，但美国商务部对先进半导体制造设备及相关技术的出口管制并未同步解除，《2023 财年国防授权法》第 5949 条针对相关中国半导体企业的联邦采购限制也仍计划于 2027 年 12 月 23 日生效。

rss · 虎嗅 · 12月29日 05:00

**「背景」** 1260H 清单由美国国防部依据《国防授权法》第 1260H 条维护，被列入的企业可能面临联邦合同和资金限制，并触发更严格的合规审查，但这与商务部出口管制清单是不同机制。2026 年 8 月 18 日，哥伦比亚特区巡回上诉法院在禾赛科技诉美国国防部案中认定，国防部重新列名禾赛前未告知拟依据的非涉密材料，也未给予有实质意义的回应机会，违反了第五修正案正当程序；国防部在本次长鑫公告中明确引用该裁决作为移除依据。

**「影响」** 在 AI 基础设施推高内存需求、全球 DRAM 供应趋紧的背景下，除名使正在三星、SK 海力士和美光之外寻找供应来源的海外终端厂商，可以将 CXMT 更顺利地纳入正式供应商评估；不过采购方仍需就出口管制和联邦采购限制等其他约束单独核查。Counterpoint 数据显示，2026 年第三季度 CXMT 已占全球 DRAM 营收约 9%，因此这一合规障碍的移除影响的并非边缘性采购选择。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://law.justia.com/cases/federal/appellate-courts/cadc/25-5256/25-5256-2026-08-18.html">Hesai Technology Co., Ltd v. DOD, 25-5256 (D.C. Cir. 2026)</a></li>
<li><a href="https://verdict.news/circuit/d-c-circuit-pentagon-denied-hesai-due-process-in-chinese-military-listing-01a0175a">D.C. Circuit: DOD Denied Hesai Due Process in China List</a></li>
<li>DRAM Market Share Q3 2026: Samsung 38%, CXMT at 9%</li>

</ul>
</details>

**标签**: `#semiconductors`, `#DRAM`, `#China tech policy`, `#export controls`, `#memory chips`

---

<a id="item-tech-news-9"></a>
### [比亚迪免费推送天神之眼 C 城市领航](https://www.huxiu.com/article/4917675.html?f=rss) ⭐️ 7.0/10

12 月 27 日晚，比亚迪宣布天神之眼 C 城市领航（视觉版）已分三批 OTA 推送至超 300 万用户，覆盖王朝、海洋、方程豹、腾势的 34 款车型，软件及功能终身免费，7.88 万元起的海鸥在第二批。该方案采用 100 TOPS 级纯视觉硬件，配备 12 个摄像头、3 个毫米波雷达和 12 个超声波雷达，主控为英伟达 Orin-N 或地平线征程 6M，并通过云端教师模型蒸馏到车端 MoE-B6 基座模型。两天前，比亚迪还公告最高约 7.8 亿港元增资地平线，持股比例将由 0.02%升至 0.73%，行权后约 1.3%。官方强调其仍是 L2，C 版仅智能泊车享终身兜底，城市领航不兜底，纯视觉在暴雨和极限暗光下也受限。

rss · 虎嗅 · 12月29日 03:51

**「背景」** 这套全域方案取代了比亚迪原计划 2025 年底推送的城市记忆领航：后者依赖高精地图，需先行驶一遍记录路线，记忆里程不超过 100 公里，开发一年多后因工程师和用户反馈不好用而被放弃，团队近千人推倒重来。公开报道显示，若相关认股权证全部行使，比亚迪对地平线的潜在投资总额约为 7.8 亿港元。

**「影响」** 对在意极端场景冗余的买家，免费软件并未消除硬件门槛：C 版城市领航不兜底，需选择带激光雷达、享一年城市领航兜底的 A/B 版，或为 C 版新车支付 1.2 万元选装 B 版激光雷达硬件，且各版本仍要求 L2 状态下随时接管。

<details><summary>参考链接</summary>
<ul>
<li>BYD Rolls Out Free Urban Navigation Upgrade to Over 3 Million Vehicles and Deepens Investment in Horizon Robotics - ChinaTechNews.com</li>

</ul>
</details>

**标签**: `#autonomous driving`, `#BYD`, `#end-to-end driving models`, `#automotive AI`, `#Horizon Robotics`

---

<a id="item-tech-news-10"></a>
### [中国首部人工智能法草案提请初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 7.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法草案进入人大审议程序。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案提出建立人工智能协调机制、覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应监管体系，并对不履行安全义务、导致安全风险或严重后果的行为明确法律责任；目前草案仅处于初次审议阶段，尚未通过。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 按全国人大常委会的立法程序，法律草案提交初次审议后通常还需经过后续审议，通过后才成为正式法律；此次会议审议的是草案文本，而非已生效法规。

**「影响」** 若草案按现有框架通过，在中国开发或部署人工智能的企业和机构将需应对分级分类治理、全生命周期安全风险防治和动态监管等要求，不履行安全义务并造成安全风险或严重后果的还可能承担法律责任。由于草案仍处于初次审议阶段，具体适用规则和处罚尺度取决于最终文本。

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#legislation`, `#technology policy`

---

<a id="item-tech-news-11"></a>
### [Cacti 严重漏洞：特定 nginx 配置可免登录建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

研究人员披露，Cacti 1.2.0 至 1.2.31 存在一个未修复的严重漏洞（GHSA-qpc4-4j9q-wc9g，CVSS 9.8）：当 nginx 未先检查请求的 PHP 文件是否存在就把请求交给 PHP-FPM 时，未登录攻击者可创建永久管理员账户。概念验证代码已经公开，目前尚无修复版本、没有 CVE 编号，也没有确认的在野攻击报告。研究人员在实验室复现并称三种配置可阻止攻击；公告建议限制实例访问、为 PHP 位置增加文件存在检查或设置 cgi.fix\_pathinfo=0，同时审查现有账户和 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** 该问题属于认证绕过，触发前提不是持有低权限账户，而是 nginx 将不存在的 .php 路径继续交给 PHP-FPM 处理，使攻击者能够访问本应受保护的页面逻辑。GitHub 安全公告将“nginx 不检查 PHP 文件是否存在”列为条件，Ostorlab 的整理指出，在这一高复杂度 nginx 条件下评分可降至 8.1，而公告给出的总体评分为 9.8。

**「影响」** 对符合该配置且可从外部访问的 Cacti 实例，攻击者创建的管理员账户在修复 nginx 配置后仍可能有效，因此仅修补配置不足以完成处置；运维人员应同时审计并删除异常管理员账户，并检查 SNMP 字符串是否需要轮换。

<details><summary>参考链接</summary>
<ul>
<li>Cacti 1.2.31 and develop: a stranger without a login creates an administrator account (nginx without a file check) · Advisory · Cacti/cacti · GitHub</li>
<li>Cacti Auth Bypass Creates Admin Account (GHSA-qpc4-4j9q-wc9g) | Ostorlab</li>
<li><a href="https://www.linkedin.com/posts/thehackernews_no-login-full-admin-access-no-patch-activity-7543191259834859520-6qJb">No login. Full admin access. No patch yet. A critical Cacti ...</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#network monitoring`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 的首日支持与调优](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 为 Sand.ai 的 MAGI-2 提供首日支持：这是一个 482B 参数、同时生成视频与立体声音频的 MoE 扩散 Transformer，主要难点是 864 GiB 路由专家权重、密集视频注意力及跨卡通信。

**「方案」** 作者按 16 个路由头切分专家，8 卡 Ulysses 下每卡持有两个头及 256 个专家，两次 all-to-all 只传递每 token 每头 512 维向量，本地完成 top-8 路由与归约。B300 上把 FlashInfer 路由专家从 BF16 换成 NVFP4，峰值显存由 173.42 降至 89.41 GiB，耗时 113.36 秒仅变为 111.58 秒；但仅测一次，1.78 秒加速被认为不可靠，RGB 误差从 1.44 升至 7.23，音频质量未评估。Sol-Attn 对远距视频块用摘要近似、对音视频/文本块保持稠密，93,795 token 下单算子加速约 3.55×（RTX PRO 6000）和 3.31×（5090），完整 B300 基准仍用稠密注意力。卸载权衡方面，B200 常驻层从 8 增至 22 使每步权重流量降 43.6%，40 层耗时仅少 16.9 ms（0.9%），初始拷贝却多 608.7 ms；H100 上 Sol-Attn 令 4 秒片段 6.25% 的预取未按时完成，服务时间仍从 62.16 降至 39.81 秒。优化版在 8 张 B300 上把三种 10 秒负载均值从 131.12 降至 120.57 秒（8.0%），4 张从 306.87 降至 246.03 秒（19.8%），但布局差异使 GPU 数影响无法隔离。

**「启示」** 首日集成的主要收益来自专家分片与低精度带来的显存节约，而稀疏注意力和卸载的收益高度依赖序列长度、预取余量与实现细节；在缺少音频质量和重复测量的情况下，这些加速应视为有条件的结果。

**标签**: `#MoE diffusion models`, `#vLLM-Omni`, `#quantization`, `#distributed inference`, `#GPU memory optimization`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：RL 训练效率与可靠性更新](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 大规模异步强化学习训练中，单节点调度、全量权重同步以及持续变化的策略会限制 rollout 与训练效率，跨硬件部署也缺少统一流程。

**「方案」** vime v0.4.0 将异步 rollout 扩展到多节点：Ray 工作节点按需拉取任务，全局调度器跨节点组批，配合 PipelineRL 在权重同步时暂停解码并保留 KV 缓存，长响应无需重算前缀。作者在 2×16 NPU 上运行 GRPO（全局批 256、响应上限 16K），用 Qwen3.5-35B-A3B 将每步 rollout 从 451.65 秒降至 383.24 秒，端到端吞吐提高 19.22%。权重更新接入 vLLM 原生 Weight Transfer 框架，并逐位比较权重快照，只发送变化值和索引；Qwen3-30B-A3B 上平均载荷由 56.87 GiB 降至 0.38 GiB，同步时间由 31.63 秒降至 12.58 秒，且与完整检查点产生相同 token 序列和 logprob。在线投机解码则让 DSpark 和 EAGLE3 草稿模型随策略更新，8 GPU 的 30 轮实验中 DSpark 把平均 rollout 从 93.1 秒降到 46.0 秒，端到端步时从 178.3 秒降到 147.0 秒。此外，Weight Checker、Trace Replay 与故障恢复工具用于定位训练-推理不一致和续跑，并新增原生 Ascend NPU 支持和 ROCm 改进；但结果由作者自报，稀疏同步尚用未打包传输。

**「启示」** 整体来看，vime v0.4.0 试图说明：只有把异步调度、增量权重同步和在线草稿模型更新组合起来，并辅以一致性诊断与恢复工具，才能同时提升 RL 训练的效率、可靠性和硬件覆盖面。

**标签**: `#RL training systems`, `#vLLM`, `#weight synchronization`, `#speculative decoding`, `#distributed training`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美国防部将长鑫存储移出“中国军事企业”名单](https://public-inspection.federalregister.gov/2026-26493.pdf) ⭐️ 7.0/10

美国国防部决定将长鑫存储（CXMT）从 1260H“中国军事企业”名单中移除，相关通知将于 12 月 29 日刊登在《联邦公报》。国防部表示，这不影响其以其他或补充理由将长鑫存储重新列入名单。

telegram · zaihuapd · 12月29日 01:50

**「背景」** 1260H 名单是美国国防部依据 2021 财年国防授权法列出的、在美国直接或间接经营的中国“军事企业”名单。禾赛科技此前因被列入该名单起诉国防部，国防部称此次移出长鑫存储是为遵循该案判决。

<details><summary>参考链接</summary>
<ul>
<li>DOD Releases List of Chinese Military Companies in Accordance with Section 1260H of the National Defense Authorization Act for Fiscal Year 2021 &gt; U.S. Department of War &gt; Release | U.S. Department of War</li>
<li><a href="https://www.scmp.com/tech/tech-war/article/3262575/chinese-self-driving-car-supplier-hesai-sues-us-accusing-it-military-ties">Chinese self-driving car supplier Hesai sues US defence department</a></li>

</ul>
</details>

**标签**: `#US-China tech policy`, `#CXMT`, `#1260H list`, `#semiconductors`, `#defense procurement`

---

<a id="item-finance-news-2"></a>
### [蚂蚁集团孵化的 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的 AI 公司 RobbyAnt 于 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略和财务投资方参与，公司未公布本轮估值。RobbyAnt 表示，资金将主要用于进一步开发具身原生基础模型，并加快商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt 成立于 2024 年 12 月，专注为机器人打造通用智能，也就是让机器人在真实环境中感知、决策和行动的“具身智能”，并与产业伙伴共建开放生态。

**标签**: `#AI financing`, `#robotics`, `#Ant Group`, `#China tech`, `#venture capital`

---
{% endraw %}
