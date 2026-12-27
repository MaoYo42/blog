---
title: "每日科技速递 | 2026-12-05 — AI · 科技 · 经济"
description: "旗舰发布的第二天，真正在动的是尺度：Qwen4-35B-A3B 用 35B 总参数、3B 激活把多模态与 1M 上下文压进单张 16GB 显卡；Copilot Fusion 靠编排多个模型家族登顶编码智能体指数，单任务成本最多低 67%。同一时间，WSJ 说 OpenAI 年化收入 500 亿美元，比内部预测低近 20%。"
date: 2026-12-05T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - 千问
  - Qwen
  - 腾讯混元
  - MiniMax
  - Amazon
  - Microsoft
  - OpenAI
  - Claude Code
  - 开源
cover: https://maoyo42.github.io/blog/img/cover/4.webp
---

昨天是旗舰发布日，今天是「落地日」。2.74 万亿参数的 MiniMax-M4 还在被评测机构打分，市场已经开始问另一个问题：能不能用更小的模型、更便宜的调用，把同样的活干完。答案在两条线上同时出现——35B 的开放权重模型跑进单张消费级显卡，而闭源前沿则把胜负手从「训练更大的模型」挪到了「编排多个模型」。

## 🇨🇳 国内：小尺寸开放权重，第一次够用了

**阿里千问发布 Qwen4-35B-A3B**，这是 Qwen4 家族首个开源的模型：原生多模态 MoE，35B 总参数、每 token 约 3.8B 激活，另有约 20.5B 的 PLE 参数，支持文本、图像、视频输入和 1M token 上下文，Apache-2.0 授权。工程侧的配套几乎当天铺满：vLLM 实现 Day-0 支持，覆盖 NVIDIA Blackwell／Hopper、AMD MI350X／MI355X 和阿里平头哥众武 PPU；Hugging Face 同步提供 Day-0；SGLang 实测在 RTX 5090 上解码 512.1 tok/s，配合 Paged Experts 后 16GB 显存的 Blackwell 卡也能跑到 102 tok/s；Unsloth 的动态 GGUF 让 18GB 内存就能本地起服务。

指标上，Artificial Analysis 给它 Intelligence Index 25 分，称其为 150B 参数以下最智能的模型，领先同尺寸的 Inkling 2 Mini 五分；每任务成本 \$0.55，约为 Qwen3.8 27B 的六分之一，官方定价 \$0.06／\$0.36 每百万输入／输出 token，缓存命中 \$0.003。这条的意义不在于又拿了一个「同尺寸第一」，而在于 1M 上下文加多模态曾经是旗舰专属配置，现在落到了一张 16GB 显卡上——本地跑智能体的硬件门槛被削掉了一整代。

- 来源：[千问官方公告（X）](https://x.com/Alibaba_Qwen/status/2128684188610261276)、[Qwen4 登陆 Hugging Face](https://huggingface.co/blog/qwen4)、[vLLM Day-0 支持](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)

**腾讯混元开放 Hy4 数学模型权重**，同时放出了三样配套：140 道数学开放问题的评测集 HYM140、其中 52 道已解出题目的全部原始思维链轨迹、以及多智能体证明系统 HyProver 的开源。按官方口径，GPT-6.1 Sol 在评测里单次通过率 59.3%、每题成本 1.55 美元领先；Hy4 通过率 26.4%、幻觉率 9.5%，并解出了 Hammer 1961 年提出的两点源定向 X 射线凸体确定问题等开放难题。

26.4% 对 59.3% 是明显的差距，但这条新闻的分量在数据公开方式：把 52 道题的完整思维链摊开，等于把「模型怎么想数学」变成可审计对象。数学推理一直是评测里最难证伪的一块，开放轨迹比开放权重更能让外部研究者判断这些分数是怎么来的。

- 来源：[腾讯混元（微信公众号）](https://mp.weixin.qq.com/s/mq5YPTNp-1oMskL-aufG8A)

**Artificial Analysis 公布 MiniMax M4 评测：Intelligence Index 47 分**，比上一代 M3 的 19 分高出 28 分，追平 Kimi K3.1 Pro 的最高档，是两家中国实验室模型中的最高分，而成本不到对方一半。M4 的自述口径是 2.74T 总参数、66B 激活；第三方独立打分与官方说法基本对得上，这在万亿参数开源模型里并不常见。真正待观察的是 1:41 的稀疏比在长程智能体任务上的实际收益——榜单给的是单点能力，长任务给的是掉不掉链子。

- 来源：[Artificial Analysis（X）](https://x.com/ArtificialAnlys/status/2128949346867843393)

## 🌍 国际：模型往专、往小、往可编排走

**Amazon 发布 Chronos-3 时间序列基础模型**，首次支持用自然语言上下文引导预测。Chronos-3（Large）在 fev-bench、GIFT-Eval 和 TIME 三个基准上排名第一，Base 版在 90% 的任务上比 Chronos-2 更准，提供 Tiny 到 Large 五个尺寸。

自然语言引导是这条的关键设计：时间序列模型过去要么靠统计先验，要么靠领域微调，现在把「下周有促销」「这段数据换过口径」这类背景直接写进提示，等于把预测里的业务知识从训练阶段前移到了推理阶段。对做需求预测、容量规划的团队，这比再涨两个点精度更实用。

- 来源：[Amazon Science](https://www.amazon.science/blog/introducing-chronos-3-steering-forecasts-with-natural-language)

**纳德拉宣布 Copilot Fusion 登顶 Artificial Analysis 编码智能体指数**：在 Claude Code CLI 里得分 60，每任务成本 $4.13，token 用量 7.7M，约为 Claude Opus 5.5 最高档 15.9M 的一半，单任务成本最多低 67%。做法不是训一个更强的模型，而是按任务在多模型家族之间编排请求。

这条和昨天的 MiniMax-M4 放在一起看很有意思：一边把单一模型推到 2.74T，一边证明「换模型 + 调度」能拿到更高的性价比。指数第一名的方法论是路由，那未来竞争力的分界线可能不在参数量，而在谁掌握任务分类和成本预算。

- 来源：[Satya Nadella（X）](https://x.com/satyanadella/status/2128913324612219128)

**Comfy Agent 正式登陆 ComfyUI Desktop 本地版**，与 Comfy Cloud 共用同一个智能体，可基于本地 GPU、模型和自定义节点构建并运行工作流。图像生成社区长期卡在「节点图不会连」这一层，把 Agent 放进桌面端，意味着工作流的搭建从手动拼节点变成描述需求；同时也意味着本地显卡的显存要同时供养生成模型和调度模型。

- 来源：[Comfy 官方博客](https://blog.comfy.org/p/comfy-agent-is-now-available-in-desktop)

## 💰 行业：收入曲线开始和叙事分叉

**WSJ 援引知情人士称，OpenAI 截至 11 月底的年化收入为 500 亿美元**，与两个月前基本持平，比内部季度预测低近 20%，主因是 GPT-6.2 推出后反响平淡，而 9 月的 GPT-6 反响良好。这条要和前两天的资本新闻连起来读：一边是 Cognition 以 780 亿美元估值融资 30 亿，一边是行业龙头的收入增速在两个月的窗口里走平。年化收入持平意味着新增用户的付费没有补上老用户流失，而「新版本反响平淡」直接把产品迭代和收入增长绑在了一起——迭代节奏一旦放缓，账本立刻能看出来。

- 来源：[The Decoder 转述 WSJ](https://the-decoder.com/openai-falls-nearly-20-percent-short-of-its-own-revenue-forecast-ahead-of-potential-ipo-report-says/)

**OpenAI for Government 与加州州政府达成全州协议**，向州和地方政府覆盖约 4000 万居民的服务机构开放 AI 工具：符合条件的机构免每用户月度平台费使用 ChatGPT Enterprise，用量享 50% 折扣，无最低席位数或消费承诺，接入需通过加州的 OpenAI 清单提交 Form 20A，属 OneGov 2.0 计划的一部分。免席位费 + 五折用量是一种典型的政府采购打法：先让机构把流程迁上去，把切换成本做成沉没成本。对 OpenAI 来说，这是收入结构里最稳的一块——政府预算周期长，不会因为一次模型反响平淡就砍掉。

- 来源：[OpenAI](https://openai.com/index/expanding-ai-access-california-government)

**英伟达 CEO 黄仁勋在参议院银行委员会接受约三小时质询**，两党议员指责其为利润牺牲国家安全。他承认芯片走私确实存在，但否认在知情情况下出售，并首次确认与前 Megaspeed CEO Alice Huang 的关系——后者公司因涉嫌向中国转移 AI 芯片正受联邦调查。三小时的听证没有产生新指控，但把「走私存在」这句话放进了国会记录；对一家估值高度依赖政策预期的公司，这种记录本身就是风险敞口。

- 来源：[TechCrunch](https://techcrunch.com/2026/12/03/nvidia-ceo-jensen-huangs-credibility-takes-a-beating-in-the-senate/)

## 🛠️ 工具：上下文管理的成本开始被认真对待

**Claude Code 用一个两行改动把多 server MCP 的定义开销削减 85% 以上**：加上 `tool_search_tool_bm25_20251119`（自然语言查询）或其 regex 变体，再对很少用的工具设置 `defer_loading: true`。原理很直接——接十个 MCP server 意味着几百个工具定义常驻上下文，而这些定义在 99% 的轮次里都是纯开销。把工具清单从「全量注入」改成「按需检索」，省下的是每轮都要付的固定税。

同一天，Anthropic 开发者关系团队还讲了 prompt hook 的用法：当规则不是机械判断时，在 hook 输入里加一句描述，会发给一个小型 Claude 后台模型，返回 `{ ok, reason }`。两件事指向同一个方向：Agent 的上下文和判定逻辑，正在被拆成「常驻的最小集」加「按需加载的部分」。

- 来源：[Ado Kukic（X）· tool search](https://x.com/adocomplete/status/2128985231051120656)、[Ado Kukic（X）· prompt hook](https://x.com/adocomplete/status/2128928384361394413)

**OpenRouter 用 12 个合成会话、8 个精确问答，在 Claude Haiku 5.5、GPT-6 Luna、DeepSeek V4.1 Flash 上对比了四种跨会话记忆设计**：全量历史、摘要笔记、检索、笔记加检索。结论是摘要笔记以不到 1% 的 token 追平全量历史的准确率。这条对自建 Agent 的人最有用——记忆系统的默认答案往往是「全都塞进去」或「上向量库」，而实测说写一份结构化摘要就够，省下的是每一轮都要重复付的钱。

同期 OpenRouter 还按真实用量排了编码智能体：2026 年 10 月 4 日到 11 月 2 日，Claude Code 以 44.69T token、22.3% 份额居专用编码智能体首位，环比增长 74%；通用智能体里 Hermes Agent 以 52.54T 总量最多。报告的另一条结论是换模型比换智能体更省钱——工具层的黏性远高于模型层。

- 来源：[OpenRouter · Agent 记忆实验](https://openrouter.ai/blog/tutorials/agent-memory/)、[OpenRouter · 编码智能体用量](https://openrouter.ai/blog/insights/ai-coding-agents/)

## 📄 研究：评测开始防作弊

**UC Berkeley RDI 发布 FantasticML 基准**，含 48 个专家验证的 ML 研究任务，覆盖预训练、机器人、AI for Science 等 7 个方向，每个任务中位复现 10 个参考方法，并用独立验证器隔离评分规则以防作弊。智能体做科研的评测一直有个结构性问题：任务和评分器写在一起，模型可以对着评分器优化。把验证器隔离出去，是把「会不会做研究」和「会不会猜答案」分开的第一步。

- 来源：[Berkeley RDI](https://rdi.berkeley.edu/blog/fantasticml)

## 收尾

今天的几条线其实是一个方向的三个切面：能力在下沉，编排在上浮，账本在收紧。Qwen4 把旗舰配置压进 16GB 显卡，Copilot Fusion 用路由拿下性价比第一，Claude Code 和 OpenRouter 则在教人怎么把上下文成本砍掉一个数量级——这三件事都在削弱「更大模型」的溢价。而 OpenAI 收入低于内部预测近 20%，说明市场已经开始按这个逻辑重新定价：能干活的不一定是最贵的那个。
