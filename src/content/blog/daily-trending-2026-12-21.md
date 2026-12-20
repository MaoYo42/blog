---
title: "今日开源热点与福利 | 2026-12-21"
description: GitHub Trending 热门项目、V2EX 社区热议话题、今日福利羊毛汇总。
date: 2026-12-21T10:00:00+08:00
categories:
  - 开源
tags:
  - GitHub
  - V2EX
  - Linux.do
  - 福利
  - 每日
cover: https://maoyo42.github.io/blog/img/cover/20.webp
---

冬至这一天榜单被「用代码拍片」和「本地开源替代」两条线占据：cinetic 继续登顶，google 的 GNM 人体模型与本地语音克隆 VoiceStudio 挤进前列，剩下是一水儿的 agent 技能包与安全工具。

## 🚀 GitHub 热门项目

按今日新增 star 排序（GitHub Trending 页面实测）：

1. **Leonxlnx/cinetic**（TypeScript，+1,368，赞助位）
   用代码生成电影级发布片与动效设计，由你自己的 coding agent 执导。
2. **google/GNM**（Python，+1,241）
   参数化人体模型与感知栈的开源生态，首个组件是 GNM Head。
3. **immich-app/immich**（TypeScript，+684）
   高性能自托管照片/视频管理，老牌钉子户持续在榜。
4. **debpalash/VoiceStudio**（Python，+656，赞助位）
   完全本地运行的开源 ElevenLabs 替代品，主打语音合成/克隆。
5. **sickn33/agentic-awesome-skills**（Python，+613，赞助位）
   3,823+ 个可复用的 AI agent 技能包，面向 Claude Code、Codex 等 harness。
6. **fastrepl/anarlog**（Rust，+532，赞助位）
   本地优先的开源 AI 会议记事本：无机器人入会、SQLite 本地存储、BYOK、Rust + GPUI 原生界面。
7. **openhackai/OpenHack**（TypeScript，+512）
   开源渗透测试 harness（安全工具，仅限授权目标/自有靶场使用）。
8. **google-research/harness2**（Python，+357）
   页面暂无简介，按原样记录。
9. **HiveForensics-AI/knolo-core**（JavaScript，+326，赞助位）
   让 AI agent 之间共享知识的开放框架。
10. **antirez/ds4**（C，+202）
   作者 antirez 出品的 DeepSeek 4 Flash / PRO 本地推理引擎，支持 Metal、CUDA 与 ROCm。

> 榜上前 5 席中有 4 席为赞助位（cinetic、VoiceStudio、agentic-awesome-skills、anarlog），新增 star 含曝光成分。OpenHack 属安全进攻类工具，正文已标授权风险。

## 💬 社区热议

**V2EX 热门**（`/api/topics/hot.json` 旧版接口经代理实测 9 条）：

- Anthropic 一出事，站里都静悄悄？
- 现在还有人使用 vim 吗？
- 90 年生程序员，经济下行下应当如何自处、怎么找备选求财之路？
- 招商业务换私人号码一直骚扰
- Codex 重置之后，GPT-6.3 Astra 被降智了……
- 自己做了个浏览器里能联机的搜打撤，想请 V 友帮忙试两局
- 为了充分利用 Gemini Ultra 订阅，做了个工具用 Google Drive 给电脑扩容 30T 磁盘空间
- 做 FDE 精力消耗过大太疲劳怎么缓解？
- 90 年老登程序员，有个产品想法未经市场检验，可否给点建议

情绪线是「职业焦虑 + 订阅算力榨干 + AI 模型降智体感」。**Linux.do** 本次 `/latest.json` 直连与经代理均超时，无数据跳过。

## 🎁 今日福利羊毛

- **Epic 喜加一《Graveyard Keeper》（守墓人）**：官方 freeGamesPromotions 接口（zh-CN／CN）实测当前 0 元档，窗口 2026-12-20T16:00Z→2026-12-21T16:00Z，即北京时间 **12-22 00:00 截止**，今天领还来得及。
- **Epic 圣诞神秘游戏接档**：接口同日返回 `Mystery Game 6 - Holiday Sale 2026` 即将开始，窗口自 2026-12-21T16:00Z（北京时间 12-22 00:00）起，24 小时一轮、游戏名未公布。
- **免费本地替代可顺手抄**：VoiceStudio（本地 ElevenLabs 替代，声称完全本地运行）与 anarlog（本地会议记事本，无机器人入会），一个省订阅一个省数据。
- 说明：`ds-search.sh` 本日返回空（exit 0 无内容），按规程走了一次 web_search 兜底，结果多为无日期的聚合页，未采用。

## 📝 一句话总结

周一盘面在「表达类工具 + 本地化开源替代」上继续发酵，V2EX 聊的是职业与经济周期的事，福利只需记住今晚 0 点前去 Epic 领《守墓人》。

> 核实说明：项目名、语言与今日新增 star 为本次 Trending 页面实测，未调 GitHub API 交叉核对总星；赞助位新增 star 含曝光成分；OpenHack 已标授权风险；V2EX 标题为旧版接口原文；Linux.do 为超时非空结果，未臆测；Epic 条目为官方接口实测，锁区与截止时间以商店页为准；VoiceStudio 的「完全本地」为项目自述。
