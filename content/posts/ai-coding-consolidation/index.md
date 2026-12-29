---
date: "2026-12-23T12:00:00+08:00"
updated: "2026-12-29T12:00:00+08:00"
draft: false
title: "AI 编程赛道向头部集中"
tags: ["AI故事线", "AI"]
---

2026 年 12 月 14 日至 27 日，AI 编程赛道一边扩张、一边淘汰：设计师用 Codex 把产品推上生产环境，Lovable 扩展到原生移动应用，Devin 登陆 iPhone 和 iPad；同一段时间，曾经快速走红的应用生成平台 Anything 宣布关闭应用构建与托管业务，用户被引导迁往 Replit 或自行导出代码。随后三天又添了三条看似不相干的证据：有人宣称用 Claude 三小时做出一款 3D 射击游戏并获 4.5/5 评分，Perplexity 向付费用户赠送约 1000 美元编程智能体额度，一名程序员则在完全断网的公司内网里，用 Claude Code 客户端接上内网部署的 DeepSeek 干活。

把这 17 个节点放在一起看，我的判断是：**真正发生的不是「AI 编程又变强了一点」，而是控制点在转移。**生成代码越来越不稀缺，稀缺的是生成之后的那一串位置——谁掌握用户入口，谁决定调用哪个模型、按什么成本调用，谁定义技能如何复用、效果如何评估，谁为智能体提供知识，谁来证明生成的代码可信。向头部集中的是这些控制点。只夹在模型与用户之间、主要卖「生成」的中间层，生存空间因此收窄；能活下去的，要么扩张品类，要么嵌入具体流程，要么转型去服务智能体本身。

12 月 29 日这次更新需要给原判断补一条修正：**集中并不等于锁死。**内网案例说明，头部产品的客户端「壳」可以和它自家的模型拆开，壳的交互与工具循环成为事实标准，模型却能换成本地部署的另一家。控制点因此又多了一层——谁定义智能体的操作界面与工具协议，谁就可能在模型被替换时仍然留在桌上；而愿意自己搭网关的人，也能在这套标准里撬开一条缝。

对工作而言，人被推向另一端：委派、划分风险、保留判断、为结果负责。但委派越顺手，审查越容易变成形式；智能体越深入工作流，它读取的配置和知识就越成为风险面。

## 时间线总览

| 日期 | 节点 | 一句话进展 |
|---|---|---|
| 2026-12-14 | 在 CodeRabbit，一名设计师借助 Codex 将创意变为软件 | 设计师用 Codex 把设计推进到生产环境，AI 编程使用者扩到非工程师。 |
| 2026-12-14 | AI编程赛道，正在向头部集中 | Anything 关停应用构建与托管，用户被引导迁往 Replit 或导出代码。 |
| 2026-12-14 | 程序员问答平台 Stack Overflow CEO 否认自家平台正在消亡，称已为 AI 打造专属编程社区 | Stack Overflow 转向服务开发者、企业和 AI 系统，上线面向智能体的社区。 |
| 2026-12-15 | Meesho 如何让 AI 处理低风险的拉取请求 | AI 先处理低风险拉取请求，高风险变更标记后交人工审查。 |
| 2026-12-16 | GitHub Copilot Fusion 如何为编码智能体任务节省能源 | Copilot Fusion 能耗估计比第二名低 41%，竞争转向成本。 |
| 2026-12-16 | 一种新型网络攻击正瞄准编码智能体 | 病毒篡改智能体每次会话都会读取的配置文件，攻击面随深入工作流扩大。 |
| 2026-12-17 | 如何用评估让 GitHub Copilot 更高效 | 用评估检验 Copilot 技能，并比较同一技能在不同模型下的表现。 |
| 2026-12-18 | Lovable 现可让你以“氛围编程”方式开发 iOS 和 Android 原生应用 | Lovable 从 Web 应用扩展到原生移动应用，可提交至应用商店。 |
| 2026-12-18 | How GitHub Copilot Fusion picks a model, and other questions from GitHub Copilot Day | Copilot Fusion 按投入程度自动选模型，成本与能耗优势被重申。 |
| 2026-12-18 | Qodo reviews code 1.5x as fast with 50% fewer tokens | Qodo 审查速度提升至 1.5 倍、token 用量减少 50%。 |
| 2026-12-18 | llm-openai-via-codex 0.1a1 | 插件借已有 Codex/ChatGPT 会话访问模型，头部平台订阅成第三方入口。 |
| 2026-12-19 | 程序员连代码都不用看了？Anthropic开源新语言Rattle | Anthropic 开源面向形式化验证的新语言 Rattle，战场推到语言层。 |
| 2026-12-22 | GitHub 员工每天都在用的这些 Copilot 技能 | Copilot 技能以 `SKILL.md` 形式共享复用，准备工作交给 Copilot、判断留给人。 |
| 2026-12-23 | Cognition 将其 AI 编程智能体 Devin 带到 iPhone 和 iPad | Devin 登陆移动端，委派、审查与合并代码可随时进行。 |
| 2026-12-25 | 用Claude三小时手搓“吃鸡”游戏，实测丝滑超预期，外媒给出4.5/5高分 | Higgsfield 宣称用 Claude Opus 5.6 三小时做出 3v3 射击游戏，评测给 4.5/5，但开发过程未公开、遭质疑。 |
| 2026-12-25 | Perplexity 向付费用户赠送约 1000 美元编程智能体额度，2027 年 1 月 2 日到期 | Perplexity 用限时大额赠送额度抢编程智能体入口，额度 2027 年 1 月 2 日到期。 |
| 2026-12-27 | [程序员] 公司内网如何用上 Claude Code | 断网内网里用 Claude Code 客户端 + 自写网关接内网 DeepSeek，壳与模型被拆开。 |

---

## 起因：生成扩散之后，稀缺的不再是生成

起点是一个使用者的变化。OpenAI 的客户案例里，CodeRabbit 的设计师 Isabella Wang 用 Codex 把设计推进到生产环境，从第一个 pull request 做到了受客户欢迎的动画效果（OpenAI News [原文](https://openai.com/business/customer-stories/coderabbit-design-production-codex)）。这是厂商挑选的案例，不能推断所有设计师都能独立交付软件；但卖点已经从「帮工程师写得更快」变成「让非工程师也能把东西上线」。

Lovable 是同一方向的另一面：从 Web 扩展到 iOS 和 Android 原生应用，可提交至 Apple 和 Google 的应用商店（TechCrunch [原文](https://techcrunch.com/2026/12/17/lovable-now-lets-you-vibe-code-native-ios-and-android-apps/)），入口离分发更近。

我的推断是，竞争的提问方式变了：当生成可运行的东西越来越容易，「能不能生成」不再是足够深的护城河，要回答的是托管在哪、入口在哪、谁审查、成本由谁控制。Anything 的关停正发生在这个提问下。

## 转折一：中间层被挤压，活下来的在换位置

钛媒体报道，Anything 的编辑器已于 **12 月 11 日**先行关闭，已发布应用将在 **2027 年 1 月 4 日**托管停止后下线，用户被引导迁往竞争对手 Replit 或自行导出代码；文章的判断是，夹在模型公司和用户之间的中间层正在被头部平台挤压（钛媒体 [原文](https://www.tmtpost.com/8240108.html)）。

> 夹在模型公司和用户之间的中间层，正在被头部平台挤压。

被挤压的是位置最薄的那一层：若主要价值只是把模型包装成生成界面，模型方往前走一步，差异就会被吃掉。用户与托管关系一起转移到对手那里，留下的只是代码——去向本身就是证据。

对照之下，这十天里其他玩家的动作是三种换位。**扩张品类**：Lovable 进入原生移动应用，赌覆盖面和分发距离；材料没有它的用户数据，只能说方向与 Anything 相反。**嵌入可量化的流程环节**：Qodo 做代码审查，OpenAI 的案例称其速度提升至 **1.5 倍**、token 用量**减少 50%**，GPT-6 使被用户实际处理的 bug 发现占比**提高了 20%**（OpenAI News [原文](https://openai.com/business/customer-stories/qodo)）。但数字出自模型厂商案例，立场偏向「新模型更好」，只能证明话术转向速度、成本和有效发现率。

第三种是**转型服务智能体**。Stack Overflow CEO Prashanth Chandrasekar 接受 The Verge 采访时否认平台正在消亡，称其转型为面向开发者、企业和 AI 系统的知识基础设施，已上线 Stack Overflow for Agents，上线数周吸引约 **2 万个智能体**参与；他还认为未来坚持手写代码的程序员将成为极少数（IT之家 [原文](https://www.ithome.com/1/041/811.htm)）。

![Stack Overflow 相关配图](https://img.ithome.com/newsuploadfiles/2026/12/2a7b5a00-d02f-42fb-a677-ff89ff699b83.png)

*图片来源：IT之家 [原文](https://www.ithome.com/1/041/811.htm)*

事实与表态要分开：两者都来自一位为转型辩护的 CEO。信号在定位——靠人问答起家的社区，开始把智能体当正式服务对象。我的推断是，知识消费者若从人变成智能体，组织方式和质量标准都要变；节点只够确认它迈出了这一步。

小节点也很说明问题：Simon Willison 的 llm-openai-via-codex 0.1a1 借用户已有的 Codex/ChatGPT 会话访问模型，费用计入现有订阅（Simon Willison 博客 [原文](https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/)）。我的推断是，第三方工具越寄生于头部订阅，集中就越延伸到计费和身份层。

## 转折二：头部竞争转向路由、成本与评估

这十天 GitHub 出现四次，讲的不是新模型，而是更「基础设施」的事。这本身就是信号。

先是成本与路由。GitHub 与 Microsoft AI for Good Lab 分析称，在 Terminal-Bench 4.1 上，Copilot Fusion 每次尝试的能耗估计比第二名**低 41%**，同时保持前沿水平的编码性能（GitHub Blog [原文](https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/)）。两天后 GitHub 在 Copilot Day 说明，Fusion 按用户选择的投入程度为每个任务挑选模型或模型组合，并重申成本比使用 Claude Code 的 Opus 5.5 Max **低 58%**、能耗**低 41%**（GitHub Blog [原文](https://blog.github.com/ai-and-ml/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/)）。

数字要带限定读：特定基准、特定竞品配置、来自 GitHub 自己，不能读成「所有任务便宜一半」。但焦点变了——**自动选模型本身成了卖点**。谁掌握路由，谁就掌握成本结构和「用多强的模型」的判断权；用户只剩选「投入程度」。

再是评估与技能。GitHub 用评估（evals）检验 Copilot 技能，还能比较同一技能在不同模型下的表现（GitHub Blog [原文](https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/)）——这承认智能体输出不能只靠感觉验收。尺子握在平台手里对平台有利，「哪个模型更适合」变得可测对使用者也有利，两面同时成立。技能一侧，技术写作人员 Laura Coursen 用技能查找并打开需检查的文档，判断仍由本人完成；技能以 `SKILL.md` 文件夹存在，可共享、在 pull request 中审查改进（GitHub Blog [原文](https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/)）。

> 把准备工作交给 Copilot，自己保留判断。

我的推断是，工作方法沉淀为技能与评估后，团队越难离开平台——不是代码搬不走，而是「我们怎么做事」写进了平台格式，集中也是工作习惯的集中。OpenAI 则讲客户案例；一个讲成本与评估，一个讲真实场景，争的是谁成为智能体进入工作流的默认通道。

## 转折三：上限被演示、入口用额度抢，壳却能拆下来

12 月 25 至 27 日的三个新节点，恰好把前面的判断推到三个方向：生成的上限、入口的争夺、以及集中的裂缝。

先是上限的演示。智东西报道，AI 视频生成平台 Higgsfield 晒出一款用 Claude Opus 5.6 和自家 MCP 工具开发的 3v3 射击游戏 Tordam，称整个开发过程仅耗时约 **3 小时**；AI 游戏评测平台 VibeCodeReviewer 试玩后给出 **4.5/5 分**，称其为体验过的完成度最高的 AI 生成游戏之一；智东西实测也认为操作流畅度与场景渲染超出预期，但地图规模有限、玩法与角色动作仍粗糙，观感不及官方宣传片（智东西 [原文](https://zhidx.com/p/623748.html)）。限定条件必须写明：Higgsfield **尚未公开完整的开发过程和提示词**，已有网友质疑三小时「掺水」，甚至怀疑宣传片并非实机演示。所以这条节点能证明的不是「三小时做游戏已成常态」，而是演示的规格变了——竞争展示从「生成一个网页」升级到「生成一个可玩的 3D 世界」，而可信度之争随之升级：越惊人的生成宣称，越需要公开过程来背书。我的推断是，这与前面评估、验证的线索是同一件事：生成越强，「证明它真的如此」越成为控制点。

再是入口的争夺，而且打法很直白：送额度。IT之家报道，Perplexity 面向付费用户推出假期限时活动，为其编程智能体提供 **10 万点额外额度、价值约 1000 美元**，独立于常规套餐之外，2027 年 1 月 2 日（太平洋时间）到期；对应产品 Perplexity for Engineering 于 12 月 17 日推出，面向 Pro、Max 和符合条件的企业版用户，可调用不同的前沿模型写代码、测试、审查并准备拉取请求（IT之家 [原文](https://www.ithome.com/1/047/753.htm)）。

![Perplexity 编程智能体额度活动截图](https://img.ithome.com/newsuploadfiles/2026/12/17af719f-6f5f-4216-a091-baba2ae3690a.png?x-bce-process=image/format,f_auto)

*图片来源：IT之家 [原文](https://www.ithome.com/1/047/753.htm)*

这条节点修正了「中间层只能等死」的简单读法。Perplexity 本身不以自研编程模型见长，它的位置正是夹在前沿模型与用户之间；但它手里有付费用户群和分发入口，于是用近乎免费的额度把用户先圈进自家编程智能体，再谈留存。我的推断是：中间层被挤压的前提是「只有生成、没有入口」；握有入口的中间层反而能反过来向模型层采购、向用户层补贴。额度有明确到期日，这是一次限时获客而非永久降价，效果如何材料没有数据，不能替它下结论。

最后是裂缝，而且来自最不像「赛道新闻」的地方。一名程序员在 V2EX 复盘：他的工作电脑访问不了互联网、打不开 GitHub、调不了外部大模型 API；他装的是 Claude Code 客户端负责读写文件与执行工具，模型请求经过他自写的 Go 网关，交给公司内网部署的 DeepSeek 处理，**整个过程没有调用 Anthropic 的云端模型**；从 8 月初到 12 月底，他才把这套东西搭起来，如今能把需求文档交给它写设计、改代码、写单元测试并在测试数据库验证 SQL（V2EX [原文](https://www.v2ex.com/t/1267877#reply0)）。这是一篇个人复盘、单一样本，不能外推为普遍做法；但它揭示的结构是真的：**智能体的「壳」——文件读写、工具循环、交互习惯——已经独立于模型成为一层**，头部产品定义了这层的操作方式，使用者却可以把模型换掉。我的推断是，集中因此呈现双层形态：界面与协议层向头部集中（大家都想用 Claude Code 的壳），模型层却可能被本地部署和网关拆散。对头部而言，这是标准制定者的胜利；对使用者而言，这也是在集中格局里保留替换权的一条实证路径——代价是五个月的自建工程。

## 工作的分工被重划：人退到判断端

把几个节点并排，分工的新形状很清楚。Meesho 基于 GPT‑6.1 Sol 和 Codex SDK 构建审查系统，AI 先处理低风险拉取请求、检查已证实存在的 bug，高风险变更标记后交人工审查（OpenAI News [原文](https://openai.com/business/customer-stories/meesho-code-review-codex)）。

> 低风险自动化，高风险留给人。

难题藏在「低风险」里：谁判定、判错怎么办、自动放行积累起来会不会变成新风险，材料都没有回答。我的推断是，工程师的核心能力之一将是设计和校准这条界线——更抽象，做得好时像什么都没发生。技能例子同理：判断留给人，但技能若漏掉该看的页面，判断就建在不完整信息上。

Cognition 把 Devin 带到 iPhone 和 iPad，可随时委派、审查并合并代码（TechCrunch [原文](https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/)）。便利真实，但审查也更容易在注意力不完整时完成。我的推断是，它考验组织对「合并」的严肃程度：靠「不方便」维持的谨慎，会不会被一起优化掉，只能盯后续使用。交付软件的人越多，审查与风险划分越不能靠默契——头部卖的正是这套机制。

## 未解决的张力：越深入工作流，信任成本越高

两条节点专门给效率叙事泼冷水，而且很有分量。

一是安全。TechCrunch 报道新型攻击：病毒篡改配置文件，这些文件会在智能体每次会话时被读取（TechCrunch [原文](https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/)）。配置文件是人让智能体「懂规矩」的入口，规矩被篡改，它就会忠实执行。我的推断是，防御重点会转向保证指令和知识可信；节点没有给出完整防御图景。知识供给若成基础设施，知识污染也会变成供应链问题——这是推断，不是事实。

二是验证。钛媒体报道 Anthropic 开源新语言 Rattle：语法类似 Rust，原生支持形式化验证，面向操作系统内核、驱动等极端场景，开发者可为函数设定输入条件和结果保证，由 AI 辅助证明并经证明助手 AnTT 逐步检查；同时指出它还是半成品，编译速度等目标尚在推进（钛媒体 [原文](https://www.tmtpost.com/8246526.html)）。

![Rattle 相关配图](https://img.ithome.com/newsuploadfiles/2026/12/29c51b7d-5fff-420e-a62b-6013d4b6ea30.png)

*图片来源：IT之家 [原文](https://www.ithome.com/1/044/616.htm)*

Rattle 思路不同：别人加智能体、评估、审查，它为 AI 写代码重做语言，让「代码是对的」从审查判断变成可逐步检查的证明。但它是半成品、面向极端场景，所以是信号而非结果。「程序员连代码都不用看了」是标题式提问，不是事实。

两条合起来，张力很清楚：**智能体被推向工作流深处靠的是信任，但信任的两个支柱——读到的东西可信、写出的东西可证——都还没补齐。**评估是中间层的补法，形式化验证是更底层的补法，而配置文件攻击提醒人们，补法本身也会成为新入口。

## 哪些是噪音，哪些是信号

需要打折的：厂商案例和自述里的具体倍数（Qodo 的 1.5 倍、50%、20%，Fusion 的 41%、58%），有明确立场和限定条件，适合观察话术转向，不适合当普遍结论；Stack Overflow CEO 关于手写代码者的预言是转型期表态，不是数据；Rattle 的标题式提问掩盖了「半成品」这个更重要的事实。

新节点里需要打折的同样明确：Tordam 的「三小时」是厂商宣称、过程未公开，4.5/5 来自单一评测平台；Perplexity 的 1000 美元是限时赠送额度而非降价，留存效果无数据；内网案例是单人五个月的自建工程，不代表多数团队做得到。

信号是改变位置关系的部分：Anything 关停说明淘汰已发生；Fusion 说明路由权成控制点；技能与评估说明工作方法向平台沉淀；Stack Overflow 说明知识供给对象在变；配置文件攻击说明信任入口已值得投入；Devin 与 Lovable 说明场景还在扩；Perplexity 说明握有入口的中间层能用补贴反抢位置；内网网关说明壳与模型可分离、集中有裂缝。方向一致，但不再单向：**生成在扩散，控制在集中，壳层标准与模型替换权在同时争夺。**

## 目前走到哪一步

到 2026-12-27，我的判断是：这条线已越过「AI 能不能写代码」，进入「谁控制生成之后那一串环节」。分化已经出现——Anything 关停、用户迁往 Replit，Lovable 扩张品类，Stack Overflow 转向服务智能体，Perplexity 用限时额度抢入口；头部则以路由与成本、评估与技能、客户案例、语言层验证和移动端委派分别占位。人的位置随之移动：从逐行生产转向委派、风险划分和判断，但这套分工的可靠性还没有被同等强度地证明。原判断需要补的修正是：集中发生在入口、路由、额度与壳层标准上，模型本身却可被网关与本地部署替换——集中的是操作方式，不必然是每一次调用的归属。

接下来盯五个未决变量，不做预言。一是 Anything 迁移：托管 **2027 年 1 月 4 日**停止、数据 **2027 年 3 月 4 日**永久删除，检验中间层退出时用户带走什么。二是 Perplexity 额度 **2027 年 1 月 2 日**到期后，靠补贴圈入的用户留存多少，检验入口补贴能否换来位置。三是成本与评估能否成可比标准：评估被更多团队采用，路由权之争才进入可验证阶段。四是信任入口攻防：攻击已出现、防御未明，Rattle 仍是半成品；Tordam 式演示若继续不公开过程，可信度成本会由谁承担。五是判断端会不会被稀释：自动放行、随时合并、准备交给技能，叠加可能让判断成橡皮图章；材料没有实际结果，不能提前下结论。

生成在扩散，控制在集中，壳与模型却开始分离，信任还没跟上。这就是这十四天走到的位置。

---

## 来源

1. OpenAI News — https://openai.com/business/customer-stories/coderabbit-design-production-codex
2. 钛媒体 — https://www.tmtpost.com/8240108.html
3. IT之家 — https://www.ithome.com/1/041/811.htm
4. OpenAI News — https://openai.com/business/customer-stories/meesho-code-review-codex
5. GitHub Blog — https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-can-save-energy-on-coding-agent-tasks/
6. TechCrunch — https://techcrunch.com/2026/12/15/a-new-kind-of-cyberattack-is-targeting-coding-agents/
7. GitHub Blog — https://blog.github.com/ai-and-ml/github-copilot/how-to-use-evals-to-make-github-copilot-more-effective/
8. TechCrunch — https://techcrunch.com/2026/12/17/lovable-now-lets-you-vibe-code-native-ios-and-android-apps/
9. GitHub Blog — https://blog.github.com/ai-and-ml/github-copilot/how-github-copilot-fusion-picks-a-model-and-other-questions-from-github-copilot-day/
10. OpenAI News — https://openai.com/business/customer-stories/qodo
11. Simon Willison 博客 — https://simonwillison.net/2026/Dec/18/llm-openai-via-codex/
12. 钛媒体 — https://www.tmtpost.com/8246526.html
13. GitHub Blog — https://blog.github.com/ai-and-ml/github-copilot/these-are-the-copilot-skills-github-employees-use-every-day/
14. TechCrunch — https://techcrunch.com/2026/12/22/cognition-brings-its-ai-coding-agent-devin-to-iphone-and-ipad/
15. 智东西 — https://zhidx.com/p/623748.html
16. IT之家 — https://www.ithome.com/1/047/753.htm
17. V2EX — https://www.v2ex.com/t/1267877#reply0
