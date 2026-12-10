---
title: "2026-12-09 - Redis - Learning Point 131"
tags:
  - learning
  - redis
created: 2026-12-09
---

# Warm-Up, Cold Start, and the Empty Cache: What the First Minute After a Deploy Looks Like

## English

A cache is most dangerous right after it is empty. Picture a deploy that flushes a cache, a Redis restart that loses an unpersisted dataset, or simply a brand-new set of keys after a schema change. For the first minutes, every request is a miss. All of those misses fall through to the database at once — not at the trickle rate the database was sized for, but at the full request rate of the entire fleet. If your application serves five thousand requests per second and normally ninety-five percent are cache hits, the database was seeing two hundred fifty queries per second. With an empty cache it now sees five thousand, a twentyfold spike, and the database that was comfortably idle is suddenly saturated. Its latency rises, requests pile up in application threads, and the whole system looks like it has a database problem when the real cause was a cache that was too good at its job.

This is the cold-start problem, and it is the mirror image of a stampede. A stampede is many requests racing to rebuild one hot key; a cold start is the same thing happening to every key simultaneously. The standard mitigations overlap but are worth naming separately. First, warm the cache deliberately: before shifting traffic, run a job that reads the top N keys by expected popularity and populates them, so the miss rate starts low rather than at one hundred percent. Second, ramp traffic gradually — canary or weighted routing — so the database sees the cold-cache load in slices rather than all at once. Third, keep a request-coalescing layer so that a thousand concurrent misses for the same key produce one database query and nine hundred ninety-nine waiters, rather than a thousand queries.

There is also a subtler form of the problem that surprises people: the cache is not empty, but the *right* keys are. After a key-schema change, the old keys are still there consuming memory and being hit by nobody, while the new keys are all cold. The instance looks healthy — memory is full, hit rate is high if you measure globally — but the hit rate *for the new keys* is zero. Measuring hit rate per prefix or per key family rather than as one aggregate number is the only way to see this. An aggregate hit rate of ninety-five percent can hide a brand-new feature that is missing on every single request.

Finally, think about whether the cache should be the thing that fails first. A common and defensible design is to make cache misses cheap: the database query behind a miss should be indexed, bounded in cost, and ideally protected by a rate limiter or a circuit breaker so that a cold cache degrades gracefully rather than taking the database down. If a miss is expensive and unbounded, then an empty cache is not a performance problem, it is an availability problem, and no amount of tuning the eviction policy will save you.

## 中文

快取最危險的時刻，就是它剛剛變空的時候。想像一次部署清空了快取、一次 Redis 重啟丟失了未持久化的資料，或者僅僅是結構變更之後一整套全新的鍵。在最初幾分鐘裡，每個請求都是未命中。所有這些未命中同時落到資料庫上——不是資料庫按容量規劃所預期的那種涓涓細流，而是整個叢集的完整請求速率。如果你的應用每秒服務五千個請求，而正常情況下九成五是快取命中，資料庫本來每秒只看到二百五十次查詢。快取一空，它現在看到五千次，二十倍的尖峰，本來悠閒的資料庫突然飽和。它的延遲上升，請求堆積在應用執行緒裡，整個系統看起來像有資料庫問題，而真正的原因是那個快取把本職工作做得太好了。

這就是冷啟動問題，而它是雪崩的映象。雪崩是大量請求爭相重建同一個熱鍵；冷啟動則是同一件事同時發生在每一個鍵上。標準的緩解手段有重疊，但值得分開命名。第一，刻意預熱快取：在切換流量之前，跑一個任務，按預期熱門程度讀取前 N 個鍵並填充它們，令未命中率從低處開始而不是從百分之百開始。第二，逐步匯入流量——金絲雀或加權路由——令資料庫分片地承受冷快取負載，而不是一次過全吃。第三，保留一層請求合併，令同一個鍵的一千個並發未命中只產生一次資料庫查詢和九百九十九個等待者，而不是一千次查詢。

還有一種更隱蔽、更令人意外的形態：快取不是空的，但「正確的」鍵是空的。鍵結構變更之後，舊鍵仍然佔著記憶體、卻沒有任何人命中，而新鍵全部是冷的。例項看起來很健康——記憶體滿、如果你量度整體命中率的話命中率很高——但「新鍵的」命中率是零。按字首或按鍵族分別量度命中率，而不是隻看一個總體數字，是唯一能看見這件事的方法。九成五的總體命中率可以掩蓋一個每個請求都未命中的全新功能。

最後，想一想快取是否應該是第一個倒下的東西。一個常見且站得住腳的設計，是讓未命中變得便宜：未命中背後的資料庫查詢應該有索引、成本有界，最好還有速率限制或斷路器保護，令冷快取優雅降級而不是把資料庫拖垮。如果一次未命中的代價高昂且沒有上限，那麼空快取就不是效能問題，而是可用性問題，再怎麼調校淘汰策略也救不了你。

## Key Takeaway

An empty cache converts a quiet database into a saturated one, so warm it deliberately, ramp traffic gradually, and make the cost of a miss bounded.

## Related Concepts
- Hot Keys and Cache Stampedes
- The Cost of a Miss: Cache Penetration, Null Caching, and Bloom Filters

## Diagram
```mermaid
flowchart TD
    A[Deploy or Redis Restart] --> B[Empty Cache]
    B --> C[Every Request Is A Miss]
    C --> D[Full Fleet Traffic Hits Database]
    D --> E[Database Saturated]
    E --> F[Latency Rises and Requests Pile Up]
    F --> G[Looks Like Database Problem]
    G --> H[Real Cause Was Cache Cold Start]
```
