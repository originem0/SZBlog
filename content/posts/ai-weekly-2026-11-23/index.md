---
date: "2026-11-29T12:00:00+08:00"
draft: false
title: "AI 资讯周报 · 第 1 期（11月23日–11月29日）"
tags: ["AI资讯周报"]
---

这一周表面上很散：微软少招应届生，AI 视频做到 4K，GPT-6 设计蛋白质，谷歌取消搜索按钮，台湾地方选举蓝绿各有斩获。把它们放在一起看，指向的其实是同一件事：**AI 正在把「生产」变便宜，却把「判断」变贵——而判断恰恰要靠那些正在被自动化抽掉的东西来养成：入门工作、真实场景里的试错、以及慢的验证。**

这就是本周的张力：企业先花 AI 预算、再考虑招人，初级岗位的阶梯被抽掉一截；视频产能竞速基本跑完，接下来比辨识度；科研里 AI 能扩大搜索空间，但哪些结果算数，仍要等实验室与形式化证明。稀缺性在转移——从「能不能做出来」，转向「谁来判断做得对不对、值不值得、该不该用」。

## 本周要点

| 主题 | 判断 |
| --- | --- |
| 工作与招聘 | 招人顺序被改写：先建「软件工厂」、花满 AI 预算，再增加人手。被压缩的不只是名额，还有新人养成判断的路径。 |
| AI 创作 | 产能不再是主要门槛；新稀缺是辨识度、商业模式，以及能被真实场景验证的信任。 |
| 长视频与社区 | AI 没有简单取代长视频——学习、实作、分享的社区循环，成了 AI 产品被检验和被学会的地方。 |
| 科研 | AI 扩大了搜索空间，但证据等级差别很大：有实验室结合证据的，和只有方法宣称的，不能同等看待。 |
| 产品与界面 | 界面在退后，摩擦却从操作层转移到了信任与治理层。 |
| 社会 | 社会变化不只沿着 AI 的时间线走，地方治理与世代更替有自己的节奏。 |

---

## 一、预算排在人前面：被抽掉的不只是岗位，还有养成判断的阶梯

本周分量最重的一条，是微软 CEO 纳德拉在播客中公开承认微软已放缓应届生招聘，并称许多公司皆然。这与他今年 1 月称 AI 能帮助新人上手、仍相信校园招聘的表态形成明显反差。他的解释是：当务之急先把内部员工调整到合适位置、建立人机分工的「软件工厂」，并按 AI 原生公司的逻辑**先花满 AI 预算、再增加人手**。数字摆在那里：微软全职员工约 **22.3 万人**、一年减少约 **5000 人**而营收增长 **18%**，研发人员降幅突出；SignalFire 报告显示大科技公司入门级招聘较 2019 年下降约 **65%**，提前使用 Copilot 的企业初级软件工程师招聘则减少约 **40%**（[极客公园](http://www.geekpark.net/news/374601)）。

值得注意的是，这里变化的不是某个岗位的存废，而是**顺序**。过去的顺序是先招人、人用工具；现在的顺序是先定人机分工和 AI 预算，人填剩下的位置。原文的判断我认同：关键不只是少招人，而是初级基础工作先被 AI 承接、企业转向招募熟手，可能切断新人积累经验、成长为成熟人才的路径。

> 企业短期买到的是熟手加 AI 的效率；长期要付的账，是熟手从哪里来。

把这条和本周另外两篇 GitHub 文章对读，矛盾更清楚。一篇谈「AI 时代的玩耍艺术」，以连续四年推出的 GitHub Universe 可改装徽章为例——从电子墨水名牌演进为带彩色屏幕、充电电池、加速度传感器和触控游戏控制的设备；文章引用 Octoverse 报告称，截至 9 月已有 **40%** 的拉取请求由智能体发起，高于 3 月的 **17%**，作者认为 AI 让想法更快变成可运行代码，也为创造性试错留出更多空间（[GitHub Blog](https://blog.github.com/news-insights/company-news/art-of-play-in-the-age-of-ai/)）。另一篇谈应用现代化，提出证据优先：选新框架之前先弄清现有系统什么仍可用、哪些行为需要回归保护，把不确定性标为已记录、推断或未验证——同时明确把架构判断留给系统负责人（[GitHub Blog](https://blog.github.com/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/)）。

这两篇其实在说同一件事：智能体接手越来越多执行层工作之后，人剩下的是玩耍式探索和架构判断——也就是好奇心与判断力。但问题随之而来：**判断力不是入职时自带的，它是在初级工作里一格一格练出来的。**如果初级基础工作先被 AI 承接、应届生名额先让给预算，那么「留给人类的判断」由谁来养成？这是我的推断，不是原文的结论：微软的顺序在单个公司的报表上是理性的，放到整个行业，却可能是在透支未来的人才供给。玩耍和试错需要闲暇与容错空间，而被压缩的恰恰是新人试错的空间。这条线，下周、下个月都值得继续盯——它比任何单个模型的发布都更直接地决定 AI 对工作的实际影响。

## 二、产能竞速结束之后：内容靠什么被记住、被相信

创作一端，本周的信号是「产能问题基本解决了」。2025 年 AI 视频还人物容易失真、镜头只能做短片段，讨论多在生产效率与制作成本；一年之后，以即梦为代表的工具陆续落地了 **4K 画质、分钟级长镜头**、人物一致性与局部精修能力。行业关注点随之转向更本质的问题：怎么做出有辨识度的好内容，怎么跑通健康的商业模式，以及线性内容之外还有哪些新形态。12 月 5 日下午在 798 的 751 图书馆举行的 IF 2027 创新大会「AI 创作专场」，三场对谈分别谈产业格局、创作者核心价值与内容边界，参与方包括从真人内容转向 AIGC 的 OST 传媒、小团队作品《持械入宋》、耀客传媒、互影科技与与光同尘（[极客公园](http://www.geekpark.net/news/374584)）。

竞争的坐标系换了：产能稀缺时比谁做得快，产能过剩时比谁有辨识度——而辨识度最难被工具批量生产。这对写作出版同样成立：生成文本的成本趋近于零后，一篇文章的价值来自一手观察、判断和风格。这些不是产能，是积累。

B 站财报从另一个方向印证了这一点：2026 年第三季度营收 **83.2 亿元**、同比增长 **8%**，调整后净利润 **8.3 亿元**，月活 **3.94 亿**、日均使用时长 **121 分钟**，AI 知识内容消费时长同比增长 **108%**。它凭借测评传统和跨分区创作者，成为 AI 产品真实场景实测与教程基地，第三季度相关投稿超过 **1.3 万条**、涉及 **100 多个模型版本**，并上线了「AI 无限竞技场」；AI 降低门槛，也让小众题材、视频播客和二创更容易落地（[极客公园](http://www.geekpark.net/news/374593)）。

> AI 并未简单取代长视频，反而把学习、实作与分享的社区循环变成了 B 站的新增长来源。

这句话值得多想一层。AI 工具越普及，「这个工具在真实场景里到底行不行」就越需要有人实测、有人讲解、有人在评论区纠错。B 站十几年的家底——测评传统、跨分区创作者、愿意花 121 分钟看长视频的用户——在产能过剩的时代变成了**验证层**。这和第一章的逻辑是同一个：生产变便宜，验证和判断变贵，而验证需要社区、需要时间、需要真实使用。一个旁证是消费端的大数字：《GTA 6》首周收入 **47 亿美元**（[极客公园](http://www.geekpark.net/news/374627)）。这至少说明，注意力与付费并没有因为内容供给变便宜就自动摊薄——人们仍然愿意为辨识度极高的作品集中付费。便宜的是生产，不是被记住。

## 三、科研：AI 扩大搜索空间，慢的验证决定哪些算发现

科研是本周条目最密集、也最需要分辨证据等级的一组。把四条 AI 科研放在一起看，它们处在完全不同的证据位置上：

- **有实验室证据的**：OpenAI 称 GPT-6 能运用推理和代码设计蛋白质结构与序列，实验室测试发现了其与**五个靶点**结合的证据，显示模型展现出原生蛋白质设计能力（[OpenAI News](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities)）。注意措辞是「结合证据」，不是药物、不是疗效——但这是四条里唯一有实验台结果的。
- **扩大参与者的**：两位业余天文学家使用 Codex 和 Astra，在 NASA 的 Kepler 和 TESS 太空望远镜公开数据中寻找潜在的系外行星（[OpenAI News](https://openai.com/index/searching-for-distant-planets-with-astra)）。这里的信号不是「发现了行星」——本期收录的摘要没有给出候选行星数量——而是公开数据加 AI 工具，让业余者也能进入过去需要专业团队的搜索。
- **工具与技能层的**：DeepMind 介绍面向 Google Antigravity 的 Mass Spec Skills，帮助科学家解读串联质谱，走从光谱到结构、识别分子的路径（[DeepMind 博客](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/)）。
- **生成加证明的**：DeepMind 用智能体团队与形式化验证寻找更快的量子算法，改进目标指向核聚变与化学领域所用的算法（[DeepMind 博客](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)）。本期摘要没有给出提速幅度，所以这一条目前只能读作方法宣称，不能读作结果。

最后一条的搭配方式最值得注意：**智能体负责生成候选，形式化验证负责证明对错。**这正是本周论点在科研里的版本——AI 把搜索空间撑大，但「算不算数」由验证决定。蛋白质设计要过实验室，天文候选要过后续观测，量子算法要过证明。谁把这四条读成同等强度的「AI 又突破了」，谁就把信号读成了噪音。

另外两条非 AI 的科学报道提供了时间尺度的对照。Quanta Magazine 写 DNA 修复系统：一条有活力的 DNA 谱系已延续了 **40 亿年**，基因编辑之所以能实现，靠的正是这套修复系统（[Quanta Magazine](https://www.quantamagazine.org/the-incredible-elegant-dna-repair-system-makes-gene-editing-work-20261123/)）。BBC 中文报道首次行星防御实验：**四年前**一艘太空船蓄意撞向一颗小行星、使其表面形貌发生巨大变化，科学家如今才揭示结果（[BBC 中文](https://www.bbc.com/zhongwen/articles/crvg238j0g47o/trad?at_medium=RSS&at_campaign=rss)）。我的推断是：AI 压缩的是「提出候选」的时间，压缩不了「验证候选」的时间——物理世界和生物系统有自己的时钟。能力边界的推进，往往发生在搜索与验证接上的地方。

## 四、界面在消失，摩擦换了地方出现

产品端本周有两条指向同一方向的新闻：谷歌改版取消标志性搜索按钮；马斯克确认特斯拉 FSD v15 的「点到即走」会在未来一两周内通过小版本更新推出，可在实景视图里点选位置、甚至指定车位。同一条综合资讯里还有：特斯拉或收购德国机床制造商 EMAG 以制造 Optimus 精密部件；iPhone Duo 截至 2026 年第 46 周（11 月 9 日–11 月 15 日）销量约 **43.57 万台**，国行定价 **15,999 元起**，10 月 23 日正式发售（[极客公园](http://www.geekpark.net/news/374627)）。

搜索按钮消失和「点到即走」是同一种设计哲学：**中间步骤被拿掉，意图直接变成结果。**界面退后，意味着系统替用户做的判断变多了——判断没有消失，只是从用户手里移到了系统里。用户省下的是操作，交出的是过程的可见性。

摩擦并没有随之消失，它换了地方。同一条资讯提到，美国多个学区禁用谷歌 AI 功能、并考虑彻底弃用谷歌产品。当界面越无感，机构对「这东西到底在做什么、该不该让孩子用」的追问就越尖锐。这是我认为本周消费新闻里最值得留意的对照：**一端是把 AI 做得无处不在、无需操作，另一端是把 AI 挡在门外。**两者都是对同一种变化的反应。

相比之下，Google 宣布 Gemini 与 Golden State 达成合作，为勇士队、女武神队和大通中心（Chase Center）的球迷体验与业务运营提供支持（[Google AI 博客](https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/)）——本期收录的摘要信息有限，具体合作形式与落地场景未展开。这一条目前只能算噪音：平台往线下场景里嵌是趋势，但没有落地细节，就无法判断它改变了什么。等它有了具体场景，再谈不迟。

一个轻信号：GitHub Shop 的节日礼物指南里，动手类主推与 Omnitype 合作的 Bauer Lite 键盘套件，舒适类则是毯子、暖袜和睡眠眼罩，适合等智能体工作时小憩的人（[GitHub Blog](https://blog.github.com/news-insights/company-news/these-are-the-gifts-developers-will-actually-want/)）。这算不上硬证据，却无意中描出了智能体时代的时间分配：机器在跑，人去组装键盘、去睡觉。省下来的时间花在哪里——玩耍、休息，还是被更多工作填满——是第一章那个问题在日常生活里的版本。

最后，台湾「九合一」地方选举：国民党守住双北，民进党扩大地方执政版图，学者认为蓝绿各有斩获，蒋万安、沈伯洋等新生代政治人物的表现也为 **2028 年总统大选**增添变数（[BBC 中文](https://www.bbc.com/zhongwen/articles/c6j9mzmnepmwo/trad?at_medium=RSS&at_campaign=rss)）。这条对判断 AI 走向是噪音，对理解社会却不是。它提醒的是：地方治理、世代更替、选民情绪这些变量，不按模型发布的节奏走。把一周的资讯全部塞进 AI 的叙事里，是一种偷懒。

## 信号与噪音：下周看什么

回头看这一周，我的判断是：**信号**在三处——微软把招人顺序说破，AI 视频产能竞速收尾、B 站的社区验证层升值，科研里「生成加验证」的搭配成形。它们共同说明稀缺性正在从生产移向判断。**噪音**则在于把证据等级不同的宣称读成同等强度的突破，以及没有落地细节的合作新闻。

具体节点本期材料给了两个：12 月 5 日 IF 2027 的 AI 创作专场，以及 FSD v15「点到即走」在一两周内是否如期推送。更长的问题没有日期：当入门阶梯被抽掉、产能不再稀缺、界面不再可见，判断力靠什么养成、靠什么验证、由谁行使？这一周的答案是——靠玩耍、靠社区实测、靠慢验证。它们都不快，但恰恰是 AI 时代升值的部分。

---

## 本期 15 条清单

| # | 标题 | 来源 | 链接 |
| --- | --- | --- | --- |
| 1 | AI 时代的玩耍艺术 | GitHub Blog | [原文](https://blog.github.com/news-insights/company-news/art-of-play-in-the-age-of-ai/) |
| 2 | 如何稳妥迈出应用现代化的下一步 | GitHub Blog | [原文](https://blog.github.com/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/) |
| 3 | 大厂的应届生名额，正在先让给 AI 预算 | 极客公园 | [原文](http://www.geekpark.net/news/374601) |
| 4 | 这些才是开发者真正想要的礼物 | GitHub Blog | [原文](https://blog.github.com/news-insights/company-news/these-are-the-gifts-developers-will-actually-want/) |
| 5 | B 站十几年的家底，在 AI 时代「升值」 | 极客公园 | [原文](http://www.geekpark.net/news/374593) |
| 6 | AI 创作，走过产能竞速之后 | 极客公园 | [原文](http://www.geekpark.net/news/374584) |
| 7 | Gemini 如何为 Golden State 组织与球迷带来全新改变 | Google AI 博客 | [原文](https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/) |
| 8 | GPT-6 模型展现出原生蛋白质设计能力 | OpenAI News | [原文](https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities) |
| 9 | 借助 Astra 搜寻遥远行星 | OpenAI News | [原文](https://openai.com/index/searching-for-distant-planets-with-astra) |
| 10 | 不可思议而优雅的 DNA 修复系统，是基因编辑得以实现的关键 | Quanta Magazine | [原文](https://www.quantamagazine.org/the-incredible-elegant-dna-repair-system-makes-gene-editing-work-20261123/) |
| 11 | 小行星撞地球有解嗎？科學家揭示首次行星防禦實驗成果 | BBC 中文 | [原文](https://www.bbc.com/zhongwen/articles/crvg238j0g47o/trad?at_medium=RSS&at_campaign=rss) |
| 12 | 从光谱到结构：借助面向 Google Antigravity 的 Mass Spec Skills 识别分子 | DeepMind 博客 | [原文](https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/) |
| 13 | 借助智能体与形式化验证，寻找更快的量子算法 | DeepMind 博客 | [原文](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/) |
| 14 | 谷歌改版，取消标志性搜索按钮；马斯克：特斯拉FSD 将推出「点到即走」；《GTA 6》首周收入 47亿美元 | 极客公园 | [原文](http://www.geekpark.net/news/374627) |
| 15 | 台灣「九合一」選後民情與分析：藍綠陣營如何盤點得失？ | BBC 中文 | [原文](https://www.bbc.com/zhongwen/articles/c6j9mzmnepmwo/trad?at_medium=RSS&at_campaign=rss) |

## 来源

1. GitHub Blog《AI 时代的玩耍艺术》：https://blog.github.com/news-insights/company-news/art-of-play-in-the-age-of-ai/
2. GitHub Blog《如何稳妥迈出应用现代化的下一步》：https://blog.github.com/ai-and-ml/github-copilot/how-to-choose-the-next-safe-step-in-application-modernization/
3. 极客公园《大厂的应届生名额，正在先让给 AI 预算》：http://www.geekpark.net/news/374601
4. GitHub Blog《这些才是开发者真正想要的礼物》：https://blog.github.com/news-insights/company-news/these-are-the-gifts-developers-will-actually-want/
5. 极客公园《B 站十几年的家底，在 AI 时代「升值」》：http://www.geekpark.net/news/374593
6. 极客公园《AI 创作，走过产能竞速之后》：http://www.geekpark.net/news/374584
7. Google AI 博客《Gemini 如何为 Golden State 组织与球迷带来全新改变》：https://blog.google/products-and-platforms/products/gemini/gemini-golden-state/
8. OpenAI News《GPT-6 模型展现出原生蛋白质设计能力》：https://openai.com/index/gpt-6-models-demonstrate-intrinsic-protein-design-capabilities
9. OpenAI News《借助 Astra 搜寻遥远行星》：https://openai.com/index/searching-for-distant-planets-with-astra
10. Quanta Magazine《不可思议而优雅的 DNA 修复系统，是基因编辑得以实现的关键》：https://www.quantamagazine.org/the-incredible-elegant-dna-repair-system-makes-gene-editing-work-20261123/
11. BBC 中文《小行星撞地球有解嗎？科學家揭示首次行星防禦實驗成果》：https://www.bbc.com/zhongwen/articles/crvg238j0g47o/trad?at_medium=RSS&at_campaign=rss
12. DeepMind 博客《从光谱到结构：借助面向 Google Antigravity 的 Mass Spec Skills 识别分子》：https://deepmind.google/blog/interpreting-mass-spectra-with-google-antigravity/
13. DeepMind 博客《借助智能体与形式化验证，寻找更快的量子算法》：https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/
14. 极客公园《谷歌改版，取消标志性搜索按钮；马斯克：特斯拉FSD 将推出「点到即走」；《GTA 6》首周收入 47亿美元》：http://www.geekpark.net/news/374627
15. BBC 中文《台灣「九合一」選後民情與分析：藍綠陣營如何盤點得失？》：https://www.bbc.com/zhongwen/articles/c6j9mzmnepmwo/trad?at_medium=RSS&at_campaign=rss
