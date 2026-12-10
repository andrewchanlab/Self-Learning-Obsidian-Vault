---
title: "2026-12-07 - NestJS - Learning Point 129"
tags:
  - learning
  - nestjs
created: 2026-12-07
---

# Environment Parity: Why Dev, Test and Prod Should Feel the Same

## English

A NestJS app that works on your laptop but explodes in production is almost never a framework problem — it's an environment parity problem. The classic example: you have `synchronize: true` in your TypeORM config because it's convenient in development, and it silently alters your production schema on boot. Or you have `NODE_ENV=development` leaking into a container and turning on verbose logging that floods your collector. The framework doesn't care about these — they're configuration, and configuration is where environments drift apart.

The NestJS answer is to make configuration itself a typed, validated contract. `@nestjs/config` with a Joi or class-validator schema means the app refuses to boot if `DATABASE_URL` is missing or `PORT` isn't a number. That's a feature: a crash at startup is infinitely better than a crash at 3am when the first user hits the broken code path. The `ConfigModule.forRoot({ validate })` option is what wires this in — validation runs once, at boot, and the rest of the app can trust that the config object is well-formed.

Parity also means your test environment should exercise the same code paths as production. If you use an in-memory SQLite database for tests but PostgreSQL in production, you're not testing your queries — you're testing SQLite's interpretation of them. If you mock the database entirely, you're testing your mocks. A pragmatic middle ground is a real database (often in Docker) with the same engine and roughly the same version as production, seeded with fixtures, reset between test files. It's slower; it catches the bugs that matter.

Another parity trap is the adapter. If you develop on Express because it's the default and deploy on Fastify for performance, you will hit subtle differences — how `@Res()` behaves, how middleware ordering works, how the request object is shaped. Pick one adapter and use it everywhere, or accept that you're running two different frameworks in two environments.

Finally, parity extends to time and locale. A cron job that runs at "midnight" in your dev machine's timezone may run at a completely different hour in a UTC container. Pin `TZ` explicitly, use UTC internally, and convert only at the edges. Small disciplines like this are what make an app predictable across environments.

## 中文

一個在你筆記本上跑得好好的 NestJS app，一到 production 就爆掉，這幾乎從來不是框架的問題——而是環境對等性（environment parity）的問題。經典例子：你在 TypeORM 設定裡寫了 `synchronize: true`，因為開發時很方便，結果它在 production 開機時悄悄改動你的 schema。又或者 `NODE_ENV=development` 洩漏進 container，打開了詳盡的 logging，把你的收集器灌爆。框架並不在乎這些——它們是配置，而配置正是環境開始分歧的地方。

NestJS 的答案是：把配置本身變成型別化、經過驗證的契約。用 `@nestjs/config` 搭配 Joi 或 class-validator schema，代表當 `DATABASE_URL` 缺失、或 `PORT` 不是數字時，app 會拒絕啟動。這是好事：開機時 crash，永遠好過凌晨三點第一個用戶踩到壞掉的路徑時才 crash。`ConfigModule.forRoot({ validate })` 這個選項就是把驗證接進來的關鍵——驗證只在開機時跑一次，之後整個 app 都可以信任這個 config 物件是格式正確的。

對等性也意味著你的測試環境應該走跟 production 相同的程式路徑。如果你測試用記憶體裡的 SQLite，production 用 PostgreSQL，那你不是在測你的查詢——你是在測 SQLite 對那些查詢的詮釋。如果你完全 mock 掉資料庫，你是在測你的 mock。務實的折衷是用真的資料庫（通常跑在 Docker 裡），引擎和版本都跟 production 大致相同，預先塞好 fixtures，每個測試檔之間重置。這比較慢，但它抓得到真正重要的 bug。

另一個對等性陷阱是 adapter。如果你因為 Express 是預設值而在開發時用它，卻為了效能部署在 Fastify 上，你會撞到微妙的差異——`@Res()` 的行為、middleware 的順序、request 物件的形狀。選一個 adapter 到處都用，否則就要接受你在兩個環境裡跑著兩套不同的框架。

最後，對等性也延伸到時間和地區。一個在開發機時區「午夜」執行的 cron job，在 UTC container 裡可能跑在完全不同的時刻。明確釘死 `TZ`，內部一律用 UTC，只在邊緣轉換。這些小紀律，正是讓一個 app 在不同環境裡都可預測的關鍵。

## Key Takeaway

Environment parity is a discipline, not a framework feature: validate config at boot, use the same database engine and adapter everywhere, and pin time zones explicitly.

## Related Concepts
- Configuration Management and Environment Validation
- Environment-Aware Configuration and the Twelve-Factor Boundary

## Diagram
```mermaid
flowchart TD
    A[App Boot] --> B[ConfigModule forRoot]
    B --> C[Validate Schema]
    C --> D{Config Valid}
    D -->|No| E[Refuse To Start]
    D -->|Yes| F[Typed Config Trusted]
    F --> G[Same Code Paths Dev Test Prod]
    G --> H[Real Database Adapter Parity]
```
