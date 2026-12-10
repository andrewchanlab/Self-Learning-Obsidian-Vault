---
title: "2026-12-09 - NestJS - Learning Point 135"
tags:
  - learning
  - nestjs
created: 2026-12-09
---

# The NestJS Module as a Boundary: What Exports Actually Promise

## English

A NestJS module is often described as a 'feature bundle', but its more important role is as a visibility boundary. The `providers` array declares what exists inside the module; the `exports` array declares what outside modules are allowed to inject. Anything not exported is private — even if another module imports the module that owns it, it cannot see the unexported provider. This is not a suggestion or a lint rule; the injector will throw at boot time if you try. That hard failure is the whole point: the module graph is the only place in a NestJS app where 'you are not allowed to touch this' is enforced by the runtime.

Think of it like a building. `imports` are the doors you walk through to reach other rooms. `providers` are the furniture inside your room. `exports` are the items you place in the doorway for others to borrow. If a colleague wants your stapler and it is not in the doorway, they cannot reach into your room — they get a boot error, not a silent `undefined`. This is a stronger guarantee than most Node.js codebases offer, where any file can `require` any other file if the path is right.

The subtle part is what an export actually promises. When you export a provider, you are saying two things: (1) other modules may inject it, and (2) you will keep its public shape stable enough that they can. That second promise is where boundaries leak. If `OrdersModule` exports `OrdersService` and `BillingModule` injects it, then every method `BillingModule` calls becomes part of `OrdersService`'s contract. Rename a method, change a return type, or split the service in two, and you have broken a module you may not even have looked at recently. The fix is usually to export a narrower provider — a dedicated facade or a small interface-shaped service — rather than the whole kitchen sink.

There is also a difference between re-exporting and forwarding. If `SharedModule` imports `DatabaseModule` and re-exports it, then anyone importing `SharedModule` also gets `DatabaseModule`'s exports. This is convenient but dangerous: it makes `SharedModule` a transitive gateway, and consumers can reach deep into your graph without knowing it. A useful discipline is that re-export only infrastructure modules (config, logging, database) and never feature modules — feature modules should be imported explicitly so the dependency is visible in the file that actually needs it.

Finally, remember that exports do not control runtime behaviour, only injection visibility. A provider that is not exported can still be used inside its own module by any controller or service there. The boundary is about who can ask for an instance, not about who can call methods on an instance they already have. If a controller in `OrdersModule` hands an `OrdersService` instance to something else at runtime (say, via an event payload), the module boundary does not stop it. Exports are a compile-and-boot-time contract, and treating them as a runtime sandbox will lead to surprises.

## 中文

NestJS 模組常被形容為「功能打包」，但它更重要的角色是可見性邊界。`providers` 陣列宣告模組內有什麼存在；`exports` 陣列宣告外部模組可以注入什麼。任何未被匯出的都是私有的 — 即使另一個模組匯入了擁有它的模組，也看不到未匯出的 provider。這不是建議或 lint 規則；若你嘗試，注入器會在啟動時拋錯。這種硬性失敗正是重點：模組圖是 NestJS 應用中唯一由執行環境強制執行「你不能碰這個」的地方。

可以想像成一座建築。`imports` 是你走過去其他房間的門；`providers` 是你房間內的傢俬；`exports` 是你放在門口供人借用的東西。如果同事想借你的釘書機，而它不在門口，他們不能伸手進你房間 — 他們會得到啟動錯誤，而不是靜默的 `undefined`。這比大多數 Node.js 程式碼庫提供的保證更強：在那些庫裡，只要路徑對，任何檔案都可以 `require` 任何其他檔案。

微妙之處在於匯出實際承諾了什麼。當你匯出一個 provider，你在說兩件事：(1) 其他模組可以注入它；(2) 你會維持它的公開形狀足夠穩定，讓他們能這樣做。第二個承諾就是邊界洩漏之處。如果 `OrdersModule` 匯出 `OrdersService`，而 `BillingModule` 注入它，那麼 `BillingModule` 呼叫的每個方法都成為 `OrdersService` 契約的一部分。改個方法名、改個回傳型別、或把服務一分為二，你就破壞了一個你最近可能根本沒看過的模組。解法通常是匯出更窄的 provider — 一個專用 facade 或小型介面形狀的服務 — 而不是整個大雜燴。

另外，再匯出（re-export）與轉發（forwarding）有分別。如果 `SharedModule` 匯入 `DatabaseModule` 並再匯出它，那麼任何匯入 `SharedModule` 的人也會得到 `DatabaseModule` 的匯出。這很方便但危險：它令 `SharedModule` 成為一個遞移閘道，消費者可以在不知情下深入你的依賴圖。一個有用的紀律是：只再匯出基礎設施模組（config、logging、database），永不匯出功能模組 — 功能模組應該被明確匯入，令依賴在真正需要它的檔案中看得見。

最後，記住匯出只控制注入可見性，不控制執行時行為。一個未匯出的 provider 仍可被其自身模組內的任何控制器或服務使用。邊界是關於誰可以要求一個實例，而不是誰可以呼叫一個已持有實例上的方法。如果 `OrdersModule` 的控制器在執行時把 `OrdersService` 實例交給其他東西（例如透過事件 payload），模組邊界不會阻止它。匯出是編譯與啟動時的契約；把它當成執行時沙盒會帶來意外。

## Key Takeaway

Exports are a boot-time visibility contract: export the narrowest provider that outside modules actually need, and never treat the module boundary as a runtime sandbox.

## Related Concepts
- Module exports and visibility
- Facade pattern in services

## Diagram
```mermaid
flowchart TD
    A[OrdersModule providers] --> B[OrdersService]
    A --> C[InternalHelper]
    B --> D[exports array]
    C --> E[stays private]
    D --> F[BillingModule imports]
    F --> G[BillingService injects]
    G --> H[Boot error if not exported]
```
