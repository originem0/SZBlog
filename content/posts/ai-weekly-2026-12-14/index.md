---
date: "2026-12-20T12:00:00+08:00"
draft: false
title: "AI 资讯周报 · 第 4 期（12月14日–12月20日）"
tags: ["AI资讯周报"]
---

这一周真正值得记下的，不是又发布了几个模型，而是竞争的计分方式变了：**AI 不再只比谁答得对，而是比谁能在场、能及时开口、能把事办完；与此同时，生成变得越便宜，筛选、删减和关掉它的能力就越贵。** 前半句是本周大厂动作的共同方向，后半句是它们共同撞上的墙——学校要能关掉搜索里的 AI，科研机构要花大钱验证 AI 批量生成的线索，普通人甚至开始考虑打印银行对账单。能力往前冲，边界往回拉，张力就在这里。

## 本周要点

| 主题 | 判断 |
|---|---|
| 智能体办事 | 瓶颈已从「会不会」变成「够不够快、时机对不对」：实时电脑操控提速 **10–26 倍**，全双工视频让 AI 边看边判断何时开口 |
| 模型迭代 | 换代周期压缩到一个月量级，竞争点从分数转向同等能力下少耗多少 token |
| 生成与筛选 | AI 一次生成 **230 万条**科研线索，人工精选后只剩 **270 条**——生成不再稀缺，验证才是 |
| 边界 | 「关不掉」不再是可接受的答案：**10 亿美元**和解后，学校可以关闭搜索中的 AI |
| 工具与噪音 | Datasette 生态的密集小更新是真实的工具信号；混入榜单的政治与节目类条目是噪音，不该与 AI 进展等量齐观 |

## 一、从截图到在场：办事拼的是延迟和时机

过去对电脑操控的批评集中在「太慢」，根源是工作方式：旧流程要先请求一张截图、发给模型、执行一个动作，再请求下一张截图确认——AI 看到的永远是过期屏幕。OpenAI 的 Mac 版 Skydive 换了做法：整个桌面以实时视频流入模型，用户的声音直接以音频 token 进入，模型行动的同时持续观察。按 OpenAI 的计时，模型看到屏幕变化并做出点击响应的速度，Default 模式下快 17 倍，最高快 26 倍（The Verge · [原文](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use)）。

细节比倍数重要：用户说「再往前一点……就那儿」时，双方看到的已是变化后的屏幕。这意味着协作从「发指令、等结果」变成了「一起看着同一块屏幕说话」——智能体的可用性门槛，本质上是延迟问题：慢到要等截图，它是工具；快到跟上对话，它才开始像搭档。

语音侧同理。GPT-Live-1.2 原生支持全双工视频：同时接收语音与摄像头或共享屏幕的视频帧，边听边看，判断何时开口，复杂推理交给前沿模型——可指导拼宜家家具、练瑜伽时提醒动作变形、陪用户摸索陌生软件。它在 ProactiveVideoQA 上得 52.3%，AV-SpeakerBench 准确率 80%，明显高于 Gemini Live Duplex 1 的 54.4%；API 新增 speech_eagerness 参数，调整 AI 主动接话的积极程度（OpenAI News · [原文](https://openai.com/index/introducing-gpt-live-1-2)）。

值得注意的是这个参数：它把「AI 何时该说话」从能力问题变成了可调的产品参数——主动是体贴还是打扰，要按场景调。这也是它「剧透」首款硬件交互的原因：不是唤醒词加问答，而是一个持续在场、自己判断时机的存在。局限也直白：仍可能漏掉快速动作、看错小字、误判进度。在场感越强，误判代价越显眼——自信指错步骤的「搭档」比答错的聊天框更快失去信任。

Google 补上另一块：重新设计的 Gemini 智能体定位为能直接替用户办事的助手，可代为购物、致电商家，主动管理日程和收件箱，目标是更好地对标 Muse 和 Dots（Ars Technica · [原文](https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/)）。

三条并看：Skydive 解决「看得见、跟得上」，GPT-Live-1.2 解决「听得懂、时机对」，Gemini 智能体解决「能代办、能主动」。**拼的都不是智商，而是临场感。** 这意味着 AI 进入的不再是离散任务，而是工作流本身；「主动管理」尤其值得多看一眼——被动响应的工具再强也只是工具，主动安排的助手开始分享决定权。

## 二、生成变便宜，筛选变贵

先看模型侧。Gemini Helium 作为新的轻量级选择，将逐步取代仅一个月前发布的 Gemini 4 Hydrogen：消耗更少 token、能力适度提升、定价不变；Artificial Analysis Intelligence Index 得 55 分，比 Hydrogen 高 5 分，编码速度最高可达两倍；high 模式输出相当于 Hydrogen 的 xhigh，却消耗更少 token（Ars Technica · [原文](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/)）。

一个月换一代，分数只涨 5 分，卖点却是「同样的活儿少烧 token」。这意味着竞争正从能力竞赛滑向成本竞赛：能力差距收窄时，用户真正感知到的是配额和账单。代价是，基于具体模型调优的工作流与习惯，保质期都被压缩。

科研侧把同一逻辑推到极端。Claude Conjectures 试图把 AI 生成数学证明的路子搬到生物学，最高投入 1 亿美元验证假设。其论文描述了一场 11 周、跨公开基因组和蛋白质数据的行动：Claude 智能体生成约 230 万条独特研究线索，331,000 条被标记为有前景并由其他智能体调查，60,000 条发布到论坛供人类审查；科学家讨论了约 2,000 条，17 位科学家审查了排名靠前的 690 条；最终人工精选 270 条猜想，约占原始线索的 0.012%（Google Blog · [原文](https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/)）。

230 万到 270，每层筛选还要再投入算力和科学家时间，最后预备最高 1 亿美元验证。**AI 把「提出假设」的成本压到接近于零，瓶颈于是后移：判断哪条值得验证、以及验证本身，成了最贵的部分。** 评价这类项目不能只看生成多少，要看漏斗每层花了谁的时间。对写作出版同理：初稿可批量生成，编辑的判断反而升值。

设计领域已先感受到这种反转。Hang Xu 的观察：以往从简单 MVP 逐步构建到大型复杂产品，AI 设计工具却一开始就宽泛而复杂，于是设计师的工作反过来了——不再决定构建什么，而是把生成结果缩减下来，决定移除哪些功能。配图以一排排卡通车辆对比瀑布、敏捷与 AI 三种方法，最终都收敛到同一辆朴素的粉色轿车（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/hang-xu/)）。

![对比瀑布模型、敏捷开发与 AI 三种软件开发方法的梗图](https://static.simonwillison.net/static/2026-12-17/IMG_0670.webp)

*图片来源：Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/hang-xu/)*

梗图说中了结构变化：终点相同，路径相反——传统是「从少到多、逐步加」，AI 是「先全有、再删减」。删减要求判断力先于执行力：先知道什么是对的，才知道删什么。与 Claude Conjectures 并读，结论一致：**生成时代的核心技能从「做出来」转向「留下来」——科研、设计、写作皆然。** 谁的筛选标准更硬，谁的产出才更可信。

## 三、能不能关掉，比能不能打开更重要

能力扩张的另一面，是退出权。与 FTC 达成 10 亿美元和解后，Google 将允许学校关闭搜索中的 AI。此前 Google 声称 AI 与搜索整合太深，学校无法在不失去搜索权限的情况下禁用 AI——这次松口，等于推翻了自己「关不掉」的说法（Google Blog · [原文](https://blog.google/products-and-platforms/products/education/ai-products-controls/)）。

信号意义大于功能：「整合太深、关不掉」曾是技术理由，现被证明更像商业选择，10 亿美元把选择权买了回来；今后平台再说 AI「无法关闭」，都有了现成反例。教育是少数「不用 AI」本身可能就是教学目的的领域，退出权是教育自主的一部分。值得注意的是，关闭权靠的是监管与和解而非用户投票——**平台默认全开的时代，个人「我不用」很难对抗系统默认，边界往往要靠制度去划。**

网络安全评论把同一焦虑推向个人生活。Exponential View 写道：作者上周请总经理开始打印银行对账单，这种两年前不会料到的事，如今成了认真考虑的防范；加拿大政府发布网络攻击警告，描绘数字中断的样子，建议之一是保留一把实体前门钥匙；英国首相直白谈到金融系统风险，甚至被问到是否意味着人们应从银行取钱（Exponential View · [原文](https://www.exponentialview.co/p/the-cyber-siren)）。

打印对账单、留实体钥匙，这些「倒退」恰恰理性：数字系统被认为可能整体失效时，离线备份从老派变成保险。它与学校关闭 AI 是同一硬币两面：一面是制度要求平台提供开关，另一面是个人自留非数字退路。**AI 越深入基础设施，「不用它时怎么办」越须提前回答，而非事后补救。**

工具侧一条小更新也在讲同一件事。datasette-unsafe-root-for-all 0.1a0 实现只有几行：让每个请求都以 root 身份通过，为本地开发服务器准备，对测试新插件有用；名字里的 unsafe 提醒着：只适合本地，不该用于对外服务（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/)）。把「不安全」写进名字的工具，反而是边界意识的正面例子：权限全开可以，但须标明范围、只在本地。与 Google 的「关不掉」对照，差别不在技术，在态度——一个主动把风险写在名字里，一个等到和解才承认开关存在。

## 四、小工具的信号，与榜单的噪音

最后说榜单构成，它本身也是信息。Datasette 生态本周占了多席：datasette-import-from-url 粘贴 CSV、TSV 或 JSON 的 URL 即可导入表格，datasette-open-data-search 在 Socrata 政府开放数据门户搜索数据 URL 并预填导入表单，两者都可在浏览器里通过 Datasette Lite 直接试用（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/search-open-data-portals/)）；ijson-pyodide 3.6.0.post1 是因 ijson 在 PyPI 上还没有 WebAssembly/Pyodide wheel 而发布的临时替代，背景是 Datasette 插件现可在 Datasette Lite 中运行，这类依赖正不断被发现（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/ijson-pyodide/)）；datasette-enrichments-re2 0.2a0 用 Google 的 re2 库对 SQLite 数据运行正则变换，新增面向 Datasette Agent 的提示、预期编辑预览，Pyodide 运行时改用新开发的 re2-pyodide，可直接在 Datasette Lite 里演示（Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/)）。

单看都是小事，合起来信号清晰：**数据工具正在往浏览器里搬**，打开网页就能试。这与大厂的「在场」是两种路线：前者争夺你的日程与收件箱，后者争夺你处理自己数据的几分钟。后者有个前者没有的品质：不要求交出决定权，工具用完即走，数据还是你的。

ByteByteGo 讲分布式系统的文章，恰好给这一周做注脚。它不看服务、数据库、缓存、队列等组件，而看工作如何流动：FanOut 是工作从一源扩散到多目的地，FanIn 是多源工作汇聚到共享目的地；构建仪表盘的请求触发分别获取账户、活动与推荐的调用是扇出，响应汇回是扇入；文章继而讲两者如何协同、工作量如何放大、如何控制（ByteByteGo · [原文](https://blog.bytebytego.com/p/fanout-and-fanin-two-shapes-of-distribution)）。

用这框架看本周：生成 230 万条是极致扇出，筛到 270 条是扇入；智能体主动管理日程收件箱，是把扇入汇聚点设在自己身上。**谁控制扇入的汇聚点，谁就控制筛选标准**——这是本周新闻底下共同的暗线。

剩下两条须明确归为噪音：JD Vance 周六在菲尼克斯 Turning Point USA 大会演讲遭嘘声，据报主办方播放了预录欢呼，其共和党愿景引发竞选总统猜测（卫报世界 · [原文](https://www.theguardian.com/us-news/2026/dec/19/jd-vance-turning-point-convention)）；彭博社《Bookmarked》只是主持人分享一周关注新闻的阅读清单（Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-13/bookmarked-news-stories-on-our-reading-list-video)）。

这两条不是不重要，而是与「AI 这一周发生了什么」无关。如实标注噪音不是贬低，是周报本分：**热度排序不等于重要性排序，混在 AI 新闻里的政治与节目条目，提醒读者不要把「被选中」误读为「同等重要」。**

## 结语：信号与噪音之间

回头看：智能体在学在场（提速 10–26 倍、全双工、主动代办），模型在学省钱（一个月换代、少耗 token），科研在学筛选（230 万到 270），制度在学划界（10 亿美元换一个关闭开关），个人在学留退路（打印对账单、实体钥匙）。五件事表面无关，底下是同一转变：**AI 从「生成答案的工具」变成「参与流程的存在」后，问题从能力变成了关系——它在场到什么程度、谁筛选它的产出、谁有权把它关掉。**

对写作与出版，启示最直接：生成廉价到可扇出 230 万条时，稀缺的只剩判断——选什么、删什么、为哪一条署名。工具会继续变快、变便宜、变更主动；判断力不会自动跟上。跟上它的方式不是生成更多，而是筛选更狠、边界更清。

---

## 本期 15 条清单

| # | 标题 | 来源 |
|---|---|---|
| 1 | [AINews] OpenAI 的 Skydive 让实时电脑操控提速 10–26 倍 | The Verge · [原文](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use) |
| 2 | 刚刚，ChatGPT「打电话」功能大升级，还「剧透」了 OpenAI 的首款硬件 | OpenAI News · [原文](https://openai.com/index/introducing-gpt-live-1-2) |
| 3 | Google 大幅升级 Gemini AI 智能体，以更好地与 Muse 和 Dots 竞争 | Ars Technica · [原文](https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/) |
| 4 | Gemini Helium 今日发布，取代发布仅一个月的 Gemini 4 Hydrogen | Ars Technica · [原文](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/) |
| 5 | [AINews] Claude Conjectures：最高投入 1 亿美元，验证源自 230 万条 AI 生成线索的假设 | Google Blog · [原文](https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/) |
| 6 | 与 FTC 达成 10 亿美元和解后，Google 将允许学校关闭搜索中的 AI | Google Blog · [原文](https://blog.google/products-and-platforms/products/education/ai-products-controls/) |
| 7 | 搜索开放数据门户并将数据导入 Datasette（Datasette Advent 第 18 天） | Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/search-open-data-portals/) |
| 8 | 引用 Hang Xu 的话 | Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/hang-xu/) |
| 9 | Vance 顶着嘲笑与嘘声，在 Turning Point 大会上发表民粹主义演讲 | 卫报世界 · [原文](https://www.theguardian.com/us-news/2026/dec/19/jd-vance-turning-point-convention) |
| 10 | 收藏夹：我们阅读清单上的新闻故事 | Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-13/bookmarked-news-stories-on-our-reading-list-video) |
| 11 | ijson-pyodide 3.6.0.post1 | Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/ijson-pyodide/) |
| 12 | datasette-unsafe-root-for-all 0.1a0 | Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/) |
| 13 | FanOut 与 FanIn：分布的两种形态 | ByteByteGo · [原文](https://blog.bytebytego.com/p/fanout-and-fanin-two-shapes-of-distribution) |
| 14 | datasette-enrichments-re2 0.2a0 | Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/) |
| 15 | 🚨 网络安全警报 | Exponential View · [原文](https://www.exponentialview.co/p/the-cyber-siren) |

---

## 来源

1. The Verge · [原文](https://www.theverge.com/ai-artificial-intelligence/1055846/openai-skydive-chatgpt-computer-use)
2. OpenAI News · [原文](https://openai.com/index/introducing-gpt-live-1-2)
3. Ars Technica · [原文](https://arstechnica.com/ai/2026/12/the-free-gemini-agent-begins-rolling-out-in-gemini-app-today/)
4. Ars Technica · [原文](https://arstechnica.com/ai/2026/12/google-drops-ai-version-numbers-announces-gemini-helium-as-new-lightweight-option/)
5. Google Blog · [原文](https://blog.google/company-news/outreach-and-initiatives/google-org/research-activation-fund/)
6. Google Blog · [原文](https://blog.google/products-and-platforms/products/education/ai-products-controls/)
7. Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/search-open-data-portals/)
8. Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/hang-xu/)
9. 卫报世界 · [原文](https://www.theguardian.com/us-news/2026/dec/19/jd-vance-turning-point-convention)
10. Bloomberg Markets · [原文](https://www.bloomberg.com/news/videos/2026-12-13/bookmarked-news-stories-on-our-reading-list-video)
11. Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/ijson-pyodide/)
12. Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/18/datasette-unsafe-root-for-all/)
13. ByteByteGo · [原文](https://blog.bytebytego.com/p/fanout-and-fanin-two-shapes-of-distribution)
14. Simon Willison 博客 · [原文](https://simonwillison.net/2026/Dec/17/datasette-enrichments-re2/)
15. Exponential View · [原文](https://www.exponentialview.co/p/the-cyber-siren)
