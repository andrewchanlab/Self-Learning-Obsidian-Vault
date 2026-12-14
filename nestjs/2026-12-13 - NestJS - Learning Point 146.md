---
title: "2026-12-13 - NestJS - Learning Point 146"
tags:
  - learning
  - nestjs
created: 2026-12-13
---

# The `@nestjs/common` Import Surface and Why It Is Deliberately Flat

## English

Open almost any NestJS file and the import line looks the same: `import { Module, Controller, Injectable, Inject } from '@nestjs/common'`. This is not laziness, it is a design decision. `@nestjs/common` is a barrel module: a single package entry point that re-exports symbols defined in many internal files. When you import from it, the TypeScript compiler and Node's module resolver both go to one place, and the framework is free to reorganise its internals without breaking your imports.

The practical benefit is that your import statements become a map of what a file is doing. A file that imports `Module` and `Injectable` is infrastructure. A file that imports `Controller`, `Get`, `Post`, `Body`, `Param` is HTTP-facing. A file that imports `Injectable` and `InjectRepository` is persistence. You can read the top of a file and predict its role before reading a single line of logic.

There is a subtle cost. Because `@nestjs/common` is a barrel, bundlers that do not tree-shake aggressively may pull in more code than you use. In server-side Node this rarely matters, since the process starts once, but it matters in serverless deployments where cold starts are measured in hundreds of milliseconds. Some teams split their imports across smaller entry points for this reason.

A second cost is that the barrel hides where a symbol actually lives. If you are debugging the framework itself, or reading its source, you will find `Injectable` defined in `decorators/core/injectable.decorator.ts`, not in a file called `common.ts`. The barrel is a convenience layer, not the implementation. Knowing this makes reading the source far less confusing.

The lesson is not that barrels are bad. It is that a flat import surface is a promise the framework makes to you: you will never have to remember which subpath a decorator lives in. That promise is worth more than the marginal bundle-size savings, which is why `@nestjs/common` has stayed flat across major versions.

## 中文

打開幾乎任何一個 NestJS 檔案，import 那行看起來都一樣：`import { Module, Controller, Injectable, Inject } from '@nestjs/common'`。這不是偷懶，而是刻意的設計決定。`@nestjs/common` 是一個 barrel module（桶式模組）：單一的套件入口，把定義在許多內部檔案裡的符號重新匯出。當你從它 import，TypeScript 編譯器和 Node 的模組解析器都只去一個地方，框架內部就可以自由重組，而不會弄壞你的 import。

實際的好處是，你的 import 語句變成了一份「這個檔案在做什麼」的地圖。一個 import `Module` 和 `Injectable` 的檔案屬於基礎設施。一個 import `Controller`、`Get`、`Post`、`Body`、`Param` 的檔案是面向 HTTP 的。一個 import `Injectable` 和 `InjectRepository` 的檔案是持久層。你只要看檔案開頭，就能在讀任何一行邏輯之前預測它的角色。

這裡有一個隱微的代價。因為 `@nestjs/common` 是 barrel，不會積極做 tree-shaking 的打包工具可能會把比你實際用到更多的程式碼拉進來。在伺服器端 Node 這很少要緊，因為行程只啟動一次；但在 serverless 部署裡就重要了，冷啟動是以幾百毫秒計的。有些團隊就是為此把 import 拆到更小的入口點。

第二個代價是，barrel 掩蓋了符號真正住在哪裡。如果你在除錯框架本身，或在讀它的原始碼，你會發現 `Injectable` 定義在 `decorators/core/injectable.decorator.ts`，而不是一個叫 `common.ts` 的檔案。barrel 是便利層，不是實作本身。知道這件事，讀原始碼時會少很多困惑。

這堂課不是說 barrel 不好。而是說：扁平的 import 介面是框架對你許下的承諾——你永遠不必去記某個 decorator 住在哪個子路徑。這個承諾比邊際的 bundle 大小節省更有價值，這就是為什麼 `@nestjs/common` 在各大版本之間一直保持扁平。

## Key Takeaway

A flat import surface is a promise: you never have to remember where a decorator lives, and the framework keeps the freedom to move it.

## Related Concepts
- Barrel exports and module resolution
- Tree-shaking and cold starts

## Diagram
```mermaid
flowchart TD
    A[Your File] --> B[Import from nestjs common]
    B --> C[Barrel Entry Point]
    C --> D[Reexported Symbols]
    D --> E[Module]
    D --> F[Controller]
    D --> G[Injectable]
    D --> H[Inject]
    E --> I[Internal Source Files]
    F --> I
    G --> I
    H --> I
```
