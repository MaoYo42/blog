# Merge Ready Packet（2026-12-28）

## 1. 分支拓扑与隔离边界

- `main`：`791a5c2`（**完全未修改**，未 push）
- `audit/2026-12`：`8d9dd3d`（Round 1 + Round 2：内容/SEO/RSS/bangumi/127.0.0.1/KaTeX/CHANGELOG 修复，7 commits）
- `deps/2026-12-sec`：基于 `audit/2026-12` 切出（Round 3：依赖安全、冷缓存崩溃、Astro 6→7.5.3、`astro.config.mjs` 迁移与循环文档，**独立分支隔离**）

## 2. 推荐合入顺序

1. **先合入 `audit/2026-12` → `main`**（纯线上内容/SEO/RSS/文档修复，零依赖风险）。
2. **再合入 `deps/2026-12-sec` → `main`**（安全补丁 + 冷缓存根治 + Astro 7.5.3 升级，已通过冷/热全量构建与站点断言复验）。

## 3. `deps/2026-12-sec` 增量提交清单（相对 `audit/2026-12` `8d9dd3d`）

| Commit | 主题 | 涉及文件 | 效果 |
| --- | --- | --- | --- |
| `436e62d` | pnpm 11 同步 + 安全 overrides | `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml` | Critical `6 → 1`，High `106 → 4`，`pnpm build` 非交互畅通 |
| `fcd037e` | 冷缓存崩溃根治 | `src/lib/markdown/remark-link-embed.ts` | 原生 `fetch` 替换 `reachable-url`/`got@11.8.6` favicon 探测，冷缓存 build `exit 0` |
| `df20df2` | `astro.config.mjs` 弃用项迁移 | `astro.config.mjs`, `package.json`, `pnpm-lock.yaml` | 迁移至 `markdown.processor: unified({...})`，消除 `markdown.gfm` 弃用警告 |
| `fa2c793` | Astro 6.4.6 → 7.5.3 升级 | `package.json`, `pnpm-workspace.yaml`, `pnpm-lock.yaml` | Critical `1 → 0`，High `4 → 1`，冷缓存构建提速至 `6.99s`（572 页） |
| *(本收尾 commit)* | 循环状态、复盘、合并包与体检 Round 3 | `docs/loop_state.json`, `docs/loop_learnings.md`, `docs/merge_ready_20261228.md`, `docs/site-audit-2026-12-28.md` | 补齐审计追踪与回滚文档 |

## 4. 五维评分与验收矩阵

| 维度 | 评分 | 实测证据 |
| --- | --- | --- |
| 线上正确性 | **5 / 5** | `dist/rss.xml` 20/20 URL 以 `https://maoyo42.github.io/blog/post/` 开头，样式表 `/blog/rss/feed.xsl`；`dist/bangumi/index.html` canonical 为 `https://maoyo42.github.io/blog/404`；`src/content/` 含 `127.0.0.1` 为 `0`；KaTeX 警告 `0` |
| 构建健康 | **5 / 5** | 热缓存 `pnpm build` exit `0`（572 页 `10.04s`）；冷缓存（无 `.cache/og-data.json` 与 `.astro/data-store.json`）`pnpm build` exit `0`（572 页 `6.99s`） |
| 依赖安全 | **5 / 5** | `pnpm audit --json`：**Critical 0**（原 6），**High 1**（原 106，降幅 99.1%） |
| 配置合规 | **4 / 5** | `astro.config.mjs` 已迁至 `unified({...})` 消除 `markdown.gfm` 警告；`robots.txt` 与 `sitemap-index.xml`（571 URL）正常；残留 1 条第三方 `astro-mermaid@2.0.2` 内部注入提示 |
| 合并就绪 | **5 / 5** | 全部按主题原子 commit，无 `dist/` 提交，无 `main` 改动，含完整一键回滚方案 |

## 5. 残余 High 漏洞归属说明（共 1 条）

- **`zod@3.25.76`（High，`GHSA-mrhx-c7xc-m3w5`）**
  - **依赖链**：`astro-koharu@4.1.0` → `astro-robots-txt@1.0.0` → `zod@3.25.76`（`pnpm why zod` 实测）。
  - **不可强升原因**：`astro-robots-txt@1.0.0`（`dist/index.js:112`）调用 Zod v3 专属 API `z.function().args()`；强制覆写到 Zod v4 会直接导致配置加载崩溃（Round 3.1 已实测复现）。
  - **暴露面评估**：仅在静态构建期校验本地 `config/site.yaml` 中的 `seo.robots` 字段，无运行时用户输入路径，风险可控；待 `astro-robots-txt` 上游升级至 Zod v4 或更换替代插件即可清零。

## 6. 一键回滚手册

- **整条 `deps/2026-12-sec` 放弃（退回 Round 2 成果 `audit/2026-12`）**：
  ```bash
  git checkout audit/2026-12
  CI=true pnpm install --frozen-lockfile
  ```
- **仅回滚 Astro 7.5.3 升级（保留 overrides + 冷缓存修复 + `astro.config.mjs` 迁移）**：
  ```bash
  git revert fa2c793
  CI=true pnpm install --frozen-lockfile
  ```
- **仅回滚单步提交（任意 commit 均独立可逆）**：
  ```bash
  git revert <commit-sha>   # 436e62d / fcd037e / df20df2 / fa2c793
  ```
