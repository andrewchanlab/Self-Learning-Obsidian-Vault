---
title: "2026-12-12 - NestJS - Learning Point 144"
tags:
  - learning
  - nestjs
created: 2026-12-12
---

# Module Encapsulation Is Real: Why NestJS Providers Are Private by Default

## English

In most Node.js code, "module" means a file, and anything exported from that file is reachable from anywhere that imports it. NestJS uses a stronger idea borrowed from Angular: a module is a boundary, and a provider declared inside it is invisible to the rest of the application unless the module explicitly exports it. This is encapsulation enforced at runtime, not just a lint rule. If `OrdersModule` declares `OrdersService` but does not export it, then `BillingModule` cannot inject `OrdersService` — the container will throw an error at boot saying it cannot resolve the dependency, even though the class exists in the same process.

The reason this matters is that it makes the module graph a kind of compile-time (well, boot-time) contract. When you look at a module's `exports` array, you are looking at its public API. Everything else is an implementation detail that the module's author is free to rename, split, or delete without breaking consumers. That is a very different discipline from the typical Node habit of importing whatever file you like. In a large codebase, the difference between "I can import anything" and "I can only import what is exported" is the difference between a codebase that ages well and one that turns into a ball of mud.

A common pitfall is the circular feeling of "I need to use a service from another module, so I'll just import the class." Importing the class is not enough — the class must be registered as a provider in some module, and that module must export it, and your module must import that module. If any of those three links is missing, the container cannot wire it. This is why the error messages around missing providers are so common in NestJS projects: the fix is almost always to check the `exports` and `imports` arrays, not the class itself.

There is a deliberate trade-off here. Encapsulation adds ceremony: every service you want to share needs an export, every module that uses it needs an import. For small apps this feels like overhead. For large apps it is the only thing keeping the graph from collapsing into a fully connected mesh where every module depends on every other. The moment you have a hundred providers, the difference between "everything can see everything" and "only what is exported is visible" becomes the difference between being able to reason about the system and not.

A useful mental model: modules are like departments in a company. A department publishes a small set of services to the rest of the company (its exports) and keeps the rest internal. You can reorganise the internal staff freely as long as the published services keep working. If you find yourself wanting to export almost everything from a module, that is a signal that the module boundary is drawn in the wrong place — it is a bag of unrelated things, not a cohesive unit.

## 中文

在大多數 Node.js 程式碼裡，「模組」就是一個檔案，而從檔案匯出的東西，任何 import 它的地方都拿得到。NestJS 借用 Angular 的想法，採用了更強的概念：模組是一道邊界，模組內宣告的 provider 對應用程式其餘部分是不可見的，除非模組明確匯出它。這是執行期強制的封裝，不只是 lint 規則。如果 `OrdersModule` 宣告了 `OrdersService` 卻沒有匯出它，那麼 `BillingModule` 就無法注入 `OrdersService`——容器會在啟動時拋出錯誤說無法解析這個依賴，即使那個類別明明就在同一個行程裡。

這件事之所以重要，是因為它讓模組圖成為一種（啟動期的）契約。當你看到某個模組的 `exports` 陣列，你看到的就是它的公開 API。其餘一切都是實作細節，模組作者可以自由改名、拆分、刪除，而不會弄壞使用方。這跟 Node 世界「想 import 哪個檔案就 import 哪個檔案」的習慣非常不同。在大型程式碼庫裡，「我什麼都能 import」和「我只能 import 被匯出的東西」之間的差別，就是程式碼庫能不能好好老化、還是會變成爛泥的差別。

常見的陷阱是那種「我需要用另一個模組的服務，那就直接 import 這個類別吧」的直覺。光 import 類別是不夠的——這個類別必須在某個模組裡註冊成 provider，那個模組必須匯出它，而你的模組必須 import 那個模組。這三個環節少一個，容器就接不起來。這就是為什麼 NestJS 專案裡「找不到 provider」的錯誤那麼常見：解法幾乎永遠是去檢查 `exports` 和 `imports` 陣列，而不是檢查類別本身。

這裡有一個刻意的取捨。封裝帶來儀式感：每個你想共享的服務都需要一個 export，每個用到它的模組都需要一個 import。對小應用來說這像額外負擔；對大應用來說，這是唯一能阻止模組圖塌成「每個模組都依賴每個模組」的全連接網狀結構的東西。當你有上百個 provider 時，「什麼都看得到什麼」和「只有被匯出的才看得到」之間的差別，就是能不能推理整個系統的差別。

一個好用的心智模型：模組就像公司裡的部門。部門對公司其他部分公布一小組服務（它的 exports），其餘留在內部。只要公布的服務繼續可用，你就可以自由重整內部人員。如果你發現自己幾乎想把整個模組都匯出，那是一個訊號：這個模組的邊界畫錯地方了——它是一袋互不相關的東西，不是一個有凝聚力的單位。

## Key Takeaway

A NestJS module's exports array is its public API; everything else is private, and respecting that boundary is what keeps a large graph navigable.

## Related Concepts
- Module Graph
- Provider Visibility

## Diagram
```mermaid
flowchart TD
    A[OrdersModule] --> B[Declares OrdersService]
    A --> C[Exports OrdersService]
    D[BillingModule] --> E[Imports OrdersModule]
    E --> F[Can Inject OrdersService]
    C --> F
    B --> G[Private Not Injected]
    D --> H[Missing Import Boot Error]
```
