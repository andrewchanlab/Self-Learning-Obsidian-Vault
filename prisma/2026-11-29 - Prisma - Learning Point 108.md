---
title: "2026-11-29 - Prisma - Learning Point 108"
tags:
  - learning
  - prisma
created: 2026-11-29
---

# The Prisma Client's Type Surface Is Bigger Than It Looks: Generics, Unions and the Cost of Inference

## English

Open the generated Prisma Client in your editor and hover over a `findMany` call. The type you see is not a simple interface — it is a deeply generic type that threads your schema's field names, the shape of your `select`, the shape of your `include`, and the arguments you passed into a single return type. This is why `await prisma.user.findMany({ select: { id: true } })` returns objects with only `id`, while the same call without `select` returns every scalar field. The type system is doing real work here, and understanding roughly how it does that work helps you predict when it will be slow, when it will be imprecise, and when it will surprise you.

The mechanism is conditional types and inference. Prisma's generated types use helper types that examine the shape of the argument object at compile time and produce a matching result type. When you pass a literal object like `{ select: { id: true, name: true } }`, TypeScript infers the literal shape and the return type narrows accordingly. When you pass a variable typed as `Prisma.UserSelect`, the return type widens to the full selection — you lose the narrowing. This is the same trade-off you see in any heavily-typed library, but it bites harder in Prisma because the generated types are enormous. A single `UserSelect` type can reference dozens of nested relation types, each of which references more.

The practical consequence is that TypeScript's compiler has to work harder on files that use Prisma heavily. Large `include` trees, deeply nested `select` objects, and functions that return Prisma results all cause the compiler to instantiate huge generic types. On a big project this can show up as slow editor responses or `tsc` runs that take noticeably longer than they should. The standard mitigations are to extract query results into named types (`type UserWithPosts = Prisma.UserGetPayload<{ include: { posts: true } }>`) so the inference happens once, and to avoid returning raw Prisma results from functions that are called in hot type-checking paths.

There is also a subtler issue: the generated types describe what Prisma *can* return, not what your database *will* return. If a column is nullable in the schema (`String?`), the generated type is `string | null`, and you must handle the null case even if every row in your dev database happens to have a value. If a relation is optional, the type reflects that. This is correct behaviour — the type reflects the schema, and the schema is the contract — but it can feel pedantic when you know your data. Resist the urge to use non-null assertions (`!`) to silence it; that is exactly the kind of shortcut that produces a production bug six months later when a nullable column finally contains a null.

Finally, note that the generated types are just that — generated. They live in `node_modules/.prisma/client` (or wherever your generator output points), they are rebuilt every time you run `prisma generate`, and they are not meant to be edited. If you find yourself wanting to patch them, the right move is almost always to change the schema, or to wrap the client in a thin layer that returns your own domain types. The generated types are a map of your data model, not a place to live.

## 中文

在編輯器裡打開生成的 Prisma Client，把滑鼠移到一個 `findMany` 呼叫上。你看到的型別不是一個簡單的 interface——它是一個深度泛型的型別，把你的 schema 欄位名稱、`select` 的形狀、`include` 的形狀，以及你傳入的參數，全部串進同一個回傳型別。這就是為什麼 `await prisma.user.findMany({ select: { id: true } })` 回傳的物件只有 `id`，而同一個呼叫若不加 `select` 則回傳每一個純量欄位。型別系統在這裡做的是實實在在的工作，粗略理解它怎麼做，能幫你預測它何時會變慢、何時會不精確、何時會讓你意外。

機制是條件型別（conditional types）與推論（inference）。Prisma 生成的型別用輔助型別在編譯期檢視參數物件的形狀，並產生對應的結果型別。當你傳入字面量物件如 `{ select: { id: true, name: true } }`，TypeScript 會推論出字面量的形狀，回傳型別也跟著收窄。當你傳入一個型別標為 `Prisma.UserSelect` 的變數，回傳型別就會放寬成完整選取——你失去了收窄。這跟任何重度型別化的函式庫一樣是取捨，但在 Prisma 身上衝擊更大，因為生成的型別極其龐大。單一個 `UserSelect` 型別可以引用數十個巢狀關聯型別，每個又再引用更多。

實務上的後果是：TypeScript 編譯器在大量使用 Prisma 的檔案上得更賣力。大型的 `include` 樹、深度巢狀的 `select` 物件、以及回傳 Prisma 結果的函式，都會讓編譯器去實例化巨大的泛型型別。在大專案裡，這會表現為編輯器反應變慢，或 `tsc` 跑得明顯比應有的久。標準的緩解方式是：把查詢結果抽成具名型別（`type UserWithPosts = Prisma.UserGetPayload<{ include: { posts: true } }>`），讓推論只發生一次；並且避免在型別檢查的熱路徑上，從函式直接回傳原始 Prisma 結果。

還有一個更細微的問題：生成的型別描述的是 Prisma「可能」回傳什麼，而不是你的資料庫「一定」會回傳什麼。如果 schema 裡某欄位可為 null（`String?`），生成的型別就是 `string | null`，你必須處理 null 的情況，即使你開發資料庫裡的每一列剛好都有值。關聯是可選的，型別也會反映。這是正確的行為——型別反映 schema，而 schema 是契約——但當你很了解自己的資料時，會覺得它吹毛求疵。請忍住用非空斷言（`!`）把它壓下去的衝動；那正是六個月後某個可為 null 的欄位終於真的存了 null 時，會產生正式環境 bug 的捷徑。

最後請注意，生成的型別就是「生成」的。它們住在 `node_modules/.prisma/client`（或你 generator 輸出指向的地方），每次跑 `prisma generate` 就會重建，而且不該被編輯。如果你發現自己想修補它們，正確做法幾乎總是改 schema，或用一層薄薄的包裝把 client 包起來、回傳你自己的領域型別。生成的型別是你資料模型的地圖，不是該長住的地方。

## Key Takeaway

Prisma's generated types narrow beautifully for literal arguments and widen for typed variables — extracting named result types keeps both the compiler and your editor fast.

## Related Concepts
- TypeScript Conditional Types
- Type Inference

## Diagram
```mermaid
flowchart TD
    A[findMany call] --> B[argument object]
    B --> C[literal select or include]
    B --> D[variable typed UserSelect]
    C --> E[TypeScript infers literal shape]
    E --> F[narrow return type]
    D --> G[return type widens to full selection]
    F --> H[compiler instantiates huge generics]
    G --> H
    H --> I[slow editor and tsc]
```
