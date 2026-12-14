---
title: "2026-12-12 - Prisma - Learning Point 143"
tags:
  - learning
  - prisma
created: 2026-12-12
---

# Optimistic Locking With a Version Column: Making Concurrent Updates Fail Loudly Instead of Silently

## English

Most web applications have a class of bug that never shows up in tests: two requests read the same row, both modify it, and the second write silently overwrites the first. This is the lost update problem, and it is not a Prisma bug — it is a consequence of read-modify-write being three separate operations with no guarantee that nothing happened in between. Prisma gives you the tools to detect it, but it does not detect it for you by default. The pattern that catches it is optimistic locking: you add an integer column (commonly called `version`) to the model, and every update includes the version you read as part of the `where` clause.

The mechanism is simple once you see it. You read a row and remember its `version`, say 3. When you write back, you issue `prisma.document.update({ where: { id, version: 3 }, data: { title: 'new', version: { increment: 1 } } })`. If nobody else touched the row, the `where` matches, the write succeeds, and the version becomes 4. If somebody else updated it first, the version is now 4, the `where` matches nothing, and Prisma throws a `P2025` error ("record to update not found"). That error is not a failure of your system — it is the system telling you, correctly, that you were about to clobber someone's work. You then re-read and retry, or surface a conflict to the user.

The subtle part is that `P2025` is overloaded. Prisma uses the same error code for "the row genuinely does not exist" and "the row exists but the version did not match." If you want to distinguish those cases — and you usually do, because one is a 404 and the other is a 409 Conflict — you need a follow-up read: query the row by `id` alone, and if it exists, you know the version mismatched. That extra query is cheap and only runs on the error path. Alternatively, some teams check `updateMany` and inspect `count`, which returns 0 instead of throwing — but then you lose the distinction between "no row" and "stale version" unless you also read.

Optimistic locking is not free. It requires a schema change (the version column), a discipline in every update path (include the version in `where`), and a retry or conflict-handling strategy. It also interacts badly with bulk operations: `updateMany` with a version filter can succeed for some rows and fail for others, and the return value is just a count, so you cannot tell which rows lost the race. For those cases, either split into individual updates or accept that bulk writes are last-write-wins. The trade-off is worth it for any data where two users can plausibly edit the same record — documents, profiles, inventory counts — and unnecessary for append-only logs where nobody updates anything.

Compare this to pessimistic locking, where you `SELECT ... FOR UPDATE` and hold a row lock for the duration of a transaction. That is stronger but it requires an interactive transaction, it holds database resources, and it can deadlock. Optimistic locking trades a small chance of retry for zero lock contention, which is why it scales better under read-heavy workloads. Prisma supports both, but only optimistic locking is expressible purely in the schema and the `where` clause; pessimistic locking requires `$transaction` and often raw SQL. For most application code, the version-column pattern is the right default.

## 中文

大部分網頁應用都有一類永遠唔會喺測試度浮現嘅 bug：兩個請求讀同一行、兩個都改佢，然後第二個寫入靜靜雞蓋過咗第一個。呢個就係 lost update 問題，佢唔係 Prisma 嘅 bug——佢係「讀—改—寫」本身係三個獨立操作、中間冇任何保證所造成嘅後果。Prisma 畀你工具去偵測佢，但預設唔會幫你偵測。捉到佢嘅模式叫樂觀鎖（optimistic locking）：你喺 model 加一個整數欄（通常叫 `version`），然後每次更新都將你讀到嘅版本號放入 `where` 子句。

個機制一睇就明。你讀一行，記住佢嘅 `version`，譬如 3。寫返去嗰陣，你發出 `prisma.document.update({ where: { id, version: 3 }, data: { title: 'new', version: { increment: 1 } } })`。如果冇人鬱過呢行，`where` 就對得上，寫入成功，版本變成 4。如果第二個人搶先更新咗，版本已經係 4，`where` 對唔上任何行，Prisma 就會拋 `P2025` 錯誤（「record to update not found」）。呢個錯誤唔係你係統嘅失敗——佢係系統正確咁話你知：你差啲就蓋過咗人哋嘅成果。你之後可以重新讀取再試，或者向使用者顯示衝突。

微妙嘅地方係 `P2025` 係 overloaded 嘅。Prisma 用同一個錯誤碼表示「行真係唔存在」同「行存在但版本對唔上」。如果你想區分呢兩個情況——你通常都想，因為一個係 404、另一個係 409 Conflict——你需要補一個讀取：只用 `id` 查返嗰行，如果佢存在，你就知係版本唔啱。呢個額外查詢好便宜，而且只會喺錯誤路徑先跑。另一個做法係用 `updateMany` 再睇 `count`，佢會回 0 而唔係拋錯——但咁你就分唔清「冇呢行」同「版本過期」，除非你另外再讀。

樂觀鎖唔係免費嘅。佢要改 schema（加 version 欄）、要每條更新路徑都守紀律（將版本放入 `where`）、要有一套重試或者衝突處理策略。佢同批次操作亦唔夾：`updateMany` 配版本過濾，可能部分行成功、部分行失敗，而回傳值只係一個數字，你根本唔知邊啲行輸咗場比賽。遇到呢啲情況，一係拆做逐行更新，一係接受批次寫入係 last-write-wins。對於任何兩個使用者都有可能同時編輯同一筆記錄嘅資料——檔案、個人檔案、庫存數量——呢個取捨係值得嘅；對於冇人會更新任何嘢嘅 append-only log 就唔需要。

同悲觀鎖（pessimistic locking）比較：悲觀鎖係你 `SELECT ... FOR UPDATE`，喺成個交易期間揸住行鎖。佢更強，但要開互動式交易、要揸住資料庫資源、仲可能死鎖。樂觀鎖用一個細細嘅重試機會，換嚟零鎖競爭，所以喺讀多寫少嘅負載下擴充套件得更好。Prisma 兩者都支援，但只有樂觀鎖可以純粹用 schema 同 `where` 子句表達；悲觀鎖就要 `$transaction`，好多時仲要 raw SQL。對大部分應用程式碼嚟講，版本欄模式係啱嘅預設做法。

## Key Takeaway

A version column in the `where` clause turns silent overwrites into loud `P2025` errors — at the cost of a retry path and a follow-up read to distinguish 404 from 409.

## Related Concepts
- Lost update problem
- Interactive transactions

## Diagram
```mermaid
flowchart TD
    A[Read row and remember version] --> B[Issue update with id and version in where]
    B --> C{Where matches}
    C -->|yes| D[Write succeeds version increments]
    C -->|no| E[Prisma throws P2025]
    E --> F[Follow up read by id alone]
    F --> G{Row exists}
    G -->|yes| H[Version mismatch so return 409 Conflict]
    G -->|no| I[Row missing so return 404]
```
