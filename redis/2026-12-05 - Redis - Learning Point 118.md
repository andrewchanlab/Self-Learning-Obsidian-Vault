---
title: "2026-12-05 - Redis - Learning Point 118"
tags:
  - learning
  - redis
created: 2026-12-05
---

# The Replication Buffer and Client Output Limits: Two Kinds of Backpressure

## English

Redis has two distinct kinds of memory buffer that grow when a consumer falls behind, and confusing them leads to mysterious disconnections. The first is the client output buffer: when a client sends a command like LRANGE on a huge list or GET on a large string, Redis builds the reply in memory and writes it to the socket. If the client reads slowly (or not at all), the reply accumulates in that client's output buffer. Redis tracks this per client and enforces a limit configured via client-output-buffer-limit, with separate limits for normal clients, pub/sub clients, and replicas. When the limit is exceeded, Redis closes the connection — a blunt but necessary form of backpressure, because otherwise one slow consumer could consume all memory and take down the server for everyone.

The second buffer is the replication backlog, a fixed-size ring buffer that holds recent write commands so that replicas can reconnect and receive only what they missed instead of a full resync. Its size is set by repl-backlog-size. If a replica disconnects and stays away longer than the backlog can cover, it must fall back to a full resync, which is expensive. Separately, each replica has its own output buffer on the primary that holds pending data to send; if a replica is slow, that buffer grows, and the replica output buffer limit can cause the primary to drop the replica connection. This is why a slow replica can repeatedly disconnect and resync, creating a loop that is hard to diagnose without looking at the right metrics.

The pub/sub client buffer is a special case worth calling out: pub/sub clients that are slow to read can accumulate messages rapidly because publishers do not wait for subscribers. The default pub/sub output buffer limit is deliberately generous in absolute terms but bounded, and when it trips, the subscriber is disconnected. This is by design — a subscriber that cannot keep up is not useful, and letting its buffer grow unbounded would be worse. Applications that use pub/sub for fan-out must therefore consider subscriber speed as part of the design, not an afterthought.

Diagnosing these problems requires looking at the right fields. INFO clients shows connected_clients and, historically, client_output_buffer limits; INFO replication shows the backlog size and the replica offsets. The client-output-buffer-limit directive in redis.conf lets you tune the hard limit, the soft limit, and the soft-limit duration — the soft limit allows a temporary burst before the connection is killed, which is often what you want to avoid disconnecting clients during a brief spike. Tuning these limits is a trade-off: too low and you get spurious disconnects; too high and a slow client can exhaust memory.

The mental model is that Redis has no natural flow control at the protocol level — it will happily produce output as fast as commands arrive. Backpressure must therefore be imposed explicitly, either by the client (reading promptly, using pipelining sensibly, not requesting huge replies) or by the server (output buffer limits, replica buffer limits). Understanding which buffer is filling and why is the difference between a quick fix and a long debugging session.

## 中文

Redis 有兩種截然不同、會在消費者落後時膨脹的記憶體緩衝區，把兩者搞混就會遇到莫名其妙的斷線。第一種是客戶端輸出緩衝區（client output buffer）：當客戶端送出像在巨大 list 上執行 LRANGE、或對大字串執行 GET 這類命令時，Redis 會在記憶體中組出回覆，再寫進 socket。如果客戶端讀得慢（或根本不讀），回覆就會堆積在該客戶端的輸出緩衝區。Redis 會針對每個客戶端追蹤這件事，並透過 client-output-buffer-limit 設定強制上限，對一般客戶端、pub/sub 客戶端與複本分別設限。一旦超過上限，Redis 就直接關閉連線——這是粗暴但必要的背壓（backpressure）形式，否則一個慢速消費者就能吃光所有記憶體，讓所有人的伺服器一起倒下。

第二種是複製積壓緩衝區（replication backlog），一個固定大小的環形緩衝區，儲存最近的寫入命令，讓複本重新連線時只補收漏掉的部分，而不必做完整重新同步。它的大小由 repl-backlog-size 決定。如果複本斷線太久、超過積壓緩衝區能覆蓋的範圍，就只能退回完整重新同步，代價很高。另外，每個複本在主節點上都有一個自己的輸出緩衝區，存放待送出的資料；若複本很慢，這個緩衝區就會膨脹，而複本輸出緩衝區上限可能導致主節點主動斷開該複本。這就是為什麼一個慢速複本會反覆斷線又重新同步，形成一個不看對的指標就很難診斷的迴圈。

pub/sub 客戶端緩衝區值得特別點出來：讀得慢的 pub/sub 客戶端會快速累積訊息，因為釋出者不會等訂閱者。pub/sub 輸出緩衝區的預設上限在絕對值上刻意給得寬鬆，但仍是有界的，一旦觸發，訂閱者就會被斷線。這是刻意設計——跟不上速度的訂閱者沒有用處，讓它的緩衝區無限成長只會更糟。因此，用 pub/sub 做扇出（fan-out）的應用程式，必須把訂閱者的速度當成設計的一部分，而不是事後才想。

要診斷這些問題，得看對的欄位。INFO clients 會顯示 connected_clients，歷史上也包含 client_output_buffer 相關資訊；INFO replication 會顯示積壓緩衝區大小與複本位移量（offset）。redis.conf 中的 client-output-buffer-limit 指令讓你調整硬上限、軟上限與軟上限持續時間——軟上限允許短暫的突發，之後才斷線，這通常正是你要的，可以避免在短暫尖峰時誤斷客戶端。調整這些上限是取捨：太低會出現假性斷線；太高則慢速客戶端可以耗盡記憶體。

心智模型是：Redis 在協定層面沒有天然的流量控制——命令來得多快，它就多快產出輸出。因此背壓必須被明確施加，要嘛由客戶端施加（及時讀取、合理使用管線化、不要要求巨大回覆），要嘛由伺服器施加（輸出緩衝區上限、複本緩衝區上限）。搞清楚是哪個緩衝區在膨脹、為什麼膨脹，就是快速修好與長時間除錯之間的差別。

## Key Takeaway

Client output buffers and the replication backlog are two separate backpressure mechanisms, and knowing which one is filling tells you whether to fix the consumer, the replica, or the server limits.

## Related Concepts
- Pipelining
- Replication backlog

## Diagram
```mermaid
flowchart TD
    A[Client sends command] --> B[Redis builds reply in memory]
    B --> C[Reply written to socket]
    C --> D{Client reads fast}
    D -->|yes| E[Output buffer stays small]
    D -->|no| F[Output buffer grows]
    F --> G{Limit exceeded}
    G -->|yes| H[Redis closes connection]
    G -->|no| F
```
