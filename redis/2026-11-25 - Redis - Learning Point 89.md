---
title: "2026-11-25 - Redis - Learning Point 89"
tags:
  - learning
  - redis
created: 2026-11-25
---

# The Cost of a Round Trip: Why Latency Dominates Small Commands

## English

A Redis command that does almost nothing — `GET` on a small string, `EXISTS` on a key — still takes time to execute. But the execution time is often a tiny fraction of the total. The rest is spent on the round trip: the client serializes the request, writes bytes to the socket, the kernel delivers them, the server reads and parses, executes, serializes a reply, writes it back, and the client reads and parses. On a local network this round trip might be a few hundred microseconds. On a remote network it can be milliseconds. Multiply by thousands of commands per second and the round trip becomes the dominant cost.

This is why pipelining exists. By batching many commands into one network write, you amortize the round trip across all of them. A pipeline of 100 `GET`s that each take 200 microseconds of round trip becomes roughly one round trip plus server processing, not 100 round trips. The Redis documentation puts the ceiling at roughly ten times the non-pipelined baseline: throughput rises almost linearly with pipeline size and then plateaus around 10x, because the gain is mostly about paying for fewer `read()` and `write()` syscalls, not about making the server think faster. In the docs' own Ruby example, a loopback benchmark improves from 1.185 s to 0.251 s — a factor of five — which is the smallest possible win, since loopback RTT is already low. Most clients expose a pipeline API that buffers commands and flushes them together, so implementing it is cheap.

But pipelining has limits. The server processes commands in the order received, so a slow command early in the pipeline delays every reply behind it. There is no reordering. Pipelining also does not help when commands are dependent on each other: if command two needs the result of command one, the client has to wait for the first reply before it can even construct the second command, so there is no round trip to amortize — this is exactly the case the Redis docs point at Lua scripting instead. And pipelining increases memory pressure on both sides: the server must queue the replies it has produced but that the client has not yet read, which costs memory, so the documentation recommends sending batches of a reasonable size (for instance 10k commands), reading the replies, and then sending the next batch. Pipelining a million commands in one shot is how you make the server eat memory for nothing.

The same reasoning explains why `MGET` and `MSET` exist. Instead of 100 `GET`s, one `MGET` fetches 100 keys in a single round trip. The server processes them in one pass, and the reply is one array. This is not just syntactic sugar — it is a genuine latency optimization. Similarly, `HMGET` and `HSET` bundle hash operations — `HSET` accepts multiple field-value pairs in one call — and `DEL` accepts multiple keys. (`HMSET` used to be the multi-field hash setter, but it has been deprecated since Redis 4.0 in favour of `HSET`.) Whenever you find yourself looping over keys in application code, ask whether a multi-key variant exists.

Finally, consider the physical layer. If your application and Redis are in different data centers, every round trip pays the speed-of-light penalty plus queueing delays. Colocating them — same rack, same availability zone — can cut latency dramatically. Some teams use a sidecar or local proxy that caches hot keys close to the application, reducing round trips to the local process. The lesson is that Redis is fast at executing commands, but the network between you and Redis is often the slowest part of the path, and the best optimizations attack that gap rather than the server's CPU.

## 中文

一個幾乎什麼都不做的 Redis 指令——對一個小字串做 `GET`、對一個鍵做 `EXISTS`——仍然需要時間執行。但執行時間往往只佔總時間的一小部分。其餘都花在往返上：客戶端序列化請求、把位元組寫入 socket、核心傳遞它們、伺服器讀取並解析、執行、序列化回覆、寫回、客戶端讀取並解析。在區域網路上，這個往返可能是幾百微秒。在遠端網路上，可能是幾毫秒。乘以每秒數千個指令，往返就成為主要成本。

這就是管線化存在的原因。把許多指令批次成一次網路寫入，你就能把所有指令的往返攤銷掉。一個 100 個 `GET` 的管線，每個 `GET` 有 200 微秒的往返，會變成大約一次往返加上伺服器處理時間，而不是 100 次往返。Redis 官方文件把上限抓在約為非管線化基準的十倍：吞吐量大致隨管線長度線性上升，然後在 10 倍左右趨於平緩，因為獲得的增益主要來自減少 `read()` 與 `write()` 系統呼叫次數，而不是讓伺服器思考得更快。在文件自己的 Ruby 範例中，跑在 loopback 上的基準測試從 1.185 秒改善到 0.251 秒——五倍的提升——而這已經是最小的可能收益，因為 loopback 的往返時間本來就很低。多數客戶端都提供管線 API，會緩衝指令並一起送出，所以實作成本很低。

但管線化有極限。伺服器按接收順序處理指令，所以管線中較早的慢指令會延遲它後面所有回覆。沒有重新排序。當指令彼此依賴時，管線化同樣幫不上忙：如果第二個指令需要第一個指令的結果，客戶端必須先等到第一個回覆，才能構造出第二個指令，於是根本沒有往返可以攤銷——這正是 Redis 文件指向 Lua 腳本的場景。而且管線化會增加雙方的記憶體壓力：伺服器必須把已產生但客戶端尚未讀走的回覆排隊，這要花記憶體，所以文件建議以合理大小的批次送出（例如每次一萬個指令）、讀取回覆，再送出下一批。一次管線化一百萬個指令，就是讓伺服器白白吃掉記憶體。

同樣的道理也解釋了為什麼有 `MGET` 和 `MSET`。與其做 100 個 `GET`，一次 `MGET` 在單一往返中取回 100 個鍵。伺服器一趟處理完，回覆是一個陣列。這不只是語法糖——這是真正的延遲最佳化。同樣地，`HMGET` 和 `HSET` 捆綁雜湊操作——`HSET` 可以一次接受多組欄位-值配對——而 `DEL` 接受多個鍵。（`HMSET` 原本是設定多欄位雜湊的指令，但自 Redis 4.0 起已被棄用，改用 `HSET`。）每當你發現自己在應用程式碼中對鍵做迴圈，就問問有沒有多鍵變體。

最後，考慮實體層。如果你的應用程式和 Redis 在不同資料中心，每次往返都要付光速的代價加上排隊延遲。把它們放在一起——同一個機架、同一個可用區——可以大幅降低延遲。有些團隊使用 sidecar 或本地代理，把熱鍵快取在靠近應用程式的地方，將往返縮短到本地行程。教訓是：Redis 執行指令很快，但你與 Redis 之間的網路往往是路徑上最慢的部分，最好的最佳化攻擊的是這個差距，而不是伺服器的 CPU。

## Key Takeaway

For small commands the network round trip usually costs far more than execution, so batching with pipelines or multi-key commands is often the biggest latency win available.

## Related Concepts
- Pipelining: Cutting Round-Trip Latency by Batching Commands
- The Slow Command Problem: Latency Budgets and Defensive Command Choices

## Diagram
```mermaid
flowchart TD
    A[Client sends command] --> B[Serialize request]
    B --> C[Network round trip]
    C --> D[Server reads and parses]
    D --> E[Server executes]
    E --> F[Serialize reply]
    F --> G[Network round trip back]
    G --> H[Client parses reply]
    I[Pipeline N commands] --> J[One write of N commands]
    J --> K[Server executes in order]
    K --> L[Replies queued in order]
    L --> M[Client reads replies in one step]
    M --> N[One round trip for N commands]
```
