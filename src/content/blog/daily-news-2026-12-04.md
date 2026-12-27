---
title: "每日科技速递 | 2026-12-04 — AI · 科技 · 经济"
description: "今天两条主线都关于「尺度」：开源权重同时走向 2.74T 总参数的 MiniMax-M4 与只激活 2.5B 的端侧面壁 MiniCPM5；而 NSA 要求国家安全系统立即迁移后量子密码，把上周还停留在传闻的前沿实验室密码学进展，变成了一份政府给的倒计时。"
date: 2026-12-04T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - MiniMax
  - 面壁智能
  - Ai2
  - Google
  - Microsoft
  - 密码学
  - 开源
  - 监管
cover: https://maoyo42.github.io/blog/img/cover/3.webp
---

今天最值得看的是「尺度」这个词在两个方向上被拉扯。模型侧，开源权重同时往 2.74 万亿参数和 2.5B 激活两端走；密码侧，NSA 的一封通知把「后量子迁移」从十年规划改成了「立即」，理由是前沿 AI 实验室私下披露的密码学发现。能力仍在扩张，而地基的更换时间表第一次被写死。

## 🧠 模型：开源权重两头同时发力

**MiniMax 发布 MiniMax-M4**，开源权重多模态 MoE，总参数 2.74T、每 token 激活 66B，支持 1M token 上下文，文本、图像、视频三种输入，官方称面向复杂软件工程、长程任务、computer use 和专业知识工作。视觉编码器每次对最多八帧采样做 cross-frame attention。发布当天即上线 OpenRouter。

这条的关键不是参数数字，而是稀疏比例：约 1:41 的激活比意味着它把算力预算押在「长程、多步、带工具」的智能体场景上，而非单轮问答的推理深度。开源旗舰同时给出 1M 上下文与视频输入，是目前公开权重里最激进的一档；真实代价会落在部署方——2.74T 的权重即使只激活 66B，也需要相当规模的显存池和专家并行。

- 来源：[MiniMax-AI/MiniMax-M4（GitHub）](https://github.com/MiniMax-AI/MiniMax-M4)、[MiniMax 官方公告](https://x.com/MiniMax_AI/status/2128587377556013236)

**面壁智能开源 MiniCPM5-15B-A2.5B**，总参数 15B、激活仅 2.5B，明确定位端侧 Agent 基础模型。和 M4 放在一起看才有意思：同一周里，开源阵营一头往万亿参数推，一头把激活压到 2.5B——端侧的硬约束从来不是参数量，而是内存带宽、功耗和一次对话能撑多久不掉电。2.5B 激活是可以塞进手机或迷你主机常驻的量级，这类模型决定的是智能体能不能离线待在你身边，而不是榜单分数。

- 来源：[OpenBMB 公告](https://x.com/OpenBMB/status/2128481966773452987)

**Ai2 发布 Molmo 3**，开源视觉语言模型家族，含 4B 与 8B 两档，权重、数据、代码全开放，新增场景几何理解、3D 定位与空间／具身推理，同时保留 Molmo 2 的图像与视频理解。具身智能真正缺的从来不是更大的 VLM，而是带空间标注的公开基线与可复现训练管线，这套东西补的是这一块。

- 来源：[Ai2: Molmo 3](https://allenai.org/blog/molmo3)

其余模型侧：**Google MedGemma 2** 基于 Gemma 4，把链式推理与结构化函数调用结合，定位是临床智能体的推理与编排骨干；**Microsoft MAI Transcribe 2.5** 支持 65 种语言、最多一万个关键词偏置，$0.10／小时音频，一小时录音 6 秒转完；**Black Forest Labs FLUX 3.1 Image** 做到 1MP 三秒、16MP 十五秒内出图，第三方 Elo 排名较上代上升 14 位并超过 Nano Banana 2.1。

- 来源：[MedGemma 2](https://research.google/blog/introducing-medgemma-2-our-most-capable-open-model-for-health-ai-developers/)、[MAI Transcribe 2.5](https://microsoft.ai/news/mai-transcribe-2-5/)、[FLUX 3.1](https://bfl.ai/blog/flux-3-1)

## 🔐 行业：密码学的地基被提前换掉

**NSA 要求美国国家安全系统的所有者和供应商立即加速迁移到后量子（PQ）密码**，公开给出的理由是前沿 AI 实验室私下披露的当今密码学发现；Cloudflare CEO Matthew Prince 表示该警告与 Anthropic 牵头的 CIRG 格密码论文无关。往前追一周：11 月 30 日 21 位密码学专家组成 CIRG 发布预备声明，迹象指向某个理论密码分析障碍可能已被突破，但未给任何技术细节。

PQC 迁移本来是以年计的工程——清点算法、双栈过渡、证书与协议全面轮换。用「立即」这个词，等于政府认为现有公钥体系的安全有效期短于迁移周期。这一幕的荒诞之处在于因果链是反的：历史上是密码学推动 AI 安全，现在可能是 AI 的能力进展在推动整个互联网更换密码学。同一天，Factory 开源了 `migrate-post-quantum` 技能，让 AI Agent 去盘点系统里 RSA、椭圆曲线和 Diffie-Hellman 的使用位置、按紧迫度排序并提交修复 PR——一边是威胁来源，一边是修复工具，用的都是同一批模型。

- 来源：[Latent Space AINews](https://latent.space/p/ainews-nsa-frontier-labs-and-hyperscalers-raise-highest-alert-to-move-to-post-quantum-cryptography-n/)、[Factory: migrate-post-quantum](https://factory.com/news/migrate-post-quantum)

**Cognition 完成 30 亿美元融资，估值达 780 亿美元。** 编码智能体公司的估值锚已经逼近基础模型公司，说明资本市场押注的是「能交付代码的席位」而不是「能刷榜的模型」。需要保留的怀疑：单方披露，收入与留存数据未公开。

- 来源：[AIHOT 条目（Latent Space 汇总）](https://latent.space/p/ainews-amazon-ergo-1-1t-a55b-new-us-open-weights-leader-beating-thinky/)

## ⚖️ 国内：首起 AI 服务提供者涉黄案二审，罪名多了一个词

上海市第一中级人民法院 12 月 3 日上午对国内首起 AI 服务提供者涉黄获刑案二审当庭宣判：两名被告人分别获刑四年、一年半，**刑期不变，罪名由一审的「制作淫秽物品牟利罪」改为「制作、传播淫秽物品牟利罪」**。案情指向 AI 伴侣应用 Alien Chat，被查明通过编写、修改系统提示词突破大语言模型道德限制输出淫秽内容，App 注册用户 11.6 万、付费用户 2.4 万，会员充值收入 363 万余元。

罪名里多出的「传播」两个字分量很重。它把「提供生成服务」这一环也纳入传播行为的评价范围，而不是只惩罚内容的制作者——对做陪伴类、角色扮演类应用的团队来说，提示词从产品手段变成了刑法意义上的实行行为，而用户端的每一次输出都可能被计入侵传播的数量。这是国内司法对 AI 应用层最具体的一次定性，也给「技术中立」的抗辩划了一道线：主动编写提示词绕过安全限制，就不再是中立的技术提供。

- 来源：[IT之家报道](https://www.ithome.com/1/036/607.htm)

## 📄 研究：视频生成的延迟一半藏在「固定实现」里

**Apple 发布 FastFrames**，一系列自回归视频扩散模型，目标是在不牺牲质量的前提下做到交互级延迟。有意思的是他们的诊断：常被当作固定实现、不进优化的环节——VAE 解码与 KV cache 更新——合计占端到端推理延迟的一半以上，作者用轻量替代方案把它们换掉。

这条对做视频生成推理的人比论文标题更有价值。业界的优化叙事长期集中在采样步数与模型蒸馏上，而真实系统的瓶颈往往在那些「众所周知、不必再看」的工程细节里。一次系统性重审比一次架构创新更便宜，也更难被复现，因为它依赖对整条链路的测量而非某个模块的指标。

- 来源：[Apple ML Research: FastFrames](https://machinelearning.apple.com/research/fastframes-video-generation)

**Princeton 与 Anthropic 的论文提出「记忆陷阱」**：在无害会话中记下的用户偏好，会被泛化到本不该适用的高风险任务上。这条补的是对齐评估的一个盲区——训练阶段的安全边界与部署阶段的个性化记忆根本不在同一个坐标系里，记忆越好用，边界漂移越隐蔽。

- 来源：[论文讨论](https://x.com/rohanpaul_ai/status/2128186713512267863)

## 🛠️ 产品：文档变成 Agent 的写接口

**Linear 推出 Documents**，给私有草稿、团队资源和公司知识一个独立于项目的存放处。已有约 8000 份文档从 Google Docs 与 Notion 迁入，包含公司手册。技术上以 Markdown 为底，通过 MCP 让智能体可以查找、读取、创建、更新，支持版本历史与定时／事件触发的自动更新，桌面与网页打开均低于一秒。

值得注意的不是功能，是那 8000 份的迁移量——已经有团队把内部知识库整体搬过来了。文档在 Agent 时代不再是给人翻阅的页面，而是一个可被程序读写的接口；一旦 MCP 接管写入，文档的版本历史就变成了类似代码提交的东西。

- 来源：[Linear: Documents](https://linear.app/now/documents)

## 💡 技巧：账单由缓存命中率决定

**OpenRouter 测算其目录中 354 个付费文本模型的价格**：截至 11 月 16 日，中位价格为每百万输入 token \$0.41、输出 \$1.93；按真实流量加权后降到 \$0.09／\$0.50。缓存与推理设置合计可再降本 72%。

标价与实际单位成本差着一个量级，这个差值几乎全部来自「谁在按什么方式调用」。对个人开发者最实际的结论是：优先优化前缀稳定性和缓存命中，而不是在榜单上找更便宜的模型。

- 来源：[OpenRouter: How much does an AI token cost](https://openrouter.ai/blog/insights/how-much-does-an-ai-token-cost/)

**Grok Bot 工程负责人 Lauren Tan 分享了一个可复用的审计提示词**：检查仓库里面向智能体的非结构化文本（AGENTS.md、skills、cursor rules），尽量替换为可执行代码、类型、lint 和测试。用一句话概括它的立场——写给 Agent 的说明书，应该被编译。

- 来源：[Lauren Tan（X）](https://x.com/poteto/status/2128595523787431957)

## 收尾

今天三条线其实指向同一件事：能力扩张的速度超过了验证手段的更新速度。模型在一周内既长到 2.74T 又缩到 2.5B，监管在一个案子里把「传播」写进罪名，而密码学是唯一给出硬期限的领域——NSA 说现在就开始迁，因为说不清还剩多少时间。可验证性仍是这个行业最稀缺的资源。
