---
title: "每日科技速递 | 2026-12-31 — AI · 科技 · 经济"
description: "纽约时报曝 SpaceX 把 Claude 回答当作 Grok 训练数据、遭 Anthropic 封禁；阿里 Qwen-Image-3.5 发布，图像编辑榜从第 31 冲到第 5；面壁开源 MiniCPM-o 5.5，蚂蚁端出千亿参数 LLaDA3.0-Air。"
date: 2026-12-31T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Qwen
  - Qwen-Image-3.5
  - MiniCPM
  - LLaDA
  - Kimi
  - SpaceX
  - Anthropic
  - Claude
cover: https://maoyo42.github.io/blog/img/cover/9.webp
---

2026 年最后一天的主线是「能力的货架在快速换血」：阿里 Qwen-Image-3.5 一发布就把图像编辑榜的名次从第 31 拉到第 5，面壁与蚂蚁同一天各自开源全双工多模态模型和千亿参数视觉语言模型；国际侧，《纽约时报》抖出 SpaceX 曾把 Claude 的回答直接当 Grok 的训练数据，被 Anthropic 封号后改走个人账号与第三方渠道，两家在算力上却仍是合作伙伴。

## 🌍 国际 AI

**SpaceX 用 Claude 的答案训练 Grok，被 Anthropic 封禁** — 《纽约时报》采访十余名现职与前员工并查阅内部备忘录后报道：SpaceX 团队用超过一年时间对比 Grok 与 Anthropic 模型的回答，有时直接把 Claude 的回复当作 Grok 的训练数据。这违反 Anthropic 的服务条款，被封禁后员工改用个人账号和第三方提供商绕过，Anthropic 高管投诉之后 SpaceX 才切断访问并关停这个涉及数百人的训练项目。技术上的含义比合规更刺眼——**用竞品输出做蒸馏**已是默认操作，而这次暴露的是「模型 API 的条款就是护城河」，执行力度却取决于对方在算力合作里有多重要（[纽约时报](https://www.nytimes.com/)报道，经 AIHOT 转述）。

**Anthropic 就 Claude 应用指纹检测致歉（余波）** — Anthropic 的 Addy Osmani 就 Claude 应用里的系统指纹检测公开致歉，承认采集范围超出必要且缺乏透明度；该反欺诈设备检测已对所有人关闭，公司称会加强发布前变更审查、并提高反欺诈测试的透明度。上一轮争议是「检测了什么」，这一轮回答的是「谁批准了这行代码」：**默认不告知的本地探测，即使用来对抗黑产，也会先消耗掉用户信任**。

**Redwood Research：训练 IP 泄露能把追赶时间压缩到几个月** — Redwood Research 发文分析「握有模型权重的前提下，代码、数据管线和算法洞察泄露」对前沿模型追赶时间的影响。按他们的估算，美国前沿训练约需 3e26 FLOPs，中国开发者合计算力约为最富算力美国开发者的 40%；在高严重度情景下追赶只需数月且几乎没有稳态滞后，若只是口头泄露，追赶时间增加约三个月、稳态滞后约一个月。结论并不新鲜但量化了边界：**权重之外的一切都算 IP**，这也是各家把数据管线当机密管的原因（来源：Redwood Research 官方文章，经 AIHOT 转述）。

## 🇨🇳 国内 AI

**阿里发布 Qwen-Image-3.5，图像编辑榜冲到第 5** — Qwen 团队发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图与多轮编辑，单次请求最多 10 张参考图，原生生成带 alpha 通道的 RGBA 透明图，并能渲染数十种语言的文字。官方演示中最狠的一条是「超百轮编辑仍保持像素级一致，最高做到 500 次换装」。第三方榜单同步印证：Artificial Analysis 图像编辑榜第 5（前代 Qwen-Image-3.0-Pro 第 31），添加/移除/替换对象分项第 1；文生图第 8（前代第 28），物理分项第 3；Image Edit Arena 1481 分并列第 3，助阿里巴巴成为该榜第 2 实验室，较 Qwen-Image-2.1 提升 118 分、文本渲染 +167 分。价格也从每 1k 输出图像 $40 降到 $12（编辑输入图像额外 $8/1k），单次编辑中位成本 $0.01。**真正变便宜的是「改图」这件事**——电商、设计、营销的素材管线是最先被替换的一环。

**面壁智能开源 MiniCPM-o 5.5：原生全双工全模态** — 面壁发布并开源 MiniCPM-o 5.5，称其为首个原生全双工全模态智能体模型，35B-A3B MoE 架构，把实时视听流、语音表达、深度思考与工具调用塞进同一条时间线，官方口径是刷新开源全双工全模态 SOTA、100B 参数以下最强全模态。所谓「全双工」不是能听也能说，而是**边听边说**——语音交互的延迟上限被重设，端侧助手与通话类应用的体验分档会从这条线开始。

**蚂蚁 inclusionAI 发布 LLaDA3.0-Air-Preview 千亿参数视觉语言模型** — 蚂蚁 inclusionAI 在 Hugging Face 上线 LLaDA3.0-Air-Preview，参数规模超过 1000 亿，采用 Self-Spec 自投机解码：用块扩散并行起草 token，再用单次自回归验证，不需要独立的草稿模型。这套路子的看点是**扩散语言模型终于甩掉了外挂草稿模型**，投机解码的加速红利可以落在自己身上；千亿参数的 VLM 走开源预览路线，也再次说明国内这一轮的竞争点在推理效率而非单纯堆参数。

**Kimi K3.2 Flash 上线 Fireworks，Harvey LAB 合约任务第一** — 月之暗面的 Kimi K3.2 Flash 上线 Fireworks serverless，支持 1M-token 上下文、图文输入与工具调用；在 Harvey LAB: Contracts 排名第一。此前该模型已登陆 OpenRouter（$0.30/M 输入、$1.20/M 输出，原生图像与视频输入），是 Moonshot 的首个 Flash 系模型，主打编码、推理与智能体任务的快速低成本档位。Flash 线已经进入**法务这类高价值文书任务**的真刀测评，说明「便宜模型」的定位正在往下压到专业场景。

---

*数据来源：AIHOT（aihot.news）`api/v1/items?limit=50`（本次 `dailies/latest` 与 `dailies/2026-12-31` 端点返回 SSL 失败未取到，改用 items 列表），接口须 `--compressed`（缺则 406）并需 `--resolve` 绕开本机 TUN 的 fake-ip。SpaceX 一事为《纽约时报》报道口径（经 AIHOT 转述），未独立核实；Redwood Research 数字为其自述估算；Qwen-Image-3.5 榜单与价格、MiniCPM-o 5.5、LLaDA3.0-Air 均为厂商或榜单方自述，未复测。配图 cover/9.webp（第 365 天 % 21 + 1）。*
