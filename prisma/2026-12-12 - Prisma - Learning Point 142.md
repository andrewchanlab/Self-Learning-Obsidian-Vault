---
title: "2026-12-12 - Prisma - Learning Point 142"
tags:
  - learning
  - prisma
created: 2026-12-12
---

# The `distinct` Keyword and the Difference Between Deduplicating Rows and Deduplicating Values

## English

Prisma's `distinct` option looks like a small convenience, but it hides a real semantic fork: are you asking the database to collapse rows, or are you asking the client to throw away duplicates after they arrive? In Prisma, `distinct` is applied in the query layer — the generated SQL fetches rows and then deduplicates them, which means the rows you never see were still read from disk, still travelled over the wire, and still counted against your connection's memory. A query like `prisma.order.findMany({ distinct: ['customerId'] })` does not mean "give me one order per customer chosen by the database"; it means "give me every order and then keep the first one you saw per customer." Which order survives is not guaranteed unless you also supply an `orderBy`, and the choice of surviving row is made in JavaScript, not in SQL.

The honest SQL equivalent of what most people want is `SELECT DISTINCT ON (customer_id) ...` in PostgreSQL or a `GROUP BY` with an aggregate. Those are set operations the planner can optimise, often by walking an index and skipping ahead. Prisma's `distinct` has no such benefit: the planner sees an ordinary `SELECT` with no `DISTINCT` clause, so it happily returns ten thousand rows, and the client filters them down to three. That is a classic case of an ORM feature that reads like SQL but does not behave like it.

A second trap is that `distinct` interacts with `select` and `include` in ways that surprise people. If you select only `{ customerId: true }` and ask for `distinct: ['customerId']`, you get exactly what you asked for and it is cheap. If you `include` a relation, the relation's rows come back as nested arrays, and `distinct` does not deduplicate inside those arrays — it only deduplicates the top-level rows. So `distinct` is not a general-purpose "make this result set unique" tool; it is a top-level row filter applied after the fetch.

The practical rule is: if you genuinely want one row per group and you care about which row, express that intent explicitly. Either use `orderBy` plus `distinct` and accept that the survivor is chosen client-side, or drop to a `groupBy` / raw query where the database does the work and the planner can help. If you only need the set of distinct values (not rows), `groupBy` with `_count` or a raw `SELECT DISTINCT` is usually both clearer and faster. Treat `distinct` as a convenience for small result sets, not as a substitute for set semantics.

Finally, watch the interaction with pagination. `skip` and `take` are applied to the rows the database returns, before or after `distinct` depending on the generated query — which means `take: 10` with `distinct` can return fewer than ten rows, because duplicates were removed after the limit was applied. That is the kind of bug that only shows up in production with real data. If you need "ten distinct customers," you need a query whose limit applies to distinct groups, which means SQL, not the client.

## 中文

Prisma 的 `distinct` 選項睇落好似一個細細嘅方便功能，但佢背後藏住一個真正嘅語意分岔：你究竟係叫資料庫合併行，抑或係叫客戶端喺啲行返到嚟之後丟走重複？喺 Prisma 入面，`distinct` 係喺查詢層套用嘅——生成嘅 SQL 會攞曬啲行返嚟，然後喺客戶端去重，即係話你見唔到嘅嗰啲行，一樣讀過 disk、一樣經網路傳過嚟、一樣計落你條連線嘅記憶體度。好似 `prisma.order.findMany({ distinct: ['customerId'] })` 咁，佢唔係話「由資料庫揀每個客戶一張訂單畀我」，而係話「畀曬所有訂單我，然後每個客戶保留你第一眼見到嗰張」。邊張訂單留低，除非你同時加 `orderBy`，否則並無保證，而且呢個取捨係喺 JavaScript 度做，唔係喺 SQL 度做。

大部分人真正想要嘅嘢，老實對應嘅 SQL 係 PostgreSQL 嘅 `SELECT DISTINCT ON (customer_id) ...`，或者配埋 aggregate 嘅 `GROUP BY`。呢啲係查詢規劃器可以最佳化嘅集合運算，好多時靠行 index 再跳住跳住就搞定。Prisma 嘅 `distinct` 冇呢個好處：規劃器見到嘅係一條普通 `SELECT`，冇 `DISTINCT` 子句，所以佢好開心咁回你一萬行，再由客戶端篩剩三行。呢個就係典型嘅「ORM 功能讀起上嚟好似 SQL，但行為完全唔似 SQL」。

第二個陷阱係 `distinct` 同 `select`、`include` 嘅互動，往往令人意外。如果你只 select `{ customerId: true }` 再要 `distinct: ['customerId']`，你得到嘅正正就係你想要嘅嘢，而且好便宜。但如果你 `include` 一個關聯，關聯嘅行會以巢狀陣列返嚟，而 `distinct` 唔會喺嗰啲陣列入面去重——佢只會對最頂層嘅行去重。所以 `distinct` 唔係一個通用嘅「令呢個結果集唯一」嘅工具；佢係一個喺攞完資料之後套用嘅頂層行過濾器。

實用嘅法則係：如果你真係想每個組別一行，而且你在意邊一行留低，就要明確表達呢個意圖。一係用 `orderBy` 加 `distinct`，並接受留低邊行係客戶端揀嘅；一係退返去用 `groupBy` 或者 raw query，等資料庫做嘢，等規劃器幫到手。如果你只需要一組唔同嘅值（而唔係行），`groupBy` 配 `_count` 或者 raw `SELECT DISTINCT` 通常既清晰又更快。將 `distinct` 當成細結果集嘅方便工具就好，唔好當佢係集合語意嘅替代品。

最後，要留意佢同分頁嘅互動。`skip` 同 `take` 係套用喺資料庫返嚟嘅行上面，至於係喺 `distinct` 之前定之後，就要睇生成嘅查詢——即係話 `take: 10` 配 `distinct` 可能返少過十行，因為重複係喺 limit 套用之後先移除。呢種 bug 通常要喺生產環境、有真實資料先會浮現。如果你要嘅係「十個唔同嘅客戶」，你就需要一條 limit 套用喺唔同組別上面嘅查詢，亦即係要寫 SQL，而唔係靠客戶端。

## Key Takeaway

Prisma's `distinct` deduplicates rows on the client after fetching, so it saves you keystrokes but not database work — use `groupBy` or raw SQL when you actually want set semantics.

## Related Concepts
- Query planning
- groupBy aggregation

## Diagram
```mermaid
flowchart TD
    A[Prisma query with distinct] --> B[Generated SQL plain SELECT]
    B --> C[Database planner returns all rows]
    C --> D[All rows read from disk]
    D --> E[All rows sent over wire]
    E --> F[Client deduplicates in JavaScript]
    F --> G[First seen row per key kept]
    G --> H[Unordered unless orderBy given]
```
