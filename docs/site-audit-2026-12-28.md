# 博客建立连接后体检报告（2026-12-28）

- **检查仓库**：`/Volumes/SKhynix512/Projects/blog`（`astro-koharu@4.1.0` + `astro@6.4.6`，Node `v26.13.1`，pnpm `11.5.0`）
- **基线提交**：`main` 分支 `791a5c2`（`chore: daily ai news 2026-12-27`）
- **修复分支**：`audit/2026-12`（不修改 `main`，不删除任何文件，不执行 `git push`，不提交 `dist/`）
- **体检基准时间**：`2026-12-27T23:58:29+08:00`

## 0. 决断与假设

1. **包管理器构建绕过**：执行 `pnpm build` 时，pnpm `11.5.0` 检测到 `node_modules/.modules.yaml` 与当前版本不一致，进入交互式提示 `? The modules directory at "/Volumes/SKhynix512/Projects/blog/node_modules" will be removed and reinstalled from scratch. Proceed? (Y/n)` 并挂起。遵循「不删任何文件」护栏，终止交互进程并直接调用 `./node_modules/.bin/astro build` 完成构建基线与复验。
2. **未来日期判定基准**：以当前本地时间 `2026-12-27T23:58:29+08:00` 为界，`date > NOW` 视为未来日期。
3. **低风险修复边界**：仅修复明确的内容/元数据问题（重复精确时间戳、缺失封面、未映射的日报分类漂移、`CHANGELOG.md` 漏录与引号格式损坏），不修改 `astro.config.mjs`、`package.json`、`pnpm-lock.yaml`、页面组件及发布/cron 逻辑。
4. **CHANGELOG 匹配口径**：同时识别历史 `## YYYY-MM-DD` 与现行 `### YYYY-MM-DD` 日期节，并识别 7–8 月损坏的引号条目格式（`- '"..."' --` 与中文引号 `- “...” --`），避免将格式损坏误判为缺稿。

---

## 1. 基线统计

### 1.1 构建基线

- **`pnpm build`**：阻塞于交互确认重装 `node_modules`（日志：`scratch/build-baseline.log:1-2`）。
- **首次 `./node_modules/.bin/astro build`（冷缓存）**：失败（`ASTRO_BUILD_EXIT=1`，日志：`scratch/build-baseline-astro.log`）：
  - 错误数：**1**（`Error: The 'onCancel' handler was attached after the promise settled.`，调用栈 `p-cancelable@2.1.1/index.js:48` ← `got@11.8.6` `Timeout.retry` ← `reachable-url@1.8.3` ← `metascraper` ← `src/lib/markdown/remark-link-embed.ts`）。
  - 警告/失败提示数：**250**（`249` 条 KaTeX `LaTeX-incompatible input ... [unicodeTextInMathMode]` + `1` 条 `[Link Embed] Failed to fetch https://openrouter.ai/blog/insights/kimi-k3-open-source: 404`）。
- **修复后 `./node_modules/.bin/astro build`（`.cache/og-data.json` 热缓存）**：成功（`BUILD_AFTER_EXIT=0`，日志：`scratch/build-after-fix.log`）：
  - 页面构建：**572 页**（耗时 `37.27s`），Pagefind 索引 **576 页**。
  - 错误数：**0**。
  - 警告数：**61**（`56` 条 KaTeX `unicodeTextInMathMode` + `2` 条 Astro 6 `markdown.*` 弃用提示 + `3` 条 Vite/Rollup `@vueuse/core` `/* #__PURE__ */` 注释警告）。

### 1.2 安全审计基线（`pnpm audit --json`）

命令输出（`scratch/audit-baseline.json`，退出码 `1`，总依赖 `1713`）：

- **Critical**：**6** 条
  - `astro` (`<7.2.8 -> >=7.2.8`)：AVIF 图像优化 RCE（`GHSA-26w7-cxv4-gfx2`）
  - `vite` (`>=7.0.0 <7.3.8 -> >=7.3.8`)：Dev Server 暴露导致 RCE（`GHSA-p4f5-76q4-ffq7`）
  - `@waline/client` (`<=3.16.2 -> >=3.16.3`)：评论编辑预览存储型 XSS（`GHSA-crj3-q72p-ggqm`）
  - `piscina` (`<4.9.4 -> >=4.9.4`)：原型污染导致 RCE（`GHSA-67c8-pqhq-4rmx`）
  - `tar` (`<=7.5.18 -> >=7.5.19`)：解压 DoS（`GHSA-23hp-3jrh-7fpw`）
  - `cross-spawn` (`>=7.0.0 <7.1.0 -> >=7.1.0`)：Windows 批处理命令注入（`GHSA-ghv9-86vm-4v8m`）
- **High**：**106** 条（主要集中在 `tar` 20、`undici` 15、`brace-expansion` 15、`fast-uri` 7、`js-yaml` 6、`adm-zip` 5、`svgo` 4、`devalue` 4、`sharp` 3）
- **高危 + 严重合计**：**112** 条（另含 moderate 90、low 27，按要求仅统计高危/严重）。

---

## 2. 问题清单

| 编号 | 严重度 | 文件:行号或路径 | 证据 | 修法 |
| --- | --- | --- | --- | --- |
| A-01 | P0（阻塞） | `node_modules/.modules.yaml` / `pnpm build` | `pnpm 11.5.0` 运行 `pnpm build` 输出 `? The modules directory at ".../node_modules" will be removed and reinstalled from scratch. Proceed? (Y/n)`（`scratch/build-baseline.log:1-2`），非交互式/cron 构建会直接挂起 | 在维护窗口执行 `pnpm install --frozen-lockfile` 重建与 pnpm 11 匹配的 `node_modules`，或在 `package.json` 锁定 `packageManager` 字段 |
| A-02 | P0（构建崩溃） | `src/lib/markdown/remark-link-embed.ts`（经 `metascraper` → `reachable-url@1.8.3` → `got@11.8.6`） | 首次 `astro build` 在外链超时重试时抛出未捕获异常 `Error: The 'onCancel' handler was attached after the promise settled.`（`p-cancelable@2.1.1/index.js:48`，`scratch/build-baseline-astro.log:261-270`）导致构建退出码 1；另见 `src/content/blog/daily-news-2026-09-24.md:53` 外链 404 | 升级或替换 `metascraper`/链接预览抓取层以移除 `got@11.8.6`，或在 `remark-link-embed.ts` 关闭/兜底 `metascraper-logo-favicon` 的 `reachable-url` 重试 |
| A-03 | P1（高） | `src/pages/rss.xml.ts:24,39` 及 `dist/rss.xml:1` | 1) `dist/rss.xml:1` 全部 20 条 `<item><link>` 均为 `https://maoyo42.github.io/post/...`，丢失 `/blog` 子路径（全部 404），根因 `src/pages/rss.xml.ts:39` `const postLink = '/post/...'` 以 `/` 开头导致 `new URL` 吞掉 `site` 路径；2) `dist/rss.xml:1` 样式表为 `href="/blogrss/feed.xsl"`（缺斜杠 404），根因 `src/pages/rss.xml.ts:24` `${import.meta.env.BASE_URL}rss/feed.xsl` | 将 `postLink` 改为 `post/${encodeSlug(postSlug)}`（或拼接 `BASE_URL`），将 `stylesheet` 改为 `${import.meta.env.BASE_URL.replace(/\/?$/, '/')}rss/feed.xsl` |
| A-04 | P1（高） | `package.json` / `pnpm-lock.yaml` | `pnpm audit --json` 报告 **6 Critical + 106 High**（合计 112），含 `astro`、`vite`、`@waline/client`、`piscina`、`tar`、`cross-spawn` 等关键包 | 评估兼容性后升级 `astro`、`vite`、`@waline/client` 并更新 `pnpm-lock.yaml`（通过 `pnpm.overrides` 锁定 `tar`/`undici`/`brace-expansion`/`js-yaml` 等传递依赖） |
| A-05 | P2（中） | `src/pages/bangumi.astro:12` 及 `dist/bangumi/index.html` | `dist/bangumi/index.html` 的 `<link rel="canonical">` 为 `https://maoyo42.github.io/404`（丢失 `/blog` 且指向 404），根因 `src/pages/bangumi.astro:12` `if (!bangumiConfig) return Astro.redirect('/404')` 未拼接 `BASE_URL` | 改为 `Astro.redirect(`${import.meta.env.BASE_URL.replace(/\/?$/, '/')}404`)` 或禁用未配置页面的构建输出 |
| A-06 | P2（中） | `src/content/blog/daily-news-2026-11-03.md:5` 等 35 篇 `daily-news-*.md` | 112 篇 `daily-news` 归属 `资讯`（`config/site.yaml:68` 映射为 `news`），但 22 篇漂移为 `科技`、13 篇漂移为 `AI`，均不在 `categoryMap` 中，导致脱离首页「资讯」分类卡片 | **已修**：统一规范为 `资讯`（见第 4 节） |
| A-07 | P2（中） | `src/content/blog/daily-news-2026-06-12.md:43,45,46,85` 等 39 篇（共 61 行） | 正文同一行出现两个未转义 `$` 金额（如 `$135，估值约 $1.77 万亿`），被 `remark-math` + `rehype-katex` 误判为行内公式，构建产生 56–249 条 `unicodeTextInMathMode` 警告并破坏金额排版 | 对非数学文章关闭 `math`（或在日报模板/历史文章中将金额 `$` 转义为 `\$` 或改写为「美元」/ `USD`） |
| A-08 | P2（中） | `src/content/blog/daily-news-2026-11-04.md:83`、`daily-trending-2026-12-11.md:50` 等 37 篇日报 | 自动化采集把本机代理地址 `127.0.0.1:7890` 写入公开发布正文，且 `:7890` 在渲染时被 markdown 属性插件截断（`dist/post/daily-news-2026-10-26/index.html` 出现 `经代理 127.0.0.1</p><div></div>`） | 调整 cron 发帖提示词，脱敏采集来源说明（不输出本机回环地址与端口），并按需清理历史 37 篇中的 `127.0.0.1:7890` 字样 |
| A-09 | P2（中） | `src/content/blog/daily-news-2026-11-22.md:4` 与 `daily-news-2026-11-24.md:4` | 与同日 `daily-trending-2026-11-22.md:4`、`daily-trending-2026-11-24.md:4` 精确时间戳完全相同（均为 `07:00:00+08:00`），违反 07:00 / 07:15 错峰约定且排序不确定 | **已修**：两篇 `daily-news` 调整为 `07:15:00+08:00`（见第 4 节） |
| A-10 | P2（中） | `CHANGELOG.md`（2026-07-08 处）与 `src/content/blog/daily-news-2026-07-08.md` | 289 篇已发布文章中，`daily-news-2026-07-08.md` 在 `CHANGELOG.md` 完全缺失记录 | **已修**：在 `CHANGELOG.md` 对应日期位置补录条目（见第 4 节） |
| A-11 | P3（低） | `CHANGELOG.md:574,581,588,593,604,615,619,624,634,639,645,655,663,669,675,681,686,691,695,699,713`（共 21 行） | 日报条目未按 `- **标题** —` 格式书写，误写成 `- '"..."' --`（20 条）或 `- “...” --`（`CHANGELOG.md:615`，1 条） | **已修**：统一修复为 `- **每日科技速递 \| YYYY-MM-DD — AI · 科技 · 经济** — `（见第 4 节） |
| A-12 | P3（低） | `src/content/blog/nier-automata-on-mac-guide.md:1-13` | 全站 289 篇文章中唯一缺少 `cover` 字段的文章 | **已修**：补齐 `cover: https://maoyo42.github.io/blog/img/cover/4.webp`（见第 4 节） |
| A-13 | P3（低） | `CHANGELOG.md` 多处（17 组重复日期节、2 条重复日报、52 处 `##` vs 132 处 `###`） | 存在 17 个重复日期标题（如 `2026-12-23` 见 `:19,:24`，`2026-12-07` 见 `:116,:121`，`2026-06-07` 出现 3 次见 `:905,:1008,:1020`）；2 条重复日报记录（原 `:970` `2026-06-01`、原 `:1011` `2026-06-07`）；6–7 月使用 `##` 而 7 月中旬后使用 `###` | 在后续文档整理任务中合并同日区块、统一日期标题为 `### YYYY-MM-DD` 并去重（本次不删行、不重排历史段落） |
| A-14 | P3（低） | `astro.config.mjs:158-163` | Astro 6 构建输出弃用警告：`markdown.remarkPlugins` / `markdown.rehypePlugins` / `markdown.gfm` deprecated（`scratch/build-after-fix.log:1-2`） | 后续主题升级时按 Astro 6 规范迁移至 `@astrojs/markdown-remark` `unified({...})`（本次护栏禁改 `astro.config.mjs`） |
| A-15 | P3（低） | `public/fonts/*/index.html`（4 个文件）→ `dist/fonts/*/index.html` | 4 个字体预览静态页无 `<link rel="canonical">`，且包含外部预览域名 `chinese-font.netlify.app` | 若无需线上暴露字体预览页，可在维护窗口移除这 4 个预览 HTML 或在 `robots.txt` 中 `Disallow: /blog/fonts/` |
| A-16 | P3（低） | `config/site.yaml:198-201` → `dist/_astro/site.BRZwnei-.js` | 友链申请示例 YAML 含占位域名 `your-blog.com`（属预期示例文本，无功能影响） | 无需修改，或按需替换为注释说明 |
| A-17 | P3（低） | `src/content/blog/hermes-agent-guide.md`、`minecraft-on-mac-guide.md`、`obsidian-knowledge-governance.md` | 3 篇文章文件权限为 `0600`（`-rw-------`），其余文章为 `0644` | 必要时执行 `chmod 644` 统一权限 |

---

## 3. 内容层、CHANGELOG 与站点层校验明细

### 3.1 内容层（`scratch/audit_blog.mjs`，289 篇全量）

- **Schema 校验（对照 `src/content.config.ts:27-59`）**：0 错误，0 未知字段。
- **可选字段缺失统计**：`description`: 0、`tags`: 0、`categories`: 0、`cover`: 1（修复后 0）、`keywords`: 284、`updated`: 289、`link`: 289。
- **重复检测**：重复 slug **0**、重复标题 **0**、重复精确时间戳 **2 组**（修复后 **0**）。
- **未来日期**：**0**（基准 `2026-12-27T23:58:29+08:00`）。
- **标题“每日/今日”日期一致性**：全部含日期标题与 `frontmatter.date` 及文件名日期一致，**0 异常**。
- **正文相对内链死链**：**0**。
- **图片引用与 alt**：封面死链 **0**、正文本地图片死链 **0**、缺 `alt` 图片 **0**。

### 3.2 `CHANGELOG.md` 对应性（`scratch/audit_changelog.mjs`）

- 修复前：289 篇已发布文章匹配 288 篇，**1 篇缺失**（`daily-news-2026-07-08.md`），**21 条引号格式损坏**，**0 篇 CHANGELOG 孤立条目**，**17 组重复日期节**，**2 条重复日报记录**。
- 修复后：289/289 全部对应（`blogMissingInCl: 0`, `clMissingInBlog: 0`, `malformedQuoteEntries: 0`）。

### 3.3 站点层（`scratch/audit_dist.mjs`，基于修复后全新 `dist/`，576 个 HTML）

- **`dist/robots.txt`**：存在，内容指向 `Sitemap: https://maoyo42.github.io/blog/sitemap-index.xml`（正常）。
- **Sitemap**：`dist/sitemap-index.xml`（1 条）→ `dist/sitemap-0.xml`（571 条 URL），全部匹配 `https://maoyo42.github.io/blog`，无 `/blog/blog/` 双前缀（正常）。
- **Canonical**：571/576 正常；4 个字体预览页缺失（A-15）；`dist/bangumi/index.html` 指向 `https://maoyo42.github.io/404`（A-05）。
- **RSS（`dist/rss.xml`）**：20 条 `<item>` 全部缺少 `/blog` 前缀，且 `xml-stylesheet` 误拼为 `/blogrss/feed.xsl`（A-03）。
- **域名/本机地址残留**：`localhost` **0 处**；旧模板域名（`cos.cosine.ren` / `shoka.lostyu.me` / `koharu.cosine.ren`）**0 处**；`127.0.0.1` **38 处**（37 篇日报正文中的 `127.0.0.1:7890` + 1 处第三方 `twikoo` JS）；`your-blog.com` **1 处**（友链示例）；`netlify.app`/`vercel.app` **5 处**（4 个字体预览页 + 1 处 `react-tweet` 组件）。

---

## 4. 已修（分支 `audit/2026-12`）

仅修改明显内容/数据问题，未改动任何页面代码、构建配置或发布逻辑：

1. **消除重复精确时间戳（2 篇）**：
   - `src/content/blog/daily-news-2026-11-22.md:4`：`2026-11-22T07:00:00+08:00` → `2026-11-22T07:15:00+08:00`
   - `src/content/blog/daily-news-2026-11-24.md:4`：`2026-11-24T07:00:00+08:00` → `2026-11-24T07:15:00+08:00`
2. **补齐唯一缺失封面（1 篇）**：
   - `src/content/blog/nier-automata-on-mac-guide.md:12`：新增 `cover: https://maoyo42.github.io/blog/img/cover/4.webp`
3. **归正未映射的日报分类漂移（35 篇）**：
   - 将 `daily-news-2026-11-03.md`、`11-04`、`11-14`、`11-22`、`11-24`、`11-25`、`11-27`–`11-30`、`12-01`–`12-18`、`12-20`–`12-25`、`12-27` 共 35 篇中的 `科技`（22 篇）与 `AI`（13 篇）统一归正为 `资讯`（与 `config/site.yaml:68` `categoryMap` 及另外 112 篇 `daily-news-*.md` 保持一致）。
4. **修复 `CHANGELOG.md` 缺口与损坏引号（22 处）**：
   - 在 `## 2026-07-09` 与 `## 2026-07-07` 之间补录 `## 2026-07-08` 与 `daily-news-2026-07-08.md` 对应条目；
   - 修复 21 条损坏的引号格式（`CHANGELOG.md:574`–`:713` 区间，含 `:615` 中文弯引号）为标准 `- **标题** — ` 格式。

---

## 5. 复验构建输出（末 3 行）

命令：`./node_modules/.bin/astro build`（`BUILD_AFTER_EXIT=0`）

```text
astro-robots-txt: `robots.txt` is created.
00:06:03 [build] 572 page(s) built in 37.27s
00:06:03 [build] Complete!
```

---

## 6. Round 2 修复（分支 `audit/2026-12`）

本轮仅修复线上可见错误与文档结构问题，不升级依赖、不重装 pnpm、不修改 `astro.config.mjs`、不操作 `main` 分支、不删除任何文件。每项改动独立提交：

1. **RSS 链接与样式表补全 `/blog` base 前缀**（commit `5f9e981`）
   - 改动：`src/pages/rss.xml.ts:10,24,39` 改用站点 `localizedPath` 生成 `stylesheet`（`/blog/rss/feed.xsl`）和 `postLink`（`/blog/post/<slug>`）。
   - 验证（`scratch/verify_round2.mjs`）：`dist/rss.xml` 20/20 条 `<item><link>` 全部以 `https://maoyo42.github.io/blog/post/` 开头，`<?xml-stylesheet href="/blog/rss/feed.xsl"?>` 正确，异常链接 **0**。
2. **`bangumi` 重定向与 canonical 补全 `/blog` base 前缀**（commit `96d9303`）
   - 改动：`src/pages/bangumi.astro:10,12` 将 `Astro.redirect('/404')` 改为 `Astro.redirect(localizedPath('/404'))`。
   - 验证（`scratch/verify_round2.mjs`）：`dist/bangumi/index.html` 的 `<link rel="canonical">` 为 `https://maoyo42.github.io/blog/404`。
3. **清理日报正文泄露的私网代理地址 `127.0.0.1:7890`**（commit `20a1951`）
   - 改动：`src/content/blog/` 下 36 篇日报（如 `daily-news-2026-10-26.md:127`、`daily-news-2026-11-04.md:83`、`daily-trending-2026-06-24.md:23`、`daily-trending-2026-12-16.md:66` 等共 36 行）移除 `127.0.0.1:7890`，保留自然语义。
   - 验证：`grep -rn "127.0.0.1" src/content/` 输出 **0 处**。
4. **转义非数学段落中的货币 `$` 以消除 KaTeX 误解析**（commit `8aa6921`）
   - 改动：全站无 `math: true` 文章且无 `$$` 块公式；对 51 篇文章 84 行非代码段落中 206 处成对货币 `$`（如 `daily-news-2026-06-12.md:43,45,46,85`、`daily-trending-2026-07-28.md:71`）转义为 `\$`，跳过代码块与行内代码。
   - 验证：KaTeX `unicodeTextInMathMode` 警告数从 **56** 降至 **0**（`-100%`）。
5. **合并 `CHANGELOG.md` 17 组重复日期节并按严格时间倒序重排**（commit `b950027`）
   - 改动：`CHANGELOG.md` 合并全部 17 组重复日期标题（并归正第 776 行 `# 2026-07-16` 与历史 `##` 标题为统一 `### YYYY-MM-DD`），共形成 **167** 个唯一日期节（`2026-12-27` → `2026-05-31`），`## [Unreleased]` 置于 `# Changelog` 下。
   - 验证（`scratch/merge_changelog.mjs` + `scratch/audit_changelog.mjs`）：重复日期标题 **0**、严格倒序 `true`；合并前后顶层条目 **316 → 316**、缩进子条目 **13 → 13**（多重集完全一致），289 篇已发布文章 100% 对应。

### Round 2 复验构建输出

命令：`./node_modules/.bin/astro build`（exit code：`0`）

```text
astro-robots-txt: `robots.txt` is created.
00:25:45 [build] 572 page(s) built in 21.01s
00:25:45 [build] Complete!
```

---

## 7. Round 3 修复（独立分支 `deps/2026-12-sec`，自循环收尾）

在独立分支 `deps/2026-12-sec`（基于 `audit/2026-12` `8d9dd3d`）完成 4 轮自循环，所有改动按主题独立 commit，未改 `main`、未 push、未删项目文件、未提交 `dist/`：

1. **Round 3.1 — pnpm 11 非交互同步 + 安全 overrides**（commit `436e62d`）
   - 改动：`package.json` 升级 `@waline/client@^3.16.4`、`vite@^7.3.8`；`pnpm-workspace.yaml` 顶层 `overrides` 覆盖 `tar`、`cross-spawn`、`piscina`、`undici`、`brace-expansion`、`fast-uri`、`js-yaml`、`adm-zip`、`svgo`、`devalue`、`sharp`、`nanoid`、`browserslist`、`domutils`、`postcss`、`smol-toml`、`source-map-js`、`ws`、`dompurify`、`http-cache-semantics`、`parse5`、`es-toolkit`、`zod@^4`、`@tiptap/core`、`prosemirror-view`、`install-artifact-from-github`；执行 `CI=true pnpm install` 完成 pnpm 11.5.0 同步。
   - 验证：`pnpm audit --json` Critical `6 → 1`，High `106 → 4`；`pnpm build` 非交互 `exit 0`（572 页 `18.17s`）。
2. **Round 3.2 — 冷缓存构建崩溃根治**（commit `fcd037e`）
   - 改动：`src/lib/markdown/remark-link-embed.ts:149-192` 为 `metascraperLogoFavicon` 注入原生 `fetch` + 3s `AbortController` 的 `resolveFaviconUrlWithFetch` 并设 `google: false`，绕开 `reachable-url@1.8.3` / `got@11.8.6` / `p-cancelable@2.1.1` 在 Node 26 下的 `Timeout.retry` 未捕获异常。
   - 验证：移走 `.cache/og-data.json` 与 `.astro/data-store.json` 跑真冷缓存 `pnpm build`，`exit 0`（572 页 `19.68s`），0 错误。
3. **Round 3.3 — `astro.config.mjs` 弃用项迁移**（commit `df20df2`）
   - 改动：`package.json:37` 显式引入 `@astrojs/markdown-remark`；`astro.config.mjs:3,160-165` 迁移至 `markdown.processor: unified({ gfm: true, remarkPlugins, rehypePlugins })`。
   - 验证：`markdown.gfm` 弃用警告归 0（剩余 1 条 `remarkPlugins/rehypePlugins` 提示来自第三方 `astro-mermaid@2.0.2` 内部 hook）；`pnpm build` `exit 0`（`20.29s`）。
4. **Round 3.4 — Astro 6.4.6 → 7.5.3 跨代升级**（commit `fa2c793`）
   - 改动：`package.json` 升级 `astro@^7.5.3`、`@astrojs/node@^11.2.2`、`@astrojs/react@^7.1.11`、`@astrojs/rss@^4.0.20`、`@astrojs/sitemap@^3.7.8`、`@astrojs/markdown-remark@^7.4.0`、`astro-icon@^1.2.0`、`vite@^8.4.2`（保持 `astro-pagefind@^1.8.6` 以兼容主题 `SearchPortal.astro`，0 改主题代码）；`pnpm-workspace.yaml` 更新 `vite: '>=8.4.2'`。
   - 验证：`pnpm audit --json` **Critical `0`**（原 6）、**High `1`**（原 106，唯一残留 `astro-robots-txt@1.0.0 → zod@3.25.76` `GHSA-mrhx-c7xc-m3w5`，原因与暴露面见 `docs/merge_ready_20261228.md`）；`verify_round2.mjs` 与 `audit_dist.mjs` 全绿无回退。

### Round 3 冷缓存复验构建输出

命令：`pnpm build`（移走 `.cache/og-data.json` 与 `.astro/data-store.json`，exit code：`0`）

```text
astro-robots-txt: `robots.txt` is created.
00:57:38 [build] 572 page(s) built in 6.99s
00:57:38 [build] Complete!
```
