---
title: "2026-11-25 - NestJS - Learning Point 94"
tags:
  - learning
  - nestjs
created: 2026-11-25
---

# Structuring a NestJS Project for Growth: Feature Folders, Boundaries and the Cost of Convenience

## English

`nest new` generates exactly one module, one controller, one service (plus `main.ts` and a spec file), and the default layout puts them in `src/` alongside each other; per-feature scaffolding such as `users.module.ts` comes from `nest generate resource`, not from the initial project. Early on this is fine. At scale, the shape of the folder tree starts to leak into the shape of the dependency graph — and the graph is what determines how painful change becomes. A common pattern that ages well is the feature folder: `src/users/` contains `users.module.ts`, `users.controller.ts`, `users.service.ts`, `dto/`, `entities/`, and any feature-specific helpers. Cross-cutting concerns live in `src/common/` (filters, guards, interceptors, pipes) and `src/config/` (configuration schemas). Infrastructure adapters — database, cache, message broker — sit in `src/infrastructure/` and are imported by feature modules, never the reverse.

The discipline that makes this work is one-directional imports. A feature module may import from `common` and `infrastructure`; `common` must not import from any feature; `infrastructure` must not import from `common` or features. When you break this — a guard in `common` that imports a user service, say — you create a cycle that TypeScript will not tolerate — a runtime-value import cycle is a compile error, and only genuine type-only imports (written as `import type`) are cycle-safe — while NestJS also will not resolve it at runtime, and you get the notorious `undefined` dependency error or a `Nest can't resolve dependencies` message that points at the wrong place. The folder tree is not decoration; it is a visualisation of the allowed edges.

A second lever is the public surface of a module. Every module decides what to `export`, and that list is its contract with the rest of the app. Exporting too much — a repository, an internal helper, a raw TypeORM entity — invites other features to couple to internals, and now a refactor inside `users` breaks `orders`. Export the minimum: typically the service, sometimes a small facade. Keep entities and repositories private to the module that owns them. When a feature needs data owned by another feature, it should call the owning service, not reach into its database tables. This is the same principle as microservice boundaries, applied inside a monolith.

Finally, resist the temptation to centralise too early. A giant `shared` module that everything imports becomes a change magnet: any edit forces recompilation and retesting of half the app, and it hides real coupling. Start with small, local duplication; extract to `common` only when the same logic appears three times and its contract is stable. The same applies to barrel files (`index.ts` re-exports): they are convenient but can mask circular imports and slow builds. Use them at module boundaries, not inside every folder. The goal is a tree where you can point at any file and say which layer it belongs to, and where deleting a feature folder leaves the rest of the app untouched.

## 中文

`nest new` 只會產生一個 module、一個 controller、一個 service（外加 `main.ts` 與一個 spec 檔），預設把他們並排放在 `src/` 下；像 `users.module.ts` 這種逐功能的骨架是 `nest generate resource` 產生的，不是初始專案產生的。初期這沒問題。規模一大，資料夾樹的形狀就開始滲入依賴圖的形狀——而依賴圖正是決定「改動有多痛」的東西。一個經得起時間考驗的常見模式是功能資料夾：`src/users/` 內含 `users.module.ts`、`users.controller.ts`、`users.service.ts`、`dto/`、`entities/` 及任何功能專屬的輔助檔。橫切關注點放在 `src/common/`（filter、guard、interceptor、pipe）與 `src/config/`（設定 schema）。基礎設施轉接器——資料庫、快取、訊息中介——放在 `src/infrastructure/`，由功能 module 匯入，方向絕不相反。

讓這套做法成立的紀律是單向匯入。功能 module 可以從 `common` 與 `infrastructure` 匯入；`common` 不得從任何功能匯入；`infrastructure` 不得從 `common` 或功能匯入。當你破壞這條規則——例如 `common` 裡某個 guard 匯入了 user service——你就造出一個 TypeScript 不會容許的循環——以值形式匯入的循環會是編譯錯誤，只有純型別匯入（寫成 `import type`）才是循環安全的——而 NestJS 在執行期同樣解不開，然後得到惡名昭彰的 `undefined` 依賴錯誤，或指向錯誤位置的 `Nest can't resolve dependencies` 訊息。資料夾樹不是裝飾；它是允許邊界的視覺化。

第二根槓桿是 module 的公開表面。每個 module 決定要 `export` 什麼，而那份清單就是它對全 app 其餘部分的契約。匯出太多——repository、內部輔助、原始 TypeORM entity——等於邀請其他功能耦合到內部細節，於是 `users` 內的一次重構就弄壞 `orders`。匯出最少：通常就是 service，有時加一個小 facade。entity 與 repository 保持私有，只給擁有它的 module 用。當某功能需要另一功能擁有的資料，它應呼叫擁有者的 service，而不是伸手進對方的資料表。這與微服務邊界是同一原則，只是套用在單體內部。

最後，抵制過早集中化。一個人人匯入的巨型 `shared` module 會變成改動磁鐵：任何編輯都迫使半個 app 重新編譯與重測，還掩蓋了真正的耦合。從小型、局部重複開始；當同一段邏輯出現三次且契約穩定，才抽到 `common`。barrel 檔（`index.ts` 再匯出）同理：方便，但會遮蔽循環匯入並拖慢建置。在 module 邊界用它，不要每個資料夾都用。目標是這樣一棵樹：你能指著任何檔案說出它屬於哪一層，而刪掉一個功能資料夾後，app 其餘部分毫髮無傷。

## Key Takeaway

Folder structure is a picture of the dependency graph, so keep imports one-directional, export the minimum, and delay centralisation until the contract is stable.

## Related Concepts
- Module boundaries and exports
- Monorepos and shared libraries

## Diagram
```mermaid
flowchart TD
    A[Feature Users Module] --> B[Common Filters Guards Interceptors]
    A --> C[Infrastructure Database Cache Broker]
    D[Feature Orders Module] --> B
    D --> C
    B --> E[No Feature Imports]
    C --> F[No Common or Feature Imports]
    A --> G[Exports Service Only]
    D --> G
```
