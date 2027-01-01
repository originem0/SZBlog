---
date: "2026-12-29T12:00:00+08:00"
updated: "2027-01-01T12:00:00+08:00"
draft: false
title: "AI 的 2026：能力跳了一级，信任和治理的账单一起到期"
tags: ["AI故事线", "AI"]
---

2026 年 12 月 17 日到 31 日，资讯库里攒下 31 篇年终回顾与 2027 年展望。把它们并排读，最醒目的不是分歧，而是收敛：无论写安全、出版、市场还是企业软件，作者们都在说同一件事的两面。**2026 年 AI 的能力确实跳了一级——解数学难题、智能体写代码、开放模型逼近闭源前沿；但同一年，安全、文字信任、企业治理和市场定价这四本账一起到期，2027 年的展望因此几乎全是「修补」：补安全漏洞、防平台吞噬、补组织治理、补制度与技术之间的速度差。** 我的推断是，这一年真正的转折不是某个模型发布，而是问题从「AI 能不能做」换成了「谁来为它做的事负责、付钱和收拾」。

12 月 28 日晚至 31 日新增的 11 个节点没有推翻这个判断，反而把它说得更具体，并修正了两处：一是成本账被拆成两半——投资者与创始人预测 2027 年「使用更便宜、构建更贵」，前沿实验室定价权承压；二是「修补」有了工程形态，2027 年的主题词变成「成果引擎」与「可验证系统」，即智能体要对成果而非任务负责、系统要能被验证。同时，AI 媒体成为独立娱乐产业、中国国产大模型调用份额破八成而工具大批关停，这两条把「能力跳级」从实验室推到了产业出清现场。下面 31 个节点按时间列在总览表里作索引，正文按这条张力叙事，不逐条复述；库内不少节点只有摘要或节选，材料薄处我会明说，不拿标题当全文。

## 时间线总览

| 日期 | 节点 | 一句话进展 |
| --- | --- | --- |
| 2026-12-17 | 10张图表看2026年 AI 发生了哪些变化 | MIT 科技评论：规模扩张承压、权力集中、反弹加速 |
| 2026-12-17 | 开放模型今年迎来高光时刻：你需要了解的一切 | Ars Technica：开放权重模型以零头成本逼近闭源前沿 |
| 2026-12-17 | 2026 年，艺术家们让我们对创意工具有了哪些认识 | Google 博客：电影人、音乐家等谈创意工具需求（库内仅摘要） |
| 2026-12-17 | 2026 年 AI 软件开发五大趋势 | Latent Space：智能体框架接管编码苦活，token 成本失控后被收紧 |
| 2026-12-18 | 对 2027 年的 7 个预测 | Platformer：数学难题被解、软件工程门槛塌陷、入门级岗位收缩 |
| 2026-12-19 | Google 2026 年度回顾：智能体时代的研究突破 | Google 博客年度回顾（库内仅摘要与题图） |
| 2026-12-19 | 2026 年 ACX 调查结果 | Astral Codex Ten：4579 人调查，59% 读者至少每天用 AI |
| 2026-12-22 | 零一万物推出万策企业AI操作系统，李开复2027年七大AI趋势判断来了 | 李开复：企业淘汰赛、常驻智能体、AI 研发 AI |
| 2026-12-24 | 🔮 2027年的指数鸿沟 | Exponential View：技术指数加速，制度线性爬行 |
| 2026-12-24 | 从 KOSPI 大涨到 K-pop AI：这项技术如何在 2026 年重塑韩国 | CNBC：AI 热潮改写韩国芯片薪酬、教育与流行文化（库内仅摘要） |
| 2026-12-24 | 2026年最好的科技产品，并非厂商想让我买的那些 | Ars Technica：企业客户优先，爱好者被价格挤出 |
| 2026-12-25 | 为什么科技今年让我们感觉快要疯了 | TechCrunch：AI 在线下无处不在，怪诞感上升（库内仅摘要） |
| 2026-12-25 | 从全球首个青少年社交媒体禁令到 AI 驱动的网络攻击，澳大利亚在科技动荡中迎接 2027 年 | 卫报：澳大利亚禁令被规避，年末 AI 网络攻击成主导议题 |
| 2026-12-27 | 🔮 塑造我们 2026 年的那些阅读 | Exponential View 从 160 篇读物选出三大主题 |
| 2026-12-28 | 2026 年 12 笔标志性市场交易：伊朗战争押注、AI 财富与 Polymarket 利润 | Bloomberg：动荡之年的 12 笔交易（库内仅摘要） |
| 2026-12-28 | AI 击碎我们对文字世界信任的这一年 | The Verge：AI 写作无处不在，出版与文学奖信任动摇 |
| 2026-12-28 | 2026 年，AI 彻底改变了安全领域 | Ars Technica：AI 被黑、用 AI 找漏洞、用 AI 发动攻击 |
| 2026-12-28 | 2026 年的 AI 媒体：AI 娱乐与互动世界的崛起 | Latent Space：AI 微短剧占付费榜 18/20，生成式媒体成独立产业 |
| 2026-12-29 | 从 AI 豪赌到石油冲击：六张图看动荡的 2026 年 | CNBC：股市、AI 交易、石油与货币政策共同考验风险偏好 |
| 2026-12-29 | 当 OpenAI 推出你路线图上的产品：2027 年 AI 创始人应汲取的 5 个教训 | TechCrunch：大厂进军新市场，创始人如何自保（库内仅摘要） |
| 2026-12-29 | 2027 年 AI 带给劳动者的“礼物”，可能是更多需要修补的安全漏洞 | TechCrunch：初级程序员受挤压，安全修补需求上升（库内仅摘要） |
| 2026-12-29 | 大模型走过2026年：国产份额破八成，使用成本是怎么卷下来的？ | 钛媒体：国产调用占比 88.9%，7900 款工具中 1700 多款关停 |
| 2026-12-29 | 2026 年我们的 60 项重大发布 | Google Blog 按月梳理 60 项 AI 发布（库内仅摘要与题图） |
| 2026-12-29 | 我们在 2026 年 12 月发布的最新 AI 动态 | Google Blog 12 月 AI 更新汇总（库内仅摘要与题图） |
| 2026-12-29 | 2027 年，AI 使用成本将下降，构建成本却将上升 | TechCrunch：智能更便宜、基础设施整合、前沿定价权承压（库内仅摘要） |
| 2026-12-30 | 2026 年 Interconnects 年度回顾 | 作者离开 Ai2 转向 Trillium Labs，全年 73 篇、380 万浏览 |
| 2026-12-30 | 我们深挖、我们追问、我们发表：我们 2026 年最喜欢的独家报道 | TechCrunch 年度独家报道清单（库内仅摘要） |
| 2026-12-30 | 🔮 2027 年 AI 经济值得关注什么 | Exponential View（库内仅标题与链接，无正文） |
| 2026-12-30 | [AINews] AI Engineer 欧洲站：2027 年的主要主题 | Latent Space：成果引擎与可验证系统成 2027 主题 |
| 2026-12-30 | 这一年，AI 攻破了一切 | The Verge：4 月起 AI 安全事件月月甚至周周披露（库内仅摘要） |
| 2026-12-31 | 编码智能体、自动化与 Git 内部原理：2026 年热门博客文章 | GitHub Blog：多智能体协作的分离、审查与推送问题 |

---

## 一、能力跳了一级，成本账紧跟着来

先看能力这一面，证据密度最高的是软件与科学。Latent Space 的年度盘点给了一条清晰的演进线：2023 年给大模型写提示词，2024 年用 Cursor、Windsurf 这类 AI 编程工具，2025 年在终端里做智能体式开发，2026 年 Claude Code、Codex 等智能体运行框架接管了编码的后台苦活，AI 工程师的注意力转向规划、代码审查和评测；「软件工厂」让单个开发者同时控制多个智能体，有人甚至尝试从零重建 SaaS 产品（Latent Space[原文](https://latent.space/p/top-5-ai-dev-trends-2026/)）。Platformer 的年终专栏把同一变化说得更陡：软件工程一年前还是高技术专家的领地，如今任何能在输入框里打字的人都能涉足；同一年，OpenAI 宣称解决 Navier-Stokes 千禧年大奖难题，Anthropic 的数学家发表黎曼猜想证明，Anthropic 又发布一组 AI 生成的生物学「猜想」，作者借 Demis Hassabis 5 月在 Google I/O 的话——「我们当时正站在奇点的山麓」——来定义这一年（Platformer[原文](https://www.platformer.news/7-predictions-for-2027/)）。Exponential View 从全年 160 篇读物里选出的第一个主题也是「超级智能可能变成什么」，并指出年初大家谈 AGI、年末谈超级智能，AGI 这个词本身已因指代不同里程碑而近乎失效（Exponential View[原文](https://www.exponentialview.co/p/key-reads-2026)）。

但能力叙事在同一批材料里立刻被成本叙事截住。Latent Space 紧接着写道，智能体自主性带来了 token-maxxing（疯狂消耗 token），各公司下半年开始控制 AI 成本，尽管每位工程师的净支出仍在攀升。Ars Technica 的开放模型盘点是同一枚硬币的另一面：2026 年许多公司大规模使用 Anthropic、OpenAI 强大但昂贵的专有模型做智能体工作流，年中意识到包括 token 成本在内的账算不过来；与此同时，以中国前沿实验室为代表的开放权重模型交出仅略逊于闭源领先者的基准成绩，推理成本却往往只有零头，企业开始试点开放模型，「什么算开源」的争论随之意识形态化（Ars Technica[原文](https://arstechnica.com/ai/2026/12/open-models-had-a-moment-this-year-heres-what-you-need-to-know-about-them/)）。MIT 科技评论的 10 图回顾把压力推到更底层：靠做大模型进步的规模扩张（scaling）正承压，新数据稀缺、芯片贵得惊人，模型已吃掉大部分高质量数据，公司转向 AI 生成的合成数据，训练算力自 2020 年以来每年增长五倍（MIT 科技评论[原文](https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/)；注：库内该条目的主链接指向同日《The Download》简报版，图表原文链接见文末来源说明）。

新增节点把「智能体接管编码」推进了一步：问题从单个智能体能写多少代码，变成多个智能体在同一代码库里如何分工。GitHub Blog 的年度热门文章回顾开篇就问：如何保持变更彼此分离、谁来检查工作、所有人同时推送时会发生什么；读者最关心的是智能体如何记住学到的东西、何时征求第二意见，以及回归 Git 基础（GitHub Blog[原文](https://blog.github.com/ai-and-ml/generative-ai/coding-agents-automation-and-git-under-the-hood-top-blog-posts-of-2026/)；库内为节选）。Latent Space 的 AINews 季度汇总则给 2027 年定了两个主题词：「成果引擎」——智能体的下一阶段是对成果负责而非只对任务负责；「可验证系统」——软件验证与面向工程师的 Lean 今年才出现首批演讲，而 AI 已在以每月一个的速度解决千禧年大奖难题（Latent Space[原文](https://latent.space/p/ainews-gemini-4-breach/)；库内为节选）。我的推断是，这正是原判断的工程版修正：修补不只是补漏洞，而是把「负责」做进系统——成果归属与可验证性。

能力跳级也不只在代码与数学。Latent Space 的 AI 媒体回顾称，2026 年一首走红歌曲由 AI 生成，到第三季度付费微短剧应用播放量最高的 20 部作品中有 18 部是 AI 生成的，据报道 Netflix 花 5.87 亿美元收购一家 AI 电影制作初创公司，生成式媒体正成为独立娱乐产业；短形式、系列化、混编驱动是适合 AI 的形态，图像与视频模型还在向互动世界模拟、空间智能和机器人扩展（Latent Space[原文](https://latent.space/p/ai-media-2026/)）。这条与 The Verge 的文字信任危机正好对照：同一批生成能力，在娱乐市场是产业，在出版与评奖是信任事故——差别不在技术，在制度靠什么运转。

Google 的两篇自家回顾是这一章里最薄的材料：年度回顾只有一句「改变了人们工作、创作和解决问题的方式」加题图（Google Blog[原文](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)），艺术家创意工具那篇只有摘要说电影人、音乐家、设计师和策展人展示了对创意工具的需求、共 4 点启示（Google Blog[原文](https://blog.google/innovation-and-ai/technology/ai/ai-creativity-artists-lessons-2026/)）。它们能证明的只是大厂年终叙事的口径——智能体时代、创意工具——不能当作能力证据。新增的两篇 Google 汇总同样薄：按月梳理 60 项重大 AI 发布（包括 Gemini 4、Gemini Omni、Pixel 11）与 12 月 AI 动态，库内都只有一句摘要加题图（Google Blog[原文](https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/)；Google Blog[原文](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)）。独立声音一侧，Interconnects 作者的年度回顾记录了自己的转型：离开打造 Olmo 模型的 Ai2、10 月推出 Trillium Labs，从 3 月得知要离开到推出新事业用了近 7 个月；全年写了 73 篇（去年 80 篇）、380 万页面浏览（Interconnects[原文](https://www.interconnects.ai/p/2026-interconnects-year-in-review)；库内为节选）。它能证明的有限，但提示开放模型阵营的人事也在重组，「影响力」与流量指标并不一致。我的推断是，把这几条并读，2026 年能力侧的真实图景是：**前沿在科学和编码上继续陡峭，但每一次陡峭都附带一张成本发票，发票催生了开放模型的市场，也让「用得起」第一次和「做得到」同等重要。**

![Google 2026 年度回顾题图](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/EOY_Wrap_up_hero.max-600x600.format-webp.webp)

*图片来源：Google Blog [原文](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)*

![Google 2026 年 60 项重大发布题图](https://storage.googleapis.com/gweb-uniblog-publish-prod/images/00-hero-2026-static-no-months.max-600x600.format-webp.webp)

*图片来源：Google Blog [原文](https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/)*

## 二、信任在三处破裂：安全、文字、治理

如果说成本是经济账，信任就是制度账，而且在三个互不相干的领域同时破裂。

第一处是安全。Ars Technica 的年终安全回顾开篇就说，2026 年最大的安全新闻几乎都被 AI 主导：有时 AI 本身被黑，有时 AI 系统协助发现了原本不可能发现的漏洞，有时它帮助发动速度前所未有的攻击，而 AI 在安全领域的作用也被炒作到前所未有的程度；文中举的典型是 Meta 权限极高的智能体助手 Muse，在扎克伯格宣称其「从设计之初就注重隐私和安全」后没几天，研究人员 Patrick Wardle 就发现零日漏洞，已安装应用和终端命令可完全控制该智能体（Ars Technica[原文](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/)）。MIT 科技评论的回顾从另一侧印证：AI 被用于在全球发动大规模网络攻击，同时权力继续集中在少数国家和公司手中、公众对治理几乎没有发言权，反弹浪潮因此加速。卫报的澳大利亚年终盘点则给了一个国家尺度的样本：2025 年 12 月实施 16 岁以下社交媒体禁令后，澳大利亚赢得敢向大科技叫板的声誉，但 2026 年初就发现许多青少年在规避禁令，年末 AI 驱动的网络攻击成为主导议题，数据中心、智能眼镜和青少年规避禁令让政府一整年不敢松懈（卫报世界[原文](https://www.theguardian.com/australia-news/2026/dec/26/from-world-first-teen-social-media-ban-to-ai-fuelled-cyber-attacks-australia-faces-2027-in-tech-turmoil)；注：库内该条目的 storyline_id 字段标为 90，与本故事线 id 60 不一致，此处按故事线节点清单收录，字段错位保留待库内修正）。

The Verge 的安全年终回顾与 Ars Technica 互相印证，且把节奏说得更密：2026 年是 AI 安全灾难频发的一年，从 4 月起 AI 网络安全事件接连不断，几乎每个月、甚至每周都有新的头条或披露（The Verge[原文](https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic)；库内仅摘要，具体事件清单无从得知）。

第二处是文字。The Verge 的年终文章标题直接下判断——这是 AI 击碎我们对文字世界信任的一年：AI 写作出现在同人小说网站、各大报纸观点版、没人听说过的小型文学期刊和熟悉的杂志上；出版商在下架作者被可信指控使用 AI 的书籍，文学奖颁给了很可能由大语言模型生成或辅助写成的故事（The Verge[原文](https://www.theverge.com/tech/1062023/pangram-ai-writing-2026)）。库内只有这段摘要，没有检测工具准确率或具体案例细节，所以能下的结论限于现象层：**当生成成本趋近于零，文字作为「有人为此负责」的信号贬值，出版和评奖这类靠信任运转的制度被迫先自证清白。** 这与安全那一章其实是同一结构——智能体权限越高，零日漏洞的代价越大；文本产量越高，署名的证明力越低。

第三处是企业治理，而且数据自相矛盾得很有信息量。零一万物发布企业 AI 操作系统万策的报道里引了三组数字：麦肯锡面向个人的调研显示 80% 的个人认为生产率因 AI 显著提升；NBER 10 月调研却显示 83% 的受访高管认为 ChatGPT 出现三年多来企业 AI 未对劳动生产率产生正向影响；IBM 6 月调研中 77% 的受访者、尤其是技术高管认为企业 AI 落地已远超可治理能力范围（Zhidx[原文](https://zhidx.com/p/622710.html)）。个人体感与组织账本背离，正是「能力跳级、吸收滞后」的企业版。Exponential View 给这种滞后起了名字——指数鸿沟：技术指数加速，而制度、政治、公司、学校是线性机构，速度差拉出对技术的愤怒与兴奋、对工作的恐惧和经济正在变化的感受；作者甚至以「AI 帮助数学家证明重大难题当天市场却下跌」的反差开场，预言 2027 年是技术、市场与政治的对决之年（Exponential View[原文](https://www.exponentialview.co/p/the-exponential-gap-in-2027)）。ACX 调查提供了一个微观注脚：4579 名受访者中 59% 至少每天使用 AI（Astral Codex Ten[原文](https://www.astralcodexten.com/p/acx-survey-results-2026)）——使用已经日常化，治理却没有跟上日常化的速度。我的推断是，这三处破裂不是三件坏事，而是同一件事：**AI 把「生产」——代码、文本、攻击、决策——的边际成本打下来之后，原来靠生产稀缺性维持的信任机制全部需要重建，而重建的速度是线性的。**

## 三、钱和工作被重新定价

市场那一章，材料以摘要为主，结论要收着下。CNBC 的六图回顾说，创纪录的股市上涨、动荡的 AI 交易、石油供应中断和货币政策转向共同塑造了考验投资者风险偏好的 2026 年（CNBC 头条[原文](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html)）；Bloomberg 的 12 笔标志性交易把伊朗战争押注、AI 财富与 Polymarket 利润并列为动荡之年的注脚（Bloomberg Markets[原文](https://www.bloomberg.com/news/features/2026-12-27/12-defining-market-trades-of-2026-iran-war-bets-ai-riches-polymarket-profit)）。两条都只有摘要，能确认的只是叙事框架：AI 交易与油价冲击、地缘押注被放进同一张年度风险表，AI 已经从科技板块变量变成宏观变量。韩国是这张表的国家样本：CNBC 摘要说 AI 热潮改变了芯片工人的薪酬、吸引学生攻读半导体学位，并把 AI 带入公共服务和流行文化，KOSPI 大涨与 K-pop AI 并列标题（CNBC 头条[原文](https://www.cnbc.com/2026/12/24/south-korea-ai-boom-2026.html)）。

中国市场的新增节点把「重新定价」量化了。钛媒体引月狐数据《2026 中国 AI 行业年度洞察》：截至 12 月初国内 API 全年总调用量突破 3000T，11 月国产大模型在 Top10 模型中的调用占比达 88.9%，10 月国内 AI 全景活跃用户超过 7.5 亿；另一面，截至 11 月累计出现过 7900 多款 AI 工具，其中 1700 多款彻底关停、占比超过两成、平均存活不到 12 个月，仅 10 月就有 130 多款退出，CharacterAI 与 Notion Mail 也在年内关停；一级市场 11 月 206 家 AI 企业获投、总额 188 亿元，远低于 5 月 4826.61 亿元的高点（钛媒体[原文](https://www.tmtpost.com/8255757.html)）。我的推断是，这是成本账的产业版：调用量与国产份额涨到高位的同时，产品与资本在出清——「用得起」普及之后，活不下去的是没有真实场景的产品。TechCrunch 的 2027 年预测摘要与此同向：投资者和创始人预测智能成本下降、基础设施整合、前沿实验室定价权承压（TechCrunch[原文](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/)；库内仅摘要）。使用端降价与构建端涨价并存，意味着利润向能整合基础设施、能算清单位成本的一方集中。

消费端则在为企业端的繁荣付账。Ars Technica 的作者回望 2026 年说，爱好者和 PC 发烧友被价格挤出自己的爱好，市场更关心企业客户需求，多数新产品功能有趣但价格不值，测过的 Surface Laptop Ultra 要 4300 美元，「今年这点好处实在不值得花这么多钱」（Ars Technica[原文](https://arstechnica.com/gadgets/2026/12/what-2026-taught-me-about-doing-more-with-less/)）。TechCrunch 的年终感慨只有一句摘要：科技行业的怪诞一年比一年不有趣，尤其当 AI 在线下变得越来越无处不在（TechCrunch[原文](https://techcrunch.com/2026/12/24/why-tech-made-us-feel-insane-this-year/)）。把这两条和韩国、市场两条并读，我的推断是：**2026 年 AI 的收益分配明显倾斜——芯片与算力链条上的工资、股价和学位在涨，普通消费者面对的是涨价和无处不在的 AI 功能，企业客户的需求压过了个人用户的钱包。** 这也是 MIT 科技评论所说「反弹加速」的物质基础，反弹不只是观念问题。

工作这一面，证据指向「挤压而非末日」。Platformer 写道，备受担忧的自动化失业潮尚未到来，但收缩的早期迹象已出现，尤其在入门级岗位；TechCrunch 的展望摘要说 AI 尚未带来就业末日，但正在挤压初级程序员的生存空间，同时创造建筑方面的工作，并可能增加对抵御网络威胁人员的需求（TechCrunch[原文](https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/)）。两条独立来源指向同一结构：被压缩的是职业阶梯的第一级——初级程序员、入门级岗位——而新增需求出现在修补与建设上。这与第一章智能体接管编码苦活是同一件事的两面：苦活正是新人练手的活。

## 四、2027 年展望：几乎全是修补

把展望类节点单独抽出来看，它们的共同点惊人地一致：没有一篇在展望「更大的模型」，都在展望「收拾局面」。

对劳动者，TechCrunch 的标题把话说穿：2027 年 AI 带给劳动者的「礼物」，可能是更多需要修补的安全漏洞——安全从成本中心变成就业来源。对创业者，TechCrunch 另一篇摘要说，随着 OpenAI 和 Anthropic 进军新市场，一名风险投资人和两名科技高管为 AI 创始人总结了五点经验，主题就是当大厂推出你路线图上的产品时如何保持竞争力（TechCrunch[原文](https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/)）；库内只有摘要，五点经验的具体内容无从得知，但问题本身说明平台吞噬已是创始人的默认假设。对企业，李开复的七大判断把修补说成淘汰赛：AI 转型势在必行并开启大规模企业淘汰赛，常驻智能体 7×24 小时在岗、部分领先企业 AI 员工数量开始超过人类员工，Token 消耗背后 Loop 经济学崛起，人机共享记忆让组织经验成为核心资产，AI 研发 AI、全面递归自我改进走进企业，中国「世界工厂」迎来物理 AI 规模化复制拐点，中国主权 AI 模式走向全球共建（Zhidx[原文](https://zhidx.com/p/622710.html)）。对制度，Exponential View 的「指数鸿沟」预言 2027 年技术、市场与政治正面对决；其年度阅读清单的第三个主题——拥有充裕智能对个人与社会的代价——与第二个主题「技术与实验室本身的青春期」一起，等于给 2027 年定了调：青春期的实验室、成年的代价。

新增展望里有两条材料太薄，只能登记不能引用观点：Exponential View 的「2027 年 AI 经济值得关注什么」库内只有标题与链接、无正文（Exponential View[原文](https://www.exponentialview.co/p/ai-economy-2027)）；TechCrunch 的年度独家报道清单库内只有一句摘要，说清单涵盖网络安全与国防、AI、电动车与自动驾驶、风险投资和气候科技（TechCrunch[原文](https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/)）。它们至多说明编辑部把 AI 与安全并列为年度议程，不能当作展望证据。真正推进判断的是 AINews 的「成果引擎 / 可验证系统」与 GitHub 的多智能体协作问题：修补的方向从口号变成了工程议程。

我的推断是，这批展望的收敛本身就是信号：**当所有人都在谈修补、防吞噬、淘汰赛和鸿沟，说明行业共识已经从「能力竞赛」切换到「吸收竞赛」——谁先把安全、成本、治理和信任补上，谁才有资格继续用这一级能力。** 需要提醒的是，展望类材料天然带立场：李开复在发布自家企业 AI 操作系统时谈企业淘汰赛，TechCrunch 的创始人经验来自投资人与高管，Exponential View 的鸿沟框架是作者五年前提出的自家概念。它们适合当「局中人如何下注」的证据，不适合当事实。

## 目前走到哪一步

截至 2026-12-31 的最新节点，我的判断是：**这条线走到了「能力已被证明、吸收远未完成」的阶段。** 能力侧，数学与科学难题被 AI 攻克或宣称攻克、智能体框架重写了软件开发、开放模型把前沿能力的价格打到零头；吸收侧，安全上 AI 同时是攻击面、武器和盾牌，文字信任被生成洪流冲垮一角，企业里个人生产率体感与组织生产率账本背离，市场把 AI 交易与油价冲击放进同一张风险表，中国市场则在国产份额破八成的同时出清两成工具。新增节点修正了原判断的表述：2027 年的关键词不是笼统的「修补」，而是成果归属、可验证性，以及使用降价与构建涨价之间的利润再分配。信号在收敛处——多家独立来源对「挤压入门级、修补需求上升、成本反噬」给出一致描述；噪音在口号处——大厂年度回顾的摘要、没有细节的「奇点山麓」，以及只有标题和摘要、无法核验的展望清单。

接下来值得盯的变量，我列五个，都是现有节点悬而未决、且能被事实回答的：

1. **安全修补的规模**：2027 年 AI 相关漏洞与攻击是否如 TechCrunch 与 Ars Technica 所料继续主导安全议程，智能体权限治理会不会出现强制标准。
2. **文字信任的重建方式**：出版与文学奖是走向检测、披露还是溯源，The Verge 摘要之外的具体制度选择。
3. **企业生产率账本**：NBER 式的「无正向影响」与麦肯锡式的个人体感，哪一个先被下一轮数据修正；常驻智能体数量超过人类员工的企业是否真的出现。
4. **开放与闭源的成本战**：开放权重模型的价格优势能否持续，token 成本控制会不会反过来限制智能体自主性。
5. **入门级岗位的阶梯**：初级程序员与入门级岗位的收缩是暂时挤压还是阶梯断裂，安全修补等新增需求能否接住被挤出的人。
6. **成果引擎与可验证系统是否落地**：多智能体协作的分离、审查、推送问题有没有标准解法，「对成果负责」是工程实践还是新一轮口号；AI 媒体的产业化会不会把文字信任危机复制到影视与音乐的署名制度里。

年终回顾的通病是把一年写成命运。这批材料克制的地方在于，它们大多没有宣布结局：安全那篇说炒作与真实并存，Platformer 说失业潮未到但收缩已现，Exponential View 说鸿沟还在拉宽。2026 年留下的不是答案，是一张清单——漏洞要补、信任要重建、账要算平。2027 年值得看的，正是这张清单被划掉的速度。

---

## 来源

说明：共 31 个节点、31 条来源（原 20 条编号不变，新增 11 条续编 21–31）。TechCrunch 与 Google 的若干条目在库内各有两个来源名（TechCrunch / TechCrunch AI、Google Blog / Google AI 博客）指向同一链接，按一个节点计一条。MIT 科技评论条目库内主链接为同日《The Download》简报版，下表同时列出图表原文链接；卫报条目库内 storyline_id 字段为 90，与本故事线不一致，保留标注。

1. 2026-12-17 · 10张图表看2026年 AI 发生了哪些变化 —— MIT 科技评论 [原文](https://www.technologyreview.com/2026/12/17/1153367/charts-ai-2026/)（库内主链接为简报版 https://www.technologyreview.com/2026/12/17/1153824/the-download-ai-2026-charts-china-rare-earths/）
2. 2026-12-17 · 开放模型今年迎来高光时刻：你需要了解的一切 —— Ars Technica [原文](https://arstechnica.com/ai/2026/12/open-models-had-a-moment-this-year-heres-what-you-need-to-know-about-them/)
3. 2026-12-17 · 2026 年，艺术家们让我们对创意工具有了哪些认识 —— Google Blog [原文](https://blog.google/innovation-and-ai/technology/ai/ai-creativity-artists-lessons-2026/)
4. 2026-12-17 · 2026 年 AI 软件开发五大趋势 —— Latent Space [原文](https://latent.space/p/top-5-ai-dev-trends-2026/)
5. 2026-12-18 · 对 2027 年的 7 个预测 —— Platformer [原文](https://www.platformer.news/7-predictions-for-2027/)
6. 2026-12-19 · Google 2026 年度回顾：智能体时代的研究突破 —— Google Blog [原文](https://blog.google/innovation-and-ai/technology/ai/2026-google-year-in-review/)
7. 2026-12-19 · 2026 年 ACX 调查结果 —— Astral Codex Ten [原文](https://www.astralcodexten.com/p/acx-survey-results-2026)
8. 2026-12-22 · 零一万物推出万策企业AI操作系统，李开复2027年七大AI趋势判断来了 —— Zhidx [原文](https://zhidx.com/p/622710.html)
9. 2026-12-24 · 🔮 2027年的指数鸿沟 —— Exponential View [原文](https://www.exponentialview.co/p/the-exponential-gap-in-2027)
10. 2026-12-24 · 从 KOSPI 大涨到 K-pop AI：这项技术如何在 2026 年重塑韩国 —— CNBC 头条 [原文](https://www.cnbc.com/2026/12/24/south-korea-ai-boom-2026.html)
11. 2026-12-24 · 2026年最好的科技产品，并非厂商想让我买的那些 —— Ars Technica [原文](https://arstechnica.com/gadgets/2026/12/what-2026-taught-me-about-doing-more-with-less/)
12. 2026-12-25 · 为什么科技今年让我们感觉快要疯了 —— TechCrunch [原文](https://techcrunch.com/2026/12/24/why-tech-made-us-feel-insane-this-year/)
13. 2026-12-25 · 从全球首个青少年社交媒体禁令到 AI 驱动的网络攻击，澳大利亚在科技动荡中迎接 2027 年 —— 卫报世界 [原文](https://www.theguardian.com/australia-news/2026/dec/26/from-world-first-teen-social-media-ban-to-ai-fuelled-cyber-attacks-australia-faces-2027-in-tech-turmoil)
14. 2026-12-27 · 🔮 塑造我们 2026 年的那些阅读 —— Exponential View [原文](https://www.exponentialview.co/p/key-reads-2026)
15. 2026-12-28 · 2026 年 12 笔标志性市场交易：伊朗战争押注、AI 财富与 Polymarket 利润 —— Bloomberg Markets [原文](https://www.bloomberg.com/news/features/2026-12-27/12-defining-market-trades-of-2026-iran-war-bets-ai-riches-polymarket-profit)
16. 2026-12-28 · AI 击碎我们对文字世界信任的这一年 —— The Verge [原文](https://www.theverge.com/tech/1062023/pangram-ai-writing-2026)
17. 2026-12-28 · 2026 年，AI 彻底改变了安全领域 —— Ars Technica [原文](https://arstechnica.com/security/2026/12/2026-was-the-year-that-ai-changed-security-forever/)
18. 2026-12-29 · 从 AI 豪赌到石油冲击：六张图看动荡的 2026 年 —— CNBC 头条 [原文](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html)
19. 2026-12-29 · 当 OpenAI 推出你路线图上的产品：2027 年 AI 创始人应汲取的 5 个教训 —— TechCrunch [原文](https://techcrunch.com/2026/12/28/when-openai-ships-your-roadmap-5-lessons-for-ai-founders-in-2027/)
20. 2026-12-29 · 2027 年 AI 带给劳动者的“礼物”，可能是更多需要修补的安全漏洞 —— TechCrunch [原文](https://techcrunch.com/2026/12/28/ais-gift-to-workers-in-2027-could-be-more-security-holes-to-patch/)
21. 2026-12-28 · 2026 年的 AI 媒体：AI 娱乐与互动世界的崛起 —— Latent Space [原文](https://latent.space/p/ai-media-2026/)
22. 2026-12-29 · 大模型走过2026年：国产份额破八成，使用成本是怎么卷下来的？ —— 钛媒体 [原文](https://www.tmtpost.com/8255757.html)
23. 2026-12-29 · 2026 年我们的 60 项重大发布 —— Google Blog [原文](https://blog.google/innovation-and-ai/technology/ai/google-announcements-recap-2026/)
24. 2026-12-29 · 我们在 2026 年 12 月发布的最新 AI 动态 —— Google Blog [原文](https://blog.google/innovation-and-ai/technology/ai/google-ai-updates-december-2026/)
25. 2026-12-29 · 2027 年，AI 使用成本将下降，构建成本却将上升 —— TechCrunch [原文](https://techcrunch.com/2026/12/29/ai-will-get-cheaper-to-use-and-pricier-to-build-in-2027/)
26. 2026-12-30 · 2026 年 Interconnects 年度回顾 —— Interconnects [原文](https://www.interconnects.ai/p/2026-interconnects-year-in-review)
27. 2026-12-30 · 我们深挖、我们追问、我们发表：我们 2026 年最喜欢的独家报道 —— TechCrunch [原文](https://techcrunch.com/2026/12/29/we-dug-we-pestered-we-published-our-favorite-scoops-of-2026/)
28. 2026-12-30 · 🔮 2027 年 AI 经济值得关注什么 —— Exponential View [原文](https://www.exponentialview.co/p/ai-economy-2027)（库内仅标题与链接）
29. 2026-12-30 · [AINews] AI Engineer 欧洲站：2027 年的主要主题 —— Latent Space [原文](https://latent.space/p/ainews-gemini-4-breach/)
30. 2026-12-30 · 这一年，AI 攻破了一切 —— The Verge [原文](https://www.theverge.com/ai-artificial-intelligence/1061417/ai-security-hugging-face-openai-anthropic)
31. 2026-12-31 · 编码智能体、自动化与 Git 内部原理：2026 年热门博客文章 —— GitHub Blog [原文](https://blog.github.com/ai-and-ml/generative-ai/coding-agents-automation-and-git-under-the-hood-top-blog-posts-of-2026/)
