---
title: "2026-12-11 - Flask - Learning Point 140"
tags:
  - learning
  - flask
created: 2026-12-11
---

# The Single-Process Assumption: What Flask Quietly Forgets Between Requests

## English

A Flask application object is created once and then shared by every request that hits the process. That sounds harmless, but it means any mutable Python object you attach to the app — a dict of counters, a list used as a queue, a cached client connection — is shared by every concurrent request in that worker. In a single-threaded development server this rarely bites you, because requests are handled one at a time. Under Gunicorn with multiple threads, or with several worker processes, the same code behaves completely differently.

The core issue is that Flask's own per-request state is carefully isolated, but your own state is not. Flask stores request data in context locals — objects backed by thread-local or greenlet-local storage — so `request` and `g` are safe to use from multiple threads without leaking between requests. But if you write `app.request_count = 0` and increment it in a view, you have created a global variable with no locking, no isolation, and no persistence. Two threads can read the same value, both increment, and one increment is lost. Worse, the counter resets to zero whenever a worker process restarts.

A concrete example: a naive in-memory rate limiter that keeps a dict of `{ip: [timestamps]}` on the app object will appear to work in development. In production with four worker processes, each worker keeps its own dict, so the effective rate limit is four times what you configured. The bug is invisible until traffic is high enough that someone notices. The same trap applies to in-memory caches, session-like data stored on `app`, and connection pools created lazily inside a view.

The fix is not to avoid state but to make its scope explicit. If state must be shared across requests in one process, protect it with a `threading.Lock` and accept that it dies with the process. If state must be shared across processes, it belongs in a real store — Redis, a database, a file with locking — not in Python memory. If state is per-request, put it on `g` and let Flask throw it away when the request ends. If state is per-connection, attach it to the connection itself, not to the app.

A useful habit is to ask, for every module-level or app-level variable: who writes to this, who reads it, and what happens if two requests do both at once? If the answer involves the word "probably," the state is in the wrong place. Flask gives you the tools to scope state correctly — `g`, contexts, extensions with `init_app` — but it does not stop you from putting a dict on the app object and hoping.

## 中文

一個 Flask 應用程式物件只會被建立一次，之後同一個行程內的每個請求都會共用它。聽起來無害，但這代表任何你掛在 app 上的可變 Python 物件——計數器 dict、當佇列用的 list、快取的連線——都會被該 worker 內所有並行請求共用。在單執行緒的開發伺服器裡，這很少咬你，因為請求是一個一個處理的。但在有多執行緒的 Gunicorn，或有多個 worker 行程時，同一段程式碼的行為會完全不同。

核心問題在於：Flask 自己的逐請求狀態被小心翼翼地隔離，但你自己的狀態沒有。Flask 把請求資料存在 context local——由 thread-local 或 greenlet-local 儲存支撐的物件——所以 `request` 和 `g` 可以安全地在多執行緒中使用而不會在請求之間外洩。但如果你寫 `app.request_count = 0` 然後在 view 裡遞增，你就創造了一個沒有鎖、沒有隔離、也沒有持久性的全域變數。兩個執行緒可以讀到同一個值、都遞增、然後其中一次遞增就消失了。更糟的是，worker 行程一重啟，計數器就歸零。

具體例子：一個天真的記憶體內限流器，在 app 物件上維護 `{ip: [timestamps]}` 的 dict，在開發環境看起來運作正常。在生產環境有四個 worker 行程時，每個 worker 各自維護自己的 dict，所以實際的限流速率是你設定的四倍。這個 bug 要等到流量高到有人注意到才會現形。同樣的陷阱適用於記憶體快取、存在 `app` 上的類 session 資料，以及在 view 裡懶建立的連線池。

解法不是避開狀態，而是把它的作用域講清楚。如果狀態必須在同一個行程內跨請求共用，就用 `threading.Lock` 保護它，並接受它會隨行程死亡。如果狀態必須跨行程共用，它就該放在真正的儲存體——Redis、資料庫、有鎖的檔案——而不是 Python 記憶體。如果狀態是逐請求的，就放在 `g` 上，讓 Flask 在請求結束時丟掉。如果狀態是逐連線的，就掛在連線上，而不是 app 上。

一個有用的習慣是：對每個模組層級或 app 層級的變數問——誰寫它、誰讀它、如果兩個請求同時做這兩件事會怎樣？如果答案裡出現「大概」，那這個狀態就放錯地方了。Flask 給你正確界定狀態作用域的工具——`g`、context、用 `init_app` 的擴充——但它不會阻止你把一個 dict 放在 app 物件上然後祈禱。

## Key Takeaway

Flask isolates its own per-request state but not yours — any mutable object on the app is shared by every concurrent request in that worker, so decide explicitly whether state is per-request, per-process, or per-store.

## Related Concepts
- Context locals and thread isolation
- Multi-worker deployment and shared state

## Diagram
```mermaid
flowchart TD
    A[Flask app object created once] --> B[Shared by every request in process]
    B --> C[Flask request and g use context locals]
    C --> D[Per request state safely isolated]
    B --> E[Your mutable objects on app are shared]
    E --> F[Threads race on dict counter cache]
    F --> G[Lost updates and reset on restart]
    G --> H[Make scope explicit or use external store]
```
