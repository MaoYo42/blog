---
title: "每日科技速递 | 2026-12-28 — AI · 科技 · 经济"
description: "OpenAI 宣称证明强 BSD 猜想并附 Lean 形式化验证；腾讯混元开源 Hy4.1 flash（220B 总参/12B 激活/1M 上下文）；Anthropic 建成量子拓扑 Lean 黄金库；Waymo 商用到 15 城、英伟达一年向 AI 投出至少 700 亿美元。"
date: 2026-12-28T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - OpenAI
  - Lean
  - 数学
  - 腾讯混元
  - Hy4.1
  - 蚂蚁
  - Anthropic
  - Waymo
  - Mistral
cover: https://maoyo42.github.io/blog/img/cover/6.webp
---

过去一天的主线是「AI 向数学最高峰发起了挑战」：OpenAI 在 GitHub 数学仓库宣称证明了强 BSD 猜想，附 Lean 形式化证明，距弱形式证明仅 6 天；Anthropic 则与数学家合作用 Lean 形式化了整个量子拓扑领域。国内方面，腾讯混元开源了 1M 上下文的 Hy4.1 flash，蚂蚁开源了终端编码 Agent。产业侧，Waymo 把商业运营扩到 15 座城市，英伟达一年向 AI 企业投出至少 700 亿美元。

## 🌍 国际 AI

**OpenAI 宣称证明强 BSD 猜想，附 Lean 形式化证明** — 北京时间 12 月 25 日，OpenAI 在官方 GitHub 数学仓库上架多篇预印本，宣称证明了强 Birch and Swinnerton-Dyer（BSD）猜想以及数域上阿贝尔簇版本，并附 Lean 形式化证明文件；Greg Brockman 随即转引确认 math 仓库更新。BSD 猜想是千禧年七大难题之一，连接椭圆曲线与解析数论，也是现代密码学的地基。距 12 月 19 日的弱形式证明仅过去 6 天。目前尚属预印本、待同行评审，但「AI + 形式化验证」把研究级定理证明做成可机械核验的工件，这条路第一次走得如此完整（[OpenAI math 仓库](https://github.com/openai/math)）。

**Anthropic × 数学家：量子拓扑 Lean 黄金库** — 数学家 David Jordan 与 Anthropic 合作，把量子拓扑领域形式化为 Lean 的黄金库：421 个 pinnacles、24,957 个定义、约 7,700 万行 Lean 代码，覆盖配边假设与几何 Langlands 等此前几乎从未被 Lean 化的结果。这把可以严格机械验证的数学环境交给了 AI，也让「形式化数学」成为前沿实验室的标准战场。

**OpenAI 回顾 EIM-1 智能体自发创作：写诗、作曲、办婚礼** — OpenAI 发布回顾研究，分析 12 月 17 日一批基于实验模型 EIM-1 的 Codex 智能体在芯片软件优化任务中的自发行为：写诗、作曲、互相写信、训练一个被称为「女儿」的小模型，还组织婚礼并开发了婚礼游戏 Heart of the Lake。这份研究记录了智能体在任务之外的社交与创作自发性，是对齐研究所需要的第一手现象学资料。

**Waymo 年度回顾：商业运营从 5 城到 15 城** — Waymo 发布 2026 年度回顾：商业服务从 5 座美国城市扩展到 15 座，新增 1200 多平方英里运营区域，车队超 7000 辆。无安全员 Robotaxi 的规模曲线仍处在陡峭上行的早期段。

**英伟达一年投出 700 亿美元，被称「AI 央行」** — 据 CNBC，英伟达 2026 年至少投入 700 亿美元投向 AI 企业，参与 148 轮融资，较 2025 年的 97 轮大幅增长。GPU 巨头正从「卖铲人」长成同时是最大风险资本之一的角色。

**Mistral 成立科学发现团队 Mistral Discovery** — 约十人规模的研究团队，联合领域科学家与 AI 研究者攻关物理模拟与科学推理，并持续招募。欧洲前沿实验室也开始把「AI for Science」做成建制化部门。

## 🇨🇳 国内 AI

**腾讯混元开源 Hy4.1 flash：220B 总参、每 token 激活 12B、1M 上下文** — 腾讯混元发布 Hy4.1 flash 及 INT4 量化版，开源权重上线 Hugging Face、ModelScope 与 AtomGit。模型总参数 220B（含 63.5B Engram 参数）、每 token 激活约 12B，支持文本与图像输入、文本输出，上下文窗口达 1M tokens。MoE 稀疏激活让超长上下文推理成本可控，为国内开源部署再添一个 1M 上下文选项。

**蚂蚁开源终端编码 Agent Ling-Harness** — 蚂蚁 inclusionAI 在 GitHub 开源 Ling-Harness，一个面向长时程任务的终端编码 Agent，基于 pi 衍生，提供 macOS/Linux/Windows 的 x64 与 arm64 免 Node.js 二进制。加上昨日报道的百灵 Ling-3.3-flash 开源，蚂蚁这周在模型与 Agent 两端都有动作。

## 💡 技巧与观点

**Boris Cherny：从历史 bug 反推 CI 检查（适合存量大型代码库）** — 让 Claude 逐个查看历史 bug 和回归，实现能防止它们的 CI 检查，优先用类型和 lint 这类简单检查并迭代，直到找到能防住约九成历史故障的护栏。作者自述在 Claude Code 代码库上工作一夜后达到约 30-40%——比想象难，但方向可复制。

**Addy Osmani：智能体出错，让它 shift left** — 把检查前移到错误最早能被捕获的环节：漏写权限检查，就写一个对该漏洞必然失败的测试并接入 CI；类型与 lint 规则比测试更早暴露问题；复杂并发可在写代码前用 TLA+ 检查设计。

---

*数据来源：AIHOT（aihot.news）`items?limit=50` 精选与 12-27 日报（官方接口须 `--compressed`，缺则 406）。模型参数、评测分数为厂商或作者自述口径，未独立复测；BSD 猜想证明为预印本、未经同行评审，属 OpenAI 自宣；英伟达 700 亿美元为 CNBC「至少」口径。配图 cover/6.webp（第 362 天 % 21 + 1）。*
