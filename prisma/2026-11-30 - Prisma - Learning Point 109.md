---
title: "2026-11-30 - Prisma - Learning Point 109"
tags:
  - learning
  - prisma
created: 2026-11-30
---

# The Prisma Schema Is Not a Migration History: Reconstructing Intent from a Diff

## English

A Prisma schema file describes the state you want the database to be in right now; it says almost nothing about how it got there. Migration folders, by contrast, are an append-only log of every step taken. This split is healthy, but it means the schema alone cannot answer questions like "was this column ever nullable, and did any code depend on that?" The migration history can. When you review a schema change, you are really reviewing two documents at once: the desired end state and the sequence of statements that will move production from the old state to the new one.

A concrete example: suppose a model gains a required `email String` field. The schema diff looks tiny, but on a table with a million rows the generated migration may fail outright because existing rows have no value to put there. The correct sequence is usually three migrations spread over time: add the column as optional, backfill it in application code or with a data migration, then tighten it to required. Each step is a separate, deployable unit. The schema file only ever shows the final shape, so the intermediate states live entirely in the migration log.

This is why teams read migrations, not just schemas, during code review. A schema diff tells you where you are going; a migration diff tells you how bumpy the ride will be. Tools like `prisma migrate diff` can compare two schema states and emit the SQL that would reconcile them, which is useful for spotting destructive operations such as dropped columns or narrowed types before they reach a real database.

A useful mental model: the schema is a snapshot, migrations are a film reel. If you only ever look at the snapshot, you cannot tell whether the character walked calmly into the room or smashed through the wall. Both facts matter when the room is a production table with live traffic.

Practically, keep migrations small and frequent. A migration that does one thing is easy to reason about, easy to roll forward, and easy to explain six months later. A migration that renames three columns, adds an index and changes a default all at once is a small puzzle you must solve under pressure at 2 a.m.

## 中文

Prisma schema 檔案描述的是你「現在」想讓資料庫處於甚麼狀態，它幾乎不說明資料庫是怎麼走到這一步的。相對地，migration 資料夾是一份只增不減的日誌，記錄了每一步走過的路。這種分工本身很健康，但這意味著單看 schema 無法回答「這個欄位以前是不是可為 null？當時有沒有程式依賴這一點？」這類問題，而 migration 歷史可以。當你審閱一個 schema 改動時，你其實同時在審閱兩份文件：想要的終點狀態，以及把生產環境由舊狀態搬到新狀態的那一串語句。

舉個具體例子：假設某個 model 新增了一個必填的 `email String` 欄位。schema 的差異看起來很小，但在一個有幾百萬行的表上，生成的 migration 可能直接失敗，因為既有資料列沒有值可以填進去。正確的做法通常是分三次 migration、橫跨一段時間：先把欄位加成可選、用應用程式碼或資料遷移回填、最後才收緊為必填。每一步都是獨立、可部署的單位。schema 檔案永遠只顯示最終形狀，所以那些中間狀態完全只存在於 migration 日誌裡。

這就是為甚麼團隊在 code review 時讀的是 migration，而不只是 schema。schema 差異告訴你要去哪裡；migration 差異告訴你這趟路有多顛簸。像 `prisma migrate diff` 這類工具可以比較兩個 schema 狀態，並輸出用來調和兩者的 SQL，這在真實資料庫之前找出破壞性操作（例如刪除欄位或收窄型別）時很有用。

一個好用的心智模型：schema 是一張快照，migration 是一卷膠卷。如果你只看快照，就分不出角色是平靜地走進房間，還是撞破牆壁衝進來。當那個房間是一個有即時流量的生產表時，兩件事都同樣重要。

實務上，讓 migration 保持小而頻繁。一次只做一件事的 migration 容易推理、容易向前修復、半年後也容易解釋。一個同時改名三個欄位、加索引又改預設值的 migration，就是一個你要在凌晨兩點、壓力之下解開的小謎題。

## Key Takeaway

The schema shows the destination and migrations show the journey; review both, because destructive steps hide in the history, not the snapshot.

## Related Concepts
- Schema evolution without downtime
- Migration review practices

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema Desired State] --> B[Schema Diff Looks Small]
    B --> C[Generated Migration SQL]
    C --> D[Existing Rows Have No Value]
    D --> E[Migration Fails On Large Table]
    E --> F[Add Column As Optional]
    F --> G[Backfill Data]
    G --> H[Tighten To Required]
```
