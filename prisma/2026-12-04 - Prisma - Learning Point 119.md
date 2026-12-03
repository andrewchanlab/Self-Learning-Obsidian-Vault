---
title: "2026-12-04 - Prisma - Learning Point 119"
tags:
  - learning
  - prisma
created: 2026-12-04
---

# Prisma's Relation Mode: Foreign Keys in the Database or in the Client

## English

Most developers assume that when they declare a relation in Prisma, a foreign key constraint is created in the database. That is true by default for relational providers, but Prisma has a setting called `relationMode` that changes where referential integrity is enforced. Understanding it explains a class of confusing behaviour, especially on PlanetScale-style MySQL setups and on providers that restrict foreign keys.

By default, `relationMode = "foreignKeys"` means Prisma emits real `FOREIGN KEY` constraints in your migration SQL, and the database itself refuses to insert an orphaned row or delete a parent that still has children (subject to the `onDelete` / `onUpdate` referential actions you chose). This is the strongest guarantee: even a rogue script or a manual `psql` session cannot violate the relationship. You get cascade deletes for free, and the query planner can use the foreign key index.

When you set `relationMode = "prisma"`, Prisma stops emitting foreign key constraints and instead emulates referential actions in the client. Deletes and updates that would violate a relation are performed by the client in the right order, and Prisma checks for orphaned references. This exists because some databases and hosted platforms either forbid foreign keys or make them expensive — historically PlanetScale, built on Vitess, is the canonical example. It is also useful in tests where you want to reset tables quickly without constraint ordering headaches. The trade-off is real: integrity is now only as good as the code that goes through Prisma. A raw SQL insert, a background job, or another service writing to the same table can create orphans that Prisma will not see until a query fails.

There are practical consequences worth knowing. Cascade deletes become multiple statements rather than a single database-level cascade, so they can be slower and are not atomic unless wrapped in a transaction. Unique constraints are still emitted (they are indexes, not foreign keys), but the implicit ordering assumptions change. And the schema is now lying slightly about the database: the schema says `User` has many `Post`, but the database has no idea. A newcomer reading the schema and then inspecting the tables will be confused until they find the `relationMode` line.

A good rule of thumb: keep `relationMode = "foreignKeys"` unless a specific platform forces you otherwise, and if you do switch, document why in a comment near the datasource block. The database is the last line of defence for data integrity; giving that up should be a deliberate, recorded decision rather than an accidental side effect of following a tutorial for a specific host.

## 中文

多數開發者以為在 Prisma 宣告關聯時，資料庫就會建立外來鍵約束。對於關聯式 provider 這預設為真，但 Prisma 有個叫 `relationMode` 的設定，會改變參照完整性在哪裡被強制執行。理解它能解釋一整類令人困惑的行為，尤其是在 PlanetScale 這類 MySQL 設定，以及限制外來鍵的 provider 上。

預設 `relationMode = "foreignKeys"` 表示 Prisma 在遷移 SQL 中發出真正的 `FOREIGN KEY` 約束，資料庫本身會拒絕插入孤兒資料列，或拒絕刪除仍有子資料的父列（受你選的 `onDelete` / `onUpdate` 參照動作約束）。這是最強的保證：即使有惡意指令碼或手動 `psql` 連線，也無法違反關係。串聯刪除免費得來，查詢規劃器也能用上外來鍵索引。

當你設 `relationMode = "prisma"`，Prisma 不再發出外來鍵約束，改在 client 端模擬參照動作。會違反關係的刪除與更新由 client 以正確順序執行，Prisma 也會檢查孤兒參照。這存在是因為某些資料庫與託管平臺禁止外來鍵或讓它變昂貴 —— 歷史上建於 Vitess 的 PlanetScale 就是經典例子。它在測試中也很有用，因為你想快速重置資料表又不想處理約束順序的麻煩。代價是真實的：完整性現在只跟經過 Prisma 的程式碼一樣好。一條 raw SQL 插入、一個背景任務，或另一個服務寫同一張表，都能製造 Prisma 直到查詢失敗才會看到的孤兒。

有幾個實務後果值得知道。串聯刪除變成多條語句而非單一資料庫層級串聯，所以可能更慢，而且除非包在交易裡否則不具原子性。唯一約束仍會發出（它們是索引不是外來鍵），但隱含的順序假設改變了。而且 schema 現在對資料庫稍微撒了謊：schema 說 `User` 有許多 `Post`，資料庫卻毫不知情。新同事讀完 schema 再檢查資料表會困惑，直到找到那行 `relationMode`。

好的經驗法則：除非特定平臺逼你，否則保持 `relationMode = "foreignKeys"`；若真的切換，在 datasource 區塊附近用註解記錄原因。資料庫是資料完整性的最後防線；放棄它應該是刻意且被記錄的決定，而不是照著某個託管平臺的教學做而意外產生的副作用。

## Key Takeaway

relationMode decides whether referential integrity lives in the database as real foreign keys or is emulated by Prisma Client — choose deliberately, because the second option only protects writes that go through Prisma.

## Related Concepts
- Referential actions
- PlanetScale and Vitess constraints

## Diagram
```mermaid
flowchart TD
    A[Prisma relation declared] --> B[relationMode setting]
    B --> C[foreignKeys mode]
    B --> D[prisma mode]
    C --> E[Database enforces FK constraints]
    C --> F[Cascade actions in database]
    D --> G[Client emulates referential actions]
    D --> H[No FK constraints in database]
    G --> I[Orphans possible from raw writes]
```
