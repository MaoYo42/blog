---
title: "每日科技速递 | 2026-12-02 — AI · 科技 · 经济"
description: "今天两条主线：一条是账本，OpenAI 今年现金消耗冲到 450 亿美元、2000 亿融资估值下调，AI 从能力叙事进入收支叙事；另一条是开放权重，Amazon Ergo 以 1.1T 稀疏 MoE 拿下美国开放模型头名，DeepMind 把 CellGemma 以 Apache 2.0 放出。附带一条最该警惕的消息：破产的 Character.AI 正把 2100 万美国账户数据挂上拍卖台。"
date: 2026-12-02T07:15:00+08:00
categories:
  - AI
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - OpenAI
  - Amazon
  - Google
  - DeepSeek
  - 阶跃星辰
  - Anthropic
  - 开放权重
  - 隐私
cover: https://maoyo42.github.io/blog/img/cover/1.webp
---

一边是钱不够烧，一边是权重往外放。同一天里，最贵的公司发现自己的现金流被重新定价，而最强的开源模型则把「万亿参数」这个门槛从专有侧搬到了开放侧。两个方向其实指向同一件事：模型能力不再是稀缺品，稀缺的是把它变成可持续生意的能力。

## 💸 头条：OpenAI 的两本账

The Information 报道，OpenAI 把今年的现金消耗预期上调到 450 亿美元，比 2 月给出的 250 亿高出 80%。驱动项是到 2030 年约 7500 亿美元的计算支出计划，以及自研的 Jalapeno 定制芯片和一款消费硬件。营收侧同期在涨：2026 年预测 350 亿美元，2027 年约 1050 亿。但这两条曲线的斜率差得很远——按今年的口径，一年花掉的钱仍大于一年挣到的钱。

另一本账更麻烦。Financial Times 称计划中的 2000 亿美元融资推进困难，目标已从最初的 3000 亿下调，估值从至少 1.4 万亿美元降到 1.25 万亿，投资者的决定期限被延长；上一季度亏损约 135 亿美元是迟疑的直接原因。

为什么重要：过去两年 AI 的定价锚是「能力」——谁的分高谁贵。现在第一梯队的估值开始被「单位经济」重算：算力承诺是刚性支出，营收是可延期收入，两者之间隔着一个不确定的推理毛利。这也解释了为什么同期 OpenAI 在加紧企业侧落地（见下文的 AWS 合作）——把训练支出换成可续费的合同，是目前唯一被验证的收敛路径。

- 来源：[The Information 数据（Rohan Paul 转述）](https://x.com/rohanpaul_ai/status/2127863965296595330)、[The Decoder：OpenAI 融资受阻](https://the-decoder.com/openai-struggles-to-close-20-billion-funding-round-as-investors-balk-at-its-valuation-and-13-5-billion-loss/)

## 🧠 模型发布：开放权重跨过万亿参数

**Amazon Ergo 在 Artificial Analysis 上以 38 分登顶美国开放权重模型** — Ergo 是 1.1T 总参数、55B 激活的稀疏 MoE：64 层、256 个非门控 ReLU² 专家、262K 词表、1M token 上下文，明确面向长程推理与智能体编码。榜单上它领先 Inkling 2 Small（31）与 Muse Spark Open（25），并与专有模型 GPT-6.1 Terra（medium）持平。配套信号比分数更有意思：vLLM 与 SGLang、Miles 都在发布当天给出 Day-0 支持，推理栈与 RL 后训练栈同步到位。

意义有两层。第一，开放权重的规模天花板被推到万亿级，「开源只能做小模型」的默认假设失效，随之而来的是部署门槛问题——1.1T 总参即便只激活 55B，仍然不是单机能碰的量级。第二，38 分与前沿专有的差距说明这条路线现在的竞争力在「够用且可改」，不在「最强」。对做垂直产品的团队来说，可微调、可私有化、可审计这三点，往往比榜单高两分更值钱。

- 来源：[Artificial Analysis 评测](https://x.com/ArtificialAnlys/status/2127880592868229498)、[vLLM：Ergo Day-0 支持](https://vllm.ai/blog/2026-12-01-amazon-ergo)

**Gemini 4 Hydrogen 进入 Google Antigravity** — 面向 Pro、Ultra 与企业付费用户开放，Intelligence Index 得 51（最高设置 54，略高于 Argon 的 50），Terminal-Bench 4.1 拿到 57%，是 3.8 Flash 的 18.2% 的三倍以上。官方演示的场景是「维护既有代码库」而非从零生成，这个取向值得注意：智能体编程的真实成本一直在读懂旧代码，而不是写出新代码。

- 来源：[Google Antigravity 公告](https://x.com/antigravity/status/2127893300874977416)

**DeepMind 开源 CellGemma 细胞响应预测模型** — 基于 Gemma 4 E4B，训练数据超过 5.64 亿个细胞状态，覆盖小分子药物、细胞因子、CRISPR 基因扰动与真实治疗四类干预，Apache 2.0 许可，可在单张工作站 GPU 上本地运行。这是把「干湿实验之前的筛选」变成可本地跑的推理任务，对经费有限的高校实验室是实打实的成本下降；同时也是 Gemma 系列从通用模型往科研基础设施走的又一步。

- 来源：[DeepMind 博客](https://deepmind.google/blog/cellgemma-predicting-cell-responses-to-help-accelerate-cancer-research/)

## 🇨🇳 国内动态

**阶跃星辰发布 Step 5** — 600B 参数的稀疏 MoE 旗舰，主打智能体与日常生产力场景，早期内测代号 HungerG。600B 放在国内是第一梯队的规模，但官方这一轮只给了架构与定位，没给可对比的榜单数字，实际能力要等第三方评测落地才能判断。对国内厂商来说，稀疏 MoE 加智能体场景的组合已经是标准答案，真正拉开差距的地方正在从「参数多少」转向「工具调用的稳定性」与「长任务的失败恢复」。

- 来源：[阶跃星辰公告](https://x.com/StepFun_ai/status/2127593712020799889)

**DeepSeek 开源 DeepInfer 的昇腾生产级推理代码** — 覆盖核心算子、通信与内存管理、推理流程与任务调度四层优化，并已承接 DeepSeek V4.1 Flash 的大规模真实流量。这条的分量不在「能在国产卡上跑」——那件事早就完成了——而在「生产级」：真实流量意味着延迟、吞吐、故障恢复都被压测过。把这类工程资产开源，短期看是让出差异化，长期看是在为国产算力栈建立事实标准，谁定义了默认推理实现，谁就定义了后续的调优方向。

- 来源：[DeepSeek 公众号](https://mp.weixin.qq.com/s/8Y1J1SYx3F6qTCtIlD3pWg)

## 🛠️ 产品与工具

**Antigravity 补齐科研向插件** — 在 Scientific Literature 插件下新增 Dataset Curator 与 Citation Checker，可直接从 Customizations Marketplace 安装。数据集整理与引文核验是论文写作里最耗时也最容易出错的两步，做成插件说明智能体工作台开始从「写代码」往「跑研究流程」扩。

**Claude 上 Apple Watch，并开始统计你用了多久** — 语音对话功能面向 Free 到 Enterprise 全部计划开放（Enterprise 默认关闭，Claude for Intune 等场景不适用），Reflect 页面的月度回顾新增使用时长估算，自 2026 年 11 月 22 日起统计。手表端是语音交互最自然的入口；而「使用时长」这个指标的出现，说明产品侧开始把黏性当回事。

**Claude Code 的动态工作流** — 开发者关系团队的 Ado Kukic 演示：说一句 use a workflow，Claude 会自己写一个脚本来调度整组子智能体，循环与分支都在代码里，主上下文只看到最终答案。这是把「多智能体编排」从提示词层的技巧变成可执行、可复现的脚本，对长任务尤其关键——上下文不再被中间过程污染。

## 🏭 行业要闻

**破产的 Character.AI 要把 2100 万美国账户数据卖掉** — 拍卖标的包括对话内容、IP 地址、位置元数据与内部风险评分，目前唯一披露的买家是出价 1000 万美元的匿名实体 Smirks and Pangs Acquisition LLC。这是今天最该被认真对待的一条：用户与虚拟角色聊天的内容，在破产程序里被当作可变现资产处理，而当初的隐私承诺对清算方没有约束力。

为什么重要：它暴露了「数据删除权」的结构性缺口——公司活着时你可以申请删除，公司死了，数据就进了资产池。对同类的陪伴型、情感型 AI 产品，这件事等于提前演示了自己的终局。监管侧目前没有成熟路径来处理「破产数据拍卖」，这大概率会成为下一个立法议题。

- 来源：[TechCrunch](https://techcrunch.com/2026/12/01/once-worth-over-1b-bankrupt-character-ai-is-poised-to-sell-user-data-for-10m-to-an-anonymous-bidder/)

**OpenAI 与 AWS 扩大合作，Cyber 模型进 Bedrock** — 符合条件的客户可通过 Daybreak Red 使用 GPT-6 Cyber、通过 Daybreak Blue 调用 GPT-6 Sol 与 GPT-6 Luna 做防御测试，GPT-6.2 Cyber 即将上架。安全模型单独产品化、按红蓝分工定价，是把「AI 用于攻防」正式纳入企业采购流程的动作，也是对上文现金流压力的一种回应：训练支出要换成可续费合同。

- 来源：[OpenAI 公告](https://openai.com/index/openai-aws-reinvent-2026)

## 📄 论文与研究

**Gemini 4 参与解决 3D Hadwiger 覆盖猜想** — 结论是 8 个更小的副本总能覆盖任意 3D 凸体，把此前 14 的上界压了下来；该问题自 1957 年开放至今。这类结果的价值不在「AI 会做数学」的口号，而在方法：把构造搜索与反例检验交给机器，人类负责判断哪条路径值得走。需要保留的怀疑是，公告没有公开模型贡献的确切比例与验证过程，作为纯数学成果应当等独立复核。

- 来源：[Google Research 结果（Rohan Paul 转述）](https://x.com/rohanpaul_ai/status/2127574901578207365)

## 💡 观点与技巧

**Claude 的 5 分钟缓存 TTL 吃掉 23% 编码账单** — 一份基于 30 天（10 月 24 日至 11 月 22 日）生产编码流量的分析显示，23.1% 的 Claude 账单花在开发者停顿后重建已过期的提示词缓存上，GPT 侧同一口径为 9.3%；差异主要来自默认 TTL（Claude 5 分钟、GPT 30 分钟）而非使用行为。可操作的部分很直接：长会话里主动延长缓存有效期，或者把探索性提问从主会话拆出去，账单结构会变。

- 来源：[Requesty 分析](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)

**OpenRouter 实测 agent 的 token 都花在哪** — 重放一个 40 步、约 26 万 token 的编码会话，在六种上下文配置下对比 token、缓存命中、成本与准确率。结论方向不意外但数字有用：上下文管理的收益远大于换模型，而准确率的下降通常发生在压缩最激进的那一档。

- 来源：[OpenRouter 博客](https://openrouter.ai/blog/tutorials/reduce-token-usage-ai-agents/)

## 收尾

今天的信息可以压成一句话：能力在贬值，账本在升值。开放权重跨过万亿参数、科研模型落到单卡可跑、闭源旗舰的边际优势被压到个位数分数——这些都指向模型本身越来越像水电；而 OpenAI 的 450 亿消耗、2000 亿融资的估值下调、Character.AI 把用户对话挂上拍卖台，则说明账单与责任正在成为真正的分水岭。

**数据源**：AIHOT `aihot.news/api/v1` 的 items（limit=40）与 dailies/latest（最新日报窗口 11-30 至 12-01），接口强制压缩，curl 需 `--compressed`，否则返回 406 compression-required。

**核实说明**：Ergo 的 38 分为 Artificial Analysis 自动评测口径，非独立复测；Gemini 4 Hydrogen 的 51／57% 为 Google 官方口径；CellGemma 的 5.64 亿细胞状态、DeepInfer 的流量规模均为发布方自述；Character.AI 拍卖信息来自 TechCrunch 单一信源，交易尚未完成；Hadwiger 猜想的结论未获独立数学界复核；缓存账单的 23.1% 与 9.3% 来自单家服务商的生产流量样本，样本口径未公开。
