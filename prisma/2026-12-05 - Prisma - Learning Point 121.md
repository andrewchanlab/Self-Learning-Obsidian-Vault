---
title: "2026-12-05 - Prisma - Learning Point 121"
tags:
  - learning
  - prisma
created: 2026-12-05
---

# The Query You Did Not Write: Prisma's Implicit Selects and What They Cost

## English

When you call `prisma.user.findUnique({ where: { id } })` without a `select` or `include`, Prisma does not magically know which columns you want — it fetches every scalar field declared on the model. That is a real SQL statement with a real column list, generated from your schema at compile time. The client does not stream columns lazily or defer them; the row arrives in memory fully populated, and the TypeScript type you get back reflects exactly that. Understanding this default is the difference between a query that returns 4 KB per row and one that returns 40 KB per row because someone added a `bio TEXT` column six months ago.

The subtlety is that the default is *schema-driven*, not *usage-driven*. If your model has twelve fields and a particular endpoint only needs `id` and `email`, the other ten still travel over the wire unless you say otherwise. On a single row this is invisible. On a `findMany` that returns 5,000 rows joined to two relations, it becomes the dominant cost of the request — not because the query is slow, but because the payload is fat. This is the over-fetching trap, and it is easy to fall into precisely because Prisma makes the default feel ergonomic.

The countermeasure is not to `select` everywhere reflexively — that produces brittle code where adding a field to a DTO requires touching every call site. A better habit is to notice where the default matters: list endpoints, endpoints behind a mobile client on a slow network, and anything returning rows with large text or JSON columns. For those, an explicit `select` is a form of documentation: it says 'this endpoint depends on these fields', and a schema change that removes one will fail loudly at the type level rather than silently at runtime.

There is also a shape consideration. `select` and `include` are mutually exclusive at the same level in Prisma — you cannot mix them on one relation branch — which forces you to decide whether you are describing a *projection* (select) or an *augmentation* (include). The mental model that helps: `select` replaces the default shape, `include` adds to it. Once you internalise that, the choice stops feeling arbitrary.

Finally, remember that the generated SQL is inspectable. Turning on query logging shows you the exact column list Prisma emitted, and comparing it against what your handler actually reads is a five-minute audit that regularly finds dead weight. The ORM will not do this audit for you; it will happily fetch columns nobody has read since the last refactor.

## 中文

當你呼叫 `prisma.user.findUnique({ where: { id } })` 而沒有加 `select` 或 `include` 時，Prisma 並不是魔法般地知道你想要的欄位——它會抓取模型上宣告的每一個純量欄位。那是一條真實的 SQL 語句，帶著真實的欄位清單，在編譯期由你的 schema 產生。Client 不會延遲串流欄位，也不會推遲載入；整列資料會完整地進入記憶體，而你拿回的 TypeScript 型別正好反映這件事。理解這個預設行為，就是「每列回傳 4 KB」與「每列回傳 40 KB」之間的差別——後者往往是因為六個月前有人加了個 `bio TEXT` 欄位。

微妙之處在於：這個預設是「由 schema 驅動」，而不是「由使用情況驅動」。如果你的模型有十二個欄位，而某個端點只需要 `id` 和 `email`，其餘十個欄位仍然會經過網路，除非你明講不要。單列查詢時這完全看不出來。但當一個 `findMany` 回傳五千列、又 join 了兩個關聯時，它就成為請求的主要成本——不是因為查詢慢，而是因為 payload 太肥。這就是過度抓取的陷阱，而它之所以容易踩，正是因為 Prisma 讓預設行為感覺很順手。

對策不是反射性地到處加 `select`——那會產生脆弱的程式碼，每次 DTO 加欄位就得改遍所有呼叫點。更好的習慣是：辨認出預設行為真正有影響的地方——列表端點、手機客戶端在慢網路後面的端點、以及任何會回傳大段文字或 JSON 欄位的資料列。對這些地方，明確的 `select` 是一種文件：它宣告「這個端點依賴這些欄位」，而日後 schema 若移除其中一個，會在型別層面大聲失敗，而不是在執行期悄悄出錯。

還有一個形狀上的考量。在同一層級，`select` 和 `include` 在 Prisma 中是互斥的——你不能在同一條關聯分支上混用——這逼你決定自己是在描述一個「投影」（select）還是一個「增補」（include）。有幫助的心智模型是：`select` 取代預設形狀，`include` 在預設形狀上追加。一旦內化這點，選擇就不再顯得任意。

最後，記得產生的 SQL 是可檢視的。打開查詢日誌，你就能看到 Prisma 實際發出的欄位清單；把它跟你的處理函式真正讀取的欄位對照，是五分鐘的稽核，而且經常能找到多餘的重量。ORM 不會幫你做這個稽核；它會很樂意抓取自上次重構以來就沒有人讀過的欄位。

## Key Takeaway

Prisma's default fetch is schema-shaped, not usage-shaped — every scalar field on the model travels unless you say otherwise, so audit the fat endpoints rather than reflexively selecting everywhere.

## Related Concepts
- Over-fetching and payload size
- select vs include semantics

## Diagram
```mermaid
flowchart TD
    A[Call prisma user findUnique] --> B{Select or include given}
    B -->|no| C[Prisma reads model schema]
    C --> D[Generates SQL with all scalar columns]
    D --> E[Row fully loaded in memory]
    E --> F[Type reflects every field]
    B -->|yes| G[Generates SQL with chosen fields]
    G --> H[Lean payload returned]
```
