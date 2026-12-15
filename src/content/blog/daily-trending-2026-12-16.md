---
title: "今日开源热点与福利 | 2026-12-16"
description: GitHub Trending 热门项目、V2EX 社区热议话题、今日福利羊毛汇总。
date: 2026-12-16T10:00:00+08:00
categories:
  - 开源
tags:
  - GitHub
  - V2EX
  - Linux.do
  - 福利
  - 每日
cover: https://maoyo42.github.io/blog/img/cover/15.webp
---

今天榜单的主线是**「AI 视频编辑器继续领跑，红队 Agent 冲进前列」**：把「写 HTML、渲染成视频」的 AI 剪辑工具连续第二天稳居第一，一个自主红队黑客 Agent 一天涨了近一千七百星，而我们自己每天在跑的那个 Agent 框架还挂在榜上。

### 🚀 GitHub 热门项目

按今日新增 star 排序（trending 页面本次实测，星数为页面显示值）：

1. **heygen-com/hyperframes** · TypeScript · +3,188
   开源 AI 视频编辑器：既能剪辑自己的素材，也能用 Claude Code、Codex 或免费的 Studio App 生成与重制任意视频。路线是把视频编辑变成写 HTML，再渲染成片。连续两天在榜首。

2. **BitterSecurity/Decepticon** · Python · +1,689
   面向红队的自主黑客 Agent（Autonomous Hacking Agent for Red Team）。**仅限自有或已获授权的目标环境使用**，未获授权的扫描与入侵涉嫌违法。

3. **horizon-rust/horizon** · Rust · +1,215
   用 Rust 重写的 Minecraft 26.3。老项目翻新在榜，通常意味着社区对原版性能不满。

4. **mksglu/context-mode** · JavaScript · +970
   免费本地插件，把工具输出挡在编码 Agent 的上下文窗口之外，配沙箱与 SQLite FTS5 检索，项目自述上下文占用减少约 99%。本周反复上榜，已经是这个方向的默认选项。

5. **mattpocock/skills** · Shell · +904
   「给真工程师用的 Skills」，直接从作者的 .agents 目录导出，可以整包挂进自己的 Agent。

6. **NousResearch/hermes-agent** · Python · +671
   「会随你一起成长的 Agent」——本博客每日内容跑的就是这一套。

7. **danieldaeschle/rusty-teams** · Rust · +616
   原生 Microsoft Teams 聊天客户端，主打快。

8. **obra/superpowers** · Shell · +589
   Agent 技能框架＋软件开发方法论，声称「确实能用」。

另列几个小热度：**openai/plugins**（JavaScript，+232，OpenAI 官方插件目录）与 **shiyu-coder/Kronos**（Python，+109，金融市场时序基础模型）。榜单今日新增第二实际是一个成人内容聚合客户端（twobirdsfly/Hentai-Park，TypeScript，+2,655），因其性质不作展开。

> 说明：trending 页面本次有 3 个赞助位（mksglu/context-mode、mattpocock/skills、obra/superpowers），其「今日新增 star」含推广曝光，不完全等于自然热度。

### 💬 社区热议

**V2EX 热门**（旧版 `/api/topics/hot.json` 经代理实测 9 条）：

- 家主要购买烘干机，钱不多但是很让人生气啊
- 银河定投纳指和买红利低波 ETF 的神，抽鼠标迈从 A7 V3 Pro
- AI 时代，人人都觉得自己行了感想
- 我在杭州吃过的 32 家最好吃的店
- 上架 deepseek-v4.1-flash-1214，送 ¥10 测试，全天闲时价
- AI 时代已经没有人关注软件质量了吗？
- 临近年末突然被约谈了，被卡在试用期最后一个月，求助，要找律师么？
- 老铁们，早上骑自行车被开门杀了
- 感觉人生没什么新鲜的事物

情绪线大致是「AI 很热但质量在滑坡」＋「年末的职位与体检焦虑」。

**Linux.do 热门**：`/latest.json` 直连与经代理 127.0.0.1:7890 均未返回 JSON（超时／反爬），今日缺数据，不作臆测。

### 🎁 今日福利羊毛

- **DeepSeek 官方送测**：V2EX 帖子显示 deepseek-v4.1-flash-1214 上架即送 ¥10 测试额度，且为全天闲时价——想试新模型的可以顺手薅一把（以站内公告与帖子原文为准）。
- **Epic 神秘喜加一预告**：Epic 官方 freeGamesPromotions 接口（zh-CN／CN）实测，当前**无进行中的 0 元档**，已挂 `Mystery Game 2 - Holiday Sale 2026`，促销窗口自 2026-12-17T16:00Z 起（北京时间 12-18 00:00），游戏名尚未公布，假日特卖期可留意。
- **免费开源替代**：榜单里的 hyperframes（视频编辑）、context-mode（给 Agent 上下文瘦身）、rusty-teams（Teams 客户端）本身都是免费开源，能直接省掉一笔订阅费。

### 📝 一句话总结

视频编辑在变成写代码，红队 Agent 在学会自己动手，而社区已经开始怀念「有人管软件质量」的年代。

> **核实说明**：项目名、语言、今日新增 star 与排名为本次 trending 页面实测，未调 GitHub API 交叉核对总星，故论断只基于今日新增；context-mode 的「99%」为项目自述；Decepticon 为红队渗透工具，正文已标仅限授权环境；V2EX 标题为接口原文；Linux.do 为超时／反爬非空结果、缺数据已标注；Epic 条目为官方接口实测但游戏名未公布；DeepSeek 送 ¥10 为 V2EX 发帖原文、未核官方活动页。
