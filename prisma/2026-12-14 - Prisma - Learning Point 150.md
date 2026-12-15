---
title: "2026-12-14 - Prisma - Learning Point 150"
tags:
  - learning
  - prisma
created: 2026-12-14
---

# Idempotent Migrations and the Deploy That Ran Twice

## English

Prisma Migrate records which migrations have been applied in a special table (`_prisma_migrations`) inside your database. On deploy, `prisma migrate deploy` reads that table, compares it to the migration files on disk, and applies any that are missing, in order. This is a simple and robust design, and it works beautifully — until it does not, and the failure mode is almost always the same: a migration that is not idempotent, running in a context where it runs more than once, or running alongside another process that is also trying to run it.

Consider the classic race. You deploy two instances of your application simultaneously, and both run `prisma migrate deploy` on startup. Prisma Migrate takes a database-level advisory lock to serialise this, using whatever mechanism the provider offers — a PostgreSQL advisory lock, a MySQL named lock, or the SQL Server equivalent. The lock has a ten-second timeout that is not configurable: a second concurrent migrate blocks on it for up to ten seconds and then fails with a timeout error, so in most cases one process simply waits for the other. But if the advisory lock is unavailable or disabled (since Prisma 5.3 you can switch it off with PRISMA_SCHEMA_DISABLE_ADVISORY_LOCK), or if the two processes are hitting different replicas that have not yet converged, you can get two processes both deciding a migration is unapplied and both trying to apply it. The second one then fails, and your deploy is red even though the schema is fine. The fix is architectural, not syntactic: run migrations as a single dedicated step in your pipeline, before the app instances start, not as part of each instance's boot.

The second failure mode is a migration that is not safe to re-run. A migration that does `ALTER TABLE ... ADD COLUMN` will fail on the second run because the column already exists. Prisma generates migrations from schema diffs, and it does not always wrap them in `IF NOT EXISTS` guards, because in the normal case they only run once. If you find yourself in a situation where a migration might run twice — a retried CI job, a partially-applied deploy — you have two options: write the guard into the migration SQL by hand (Prisma migrations are plain SQL files you can edit), or design the migration so that re-running it is a no-op. The first is a patch; the second is a discipline.

The third, subtler failure mode is a migration that is idempotent in isolation but not in combination with data. A migration that backfills a column — `UPDATE users SET plan = 'free' WHERE plan IS NULL` — is safe to re-run only if the `WHERE` clause still selects the right rows the second time. If a later migration has already set some of those rows to `'pro'`, re-running the backfill will not touch them, which is fine. But a migration that does `UPDATE users SET counter = counter + 1` is not idempotent at all: running it twice doubles the counter. Prisma cannot tell the difference; it only knows whether the migration file has been recorded as applied.

The practical rule is to treat every migration as if it might run twice, even though Prisma's bookkeeping usually prevents that. Use `IF NOT EXISTS` and `IF EXISTS` where the database supports them, avoid unconditional `UPDATE`s that mutate state, and make backfills conditional on a predicate that is true only once. And keep migrations out of application startup — run them as a separate, single-instance step. The migration table is a good bookkeeper, but it is not a substitute for migrations that are safe by construction.

## 中文

Prisma Migrate 會把你資料庫裡一個特殊的表（`_prisma_migrations`）拿來記錄哪些遷移已經套用過。部署時，`prisma migrate deploy` 會讀這張表，跟磁碟上的遷移檔案比對，然後依序套用缺少的那些。這是個簡單又穩健的設計，運作起來非常漂亮——直到它不漂亮為止，而失敗模式幾乎總是同一個：某個遷移不是冪等的（idempotent），卻在會執行超過一次的環境裡執行，或者跟另一個也在嘗試執行它的行程同時執行。

想想經典的競態（race）。你同時部署兩個應用例項，兩個都在啟動時執行 `prisma migrate deploy`。Prisma Migrate 會取用資料庫層級的 advisory lock 來把這件事序列化，用的是各個 provider 提供的機制——PostgreSQL 的 advisory lock、MySQL 的具名鎖，或 SQL Server 的對應做法。該鎖有十秒、且不可設定的逾時：第二個同時執行的 migrate 會阻塞喺上面最多十秒，之後以逾時錯誤失敗，所以大多數情況下一個行程只是等另一個。但如果 advisory lock 不可用或被關閉（自 Prisma 5.3 起可用 PRISMA_SCHEMA_DISABLE_ADVISORY_LOCK 停用），或是兩個行程打到還沒收斂的不同 replica，你就會遇到兩個行程都判定某個遷移尚未套用、都試著套用它。第二個隨後就會失敗，於是你的部署亮紅燈，儘管 schema 其實沒問題。解法是架構層面的，不是語法層面的：把遷移當成管線裡一個專門的單一步驟，在應用例項啟動之前執行，而不是每個例項開機時各自執行。

第二種失敗模式，是某個遷移不能安全地重跑。一個執行 `ALTER TABLE ... ADD COLUMN` 的遷移，第二次執行時會失敗，因為欄位已經存在。Prisma 是從 schema 差異產生遷移的，它不一定會把它們包在 `IF NOT EXISTS` 的防護裡，因為正常情況下它們只會跑一次。如果你發現自己處於遷移可能跑兩次的情境——重試的 CI 工作、套用一半的部署——你有兩個選擇：手動把防護寫進遷移 SQL（Prisma 的遷移就是純 SQL 檔，你可以編輯），或者把遷移設計成重跑時是空操作（no-op）。前者是補丁，後者是紀律。

第三種更細微的失敗模式，是某個遷移單獨看是冪等的，但跟資料結合起來就不是。一個回填欄位的遷移——`UPDATE users SET plan = 'free' WHERE plan IS NULL`——只有在第二次執行時 `WHERE` 子句仍舊選到正確的列，才算安全。如果後續某個遷移已經把其中一些列設成 `'pro'`，重跑回填不會碰到它們，這沒問題。但一個執行 `UPDATE users SET counter = counter + 1` 的遷移，就完全不是冪等的：跑兩次計數器就加倍。Prisma 分辨不出差別；它只知道那個遷移檔案有沒有被記錄為已套用。

實務上的原則是：把每個遷移都當成可能會跑兩次，即使 Prisma 的記帳通常會阻止這件事。在資料庫支援的地方使用 `IF NOT EXISTS` 和 `IF EXISTS`，避免無條件會改變狀態的 `UPDATE`，並讓回填依賴一個只會成立一次的述詞（predicate）。還有一點：把遷移排除在應用啟動流程之外——把它當成獨立的單例項步驟來執行。遷移表是個好的記帳員，但它不能取代「從設計上就安全」的遷移。

## Key Takeaway

Prisma's migration table prevents most double-applies, but the only real defence against a deploy that runs twice is writing migrations that are safe to run twice.

## Related Concepts
- Prisma Migrate
- Idempotency

## Diagram
```mermaid
flowchart TD
    A[Deploy starts] --> B[Read migrations table]
    B --> C{Migration applied}
    C -->|yes| D[Skip migration]
    C -->|no| E[Try apply migration]
    E --> F[Acquire lock]
    F --> G{Lock held}
    G -->|yes| H[Wait then retry]
    G -->|no| I[Apply and record]
    H --> C
    D --> J[Deploy done]
    I --> J
```
