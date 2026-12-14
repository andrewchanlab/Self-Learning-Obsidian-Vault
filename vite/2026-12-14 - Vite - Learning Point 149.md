---
title: "2026-12-14 - Vite - Learning Point 149"
tags:
  - learning
  - vite
created: 2026-12-14
---

# Vite's Public API Surface: What Is Stable, What Is Experimental, and Why It Matters

## English

Vite exposes a surprising amount of machinery to your code, and not all of it carries the same stability promise. Understanding which parts of the API you can build on and which parts may shift under you is the difference between a codebase that survives upgrades and one that breaks every minor release. The stable core is small and deliberate: the `defineConfig` helper, the `Plugin` interface (with its Rollup-compatible hooks), the `createServer` and `build` functions from `vite`, the `preview` function, and the `ResolvedConfig` object you receive in plugin hooks. These are documented, versioned under semver, and rarely change shape. If your build tooling depends only on these, a Vite major upgrade usually means reading a migration guide, not rewriting your config.

Then there is a middle tier: the `vite/client` types that describe `import.meta.hot`, `import.meta.env`, and the various `?raw`, `?url`, and `?worker` import suffixes. These are stable in behaviour but their TypeScript declarations occasionally gain new members. Treat them as a contract you can rely on, but do not assume the exact shape of `import.meta.hot` will never grow a new method. Similarly, `ssrLoadModule`, `transformRequest`, and `transformIndexHtml` on the dev server are documented but explicitly marked as lower-level; they exist so frameworks like SvelteKit or Nuxt can build on Vite, and their signatures track the needs of those consumers rather than the needs of application code.

The genuinely unstable tier is everything with 'experimental' or 'internal' in its path: `vite/dist/node/*` deep imports, the `Environment` and `ModuleRunner` classes in the Environment API (which is still evolving), the internal `ModuleGraph` class, and anything you reach by importing from a path that is not listed in the package's `exports` map. These are implementation details. They change between minor versions without notice, and relying on them is how you end up pinned to a specific Vite release because your custom plugin reaches into `server.moduleGraph.getModuleById()` and expects a particular object shape.

A practical rule: if you can find it in the official documentation under 'JavaScript API' or 'Plugin API', it is fair game. If you found it by reading Vite's source on GitHub, treat it as a private conversation you were not invited to. When you genuinely need an internal, wrap it in a single adapter module in your codebase so that when Vite changes, you have one file to fix instead of forty call sites. This is the same discipline you would apply to any third-party library's undocumented surface.

The payoff is upgrade velocity. Teams that stay on the documented API can move from Vite 4 to 5 to 6 in an afternoon. Teams that reach into internals spend that afternoon reading changelogs and rewriting adapters. The API surface is a promise, and the promise is narrower than the surface. Knowing where the line is drawn is the skill.

## 中文

Vite 向你嘅程式碼暴露咗唔少內部機制，但唔係每一部分都有同樣嘅穩定性承諾。搞清楚邊啲 API 可以放心建基其上、邊啲隨時會變，就係一個 codebase 能唔能夠安然渡過升級嘅分水嶺。穩定核心其實好細、好刻意：`defineConfig` 輔助函式、`Plugin` 介面（連佢嗰啲同 Rollup 相容嘅 hooks）、由 `vite` 匯出嘅 `createServer` 同 `build`、`preview` 函式，以及你喺 plugin hooks 收到嘅 `ResolvedConfig` 物件。呢啲都有文件、受 semver 版本管轄，形狀極少改變。如果你嘅建置工具只依賴呢啲，一次 Vite 大版本升級通常代表睇一份遷移指南，而唔係重寫成個 config。

然後係中間一層：描述 `import.meta.hot`、`import.meta.env`，以及各種 `?raw`、`?url`、`?worker` 匯入後綴嘅 `vite/client` 型別。佢哋行為穩定，但 TypeScript 宣告偶爾會新增成員。可以當佢哋係一份可依賴嘅合約，但唔好假設 `import.meta.hot` 嘅確切形狀永遠唔會多出新方法。同樣地，dev server 上嘅 `ssrLoadModule`、`transformRequest`、`transformIndexHtml` 雖然有文件，但明確標示為較低階；佢哋存在係為咗俾 SvelteKit、Nuxt 等框架建基於 Vite 之上，簽名跟隨嗰啲消費者嘅需要，而唔係應用程式碼嘅需要。

真正唔穩定嘅一層，係所有路徑帶有 experimental 或 internal 嘅嘢：`vite/dist/node/*` 深層匯入、Environment API 入面仍然演變緊嘅 `Environment` 同 `ModuleRunner` 類別、內部嘅 `ModuleGraph` 類別，以及任何你透過 package `exports` map 冇列出嘅路徑匯入嘅嘢。呢啲係實作細節，喺 minor 版本之間無預警改變。依賴佢哋，就係你最終要釘死喺某個 Vite 版本嘅原因——例如你嘅自訂 plugin 伸入 `server.moduleGraph.getModuleById()`，期望某個特定物件形狀。

實用原則：如果你喺官方文件嘅 JavaScript API 或 Plugin API 章節搵到，就可以用。如果你係讀 Vite 原始碼喺 GitHub 搵到，就當係一場你冇被邀請嘅私人對話。真係需要內部 API 時，喺你嘅 codebase 用單一 adapter 模組包住佢，咁 Vite 一變，你只需改一個檔案，而唔係四十個呼叫點。呢個同你對任何第三方函式庫未公開介面嘅紀律一樣。

回報就係升級速度。守喺有文件 API 嘅團隊，可以由 Vite 4 升到 5 再升到 6，一個下午搞掂。伸手入內部嘅團隊，就要用嗰個下午睇 changelog 同重寫 adapter。API 表面係一個承諾，而承諾比表面窄。知道條線畫喺邊，就係箇中功夫。

## Key Takeaway

Rely only on documented Vite APIs and wrap any unavoidable internal access in a single adapter module so upgrades cost one file, not forty.

## Related Concepts
- Plugin API hooks
- Semantic versioning

## Diagram
```mermaid
flowchart TD
    A[Stable Core] --> B[defineConfig]
    A --> C[Plugin interface]
    A --> D[createServer and build]
    A --> E[preview and ResolvedConfig]
    F[Middle Tier] --> G[vite client types]
    F --> H[dev server helpers]
    I[Experimental Tier] --> J[deep imports and internal classes]
```
