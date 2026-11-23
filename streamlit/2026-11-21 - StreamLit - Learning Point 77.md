---
title: "2026-11-21 - StreamLit - Learning Point 77"
tags:
  - learning
  - streamlit
created: 2026-11-21
---

# Structuring a Streamlit Codebase: Modules, Imports, and the Cost of a Monolith Script

## English

The canonical Streamlit example is a single file that grows from ten lines to a thousand. That is fine for a demo and corrosive for anything you intend to keep. The script model encourages a monolith because everything is in scope: widgets, state, data loading, and rendering all live in one namespace, and splitting them feels like fighting the framework. It is not. The framework reruns the whole script on every interaction, which means the cost of your structure is paid on every rerun, and a well-factored app is not just tidier — it is measurably faster and far easier to test.

The first split is to separate pure logic from Streamlit calls. Put your data transformations, validation, scoring, and formatting into ordinary Python modules that import nothing from streamlit. These become unit-testable with plain pytest, reusable outside the app, and — crucially — invisible to the rerun model. When a function does not touch the framework, you can reason about it without thinking about element trees or session state at all. The app file then becomes a thin layer that reads widgets, calls your pure functions, and displays results.

A second split is page-level modularisation. A multipage app naturally decomposes into one module per page, each exposing a render function that the entry script calls. This keeps each page's imports and helpers local, avoids a single enormous file, and lets you reason about each page's state requirements independently. Be careful with import-time side effects: if a module creates a database connection or loads a large model at import, that cost is paid once per process (which is good) but is also shared across all sessions (which may not be what you want). Decide deliberately whether a resource belongs at import time or inside a cached function.

A third, subtler issue is import cost and startup. Every module you import is parsed and executed when the process boots, and heavy dependencies — pandas, torch, plotting libraries — dominate startup time and resident memory. Lazy imports inside functions defer that cost until the code path actually runs, which can dramatically improve the time to first paint for users who never touch that feature. The trade-off is that the first user to hit that path pays the import latency, so pair lazy imports with a spinner or a status element so the delay is visible rather than mysterious.

Finally, resist the temptation to build a framework on top of the framework. Abstraction layers that wrap st.write in your own renderer, or that try to give Streamlit a component lifecycle, usually add indirection without removing the rerun model. Structure your code around the grain of the tool: pure functions underneath, a thin Streamlit shell on top, pages as modules, and resources placed deliberately at import time or in cached factories. That structure survives growth; a thousand-line script does not.

## 中文

Streamlit 的典型範例是單一檔案，由十行長到一千行。做示範無所謂，但對於任何你打算長期維護的東西，這是有腐蝕性的。指令碼模型鼓勵單體式寫法，因為所有東西都在同一個作用域：元件、狀態、資料載入、渲染全部共用一個名稱空間，拆分它們感覺像在跟框架對抗。其實不是。框架每次互動都重跑整個指令碼，也就是說你的結構成本每次重跑都要付一次；良好拆分的應用不只是整齊，而是明顯更快、更容易測試。

第一個拆分是把純邏輯與 Streamlit 呼叫分開。把你的資料轉換、驗證、評分、格式化放進普通 Python 模組，完全不 import streamlit。這些模組可以用普通 pytest 做單元測試、可以在應用之外重用，而且最關鍵的是——它們對重跑模型完全隱形。當一個函式不碰框架，你就可以完全不用想元素樹或 session state 去推理它。應用檔於是變成一層薄薄的殼：讀元件、呼叫你的純函式、顯示結果。

第二個拆分是頁面層級的模組化。多頁應用自然分解成每頁一個模組，各自暴露一個 render 函式讓入口指令碼呼叫。這樣每頁的 import 與輔助函式都留在本地，避免一個巨獸檔案，也讓你獨立思考每頁的狀態需求。要小心 import 時期的副作用：如果某個模組在 import 時建立資料庫連線或載入大型模型，那個成本每個程序只付一次（這是好事），但同時被所有 session 共用（這未必是你想要的）。要刻意決定一個資源屬於 import 時期，還是屬於快取函式之內。

第三個更微妙的問題是 import 成本與啟動時間。你 import 的每個模組都會在程序啟動時被解析與執行，而重型依賴——pandas、torch、繪相簿——主導了啟動時間與常駐記憶體。在函式內部做延遲 import 可以把成本推遲到該程式路徑真正執行時，對於永遠不碰那個功能的使用者，首次繪製時間可以大幅改善。代價是第一個走到那條路徑的使用者要付 import 延遲，所以延遲 import 要配一個 spinner 或 status 元素，讓延誤看得見而不是神秘莫測。

最後，要抗拒在框架之上再建框架的誘惑。把你自己的渲染器包住 st.write，或者試圖給 Streamlit 一個元件生命週期，這類抽象層通常只增加間接層，卻沒有消除重跑模型。順著工具的紋理去組織程式碼：底層是純函式，上層是薄薄的 Streamlit 殼，頁面即模組，資源刻意放在 import 時期或快取工廠之內。這種結構經得起成長；一千行的指令碼不行。

## Key Takeaway

Factor pure logic out of Streamlit calls, modularise by page, and place heavy imports and resources deliberately — because every structural cost is paid again on every rerun.

## Related Concepts
- Pure-function extraction
- Lazy imports and startup cost

## Diagram
```mermaid
flowchart TD
    A[Monolith Script] --> B[Widgets State Data Rendering]
    B --> C[Single Namespace]
    C --> D[Hard to Test Slow Reruns]
    A --> E[Split Pure Logic]
    E --> F[Plain Python Modules]
    F --> G[Unit Testable Outside Rerun]
    A --> H[Split Pages]
    H --> I[Render Function Per Page]
    G --> J[Thin App Layer]
    I --> J
```
