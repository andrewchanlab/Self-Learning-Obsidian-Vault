---
title: "2026-11-24 - StreamLit - Learning Point 85"
tags:
  - learning
  - streamlit
created: 2026-11-24
---

# Why Streamlit Apps Resist Conventional Unit Testing

## English

Streamlit's script model means a lot of logic lives at module top level, executed on every rerun, with side effects (widgets, layout calls) interleaved with pure computation. That structure is hostile to ordinary unit tests: importing your `app.py` in a test runner will try to create widgets and may fail or hang without a Streamlit runtime. The framework's answer is `streamlit.testing.v1.AppTest`, which boots an in-process simulation of the app and lets you drive widgets and inspect the resulting element tree. But AppTest is an integration-level tool: it proves that given certain inputs, the app renders certain outputs, not that your helper functions are correct in isolation.

The practical discipline is to separate pure logic from rendering. Put data transformation, validation, and business rules in ordinary modules with no `import streamlit`, test those with plain `pytest`, and keep the Streamlit script as a thin shell that reads widgets, calls your functions, and displays results. This split also makes the app easier to reason about, because the script becomes declarative glue rather than a 500-line tangle. If a function needs `st.session_state`, pass the needed values in as arguments instead of reaching into the session object from deep inside your logic.

When you do use AppTest, be aware of its boundaries. It runs the script in a simulated runtime, so timing-dependent behaviour, real WebSocket traffic, browser-side rendering, and CSS are out of scope. It can assert on widget values, markdown content, and element counts, but it cannot tell you whether the layout looks right or whether a custom component actually drew anything. Treat it as a contract test for your widget wiring, not a substitute for eyeballing the app or for end-to-end browser tests via something like Playwright if visual behaviour matters.

A useful pattern is a small set of AppTest cases covering the critical paths: the happy path with valid inputs, the empty-state path where no data is loaded, and the error path where a bad input triggers a handled exception. Combined with pure unit tests for the underlying functions, this gives decent coverage without trying to test the framework itself. Avoid asserting on exact HTML or on Streamlit's internal element IDs, which are implementation details that change between versions.

The deeper lesson is architectural: Streamlit rewards you for keeping the script dumb and the logic testable. If you find yourself unable to test a piece of behaviour without spinning up AppTest, that is usually a signal that the logic is tangled with rendering and should be extracted. The framework does not prevent good testing; it just makes bad structure more painful to test.

## 中文

Streamlit 嘅腳本模型意味住好多邏輯都放喺 module 頂層，每次重跑都執行，副作用（widget、layout 呼叫）同純計算交織埋一齊。呢種結構對普通單元測試好唔友善：喺測試 runner 入面 import 你個 `app.py`，佢會嘗試建立 widget，冇 Streamlit runtime 之下可能失敗或者卡住。框架嘅答案係 `streamlit.testing.v1.AppTest`，佢會喺 process 內啟動一個 app 模擬，畀你驅動 widget 同檢查產生嘅 element tree。但 AppTest 係整合層級工具：佢證明嘅係「畀定某啲輸入，app 會渲染某啲輸出」，而唔係你啲 helper 函數獨立計得啱唔啱。

實務紀律係將純邏輯同渲染分開。將資料轉換、驗證、業務規則放喺唔 `import streamlit` 嘅普通 module，用純 `pytest` 測試；Streamlit 腳本就做薄薄一層外殼，讀 widget、呼叫你嘅函數、顯示結果。呢個分拆亦令 app 更易理解，因為腳本變成宣告式膠水，而唔係五百行一嚿嘢。如果某個函數需要 `st.session_state`，就將需要嘅值當參數傳入，而唔好喺邏輯深處伸手入 session 物件。

真係用 AppTest 時，要清楚佢嘅邊界。佢喺模擬 runtime 跑腳本，所以依賴時間嘅行為、真實 WebSocket 流量、瀏覽器端渲染同 CSS 都唔在範圍內。佢可以斷言 widget 值、markdown 內容同 element 數量，但講唔到佈局靚唔靚，或者 custom component 有冇真係畫到嘢。當佢係 widget 接線嘅 contract 測試，而唔係肉眼檢查或者（如果需要視覺行為）用 Playwright 之類做端到端瀏覽器測試嘅替代品。

一個好用嘅模式係一小組 AppTest 案例覆蓋關鍵路徑：有效輸入嘅 happy path、未載入資料嘅空狀態路徑、壞輸入觸發已處理例外嘅錯誤路徑。配合底層函數嘅純單元測試，就有唔錯嘅覆蓋率，而唔使去測試框架本身。避免斷言精確 HTML 或者 Streamlit 內部 element ID，呢啲係實作細節，版本之間會變。

更深層嘅教訓係架構性：Streamlit 獎勵你將腳本保持愚笨、將邏輯保持可測。如果你發現某個行為唔開 AppTest 就測唔到，通常係邏輯同渲染纏埋一齊嘅訊號，應該抽返出嚟。框架唔會阻止你做好測試，佢只係令壞結構更難測。

## Key Takeaway

Keep Streamlit scripts as thin rendering shells over plain, importable logic modules, and reserve AppTest for widget-wiring contract tests rather than logic verification.

## Related Concepts
- Separation of rendering and logic
- AppTest integration boundaries

## Diagram
```mermaid
flowchart TD
    A[app.py top level] --> B[widgets and layout]
    A --> C[pure computation]
    B --> D[needs Streamlit runtime]
    C --> D
    D --> E[ordinary unit test fails]
    D --> F[AppTest integration test]
    A --> G[extract pure logic]
    G --> H[plain pytest passes]
```
