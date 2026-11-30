---
title: "2026-12-01 - NestJS - Learning Point 100"
tags:
  - learning
  - nestjs
created: 2026-12-01
---

# Optimistic vs Pessimistic Locking: Handling Concurrent Writes to the Same Row

## English

Two users open the same record, both edit it, both save. Whoever writes last silently wins, and the first user's changes vanish. This is the lost update problem, and it is invisible in testing because tests rarely run two requests at exactly the same moment. NestJS does not solve it for you; the framework's job is routing and wiring, and concurrency control lives in your data layer and your domain logic.

Optimistic locking assumes conflicts are rare and detects them rather than preventing them. The usual implementation is a version column: every update reads the current version, writes the new value with `version = version + 1`, and includes `WHERE version = <the version it read>` in the update. If the row was changed in between, zero rows match, and your code treats that as a conflict, typically by throwing a 409 Conflict and asking the client to reload. TypeORM exposes this with its `@VersionColumn()` decorator, and Prisma can model it with an integer field plus a where clause on that field. The cost is a retry or a user-visible error; the benefit is no locks held and no throughput collapse under contention.

Pessimistic locking assumes conflicts are likely and prevents them by making others wait. You take a row-level lock inside a transaction with something like `SELECT ... FOR UPDATE`, do the work, then commit, releasing the lock. Anyone else trying to lock the same row blocks until you finish. This is correct and simple to reason about, but it serialises access to that row, and if your transaction also does something slow like calling an external API, you hold the lock for the duration and can stall unrelated requests.

Choosing between them is a question about contention and cost. A counter incremented thousands of times per second will thrash under optimistic retries and can deadlock under pessimistic locks; the right answer there is often to avoid the shared row entirely with an atomic increment statement or a queue. A document edited by a human every few minutes is a perfect fit for optimistic locking, because conflicts are rare and a 409 with a friendly message is a fine user experience.

A subtlety worth knowing: even a read-modify-write in application code can lose updates if the database's isolation level allows it. Understanding what your database actually guarantees, rather than assuming, is part of the job. And whatever you choose, make the conflict path a real, tested flow in your NestJS exception handling, not an afterthought.

## 中文

兩位使用者開啟同一筆記錄、都編輯、都儲存。後寫的人默默勝出，第一位使用者的修改憑空消失。這就是遺失更新（lost update）問題，而且在測試中幾乎看不出來，因為測試很少讓兩個請求在同一瞬間執行。NestJS 不會替你解決它；框架的職責是路由與接線，併發控制活在資料層和你的領域邏輯裡。

樂觀鎖（optimistic locking）假設衝突罕見，因此偵測衝突而不是阻止衝突。常見實作是版本欄位：每次更新讀出當前版本，寫入新值並讓 `version = version + 1`，同時在更新語句加上 `WHERE version = <讀到的版本>`。如果期間資料列被改過，就沒有任何一列符合，你的程式碼把它當成衝突，通常丟擲 409 Conflict 並請客戶端重新載入。TypeORM 用 `@VersionColumn()` 裝飾器提供這個能力，Prisma 則可用整數欄位加上針對該欄位的 where 條件來建模。代價是重試或使用者可見的錯誤；好處是不持有鎖，在高度競爭下吞吐量不會崩掉。

悲觀鎖（pessimistic locking）假設衝突很可能發生，因此讓其他人等待來阻止衝突。你在交易中用類似 `SELECT ... FOR UPDATE` 取得資料列層級的鎖，做完事再 commit 釋放。其他人想鎖同一列就會阻塞到你完成。這正確且容易推理，但它把對該列的存取序列化；如果你的交易還做了緩慢的事（例如呼叫外部 API），你就會長時間持鎖，拖住無關的請求。

如何取捨，是關於競爭程度與成本的問題。每秒被遞增上千次的計數器，在樂觀重試下會劇烈震盪，在悲觀鎖下可能死鎖；那裡的正確答案往往是乾脆避開共用資料列，改用原子遞增語句或佇列。每隔幾分鐘才被人編輯一次的檔案，則是樂觀鎖的完美場景，因為衝突罕見，而一個帶友善訊息的 409 是很不錯的使用者體驗。

一個值得知道的細節：即使是在應用程式碼裡做「讀—改—寫」，只要資料庫的隔離層級允許，仍可能遺失更新。弄清楚你的資料庫實際保證什麼，而不是憑假設，本身就是工作的一部分。而且不論你選哪一種，都要把衝突路徑當成 NestJS 例外處理中真正存在、有測試的流程，而不是事後補丁。

## Key Takeaway

Pick optimistic locking when conflicts are rare and a retry or 409 is acceptable, pessimistic locking when they are common, and never let a read-modify-write run without deciding which one you are relying on.

## Related Concepts
- Isolation levels
- Lost update problem

## Diagram
```mermaid
flowchart TD
    A[User loads record with version] --> B[User edits and submits]
    B --> C[Update with version check]
    C --> D{Row matched}
    D -->|Yes| E[Version incremented save succeeds]
    D -->|No| F[Conflict detected 409]
    F --> G[Client reloads record]
    G --> B
    E --> H[Done]
```
