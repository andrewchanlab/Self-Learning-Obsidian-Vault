---
title: "2026-11-29 - Prisma - Learning Point 107"
tags:
  - learning
  - prisma
created: 2026-11-29
---

# Referential Actions in the Schema vs the Database: Who Actually Enforces the Cascade

## English

When you write `onDelete: Cascade` on a relation in Prisma, it is tempting to think Prisma will delete the children when you delete the parent. In fact, Prisma translates that attribute into a foreign key constraint with an `ON DELETE CASCADE` clause in the migration SQL, so the *database* does the cascading — not the client. This distinction matters because the database is the only place that can guarantee the rule holds even when rows are deleted by a `psql` session, a background job using another library, or a manual `DELETE` in a migration. If you rely on Prisma to cascade in application code, you get a rule that only applies to code paths that go through Prisma.

The flip side is that referential actions only take effect if the foreign key actually exists in the database. On some databases and some schema configurations, Prisma's generated migrations create the constraint. On others, or when you have introspected an older schema without foreign keys, there is no constraint at all and the `onDelete` attribute is a no-op. This is a real footgun: your schema says `Cascade`, your code assumes `Cascade`, but the database has no opinion and orphaned rows accumulate. A quick `\d+ your_table` in `psql` tells you definitively whether the constraint is there.

There is also a semantic difference between `Restrict` and `NoAction` that Prisma exposes but rarely explains. `Restrict` prevents the delete immediately, within the statement. `NoAction` defers the check to the end of the transaction (in databases that support deferred constraints), which means the delete may succeed and a later statement in the same transaction may fail. In PostgreSQL the two behave almost identically for non-deferred constraints, but the distinction is meaningful in SQL standard terms and in databases that honour deferral. Choosing `Restrict` is the safer default when you want the rule to bite at the moment of the delete.

Another practical wrinkle: cascading deletes bypass Prisma entirely, which means Prisma's middleware, `$extends` query hooks, and audit-log logic never see the child rows being removed. If you have a `$extends` extension that writes an audit row whenever a record is deleted, a cascade will silently skip it for the children. The parent's delete goes through Prisma and is logged; the children vanish without a trace. Teams that need auditability often prefer `Restrict` plus an explicit transactional delete in application code, so every removed row passes through a code path they control.

Finally, remember that `onUpdate` exists too, and is usually `Cascade` by default in Prisma's generated migrations. That means changing a primary key value on the parent rewrites the foreign key on every child — usually fine, occasionally catastrophic if the parent is referenced by millions of rows. For most schemas the right move is to make primary keys immutable (use a `cuid()` or `uuid()` that never changes) and treat `onUpdate` as a safety net rather than a feature.

## 中文

當你在 Prisma 的關聯上寫 `onDelete: Cascade`，很容易以為 Prisma 會在你刪除父列時替你刪掉子列。事實上，Prisma 會在遷移的 SQL 裡把這個屬性翻譯成一條帶 `ON DELETE CASCADE` 子句的外鍵約束，所以真正執行連鎖刪除的是「資料庫」，不是 client。這個區別很重要，因為只有資料庫能保證規則在以下情況也成立：某個 `psql` session 直接刪資料、背景工作用別的函式庫刪資料、或有人在遷移裡手動 `DELETE`。如果你依賴 Prisma 在應用程式碼裡做連鎖刪除，你得到的規則只對「經過 Prisma」的程式路徑有效。

反過來說，referential action 只有在資料庫裡真的存在那條外鍵時才會生效。在某些資料庫、某些 schema 設定下，Prisma 產生的遷移會建立這條約束；但在其他情況，或當你 introspect 了一個沒有外鍵的舊 schema 時，根本沒有約束，`onDelete` 屬性就是空談。這是個真實的陷阱：schema 寫著 `Cascade`，程式碼假設 `Cascade`，但資料庫沒有意見，孤兒列就這樣累積起來。在 `psql` 裡跑一下 `\d+ 你的表名`，就能確定約束到底在不在。

還有一個 Prisma 有暴露卻很少解釋的語意差異：`Restrict` 和 `NoAction`。`Restrict` 會立刻阻止刪除，就在那條語句之內。`NoAction` 則把檢查延後到交易結束（在支援延遲約束的資料庫裡），也就是說刪除可能先成功，同一交易裡後面的語句才失敗。在 PostgreSQL 裡，對非延遲約束而言兩者行為幾乎一樣，但在 SQL 標準的意義上、以及在尊重延遲的資料庫裡，這個區別是有意義的。當你希望規則在刪除的那一刻就生效，`Restrict` 是比較安全的預設。

另一個實務上的細節：連鎖刪除會完全繞過 Prisma，也就是說 Prisma 的 middleware、`$extends` 的查詢鉤子、稽核日誌邏輯，都看不到子列被刪掉。如果你有一個 `$extends` 擴充會在記錄被刪除時寫一筆稽核資料，連鎖刪除會默默跳過所有子列。父列的刪除經過 Prisma 所以有記錄，子列則無聲無息地消失。需要可稽核性的團隊，往往偏好 `Restrict` 加上在應用程式碼裡明確的 transactional delete，這樣每一筆被刪的資料都會經過他們控制的程式路徑。

最後，別忘了 `onUpdate` 也存在，而且在 Prisma 產生的遷移裡預設通常是 `Cascade`。意思是：改父列的主鍵值，會改寫每一個子列的外鍵——通常沒問題，但如果父列被數百萬列引用，偶爾會是災難。對大多數 schema 而言，正確做法是讓主鍵不可變（用永遠不會變的 `cuid()` 或 `uuid()`），並把 `onUpdate` 當成安全網而不是功能。

## Key Takeaway

Referential actions are enforced by the database via foreign keys, not by Prisma — so verify the constraint exists, and remember that cascades bypass your client-side hooks entirely.

## Related Concepts
- Foreign Key Constraints
- Referential Integrity

## Diagram
```mermaid
flowchart TD
    A[Prisma schema onDelete Cascade] --> B[Prisma migration SQL]
    B --> C[Foreign key constraint with ON DELETE CASCADE]
    C --> D[Database enforces cascade]
    D --> E[Deletes via psql or other libs also cascade]
    C --> F[No constraint means onDelete is noop]
    F --> G[Orphaned rows accumulate]
    E --> H[Check constraint with psql d plus]
```
