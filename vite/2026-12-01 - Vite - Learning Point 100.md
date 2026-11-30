---
title: "2026-12-01 - Vite - Learning Point 100"
tags:
  - learning
  - vite
created: 2026-12-01
---

# Vite's Role in the Wider Toolchain: What It Does Not Do (and Who Does)

## English

A common misconception is that Vite is a complete build system. It is not. Vite is a *module bundler and dev server* with a transform pipeline, and it deliberately delegates several responsibilities to other tools. Knowing the boundary tells you which problems to solve where — and stops you from adding a plugin that duplicates something already handled. The clearest delegation is type checking. Vite uses Oxc to strip TypeScript types (esbuild was the tool for this in Vite 7 and earlier, and is now a deprecated, optional dependency), and the transform is famously fast precisely because it does *not* type-check — it parses and discards annotations. So `const x: number = 'hello'` will build without complaint; the error only appears when you run `tsc --noEmit` or your editor's language server. This is why the standard Vite + TypeScript template includes a `typecheck` script separate from `build`, and why CI pipelines should run both.

Linting is another clean boundary. ESLint and its plugins parse your source independently of Vite. You can run ESLint as a Vite plugin (via `vite-plugin-checker` or similar) to get errors in the terminal while the dev server runs, but the linting logic lives outside Vite's transform pipeline — it is a side-channel that reads the same files. The same is true of formatting (Prettier), testing (Vitest, which deliberately reuses Vite's config and transform pipeline so your tests see the same module resolution as your app), and end-to-end testing (Playwright, which drives a real browser against `vite preview` or a dev server).

CSS preprocessing is a partial delegation. Vite handles CSS natively — it can process `@import`, url() rewriting, CSS Modules, and PostCSS — but if you want Sass or Less, you install the compiler (`sass`, `less`) and Vite picks it up automatically when it sees a `.scss` or `.less` file. You do not configure a loader; the presence of the package is the configuration. This 'install and it works' pattern is a recurring Vite design choice, and it works because Vite's resolver checks for known preprocessor file extensions and lazily imports the corresponding compiler.

Image optimisation is *not* delegated by default, and this surprises people. Vite copies images into the output directory and hashes them, but it does not compress, convert to modern formats, or generate responsive variants. For that you add a plugin (for example one wrapping sharp or squoosh). The same applies to icon sprites, font subsetting, and SVG optimisation. Vite's core promise is 'correct module semantics and fast iteration,' not 'complete asset pipeline.'

Finally, deployment is entirely outside Vite's scope. `vite build` produces a `dist` folder; how it reaches users (CDN upload, container image, static host) is your problem. `vite preview` serves that folder locally so you can sanity-check it, but it is explicitly not a production server — it has no caching headers, no compression negotiation beyond the basics, and no security hardening. Understanding this boundary prevents the classic mistake of trying to configure Vite to do something that belongs to Nginx, a CDN, or your CI system.

## 中文

一個常見誤解是 Vite 是完整的建置系統。它不是。Vite 是一個帶轉換管線的*模組打包器與開發伺服器*，並刻意把好幾項責任委派給其他工具。知道這條界線，能告訴你該在哪裡解決哪個問題——也能阻止你加入一個重複處理既有事情的外掛。最清楚的委派是型別檢查。Vite 用 Oxc 剝除 TypeScript 型別（esbuild 是 Vite 7 及更早版本的工具，現已棄用並變成可選依賴），而這套轉換之所以出名地快，正因為它*不做*型別檢查——它解析並丟棄標註。所以 `const x: number = 'hello'` 會毫無怨言地建置成功；錯誤只在你執行 `tsc --noEmit` 或編輯器的語言伺服器時才出現。這就是為什麼標準的 Vite + TypeScript 範本會把 `typecheck` 腳本與 `build` 分開，也是為什麼 CI 管線應該兩者都跑。

Lint 是另一條乾淨的界線。ESLint 及其外掛獨立於 Vite 解析你的原始碼。你可以把 ESLint 當成 Vite 外掛執行（透過 `vite-plugin-checker` 或類似工具），在 dev server 跑的時候於終端機看到錯誤，但 lint 邏輯活在 Vite 轉換管線之外——它是一條讀取相同檔案的側通道。格式化（Prettier）、測試（Vitest，它刻意重用 Vite 的設定與轉換管線，讓你的測試看到與應用程式相同的模組解析）、端對端測試（Playwright，對 `vite preview` 或 dev server 驅動真實瀏覽器）也是如此。

CSS 前處理是部分委派。Vite 原生處理 CSS——它能處理 `@import`、url() 改寫、CSS Modules 與 PostCSS——但如果你想要 Sass 或 Less，你安裝編譯器（`sass`、`less`），Vite 看到 `.scss` 或 `.less` 檔時會自動接上。你不需設定 loader；套件存在本身就是設定。這種「裝了就能用」的模式是 Vite 反覆出現的設計選擇，它之所以可行，是因為 Vite 的解析器會檢查已知的前處理器副檔名，並延遲匯入對應的編譯器。

圖片最佳化預設*不*委派，這點常讓人意外。Vite 把圖片複製到輸出目錄並加上雜湊，但不壓縮、不轉成現代格式、也不產生響應式變體。要那些，你得加外掛（例如包裝 sharp 或 squoosh 的）。圖示精靈、字型子集化、SVG 最佳化同理。Vite 的核心承諾是「正確的模組語意與快速迭代」，而非「完整資源管線」。

最後，部署完全在 Vite 範疇之外。`vite build` 產出 `dist` 資料夾；它如何到達使用者（CDN 上傳、容器映像、靜態主機）是你的事。`vite preview` 在本機提供那個資料夾讓你做基本檢查，但它明確不是生產伺服器——它沒有快取標頭、沒有基本以外的壓縮協商、也沒有安全強化。理解這條界線，能避免那個經典錯誤：試圖設定 Vite 去做屬於 Nginx、CDN 或 CI 系統的事。

## Key Takeaway

Vite bundles and serves modules; type checking, linting, image optimisation, and deployment all live outside it, and treating the boundary as real saves you from duplicating work in plugins.

## Related Concepts
- Oxc Type Stripping
- Vitest and Reusing the Vite Transform Pipeline

## Diagram
```mermaid
flowchart TD
    A[Source files] --> B[Vite transform pipeline]
    B --> C[Oxc strips types]
    C --> D[Bundle and dev server]
    A --> E[tsc noEmit typecheck]
    A --> F[ESLint and Prettier]
    A --> G[Vitest reuses config]
    A --> H[Sass or Less compiler]
    E --> D
    F --> D
    G --> D
    H --> B
```
