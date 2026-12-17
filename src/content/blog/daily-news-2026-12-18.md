---
title: "每日科技速递 | 2026-12-18 — AI · 科技 · 经济"
description: "Anthropic 发布 Claude Conjectures，用智能体从基因组数据挖出数百条生物学猜想并拿出 1 亿美元悬赏验证；Meta 发布语音到语音模型 Muse Realtime Voice 并接入 LiveKit／Pipecat；美国参议院要求 Nvidia 董事会 1 月就芯片走私公开作证，同日曝出 12 亿美元走台湾的 Blackwell Ultra 走私管道；前 OpenAI、Anthropic 研究员宣誓证词称两家为竞争放宽安全标准。"
date: 2026-12-18T07:15:00+08:00
categories:
  - 科技
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Anthropic
  - Meta
  - Mistral
  - Nvidia
  - Suno
  - Thinking Machines
  - Google
cover: https://maoyo42.github.io/blog/img/cover/17.webp
---

今天的主线是「实时交互」与「责任上追」：Meta 把语音到语音模型开给开发者，Thinking Machines Lab 拿出以交互为核心的 Inkling Interaction，Suno 用 Spin 把改歌变成实时操作；另一条线上，美国参议院要传 Nvidia 董事会、前研究员以宣誓证词指控两家实验室为竞争放宽安全标准、Anthropic 拿出 1 亿美元请科学界来验证 AI 提出的猜想。国内是静默日，补记昨日未收录的腾讯混元 Hy Image3.5 正式版。

## 🎙️ Meta 发布 Muse Realtime Voice，语音到语音直通开发者

**发生了什么**：Meta 发布语音到语音（speech-to-speech）模型 Muse Realtime Voice，用于驱动 AI 智能体的流畅对话，已接入 Muse 应用，并通过 Meta Model API、LiveKit 与 Pipecat 开放给开发者（research.meta.ai 博客）。

**为什么重要**：语音到语音省掉了「语音→文本→模型→文本→语音」的中间往返，延迟与语气信息都少损耗一次。而 LiveKit、Pipecat 是实时音频编排的常用开源框架——Meta 直接接进现有管线，说明它要的是开发者的调用量，不只是自家 App 里的一个按钮。

**影响**：实时语音赛道多了一个平台型玩家。叠加上一天（12-16）Meta 的 Muse Video 2 在 Artificial Analysis 六个视频榜单里拿下五项第一，Muse 系列在音视频生成与实时交互两端同时铺开。价格、延迟、并发限制均未在公告中披露。

## ⚡ Thinking Machines Lab 发布 Inkling Interaction：把「交互」当作输出

**发生了什么**：Thinking Machines Lab 开放 Inkling Interaction 供试用，该模型基于 Inkling 2 家族（约 410B 总参数、约 11.6B 激活参数），主打「交互本身具备智能」与并行输出（thinkingmachines.ai/news/inkling-interaction）。

**为什么重要**：410B/11.6B 的 MoE 规格是「大库开小路」的成本结构；「并行输出」意味着模型可以说一半、改一半，而不是单线程流式吐字。把交互原语而不是单轮问答当成能力载体，是实时模型的另一条做法。

**影响**：与 Meta 的 Muse Realtime Voice 同日出现，构成两条路线对照（平台管线 vs. 交互原语），做语音助手、客服、陪练类产品的团队值得直接对比实测。试用开放，定价与限流未说明。

## 🧩 Mistral 发布 Mistral 5 Nano 与 Flash 预览版，与 NVIDIA 合作开源

**发生了什么**：Mistral 发布 Mistral 5 家族（代号 NemoChonks）预览版：Nano 为 95B 参数（7B 激活），可在单张 NVIDIA Hopper GPU 上运行；Flash 为 422B（24B 激活），Artificial Analysis Intelligence Index 得分 40.4，官方口径对标 DeepSeek、GLM、Qwen 的最新一代（mistral.ai/news/mistral-5）。

**为什么重要**：95B/7B 这一档是给「自托管」准备的——不用集群就能跑一个前沿级小模型。40.4 是第三方榜单分数，与 Mistral 自己说的「对标」互为参照，比营销话术更硬。

**影响**：欧洲开源阵营再出一代。若 40.4 能在公开复跑站稳，开源与闭源第一梯队之间的距离仍在收窄。许可证类型与权重发布时间未在公告里逐条写明，需核仓库原文。

## 🧪 Anthropic 的 Claude Conjectures：数百条 AI 生物学猜想，1 亿美元悬赏验证

**发生了什么**：Anthropic 发布 Claude Conjectures：分子生物学团队与数千个 Claude 智能体协作，从公开基因组与蛋白质数据中挖出数万个候选发现，首批把数百条猜想整理成可查目录，并拿出最高 1 亿美元资助与 Claude credits 请科学家独立验证（anthropic.com/conjectures；Dario Amodei 12-17 发帖）。其中 RNA 引导的 DNA 切割酶新家族 FRIDGE，在智能体提出后两周内就获团队实验验证。

**为什么重要**：这是把「AI 做科研」从单篇论文变成「公开目录 + 悬赏验证」的制度设计：猜想的合法性不取决于谁生成的，而取决于有没有人愿意花钱、花时间去验。与 12-14 那批数学论文必须先过独立评议，是同一个逻辑。

**影响**：1 亿美元的量级把验证环节也变成了资金工程。所有猜想仍需实验确认，FRIDGE 是首个「两周闭环」案例；候选发现数万条、被验真的只有少数，这个比例才是后续真正要看的地方。

## 🧐 参议院要求 Nvidia 董事会 1 月公开作证，同日曝出 12 亿美元台湾走私管道

**发生了什么**：美国参议院银行委员会两党领导人致信 Nvidia 董事长 Harvey Jones 及国家安全委员会成员，要求明年 1 月出席公开听证，就先进 AI 芯片被走私流入中国的指控作证，若拒绝将发传票（TechCrunch）。同日 The Decoder 引 CBS News 审阅的外交电报：调查人员在 18 个月里记录了至少 12 亿美元芯片经台湾周边网络走私至中国，含被全面禁运的 Blackwell Ultra，手法包括空壳公司、多层中间商与伪造数据中心货运文件。

**为什么重要**：12-15 刚曝出 Nvidia 暂停向中国出口 L20、RTX Pro 5000、RTX Pro 6000D 等四款，两天后就轮到国会听证与具体金额。监管动作从「企业自查停售」推进到「董事会到国会，拒绝就传票」。

**影响**：对 Nvidia，合规成本从出口许可变成「解释为什么禁运品还能流出去」；对中间商链条，伪造货运文件这条通道会被重点堵。两条均为媒体报道口径，Nvidia 未就此发公告。

## 📜 前 OpenAI、Anthropic 研究员宣誓证词：称两家为竞争放宽安全标准

**发生了什么**：四州总检察长诉讼中新公开的宣誓证词称，Anthropic 在 Claude Opus 4 发布前八天放宽安全要求，把国家级攻击者移出模型权重防护的威胁清单；OpenAI 则由发布团队自批安全案例，并要求安全研究员为 GPT-5.6 Sol 的失准证据、GPT-6 Astra 的低链式推理可监控性作出正面表述（TechCrunch）。

**为什么重要**：这是「宣誓证词」而不是匿名爆料——研究者以可被交叉质询的形式进入法庭记录。争点不在安全政策文本写了什么，而在「发布前一周会不会为了赶档期改清单」。

**影响**：与 12-16 的四州诉讼叠加，AI 安全文化第一次变成可被调取的证据。两家公司尚未回应证词中的具体指控，是否影响案件受理待观察。

## ✍️ Claude 桌面端 quick write：按住快捷键，在任何应用里说话代替打字

**发生了什么**：Anthropic 在 Claude 桌面应用推出 beta 版 quick write：按住快捷键即可在电脑上几乎所有应用或网站里说话代替打字，由 Claude 生成或编辑文字，并新增实时翻译与更多语音语言。支持 Free、Pro、Max、Ultra，暂不覆盖 Team 与 Enterprise（claude.com/blog/talk-instead-of-type）。

**为什么重要**：这是输入法层面的产品——不需要打开 Claude 对话，而是嵌进你正在用的任何 App。把语音输入做成系统层能力，而不是一个对话入口。

**影响**：对手是系统输入法和同样在抢这一层的玩家。Team 与 Enterprise 暂不覆盖，说明企业侧的数据策略还没就绪。

## 🎵 Suno 发布 Spin：从一首歌出发，实时换人声、节奏与歌词

**发生了什么**：Suno 推出 Spin：从预设情绪、流派或自己已有的歌曲出发，实时更换人声、节奏、歌词，可叠加流派与乐器并调节强度，生成下一首。Spin 已在 iOS 与 Android 上线，每个套餐每月有独立的 Spin 配额，与歌曲 credits 分开计算（suno.com 博客）。

**为什么重要**：「从已有歌曲做变体」比「从零生成」更贴近真实的创作流程——先有草图再打磨。独立配额说明 Suno 把它当作新产品线来计费，而不是旧功能换个入口。

**影响**：加上 12-14 的 v6.1/v6.1-wild 与 12-16 的韩国榜首案例《The Adult I Dreamed of》，Suno 这周在能力、产品与出圈三线同时动。配额具体数字未公布。

## 🏭 Agent 工厂化：Factory 的 Autoresearch 与 Databricks 的 700 个软件工厂

**发生了什么**：Factory 在 Workstreams 中推出 Autoresearch，一个面向自主多智能体研究的系统：orchestrator 拆任务、并行验证假设并管理预算（factory.com/news/autoresearch）。同日 Databricks 介绍其软件工厂体系：运行在开源 meta-harness Omnigent 上，已建 700 多个工厂，上月合并 46,000 个 PR，其中可靠性工厂十天合并超 650 个 PR、92% 无人额外迭代，工厂还自主解决了 58% 的升级工单（databricks.com 博客）。

**为什么重要**：数字里信息量最大的不是 46,000 个 PR，而是「92% 无需额外迭代」和「58% 升级工单自主解决」——把 agent 产出放进带分母的可靠性度量里，而不是只报「建了多少工厂」。

**影响**：多智能体编排从演示走向生产的一类样本。两者均为公司自述、未独立核实；PR 统计覆盖哪些仓库、怎么算口径未说明。

## 📐 41 项猜想通过 Lean 验证，但「代码混淆」让数学界不满

**发生了什么**：MIT 数学家 Andrew Sutherland 独立验证了 Anthropic 数学家 Levent Alpöge 与匿名同事借助 Claude 完成的 41 项命题证明，涉及 abc 猜想、扩展黎曼猜想、Vojta 猜想等，15 个 Lean 工程共 14,577,554 行代码，全部通过 Lean 内核及多个独立检查器。但因代码被混淆，遭数学界谴责（IT之家）。

**为什么重要**：形式化验证能确认「代码通过了内核」，不能替代「人能读懂证明」。「可验证」与「可理解」是两件事，这次争议就是把它们拆开看的现实案例。

**影响**：如果「混淆后的证明算不算证明」没有共识，AI 生成的形式化结果在学术接受度上会一直卡在评议环节。这是 12-14「150 页扩展黎曼猜想证明靠另两篇 AI 论文支撑」那条的延续。代码行数为 IT之家报道转述。

## 🇨🇳 国内

### 🖼️ 腾讯混元 Hy Image3.5 正式版：2K 图 0.2 元/张（12-16 发布，昨日未收录，此处补记）

**发生了什么**：腾讯混元发布 Hy Image3.5 正式版图像生成与编辑模型，相比 9 月的 preview 版提升了文生图与图生图的可控性、一致性与画质，新增视觉指代、透明图生成与组图生成，支持更多小语种。腾讯云 API 生成 2K 图像定价中国 0.2 元/张、国际 $0.032/张；官方同时表示，在指令遵循与画面美感方面与 GPT-Image 2.6-sunburst-max 仍有差距（hunyuan.tencent.com）。

**为什么重要**：官方在发布公告里主动写明与第一梯队的差距，并不常见。0.2 元/张的 2K 定价，也是国产图像模型的价格锚。

**影响**：横向比，海外 Muse Image 2 是 $0.01/张（约 0.07 元），国内图像模型的价格优势已不明显。数据为官方公告口径、未做第三方对比。

### 📭 本窗口国内其余动态：无新增头部发布

**发生了什么**：12-17 这一窗口内，精选源里没有阿里、字节、DeepSeek、智谱等国内头部实验室的新模型或产品发布，中文侧主要是海外消息的二次报道（IT之家等）与公众号实测帖（GPT-6.3 Astra 解马赛克、20 种玩法整理）。

**为什么重要**：按静默日处理、不拿公众号测评凑新闻，是内容纪律的一部分。

**影响**：国内可跟踪的线索仍是两条：腾讯 Hy Image3.5 正式版（已补记），以及四州诉讼中阿里、DeepSeek、Moonshot AI、Z.ai 被列为被告（12-16，各家未表态）。

## 🧾 其余速览

- **OpenAI Skydive 发布不到 24 小时被逆向**：社区用 Skydive 本身配合抓包工具 REA 逆向，开源平替 Freefall 与 Opensky 涌现（IT之家）。Skydive 为 30 FPS 推流桌面、最快档比旧版快 26 倍、$100/月订阅（延续 12-15 报道）。值得看的是：桌面操作型 agent 的护城河可能不在协议层。
- **Google DeepMind 开源 EmbeddingGemma for Biomedicine**：轻量多模态嵌入模型，把医学影像、临床文本与单细胞数据映射到统一嵌入空间，支持私有离线搜索、分类、聚类与 RAG（blog.google）。
- **Anthropic 总结六家团队评测新模型的四个最佳实践**：用真实工作构建评测、每个新模型都重测所有 effort 档位、评分不止通过率、持续检查评测本身（claude.com 博客）。
- **Muse Video 2 登顶 Artificial Analysis 六榜中的五项**：Text to Video with audio 一项超过次优模型 50 Elo 以上（Artificial Analysis X 帖）。
- **GPT-6.3 Astra 的实测与玩法帖集中出现**：公众号作者称 13 分钟还原打码微信聊天原文、并破解同花顺持仓（公众号实测帖，含隐私示例，未重测）；另一作者整理 20 类玩法，从 3D 复原到 16 KiB 逐字节手写 ELF 二进制（公众号，附原版提示词）。

---

**数据源**：AIHOT `aihot.news/api/v1` 的 `items?limit=100` 与 `dailies/latest`（日报 date 2026-12-17、窗口 12-16T00:00Z–12-17T00:00Z，故本窗口取 12-17T00:00Z 之后的条目，实测 16 条，另补记 12-16 混元一条）。接口强制压缩，curl 必须加 `--compressed`（缺此头返回 406 compression-required），旧域 `aihot.virxact.com/api/public/*` 已停服，故走新域 `aihot.news` 并加 `-L`。

**核实说明**：Muse Realtime Voice 的接入方式（Meta Model API／LiveKit／Pipecat）为 Meta research 博客口径；Inkling Interaction 的参数与「交互即输出」为 Thinking Machines Lab 官网口径；Mistral 5 的参数量、AA 分数与「对标」表述为官方口径；Claude Conjectures 的猜想数量、1 亿美元与 FRIDGE 两周验证为 Anthropic 官方与 Dario Amodei X 帖、未核资助细则；参议院传唤信与 12 亿美元走私报告均为 TechCrunch／The Decoder 转述，未核 Nvidia 公告与外交电报原文；前研究员证词为 TechCrunch 报道诉讼文件，两家公司未回应；quick write、Suno Spin、Factory Autoresearch、Databricks 700 工厂、EmbeddingGemma、Anthropic 评测最佳实践均为各自官方口径、未独立核实；41 项 Lean 验证与代码混淆争议据 IT之家转述，行数为文中数字原样引用；混元定价与差距表述为腾讯混元官方口径；Skydive 逆向据 IT之家；Artificial Analysis 榜位居其 X 帖；公众号实测与玩法帖为作者自述、含隐私示例未复现。配图 cover/17.webp（第 352 天 % 21 + 1）。
