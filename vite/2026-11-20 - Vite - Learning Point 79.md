---
title: "2026-11-20 - Vite - Learning Point 79"
tags:
  - learning
  - vite
created: 2026-11-20
---

# Reading Vite's Version Boundaries: What Changed and Why It Matters to You

## English

Vite has moved fast, and the version number in your `package.json` determines which mental model applies. The most consequential shift is the move to a Rust-based core. Older Vite releases used esbuild for development-time transforms and Rollup for production bundling — two separate toolchains with subtly different behaviour, which is one reason dev and prod output could drift. Recent major versions (Vite 8 and the Rolldown work around it) unify on Rolldown, a Rust bundler that aims to be Rollup-compatible, with Oxc handling parsing and transformation. The practical effect is fewer mismatches between what the dev server does and what the build does, because the same engine is doing both.

Why does this matter to an undergraduate writing an app? Mostly through the config surface. Options that used to be Rollup-specific, or that lived under `build.rollupOptions`, may be deprecated, renamed, or moved as the underlying bundler changes. Plugin authors have to adapt too, and a plugin that has not been updated in two years may silently do nothing under a newer Vite. When something behaves oddly after an upgrade, the first question is not "what did I break?" but "which Vite version is this plugin written for?"

There is also the Node.js version floor. Each Vite major version supports a specific range of Node versions, and installing a Vite that requires a newer Node than you have produces confusing errors that look like bugs in your code. The same applies to the browsers you target: Vite's default `build.target` has moved over time as older browsers dropped out of support, so an app that worked on an old phone in one version may stop working in the next unless you set the target explicitly. Pinning your Vite version in `package.json` and reading the changelog before upgrading is not pedantry; it is the difference between a predictable build and a surprise.

A useful habit is to check `vite --version` and the `engines` field before blaming your own code. If you are following a tutorial, check when it was published — a 2021 tutorial assumes a very different Vite from a 2025 one. The concepts (native ESM in dev, Rollup-style builds, the plugin API) have been remarkably stable, but the specifics have not. When in doubt, prefer the official migration guide for the version you are moving to over a random blog post; the guide lists exactly which options changed and what to replace them with.

The broader lesson is that build tools are not static infrastructure. They evolve with the ecosystem — new language features, new browser capabilities, new bundler engines — and your project inherits those changes when you upgrade. Treating a Vite upgrade as a small, deliberate migration with a changelog read and a test run is far cheaper than discovering the difference in production.

## 中文

Vite 演進得很快，而 `package.json` 裡的版本號決定了你該套用哪一套心智模型。影響最深遠的轉變是核心改用 Rust。較舊的 Vite 版本用 esbuild 做開發期轉換、用 Rollup 做生產打包——兩套獨立的工具鏈，行為有微妙的差異，這正是 dev 與 prod 輸出可能漂移的原因之一。近期的主要版本（Vite 8 以及圍繞它的 Rolldown 工作）統一在 Rolldown 上：一個以 Rollup 相容為目標的 Rust 打包器，並由 Oxc 負責解析與轉換。實務效果是開發伺服器與建置之間的不一致變少，因為兩者由同一個引擎驅動。

這對寫應用程式的大學生有什麼關係？主要透過設定介面。過去屬於 Rollup 專屬、或放在 `build.rollupOptions` 底下的選項，可能隨著底層打包器改變而被棄用、改名或搬移。外掛作者也得跟著調整，而一個兩年沒更新的外掛，在新版 Vite 下可能默默地什麼都不做。升級後若出現怪異行為，第一個問題不是「我弄壞了什麼？」而是「這個外掛是為哪個 Vite 版本寫的？」

還有 Node.js 版本下限。每個 Vite 主要版本支援特定的 Node 版本範圍，安裝了要求更新 Node 的 Vite，會產生看起來像你程式碼 bug 的混亂錯誤。你鎖定的瀏覽器也一樣：Vite 預設的 `build.target` 隨時間推進，因為舊瀏覽器陸續退出支援，所以某個版本能在舊手機上跑的應用程式，下一個版本可能就跑不動，除非你明確設定 target。在 `package.json` 釘住 Vite 版本、升級前先讀 changelog，不是吹毛求疵，而是可預測的建置與驚喜之間的差別。

一個有用的習慣是：在怪罪自己的程式碼之前，先檢查 `vite --version` 與 `engines` 欄位。如果你在跟著教學做，先看它的發表時間——2021 年的教學假設的 Vite 與 2025 年的截然不同。概念（開發時用原生 ESM、Rollup 風格的建置、外掛 API）一直相當穩定，但具體細節並非如此。有疑問時，優先參考你要升級到的版本的官方遷移指南，而不是隨便一篇部落格文章；指南會明確列出哪些選項改了、該換成什麼。

更廣泛的教訓是：建置工具不是靜態的基礎設施。它們隨生態系演進——新語言特性、新瀏覽器能力、新打包引擎——而你的專案在升級時就繼承了這些變化。把 Vite 升級當成一次小而刻意的遷移，讀 changelog、跑一次測試，遠比在生產環境才發現差異來得划算。

## Key Takeaway

Vite's major versions change the underlying engine and config surface, so pinning the version, reading the migration guide, and checking Node and browser targets turns an upgrade from a surprise into a routine.

## Related Concepts
- Rolldown and Oxc
- Browser Target Transform

## Diagram
```mermaid
flowchart TD
    A[Vite version in package json] --> B[Older Vite esbuild dev Rollup build]
    A --> C[Newer Vite Rolldown and Oxc]
    B --> D[Two toolchains drift]
    C --> E[One engine dev and build]
    D --> F[Config options change]
    E --> F
    F --> G[Plugins may break]
    F --> H[Node and browser floors shift]
```
