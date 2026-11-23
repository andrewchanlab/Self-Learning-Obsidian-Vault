---
title: "2026-11-21 - NestJS - Learning Point 82"
tags:
  - learning
  - nestjs
created: 2026-11-21
---

# Seeding and Fixtures: Getting a Database Into a Known State

## English

Every application eventually needs data to work with. In development you want a few users, some products, maybe an admin account. In tests you need a clean, predictable dataset that each test can rely on. In staging you may want realistic volumes to catch performance issues. Seeding is the practice of populating a database with initial or fixture data programmatically, and doing it well is the difference between a project that is pleasant to work on and one where every developer invents their own ad-hoc SQL.

In NestJS, seeds are usually standalone scripts or small commands that boot a `NestApplicationContext` (the container without an HTTP server), grab the repository or Prisma client from the container, and write rows. Booting the context rather than the full app means you get dependency injection, configuration and database connections for free, without opening a port. The Nest CLI can run these scripts, or you can wire them into `package.json` scripts. The key architectural point is that the seed code lives inside the same module graph as the rest of the app, so it uses the same entities, the same validation and the same configuration — not a separate parallel world.

There are two broad styles. Idempotent seeds check whether data already exists before inserting, so running the seed twice is harmless. This is what you want for reference data like countries, currencies or role definitions that must exist in every environment. Reset-and-load seeds wipe the relevant tables and insert a known set — this is what you want for development fixtures and test databases, where determinism matters more than preservation. Mixing the two in one script is a common source of bugs; keep them separate and name them clearly.

For tests, seeding interacts with transactions. A common pattern is to wrap each test in a transaction that is rolled back at the end, so the database returns to its pre-test state without a full reseed. Another pattern is to truncate tables between tests and re-run a lightweight seed. Both have trade-offs: transactions are faster but can hide bugs that only appear on commit, while truncation is slower but closer to production behaviour. Choose deliberately and document the choice.

A final consideration is versioning and reproducibility. Seed data is code, and it should live in version control alongside migrations. If a schema migration changes a column, the seed must change with it, and a test that runs migrations then seeds then asserts is the only way to be confident the two stay in sync. Treated this way, seeding stops being a throwaway script and becomes part of the contract that says: here is what a valid database looks like at this point in the project's history.

## 中文

每個應用程式遲早都需要資料才能運作。開發時你想要幾個使用者、一些產品，也許一個管理員帳號。測試時你需要乾淨、可預測的資料集，讓每個測試都能依賴。預備環境也許需要接近真實的資料量，才能抓到效能問題。種子資料（seeding）就是用程式方式把初始資料或測試資料灌進資料庫的做法，而做得好不好，決定了一個專案是好上手，還是每個開發者都自己發明臨時 SQL。

在 NestJS 裡，種子通常是獨立的腳本或小指令，它啟動一個 `NestApplicationContext`（沒有 HTTP 伺服器的容器），從容器取出 repository 或 Prisma client，然後寫入資料列。啟動 context 而不是完整應用程式，代表你免費獲得依賴注入、設定和資料庫連線，卻不用開埠。Nest CLI 可以跑這些腳本，或者你也可以掛進 `package.json` 的 scripts。關鍵的架構重點是：種子程式碼活在和應用程式其餘部分相同的模組圖裡，所以它用的是同一批實體、同一套驗證、同一份設定——不是另一個平行世界。

大致有兩種風格。冪等種子會先檢查資料是否已存在再插入，所以跑兩次也無害。這是你會想要用於參考資料的類型，例如國家、幣別或角色定義，這些在每個環境都必須存在。重置並載入的種子會清空相關資料表再插入一組已知資料——這是開發用 fixture 和測試資料庫會想要的，因為那裡「確定性」比「保留資料」重要。把兩者混在同一個腳本裡是常見的 bug 來源；請分開，並清楚命名。

對測試來說，種子會和交易互動。常見模式是把每個測試包在一個最後會回滾的交易裡，讓資料庫回到測試前的狀態，不必重新播種。另一種模式是在測試之間清空資料表、再跑一次輕量種子。兩者各有取捨：交易較快，但可能掩蓋只在 commit 時才出現的 bug；清空較慢，但更接近正式行為。請刻意選擇，並把選擇記錄下來。

最後一個考量是版本控制與可重現性。種子資料就是程式碼，應該和遷移（migration）一起放在版本控制裡。如果某個 schema 遷移改了欄位，種子就必須跟著改，而「跑遷移、再播種、再斷言」的測試，是唯一能確保兩者同步的方法。這樣看待，種子就不再是隨手丟棄的腳本，而是契約的一部分，宣告：在這個專案的這個時間點，一個有效的資料庫長什麼樣子。

## Key Takeaway

Treat seed data as versioned code that boots the NestJS container without a server, keeping fixtures in sync with migrations and giving tests a deterministic starting state.

## Related Concepts
- NestApplicationContext
- Database migrations

## Diagram
```mermaid
flowchart TD
    A[Seed Script] --> B[Boot NestApplicationContext]
    B --> C[Resolve Repository or Prisma Client]
    C --> D{Seed Style}
    D --> E[Idempotent Seed]
    D --> F[Reset and Load Seed]
    E --> G[Check Exists Then Insert]
    F --> H[Wipe Tables Then Insert]
    G --> I[Known Database State]
    H --> I
```
