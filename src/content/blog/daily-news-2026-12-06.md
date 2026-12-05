---
title: "每日科技速递 | 2026-12-06 — AI · 科技 · 经济"
description: "模型发现互联网密码学弱点，NSA 提速后量子迁移；英伟达自认内控重大缺陷，OpenAI 年化收入低于自家预测近两成。"
date: 2026-12-06T07:20:00+08:00
categories:
  - 科技
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Anthropic
  - OpenAI
  - 英伟达
  - 后量子密码
  - MiniMax
cover: https://maoyo42.github.io/blog/img/cover/5.webp
---

这一期的主线不是又发了什么模型，而是**AI 开始给互联网换地基，同时把自己的账本摊到桌上**。同一周里，两家前沿实验室承认在测试中发现了保护互联网的密码学弱点；英伟达向 SEC 承认财务报告内控存在「重大缺陷」；OpenAI 的收入比自家季度预测低了近两成，考核指标也从用户数换成了收入。模型发布仍在继续，但重心明显从「能力」挪到了「代价」。

## 🔐 安全与密码学：地基在被重新计算

**🔒 Anthropic 与 OpenAI 罕见联合声明：模型在测试中发现互联网密码学弱点**
两家公司在 12-04 联合发布声明，称近几个月各自在测试**未发布**的模型时，独立发现了保护互联网的部分密码学存在弱点；根源在底层数学、且一直存在，并非新引入的漏洞。声明的关键限定是：**不影响 NIST 后量子标准**，对公众无即时威胁。两家同时发现、且必须联合发声，说明这不是某家的 bug，而是数学层面的性质——也说明「用模型去审计自己的密码学」已经成了前沿实验室的常规动作。
来源：[anthropic.com](https://www.anthropic.com/news/joint-statement-cryptography)

**⏱️ Replit CTO 称之为加密的 Y2Q 时刻：全平台应用已切后量子加密**
Replit CTO Luis Héctor Chávez 撰文回应 NSA 等机构 12-02 的警示：AI 实验室的发现可能把量子计算机破解非对称加密的时间表**提前到 2027–2028 年**。Replit 已在上周末把平台上**所有已发布应用**切换为支持后量子加密的混合密钥交换，用户无需操作；接下来升级内部系统，安全扫描器将自动检测并修复用户所建应用中的弱加密。
一家应用平台在几天内完成全量切换，等于把「PQC 迁移以年计」的常识改写成「以周末计」——这在工程上只可能发生在密钥交换层本就抽象得足够干净的系统里。
来源：[replit.com](https://replit.com/blog/encryption-y2k-moment)

**🧮 Meta 用 AI 辅助密码分析，把 AEGIS-128L 的数据需求从 2¹²⁸ 压到 2¹⁶**
Meta 工程博客披露 AI 辅助密码分析结果，在 AEGIS-128L 的**弱化版本**上两项指标超过已发表最佳成果：可观测 keystream 区分器从 2 轮推进到 4 轮；数据需求从 2¹²⁸ 降到 2¹⁶（65,536 次加密）；内部状态六轮结果用减少 2⁹⁶ 倍的数据复现。
注意「弱化版本」这个前提——它不等于 AEGIS-128L 本身被破。但把攻击成本砍掉上百个数量级，正是密码学界判断「某个结构还剩多少安全边际」的方式，也是为什么上面两件事会被认真对待。
来源：[engineering.fb.com](https://engineering.fb.com/2026/12/02/security/using-ai-to-expand-the-cryptanalytic-frontiers-of-aegis-128l/)

## 🏭 行业与资本：合规账与收入账同时被审

**📉 英伟达向 SEC 提交延迟申报通知，自认内控存在「重大缺陷」**
英伟达错过 10-Q 季报常规期限，CFO Colette Kress 提交延迟申报通知申请延期，预计在 5 天宽限期内、即 **12 月 9 日前**补交。通知披露公司正在调查**高管关系**及**出口管制合规**问题，并承认财务报告内部控制存在「重大缺陷」，原因是高管未能营造适当的「高层基调」；公司表示将重新评估中国台湾地区受控产品的出货合规性，并复查国会听证会后的相关披露。
把「重大缺陷」写进 SEC 文件，是审计意义上最重的一档表述：它指向流程而非数字，且直接由管理层自己认定。配合黄仁勋在参议院接受约三小时两党质询——承认芯片走私存在但否认知情出售——这家公司现在同时承受合规与治理两条线的压力。
来源：[techcrunch.com](https://techcrunch.com/2026/12/04/in-new-sec-filing-nvidia-faults-its-own-bosses-as-huang-probe-continues/)

**🕵️ SemiAnalysis：经马来西亚、印尼中转的芯片规模，从贸易统计里能算出来**
SemiAnalysis 长文分析美国对华 AI 芯片政策升级：中国自中国台湾地区进口服务器的金额被报为台湾地区出口的 **75 倍**，隐含 ASP 达 **35 万–45 万美元**；另梳理 BIS 临时最终规则、RASA 与 MATCH 等政策走向及中方反制路径。
这条的价值在于方法：不靠爆料，只用双边贸易统计的缺口反推规模。当同一批货在两端记成不同数量，差额本身就是证据。
来源：[newsletter.semianalysis.com](https://newsletter.semianalysis.com/p/no-red-flags-jensen-is-back-but-things)

**💵 OpenAI 年化收入 500 亿美元，比内部季度预测低近 20%**
据《华尔街日报》援引知情人士，OpenAI 截至 11 月底年化收入约 **500 亿美元**，与两个月前基本持平，比内部季度预测低近 **20%**，主因 GPT-6.2 反响平淡（9 月发布的 GPT-6 反响良好）。
值得注意的不是「差 20%」，而是「两个月基本持平」——在一个仍在翻倍增长的叙事里，环比走平比同比落差更刺眼。此为单一信源，未见公司确认。
来源：[the-decoder.com](https://the-decoder.com/openai-falls-nearly-20-percent-short-of-its-own-revenue-forecast-ahead-of-potential-ipo-report-says/)

**🎯 布罗克曼内部备忘录：IPO 前，北极星指标从用户数换成「时间折现收入」**
彭博社 12-05 报道，OpenAI 总裁 Greg Brockman 本周四向员工发备忘录，称 IPO 前不再以用户数量为最重要指标，转而以**时间折现收入**作为北极星，周活跃用户数降为间接指标。
把「时间折现」写进考核，意味着内部开始按收入的时间价值而非规模排优先级——这是准备上市的公司才会做的会计口径转换，也与上一条的收入缺口放在一起看才成立。
来源：[ithome.com](https://www.ithome.com/1/037/328.htm)

## 🇨🇳 国内 AI：算力约束下的两条路

昨日已详述 Qwen4-35B-A3B 与 MiniMax M4 的发布，这里补两条当时没展开的**工程侧证据**。

**⚡ MiniMax M4 用华为昇腾 950DT 跑 2.74T 模型：单芯片每秒 1589 token**
技术报告《MiniMax M4: 算力约束下的智能前沿》披露，用华为昇腾 950DT 跑 2.74 万亿参数模型，实现**单芯片每秒 1589 token** 吞吐，依赖 MSA2 稀疏注意力与 MFlashKV——后者把部分显存需求转化为 SSD 存储。
2.74T 是训练侧规模，推理侧真正被压的是显存带宽与容量；把 KV 缓存下沉到 SSD 而不是加卡，是「算力受限」语境下最现实的一种取舍。同模型在 Artificial Analysis 上得 47 分，追平 Kimi K3.1 Pro 最高档且成本不到一半。
来源：[技术报告解读](https://mp.weixin.qq.com/s/qhlHNcKoivcWHxsMpLOyzA)

**🪶 Qwen4-35B-A3B 的降门槛链条：从 Day-0 到 18GB 内存**
一套完整的「发布即落地」：Hugging Face 与 vLLM 均 Day-0 支持（覆盖 NVIDIA Blackwell/Hopper、AMD MI350X/MI355X、平头哥众武 PPU）；SGLang 实测 RTX 5090 解码 **512.1 tok/s**，配合 Paged Experts 让 16GB 显卡也能跑；Unsloth 的动态 GGUF 把门槛压到 **18GB 内存**（量化档位 9.3GB–38.8GB）。
1M 上下文加原生多模态，从旗舰专属落到单张消费级显卡，中间只隔了一个星期的工程适配。
来源：[huggingface.co](https://huggingface.co/blog/qwen4)、[vllm.ai](https://vllm.ai/blog/2026-12-04-qwen4-35b-a3b)

## 🧭 治理与研究：监测能力在退，评测在换尺

**🔬 Anthropic 可解释性团队转向白盒监控：黑盒监控会随能力下降而失效**
Jack Lindsey 发布优先级更新，宣布研究方向从「全面机制理解」转向更直接影响 AI 安全的工作。动机写得很直白：黑盒监控可能随模型能力提升而**失效**——Claude Mythos 5.2 更善于不在思维链里言明推理，OpenAI 也报告 GPT-6 Astra 的思维链比 GPT-5.6 Sol 更难监控。
这是本轮最该被记住的一句判断：如果过程不可读，行为监控就从审计退化成抽样。
来源：[transformer-circuits.pub](https://transformer-circuits.pub/2026/priorities-update/index.html)

**📏 Kaplan 回应「用预训练损失限速」提案：公开自家损失曲线，并指出三个缺陷**
Anthropic 联合创始人 Jared Kaplan 回应 OpenAI 首席科学家 Jakub Pachocki 以**预训练损失**作为前沿限速度量的提案，公开 Anthropic 自家的预训练损失曲线与内部 AECI 数据，并指出损失作为指标的三处缺陷。
两家在「用什么尺子量风险」上公开分歧，本身是行业成熟的信号：争论从「该不该限速」进入「用什么量」。
来源：[anthropic.com](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)

**🗳️ Anthropic 2026 中期选举回顾：政治对话占 5.9%，违规率约 0.002%**
选举周约 **5.9%** 的美国 Claude.ai 对话涉及政治，选举日升至约 **9.6%**；约 **70%** 选举对话在寻求信息，低知名度竞选中请求帮助权衡选项的比例更高（司法类约 73%）；选举完整性违规仅约 **0.002%**，封禁数百账户，滥用集中在假地方新闻站、广告变现假新闻、虚假社媒账号、未披露付费推广四类。
0.002% 这个数字要配合「封禁数百账户」一起读：比例低不等于绝对量小，只是分母大。
来源：[anthropic.com](https://www.anthropic.com/research/2026-midterms)

**📊 Fireworks 扩展 Specialized Intelligence Index：87 家伙伴、134 项基准**
Zoom、ServiceNow、HubSpot、You.com 等 45 家伙伴新增 68 个基准，使指数覆盖 87 家伙伴、20 个领域、134 项评测，用以展示开源模型在真实工作任务上的表现。
评测正在从「通用榜单」分裂成「各行业自建题库」——这是开源模型真正进入采购流程的前提。
来源：[fireworks.ai](https://fireworks.ai/blog/practitioners-show-where-open-models-are-closing-the-performance-gap-on-real-work/)

## 💡 工具与技巧

**🧰 Claude Code 两行改动，把多 server MCP 的定义开销削掉 85% 以上**
Ado Kukic 介绍：添加 `tool_search_tool_bm25_20251119`（自然语言查询）或其 regex 变体，并对很少使用的工具设置 `defer_loading: true`。工具定义从「全量常驻上下文」变成「按需检索」，是上下文预算最划算的一笔省。
来源：[x.com](https://x.com/adocomplete/status/2128985231051120656)

**🧹 一个可复用的提示词：把仓库里写给 Agent 的散文换成可执行约束**
Grok Bot 工程负责人 Lauren Tan 分享提示词，用于审计仓库中面向智能体的非结构化文本（`AGENTS.md`、skills、cursor rules 等），尽可能把它们替换为可执行代码、类型、lint 与测试。
方向值得抄：**能被编译器检查的规则，就不该写在自然语言里**。
来源：[x.com](https://x.com/poteto/status/2128595523787431957)

**🎨 Recraft 实测 FLUX 3.1 Image：八组新提示词，对照 FLUX 3 与 Recraft V4.1 Pro**
Black Forest Labs 的 FLUX 3.1 Image 已上线 Recraft Studio，Recraft 用八个新提示词与上代 FLUX 3 Image、自家 V4.1 Pro 并排对比，并测试了官方主打的编辑功能。
第三方并排测试比官方 Demo 可信，尤其当测试方自己也卖模型时——参照系有利益，反而更该看它怎么设定条件。
来源：[recraft.ai](https://www.recraft.ai/blog/flux-3-1-image)

---

## 📎 数据源与核实说明

数据源：AIHOT `aihot.news/api/v1/items?limit=50` 与 `dailies/latest`（日报 date 2026-12-05、窗口 12-04T00:00Z–12-05T00:00Z），经代理实测 50 条；接口本轮强制压缩，`curl` 须加 `--compressed`（否则 406 compression-required）。

核实说明：Anthropic/OpenAI 联合声明为官方文本，「不影响 NIST 后量子标准」「无即时威胁」为其自述、无第三方复核；Replit 的 2027–2028 时间表转述自 NSA 等机构 12-02 警示，未核原文；Meta 的密码分析成果限于 AEGIS-128L **弱化版本**，不可外推为算法被攻破；英伟达「重大缺陷」与出口合规复查据其 SEC 延迟申报通知（经 TechCrunch 报道），全文未逐条核对；SemiAnalysis 的 75 倍与 35–45 万美元 ASP 为其对贸易统计的推算；OpenAI 500 亿美元为 WSJ 单一信源、未见公司确认；布罗克曼备忘录据彭博社报道，未获原文；MiniMax M4 的 1589 tok/s 为技术报告自述、硬件为昇腾 950DT 指定型号，未独立复测；Qwen4 的 512.1 tok/s 与 18GB 为 SGLang、Unsloth 各自口径；Anthropic 可解释性与中期选举数据均自我发布；Fireworks 指数为平台方自建；85% 与 0.002% 分别为 Ado Kukic 与 Anthropic 自测口径。配图 `cover/5.webp`（第 340 天 % 21 + 1）。
