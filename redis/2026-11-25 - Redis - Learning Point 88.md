---
title: "2026-11-25 - Redis - Learning Point 88"
tags:
  - learning
  - redis
created: 2026-11-25
---

# Blocking vs Non-Blocking I/O: How a Redis Client Actually Waits

## English

When your application calls a Redis command, the journey involves several layers of waiting, and understanding where each wait happens explains a class of bugs that look mysterious until you see the whole picture. At the bottom, the kernel socket buffer holds bytes in flight. Above that, your client library reads from the socket and parses RESP replies. Above that, your application code calls a method and gets a return value (or a future, or a callback). Each layer can block, and each layer has a different fix.

It is worth adding the server side of the story, because "blocking" in Redis usually means something different than it does in your code. When Redis accepts a client connection it puts the socket into the non-blocking state, because Redis itself uses multiplexing and non-blocking I/O: Redis has a mostly single-threaded design, where a single thread runs an event loop over all client sockets and executes commands one at a time (Redis 6 added optional I/O threads that can move socket reading and writing off the main thread, but command execution stays single-threaded). The server never sits in a blocking `read()` waiting for one particular client. The interesting exception is Redis's own blocking commands such as `BLPOP` — they block the calling *client* (no reply arrives until the timeout expires or the data shows up) but they do not block the whole server, which keeps serving other clients. That distinction is exactly why blocking commands are awkward on a shared, multiplexed connection: a `BLPOP` on one connection stalls every other command queued behind it on that same connection.

In a synchronous client like a basic Jedis connection, the calling thread blocks on `read()` until the reply arrives. If the server is slow, the thread is stuck. If you have ten threads and one slow command, you have nine threads still working — fine. But if you have a thread pool of ten and all ten are blocked on Redis, your whole service stalls even though Redis itself is healthy. This is why connection pools and thread pools must be sized together, and why a single slow command (say a `KEYS *` someone ran by mistake) can cascade into a full application outage.

Clients with an asynchronous or reactive API take a different approach — Lettuce, for example, offers synchronous, asynchronous and reactive flavours over one Netty-managed connection. A single connection can carry many in-flight commands. An important detail: RESP has no request ID and no sequence number, so the server does not tag replies. Instead, replies come back in the same order the commands were sent, and the client matches them to the pending requests by position — it keeps a FIFO queue of outstanding commands and completes them in order. The client registers a future or callback for each command as it is invoked, writes the commands to the socket (in one write if flushing is batched, otherwise one at a time), and when the socket becomes readable it reads as many complete replies as are buffered, pops the matching pending requests off the queue, and completes their futures. The event loop never blocks on any single reply — it processes whatever has arrived and goes back to waiting. This means one connection can handle thousands of concurrent operations without thousands of threads, which is why async clients scale better under high concurrency.

The trade-off is complexity. With async clients, you must be careful not to run blocking code inside the callback thread — if your reply handler does a slow database query, it blocks the entire event loop and starves every other pending reply. You also need to understand backpressure: if you fire a million commands without waiting for replies, the client's internal buffer grows and memory can balloon. Async clients do expose limits, but they are usually off by default and have to be configured deliberately: Lettuce's `requestQueueSize` defaults to `Integer.MAX_VALUE`, so by default there is effectively no per-connection cap, and exceeding a configured limit raises a `RedisException` instead of blocking. On the server side, the corresponding guard rails are the client's query buffer, which has a non-configurable hard limit of 1 GB, and the per-client output buffer limits.

Finally, there is the question of what happens when the connection breaks. A synchronous client typically throws an exception from the blocked read, which is easy to catch. An async client may complete many futures with errors, and if you did not attach error handlers, those errors can be silently swallowed or delivered to a global handler you forgot about. The lesson is that 'non-blocking' does not mean 'no waiting' — it means the waiting is restructured. You still pay latency, but you pay it in a place where other work can proceed, which is the whole point of building a fast system.

## 中文

當你的應用程式呼叫一個 Redis 指令時，整個旅程涉及好幾層等待，而理解每一層等待發生在哪裡，可以解釋一類看起來神秘、直到你看見全貌才恍然大悟的錯誤。最底層，核心的 socket 緩衝區存放著在途的位元組。其上是你的客戶端程式庫從 socket 讀取並解析 RESP 回覆。再往上，你的應用程式碼呼叫一個方法並取得回傳值（或 future，或 callback）。每一層都可能阻塞，每一層都有不同的解法。

值得補上伺服器端這一邊，因為 Redis 裡的「阻塞」通常跟你程式碼裡的阻塞意義不同。當 Redis 接受一條客戶端連線時，會把 socket 設為非阻塞狀態，因為 Redis 本身使用多路復用（multiplexing）與非阻塞 I/O：Redis 採用「mostly single-threaded」（大致單執行緒）的設計，由單一執行緒跑一個事件迴圈，管理所有客戶端 socket，並且一次執行一個指令（Redis 6 之後加入了可選的 I/O 執行緒，可以把 socket 的讀寫移到主執行緒之外，但指令執行仍然是單執行緒）。伺服器絕不會卡在阻塞的 `read()` 上等某一位客戶端。有趣的例外是 Redis 自己的阻塞指令，例如 `BLPOP`——它阻塞的是呼叫的那個*客戶端*（在逾時到期或資料出現之前都不會有回覆），但不會阻塞整個伺服器，伺服器仍繼續服務其他客戶端。這正是阻塞指令在共用、多路復用的連線上很難用的原因：同一條連線上排在 `BLPOP` 後面的所有其他指令都會被卡住。

在像基本 Jedis 連線這樣的同步客戶端中，呼叫執行緒會阻塞在 `read()` 上，直到回覆抵達。如果伺服器很慢，執行緒就卡住了。如果你有十個執行緒而一個慢指令，你還有九個執行緒在工作——沒問題。但如果你有一個十個執行緒的執行緒池，而十個全都阻塞在 Redis 上，整個服務就停擺，即使 Redis 本身健康。這就是為什麼連線池和執行緒池必須一起調整大小，也是為什麼單一慢指令（比如有人誤跑的 `KEYS *`）可以連鎖引發整個應用程式的中斷。

像 Lettuce 這樣提供非同步或反應式 API 的客戶端採取不同做法——Lettuce 就在同一條 Netty 管理的連線上提供同步、非同步、反應式三種風格。單一連線可以承載許多在途指令。一個重要的細節：RESP 沒有請求 ID，也沒有序號，所以伺服器不會替回覆加上標籤。回覆會依照指令送出的順序回來，客戶端靠位置來對應待處理的請求——它維護一個未完成指令的 FIFO 佇列，並依序完成它們。客戶端在呼叫每個指令時就註冊好 future 或 callback，把指令寫進 socket（若採批次 flush 就是一次寫出，否則一次一個），當 socket 變為可讀時，客戶端讀取所有已緩衝的完整回覆，從佇列前端取出對應的待處理請求，並完成它們的 future。事件迴圈從不阻塞在任何單一回覆上——它處理已抵達的內容，然後回去等待。這表示單一連線可以處理數千個並行操作，而不需要數千個執行緒，這就是為什麼非同步客戶端在高並行下擴充套件得更好。

取捨是複雜度。使用非同步客戶端時，你必須小心不要在 callback 執行緒中執行阻塞程式碼——如果你的回覆處理器做了一個慢的資料庫查詢，它會阻塞整個事件迴圈，讓所有其他待處理的回覆餓死。你還需要理解背壓：如果你發射一百萬個指令而不等待回覆，客戶端的內部緩衝區會增長，記憶體可能膨脹。非同步客戶端確實提供了上限，但預設通常是關閉的，必須刻意設定：Lettuce 的 `requestQueueSize` 預設值是 `Integer.MAX_VALUE`，也就是說預設上每條連線幾乎沒有上限，而一旦超過你設定的上限，拋出的是 `RedisException` 而不是阻塞。在伺服器端，對應的護欄是客戶端的 query buffer（不可設定的硬上限為 1 GB）以及每個客戶端的 output buffer 上限。

最後，還有一個問題：連線中斷時會發生什麼。同步客戶端通常會從被阻塞的讀取中丟擲例外，這很容易捕捉。非同步客戶端可能會用錯誤完成許多 future，而如果你沒有附加錯誤處理器，這些錯誤可能被默默吞掉，或送到你忘記存在的全域處理器。教訓是：「非阻塞」不代表「不等待」——它代表等待被重新組織。你仍然要付延遲，但你在其他工作可以進行的位置付，這正是打造快速系統的重點。

## Key Takeaway

Synchronous clients block a thread per command while async clients multiplex many commands over one connection, shifting the complexity from thread count to flow control and error handling.

## Related Concepts
- Lettuce vs Jedis: Choosing and Tuning a Redis Client Library
- Client-Side Connection Pools: Why One Connection Is Never Enough

## Diagram
```mermaid
flowchart TD
    A[Application calls command] --> B{Sync or async client}
    B -->|Sync| C[Thread blocks on read]
    C --> D[Reply arrives thread resumes]
    B -->|Async| E[Register future or callback]
    E --> F[Write command to socket]
    F --> G[Event loop waits socket readable]
    G --> H[Read replies match pending requests FIFO]
    H --> F
```
