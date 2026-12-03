---
title: "2026-12-03 - Prisma - Learning Point 116"
tags:
  - learning
  - prisma
created: 2026-12-03
---

# The `generator` Block: Output Paths, Preview Features and the Client You Actually Get

## English

Right below the datasource sits the `generator` block, usually a short one: `provider = "prisma-client-js"`, sometimes an `output` path, and occasionally a `previewFeatures` list. It looks trivial, but it is the switchboard between your schema and the code your editor autocompletes. When you run `prisma generate`, Prisma reads the schema and writes a client — a directory of JavaScript plus a large `.d.ts` type declaration file — into `node_modules/.prisma/client` by default, or wherever `output` points. That directory is what `import { PrismaClient } from '@prisma/client'` re-exports.

The `output` field matters more than it used to. In older setups the client was always generated into `node_modules`, which meant a fresh `npm install` could wipe it and break your build until you regenerated. Newer versions of Prisma encourage an explicit output path (often something like `../src/generated/prisma`), which makes the generated code a visible part of your source tree, easier to commit or ignore deliberately, and easier to reason about in a monorepo. If you have ever seen 'PrismaClient did not initialise' after a clean install, you have met the consequence of an implicit output path.

`previewFeatures` is the other lever. Some capabilities ship behind a flag before they become stable — historically things like driver adapters, full-text search indexes, or multi-schema support appeared this way. Enabling a preview feature changes what the schema language accepts and what the generated types expose, so it is a schema-level decision that every teammate inherits. Treat it as a small piece of technical debt with an expiry date: preview features can change shape between minor versions, and a feature that was preview may later become default or be replaced.

The generator block also determines the engine type in recent versions. You may see `engineType = "library"` or a binary/client engine choice, which affects how the query engine is packaged and whether it runs in-process or as a separate binary. That choice has real consequences for bundlers, Docker images and serverless cold starts, even though it is one short line in the schema.

A good review habit: when a pull request touches the generator block, ask why. A changed `output` path or a new preview feature is not cosmetic — it changes what gets built, what gets shipped, and what your teammates' editors will understand after they pull.

## 中文

在 datasource 之下就是 `generator` 區塊，通常很短：`provider = "prisma-client-js"`，有時加一個 `output` 路徑，偶爾加一個 `previewFeatures` 清單。它看似微不足道，但它是 schema 與你編輯器自動完成程式碼之間的切換板。當你執行 `prisma generate`，Prisma 會讀取 schema 並寫出一個客戶端——一個包含 JavaScript 以及一個大型 `.d.ts` 型別宣告檔的目錄——預設寫入 `node_modules/.prisma/client`，或寫入 `output` 所指的地方。那個目錄就是 `import { PrismaClient } from '@prisma/client'` 所重新匯出的東西。

`output` 欄位比以往更重要。在較舊的設定中，客戶端總是產生到 `node_modules`，這意味著一次全新的 `npm install` 可能把它清掉，令你的建置失敗，直到你重新產生為止。較新版本的 Prisma 鼓勵使用明確的輸出路徑（通常是類似 `../src/generated/prisma` 的地方），令產生的程式碼成為原始碼樹中看得見的一部分，更容易刻意提交或忽略，在 monorepo 中也更容易理解。如果你曾在乾淨安裝後見過「PrismaClient 未初始化」的錯誤，你就是遇到了隱含輸出路徑的後果。

`previewFeatures` 是另一個槓桿。有些能力在穩定之前會以旗標形式推出——歷史上 driver adapter、全文搜尋索引或多 schema 支援等，都曾以這種方式出現。啟用一個預覽功能會改變 schema 語言接受什麼，以及產生的型別暴露什麼，所以它是 schema 層級的決定，每位隊友都會繼承。把它視為一件有到期日的技術債：預覽功能可能在次要版本之間改變形態，而一個預覽功能日後可能變成預設，或被取代。

在較新的版本中，generator 區塊也決定引擎類型。你可能會見到 `engineType = "library"` 或某種 binary／client 引擎的選擇，這會影響查詢引擎如何打包，以及它是在同一個進程內運行，還是作為獨立二進位檔運行。這個選擇對打包工具、Docker 映像和 serverless 冷啟動有實質後果，儘管它在 schema 中只是一行短字。

一個良好的審查習慣：當一個 pull request 改動 generator 區塊時，問一問為什麼。改變 `output` 路徑或加入新的預覽功能並非裝飾——它改變了什麼會被建置、什麼會被部署，以及隊友們拉取之後編輯器會理解什麼。

## Key Takeaway

The generator block decides where your client lands and which features the schema exposes, so it is a build-time contract rather than harmless boilerplate.

## Related Concepts
- The client generation step
- Preview features and versioning

## Diagram
```mermaid
flowchart TD
    A[Schema file] --> B[generator block]
    B --> C[provider prisma client js]
    B --> D[output path]
    B --> E[previewFeatures list]
    C --> F[prisma generate]
    D --> F
    E --> F
    F --> G[Generated client directory]
    G --> H[PrismaClient import]
```
