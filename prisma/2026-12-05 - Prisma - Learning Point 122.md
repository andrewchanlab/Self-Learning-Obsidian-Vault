---
title: "2026-12-05 - Prisma - Learning Point 122"
tags:
  - learning
  - prisma
created: 2026-12-05
---

# When the Schema Is Right but the Query Is Wrong: Reading Prisma Errors as Diagnostics

## English

Prisma errors are frequently read as annoyances to be caught and re-thrown, but they are one of the richest diagnostic surfaces the library offers. Take `P2002`, the unique constraint violation. The moment you see it, you know three things: a `UNIQUE` index exists, the write reached the database, and the value collided with an existing row. That is not noise — it is a precise statement about the state of your data at a specific instant. The error object even carries the `target` field naming which columns collided, which is exactly the information a well-designed API needs to return a useful 409 response.

Contrast that with `P2025`, 'record not found'. This one is subtler than it looks. It appears when an `update`, `delete`, or `connect` operation expects a row that does not exist. In a `connect` inside a nested write, it usually means the foreign key you supplied points at nothing — a data integrity problem upstream, not a bug in the write itself. In an `update`, it usually means the row was deleted between your read and your write, which is a concurrency signal. Same error code, two entirely different root causes, and the fix in each case lives in a different layer of your application.

The `P1xxx` family is where the interesting operational information lives. `P1001` means the database is unreachable — a network or firewall problem, not a query problem. `P1008` means the operation timed out, which tells you the query ran but exceeded a deadline, so the fix is usually an index or a smaller batch, not a retry. `P1017` means the server closed the connection, often a pool exhaustion symptom. Reading these codes as a taxonomy rather than as undifferentiated 'database went wrong' is the difference between a five-minute fix and an hour of guessing.

There is also a class of error Prisma deliberately does *not* raise: a `findUnique` that matches nothing returns `null`, not an exception. That asymmetry is intentional and worth internalising — reads return absence, writes raise. Code that treats both the same way tends to either swallow real write failures or throw on perfectly normal empty reads. The shape of the API is telling you something about how it expects you to handle each case.

A practical habit: log the full error object, not just `error.message`. The `code`, `meta`, and `clientVersion` fields together give you enough to reproduce and diagnose. And when you catch a Prisma error, resist the urge to wrap it in a generic `Error('something went wrong')` — you are throwing away the diagnostic information that made the error useful in the first place.

## 中文

Prisma 的錯誤經常被當成「要捕捉再重新丟擲」的麻煩事，但其實它是這個函式庫提供的最豐富的診斷介面之一。以 `P2002` 唯一約束違反為例。你一看到它，就知道三件事：存在一個 `UNIQUE` 索引、這次寫入確實到達了資料庫、而且值跟既有資料列撞了。這不是噪音——這是關於你資料在某一瞬間狀態的精確陳述。錯誤物件甚至帶著 `target` 欄位，指出是哪幾個欄位撞了，而這正是一個設計良好的 API 要回傳有用 409 回應時所需要的資訊。

對比之下，`P2025`「找不到記錄」比看起來更微妙。它出現在 `update`、`delete` 或 `connect` 操作預期某一列存在、但它不存在時。在巢狀寫入裡的 `connect`，它通常表示你提供的外來鍵指向虛空——這是上游的資料完整性問題，不是寫入本身的 bug。在 `update` 裡，它通常表示那一列在你的讀取與寫入之間被刪掉了，這是並行性的訊號。同一個錯誤碼、兩種完全不同的根因，而兩種情況的修正分別落在應用程式的不同層。

`P1xxx` 家族才是真正有趣的營運資訊所在。`P1001` 表示資料庫無法連線——是網路或防火牆問題，不是查詢問題。`P1008` 表示操作逾時，這告訴你查詢有跑但超過了期限，所以修正通常是加索引或縮小批次，而不是重試。`P1017` 表示伺服器關閉了連線，往往是連線池耗盡的症狀。把這些錯誤碼當成一份分類學來讀，而不是混成一團「資料庫出錯了」，就是五分鐘修好與猜一小時的差別。

還有一類錯誤是 Prisma 刻意「不」丟擲的：`findUnique` 沒找到任何東西時回傳 `null`，而不是例外。這個不對稱是刻意的，值得內化——讀取回傳「不存在」，寫入則丟擲例外。把兩者一視同仁的程式碼，往往要嘛吞掉真正的寫入失敗，要嘛對完全正常的空讀取拋錯。API 的形狀本身就在告訴你，它期待你怎麼處理每一種情況。

一個實用習慣：記錄完整的錯誤物件，而不只是 `error.message`。`code`、`meta` 和 `clientVersion` 三個欄位加起來，就足以讓你重現與診斷。而當你捕捉到 Prisma 錯誤時，忍住把它包成通用 `Error('something went wrong')` 的衝動——你正在丟棄讓這個錯誤有用的診斷資訊。

## Key Takeaway

Prisma error codes are a diagnostic taxonomy, not noise — P2002 and P2025 look similar but point at entirely different layers, and reading them as such turns debugging into diagnosis.

## Related Concepts
- Prisma error code taxonomy
- Read vs write error asymmetry

## Diagram
```mermaid
flowchart TD
    A[Prisma Error Raised] --> B{Error Code}
    B --> C[P2002 Unique Violation]
    B --> D[P2025 Record Not Found]
    B --> E[P1xxx Operational]
    C --> F[Target Columns Collide Return 409]
    D --> G{Operation Context}
    G --> H[Connect Means Bad Foreign Key]
    G --> I[Update Means Concurrency Race]
    E --> J[P1001 Network P1008 Timeout P1017 Pool]
```
