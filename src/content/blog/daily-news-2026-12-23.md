---
title: "每日科技速递 | 2026-12-23 — AI · 科技 · 经济"
description: "GPT-6.2 Cyber 几乎无需人工介入就攻破路由器固件，AI 破解椭圆曲线加密把「密码战争」推上台面；同一天，两名 xAI 工程师靠七个 Grok Build Projects 一个月合并 6806 个 PR。能力在自动化，风险也在自动化。"
date: 2026-12-23T14:00:00+08:00
categories:
  - 科技
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - OpenAI
  - Anthropic
  - Google DeepMind
  - MiniMax
  - 网络安全
cover: https://maoyo42.github.io/blog/img/cover/1.webp
---

12 月 22 日的主线是「安全边界被重新划定」：一边是模型在攻防两端同时变强——GPT-6.2 Cyber 几乎不用人插手就能啃下路由器固件，Google DeepMind 则把"安全监督智能体"塞进 agent 执行动作之前的环节；另一边，AI 是否真的解开了椭圆曲线加密，已经从前沿问题变成了国会预算、开源研究和近 300 名密码学家的联名信。同一天，行业侧还有一只「工程效率」的样本：xAI 团队复盘如何用两名工程师在 31 天里合并 6806 个 PR，把 Grok Android 做成对齐三端的完整应用。

## 🧠 模型发布与评测

**GPT-6.2 Cyber 几乎无需人工介入破解路由器固件** — The Decoder 报道称，OpenAI 在 Daybreak 安全计划中推出的漏洞挖掘/修复专用模型 GPT-6.2 Cyber，能在几乎没有人类介入的情况下攻下一个路由器固件。其公开成绩是 ExploitBench Plus 上 82.7% 的成功率，可在 Chrome 渲染引擎中执行任意代码，高于 Gemini Titanium 的 63.5% 与 Claude Mythos 5.2 的 36.5%，且输出 token 明显更少。这条与前一天「Daybreak 分层放量」的消息要合起来看：同一种能力分给不同客户（Red 拿 GPT-6.3 Astra、Blue 拿 GPT-6 Astra 与 6.1 Sol 的低拒绝访问），意味着攻防能力的分配已经制度化成一套许可体系（[The Decoder](https://the-decoder.com/vibe-hacking-let-gpt-6-2-cyber-crack-a-routers-firmware-with-almost-no-human-help/)）。

**Claude Sonnet 5.6 (Max) 在 Agent Arena Index 以 1346 分首秀第 4** — Arena 公布基于 6.9K 次真实智能体会话的评测结果，Sonnet 5.6 (Max) 首秀 1346 分、排第 4，比 Sonnet 5.5 (Max) 高 56 分。这条的价值在于评测口径：不是静态题集，而是真实 agent 会话数据，反映的是「能不能把活干完」，与此前 Anthropic 自报的 FrontierCode 2.0、以及 Rohan Paul 转述系统卡里的 97 题 76.6% 形成三种互补的观察视角（[Arena](https://x.com/arena/status/2135481304460530094)）。

## 🛠️ 产品与平台

**Claude artifacts 支持调用摄像头与麦克风** — artifacts 现在能实时用摄像头和麦克风，做出跟随动作、响应语音、对音乐作出反应之类的交互应用。每个 artifact 会先请求权限再访问设备，功能已在网页端和桌面端向所有方案开放，Enterprise 需管理员主动开启。浏览器里的「生成即运行」从静态页面走向带传感器的实时应用，是一个不小的边界跨越（[Claude Devs](https://x.com/ClaudeDevs/status/2135482569533657371)）。

**OpenRouter 讲清批处理与提示词缓存的叠加省费** — 官方拆解两者的乘法效应：批处理先把每 token 价格降 50%；多数主流提供商的批处理缓存读取再便宜 50%；把共享前缀的请求打包提交，还能让缓存跨任务保持热态。给出的实测数字是：过去 30 天有 46.5% 的批处理输入 token 命中了提示词缓存。对于跑大规模离线评测或批量摘要的团队，这是直接可用的成本算术（[OpenRouter](https://x.com/OpenRouter/status/2135506833104400860)）。

## 🔐 安全与治理

**AI 破解椭圆曲线加密，引发新一场「密码战争」之争** — TechCrunch 把几天来的争端理了条时间线：12 月 2 日 NSA 发布警报，称 AI 算法可以解决复杂数学问题；12 月 5 日 OpenAI 与 Anthropic 联合声明前沿模型发现了椭圆曲线加密（比特币等广泛使用）的未知弱点；随后在 NSA 推动下，两家于 12 月 8 日限制模型用于加密分析。反弹随之而来：近 300 名密码学家联名致信要求撤回限制，认为这削弱公开的加密研究，并质疑 NSA 借此拿到国会 20 亿美元额外预算。技术结论未经验证，但政策后果已经发生（[TechCrunch](https://techcrunch.com/2026/12/22/are-we-in-the-middle-of-the-next-crypto-war/)）。

**Pluto Security：多款 AI IDE 存在「打开文件夹即中招」的零点击 RCE** — 基于 VS Code 的多款 AI IDE 未及时合入微软 2026 年 11 月 10 日修复的 Restricted Mode 漏洞（CVE-2026-70094），打开不受信任的文件夹即可在信任提示出现之前运行攻击者代码。受影响方点名包括 Cursor。这条属 12-21 窗口漏录、本期补记——重要性在于成本为零的攻击步骤：clone 一个仓库就够了（[Pluto Security](https://pluto.security/blog/ai-ides-zero-click-rce/)）。

**Google DeepMind 上「安全监督智能体」，开始进 Antigravity 与 Gemini app** — DeepMind 发布早期评估与技术白皮书，让监督智能体在 agent 执行动作之前做实时安全审查，架构是「固定安全规则 + 选择性 AI 推理」的混合防御：便宜规则先挡，说不清的时候才让模型判断。已被部署进 Google Antigravity 和 Gemini app（[DeepMind](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)）。

**美国国会 331 比 0 全票通过《出口管制现代化法案》** — 续昨日的消息，Ars Technica 补出了条款结构：包含要求对中国等国出口先进 AI 芯片需许可证的 AI OVERWATCH Act、要求在先进芯片上安装定位追踪的 Chip Security Act、以及要求盟友对齐管制否则断供的 Match Act。全票通过说明这条线在国会几乎没有反对成本，报道也直接点出它威胁中美贸易休战（[Ars Technica](https://arstechnica.com/tech-policy/2026/12/congress-just-made-it-a-lot-harder-for-trump-to-keep-his-trade-truce-with-china/)、[Rohan Paul](https://x.com/rohanpaul_ai/status/2135141246738022910)）。

**Anthropic OSS Scanner：两个月促成开源项目修补逾 21000 个问题** — 该工具为关键开源项目提供免费安全扫描与建议补丁，近 600 个项目的维护者据此修了 21000+ 个问题，其中 4000 多被定为高危或严重。这是「用模型做公共品维护」少数有可核数字的案例（[Claude Devs](https://x.com/ClaudeDevs/status/2135437432845750523)）。

## 🏭 行业动态

**Mistral 成立 Mistral Discovery，做科学发现研究** — 约十人的研究团队，把领域科学家与 AI 研究者放到一起，攻关物理模拟与科学推理，同时在招人。前沿实验室「往基础科学里插一脚」的名单又长了一行（[Mistral](https://mistral.ai/news/mistral-discovery/)）。

**Waymo 2026 年度回顾：商业服务从 5 城扩到 15 城** — 一年新增 10 座美国城市、1200 多平方英里运营区域，车队规模超过 7000 辆。自动驾驶这条线上，规模化的瓶颈已经从技术转向监管落地与城市谈判（[Waymo](https://waymo.com/blog/2026/12/2026-year-in-review/)）。

## 🇨🇳 国内动态

**MiniMax 与华大九天等四家国产 EDA 企业达成战略合作** — 合作方为华大九天、概伦电子、鸿芯微纳、芯和半导体，目标是共同研发芯片设计智能体。国产 EDA 一直是卡脖子名单里最硬的一段，把 agent 塞进芯片设计流程是目前最现实的切入点；这条与美方《出口管制现代化法案》通过同日出现，不能说是巧合（[MiniMax](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg)）。

**#DeClaude 抵制与降价叙事同时出现** — Latent Space 对 Opus/Sonnet 5.6 的评测文章提到，这次发布「智能成本大幅下降」，但社区里同时涌起了带 #DeClaude 标签的抵制声音。产品变好与用户情绪变差同时发生，值得盯一盯原因（[Latent Space](https://latent.space/)）。

## 💡 观点与技巧

**两名工程师一个月合并 6806 个 PR：Grok Android 的构建复盘** — xAI 团队复盘用两名工程师 + 七个 Grok Build Projects，在 31 天里合并 6806 个 PR（约每天 220 个），做出与 iOS、web、桌面端行为对齐的 Grok Android 应用。这是今年 agentic engineering 最有说服力的一个具体案例：不是「AI 帮我写了点代码」，而是「小团队按大团队吞吐量交付」（[Grok News](https://grok.com/news/how-we-built-grok-android)）。

**DeepMind 的 Melvin Johnson 讲 Gemini 后训练方法** — Google DeepMind VP 在访谈中讲了 Gemini Neon 与 Gemini Helium 发布背后的后训练做法：重建编码与 agent 数据、评测管线，以及超过 10 万名 Google 工程师的 agent-first 内部反馈流程如何回流进训练。想理解「为什么模型突然会干长任务了」，比系统卡更源头（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/google-deepmind/gemini-post-training-qa-melvin-johnson/)）。

---

**数据源**：AIHOT `aihot.news/api/v1` 的 `items?limit=40` 与 `dailies/latest`（report date 2026-12-22，窗口 12-21T00:00Z–12-22T00:00Z），本窗口取 12-22T00:00Z 之后新增条目 13 条，另补记 12-21 漏录的 Pluto Security 一条；接口必须 `--compressed`（缺此头返回 406 compression-required），旧域 aihot.virxact.com 已停服，走新域加 `-L`。

**核实说明**：GPT-6.2 Cyber 的 ExploitBench Plus 82.7%、Chrome 渲染引擎任意代码执行与三家对比数字为 The Decoder 报道的 OpenAI 口径，未独立复测；「几乎无需人工介入」为报道用语；Agent Arena Index 1346 分与 6.9K 会话量为 Arena 单方发布；Sonnet 5.6 的 97 题 76.6% 为 Rohan Paul 解读系统卡的转述（昨日已记）；artifacts 设备权限与开放范围据 Claude Devs 推文；OpenRouter 的 50%／46.5% 为官方自述的自家平台统计；椭圆曲线加密的「未知弱点」未经密码学界确认，若有效将是数学界大事，时间线（12-02 NSA 警报、12-05 两家联合声明、12-08 限制、约 300 人联名、20 亿美元预算）全部据 TechCrunch 转述，未核联名信与国会文件原文；CVE-2026-70094 与微软 11-10 修复时间据 Pluto Security 单方披露，Cursor 等厂商未回应；DeepMind 安全监督智能体的「混合防御」与上线范围为官方白皮书口径；《出口管制现代化法案》331 比 0 与三项条款据 Ars Technica 及 Rohan Paul 梳理，未核法案原文；OSS Scanner 的 21000／4000 两数为 Anthropic 自述；Mistral Discovery 的「约十人」为官方口径；Waymo 的 15 城／1200 平方英里／7000 辆为官方年度回顾自述；MiniMax 与四家 EDA 的合作范围与分工为公众号公告口径、未披露金额与期限；6806 个 PR 为 xAI 团队自述；#DeClaude 抵制的规模与原因未量化，不作结论。配图 cover/1.webp（第 357 天 % 21 + 1）。
