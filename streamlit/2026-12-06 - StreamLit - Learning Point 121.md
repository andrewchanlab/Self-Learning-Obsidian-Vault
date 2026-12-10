---
title: "2026-12-06 - StreamLit - Learning Point 121"
tags:
  - learning
  - streamlit
created: 2026-12-06
---

# Building a Reusable Internal Component Library

## English

Most Streamlit codebases start as one long script and slowly accumulate the same five lines everywhere: a title, a row of metrics, a divider, a chart with the same colour scheme. The framework does not force structure on you, but nothing stops you from creating your own small library of display functions. The pattern is simple: write ordinary Python functions that take data and return nothing, and inside them call st.metric, st.columns, st.dataframe and friends. Because widgets and display elements are just function calls that append to the current element tree, a helper function that calls them behaves exactly as if you had written the calls inline. This is the cheapest form of reuse in Streamlit and it pays off immediately in consistency.

A second layer is wrapping input widgets. Instead of scattering st.selectbox calls with slightly different option lists across pages, define a function like a date-range picker that returns a (start, end) tuple and internally renders two st.date_input widgets in columns. The caller gets a clean return value and never thinks about layout. The important detail is that widget keys must stay stable and unique; if your helper creates widgets internally, either accept a key prefix argument or derive keys from a parameter so two instances of the helper on the same page do not collide. This is where the widget identity system becomes a design concern rather than an implementation detail.

A third layer is presentation constants. Colours, number formats, decimal places, and chart heights repeated across a dozen calls are a maintenance hazard. Put them in a module-level configuration object or a small dataclass and pass it into your helper functions, or read from st.session_state if the user can change them. Keeping these values in one place means a rebrand is a one-file change rather than a search-and-replace across the codebase.

There is a boundary worth respecting. Helpers that only render are safe and composable. Helpers that both render and mutate session state are harder to reason about, because the order in which they run matters and the rerun model means a helper may execute on a rerun where you did not expect it. A good rule of thumb is that a display helper should be a pure function of its arguments, and any state mutation should happen in the caller or in an explicit callback. That keeps the helper testable and keeps the data flow visible.

Finally, resist the temptation to build a framework on top of a framework. The value of a small internal library comes from being obvious: a new reader should be able to open your helper module and understand it in a minute. If your abstraction starts hiding which widgets exist, or requires three layers of indirection to add a button, you have probably gone too far. Aim for helpers that are shorter than the code they replace.

## 中文

大多數 Streamlit 程式碼庫都從一個長腳本開始，然後慢慢發現同樣那五行散落各處：一個標題、一排指標、一條分隔線、一張同樣配色的圖表。框架不會強迫你建立結構，但沒有東西阻止你自己做一個小型顯示函數庫。模式很簡單：寫普通的 Python 函數，接收資料、不回傳任何東西，裡面呼叫 st.metric、st.columns、st.dataframe 等。因為組件和顯示元素都只是「附加到目前元素樹」的函數呼叫，一個呼叫它們的輔助函數，行為就跟你把那些呼叫直接寫在裡面一模一樣。這是 Streamlit 裡最便宜的重用方式，而且在一致性上立刻見效。

第二層是包裝輸入組件。與其在各頁散落選項略有不同的 st.selectbox，不如定義一個日期範圍選擇器函數，回傳 (start, end) 元組，內部用欄位排版渲染兩個 st.date_input。呼叫端拿到乾淨的回傳值，完全不用想版面。關鍵細節是組件 key 必須穩定且唯一；如果你的輔助函數在內部建立組件，就要接受一個 key 前綴參數，或從某個參數推導 key，這樣同一頁上兩個輔助函數實例才不會撞在一起。這就是組件身分系統從實作細節變成設計考量的地方。

第三層是呈現常數。顏色、數字格式、小數位數、圖表高度，重複出現在十幾處呼叫裡就是維護風險。把它們放進模組層級的設定物件或小型 dataclass，傳進你的輔助函數，或在使用者可調整時從 st.session_state 讀取。把這些值集中在一處，意味著改品牌是一個檔案的修改，而不是整個程式碼庫的搜尋取代。

有一條值得尊重的界線。只負責渲染的輔助函數安全且可組合。既渲染又改動 session state 的輔助函數則較難推理，因為它們執行的順序有意義，而重跑模型意味著輔助函數可能在你沒預期的重跑中執行。一個好用的經驗法則是：顯示輔助函數應該是它引數的純函數，任何狀態改動都該發生在呼叫端或明確的 callback 裡。這讓輔助函數可測試，也讓資料流保持可見。

最後，別在框架之上再蓋一個框架。小型內部函式庫的價值在於「顯而易見」：新的讀者應該能打開你的輔助模組，一分鐘內看懂。如果你的抽象開始藏住有哪些組件存在，或加一個按鈕要繞三層間接，那你大概走過頭了。目標是讓輔助函數比它取代的程式碼更短。

## Key Takeaway

Build small, obvious display and input helpers that are pure functions of their arguments, and centralise presentation constants so a rebrand is a one-file change.

## Related Concepts
- Structuring a Streamlit Codebase: Modules, Imports, and the Cost of a Monolith Script
- The Widget Identity System: How Streamlit Tells Your Inputs Apart

## Diagram
```mermaid
flowchart TD
    A[Single Long Script] --> B[Repeated Display Calls]
    B --> C[Helper Display Functions]
    C --> D[Reusable Component Library]
    D --> E[Wrapped Input Widgets]
    E --> F[Stable Unique Keys]
    D --> G[Presentation Constants]
    G --> H[Consistent App]
```
