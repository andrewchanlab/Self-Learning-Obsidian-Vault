---
title: "2026-12-13 - Prisma - Learning Point 146"
tags:
  - learning
  - prisma
created: 2026-12-13
---

# Prisma's `$transaction` Isolation Levels: What Each One Actually Prevents

## English

Prisma's `$transaction` accepts an `isolationLevel` option, and the values map to the SQL standard levels: `ReadUncommitted`, `ReadCommitted`, `RepeatableRead`, `Snapshot`, and `Serializable`. But the names are misleading, because what each level actually prevents depends entirely on the database engine. Postgres does not implement `ReadUncommitted` as a distinct level — it silently promotes it to `ReadCommitted`. MySQL's default is `RepeatableRead`, while Postgres's default is `ReadCommitted`. And the set of levels a given connector can actually request is narrower than the list of names: Prisma's own support matrix has SQLite and CockroachDB supporting only `Serializable`, and `Snapshot` supported only by SQL Server — so requesting `Snapshot` on Postgres is not a level Postgres understands. If you set `isolationLevel: 'RepeatableRead'` and assume it means the same thing everywhere, you will be wrong.

The concrete anomalies are worth naming. A dirty read is seeing data another transaction wrote but has not committed — only possible if `ReadUncommitted` actually works. A non-repeatable read is reading the same row twice in one transaction and getting different values, because another transaction committed in between — prevented by `RepeatableRead` and above. A phantom read is running the same query twice and getting different sets of rows — prevented by `Serializable` (and, in Postgres, by `RepeatableRead` too, which uses snapshot isolation). A lost update is two transactions reading the same value, both modifying it, and one overwriting the other — prevented by `Serializable` or by explicit row locking (`SELECT ... FOR UPDATE`).

Postgres's implementation is worth understanding because it is what most Prisma users are running. `ReadCommitted` is the default: each statement sees a fresh snapshot, so a `SELECT` followed by an `UPDATE` in the same transaction can see different data. `RepeatableRead` in Postgres is actually snapshot isolation — the whole transaction sees one snapshot from its first statement, so a row another transaction commits later stays invisible to you for the rest of the transaction. The exception is when you try to *write* such a row: Postgres raises a serialization failure rather than letting you overwrite the other transaction's value. `Serializable` goes further, implementing Serializable Snapshot Isolation (SSI) with predicate locking on top, so concurrent transactions that would produce a non-serialisable result get one of them aborted with a serialization error. Your application must retry on that error — Prisma surfaces it as `P2034`, and without retry logic, a `Serializable` transaction is not reliable under contention.

A practical rule of thumb: use the default level unless you can name the anomaly you are protecting against. If you are doing read-modify-write on a counter or an inventory count, either use `Serializable` with retry logic, or use an atomic `UPDATE ... SET count = count + 1` (which Prisma exposes through `increment`). If you are checking-then-inserting ("does this user already exist?"), a unique constraint plus catching the duplicate-key error is usually simpler and more reliable than `Serializable`. Isolation levels are a toolbox, not a knob to crank up.

The `isolationLevel` option works on both forms of `$transaction` — the interactive callback form and the batch/sequential form `$transaction([...])`, where it is the second argument. It also requires the connector to support it: Prisma validates the requested level against the provider and throws if you ask for one the database does not offer. And crucially, isolation is about visibility of other transactions' work, not about locking your own rows against other readers; for that, you need explicit `SELECT ... FOR UPDATE`, which Prisma does not expose as a first-class API and must be done via `$queryRaw`.

## 中文

Prisma 嘅 `$transaction` 接受一個 `isolationLevel` 選項，啲值對應 SQL 標準嘅隔離級別：`ReadUncommitted`、`ReadCommitted`、`RepeatableRead`、`Snapshot` 同 `Serializable`。但啲名有誤導性，因為每個級別實際防止咩異常，完全取決於資料庫引擎。Postgres 唔會將 `ReadUncommitted` 實作做獨立級別——佢會靜靜雞提升做 `ReadCommitted`。MySQL 預設係 `RepeatableRead`，而 Postgres 預設係 `ReadCommitted`。而且每個 connector 真正支援嘅級別集，比個名單窄得多：Prisma 自己嘅支援矩陣入面，SQLite 同 CockroachDB 只支援 `Serializable`，`Snapshot` 就只有 SQL Server 支援——所以喺 Postgres 度要求 `Snapshot` 根本唔係 Postgres 識得嘅級別。如果你設咗 `isolationLevel: 'RepeatableRead'` 就當佢度度都一樣意思，你就會錯。

啲具體異常值得命名。Dirty read 係見到另一個交易寫咗但未 commit 嘅資料——只有 `ReadUncommitted` 真正生效時才可能。Non-repeatable read 係喺同一個交易入面讀同一行兩次，攞到唔同嘅值，因為中間有另一個交易 commit 咗——由 `RepeatableRead` 或以上防止。Phantom read 係跑同一條查詢兩次，攞到唔同嘅行集合——由 `Serializable` 防止（而喺 Postgres，`RepeatableRead` 都用 snapshot isolation 防止咗）。Lost update 係兩個交易讀同一個值，兩個都改，其中一個覆蓋咗另一個——由 `Serializable` 或者明確嘅行鎖（`SELECT ... FOR UPDATE`）防止。

Postgres 嘅實作值得了解，因為大部分 Prisma 用戶都係跑佢。`ReadCommitted` 係預設：每條語句見到新鮮嘅 snapshot，所以同一個交易入面 `SELECT` 之後再 `UPDATE` 可以見到唔同嘅資料。Postgres 嘅 `RepeatableRead` 實際上係 snapshot isolation——整個交易由第一條語句開始見到同一個 snapshot，所以其他交易之後先 commit 嘅一行，對你嚟講喺成個交易入面都係隱形嘅。例外係你去**寫**嗰一行：Postgres 會拋 serialization failure，而唔係容許你覆蓋另一個交易嘅值。`Serializable` 再行前一步，用 Serializable Snapshot Isolation（SSI）喺上面加 predicate locking，所以並發交易如果會產生唔可序列化嘅結果，其中一個會被中止並報 serialization error。你嘅應用必須喺嗰個錯誤上重試——Prisma 會以 `P2034` 呈現，冇重試邏輯嘅話，`Serializable` 交易喺高競爭下並唔可靠。

實用嘅經驗法則：用預設級別，除非你能講出你防緊邊個異常。如果你做緊計數器或者庫存數量嘅 read-modify-write，要麼用 `Serializable` 加重試邏輯，要麼用原子嘅 `UPDATE ... SET count = count + 1`（Prisma 透過 `increment` 提供）。如果你做緊 check-then-insert（「呢個用戶係咪已經存在？」），一個 unique constraint 加捕捉 duplicate-key 錯誤通常比 `Serializable` 更簡單更可靠。隔離級別係一盒工具，唔係一個越大越好嘅旋鈕。

`isolationLevel` 選項喺 `$transaction` 嘅兩種形式都用到——互動式 callback 形式，同批量／順序形式 `$transaction([...])`（喺後者佢係第二個參數）。佢亦要求 connector 支援：Prisma 會對 provider 驗證你要求嘅級別，如果你要求資料庫冇提供嘅級別就會拋錯。而關鍵係，隔離係關於其他交易工作嘅可見性，唔係關於將你自己嘅行鎖住唔畀其他讀者讀；要做到後者，你需要明確嘅 `SELECT ... FOR UPDATE`，Prisma 冇將佢作為一等 API 暴露，必須透過 `$queryRaw` 做。

## Key Takeaway

Isolation level names are misleading across engines — Postgres promotes ReadUncommitted to ReadCommitted and implements RepeatableRead as snapshot isolation — so pick the level by naming the anomaly you are actually preventing, and always add retry logic for serialization failures (P2034).

## Related Concepts
- Prisma's `$transaction` API
- Optimistic Concurrency and Conditional Writes

## Diagram
```mermaid
flowchart TD
    A[Prisma transaction isolationLevel] --> B[ReadUncommitted]
    A --> C[ReadCommitted]
    A --> D[RepeatableRead]
    A --> E[Snapshot]
    A --> F[Serializable]
    B --> G[Engine maps to real level]
    C --> G
    D --> G
    E --> G
    F --> G
    G --> H[Anomalies prevented vary]
```
