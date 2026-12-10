---
title: "2026-12-07 - Redis - Learning Point 125"
tags:
  - learning
  - redis
created: 2026-12-07
---

# The Eviction and Persistence Interaction: What Happens to Your Data at the Memory Ceiling

## English

When Redis reaches its maxmemory limit, it must choose between refusing writes and freeing keys, and that choice is governed by the maxmemory-policy setting. The policies fall into two families. The noeviction policy makes writes fail with an out-of-memory error once the limit is hit, which is the right choice when Redis holds data you cannot reconstruct. The other policies — allkeys-lru, allkeys-lfu, allkeys-random, and the volatile- variants that only consider keys with an expiry set — instead evict keys to make room. The subtle trap is that eviction is not free: each eviction is a deletion, and deleting a large key can cost real time, especially with the lazy-free mechanism that hands the actual freeing to a background thread. Under a burst of writes, an eviction policy can therefore turn a memory problem into a latency problem.

The sampling behavior matters too. Redis does not maintain a perfect global LRU list; that would cost memory and pointer updates on every access. Instead it samples a small number of keys and evicts the best candidate among them, controlled by a maxmemory-samples setting. With the default sample size, the approximation is decent but not exact, which is why a key you think is hot can occasionally be evicted. LFU policies track a probabilistic frequency counter with periodic decay, so a key that was popular yesterday but idle today gradually loses its standing. Understanding this is the difference between blaming Redis for evicting the wrong thing and designing keys that survive.

The interaction with persistence is where things get genuinely dangerous. If you have persistence enabled and an eviction policy that frees keys, then your snapshot or append-only file records a dataset that has already lost data — and on restart, Redis loads that reduced dataset. Worse, if a replica is attached, the evictions are propagated as DEL commands to the replica, so the replica loses the same keys. Eviction is a write, and writes replicate. This means an eviction policy is not merely a cache-tuning knob; it is a statement about whether the data is disposable.

The practical rule is to decide what kind of data each Redis instance holds before you choose a policy. A pure cache holding reconstructible objects should use an eviction policy and probably no persistence at all, since a cold start that refills from the database is cheaper than maintaining a snapshot. A store holding sessions, counters, or queue state should use noeviction and have alerting on memory, because silently evicting a session logs users out and silently evicting a counter loses an increment permanently. Mixing both kinds of data in one instance forces you into a bad compromise.

A useful defensive habit is to set a memory alert well below maxmemory and to watch the evicted_keys metric in INFO. A nonzero, rising evicted_keys on an instance you believed was a source of truth is an incident in progress, not a tuning opportunity. Separating cache and durable workloads into different instances, or at least different databases with different policies, keeps the decision honest.

## 中文

當 Redis 達到 maxmemory 上限時，它必須在拒絕寫入與釋放 key 之間做選擇，而這個選擇由 maxmemory-policy 設定決定。這些策略分為兩大家族。noeviction 策略在達到上限後讓寫入以記憶體不足錯誤失敗，當 Redis 持有你無法重建的資料時，這是正確的選擇。其他策略——allkeys-lru、allkeys-lfu、allkeys-random，以及只考慮設有到期時間之 key 的 volatile- 變體——則改為逐出 key 來騰出空間。微妙的陷阱是逐出並非免費：每次逐出都是一次刪除，而刪除一個大 key 可能耗費可觀的時間，尤其是搭配把實際釋放交給背景執行緒的 lazy-free 機制時。因此在寫入暴增時，逐出策略可能把記憶體問題變成延遲問題。

取樣行為也很重要。Redis 並不維護一份完美的全域 LRU 清單；那會在每次存取時耗費記憶體與指標更新。它改為取樣少量 key，再從中逐出最佳候選，並由 maxmemory-samples 設定控制。在預設取樣數下，這個近似還算不錯但不精確，這就是為什麼你認為很熱的 key 偶爾會被逐出。LFU 策略則維護一個帶週期性衰減的機率式頻率計數器，所以昨天很熱門、今天閒置的 key 會逐漸失去地位。理解這點，就是「怪 Redis 逐錯東西」與「設計出能存活的 key」之間的差別。

與持久化的交互作用才是真正危險的地方。如果你啟用了持久化，又用了會釋放 key 的逐出策略，那麼你的快照或 append-only 檔記錄的是一個已經失去資料的資料集——重啟時，Redis 載入的就是這份縮水的資料集。更糟的是，如果有 replica 掛著，逐出會以 DEL 指令傳播到 replica，replica 也失去同樣的 key。逐出是一次寫入，而寫入會複製。這意味著逐出策略不只是快取調校旋鈕；它是關於「這份資料是否可丟棄」的聲明。

實務上的原則是：在選擇策略之前，先決定每個 Redis 實例持有的是哪種資料。純快取、持有可重建物件的實例應該使用逐出策略，而且大概完全不要持久化，因為冷啟動後從資料庫回填，比維護快照更便宜。持有 session、計數器或佇列狀態的儲存則應該用 noeviction 並對記憶體設警示，因為悄悄逐出一個 session 會把使用者登出，悄悄逐出一個計數器則會永久失去一次遞增。把兩種資料混在同一個實例裡，會逼你做出糟糕的妥協。

一個有用的防禦習慣，是把記憶體警示設在遠低於 maxmemory 的位置，並觀察 INFO 裡的 evicted_keys 指標。在你以為是真相來源的實例上，evicted_keys 非零且持續上升，代表事故正在發生，而不是調校機會。把快取與耐久性工作負載分到不同實例，或至少用不同資料庫搭配不同策略，能讓這個決定保持誠實。

## Key Takeaway

Eviction policies are really statements about whether data is disposable, and because evictions replicate and persist, choosing wrong silently destroys data you meant to keep.

## Related Concepts
- maxmemory-policy
- evicted_keys

## Diagram
```mermaid
flowchart TD
    A[Memory reaches maxmemory] --> B{maxmemory policy}
    B --> C[noeviction]
    B --> D[eviction policies]
    C --> E[Writes fail with OOM error]
    D --> F[Sample keys and evict candidate]
    F --> G[Deletion costs latency]
    F --> H[Persistence records lost data]
    H --> I[Restart loads incomplete dataset]
```
