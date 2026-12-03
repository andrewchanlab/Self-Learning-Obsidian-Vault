---
title: "2026-11-28 - Redis - Learning Point 99"
tags:
  - learning
  - redis
created: 2026-11-28
---

# The Empty-Key Rule and the Cost of a Key That Holds Nothing

## English

Redis has a rule that surprises almost everyone the first time they hit it: a key is deleted the moment its last element is removed. If you RPOP the final item from a list, or HDEL the last field from a hash, or ZREM the last member from a sorted set, the key itself vanishes. There is no such thing as an empty list in Redis. This is a deliberate design choice — an empty container would still need a key entry, an object header, and an entry in the main dictionary, so the server would be paying memory for a data structure that answers every query with nothing. Deleting it eagerly keeps memory proportional to actual content.

The practical consequence is that EXISTS, EXISTS, and TYPE all behave differently from what a programmer trained on arrays and dictionaries might expect. `EXISTS mylist` returns 0 after the last pop, not 1. `LLEN mylist` returns 0 for a key that no longer exists, which is convenient, but `TYPE mylist` returns `none` rather than `list`. Any code that branches on TYPE — a cleanup job, an admin UI, a migration script — must treat `none` as the normal end state of a drained collection rather than as an error. Code that assumes the key persists will silently take the wrong branch.

There is a second, subtler consequence involving TTLs. When a collection key is deleted because it became empty, its expiration is gone with it. If you later recreate the key by pushing a new element, it comes back with no TTL at all — it is now a persistent key that will never expire. This is a classic source of slow memory leaks: a queue that drains every night and refills every morning accumulates keys that were created fresh each morning, each one persistent, none of them ever cleaned up by the TTL you thought you set. The fix is to re-apply EXPIRE (or use commands that set the TTL at creation) whenever you recreate a collection key.

Races make this sharper. Consider a worker that does `RPOP queue` and, when it gets nil, deletes a bookkeeping key. Between the nil and the delete, a producer may have pushed a new element, recreating the queue. The worker's delete then destroys live data. The safe pattern is to make the check-and-delete atomic — a small Lua script, or a transaction — or to accept that empty-key deletion is a normal event and design bookkeeping that tolerates it. Many teams avoid the problem entirely by never relying on key existence as a signal; they track queue depth with a counter that they increment on push and decrement on pop.

Finally, note that this rule is what makes `DEL` on a nonexistent key return 0 rather than an error, and it is why `SCAN` never yields empty collections. It also means that a monitoring dashboard counting keys is counting non-empty structures, so a sudden drop in DBSIZE may mean your consumers caught up, not that data was lost. Reading the keyspace as a picture of content rather than of intent is the correct mental model.

## 中文

Redis 有一條規則，幾乎每個人都會在第一次撞上時感到意外：當一個鍵的最後一個元素被移除，這個鍵本身就會被刪除。如果你用 RPOP 拿走列表的最後一項、用 HDEL 刪掉雜湊的最後一個欄位、或用 ZREM 移除有序集合的最後一個成員，鍵就會消失。Redis 裡不存在「空列表」這回事。這是刻意的設計選擇——一個空容器仍然需要鍵項、物件標頭，以及主字典裡的一條記錄，等於伺服器為一個對所有查詢都答「沒有」的資料結構付記憶體。及早刪除可讓記憶體與實際內容成正比。

實際後果是，EXISTS、TYPE 的行為與習慣了陣列和字典的程式設計師所預期不同。`EXISTS mylist` 在最後一次 pop 之後回傳 0，而不是 1。`LLEN mylist` 對已不存在的鍵回傳 0，這很方便，但 `TYPE mylist` 回傳 `none` 而不是 `list`。任何依 TYPE 分支的程式碼——清理工作、管理介面、遷移指令碼——都必須把 `none` 視為集合被抽乾後的正常終態，而不是錯誤。假設鍵會持續存在的程式碼，會默默走錯分支。

還有更微妙的第二個後果，與 TTL 有關。當集合鍵因為變空而被刪除時，它的到期時間也一併消失。若你之後 push 新元素重建該鍵，它回來時完全沒有 TTL——變成一個永遠不會到期的持久鍵。這是經典的慢性記憶體洩漏來源：一個每晚抽乾、每早重新注滿的佇列，會累積每天早上重新建立、個個持久、沒有一個被你以為設好的 TTL 清理掉的鍵。解法是每次重建集合鍵時重新套用 EXPIRE，或使用在建立時就設定 TTL 的指令。

競爭條件令問題更尖銳。設想一個 worker 執行 `RPOP queue`，拿到 nil 後去刪一個記帳用的鍵。在 nil 與刪除之間，生產者可能 push 了新元素，重建了佇列。worker 的刪除就毀掉了活的資料。安全做法是把「檢查再刪除」變成原子操作——一小段 Lua 指令碼或一個事務——或者接受空鍵刪除是正常事件，並設計出能容忍它的記帳方式。許多團隊乾脆完全不依賴鍵是否存在作為訊號；他們用一個 push 時加一、pop 時減一的計數器來追蹤佇列深度。

最後要留意，正是這條規則令 `DEL` 對不存在的鍵回傳 0 而非報錯，也令 `SCAN` 永遠不會吐出空集合。它還意味著監控儀錶板所數的鍵，數的是非空結構，所以 DBSIZE 突然下跌可能代表消費者追上了，而不是資料遺失。把鍵空間讀成內容的寫照、而非意圖的寫照，才是正確的心智模型。

## Key Takeaway

Redis deletes a collection key the instant it becomes empty, so key existence means non-emptiness, TTLs vanish with the key, and code must treat `none` as a normal state.

## Related Concepts
- Automatic expiration
- Data modeling with collections

## Diagram
```mermaid
flowchart TD
    A[Push elements] --> B[Key exists with TTL]
    B --> C[Remove last element]
    C --> D{Collection empty}
    D -->|yes| E[Key deleted with TTL]
    D -->|no| B
    E --> F[Push new element]
    F --> G[Key recreated no TTL]
    G --> H[Persistent key memory leak]
```
