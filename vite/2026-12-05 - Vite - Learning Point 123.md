---
title: "2026-12-05 - Vite - Learning Point 123"
tags:
  - learning
  - vite
created: 2026-12-05
---

# Why Vite Has Two Config Languages: Static Object Versus Function

## English

A `vite.config.ts` can export a plain object, a function that returns an object, or a promise of either. This is not cosmetic flexibility — the three forms exist because different information is available at different moments, and choosing the wrong one produces configuration that silently cannot see what it needs.

The static object form is evaluated as soon as the config file is loaded. At that point Vite knows the command (`serve` or `build`) and the mode string, but it does not yet know the resolved environment, the final `define` values, or anything that depends on plugins having run. If you write `export default { base: '/' }`, that object is created once and reused. This is the simplest form and the right default for most projects, because most configuration genuinely does not depend on anything dynamic.

The function form receives an environment object and is called by Vite with the command and mode already known. This is the form to reach for when your configuration branches on whether you are building or serving — for example, setting a different proxy target during development, or enabling a plugin that only makes sense in one direction. The important detail is that the function is called before the config is resolved, so it can read `process.env` values that you set in your shell or in a `.env` file that Vite has already loaded for the config context. It cannot, however, read `import.meta.env`, because that only exists inside modules that Vite transforms, not inside the config file itself.

The async form matters when configuration depends on something you must await: reading a file from disk, querying a package version, or computing a list of entries. Because Vite awaits the exported value, you can `export default async () => ({ ... })`. The trap is doing expensive work here — this runs on every dev server start and every build, so a slow network call becomes a slow startup for every developer on the team.

A practical rule: start with the static object, promote to the function form only when you need the command or mode, and promote to async only when you genuinely must await. And remember that the config file is bundled and executed by Vite's own loader, not by your app's module system — so imports inside it are resolved with Vite's resolver, which is why TypeScript configs work without a separate `ts-node` step.

## 中文

`vite.config.ts` 可以匯出一個純物件、一個回傳物件的函式，或上述兩者的 Promise。這不是為了好看而給的彈性——這三種形式之所以存在，是因為不同時刻能取得的資訊不同，選錯形式會產生「悄悄看不到所需資訊」的設定。

靜態物件形式在設定檔被載入的當下就會求值。此時 Vite 已知道命令（`serve` 或 `build`）與 mode 字串，但還不知道解析後的環境、最終的 `define` 值，也不知道任何依賴外掛執行結果的東西。如果你寫 `export default { base: '/' }`，那個物件只會被建立一次並重複使用。這是最簡單的形式，對多數專案也是正確的預設，因為大多數設定真的不依賴任何動態資訊。

函式形式會收到一個環境物件，並由 Vite 在已知 command 與 mode 之後呼叫。當你的設定需要依「建置還是服務」分支時，就該用這個形式——例如開發時使用不同的 proxy 目標，或啟用只在某一方向才合理的外掛。重要細節是：這個函式在設定被解析之前就被呼叫，因此它可以讀取你在 shell 中設定、或 Vite 已為設定情境載入的 `.env` 檔中的 `process.env` 值。但它讀不到 `import.meta.env`，因為那東西只存在於 Vite 轉換過的模組裡，而不存在於設定檔本身。

非同步形式則在你必須 await 某些東西時才重要：從磁碟讀檔、查詢套件版本，或計算一組進入點。因為 Vite 會 await 匯出的值，你可以寫 `export default async () => ({ ... })`。陷阱在於別在這裡做昂貴的工作——它會在每次開發伺服器啟動與每次建置時執行，所以一個慢的網路呼叫就會變成團隊每位成員的慢啟動。

實用守則：從靜態物件開始，只有在需要 command 或 mode 時才升級成函式形式，只有在真的必須 await 時才升級成非同步形式。另外要記得，設定檔是由 Vite 自己的載入器打包並執行的，不是由你應用程式的模組系統執行——所以其中的 import 是用 Vite 的解析器解析的，這正是 TypeScript 設定檔不需要額外 `ts-node` 步驟就能運作的原因。

## Key Takeaway

Choose the object form by default, the function form when you need command or mode, and the async form only when you must await — because each form runs at a different point in Vite's startup.

## Related Concepts
- The Config Env Function
- Vite's CLI and Config File Resolution

## Diagram
```mermaid
flowchart TD
    A[Load vite config file] --> B{Which export form}
    B --> C[Static object]
    B --> D[Function with env]
    B --> E[Async function]
    C --> F[Created once at load time]
    D --> G[Called with command and mode]
    E --> H[Awaited then resolved]
    F --> I[Config resolved]
    G --> I
    H --> I
```
