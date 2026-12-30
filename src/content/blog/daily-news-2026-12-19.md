---
title: "每日科技速递 | 2026-12-19 — AI · 科技 · 经济"
description: "Google 一天连发：Gemini Helium 主打高并发低延迟、Gemini agent 默认模型换新、Cogentic 多智能体系统在数论与博弈论拿到证明；OpenAI 推 GPT-Live-1.2 全双工视频语音；Meta 开源 30B 稠密多模态 Muse Glimmer 1.5，单卡可跑。"
date: 2026-12-19T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Gemini
  - Google
  - OpenAI
  - Meta
  - 开源
cover: https://maoyo42.github.io/blog/img/cover/18.webp
---

12 月 18 日的主线是「同一天里三家的模型牌」：Google 把新模型 Gemini Helium 推上线，OpenAI 把语音模型做成能同时听、说、看的全双工视频版，Meta 则用 Apache 2.0 放开一个 30B 的稠密多模态模型，声称单张消费级 GPU 可跑出原先需要数千亿参数才有的水平。

## 🧠 模型发布与开源

**Google 发布 Gemini Helium：默认思考档对标 Hydrogen 最高智能分，输出 token 少 40%** — Google 发布 Gemini Helium，面向高负载工作流、并行子智能体和复杂日常任务。官方给出的数字是：默认思考档就能匹配 Gemini Hydrogen 的最高智能分，同时输出 token 减少 40% 以上，xhigh 档的编码回合最快快 2 倍。Gemini Helium 当日起向全球推送，覆盖 Gemini App、搜索 AI Mode、Workspace 和开发者 API（[Google Blog](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)）。

**Gemini agent 默认模型换新：加 minimal thinking level，代码编辑更干净** — Google DeepMind 同日宣布新模型上线，配备 minimal thinking level 以更快处理简单请求，代码编辑更干净、分析更锐利；在 Gemini App 里更擅长多步任务，并已成为 Gemini agent 的默认模型，同步在 Gemini API、Google AI Studio、Google Antigravity 及 Gemini for business 推出（[Google DeepMind](https://x.com/GoogleDeepMind/status/2133963961175314607)）。

**OpenAI 发布 GPT-Live-1.2：语音模型原生支持全双工视频** — OpenAI 的 GPT-Live-1.2 可同时听、说、看，并成为 Plus、Pro、Business 和 Enterprise 用户的 ChatGPT 默认语音模型。移动端用法是发起语音对话后点右上角视频图标，即可就摄像头看到的内容与 ChatGPT 对话；对 Plus、Pro 和 Business 用户，开视频不会更快消耗使用额度（[OpenAI](https://openai.com/index/introducing-gpt-live-1-2)）。

**Meta 开源 30B 稠密多模态 Muse Glimmer 1.5：Apache 2.0，单卡本地跑** — Meta 发布 30B 参数稠密多模态模型 Muse Glimmer 1.5，以 Apache 2.0 开源权重，在单张消费级 GPU 上实现同类最佳 Agentic 和编码性能，官方称达到此前需要数千亿参数模型才有的水平（[Meta AI](https://research.meta.ai/blog/muse-glimmer-1-5)）。

## 📄 论文研究

**Google 用 Gemini 驱动的 Cogentic 系统在数论、博弈论拿到多项证明进展** — Google Research 介绍其多智能体系统 Cogentic（基于 Gemini 4 Argon、Gemini 4 Carbon、Gemini 4 Neon），称在数学与理论计算机科学的多个开放问题上取得进展（[Google Research](https://research.google/blog/mathematical-proof-discovery-with-gemini/)）。

**DeepMind 用 AlphaProof Code 对 Signal 加密代码做机器码级形式化验证** — Google DeepMind 发布论文，称用 AlphaProof Code 数学证明了 Signal 的加密有效：只有发送方和接收方能读取消息，即使攻击者控制网络和 Signal 服务器（转引 [Rohan Paul](https://x.com/rohanpaul_ai/status/2133782186000310464)）。

**Google 论文：欧盟 DMA 搜索数据共享的匿名化措施不足** — Google Research 论文《How Not to Anonymize Search Logs》评估欧盟委员会依 DMA 要求的搜索数据匿名化技术措施，结论是不足以保护用户隐私（[Google Research](https://research.google/blog/why-europes-search-data-sharing-mandate-puts-users-privacy-at-risk/)）。

## 💡 技巧与观点

**卡兹克公开用 GPT-6.3 Astra 加 Blender 复原圆明园的完整工作流** — 作者给出两段可直接复用的 Prompt，并总结实例化把 Blender 采样内存从 33GB 降到 2GB、模块化工程、自动化性能检查、先糙后精渲染与渲染农场等踩坑经验；同时强调复原的功劳 90% 属于圆明园研究者（[数字生命卡兹克](https://mp.weixin.qq.com/s/S6P9gXTWy1r9B7qc46KfTQ)）。

**OpenAI 解析 ChatGPT Intelligent UI 是怎么做出来的** — OpenAI 发文介绍 Intelligent UI——可为每个答案生成专属交互界面的响应系统，被其称为 ChatGPT 响应系统上线以来最大更新之一（[OpenAI](https://openai.com/index/how-we-built-intelligent-ui)）。

**Neel Nanda 从 Google 辞职：AI 发展过快，需放缓开发、加快安全** — Jan Leike 转发其动态：Nanda 此前领导可解释性团队 3 年，认为该领域无法及时解决 AI 安全与可解释性问题，将转向「争取时间」的工作；Leike 称这是对齐与安全同事中越来越普遍的情绪（[Jan Leike](https://x.com/janleike/status/2134043129854714321)）。

---

*数据来源：AIHOT（aihot.news）2026-12-19 日报（窗口 12-18→12-19）；本页为 2026-12-30 补发（原定 12-19 07:15 的班次因模型上游连接失败缺档）。模型参数、价格与评测数字均为厂商自述口径，未独立复测。*
