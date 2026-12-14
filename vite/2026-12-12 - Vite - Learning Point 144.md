---
title: "2026-12-12 - Vite - Learning Point 144"
tags:
  - learning
  - vite
created: 2026-12-12
---

# The Build Target and Syntax Floor: What Vite Is Allowed to Leave in Your Code

## English

Vite does not compile your code for every browser ever made. It compiles for a target — a set of browsers whose syntax floor it must respect. In development the target is effectively the browser you are using (Vite assumes a modern browser that speaks native ES modules), so almost nothing is lowered: your optional chaining `a?.b`, nullish coalescing `a ?? b`, and top-level `await` pass through untouched. In the production build, the target defaults to a modern baseline (the exact value has shifted across versions, but the intent is 'browsers that support native ESM'), and a transformer lowers syntax that is newer than that floor.

You can override the target in `vite.config.js` with `build.target`, which accepts either an esbuild-style target string like `'es2015'` or `'chrome87'`, or an array of such strings. When you set `build.target: 'es2015'`, Vite will ask the transformer to rewrite arrow functions, `let`/`const`, template literals, and other post-ES2015 syntax down to ES2015 equivalents. This is different from polyfilling: Vite lowers *syntax*, it does not ship *APIs*. If your code calls `Promise.allSettled` or `Array.prototype.at`, those are runtime APIs, and lowering the target will not add them. You still need a polyfill strategy (a separate concern, often handled by a plugin or by importing a polyfill package yourself).

There is a second, subtler target: the CSS target. `build.cssTarget` controls how CSS is lowered for the production build, and it defaults to the same value as `build.target`. This matters because CSS has its own feature floor — `:is()`, nesting, `color-mix()`, logical properties — and a CSS transformer (historically esbuild, again Oxc in newer versions) will rewrite or drop features that the target does not support. If you set a very old JS target but forget that CSS is tied to it, you may be surprised when modern CSS features disappear from your output.

It is worth knowing that Vite also ships a legacy plugin (`@vitejs/plugin-legacy`) that produces a second bundle for older browsers, using a `nomodule` script tag alongside the modern `type="module"` one. That plugin is a different mechanism from `build.target`: it emits two builds and lets the browser pick, whereas `build.target` emits one build that has been lowered to the floor. For most modern projects, the default target is fine and you never touch it. When you do touch it, do so deliberately — lowering the target costs bytes and can break assumptions in dependencies that were written for modern browsers only.

Finally, the target interacts with the transformer's own limits. Some syntax cannot be lowered cleanly without runtime helpers, and the transformer will either inject helpers or refuse. That is why you may see small helper functions appear in your output when you set an old target. The practical rule is: leave the target alone unless you have a concrete browser requirement, and if you do lower it, test in the actual browsers you claim to support rather than trusting the build to be correct by construction.

## 中文

Vite 唔會為歷史上所有瀏覽器編譯你嘅程式碼。佢係為一個「目標」（target）編譯——一組瀏覽器，佢必須尊重佢哋嘅語法下限。喺開發階段，目標實際上就係你正在用嘅瀏覽器（Vite 假設係一個識講原生 ES module 嘅現代瀏覽器），所以幾乎乜都唔會降級：你嘅 optional chaining `a?.b`、nullish coalescing `a ?? b`、同 top-level `await` 都會原封不動咁透過。喺生產建置，目標預設係一個現代基線（具體值喺唔同版本之間有變，但意圖係「支援原生 ESM 嘅瀏覽器」），轉換器會將比呢個下限更新嘅語法降級。

你可以喺 `vite.config.js` 用 `build.target` 覆寫目標，佢接受 esbuild 風格嘅目標字串例如 `'es2015'` 或 `'chrome87'`，又或者一個咁樣嘅字串陣列。當你設定 `build.target: 'es2015'`，Vite 會要求轉換器將箭頭函式、`let`/`const`、模板字串同其他 ES2015 之後嘅語法改寫成 ES2015 等價物。呢個同 polyfill 唔同：Vite 降級嘅係*語法*，唔會附帶*API*。如果你嘅程式碼呼叫 `Promise.allSettled` 或 `Array.prototype.at`，呢啲係執行期 API，降級目標唔會加返佢哋。你仍然需要一套 polyfill 策略（通常係另一個關注點，由 plugin 處理或者你自己 import 一個 polyfill 套件）。

仲有第二個、更微妙嘅目標：CSS 目標。`build.cssTarget` 控制生產建置時 CSS 點樣降級，而佢預設同 `build.target` 一樣。呢點重要，因為 CSS 有自己嘅功能下限——`:is()`、nesting、`color-mix()`、邏輯屬性——而 CSS 轉換器（歷史上係 esbuild，新版又係 Oxc）會改寫或者丟棄目標唔支援嘅功能。如果你設定咗一個非常舊嘅 JS 目標，但唔記得 CSS 都綁咗上去，你可能會驚訝現代 CSS 功能喺輸出中消失。

值得知道嘅係，Vite 亦提供一個 legacy plugin（`@vitejs/plugin-legacy`），會為舊瀏覽器產生第二個 bundle，用 `nomodule` script 標籤同現代 `type="module"` 並排。嗰個 plugin 同 `build.target` 係唔同機制：佢輸出兩個建置俾瀏覽器自己揀，而 `build.target` 就輸出一個已降到下限嘅建置。對大部分現代專案嚟講，預設目標已經足夠，你唔會去掂佢。當你真係要掂，就要有意識咁做——降級目標會增加位元組，亦可能打破只為現代瀏覽器而寫嘅依賴嘅假設。

最後，目標同轉換器自身嘅限制會互動。有啲語法冇執行期輔助函式就唔可以乾淨咁降級，轉換器會選擇注入輔助函式或者拒絕。呢個就係點解你設定舊目標時，輸出中可能會出現細細嘅輔助函式。實際嘅規則係：除非你有具體嘅瀏覽器需求，否則唔好鬱目標；如果你真係降級咗，就要喺你聲稱支援嘅實際瀏覽器測試，而唔係單憑建置「理應正確」就信佢。

## Key Takeaway

Vite's build target sets the syntax floor for the production build — it lowers modern JavaScript and CSS syntax to that floor, but does not add runtime APIs, so polyfills remain your responsibility.

## Related Concepts
- browserslist handoff
- Legacy Browser Support

## Diagram
```mermaid
flowchart TD
    A[Source Code] --> B{Build Mode}
    B -->|Development| C[Modern Browser Target]
    B -->|Production| D[Default Modern Baseline]
    C --> E[No Lowering Optional Chaining Nullish Top Level Await Pass Through]
    D --> F[Transformer Lowers Newer Syntax]
    G[build target Override] --> F
    F --> H[Syntax Lowered APIs Not Polyfilled]
    G --> I[CSS Target Defaults To Build Target]
```
