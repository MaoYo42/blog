---
title: "今日开源热点与福利 | 2026-12-25"
description: GitHub Trending 热门项目（多智能体舰队 Orca、NVIDIA 电脑操作 Agent NOCA）、V2EX/Linux.do 社区热议、今日福利羊毛汇总。
date: 2026-12-25T10:00:00+08:00
categories:
  - 开源
tags:
  - GitHub
  - V2EX
  - Linux.do
  - 福利
  - 每日
cover: https://maoyo42.github.io/blog/img/cover/1.webp
---

今天 GitHub Trending 的主线是「订阅额度当燃料的多智能体舰队」：stablyai/orca 用 3,000+ 今日新增 star 登顶，NVIDIA/NOCA 与 kalil0321/reverse-api-engineer 紧随其后，Agent Skills 类项目在 18 条候选里占到四席。社区侧 V2EX 与 Linux.do 的接口今日均超时无数据，福利则仍是 Epic 假日免费游戏的一线情报。

## 🚀 GitHub 热门项目

按今日新增 star 排序（GitHub Trending 页面实测，18 条候选中取 8）：

1. **stablyai/orca**（TypeScript，+3,015）— 用你自己的订阅（Claude Code、Grok、Agy、Codex 等）跑一支机器人舰队，桌面、移动端与远程运行时都可用。
2. **NVIDIA/NOCA**（Python，+1,654）— NVIDIA Open Computer Agent：面向桌面、浏览器与终端的 computer-use agent 及命令行工具，跑在隔离的目标机上。
3. **kalil0321/reverse-api-engineer**（Python，+1,391）— 把任意网站逆向成带类型的 API 客户端，适配 Claude Code、Codex、Cursor 与 OpenCode。
4. **nextlevelbuilder/ui-ux-pro-max-skill**（Python，+1,267）— 给构建流程补上「设计智能」的 AI skill。
5. **pingdotgg/t3code**（TypeScript，+1,050）— 在任何电脑或手机上操控 Claude Code、Codex 等。
6. **google-gemini/demolab**（JavaScript，+550）— 用来搭建和复现 Gemini 模型 demo 的 skills、prompt 与脚本。
7. **hacksider/Deep-Live-Cam**（Python，+447，赞助位）— 单张图片即可实时换脸与一键视频深度伪造；**人脸伪造类工具，使用需注意法律与平台风险**。
8. **alibaba/open-code-review**（Go，+440）— 阿里规模上验证过的代码审查工具，确定性流水线 + LLM Agent 混合架构，精确到行级意见。

其他值得一看：anthropics/sandbox-runtime（TypeScript，+429，OS 层文件系统与网络限制的轻量沙箱，无需容器）、earendil-works/pi（TypeScript，+424，统一 LLM API + agent loop + TUI + coding agent CLI）、anthropics/skills（Python，+417，Agent Skills 公开仓）、fastrepl/anarlog（Rust，+378，赞助位，本地优先的 AI 会议记事本，SQLite + BYOK）、Thysrael/Horizon（Python，+360，AI 新闻雷达，中英文每日简报）、google/skills（Python，+265，Google 产品的 Agent Skills）。

**今日风向**：Orca 登顶说明「把订阅额度集中调度」已成刚需——不再是一个 agent，而是一支按订阅计费的 bot 编队；Agent Skills 类四席（ui-ux-pro-max-skill、anthropics/skills、google/skills、demolab）说明 skills 生态仍在扩散；沙箱与审查两条护栏线（sandbox-runtime、open-code-review）同日上榜，与昨天的 NOCA 呼应。

## 💬 社区热议

**V2EX 热门**：`/api/v2/topics/hot.json` 直连与经代理均超时，今日无数据，跳过。

**Linux.do 热门**：`/latest.json` 直连与经代理均返回空响应，今日无数据，跳过。

## 🎁 今日福利羊毛

- **Epic 假日每日神秘游戏**：Epic 冬季假日免费游戏活动仍在进行，按往年节奏为北京时间每日 0 点解锁、24 小时限领，一直送到 1 月初，同时假日特卖进行中（至 2027-01-07）。具体当日游戏名以 Epic 商店页为准（第三方聚合站 dogdrip 提供免费游戏月历）。
- **AI 工具限免额度（第三方核实清单）**：据 12-24 更新的清单，WorkBuddy 的 Kimi 免费通道到 12-26、七牛与 SCNet 每日免费 Token 到 12-31 截止——限时活动，过期即止，领取前先确认官方页。
- **主机档**：PS+ 一档 2026 年 12 月会免游戏已开放领取，PlayStation 用户月初别忘入库。

**核实说明**：项目名、语言与今日新增 star 为本次页面实测，未调 GitHub API 交叉核对总星；赞助位新增 star 含曝光成分；Deep-Live-Cam 属人脸伪造工具已标风险；V2EX 与 Linux.do 为超时/空响应，非「无热议」；Epic、AI 限免清单与 PS+ 会免均为第三方聚合与清单自述，截止时间与锁区以官方页为准。

## 📝 一句话总结

今天的关键词是「编队」：一个人调度一群 bot 的时代开始了，而沙箱与代码审查是配套的刹车。
