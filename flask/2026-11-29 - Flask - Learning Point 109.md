---
title: "2026-11-29 - Flask - Learning Point 109"
tags:
  - learning
  - flask
created: 2026-11-29
---

# Request-Scoped Globals Without Passing Arguments: The Context Local Idea

## English

A Flask view function takes no parameters by default. You write def index(): and inside it you refer to request, g, session, and current_app as if they were ordinary globals — yet two requests handled at the same time by different threads see different values. This is the context local pattern, and understanding it explains a whole family of errors that beginners hit: 'Working outside of request context', 'Working outside of application context', and the strange feeling that request is sometimes a real object and sometimes a proxy.

In Flask, request and session are context-local proxies. They are not the actual objects; they are small stand-ins that, when you touch an attribute, look up the real object in a thread-local (and, with greenlets, context-local) stack maintained by Werkzeug. When a request arrives, Flask pushes a RequestContext onto that stack, and the proxy resolves to the request for the current thread. When the request finishes, the context is popped and the proxy has nothing to point at — which is why touching request from a background thread or an atexit handler raises a RuntimeError instead of returning stale data. The proxy is a deliberate design: it lets library code import request at module level without knowing which request it will serve.

current_app and g belong to the application context, a separate stack. The app context is pushed automatically around each request, and can also be pushed manually with app.app_context(). That is the idiom for scripts, CLI commands, and background jobs that need config or database access outside a request. Inside a view, both contexts are active, so the distinction is invisible; outside a view, only the app context can exist, so current_app works while request does not. The error messages are precise about which one is missing, and reading them literally is the fastest diagnosis.

The practical rules follow from this. Never store a request object or anything derived from it — a live database connection tied to a session, a file handle from request.files — on a module-level variable, because the next request will find a corpse. Never spawn a thread that touches request; copy the data you need into plain locals first. When writing a reusable function that might be called from a view or from a script, prefer taking explicit arguments over reaching for current_app, and use current_app only at the boundary where you truly need configuration.

Flask also provides has_request_context() and has_app_context(), which let library code branch safely: if a request context exists, enrich a log line with the request path; otherwise log plainly. Used well, context locals give you the ergonomics of globals with the isolation of parameters. Used carelessly, they give you bugs that only appear under concurrency, which are the worst kind to debug.

## 中文

Flask 的 view 函式預設不接受引數。你寫 def index():，然後在裡面把 request、g、session、current_app 當作普通全域變數來引用——但兩個由不同執行緒同時處理的請求，卻會見到不同的值。這就是 context local（上下文區域性）模式，理解它能解釋初學者常碰到的一整族錯誤：「Working outside of request context」、「Working outside of application context」，以及那種 request 時而是真物件、時而是代理的奇怪感覺。

在 Flask 裡，request 和 session 是 context-local 代理。它們不是真正的物件；它們是小小的替身，當你存取某個屬性時，會在 Werkzeug 維護的 thread-local（配合 greenlet 時則是 context-local）堆疊中查詢真正的物件。當請求到達，Flask 會把一個 RequestContext 推上那個堆疊，代理就解析到當前執行緒的 request。請求結束時，context 被彈出，代理就沒有東西可指——這就是為何從背景執行緒或 atexit 處理常式存取 request 會丟擲 RuntimeError 而不是回傳過期資料。代理是刻意的設計：它讓函式庫程式碼可以在模組層 import request，而不必知道它將服務哪個請求。

current_app 和 g 屬於應用程式 context，那是另一個獨立的堆疊。應用程式 context 會在每個請求前後自動推入，也可以用 app.app_context() 手動推入。那是指令碼、CLI 指令和背景工作需要存取設定或資料庫時在請求之外的慣用寫法。在 view 裡面，兩個 context 都處於活動狀態，所以分別是隱形的；在 view 外面，只有應用程式 context 可以存在，所以 current_app 可用而 request 不可用。錯誤訊息會準確指出缺了哪一個，照字面讀就是最快的診斷。

實用規則由此而來。永遠不要把 request 物件或任何由它衍生的東西——繫結到 session 的活躍資料庫連線、來自 request.files 的檔案控制代碼——存放在模組層變數上，因為下一個請求會找到一具屍體。永遠不要開一個會存取 request 的執行緒；先把你需要的資料複製到普通區域性變數。當寫一個可能從 view 或從指令碼呼叫的可重用函式時，寧可接受明確引數而不要伸手去拿 current_app，只在真正需要設定的邊界才用 current_app。

Flask 也提供 has_request_context() 和 has_app_context()，讓函式庫程式碼可以安全地分支：如果請求 context 存在，就在日誌行加上請求路徑；否則就樸素地記錄。用得好，context local 給你全域變數的便利，同時保有引數的隔離。用得粗心，你就會得到只在併發下才出現的 bug，那是最難除錯的一種。

## Key Takeaway

request and session are context-local proxies that resolve only while a context is pushed, so copying data into plain locals before leaving a request is the discipline that prevents the classic 'working outside context' failures.

## Related Concepts
- Application vs request context
- Context locals and proxy objects

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[RequestContext pushed]
    B --> C[Proxy resolves real object]
    C --> D[View reads request and session]
    D --> E[Request finishes]
    E --> F[Context popped]
    F --> G[Proxy has no target]
    G --> H[RuntimeError outside context]
    B --> I[AppContext pushed too]
    I --> J[current_app and g available]
```
