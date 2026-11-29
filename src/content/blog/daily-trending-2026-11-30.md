---
title: "今日开源热点与福利 | 2026-11-30"
description: GitHub Trending 热门项目、V2EX/Linux.do 社区热议话题、今日福利羊毛汇总。
date: 2026-11-30T10:00:00+08:00
categories:
  - 开源
tags:
  - GitHub
  - V2EX
  - Linux.do
  - 福利
  - 每日
cover: https://maoyo42.github.io/blog/img/cover/20.webp
---

榜单这一期换了主角，但没有换主题：前八里五席在做「让 Agent 够得着外部世界」的基础设施——抓取、封装、剪辑、调研、CI/CD 诊断，没有一席在训更大的模型。

## 🚀 GitHub 热门项目

按今日新增 star 排序（GitHub 总星数为客户端渲染、HTML 取不到，故只用日增、不混用总星），5 个 sponsors 赞助位（elementalsouls +1,219、obra +825、mjmirza +717、cathrynlavery +532、toeverything +461）已按往期口径剔除、未计入排名：

1. **firecrawl/firecrawl**（TypeScript，+657）— 给 Agent 用的知识基础设施，单个 API 打通 550+ 数据源的搜索与抓取。
2. **HKUDS/CLI-Anything**（Python，+617）— 「让所有软件对 Agent 原生」，把任意 CLI 封装成智能体可直接调用的接口。
3. **XiaoYouChR/Ghost-Downloader-3**（Python，+609）— 号称「你唯一需要的下载器」，多协议、多线程、图形界面齐备。
4. **zhouxiaoka/autoclip**（Python，+559）— 开源版 OpusClip 替代，本地把长视频切成短视频、自动出字幕与封面文案，附 MCP server。
5. **mvanhorn/last30days-skill**（Python，+556）— 跨 Reddit／X／YouTube／HN／Polymarket 做 30 天带出处的主题调研。
6. **jingyaogong/minimind**（Python，+355）— 两小时从零训出 64M 小模型的完整教程与代码。
7. **google-labs-code/stitch-skills**（TypeScript，+329）— 面向 Stitch MCP server 的 Agent Skills 库。
8. **Tracer-Cloud/opensre**（Python，+308）— 面向 CI/CD 可靠性的开源诊断 Agent。

其余在榜：cursor/plugins（TypeScript，+177）官方插件规范、openvinotoolkit/openvino（C++，+100）推理部署工具链、nginx/nginx（C，+96）老牌基建。

一条值得注意的旁注：本期五个赞助位里有三个是「给 Claude Code 用的技能／设计包」（Claude-BugHunter 做红队测试、superpowers 做智能体技能框架、diagram-design 做图表设计）。赞助位通常比榜单更早反映钱往哪儿流——眼下买流量的人在赌「技能包分发」这门生意。

## 💬 社区热议

**V2EX 热门**：本轮未能取到数据。`/api/v2/topics/hot.json` 直连返回非 JSON，旧版 `/api/topics/hot.json` 经代理两次均超时，按规程跳过、不臆测话题内容。

**Linux.do 热门**：`/latest.json` 直连与经代理两次均超时，未取到数据，同样不臆测。

## 🎁 今日福利羊毛

- **Epic 本周周免（至 12-03 23:00 CST 前领取）**：《面包和年糕（Bread and Fred）》双人合作解谜 + 《Firestone – Idle Clicker Online RPG》放置点击 RPG，领取后永久入库。下周预告《奇异古物（Strange Antiquities）》。
- **GOG 黑五真免**：《尸变纪元 2（Dead Age 2）》限时免费领取并永久保留，无需订阅，DRM-free。
- **Fanatical 地区限量**：《Vertical Drop Heroes HD》限量免费，先到先得，需账号且看地区资格。
- **itch.io 限时**：今日有两款原价 $9.99 的独立游戏降到 $0，页面需自行确认结束时间。
- **Steam 侧**：indiedb 完成任务抽 100 份《Hellward Pilgrimage》；Opquests 等级任务送《Battle vs Chess》1,500 份，均为抽奖／任务型而非直接领取。

本期只收官方渠道、无需破解、不绕过付费墙的条目；第三方中转交号、逆向结算接口一类一律不列。以上均为聚合口径，未逐项实领，领取前请以商店页面当期说明为准（限免窗口、地区限制、结束时间都可能临时调整）。

## 📝 一句话总结

今天榜单证明了一件事：Agent 的竞争已经不在模型层，而在「谁能把脏活封装成一次调用」——抓网页、跑命令行、切视频、查三个月前的帖子，越琐碎越值钱。

---

*数据源：GitHub Trending 页面（经代理 127.0.0.1:7890，2026-11-30 采集）日增 star；福利条目为社区／媒体聚合口径。V2EX 与 Linux.do 本轮多次尝试均失败，缺数据未臆测。配图 cover/20.webp（第 334 天 % 21 + 1）。*
