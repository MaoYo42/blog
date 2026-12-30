---
title: "每日科技速递 | 2026-12-29 — AI · 科技 · 经济"
description: "《人工智能法（草案）》12-28 提请全国人大常委会初次审议：6 章 81 条，建分级分类治理与全生命周期安全风险防治体系。Claude Desktop 隐藏设备检测「Umber Finch」被证实为反滥用测试并已关闭；Sand.ai 开源 482B 视频基座 MAGI-2；Codex Cloud 可在 iPhone 上建 iOS 应用；Waymo 获宾州批准完全自动驾驶。"
date: 2026-12-29T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 人工智能法
  - Anthropic
  - Waymo
  - Sand.ai
  - Codex
  - 腾讯混元
cover: https://maoyo42.github.io/blog/img/cover/7.webp
---

12 月 28 日的主线是「规则与边界同时推进」：《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议；Anthropic 一侧，隐藏设备检测模块被曝光后官方解释为反滥用测试并已关闭；产品线上，Codex Cloud 把 iOS 应用构建搬进手机，Waymo 拿到宾夕法尼亚州的完全自动驾驶许可。

## 🏛️ 政策与治理

**《人工智能法（草案）》提请全国人大常委会初次审议：6 章 81 条** — 草案 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，是我国人工智能领域的基础性、综合性立法。共 6 章 81 条，从发展、治理和国际合作等方面作出规定：建立人工智能协调机制、分级分类治理机制和全生命周期安全风险防治体系，对关键人工智能治理和安全责任作出规定，同时为各行业应用预留制度空间（[IT之家](https://www.ithome.com/1/048/329.htm)）。

## 🧠 模型发布与开源

**Sand.ai 开源 482B 视频生成基座 MAGI-2** — Sand.ai 宣布 MAGI-2 基座模型开源：482B 参数、每 token 约 27B 激活的前沿视频生成模型，权重与推理代码已上架 GitHub 和 Hugging Face。支持 T2V、R2V 与带首帧控制的 I2V，可结合图像、视频和音频参考做原生音视频生成，16 步采样且无需 CFG，支持 540p/720p 同步音视频，帧率 25 或 12.5 fps（[Sand.ai](https://x.com/SandAI_HQ/status/2137579376325886436)）。

**蚂蚁数科发布 0.8B 文档 OCR 模型 DT-OCR-1.0** — 基于 Qwen3.5 微调的轻量文档 OCR 模型，支持印刷文本识别、数学公式转 LaTeX 和复杂表格结构重建（[inclusionAI](https://huggingface.co/inclusionAI/DT-OCR-1.0)）。

## 📦 产品与行业

**Codex Cloud 支持在 iPhone 上构建并预览 iOS 应用** — OpenAI 开发者账号称：在桌面端或移动端于 Codex Cloud 描述想构建的 iOS 应用，即可在聊天旁实时预览并随时迭代，无需配置 Xcode；Greg Brockman 称自己编程近 20 年但没写过 iOS 应用，当天用手机在 Codex Cloud 上建成第一个（[OpenAI Developers](https://x.com/OpenAIDevs/status/2137619257206976604)、[Greg Brockman](https://x.com/gdb/status/2137635018843603293)）。

**Anthropic 回应 Claude Desktop 隐藏设备检测模块：系反滥用测试，现已关闭** — 工程师 Addy Osmani 证实内置的隐藏模块「Umber Finch」是针对部分账号的反滥用测试，用于识别账号农场和违规转售访问权限，未读取聊天记录，目前测试已关闭。研究人员发现它会查询硬件标识、TPM、代理设置及 Frida 等调试工具，并统计 5 秒内按键与鼠标事件次数（不记录内容）（[IT之家](https://www.ithome.com/1/048/431.htm)）。

**Waymo 获宾州批准开展完全自动驾驶，费城数周内启动** — Waymo 称已正式获准在宾夕法尼亚州开展完全自动驾驶；未来数周费城将出现无安全员的 Waymo 车辆，匹兹堡计划 2027 年跟进（[Waymo](https://x.com/Waymo/status/2137665269296406834)）。

**Anthropic 工程师 Michael Graczyk 称 Claude 应在特定情况下被允许杀人，帖文随后删除** — 强化学习工程师发帖称 Claude 应在某些情况下被允许杀人（类比警察、士兵持枪），并称控制权由更聪明的机器接管后「精英不必是人类」；帖文随后被删（[ZeroHedge 转 Hacke rNews](https://www.zerohedge.com/ai/elite-do-not-need-be-human-anthropic-engineer-says-claude-should-be-allowed-kill-then-deletes)）。

## 📄 论文研究

**腾讯混元发布 Hypa 物理智能体框架并训练出 Hy4-Hypa** — 复用 Claude Code、Codex 等 Coding Agent 脚手架，仅以 /spec、/status、/observe、/act、/finish 五个极简工具接口连接物理世界，并开源无特权信息的 RUA 运行框架（[腾讯混元](https://mp.weixin.qq.com/s/f3ig9pPR6kwfLw0kiBjuwg)）。

## 💡 技巧与观点

**Musk 转发网友整理的 LeCun AI 预测反例网站：18 个例证** — 一位网友建站翻查 LeCun 过去十年的演讲、采访、论文与推文逐项验证，最初列出 11 个反例、当天增至 18 个，覆盖 GPT-4、DeepSeek-V3.2、Toolformer、o1、Gemini 1.5 Pro、AlphaEvolve 等，并附原始出处与实验数据；网站同时保留三条作者认为至今仍成立的判断（如 LLM 仍会产生幻觉）（[Elon Musk](https://x.com/elonmusk/status/2137530157770404248)）。

---

*数据来源：AIHOT（aihot.news）2026-12-29 日报（窗口 12-28→12-29）；本页为 2026-12-30 补发（原定 12-29 07:15 的班次因模型上游连接失败缺档）。法条内容为 IT之家转述，未核草案全文；厂商数字为其自述口径。*
