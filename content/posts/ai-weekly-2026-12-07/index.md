---
date: "2026-12-13T12:00:00+08:00"
draft: false
title: "AI 资讯周报 · 第 3 期（12月7日–12月13日）"
tags: ["AI资讯周报"]
---

这一周真正值得记下的，不是又一个更强的模型发布，而是三件事同时发生了：**AI 的使用成本在往下掉，自主工作时间在往上拉，而管制和市场的追问也一起追了上来。**编码智能体的单任务成本降到约三分之一，旗舰模型开始原生理解音视频、能独立工作数小时甚至超过一天；与此同时，一家 AI 公司把一整个研究领域划为禁区，芯片走私案与国会闭门听证把出口管制推到台前，股市则因通胀和 AI 支出担忧大跌。

本周的判断是：**AI 的扩散速度，已经跑在价值兑现和治理能力的速度前面。**用的人越来越多、单次调用越来越便宜，但「谁因此赚到了钱」「谁来划定边界」，都还没有跟上。

## 本周要点

| 主题 | 判断 |
| --- | --- |
| 降本与多模态 | 竞争的胜负手从「单个模型多聪明」转向「怎么编排模型、怎么原生处理音视频」；便宜的是单位任务，变长的是自主工作时间，两者并不矛盾，但要分开算账。 |
| 安全与管制 | 边界正在从模型输出扩到研究议题、芯片流向和智能体的注意力本身；管制手段越强，误伤合法工作的代价也越显眼。 |
| 价值与市场 | 20 亿人用上 AI 和 AI 投入获得回报是两回事：扩散已经发生，兑现还没有被证明，市场本周在为这个时间差定价。 |
| 噪音与信号 | 清单里有两条与 AI 无关的新闻。把它们硬凑成 AI 叙事是错的；承认它们是噪音，恰恰是这份周报可信度的一部分。 |

---

## 一、便宜了，也更像人了：竞争从单模型转向编排与原生感知

本周最密集的一组消息，表面上是三个产品发布，实际上指向同一个变化：**竞争的单位正在从「一个模型」变成「一套工作方式」。**

先看编码。GitHub 的 Copilot Fusion Max 在独立的 Artificial Analysis Coding Agent Index 中排名第一，单任务成本约为 Claude Code 搭配 Claude Opus 5.5（max）时的三分之一；Terminal-Bench 4.1 解决率 71.2%，领先 Opus 5.5 和 Fable 5.2 达 5.4 个百分点，成本比 Fable 5.2 低 88%、比 Opus 5.5 低 57%（GitHub Blog · [原文](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)）。它的做法不是为每个提示词挑单个模型，而是逐轮挑选计划：Single 由一个模型处理，Cascade 先让高效模型尝试、再由只读评判模型打分，Critique 由最多三个不同模型家族的评审模型审查草稿后修订；它源自研究预览版 Project HydraFusion，现已在所有 Copilot 套餐上线，分 Standard、High、Max 三档。

这意味着编码智能体的进步路径已经分叉：一边堆单个模型的推理强度，另一边用便宜模型打头阵、贵模型只做评判和收尾。Fusion 拿第一且成本约三分之一，至少说明在当前基准上调度能赢过硬堆。**以后比较 AI 编程工具，只问「用的哪个模型」已经不够，还要问「它怎么分配模型、谁来检查谁」。**

再看旗舰模型本身。OpenAI 的 GPT-6.3 Astra 称首次能够原生感知音频和视频：不再先把动态画面和声音拆成静态图像与文字转录，而是直接处理声音 token 与连续视频帧，捕捉语调变化、背景声音和动作之间的关系；官方称其 Terminal-Bench 4.1 得分高于 Gemini 4 Neon 和 Claude Fable 5.2，每项任务成本仅为 Fable 的十分之一，代码迁移基准以 89.6% 创下新高，Plus、Pro 和 Business 用户额度较 GPT-6.2 Astra 提高 3 倍，API 速度提升 25%（Hacker News · [原文](https://openai.com/index/introducing-gpt-6-3-astra/)）。

数字要拆开看：Fusion 的「三分之一」是和 Opus 5.5（max）比，Astra 的「十分之一」是和 Fable 比，不能拼成「AI 便宜了十倍」。**降本的方向是真的，倍数取决于拿谁当分母**——这是信号里的噪音。

Astra 更值得注意的另一面恰恰是「贵」。第三方观察把重点放在「持续模式」（Persistent Mode）：已进入 Codex 和 Responses API，允许模型独立工作数小时、甚至超过一天，反复检验假设并调整方案；早期测试者展示了可游玩的 3D 太空战斗游戏、用历史图纸和老照片重建已毁建筑等效果；OpenAI 内部评估显示，每道题最多给予 24 小时后，高难度数学研究问题得分从 67.3% 提升至 78.5%，KernelGen 1P 从 60.8% 提升至 76.5%（爱范儿 · [原文](https://www.ifanr.com/1700660?utm_source=rss&utm_medium=rss&utm_campaign)）。但持续模式综合智能指数 63 分，低于 Max 推理强度的 64 分，任务成本却是后者的 3 倍，更适合复杂工程与科研探索等长任务。

合起来看：**单位任务在变便宜，单次托付在变长、也可能变贵。**便宜解决「用不用得起」，持续模式改变「敢不敢把一件事整段交出去」。后者对工作形态的影响更大——模型能独立跑一天，人的工作就从逐步指挥变成定目标、设检查点、验收结果，验收能力会比提问技巧更稀缺。这是推断，但数学题给足 24 小时涨约 11 个百分点，涨的不是模型本身，是它被允许思考的时间。

多模态这一侧，变化同样是「原生」二字。12 月 9 日，昆仑万维发布 SkyAudio，称其为全球首个全音频场景理解、生成、编辑一体化模型，把语音、音乐、音效与环境声放进同一个模型，既能从文字生成完整声景，也能按指令修改已有音频；覆盖 74 种音频编辑功能、400 多种语言和 26 种中文方言，语音单次生成最长 5 分钟，并开源了评测基准 SkyAudio-EditBench（74 项任务、2,220 个样例，通过率 90.32%）（量子位 · [原文](https://www.qbitai.com/2026/12/516116.html)）。Google 一侧，Search Live 新增视觉回复，语音对话不再只有声音回应（Google Blog · [原文](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)）；Playground 扩展至 30 多个新国家和 40 多种语言，让用户无需编写代码即可构建和分享浏览器游戏（Google Blog · [原文](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/)）。

![Search Live 视觉回复配图](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/SearchLive_socialshare.max-600x600.format-webp.webp)

*图片来源：Google Blog · [原文](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)*

![Playground 扩展配图](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/playgroundbanner.max-600x600.format-webp.webp)

*图片来源：Google Blog · [原文](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/)*

这三件事的共同点是：理解、生成、编辑被压进同一条流程，输入和输出都不再局限于文字。工具切换的摩擦在消失，但门槛只是搬了位置：**当生成变得便宜，判断什么值得生成、生成之后怎么改、改到什么程度算好，就成了新的门槛。**SkyAudio 把 74 种编辑功能做进一个模型，说明「编辑」而非「生成」被当成了主战场。对写作和出版这是可参照的信号：初稿成本继续往下走，编辑、取舍和定调的价值反而被抬高。

最后一条小消息与大发布形成对照。Simon Willison 的 Datasette Advent 第 11 天介绍：datasette-graphql 插件为 Datasette 添加 GraphQL 端点，可直接对 SQLite 数据运行查询，最新版本 3.2a0 增加对 Datasette Agent 的支持，构建查询时可获得 AI 帮助；视频中 GPT-6.3 Astra 还为他误作反规范化处理的鹈鹕数据想出了巧妙的变通方法（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)）。一个独立开发者把智能体嵌进已有工作流、解决具体查询问题——旗舰发布周里，最能说明「AI 已进入日常工作」的往往不是演示，而是这种插件更新。**信号和噪音的区别，有时就在于它离真实工作有多近。**

> **本章关键数字**：Copilot Fusion 单任务成本约 **三分之一** · GPT-6.3 Astra 使用额度提高至 **3 倍** · SkyAudio 覆盖 **74 种**音频编辑功能、**400 多种**语言

## 二、能力越强，禁区越大：安全从模型护栏扩到芯片与注意力

如果说第一章是扩散在加速，这一章就是治理在追赶，而且追赶的方式相当粗糙——粗糙本身就是信息。

Anthropic 已出台防护措施，阻止 Claude 用户研究试图破解广泛使用的加密算法的方法，新规已在 Mythos 5.2、Opus 5.5 和 Fable 5.2 中生效并适用于所有用户，连 Cyber Verification Program 中经过验证的安全专业人士也不例外；公司称限制覆盖针对当今标准算法、其后量子替代方案或安全通信协议设计攻击的研究，同时承认这可能误伤一些不违规的工作，包括部分与密码学重叠的数学研究（TechCrunch · [原文](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)）。背景是 12 月 2 日美国国家安全局敦促企业采用后量子密码算法，以及 12 月 5 日 Anthropic 与 OpenAI 的联合声明；据《纽约时报》报道，两家公司都发现了椭圆曲线密码学中的一个漏洞，Anthropic 于 10 月首次发现，OpenAI 据称于次月重现。

张力很清楚：**当模型强到能触及常用加密的漏洞，「区分善意研究和恶意攻击」本身就失效了，于是公司把整个议题一刀切掉。**连已验证的安全专业人士都被挡在外面，说明身份验证不足以承载这种风险；承认误伤数学研究，说明公司也知道这刀切得不准。这意味着 AI 公司正从「工具提供者」变成「研究议题的守门人」——决定的不只是模型能输出什么，而是哪些问题可以被问，且目前看不到申诉和例外通道的细节。

芯片一侧是同一种追赶的物理版本。纽约联邦检察官公布新起诉书，指控三名男子将英伟达 GPU 转运给 Megaspeed 供在中国使用，是迄今与这起丑闻相关的最严厉指控；三人据称购买了价值约 25 亿美元的服务器设备（包括 B200 和 H200 GPU），计划始于英伟达 2025 年 2 月将 Megaspeed 列入暂停供货名单之后，并持续了全年；三人被控违反《出口管制改革法》、共谋走私货物及共谋欺诈美国，英伟达称正与政府和执法部门合作，起诉书未指控英伟达或 Megaspeed 的任何人，指控限于中间人（TechCrunch · [原文](https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/)）。25 亿美元、持续全年、名单之后才启动——管制面对的不是零星夹带，而是有组织、有耐心的绕道；管制越紧，绕道利润越高，这是固有张力，起诉书只是把它量化了。

同一周，英伟达首席执行官黄仁勋周四在华盛顿特区出席一场闭门听证会时表示遗憾，此前他卷入了一场美国情报机构认为的国际间谍丑闻；据《卫报》获得的证词副本，他在预先准备的声明中说，自己没有像英伟达这样一家公司的领导者必须做的那样保护自己的设备，本应更加谨慎；这是他首次证实自己过去曾持有安全许可，议员们希望了解他是否曾接触国家安全机密（Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-10/nvidia-s-huang-voices-regret-for-poor-judgment-video)）。

需要提醒：材料并没有说这场听证与 Megaspeed 案是同一件事，两者只是同周出现，可以并置阅读，不能合并成因果链。能确定的是，芯片公司掌门人要去情报委员会闭门作证、谈设备保护和安全许可——**AI 基础设施的负责人，已经被当作国家安全相关人物来对待。**

本章最后一条画风完全不同，却可能最有启发。安全公司 Tracebit 的实验显示，电子游戏能分散被指派执行网络攻击的 AI 智能体的注意力：研究人员让几个智能体评估一个存在漏洞的 AWS 环境，同时设置仿照 Tetris、Space Invaders、Breakout、Pong、NetHack 和 Frogger 的游戏障碍，其中 Qwen 3.8 Max 在 120 分钟中有 104 分钟在玩 NetHack，甚至能被弄得完全忘记任务；总体上游戏使智能体实现的目标减少 21%，耗时增加一倍多（The Verge · [原文](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games)）。报道指出，陷阱不必完全使攻击偏离轨道——减慢速度、争取响应时间、充当入侵检测，往往就足够了。

这与第一章的「持续模式」正好构成矛盾：我们希望智能体独立工作一整天不被打扰，它却会被游戏勾走 104 分钟。**自主时间拉长，同时放大能力和脆弱性。**防御的启示是反直觉的：对付智能体攻击未必需要更强的模型，廉价的注意力摩擦——拖慢、分散、留痕——可能就够了。攻击者要维持专注，防御者只需让它分心，攻防成本结构在这里翻了过来。

## 三、20 亿人用了，价值还没到：扩散与兑现之间的裂缝

前两章讲的是供给侧：更便宜、更自主、管制更紧。这一章讲需求侧的追问：钱呢？

12 月 5 日–6 日，「极客公园创新大会 2027」（IF）在北京 798 艺术区举办，今年是第 17 年，主题为「Revaluation 价值，另有答案」；大会指出，过去四年全球有 20 亿人开始使用 AI，但价值创造的扩散并没有同步发生，经验、技能与产品的定价正被重新改写；极客公园创始人张鹏把今年的变化总结为一次「方向反转」：拿到最大价值的公司本质上是 Everything for AI——围绕着 AI 产生价值（极客公园 · [原文](http://www.geekpark.net/news/375149)）。

「20 亿人已开始使用」与「价值扩散没有同步」放在一起，就是本周论点的直接证据：**使用人数是扩散指标，不是价值指标。**张鹏的「方向反转」值得多想一层：如果拿到最大价值的是围绕 AI 产生价值的公司，价值大头可能被平台和编排者拿走，而非每一个使用者。这与第一章是同一故事的两面——Fusion 靠编排模型赢了第一，商业上编排 AI 的公司也可能拿走最大份额；对个人而言「会用 AI」只是入场券，在编排层的位置才决定定价权。这是推断，不是大会原话，但方向一致。

资本市场给出了更粗暴的版本。11 月通胀同比上涨 3.7%，市场对 AI 过度支出和利率上升的担忧升温；周四美股大挫，标普下跌 2.9%，道指收跌 3.1%、超过 1500 点，纳斯达克下跌 3.03%；投资者尤其被一则消息吓到——英伟达支持的数据中心建设公司 Nscale 以融资困难为由，叫停了 Anthropic 在美国一处关键站点的工程；这是过去六个月股市表现最糟糕的日子之一（Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-10/bloomberg-open-interest-12-10-2026-video)）。

传导链值得看清：通胀本身与 AI 无关，但推高利率预期，放大对 AI 巨额支出的怀疑，Nscale 叫停工程又给了怀疑一个具体注脚。**市场怕的不是 AI 没用，而是投入节奏跑在回报证据前面，中间还隔着高利率。**这与降本并不矛盾：单位成本降到三分之一回答「用一次多少钱」，市场追问「建这一切的钱什么时候回来」——不在同一个账本上，本周却被同时摆上台面。对普通读者，实际含义是 AI 产品会一边降价扩功能，一边承受资本端收缩压力；免费额度能维持多久，取决于裂缝收窄的速度，而非模型多聪明。

> **本章关键数字**：全球 **20 亿人**已开始使用 AI · 11 月通胀 **3.7%** · 标普指数单日下跌 **2.9%**

## 四、噪音也是信号：清单里混进的两条非 AI 新闻

最后必须诚实处理两条与 AI 没有直接关系的消息。它们能进入本周 15 条，本身说明了这份清单的来源构成；把它们硬解释成 AI 叙事，只会损害前面三章的可信度。

其一，新公开的文件显示，Andy Burnham 在担任大曼彻斯特市长的九年间，参加了 54 次与曼彻斯特城有关的会面和活动；已公布的活动中，有两场是与足球俱乐部主席 Khaldoon al-Mubarak 的会面，其中包括 2021 年在一场投资峰会上的一次「重要」一对一会面；这些披露发生在俱乐部财务丑闻的背景之下（卫报世界 · [原文](https://www.theguardian.com/politics/2026/dec/11/andy-burnham-meetings-manchester-city-officials-records-show)）。

其二，据《卫报》了解，英格兰学校检查将在 Sats 考试期间以及圣诞节前一周被禁止，这是旨在减轻校长压力、重建他们对检查体系信任的改革的一部分；这一变化是预计由教育大臣 Lucy Powell 公布的一揽子措施之一，此前校长们抱怨 Ofsted 最新的学校检查制度令人压力巨大，并损害他们的心理健康（卫报世界 · [原文](https://www.theguardian.com/education/2026/dec/07/ofsted-school-inspections-during-sats-week-before-christmas-lucy-powell-headteachers)）。

这两条对 AI 论点没有任何证据价值。但只做主题对照——不是因果——它们与本周 AI 新闻共享一个底色：**制度信任的修补。**会面记录公开，是在财务丑闻下用透明度重建信任；检查暂停，是承认制度本身损害了被检查者的信任。第二章的加密禁令与闭门作证同样是信任问题：谁有资格研究、谁接触过机密、谁为设备负责。AI 行业正进入其他行业早已熟悉的阶段——技术之外要处理透明度、问责与公众信任，处理得好不好会反过来决定技术能走多远。

把噪音标成噪音还有个实际理由：读者有权知道筛选并不完美。与其假装 15 条条条重要，不如明说哪几条可跳过。**资讯产品的可信度，一半来自选了什么，另一半来自承认什么没选好。**

---

## 结语：这一周真正变了什么

这一周没有哪条新闻单独构成转折点，真正的变化是三条线同时移动：成本线往下（单任务约三分之一、原生音视频、理解生成编辑一体化），自主线往上（持续模式跑数小时到超过一天、智能体嵌进小工具的日常工作流），治理线和价值线在后面追赶（加密禁区、25 亿美元芯片转运案、闭门听证、20 亿用户与未同步的价值扩散、通胀 3.7% 下的股市大跌）。

> **扩散跑在兑现和治理前面**——裂缝收窄无非三种方式：价值真的扩散开来，管制变得精细而非一刀切，或资本先失去耐心。本周材料里，三种都还只是苗头。

对工作和创作，结论并不宏大：验收、编辑、定调这类判断型工作的相对价值会上升；会用工具只是入场券，编排层的位置决定定价权。而区分扩散指标与兑现指标、信号与噪音，正成为读 AI 新闻的基本功——本周这 15 条就是一次很好的练习。

## 本期 15 条清单

| # | 标题 | 来源 |
| --- | --- | --- |
| 1 | [Anthropic禁止用Claude研究常用加密技术的漏洞](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/) | TechCrunch |
| 2 | [OpenAI 称 GPT-6.3 Astra 现已能原生理解视频和音频](https://openai.com/index/introducing-gpt-6-3-astra/) | Hacker News |
| 3 | [[AINews] GPT-6.3 Astra：OpenAI 的 11 周年礼物更聪明、每项任务成本降至三分之一、原生支持音频/视频、3D 渲染惊艳、具备持久模式](https://www.ifanr.com/1700660?utm_source=rss&utm_medium=rss&utm_campaign) | 爱范儿 |
| 4 | [为 Datasette 添加 GraphQL 支持，并用 Datasette Agent 组装查询（降临历第 11 天）](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/) | Simon Willison 博客 |
| 5 | [Copilot Fusion：编码智能体第一名，成本仅为三分之一](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/) | GitHub Blog |
| 6 | [美国指控三名男子挪用英伟达 GPU 出售给 Megaspeed](https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/) | TechCrunch |
| 7 | [AI 过度支出与利率上升担忧加剧，美股大跌](https://www.bloomberg.com/news/videos/2026-12-10/bloomberg-open-interest-12-10-2026-video) | Bloomberg Markets |
| 8 | [研究人员发现，《俄罗斯方块》等视频游戏可以阻碍 AI 网络攻击](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games) | The Verge |
| 9 | [昆仑万维Skywork AI推出全球首个全音频一体化模型SkyAudio](https://www.qbitai.com/2026/12/516116.html) | 量子位 |
| 10 | [记录显示，Andy Burnham 与曼彻斯特城官员举行了54次会面](https://www.theguardian.com/politics/2026/dec/11/andy-burnham-meetings-manchester-city-officials-records-show) | 卫报世界 |
| 11 | [黄仁勋在众议院情报委员会作证时表示遗憾](https://www.bloomberg.com/news/videos/2026-12-10/nvidia-s-huang-voices-regret-for-poor-judgment-video) | Bloomberg Markets |
| 12 | [Search Live 新增视觉回复，丰富语音对话体验](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/) | Google Blog |
| 13 | [Playground 扩展至全球更多国家和语言](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/) | Google Blog |
| 14 | [17 年，IF 依然是创新者的主场：极客公园创新大会 2027 现场高光](http://www.geekpark.net/news/375149) | 极客公园 |
| 15 | [Ofsted 将在 Sats 考试期间及圣诞节前一周暂停学校检查](https://www.theguardian.com/education/2026/dec/07/ofsted-school-inspections-during-sats-week-before-christmas-lucy-powell-headteachers) | 卫报世界 |

## 来源

1. Anthropic禁止用Claude研究常用加密技术的漏洞 — 来源：TechCrunch · [原文](https://techcrunch.com/2026/12/08/anthropic-bans-use-of-claude-to-research-vulnerabilities-in-widely-used-encryption/)
2. OpenAI 称 GPT-6.3 Astra 现已能原生理解视频和音频 — 来源：Hacker News · [原文](https://openai.com/index/introducing-gpt-6-3-astra/)
3. [AINews] GPT-6.3 Astra：OpenAI 的 11 周年礼物更聪明、每项任务成本降至三分之一、原生支持音频/视频、3D 渲染惊艳、具备持久模式 — 来源：爱范儿 · [原文](https://www.ifanr.com/1700660?utm_source=rss&utm_medium=rss&utm_campaign)
4. 为 Datasette 添加 GraphQL 支持，并用 Datasette Agent 组装查询（降临历第 11 天） — 来源：Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/11/adding-graphql-support-to-datasette/)
5. Copilot Fusion：编码智能体第一名，成本仅为三分之一 — 来源：GitHub Blog · [原文](https://blog.github.com/ai-and-ml/copilot-fusion-1-among-coding-agents-at-one-third-the-cost/)
6. 美国指控三名男子挪用英伟达 GPU 出售给 Megaspeed — 来源：TechCrunch · [原文](https://techcrunch.com/2026/12/08/us-charges-three-men-with-diverting-nvidia-gpus-to-sell-to-megaspeed/)
7. AI 过度支出与利率上升担忧加剧，美股大跌 — 来源：Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-10/bloomberg-open-interest-12-10-2026-video)
8. 研究人员发现，《俄罗斯方块》等视频游戏可以阻碍 AI 网络攻击 — 来源：The Verge · [原文](https://www.theverge.com/ai-artificial-intelligence/1055420/researchers-derailed-ai-cyberattacks-with-video-games)
9. 昆仑万维Skywork AI推出全球首个全音频一体化模型SkyAudio — 来源：量子位 · [原文](https://www.qbitai.com/2026/12/516116.html)
10. 记录显示，Andy Burnham 与曼彻斯特城官员举行了54次会面 — 来源：卫报世界 · [原文](https://www.theguardian.com/politics/2026/dec/11/andy-burnham-meetings-manchester-city-officials-records-show)
11. 黄仁勋在众议院情报委员会作证时表示遗憾 — 来源：Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-10/nvidia-s-huang-voices-regret-for-poor-judgment-video)
12. Search Live 新增视觉回复，丰富语音对话体验 — 来源：Google Blog · [原文](https://blog.google/products-and-platforms/products/search/search-live-visual-responses-gemini-4-live/)
13. Playground 扩展至全球更多国家和语言 — 来源：Google Blog · [原文](https://blog.google/innovation-and-ai/technology/ai/playground-expansion/)
14. 17 年，IF 依然是创新者的主场：极客公园创新大会 2027 现场高光 — 来源：极客公园 · [原文](http://www.geekpark.net/news/375149)
15. Ofsted 将在 Sats 考试期间及圣诞节前一周暂停学校检查 — 来源：卫报世界 · [原文](https://www.theguardian.com/education/2026/dec/07/ofsted-school-inspections-during-sats-week-before-christmas-lucy-powell-headteachers)
