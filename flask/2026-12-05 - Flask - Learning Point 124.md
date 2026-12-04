---
title: "2026-12-05 - Flask - Learning Point 124"
tags:
  - learning
  - flask
created: 2026-12-05
---

# Request Timings and Performance Budgets: Measuring Where the Milliseconds Go

## English

Most Flask performance conversations start at the wrong layer. People reach for caching, workers, or async views before they know whether their time is spent in Python, in the database, in template rendering, or simply waiting on the network. A Flask request is a sequence of phases — routing, before_request hooks, the view, template rendering, after_request hooks, response serialisation, and the WSGI server's write back to the socket — and each phase has a very different cost profile and a very different fix. Without a rough measurement you are optimising blind.

The cheapest instrument is middleware-style timing. Wrap the WSGI app (or use before_request and after_request) to record time.monotonic() at the start and end of each request, and log the difference alongside the route endpoint name. That gives you a distribution of total request times per endpoint. It will not tell you where inside the view the time went, but it immediately answers 'is this endpoint slow, and is it slow for everyone or just some requests'. A p50 versus p99 comparison is often more revealing than any average, because averages hide the tail that users actually complain about.

The next layer is per-phase instrumentation. In before_request, stash time.monotonic() on flask.g. Then time the database calls (a wrapper around your query function, or SQLAlchemy event listeners on before_cursor_execute and after_cursor_execute), the template render (wrap render_template), and the response build. Differences between these marks give you a breakdown. In practice, database round trips dominate most slow endpoints, followed by N+1 query patterns (one query per row in a loop), followed by template rendering of large lists. CPU-bound Python is rarely the bottleneck unless you are doing heavy serialisation or cryptography.

For deeper work, a profiler is the right tool. cProfile (via python -m cProfile, or programmatically with cProfile.Profile) records function call counts and cumulative time, which surfaces the specific function that is eating your budget. py-spy is a sampling profiler that can attach to a running process without restarting it, which is invaluable in staging or production-like environments. Werkzeug's debugger in development and the Flask-DebugToolbar extension can show per-request query counts and timings, which is often enough to spot the N+1 before it ships. Use the debugger only in development — never in production.

Finally, decide your budget before you optimise. A page that renders in 200 ms feels instant; one that takes 2 s feels broken; one that takes 800 ms is 'fine' for a dashboard but too slow for an interactive form. Write the number down, measure against it, and only then choose a fix: adding an index for a slow query, caching a template fragment, paginating a list, or moving work to a background task. Optimising without a budget just shuffles milliseconds around.

## 中文

大多數 Flask 效能討論都從錯誤的層次開始。人們在還不知道時間花在 Python、資料庫、模板渲染還是單純等網路之前，就急著上快取、加 worker 或改用 async view。一個 Flask 請求是一連串階段——routing、before_request hooks、view、模板渲染、after_request hooks、response 序列化，以及 WSGI server 寫回 socket——每個階段的成本結構與修法都大不相同。沒有粗略的量測，你就是在盲最佳化。

最便宜的工具是 middleware 式計時。包一層 WSGI app（或用 before_request 與 after_request），在每個請求開始與結束時記錄 time.monotonic()，把差值連同 route endpoint 名稱一起記錄。這給你每個端點的總請求時間分佈。它不會告訴你 view 內部時間花在哪，但立刻回答「這個端點慢不慢，是所有人都慢還是隻有某些請求慢」。p50 與 p99 的比較往往比任何平均值更有啟發，因為平均值會藏住使用者真正抱怨的尾巴。

下一層是逐階段 instrument。在 before_request 裡把 time.monotonic() 暫存在 flask.g。然後計時資料庫呼叫（包一層 query 函式，或用 SQLAlchemy 的 before_cursor_execute 與 after_cursor_execute 事件監聽）、模板渲染（包一層 render_template）與 response 建構。這些時間戳之間的差值就給你拆解。實務上，資料庫往返主導大多數慢端點，其次是 N+1 查詢模式（迴圈中每列一次查詢），再其次是大型列表的模板渲染。CPU-bound 的 Python 很少是瓶頸，除非你在做大量序列化或密碼學運算。

要做更深入的分析，profiler 才是正確工具。cProfile（透過 python -m cProfile，或以 cProfile.Profile 程式化使用）記錄函式呼叫次數與累計時間，能指出吃掉你預算的具體函式。py-spy 是取樣式 profiler，可以附著到執行中的行程而不需重啟，在 staging 或類生產環境中極有價值。開發時 Werkzeug 的 debugger 與 Flask-DebugToolbar 擴充能顯示每請求的查詢次數與耗時，通常足以在 N+1 上線前抓到它。debugger 只在開發時用——絕不要用在生產。

最後，在最佳化之前先決定你的預算。200 ms 內渲染完的頁面感覺即時；2 秒感覺壞了；800 ms 對儀錶板算「可以」，但對互動式表單太慢。把數字寫下來、對著它量測，然後才選擇修法：為慢查詢加索引、快取模板片段、為列表加分頁，或把工作搬到背景任務。沒有預算的最佳化只是把毫秒搬來搬去。

## Key Takeaway

Measure Flask performance in phases — routing, view, database, template, response — and set a per-page budget before choosing a fix.

## Related Concepts
- The Debug Toolbar and Request Profiling: Seeing What Your App Actually Did
- Threads, Processes, and the GIL: Concurrency Reality for Flask Apps

## Diagram
```mermaid
flowchart TD
    A[Request Arrives] --> B[Routing]
    B --> C[before_request Hooks]
    C --> D[View Function]
    D --> E[Template Rendering]
    E --> F[after_request Hooks]
    F --> G[Response Serialisation]
    G --> H[Write to Socket]
```
