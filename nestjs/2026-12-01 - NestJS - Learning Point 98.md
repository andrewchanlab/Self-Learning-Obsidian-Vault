---
title: "2026-12-01 - NestJS - Learning Point 98"
tags:
  - learning
  - nestjs
created: 2026-12-01
---

# Database Transactions and Unit of Work: Making Multi-Step Writes Atomic

## English

A single write to a database is easy to reason about, but most real operations touch several tables at once: debit one account and credit another, insert an order and decrement stock, create a user and assign default roles. A transaction is the database's promise that a group of statements either all succeed or all disappear, and in NestJS the interesting question is where that boundary lives in your code. The framework gives you no transaction primitive of its own; it only gives you providers, and the transaction scope must be threaded through them deliberately.

The most common pattern with TypeORM is to inject a DataSource and run the whole operation inside its transaction callback, then hand the transactional EntityManager down to the services that need it. The trap is that services usually inject their own repositories at construction time, and those repositories are bound to the default, non-transactional connection. If you call them from inside a transaction, their writes commit independently and you get partial updates that look fine until something fails halfway. The fix is to design services so the manager or repository can be passed in as an argument, not baked into the constructor.

With Prisma the shape is similar but expressed differently: you pass an interactive transaction callback and use the `tx` client it provides instead of the global one. Again, any repository that reaches for the global client escapes the transaction. Some teams solve this with AsyncLocalStorage, storing the current transactional client in request-scoped context so injected repositories automatically pick it up. That is elegant but hides control flow, so weigh it against explicit parameter passing.

The unit-of-work idea generalises this: instead of scattering commits through your code, you collect changes and flush them together at a well-defined boundary, usually the end of a use case. NestJS's request pipeline is a natural place to define that boundary, because a request is a unit of work in the business sense. The important discipline is that the transaction should wrap the smallest correct unit, not the whole request including slow external calls, since holding a database transaction open while waiting on a third-party API is how you exhaust a connection pool.

Finally, remember that transactions do not compose across services. Once you call another microservice or publish to a message broker, you are outside the database's guarantees, and you need the outbox pattern or a saga instead. Knowing exactly where your atomic boundary ends is the real skill.

## 中文

單次寫入資料庫很容易理解，但現實中大多數操作會同時觸及好幾張表：一邊扣款一邊入帳、插入訂單同時扣減庫存、建立使用者同時指派預設角色。交易（transaction）就是資料庫的承諾：一組語句要麼全部成功，要麼全部消失。在 NestJS 裡，真正有趣的問題是：這條界線應該落在程式碼的哪一層？框架本身沒有提供交易原語，它只給你 provider，而交易範圍必須刻意地貫穿這些 provider。

用 TypeORM 時最常見的做法是注入 DataSource，把整個操作包在它的交易回呼裡，再把交易性的 EntityManager 傳給需要它的 service。陷阱在於：service 通常在建構時就注入了自己的 repository，而那些 repository 綁定的是預設的、非交易的連線。如果你在交易裡呼叫它們，它們的寫入會獨立提交，於是出現「看起來沒事、一出錯就留下半套資料」的部分更新。解法是讓 service 的設計允許把 manager 或 repository 當參數傳入，而不是寫死在建構子裡。

用 Prisma 時形狀類似但表達不同：你傳入互動式交易的回呼，並使用它提供的 `tx` client，而不是全域 client。同樣地，任何伸手去拿全域 client 的 repository 都會逃出交易。有些團隊用 AsyncLocalStorage 解決：把當前的交易 client 存進請求範圍的上下文，讓注入的 repository 自動取用。這很優雅，但會隱藏控制流，要與明確的參數傳遞權衡。

「工作單元」（unit of work）把這個想法一般化：與其把 commit 散落在各處，不如收集變更，在一個明確定義的邊界一次 flush，通常是一個 use case 的結尾。NestJS 的請求管線是定義這個邊界的好地方，因為一個請求在業務意義上就是一個工作單元。重要的紀律是：交易應該包住最小正確單位，而不是整個請求（包含緩慢的外部呼叫）；一邊等第三方 API 一邊開著資料庫交易，正是把連線池耗盡的方式。

最後要記住：交易無法跨服務組合。一旦你呼叫另一個微服務或發佈到訊息代理，你就離開了資料庫的保證範圍，需要改用 outbox 模式或 saga。清楚知道你的原子邊界在哪裡結束，才是真正的功力。

## Key Takeaway

Transactions only protect what runs inside them, so design services to accept a transactional manager explicitly and keep the boundary as small as the business operation requires.

## Related Concepts
- Repository pattern
- Outbox pattern

## Diagram
```mermaid
flowchart TD
    A[HTTP Request] --> B[Start Transaction]
    B --> C[Pass Transactional Manager]
    C --> D[Service Uses Passed Manager]
    D --> E{All Steps Succeed}
    E -->|yes| F[Commit]
    E -->|no| G[Rollback]
    F --> H[Response Sent]
    G --> H
```
