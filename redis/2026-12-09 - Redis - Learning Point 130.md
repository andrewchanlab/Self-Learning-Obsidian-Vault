---
title: "2026-12-09 - Redis - Learning Point 130"
tags:
  - learning
  - redis
created: 2026-12-09
---

# Keyspace Hygiene: The Slow Rot of Orphaned Keys and How to Audit for It

## English

Most Redis instances do not fail because of a dramatic bug; they fail because the keyspace slowly fills with keys nobody owns anymore. A feature gets renamed, and its cache prefix `app:v1:user:` is replaced by `app:v2:user:`, but the old keys keep their TTLs only if someone remembered to set them. A session store writes keys with no expiry because 'the logout handler deletes them', and then a deploy breaks the logout handler. A rate limiter creates a key per IP address and per minute, which is fine, except the key includes a millisecond timestamp so every request creates a brand-new key that expires in sixty seconds — a hundred thousand keys a minute, all of them garbage within a minute, and the eviction policy is now doing the work of a garbage collector while your real cache entries get evicted alongside them.

The insidious part is that this is invisible until it is not. `DBSIZE` creeps upward, memory usage creeps upward, and because Redis evicts by policy rather than by ownership, the keys that get thrown out are chosen by LRU or LFU sampling — not by whether they matter. Your hot product-page cache can be evicted to make room for a million dead rate-limit keys. The symptom looks like a cache hit-rate collapse, and people spend days tuning the application before anyone runs `INFO keyspace` and notices the key count is ten times what it should be.

Auditing is mostly about sampling and naming discipline. `SCAN` with a `MATCH` pattern lets you walk a prefix without blocking the server, and counting a sample tells you roughly how much of the keyspace a prefix occupies. `MEMORY USAGE key` gives the real cost of a single key including its object header and allocator rounding, which is often several times what the payload suggests. If your naming convention puts a version or an owner in the prefix — `svc-name:entity:v3:id` — then a `SCAN`-based report grouped by prefix becomes a map of who is responsible for what, and orphaned prefixes stand out immediately.

The structural fix is to make expiry the default rather than the exception. Any key written as a cache should get a TTL at write time, ideally via a single helper in your data-access layer so nobody can forget. Keys that genuinely must persist — a counter, a lock owner record, a queue — should be the deliberate exception, documented as such. Some teams go further and give each logical dataset its own database number or its own Redis instance, so that 'delete everything for this feature' is a single `FLUSHDB` on a namespace nobody else uses, rather than a terrifying pattern delete in production.

Finally, beware the cleanup that itself causes an outage. Deleting a million keys with `DEL` in a loop blocks the event loop repeatedly; `UNLINK` moves the freeing to a background thread and is the right tool for bulk deletion. And if you are deleting by pattern, do it in bounded batches with a pause, because a mass expiry event at the same moment — a whole cohort of keys written with the same TTL — can produce a memory-freeing spike that competes with your live traffic.

## 中文

大多數 Redis 例項不是因為戲劇性的 bug 而倒下，而是因為鍵空間慢慢塞滿了不再屬於任何人的鍵。某個功能改名了，它的快取字首 `app:v1:user:` 被換成 `app:v2:user:`，但舊鍵只有在有人記得設定過 TTL 的情況下才會過期。某個 session 儲存寫入沒有到期時間的鍵，理由是「登出處理器會刪掉它們」，然後一次部署弄壞了登出處理器。某個限流器為每個 IP 位址、每分鐘建立一個鍵，這沒問題——除非那個鍵包含了毫秒級時間戳，於是每個請求都建立一個全新的鍵、六十秒後過期：每分鐘十萬個鍵，一分鐘內全部變成垃圾，而淘汰策略現在在做垃圾回收的工作，你真正的快取條目也跟著被淘汰。

陰險之處在於，這件事在爆發之前完全看不見。`DBSIZE` 緩緩上升，記憶體緩緩上升，而由於 Redis 是按策略而非按歸屬來淘汰，被丟掉的鍵是由 LRU 或 LFU 抽樣決定的——不是由它們重不重要決定的。你的熱門商品頁快取可能被淘汰，好騰出空間給一百萬個死掉的限流鍵。症狀看起來像快取命中率崩盤，於是人們花好幾天調校應用程式，才有人跑一下 `INFO keyspace` 並發現鍵的數量是應有的十倍。

稽核主要靠抽樣與命名紀律。帶 `MATCH` 模式的 `SCAN` 讓你可以走訪某個字首而不阻塞伺服器，而抽樣計數能告訴你某個字首大約佔了鍵空間的多大比例。`MEMORY USAGE key` 給出單一鍵的真實成本，包括它的物件標頭與分配器取整，這往往比載荷本身大上好幾倍。如果你的命名慣例把版本或擁有者放進字首——`svc-name:entity:v3:id`——那麼一份按字首分組的 `SCAN` 報告就變成了一張「誰負責什麼」的地圖，孤兒字首立刻現形。

結構性的解法是把到期變成預設而非例外。任何作為快取寫入的鍵都應該在寫入時就帶上 TTL，最好透過資料存取層裡的一個輔助函式，令沒有人能忘記。真正必須持久存在的鍵——計數器、鎖的擁有者記錄、佇列——應該是刻意的例外，並記錄在案。有些團隊走得更遠，讓每個邏輯資料集擁有自己的資料庫編號或自己的 Redis 例項，於是「刪掉這個功能的全部資料」就是在一個沒有別人用的名稱空間上執行一次 `FLUSHDB`，而不是在生產環境做一次令人心驚膽跳的模式刪除。

最後，要小心清理本身造成故障。用迴圈裡的 `DEL` 刪一百萬個鍵會反覆阻塞事件迴圈；`UNLINK` 把釋放工作交給背景執行緒，是大量刪除的正確工具。而如果你是按模式刪除，請以有界的批次加上停頓來做，因為同一時刻的大規模到期事件——一整批用相同 TTL 寫入的鍵——可能產生一次釋放記憶體的高峰，與你的即時流量爭奪資源。

## Key Takeaway

Orphaned keys are invisible until they trigger eviction of the keys you actually need, so make TTL the default, put ownership in the prefix, and audit with SCAN sampling.

## Related Concepts
- Keyspace Design: Naming, Cardinality, and the Cost of KEYS
- Choosing the Right Eviction Policy Before Memory Runs Out

## Diagram
```mermaid
flowchart TD
    A[Feature Renamed] --> B[Old Keys Orphaned]
    C[Logout Handler Broken] --> D[Session Keys No Expiry]
    E[Millisecond Timestamp] --> F[Rate Limit Key Flood]
    B --> G[Keyspace Grows]
    D --> G
    F --> G
    G --> H[Eviction Hits Real Cache]
```
