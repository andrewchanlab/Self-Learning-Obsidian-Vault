---
title: "2026-11-27 - Prisma - Learning Point 101"
tags:
  - learning
  - prisma
created: 2026-11-27
---

# Prisma and the Art of the Idempotent Seed: Making Fixtures Safe to Re-run

## English

A seed script is code that populates a database with initial or test data. The naive version is a sequence of create calls: create a user, create their posts, create some tags. Run it once on an empty database and it works. Run it twice and you get duplicate-key errors, or worse, silent duplicates if your schema has no uniqueness constraint. This matters because seeds get run in many contexts: a fresh developer onboarding, a CI job that rebuilds a test database, a staging environment that needs demo data, or a local reset after a migration. If the seed is not idempotent — meaning running it N times leaves the same state as running it once — every one of those contexts becomes a source of confusing failures.

The first tool for idempotency is the upsert. Prisma's upsert takes a where clause identifying a unique record, a create payload used when no match exists, and an update payload used when a match does. If your seed data has natural keys — an email address, a slug, a stable external ID — upsert lets you express "ensure this row exists with these values" rather than "insert this row." The subtlety is that update runs on every re-run, so you must decide whether the seed should overwrite changes made by humans or leave them alone. Overwriting is right for reference data (countries, plans, permissions); leaving alone is right for user-edited demo content. Often the cleanest approach is an update payload that only touches fields the seed owns.

A second tool is deterministic identifiers. If you let the database generate random UUIDs, then re-running the seed creates new rows with new IDs, and any foreign keys in your fixture data must be looked up dynamically. If instead you supply fixed IDs — readable strings like 'user-alice' or deterministic UUIDs derived from a stable input — the seed becomes reproducible: the same script always produces the same rows with the same keys. This also makes tests easier to write, because a test can reference a known ID without first querying for it. The cost is that you must ensure your chosen IDs do not collide with real data in shared environments; a prefix or a dedicated namespace helps.

A third tool is ordering and dependency awareness. Relational data has a graph shape: posts reference users, comments reference posts, tags reference posts. If you create in the wrong order, foreign key constraints reject you. Prisma's nested writes can help here — creating a user with nested posts in one call lets the ORM order the inserts — but nested writes are not always appropriate for large seeds, and they hide the dependency graph from the reader. An explicit topologically sorted sequence of upserts is often clearer: parents first, then children, each keyed by a stable natural key. When you must delete before recreating, delete in reverse order, or rely on referential actions (cascade) configured in the schema.

A fourth consideration is scope. A seed that wipes the entire database is fine in a test container and catastrophic in staging. The safest pattern is to make the destructive behaviour explicit and gated: a flag like SEED_RESET=true that triggers truncation, with the default being additive. Even better, structure the seed as a set of named scenarios — 'reference data', 'demo content', 'test fixtures' — each idempotent and independently runnable, so that CI can run only what it needs. This also keeps the seed fast, which matters because a slow seed discourages developers from resetting their local database, and a database that is never reset drifts into a state nobody understands.

Finally, treat the seed as code that deserves review. It encodes assumptions about your schema and your domain that will break when the schema evolves. A seed that silently stops creating a field after a rename is worse than one that fails loudly. Keep it small, keep it typed (TypeScript will catch field renames at compile time if you use the generated client types), and run it in CI so breakage is discovered by the pipeline rather than by a new teammate on their first day.

## 中文

種子指令碼（seed script）是一段把初始資料或測試資料寫進資料庫的程式碼。最天真的版本就是一連串 create 呼叫：建立一個使用者、建立他的文章、建立一些標籤。在空資料庫上跑一次，一切正常。跑第二次，你就會遇到重複鍵錯誤；更糟的是，如果你的 schema 沒有唯一性約束，你會得到默默的重複資料。這件事很重要，因為種子指令碼會在許多情境下被執行：新同事入職、重建測試資料庫的 CI 工作、需要示範資料的預備環境，或遷移後的本機重置。如果種子不具冪等性（idempotent，意思是執行 N 次與執行 1 次的結果狀態相同），上述每一個情境都會變成令人困惑的失敗來源。

達到冪等性的第一個工具是 upsert。Prisma 的 upsert 接受一個 where 子句來識別唯一記錄、一個在找不到相符資料時使用的 create 內容，以及一個在找到時使用的 update 內容。如果你的種子資料有自然鍵（natural key）——電子郵件地址、slug、穩定的外部 ID——upsert 讓你表達「確保這一列以這些值存在」，而不是「插入這一列」。微妙之處在於 update 會在每次重跑時執行，所以你必須決定：種子應該覆寫人類做過的修改，還是放著不管。覆寫適合參考資料（國家、方案、許可權）；放著不管適合使用者編輯過的示範內容。通常最乾淨的做法是讓 update 內容只碰種子自己擁有的欄位。

第二個工具是確定性的識別碼。如果你讓資料庫產生隨機 UUID，那麼重跑種子會建立帶有新 ID 的新資料列，而你 fixture 資料中的任何外來鍵都必須動態查詢。反之，如果你提供固定 ID——像 'user-alice' 這樣可讀的字串，或由穩定輸入推匯出的確定性 UUID——種子就變成可重現的：同一支指令碼永遠產生同樣的資料列與同樣的鍵。這也讓測試更容易寫，因為測試可以直接引用已知的 ID，而不必先查詢。代價是你必須確保所選的 ID 不會與共享環境中的真實資料衝突；加個字首或使用專屬名稱空間會有幫助。

第三個工具是順序與相依性意識。關聯式資料具有圖的形狀：文章引用使用者、留言引用文章、標籤引用文章。如果你用錯順序建立，外來鍵約束會拒絕你。Prisma 的巢狀寫入（nested writes）在這裡有幫助——在一次呼叫中建立使用者與其巢狀文章，讓 ORM 安排插入順序——但巢狀寫入未必適合大型種子，而且它會把相依圖藏起來不讓讀者看見。明確地按拓撲排序的一連串 upsert 通常更清楚：先父後子，每個都以穩定的自然鍵為鍵。當你必須先刪除再重建時，請以相反順序刪除，或依賴 schema 中設定的參照動作（串聯刪除）。

第四個考量是範圍。一個會清空整個資料庫的種子在測試容器裡沒問題，在預備環境裡則是災難。最安全的模式是讓破壞性行為明確且有閘門：一個像 SEED_RESET=true 的旗標來觸發清空，預設為累加式。更好的做法是把種子結構化成具名情境——「參考資料」、「示範內容」、「測試 fixture」——每個都冪等且可獨立執行，這樣 CI 就能只跑它需要的部分。這也讓種子保持快速，而速度很重要，因為慢的種子會讓開發者不願意重置本機資料庫，而一個從不重置的資料庫會漂移成沒有人理解的狀態。

最後，把種子當成值得審查的程式碼。它編碼了關於你的 schema 與領域的假設，而這些假設會在 schema 演進時失效。一個在欄位改名後默默停止建立該欄位的種子，比一個大聲失敗的種子更糟。讓它保持精簡、保持有型別（如果你使用產生的 client 型別，TypeScript 會在編譯時抓到欄位改名），並在 CI 中執行它，這樣破壞會由管線發現，而不是由新同事在第一天發現。

## Key Takeaway

Make seeds idempotent with upserts, stable IDs and explicit ordering, and gate destructive resets behind a flag so the same script is safe in tests, staging and local development.

## Related Concepts
- Upsert
- Test fixtures

## Diagram
```mermaid
flowchart TD
    A[Seed Script Run] --> B[Check Natural Key]
    B --> C[Upsert Record]
    C --> D[Create If Missing]
    C --> E[Update If Exists]
    D --> F[Fixed Deterministic ID]
    E --> G[Seed Owned Fields]
    F --> H[Idempotent Final State]
    G --> H
```
