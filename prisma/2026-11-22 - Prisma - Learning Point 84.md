---
title: "2026-11-22 - Prisma - Learning Point 84"
tags:
  - learning
  - prisma
created: 2026-11-22
---

# Introspection and the Baseline: Adopting Prisma on an Existing Database

## English

Most real projects do not start with an empty database. They start with a schema someone else designed, migrations applied by another tool, and years of accumulated columns. Prisma's answer to this is `prisma db pull`, which introspects a live database and writes a `schema.prisma` that describes it — tables become models, columns become fields, foreign keys become relations, and enums become enums. It is the mirror image of `prisma migrate dev`, which goes schema-to-database; `db pull` goes database-to-schema. The generated schema is a faithful but not always beautiful description of what is there, and the first job after pulling is to read it critically rather than trust it.

Introspection has known rough edges. It maps column types to the closest Prisma scalar, which is usually right but occasionally surprising — an unsigned integer, a `citext` column, or a `numeric` with unusual precision may come back as something you want to adjust. Relation names are generated from table names and can collide or read awkwardly. `@map` and `@@map` attributes appear wherever the database name differs from the Prisma name, which is exactly the mechanism that lets you keep snake_case tables while writing camelCase fields. Anything Prisma cannot model — certain exotic types, some check constraints, triggers — is simply absent from the schema, and you must remember it exists outside the ORM's view.

Once the schema looks right, the second job is the baseline. Your existing database already has tables; Prisma's migration history is empty. If you run `prisma migrate dev` now, Prisma will try to create tables that already exist. The fix is `prisma migrate diff` to produce the SQL for the initial state, saved as a migration, followed by `prisma migrate resolve --applied <migration-name>` to tell Prisma "this migration is already reflected in the database, do not run it." From that point on, the migration history and the real database agree, and future `migrate dev` runs generate only the deltas. Skip this step and you get a permanently confused history where every deploy tries to recreate the world.

The workflow after baselining is ordinary Prisma: edit the schema, run `migrate dev`, commit the migration. But there is a subtlety about drift. Because the database was not created by Prisma, it may contain objects the schema does not describe — extra indexes, hand-added columns, views. `prisma migrate diff` and `prisma migrate status` are how you detect that the database and the schema have diverged, and `db pull` again is how you fold an intentional manual change back into the schema. The discipline is to treat the schema as the source of truth going forward, even though it was not the source of truth historically.

A practical habit for adoption: baseline first, then freeze. Do the pull, review the schema by hand, generate and resolve the baseline migration, and only then let anyone edit the schema. Trying to pull and edit simultaneously produces a schema that is half-introspected and half-intended, and no one can tell which is which. Once the baseline is in place, the project has a clean history and Prisma behaves exactly as it would on a greenfield project — which is the whole point of the exercise.

## 中文

大多數真實專案並不是從空資料庫開始。它們從別人設計好的 schema、由其他工具套用的遷移、以及多年累積下來的欄位開始。Prisma 對此的答案是 `prisma db pull`：它會 introspect（內省）一個活的資料庫，寫出一份描述它的 `schema.prisma` —— 資料表變成 model、欄位變成 field、外鍵變成關聯、enum 變成 enum。它是 `prisma migrate dev` 的鏡像：後者是 schema 到資料庫，`db pull` 則是資料庫到 schema。產生的 schema 忠實反映現況，但不一定漂亮，而 pull 完之後的第一件工作，是批判性地閱讀它，而不是盲目信任它。

內省有已知的粗糙邊角。它會把欄位型別對應到最接近的 Prisma 純量型別，通常正確但偶爾意外 —— 無號整數、`citext` 欄位、或精度特殊的 `numeric`，可能回來成你想調整的東西。關聯名稱由資料表名稱產生，可能撞名或讀起來彆扭。凡是資料庫名稱與 Prisma 名稱不同的地方，就會出現 `@map` 和 `@@map` 屬性，而這正是讓你能保留 snake_case 資料表、同時寫 camelCase 欄位的機制。任何 Prisma 無法建模的東西 —— 某些特殊型別、部分 check 約束、觸發器 —— 就單純不會出現在 schema 裡，你必須記得它們存在於 ORM 視野之外。

schema 看起來對了之後，第二件工作是建立基準（baseline）。你的既有資料庫已經有資料表，但 Prisma 的遷移歷史是空的。如果你現在跑 `prisma migrate dev`，Prisma 會嘗試建立已經存在的資料表。解法是用 `prisma migrate diff` 產生初始狀態的 SQL，存成一個遷移，再用 `prisma migrate resolve --applied <遷移名稱>` 告訴 Prisma「這個遷移已經反映在資料庫裡了，不要執行它」。從那一刻起，遷移歷史和真實資料庫就一致了，之後的 `migrate dev` 只會產生差異。跳過這一步，你就會得到一個永遠混亂的歷史，每次部署都試圖重建整個世界。

建立基準之後的流程就是一般的 Prisma：改 schema、跑 `migrate dev`、提交遷移。但有一個關於漂移（drift）的微妙之處。因為資料庫不是 Prisma 建立的，它可能含有 schema 沒描述的東西 —— 額外的索引、手動加的欄位、檢視。`prisma migrate diff` 和 `prisma migrate status` 就是你偵測資料庫與 schema 已分歧的方法，而再次 `db pull` 則是把刻意的的手動變更折回 schema 的方法。紀律在於：從今以後把 schema 當成唯一真相來源，即使它歷史上並不是。

採用的實用習慣是：先建立基準，再凍結。做 pull、人工審閱 schema、產生並 resolve 基準遷移，然後才讓任何人編輯 schema。試圖同時 pull 又編輯，會產出一份半內省、半意圖的 schema，沒有人分得清哪個是哪個。基準就位之後，專案就有乾淨的歷史，Prisma 的行為跟全新專案完全一樣 —— 而這正是整件事的目的。

## Key Takeaway

Adopting Prisma on an existing database means introspecting with db pull, reviewing the generated schema by hand, and baselining the current state with migrate resolve so history and reality agree before anyone edits the schema.

## Related Concepts
- Schema introspection
- Migration baselining and drift detection

## Diagram
```mermaid
flowchart TD
    A[Existing Database] --> B[Run prisma db pull]
    B --> C[Generated schema prisma]
    C --> D[Review and Fix Schema]
    D --> E[Run prisma migrate diff]
    E --> F[Save Initial Migration SQL]
    F --> G[Run prisma migrate resolve applied]
    G --> H[Baseline Established]
```
