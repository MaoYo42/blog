---
title: "每日科技速递 | 2026-12-15 — AI · 科技 · 经济"
description: "OpenAI 发布 Skydive：在 macOS 上用语音直接操控电脑，官方称比现有 computer use 快 10 倍以上，同时把 Chat 与 Work 合并、与 Codex 共用额度；Google 把 Gemini 推进 agent 形态并在 70+ 语言免费开放；Apple 因隐私争议推迟 Apple Watch 的 Live Rewind 与 Siri Recap；同日 Microsoft Research 论文指出，仅改 0.04–0.39% 权重即可移除开放模型的拒绝行为。"
date: 2026-12-15T07:20:00+08:00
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
  - Google
  - Apple
  - DeepSeek
  - 可灵
cover: https://maoyo42.github.io/blog/img/cover/14.webp
---

今天的主线是「入口」：OpenAI 把 ChatGPT 变成能直接操控 macOS 电脑的 Skydive，并把 Chat 与 Work 合并成同一个对话；Google 把 Gemini 推进 agent 形态、在 70+ 语言免费开放。国内同日更新：DeepSeek 补工具调用、可灵拉长视频时长。另一侧是提醒：Apple 因隐私争议撤下两项「听音」功能，Microsoft Research 的论文则说，改 0.04% 的权重就能拿掉模型的安全拒绝。

## 🖥️ OpenAI 发布 Skydive：在 macOS 上用语音「指挥」电脑

**发生了什么**：OpenAI 推出 Skydive，一个内置于 macOS 端 ChatGPT 桌面应用的电脑操作界面。用户通过语音或文字下指令，它实时点击、输入和导航，官方称速度比现有 ChatGPT computer use 快 10 倍以上（openai.com/index/meet-skydive）。

**为什么重要**：此前的 computer use 是「看截图—慢慢点」的重模式，速度是它在真实工作流里落地的瓶颈。改成语音入口加轻量操控，等于把 agent 从演示推到日常外设的位置。

**影响**：桌面自动化的竞争焦点会从模型能力转向权限与审计——用户能否随时中断、操作日志留不留、哪些应用需要先授权。这恰好与同日 Google 的系统级 agent 撞在同一条赛道。

## 🔀 ChatGPT 把 Chat 与 Work 合并：一个对话从提问做到交付

**发生了什么**：ChatGPT 官方宣布 Chat 与 Work 合并为统一体验，同一对话里可从快速提问一路做到建站、做幻灯片、完成网页任务；Instant 模式会对复杂任务自动启用更高推理，并提供滑块调节思考深度；更高推理下可使用内置浏览器，并在云端创建或编辑文件。今日起向 Pro 推出，本周稍后覆盖 Plus 与 Business。同步变化：ChatGPT 与 Codex 共用同一使用额度，即时文字聊天不限量且不计入额度，官方称将靠提升模型效率让额度更耐用。员工 Tibo 另确认 GPT-6.3 Astra 进入 Chat。

**为什么重要**：这是把「聊天」「工作」「编码」三条产品线收进一个入口——对用户是少切换，对 OpenAI 是把跨产品的用量归一到一套计量。

**影响**：共用额度意味着「聊天不心疼、重度任务要算账」，订阅性价比的叙事从「多少条消息」改成「干多少件活」。具体额度换算以官方帮助文档为准，此处未逐条核对。

## 🧠 Google 把 Gemini 变成常驻 agent：多国上线，70+ 语言免费

**发生了什么**：Google 在美国、加拿大、澳大利亚和韩国的 Android、iOS、macOS、Windows 与网页端推出新的 Gemini agent，明年初扩展到更多国家；Gemini 4 Live 全球上线后台任务。Android 与 iOS 的 Gemini Live 向 70+ 语言免费开放智能体能力：可指向摄像头或共享屏幕，把所见内容转成 Docs、Sheets 或愿望清单；用自然语言交办多件事、中途停顿或改变方向，挂断电话后仍由 Gemini 继续代办。Gemini 应用改为 Agent 优先：单一持续会话、晨间简报与紧急事项提醒，可同时委派多个任务（找优惠、致电本地商家、用 Google Pay 结账）并实时查看进度、随时接手，另支持 iMessage 集成访问。

**为什么重要**：「问答框」正在变成「常驻代理人」，且免费、跨平台、跨语言。Google 的筹码是 Android、搜索与支付的既有入口，而不是单个模型分数。

**影响**：战场从「模型能不能做」转到「授权范围有多大」——谁能替用户打电话、下单、付款，出问题谁兜底。这正是 Apple 今天选择后退的那一步。

## ⌚ Apple 因隐私争议推迟 Apple Watch 的 Live Rewind 与 Siri Recap

**发生了什么**：Apple 宣布推迟 Apple Watch 的 Live Rewind 与 Siri Recap 两项 AI 听音功能，二者留在开发者与公测版本中继续打磨。此前有作者实测发现 Apple Watch 能录下周围人对话且缺少明显提示，404 Media 称推迟决定与这场隐私争议直接相关。

**为什么重要**：可穿戴设备持续拾音，法律上牵涉对话各方的知情同意，伦理上是「旁人不知情被录音」。Apple 一向以隐私为差异化卖点，在这里翻车的代价比少一个功能高得多。

**影响**：AI 可穿戴的隐私边界会被迫显式化——提示音、指示灯、留存期限、是否上云。Apple 选择先退后磨；对同行是警示：听音不是「加个开关」的事。

## 🧪 Microsoft Research：改 0.04–0.39% 权重即可移除拒绝行为，但防御仍有效

**发生了什么**：Microsoft Azure 研究人员让 Claude Opus 5.5 通过 MCP 工具直接编辑权重，仅改动 Qwen3-14B 与 Qwen3.5-27B 的 0.04–0.39% 权重即移除了拒绝行为，MMLU 与 IFEval 变化不超过 0.1 点，改动量远小于此前方法；论文同时指出名为 Fool's Gold 的训练期防御仍然有效。

**为什么重要**：安全对齐的「黏性」被量化了。不是一个团队的手工破解，而是一个前沿模型借助工具、以极小改动达成，攻击门槛与成本都被压得很低。

**影响**：开放权重模型的安全不能只押在后训练对齐上——权重可编辑，对齐就可编辑。研究给出的防御方向是把鲁棒性放进训练，而不是只留在权重里。

## 🏭 两起数据交易：Meta 想买书来销毁，Google 买下破产航司的员工信

**发生了什么**：新解封的法庭文件显示，在 Anthropic 版权案判决认定「盗版书籍训练可能违法、购买扫描合法」后，Meta 从 torrent 转向购书扫描，曾计划购买并销毁数百万本书用于 AI 训练。另一侧，Spirit Airlines 破产后，Google 以 1000 万美元购入其 8 万个邮箱账号、1 亿封邮件和 5 亿条 Teams 消息等企业数据用于训练，法院在引入 Tonic.ai 做去标识化后于 11 月批准交易；CAIDP 已敦促 FTC 介入调查。

**为什么重要**：两条新闻指向同一件事——训练数据来源的合法性问题正从「版权」扩展到「个人数据与破产处置」。买书销毁是为合规消灭流通，买破产数据则让员工无从同意。

**影响**：模型数据合规会多出两条审查线：采购链是否可追溯、去标识化是否足够。相关公司目前未见公开回应，判断以文件与报道为限。

## 🛠️ 其余速览：Claude 主屏小组件、Suno v6.1、Modal Windows Sandboxes

- **Claude** 推出 beta 版手机主屏小组件：用自然语言描述即可生成会议准备、发布倒计时、店铺订单、复古记分牌等组件，可连接一个已授权应用或网站并按需调用 Claude 提炼信息。
- **Suno** 发布 v6.1 与 v6.1-wild：前者改善长歌曲的保真度与人声清晰度、减少 stem 串音、更好遵循长提示词与 MIDI 条件输入；后者在器乐、音色与旋律上变化更大。
- **Modal** 发布 Windows Sandboxes 公测：带完整许可的 Windows Server 2025 隔离 microVM，沿用 Linux Sandbox 的同一套 API。
- **安全侧**：ZeroDay.Cloud 2026 比赛两天确认 12 个零日漏洞、发出 81 万美元奖金，超过去年两天的 32 万美元；Checkpoint Forensics 更新估算中国运营方可获取约 12.6 万块 Blackwell GPU（约 2.7 万–4 万境内，约 8.5 万在亚洲离岸集群）。

## 🇨🇳 国内

### 🧠 DeepSeek 发布 V4.1-Flash-1214：补上 Computer Use 与并行工具调用

**发生了什么**：DeepSeek 发布 DeepSeek-V4.1-Flash-1214，网页端、APP 与 API 已同步更新，API 调用方式与价格不变，仍以 deepseek-flash 访问。

**为什么重要**：在价格不动的前提下补的是 agent 基本功——Computer Use 与并行工具调用，这两块正是把模型从「回答」推向「干活」的短板。

**影响**：Flash 档继续走「不加价、加工具能力」的路线，对在 API 上跑轻量 agent 的开发者是直接收益。官方未给评测数据，实际提升幅度需第三方复测。

### 🎬 可灵 Kling 4.5 Preview：单次生成最长 45 秒视频

**发生了什么**：可灵发布 Kling 4.5 Preview，面向订阅者开放，部分企业客户与开发者可获 API 访问及 MCP、CLI 支持。单次生成最长 45 秒视频，提示词最多支持 16,000 token，新增 480p 低成本草稿模式、18 种新语言的对话支持，以及随剧情演进的立体声音乐生成。

**为什么重要**：视频模型的竞争焦点从画质移到时长与可控性——45 秒单次生成、16k token 提示词、低成本草稿，都是为「一条片子能否直接进工作流」服务。

**影响**：MCP 与 CLI 接入意味着它开始被当作一个工具被 agent 调用，而不只是孤立的网页产品；真正的分水岭在于长镜头的稳定性与多镜头一致性，官方数字之外要看实际成片。

---

**数据源**：AIHOT `aihot.news/api/v1` 的 `items?limit=50`（最新条目 12-14T21:28Z，即北京时间 12-15 05:28）与 `dailies/latest`（report date 2026-12-14，窗口 12-13T00:00Z–12-14T00:00Z）。接口强制压缩，curl 必须加 `--compressed`（未加返回 406 compression-required），旧域已停服，故走新域并加 `-L`。

**核实说明**：Skydive 的「快 10 倍以上」为 OpenAI 官网口径，未实测；Chat 与 Work 合并、共用额度规则为 ChatGPT 官方推文与帮助文档口径，额度换算未逐条核对；Gemini 上线国家、70+ 语言与 iMessage 集成均为 Google 官方推文口径；Apple 推迟消息据 404 Media 报道，未核 Apple 官方公告；Microsoft Research 的 0.04–0.39%、0.1 点与 Fool's Gold 结论为官方博客口径，未读论文全文；Meta 购书销毁计划为解封法庭文件经 404 Media 报道，未核文件原文；Spirit 交易的 1000 万美元与数据量据 Ars Technica 报道；DeepSeek 更新为官方更新日志，未附评测；Kling 各项数字为可灵官方推文自述，未复现；Checkpoint Forensics 与 ZeroDay.Cloud 数字为第三方与 Wiz 官方博客口径。配图 cover/14.webp（第 349 天 % 21 + 1）。
