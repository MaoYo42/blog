# 自循环复盘记录（Loop Learnings）

## Round 3.1 — 依赖安全补丁与 pnpm 11 适配
1. **pnpm 11 忽略 `package.json` 的 `pnpm.overrides`**：当仓库存在 `pnpm-workspace.yaml` 时，pnpm 11.5.0 会忽略 `package.json` 中的 `pnpm.overrides` 字段，必须写入 `pnpm-workspace.yaml` 的顶层 `overrides:` 才会生效。
2. **semver 范围覆写必须锁定主版本**：对多主版本共存的传递依赖（如 `js-yaml@3/4`、`zod@3/4`），覆写规则必须带主版本上限（如 `'js-yaml@^4': '>=4.3.2 <5'`、`'zod@^4': '>=4.6.6 <5'`），否则跨主版本（如 `js-yaml@5` 取消 ESM default export、`zod@4` 覆盖 `astro-robots-txt` 所需的 `zod@3`）会直接破坏构建。

## Round 3.2 — 冷缓存构建崩溃根治
1. **真冷缓存必须同时清 `.cache/og-data.json` 与 `.astro/data-store.json`**：仅移走 `.cache/og-data.json` 时 Astro Content Layer 会直接复用 `.astro/data-store.json` 跳过 Markdown 渲染，无法复现 `remark-link-embed` 链路。
2. **用原生 `fetch` 替代 `metascraper-logo-favicon` 的 `reachable-url` 探测**：通过 `metascraperLogoFavicon({ resolveFaviconUrl, google: false })` 注入带 3s `AbortController` 超时的原生 `fetch` 探测，在不删减 favicon 能力的前提下彻底绕开 `got@11.8.6` / `p-cancelable@2.1.1` 在 Node 26 下的 `Timeout.retry` 未捕获异常。

## Round 3.3 — `astro.config.mjs` 弃用项迁移
1. **显式声明 `@astrojs/markdown-remark` 依赖**：pnpm 严格隔离下 `astro.config.mjs` 不能隐式 import 传递依赖，需在 `package.json` 显式加入 `@astrojs/markdown-remark` 并使用 `markdown.processor: unified({ gfm: true, remarkPlugins, rehypePlugins })`。
2. **区分自身配置与第三方集成注入的弃用提示**：迁移后 `markdown.gfm` 警告完全消失；残留 1 条 `markdown.remarkPlugins/rehypePlugins` 提示来自第三方 `astro-mermaid@2.0.2` 内部 hook，属上游待更新项。

## Round 3.4 — Astro 6 → 7.5.3 跨代升级
1. **升级 Astro 7 需避免顺带跨大版本升级第三方组件包**：`astro-pagefind@2.0.1` 更改了 `astro-pagefind/components/Search` 导出路径导致 Rolldown 解析失败；保持 `astro-pagefind@^1.8.6` 后，Astro 7.5.3 + Vite 8/Rolldown 零主题代码改动一次构建绿，且构建耗时从 ~20s 降至 ~7–10s。
2. **锁定单条不可强升传递依赖的根因**：`astro-robots-txt@1.0.0` 调用 Zod v3 专属 API `z.function().args()`，不可强升至 Zod v4；仅存的 1 条 High（`zod@3.25.76`，`GHSA-mrhx-c7xc-m3w5`）仅在构建期校验本地静态配置，无运行时暴露面。
