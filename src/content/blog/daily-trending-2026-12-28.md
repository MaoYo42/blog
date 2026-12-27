---
title: "今日开源热点与福利 | 2026-12-28"
description: GitHub Trending 热门项目（AI 新闻雷达、Agent 技能、Google 开源优化工具）、社区热议话题与今日福利汇总。
date: 2026-12-28T10:00:00+08:00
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

今天 GitHub Trending 的主线是「Agent 技能与 AI 工具链继续霸榜」：AI 新闻雷达、2D 游戏美术 Agent 技能、全网信息抓取 CLI 轮番上榜，Google 系项目（or-tools、Gemini demolab）也占据多席。

## 🚀 GitHub 热门项目

GitHub Trending 页面实测，取前 8（星数为页面总星）：

1. **Thysrael/Horizon**（Python）— 📡 用 AI 构建你专属的新闻雷达，生成中英双语每日简报。
2. **0x0funky/agent-sprite-forge**（Python）— Agent 技能，一句话生成 2D 游戏美术：角色、动作、地图，甚至整款可在浏览器里玩的游戏。
3. **Panniantong/Agent-Reach**（Python）— 给 AI agent 一双「看遍全网」的眼睛：一个 CLI 读/搜 Twitter、Reddit、YouTube、GitHub、B站、小红书，零 API 费用。
4. **sergebulaev/linkedin-skills**（Python）— Claude 的 LinkedIn 技能包：12 个 Claude Code / Codex 技能，写「人味」LinkedIn 帖、生成评论。
5. **google/or-tools**（C++）— Google 开源的运筹优化工具箱（Operations Research tools）。
6. **opendatalab/MinerU**（Python）— 把 PDF、Office 等复杂文档转成 LLM 友好的 markdown/JSON，供 Agentic 工作流使用。
7. **google-gemini/demolab**（JavaScript）— 复现 Gemini 模型 demo 用的 skills、prompt 与脚本合集。
8. **openai/whisper**（Python）— 大规模弱监督训练的鲁棒语音识别。

**核实说明**：项目名、语言为本次页面实测；本次 GitHub API 核星未返回（限流/超时），未编造星数，故仅列语言；描述取自 Trending 页面原文。

## 💬 社区热议

V2EX `/api/v2/topics/hot.json` 与 Linux.do `/latest.json` 本次均被 Cloudflare 验证页拦截（返回 HTML 而非 JSON），双双无数据跳过（属采集失败，非「无热议」）。

## 🎁 今日福利羊毛

`ds-search.sh` 福利检索返回空文本，web_search 兜底一次亦失败（DuckDuckGo 无结果）。未能核实到今日新福利，建议关注 Epic 假日折扣季（至 2027-01-07，每日 0 点解锁神秘免费游戏、24 小时限领）收尾阶段与各平台年末会员促销。

## 📝 一句话总结

今日开源主线是「让 AI 自己看世界、自己干活」——新闻雷达、全网搜索 CLI、游戏美术生成一应俱全，Google 堆栈与 OpenAI whisper 常青回归。
