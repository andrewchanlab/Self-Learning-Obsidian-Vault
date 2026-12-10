---
title: "2026-12-06 - StreamLit - Learning Point 122"
tags:
  - learning
  - streamlit
created: 2026-12-06
---

# Designing for the Rerun: Idempotent Script Bodies

## English

Because Streamlit reruns your entire script on almost every interaction, the script body is a block of code that executes over and over. The mental model that keeps this sane is idempotence: running the script twice in a row with the same inputs should produce the same page and the same side effects, with no accumulation. Anything that breaks that property will eventually bite you. Appending to a module-level list, incrementing a global counter, writing to a file without truncating it, or sending a notification email on every run are all rerun bugs waiting to happen. The first time you see a chart with three copies of the same data point, you have met one of them.

The most common offender is mutable module-level state. A list defined at the top of the script looks like a convenient place to collect results, but it survives across reruns within the same process, so each run appends more. The fix is to initialise it inside the script run, or to keep it in st.session_state with an explicit reset, or to make it a local variable. The same applies to database side effects: an INSERT inside the script body will fire on every rerun, so writes belong behind a button, a form submit, or a callback — places where the user has signalled intent.

A second dimension is external side effects with cost. Calling a paid API, sending an email, or writing to a production table on every rerun is both expensive and surprising. The pattern that works is to separate reads from writes: reads can happen freely in the script body (and should be cached where expensive), while writes are gated by an explicit user action. This is not just good Streamlit practice; it is good web practice. The difference is that in Streamlit the temptation is stronger because the script body looks like a one-shot program.

A third dimension is ordering and determinism. If your script body reads a random seed, the current time, or a value from an external service and uses it to build widgets, then the widget identity can change between reruns and state can be lost. Deriving widget keys from stable data rather than from timestamps or random values keeps the app predictable. Similarly, code that depends on the order of dictionary iteration or on the current working directory can behave differently across runs and across deployment environments.

A practical discipline is to read your script top to bottom and ask, for each line: if this ran a hundred times, what would break? Anything that appends, writes, increments, or sends is a candidate for gating. Anything that only reads and renders is fine as-is. Internalising this question turns the rerun model from a source of bugs into a design constraint you work with rather than against.

## 中文

因為 Streamlit 幾乎每次互動都會重跑整個指令碼，指令碼主體就是一段會反覆執行的程式碼。讓這件事保持理智的心智模型是「冪等性」：用相同輸入連續跑兩次，應該產生相同的頁面和相同的副作用，不會累積。任何破壞這個性質的東西，最終都會咬你一口。附加到模組層級的 list、累加全域計數器、寫檔案卻不截斷、每次執行都寄一封通知信——這些都是等著發生的重跑 bug。當你第一次看到圖表上同一個資料點出現三份，你就已經遇到其中一個了。

最常見的元兇是可變的模組層級狀態。指令碼頂端定義的 list 看起來是收集結果的方便之處，但它在同一個程序裡跨重跑存活，所以每次執行都附加更多。解法是在指令碼執行內初始化它、放進 st.session_state 並明確重置，或讓它成為區域變數。資料庫副作用也一樣：指令碼主體裡的 INSERT 會在每次重跑時觸發，所以寫入應該放在按鈕、表單提交或 callback 後面——也就是使用者已表達意圖的地方。

第二個面向是有成本的外部副作用。每次重跑都呼叫付費 API、寄信、寫入正式環境的資料表，既昂貴又令人意外。有效的模式是把讀和寫分開：讀可以自由發生在指令碼主體（昂貴時應該快取），寫則由明確的使用者動作把關。這不只是好的 Streamlit 實務，也是好的網頁實務。差別在於 Streamlit 裡的誘惑更強，因為指令碼主體看起來像一次性程式。

第三個面向是順序與確定性。如果你的指令碼主體讀取隨機種子、目前時間或外部服務的值來建立元件，那麼元件身分可能在重跑之間改變，狀態就會遺失。從穩定資料（而非時間戳或隨機值）推導元件 key，能讓應用可預測。同樣地，依賴字典迭代順序或目前工作目錄的程式碼，可能在不同執行、不同部署環境下行為不同。

一個實用的紀律是從上到下讀你的指令碼，對每一行問：如果這行跑一百次，什麼會壞？任何附加、寫入、累加、傳送的動作都是把關候選。任何只讀取和渲染的都沒問題。把這個問題內化，就能把重跑模型從 bug 來源變成你順著設計、而非對抗的設計限制。

## Key Takeaway

Treat the script body as code that runs a hundred times: gate every write, append, increment, or send behind explicit user intent, and keep reads and renders free.

## Related Concepts
- Streamlit Uses a Script Model — Every Script Run Is a Full Re-Render
- Callbacks vs Inline Code: Choosing Where Your Logic Lives

## Diagram
```mermaid
flowchart TD
    A[User interaction] --> B[Streamlit reruns whole script]
    B --> C[Script body executes again]
    C --> D[Reads and render page]
    C --> E[Side effects attempted]
    E --> F[Module level mutable state]
    E --> G[Uncached external writes]
    F --> H[Accumulation and duplicate data]
    G --> H
    H --> I[Fix with local state and gated writes]
```
