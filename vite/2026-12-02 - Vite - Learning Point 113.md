---
title: "2026-12-02 - Vite - Learning Point 113"
tags:
  - learning
  - vite
created: 2026-12-02
---

# Vite's Default Target and the browserslist Handoff: Which Syntax Survives the Build

## English

Every compiler needs to be told how old a browser it must support, because that answer decides whether an arrow function stays an arrow function or becomes a `function` expression. Vite calls this the build target. Out of the box, the production build targets browsers that support native ES modules and dynamic import — the so-called baseline widely available modern browsers — which is why Vite ships very little syntax lowering by default and your bundle stays small. The dev server is even more permissive: it assumes a modern browser that can run native ESM, because that is the whole premise of serving source over HTTP.

The important nuance is that Vite's `build.target` is not the same knob as `esbuild.target` inside the internal esbuild transform. Vite has a `build.target` option (which defaults to `'baseline-widely-available'` in recent majors, and to `'modules'` in older ones) and separately an `esbuild` option block that can carry its own target. When both exist, Vite reconciles them: the effective transform target is the lower of the two, so setting `build.target: 'es2015'` will pull the esbuild transform down with it. If you only set `esbuild.target` and leave `build.target` alone, you can end up with a mismatch where the bundler thinks modern syntax is fine while the transformer has already downlevelled it.

If your project already has a `browserslist` field in `package.json` or a `.browserslistrc`, Vite does not silently adopt it for the build target. You have to wire it in yourself, typically by installing `browserslist-to-esbuild` and computing the target in `vite.config.js` from `browserslist()` output. This trips people up because other tools (Autoprefixer, Babel) read browserslist automatically, so it feels like the config is 'already there'. It is not — Vite's target is its own concept.

A concrete failure mode: you set `build.target: 'es2015'` for an old corporate browser, but a dependency uses a syntax feature esbuild cannot downlevel (for example, certain newer regular-expression constructs or top-level await). esbuild will emit a warning or error rather than silently produce broken code, and you will see it during `vite build`. The fix is usually to exclude that dependency from the transform, or to accept a higher target and let the browser fail loudly rather than the bundler fail quietly.

Finally, remember that `build.target` affects the production build but not the dev server's own runtime assumptions. In dev, Vite serves your source mostly untransformed (aside from TS/JSX stripping), so a syntax error that only an old browser would choke on will not show up until you build and test in that browser. Treat the target as a contract you verify with a real old browser, not a checkbox.

## 中文

每個編譯器都需要被告知「要支援多舊的瀏覽器」，因為這個答案決定了箭頭函數是保持箭頭函數，還是被降級成 `function` 表達式。Vite 把這個概念叫做建置目標（build target）。開箱即用的生產建置，目標是那些支援原生 ES 模組與動態 import 的瀏覽器——也就是所謂「廣泛可用的現代瀏覽器基線」——所以 Vite 預設幾乎不做語法降級，你的 bundle 才會那麼小。開發伺服器就更寬鬆了：它假設瀏覽器是現代的、能跑原生 ESM，因為「用 HTTP 直接把原始碼送給瀏覽器」這個前提本身就是建立在這個假設上。

關鍵的細節是：Vite 的 `build.target` 並不是內部 esbuild 轉換所用的 `esbuild.target`。Vite 有一個 `build.target` 選項（在較新的主版本中預設為 `'baseline-widely-available'`，在較舊版本中預設為 `'modules'`），另外還有一個獨立的 `esbuild` 選項區塊，可以自帶 target。當兩者同時存在時，Vite 會做協調：實際生效的轉換目標取兩者中較低的那個，所以設定 `build.target: 'es2015'` 會把 esbuild 的轉換也一起拉低。如果你只設 `esbuild.target` 而放著 `build.target` 不管，就可能出現不一致：打包器以為現代語法沒問題，但轉換器其實早就把它降級了。

如果你的專案在 `package.json` 裡已有 `browserslist` 欄位，或有 `.browserslistrc`，Vite 並不會默默把它拿來當建置目標。你必須自己接上，通常的做法是安裝 `browserslist-to-esbuild`，然後在 `vite.config.js` 裡用 `browserslist()` 的輸出算出 target。這一點常讓人踩坑，因為其他工具（Autoprefixer、Babel）會自動讀 browserslist，讓人以為「設定已經在了」。其實沒有——Vite 的 target 是它自己的概念。

一個具體的失敗情境：你為了某個老舊的企業瀏覽器設了 `build.target: 'es2015'`，但某個依賴用了 esbuild 無法降級的語法特性（例如某些較新的正規表達式結構，或 top-level await）。esbuild 會發出警告或錯誤，而不是默默產出壞掉的程式碼，你會在 `vite build` 時看到。解法通常是排除那個依賴不讓它被轉換，或者接受較高的 target，讓瀏覽器大聲報錯，而不是讓打包器悄悄出錯。

最後要記得：`build.target` 影響的是生產建置，而不是開發伺服器自己對執行環境的假設。在開發模式下，Vite 幾乎原樣送出你的原始碼（只做 TS/JSX 的剝除），所以只有老瀏覽器才會噎到的語法錯誤，在你建置並用那個瀏覽器實測之前是不會浮現的。把 target 當成一份要用真實老瀏覽器去驗證的合約，而不是一個勾選框。

## Key Takeaway

Vite's build target is its own setting, separate from browserslist and from esbuild's target, and it only governs the production build, so verify it with a real old browser rather than trusting the config.

## Related Concepts
- esbuild transform options
- browserslist integration

## Diagram
```mermaid
flowchart TD
    A[Source Code] --> B[Build Target Setting]
    B --> C[Vite build target]
    B --> D[esbuild target]
    C --> E[Reconcile lower of two]
    D --> E
    F[browserslist config] --> G[Manual wiring required]
    G --> E
    E --> H[Output Bundle]
```
