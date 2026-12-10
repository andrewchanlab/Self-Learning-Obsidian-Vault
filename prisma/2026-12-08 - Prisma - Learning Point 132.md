---
title: "2026-12-08 - Prisma - Learning Point 132"
tags:
  - learning
  - prisma
created: 2026-12-08
---

# The Schema as a Contract With Your Editor: Autocomplete, Hover and Go-to-Definition

## English

Most discussions of Prisma's type safety focus on compile errors — the moment TypeScript refuses to build because you asked for a field that does not exist. That is the loud, binary part. The quieter, more daily part is editor intelligence: when you type `prisma.user.` and a list of methods appears, when you hover over a field and see its type, when you Cmd-click a model name and land on its definition in `schema.prisma`. That experience is not magic; it is the generated client plus a language server, and understanding how it works changes how you work.

The generated client ships `.d.ts` declaration files that describe every model as a TypeScript type, every query method as a generic function parameterised by the arguments you pass. This is why `findMany({ select: { id: true } })` narrows the return type to `{ id: number }[]` rather than the full model — the types are written to infer from the argument, not to be a fixed shape. The editor reads those declarations and offers completions. If your editor shows nothing, the usual cause is that the client has not been generated, or was generated to a path your `tsconfig.json` does not include, or your editor's TypeScript server is holding a stale copy in memory.

That last point matters more than it sounds. Editors cache type information aggressively. After you change the schema and regenerate, the editor may still be showing the old types until its language server re-reads the files — sometimes it picks up the change automatically, sometimes you have to restart the TypeScript server or reload the window. If you have ever "fixed" a type error by doing nothing and waiting, that was the editor catching up, not the compiler being wrong. The compiler, running fresh in CI, was always right.

The go-to-definition behaviour is worth understanding because it tells you where the truth lives. Cmd-clicking a model name in a query usually lands in the generated client, in a `.d.ts` file, not in `schema.prisma`. That is because the client is the artefact the editor is reading; the schema is upstream. Some setups add a source-map-like link back to the schema, but do not count on it. The practical habit is: when you need to know what a model actually is, open the schema, not the generated types. The generated types are a rendering; the schema is the source.

Finally, treat editor intelligence as a signal, not a guarantee. The fact that autocomplete offers a field means the generated client knows about it — which means the schema, at generation time, had it. It does not mean the database has it. If you changed the schema, regenerated, and forgot to migrate, your editor will happily autocomplete a column that does not exist in the database, and you will only find out at runtime. The editor is reading the map; the database is the territory.

## 中文

大部分關於 Prisma 型別安全嘅討論，都集中喺編譯錯誤——TypeScript 因為你要求一個唔存在嘅欄位而拒絕建構嗰一刻。嗰個係響亮、二元嘅部分。更安靜、更日常嘅部分係編輯器智慧：當你打 `prisma.user.` 而彈出一列方法、當你 hover 一個欄位見到佢嘅型別、當你 Cmd-click 一個 model 名就跳去 `schema.prisma` 入面佢嘅定義。呢個體驗唔係魔法；佢係生成嘅 client 加一個 language server，而理解佢點運作會改變你工作嘅方式。

生成嘅 client 會附帶 `.d.ts` 宣告檔，將每個 model 描述成一個 TypeScript 型別、每個查詢方法描述成一個由你傳入嘅引數引數化嘅泛型函式。呢個就係點解 `findMany({ select: { id: true } })` 會將回傳型別收窄到 `{ id: number }[]` 而唔係完整 model——啲型別係寫成從引數推斷，而唔係固定形狀。編輯器讀嗰啲宣告然後提供補全。如果你編輯器乜都唔顯示，通常原因係 client 未生成、或者生成去一個你 `tsconfig.json` 冇包含嘅路徑、或者你編輯器嘅 TypeScript server 喺記憶體度揸住一份過時嘅副本。

最後一點比聽落更重要。編輯器會積極咁快取型別資訊。你改完 schema 再重新生成之後，編輯器可能仍然顯示舊型別，直到佢個 language server 重新讀啲檔案——有時佢會自動拾到改動，有時你要重啟 TypeScript server 或者重新載入視窗。如果你試過「乜都唔做」就修好咗一個型別錯誤，嗰個係編輯器追返上，唔係編譯器出錯。喺 CI 度新鮮跑嘅編譯器，一直都係啱嘅。

go-to-definition 嘅行為值得理解，因為佢話你知真相住喺邊。喺查詢度 Cmd-click 一個 model 名，通常會跳去生成嘅 client 入面嘅 `.d.ts` 檔，而唔係 `schema.prisma`。咁係因為 client 才係編輯器讀緊嘅 artefact；schema 係上游。有啲設定會加一條類似 source map 嘅連結返去 schema，但唔好靠佢。實際習慣係：當你需要知道一個 model 實際上係乜，開啟 schema，唔係開啟生成嘅型別。生成嘅型別係一個渲染；schema 才係源頭。

最後，將編輯器智慧當成一個訊號，而唔係保證。自動補全提供一個欄位，代表生成嘅 client 知道佢——即係喺生成嗰一刻，schema 有佢。佢唔代表資料庫有佢。如果你改咗 schema、重新生成、但唔記得 migrate，你編輯器會好開心咁補全一個資料庫唔存在嘅欄——而你只會喺執行時發現。編輯器讀緊地圖；資料庫才係領土。

## Key Takeaway

Editor autocomplete and hover are powered by the generated .d.ts files, not the schema directly — so a stale or unmigrated client can show you a field the database does not have.

## Related Concepts
- Ambient Types and Editor IntelliSense: The Developer Experience Payoff
- The Client Is a Snapshot: Why Stale Generated Code Is a Silent Bug Class

## Diagram
```mermaid
flowchart TD
    A[schema prisma file] --> B[prisma generate]
    B --> C[generated client]
    C --> D[d ts declaration files]
    D --> E[editor language server]
    E --> F[autocomplete]
    E --> G[hover types]
    E --> H[go to definition]
    E --> I[stale cache]
```
