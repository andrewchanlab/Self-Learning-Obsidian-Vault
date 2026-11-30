---
title: "2026-12-01 - Redis - Learning Point 93"
tags:
  - learning
  - redis
created: 2026-12-01
---

# The Eviction Storm: What Happens to Your App When Redis Starts Deleting Keys

## English

Everyone learns that maxmemory plus an eviction policy makes Redis throw away keys when it runs out of room. What is less obvious is that eviction is not a background janitor — it is a synchronous cost paid by the client whose command triggered the memory check. When a write pushes used memory past maxmemory, Redis samples keys (default sample size is five for the approximated LRU/LFU policies), picks a victim, and frees it before the command returns. Under a genuinely full instance, that can happen on nearly every write, so your p99 latency quietly absorbs the cost of freeing objects. Worse, the eviction policy decides which keys die, and the policies are not equivalent: noeviction returns an error on writes that would exceed the limit, volatile-* policies only consider keys that have a TTL set (and return errors once all volatile keys are gone), while allkeys-* policies can evict anything, including keys you consider permanent. A classic outage shape is a cache-and-source-of-truth instance where someone sets allkeys-lru to stop the errors, and Redis begins evicting the queue or session data that was never meant to be disposable.

The second trap is that eviction interacts badly with hot keys. Approximated LRU does not track true access order; it samples and evicts from the sample, so a key that was just written can be evicted moments later if the sample happens to include it. If your workload is a small working set of very hot keys plus a long tail, an eviction storm can cause the hot set to thrash: keys get evicted, the application misses, reloads them from the database, and the reload traffic itself pushes memory back over the line. This is why cache stampedes and eviction are cousins — both turn a memory problem into a database problem.

A third consideration is that eviction is not free of side effects beyond the key disappearing. Evicting a key fires the same internal notification path as DEL, so keyspace notifications configured for evicted events will fire, and any client-side caching invalidation channel will broadcast. If you use a tracking-based client cache and a full instance starts evicting heavily, you can generate a storm of invalidation messages, which is exactly when your clients are least able to absorb them. Similarly, evicting a key that other structures reference (a hash inside a sorted set index, say) leaves your application-level invariants broken, and Redis will not warn you.

The practical defence is to separate concerns by instance. Put disposable cache data on an instance with an allkeys-* policy and a generous maxmemory, and put anything you cannot regenerate on an instance with noeviction and alerting on used_memory versus maxmemory. Watch the evicted_keys counter in INFO stats — a flat zero is healthy, a steadily rising number means your cache is too small or your TTLs are too long. And remember that eviction is a symptom, not a solution: if you are evicting constantly, the real fix is usually better key design (smaller values, more aggressive TTLs, or moving large cold data out of Redis entirely) rather than a more permissive policy.

Finally, understand that eviction and expiration are different mechanisms that both free memory, and they can fight each other. Expired keys are removed lazily on access and by an active cycle that samples keys with TTLs; eviction samples all keys (or volatile ones) when memory pressure hits. An instance that is both near maxmemory and full of TTL'd keys can spend a surprising amount of CPU in both cycles, and the interaction is hard to reason about from the outside. The safe mental model: expiration is about time, eviction is about space, and when both are active under pressure, your latency numbers will tell you before your logs do.

## 中文

大家都學過：設定 maxmemory 加一個淘汰策略（eviction policy），Redis 記憶體不夠時就會丟掉鍵。較少人留意的是，淘汰不是背景清潔工，而是由觸發記憶體檢查的那個客戶端命令同步付出的成本。當某個寫入把已用記憶體推過 maxmemory，Redis 會抽樣檢查鍵（近似 LRU／LFU 策略預設抽樣五個），挑一個犧牲者，並在命令返回前把它釋放。在真正爆滿的實例上，幾乎每個寫入都會觸發，於是你的 p99 延遲悄悄吸收了釋放物件的成本。更糟的是，淘汰策略決定哪些鍵會死，而各策略並不等價：noeviction 對會超限的寫入直接報錯；volatile-* 只考慮設了 TTL 的鍵（一旦所有 volatile 鍵都沒了也會報錯）；allkeys-* 則可以淘汰任何東西，包括你以為是永久的鍵。經典的故障形狀是：一個同時做快取和真實數據源的實例，有人為了止住報錯而設了 allkeys-lru，於是 Redis 開始淘汰那些本不該被丟棄的佇列或 session 資料。

第二個陷阱是淘汰與熱鍵互相拖累。近似 LRU 並不追蹤真實的存取順序，它只是抽樣再從樣本中淘汰，所以一個剛剛寫入的鍵，如果抽樣恰好包含它，轉眼就可能被淘汰。如果你的負載是一小撮極熱的鍵加一條長尾，淘汰風暴會令熱集合反覆震盪：鍵被淘汰、應用未命中、從資料庫重新載入，而重新載入的流量又把記憶體推回臨界線之上。這就是為何快取雪崩與淘汰是近親——兩者都把記憶體問題變成資料庫問題。

第三點是淘汰的副作用不止於鍵消失。淘汰一個鍵會走與 DEL 相同的內部通知路徑，所以設定了 evicted 事件的 keyspace notifications 會觸發，任何客戶端快取失效頻道也會廣播。如果你用基於 tracking 的客戶端快取，而實例開始大量淘汰，你會產生一場失效訊息風暴，而那正是你的客戶端最無力承受的時候。同樣地，淘汰一個被其他結構引用的鍵（例如某個有序集合索引裡的雜湊）會令應用層的不變式斷裂，而 Redis 不會警告你。

實務上的防禦是按用途分實例。把可丟棄的快取資料放在採用 allkeys-* 策略、maxmemory 寬鬆的實例；把無法重新生成的東西放在 noeviction、並對 used_memory 相對 maxmemory 設告警的實例。盯住 INFO stats 裡的 evicted_keys 計數——長期為零才健康，穩定上升代表你的快取太小或 TTL 太長。並記住淘汰是症狀而非解法：如果你持續在淘汰，真正的修法通常是更好的鍵設計（更小的值、更積極的 TTL，或把大量冷資料整個搬出 Redis），而不是放寬策略。

最後要明白，淘汰與過期是兩種都會釋放記憶體、但彼此會打架的機制。過期鍵靠存取時的惰性刪除，以及一個抽樣帶 TTL 鍵的主動週期來清理；淘汰則在記憶體壓力出現時抽樣所有鍵（或 volatile 鍵）。一個既接近 maxmemory、又塞滿帶 TTL 鍵的實例，可能在兩個週期上花掉出乎意料的 CPU，而這種交互作用從外面很難推理。安全的心智模型是：過期關乎時間，淘汰關乎空間；當兩者在壓力下同時活躍，你的延遲數字會比日誌更早告訴你。

## Key Takeaway

Eviction is a synchronous, sampled cost paid by the writing client, it can thrash hot keys and fire invalidation storms, and the right fix is usually separating disposable cache from durable data rather than loosening the policy.

## Related Concepts
- Cache stampedes
- maxmemory-policy trade-offs

## Diagram
```mermaid
flowchart TD
    A[Client writes command] --> B[Redis checks used memory]
    B --> C[Memory over maxmemory]
    C --> D[Sample keys per eviction policy]
    D --> E[Pick victim key]
    E --> F[Free victim synchronously]
    F --> G[Command returns with latency cost]
    G --> H[Hot keys evicted cause database reload]
    H --> B
```
