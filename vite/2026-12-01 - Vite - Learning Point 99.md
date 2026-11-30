---
title: "2026-12-01 - Vite - Learning Point 99"
tags:
  - learning
  - vite
created: 2026-12-01
---

# Vite's Dependency Graph vs Your Mental Model: When the Tool Sees More and Less Than You Do

## English

Every developer carries a mental model of how their project fits together: 'this component imports that utility, which imports a date library.' Vite builds its own model — the module graph — by statically parsing import statements as files are requested. The interesting part is not that these two models differ, but *where* they differ, because those gaps explain most of the surprising behaviour you will hit. Vite's graph is strictly syntactic. It sees `import x from './y.js'` and records an edge from the current file to y.js. It does *not* see `if (condition) { await import('./y.js') }` as a guaranteed dependency; it records the dynamic import as a potential edge and treats it as a separate chunk boundary. It does not see `const path = './y.js'; import(path)` at all — the specifier is a variable, so Vite cannot resolve it and will emit a warning telling you the import cannot be analysed. This is the fundamental static-analysis limit: the graph is a graph of *files named by literal strings*, not of runtime values.

Where Vite sees *more* than you do is in the transitive closure. You think in terms of what you wrote; Vite thinks in terms of every file reachable from the HTML entry point, including files pulled in by plugins, by CSS `@import`, by `import.meta.glob` patterns that expand to dozens of modules, and by re-exports (`export * from './a'`) that fan out across a barrel file. A single `import { Button } from './components'` can quietly add fifty files to the graph if the barrel re-exports everything. When you edit one of those fifty files, Vite knows the barrel depends on it and invalidates upward — but tree shaking may still remove the unused forty-nine from the production bundle, which is why the dev graph and the production graph have different shapes.

The gap that bites hardest is the one between *what Vite invalidates* and *what you expected to re-run*. Vite's HMR invalidation walks the graph upward from the changed file until it finds a module that called `import.meta.hot.accept()`. If no module in the chain accepts, the update bubbles all the way to the HTML entry and triggers a full page reload. That is correct behaviour, but it feels wrong when you know 'only this one component changed.' The fix is not to fight the graph but to add an accept handler at the right boundary — usually the module that owns the state you want to preserve.

Another gap: Vite's graph is per-environment. The client graph and the SSR graph are separate structures, and a module can have different edges in each because `resolve.conditions` differ (the `browser` field versus the `node` field in package.json). A dependency that resolves to an ESM build on the client may resolve to a CommonJS build on the server, meaning the two graphs do not just have different shapes — they may contain different *files* for the same import. This is why a bug can appear only in SSR even though the source line looks identical.

The practical takeaway is to treat the module graph as an observable object, not an abstraction. In development you can inspect it through the plugin API (`server.moduleGraph`), and many debugging sessions end faster by asking 'what does Vite think this file depends on?' rather than 'what did I write?' When a change does not trigger the update you expect, the answer is usually a missing edge (a dynamic import Vite could not see) or an extra edge (a barrel file you forgot about). Learning to read the graph is the single highest-leverage debugging skill in Vite.

## 中文

每位開發者心裡都有一套專案如何組裝的模型：「這個元件匯入那個工具，那個工具再匯入一個日期函式庫。」Vite 則透過在檔案被請求時靜態解析 import 敘述，建立自己的模型——模組圖。有趣的地方不在於這兩個模型不同，而在於它們*哪裡*不同，因為那些落差解釋了你會遇到的大部分意外行為。Vite 的圖嚴格來說是語法的。它看到 `import x from './y.js'`，就從目前檔案到 y.js 記下一條邊。它*不會*把 `if (condition) { await import('./y.js') }` 視為保證依賴；它把動態 import 記為潛在邊，並當成獨立的 chunk 邊界。它完全看不到 `const path = './y.js'; import(path)`——specifier 是變數，Vite 無法解析，會發出警告告訴你這個 import 無法分析。這就是靜態分析的根本限制：這張圖是*由字面字串命名的檔案*之圖，而非執行期值的圖。

Vite 看得*比你多*的地方在遞移閉包。你以自己寫的內容思考；Vite 則以從 HTML 入口點可達的每個檔案思考，包括被外掛拉進來的、被 CSS `@import` 拉進來的、被 `import.meta.glob` 樣式展開成數十個模組的，以及被 `export * from './a'` 這類在 barrel 檔中扇形展開的再匯出。一句 `import { Button } from './components'`，若 barrel 再匯出所有東西，可能悄悄往圖裡加進五十個檔案。當你編輯那五十個之一，Vite 知道 barrel 依賴它並向上失效——但 tree shaking 仍可能把未使用的四十九個從生產 bundle 移除，這就是為什麼開發圖與生產圖形狀不同。

最咬人的落差，是*Vite 失效了什麼*與*你預期什麼重跑*之間。Vite 的 HMR 失效會從變更檔案向上走圖，直到找到呼叫 `import.meta.hot.accept()` 的模組。若鏈上沒有模組接受，更新會一路冒泡到 HTML 入口並觸發整頁重載。這是正確行為，但當你知道「只有這個元件變了」時，感覺就是不對。解法不是對抗圖，而是在正確邊界加上 accept 處理器——通常是擁有你想保留狀態的那個模組。

另一個落差：Vite 的圖是每個環境各自一份。客戶端圖與 SSR 圖是分開的結構，同一模組在兩邊可能有不同邊，因為 `resolve.conditions` 不同（package.json 的 `browser` 欄位對比 `node` 欄位）。一個在客戶端解析成 ESM 版本的依賴，在伺服器端可能解析成 CommonJS 版本，意味著兩張圖不只是形狀不同——同一個 import 可能包含不同的*檔案*。這就是為什麼某個 bug 只在 SSR 出現，即使原始碼那一行看起來一模一樣。

實務上的結論是：把模組圖當成可觀察的物件，而非抽象概念。開發時你可以透過外掛 API（`server.moduleGraph`）檢視它，許多除錯時光因為改問「Vite 認為這個檔案依賴什麼？」而非「我寫了什麼？」而提早結束。當某個變更沒觸發你預期的更新，答案通常是少了一條邊（Vite 看不到的動態 import）或多了一條邊（你忘了的 barrel 檔）。學會讀這張圖，是 Vite 裡投報率最高的除錯技能。

## Key Takeaway

Vite's module graph is built from literal import strings, so it will always miss variable specifiers and always include accidental transitive imports — reading the graph directly is faster than reasoning about what you wrote.

## Related Concepts
- Dynamic Import Variables and Static Analysis Limits
- The Module Graph as an Invalidation Map

## Diagram
```mermaid
flowchart TD
    A[Source File] --> B[Static Import Literal]
    A --> C[Dynamic Import Literal]
    A --> D[Variable Specifier]
    B --> E[Module Graph Edge]
    C --> F[Separate Chunk Boundary]
    D --> G[Unanalysable Warning]
    E --> H[Transitive Closure]
```
