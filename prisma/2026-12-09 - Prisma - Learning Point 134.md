---
title: "2026-12-09 - Prisma - Learning Point 134"
tags:
  - learning
  - prisma
created: 2026-12-09
---

# The Cost of a Relation: What `include` Actually Asks the Database For

## English

When you write `prisma.post.findMany({ include: { author: true } })`, it reads like one operation, but it is really a request for two sets of rows that have to be matched up. The question of how Prisma fetches the related rows is one of the most consequential performance decisions in an ORM, and it is largely invisible in the code. Historically Prisma's default strategy was to issue a separate query for each relation — one for the posts, then one for the authors, then a join performed in the client. That is not the N+1 problem in its worst form (Prisma batches the second query with an `IN` clause rather than looping), but it is still two round trips and a client-side merge. The alternative is a database-side join, where the database returns posts and authors in one result set and the client splits them apart.

Why does this matter? Because the two strategies behave very differently at scale. A client-side merge means the database returns each author row once per query, and the client has to de-duplicate and stitch. If you include a relation on a list of a thousand posts, the second query might fetch a few hundred distinct authors, and the client builds the mapping in memory. That is usually fine. But if you nest includes — posts, each with comments, each with an author — you multiply the number of round trips and the amount of data crossing the wire. The database join strategy collapses this into one statement, but it can also produce a wider result set with repeated parent columns, which costs bandwidth and memory on the client side. Neither strategy is universally better; the right answer depends on the shape of the data.

Prisma has been moving toward letting you choose. The relation-joins preview feature changes the default from separate queries to database joins for relations, and it is worth understanding that this is not a free win. Joins can be slower if the database's query planner makes a poor choice, and they can interact badly with pagination: a `take: 10` on posts with a joined one-to-many relation does not mean ten rows come back, it means ten posts and however many comments those posts have. Prisma handles this by using a subquery for the limit, but the mental model still matters — you are asking for a shape, and the database has to figure out how to produce it efficiently.

The practical lesson is to think of `include` as a cost declaration, not a convenience. Before you add one, ask: how many parent rows will this return, how many children per parent on average, and how many round trips am I willing to pay? For a single record fetched by primary key, an extra query is negligible. For a list endpoint returning hundreds of rows with nested relations, the difference between strategies can be the difference between a fast page and a timeout. Tools like query logging and the database's own `EXPLAIN` output are how you find out which side of that line you are on.

Finally, remember that the shape you request is also the shape you pay for in memory. A deeply nested `include` produces deeply nested JavaScript objects, and if you are serialising them to JSON for an API response, the cost compounds. Often the cheapest fix is not a different loading strategy but a smaller request: select only the fields you need, or split the endpoint into two calls. The ORM will happily fetch a graph of objects; whether that graph is the right thing to send over the network is a design question the ORM cannot answer for you.

## 中文

當你寫 `prisma.post.findMany({ include: { author: true } })` 時，它讀起來像一個操作，但實際上它是對兩組資料列的請求，而這兩組資料列必須被匹配起來。Prisma 如何抓取關聯資料列，是 ORM 裡最具影響力的效能決策之一，而它在程式碼裡基本上是看不見的。歷史上 Prisma 的預設策略是為每個關聯發出獨立查詢——先查貼文，再查作者，然後在客戶端進行合併。這不是最糟糕形式的 N+1 問題（Prisma 會用 `IN` 子句批次處理第二條查詢，而不是迴圈），但它仍然是兩次往返加上一次客戶端合併。另一種做法是資料庫端的 join，資料庫在一個結果集裡回傳貼文與作者，客戶端再把它們拆開。

為什麼這很重要？因為這兩種策略在大規模下行為差異很大。客戶端合併意味著資料庫在每條查詢裡回傳每個作者資料列一次，客戶端必須去重並拼接。如果你對一千篇貼文的清單 include 一個關聯，第二條查詢可能會抓取幾百個不同的作者，客戶端在記憶體裡建立映射。這通常沒問題。但如果你巢狀 include——貼文，每篇有留言，每則留言有作者——你就會倍增往返次數與跨網路傳輸的資料量。資料庫 join 策略把這些壓縮成一條語句，但它也可能產生更寬的結果集，帶著重複的父資料列欄位，這在客戶端會消耗頻寬與記憶體。沒有哪種策略永遠更好；正確答案取決於資料的形狀。

Prisma 一直朝著讓你選擇的方向發展。relation-joins 預覽功能把關聯的預設從獨立查詢改成資料庫 join，而值得理解的是，這並非免費的勝利。如果資料庫的查詢規劃器做出糟糕的選擇，join 可能更慢，而且它們與分頁的互動可能很糟：對貼文加上一對多關聯做 `take: 10`，並不代表回傳十列，而是代表十篇貼文以及這些貼文的所有留言。Prisma 透過對限制使用子查詢來處理這件事，但心智模型仍然重要——你是在要求一個形狀，而資料庫必須想出如何有效率地產生它。

實用的教訓是把 `include` 想成一個成本宣告，而不是便利功能。在你加上它之前，問問：這會回傳多少父資料列、每個父資料列平均有多少子資料列、我願意付多少次往返？對用主鍵抓取的單一記錄來說，額外一條查詢微不足道。對回傳數百列並帶有巢狀關聯的清單端點來說，策略之間的差異可能就是快速頁面與逾時之間的差異。查詢日誌與資料庫本身的 `EXPLAIN` 輸出，就是你找出自己站在這條線哪一側的方法。

最後，請記住你請求的形狀也是你在記憶體裡要付費的形狀。深度巢狀的 `include` 會產生深度巢狀的 JavaScript 物件，而如果你把它們序列化成 JSON 作為 API 回應，成本會複合。通常最便宜的修正不是不同的載入策略，而是更小的請求：只選擇你需要的欄位，或把端點拆成兩次呼叫。ORM 會樂意抓取一個物件圖；那個圖是否是透過網路傳送的正確內容，是 ORM 無法替你回答的設計問題。

## Key Takeaway

`include` is a cost declaration, not a convenience: the loading strategy and the shape of the graph you ask for determine whether a list endpoint is fast or times out.

## Related Concepts
- N+1 Query Problem
- SQL Joins

## Diagram
```mermaid
flowchart TD
    A[prisma.post.findMany include author] --> B[Two sets of rows needed]
    B --> C[Separate queries strategy]
    B --> D[Database join strategy]
    C --> E[Query posts]
    C --> F[Query authors with IN clause]
    F --> G[Client side merge and dedupe]
    D --> H[One wider result set split on client]
```
