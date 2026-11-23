---
title: "2026-11-20 - Prisma - Learning Point 77"
tags:
  - learning
  - prisma
created: 2026-11-20
---

# Composing Conditions: The AND/OR/NOT Operators and the Shape of a Filter

## English

A `where` clause in Prisma looks like a plain object, but it is really a small expression language. At the top level, every field you list is implicitly joined with AND: `{ status: 'ACTIVE', role: 'ADMIN' }` means both must hold. When you need disjunction, you reach for the `OR` key, which takes an array of condition objects and returns rows matching any of them. `NOT` inverts a condition, and `AND` can be used explicitly to nest groups. The reason this matters is that these operators let you express arbitrary boolean structure, including nested parentheses, which a flat object cannot. A query like "active admins, or users created in the last week who have not been verified" is a mix of OR and NOT and is perfectly expressible, but only if you understand how the operators nest.

A common confusion is precedence. In Prisma, the implicit AND between sibling fields binds more tightly than the explicit `OR` array, and the `OR` array's elements are each a self-contained condition object. This mirrors the way SQL's WHERE clause parses, and it means you can reason about a Prisma filter by reading it inside-out: first the innermost object, then its surrounding operator, then outward. If you find yourself unsure, the safe habit is to make the structure explicit by using `AND` and `OR` keys even when you could rely on implicit joining. Explicit structure is self-documenting and avoids the classic bug where a developer adds a new field to a top-level object and accidentally changes the meaning of an OR group.

There is also a semantic subtlety around `NOT` and null values. In SQL, three-valued logic means `NOT (column = 'x')` is not the same as `column != 'x'` when the column is null, because comparing null to anything yields unknown, and unknown is not true. Prisma translates `NOT` into SQL's NOT, so a `NOT` filter can behave in ways that surprise people who expect two-valued logic. If a field is nullable and you want to be certain about which rows are excluded, it is often clearer to add an explicit null check alongside the negation rather than assume the negation covers nulls. This is one of those places where understanding the database's logic, not just the ORM's syntax, saves you from a quietly wrong query.

The operators also compose with relation filters, which is where they earn their keep. You can write a condition that says "this user has at least one post that is published and has more than ten comments", using `some` on a relation combined with nested conditions. Mixing `some`, `every`, `none` with AND/OR/NOT lets you express existential and universal statements that would otherwise require raw SQL. The mental model is that each relation field is a mini-query over the related table, and the operators combine those mini-queries into a larger predicate. Once that clicks, complex filters stop feeling like guesswork and start feeling like writing a sentence with clear grammar.

## 中文

Prisma 的 `where` 子句看起來像一個普通物件，但它其實是一門小型表示式語言。在最頂層，你列出的每個欄位都隱含以 AND 連線：`{ status: 'ACTIVE', role: 'ADMIN' }` 表示兩者都必須成立。當你需要析取時，就用 `OR` 鍵，它接受一個條件物件陣列，並回傳符合其中任何一個的資料列。`NOT` 會反轉一個條件，而 `AND` 可以明確用來巢狀分組。這一點之所以重要，是因為這些運運算元讓你表達任意的布林結構，包括巢狀括號，而扁平物件做不到。像「活躍的管理員，或上週建立但尚未驗證的使用者」這樣的查詢，是 OR 與 NOT 的混合，完全可以表達，但前提是你理解這些運運算元如何巢狀。

常見的困惑是優先順序。在 Prisma 中，同層欄位之間的隱含 AND 比明確的 `OR` 陣列綁得更緊，而 `OR` 陣列的每個元素本身都是一個自成一體的條件物件。這與 SQL WHERE 子句的解析方式一致，意味著你可以由內而外地閱讀 Prisma 篩選條件來推理：先看最內層的物件，再看它周圍的運運算元，然後向外。如果你不確定，安全的習慣是即使可以依賴隱含連線，也明確使用 `AND` 與 `OR` 鍵。明確的結構本身就是檔案，並能避免經典的錯誤：開發者在頂層物件新增一個欄位，卻意外改變了某個 OR 群組的意義。

還有一個關於 `NOT` 與 null 值的語意微妙之處。在 SQL 中，三值邏輯意味著當欄位為 null 時，`NOT (column = 'x')` 並不等同於 `column != 'x'`，因為將 null 與任何東西比較都會得到 unknown，而 unknown 並非 true。Prisma 會把 `NOT` 轉譯成 SQL 的 NOT，所以 `NOT` 篩選條件的行為，可能讓期待二值邏輯的人感到意外。如果某個欄位可為 null，而你想確定哪些資料列被排除，通常更清楚的做法是在否定之外再加上明確的 null 檢查，而不是假設否定已涵蓋 null。這正是那種理解資料庫邏輯（而非僅是 ORM 語法）能讓你免於寫出悄然出錯之查詢的地方。

這些運運算元也會與關聯篩選條件組合，這正是它們發揮價值之處。你可以寫出這樣一個條件：「此使用者至少有一篇已釋出且留言超過十則的文章」，在關聯上使用 `some` 並結合巢狀條件。將 `some`、`every`、`none` 與 AND/OR/NOT 混合使用，讓你表達存在與全稱陳述，而這些原本需要原生 SQL。心智模型是：每個關聯欄位都是對相關資料表的一個迷你查詢，而運運算元把這些迷你查詢組合成一個更大的述詞。一旦這一點通透了，複雜的篩選條件就不再像猜謎，而開始像用清晰語法寫一句話。

## Key Takeaway

Prisma's where clause is a boolean expression language, and reading it inside-out with explicit AND/OR groups prevents the most common filter bugs.

## Related Concepts
- Prisma where clause
- SQL three-valued logic

## Diagram
```mermaid
flowchart TD
    A[where clause] --> B[implicit AND of sibling fields]
    A --> C[OR array of condition objects]
    A --> D[NOT inverts condition]
    A --> E[explicit AND groups]
    C --> F[each element self contained]
    B --> G[read inside out]
    E --> G
    F --> G
    G --> H[arbitrary boolean structure]
```
