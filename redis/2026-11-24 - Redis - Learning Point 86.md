---
title: "2026-11-24 - Redis - Learning Point 86"
tags:
  - learning
  - redis
created: 2026-11-24
---

# Eviction Under the Hood: Sampling, the Pool, and What Gets Freed When

## English

When maxmemory is reached and the policy is something like allkeys-lru, Redis does not maintain a perfectly ordered list of every key by recency. Maintaining such a list would cost memory and time on every access. Instead it uses approximate eviction: when a write needs memory and the limit is hit, Redis samples a small number of keys — by default five — from the keyspace, picks the best candidate among the sample according to the policy, and evicts it. It repeats until enough memory is freed.

The sample size is controlled by maxmemory-samples. A larger sample means a better approximation of true LRU or LFU, at the cost of more CPU per eviction. With a sample of five, the eviction is noticeably worse than true LRU: some recently used keys get evicted while some stale ones survive. Raising it to ten or twenty brings you close to the real thing. The LRU clock itself is not a full timestamp; it is a coarse counter updated on access, which is why the policy is called approximate.

LFU (least frequently used) works differently. Each key stores a small counter, and the counter is incremented probabilistically on access so that very hot keys do not saturate instantly. The counter also decays over time, so a key that was hot an hour ago but unused since will lose its advantage. This decay is why LFU handles scan-resistant workloads better than LRU: a periodic full scan of a large keyspace will not permanently promote every scanned key.

Eviction is not the same as deletion. When Redis evicts a key, it removes it from the keyspace and frees the memory, but the freeing itself can be expensive for large values. Redis uses lazy freeing in some paths — UNLINK and the lazyfree-lazy-eviction setting — to hand the memory to a background thread rather than blocking the event loop. If you have large values and aggressive eviction, enabling lazy freeing prevents eviction from turning into a latency spike.

Finally, eviction is a symptom, not a strategy. If you are evicting steadily, your working set exceeds your memory budget, and the eviction policy is just deciding which requests will miss. The right response is usually to reduce value sizes, split large keys, or add capacity — not to tune maxmemory-samples and hope. Watching evicted_keys and keyspace_misses together tells you whether eviction is occasional housekeeping or a chronic capacity problem.

## 中文

當達到 maxmemory 且策略是 allkeys-lru 之類時，Redis 並不會維護一份按最近使用排序的完美清單。維護這種清單在每次存取時都要花記憶體和時間。它改用近似淘汰：當寫入需要記憶體而達到上限時，Redis 從鍵空間抽樣少量鍵——預設五個——依策略在樣本中挑出最佳候選並淘汰，重複直到釋放足夠記憶體。

抽樣大小由 maxmemory-samples 控制。樣本越大，越接近真正的 LRU 或 LFU，代價是每次淘汰消耗更多 CPU。樣本為五時，淘汰明顯比真 LRU 差：一些最近用過的鍵被淘汰，而一些過時的卻留下。把它提高到十或二十就接近真實效果。LRU 時鐘本身不是完整時間戳，而是存取時更新的粗略計數器，這就是為什麼這策略叫「近似」。

LFU（最不常使用）運作方式不同。每個鍵存一個小計數器，存取時以機率方式遞增，以免極熱的鍵瞬間飽和。計數器也會隨時間衰減，所以一小時前很熱但之後沒用的鍵會失去優勢。這個衰減正是 LFU 比 LRU 更能抵抗掃描型工作負載的原因：定期全掃一個大鍵空間，不會永久提升每個被掃到的鍵。

淘汰不等於刪除。Redis 淘汰一個鍵時，會把它從鍵空間移除並釋放記憶體，但對大值而言釋放本身可能很貴。Redis 在某些路徑用惰性釋放——UNLINK 與 lazyfree-lazy-eviction 設定——把記憶體交給背景執行緒，而不是阻塞事件迴圈。如果你有大值且淘汰頻繁，啟用惰性釋放可避免淘汰變成延遲尖峰。

最後，淘汰是症狀，不是策略。如果你持續在淘汰，代表工作集超過記憶體預算，淘汰策略只是在決定哪些請求會 miss。正確的回應通常是縮小值大小、拆分大鍵或增加容量——而不是調 maxmemory-samples 然後祈禱。同時觀察 evicted_keys 與 keyspace_misses，就能分辨淘汰是偶爾的清理，還是長期容量不足。

## Key Takeaway

Redis evicts by sampling a handful of keys rather than tracking perfect recency, so maxmemory-samples trades CPU for accuracy — and steady eviction means your working set has outgrown your budget, not that the policy needs tuning.

## Related Concepts
- Approximate LRU and LFU counters
- Lazy freeing of evicted memory

## Diagram
```mermaid
flowchart TD
    A[Write needs memory] --> B{maxmemory reached}
    B -->|no| C[Write proceeds]
    B -->|yes| D[Sample keys by maxmemory samples]
    D --> E[Pick best candidate by policy]
    E --> F[Evict key and free memory]
    F --> G{Enough memory freed}
    G -->|no| D
    G -->|yes| C
```
