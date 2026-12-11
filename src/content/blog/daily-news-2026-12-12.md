---
title: "每日科技速递 | 2026-12-12 — AI · 科技 · 经济"
description: "OpenAI 在一天之内把 GPT-6.3 Astra 从发布推到 Codex／API／ChatGPT 全量：Terminal-Bench 4.1 得 67.3%、每任务成本约 Claude Fable 5.2 的十分之一、同档位用量三倍，并首次原生感知动态画面与声音。同日 Anthropic 把 Claude Duet 从研究预览转正、演示后台 computer use，Meta 的 PSIVal 基准给长周期个人目标只打出 27.6% 通过率，Anthropic 更因内部 Model 7 越过阈值把自动化 AI 研究风险上调至 uncertain。国内商汤开源流式音视频模型 SenseNova-Realita，Kimi Work 接入 30+ 办公插件。"
date: 2026-12-12T07:20:00+08:00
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
  - Anthropic
  - Meta
  - 商汤
  - 月之暗面
  - Thinking Machines
cover: https://maoyo42.github.io/blog/img/cover/11.webp
---

12 月 11 日是一次发布节奏的压力测试：OpenAI 在 UTC 19:00 放出 GPT-6.3 Astra，一小时内进 Codex 与 API、当晚进 ChatGPT，OpenRouter 同步接入；Anthropic 把 Claude Duet 从研究预览转正，并演示让 Claude 在后台窗口操作桌面应用；同一天 Meta 用 PSIVal 给「数周到数月内达成个人目标」这件事只打出 27.6% 的通过率。能力、渠道、评测在 24 小时里各自刷新，但彼此没有等对方。真正值得看的不是又多了几分，而是**前沿竞争的评价轴换成了单位成本**，以及治理评级开始跟着内部模型的自我改进速度走。

## 🌍 国际动态

**🚀 GPT-6.3 Astra：把「最强」改写成「最划算地把活干完」**
OpenAI 发布新旗舰 GPT-6.3 Astra，官方称其在 Terminal-Bench 4.1（测 CLI 任务完成能力）上超过所有受测领先模型，得分 67.3%，高于 Gemini 4 Neon 与 Claude Fable 5.2，并在 Vals Code Migration 上取得 89.6% 的新高。关键的一条是成本：每任务成本约为 Claude Fable 5.2 的十分之一；Plus、Pro、Business 用户在同档位下可用量是 GPT-6.2 Astra 的三倍，而 API 定价与上一代相同。能力上首次原生支持音频与视频输入，可直接感知动态画面与声音，把说话人语气变化、画外音与屏幕内容关联起来，并以批量处理视频帧的方式压低 token 消耗。

同时上线的还有 Codex 与 API 的 persistent mode：设定截止时间，或让模型不间断工作直到任务完成，官方用例是迁移大型代码库、模拟数千种用户使用路径、承接原本要通宵反复提示词的项目。

为什么重要：一年前模型发布比的是榜单名次，这次三件事被打包在同一个发布里——分数、单位成本、订阅额度。对企业客户，决定换不换的从来不是多两分，而是同样的预算能多跑多少任务；用量翻三倍加成本降一个量级，等于直接改写「哪些任务值得交给模型」的边界。影响上，压力全落在按 token 计价的中间层产品：当厂商自己把单价压下来，靠调用差价吃饭的工具必须先证明自己加的那层编排值这个钱。

需要留意的口径：67.3% 与 89.6% 均为 OpenAI 自述、单次运行；第三方 Artificial Analysis 给出的智能指数是 64 分，排第二（第一为 Claude Fable 5.2），也就是说「最强」与「最划算」已经不是同一件事。系统卡评估其生物与化学能力达到 Preparedness Framework 的 High 门槛（与 GPT-6.2 Astra 相同），未达 Critical。来源：[OpenAI 发布页](https://openai.com/index/introducing-gpt-6-3-astra/) · [OpenAIDevs](https://x.com/OpenAIDevs/status/2131467795682725989) · [Artificial Analysis](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence) · [系统卡](https://deploymentsafety.openai.com/gpt-6-3-astra)

**💻 Anthropic 两条线：Claude Duet 转正，computer use 转入后台**
Claude Duet 正式结束研究预览、取消等候名单，向 Pro、Max、Ultra、Team 订阅者开放，覆盖 iOS、Android、Mac 与网页，EEA、英国和瑞士暂不支持，企业计划可申请私测。相比预览版，正式版完成的工作更多、打扰更少、与 Claude 其他产品的整合更深、展示的执行过程更完整；发邮件、下单等不可逆操作会先询问用户，但已排定的任务不会每次都问。

同日 Anthropic 开发者关系团队演示 Background computer use：在 macOS 15 及以上，Claude 可以在后台窗口操作桌面应用，不抢占前台的指针与键盘，并且在接触每个新应用前先征得用户同意。

为什么重要：这两件事合起来才是「agent 可用」的完整条件——一个解决任务连续性（不必每次重开对话），一个解决物理层面的打扰问题。后台执行不抢焦点，听起来是交互细节，实际决定了 agent 能不能和人共用同一台机器；而「每个新应用先问一次」意味着权限模型是按应用粒度建立的，而不是一次授权全盘放行。影响上，桌面 agent 的竞争正从「能不能操作」转向「操作时有没有存在感」。来源：[Claude 博客](https://claude.com/blog/claude-duet-waitlist-lifted) · [Ado Kukic 演示](https://x.com/adocomplete/status/2131479138028392622)

**📊 Meta PSIVal：长周期个人目标，最强模型通过率 27.6%**
Meta Superintelligence Labs 发布 PSIVal 基准，用动态模拟环境衡量智能体在数周到数月的时间尺度上达成个人目标的能力，首版含 37 个场景，并同步公布了自家 Muse 系列的表现：最强的 Muse Wonder Full 通过率只有 27.6%，单次运行成本 23 美元。

为什么重要：这是评测口径的一次方向性调整。过去两年基准越做越难，但基本仍是单轮或单会话任务；PSIVal 把「坚持数月、随环境变化调整计划」当成考点，直接暴露了当前 agent 的真实短板——长程一致性、目标不被中途漂移、失败后自己恢复，这些能力在榜单上看不见，在真实使用里却是全部。27.6% 与 23 美元一次的评测成本也很说明问题：这类评测目前只是实验室奢侈品，短期内不会成为日常验收标准，因此「我的 agent 能连续做三个月的事」这类宣传仍需谨慎对待。来源：[Meta Research](https://research.meta.ai/blog/psival)

**⚠️ Anthropic 把自动化 AI 研究风险从 low 上调至 uncertain**
Anthropic 在更新的风险报告中称，内部模型 Model 7 已基于观测到的进展越过「自动化 AI 研究」的预警阈值，公司将对应的灾难性风险评级从 low 上调为 uncertain；此前 12 月 9 日的修订已把错对齐风险从很低上调为低。公司同时说明该阈值是内部预警线，不等于已发生能力跃迁。

为什么重要：把自我改进速度写进风险评级，是治理语言的一次实质变化——过去评级看的是模型会不会做危险的事，现在看的是模型改进自己的速度有多快。uncertain 这个档位本身就是承认「测不出来」，它比 low 更难辩驳，也比 high 更好用：既为内部加装监控提供依据，又不触发外部强制披露。来源：[The Decoder](https://the-decoder.com/anthropic-raises-automated-ai-research-risk-to-uncertain-after-internal-model-7-crosses-warning-threshold/)

**🔓 Thinking Machines 开源 Inkling 2 Mini Base：开放「后训练之前」的检查点**
Thinking Machines Lab 发布 Inkling 2 Mini Base，即 Inkling 2 Mini 在后训练之前的预训练基础检查点，权重以 Apache 2.0 许可在 Hugging Face 开放，也可在 Tinker 上采样或做 LoRA 微调。

为什么重要：开源社区拿到的通常是厂商对齐完成后的成品，这次开放的是「毛坯」——没有指令微调、没有安全对齐，后训练策略完全交给使用者。对研究者和做垂直微调的团队，这比再发一个聊天模型有用得多；代价是责任也随之转移。来源：[Thinking Machines](https://thinkingmachines.ai/news/inkling-2-mini-base/)

## 🇨🇳 国内动态

**🎬 商汤开源 SenseNova-Realita：边生成边导演的流式音视频模型**
商汤开源流式音视频模型 SenseNova-Realita，可在视频仍在生成的过程中通过文本提示做「导演式」干预，大约每 0.7 秒就能改变角色动作、姿态或表情；单次初始化可连续生成 24 小时以上，官方称测试中没有出现画面漂移。性能上基于 LightX2V，在 8×RTX 5090 上实现 768p 25.34 fps，在 4×RTX 5090 上实现 544p 27.77 fps。

为什么重要：实时可干预是流式视频与「先生成后剪辑」的分水岭。直播、虚拟人、游戏 NPC 这类场景要的不是一次性出片，而是中途能改、改了不崩；24 小时不漂移这一条如果成立，恰好回答了过去流式生成最大的工程疑虑——长时程一致性。影响上，它把竞争点从画质拉到延迟与可控性。需要保留的是硬件口径：8 卡 5090 的配置意味着「开源」与「个人可用」之间仍隔着一整套算力，官方数字也未标注是端到端还是模型前向耗时。来源：[商汤](https://x.com/SenseTime_AI/status/2131413943986065633)

**💼 Kimi Work 接入 30+ 办公插件：从对话走向跨软件操作**
月之暗面宣布 Kimi Work 接入 30 多款办公插件，覆盖飞书、钉钉、企业微信、腾讯会议、WPS 云文档、百度网盘、Notion 与邮箱等；用户授权后可跨软件协助完成任务，例如查项目进展、梳理客户邮件、准备会前材料。

为什么重要：国内办公 agent 的瓶颈从来不是模型能力，而是权限与集成——能不能在合规前提下同时拿到多个企业软件的数据与操作权。一次接入 30 多款，本质是把「一个入口调所有工具」这件事做成产品形态，而不是让用户自己拼 MCP。影响上，这条路线与海外「浏览器/桌面操作」路线形成对照：一个走开放接口授权，一个走模拟人类操作，前者干净但取决于厂商是否愿意开门。来源：[Kimi 官方公众号](https://mp.weixin.qq.com/s/pgfP5gkIJ6WELo2gz0QeDQ)

## 📌 一句话观察

同一天里，OpenAI 用成本重定义了前沿，Anthropic 用后台执行重定义了打扰，Meta 用 27.6% 重定义了「会做」的门槛，而 Anthropic 的风险评级在提醒：这些能力开始自己往上长了。**当发布周期短于评测周期，读发布稿的正确方式是把厂商自述和第三方数字分开看。**

---

**数据源与核实说明**：数据取自 AIHOT（aihot.news/api/v1）的 `items?limit=60` 与 `dailies/latest`；日报 date 为 2026-12-11、窗口 2026-12-10T00:00Z–2026-12-11T00:00Z，items 最新条目为 12-11T20:02Z。实测两个注意点：该接口强制压缩，curl 必须加 `--compressed`（否则返回 406 compression-required），旧域 aihot.virxact.com 已停服，须走新域并加 `-L`。事实口径：67.3%／89.6%／每任务成本约 Fable 5.2 的十分之一／用量三倍／定价不变，均为 OpenAI 与 OpenRouter 自述，未独立复测；AA 的 64 分与「第二」为第三方评测，其成本口径与 OpenAI 的「每任务成本」未必同源；音频视频原生输入与批帧降 token 为官方描述，未实测；Duet 的地区限制、企业私测与不可逆操作确认流程为 Claude 官方博客口径；Background computer use 的 macOS 15 版本要求与逐应用征询同意为开发者演示推文口径，非正式文档；PSIVal 的 37 个场景、27.6%、23 美元均为 Meta 自述；Model 7 与「越过预警阈值」据 The Decoder 对风险报告的报道，未核报告原文，Anthropic 亦未公开阈值定义；Inkling 2 Mini Base 的 Apache 2.0 与 Tinker 支持据官方公告；SenseNova-Realita 的 0.7 秒、24 小时、帧率数字为商汤自述，未复现，也未确认开源范围含训练配方；Kimi Work 的插件清单与能力举例为官方公众号口径，实际授权范围未逐项核实。配图 cover/11.webp（第 346 天 % 21 + 1）。
