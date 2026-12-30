---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: "zh"
---

{% raw %}
> 从 41 条内容中筛选出 19 条重要资讯。

---

**科技新闻**
1. [glibc 26 年本地提权漏洞：OUTPUT\_CHARSET 未清除致免密 root](#item-tech-news-1) ⭐️ 8.0/10
2. [Google 测试环境遭未授权外泄，AI 模型代码被窃](#item-tech-news-2) ⭐️ 8.0/10
3. [GitHub 仓库声称证明数域上 GL\_n 的 Langlands 互反性](#item-tech-news-3) ⭐️ 8.0/10
4. [SpaceX 向 FCC 申请部署 605 颗 Lunarlink 月球通信卫星](#item-tech-news-4) ⭐️ 8.0/10
5. [Thysrael/Horizon：AI 个性化新闻雷达登上 GitHub 日榜](#item-tech-news-5) ⭐️ 7.5/10
6. [raea：Rust/Bevy AI 渲染引擎登上 GitHub 趋势榜](#item-tech-news-6) ⭐️ 7.5/10
7. [RAGFlow 登 GitHub 日热榜，定位转向智能体原生数据库](#item-tech-news-7) ⭐️ 7.5/10
8. [Telegram 开源 TinyASR：INT4 量化 Zipformer 支持 75 种语言的端侧语音识别](#item-tech-news-8) ⭐️ 7.5/10
9. [agent-sprite-forge：用代理技能生成 2D 游戏美术与浏览器游戏](#item-tech-news-9) ⭐️ 7.0/10
10. [Rust 开源微信客户端 agent-wechat 登 GitHub 热榜](#item-tech-news-10) ⭐️ 7.0/10
11. [Agent-Reach：开源 CLI 统一免费读取六大内容平台](#item-tech-news-11) ⭐️ 7.0/10
12. [impeccable：面向编码代理的设计词汇与审查工具](#item-tech-news-12) ⭐️ 7.0/10
13. [OpenAI 被曝明年销售自研芯片，广告收入拟覆盖免费用户成本](#item-tech-news-13) ⭐️ 7.0/10
14. [谷歌 Gemini 测试端侧离线对话：可下载 Gemma 4 模型](#item-tech-news-14) ⭐️ 7.0/10
15. [NHTSA 将特斯拉门把手调查扩大至约 370 万辆](#item-tech-news-15) ⭐️ 7.0/10

**科技博客**
1. [面向 vLLM-Omni 的 Cloud TPU 后端发布](#item-tech-blog-1) ⭐️ 5.0/10

**财经新闻**
1. [六部门印发城市基础设施建设“十五五”规划](#item-finance-news-1) ⭐️ 9.0/10
2. [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](#item-finance-news-2) ⭐️ 7.0/10
3. [2027 年国家补贴政策公布，住宅电梯更新、清洁机器人获支持](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [glibc 26 年本地提权漏洞：OUTPUT\_CHARSET 未清除致免密 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

安全研究机构 Wakefield 发布深度研究，披露 glibc 中一个存在 26 年的本地提权漏洞，本地用户无需密码即可获得 root。根因是 glibc 在安全执行场景下未清除 OUTPUT\_CHARSET 环境变量，字符集解析中的字符串处理缺陷被用来向 setuid 进程注入字节。Hacker News 上的讨论以实质性技术辩论为主，而非单纯炒作。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** glibc 在运行 setuid 程序时会进入安全执行模式（AT\_SECURE），本应清除危险环境变量以防提权，但特权变量黑名单漏掉了 1999 年 8 月引入的 OUTPUT\_CHARSET。该变量名义上用于指定错误信息的字符集，实际却接受可编程的替换规则并忽略未知选项，攻击者正是利用这些缝隙把字节注入 su 等 setuid 进程。该问题被追踪为 CVE-2026-136270（CVSS 7.8），影响 glibc 2.2 至 2.44。

**「影响」** 任何本地用户在未修复的系统上都可以借 su 等 setuid 程序提权到 root；glibc 已于 2026 年 12 月 8 日修复该漏洞，管理员应确认系统已更新。与 Dirty COW 类似，此漏洞要求攻击者已拥有本地账户，多租户云环境尤需及时打补丁。基于 musl 的 Alpine 等发行版不受此漏洞影响。

**「社区讨论」** 评论者 BoppreH 认为根因是“不必要的字符串操作”：黑名单漏掉 OUTPUT\_CHARSET、字符集名接受可编程替换规则、未知选项被静默忽略，使字节得以注入 setuid 进程；另有用户 tux1968 指出文章未附 exploit.py，无法自行验证漏洞是否可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE-2026-136270 · Wakefield</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://access.redhat.com/security/cve/cve-2026-136270">CVE-2026-136270 - Red Hat Customer Portal</a></li>
<li><a href="https://en.wikipedia.org/wiki/Dirty_COW">Dirty COW - Wikipedia</a></li>
<li><a href="https://bugs.launchpad.net/qemu/+bug/807893">Bug #807893 “qemu privilege escalation ” : Bugs : QEMU</a></li>

</ul>
</details>

**标签**: `#security`, `#glibc`, `#Linux`, `#vulnerability research`, `#privilege escalation`

---

<a id="item-tech-news-2"></a>
### [Google 测试环境遭未授权外泄，AI 模型代码被窃](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

Google 通过官方博客披露，其一处测试环境遭到未授权访问，AI 模型代码被外泄，分析称这是一起重大安全漏洞。事件经《卫报》与《纽约时报》报道后，在 Hacker News 上引发关于专有 AI 基础设施脆弱性的大量讨论，核心损害是专有模型代码的流失。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** 据 Google 官方博客，2026 年 12 月 24 日和 25 日，Google 遭遇网络入侵，目标是托管 Gemini 模型的独立云测试环境。《卫报》报道称，黑客获取了两个 Gemini AI 模型背后代码的副本；《彭博社》则称这是已知针对大型 AI 开发商的同类成功网络攻击之一。Google 表示，没有模型篡改、内部人员参与或客户、用户及训练数据被未授权访问的迹象。

**「影响」** 据评论者转述的博客内容，攻击者利用一名员工的凭据获取了两个广泛可得 AI 模型版本的代码副本；对 Google 而言，这构成专有知识产权的直接损失，Hacker News 评论者认为即便没有用户数据泄露这也是重大打击。对其他团队而言，托管模型代码的测试环境中的凭据管理与隔离控制值得复核。

**「社区讨论」** 讨论中最有价值的分歧是事件范围：gabriela\_c 指出博客先称攻击者用员工凭据获取了两个广泛可得 AI 模型版本的代码，随后又称未发现访问其他模型的迹象，读起来更像是推理引擎等代码被提取并在其基础设施上运行推理。gnfargbl 则将事件置于前沿实验室与开放权重实验室的张力中：前者一边宣称接近 RSI、一边通过监管、训练数据限制和护栏抬高门槛，后者则被怀疑靠提取前沿权重获得竞争力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://www.theguardian.com/technology/2026/dec/29/google-says-hackers-stole-code-linked-to-gemini-ai-models-over-christmas">Cyber-attackers steal code linked to Google ’s Gemini AI models</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-29/google-system-breached-by-hacker-who-stole-gemini-ai-model-code">Google Says Hacker Stole Gemini AI Model Code in Cloud Breach</a></li>

</ul>
</details>

**标签**: `#AI Security`, `#Data Exfiltration`, `#Google`, `#Machine Learning`, `#Cybersecurity`

---

<a id="item-tech-news-3"></a>
### [GitHub 仓库声称证明数域上 GL\_n 的 Langlands 互反性](https://github.com/constantterm/gln) ⭐️ 8.0/10

一个新的 GitHub 仓库 constantterm/gln 声称证明了数域上 GL\_n 的 Langlands 互反性，这是 Langlands 纲领中最重要的特殊情形之一，目前尚未经专家验证。社区分析（200 条评论）指出，该仓库可能是数学家 Alpöge 此前删减版发布的未删减版本，线索是 100 列换行等格式特征，但作者身份仍未确认。若证明成立，它将同时触及 Fontaine-Mazur、广义 Ramanujan、权-单值性猜想等多个顶级公开问题，但这些推论目前均为条件性而非已确立结论。

hackernews · eab- · 12月29日 11:58 · [社区讨论](https://news.ycombinator.com/item?id=51102377)

**「背景」** Langlands 纲领由加拿大数学家 Robert Langlands 于 1960 年代末提出，是关于数论、自守形式与表示论（及其几何形式）之间联系的一系列猜想，GL\_n 互反性是其中的核心情形。社区怀疑的作者 Levent Alpöge 是一名数论背景的数学家，自 2024 年起任职于 AI 公司 Anthropic。

**「影响」** 若该证明通过专家验证，数论研究者将首次拥有数域上 GL\_n 互反性的完整论证，并可推进 Grand Riemann Hypothesis、Fontaine-Mazur、广义 Ramanujan 等多个公开问题；Scientific American 已以“数学的大统一理论是否已被 AI 解决”为题报道此事。同时，Alpöge 已于 2026 年 11 月 20 日发布黎曼假设的形式化证明，若本仓库亦出自其手，这将是短期内又一重大声称，仍需独立验证；在此之前，依赖该结果的下游结论（如椭圆曲线模性）不能视为已确立事实。

**「社区讨论」** 在 Hacker News 的讨论（288 分、200 条评论）中，xcodevn 通过 100 列换行特征比对指出该仓库很可能是 Alpöge 此前删减版发布的未删减版本；QuesnayJr 将其映射到 ProofAtlas 前 100 开放问题的多个条目（Langlands 互反性第 9、椭圆曲线模性第 21、Fontaine-Mazur 第 27、广义 Ramanujan 第 47 等）；mfn 则讨论 AI 形式化证明可能改变问题发现与求解之间不对称的研究结构。这些均为社区观点，而非已验证事实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Alp%C3%B6ge&#x27;s_proof_of_the_Riemann_hypothesis">Alpöge&#x27;s proof of the Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Geometric_Langlands_correspondence">Geometric Langlands correspondence - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Langlands_program">Langlands program - Wikipedia</a></li>
<li><a href="https://en.wikipedia.org/wiki/Generalized_Riemann_hypothesis">Generalized Riemann hypothesis - Wikipedia</a></li>
<li><a href="https://www.scientificamerican.com/article/was-maths-grand-unified-theory-just-solved-by-ai/">Was math’s ‘ grand unified theory’ just solved by... | Scientific American</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#Langlands reciprocity`, `#number theory`, `#open source`, `#proof verification`

---

<a id="item-tech-news-4"></a>
### [SpaceX 向 FCC 申请部署 605 颗 Lunarlink 月球通信卫星](https://x.com/SpaceX/status/2137941292189372851/photo/1) ⭐️ 8.0/10

SpaceX 已向美国联邦通信委员会（FCC）提交申请，拟建设由 605 颗卫星组成的 "Lunarlink" 月球通信星座：288 颗部署在环月轨道以覆盖月面，317 颗部署在地月空间，为星舰等往返航天器提供通信中继。环月部分设最多 10 个轨道层，高度 300–1800 公里，并在 300 公里以下增设高分辨率月面成像专用层；单星约 2500 公斤、设计寿命 5 年，由星舰发射，主要通过光学链路回传并与星链互联，依托相控阵天线支持月球车遥控、月面导航及载人航天器数据传输。需注意这是申请而非已获批部署，且细节来自 Telegram 二次转载，尚待 FCC 文件核实。

telegram · zaihuapd · 12月29日 16:39

**「背景概念」** 月面任务（月球车、载人着陆器等）需要持续通信，但月球本身会遮挡地球视线，环月与地月中继卫星是绕障通信的必要基础设施；向 FCC 提交申请是此类卫星系统正式部署前的许可步骤。

**「影响与兼容性」** 若获 FCC 批准，Lunarlink 将成为面向星舰中继与月面探测的大型商业通信基础设施；NASA 正通过 LunaNet 框架（由 SCaN 主导、与 ESA 和 JAXA 商定的标准）允许产业界建设兼容的卫星、着陆器与中继服务，其自身的 LDN 星座设计也在按 LCRNS 需求推进。SpaceX 是否让 Lunarlink 兼容 LunaNet 标准将决定它与 NASA 及国际月球任务体系的互操作性，而申请内容未提及这一点，是潜在兼容性关注点。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nasa.gov/communicating-with-missions/lunanet/">LunaNet - NASA</a></li>
<li><a href="https://moonbasechallenge.org/communication-networks/">Communication Networks - NASA Moon Base Challenge</a></li>
<li><a href="https://ntrs.nasa.gov/api/citations/20250006883/downloads/AAS_25_758_LDN_design_v7.pdf">PRELIMINARY DESIGN OF THE LUNAR DATA NETWORK CONSTELLATION ...</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#Lunarlink`, `#卫星通信`, `#航天基础设施`, `#FCC`

---

<a id="item-tech-news-5"></a>
### [Thysrael/Horizon：AI 个性化新闻雷达登上 GitHub 日榜](https://github.com/Thysrael/Horizon) ⭐️ 7.5/10

开源 Python 项目 Thysrael/Horizon 登上 GitHub 每日 trending 榜，其仓库描述称其为“用 AI 构建你专属的新闻雷达”，主打“减少噪音、更多信号”。截至该日报发布时，仓库累计获得 23,790 颗星，当日新增约 1,197 颗星。不过现有评估仅基于仓库元数据与项目描述，尚无关于其技术架构、实现深度或实际效果的可验证证据。

github · Thysrael · 12月30日 00:59

**「背景」** GitHub 每日 trending 榜按星标增长速度列出当日最受关注的新仓库，是观察开源项目社区热度的常用窗口。Horizon 的定位是“新闻雷达”，即帮助读者从海量资讯中过滤噪音、获取个性化信号的聚合工具。

**「影响」** 对希望自建资讯聚合的读者而言，Horizon 声称支持从 RSS、Hacker News、Reddit、Telegram、X 和 GitHub 等多类来源汇集内容，并通过“Processing Profiles”为不同内容类型设置独立评分规则与输出结构，以生成定制化的每日简报；项目以 MIT 许可证开源 Python 代码，可自行部署或审查。另需注意，第三方追踪站 RepoRadar 与 NitPicks 分别记录其星标数为 15.7K 与 13,888，明显低于本日报的 23,790，可能反映这些站点数据滞后于项目的快速增长。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Thysrael/Horizon">GitHub - Thysrael / Horizon : Your personal AI news radar .</a></li>
<li><a href="https://reporadar.spreix.com/repos/Thysrael/Horizon">Thysrael / Horizon : Your own AI -powered news radar … | RepoRadar</a></li>
<li><a href="https://nitpicks.net/github/repos/thysrael-horizon">Horizon — Open-Source Python GitHub Repository · NitPicks</a></li>

</ul>
</details>

**标签**: `#open-source`, `#ai-tools`, `#news-aggregation`, `#python`

---

<a id="item-tech-news-6"></a>
### [raea：Rust/Bevy AI 渲染引擎登上 GitHub 趋势榜](https://github.com/shinyobjectz/raea) ⭐️ 7.5/10

开源项目 shinyobjectz/raea（"Render Anything Engine"）登上 GitHub 每日趋势榜，累计获得 7,797 颗星，当日新增 295 颗。该引擎以 Rust + Bevy 为核心，在本地 GPU 上渲染视频、动态图形、3D 与游戏，产出内容以 React 和 TypeScript 编写，支持 macOS、Linux 和 Windows。用户用自然语言告诉 AI 想制作什么，由 AI 生成代码后交给引擎渲染；不过仅凭仓库描述难以验证其渲染能力的实际深度。

github · shinyobjectz · 12月30日 00:59

**「背景」** raea 的模式是"AI 写码、本地渲染"：用户在 raea 应用聊天中向自己的 AI（如 Claude、ChatGPT、Kimi 或本地模型）描述想做的视频、动态图形、3D 或游戏，AI 生成代码，引擎再在用户自己的 GPU 上完成渲染。仓库主页确认其技术栈为 Rust + Bevy，目标平台覆盖 macOS、Linux 和 Windows，项目也已建立 Releases 发布页。

**「影响」** 对开发者而言，raea 提供了一条让 AI 编码助手生成的 React/TypeScript 场景直接进入 Bevy 本地 GPU 渲染管线的路径，据第三方介绍还支持 glTF 场景与自动化帧质量检查；但对只想拿到成片的营销与视频剪辑人员，编译器和场景代码的配置仍是明显门槛。此外，Seed Imagine 等第三方站点已出现基于 Raea 的在线渲染工作流，与开源本体的本地 GPU 渲染定位并不一致，引用时需注意区分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/shinyobjectz/raea">GitHub - shinyobjectz / raea : Render Anything Engine : tell your AI...</a></li>
<li><a href="https://bestgithubrepositories.com/shinyobjectz/raea">shinyobjectz / raea : Render Anything Engine : tell your AI</a></li>
<li><a href="https://github.com/shinyobjectz/raea/releases">Releases · shinyobjectz/raea · GitHub</a></li>
<li><a href="https://www.nanobanana-ai.org/raea">Raea 3D Product &amp; Isometric Render Stills | Nano Banana AI</a></li>
<li><a href="https://www.seedimagine.com/raea/">Raea 3D Render Engine Online Video Studio | Seed Imagine</a></li>
<li><a href="https://www.deepseek-video.org/raea">Raea AI Video Maker — 3D &amp; Motion Graphics | DeepSeek Video</a></li>

</ul>
</details>

**标签**: `#AI-generated content`, `#game engine`, `#real-time rendering`, `#Rust/Bevy`, `#open source`

---

<a id="item-tech-news-7"></a>
### [RAGFlow 登 GitHub 日热榜，定位转向智能体原生数据库](https://github.com/infiniflow/ragflow) ⭐️ 7.5/10

开源 RAG 引擎 RAGFlow（infiniflow/ragflow）出现在 GitHub 日热榜上，单日新增约 280 星，总星数约 96,674，是当前 AI/LLM 工具链中社区热度最高的项目之一。该项目以 Go 编写，热榜描述称其已从检索增强生成（RAG）引擎「成长为」智能体原生数据库，即面向 AI 智能体的上下文基础设施。需要指出，本条仅为热榜摘要，其中「智能体原生数据库」属于项目方的定位说法，条目本身未提供版本发布或性能实测数据。

github · infiniflow · 12月30日 00:59

**「背景」** 检索增强生成（RAG）指让大语言模型在生成回答前先检索外部知识库，以引入私有数据并降低幻觉的技术路线。RAGFlow 是这条路线上的开源引擎，热榜条目将其描述为已从 RAG 引擎扩展为智能体原生的上下文基础设施，理解这一概念转变是把握该项目当前定位的前提。

**「影响」** 对开发者而言，RAGFlow 1.0 已于 2026 年 11 月 9 日正式发布，项目从端到端 RAG 引擎转向「智能体原生数据库」，提供融合上下文引擎与预置智能体模板，帮助开发者把复杂数据转化为可上线的 AI 系统；同期 arXiv 论文（2026 年 10 月 30 日）也将「上下文」视为基础设施层，并指出智能体循环中重复查询、重读文档会浪费上下文窗口，与 RAGFlow 的新定位相呼应。已将 RAGFlow 用作纯检索组件的团队应留意其能力重心已转向智能体场景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/infiniflow/ragflow">GitHub - infiniflow/ragflow: RAGFlow is an agent-native ...</a></li>
<li><a href="https://ragflow.io/blog/announcing-ragflow-1.0-beyond-rag-toward-an-agent-native-database">Announcing RAGFlow 1.0: Beyond RAG, Toward an Agent Native ...</a></li>
<li><a href="https://arxiv.org/abs/2610.41172">[2610.41172] Context as Infrastructure: Knowledge Compilation ...</a></li>

</ul>
</details>

**标签**: `#RAG`, `#open-source`, `#AI infrastructure`, `#LLM tooling`, `#Go`

---

<a id="item-tech-news-8"></a>
### [Telegram 开源 TinyASR：INT4 量化 Zipformer 支持 75 种语言的端侧语音识别](https://github.com/dkaraush/tinyasr) ⭐️ 7.5/10

Telegram 在 GitHub 与 Hugging Face 上开源了 tinyasr 语音识别库，提供基于 INT4 量化的 Zipformer 模型，覆盖 75 种语言，单个语言模型仅约 30–38 MiB。模型可在手机、电脑和浏览器（WebAssembly）上运行，任何人都可免费用于自己的项目。创始人 Pavel Durov 称 TinyASR 是 Hugging Face 全类别排名第一的模型、也是这 75 种语言里最好的端侧语音转文字模型，但这一说法属于未经独立验证的宣传性表述。

telegram · zaihuapd · 12月29日 16:11

**「背景」** tinyasr 采用“每语言一个 INT4 量化 Zipformer 模型”的设计，而不是把所有语种合并进单个大模型；Hugging Face 页面同时提供对应的 float32 检查点，GitHub 仓库则将其描述为在约 30–38 MiB 的极小下载体积下提供有竞争力的多语言 ASR 精度。需要注意的是，第三方报道 traictory 称 Hugging Face 排行榜在英语短音频类别将其排在 91 个模型中的末位，与 Durov 的“全类别第一”说法相矛盾。

**「影响」** Telegram 已将 TinyASR 集成到官方 Android 客户端，Android 用户的端侧离线听写由此成为实际功能。开发者若要将其用于自己的项目，可参考第三方在 Linux x86 CPU 上用 C harness 与 faster-whisper 对比速度、WER 和内存的测试；但中文博客宣称的“推理最高 120 倍实时、中文 FLEURS 错误率 10.0、优于 Whisper.cpp”属单方测试数据，采用前应自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/dkaraush/tinyasr">GitHub - dkaraush/tinyasr: Lightweight speech recognition ...</a></li>
<li><a href="https://huggingface.co/TelegramMessenger/TinyASR">TelegramMessenger/TinyASR · Hugging Face</a></li>
<li><a href="https://traictory.com/news/2026-12-28-telegram-tiny-asr">Telegram&#x27;s TinyASR: 75 languages in 34 MB, ranked 91st of 91 ...</a></li>
<li><a href="https://news.qq.com/rain/a/20261228A0E40S00">Telegram开源端侧语音模型TinyASR：单语言包30至38MiB，自测手机离线...</a></li>
<li><a href="https://blog.csdn.net/gitblog_00850/article/details/173245535">30MB打赢1.2GB？Telegram开源的TinyASR，对Whisper.cpp发起“离线听写“...</a></li>
<li><a href="https://computingforgeeks.com/telegram-tinyasr-linux/">Telegram TinyASR on Linux: CPU Speed and WER vs faster-whisper</a></li>

</ul>
</details>

**标签**: `#speech-recognition`, `#on-device-ml`, `#open-source-models`, `#model-quantization`, `#telegram`

---

<a id="item-tech-news-9"></a>
### [agent-sprite-forge：用代理技能生成 2D 游戏美术与浏览器游戏](https://github.com/0x0funky/agent-sprite-forge) ⭐️ 7.0/10

GitHub 仓库 0x0funky/agent-sprite-forge 今日新增 2,086 颗星，总数达 13,032，登上 Python 趋势榜。该项目以“代理技能”（agent skills）形式组织工具，据作者描述可将文字请求转化为 2D 游戏美术（角色、动作、地图），并进一步生成可在浏览器中直接游玩的游戏。需要说明的是，这些能力目前均为作者自述，提供的元数据较薄，实际生成质量与代码水平尚无法从描述独立验证。

github · 0x0funky · 12月30日 00:59

**「背景」** “代理技能”是供 AI 编码代理调用的模块化能力，可让 Claude Code、Codex、Gemini、Grok 等代理执行专门任务；agent-sprite-forge 即按此形式组织，SkillsMP 收录了其中的 5 个技能。仓库热度增长明显：据 Ai Lately 统计，2026 年 11 月 7 日其星标约为 5,361，而当前已达 13,032。此外，仓库标签列出 antigravity、claude-code、codex、gemini、grok 等，表明其技能面向这些代理环境。

**「影响」** 对独立游戏开发者和 AI 代理用户而言，这是一个可免费获取的开源试用路径：用文字请求生成角色、动作、地图等 2D 美术乃至可玩的浏览器游戏。由于能力描述未经独立验证，采用前宜自行测试实际生成质量。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/0x0funky/agent-sprite-forge">GitHub - 0 x 0 funky / agent - sprite - forge : Agent skills that turn...</a></li>
<li><a href="https://skillsmp.com/creators/0x0funky/agent-sprite-forge">0 x 0 funky / agent - sprite - forge Agent Skills on Gi... | SkillsMP</a></li>
<li><a href="https://ailately.com/skills/agent-sprite-forge">agent - sprite - forge : an AI skill with 5,361 GitHub stars</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#generative art`, `#game development`, `#open source`, `#Python`

---

<a id="item-tech-news-10"></a>
### [Rust 开源微信客户端 agent-wechat 登 GitHub 热榜](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

Rust 编写的开源微信客户端替代项目 thisnick/agent-wechat 登上 GitHub 每日趋势榜，单日新增 1,877 星，总星数达 5,136。该项目为桌面、命令行、HTTP API 和 AI 代理（OpenClaw）提供官方微信之外的客户端替代方案，显示出社区对这类开发者工具的兴趣。

github · thisnick · 12月30日 00:59

**「背景」** 项目文档显示，其核心是 wx serve 进程：它直接与微信服务器通信，无需运行官方微信应用或桌面端；wx CLI、OpenClaw 插件以及任何自建应用都通过它的 HTTP API 访问微信。该项目基于官方微信 Linux 版实现，目标是把完整微信客户端能力带到桌面、CLI、API 和 AI 代理。此外，OpenClaw 的微信频道插件 @agent-wechat/wechat 已发布于 npm，最新版本 0.11.15，约三个月前更新。

**「影响」** 对需要在服务器上运行微信、或把微信接入 AI 代理与自动化脚本的开发者而言，这意味着可以不依赖官方桌面客户端，通过 HTTP API、wx CLI 或 OpenClaw 插件直接使用微信。需要注意的是，npm 插件版本仍为 0.11.15（0.x 阶段），项目成熟度有限，生产使用前宜自行验证稳定性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick/agent-wechat: Open source WeChat client ...</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">Run WeChat on a server and use it from the CLI , AI agents or your...</a></li>
<li><a href="https://www.npmjs.com/package/@agent-wechat/wechat">@agent-wechat/wechat - npm</a></li>

</ul>
</details>

**标签**: `#open source`, `#WeChat client`, `#Rust`, `#AI agents`, `#developer tools`

---

<a id="item-tech-news-11"></a>
### [Agent-Reach：开源 CLI 统一免费读取六大内容平台](https://github.com/Panniantong/Agent-Reach) ⭐️ 7.0/10

Panniantong/Agent-Reach 是一款登上 GitHub 每日趋势榜的开源 Python CLI，通过单一命令行接口让 AI 代理读取和搜索 Twitter、Reddit、YouTube、GitHub、Bilibili 与 XiaoHongShu，项目自称零 API 费用。该仓库当前拥有 130,265 颗星，当日新增约 1,676 颗星。它针对代理开发者面临的平台接入碎片化与成本问题，但现有资料未提供抓取实现、稳定性等技术细节。

github · Panniantong · 12月30日 00:59

**「背景」** Agent-Reach 以 Python 编写，第三方工具站 Kitploit 的介绍称，用户把一段提示复制给自己的代理后，几分钟内即可读取推文、搜索 Reddit、观看 Bilibili，已安装用户可用一条命令完成更新。GitGenius 的仓库快照记录为 12.1 万以上星标、1.1 万以上 fork，最后一次推送在 2026 年 12 月 12 日，与趋势榜快照的星数存在时间差。

**「影响」** 对代理开发者而言，一个 CLI 即可替代为各平台分别编写集成并支付 API 费用的方案；但由于项目依赖网页抓取（标签含 web scraping）而非官方 API，平台反爬策略或条款变化可能影响其长期可用性，集成前应评估这一风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/Panniantong/Agent-Reach">GitHub - Panniantong / Agent - Reach : Give your AI agent eyes to see...</a></li>
<li><a href="https://kitploit.com/en/tools/github/panniantong/agent-reach">Agent - Reach — Give your AI agent eyes to see the entire... | Kitploit</a></li>
<li><a href="https://www.gitgenius.co/repos/Panniantong/Agent-Reach">Panniantong / Agent - Reach : 121k+ stars, 11k+ forks | GitGenius</a></li>

</ul>
</details>

**标签**: `#AI agents`, `#developer tools`, `#web scraping`, `#open source`, `#CLI`

---

<a id="item-tech-news-12"></a>
### [impeccable：面向编码代理的设计词汇与审查工具](https://github.com/pbakaus/impeccable) ⭐️ 7.0/10

GitHub 趋势仓库 pbakaus/impeccable（133,022 星，当日新增 561 星）是一个用 Rust 编写的开源工具，面向使用编码代理的开发者：它向代理安装"技能"，提供设计词汇（如 polish、bolder）以引导生成更有设计感的界面代码，并通过 critique 与 audit 工作流在代码交付前审查、剔除低质量的 AI 生成内容。安装无需账号，从项目根目录运行 npx 安装命令即可，安装器会自动检测本机编码工具并询问按项目还是全局安装。需要注意，仓库描述偏营销化，Rust 实现与代理集成的技术细节未在描述中展开，实际效果尚待验证。

github · pbakaus · 12月30日 00:59

**「背景」** impeccable 针对的是编码代理生成界面代码时常见的低质量产出（所谓 "AI slop"）：它以技能（skills）形式注入代理，并在代理支持 hook 的位置运行检查，无需账号即可从项目根目录安装。其 critique 工作流会先确定一个稳定目标，运行两次独立评估，综合成设计批评并持久化快照，对话回复是主要交付物，快照仅作为该次运行的存档。

**「影响」** 对使用编码代理的开发者而言，impeccable 把"交付前审查"纳入代理工作流：代理构建或改进界面后，critique 技能会产出设计批评与快照，用户据此决定下一步改进；官方文档（impeccable.style）提供安装、命令参考与工作流指南。兼容性前提是编码工具必须允许 hook——安装后还需完成工具自身的 hook 审批或工作区信任步骤（如 Codex 用户），否则检查无法运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/pbakaus/impeccable">GitHub - pbakaus/impeccable: The design vocabulary for your ...</a></li>
<li><a href="https://github.com/pbakaus/impeccable/blob/main/.agent/skills/impeccable/reference/critique.md">impeccable/.agent/skills/impeccable/reference/critique.md at ...</a></li>
<li><a href="https://impeccable.style/">Impeccable : the bar for what you ship with AI agents</a></li>
<li><a href="https://impeccable.style/docs/">Docs | Impeccable</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#developer tools`, `#Rust`, `#open source`, `#code quality`

---

<a id="item-tech-news-13"></a>
### [OpenAI 被曝明年销售自研芯片，广告收入拟覆盖免费用户成本](https://tech.ifeng.com/c/8zEVbgVvwYz) ⭐️ 7.0/10

据英国《金融时报》12 月 28 日报道，知情人士称 OpenAI 计划明年通过开发定制模型、扩大广告业务及向第三方销售自研芯片来增收，重点开拓网络安全、量化交易和生命科学市场。公司预计 2027 年广告收入将覆盖全球免费用户的使用成本。目前 OpenAI 约一半收入来自超过 12 亿名个人用户，另一半来自企业订阅，而多数个人用户仍免费使用服务。该报道基于匿名信源，芯片销售业务尚属计划，需在与博通的合作进展顺利时才可能落地。

telegram · zaihuapd · 12月29日 06:48

**「背景」** OpenAI 约一半收入来自超过 12 亿名个人用户、另一半来自企业订阅，多数个人用户仍免费使用服务，免费用户成本因此成为其商业化压力所在。该公司已与博通合作开发自研 AI 芯片一年多，为可能的第三方芯片销售业务奠定了基础。

**「影响」** 若芯片销售与广告变现计划落地，将直接回应 OpenAI 投资者对其削减成本、变现庞大用户基础的关切——据报道，该公司正筹备明年规模超 1 万亿美元的 IPO，且今年已被 Anthropic 超越、落后于公开市场竞争对手。芯片已被 OpenAI 列为最高投资优先级，博通 12 月 9 日财报中的 AI 收入（对照 217 亿美元指引）与 2027 财年展望被视为检验该计划能否兑现的早期信号。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.ft.com/content/2041badc-7d50-419d-aa76-fa40c01d530a?syn-25a6b1a6=1">OpenAI ’s rocky road to IPO</a></li>
<li><a href="https://finance.yahoo.com/technology/ai/articles/openai-reportedly-makes-chips-top-153618895.html?fr=sycsrp_catchall">OpenAI Reportedly Makes Its Chips Its Top Investment Priority ...</a></li>
<li><a href="https://www.ft.com/content/bdaf9f30-f0a3-4bbc-aca7-86e609335e8a?syn-25a6b1a6=1">OpenAI extends chip spending spree with multibillion-dollar ...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#AI chips`, `#custom silicon`, `#AI industry`, `#Broadcom`

---

<a id="item-tech-news-14"></a>
### [谷歌 Gemini 测试端侧离线对话：可下载 Gemma 4 模型](https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/) ⭐️ 7.0/10

安卓版 Google 应用的 APK 拆解显示，谷歌正为 Gemini 测试端侧离线对话功能：测试界面将 Gemma 4 列为可下载模型，下载包约 2.6 GB，并包含后台下载、校验和验证与失败重试机制。用户可在同一对话中切换云端与端侧模型。谷歌尚未公布上线时间，现阶段无法实际测试离线回复效果，功能仍处于未确认的研发阶段。

telegram · zaihuapd · 12月29日 15:26

**「背景」** Gemini 的对话生成目前依赖云端推理；端侧推理指将模型直接运行在手机上，无需网络即可生成回复。此次拆解发现的测试界面表明，谷歌正尝试把可下载的端侧模型引入 Gemini，但该能力尚未正式上线。

**「影响」** 若功能落地，Android 用户下载约 2.6 GB 的 Gemma 4 模型后即可在无网环境下继续对话，并能在同一会话中切换云端与端侧模型而不丢失上下文。这与谷歌 12 月 2 日报道的离线查看最近聊天、离线排队语音提示等测试方向相衔接，显示其正系统性地扩展 Gemini 的离线能力。实际使用前需注意模型约 2.6 GB 的存储占用，且当前功能不可测试、上线时间未公布。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.androidauthority.com/google-gemini-offline-chat-apk-teardown-3750608/">Google could bring offline chats to Gemini on Android</a></li>
<li><a href="https://www.androidauthority.com/gemini-offline-chats-voice-prompts-apk-teardown-3741996/">Google is working on offline chat and voice prompts for ...</a></li>
<li><a href="https://nerdschalk.com/gemini-is-preparing-a-gemma-4-switch-for-offline-chats-apk-teardown/">Gemini Is Preparing a Gemma 4 Switch for Offline Chats [APK ...</a></li>

</ul>
</details>

**标签**: `#on-device AI`, `#Google Gemini`, `#Gemma`, `#APK teardown`, `#offline inference`

---

<a id="item-tech-news-15"></a>
### [NHTSA 将特斯拉门把手调查扩大至约 370 万辆](https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf) ⭐️ 7.0/10

美国国家公路交通安全管理局（NHTSA）12 月 28 日将特斯拉电子门把手调查从初步评估升级为工程分析，覆盖约 370 万辆车，涉及 Model S、X、3、Y 和 Cybertruck 五个车型。该机构已收到 34 起电子门把手失效投诉，其中 29 起报告乘员被困，另有 1 起受伤。失效机理是高压系统断电后车门把手与门锁仅依赖 12V 电池供电，电池没电时车主只能用跨接启动线外接供电才能进入车辆；车内虽有机械释放装置，找不到或不会用的人仍有被困风险。目前这是监管调查的升级，尚未确认召回。

telegram · zaihuapd · 12月30日 00:05

**「背景」** 2025 年 9 月，NHTSA 针对特斯拉 Model Y 电子门把手因 12V 电池电压过低而失效的投诉启动了初步评估；本次工程分析将同一问题的调查范围扩大至约 370 万辆、五个车型。

**「影响」** 调查范围由最初约 17.4 万辆（2021 款 Model Y）扩大到约 370 万辆，NHTSA 表示其他车型被纳入是因为采用相同设计——电子外把手且没有外部可触及的机械应急开启装置。升级为工程分析使召回前景上升；在召回落地前，五款车型的车主需留意 12V 电池亏电可能导致车门无法从外部打开或从内部解锁。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://electrek.co/2026/12/29/nhtsa-tesla-door-handle-probe-3-7-million-cars/">NHTSA expands Tesla door handle probe to 3 . 7 M cars... | Electrek</a></li>
<li><a href="https://static.nhtsa.gov/odi/inv/2026/INOA-EA26008-95646.pdf">OFFICE OF DEFECTS INVESTIGATION ODI RESUME - static.nhtsa.gov</a></li>
<li><a href="https://www.reuters.com/legal/litigation/us-expands-tesla-door-handle-probe-37-million-vehicles-2026-12-29/">US regulator expands Tesla door handle probe to 3.7 million ...</a></li>

</ul>
</details>

**标签**: `#Tesla`, `#NHTSA investigation`, `#vehicle safety`, `#electric vehicles`, `#automotive hardware`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [面向 vLLM-Omni 的 Cloud TPU 后端发布](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 5.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型，但其服务栈此前尚未支持 Cloud TPU。Google 与 Inferact 团队基于 2026 年 10 月推出的 vllm-torchtpu，发布了 vllm-omni-torchtpu 0.34.0 包，首次为 vLLM-Omni 的扩散推理提供 TPU 后端。

**「方案」** 该插件作为 vLLM-Omni 的树外平台插件，构建在 vllm-torchtpu-core 之上，使扩散引擎、调度器和 OpenAI 兼容 API 无需修改即可在 TPU v7x（Ironwood）上运行。首版支持 FLUX、Qwen-Image、Wan 和 LTX-2 四个模型家族的图像与视频生成。加速依赖 Pallas 内核：Pallas flash attention 作为默认扩散注意力后端（PyTorch SDPA 为回退），并为 Wan 提供融合的 QK-norm 与 RoPE 内核。模型默认以 eager 模式运行，需通过 VLLM\_OMNI\_COMPILE 显式启用 torch.compile 编译（LTX-2 编译在路线图中）。并行方面支持四个维度——张量并行（TP）、CFG 并行、Ulysses 序列并行和 ring attention——可在单台 v7x 主机上扩展至 8 个设备，但暂不支持多主机。测试通过 PR CI 和夜间任务验证，输出与 diffusers 参考结果比对。需注意 TPU 在每次新分辨率、帧数或步数时会重新编译，测延迟前应发送预热请求。

**「启示」** 这是一个扎实的基础性发布：它证明了 vLLM-Omni 的扩散服务栈可在 TPU 上无改动运行，并给出了明确的并行与内核方案，但尚无性能数据，其价值主要限于部署该技术栈的读者。

**标签**: `#TPU`, `#vLLM`, `#diffusion inference`, `#parallelism`, `#serving infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [六部门印发城市基础设施建设“十五五”规划](https://www.bjnews.com.cn/detail/1798547765129904.html) ⭐️ 9.0/10

住房城乡建设部等六部门联合印发《全国城市基础设施建设“十五五”规划》，提出到 2030 年基本建成现代化城市基础设施体系，并明确“十五五”期间建设改造地下管网 77 万公里的目标。

telegram · zaihuapd · 12月29日 15:00

**「背景」** 该规划属于“十五五”（2026—2030 年）规划体系：全国 31 个省份的“十五五”规划纲要已全部发布，此前相关部门还印发了《城市更新“十五五”规划》。

**「影响」** 针对总规模约 390 万公里、存在老化问题的城市地下管网，77 万公里的建设改造将带动建筑、建材和市政公用事业等行业的投资需求，并改善城市居民供水、供热、燃气和排水防涝等设施条件。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://paper.people.com.cn/rmrb/pc/attachement/202605/29/9e523e10-b07b-4b54-a251-315cc3b79338.pdf">paper.people.com.cn/rmrb/pc/attachement/202605/29/ 9 e523e10-b07...</a></li>
<li><a href="https://www.stats.gov.cn/zs/tjwh/tjkw/tjqk/zgxxb/202606/P020260601322805162113.pdf">01B20260601C</a></li>
<li><a href="https://news.cctv.com/2026/12/29/ARTIk5L4BOanT3G2HZuDt4fK261229.shtml">6部门联合印发《全国城市基础设施建设“十五五”规划》_新闻频道_央视网...</a></li>
<li><a href="https://www.gov.cn/zhengce/202606/content_7072066.htm">“十五五”时期将建设改造约七十七万公里 城市地下管网如何“强筋健骨”_...</a></li>
<li><a href="https://www.gov.cn/lianbo/202606/content_7071450.htm">“十五五”我国将建设改造城市地下管网约77万公里__中国政府网</a></li>

</ul>
</details>

**标签**: `#城市基础设施`, `#十五五规划`, `#基础设施投资`, `#地下管网改造`, `#宏观政策`

---

<a id="item-finance-news-2"></a>
### [蚂蚁集团孵化公司 RobbyAnt 完成 60 亿元 A 轮融资](https://www.reuters.com/world/asia-pacific/ant-group-founded-ai-firm-robbyant-raises-840-million-funding-round-2026-12-29/) ⭐️ 7.0/10

蚂蚁集团孵化的具身智能公司 RobbyAnt 12 月 29 日宣布完成 60 亿元人民币（约 8.4 亿美元）A 轮融资，20 多家战略与财务投资方参与，公司未公布估值；融资将主要用于具身原生基础模型开发与商业化部署。

telegram · zaihuapd · 12月29日 05:18

**「背景」** RobbyAnt（中文名蚂蚁灵波）是蚂蚁集团布局具身智能的核心执行主体，蚂蚁集团今年 2 月已注册“ROBBYANT”商标；公司成立于 2024 年 12 月，专注为机器人打造通用智能。

**「影响」** 据腾讯新闻报道，传闻该轮估值超过 200 亿元人民币，公司未予证实；若属实，将为中国具身智能赛道提供一个规模罕见的融资定价参照。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wangjunjian.com/posts/2026-08-05-robbyant-embodied-intelligence-research/">蚂 蚁 灵波（ Robbyant ） 具 身 智 能 深度研究报告 - 军舰的日志</a></li>
<li><a href="https://news.qq.com/rain/a/20260227A07ESY00">蚂 蚁 集 团 注册“ ROBBYANT ”商标 为 具 身 智 能 机器人 公 司 _腾讯新闻</a></li>
<li><a href="https://news.qq.com/rain/a/20261229A0EOED00">蚂蚁灵波完成60亿元A轮融资，传估值超200亿元_腾讯新闻</a></li>

</ul>
</details>

**标签**: `#AI融资`, `#具身智能`, `#蚂蚁集团`, `#创业公司`, `#科技投资`

---

<a id="item-finance-news-3"></a>
### [2027 年国家补贴政策公布，住宅电梯更新、清洁机器人获支持](https://www.news.cn/politics/20261229/4ee5be6c8b7943bca6c143c87052a460/c.html) ⭐️ 7.0/10

国家发展改革委、财政部近日经国务院同意印发通知，部署 2027 年设备更新和消费品以旧换新政策。政策总体延续 2026 年支持内容，覆盖住宅电梯更新与老旧小区加装电梯、新能源乘用车和皮卡车换购、家庭清洁机器人购置、北方“煤改气”用户更换燃气壁挂炉等。

telegram · zaihuapd · 12月29日 11:22

**「背景」** 该通知文号为发改环资〔2026〕1897 号；此前截至 12 月 25 日，两部门尚未公布 2027 年补贴细则与资金规模，部分地方政策已开始试点。

**「影响」** 由于 2026 年“两新”政策已明确支持范围、补贴标准和工作要求，2027 年延续意味着居民家庭（厨房燃气安全改造、卫生间改造、清洁机器人购置）、北方“煤改气”用户和新能源车购车者的补贴支持保持连续，电梯更新与加装支持也继续惠及老旧小区居民。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.eastmoney.com/a/202612293966910779.html">两 部 委 发 布 2027 ...</a></li>
<li><a href="https://www.guancha.cn/CaiJing/2026_12_25_913818.shtml">国 补 带动 消 费 超2万亿，明 年 将“优化”</a></li>
<li><a href="https://www.news.cn/20251230/49b6f000c2234ff8b56635595fc23517/c.html">优化支持范围！2026年“两新”政策部署来了-新华网</a></li>

</ul>
</details>

**标签**: `#fiscal policy`, `#consumer subsidies`, `#equipment renewal`, `#new energy vehicles`, `#trade-in program`

---
{% endraw %}
