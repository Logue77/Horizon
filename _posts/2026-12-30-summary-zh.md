---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 183 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [ConfusedTCP：Linux 内核远程内存破坏漏洞](#item-tech-news-1) ⭐️ 9.0/10
2. [26 年历史的 glibc 本地 root 提权漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [GitHub 仓库宣称证明数域上 GL\_n 朗兰兹互反律和广义黎曼猜想](#item-tech-news-3) ⭐️ 8.0/10
4. [谷歌确认两款 Gemini 4 模型代码失窃](#item-tech-news-4) ⭐️ 8.0/10
5. [EWM：让 Emacs 充当 Wayland 合成器与窗口管理器](#item-tech-news-5) ⭐️ 7.0/10
6. [美团 LongCat 用五万国产卡训练万亿模型](#item-tech-news-6) ⭐️ 7.0/10
7. [《Nature》：2025 年 AI 幻觉引文或超 12 万条](#item-tech-news-7) ⭐️ 7.0/10
8. [Claude 桌面端暗藏加密检测模块，Anthropic 称已关停](#item-tech-news-8) ⭐️ 7.0/10
9. [Codex Cloud 上线 iPhone 应用浏览器预览](#item-tech-news-9) ⭐️ 7.0/10
10. [Telegram 开源 TinyASR 语音识别模型，覆盖 75 种语言](#item-tech-news-10) ⭐️ 7.0/10
11. [NHTSA 升级特斯拉门把手调查至约 370 万辆车](#item-tech-news-11) ⭐️ 7.0/10
12. [字节跳动发布 SeedWorld，称五项基准领先](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [ConfusedTCP：Linux 内核远程内存破坏漏洞](https://www.openwall.com/lists/oss-security/2026/12/29/9) ⭐️ 9.0/10

Linux 内核 TCP 栈中新披露的 ConfusedTCP 漏洞可在默认配置下造成远程内核内存破坏。该条目将其列为高优先级安全问题，但所给材料未包含完整公告、受影响版本或修复状态，具体暴露范围仍待通告与发行版公告确认。

hackernews · agusnicco · 12月29日 20:17 · [社区讨论](https://news.ycombinator.com/item?id=51109304)

**「背景」** 公开通告将该问题称为 CVE-2026-157840“ConfusedTCP”，并称远程内核内存破坏自 2012 年 9 月 30 日发布的 Linux 3.6 起就已可能发生。机制上，内核会跟随相关指针找到每 CPU 统计计数器并递增，越界读取到的值因此被转化为内核内存写，可能导致内核崩溃或潜在远程代码执行。

**「影响」** 通告称远程未认证攻击者可触发对内核所用某个值的越界读取，且该值会被当作递增操作的指针，因此暴露相应 IP/TCP 处理路径的主机可能面临内核内存破坏与服务中断。管理员应核对发行版补丁状态，并在修复前尽量减少不必要的外部暴露。

**「社区讨论」** jwilk 提醒邮件列表归档会破坏相关 iptables 命令，并给出正确形式：\`sudo iptables -I INPUT \! -i lo -p icmp --icmp-type destination-unreachable -m u32 --u32 "0&gt;&gt;22&amp;0x3C@20=0x7f000006" -j DROP\`。grey-area 则质疑“所有版本受影响”的范围说法，称 7.4 不受影响，并追问漏洞为何常在补丁发布后才披露；这些均为评论者说法，公告摘要未提供验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss - security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote ...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/29/9">oss-security - CVE-2026-157840 &quot; ConfusedTCP &quot;: Linux remote...</a></li>

</ul>
</details>

**标签**: `#Linux kernel`, `#security vulnerability`, `#memory corruption`, `#TCP/IP`, `#oss-security`

---

<a id="item-tech-news-2"></a>
### [26 年历史的 glibc 本地 root 提权漏洞](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

安全研究人员披露一处据称已存在 26 年的 glibc 本地提权漏洞，称本地用户可借此获得 root 权限而无需密码。现有讨论集中在环境变量清洗遗漏以及字符串处理、NUL 终止和字符集转换问题；该条目本身未提供 CVE、受影响版本或补丁信息，因此不能据此确认具体严重程度和修复范围。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 外部资料将该问题编号为 CVE-2026-136270：glibc 加载器会在 setuid 程序启动前移除危险环境变量，但据称遗漏了 \`OUTPUT\_CHARSET\`，它可被用来选择翻译消息的字符集。资料称，当字符集设为 UTF-7 时，转换后的消息可能不以空字节结尾，从而与后续字符串处理相互作用；报告给出的受影响 glibc 范围为 2.2 至 2.44。

**「影响」** Wakefield 称已在 Debian、Ubuntu、RHEL、Fedora、Amazon Linux 和 Arch 上复现该问题，这意味着这些系统上的管理员需要关注 glibc 更新。外部资料显示 Ubuntu 和 Debian 已提供修复包，而 Red Hat 将部分产品列为受影响、修复可能稍后发布，管理员应核对各自发行版的安全公告和补丁状态。

**「社区讨论」** 评论者 BoppreH 将根因归于多层字符串处理：环境变量黑名单漏掉 \`OUTPUT\_CHARSET\`，字符集名称接受可编程替换规则，未知选项被忽略，且以 NUL 分隔的列表在 UTF-7 转换后改变长度。评论者 tux1968 则表示文章中找不到 \`exploit.py\`，因而无法自行验证该漏洞。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE -2026-136270 · Wakefield</a></li>
<li><a href="https://github.com/ul0gic/glibc-cve-2026-136270">GitHub - ul0gic/ glibc - cve -2026-136270: Read-only check for the glibc ...</a></li>
<li><a href="https://xtralinux.org/news/glibc-cve-2026-136270-output-charset-privilege-escalation/">26 - Year - Old glibc OUTPUT _ CHARSET Flaw ( CVE -2026-136270)...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-3"></a>
### [GitHub 仓库宣称证明数域上 GL\_n 朗兰兹互反律和广义黎曼猜想](https://github.com/constantterm/gln) ⭐️ 8.0/10

对于关注数论与证明核验的研究者，GitHub 仓库 constantterm/gln 于 12 月 29 日发布，宣称证明数域上 GL\_n 的朗兰兹互反律和广义黎曼猜想。该声明目前未经独立核验，Hacker News 上的评论主要是在结果若成立的前提下评估其后果，或根据线索猜测作者身份，而非提供已确认的证明。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** 朗兰兹纲领的这一线路不仅包含 GL\_n 的互反律和函子性，也牵涉动机自守性、Hasse–Weil、weight–monodromy 以及广义黎曼猜想、Ramanujan 和 Selberg 特征值猜想等结果。constantterm/gln 被描述为一个仅署名“anonymous”的 Lean 证明库，声称形式化这些结果。独立的核验页面显示，截至 2026 年 12 月 29 日 15:31 UTC，8 项检查中 5 项通过、1 项仍在运行、2 项因导出过大而没有结论，且尚无检查被否决。

**「社区讨论」** 评论者 QuesnayJr 认为，若结果成立，将一并解决 ProofAtlas 上朗兰兹互反律、数域上椭圆曲线模性、Fontaine–Mazur、广义 Ramanujan 和 weight-monodromy 等若干公开问题；这一判断以结果成立为前提。另一位评论者 xcodevn 根据 100 列换行等线索猜测作者可能是 Alpoge 或其合作者，mfn 则推测未来的问题一旦形式化就可能很快被求解，这些都属于社区意见或猜测。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.math.uwaterloo.ca/~mrubinst/langlands_gln/">The Langlands program over number fields: the Lean repository ...</a></li>
<li><a href="https://math.mit.edu/~drew/gln/?hl=en-CA">Verification files for Lean proofs of Langlands reciprocity ...</a></li>
<li><a href="https://ai-tldr.dev/releases/constantterm-gln-langlands-lean-proof/">Anonymous Lean proof of Langlands for GL_n — 18M… | AI/TLDR</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#Langlands program`, `#number theory`, `#research claims`, `#proof verification`

---

<a id="item-tech-news-4"></a>
### [谷歌确认两款 Gemini 4 模型代码失窃](https://www.huxiu.com/article/4918253.html?f=rss) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其一个用于托管 Gemini 模型的独立云测试环境遭到入侵，攻击者利用一个涉及员工身份验证凭证的漏洞，取得 Gemini 4 Hydrogen 和 Gemini 4 Carbon 部分版本的代码副本。谷歌安全团队已阻断攻击者访问，并表示未发现模型遭篡改、内部人员参与，或客户、用户及训练数据遭未经授权访问的迹象，也未发现其他模型——包括尚未发布的下一代产品——被访问。谷歌安全工程副总裁 Heather Adkins 与谷歌云首席信息安全官 Chris Betz 联名发布公告，但公司未披露被盗代码的具体规模，也未说明此事是否涉及模型权重。谷歌正与执法部门合作，现有产品及业务运行正常。

rss · 虎嗅 · 12月30日 00:23

**「背景」** 在大型语言模型工程中，模型资产通常分为训练脚本、推理框架、架构实现、优化逻辑和服务编排等“代码”，以及训练后形成、承载模型能力的大规模浮点参数“权重”。代码泄露可暴露架构设计与工程优化思路，但若没有对应权重，仍难以直接复制出可用的 Gemini 4；因此公告只写“代码副本”而未交代权重，成为判断事件严重程度的关键缺口。

**「影响」** Alphabet 已向美国证券交易委员会（SEC）提交 Form 8-K，将此次攻击列为重大网络安全事件，FBI 也介入调查并与谷歌合作；这意味着事件已进入监管披露和执法调查程序。谷歌称现有产品及业务运行正常，且未发现客户、用户或训练数据遭未经授权访问，因此目前可确认的客户侧影响不是数据泄露，但模型权重是否失窃仍未说明，知识产权损失范围无法量化。

**「社区讨论」** Hacker News 上的讨论集中在谷歌所称“代码”是否包括模型权重：有评论认为既然公告使用“code”，被盗的应是模型相关软件，也有人指出谷歌说明了用户数据和训练数据的安全状态，却唯独未说明权重。部分开发者从云基础设施安全架构分析，认为直接外传数 TB 权重会受到加密、可信执行环境、节点隔离及 DLP 出站告警限制，而较小的源码仓库借合法员工凭证更易被隐蔽带出；对于网传逾 4TB 的 Carbon 权重截图，技术博主 Andrew Curran 表示尚未找到可靠证据证实。

<details><summary>参考链接</summary>
<ul>
<li>Is the FBI investigating the Google Gemini hack? Google reported it to the bureau, the FT says</li>
<li>Why did Alphabet file an 8-K over the Gemini hack? The SEC requires it for breaches a company deems material</li>

</ul>
</details>

**标签**: `#AI security`, `#Google`, `#Gemini`, `#model theft`, `#cybersecurity`

---

<a id="item-tech-news-5"></a>
### [EWM：让 Emacs 充当 Wayland 合成器与窗口管理器](https://codeberg.org/ezemtsov/ewm) ⭐️ 7.0/10

开源项目 EWM（Emacs Wayland Manager）让 Emacs 直接充当 Wayland 合成器和窗口管理器，并把应用窗口接入 Emacs 的布局与分屏。其代码托管在 Codeberg，目前公开信息主要来自仓库链接和社区评论。现有材料没有给出具体版本号、兼容范围或性能数据，相关能力仍需以项目仓库的后续说明和实际测试为准。

hackernews · long\_\_\_\_cat · 12月29日 05:16 · [社区讨论](https://news.ycombinator.com/item?id=51099258)

**「背景」** 根据项目页面，EWM 是作为 Emacs 动态模块运行的 Wayland 合成器，当前功能包括把 Wayland 应用作为普通 Emacs 缓冲区、在 Emacs 内管理窗口与焦点及按键绑定，并支持全屏。项目目前已转至 Codeberg 开发，ArchWiki 也已有 EWM 条目。

**「影响」** 对希望把窗口管理纳入 Emacs 工作流的 Linux 用户而言，采用 EWM 需要先接受 Wayland 会话这一前提；评论中已有 X11 用户明确表示，不会为此放弃 X11。

**「社区讨论」** 评论者将 EWM 与 Orrery 对比：前者让 Emacs 全面接管窗口管理并把窗口嵌入 Emacs 分屏，后者则让窗口管理器本身成为能与 Emacs 通信并共享项目视图的 Lisp 机器；也有人称这实现了 2022 年“Emacs 应成为 Wayland 合成器”讨论中酝酿多年的设想。另有用户对 Wayland 本身持保留态度，或表示想先试用再决定是否替换现有开发环境，讨论热情多于实际使用经验。

<details><summary>参考链接</summary>
<ul>
<li>ezemtsov/ewm: ewm - Emacs Wayland Manager - Codeberg.org</li>
<li>GitHub - ezemtsov/ewm: EWM - Emacs Wayland Manager · GitHub</li>
<li>EWM - ArchWiki</li>

</ul>
</details>

**标签**: `#Emacs`, `#Wayland`, `#window managers`, `#open source`, `#Linux desktop`

---

<a id="item-tech-news-6"></a>
### [美团 LongCat 用五万国产卡训练万亿模型](https://36kr.com/p/4133201263732232?f=rss) ⭐️ 7.0/10

美团 LongCat 大模型负责人蔡勋梁在《智能涌现》专访中披露，团队自 2023 年起选择国产 AI 芯片，核心考量是规避海外高端 GPU 供应不确定性，而非单卡性能。团队 2024 年 2 月完成首轮较长国产卡试训，随后用约 1.6 万张国产卡训出 450B MoE 模型；2026 年 6 月又在 5 万张国产卡集群上完成 1.6T 参数 LongCat-2.0 的预训练和后训练，有效训练时长占比超过 90%，11 月的 LongCat-2.5 也全程使用国产算力训练。他以英伟达加 CUDA 为 100 分基准，称国产方案可用性约 90 分、硬件可靠性持平或略好，但上一代国产卡训练效率只有 70—80 分，主要额外时间花在每代卡开训前的算子优化。他还表示，主力预训练集群主要使用华为升腾，后训练和推理会使用其他厂商国产卡，目前没有大规模囤卡。

rss · 36氪 · 12月29日 11:24

**「背景」** 美团在 2023 年立项大模型时，首要目标已是训练千亿参数模型；当时国产卡单卡算力不及海外高端 GPU，集群组网、卡间通信和训练稳定性仍在探索，国内首个国产万卡集群直到 2023 年 10 月才跑通。作为对照，LongCat-2.0 在 2026 年 6 月发布时宣称是首个在五万卡国产集群上完成全流程训练与推理的 1.6T 参数模型，并实现超过 1T tokens/day 的稳态日吞吐。

**「影响」** 对考虑迁移到国产算力的团队，蔡勋梁描述的现实约束是：同一次大规模预训练通常只使用一种型号的卡，后训练和推理才混用其他厂商产品；换卡后仍需拿原有实验结果做数值对照，并重新考虑模型结构如何发挥芯片长处。他同时称，AI coding 已把国产卡上的算子适配从“一人周”量级缩短到“一人天”量级，显著降低了上手门槛，但预训练每换一代卡仍需专门优化算子。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.meituan.com/news/NN260630164005904">训 练 全程由 国 产 芯片完成， 万 亿级参数大模型 LongCat - 2 . 0 发布</a></li>
<li><a href="https://finance.sina.com.cn/tech/digi/2026-06-30/doc-inifczzw4924616.shtml">finance.sina.com.cn/tech/digi/ 2026 -06-30/doc-inifczzw4924616.shtml</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#large language models`, `#training infrastructure`, `#Meituan`, `#China AI`

---

<a id="item-tech-news-7"></a>
### [《Nature》：2025 年 AI 幻觉引文或超 12 万条](https://www.huxiu.com/article/4918346.html?f=rss) ⭐️ 7.0/10

康奈尔大学团队 12 月 23 日在《Nature》发表研究，审计了 arXiv、bioRxiv、SSRN 和 PubMed Central 四个数据库的 550 万篇论文、逾 2.4 亿条引文，并将引文标题与 OpenAlex 和 Semantic Scholar 交叉核对。研究估计，2025 年上传的论文中约有 12.8 万条引文指向不存在的文章，数量自 2022 年底 ChatGPT 普及后迅速上升，2024 年增幅最陡。幻觉引文在 AI 快速普及领域、具 AI 辅助写作语言特征的论文、较小研究团队和发表记录较少的作者中更明显，并常被归于真实学者名下，尤其不成比例地抬高有名望男性学者的引用记录。作者也指出，这种基于标题的检测并非完美：数据库覆盖不均，部分论文类型未被系统收录，且真实标题配错误元数据不会被标记。

rss · 虎嗅 · 12月30日 04:34

**「背景」** 大语言模型会生成格式完整、看似合理但实际不存在的参考文献；当这类幻觉进入被引用的文档，就可能沿引用链进入下游研究和高风险决策。科学引文因作者、标题、期刊等字段标准化且可交叉核验，成为审计真实世界模型幻觉的可操作基准；《Nature》论文页面确认该研究于 2026 年 12 月 23 日发表，属于同行评议研究。

**「影响」** 对期刊、预印本平台和审稿人而言，现有预印本审核、同行评议和编辑流程只能筛除少数错误，而约 12.8 万条的年规模表明人工审稿已难以独立兜底；机构需要在投稿和评审环节系统化核验参考文献，但现有 AI 检测工具表现不足，仍须保留人类最终判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nature.com/articles/s41586-026-11457-9">Large language model use distorts the scientific record with ...</a></li>

</ul>
</details>

**标签**: `#AI幻觉`, `#科学引文`, `#科研诚信`, `#大语言模型`, `#Nature`

---

<a id="item-tech-news-8"></a>
### [Claude 桌面端暗藏加密检测模块，Anthropic 称已关停](https://www.huxiu.com/article/4918287.html?f=rss) ⭐️ 7.0/10

开源项目 LiteLoaderCC 在 12 月 25 日公开的逆向报告称，Claude 桌面端安装包内有一个约 255,597 字节的加密文件（代号 Umber Finch）：本地没有解密密钥，只有客户端联网向服务器申请后才会在内存中解出 WebAssembly 程序；离线在 Windows 上运行后，它发起 153 次原生系统查询，生成 3,755 字符、136 个字段的设备画像，涉及调试与注入检测、虚拟机与沙箱、硬件标识、代理与远程访问乃至键鼠操作次数，而在一次真实联网抓包中，服务器只点名下发 26 项检查。Anthropic 员工 Addy Osmani 在 X 上称这是针对部分桌面端账号的反号贩子测试，“我们没有读取你的聊天记录”，且测试已关闭；官方帮助中心承认这段代码“范围超出了测试所需”，称 12 月 15 日至 27 日的测试覆盖不到 10% 的 Free、Pro、Max、Ultra 个人用户，从未在 Team、Enterprise、API 或终端版 Claude Code 上运行，但补充说使用个人套餐的用户“即便是在办公设备上”也可能被包含，并首次承认 iOS 和 Android 客户端同样加入了同类代码。Anthropic 已推送桌面端更新移除该模块，LiteLoaderCC 确认新版本已删除，但手机端清除代码的应用商店更新尚未上线；同时 Hacker News 上有开发者（@gruez）认为按任何合理定义这都不算键盘记录器，反欺诈与游戏反作弊脚本本来就会加密运行，拆包方与 Anthropic 也均未发现其读取聊天记录或记录具体按键字符。

rss · 虎嗅 · 12月30日 02:16

**「背景」** 据本文梳理，这不是 Anthropic 第一次在客户端中埋入未披露的检测代码：今年 4 月发布的 Claude Code 2.1.91 更新日志只字未提相关改动，直到 7 月才被外部开发者发现其中含有专门识别中国时区与代理域名的追踪逻辑，曝光当天即被删除，官方同样称其为打击违规转售的“反滥用实验”，阿里巴巴随后通知员工在办公环境禁用 Claude Code。外部报道也确认，此次被研究人员称为“等待指令、扫描电脑并回传报告”的 Umber Finch 机制出现在 Windows 与 macOS 的 Claude 桌面客户端中。

**「影响」** 受影响的企业安全团队无法靠本地检查自证设备是否被扫描：开源自查脚本 Umber-Finch-check 的作者指出日志会轮转、记录可被删除、服务器也不总要求回传全部字段，本地查不到不能排除数据已上报，而官方承认扫描范围可能覆盖在办公设备上登录过个人套餐的员工电脑，因此管控边界不能只划在 Team 与 Enterprise 套餐上。此外，移动端的清理尚未随应用商店更新落地，装有上述客户端的手机仍可能保留同类代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bleepingcomputer.com/news/security/anthropic-removes-claude-app-system-scanner-after-backlash/">Anthropic removes Claude app system scanner after privacy ...</a></li>

</ul>
</details>

**标签**: `#AI privacy`, `#Anthropic Claude`, `#security research`, `#telemetry and data collection`, `#reverse engineering`

---

<a id="item-tech-news-9"></a>
### [Codex Cloud 上线 iPhone 应用浏览器预览](https://www.ifanr.com/1705161?utm_source=rss&amp;utm_medium=rss&amp;utm_campaign) ⭐️ 7.0/10

OpenAI 宣布 Codex Cloud 支持 iPhone 和 iPad 应用的实时交互预览：用户在 ChatGPT 手机端描述需求后，Codex 在云端生成 SwiftUI 代码并提供浏览器链接，可直接试用并继续用自然语言修改。该功能已向拥有 Codex Cloud 权限的 ChatGPT Plus、Pro 和 Business 用户开放，暂不支持 Android 和 Apple Watch。不过，浏览器预览只覆盖部分 SwiftUI 功能；若要把应用真正安装到 iPhone，仍需 Mac 和 Xcode 完成构建、签名和安装。文章引述开发者测试称，云端并非运行真正的 iOS 模拟器，而是在 Linux 虚拟机中把 Swift 编译为 WebAssembly 后在浏览器运行，Codex 负责人也承认目前无法为每位用户提供云端 Mac。

rss · 爱范儿 · 12月29日 09:15

**「背景」** iOS 应用要在设备上完整运行，通常需要 Xcode 提供的构建、签名与模拟环境；OpenAI 帮助中心将此次新能力说明为可在浏览器中试用生成的 iPhone 或 iPad 应用，无需配置 Xcode。

**「影响」** 对没有 Mac 的用户，这套流程可用于快速验证 SwiftUI 原型和界面改动，但要得到可安装的原生 iOS 应用，仍需回到 Mac 与 Xcode，浏览器预览也不能替代真机兼容性测试。若目标只是个人常驻使用的小工具，文章中提到的 PWA 路线目前更接近即开即用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://help.openai.com/en/articles/20001545-using-codex-cloud">Using Codex Cloud - OpenAI Help Center</a></li>

</ul>
</details>

**标签**: `#OpenAI Codex`, `#iOS 开发`, `#AI 编程代理`, `#Apple 开发者工具`, `#移动应用开发`

---

<a id="item-tech-news-10"></a>
### [Telegram 开源 TinyASR 语音识别模型，覆盖 75 种语言](https://github.com/dkaraush/tinyasr) ⭐️ 7.0/10

Telegram 已在 GitHub 和 Hugging Face 开源语音识别库 TinyASR，提供覆盖 75 种语言的 INT4 量化 Zipformer 模型，单个模型约 30–38 MiB。模型可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。Pavel Durov 称其在 Hugging Face 全类别排名第一、是 75 种语言中最好的端侧语音转文字模型，但公告未附带评测细节，这些说法仍待独立验证。

telegram · zaihuapd · 12月29日 16:11

**「技术背景」** 按项目文档，TinyASR 采用 INT4 量化的 Zipformer 声学编码器，搭配 RNN-T 或 TDT 解码器，并以 gzip 压缩分发，支持流式加载和分块滑窗转写（tool-1-2、tool-1-3）。同仓库还提供约 4 MiB 的 tinylid 语种识别模型，覆盖 78 种语言，只处理 Silero VAD 检出的语音（tool-1-1）。

**「开发影响」** 对计划在移动端或浏览器中集成该模型的开发者，实际内存预算应按文档给出的加载后约 46 MB（每个模型）计算，而不能只看 30–38 MiB 的压缩包大小（tool-3-1）。这关系到模型能否在内存受限的设备上与应用界面、音频缓冲等组件同时运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/ TinyASR · Hugging Face</a></li>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/ tinyasr : Lightweight speech recognition library and...</a></li>
<li><a href="https://reddyx.xyz/en/repo/dkaraush-tinyasr">dkaraush/ tinyasr — Rust Library For ON-Device Speech</a></li>
<li>TelegramMessenger/TinyASR · Hugging Face</li>

</ul>
</details>

**标签**: `#speech recognition`, `#open-source models`, `#on-device AI`, `#quantization`, `#multilingual`

---

<a id="item-tech-news-11"></a>
### [NHTSA 升级特斯拉门把手调查至约 370 万辆车](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

美国国家公路交通安全管理局（NHTSA）于 12 月 28 日将特斯拉电子门把手调查从初步评估升级为工程分析，范围扩大至约 370 万辆 Model S、Model X、Model 3、Model Y 和 Cybertruck。该机构已收到 34 起电子门把手失效投诉，其中 29 起称乘员被困，另有 1 起受伤。NHTSA 称，高压系统断电后，门把手和门锁仅由 12V 电池供电，电池耗尽时车主需通过跨接启动线外接供电才能进入；车内虽有机械释放杆，但找不到或不会使用的人仍面临风险。

telegram · zaihuapd · 12月30日 00:05

**「背景」** 这项调查此前是 2025 年 9 月启动的初步评估，覆盖 174,290 辆车；NHTSA 此次将其升级为工程分析，并将范围扩大至约 370 万辆。

**「影响」** 对覆盖范围内的车主而言，在调查完成前应确认车内机械释放杆的位置和使用方法，因为一旦 12V 电池耗尽，门锁无法正常开启，这是无需外接供电的进入方式。

<details><summary>参考链接</summary>
<ul>
<li>NHTSA expands Tesla door handle probe to 3.7M cars, nearly every Tesla | Electrek</li>

</ul>
</details>

**标签**: `#Tesla`, `#NHTSA`, `#车辆安全`, `#电子门把手`, `#汽车硬件`

---

<a id="item-tech-news-12"></a>
### [字节跳动发布 SeedWorld，称五项基准领先](https://mp.weixin.qq.com/s/VaHAb42hmulKEKkz_8ZdrQ) ⭐️ 7.0/10

字节跳动 Seed 团队于 12 月 29 日发布世界模型 SeedWorld，称其可根据提示词或图片生成可实时交互的虚拟世界，并支持分别控制视角、物体运动和事件，以及用键鼠或文字指挥角色、拖动物体设定轨迹并同步生成声音。团队称 1.0 Preview 版在五项公开基准上超过此前最佳结果，其中物理预测得分为 61.00，第二名为 55.10；还称该模型可用于训练机器人、提高真机任务成功率。上述成绩和效果均来自团队自述，目前公开材料未提供技术细节、论文或独立验证；预览版仅向受邀企业开放，其他用户可申请候补。

telegram · zaihuapd · 12月30日 03:04

**「背景」** 据 AICrier 报道，SeedWorld（官方名 Seed-World 1.0 Preview）最早在 12 月 16 日的火山引擎 FORCE 大会上展示，并计划接入 Dreamina 创作套件。此次发布将该模型推进到预览阶段，但开放范围仍限于受邀企业。

**「影响」** 对开发者和企业用户而言，现阶段能直接试用 SeedWorld 的只有受邀企业，其他团队只能进入候补名单；在独立评测或机器人真机结果公布前，其宣称的基准领先幅度和训练收益仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aicrier.com/post/m62tw0fwsezvzet2jnsb">Dreamina to add ByteDance SeedWorld model — AICrier</a></li>

</ul>
</details>

**标签**: `#world models`, `#generative AI`, `#ByteDance`, `#robotics`, `#benchmarks`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 7.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成系统完备、高效实用、智能绿色、安全可靠的现代化城市基础设施体系。规划明确“十五五”期间建设改造地下管网 77 万公里，并补强综合交通和停车设施、供水供热、无障碍适老化以及燃气、排水防涝、道路桥梁等领域的安全韧性建设。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 据住房城乡建设部此前通报，“十四五”时期全国建设改造城市地下管网 100 万公里，此次规划提出的 77 万公里任务量低于该完成量。

**「影响」** 据媒体对相关规划的报道，这 77 万公里中燃气管道约 20 万公里、供热管道约 12 万公里、排水和供水管道各约 17.5 万公里、污水管道约 10 万公里，燃气、供水、供热等公用事业单位及管网施工企业将承担主要建设量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20260608A03PDG00">住建部：“十四五”时期建设改造城市地下管网100万公里</a></li>
<li><a href="https://m.163.com/dy/article/KVJNOM8T05568W0A.html?spss=news-hotlist-wap-index">地 下 基 建 蓄势突围 万 亿 管 网 开辟 城 ...|燃气_手机 网 易 网</a></li>
<li><a href="https://news.qq.com/rain/a/20260608A07RU900">news.qq.com/rain/a/20260608A07RU900</a></li>

</ul>
</details>

**标签**: `#China policy`, `#urban infrastructure`, `#15th Five-Year Plan`, `#construction`, `#utilities`

---
{% endraw %}
