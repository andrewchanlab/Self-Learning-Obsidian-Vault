---
title: "2026-12-09 - Prisma - Learning Point 133"
tags:
  - learning
  - prisma
created: 2026-12-09
---

# Prisma's Escaping Boundary: How Parameters Reach the Database

## English

Every Prisma query you write in TypeScript eventually becomes a SQL string plus a list of parameter values, and the decision of how those two are combined is the single most important thing standing between your application and SQL injection. Prisma does not build SQL by gluing strings together. Instead, the query compiler produces a parameterised statement with placeholders, and the values travel separately over the wire to the database driver, which binds them into the query plan. This is the same discipline a careful hand-written query follows when you write `SELECT * FROM users WHERE email = $1` and pass the email as an array element rather than interpolating it. The reason it matters is subtle: if a value like `'; DROP TABLE users; --` is treated as data, it can never be parsed as SQL syntax, no matter what characters it contains.

The interesting part is where the boundary gets fuzzy. Prisma's filter operators are not all created equal. A `where: { email: { equals: someInput } }` is unambiguously a value position, so it is parameterised. But some operators accept patterns, and pattern semantics differ. `contains`, `startsWith` and `endsWith` accept a string that the database will treat as a `LIKE` pattern in many cases, which means wildcard characters like `%` and `_` inside your input can change the meaning of the match. Prisma does not escape those for you in every case, because escaping them would break legitimate uses where you actually want a wildcard. If you are building a search box, you need to decide whether `%` typed by a user should be literal or a wildcard, and escape accordingly.

Sorting and field selection open another window. `orderBy` takes a field name from your schema, not an arbitrary string, so it is validated against the generated types and cannot be used to inject SQL. But if you build dynamic sort logic by mapping user input to a field name and passing it through, you are still relying on the fact that the value came from a closed set. The moment you allow a raw string to reach `orderBy` via a cast, you have stepped outside the type-safe boundary. The same logic applies to `select` and `include`: they are typed object shapes, not strings, so the compiler can only accept fields that exist.

The real escape hatch is the raw query API. `$queryRaw` uses a tagged template literal, which means Prisma receives the literal string parts and the interpolated values separately, and it parameterises the values for you. `$queryRawUnsafe` and `$executeRawUnsafe` take a plain string, and if you build that string with concatenation you have opted out of every protection Prisma offers. The rule of thumb is: use the tagged template form whenever the query is fixed in shape, and treat the `Unsafe` variants as a signal that you are now responsible for the boundary. A helpful mental model is that Prisma's job is to keep your data on the value side of the value/syntax line, and any API that lets you move data to the syntax side is one you should reach for only with a clear reason.

Finally, remember that parameterisation protects against injection but not against authorisation. A perfectly parameterised query that returns every user's data because you forgot a tenant filter is still a breach. The injection boundary and the access-control boundary are different layers, and Prisma only owns the first one. When you review a query, ask two questions: are the values parameterised, and is the filter set correct for this caller? The first is mostly Prisma's job; the second is entirely yours.

## 中文

你在 TypeScript 裡寫的每一個 Prisma 查詢，最終都會變成一條 SQL 字串加上一組參數值，而這兩者如何結合，正是你的應用程式與 SQL 注入之間最重要的一道防線。Prisma 不會用字串拼接的方式組出 SQL。相反，查詢編譯器會產生一條帶有佔位符的參數化語句，而數值會分開傳送到資料庫驅動程式，由驅動程式綁定到查詢計劃裡。這跟一條小心手寫的查詢所遵循的紀律一樣：你寫 `SELECT * FROM users WHERE email = $1`，然後把 email 當作陣列元素傳入，而不是直接插值。原因很微妙：如果像 `'; DROP TABLE users; --` 這樣的數值被當成資料處理，無論它包含什麼字元，都永遠不可能被解析成 SQL 語法。

有趣的地方在於邊界變得模糊之處。Prisma 的過濾運算子並非全部平等。`where: { email: { equals: someInput } }` 明確是一個數值位置，所以會被參數化。但有些運算子接受模式（pattern），而模式的語義各有不同。`contains`、`startsWith` 和 `endsWith` 接受一個字串，資料庫在很多情況下會把它當成 `LIKE` 模式，這意味著你輸入裡的萬用字元 `%` 和 `_` 可以改變匹配的含義。Prisma 並非在每個情況下都替你轉義這些字元，因為轉義會破壞你確實想要萬用字元的合法用途。如果你正在建立搜尋框，你需要決定使用者輸入的 `%` 應該是字面值還是萬用字元，並相應地轉義。

排序與欄位選擇打開了另一扇窗。`orderBy` 接受的是你 schema 裡的欄位名稱，而不是任意字串，所以它會根據生成的型別進行驗證，無法用來注入 SQL。但如果你透過把使用者輸入映射到欄位名稱來建立動態排序邏輯，再把結果傳進去，你仍然依賴於這個值來自一個封閉集合這個事實。一旦你允許原始字串透過型別轉換到達 `orderBy`，你就走出了型別安全的邊界。同樣的邏輯適用於 `select` 和 `include`：它們是帶型別的物件形狀，而不是字串，所以編譯器只能接受存在的欄位。

真正的逃生口是原始查詢 API。`$queryRaw` 使用標籤模板字面量（tagged template literal），這意味著 Prisma 會分別接收字面字串部分和插值數值，並替你參數化這些數值。`$queryRawUnsafe` 和 `$executeRawUnsafe` 接受純字串，如果你用拼接方式建立那個字串，你就放棄了 Prisma 提供的所有保護。經驗法則是：當查詢的形狀固定時，使用標籤模板形式；並把 `Unsafe` 變體視為一個信號，表示你現在要為這道邊界負責。一個有幫助的心智模型是：Prisma 的工作是讓你的資料留在「數值」這一側，而不是「語法」那一側；任何讓你把資料移到語法側的 API，都應該只在有明確理由時才使用。

最後，請記住參數化能防止注入，但不能防止授權問題。一條完美參數化的查詢，如果因為你忘了租戶過濾而回傳所有使用者的資料，仍然是一次洩漏。注入邊界與存取控制邊界是不同層次，而 Prisma 只負責第一層。當你審查一條查詢時，問兩個問題：數值是否已參數化，以及過濾條件對這位呼叫者是否正確？第一個基本上是 Prisma 的工作；第二個完全是你自己的責任。

## Key Takeaway

Prisma keeps your data on the value side of the value/syntax boundary by parameterising queries, but only the tagged-template raw APIs preserve that guarantee — and none of it protects you from getting your filters wrong.

## Related Concepts
- Parameterised Queries
- SQL Injection

## Diagram
```mermaid
flowchart TD
    A[TypeScript Prisma Query] --> B[Query Compiler]
    B --> C[SQL String With Placeholders]
    B --> D[Separate Parameter Values]
    C --> E[Database Driver]
    D --> E
    E --> F[Database Binds Values As Data]
    F --> G[Query Plan Executes Safely]
```
