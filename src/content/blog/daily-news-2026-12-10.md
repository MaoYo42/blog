---
title: "每日科技速递 | 2026-12-10 — AI · 科技 · 经济"
description: "Google 把 Gemini 智能体以 business 名义全球铺开并接入 Gmail／Docs／Sheets，管理员还能挂 Claude 模型；同日美国首次起诉 25 亿美元英伟达芯片走私案，英伟达延迟季报把风险因素从 3 项加到 11 项、并披露 1180 亿美元租约担保；国内面壁 MiniCPM5 端侧模型拿下 CMO 2026 金牌，生数开源 1080p 实时视频模型 Vidu S3。"
date: 2026-12-10T12:50:00+08:00
categories:
  - 科技
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Gemini
  - Midjourney
  - Nvidia
  - Anthropic
  - 面壁智能
  - Vidu
cover: https://maoyo42.github.io/blog/img/cover/9.webp
---

今天的主线是**智能体开始进企业的账本，芯片开始进法庭的卷宗**。Google 把 Gemini 智能体以 business 名义一次性推到全球，入口铺进 Gmail、Docs、Sheets，管理员甚至能指定用 Claude 的模型来跑；同一批更新里，Anthropic 把 Claude 塞进电子表格的单元格、让它在等工具时继续干活、还允许云端定时触发。另一侧，英伟达补交的季报把风险因素从 3 项加到 11 项、披露 1180 亿美元租约担保，而美国司法部首次就芯片走私提起刑事起诉，涉案金额约 25 亿美元。国内这边，面壁把 15B 的端侧模型送去考数学竞赛拿了金牌，生数把 1080p 实时视频模型开源。

## 🇨🇳 国内动态：端侧比推理，视频比实时

**🧮 面壁智能 MiniCPM5-15B-A2.5B 以 123 分获 CMO 2026 金牌**
面壁智能公布其 MiniCPM5-15B-A2.5B 在 CMO 2026（中国数学奥林匹克）中取得 123 分、达到金牌线，同篇分享了端侧高阶推理的工程实践：总参 15B、每 token 激活约 2.5B 的稀疏结构使模型能落在消费级设备的显存／内存预算内。

为什么重要：竞赛金牌本身不是终点，关键在于**规模与分数的组合**——过去这类成绩基本由千亿级稠密模型包揽，15B／2.5B 激活的配置能碰到金牌线，说明稀疏化与推理链训练已经把「高难度推理」从算力堆叠问题部分转成了训练方法问题。影响上，对端侧设备（手机、PC、车机）意味着本地跑一个能解竞赛题、能做多步校验的模型从演示走向可用，代价是推理延迟与长链稳定性仍需实测。来源：[面壁智能](https://mp.weixin.qq.com/s/rIGmwMCyaZc5GLcfFw7J0g) · [AIHOT 条目](https://aihot.news/items/ynpl04b0gleuga71kwpn9m7ws)

**🎬 生数科技开源实时视频模型 Vidu S3，支持 1080p 实时输出**
生数科技开源 Vidu S3，主打**实时**视频生成：支持 1080p 实时输出，把视频模型的评价维度从画质、时长推向「能不能进直播和交互场景」。

为什么重要：视频生成此前的主要矛盾是单条质量与时长，而实时性是完全不同的一条技术路线——它要求模型在单帧预算内完成去噪，通常需要蒸馏、少步采样与流式解码配合，这也解释了为什么开源界在这一档位上长期缺位。影响上，实时 1080p 一旦稳定，最先落地的是虚拟主播、游戏内实时渲染与视频会议替身这类对延迟敏感的场景；但「开源」具体开到哪里（权重、推理代码、训练配方）、以及单卡能否达到实时帧率，需以仓库与实测为准。来源：[生数科技](https://mp.weixin.qq.com/s/36uhR0lpmpga7WYYuMPdbA) · [AIHOT 条目](https://aihot.news/items/p3u8aj0dbbidk6ou4ciu9idn5)

**🔊 昆仑万维发布全音频一体化模型 SkyAudio，同步开源评测集 SkyAudio-EditBench**
昆仑万维（天工）发布全音频一体化模型 SkyAudio，把语音、音乐、音效放进同一模型处理，并开源配套评测集 SkyAudio-EditBench，用于衡量音频编辑类任务的效果。

为什么重要：音频领域长期是三套系统拼接（TTS ＋ 音乐生成 ＋ 音效检索），拼接的代价是风格与空间感不连续，剪辑时对不上。一体化模型的直接收益是**同一声场内的编辑一致性**。更值得注意的是一并开源的 EditBench——音频编辑一直缺少公认的量化标准，评测集先行往往比模型本身更能推动这一方向。来源：[昆仑万维](https://mp.weixin.qq.com/s/bh9CKSSa1KHvGOQ39b1uug) · [AIHOT 条目](https://aihot.news/items/ynpl04b0gleuga71kwpn9m7ws)

## 🌍 国际动态：智能体进 Workspace，芯片进卷宗

**🏢 Google 宣布 Gemini agent for business 今日起全球推出**
Sundar Pichai 宣布 Gemini agent for business 当日开始全球推出。据其引用帖，这是一个通用工作智能体：能回答问题、处理知识工作、生成图像媒体并编写运行代码，入口覆盖 Web、移动端、CLI 与 Google Workspace；将推出个人与团队两种 minis，开始接入 Gmail、Docs、Sheets；底层支持 Gemini 4 Neon 并动态路由 Gemini 4 Argon 与 Gemini 4 Hydrogen，管理员可选用 Claude Opus 5.5 与 Claude Sonnet 5.5，OpenAI 模型下周起陆续开放；配套管理控制台、微 VM 沙箱、Agent Gateway 与 Model Armor。

为什么重要：三件事同时落地——**入口在 Workspace（权限与数据都在这里）、模型可换（跨厂商路由成为管理员的配置项）、执行有沙箱**。这基本上是「企业智能体」的完整形态，也意味着竞争焦点从模型分数转到治理能力：谁能说清 agent 能碰哪些数据、花了多少钱、出错怎么回滚。影响上，Google 主动把竞品模型接进自家智能体，说明它押注的是分发与治理层而非单模型锁定。来源：[Sundar Pichai](https://x.com/sundarpichai/status/2130707563381694577) · [AIHOT 条目](https://aihot.news/items/c7mjld28rsiewm5w08u7v9nss)

**🎨 Midjourney 发布 V9 图像模型：4K 放大、实时预览与 thinking mode**
Midjourney 发布 V9，主打更细腻的细节生成。新功能包括输入时的实时图像预览、4K 放大器、新的编辑模型、更好的排版文字，以及面向更长更复杂提示词的 thinking mode。

为什么重要：图像模型的竞争近半年集中在「可编辑性」，V9 的三项选择各有指向——实时预览把试错成本压到几乎为零，4K 放大器直接对准印刷与商业交付，thinking mode 则是把语言模型的推理链搬进图像生成，让「复杂提示词」不再是碰运气。排版文字能力若真到位，最先受冲击的是海报与电商图这类需要文字与画面同时正确的场景。来源：[Midjourney](https://x.com/midjourney/status/2130759354194518145) · [AIHOT 条目](https://aihot.news/items/z0o1t3hzpysd8oz1g6moybqqi)

**🎥 Black Forest Labs 发布 FLUX 3.1 Video 参考图生视频模型**
Black Forest Labs 发布 FLUX 3.1 Video，可在一次请求中组合图片、视频片段与音频生成带声音的视频，并保持角色与产品在镜头间的一致性。

为什么重要：这条的要点是**一次请求内多模态输入 ＋ 音画同出 ＋ 跨镜头一致性**，三点合起来才等于「能做广告片」。此前工作流要拆成生成、配音、对口型三四步，一致性靠参考图反复调；现在把编排收进模型内部。对 BFL 而言这是从图像供应商转向视频供应商的关键一步，代价是推理成本与可控粒度尚需观察。来源：[BFL](https://bfl.ai/blog/flux-3-1-video) · [AIHOT 条目](https://aihot.news/items/wd9ocbtzpxyw2u651kk63jz5h)

**⚖️ 美司法部首次起诉英伟达芯片走私案；英伟达延迟季报风险因素从 3 项增至 11 项**
美国司法部首次就芯片走私提起刑事起诉，指控三名男子通过空壳公司与假服务器，将约 25 亿美元的 Supermicro 服务器（含 Nvidia B200 与 H200 GPU）未经许可运往中国，供 Megaspeed 等买家使用；解封短信显示 Alice Huang 疑似充当中间人加快交付，但她未被列为被告。同日英伟达延迟提交的季报把更新风险因素从 3 项增至 11 项，其中一项涉及 neocloud GPU 租赁伙伴——英伟达已承诺买下其无法外售的产能；该承诺与 11 月披露的最高 1180 亿美元担保并列，其中 1050 亿美元覆盖俄亥俄州一个与 OpenAI 关联园区的租约，英伟达称至今未付款。

为什么重要：这是出口管制第一次从行政处罚走到刑事责任、且金额到了 25 亿美元量级，供应链的合规成本会立刻外溢到整机厂与代理商。英伟达这边的信号更值得读：风险因素从 3 项到 11 项、外加 1180 亿美元的产能与租约兜底，实质是把「GPU 需求是否可持续」这个问题写进了自己的法定披露——如果租赁方卖不掉算力，承诺就变成英伟达的表内负担。来源：[Ars Technica](https://arstechnica.com/tech-policy/2026/12/unsealed-texts-show-alice-huangs-alleged-role-in-smuggling-nvidia-chips-to-china/) · [Rohan Paul](https://x.com/rohanpaul_ai/status/2130860063015465419)

**📊 Anthropic 连发四项：表格编辑、异步工具、云端定时任务、Artifacts 商店**
Anthropic 推出 Claude 电子表格编辑 Beta：公式保留在单元格中可核查每个数字来源，每次改动以轮廓高亮并支持单独撤销，右键可查修改历史，支持 250+ 函数与 Excel／CSV／Google Sheets 导入，不含宏、VBA 与实时连接数据，面向 Pro、Max、Ultra、Team、Enterprise 开放。同时在 Messages API 正式推出异步工具（async tools），让 Claude 在等待工具返回时可持续工作；Claude Code 云端定时任务（前称 routine）支持按计划、GitHub 事件或带 bearer token 的 `/fire` API 触发；Claude Explore 页面（beta）可查找并基于同事共享的 artifacts 再创作。

为什么重要：四项分别补的是**可核查、不空转、可触发、可复用**。表格编辑的关键设计是「公式留在单元格」——它让 AI 的每一步都能被财务人员逐格复算，这比生成质量更能决定企业是否放行；异步工具解决的是长任务里模型干等的问题，直接影响 token 与延迟成本；云端定时任务则把 Claude Code 从「开着窗口的助手」变成可被 CI 事件驱动的组件。来源：[Claude 表格](https://x.com/adocomplete/status/2130825320840434089) · [异步工具](https://claude.com/blog/async-tools) · [Explore](https://claude.com/blog/explore-artifacts)

**⚡ OpenAI 发布单次查询水电消耗报告；Cloudflare 与 Zed 各开源一件工具**
OpenAI 发布基于 2026 年 7 月真实请求的数据中心研究：ChatGPT 与 Codex 典型查询用电 0.33 瓦时、数据中心用水中位数 0.002 毫升，称是首个同时统计数据中心用水与发电用水的行业研究；数据覆盖其推理容量约四分之一，未含训练与 API 流量，3 至 7 月平均每查询用电下降 27%、用水下降 49%。工具侧，Cloudflare 开源新版 security-audit-skill，把审计编排从提示词改为代码 harness，10 个自家已修复漏洞的盲测中找到 7 个，全量审计成本约 15 至 100 美元，同代码两次运行一致率约 90%（所测开源工具约 50%）；Zed 将 GPUI 拆为独立仓库并以 Apache 2.0 开源。

为什么重要：0.33 瓦时这个数字的意义在于**把能耗争论从口号拉回单位经济学**——它让「一次查询值不值」可以被换算，也把未披露的训练与 API 流量留成了明确的空白。Cloudflare 的结果则指向另一件事：安全审计的瓶颈不是模型能力而是编排稳定性，用代码固定流程后一致率从 50% 提到 90%，这比多找几个漏洞更可工程化。来源：[OpenAI](https://openai.com/index/how-much-water-and-electricity-does-ai-use) · [Cloudflare](https://blog.cloudflare.com/new-security-audit-skill/) · [Zed](https://zed.dev/blog/gpui-own-repository)

## 📌 一条值得留意的观点

**🔐 AI 加密恐慌的技术底稿**：Understanding AI 撰文拆解近期风波——Anthropic 公布针对 ML-KEM 的理论攻击，NSA 随后建议加速向后量子密码过渡，Cloudflare CEO 称事情重大但未透露细节。文章的价值在于区分「理论攻击」与「可操作破解」，避免把实验室结果直接读成互联网已被攻破。来源：[Understanding AI](https://www.understandingai.org/p/the-ai-encryption-scare-explained) · [AIHOT 条目](https://aihot.news/items/uyk1pbin8g7a067yosfrdovjb)
