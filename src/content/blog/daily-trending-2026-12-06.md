---
title: "今日开源热点与福利 | 2026-12-06"
description: GitHub Trending 热门项目、社区热议话题、今日福利羊毛汇总。
date: 2026-12-06T10:00:00+08:00
categories:
  - 开源
tags:
  - GitHub
  - V2EX
  - Linux.do
  - 福利
  - 每日
cover: https://maoyo42.github.io/blog/img/cover/5.webp
---

今天的 Trending 榜单有点分裂：一边是给编码 Agent 加装配件（技能库、插件规范、DevTools MCP），另一边是加密与本地推理的基础设施回归——bitcoin 核心、llama.cpp、Apple Silicon 上的推理服务器。模型本体继续缺席。

## 🚀 GitHub 热门项目

按今日新增 star 排序（数据为 github.com/trending 页面本次实测）：

1. **mattpocock/skills**（Shell，+1,117）— 来自作者 .agents 目录的真实工程技能集，连续多日霸榜，说明「提示词工程」正在被「技能文件工程」取代。
2. **Niko1221/Strata**（C++，+787）— 一键在 Windows / Linux / Mac 消费级硬件上跑大模型的封装层，卖点是安装体验而非模型本身。
3. **Infisical/infisical**（TypeScript，+513）— 开源密钥、证书、访问管理平台。Agent 要拿凭证，密钥管理就从「运维问题」变成「Agent 基础设施问题」。
4. **bitcoin/bitcoin**（C++，+309）— Bitcoin Core 集成／暂存树，老面孔回榜。
5. **cursor/plugins**（TypeScript，+276）— Cursor 官方插件规范与示例插件。
6. **unslothai/unsloth**（Python，+175）— 本地 LLM／扩散模型的训练与运行 UI，支持 GGUF、MLX 等格式。
7. **ggml-org/llama.cpp**（C++，+169）— C/C++ 推理实现，本地部署的事实标准。
8. **jundot/omlx**（Python，+75）— 面向 Apple Silicon 的推理服务器，带连续批处理与 SSD 缓存，由 macOS 端管理。

另有两个值得留意的条目未进前八：**thesysdev/openui**（TypeScript）在推「生成式 UI 的开放标准」；**ChromeDevTools/chrome-devtools-mcp**（TypeScript）把 DevTools 直接接给编码 Agent。

## 💬 社区热议

- **V2EX**：本次 `api/v2/topics/hot.json` 返回的是 HTML（接口鉴权／风控页），未取到 JSON 数据，按规程跳过，不臆测话题。
- **Linux.do**：`latest.json` 返回 Cloudflare 挑战页（Just a moment...），同样跳过。

社区侧今日缺数据，属采集侧问题，不是社区没话题。

## 🎁 今日福利羊毛

- **Epic 免费领《Strange Antiquities》奇异古物** — 原价 ¥56，12 月 11 日 00:00（北京时间）截止，领取后永久入库，只需 Epic 账号、不绑卡。这是本周时间最近、价值最高的一条。
- **Epic《MAFIA HOTEL》** — 原价 ¥6 的小体量多人社交推理，12 月 7 日截止，顺手领。
- **GOG 免费领《Overclocked: A History of Violence》** — 参考价值 $14.99，DRM-free，登录 GOG 账号在免费区领取。
- **Steam 免费周末** — 《Fallout 76》限时畅玩至 12 月 9 日 15:00；《Starship Troopers: Extermination》至 12 月 7 日 15:00。注意是限时畅玩、不永久入库。
- **软件限免（圣诞扎堆）** — WinXDVD 圣诞活动 22 款软件限免，两轮至 12 月 28 日；VideoProc 圣诞倒数日历填邮箱领码（部分礼品限量 200–1500 份），页面计时约到 12 月 27 日。
- **packet.ai Token Factory** — 三款模型 API 免费调用，免费期到 12 月 16 日，适合做小规模实验。

提醒：上面这类赠版软件多为锁版本授权、无免费更新，领之前看清各自页面说明；不要为了领小礼品绑定主力支付方式。

## 📝 一句话总结

编码 Agent 的配件生态还在扩张，但今天真正抢到流量的是「本地推理 + 密钥管理 + 加密」这套底座；福利侧能永久入库的只有 Epic 那两款，其余是限时畅玩和锁版本授权，别高估。

---

**核实说明**：GitHub 项目名、语言、今日新增 star 为本次 trending 页面实测（mattpocock/skills +1,117、Niko1221/Strata +787、Infisical +513 等），未另调 API 交叉核对总星，故正文只给今日增量、不给总星与绝对排名断言；V2EX 与 Linux.do 均为反爬拦截返回 HTML／挑战页，非空结果，缺数据未臆测；福利条目转述自 12 月 5–6 日的中文限免聚合与 epic 相关汇总，截止时间按各站页面口径记录，领取前请以官方商店页为准。
