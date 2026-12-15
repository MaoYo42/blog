---
title: "每日科技速递 | 2026-12-16 — AI · 科技 · 经济"
description: "Nvidia 据报道暂停向中国出口 L20、RTX Pro 5000 等部分 AI 芯片；Google DeepMind 发布 Gemini Decision 2 决策模型与 Lyria 4 音乐模型；Claude Science 并入 Claude 网页与桌面端；安全侧，OpenAI 披露「动态怪机编程」的自动利用技术，而美国约 80 个政府机构已因 IIS 漏洞遭 AI 黑客攻击。"
date: 2026-12-16T07:20:00+08:00
categories:
  - 科技
tags:
  - AI
  - 科技
  - 新闻
  - 日报
  - 人工智能
  - 大模型
  - Google
  - OpenAI
  - Anthropic
  - Nvidia
  - Apple
  - 千问
cover: https://maoyo42.github.io/blog/img/cover/15.webp
---

今天的主线是「专业场景」：Google DeepMind 把模型做成「决策模型」和「音乐共同制作人」，Anthropic 把科研工作台并进主应用，OpenAI 则把模型用在了漏洞利用上。国内最重要的一条是 Apple 智能在中国上线、Siri 接上千问；算力侧则是 Nvidia 据报暂停向中国出口数款芯片。

## 🏭 Nvidia 据报道暂停向中国出口部分 AI 芯片

**发生了什么**：据 Reuters 援引匿名消息来源，Nvidia 暂停向中国出口部分 AI 芯片，将停售 L20、RTX Pro 5000、RTX Pro 6000D 等四款，并取消了 12 月少量 RTX Pro 5500 的出货计划（techcrunch.com/2026/12/15/nvidia-reportedly-pauses-ai-chip-shipments-to-china）。

**为什么重要**：被点名的既有数据中心卡，也有工作站级的 RTX Pro 系列。管制的口径正从「顶级训练卡」向「中等算力的专业卡」蔓延，而后者是科研、设计和中小团队最常用的档位。

**影响**：算力供给的不确定性会传导到定价与交付周期。此前第三方 Checkpoint Forensics 估算中国运营方可获取约 12.6 万块数据中心版 Blackwell（约 2.7 万–4 万块在境内、约 8.5 万在亚洲离岸集群），这类报道若持续，离岸集群与第三方转售渠道会成为更被关注的对象。Nvidia 未就此发布公告，以上为媒体报道口径。

## 🧠 Google DeepMind 发布 Gemini Decision 2 决策模型

**发生了什么**：DeepMind 发布决策模型 Gemini Decision 2，在 Artificial Analysis 的 Decision Index 上以 79 分并列第一，较上代提升 13 分，端到端 API 延迟降至 120–170 ms（deepmind.google/blog/gemini-decision-2-a-frontier-decision-model）。

**为什么重要**：这是把「模型」当「决策器」卖，而不是当聊天框卖。百毫秒级的端到端延迟，意味着它能进路由、调度、实时风控这类对时延敏感的系统，替代其中的规则引擎或小模型。

**影响**：如果决策类模型的评分体系站住脚，企业采购的对比项就会从「通用跑分」换成「在你业务里的决策质量＋延迟＋成本」。79 分与第一名并列属厂商引用的第三方榜单，具体口径需复核，不要当作跨场景结论。

## 🎵 Google DeepMind 发布 Lyria 4 音乐模型：先规划结构，再出音频

**发生了什么**：DeepMind 发布 Lyria 4 音乐模型，定位为与音乐人协作的共同制作工具。模型生成前先给出带时间戳的歌曲结构规划；支持上传用户录音作为音频参考、修改单一段落或乐器、整曲转风格，并支持多语言歌词翻译；曲目以 48kHz 渲染，最长五分钟（blog.google）。

**为什么重要**：卖点从「生成一首完整歌」转向「可局部修改、可引用素材」——这正是上一代音乐模型进不了真实制作流程的原因。先输出结构规划，也让修改有了可讨论的中间产物。

**影响**：同一天 Suno 发布 v6.1 与 v6.1-wild，改善长歌曲保真度与人声清晰度、减少 stem 串音。两家都在补「可控性」这一课，音乐生成的竞争从演示片段转为工作流适配。

## 🔬 Claude Science 并入 Claude 网页与桌面端，科学工作台被收编

**发生了什么**：Anthropic 将 Claude Science 从独立应用并入 Claude 网页和桌面端，支持检索科学数据库、在自己算力集群上运行数小时的分析和 GPU 任务，并生成附带代码的可复现图表（claude.com/blog/claude-science-easier-to-use-and-share）。

**为什么重要**：「附带代码、可复现」是科研场景的硬门槛——结果必须能被同行复算。把它做成内嵌能力，比单独一个科研 App 更容易被日常使用。

**影响**：同日 Google 介绍科学家如何在 Antigravity 中用 Gemini 4 加速科研（量子计算、蛋白质设计、开源模拟等）。学术工作台正被几家前沿实验室直接争夺；对科研者的现实问题是算力与数据的托管位置、以及生成图表的可审计性。

## 🛡️ 安全侧：自动利用技术被披露，AI 黑客已打到政府机构

**发生了什么**：OpenAI 介绍一种新的漏洞利用技术「动态怪机编程」：让模型在利用运行期间读取目标的实时堆内存状态，动态定制 payload 与利用路径。在针对 NGINX HTTP/2 漏洞的高负载测试中，硬编码的利用脚本每次都停止，而使用 GPT‑6 Cyber 的智能体利用同样条件下每次都实现代码执行，还能在运行时判断 CPU 是否支持 AVX-512（openai.com/index/dynamic-weird-machine-programming）。另一侧，路透社报道黑客利用微软 IIS 近期曝出的漏洞并借助 AI 工具，攻击了 NASA、能源部、专利商标局等约 80 个美国联邦、州和地方机构（ithome 转述）。

**为什么重要**：一条是能力展示，一条是已发生的事件——攻击侧的自动化程度正在双向抬升：利用脚本能自己适配现场环境，攻击者还能把非专家补进流程。

**影响**：防守方的时间窗口被压缩，打补丁的速度成为主要变量。同时这条披露本身带双重用途，研究者如何平衡公开与风险是行业老问题；斯坦福 HAI 同日提出 AI 网络安全政策的五个问题、Anthropic 提出前沿公司嵌入式独立评估的七项原则并呼吁 2027 年前立法，都是在给这个时间差找答案。

## 🇨🇳 国内

### 🍎 千问随 Apple 智能在中国正式上线，用户可经 Siri 调用

**发生了什么**：12 月 15 日 Apple 智能在中国正式上线，支持符合条件的 iPhone、iPad 与 Mac 机型。用户可在 Siri 中调用阿里巴巴千问提问并直接获取答案，也可用视觉智能询问照片或眼前物品的相关问题；需在系统设置中启用千问，可用已有账户或「通过 Apple 登录」；系统在发送问题、照片或文档前会先征得同意；写作工具支持起草文字和生成图片；点击回答中的千问图标可在千问 App 继续对话。

**为什么重要**：这是国内 AI 助手第一次以系统级入口出现，而且落地方式很明确：用户显式授权、外发数据先征询、结果可跳转到厂商应用。

**影响**：入口之争从 App 挪到系统设置页。对国内厂商，被系统选为一等公民意味着流量与数据，也意味着合规前置；对用户，「同意」这一步的粒度将成为观察点。官方未披露抽成与流量分配条款。

### 🛠️ WorkBuddy 支持体验 GPT-6.3 Astra

**发生了什么**：WorkBuddy 官宣用户可在其产品内体验 OpenAI 的 GPT-6.3 Astra，其引用的 OpenAI 内容称该模型在编码、视觉设计和专业工作方面设定前沿水平，并面向 Plus、Pro、Business 用户在同等套餐下提供比 GPT-6.2 Astra 多 3 倍的用量。

**为什么重要**：前沿模型上线一周内出现在第三方产品里，节奏已经压到「周」为单位。对国内开发者，获取路径的稳定性比模型名称更值得谈。

## 🧾 其余速览

- **ChatGPT dotmail 向 Plus 用户开放**：Plus、Pro、Business 用户可让 dot 用自己的邮箱地址收发邮件、代发消息、回复任务；dot 收到他人邮件时只在获得许可或事先指示下行动，且始终自我介绍、默认把用户留在 cc（ChatGPT 官方 X 帖）。
- **OpenAI 企业 AI 报告**：2026 年典型企业用量翻倍，但前沿企业（前 10%）与典型企业的差距从 5 月的 4.9 倍扩大到 11 月的 8.1 倍（openai.com/index/enterprise-ai-in-2027）。「用量」本身，正在成为新的贫富线。
- **AI 读完大学的实验**：开发者 Riley Walz 于 2025 年 5 月起让 AI 智能体替自己完成美国犹他州 Newlane University 的 22 门课程与 22 次视频口试，2026 年 9 月拿到副学士学位，称无人察觉（The Decoder）。
- **Oracle**：2027 财年二季报称 2027–2030 财年的 AI 基建投资资金已全部落实（不含债务再融资），提前建成得州 Abilene 千兆瓦级园区，单季自由现金流为 −$244 亿（TechCrunch）。
- **Anthropic Economic Index**：AI 暴露程度最高的四分之一行业，年度劳动生产率增速比其他行业高约 6 个百分点；ChatGPT 发布以来高暴露行业每小时产出增长超 20%、低暴露行业仅 3%；报告提示 AI 可能并非唯一原因。
- **Anthropic 对俄欺骗性招募报告（GTG-23003）**：9 月发现至少 12 个账号利用 Claude 支持招募外国公民加入俄罗斯武装部队的行动，幕后为莫斯科一家软件公司，团队至少 52 人，公司称已封禁并与 OpenAI、Meta 共享信息。

---

**数据源**：AIHOT `aihot.news/api/v1` 的 `items?limit=50` 与 `dailies/latest`（report date 2026-12-15，窗口 12-14T00:00Z–12-15T00:00Z）。接口强制压缩，curl 必须加 `--compressed`（未加返回 406 compression-required），旧域已停服，故走新域并加 `-L`。

**核实说明**：Nvidia 停售与取消出货为 Reuters 匿名信源经 TechCrunch 报道，未核 Nvidia 公告；Blackwell 存量为第三方 Checkpoint Forensics 估算；Gemini Decision 2 的 79 分／+13 分／120–170 ms 为 DeepMind 自述、未独立复测；Lyria 4 的参数为 Google 官方博客口径；Claude Science 能力为 Anthropic 官方博客口径；动态怪机编程与 GPT‑6 Cyber 的测试结果为 OpenAI 官方口径、未复现；IIS 漏洞与 80 家机构为路透社报道经 ithome 转述；千问接入 Apple 智能为 Apple／千问官方公众号口径，抽成与数据条款未披露；WorkBuddy 为产品方 X 帖转述 OpenAI 说法；dotmail、企业 AI 报告、Anthropic Economic Index 与 GTG-23003 均为各公司官方口径；Riley Walz 经历为 The Decoder 报道；Oracle 财务数据据其实绩公告经 TechCrunch 转述。配图 cover/15.webp（第 350 天 % 21 + 1）。
