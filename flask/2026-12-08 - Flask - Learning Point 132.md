---
title: "2026-12-08 - Flask - Learning Point 132"
tags:
  - learning
  - flask
created: 2026-12-08
---

# Teardown Functions and Resource Leaks: Guaranteeing Cleanup Even When Views Fail

## English

Flask gives you three request-time hooks: `before_request`, `after_request`, and `teardown_request`. The first two are familiar. The third is the one that quietly saves your application from leaking database connections, file handles, and locks. `teardown_request` runs after the response has been constructed, even if the view raised an exception. It is the Flask analogue of a `finally` block. If you open a database connection in `before_request` and close it in `after_request`, you will leak that connection whenever the view raises, because `after_request` does not run on exceptions. If you close it in `teardown_request`, you are covered.

The distinction between `after_request` and `teardown_request` is worth stating precisely. `after_request` receives the response object and may modify it (add headers, change status). It is skipped if an unhandled exception occurred, unless an error handler converted it into a response. `teardown_request` receives the exception (or `None`) and cannot modify the response, because the response is already gone. Its only job is cleanup. This is why the two exist: one is for polishing the outgoing response, the other is for releasing resources regardless of outcome. Mixing them up is a common source of resource leaks that only manifest under load, when exceptions are more likely.

A concrete example: suppose you are using a raw database connection pool without an ORM. In `before_request`, you grab a connection and stash it on `g`. In `teardown_request`, you return it to the pool. If the view raises a `ValueError` and an error handler returns a 400 response, `after_request` runs (because there is a response), but if the exception is unhandled and becomes a 500, `after_request` is skipped. Only `teardown_request` is guaranteed. The same pattern applies to file handles opened for uploads, temporary directories created per request, or advisory locks taken on a shared resource. Any of these will leak under error conditions if you rely solely on `after_request`.

There is a second subtlety: teardown functions run when the request context is popped, not when the response is sent. In a normal request, these are effectively the same moment. But in testing, or when you are using `app.test_request_context()` manually, the teardown fires when the `with` block exits. This means teardown code can run long after the view returned, and it can run in a different stack frame than you expect. It also means that if you forget to exit a manually pushed context, teardown never fires, and your resources leak silently. This is one reason `app.app_context()` and `app.test_request_context()` should always be used as context managers, never pushed and forgotten.

Finally, `teardown_request` functions run in reverse order of registration, mirroring how `before_request` functions run in registration order. This symmetry matters when your teardown depends on something a later-registered teardown needs to clean up first. Blueprints register their own teardown handlers, and they interleave with app-level ones by registration order. If you are debugging a leak that only happens with blueprints registered in a certain order, this is where to look. The rule of thumb is: acquire in `before_request` (in order), release in `teardown_request` (in reverse order), and use `after_request` only for response mutation. Following this keeps the acquisition and release of every resource paired, no matter what path the request takes.

## 中文

Flask 提供三個請求時期的 hook：`before_request`、`after_request`、`teardown_request`。前兩個大家比較熟。第三個則是默默拯救你的應用、避免洩漏資料庫連線、檔案句柄與鎖的關鍵。`teardown_request` 在回應建好之後執行，即使 view 丟了例外也照跑。它是 Flask 版的 `finally` 區塊。如果你在 `before_request` 開啟資料庫連線、在 `after_request` 關閉，那麼只要 view 丟例外，這條連線就會洩漏，因為 `after_request` 在例外時不會執行。如果在 `teardown_request` 關閉，就有保障。

`after_request` 與 `teardown_request` 的差別值得講精確。`after_request` 收到 response 物件，可以修改它（加標頭、改狀態）。如果有未處理的例外，它會被跳過，除非某個錯誤處理器把例外轉成了回應。`teardown_request` 收到的是例外（或 `None`），不能修改回應，因為回應早就送走了。它唯一的任務就是清理。這就是為什麼兩者並存：一個用來修飾即將送出的回應，另一個用來釋放資源，不論結果如何。把兩者搞混，是資源洩漏的常見來源，而且往往只在高負載（例外更常發生）時才顯現。

一個具體例子：假設你不用 ORM，直接用原生資料庫連線池。在 `before_request` 取得連線，掛在 `g` 上；在 `teardown_request` 把它還回池子。如果 view 丟了 `ValueError`，而錯誤處理器回傳 400 回應，`after_request` 會執行（因為有回應）；但如果例外沒被處理、變成 500，`after_request` 就被跳過。只有 `teardown_request` 保證會跑。同樣的模式適用於上傳時開啟的檔案句柄、每個請求建立的暫存目錄、或對共享資源取得的 advisory lock。只要你只靠 `after_request`，這些在錯誤情況下都會洩漏。

還有第二個微妙之處：teardown 函式是在請求 context 被 pop 時執行，而不是在回應送出時。一般請求中這兩者幾乎是同一刻。但在測試中，或你手動用 `app.test_request_context()` 時，teardown 是在 `with` 區塊結束時才觸發。這代表 teardown 程式碼可能在 view 回傳很久之後才跑，而且可能跑在你意想不到的堆疊框架裡。這也代表如果你忘了結束手動 push 的 context，teardown 永遠不會觸發，資源就悄悄漏掉。這是為什麼 `app.app_context()` 與 `app.test_request_context()` 應該永遠當 context manager 用，絕不要 push 了就忘。

最後，`teardown_request` 函式按註冊的反向順序執行，呼應 `before_request` 按註冊順序執行。這個對稱性很重要，當你的 teardown 依賴某個較晚註冊的 teardown 先清理完時。Blueprint 也會註冊自己的 teardown handler，並依註冊順序與應用層的交錯。如果你在追一個只有在 blueprint 以某種順序註冊時才出現的洩漏，這裡就是線索所在。經驗法則是：在 `before_request` 取得資源（按順序），在 `teardown_request` 釋放資源（按反向順序），而 `after_request` 只用來改回應。照這樣做，不論請求走哪條路徑，每個資源的取得與釋放都會成對。

## Key Takeaway

Use after_request for response mutation and teardown_request for resource release, because only teardown runs when the view raises an unhandled exception.

## Related Concepts
- request context lifecycle
- database connection pooling

## Diagram
```mermaid
flowchart TD
    A[Request arrives] --> B[before_request opens resource]
    B --> C[View executes]
    C --> D{Exception raised}
    D -->|No| E[after_request modifies response]
    D -->|Yes| F{Error handler returns response}
    F -->|Yes| E
    F -->|No| G[after_request skipped]
    E --> H[teardown_request releases resource]
    G --> H
```
