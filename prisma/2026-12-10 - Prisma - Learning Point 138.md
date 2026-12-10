---
title: "2026-12-10 - Prisma - Learning Point 138"
tags:
  - learning
  - prisma
created: 2026-12-10
---

# The Schema as a Map of Trust: Where Prisma Ends and Your Database Begins

## English

Every ORM sits on a trust boundary: on one side is your application, where Prisma's types and validation live; on the other is the database, where constraints, triggers and permissions actually enforce reality. Understanding where this boundary sits is what separates people who trust their schema from people who trust their tests. Prisma's type safety is a compile-time promise about the shape of your data — it says nothing about whether the row exists, whether a concurrent transaction is about to change it, or whether the value your app computed is within a range the database will accept.

Consider a `String` field in your schema. Prisma will happily accept a 10,000-character string if you pass one, because the schema does not declare a length. The database, however, may reject it if the column is `VARCHAR(255)`. Prisma will surface the resulting error, but the type system said nothing. Similarly, a `CHECK` constraint on the database — say, `price >= 0` — is invisible to Prisma's types. Your code can construct a `create` with a negative price, and the type checker will approve; only the database will refuse. This is not a Prisma flaw; it is the nature of any ORM that generates types from a schema file rather than from the live database.

The practical consequence is that the schema file is a description of intent, not a guarantee of enforcement. To close the gap you have three tools: constraints on the database itself (unique indexes, foreign keys, `CHECK`s, `NOT NULL`), validation in your application layer (Zod, custom validators) before Prisma is called, and tests that exercise the real database so that constraint violations surface in CI rather than in production. Each layer catches a different class of error.

There is also a permissions dimension. Prisma connects as a database user, and that user's grants are the ultimate boundary. If the user has `INSERT` on a table, Prisma will insert; if it lacks `DELETE`, no amount of application code will make a delete succeed. Reading your schema alongside the database user's grants is a useful review exercise — it tells you what the application can actually do, not what it appears to do.

Finally, remember that the database may hold state your schema does not describe: triggers that mutate rows, generated columns, materialised views, or rows written by other services. Prisma reads what it can see, but the schema file is a partial map. Treating it as a complete contract is the source of a whole class of bugs — the ones where the types were right and the data was wrong.

## 中文

每個 ORM 都位於一條信任邊界上：一邊是你的應用程式，Prisma 的型別與驗證住在那裡；另一邊是資料庫，約束、觸發器和許可權才真正在強制現實。理解這條邊界在哪裡，正是「信任 schema 的人」與「信任測試的人」之間的分野。Prisma 的型別安全是對資料形狀的編譯期承諾——它對那一列是否存在、是否有並行交易即將改變它、或你的應用程式算出的值是否落在資料庫接受的範圍內，一概不談。

想想 schema 裡的一個 `String` 欄位。Prisma 會欣然接受你傳入的一萬字元字串，因為 schema 沒有宣告長度。但如果該欄位是 `VARCHAR(255)`，資料庫可能會拒絕它。Prisma 會把產生的錯誤呈現出來，但型別系統什麼都沒說。同樣地，資料庫上的 `CHECK` 約束——例如 `price >= 0`——對 Prisma 的型別來說是不可見的。你的程式碼可以建構一個價格為負的 `create`，型別檢查器會批准；只有資料庫會拒絕。這不是 Prisma 的缺陷，而是任何從 schema 檔案（而非從活的資料庫）生成型別的 ORM 的本質。

實際後果是：schema 檔案是意圖的描述，不是強制的保證。要彌合這個落差，你有三件工具：資料庫本身的約束（唯一索引、外來鍵、`CHECK`、`NOT NULL`）、在呼叫 Prisma 之前於應用層做的驗證（Zod、自訂驗證器），以及會實際打到真實資料庫的測試，讓約束違反在 CI 而不是在生產環境才浮現。每一層捕捉不同類別的錯誤。

還有一個許可權的維度。Prisma 以某個資料庫使用者連線，那個使用者的授權才是最終邊界。若該使用者對某表有 `INSERT` 許可權，Prisma 就能插入；若它沒有 `DELETE` 許可權，再多的應用程式碼也無法讓刪除成功。把 schema 和資料庫使用者的授權並排閱讀，是一個有用的審查練習——它告訴你應用程式實際能做什麼，而不是它看起來能做什麼。

最後，記住資料庫可能持有你的 schema 沒有描述的狀態：會改動資料列的觸發器、生成欄位、實體化檢視，或其他服務寫入的資料列。Prisma 讀得到它能看見的，但 schema 檔案只是一張區域性地圖。把它當成完整的契約，正是一整類 bug 的來源——那些型別對了、資料卻錯了的 bug。

## Key Takeaway

Prisma's types describe intent; only the database enforces reality — read them together and let each catch what the other cannot.

## Related Concepts
- Database Constraints
- Type Safety Boundaries

## Diagram
```mermaid
flowchart TD
    A[Application Code] --> B[Prisma Types]
    B --> C[Schema File Intent]
    C --> D[Trust Boundary]
    D --> E[Database Constraints]
    E --> F[Real Data Enforcement]
    B --> G[App Validation]
    G --> E
    E --> H[Tests Against Real DB]
```
