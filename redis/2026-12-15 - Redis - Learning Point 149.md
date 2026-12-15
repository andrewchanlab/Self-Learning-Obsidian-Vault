---
title: "2026-12-15 - Redis - Learning Point 149"
tags:
  - learning
  - redis
created: 2026-12-15
---

# Redis in Tests: Making Integration Tests Fast, Isolated, and Honest

## English

A test suite that talks to a real Redis is more useful than one that mocks it, because the interesting bugs live in TTL semantics, encoding conversions, and command edge cases — none of which a mock reproduces. The cost is isolation: tests running in parallel against one shared instance will see each other's keys, and a test that flushes the database can wipe a neighbour's fixtures mid-run. The usual fix is a dedicated database number per test worker, or a key prefix per test, or a disposable container per suite. Database numbers are cheap but not free: they share one memory budget and one eviction policy, so a memory-heavy test in database 3 can evict keys belonging to database 4.

Fake Redis implementations that behave like an in-process server are a middle ground. They are fast and need no container runtime, but they implement a subset of the command set and often skip the awkward parts: blocking commands, keyspace notifications, and the exact reply types of commands like ZADD with the GT option. A test that passes against a fake and fails in production is a test that taught you nothing. If you use one, keep a smaller suite that runs against real Redis in CI so the gap gets noticed.

Time is the hardest thing to control. TTL behaviour is central to Redis usage, and sleeping in tests is both slow and flaky. The practical options are to use short TTLs (tens of milliseconds) and poll with a deadline rather than a fixed sleep, or to inject a clock abstraction into the code that computes expiry timestamps. Note that Redis itself has no way to fast-forward its own clock, so any test asserting 'the key is gone after the TTL' is inherently timing-dependent.

State hygiene matters as much as isolation. Tests should clean up the keys they create rather than calling FLUSHDB, because a full flush hides bugs where a key was left behind with the wrong value — the next test would have noticed. Cleaning up specific keys with DEL or UNLINK keeps failures local and makes the suite order-independent, which is the property that lets you parallelize it safely.

Finally, test the failure paths deliberately. Point a client at a closed port to confirm your code degrades instead of hanging; configure a tiny maxmemory with an eviction policy to confirm your code handles a missing key that used to be there; and use CLIENT PAUSE or a blocking command to confirm your timeouts fire. Those are the tests that catch the incidents.

## 中文

一個連到真實 Redis 的測試套件，比用 mock 的更有價值，因為真正有趣的 bug 住在 TTL 語意、編碼轉換和命令邊界情況裡——這些 mock 一個都重現不了。代價是隔離：平行執行、共用同一個例項的測試會看到彼此的鍵，而一個會清空資料庫的測試，可能在執行途中抹掉鄰居的測試資料。常見的解法是每個測試工作者一個專屬資料庫編號、每個測試一個鍵字首，或每個套件一個用完即丟的容器。資料庫編號便宜但並非免費：它們共用同一份記憶體預算和同一個淘汰策略，所以資料庫 3 裡一個吃記憶體的測試，可能淘汰掉資料庫 4 的鍵。

行為像行程內伺服器的假 Redis 實作是一種折衷。它們很快、不需要容器執行環境，但它們只實作命令集的子集，而且常跳過尷尬的部分：阻塞命令、鍵空間通知，以及像帶 GT 選項的 ZADD 這類命令的確切回覆型別。一個在假實作上透過、在生產環境失敗的測試，什麼都沒教你。如果你用它，就在 CI 裡保留一個較小的、跑真實 Redis 的套件，讓落差被注意到。

時間是最難控制的東西。TTL 行為是 Redis 使用的核心，而在測試裡 sleep 既慢又不穩定。實際可行的選項有兩個：用很短的 TTL（數十毫秒）並以帶截止時間的輪詢取代固定 sleep，或是在計算過期時間戳的程式碼裡注入時鐘抽象。要注意 Redis 本身沒有辦法快轉自己的時鐘，所以任何斷言「TTL 之後鍵就消失了」的測試，本質上都依賴時間。

狀態衛生和隔離一樣重要。測試應該清掉自己建立的鍵，而不是呼叫 FLUSHDB，因為整庫清空會掩蓋「某個鍵被留了下來且值不對」的 bug——下一個測試本來會發現它。用 DEL 或 UNLINK 清理特定鍵，能讓失敗留在區域性，並讓套件與執行順序無關，而這正是能安全平行化的性質。

最後，刻意測試失敗路徑。把客戶端指向一個關閉的埠，確認你的程式碼是降級而不是卡住；設定一個很小的 maxmemory 加上淘汰策略，確認你的程式碼能處理「原本存在、現在不見了」的鍵；用 CLIENT PAUSE 或阻塞命令，確認你的逾時真的會觸發。這些才是能抓住事故的測試。

## Key Takeaway

Test against real Redis where it counts, isolate with per-worker namespaces rather than FLUSHDB, replace sleeps with polling or an injected clock, and deliberately exercise timeout and eviction paths.

## Related Concepts
- Test isolation strategies
- TTL semantics and clock control

## Diagram
```mermaid
flowchart TD
    A[Test Suite Needs Redis] --> B[Real Redis Instance]
    A --> C[Fake In Process Server]
    B --> D[Isolation Problem]
    D --> E[Per Worker Database]
    D --> F[Per Test Key Prefix]
    D --> G[Container Per Suite]
    B --> H[TTL Timing Control]
    C --> I[Subset and Reply Gaps]
    I --> J[Run Small Real Suite in CI]
```
