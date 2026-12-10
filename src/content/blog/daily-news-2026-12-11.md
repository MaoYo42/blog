---
title: "每日科技速递 | 2026-12-11 — AI · 科技 · 经济"
description: "英伟达把合规做成产品：黄仁勋在国会宣布改为交付整机系统、保留所有权并要求披露全部终端用户；同日英国上诉法院判 Getty 败诉，认定模型权重不构成侵权副本，而美国众议院两项法案拟对开源权重模型做 KYC 审查。产品侧 Gemini 智能眼镜开售、微软 MAI Code 2.1 以十分之一成本追平 GPT 6.2 Astra。"
date: 2026-12-11T07:25:00+08:00
categories:
  - 科技
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Nvidia
  - Google
  - Microsoft
  - Anthropic
  - Qwen
cover: https://maoyo42.github.io/blog/img/cover/10.webp
---

今天的主线是**合规正在从成本项变成产品形态**。黄仁勋第三次到国会作证，宣布英伟达从卖部件转向端到端合规：交付完整计算机系统、保留系统所有权、要求披露所有终端用户、必要时申请商务部许可，并做实地检查。同一天，英国上诉法院判 Getty 败诉、认定模型权重本身不是侵权副本，美国众议院却在推两项要求开源权重模型做身份登记与发布限制的法案——三个方向同时在拉扯同一件事：算力和权重到底算谁的东西。产品侧，Google 的 Gemini 智能眼镜正式开卖，微软用十分之一成本把编码模型送进榜单前六。

## 🌍 国际动态：眼镜开卖，权重上庭

**🕶️ Google Gemini 智能眼镜开售：41g、9 小时、70+ 语言实时翻译**
Google 联合 Samsung、Gentle Monster、Warby Parker 打造的智能眼镜今日上架，Google Labs 副总裁 Josh Woodward 给出的规格是整机 41g、单次充电最长 9 小时、支持 70 多种语言实时翻译，并带一个物理开关用于彻底断电；镜片两侧都做了隐私提示设计，内置 Gemini 提供翻译、导购、播放音乐、加购物清单等日常协助。

为什么重要：这条的意义不在参数而在**形态与合规设计**——41g 与 9 小时把「戴上就不摘」变成可能，两侧隐私指示灯和物理开关则是对前代智能眼镜最大社会阻力（偷拍）的直接回应。影响上，实时翻译是少数真正只有可穿戴形态才成立的场景，它把翻译从「打开 App」变成「听得到」；但真正的门槛在渠道与生态，Google 拉三家眼镜品牌分工（硬件、时尚、验光零售），说明它要的是铺货而不是单品发布。来源：[Google](https://x.com/Google/status/2131128559779614918) · [Josh Woodward](https://x.com/joshwoodward/status/2131074439009947711)

**🧮 微软 MAI Code 2.1：AA Coding Index 第 6，成本约为 GPT 6.2 Astra 的十分之一**
Microsoft AI 宣布 MAI Code 2.1 在 Artificial Analysis Coding Agent Index 得 53 分、排名第 6，与 GPT 6.2 Astra 同分，但每任务成本约为后者的十分之一，比自家 MAI Code 2 提升 14 分；成绩基于 GitHub Copilot CLI 测得，官方称即将通过 GitHub Copilot 与 Microsoft Foundry 开放。

为什么重要：编码智能体的竞争轴线已经在 2026 年彻底换轨——**同分不同价**比多考两分更能决定企业选谁。十分之一成本意味着同样的月度预算可以把 agent 调用量放大一个量级，直接改变「哪些任务值得交给模型」的边界。需要注意的是榜单口径：53 分为单一指数、单次运行测得，且尚未公开可复现的第三方测评，实际稳定性与长会话表现仍需观察。来源：[Microsoft AI](https://x.com/MicrosoftAI/status/2131059553689280603)

**⚖️ 英国上诉法院判 Getty 败诉：模型权重本身不构成侵权副本**
英格兰及威尔士上诉法院一致驳回 Getty Images 的上诉，认定 Stable Diffusion 导入英国的模型权重不属于侵权副本。理由有两条：英国 1988 年版权法的进口与分发条款一般只适用于实体物，而模型本身既不含完整照片、也不含其实质部分。法院同时留了口子——若模型被证明存储了受版权作品，或预装在设备上进口，结论可能不同。

为什么重要：这是**权重法律地位**第一次由上诉层级法院正面确认，直接减轻了模型分发与跨境部署的法律不确定性。但它窄得很有讲究：判的只是「权重文件是不是侵权副本」，不是「训练是否合法」，也不覆盖模型记住作品的情形。所以对训练数据授权的诉讼主线没有因此关闭，反而给出了原告新的举证方向——去证明模型内部确实存储了可复现的作品。来源：[The Decoder](https://the-decoder.com/uk-court-rules-ai-model-weights-arent-an-infringing-copy/)

**🏭 黄仁勋赴国会：英伟达改做端到端合规，交付整机并保留所有权**
黄仁勋第三次出席美国国会作证，宣布英伟达转向端到端合规业务模式：向云服务商交付完整计算机系统而非单个部件、保留系统所有权、要求披露所有终端用户、必要时须获美国商务部许可，并实地检查设备以核实合规。

为什么重要：这是对走私案与出口管制压力的直接产品化回应——**把「卖芯片」改成「租系统」**，所有权与终端用户披露让转售链条无处可藏，实地检查则把合规从纸面变成可执行动作。代价是英伟达自己要背资产与运维责任，商业模式从一次性出货变成持续关系；对下游云商而言，采购从买硬件变成买受监管的服务，交付周期与议价结构都会变。来源：[TechCrunch](https://techcrunch.com/2026/12/10/here-is-jensen-huangs-plan-to-stop-nvidia-chip-diversion/)

**📜 美国众议院两项法案拟对开源权重模型做 KYC 审查并限制发布**
有开发者援引法案文本称，美国众议院正推进两项针对开源权重 AI 的两党法案：一项要求平台对上传或下载特定开源模型的用户做身份登记，另一项拟在相关机构认定后限制美国境内模型权重发布，并设罚款条款。

为什么重要：若成法，这会是**开源权重第一次被当成可管制的「出口物」**。身份登记改变的是分发侧的默认匿名性，发布限制则直接冲击 Hugging Face 这类托管平台的运营模型。需要明确的是，目前只见法案文本转述、未见委员会正式文本与表决安排，通过概率不宜高估；但方向与英国判例、欧盟治理思路形成对照，值得持续跟踪。来源：[原帖](https://twitter.com/superalesha/status/2130956967006908910)

## 🇨🇳 国内动态：把多模态塞进一段代码

**🎨 千问 Qwen-SVG：用一段 SVG 代码统一表示图像、文字与音频**
Qwen 团队发布 Qwen-SVG，提出用单一 SVG 代码作为视觉、语言与音频的统一表示：图像和视频由 `<path>`、渐变与 `<animateTransform>` 绘制，文本用 `<text>` 排版或路径描摹笔画，音频用 `<cosine>` 存量化余弦系数、`<band>` 描述噪声能量，再由 JavaScript 解码重建语音、音效与音乐。

为什么重要：这走的是与「离散 token 大一统」不同的路子——**用可读、可编辑、可渲染的矢量代码当载体**，好处是生成结果天然可分层编辑（改一个 path 就是改一个物体）、天然可被浏览器直接执行，坏处是音频这类连续信号要被压进可读标记，保真度与码率是明显短板。方向上的价值在于：如果统一表示本身可读，模型输出的可解释性与后期编辑成本会同时下降。来源：[Qwen GitHub](https://github.com/QwenLM/Qwen-SVG)

**🧰 个人开发者开源 Agent Cast Skill：在原有客户端里让 Claude、GPT、Gemini 互相派活**
开发者「卡兹克」开源 Agent Cast Skill（MIT 协议），让用户在 Claude Code、Codex、Antigravity 等已有 Agent 客户端里用一句话调用其他 Agent 协同，不必切换窗口复制粘贴。

为什么重要：这类工具解决的是**多 agent 协作的最后一公里**——模型能力早已够用，卡住人的是「怎么把任务交给另一个 agent 而不丢上下文」。以 Skill 形式寄生在现有客户端里，等于绕过各家 API 与 UI 差异，成本几乎为零。但它也暴露一个现实：跨厂商编排目前仍靠个人脚本，没有标准协议来保证上下文、权限与计费的一致性。来源：[数字生命卡兹克](https://mp.weixin.qq.com/s/DJbTeSLYLn3qVMPA2O_5_g)

## 📌 三条值得记住的数字

**📈 Epoch AI：若增速延续，OpenAI 与 Anthropic 2027 年合并年化收入或达 5000 亿至 1 万亿美元**——其模型起点是 2026 年 9 月两家合计约 1200 亿美元年化收入（OpenAI 约 500 亿、Anthropic 约 700 亿）、月增速约 10%，期间两次「解锁式」激增分别对应编码与智能体。这是外推而非预测，10% 月增速维持两年的假设本身就极端。来源：[Epoch AI](https://epochai.substack.com/p/what-happens-if-ai-revenue-growth)

**🧪 OpenAI 发布 CryoAnalysisBench：GPT-6.2 Astra 自主完成冷冻电镜分析**——与 Ligo Biosciences 合作的 100 项任务，覆盖密度图重建、原子模型构建、局部分辨率提升与从原始影片到原子模型的全流程。科研 agent 的评测正从「能不能答对」转向「能不能跑完整条湿实验后处理链」。来源：[OpenAI](https://openai.com/index/reconstructing-molecular-structures-with-ai)

**🧬 Google DeepMind 发布 AlphaFold Kinome**——基于 AlphaFold 3 预测激酶如何给目标蛋白加磷酸标签以调控细胞信号，把结构预测推向「信号网络怎么接线」。同日 Google 还发布 Gemini Transcribe Live 1 与 Gemini Transcribe 1 两款语音转写模型，并放出 Ai2 用 3072 块 TPU v4 在 17.8 天内预训练 72.6B MoE（每 token 激活 4.1B、14 万亿 token）的合作结果，称训练算力减少约 70%。来源：[DeepMind](https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/) · [Ai2](https://allenai.org/blog/google-cloud-neurips)

## 核实说明
本篇依据 AIHOT（aihot.news/api/v1）items?limit=50 与日报接口实测整理，日报窗口为 2026-12-09T00:00Z–12-10T00:00Z，另补 12-10 当日新条目（最新 12-10T21:20Z）；接口强制压缩，curl 须加 `--compressed`。眼镜的 41g／9 小时／70+ 语言为 Google Labs 高管推文口径、未实测；MAI Code 2.1 的 53 分与「十分之一成本」为微软自述、基于 Copilot CLI 单次测得；Getty 案的判决理由据 The Decoder 对判决的报道、未核判决书原文；众议院两项法案目前仅见开发者对文本的转述、未见委员会正式文本；黄仁勋的合规方案为 TechCrunch 对国会作证的报道；Qwen-SVG 的表示方式与音频解码细节据其 GitHub 仓库说明、未复现保真度；Epoch AI 的 1200 亿／10% 为客座文章模型假设、非公司披露；CryoAnalysisBench／Olmo／AlphaFold Kinome 数字均为官方口径。
