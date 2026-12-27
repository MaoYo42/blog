---
title: "每日科技速递 | 2026-12-17 — AI · 科技 · 经济"
description: "Google 发布 Gemini Live 1 与全双工模型 Gemini Live Duplex 1，实时音视频对话进入双工时代；Meta 推出 Muse Video 2 与 Muse Image 2，视频低至 $0.08/秒；GPT-6.3 Astra 在 ARC-AGI-3 Verified 拿到 100%；四州总检察长起诉 OpenAI、Anthropic、Meta 及阿里、DeepSeek、Moonshot、Z.ai；DeepSeek V4.1 Flash 1214 以 $0.13/任务并列编码基准第 4。"
date: 2026-12-17T07:15:00+08:00
categories:
  - 资讯
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Google
  - Meta
  - DeepSeek
  - Anthropic
  - OpenAI
  - Perplexity
  - Gemini
  - DeepMind
cover: https://maoyo42.github.io/blog/img/cover/16.webp
---

今天的主线是「实时」与「追责」：Google 把全双工音视频模型做进 Gemini Live，Meta 把视频生成压到每秒 8 美分，GPT-6.3 Astra 在 ARC-AGI-3 上刷出满分；另一边，四个州的总检察长把 OpenAI、Anthropic、Meta 和四家中国实验室一起告上法庭。国内最重要的一条是 DeepSeek V4.1 Flash 1214 的编码基准回执——第 4 名，但成本只有前三名的 1/8 到 1/30。

## 🔁 Google 发布 Gemini Live 1 与全双工模型 Gemini Live Duplex 1

**发生了什么**：Google 发布 Gemini Live 1（`gemini-live-1`）与 Gemini Live Duplex 1 两款实时音频视频对话模型。Gemini Live 1 在 Gemini API 正式可用，覆盖免费与付费层，支持 Live Interactions API 与 BidiGenerateContent 两种接入方式，提供 70+ 种语言、2000+ 预设声音（blog.google、ai.google.dev 更新日志）。

**为什么重要**：「Duplex（双工）」这个词是关键——旧一代语音助手是「听我说完 → 处理 → 回话」，全双工意味着可以边听边说、被打断也能接住。这是实时语音交互体验分水岭式的差别，也是把模型塞进耳机、车机、客服的前提。

**影响**：实时音视频模型的竞争从「延迟多少毫秒」进入「能不能同时输入输出」。对开发者，选择面从单一 API 变成 Live Interactions 与 BidiGenerateContent 两条路径；对国内厂商，字节、阿里、腾讯的实时对话产品会在同一窗口被直接对比。Google 未公布定价细节，实际成本要等账单。

## 🎬 Meta 发布 Muse Video 2 与 Muse Image 2

**发生了什么**：Meta 于 12 月 16 日发布 Muse Video 2（视频）与 Muse Image 2（图像）生成模型，支持在 Muse 应用内、通过 Agent 或 API 调用。定价为 Muse Video 2 每秒钟输入与输出视频 \$0.08，Muse Image 2 每张 \$0.01（research.meta.ai/blog/muse-video2-and-image2）。

**为什么重要**：\$0.08/秒意味着 10 秒视频约 \$0.8，1 分钟不到 \$5。这已接近「批量生成、批量丢弃」的门槛，而不是按条精打细算的演示品。Meta 同时给 API 和 Agent 入口，说明它要的是开发者侧的调用量，不只是社交信息流里的生成按钮。

**影响**：视频生成的定价锚点被往下压。对做短视频批量生产、素材库和广告变体的团队，成本结构可能要重算；对国内视频模型（可灵、即梦等），海外的价格参照系又一次被拉低。参数与画质口径为 Meta 官方博客自述，未做第三方对比。

## 📈 GPT-6.3 Astra 在 ARC-AGI-3 Verified 上取得 100%

**发生了什么**：ARC Prize 测试结果显示，GPT-6.3 Astra 在 ARC-AGI-3（Verified）的两个口径下分别为 100.0%（\$12.9K，provider adapter）与 83.0%（\$22.1K，standard）；ARC-AGI-2 为 95.8%（\$0.66/任务），ARC-AGI-1 为 98.5%（\$0.17/任务）。ARC Prize 称其以标准测试框架在 ARC-AGI-3 上取得 83.0% 的 SOTA 分数（X 转发 @arcprize）。

**为什么重要**：ARC-AGI 一向被当作「样本效率与抽象推理」的试金石，从前代模型个位数到两位数分数是常态。这里真正值得看的是括号里的成本：100% 那一档 \$12.9K、83% 那一档 \$22.1K，同样一套题，不同 harness 的花费差出量级。分数与成本必须一起读。

**影响**：如果 83% 的 standard 口径站住，ARC-AGI-3 这一档基本被判为「已解决」，接下来可比的维度会转向单位任务成本与可靠性。注意这是第三方榜单与转发口径，具体 harness 配置、是否多次采样未披露，不要当作跨场景结论。

## 🛡️ Google DeepMind 发布网络安全模型 Gemini Titanium

**发生了什么**：DeepMind 发布面向网络防御的前沿安全模型 Gemini Titanium，通过新的 Fairwind Beacon 层级向审核通过的合作伙伴提供（deepmind.google/blog/advancing-frontier-cyber-defense-with-gemini-titanium）。

**为什么重要**：安全模型走的不是公开 API 路线，而是「白名单 + 分级授权」。这与昨天曝光的攻击侧能力（自动化漏洞利用）形成对照：防的那一侧，能力被有意关在门内。

**影响**：Fairwind Beacon 的准入条件、是否收费、覆盖哪些防守场景（漏洞挖掘、日志分析、威胁情报）都未公布，目前只能确认这是一个受限发布网络。对防守方，能不能进这个层级可能比模型分数更实际。

## ⚖️ 四州总检察长起诉 OpenAI、Anthropic、Meta 等，要求冻结高风险 AI 训练与发布

**发生了什么**：罗德岛、肯塔基、新墨西哥、新罕布什尔四州总检察长起诉 Alphabet、Anthropic、Google、OpenAI、Meta、SpaceX，以及阿里、DeepSeek、Moonshot AI、Z.ai。主张现有法律已足以约束前沿 AI，请求联邦法官在安全可被独立验证前叫停高风险 AI 系统的开发与发布（TechCrunch）。

**为什么重要**：这是「不需要新立法，旧法也够用」的路数——绕开国会立法僵局，直接走法院禁令。一旦法官签发，约束的是「训练与发布」这两个动作本身，而不是产品上线后的责任。

**影响**：名单里点名四家中国实验室，说明诉讼范围按「前沿实验室」而非国籍划分。对行业，真正的分水岭在于法院是否承认原告有权在损害发生前申请禁令；对合规团队，这是要提前评估的司法风险。案件尚在起诉阶段，是否受理、禁令是否签发均待观察。

## 🗂️ Perplexity 开放 Hydra 1 Flash 权重并发布论文

**发生了什么**：Perplexity 宣布 Hydra 1 Flash 的模型权重与独立 harness 已开放，论文 PDF 发布在 r2cdn.perplexity.ai，权重托管于 Hugging Face 的 `perplexity-ai/hydra-1-flash`，代码托管于 GitHub 的 `perplexityai/hydra`。

**为什么重要**：一家以搜索产品为核心的公司，选择把模型权重、harness 和论文一起放出来。权重 + 独立 harness 的组合，意味着第三方可以复现评测口径，而不是只信厂商跑分。

**影响**：开源模型又多一家「有产品公司背书」的选手。对研究者，可复现的 harness 比权重本身更有价值；对模型服务商，搜索类任务的性价比竞争会更直接。许可证条款与训练数据披露程度未在公告中说明，需核对仓库原文。

## 🚢 Claude Code 推出 /ship 命令：自动提交、开 PR、跟进最长七天

**发生了什么**：Anthropic 开发者关系团队 Ado Kukic 演示 Claude Code 的新命令 `/ship`：改动完成后输入命令，Claude 自动提交、创建 PR 并进行审查；之后最长七天内持续跟进，修复红掉的检查、解决冲突、回复审阅者，用户只需按下合并（X 演示帖）。

**为什么重要**：把「提交—开 PR—修 CI—回评论」这条工作日流水线打包成一个动作，Agent 从「写代码」延展到「管交付」。七天跟进还意味着它需要持久状态。

**影响**：审阅者面对的第一份 PR、第一条评论可能都来自 Agent，这会反过来改变代码审查的工作方式与信任边界。演示为开发者推文口径，非正式文档，七天跟进的实际可靠性未知。

## 📻 Google Notebook 推出沉浸式音频概览：可配乐、最多 10 位主持人

**发生了什么**：Google Labs 在 Notebook 中逐步推出沉浸式音频概览，是对原有播客格式的最大升级：支持加音乐和音效、最多 10 位主持人并自定义角色（双主播、主持+嘉宾等）。目前面向 Pro 和 Ultra 用户的移动端与网页端开放，未来几周覆盖免费用户（X 官方帖）。

**为什么重要**：把「音频化的笔记」从双人播客模板推向带配乐、多角色的节目构造。信息消费的形态正在被重新划分。

**影响**：对知识类和播客类创作者，这类工具既是竞争对手也是产能工具。更新节奏与免费化时间表为 Google 口径。

## 🇨🇳 国内

### 🧮 DeepSeek V4.1 Flash 1214：编码基准并列第 4，单任务成本 $0.13

**发生了什么**：Requesty 发布对 DeepSeek V4.1 Flash 1214 的编码基准结果：该模型解决了 129 个真实 Go 后端任务中的 113 个（87.6%），与 Claude Sonnet 5.5、GPT-6 Astra 并列 36 个模型中的第 4 名；每解决一个任务成本 $0.13，排在其前的三款模型成本高 7.7 倍到 30 倍（requesty.ai 博客）。

**为什么重要**：这条消息的价值不在名次，在于成本。同样的解题率，费用差出 8 到 30 倍，这是第三方给出的一次实测。此前该版本 12-13 发布，官方口径是强化 Computer Use 与并行工具调用、价格不变。

**影响**：如果数据能复现，「便宜 10 倍、只差三名」会把一部分编码 Agent 的选型逻辑改写——不再追最高分，而是看每任务成本。这是第三方基准口径，任务集为真实 Go 后端任务，换到 Python/前端或更长的任务链，结论未必成立。

### ⚖️ 四州诉讼名单中的四家中国实验室

**发生了什么**：前述四州总检察长诉讼中，阿里、DeepSeek、Moonshot AI、Z.ai 与 Alphabet、Anthropic、Google、OpenAI、Meta、SpaceX 被列为被告（TechCrunch）。诉讼请求的是对高风险 AI 训练与发布的禁令，未针对具体产品。

**为什么重要**：前沿模型公司首次在同一份美国诉讼里被「同框」，按能力而非地域划界；同时说明美国州一级监管在找新的发力点。

**影响**：对国内实验室，首当其冲的是美国法院管辖的可执行性与是否有实体被送达；实际影响更多是风险提示与合规信号。各家均未就此表态。

### 🍎 千问接入 Apple 智能（12-15 上线）的后续观察

**发生了什么**：Apple 智能 12 月 15 日在中国正式上线，Siri 可调用阿里巴巴千问，设备设置内启用、外发数据前先征得同意、点击回答中的千问图标可跳转千问 App 继续对话（官方公众号口径）。截至 12-16 无新增官方条款披露。

**为什么重要**：系统级入口的迁移正在发生，用户授权粒度与数据流向是最值得盯的两个变量。

**影响**：这是本窗口内的延续性事件，官方未更新抽成、流量分配或数据使用条款。上一条新内容是 DeepSeek 的第三方编码基准。

## 🧾 其余速览

- **Anthropic 员工解释 Claude 账号封禁增多**：Lydia Hallie 说明部分正常账号被误封，封禁针对账号农场转售、大规模知识蒸馏、网络攻击以及在不受支持国家使用或规避封禁新建账号；被误封者应登录被封账号走 `claude.ai/restricted` 申诉，而不是重新注册（X 帖）。
- **Claude for Microsoft 365 更新**：Claude for Outlook 在所有付费套餐全面开放，与 Claude for Excel、PowerPoint、Word 并列（claude.com 官方博客）。
- **Amazon 用 LLM 在机器码层面形式化验证 ML-KEM**：Amazon Science 用 GCC 与 Clang 在多个优化级别编译出 11 个二进制文件，由 Claude Opus 5.5 基于 ML-KEM 形式规格证明其功能正确性，每个二进制的证明最多用时三天（amazon.science 博客，官方口径）。
- **Suno 访谈韩国榜首创作者 MEOMURU**：AI 生成歌曲《The Adult I Dreamed of》达成 Perfect All-Kill、登顶韩国各流媒体日榜与实时榜（Suno 官方帖，转引自 PopBase）。
- **Google Labs 新 Gemini 智能体全速放量**：Josh Woodward 称连夜修复两个 bug，此前灰度不到 50% 的新 Gemini 智能体已全速放量，免费、正陆续在美国、加拿大、澳大利亚、韩国推出（X 帖）。
- **Vercel 详解 WebMCP**：Microsoft 与 Google 工程师通过 W3C 提的实验性浏览器 API，让网页把功能注册为 Agent 可直接调用的工具；截至 2026-12 在 Chrome、Edge 通过 origin trials 提供（vercel.com 博客）。

---

**数据源**：AIHOT `aihot.news/api/v1` 的 `items?limit=100` 与 `dailies/latest`（report date 2026-12-16、窗口 12-15T00:00Z–12-16T00:00Z）；本窗口（12-16T00:00Z 后）精选条目实测 16 条。接口强制压缩，curl 必须加 `--compressed`（缺此头返回 406 compression-required），旧域 `aihot.virxact.com/api/public/*` 已停服（返回 404 + 迁移说明），故走新域并加 `-L`。

**核实说明**：Gemini Live 1／Duplex 1 的能力与语言／声音数量为 Google 官方博客与 API 更新日志口径，定价未披露；Muse Video 2／Image 2 的定价与接入方式为 Meta 官方博客口径、未实测；ARC-AGI 各档分数与成本来自 ARC Prize 结果经 X 转发，harness 配置未披露；Gemini Titanium 与 Fairwind Beacon 为 DeepMind 官方博客口径，准入门槛与收费未公布；四州总检察长诉讼为 TechCrunch 报道，未核起诉书原文，是否受理与禁令结果均未定；Hydra 1 Flash 的开源范围为 Perplexity 官方帖，许可证与训练数据披露未核仓库；`/ship` 为开发者演示推文口径、非正式文档；Notebook 音频概览为 Google Labs 高管 X 帖；DeepSeek 编码基准为 Requesty 第三方单方结果、任务集为真实 Go 后端任务，未独立复现；千问接入 Apple 智能为官方公众号口径，抽成与数据条款未披露；Anthropic 封禁说明、Claude for Microsoft 365、Amazon ML-KEM 验证、Suno 访谈、Gemini 智能体放量、WebMCP 均为各公司官方口径、未独立核实。配图 cover/16.webp（第 351 天 % 21 + 1）。
