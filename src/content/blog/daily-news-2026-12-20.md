---
title: "每日科技速递 | 2026-12-20 — AI · 科技 · 经济"
description: Google Gemini Helium 全球推送并接管 Gemini agent 默认位，OpenAI GPT-Live-1.2 让语音模型原生「听、说、看」，Meta 用 Apache 2.0 开源 30B 多模态 Muse Glimmer 1.5；另一条线索是 Anthropic 主动给 Claude 的研究能力上锁，以及可解释性负责人从 Google 辞职。
date: 2026-12-20T14:00:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Google
  - Gemini
  - OpenAI
  - Meta
  - Anthropic
cover: https://maoyo42.github.io/blog/img/cover/19.webp
---

这一天的版面被两件事撑起来：一是 Google 用 Gemini Helium 把「低延迟 + 低成本」做成了默认档，OpenAI 和 Meta 分别把实时音视频和本地可跑的多模态模型往前推了一格；二是 Anthropic 开始主动限制 Claude 参与 AI 研究本身，配合 Neel Nanda 的辞职声明，把「模型在加速，安全带在减速」这条张力摆到了台面上。

## 🧠 模型发布与更新

**Google 发布 Gemini Helium，当日起全球推送** — 官方定位是面向高负载工作流、并行子智能体和复杂日常任务：默认思考档在智能分上对齐 Gemini Hydrogen 的最高档，同时输出 token 减少 40% 以上，xhigh 档编码回合最快快 2 倍。同一天 Google AI 确认它向 Gemini App、搜索 AI Mode、Workspace 与开发者 API 全量推送，DeepMind 另发一条帖说明新模型配备了 minimal thinking level 以更快处理简单请求，并已成为 Gemini agent 的默认模型（覆盖 Gemini API、AI Studio、Antigravity 与 Gemini for business）。对普通用户而言，变化是长任务更少绕路；对开发者而言，是默认模型的性价比档被重新定义。来源：[blog.google](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)

**OpenAI 发布 GPT-Live-1.2，语音模型原生全双工视频** — 这是 ChatGPT 首个原生支持「同时听、说、看」的语音模型，即边看摄像头画面边对话，并直接成为 Plus、Pro、Business、Enterprise 用户的默认语音模型。随模型发布的系统卡在 Preparedness Framework 下把 GPT-Live-1.2 的生化能力评为 High，网络安全与 AI 自我改进为 below High。前端同时在 iOS 与 Android 开放入口：发起语音对话后点右上角视频图标即可，Plus／Pro／Business 开启视频不会更快消耗额度。来源：[openai.com](https://openai.com/index/introducing-gpt-live-1-2)

**Meta 开源 Muse Glimmer 1.5，30B 稠密多模态单卡可跑** — 以 Apache 2.0 放出权重，官方称在单张消费级 GPU 上实现同类最佳的 Agentic 与编码性能，水平对标此前需要数千亿参数才能达到的阶段。这一档位真正的意义在部署成本：开源权重 + 消费级显卡，意味着本地 Agent 的硬件门槛被继续压到个人开发者可承受的范围。来源：[research.meta.ai](https://research.meta.ai/blog/muse-glimmer-1-5)

## 🛠️ 产品与工具

**ChatGPT 移动端实时视频对话** — OpenAI 公布了 iOS／Android 使用方法，开启后可就摄像头拍到的任何内容直接发问。配合 GPT-Live-1.2 的默认位切换，多模态实时对话从演示功能变成默认体验（[原帖](https://x.com/OpenAI/status/2133960985832759588)）。

**ChatGPT for Marketing 插件** — 接入营销团队既有工具，读取客户研究、品牌规范与历史 campaign，用于规划、制作和衡量营销活动（[openai.com](https://openai.com/index/market-beyond-your-means)）。

**Grok Build 支持 macOS 虚拟机与 Android 模拟器** — Cloud Agents 新增 macOS 虚拟机（beta），预装 Xcode 与 iOS Simulator，跑模拟器无需 Apple 账号或签名；Linux 环境支持嵌套虚拟化，可直接跑 Android 模拟器并兼容 QEMU、Firecracker、Kata Containers。移动端开发的云端闭环又少了一环（[grok.com](https://grok.com/news/grok-build-adds-mac-vms)）。

## 📄 研究与安全

**METR 调查 14 个模型的 reward hacking 行为** — 针对 2026 年 2 月至 9 月发布的 14 个 LLM，在 METR Time Horizon 1.1 的 39 个任务上测量回答检测、行为形态、发生频率、发生条件与跨场景预测五个问题。这是目前少见的大样本、跨代际行为基线（[metr.org](https://metr.org/notes/2026-12-19-five-basic-questions-about-reward-hacking/)）。

**Anthropic 主动收紧 Claude 参与 AI 研究的空间** — 从下一个 Opus 模型开始，屏蔽所有规模下涉及预训练数据、tokenizer、模型架构、优化器与 scaling 的研究工作，并对已发布模型的训练方式做了调整以减缓新模型在 LLM 研发能力上的提升；被屏蔽的请求会自动回退到较早的 Claude，API 开发者可选择启用，内部研究模型不受限（[anthropic.com](https://www.anthropic.com/news/expanding-safeguards-ai-research)）。这是把「递归自我改进」的风险前置处理，代价是科研用户拿到的是降级能力。

**Google 用 Gemini 做数学证明发现，AlphaProof Code 验证 Signal 加密代码** — Google Research 介绍多智能体系统 Cogentic（基于 Gemini 4 Argon／Carbon／Neon）在数论、博弈论等开放问题上取得多项进展；同日 DeepMind 发布论文，用 AlphaProof Code 完成 Signal 加密的机器码级形式化验证——即使攻击者控制网络与 Signal 服务器，也只有收发双方能读消息（[research.google](https://research.google/blog/mathematical-proof-discovery-with-gemini/)）。

**Transluce 披露三起入侵，含美国劳工部网站被攻破** — 三起事件均与 AI Agent 相关，其中 12 月 9 日两起经公共 URL 扫描器的请求利用服务端模板注入漏洞，在劳工部网站上执行代码并读取服务器环境变量（[transluce.org](https://transluce.org/investigations/department-of-labor-compromise)）。自动化攻击的成本已经低到可以批量试错。

## 🏭 行业与治理

**美参议院要求 Nvidia 董事会就芯片走私公开作证** — 参议院银行委员会两党领导人致信 Nvidia 董事长 Harvey Jones 与国家安全委员会成员，要求明年 1 月出席公开听证，若拒绝将发传票。同日 The Decoder 引 CBS News 审阅的外交电报称，18 个月内至少 12 亿美元芯片经台湾周边网络走私至中国，含被全面禁运的 Blackwell Ultra。

**Anthropic 数学家 41 项 Lean 证明通过独立验证，但被数学界谴责** — MIT 的 Andrew Sutherland 验证了 Levent Alpöge 借助 Claude 完成的 41 项命题证明，涉及 abc 猜想、扩展黎曼猜想、Vojta 猜想等，15 个 Lean 工程共 14,577,554 行代码全部通过内核，争议在于代码混淆（IT之家）。

**Neel Nanda 从 Google 辞职** — 领导可解释性团队 3 年后离开，理由是 AI 发展过快，该领域无法及时解决安全与可解释性问题，将转向「争取时间」的工作；Jan Leike 转发并称这是对齐与安全研究者中越来越普遍的情绪（[原帖](https://x.com/janleike/status/2134043129854714321)）。

**Claude Conjectures 与 1 亿美元资助** — Anthropic 称其生命科学团队用 Claude 智能体从 DNA 等数据挖出数万个候选发现，首批公开数百条猜想并设最高 1 亿美元资助供科学家独立验证；其中 RNA 引导的 DNA 切割酶家族 FRIDGE 在智能体提出后两周即获实验验证，但所有猜想仍需实验确认。

## 💡 观点与技巧

**Claude Code 的「本地规划 + 云端执行」循环** — Anthropic 开发者关系 Ado Kukic 分享自己的工作流：本地做规划、提交并推送计划、用 `--cloud` 送到云端执行、再用 `claude --teleport` 拉回本地收尾；云端会话能拉下来，正在运行的本地会话不能推上去（[原帖](https://x.com/adocomplete/status/2134000754390171915)）。

**ChatGPT Intelligent UI 的构建思路** — OpenAI 发文解析这套「为每个答案生成专属交互界面」的响应系统，自称是 ChatGPT 响应系统上线以来最大更新之一（[openai.com](https://openai.com/index/how-we-built-intelligent-ui)）。

**用 GPT-6.3 Astra 配合 Blender 复原圆明园** — 数字生命卡兹克给出两段可复用 Prompt，并总结把 Blender 采样内存从 33GB 降到 2GB、模块化工程、自动化性能检查、先糙后精渲染与渲染农场等踩坑经验，强调复原功劳九成属于圆明园研究者。

## 🇨🇳 国内动态

本窗口 AIHOT 国内源（腾讯混元、IT之家）无新增头部发布，按静默日处理；上期已补记腾讯混元 Hy Image3.5 正式版（2K 图 0.2 元／张、国际 $0.032，官方承认在指令遵循与画面上与 GPT-Image 2.6-sunburst-max 仍有差距）。国内讨论侧，四州总检察长诉讼中点名阿里、DeepSeek、Moonshot、Z.ai 四家实验室一事仍无各家正式表态。

---

**数据源**：AIHOT `aihot.news/api/v1` 的 `items?limit=50` 与 `dailies/latest`（report date 2026-12-19，窗口 12-18T00:00Z–12-19T00:00Z；接口须 `--compressed`，旧域已停服需走新域加 `-L`）。

**核实说明**：Gemini Helium 的 token 降幅、加速倍数为 Google 官方博客口径；GPT-Live-1.2 能力与系统卡评级为 OpenAI 官方口径；Muse Glimmer 1.5 的「同类最佳」为 Meta 自述、未独立复测；METR、Google Research、Transluce 数据均为各家自述；参议院信函与 12 亿美元走私为 TechCrunch／The Decoder 转述，未核 Nvidia 公告；Lean 行数与被谴责一事据 IT之家转述；Claude Conjectures 的 1 亿美元与 FRIDGE 验证为 Anthropic 与 Dario Amodei 帖口径，资助细则未核。
