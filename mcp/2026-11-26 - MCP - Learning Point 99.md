---
title: "2026-11-26 - MCP - Learning Point 99"
tags:
  - learning
  - mcp
created: 2026-11-26
---

# The Server Is a Process: Crashes, Restarts, and What Survives

## English

It is easy to talk about MCP servers as if they were abstract services, but a local server is a real operating-system process with a real lifetime. The host starts it, often as a child process over stdio, and from that moment the two are bound together by a pipe. If the process dies — a segfault, an unhandled exception, an out-of-memory kill — the pipe closes, and every in-flight request on it is gone. There is no automatic resurrection built into the protocol. The host may choose to restart the server, but the new process is a stranger: it has no memory of the previous session's state, no idea which resources were subscribed, no idea what the model was in the middle of doing.

This is why state placement matters so much. Anything a server keeps in memory — a cache, an open database transaction, a partially built index, a user's current working directory — evaporates on restart. Anything it keeps on disk or in an external store survives, but only if it was written before the crash. A server that holds a long-running job in memory and reports progress via progress tokens will lose that job entirely if it restarts mid-flight. The host will see the connection drop, and the model may see a tool call that simply never resolves, or resolves with an error that says nothing useful about what actually happened to the work.

The robust pattern is to make the server's important state durable and its in-memory state disposable. If a tool kicks off a slow operation, write a record of that operation to disk with an identifier, return the identifier to the model immediately, and let a separate tool check on it later. That way a crash costs you the connection, not the work. Similarly, if a tool is supposed to be idempotent, make the identifier the key so a retry after a restart does not duplicate the effect. The server becomes a thin, restartable front end over state that lives somewhere more permanent.

There is also a supervision question that belongs to the host. When a child process exits unexpectedly, the host has to decide whether to restart it, how many times, and with what backoff. Restarting in a tight loop is a classic way to turn a small bug into a resource exhaustion incident. A sensible host treats repeated crashes as a signal — back off, surface the failure to the user, and stop pretending the tool surface is healthy. From the model's point of view, a server that keeps flapping in and out of existence produces a tool list that changes unpredictably, which is its own kind of confusion.

For remote servers over HTTP the picture is different but the lesson is the same. The server is long-lived and shared, so a single client's disconnect does not kill it, but sessions can still expire, and a load balancer can still route you to a different instance that has never heard of your session. Designing as if the server might vanish at any moment — durable state, resumable operations, idempotent retries, clear error reporting — is not paranoia. It is the same discipline you would apply to any networked service, applied to a protocol where the consumer on the other end is a language model that will happily retry, rephrase, and try again if you tell it clearly enough what went wrong.

## 中文

人們很容易把 MCP 伺服器講得像抽象服務，但本地伺服器是一個真實的作業系統行程，有真實的生命週期。主機啟動它，通常是以 stdio 上的子行程方式，從那一刻起，兩者就被一條管道綁在一起。如果行程死掉——段錯誤、未處理的例外、被記憶體不足殺掉——管道就關閉，上面所有進行中的請求全部消失。協定本身沒有內建自動復活。主機可以選擇重啟伺服器，但新行程是個陌生人：它不記得先前工作階段的狀態、不知道哪些資源曾被訂閱、不知道模型當時正在做什麼。

這就是為什麼狀態放在哪裡如此重要。伺服器存在記憶體裡的任何東西——快取、開啟中的資料庫交易、建到一半的索引、使用者目前的工作目錄——都會在重啟時蒸發。存在磁碟或外部儲存裡的東西會存活，但前提是它在崩潰前已經寫入。一個把長時間工作放在記憶體裡、透過進度權杖回報進度的伺服器，如果中途重啟，那份工作就完全丟失。主機會看到連線中斷，模型可能看到一個永遠不會完成的工具呼叫，或收到一個對「工作究竟怎麼了」毫無說明的錯誤。

穩健的模式是讓伺服器的重要狀態持久化，讓記憶體內的狀態可丟棄。如果某個工具啟動一個緩慢的操作，就把該操作的記錄連同識別碼寫到磁碟、立刻把識別碼回傳給模型，再讓另一個工具稍後查詢它。這樣一來，崩潰的代價是連線，而不是工作。同樣地，如果某個工具應該是冪等的（idempotent），就把識別碼當成鍵，這樣重啟後的重試就不會重複產生副作用。伺服器於是變成一個薄薄、可重啟的前端，罩著存在更永久之處的狀態。

還有一個監督問題屬於主機。當子行程意外結束，主機必須決定是否重啟、重啟幾次、用什麼退避策略。緊密迴圈地重啟，是把小 bug 變成資源耗盡事故的經典方法。明智的主機會把反覆崩潰當成訊號——退避、向使用者呈現失敗、停止假裝工具表面是健康的。從模型的角度看，一個不斷閃進閃出的伺服器會產生不可預測地變動的工具清單，這本身就是一種混亂。

至於 HTTP 上的遠端伺服器，情況不同但教訓一樣。伺服器長壽且共享，所以單一客戶端斷線不會殺死它，但工作階段仍可能過期，負載平衡器仍可能把你導到一個從未聽過你工作階段的例項。把伺服器當成隨時可能消失來設計——持久狀態、可續操作、冪等重試、清楚的錯誤回報——不是偏執。那就是你會套用在任何網路服務上的紀律，只是這裡另一端的消費者是一個語言模型，只要你把哪裡出錯講得夠清楚，它會很樂意重試、換句話說、再試一次。

## Key Takeaway

Treat a local MCP server as a process that can die at any moment: keep important state durable, make operations resumable and idempotent, and let the host supervise restarts rather than assuming continuity.

## Related Concepts
- Process supervision
- Idempotent retries

## Diagram
```mermaid
flowchart TD
    A[Host starts server as child process] --> B[Pipe binds host and server]
    B --> C[In flight requests live in pipe]
    C --> D[Server process crashes]
    D --> E[Pipe closes and requests lost]
    E --> F[Host may restart server]
    F --> G[New process has no memory]
    G --> H[Only durable state survives]
    H --> I[Write job records to disk]
    I --> J[Return id and poll later]
```
