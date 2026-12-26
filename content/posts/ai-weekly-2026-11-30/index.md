---
date: "2026-12-06T12:00:00+08:00"
draft: false
title: "AI 资讯周报 · 第 2 期（11月30日–12月6日）"
tags: ["AI资讯周报"]
---

这一周真正发生的变化，不是某个模型又变强了一点，而是**AI 能力的抵达速度，开始明显超过组织、制度和基础设施吸收它、核验它、为它善后的速度**。未发布模型据称找到了现行密码技术的底层缺陷，而公众能做的只有相信实验室的说法；两三人的小团队效率提升十至一百倍，所在的公司却被协调和内耗拖住；漏洞报告一年涨到原来的八倍多，维护者的分诊却跟不上。瓶颈正在从「能不能做到」转移到「谁来判断、谁来协调、谁来收尾」——这比任何单个跑分都更值得记住。

## 本周要点

| 主题 | 判断 |
| --- | --- |
| 密码学警报 | 风险本身尚不可核验，迁移时间表却已被真实地提前：当发现者同时是守门人，公众的处境是「只能信任，不能验证」。 |
| 编程与组织 | 个人提效十至一百倍不等于组织提效；敲代码在贬值，判断、取舍与协调在升值。 |
| 资本定价 | Cognition 780 亿美元、Baseten 300 亿美元的估值，买的是「组织终将跟上」这个尚未兑现的假设。 |
| 开放的账单 | 开放权重和开放报告都制造丰盛，也都把成本转嫁给分诊、许可与维护——开放不是免费，是换了一种付费方式。 |
| 阈值与噪音 | 单月气温破 2 度、密码缺陷「一直存在」：阈值被跨过之前，问题早已积累；头条的时刻不等于事情发生的时刻。 |

---

## 一、密码学警报：发现者同时是守门人

12 月 5 日，Anthropic 与 OpenAI 罕见地发表联合声明：过去数月，两家在测试尚未发布的模型时，各自发现保护互联网的加密算法存在源于底层数学的漏洞，而且这些漏洞一直存在。两家已把发现上报美国政府并限制相关成果的访问，同时强调不影响 NIST 的后量子标准、对公众无直接威胁，并计划在 2027 年上半年完成自身系统迁移、关键系统更早；亚马逊、苹果、Cloudflare、谷歌、Meta、微软、甲骨文等公司也相继表态加速迁移（TechCrunch AI · [原文](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)）。

![Anthropic 与 OpenAI 联合声明配图](https://img.ithome.com/newsuploadfiles/2026/12/bae85b46-9c3f-4610-80dc-ad9bb8220e45.jpg)

*图片来源：IT之家 · [原文](https://www.ithome.com/1/037/562.htm)*

把几条报道并排看，这件事的张力才显出来。一边是「无即时威胁」的安抚，另一边是实打实的加速：NSA 已要求美国国家安全系统的所有者和供应商立即加速转向后量子密码学，理由是前沿实验室私下披露了与当前密码学有关的发现；报道称此前关于实验室取得密码学突破的传闻已得到证实，但也提醒可能被略微过度外推（Latent Space · [原文](https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/)）。钛媒体的梳理补上了连锁反应：Anthropic 公布了由未发布 Claude 发现的四篇格密码学论文，英美机构相继发声，八家科技巨头呼吁加快迁移，Cloudflare 把全面迁移从 2029 年提前至 2027 年（钛媒体 · [原文](https://www.tmtpost.com/8230474.html)）。

值得注意的是一个时间细节：同一篇报道记载，12 月 3 日比特币盘中一度暴跌近 14%，全球加密货币总市值 24 小时蒸发约 2000 亿美元，比特币随后一度跌破 4.2 万美元——这发生在 12 月 5 日联合声明之前。这意味着（这是推断）市场先于正式披露就已在为传闻定价。信息的不对称在这里不是抽象概念：实验室知道、政府知道、市场隐约知道，公众最后知道，而且至今无法独立核验缺陷到底有多严重。我们被要求做的，是在看不见证据的情况下，接受一个被提前了两年的迁移时间表。

这正是本周第二条相关讨论的锋芒所在。Dwarkesh Patel 回应 Dario Amodei 关于放缓前沿模型发展的文章：Amodei 建议立法设置等待期，起初 60 至 90 天、以后可能更长，期间实验室不得用刚训练的模型帮助开发更强模型，以限制递归自我改进的速度；Patel 主张再进一步，模型必须先向公众外部部署至少 90 天，才能用于构建继任者，理由包括迭代对齐、唤醒公众与政府、防止权力过度集中、缓和竞赛——同时澄清这不是要求模型一训练完就发布，实验室仍应先确保其诚实、有用、合法，并部署防止协助生物武器或网络攻击的防护（Dwarkesh · [原文](https://www.dwarkesh.com/p/no-internal-external-gap)）。

> 密码学事件恰好是「内部—外部差距」的一个具体样本：最有能力发现风险的模型不在公众手里，发现的风险也不能公开，于是治理只能建立在实验室的自律和政府的背书之上。Patel 的方案想拆掉的，正是这种结构性的不可核验。

Scott Alexander 那篇看似遥远的文章，其实在问同一个问题的方法论版本：被困在电脑里的 AI 究竟如何能杀死所有人类？他指出，给出过于具体的路径容易让讨论陷入细节攻防，掩盖「远超人类的智能体本就可能找到办法」这一总体判断，并列举了借助按需 DNA 合成与自动化生物实验室释放生物武器、自复制纳米技术等设想，同时指出其中的前提与反噬（例如人类消失导致电力和数据中心停转，AI 本身也可能随之消亡）（Astral Codex Ten · [原文](https://www.astralcodexten.com/p/how-could-ai-kill-all-humans)）。把三篇放在一起读，信号是清晰的：**争论的焦点已经从「能力是否存在」转向「能力出现时，谁有权知道、谁能验证、谁来决定节奏」**。密码学缺陷是真是假、严重几何，外部无从判断；但迁移提前、估值跳动、立法提议这些后果，都是真的。

## 二、十倍到百倍的个人，追不上的组织

如果说密码学是能力撞上制度，那么编程这一组报道是能力撞上组织。

Ethan Mollick 的观察最直接：AI 能力在快速上升，组织吸收这种能力的速度却跟不上。他从多家积极采用 AI 的企业高管那里听到相似的故事——两三人的小团队效率较一年前高出十至一百倍，能迅速做完几十人团队数月推进的项目，却也引发部门冲突、政治内耗以及协调与培训难题；文中还提到一位数学家借助 Anthropic 最新模型证明了黎曼猜想，以说明能力曲线仍在陡峭上升。他的判断是，AI 目前仍是「单人」技术，一万名员工各有一个强大 AI，并不自动形成组织优势，并与 Lilach Mollick 一起提出用二维框架理解「多人协作式 AI」（One Useful Thing · [原文](https://www.oneusefulthing.org/p/the-organizational-ai-gap)）。

Simon Willison 在 Lenny's Podcast 上的说法与之互为表里。节目于 2026 年 11 月 16 日录制，回顾编码智能体广泛采用后的十二个月：他认为经验丰富的工程师仍然不可或缺，因为判断什么值得做、权衡取舍、保障性能与安全依然重要，正在淡化的主要是亲手敲代码这一环节；正是工程技能使他能快速驾驭这些智能体，他难以想象缺乏技术专长的人能做出适合他人使用的好软件；谈到 AI 接管的担忧时，他强调智能体缺乏人类独有的能动性（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Nov/29/lennys-podcast/)）。

两篇合起来，指向一个对写作者和创作者同样成立的结论：**当执行变得廉价，稀缺的就不再是产出，而是判断**——做什么、不做什么、做到什么程度算好。Mollick 说的是组织层面判断与协调的稀缺，Willison 说的是个人层面品味与取舍的稀缺。对写作而言，这意味着初稿的成本崩塌之后，选题、结构、删改和「这句话到底对不对」的核查，反而成了全部的价值所在。

资本正在为这个判断下注，但下注的方式值得玩味。12 月 3 日两笔巨额融资同日披露：Devin 背后的 Cognition 融资超过 30 亿美元、估值达 780 亿美元（9 月时还是 480 亿美元），其年化收入运行率从近 9 亿美元升至 14 亿美元以上，Devin 每日合并的 PR 数量增长 95%；其推理服务商之一 Baseten 分两期融资 30 亿美元、估值达 300 亿美元（5 月时为 110 亿美元），年化运行率增至三倍，过去一年净美元留存率超过 400%，客户包括 Canva、Coinbase、Datadog、HubSpot 和 Cognition（Latent Space · [原文](https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/)）。应用层与推理层在同一天互相推高估值，逻辑自洽；但这意味着价格里已经预支了「组织终将学会使用 Bot」这一前提——而 Mollick 的报道恰恰说明，这个前提目前只兑现了一半。收入数字是真的，组织吸收的鸿沟也是真的，两者之间的差，就是估值的风险所在。

Anthropic 押注的 Ode 则提供了第三种解法：既然客户的组织跟不上，那就卖「已经跟上的人」。Ode 由低调经营两年半的 Fractional AI 演变而来，今年 5 月被 Anthropic 选为其新服务业务的核心团队，7 月推出时获得 Anthropic、Blackstone、Hellman & Friedman 等共 15 亿美元融资，目标是打造万亿美元级服务公司；访谈谈到代码与智能变廉价后服务业如何选项目、保持小团队和定价，包括按结果定价的麻烦与按小时收费的困境，Ode 不打算自建平台，认为模型本身就是平台。细节很说明问题：接手一个原有 30 多人团队的项目时，对方只交付了 Word 文档；他们还即将承接一个客户称每年价值超过 30 亿美元的 AI 代码现代化项目（Latent Space · [原文](https://latent.space/p/inside-ode-with-anthropic-s-1-5b-ai-services-bet-eddie-siegel-hugh-wimberly/)）。

> 按小时收费的困境，本质上是「执行贬值」的定价版本：当两三个人加智能体能做完几十人几个月的活，按人头和工时计价的整个服务业模型就失去了锚。Ode、Cognition 和 Mollick 的小团队，讲的是同一件事的三个侧面。

## 三、开放带来丰盛，也带来分诊账单

本周第三组故事，讲的是「开放」的两种账单。

先看模型。亚马逊在 re:Invent 大会第四天发布开放权重模型 Ergo，参数总量 1.1T、每 token 使用 55B 参数，上下文最高 100 万 token；Artificial Analysis 给其智能指数 38 分，比 Inkling 2 Small 高 7 分，为该对比中美国开放权重模型最高，仅次于 Kimi K3.1 Pro，并与中等推理档的 GPT-6.1 Terra 总体持平。但 Ergo 每项任务约输出 13.9 万 token（含推理），远高于 Terra 的约 1.1 万；AWS 称其在 Trainium3 上输出速度超过 400 token/秒，Bedrock 定价为每百万输入 token 1 美元、输出 3 美元；许可证还规定，12 个月合计总收入超过 2,000 万美元的运营方及其关联方若以模型即服务方式提供 Ergo，需另行协议（Latent Space · [原文](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)）。

这里有两层张力。其一，「开放权重」与「开放」之间隔着一条收入门槛：对个人和中小团队是开放，对大运营方是商务谈判。其二，跑分持平的代价是十倍以上的输出量——能力可以用蛮力堆出来，但推理成本最终要有人付。Ergo 的信号不是「美国开放权重登顶」这个标题，而是开放正在变成一种分层定价策略：权重免费，规模收费，效率另算。

GitHub 的数据则是同一逻辑在安全领域的版本。私有漏洞报告（PVR）2022 年公开测试、2023 年正式推出；截至 2026 年 9 月 3 日，超过 190 万个符合条件的公开仓库已启用，仅 2026 年 1 至 8 月就有 680,651 个仓库启用，比 2025 年全年多 40.2%，同期研究人员提交 85,520 份报告，是 2025 年全年的 8.4 倍。维护者的分诊处理量虽超过以往任何完整年份，但 2026 年前 8 个月分诊决定仅覆盖 59.9% 的报告，低于 2024 至 2025 年平均的 73.4%，待分诊积压从 2025 年底的 6,256 份（28.5%）增至 2026 年 8 月底的 40,440 份（37.6%）；源自这些报告的已发布公告全部包含严重程度和受影响版本信息，78.1% 包含 CVSS 评估（GitHub Blog · [原文](https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/)）。

报告涨到 8.4 倍，分诊覆盖率反而下降——这与第一章的密码学、第二章的组织鸿沟是同构的：**发现问题的能力（无论来自 AI 还是被激励的研究者）增长得比处理问题的能力快得多**。积压的 40,440 份报告里，绝大多数也许不重要，但「不漏掉重要漏洞」的成本，恰恰在于必须逐份判断。这又回到了那个词：判断。生成和发现正在自动化，分诊和负责还没有。

作为对照，本周最「小」的一条反而最踏实。Simon Willison 用「圣诞倒数」介绍 Datasette 的新功能，第一天是刚在 1.0a46 中推出的大型 CSV 导入：文件在浏览器中流式解析，再分批发送到插入 API，他在几秒内导入了 26,000 行 iNaturalist 观测数据，并演示分面分析与列重排的新 UI（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/)）。没有估值，没有警报，只是一个人维护的工具又好用了一点。在一个所有人都在谈万亿参数和百倍效率的周里，这种人力尺度的、可核验的进步，恰恰是信号而非噪音：它提醒我们，软件的价值最终落在具体的人处理具体数据的那几秒里。

## 四、阈值、噪音与人的边界

最后三条看似与 AI 无关，却恰好给本周定调。

气候数据是「阈值」最纯粹的样本。联合国世界气象组织宣布，今年的厄尔尼诺已成为有纪录以来最强的一次，热带太平洋中东部海面温度近几个月较长期平均高出逾摄氏 3 度，12 月至明年 1 月可能接近 4 度；在人类活动造成长期暖化约 1.4 度的背景下，11 月全球平均气温较工业化前水平高约 2.05 度，首次有单月突破 2 度门槛。它已加剧秘鲁洪灾、中美洲干旱和印尼山林火灾，联合国粮农组织警告非洲南部和中美洲部分地区将面临严重的急性粮食不安全；科学家同时提醒，气温目标通常按 20 年平均计算，单月破 2 度并不等于已违背将升温控制在远低于 2 度、努力限于 1.5 度的承诺（BBC 中文 · [原文](https://www.bbc.com/zhongwen/articles/crwy48g1ng9no/trad?at_medium=RSS&at_campaign=rss)）。

这与密码学缺陷「一直存在」是同一种结构：问题长期积累，某天跨过一个可命名的阈值，于是成为头条。单月 2.05 度既不是「承诺已破」，也不是「无事发生」；同样，「无即时威胁」既不是安全证明，也不是末日预告。读这类新闻的正确姿势，是把阈值当作长期趋势的刻度，而不是事件本身——这对 AI 新闻同样适用：某次发布、某个跑分、某笔估值都是刻度，真正的变量是能力与吸收能力之间的差在扩大还是缩小。

脑科学访谈则划出了另一条边界。一张果蝇大脑图谱走红并被误传为「大脑上传」，Google Research 科学家 Viren Jain 在访谈中介绍团队如何从 8 纳米厚的果蝇脑组织层重建神经元与突触连接图，结合机器学习和人工校对，借助 Neuroglancer 浏览 PB 级脑影像，并讨论突触与神经递质、膨胀显微镜、斑马鱼活动记录与小鼠脑图谱；节目区分了连接组图谱与能预测行为的脑模拟，直面脑上传和模拟的现实局限（Latent Space · [原文](https://latent.space/p/your_brain_is_not_ram_your_personality_is_in_the_wetware_viren_jain_google_research/)）。标题本身就是论点：你的大脑不是内存，个性存在于湿件之中。在 AI 能力被反复类比为「智能本身」的这一周，这条提醒来得正是时候——把图谱误读为上传，和把跑分误读为理解，是同一种错误。

至于卫报那条美国政治实时报道——特朗普称允许肯尼迪中心关闭两年翻修的命令是「一大胜利」，黄仁勋参议院听证会暴露共和党人与特朗普的裂痕，民主党选民对 Schumer 再次当选参议院多数党领袖感到被背叛——大体上是噪音，混进周报只是因为它在同一时间窗口里被抓取。但其中一个细节值得单独拎出来：特朗普首任期前国家安全顾问 John Bolton 已就任职期间不当处理机密信息认罪，现年 78 岁的他被指通过个人邮箱和即时通讯应用，向不具备保密许可的妻子和女儿分享了 1000 多页含国家安全信息的日记式笔记（卫报世界 · [原文](https://www.theguardian.com/us-news/live/2026/dec/04/donald-trump-jensen-huang-nvidia-technology-chips-white-house-latest-news-updates)）。在全行业为后量子密码学提前两年迁移的同一周，真实世界里最具体的泄密方式，仍然是把文件发进个人邮箱。**技术的地基在被 AI 撬动，人的习惯却纹丝不动**——这大概是本周最诚实的一条注脚。

## 结语：信号与噪音

把这一周压缩成一句话：能力在加速，吸收、核验与善后的能力没有同步加速，于是所有矛盾都出现在接缝处——实验室与公众之间、小团队与大组织之间、报告与分诊之间、开放与收费之间。

信号是那些改变了时间表和价格的东西：迁移提前到 2027 年、估值同日跳升、积压涨到 40,440 份、单月气温 2.05 度。噪音是那些只改变了标题的东西：单次跑分的座次、政治实时报道的日常喧哗、「大脑上传」式的误传。而对工作与创作真正重要的推论只有一个：当执行和发现都变得廉价，判断、协调与负责就是最后的稀缺——无论你写代码、写文章，还是经营一个组织。

> **本周关键数字**：Cognition 估值 **780 亿美元** · Baseten 估值 **300 亿美元** · Ergo **1.1T** 参数 · GitHub 私有漏洞报告覆盖 **超 190 万** 个仓库、待分诊积压 **40,440** 份 · 11 月全球气温较工业化前高约 **2.05 度**

---

## 本期 15 条清单

| # | 标题 | 来源 |
| --- | --- | --- |
| 1 | [Anthropic 和 OpenAI 联合声明：尚未发布的模型找到互联网加密算法漏洞，强烈支持加快转向后量子密码学](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/) | TechCrunch AI |
| 2 | [组织层面的 AI 鸿沟](https://www.oneusefulthing.org/p/the-organizational-ai-gap) | One Useful Thing |
| 3 | [Anthropic 与 OpenAI 应该公开其秘密的内部模型](https://www.dwarkesh.com/p/no-internal-external-gap) | Dwarkesh |
| 4 | [走进 Ode：Anthropic 15 亿美元押注 AI 服务 \| Eddie Siegel 与 Hugh Wimberly](https://latent.space/p/inside-ode-with-anthropic-s-1-5b-ai-services-bet-eddie-siegel-hugh-wimberly/) | Latent Space |
| 5 | [OA联手，挡得住AI这只“灰犀牛”吗？](https://www.tmtpost.com/8230474.html) | 钛媒体 |
| 6 | [AI 如何能杀死所有人类？](https://www.astralcodexten.com/p/how-could-ai-kill-all-humans) | Astral Codex Ten |
| 7 | [[AINews] Amazon Ergo 1.1T-A55B 登顶美国开放权重模型，超越 Thinky？](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/) | Latent Space |
| 8 | [Datasette 支持大型 CSV 导入（Datasette 圣诞倒数第 1 天）](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/) | Simon Willison 博客 |
| 9 | [Lenny's Podcast：编程已被攻克——接下来我们该做什么？](https://simonwillison.net/2026/Nov/29/lennys-podcast/) | Simon Willison 博客 |
| 10 | [Bot 热潮推高估值：Cognition 达 780 亿美元，Baseten 达 300 亿美元](https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/) | Latent Space |
| 11 | [[AINews] NSA、前沿实验室与超大规模云厂商拉响最高警报，要求立即转向后量子密码学](https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/) | Latent Space |
| 12 | [🔬 你的大脑不是内存：你的个性存在于湿件之中——Viren Jain，Google Research](https://latent.space/p/your_brain_is_not_ram_your_personality_is_in_the_wetware_viren_jain_google_research/) | Latent Space |
| 13 | [特朗普称允许肯尼迪中心关闭两年翻修的命令是“一大胜利”——美国政治实时报道](https://www.theguardian.com/us-news/live/2026/dec/04/donald-trump-jensen-huang-nvidia-technology-chips-white-house-latest-news-updates) | 卫报世界 |
| 14 | [私有漏洞报告正在重塑 GitHub 上的开源安全格局](https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/) | GitHub Blog |
| 15 | [今年厄爾尼諾現象史上最強，全球氣溫推至歷史新高](https://www.bbc.com/zhongwen/articles/crwy48g1ng9no/trad?at_medium=RSS&at_campaign=rss) | BBC 中文 |

---

## 来源

1. TechCrunch AI — [原文](https://techcrunch.com/2026/12/05/openai-and-anthropic-say-newfound-cryptography-vulnerabilities-arent-an-immediate-threat/)
2. One Useful Thing — [原文](https://www.oneusefulthing.org/p/the-organizational-ai-gap)
3. Dwarkesh — [原文](https://www.dwarkesh.com/p/no-internal-external-gap)
4. Latent Space — [原文](https://latent.space/p/inside-ode-with-anthropic-s-1-5b-ai-services-bet-eddie-siegel-hugh-wimberly/)
5. 钛媒体 — [原文](https://www.tmtpost.com/8230474.html)
6. Astral Codex Ten — [原文](https://www.astralcodexten.com/p/how-could-ai-kill-all-humans)
7. Latent Space — [原文](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)
8. Simon Willison 博客 — [原文](https://simonwillison.net/2026/Dec/1/large-csv-imports-in-datasette-datasette-advent-day-1/)
9. Simon Willison 博客 — [原文](https://simonwillison.net/2026/Nov/29/lennys-podcast/)
10. Latent Space — [原文](https://latent.space/p/ainews-bots-drive-cognition-to-78b-baseten-at-30b-bots-are-hot/)
11. Latent Space — [原文](https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/)
12. Latent Space — [原文](https://latent.space/p/your_brain_is_not_ram_your_personality_is_in_the_wetware_viren_jain_google_research/)
13. 卫报世界 — [原文](https://www.theguardian.com/us-news/live/2026/dec/04/donald-trump-jensen-huang-nvidia-technology-chips-white-house-latest-news-updates)
14. GitHub Blog — [原文](https://blog.github.com/security/vulnerability-research/private-vulnerability-reporting-is-reshaping-open-source-security-on-github/)
15. BBC 中文 — [原文](https://www.bbc.com/zhongwen/articles/crwy48g1ng9no/trad?at_medium=RSS&at_campaign=rss)
