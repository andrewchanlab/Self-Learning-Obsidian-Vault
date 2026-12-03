---
title: "2026-12-04 - Redis - Learning Point 114"
tags:
  - learning
  - redis
created: 2026-12-04
---

# The Danger of Using KEYS in Production: Why It Freezes the Server

## English

Imagine you are at a library with millions of books and you ask the librarian to find every book whose title contains the word 'cat'. The librarian must walk every single shelf, one book at a time, before answering. In Redis, the KEYS command does exactly this: it scans every key in the current database to match a glob-style pattern, and because Redis executes commands one at a time on a single thread, nothing else can run while KEYS is working. On a database with a few million keys, a single KEYS * call can block the server for hundreds of milliseconds or even seconds — every other client waits, timeouts fire, and your application appears to hang.

The reason is structural. Redis has no secondary index over key names; the keyspace is a hash table, and a pattern match cannot use the hash function because the pattern is not an exact key. So the server iterates the entire hash table, checking each key against the pattern. The cost is O(N) in the total number of keys, not in the number of matches. Even if only three keys match, the server still walks all of them.

SCAN is the safe alternative, but it is not a drop-in replacement. SCAN returns a cursor and a small batch of keys per call, and you must call it repeatedly until the cursor returns to zero. It guarantees that keys present for the entire iteration are returned at least once, but it may return duplicates, and keys added or removed during the scan may or may not appear. You must therefore deduplicate results on the client side if duplicates matter.

The MATCH option on SCAN still filters on the server, but only within the batch being returned, so the blocking cost per call is bounded. COUNT controls roughly how much work each call does — a larger COUNT means fewer round trips but longer individual calls. A common production pattern is to run SCAN in a loop with a modest COUNT (for example 100 to 1000) and a small sleep between iterations, so the event loop gets a chance to serve other clients.

If you find yourself needing to search by value or by attribute rather than by key name, that is a signal that your data model is fighting the tool. Options include maintaining your own index sets (for example a set of IDs per category), using the RediSearch module for real secondary indexes, or moving that query to a database designed for it. Treat KEYS as a debugging tool for development, never as a production query.

## 中文

想像你身處一間有幾百萬本書的圖書館，你要求圖書館員找出所有書名含有「cat」的書。圖書館員必須逐個書架、逐本書走一遍，才能回答你。在 Redis 裡，KEYS 指令做的就是這件事：它會掃描目前資料庫中的每一個鍵，去比對一個 glob 風格的字串模式；而因為 Redis 是單執行緒、一次只執行一條指令，KEYS 工作期間其他指令完全無法執行。在一個有幾百萬個鍵的資料庫上，單單一次 KEYS * 就可能阻塞伺服器幾百毫秒甚至幾秒——所有其他客戶端都在等，逾時相繼觸發，你的應用程式看起來就像卡死了。

原因是結構性的。Redis 對鍵名沒有二級索引；鍵空間是一個雜湊表，而模式比對無法使用雜湊函式，因為模式不是一個確切的鍵。所以伺服器只能逐一走訪整個雜湊表，把每個鍵拿來跟模式比對。成本是 O(N)，N 是鍵的總數，而不是符合的數量。即使只有三個鍵符合，伺服器仍然要走遍全部鍵。

SCAN 是安全的替代方案，但它不是可以直接替換的。SCAN 會回傳一個遊標和一小批鍵，你必須反覆呼叫，直到遊標回到零。它保證在整個走訪期間一直存在的鍵至少會被回傳一次，但可能會回傳重複的鍵，而且在掃描期間新增或刪除的鍵可能出現也可能不出現。因此如果重複會造成問題，你必須在客戶端做去重。

SCAN 的 MATCH 選項仍然在伺服器端過濾，但只在該次回傳的那一批裡過濾，所以每次呼叫的阻塞成本是有上限的。COUNT 大致控制每次呼叫要做多少工作——COUNT 越大，往返次數越少，但單次呼叫越久。常見的生產做法是用一個不大的 COUNT（例如 100 到 1000）在迴圈裡跑 SCAN，並在每次迭代之間短暫休眠，讓事件迴圈有機會服務其他客戶端。

如果你發現自己需要按值或按屬性搜尋，而不是按鍵名搜尋，這是一個訊號：你的資料模型正在跟工具對抗。選項包括自己維護索引集合（例如每個分類一個 ID 集合）、使用 RediSearch 模組做真正的二級索引，或把該查詢搬到為此設計的資料庫。把 KEYS 當作開發時的除錯工具，永遠不要當作生產查詢。

## Key Takeaway

KEYS is O(N) over the entire keyspace and blocks the single-threaded event loop; use SCAN with a bounded COUNT and handle duplicates on the client side.

## Related Concepts
- SCAN cursor iteration
- Command complexity (Big-O)

## Diagram
```mermaid
flowchart TD
    A[Client sends KEYS pattern] --> B[Redis single thread]
    B --> C[Iterate entire hash table]
    C --> D[Check each key against pattern]
    D --> E[Cost is O of N keys]
    E --> F[Server blocked for all clients]
    F --> G[Timeouts and app hangs]
    G --> H[Use SCAN cursor instead]
```
