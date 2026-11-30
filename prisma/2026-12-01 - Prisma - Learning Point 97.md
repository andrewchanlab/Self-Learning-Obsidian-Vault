---
title: "2026-12-01 - Prisma - Learning Point 97"
tags:
  - learning
  - prisma
created: 2026-12-01
---

# Mixing Prisma With Handwritten SQL in the Same Codebase

## English

Most real projects eventually contain two dialects: Prisma Client calls and hand-written SQL, whether in a migration file, a reporting query, or a database function invoked from the app. The interesting question is not whether to mix them but how to keep the boundary honest. Prisma's schema is the source of truth for the tables it knows about; a raw query that reads those tables is invisible to the type system, so if a column is renamed in the schema, the raw query keeps compiling and fails at runtime. The practical discipline is to treat raw SQL as a narrow, documented escape hatch: keep it in a small number of files, name them clearly, and cover them with tests that actually execute against a real database rather than mocks.

A second issue is transaction participation. If you reach for `$queryRaw` or `$executeRaw` inside an interactive `$transaction` callback, the raw statement runs on the same connection as the transaction, which is exactly what you want for consistency. But if you call a helper that grabs `prisma` from a module-level import instead of the transaction client passed into the callback, that statement escapes the transaction and can observe or write data outside the atomic unit. This is a subtle source of bugs: the code looks transactional but is not. Passing the transaction client down explicitly, or typing helper functions to accept the client as a parameter, makes the boundary visible.

Third, consider where the raw SQL lives relative to the schema. Prisma's migrations are generated from schema changes, but you can also edit a generated migration file by hand before it is applied, and Prisma will run it as part of the migration history. That is the sanctioned place for things the schema language cannot express, such as partial indexes, check constraints, or triggers. Putting such statements in a migration means they are versioned alongside everything else; putting them in application startup code means they may run zero, one, or many times depending on how your deploy behaves.

Finally, think about ownership. When two people edit the same table, one through Prisma and one through raw SQL, the schema file stops being a complete description of the table's behaviour. Document the extra behaviour in comments near the model, and consider whether the logic belongs in the database at all. A common pattern is to keep the schema authoritative for structure and let raw SQL handle read-heavy analytics where the ORM's query shape would be awkward, accepting that those queries need their own review and performance testing.

## 中文

大多數真實項目最終都會同時存在兩種方言：Prisma Client 呼叫，以及手寫 SQL——可能寫在遷移檔裡、報表查詢裡，或是由應用程式呼叫的資料庫函式裡。真正值得思考的問題不是「要不要混用」，而是「如何讓這條界線保持誠實」。Prisma schema 對於它所知道的表是唯一真相來源；一條讀取這些表的原生查詢對型別系統而言是隱形的，所以若 schema 裡某欄位被改名，原生查詢依然能編譯通過，卻在執行期才爆炸。實務上的紀律是把原生 SQL 當成狹窄且有紀錄的逃生門：集中在少數檔案、命名清楚，並用真正連到資料庫的測試覆蓋，而不是用 mock。

第二個問題是交易參與。如果你在互動式 `$transaction` 回呼裡使用 `$queryRaw` 或 `$executeRaw`，該原生語句會在與交易相同的連線上執行，這正是你為了資料一致性想要的。但如果你呼叫的輔助函式是從模組層級 import 取得 `prisma`，而不是使用傳入回呼的交易 client，那條語句就逃出了交易，可能在原子單元之外讀寫資料。這是微妙的 bug 來源：程式碼看起來有交易保護，實際上沒有。把交易 client 明確往下傳，或讓輔助函式的型別要求傳入 client，能讓這條界線看得見。

第三，想想原生 SQL 相對於 schema 的位置。Prisma 的遷移是由 schema 變更產生的，但你也可以在套用之前手動編輯產生的遷移檔，Prisma 會把它當成遷移歷史的一部分執行。這就是 schema 語言無法表達之物的正式去處，例如部分索引、check 約束或 trigger。把這類語句放進遷移，代表它們與其他一切一起被版本控制；放進應用程式啟動程式碼，則代表它們可能執行零次、一次或多次，取決於你的部署行為。

最後，考慮擁有權。當兩個人編輯同一張表，一個透過 Prisma、一個透過原生 SQL，schema 檔就不再是該表行為的完整描述。在 model 附近的註解裡記錄額外行為，並思考這段邏輯是否該放在資料庫。常見模式是讓 schema 對結構保持權威，讓原生 SQL 處理讀取密集的分析，因為 ORM 的查詢形狀在那裡會很彆扭——同時接受這些查詢需要自己的審查與效能測試。

## Key Takeaway

Raw SQL is a legitimate escape hatch, but it must be fenced off, transaction-aware, and tested against a real database so the schema stays the honest source of truth.

## Related Concepts
- Prisma's $queryRaw and the injection boundary
- Interactive vs batch transactions

## Diagram
```mermaid
flowchart TD
    A[Prisma Schema] --> B[Prisma Client Calls]
    A --> C[Handwritten SQL]
    C --> D[Raw Query Files]
    D --> E[Tests Against Real DB]
    B --> F[Transaction Client]
    F --> G[Raw Statement In Transaction]
    C --> H[Module Level Prisma Import]
    H --> I[Escapes Transaction]
```
