---
title: "2026-11-29 - Redis - Learning Point 104"
tags:
  - learning
  - redis
created: 2026-11-29
---

# Connection Lifecycle and Timeouts: What Happens When the Network Goes Quiet

## English

A Redis connection looks like a stream of request-response pairs, but it is really a stateful session with a lifetime, and most production surprises happen at the edges of that lifetime. The client opens a TCP connection, optionally performs a TLS handshake, then sends `AUTH` (with a password or an ACL username and password) and possibly `SELECT` to choose a database number. Until authentication succeeds, the server rejects most commands with a `NOAUTH` error, and the connection sits in a limited state. Client libraries normally hide this dance, but understanding it explains why a pool that reconnects after a network blip can suddenly fail every command: the new socket has not re-authenticated yet, or the library re-authenticated but forgot to re-select the database.

The server also enforces an idle timeout. The `timeout` configuration directive, if non-zero, closes connections that have been idle for that many seconds; the default is zero, meaning never. This matters in cloud environments where a load balancer or NAT gateway silently drops idle TCP flows after a few minutes. The symptom is a connection that looks alive to the client but is dead on the wire — the next command is written into a black hole, and the client waits until its own read timeout fires. The fix is either to set a server-side `timeout` shorter than the intermediary's, or to have the client send periodic `PING` commands (many pools support a health-check or `testOnBorrow` option) so the flow never goes idle long enough to be reaped.

Client-side timeouts come in three flavours and confusing them causes real bugs. A connect timeout bounds how long establishing the socket may take. A socket or read timeout bounds how long the client waits for a reply to a command it has already sent. A command or operation timeout is a library-level wrapper that may cover retries. Setting a read timeout too aggressively is dangerous for blocking commands: `BLPOP key 30` legitimately takes up to thirty seconds to return, so a five-second read timeout will abort a perfectly healthy call and, worse, may leave the server-side blocking state alive until its own timer expires. Blocking commands need their own, longer timeout budget, or a dedicated connection.

Finally, there is the question of what happens to a command in flight when the connection breaks. Redis may have executed the write and the reply may have been lost, so a naive retry can duplicate an `INCR` or a list push. This is why idempotency matters: design writes so that repeating them is harmless (use `SET` with an absolute value rather than `INCR`, or carry a request ID and check it), because at the network layer you cannot distinguish "never arrived" from "arrived and the answer was lost".

A healthy setup therefore treats the connection as a managed resource: authenticate and select on every new socket, keep idle connections warm with pings, set timeouts that respect blocking commands, and make retried writes idempotent. None of these are exotic; they are simply the parts of the lifecycle that only show up when something goes wrong.

## 中文

一條 Redis 連線看起來像一串請求-回應對，但它其實是一個有生命週期、有狀態的會話，而大多數生產環境的意外都發生在這個生命週期的邊緣。客戶端開啟 TCP 連線，視情況做 TLS 握手，然後送出 `AUTH`（用密碼，或用 ACL 的使用者名稱加密碼），也可能送出 `SELECT` 來選擇資料庫編號。在認證成功之前，伺服器會用 `NOAUTH` 錯誤拒絕大部分命令，連線停留在受限狀態。客戶端程式庫通常把這段過程藏起來，但理解它有助於解釋為何一個在網路抖動後重連的連線池會突然讓每條命令都失敗：新的 socket 還沒重新認證，或者程式庫重新認證了卻忘了重新 `SELECT` 資料庫。

伺服器也會強制空閒逾時。`timeout` 設定指令若非零，就會關閉已空閒那麼多秒的連線；預設是零，即永不關閉。這在雲端環境很重要，因為負載平衡器或 NAT 閘道會在幾分鐘後悄悄丟棄空閒的 TCP 流。症狀是：連線在客戶端看來還活著，但在網路上已死 —— 下一條命令被寫進黑洞，客戶端一直等到自己的讀取逾時才發作。解法有兩個：把伺服器端 `timeout` 設得比中間設備的更短，或者讓客戶端定期送 `PING`（很多連線池支援健康檢查或 `testOnBorrow` 選項），使這條流永遠不會空閒到被回收。

客戶端逾時有三種，混淆它們會造成真實的 bug。連線逾時限制建立 socket 可以花多久。socket 或讀取逾時限制客戶端等待一條已送出命令的回覆可以花多久。命令或操作逾時則是程式庫層的包裝，可能涵蓋重試。把讀取逾時設得太激進對阻塞命令很危險：`BLPOP key 30` 合法地可能要三十秒才返回，所以五秒的讀取逾時會中斷一個完全健康的呼叫，更糟的是，伺服器端的阻塞狀態可能一直存活到它自己的計時器到期。阻塞命令需要自己更長的逾時預算，或一條專用連線。

最後，連線中斷時在途命令會怎樣？Redis 可能已經執行了寫入，而回覆遺失了，所以天真的重試會讓 `INCR` 或 list push 重複。這就是冪等性重要的原因：把寫入設計成重複執行也無害（用 `SET` 寫絕對值而不是 `INCR`，或帶上請求 ID 並檢查它），因為在網路層你無法區分「從未到達」和「到達了但答案遺失」。

所以健康的設定把連線當作受管理的資源：每個新 socket 都認證並選庫、用 ping 保持空閒連線溫暖、設定尊重阻塞命令的逾時、讓重試的寫入冪等。這些都不稀奇；它們只是生命週期中那些只有在出事時才會浮現的部分。

## Key Takeaway

Treat a Redis connection as a managed session: re-authenticate and re-select on reconnect, keep idle sockets warm, and give blocking commands a timeout budget of their own.

## Related Concepts
- Client-side connection pools
- Idempotency and retries

## Diagram
```mermaid
flowchart TD
    A[Client opens TCP connection] --> B[TLS handshake optional]
    B --> C[Send AUTH credentials]
    C --> D{Auth succeeded}
    D -->|No| E[NOAUTH commands rejected]
    D -->|Yes| F[Send SELECT database]
    F --> G[Connection active request response]
    G --> H[Idle timeout or network drop]
    H --> C
```
