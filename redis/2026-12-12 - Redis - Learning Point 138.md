---
title: "2026-12-12 - Redis - Learning Point 138"
tags:
  - learning
  - redis
created: 2026-12-12
---

# The Pause Between Two Commands: Client-Side Batching, Buffering, and the Write Path

## English

Most discussions of Redis performance focus on the server, but a large share of the latency your application feels happens in the client library's own buffers before a single byte reaches the network. When you call a command method on a Redis client, the library usually does not write to the socket immediately. It serialises the command into the RESP wire format (a simple typed protocol: arrays of bulk strings, where the first element is the command name), appends it to an outgoing buffer, and lets the event loop flush that buffer when the socket is writable. This is why a client can appear to 'do nothing' between your call and the reply: the write is deferred, coalesced with other pending commands, and sent as one TCP segment. Understanding this buffer is the difference between blaming Redis for latency and fixing it in your own process.

The practical consequence is that issuing N commands in a loop without pipelining costs N round trips, but issuing them in a loop with a client that buffers aggressively can accidentally cost one giant write and one giant reply. Both extremes have costs. A single huge flush can fill the socket's send buffer, block the event loop on a partial write, and delay unrelated commands queued behind it. A reply that arrives as one enormous read can consume client memory and take a long time to parse, during which your application's other callbacks are starved. Good clients expose this tension as explicit knobs: a pipeline batch size, a maximum in-flight command count, and a write buffer high-water mark.

Consider a job that must write ten thousand small hashes. Naively looping produces ten thousand round trips, each dominated by network latency rather than Redis work. Pipelining them in batches of a few hundred collapses that to a handful of round trips and often improves throughput by an order of magnitude. But the client must also bound how many replies it holds in memory, because pipelining trades latency for memory: you are deliberately letting unread replies accumulate. If the server is slow for any reason, that queue grows, and a client with no bound will happily grow until the process is killed by the operating system.

There is a second, subtler layer: the client's own event loop. Many modern clients are asynchronous, meaning a single thread multiplexes many connections and parses replies as they arrive. If one callback does heavy work (deserialising a large value, running business logic), every other connection on that loop stalls. This is the same head-of-line problem the Redis server avoids by being fast per command, reproduced inside your application. The mitigation is the same shape: keep per-callback work small, offload heavy processing to a worker pool, and never block the loop waiting for a future.

Finally, remember that the client library is where encoding decisions live. Whether your object becomes a compact binary blob or a verbose JSON string, whether numbers are sent as strings or pre-formatted, whether you compress large values before storing them: all of this happens before Redis sees anything. Redis is indifferent to what your bytes mean, so the client is the last place you can cheaply change the size and shape of what you store. Profiling the client, not just the server, is therefore part of understanding Redis performance.

## 中文

大部分關於 Redis 效能的討論都集中在伺服器端，但應用程式實際感受到的延遲，有很大一部分其實發生在客戶端程式庫自己的緩衝區裡，連一個位元組都還沒送到網絡。當你呼叫客戶端的命令方法時，程式庫通常不會立即寫入 socket。它會先把命令序列化成 RESP 線路格式（一個簡單的型別化協定：由批量字串組成的陣列，第一個元素是命令名稱），附加到外送緩衝區，然後讓事件迴圈在 socket 可寫時把緩衝區刷出。這就是為何客戶端在你呼叫與收到回覆之間看似「什麼都沒做」：寫入被延後、與其他待送命令合併，最後當作一個 TCP 區段送出。理解這個緩衝區，就是「把延遲歸咎於 Redis」與「在自己的行程裡修好它」之間的分野。

實際後果是：在迴圈裡發出 N 個命令而不使用管線化，就要付 N 次往返；但若客戶端緩衝得很積極，也可能意外變成一次巨大的寫入加一次巨大的回覆。兩種極端都有代價。一次超大的刷出可能填滿 socket 的發送緩衝區，讓事件迴圈卡在部分寫入上，並延誤排在後面的無關命令。一次以單一巨大讀取抵達的回覆，則會消耗客戶端記憶體，解析時間也長，期間應用程式的其他回呼都被餓死。好的客戶端會把這個張力化為明確的旋鈕：管線批次大小、最大在途命令數、寫入緩衝高水位。

設想一個要寫入一萬個小型 hash 的工作。天真地迴圈會產生一萬次往返，每次都被網絡延遲而非 Redis 的工作量主宰。以數百為一批做管線化，可把往返次數壓到寥寥幾次，吞吐量往往提升一個數量級。但客戶端同時必須限制它在記憶體中保留多少未讀回覆，因為管線化是用記憶體換延遲：你是刻意讓未讀回覆堆積。若伺服器因任何原因變慢，這個佇列就會增長，而沒有上限的客戶端會一路增長，直到行程被作業系統殺掉。

還有更細微的一層：客戶端自己的事件迴圈。許多現代客戶端是非同步的，也就是單一執行緒多工處理多條連線，並在回覆抵達時解析。若某個回呼做了重活（反序列化大數值、執行業務邏輯），同一迴圈上的其他連線全部停擺。這與 Redis 伺服器靠「每個命令都很快」所避開的隊頭阻塞問題形狀相同，只是發生在你的應用程式內部。緩解方式形狀也相同：讓每個回呼的工作量保持小、把重處理丟到工作池、永遠不要在迴圈裡阻塞等待 future。

最後要記得，客戶端程式庫正是編碼決策所在之處。你的物件會變成緊湊的二進位 blob 還是冗長的 JSON 字串、數字是以字串送出還是預先格式化、大數值是否先壓縮再存，全都發生在 Redis 看到任何東西之前。Redis 對你的位元組代表什麼毫不在意，所以客戶端是你最後一個能便宜地改變儲存內容大小與形狀的地方。因此，剖析客戶端——而不只是伺服器——也是理解 Redis 效能的一部分。

## Key Takeaway

The client library's buffers, batching choices, and event loop are part of your Redis latency budget, so profile and bound them as deliberately as you tune the server.

## Related Concepts
- Pipelining
- Client-side connection pools

## Diagram
```mermaid
flowchart TD
    A[App calls command method] --> B[Serialize to RESP buffer]
    B --> C[Append to outgoing buffer]
    C --> D{Event loop writable}
    D --> E[Flush coalesced batch]
    E --> F[Single TCP segment]
    F --> G[Redis processes commands]
    G --> H[Single large reply parsed]
    H --> I[Callbacks resume]
```
