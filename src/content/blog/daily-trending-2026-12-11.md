---
title: "今日开源热点与福利 | 2026-12-11"
description: GitHub Trending 热门项目、V2EX 社区热议话题、今日福利羊毛汇总。
date: 2026-12-11T10:00:00+08:00
categories:
  - 开源
tags:
  - GitHub
  - V2EX
  - Linux.do
  - 福利
  - 每日
cover: https://maoyo42.github.io/blog/img/cover/10.webp
---

### 🚀 GitHub 热门项目

按今日新增 star 排序（GitHub Trending 页面实测）：

1. **hindsightai/hindsight** — Python ｜ 今日 +2,236 ｜ Agent 记忆系统，"Hindsight: Agent Memory That Learns"。今日榜首，卖点是记忆会随使用变好，而不是靠把历史对话一直塞进上下文。
2. **magnitudedev/magnitude** — Rust ｜ 今日 +1,750 ｜ 把模型权重在 GPU、内存、SSD 三级之间切分，让普通 Mac 与 PC 也能跑起来，支持 Apple Silicon／NVIDIA／AMD／Intel 甚至纯 CPU。连续多日在前列，说明"本地跑得动"仍是刚需。
3. **XiaomingX/ai-money-maker-handbook** — CSS ｜ 今日 +1,193 ｜ AI 副业赚钱大集合，纯文档类项目。热度高但需自己判断其中案例的真实性，别把别人的收入截图当教程。
4. **PurpleDoubleD/locally-uncensored** — TypeScript ｜ 今日 +1,094 ｜ 桌面版本地 AI 一体机：对话、图像、视频生成加编码 agent 全在一个免费开源 App 里，Windows／Linux，免 Docker 免终端免云。
5. **zed-industries/gpui** — Rust ｜ 今日 +918 ｜ Zed 的 GPU 加速 Rust UI 框架，即时模式与保留模式混合。Zed 编辑器性能的底子。
6. **langbot-app/LangBot** — Python ｜ 今日 +845 ｜ 在聊天软件里干活的 AI agent，覆盖 Discord／Slack／LINE／Telegram／企业微信／公众号／飞书／钉钉／QQ／Matrix，可接 DeepSeek、Dify、n8n、Coze、Claude、Gemini、Ollama 等。
7. **mksglu/context-mode** — JavaScript ｜ 今日 +438 ｜ 本地插件，把工具输出挡在编码 agent 的上下文窗口之外，靠沙箱加 SQLite FTS5 检索，官方称上下文占用少 99%，支持 Claude Code、Codex、Gemini CLI、Copilot CLI 等十余个 agent，零遥测。
8. **NousResearch/hermes-agent** — Python ｜ 今日 +376 ｜ 会随使用成长的 agent 框架。

另有 **koala73/worldmonitor**（TypeScript，+357，实时地缘政治与航运风险看板＋REST API＋MCP server）、**elastic/elasticsearch**（Java，+233）仍在榜。

一句话读榜：今天没有新的模型，热的是**给 agent 减负的那一层**——记忆要不要复用、上下文要不要压缩、工具输出要不要外置。

### 💬 社区热议

**V2EX 热门**（`/api/topics/hot.json` 实测取到 10 条）：

- 你们公司有这样的人吗
- 115 网盘，18 年 VIP／800 元／无空间，值不值得上车，有没有跑路风险？
- 为啥我在 V2EX 逛了这么久，没有人向我主动推荐 WD-40？
- 真是离了大谱了，我司要求 Redis 挂了的情况下应用必须正常运行
- 北京高性价比、干净早餐（练薄肌）
- 小怪癖收集，我先来
- 兄弟，你屁股还好吗
- 我开始讨厌 AI
- 最近卸载了 codex 里 superpowers
- 免费开源的 V2EX 客户端上架了

情绪线挺清楚：一边是**长周期预付的信任焦虑**（18 年 VIP 到底是不是赌平台不跑路），一边是**对 AI 工具的疲劳**（"我开始讨厌 AI"、卸载别人推荐的 agent 套件）。

**Linux.do 热门**：`/latest.json` 直连与经代理 127.0.0.1:7890 均未返回 JSON（反爬挑战页），按流程跳过，不臆测内容。

### 🎁 今日福利羊毛

- **Steam《Call of Juarez》免费领取，截止 12 月 11 日**——就是今天，聚合站口径，领取前请以商店页"添加至账户"按钮为准，别只看第三方截图。
- **Epic 本周档期实测无 0 元游戏**：直接查 Epic 官方 freeGamesPromotions 接口（zh-CN／CN），当前在架促销只有折扣档（如《幽灵行者 2》-20%、《LISA: Definitive Edition》-55%、Monument Valley -35%、TerraScape -70%），没有 discountPrice 为 0 的条目。按往年节奏圣诞连送大约 12 月中旬起跑，但**名单未公布，网传清单不可信**，别提前许愿。
- **GOG 冬促限免**：聚合站整理的 GOG 老游戏限时免费仍在进行，通常 48–72 小时一轮，错过不补，看到就领。
- **AI 免费额度**：知乎那篇《这 46 个 AI 福利 2026 年还能白嫖》仍在更新，思路可用——优先领有明确截止日的大厂试用，别碰需要绑卡自动续费的中转站。

### 📝 一句话总结

今天开源榜的关键词是"省"——省显存、省上下文、省记忆；福利侧最实在的一条是 Steam《Call of Juarez》今天到期，Epic 圣诞连送还没起跑。
