---
title: "2026-12-12 - MinIO - Learning Point 138"
tags:
  - learning
  - minio
created: 2026-12-12
---

# The Namespace Lock: How MinIO Serialises Writes to the Same Object

## English

Here is a puzzle almost nobody thinks about until it bites them: two clients PUT to the same key at the same moment. What happens? In a distributed MinIO cluster, every object lives in an erasure set — a fixed group of drives spread across the servers. Before a write can begin, the node handling the request must acquire a namespace lock covering that object's path. This lock is not a database row; it is a distributed read-write lock (MinIO uses a lock service built on quorum-based leases) that says: for this key, writers are exclusive, readers are shared. If a second PUT arrives while the first is still streaming, it does not politely queue forever — it waits a short, bounded time and then either proceeds once the lock is free or fails with a slow-down style error.

The important consequence is that a PUT is not atomic from the client's perspective until the lock is released and the write quorum (the minimum number of shards that must acknowledge) is satisfied. Until that moment, a concurrent GET either sees the old version (if versioning is on) or a 404 (if it is off). This is why object stores can honestly claim read-after-write consistency for a completed PUT but say nothing about an in-flight one. The lock is what makes that boundary sharp.

Where this gets operationally interesting is with long uploads. A multipart upload does not hold the namespace lock for the entire duration of a 5 TB file; each part is written to a temporary location and only the final CompleteMultipartUpload call takes the lock to assemble the manifest. That is a deliberate design choice: holding a lock for hours would freeze other writers to the same key. But it also means two clients can race to complete two multipart uploads of the same key, and the last completion wins — the first one's parts become orphaned garbage until a lifecycle rule sweeps them.

The lock also explains a class of bug reports that look mysterious: 'my uploads hang and then fail with 503 SlowDown.' If a client is retrying a PUT whose previous attempt is still considered in-flight by the server (because the connection dropped but the server has not yet timed out the handler), the new attempt contends with the ghost of the old one. Idempotency helps only if the client sends the same request ID; otherwise the lock does its job and rejects the newcomer. Tuning the server's idle timeouts and the client's retry backoff is the fix, not adding more drives.

So when you design around MinIO, treat the namespace lock as a scarce resource keyed by object path. Avoid hot keys — a single object that thousands of writers append to or overwrite is an anti-pattern in any object store, and the lock makes that concrete. Shard your writes across many keys (time-bucketed prefixes, UUID suffixes) and let readers aggregate. The lock is invisible until you make it the bottleneck, and then it is the only thing you can see.

## 中文

有一個幾乎沒有人會去想、直到它咬你一口的謎題：兩個客戶端在同一刻 PUT 同一個 key，會發生什麼事？在分散式的 MinIO 叢集裡，每個物件都住在一個糾刪集（erasure set）——一組固定、橫跨多臺伺服器的硬碟。寫入開始之前，處理請求的節點必須取得一把覆蓋該物件路徑的名稱空間鎖（namespace lock）。這把鎖不是資料庫的一行記錄，而是一把分散式讀寫鎖（MinIO 用基於 quorum 租約的鎖服務），意思是：對這個 key，寫者是排他的，讀者是共享的。如果第二個 PUT 在第一個還在串流時抵達，它不會禮貌地無限排隊——它會等一小段有上限的時間，然後要麼在鎖釋放後繼續，要麼以 slow-down 類的錯誤失敗。

重要的後果是：從客戶端角度，PUT 在鎖釋放、且寫入 quorum（必須確認的最少 shard 數）滿足之前，都不是原子的。在那之前，並發的 GET 要麼看到舊版本（若開啟版本控制），要麼看到 404（若沒開）。這就是為什麼物件儲存可以誠實地宣稱「已完成的 PUT 有讀後寫一致性」，但對「進行中的 PUT」什麼都不說。那把鎖正是讓這條界線清晰的原因。

在營運上真正有趣的是長上傳。一個分段上傳（multipart upload）不會為整個 5 TB 檔案的時長持有名稱空間鎖；每個分段寫到暫存位置，只有最後的 CompleteMultipartUpload 呼叫才拿鎖去組裝 manifest。這是刻意的設計：為同一個 key 持有數小時的鎖會凍結其他寫者。但這也意味著兩個客戶端可以競相完成同一 key 的兩個分段上傳，最後完成的那個贏——第一個的分段變成孤兒垃圾，直到某條生命週期規則把它掃掉。

這把鎖也解釋了一類看起來神秘的錯誤報告：「我的上傳卡住，然後以 503 SlowDown 失敗。」如果客戶端重試一個 PUT，而伺服器仍認為上一次嘗試在進行中（因為連線斷了但伺服器尚未逾時該 handler），新嘗試就會與舊嘗試的幽靈爭鎖。冪等性只有在客戶端送出相同 request ID 時才幫得上忙；否則鎖就盡它的本分，拒絕後到者。解法是調整伺服器的閒置逾時與客戶端的重試退避，而不是加硬碟。

所以圍繞 MinIO 設計時，要把名稱空間鎖當成一個以物件路徑為 key 的稀缺資源。避免熱 key——一個被數千寫者追加或覆寫的單一物件，在任何物件儲存裡都是反模式，而這把鎖讓它具體化。把寫入分散到許多 key（時間分桶的字首、UUID 字尾），讓讀者去聚合。鎖在你把它變成瓶頸之前是隱形的，之後它就是唯一你看得見的東西。

## Key Takeaway

Concurrent writes to the same object key are serialised by a distributed namespace lock, so hot keys — not disk throughput — are often the real bottleneck.

## Related Concepts
- The Write Quorum
- Multipart Upload

## Diagram
```mermaid
flowchart TD
    A[Client PUT request] --> B[Acquire namespace lock]
    B --> C{Lock available}
    C -->|No| D[Wait bounded time]
    D --> C
    C -->|Yes| E[Stream write to erasure set]
    E --> F[Write quorum satisfied]
    F --> G[Release lock]
    G --> H[PUT visible to readers]
```
