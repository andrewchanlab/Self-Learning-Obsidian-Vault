---
title: "2026-12-13 - Prisma - Learning Point 147"
tags:
  - learning
  - prisma
created: 2026-12-13
---

# Prisma's Preview Features: How to Adopt Unstable APIs Without Breaking Production

## English

Prisma gates certain features behind a `previewFeatures` list in the `generator` block. You write something like `previewFeatures = ["relationJoins", "fullTextSearchPostgres"]`, then run `prisma generate`, and the client gains new capabilities or changes existing behaviour. The important word is "preview" — these APIs can change shape between minor versions, be renamed, or be removed entirely. The Prisma changelog usually flags this, but if you are not reading it, a `npm update` can quietly break your build.

The right way to think about preview features is as a negotiation between you and the library. You are agreeing to accept an unstable contract in exchange for a capability you need now. That is a reasonable trade in many cases — for example, `relationJoins` changes how relations are loaded (using LATERAL joins in Postgres instead of separate queries), which can be a significant performance win for nested reads. But it also changes the SQL Prisma emits, which means your query plans and indexes may need to change too. Adopting a preview feature is not a one-line change; it is a performance and correctness review.

A practical discipline: pin the Prisma version exactly in `package.json` (no caret) when you have preview features enabled. A caret range lets `npm install` pull a newer minor version, which may have renamed or altered a preview API. If you need the flexibility of a range, use a tilde and lock the minor version, and rely on your lockfile plus CI to catch drift. Treat the preview feature list the way you treat experimental compiler flags — visible, documented, and reviewed whenever you touch the generator block.

The other trap is that preview features are not uniformly mature. Some have been in preview for years and are effectively stable (the community treats them as such), while others are genuinely experimental and may have known bugs. The `previewFeatures` list does not tell you which is which. The way to find out is to read the release notes for the feature you are considering, look at open issues tagged with it, and — most importantly — test the specific behaviour you depend on with an integration test against a real database. If the feature is critical to your product, that test is your safety net when a minor version changes something.

Finally, remember that a preview feature can graduate to stable, at which point you should remove it from the list. Leaving it in is usually harmless (Prisma warns and ignores it), but it adds noise and can hide the fact that the behaviour is now on by default. The healthy lifecycle is: enable to evaluate, test the specific behaviour, pin the version, monitor releases, and remove the flag when the feature stabilises. That keeps the generator block honest about what you are actually relying on.

## 中文

Prisma 將某些功能收埋喺 `generator` 區塊嘅 `previewFeatures` 清單後面。你會寫類似 `previewFeatures = ["relationJoins", "fullTextSearchPostgres"]`，然後跑 `prisma generate`，client 就會獲得新能力或者改變現有行為。關鍵詞係「preview」——呢啲 API 可以喺 minor 版本之間改變形狀、改名、甚至完全移除。Prisma 嘅 changelog 通常會標示，但如果你唔睇，一次 `npm update` 就可以靜靜雞整爆你嘅 build。

正確嘅思考方式係將 preview feature 當成你同函式庫之間嘅談判。你同意接受一個唔穩定嘅合約，換取你而家需要嘅能力。喺好多情況下呢個係合理嘅交易——例如 `relationJoins` 改變關係載入嘅方式（喺 Postgres 用 LATERAL join 代替分開嘅查詢），對巢狀讀取嚟講可以係顯著嘅效能提升。但佢亦改變咗 Prisma 發出嘅 SQL，即係你嘅查詢計劃同索引可能都要改。採用 preview feature 唔係改一行咁簡單；佢係一次效能同正確性審查。

一個實用嘅紀律：當你開咗 preview feature，喺 `package.json` 精確鎖定 Prisma 版本（唔用 caret）。Caret 範圍會令 `npm install` 拉較新嘅 minor 版本，可能改咗 preview API 嘅名或者行為。如果你需要範圍嘅彈性，用 tilde 鎖住 minor 版本，並且靠 lockfile 加 CI 捕捉偏移。將 preview feature 清單當成實驗性 compiler flag 咁對待——可見、有檔案、每次改 generator 區塊都審查。

另一個陷阱係 preview feature 嘅成熟程度唔一致。有啲喺 preview 好多年，實際上已經穩定（社群都當佢穩定），有啲就真係實驗性、可能有已知 bug。`previewFeatures` 清單唔會話你知邊個係邊個。要知道就要讀你考慮緊嗰個功能嘅 release notes、睇下標記住佢嘅 open issues，而最重要嘅係——用針對真實資料庫嘅整合測試去測你依賴嘅具體行為。如果個功能對你嘅產品係關鍵嘅，嗰個測試就係 minor 版本改嘢時你嘅安全網。

最後，記住 preview feature 可以畢業成為穩定功能，嗰時你就應該將佢由清單移除。留喺度通常無害（Prisma 會警告然後忽略），但佢增加噪音，亦可能遮蓋咗「呢個行為而家預設開啟」嘅事實。健康嘅生命週期係：開啟嚟評估、測試具體行為、鎖定版本、監察 release、功能穩定後移除旗標。咁樣 generator 區塊先至會誠實反映你實際依賴緊咩。

## Key Takeaway

Preview features are a deliberate trade of stability for capability — pin your Prisma version when you enable them, test the specific behaviour against a real database, and remove the flag once the feature graduates to stable.

## Related Concepts
- The `generator` Block
- Prisma's Relation Joins Preview

## Diagram
```mermaid
flowchart TD
    A[Enable previewFeatures in generator block] --> B[Run prisma generate]
    B --> C[Client gains new capabilities]
    C --> D[Unstable contract accepted]
    D --> E[Pin Prisma version exactly]
    E --> F[CI and lockfile catch drift]
    D --> G[Minor version may rename or remove API]
    G --> H[Build breaks after npm update]
    F --> H
```
