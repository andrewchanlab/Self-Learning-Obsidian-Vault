---
title: "2026-12-10 - NestJS - Learning Point 138"
tags:
  - learning
  - nestjs
created: 2026-12-10
---

# The `@nestjs/common` Re-Export Trick: Why Your Imports All Come From One Place

## English

Look at the top of almost any NestJS file and you will see a single, suspiciously long import: `import { Injectable, Controller, Get, Body, UseGuards, HttpException } from '@nestjs/common';`. That is not an accident of style — it is a deliberate design decision that `@nestjs/common` is a barrel package re-exporting the public surface of several internal packages (`@nestjs/core`, `@nestjs/microservices` types, and the shared decorator utilities) behind a stable façade.

The benefit is versioning. If you import `Injectable` from `@nestjs/common`, the framework maintainers are free to move its implementation between internal modules, rename files, or split packages, without breaking your code. The cost is that tree-shaking tools have a harder time pruning unused exports, and a single import line can pull in a surprisingly large slice of the framework at build time. In practice this rarely matters for a server-side app, but it does show up in cold-start measurements for serverless deployments.

A second consequence is that the barrel is where the framework's public contract lives. If a symbol is not exported from `@nestjs/common`, it is not meant to be imported by your code — even if you can reach it via a deep path like `@nestjs/core/router/router-explorer`. Deep imports work, but they bind you to internal structure that changes between minor versions. When the docs say 'do not import from internal paths', this is the reason: the barrel is the promise, the internals are the implementation.

The same pattern repeats at the package level. `@nestjs/typeorm`, `@nestjs/passport`, `@nestjs/swagger` each expose their own barrel, and mixing them into a single import from different deep paths is a common source of 'two copies of the same class' bugs — for example, `instanceof` checks failing because a decorator was loaded from two different module instances. If you ever see `Cannot find module` or `X is not a constructor` errors that make no sense, check whether you accidentally imported a class from a deep path in one file and from the barrel in another.

So the next time you write that long import line, remember: it is doing real work. It is the boundary between 'supported API' and 'internal detail', and staying on the supported side is what makes upgrading NestJS across major versions tractable.

## 中文

打開幾乎任何一個 NestJS 檔案，你都會看到一行長得可疑的 import：`import { Injectable, Controller, Get, Body, UseGuards, HttpException } from '@nestjs/common';`。這不是風格上的巧合，而是刻意的設計：`@nestjs/common` 是一個 barrel package（匯總再匯出的套件），把好幾個內部套件（`@nestjs/core`、`@nestjs/microservices` 的型別、以及共用的 decorator 工具）的公開介面，重新匯出在一個穩定的 façade 後面。

好處是版本演進。當你從 `@nestjs/common` 匯入 `Injectable`，框架維護者就能自由地把它的實作在內部模組之間搬移、改檔名、或拆分套件，而不會破壞你的程式碼。代價是 tree-shaking 工具較難剪掉未使用的匯出，一行 import 在 build 時可能拉進相當大一塊框架。對伺服器端應用來說這通常無關緊要，但在 serverless 部署的 cold start 量測上就會現形。

第二個後果是：這個 barrel 就是框架公開契約的所在。若某個符號沒有從 `@nestjs/common` 匯出，就代表它不該被你的程式碼匯入 — 即使你可以透過像 `@nestjs/core/router/router-explorer` 這種深層路徑碰到它。深層 import 能用，但它把你綁在會在 minor 版本間變動的內部結構上。文件說「不要從內部路徑 import」，原因正是如此：barrel 是承諾，內部是實作。

同樣的模式在套件層級重複。`@nestjs/typeorm`、`@nestjs/passport`、`@nestjs/swagger` 各自有自己的 barrel，而把它們混著從不同深層路徑 import，是「同一個 class 出現兩份」這類 bug 的常見來源 — 例如 `instanceof` 檢查失敗，因為某個 decorator 是從兩個不同的 module instance 載入的。如果你看到莫名其妙的 `Cannot find module` 或 `X is not a constructor` 錯誤，先檢查是不是某個檔案從深層路徑 import、另一個檔案從 barrel import。

所以下次你寫下那行長長的 import 時，記得：它真的在做工。它是「受支援的 API」與「內部細節」之間的分界線，而待在受支援的這一側，正是讓你能跨 major 版本升級 NestJS 的關鍵。

## Key Takeaway

The single long import from `@nestjs/common` is the framework's public contract — staying on the barrel side is what makes major upgrades survivable.

## Related Concepts
- The NestJS Module as a Boundary: What Exports Actually Promise
- Reading the NestJS Source: How to Answer 'What Does the Framework Actually Do?'

## Diagram
```mermaid
flowchart TD
    A[Your App Code] --> B[Import from nestjs common]
    B --> C[Barrel Facade]
    C --> D[Core Internals]
    C --> E[Microservices Types]
    C --> F[Decorator Utilities]
    D --> G[Stable Public Contract]
    E --> G
    F --> G
    G --> H[Safe Versioning]
```
