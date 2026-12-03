---
title: "2026-11-27 - Redis - Learning Point 97"
tags:
  - learning
  - redis
created: 2026-11-27
---

# Client Libraries and the Shape of a Connection

## English

Redis's wire protocol (RESP) is deliberately simple: a client sends an array of bulk strings, the server replies with a typed value — a simple string, an error, an integer, a bulk string, or an array. Because the protocol is so plain, client libraries differ mainly in how they manage connections, how they pipeline, and how they translate replies into language-native types. Knowing these differences explains why two applications hitting the same Redis can behave completely differently under load.

Connection management is the biggest divergence. A single-threaded client like a simple blocking socket sends a command, waits for the reply, then sends the next — the round-trip time dominates. A pipelined client queues many commands and flushes them together, so a hundred small GETs cost one round trip instead of a hundred. A multiplexed client (for example one built on an event loop) can keep many in-flight requests on one socket and match replies to callers by order. Each strategy has tradeoffs: pipelining is fast but batches can be large and latency suffers if you wait too long to flush; multiplexing is efficient but a single slow command blocks everyone sharing that socket.

Pooling is the usual answer for threaded applications. A pool holds N connections, each caller borrows one, runs its command, and returns it. Too few connections and callers queue; too many and you waste file descriptors and Redis's own client-list memory. A rule of thumb is to size the pool to the number of concurrent callers you actually expect, not the number of threads in your process, because threads that are idle do not need a connection.

Reply parsing matters too. RESP bulk strings are length-prefixed, so a client can read exactly N bytes and then hand them to the language's string type. But some clients eagerly convert integers, some return bytes, and some return unicode-decoded strings — and a key that contains raw binary will break naive decoders. Similarly, nil replies (RESP null bulk string) are distinct from empty strings, and confusing them causes subtle bugs in cache-miss handling.

Finally, timeouts and retries live in the client, not the server. A socket timeout that fires mid-command leaves the connection in an unknown state: the command may or may not have executed. This is why safe retry logic requires either idempotent commands or a way to verify state after a timeout. Choosing a client is therefore not a matter of taste; it is choosing a connection model, a reply model, and a failure model that match your application.

## 中文

Redis 的線路協定（RESP）刻意保持簡單：客戶端送出一個 bulk string 陣列，伺服器回一個帶型別的值——簡單字串、錯誤、整數、bulk string 或陣列。正因為協定如此樸素，各客戶端函式庫的分別主要在於如何管理連線、如何做管線化（pipelining），以及如何把回覆轉成語言原生的型別。明白這些差異，就明白為何兩個應用打同一個 Redis，在高負載下表現可以天差地遠。

連線管理是最大分歧所在。像簡單阻塞 socket 這種單執行緒客戶端，送一條命令、等回覆、再送下一條——往返時間主宰一切。管線化的客戶端則把多條命令排隊再一次送出，一百個小 GET 只付一次往返而不是一百次。多工（multiplexed）客戶端（例如建基於事件迴圈的）可以在同一個 socket 上同時掛著多個未完成請求，再按順序把回覆配對給呼叫者。每種策略都有取捨：管線化快，但批次可能很大，若等太久才送出反而增加延遲；多工效率高，但一條慢命令會卡住所有共用該 socket 的人。

對於多執行緒應用，連線池通常是答案。池裡有 N 條連線，每個呼叫者借一條、跑命令、還回去。連線太少呼叫者就要排隊；太多則浪費檔案描述符和 Redis 自己的客戶端清單記憶體。一條經驗法則是：按你實際預期的並發呼叫者數目來定池大小，而不是按進程裡的執行緒數目，因為閒置的執行緒根本不需要連線。

回覆解析也很重要。RESP 的 bulk string 帶長度前綴，客戶端可以精確讀取 N 個位元組再交給語言的 string 型別。但有些客戶端會自動把整數轉型，有些回傳位元組，有些回傳已解碼的 unicode 字串——而含有原始二進位資料的鍵會令天真的解碼器出錯。同樣地，nil 回覆（RESP 的 null bulk string）與空字串是兩回事，混淆兩者會在處理快取未命中時產生隱晦的錯誤。

最後，超時與重試住在客戶端而非伺服器。若 socket 超時發生在命令執行途中，連線就處於未知狀態：那條命令可能執行了，也可能沒有。這就是為何安全的重試邏輯需要冪等命令，或者需要一種在超時後驗證狀態的方法。所以選客戶端不是口味問題，而是選擇一套連線模型、回覆模型與失敗模型，去配合你的應用。

## Key Takeaway

Client libraries differ mainly in connection model, pipelining, and reply decoding, and those choices determine behaviour under load and on failure.

## Related Concepts
- RESP protocol
- Connection pooling

## Diagram
```mermaid
flowchart TD
    A[Client Library] --> B[Connection Strategy]
    B --> C[Blocking Single Socket]
    B --> D[Pipelined Batching]
    B --> E[Multiplexed Event Loop]
    B --> F[Connection Pool]
    C --> G[One Round Trip Per Command]
    D --> G
    E --> H[Many In Flight One Socket]
    F --> I[Borrow Run Return]
    G --> J[Reply Parsing To Native Types]
    H --> J
    I --> J
```
