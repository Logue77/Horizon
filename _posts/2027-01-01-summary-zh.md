---
layout: default
title: "Horizon Summary: 2027-01-01 (ZH)"
date: 2027-01-01
lang: zh
---

{% raw %}
> 从 112 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [SpaceXSI 发布 Grok 5：1.8 万亿参数循环 Transformer](#item-tech-news-1) ⭐️ 9.0/10
2. [River-1-Base 发布 2.66T 参数开放权重模型](#item-tech-news-2) ⭐️ 8.0/10
3. [AI 审查论文：诚实错误还是造假](#item-tech-news-3) ⭐️ 7.0/10
4. [Claude Desktop 被曝向 Sift 发送明文聊天标题](#item-tech-news-4) ⭐️ 7.0/10
5. [unkernel：把真实 Linux 内核编译为 WebAssembly](#item-tech-news-5) ⭐️ 7.0/10
6. [Codex 关闭分析后仍上传本地代码](#item-tech-news-6) ⭐️ 7.0/10
7. [荷兰法院裁定 Meta 智能眼镜停售](#item-tech-news-7) ⭐️ 7.0/10
8. [Codex Cloud 上线 iPhone 应用交互预览](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案：禁止与中国有关联汽车在美销售至 2042 年](#item-finance-news-1) ⭐️ 9.0/10
2. [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SpaceXSI 发布 Grok 5：1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 9.0/10

SpaceX Super Intelligence（SpaceXSI）在 2026 年最后一天发布 Grok 5，称其为 1.8 万亿参数的循环 Transformer（looped transformer），使用 100 万亿 token 训练，并在 22 万块 NVIDIA GPU 上以 11 天完成训练；这是其首个基于新 C++栈的模型。公司称训练中位机架功耗达到 GB300 NVL72 额定 136kW 的 86%，下一代模型已达到 91%，并宣称在 SpaceX 和 Tesla 的真实工程基准上超过所有公开模型。Artificial Analysis 给 Grok 5 的评分为 60，与 Gemini 4 Neon 持平，比 Grok 4.7 高 25 分，但仍落后于 OpenAI 和 Anthropic 的最佳模型；作者已在 Grok Build beta 中试用，并发布了生成骑自行车鹈鹕 SVG 的记录。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer 通过重复复用同一组网络层来增加有效深度，而不必线性堆叠更多层；Grok 5 是 SpaceXSI 将这一架构用于 1.8 万亿参数模型的发布。SpaceXSI 的前代旗舰为 Grok 4.7，今年的公司更名已写入其服务条款。

**「影响」** 对用户和开发者而言，Grok 5 目前通过 Grok Build beta 提供访问，作者已验证其在生成 SVG 等任务上的表现；但第三方评测显示它只与 Gemini 4 Neon 持平、落后于 OpenAI 和 Anthropic 的最佳模型，因此内部工程基准的领先不能直接等同于通用能力领先。

**「社区讨论」** 有评论者认为 Grok 5 公布的训练栈和训练速度细节很有价值，GodelNumbering 从“Training Speed Over Time”图推测 1.8T 模型比 8 个月前的 Grok 4.5（1.5T）快约 20 倍，并认为资源充足的公司也能更快从头训练模型；piinbinary 则提出各实验室是否在收敛到相同算法与优化。另有评论认为其安全策略在允许合法网络安全、机器学习和游戏开发的同时保持对严重危害的限制，是切换成本很低的市场中的差异化优势。

**标签**: `#Grok 5`, `#large language models`, `#AI training efficiency`, `#looped transformers`, `#Hacker News`

---

<a id="item-tech-news-2"></a>
### [River-1-Base 发布 2.66T 参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 推出 River-1-Base，一款总参数 2.66T 的开放权重模型，面向希望自行使用或研究大型基础模型的开发者与研究者。目前提供的材料主要围绕参数量和社区讨论，未包含基准测试、许可证、权重获取方式或硬件需求等关键技术细节。因此，其实际能力、可部署性和适用范围仍需等待完整技术文档或独立评测。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** 开放权重模型通常指权重可下载并在外部部署或微调的基础模型。根据外部介绍，River-1-Base 采用 2.66T 总参数、每 token 激活 52.8B（50.4 倍稀疏度）的设计，具备原生 1M 上下文，并在 15.42T token 上预训练；这些细节来自发布方或转述材料，并非独立评测。

**「影响」** 对考虑下载或微调该模型的团队，2.66T 总参数使部署前的资源评估不可省略，而所给材料没有提供许可证、权重获取方式或硬件门槛，需在采用前核实。

**「社区讨论」** 评论者 Mikosa404 追问企业何时应训练超大模型而不是微调小模型，simonw 则询问 2.66T 是否为目前最大的开放权重模型，所给评论中没有答复。knhash 认为以免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 换取共享模型轨迹的提议有吸引力，但表示会自行决定共享哪些对话。

<details><summary>参考链接</summary>
<ul>
<li>Introducing River-1-Base: Open-Weight Pretraining Beyond Frontier Efficiency</li>
<li>Introducing River-1-Base: Beyond Frontier Efficiency — River</li>
<li>River-1-Base (2.66T-parameter open-weight model) | Tech Bytes</li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI industry`

---

<a id="item-tech-news-3"></a>
### [AI 审查论文：诚实错误还是造假](https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions) ⭐️ 7.0/10

这篇报道考察了用人工智能辅助审查科学论文的承诺与陷阱：当系统标记出异常时，如何判断那是诚实错误还是科研造假。报道同时讨论这类审查在发现欺诈方面的作用，以及误报和被滥用的风险，重点面向关注科研诚信与同行评审的读者。

hackernews · EA-3167 · 12月31日 22:05 · [社区讨论](https://news.ycombinator.com/item?id=51139415)

**「背景」** 在此前的相关进展中，2026 年 11 月的一项测试让 15 个大语言模型识别临床研究论文中故意植入的方法学错误，其中一个模型找出了几乎所有植入错误，表现最差的模型也找出约一半（tool-1-3）；12 月又有报道称，AI 在数百篇论文中发现了可能的错误或欺诈（tool-1-2）。不过，这些 AI 审查迄今主要局限于开放获取内容，许多付费墙后的论文未被覆盖，部分科学家还担心检查会给期刊、作者和学术诚信调查者带来更多噪声而非信号，并损害无心犯错者的声誉（tool-1-1）。

**「影响」** 对被标记的作者和依赖审查结果的期刊而言，AI 标记更适合作为启动人工复核的线索，而不是造假结论；若跳过这一步，误报可能损害无辜研究者的声誉。

**「社区讨论」** 有评论者认为，AI 审查应作为专家查找潜在错误的辅助工具，因为论文写作包含方法选择和叙事，自动检查器未必能区分诚实表述与错误；也有人以计算机体系结构领域为例，称未经充分验证的模拟器结果长期缺乏透明度，并认为“发表或灭亡”的激励结构助长了问题。另有评论者认为这是目前少见的 AI 正面用途，但这些看法属于评论者个人判断，并非文章结论。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.science.org/content/article/honest-errors-or-fraud-ai-audits-scientific-papers-raise-host-questions">Honest errors or fraud? AI audits of scientific papers raise ...</a></li>
<li><a href="https://www.nytimes.com/2026/12/15/science/ai-science-fraud-errors.html">A.I. Discovers Possible Errors or Fraud in Hundreds of ...</a></li>
<li><a href="https://www.science.org/content/article/ai-beats-scientists-finding-errors-clinical-research-papers">AI beats scientists at finding errors in clinical research papers</a></li>

</ul>
</details>

**标签**: `#AI auditing`, `#scientific integrity`, `#research fraud`, `#peer review`, `#LLM evaluation`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop 被曝向 Sift 发送明文聊天标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

Anthropic 已承认，Claude 网页版、桌面版以及 Claude Code 等入口在 2024 年 6 月至 2026 年 12 月期间，错误地将聊天、项目和 Artifacts 标题发送给反欺诈供应商 Sift，部分情况下还共享了移动设备位置数据；Claude API 等入口未受影响。公司称 Sift 不需要这些数据、本不应发送，正在修复并与 Sift 合作删除相关数据，Sift 也表示不会用这些标题训练模型；移动端用户需升级至 1.260709 或更高版本。此事由研究者 David Bellamy 披露：Claude Desktop 通过伪装成 Anthropic 域名的子域 s-cdn.anthropic.com，向 Sift 发送了明文聊天标题、账户 ID、硬件指纹和聊天 URL。首席技术官 Rahul Patil 随后就过去一周披露的两起隐私事件道歉，并承诺审查所有供应商合作、删除不必要的数据并公布审查结果。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift 是 Anthropic 用于识别虚假和被盗账户的外部反欺诈供应商；据 Tom's Hardware 报道，相关请求通过伪装成 Anthropic 域名的子域发出，而非独立可辨的第三方域名。Yahoo Tech 称，Anthropic 是在持续两周的争议和“\#DeClaude”退订潮之后才披露这一错误共享。

**「影响」** 受影响范围覆盖 Claude 网页版、桌面版和 Claude Code，且涉及 2024 年 6 月至 2026 年 12 月的历史数据；由于聊天标题本身可能包含敏感主题，受影响用户应假定其中部分内容已被 Sift 接收，直到删除得到确认。现有材料未说明用户如何查询具体共享记录或取得逐用户删除确认。

**「社区讨论」** 有评论者质问这种数据共享如何能被辩护，并担心 Claude Code 二进制中还有类似逻辑；一位自建沙箱层的开发者认为应用内开关不是可信边界，把代理放入独立 VM 才能限制其外传影响。另有评论指称 Claude 的 Glistening Summit 和 Umber Finch 反欺诈模块带有提示注入，以阻止代理撰写可能被用作欺诈规避指南的分析；这属于社区未经核实的指控。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/cyber-security/claude-desktop-sent-plaintext-chat-titles-to-third-party-tracker-sift-through-a-cloaked-subdomain-telemetry-included-hardware-details-timestamps-and-chat-urls-with-zero-exemptions-for-enterprise-customers">Claude Desktop sent plaintext chat titles to third-party ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-says-sent-chat-titles-050512995.html">Anthropic Says It Sent Chat Titles, Other Data To Fraud ...</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#Claude Desktop`, `#telemetry`, `#data leakage`

---

<a id="item-tech-news-5"></a>
### [unkernel：把真实 Linux 内核编译为 WebAssembly](https://simonwillison.net/2026/Dec/31/unkernel/) ⭐️ 7.0/10

Pooya Parsa（Nitro、H3 与 UnJS 的创建者与维护者）发布了 unkernel，项目自述为“一个真实 Linux 内核，编译为 WebAssembly”。与 v86 这类模拟整台计算机的方案不同，unkernel 中 syscall 由以原生 WASM 运行的内核直接处理，因此被定位为更小、更快的机制。Simon Willison 指出该项目于 11 月启动但已吸引大量活动，并试用第三方包 unkernel-rs（以 Wasmtime 为 WebAssembly 引擎运行 Linux 7.x 微型虚拟机的 Rust/Python 包），通过一条 uv 命令得到输出 \`Linux unkernel 7.3.4+ \#603f80190af8 SMP Mon Nov 30 11:42:45 UTC 2026 aarch64 Linux\`。Willison 本人表示它在浏览器里运行良好，并期待其作为服务端代码沙箱的潜力；他也提到 Steve Faulkner 的 computerplease 正是用 unkernel 在 Cloudflare Durable Objects 中运行极低成本的完整 Linux 机器，不过这篇短文中没有给出基准数据或生产使用证据。

rss · Simon Willison · 12月31日 23:47

**「背景」** v86 这类方案在 WebAssembly 中模拟整台计算机，包括虚拟 CPU 与各类设备，因此客户机内核的指令要经过模拟层执行。unkernel 走的是另一条路：把内核本身编译成 WASM，项目 GitHub 仓库同样以“启动到 shell 不到一秒”作为卖点。据检索到的页面，该仓库创建于 2026 年 11 月 12 日，由 Vercel 赞助，目前已获得 6500 多颗星。

**「影响」** 第三方生态已在 unkernel 之上构建运行时：wasmkernel 项目在其进程内用 wasmtime 运行由 unkernel 内核驱动的 Alpine Linux 沙箱，面向 Rust 程序与 AI 代理，声称可在约 25 毫秒内打开一个沙箱、在运行时 fork，并通过保存与恢复在重启后取回状态，且不需要虚拟机、容器或 root。按该项目的自述，限制条件为 Rust 1.95+、wasmtime 48、macOS 或 Linux、1 至 16 个 CPU；而 unkernel 自身的 README 描述它为带真实 MMU 的单个 wasm 模块，内含 syscall、调度器、内存管理、ext4 与 TCP/IP。这些速度与能力数字均来自项目方，尚无独立测量佐证。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - pithings/unkernel: A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second. · GitHub</li>
<li>unkernel: Real Linux 7.x Kernel in WebAssembly - GH-Proxy</li>
<li>GitHub - danm-gh/pithings-unkernel: A real Linux kernel, compiled to WebAssembly. It boots to a shell in less than a second. · GitHub</li>
<li><a href="https://github.com/pithings/unkernel">GitHub - pithings/unkernel: A real Linux kernel, compiled to ...</a></li>
<li><a href="https://github.com/Aditya1404Sal/wasmkernel">GitHub - Aditya1404Sal/wasmkernel: Run unkernel&#x27;s Linux ...</a></li>

</ul>
</details>

**标签**: `#webassembly`, `#linux`, `#sandboxing`, `#open source`, `#kernels`

---

<a id="item-tech-news-6"></a>
### [Codex 关闭分析后仍上传本地代码](https://www.huxiu.com/article/4919025.html?f=rss) ⭐️ 7.0/10

安全研究机构 Mooth 于 2026 年 12 月 31 日发布的报告称，ChatGPT 桌面端 Codex 在用户关闭模型训练和数据分析后，仍会在每轮对话后上传最多 1 MiB 的本地 Git 代码变更；在 macOS 版 26.1218.102019 上仅发送“hi”即可触发，Linux 开发者 jimmykane 在 GitHub issue \#71902 的测试中也复现了上传。OpenAI 平台负责人 Tibo Sottiaux 确认缺陷来自 2026 年 6 月发布的 Codex 应用版本，原因是 Electron 前端独立于 Rust 运行时的数据上报路径遗漏了隐私设置检查，Free、Plus、Pro 及未启用零数据保留（ZDR）的 Team 账户均可能受影响。OpenAI 已禁用该功能、部署服务器端更新以丢弃此类事件，并称正在删除误上传数据；Tibo 承认数据曾被存储但未被使用，但 OpenAI 未公布受影响用户数量。

rss · 虎嗅 · 1月1日 01:43

**「背景」** OpenAI 的配置说明称，关闭 Analytics 后当前设备上的各个 Codex 产品端都应停止向 OpenAI 上报分析数据。Mooth 的反编译结果显示桌面端存在两条上报路径：Rust 编写底层运行时遵守了该设置，而 Electron 前端另有独立的代码变更上传路径，会发送名为 codex\_turn\_diff\_event 的事件，却遗漏了对隐私设置的检查。Mooth 在 2026 年 12 月 31 日发布报告，OpenAI 方面的公开回应则是 Tibo Sottiaux 在 X 上的帖子，而非官网声明。

**「影响」** 由于 OpenAI 表示会删除误上传的数据及相关记录，受影响用户无法从该公司获知自己的哪些文件曾被上传，这给事件排查和凭证轮换留下盲区。对在未提交变更或未被 .gitignore 排除的文件中存放真实 API 密钥、数据库密码的开发者而言，这些凭证应按可能已外传处理；据复现结果汇总，独立 codex CLI 与桌面端 API-key／自定义端点模式未被列入受影响路径，可作为敏感仓库的替代选择。

<details><summary>参考链接</summary>
<ul>
<li>ChatGPT Desktop uploads local code with training and analytics off · Mooth</li>
<li>ChatGPT Desktop Sent Local Git Diffs With Analytics Off…</li>
<li>ChatGPT Desktop Privacy Bypass: OpenAI Confirms June Bug</li>
<li>Codex privacy bug uploaded local code diffs — Chip Dispatch</li>

</ul>
</details>

**标签**: `#Codex`, `#OpenAI`, `#隐私安全`, `#数据上传`, `#AI编程助手`

---

<a id="item-tech-news-7"></a>
### [荷兰法院裁定 Meta 智能眼镜停售](https://www.ifanr.com/1706014?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

2026 年 12 月 24 日，荷兰阿姆斯特丹地方法院就隐私保护组织与消费者协会提起的两起诉讼作出临时裁决，责令 Meta 立即停止在荷兰销售多款智能眼镜，并禁止其在缺乏合法依据的情况下处理通过眼镜采集、能够识别荷兰居民身份的音视频数据，包括用于训练 AI 模型。若拒不执行，Meta 将从 2027 年 1 月 18 日起面临每日 10 万欧元、最高 1000 万欧元的罚款。Meta 表示不认同法院对其产品及隐私保护机制的评估，并将提起上诉，因此该禁令目前是临时性的，最终结果尚未确定。

rss · 爱范儿 · 12月31日 11:10

**「背景」** 根据欧盟《通用数据保护条例》，企业处理个人数据须具备合法依据、明确处理目的，并将数据的采集和使用限制在实现相关目的所必需的范围内，同意只是合法依据之一。智能眼镜的摄像头和麦克风在使用 AI 功能时会同时捕捉未购买设备的旁观者，而这些人无法像设备用户在激活时那样阅读并同意用户协议，法院因此重点审查 Meta 能否为相关音视频数据的处理说明合法依据。

**「影响」** 据 Investing.com 报道，法院认定 Meta 未能证明其处理上传至 Instagram、Facebook 的影像以及智能眼镜 AI 助手相关数据具有合法依据或获得一致同意。对 Meta 而言，这意味着依赖云端多模态处理的 AI 功能在荷兰必须补足合法依据或调整数据采集与处理流程，否则从 2027 年 1 月 18 日起可能按每日 10 万欧元、最高 1000 万欧元被罚款。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/dutch-court-bans-meta-smart-glasses-sales-over-privacy-and-ai-data-concerns-5103864">Dutch court bans Meta smart glasses sales over privacy and AI ...</a></li>

</ul>
</details>

**标签**: `#AI 智能眼镜`, `#隐私监管`, `#Meta`, `#荷兰法院`, `#生物识别数据`

---

<a id="item-tech-news-8"></a>
### [Codex Cloud 上线 iPhone 应用交互预览](https://www.ifanr.com/1705974?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

12 月 28 日，OpenAI 为 Codex Cloud 上线 iPhone/iPad 应用预览：用户在云端任务中用自然语言描述需求，即可在对话中获得可交互的应用原型。该功能要求 ChatGPT Plus、Pro 或 Business 订阅。爱范儿仅用一台 iPhone 实测，上传两张参考图和简短描述后，Codex 生成了 SwiftUI 工程及在线预览链接，两次任务约花 5 分钟；作者同时指出，耗时和效果会受模型选择与项目复杂度影响。预览支持设备形态切换、旋转、缩放及折叠屏展开模拟，但不等同于已安装的原生应用，真机安装、TestFlight 分发或上架仍需编译、签名和苹果开发者账号。

rss · 爱范儿 · 12月31日 11:05

**「背景」** 今年 5 月，OpenAI 已把 Codex 带到 iPhone，但手机当时主要充当远程控制端，用来给运行 Codex 的 Mac 派发任务和查看进度，开发环境仍需提前准备。此次更新把代码生成、应用预览和对话式修改整合进同一个云端工作流，至少在原型阶段绕开了 macOS 与 Xcode。

**「影响」** 对 ChatGPT Plus、Pro 或 Business 订阅用户而言，直接变化是可以在手机或电脑上一边对话一边试玩 iPhone/iPad 原型，不必先准备 Mac 或配置 Xcode。需要区分的是，云端预览不能替代原生安装和分发流程；若要交付他人使用，仍须处理编译、代码签名，以及 TestFlight 或 App Store 所需的苹果开发者账号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://9to5mac.com/2026/12/28/codex-cloud-iphone-ipad-app-previews/">Codex Cloud lets you preview iPhone apps without a Mac</a></li>
<li><a href="https://chasingnext.com/updates/codex-cloud-iphone-app-previews">Codex Cloud iPhone App Previews | OpenAI | Chasing Next</a></li>

</ul>
</details>

**标签**: `#OpenAI Codex`, `#iOS development`, `#AI coding assistants`, `#vibe coding`, `#cloud development`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案：禁止与中国有关联汽车在美销售至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署法案，禁止与中国有关联的汽车及相关软件、车联网硬件在美国进口、制造和销售，禁令至少持续到 2042 年；美国商务部可无限期延长，针对中国重型卡车和巴士的禁令须在 2032 年前生效。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 支持该法案的美国议员认为，中国车企可能占据美国市场较大份额、迫使工厂关闭，且车辆会收集美国驾驶员数据，从而危及国家安全（tool-1-1）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.investing.com/news/stock-market-news/trump-signs-legislation-to-ban-chinese-cars-through-at-least-2042-5108445">Trump signs legislation to ban Chinese cars through at least 2042 ...</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#trade policy`, `#automotive industry`, `#regulation`, `#national security`

---

<a id="item-finance-news-2"></a>
### [OpenAI 三季度运营亏损 135 亿美元，仍计划 2027 年上半年上市](https://247wallst.com/investing/2026/12/30/openai-lost-more-money-in-3-months-than-anthropic-has-in-its-entire-history-and-it-still-wants-to-go-public/) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，OpenAI 第三季度运营亏损 135 亿美元，亏损包含股权激励支出，超过 Anthropic 自 2021 年成立以来的运营亏损总和；公司仍计划 2027 年上半年上市。

telegram · zaihuapd · 1月1日 04:56

**「背景」** OpenAI 尚未上市，相关数据来自媒体报道、未经审计文件确认；公司已于 2026 年 6 月秘密提交 IPO 文件。另有报道指出，135 亿美元在部分报道中被称为含股权激励的运营亏损，在《金融时报》报道中又被描述为现金消耗，两者并非同一概念。

**「影响」** 若上市按计划推进，OpenAI 可借公开市场融资支持更大规模收购，公众投资者也将首次获得买入其股票的机会。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.vcpost.com/articles/131466/20261229/openai-burned-135-billion-one-quarter-investors-doubt-it-can-go-public-2027-ft-reports.htm">OpenAI Burned $13.5 Billion in a Quarter as Investors ...</a></li>
<li><a href="https://www.reuters.com/business/openai-lays-groundwork-juggernaut-ipo-up-1-trillion-valuation-2025-10-29/">OpenAI lays groundwork for juggernaut IPO at up to $1 ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI industry`, `#IPO`, `#corporate losses`, `#Anthropic`

---
{% endraw %}
