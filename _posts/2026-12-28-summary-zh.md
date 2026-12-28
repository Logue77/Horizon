---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 159 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [Asahi Linux 发布 Linux 7.4 进展报告](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 推出 Voyager 计划与 GPT-Ada，暂不对公众开放](#item-tech-news-2) ⭐️ 8.0/10
3. [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](#item-tech-news-3) ⭐️ 8.0/10
4. [JSON Huang：在 GPU 上并行解析 JSON 的算法](#item-tech-news-4) ⭐️ 7.0/10
5. [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](#item-tech-news-5) ⭐️ 7.0/10
6. [AI 巨头切脊扫描旧书以获取训练语料](#item-tech-news-6) ⭐️ 7.0/10
7. [AI 的效率幻觉与理解幻觉](#item-tech-news-7) ⭐️ 7.0/10
8. [Claude 桌面版被曝内置 Umber Finch 设备检查模块](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [特朗普拒签《2026 年出口管制现代化法案》但不行使否决权，法案将于 2027 年 1 月 1 日自动生效](#item-finance-news-1) ⭐️ 9.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 发布 Linux 7.4 进展报告](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 项目发布了对应 Linux 7.4 的进展报告，介绍其在 Apple Silicon 硬件支持与逆向工程上的最新工作，并表示本周期继续向内核邮件列表提交补丁、后续还有改动待落地。由于未提供报告正文，具体改动清单无法核实；从社区反馈看，报告包含对 Apple 触控板（含 Taptic Engine 工作原理）和音频采样率问题的深入技术分析。这些内容属于项目进展披露，而非已验证的稳定版功能发布。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是致力于在 Apple Silicon Mac 上实现 Linux 支持的开源项目，并随内核版本定期发布进展报告。此前一份针对内核 6.19 的进展报告曾强调过去 12 个月向上游提交补丁的成果，而 Phoronix 将这份 7.4 报告描述为项目对 2026 年 Apple Silicon 工作的年终总结。

**「影响」** 对考虑在 Apple Silicon Mac 上安装 Asahi Linux 的用户而言，Touch ID 支持缺失以及历史上睡眠与电池续航问题仍是实际顾虑；有用户明确表示会等到 Touch ID 可用后再安装。

**「社区讨论」** 评论普遍赞赏报告的技术深度，特别提到对 Apple 触控板 Taptic Engine 振动原理的拆解以及音频采样率部分所需的逆向工程能力。一名使用 M1 Pro 与 NixOS 的用户表示自己更偏好 Asahi Linux，另有用户询问近期版本在睡眠和电池续航方面已改善多少。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asahilinux.org/2026/12/progress-report-7-4/">Progress Report : Linux 7 . 4 - Asahi Linux</a></li>
<li><a href="https://www.phoronix.com/news/Asahi-Linux-EOY2026">Asahi Linux Ending Out 2026 With Trackpad Improvements... - Phoronix</a></li>
<li><a href="https://lwn.net/Articles/1059339/">An Asahi Linux progress report [LWN.net]</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Linux kernel`, `#reverse engineering`, `#Apple Silicon`, `#hardware support`

---

<a id="item-tech-news-2"></a>
### [OpenAI 推出 Voyager 计划与 GPT-Ada，暂不对公众开放](https://www.huxiu.com/article/4917486.html?f=rss) ⭐️ 8.0/10

OpenAI 于 12 月 21 日面向企业和科研机构推出前沿合作计划 Voyager，并发布首款模型 GPT-Ada，首批合作方包括 AMD、Shopify、Epic Games、马自达和 Datadog，其他机构需申请加入，模型暂不对公众开放。该模型宣称能依据书面规格从零设计 64 位 RISC-V CPU 核心并在仿真环境中启动 Linux，约 70 个 AI 代理协作两天构建 JavaScript 引擎；SemiAnalysis 验证的案例称，其软件优化可把同等推理请求的硬件投入从 1 亿美元最低降至 2800 万美元。OpenAI 还称 GPT-Ada 可做机器人控制，将 BEHAVIOR-1K 2026 的 100 项仿真家务完整成功率从 40.4%提升至 60.8%，并在 RoboColiseum II 跨本体仿真评测中取得 58.4 分，但这些芯片、机器人与成本数字来自特定测试或仿真估算，离流片量产和真机部署仍有距离。

rss · 虎嗅 · 12月28日 00:13

**「背景」** 此前 12 月 11 日，OpenAI 刚发布 GPT-6.3 Astra；十天后亮相的 GPT-Ada 则被放在新的 Voyager 合作计划下，该计划面向企业和科研机构而非普通用户。OpenAI 在演示说明中称，JavaScript 引擎项目中由工程师先设定初始设计、选定测试，并要求只使用安全 Rust 且不依赖标准库和外部依赖，随后代理分工编写并运行测试，工程师仅提供零星指导。

**「影响」** 对获批合作方而言，GPT-Ada 可在 Codex、OpenAI API 及合作平台中使用，便于把其能力接入现有开发流程；未获邀机构目前只能通过 Voyager 申请，且不能把仿真中的 CPU 设计、机器人成功率或成本压缩直接当作可流片、可量产或可上真机的结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#GPT-Ada`, `#AI agents`, `#chip design`, `#robotics`

---

<a id="item-tech-news-3"></a>
### [SK 海力士提前量产 HBM4E，八层 32 GB 版本先行](https://www.bloomberg.com/news/articles/2026-12-27/sk-hynix-starts-mass-output-of-hbm4e-early-amid-samsung-rivalry) ⭐️ 8.0/10

SK 海力士于 12 月 27 日宣布完成面向 AI 的下一代 DRAM“HBM4E”开发，并比原计划提前启动量产，先行投产八层 32 GB 版本。该版本采用第六代 10 纳米级 DRAM、12 纳米基底芯片和 Advanced MR-MUF 封装，每引脚速度超过 16 Gbps，能效较上一代 HBM4 提升逾 20%。公司 6 月已开始 12 层 48 GB 版本送样，彭博称此举正值其与三星电子的竞争加剧。

telegram · zaihuapd · 12月27日 06:06

**「背景」** HBM4E 是 SK 海力士继 HBM4 之后推出的 AI 用高带宽内存，官方所称能效提升即以 HBM4 为比较基准。高带宽内存通过垂直堆叠多颗 DRAM 裸片来提升带宽和容量，因此堆叠层数与单颗裸片容量共同决定最终规格；此次八层 32 GB 版本由 8 颗 32 Gb 裸片堆叠而成。

**「影响」** 路透社报道称，SK 海力士是英伟达的 HBM 供应商，正借提前量产抵御三星的竞争；TrendForce 报道称，优先量产八层而非 12 层与据报的英伟达需求转向有关，SK 海力士则表示此举是为了主动应对客户需求变化。对下游客户而言，现阶段可量产的 HBM4E 是八层 32 GB，12 层 48 GB 仍处于送样阶段，相关验证和导入需按这两个规格分别进行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.reuters.com/world/asia-pacific/sk-hynix-starts-hbm4e-chip-production-samsung-rivalry-intensifies-2026-12-27/">SK Hynix starts HBM4E chip production as Samsung rivalry ...</a></li>
<li><a href="https://www.trendforce.com/news/2026/12/28/news-sk-hynix-hits-hbm4e-mass-production-milestone-betting-on-8-high-over-12-high-as-nvidia-demand-reportedly-shifts/">[News] SK hynix Hits HBM4E Mass Production Milestone, Betting ...</a></li>
<li><a href="https://www.morningstar.com/news/pr-newswire/20261226cn26747/sk-hynix-completes-development-and-begins-mass-production-of-hbm4e">SK hynix Completes Development and Begins Mass Production of ...</a></li>

</ul>
</details>

**标签**: `#HBM4E`, `#SK Hynix`, `#AI 硬件`, `#半导体存储`, `#先进封装`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：在 GPU 上并行解析 JSON 的算法](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

matthewmatthew 的文章介绍了 GPU 上的 JSON 解析算法 JSON Huang，利用并行前缀和（prefix sum）把解析状态机并行化，并配有库 pleasant 的工程实现。文章主要面向系统与性能工程师解释算法，目前没有给出与 simdjson 的基准对比。作者表示正用 graph.profile\(\) 分析计算图各阶段的 GPU 耗时，目标是在原始吞吐量和能效上超过 simdjson。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** JSON 解析通常依赖上下文相关的状态转移，难以直接映射为 GPU 的大规模数据并行。并行前缀和（prefix sum/scan）可以把每个输入位置所需的前置状态汇总起来，使状态机能在 GPU 上并行推进；JSON Huang 正是围绕这一思路构建。

**「影响」** 计划把 JSON 解析卸载到 GPU 的团队，应把主机到设备及结果回传的传输时间纳入端到端基准，并优先验证大批量或数据已驻留 GPU 的负载是否真正跨过收益阈值；对小文档，传输开销可能抵消并行解析的优势。

**「社区讨论」** 作者回应称，系列文章的重点是分享解析算法并展示 pleasant，目前已收到不少与 simdjson 对比的请求，正在本地优化以在吞吐量和能效上超过它。评论者 resarytrew 提醒，小文档的传输开销可能吃掉全部收益，真正值得关注的是大批量且结果留在 GPU 时的性能阈值；ashvardanian 则报告 StringZilla v6 候选版已提供 NVIDIA、AMD 和 Apple GPU 后端，可作为相邻负载的实践参考。

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance engineering`, `#SIMD`

---

<a id="item-tech-news-5"></a>
### [英伟达 AI 芯片占全球 EUV 产能升至 6%–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 7.0/10

Epoch AI 估计，制造英伟达旗舰 AI 芯片所需的 EUV 光刻产能已占全球的 6%–9%，高于 2023 年的约 1%，显示 AI 硬件对稀缺光刻机时的占用快速上升。其中，HBM 约占英伟达相关 EUV 用量的一半。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外光刻）是量产先进制程芯片的关键工艺，相关设备由 ASML 供应；Epoch AI 按晶圆曝光季度估算英伟达旗舰 AI 芯片占全球 EUV 产能的比例，并区分逻辑裸片与配套 HBM。该机构的估算显示，HBM 在英伟达相关 EUV 用量中的占比已从 2023 年的约 2%升至约 58%。

**「影响」** 对需要先进制程逻辑或 HBM 的其他芯片厂商来说，用于制造英伟达 AI 芯片的 EUV 机时越多，可争夺的排期就越紧；有报道称，ASML 已上调 2026 年销售展望，并指出真正的约束在于机器时间而非单纯的订单需求。

**「社区讨论」** 评论者认为，EUV 设备集中在荷兰 ASML 一家手中，会让 AI 供应链对单一节点高度敏感；也有人指出，HBM 占去大量 EUV 产能且主要服务 AI 数据中心，使初创公司更难像过去那样依靠通用商品硬件创新，资本不对称正在加深。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://epoch.ai/data-insights/nvidia-euv-capacity-share">Nvidia&#x27;s AI chips use 6–9% of world EUV capacity, up from 1% ...</a></li>
<li><a href="https://www.vlsi.kr/en/nvidia-euv-6-9-58-factcheck-en/">NVIDIA AI Chips Use 6% to 9% of World EUV Capacity, HBM 58% ...</a></li>
<li><a href="https://www.implicator.ai/asml-didnt-raise-guidance-because-ai-is-booming-it-raised-it-because-machine-time-is-scarce/">ASML raises 2026 outlook as chip capacity tightens</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#EUV lithography`, `#AI hardware`, `#supply chain`, `#ASML`

---

<a id="item-tech-news-6"></a>
### [AI 巨头切脊扫描旧书以获取训练语料](https://www.huxiu.com/article/4917547.html?f=rss) ⭐️ 7.0/10

自 2025 年下半年起，多家 AI 公司通过“蓝雀计划”“绿鹦鹉”等匿名代号，在 Alibris 等二手书平台大量下单，把书运到美国后切掉书脊、用工业扫描仪数字化，再把纸本送入废纸回收。文章称，Anthropic 的“巴拿马计划”由曾参与谷歌图书的汤姆·特维主持，Meta 的“犊皮纸计划”目标买下并切开 2000 万册书，截至 2025 年 10 月底已下单 239 万册、扫描 123 万册；Anthropic 还被指从东亚三地分 31 批海运约 850 吨纸书。其动因是互联网语料充斥广告、生成垃圾与报错页面，而 2022 年前未数字化的旧书能提供稀缺的高质量人类文本。文章将切书行为归因于 2025 年 6 月一项法院裁定：用受版权保护的书籍训练模型可属合理使用，但下载盗版书并永久保存不属；购买实体书后扫描并销毁原件，则被视为“一份拷贝替代另一份拷贝”。

rss · 虎嗅 · 12月28日 04:00

**「背景」** 2025 年 6 月，加州北区联邦法院在 Bartz v. Anthropic 案中作出首例此类简易判决，认定用受版权保护的书籍训练模型即便未获授权也可能构成合理使用，但下载盗版书并建立永久保存的中央图书馆不属合理使用。更早的谷歌图书项目采用无损翻拍并在扫描后归还馆藏，累计处理约 2500 万册，但其扫描件因 2011 年和解协议被否决而未能公开。Anthropic 的汤姆·特维曾参与谷歌图书，后在 Anthropic 主持“巴拿马计划”，从无损翻拍转向切脊扫描；文章称这一选择主要出于效率与成本：无损方案每小时约处理 3 本，而切书车间高峰每周可处理超过 10 万册。

**「影响」** 对需要稀缺纸本文献的学术用户和小型出版社而言，采购潮已改变订单结构：文章引用韩国出版文化协会对 121 家出版社的调查称，学术与专业图书出版社中 55.6%收到过神秘大单，而大众单行本出版社仅 5.3%，且买家往往每种只要一本、追求覆盖面而非畅销书。Meta 的 Project Vellum（犊皮纸计划）目标高达 2000 万册，相关内部文件已在 Kadrey v. Meta 案中解封，说明这种以覆盖率为目标的扫货会继续消耗印量小、未数字化的学术、地方志和小语种藏书，后续获取和保存这些纸本的成本可能上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/pulse/cautious-win-ai-anthropics-northern-district-fair-use-baroumand-y5koc">A Cautious Win for AI in Anthropic ’s Northern District of California Fair ...</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/16/meta-planned-to-scan-and-destroy-books-to-train-ai-systems-documents-show">Meta planned to scan and destroy books to train AI ... | The Guardian</a></li>
<li><a href="https://cardev.org/meta-book-scanning-project-vellum/">Meta Book Scanning Plan Aimed at 20m Books , Filings Show...</a></li>

</ul>
</details>

**标签**: `#AI训练数据`, `#大语言模型`, `#版权`, `#数据采集`, `#二手书`

---

<a id="item-tech-news-7"></a>
### [AI 的效率幻觉与理解幻觉](https://www.huxiu.com/article/4917514.html?f=rss) ⭐️ 7.0/10

这篇评论认为，生成式 AI 让写作、制图、编码等“可见生成成本”大幅下降，但并不等于端到端效率或理解能力同步提升，审查、验证、整合、返工和信任修复的成本被转移到了下游。文章援引广告披露实验、GitClear、Google DORA、LinearB 和 MIT Media Lab 等研究，提出“效率幻觉”与“理解幻觉”：前者把前端速度感当成系统效率，后者把流畅输出当成真正掌握。作者据此主张，AI 时代的瓶颈正从生产转向判断，组织应把验证成本和信任惩罚纳入决策。需要指出，这属于基于二手研究的评论分析，并非新的对照实验或因果结论。

rss · 虎嗅 · 12月28日 01:15

**「背景」** 文中讨论的交付稳定性问题来自 Google DORA 报告：2024 年报告发现 AI 采用率上升与交付吞吐量、稳定性下降相关，2025 年报告继续追踪 AI 辅助软件开发的回报与采用情况。MIT Media Lab 的“Your Brain on ChatGPT”研究则以 54 名受试者和脑电图比较不同写作方式下的认知负荷，为“理解幻觉”提供了实验背景。

**「影响」** 对工程团队而言，GitClear 对 2020—2024 年 2.11 亿行代码变更的分析显示，2024 年新增代码中有 7.9% 在两周内被修改，高于 2020 年的 5.5%，这支持把 AI 辅助编码的评估口径从生成速度扩展到审查、返工和维护成本。团队若只统计提交量或生成速度，可能低估下游验证负担。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dora.dev/research/2024/dora-report/">DORA | Accelerate State of DevOps Report 2024</a></li>
<li><a href="https://dora.dev/research/2025/dora-report/">DORA | State of AI-assisted Software Development 2025</a></li>
<li><a href="https://tsukumo.ch/journal/ai-adoption-delivery-stability">Does AI improve software delivery? What DORA 2024 found · tsukumo</a></li>
<li><a href="https://www.media.mit.edu/publications/your-brain-on-chatgpt/">Your Brain on ChatGPT: Accumulation of Cognitive... — MIT Media Lab</a></li>
<li><a href="https://www.gitclear.com/ai_assistant_code_quality_2025_research">AI Copilot Code Quality: 2025 Data Suggests 4x Growth in Code ...</a></li>
<li><a href="https://www.linkedin.com/pulse/ai-code-quality-metrics-actually-matter-2026-virtuoso-qa-hbzye">AI Code Quality Metrics That Actually Matter in 2026 - LinkedIn</a></li>

</ul>
</details>

**标签**: `#AI productivity`, `#software engineering`, `#code quality`, `#AI trust`, `#DORA metrics`

---

<a id="item-tech-news-8"></a>
### [Claude 桌面版被曝内置 Umber Finch 设备检查模块](https://x.com/WildVariable01/status/2137028909870858703) ⭐️ 7.0/10

据该帖转述，Anthropic 的 Windows 版 Claude Desktop 内置名为 Umber Finch 的设备检查模块，在离线测试中执行 153 次系统查询并生成含 136 个字段的报告。帖子称，检查范围包括系统语言与时区、设备唯一标识、硬件信息、代理与监听端口、键鼠操作、安全启动与 TPM 状态、虚拟机特征，并会探测 7890 端口以判断是否使用 Clash 等代理内核；Claude Code 命令行版另有包含账号 ID、工作目录和 Git 分支的采集逻辑。Anthropic 随后承认此事，称这是针对部分 Claude Desktop 账号的测试，目的是识别账号农场和转售 Claude 访问权限的人员。Anthropic 表示该测试不读取聊天内容、已经关闭，若未来纳入防滥用机制会进一步说明其工作方式；该帖属于二手社交平台摘要，尚非公开的独立技术审计。

telegram · zaihuapd · 12月28日 03:28

**「背景」** 据 DTF 的报道，LiteLoaderCC 项目的作者对 Windows 版 Claude Desktop 进行逆向分析后，公开了 Umber Finch 模块的存在。据 Pikabu 报道，应用内的 Umber Finch 文件采用 AES-256-GCM 加密，密钥在账号登录时由 Anthropic 服务器下发。LiteLoaderCC 还提供了针对桌面端设备检查与 Claude Code CLI 上报的反检测插件。

**「影响」** 对使用代理、虚拟机或受管设备的用户，这项检查会把 7890 端口、代理与监听端口、虚拟机特征等纳入账号风险评估，从而可能影响其账号被判定为账号农场或转售访问的风险。Anthropic 在研究人员曝光后关闭了这个未披露的测试，但隐私担忧仍集中在硬件、网络和工作环境信息被采集，且若未来纳入防滥用机制，Anthropic 只承诺进一步说明其工作方式。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://dtf.ru/software/5500971-skrytaya-proverka-v-claude-desktop">В Claude Desktop нашли скрытую проверку... — Софт на DTF</a></li>
<li><a href="https://pikabu.ru/story/zabanennyiy_polzovatel_razobral_claude_dlya_windows_i_nashel_skryituyu_proverku_pk__v_anthropic_zayavili_ob_otklyuchenii_14670827">Забаненный пользователь разобрал Claude для Windows... | Пикабу</a></li>
<li><a href="https://github.com/LiteLoaderCC/LiteloaderCC-AntiCheck">GitHub - LiteLoaderCC/LiteloaderCC-AntiCheck: anti - check plugin for...</a></li>
<li><a href="https://www.indiatoday.in/technology/news/story/anthropic-caught-secretly-checking-130-pc-details-on-claude-desktop-and-now-turns-it-off-3069816-2026-12-28">Anthropic caught checking 130 PC details on Claude Desktop ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic Claude`, `#Telemetry`, `#Anti-abuse`, `#Desktop security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普拒签《2026 年出口管制现代化法案》但不行使否决权，法案将于 2027 年 1 月 1 日自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 9.0/10

美国总统特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”、会损害美中关系且对美国国家安全“极其有害”，但他同时表示不行使否决权，法案将按程序于 2027 年 1 月 1 日自动生效。据该报道，法案将把对华芯片出口限制从行政规则写入联邦法律，并把总处理性能（TPP）、内存带宽等具体性能门槛固定下来，明确禁止英伟达 Blackwell 级别等顶级 AI 芯片对华出口。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华芯片限制主要依据商务部制定的行政规则，总统或行政部门可以单方面调整或放宽，而写入法律后，松绑需要国会修法。

**「影响」** 据相关报道，法案还把已售半导体设备的维护与技术服务纳入许可范围，并要求美国盟友在 150 天内让本国的出口管制与美方对齐（tool-2-2），这直接波及荷兰 ASML、日本东京电子等设备供应商，日本与韩国官员已公开表达反对（tool-3-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.trendforce.com/news/2026/12/24/news-u-s-china-extend-trade-truce-to-july-2027-but-chip-export-bill-could-reignite-trade-tensions/">[News] U.S., China Extend Trade Truce to July 2027, but Chip Export ...</a></li>
<li><a href="https://news.cgtn.com/news/2026-12-26/Japan-South-Korea-Europe-push-back-against-US-chip-export-controls-1Tc42Gf2sE0/p.html">Japan, South Korea , Europe push back against US chip export ...</a></li>

</ul>
</details>

**标签**: `#美国芯片出口管制`, `#特朗普`, `#英伟达`, `#半导体供应链`, `#中美关系`

---
{% endraw %}
