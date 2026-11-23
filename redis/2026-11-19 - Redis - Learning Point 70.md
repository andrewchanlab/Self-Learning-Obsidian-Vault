---
title: "2026-11-19 - Redis - Learning Point 70"
tags:
  - learning
  - redis
created: 2026-11-19
---

# RESET and HELLO: Negotiating Protocol and State on a Live Connection

## English

Most Redis clients open a connection, send AUTH and SELECT once, and then fire commands forever. But a connection is not stateless: it carries a protocol version, an authentication identity, a selected database, a client name, tracking state, and possibly an active transaction or subscription. When a connection is reused across logical tasks — for example, in a connection pool where the same socket serves different tenants — that carried state becomes a hazard. RESET is the command that clears it. RESET returns the connection to a known baseline: it discards MULTI state, unsubscribes from channels, exits monitor mode, resets the selected database to 0, clears the client name, and resets the protocol to RESP2. It replies +RESET. In a pool, calling RESET before handing a connection back, or after taking one out, is a cheap way to guarantee that no leftover state leaks between users.

HELLO is the counterpart for protocol negotiation. HELLO without arguments returns a map describing the server, including the protocol version the connection is currently using. HELLO 3 switches the connection to RESP3, the newer protocol that supports richer types like maps, sets, doubles, and push messages for client-side caching. HELLO 2 switches back to RESP2. HELLO can also carry AUTH and SETNAME in one call: HELLO 3 AUTH <user> <password> SETNAME my-client. This is the modern replacement for a separate AUTH + SELECT + CLIENT SETNAME dance, and it is the recommended handshake for new clients because it is atomic from the client's perspective — one round trip, one coherent state.

Why does protocol version matter? RESP2 represents everything as arrays and bulk strings, so a map comes back as a flat array of alternating keys and values, and a set comes back as an array. RESP3 introduces typed replies: a map is a map, a set is a set, a double is a double, and a boolean is a boolean. This lets client libraries avoid re-parsing heuristics. RESP3 also enables server-initiated push messages, which is what makes client-side caching with tracking work — the server can tell a client 'this key changed' without the client polling. If you are debugging a client library that misinterprets a reply, checking whether it negotiated RESP2 or RESP3 is often the first step.

A practical consequence: if you use a pool and a client library that does not call RESET on return, you can see bizarre bugs — a worker picks up a connection that is still in MULTI, and its next command is queued into a transaction that never executes; or a worker inherits a subscription and stops receiving normal replies. These bugs are rare and confusing. The fix is to make RESET part of the pool contract, or to use a library that does so automatically.

Finally, note that RESET and HELLO are cheap — a few bytes each way — but they are still round trips. The right pattern is not to call them before every command, but at the boundaries where a connection changes hands or where a protocol assumption must be re-established. The mental model is that a Redis connection is a small state machine, and RESET and HELLO are the commands that move that state machine to a known state on purpose, rather than hoping it is already there.

## 中文

大多數 Redis 客戶端會開啟連線、傳送一次 AUTH 與 SELECT，然後永遠傳送指令。但連線並非無狀態：它攜帶著協定版本、認證身分、已選資料庫、客戶端名稱、追蹤狀態，甚至可能有進行中的事務或訂閱。當連線在不同邏輯任務間被重複使用——例如連線池中同一條 socket 服務不同租戶——這些殘留狀態就成了隱患。RESET 就是清除它們的指令。RESET 把連線回復到已知基線：丟棄 MULTI 狀態、取消所有頻道訂閱、退出 monitor 模式、把已選資料庫重設為 0、清除客戶端名稱，並把協定重設回 RESP2。它回覆 +RESET。在連線池中，歸還連線前或取出連線後呼叫 RESET，是保證狀態不外洩的廉價手段。

HELLO 則是協定協商的對應指令。不帶引數的 HELLO 回傳描述伺服器的 map，包含連線目前使用的協定版本。HELLO 3 把連線切換到 RESP3，這個較新的協定支援更豐富的型別，例如 map、set、double，以及用於客戶端快取的推送訊息。HELLO 2 則切回 RESP2。HELLO 還能一次攜帶 AUTH 與 SETNAME：HELLO 3 AUTH <user> <password> SETNAME my-client。這是現代做法，取代分開的 AUTH + SELECT + CLIENT SETNAME 組合，也是新客戶端建議的握手方式，因為從客戶端角度看它是原子的——一次往返、一個一致的狀態。

為何協定版本重要？RESP2 把一切表示為陣列與 bulk string，所以 map 回來是鍵與值交替的扁平陣列，set 回來是陣列。RESP3 引入具型別回覆：map 就是 map、set 就是 set、double 就是 double、boolean 就是 boolean。這讓客戶端函式庫免於用啟發式規則重新解析。RESP3 也啟用伺服器主動推送訊息，這正是客戶端快取搭配追蹤得以運作的基礎——伺服器可以告訴客戶端「這個鍵變了」，而客戶端無須輪詢。如果你在除錯某個誤解回覆的客戶端函式庫，檢查它協商的是 RESP2 還是 RESP3 往往是第一步。

實務後果：若你使用連線池，而客戶端函式庫在歸還時不呼叫 RESET，就會看到詭異的 bug——某個 worker 拿到仍處於 MULTI 的連線，下一條指令被排入永遠不會執行的事務；或某個 worker 繼承了訂閱，從此收不到正常回覆。這些 bug 罕見且令人困惑。解法是把 RESET 納入連線池契約，或改用會自動處理的函式庫。

最後要注意，RESET 與 HELLO 都很便宜——各方向幾位元組——但仍是往返。正確模式不是每條指令前都呼叫，而是在連線易手或必須重新建立協定假設的邊界上呼叫。心智模型是：Redis 連線是一臺小型狀態機，RESET 與 HELLO 就是刻意把這臺狀態機移到已知狀態的指令，而非祈禱它本來就在那裡。

## Key Takeaway

A Redis connection carries hidden state (protocol version, database, name, subscriptions, transaction), and RESET plus HELLO are the commands that deliberately return it to a known baseline.

## Related Concepts
- The RESP Wire Protocol: What Actually Travels Between Client and Server
- Client-Side Caching with Tracking: Caching Without the Stale-Read Tax

## Diagram
```mermaid
flowchart TD
    A[Client Connection] --> B[HELLO 3 AUTH SETNAME]
    B --> C[Coherent State One Round Trip]
    C --> D[Commands Run]
    D --> E[State Carried Protocol Auth DB Name]
    E --> F[RESET]
    F --> G[Baseline RESP2 DB0 No MULTI]
    G --> A
```
