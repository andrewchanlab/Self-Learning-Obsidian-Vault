---
title: "2026-12-03 - Vite - Learning Point 117"
tags:
  - learning
  - vite
created: 2026-12-03
---

# The HMR Client API: import.meta.hot and the Contract You Sign When You Call It

## English

`import.meta.hot` is the only HMR-specific API most application code ever touches, and it is easy to use carelessly. When Vite transforms a module that references `import.meta.hot`, it injects a small runtime that gives that module an object with methods like `accept`, `dispose`, `prune`, `invalidate`, `data`, and `send`. Calling `import.meta.hot.accept()` with no arguments means "I can handle my own update — re-execute me in place and let whoever imported me keep their reference." That is a strong promise, and it is only true if the module's exports are stable across re-execution.

The most common mistake is accepting a module whose export is a class or a singleton. If you call `accept()` and the module re-executes, it produces a brand-new class object or a fresh instance, but importers still hold the old one. The result is two copies of your "singleton" living side by side — a bug that can look like duplicated event listeners or state that mysteriously resets. The safe pattern is to accept only pure, side-effect-free modules, or to hand the new export to the importer explicitly with `accept(callback)`, which receives the updated module namespace.

`import.meta.hot.dispose(cb)` is the mirror image: it registers a callback that runs just before the module is replaced, and it is where you should detach listeners, clear intervals, cancel subscriptions, or remove DOM nodes you added. Skipping dispose is the second most common source of HMR weirdness — you re-execute the module, add another listener, and now every event fires twice (then three times, then four).

`import.meta.hot.data` is a plain object that survives across updates of the same module. It is the idiomatic place to stash state you want to carry forward, like a counter or a cached fetch result, so that a hot update does not throw away what the user was doing. `invalidate()` is the escape hatch: it tells Vite "I cannot handle this, propagate the update to my importers," which is useful when a module's internal assumptions have changed too much to patch.

All of this is guarded by a check: in production builds, `import.meta.hot` is replaced with `undefined`, so the standard idiom is `if (import.meta.hot) { import.meta.hot.accept(...) }`. The bundler then tree-shakes the whole block away. Writing HMR code without that guard is a common way to ship a crash to production that only appears after a build — the dev server was perfectly happy, because the API existed there.

## 中文

`import.meta.hot` 是大多數應用程式碼唯一會碰到的 HMR 專屬 API，而它很容易被誤用。當 Vite 轉換一個引用到 `import.meta.hot` 的模組時，會注入一小段執行環境，讓該模組取得一個物件，上面有 `accept`、`dispose`、`prune`、`invalidate`、`data`、`send` 等方法。不帶參數呼叫 `import.meta.hot.accept()` 的意思是：「我能處理自己的更新——就地重新執行我，並讓匯入我的人保留原本的參照。」這是一個很強的承諾，只有當模組的匯出在重新執行後仍然穩定時才成立。

最常見的錯誤，是去接受一個匯出類別或單例的模組。若你呼叫 `accept()` 而模組重新執行，它會產生全新的類別物件或全新的實例，但匯入方手上仍握著舊的。結果就是你的「單例」同時存在兩份——這種 bug 可能表現為事件監聽器重複，或狀態莫名被重置。安全的做法是只接受純粹、無副作用的模組，或者用 `accept(callback)` 明確把新的匯出交給匯入方，該回呼會收到更新後的模組命名空間。

`import.meta.hot.dispose(cb)` 則是鏡像的另一半：它註冊一個回呼，在模組被替換之前執行，你應該在這裡卸除監聽器、清除計時器、取消訂閱，或移除自己加入的 DOM 節點。略過 dispose 是 HMR 怪象的第二大來源——你重新執行模組、又加了一個監聽器，於是每個事件都觸發兩次（接著三次、四次）。

`import.meta.hot.data` 是一個普通物件，會在同一個模組的多次更新之間存活。它是放置你想保留之狀態的慣用位置，例如計數器或快取的抓取結果，讓熱更新不會丟掉使用者正在做的事。`invalidate()` 則是逃生出口：它告訴 Vite「我處理不了，把更新往上傳給匯入我的人」，當模組的內部假設變動太大、無法就地修補時很有用。

以上全部都由一個檢查守護：在生產建置中，`import.meta.hot` 會被替換成 `undefined`，所以標準寫法是 `if (import.meta.hot) { import.meta.hot.accept(...) }`，打包器接著會把整個區塊 tree-shake 掉。不加上這層守護就寫 HMR 程式碼，是常見的把崩潰帶進生產的方式——而且只在建置後才出現，因為開發伺服器裡這個 API 明明存在，一切都很正常。

## Key Takeaway

Calling import.meta.hot.accept is a contract: you promise your module can be re-executed safely, and dispose plus the production guard are the parts people forget.

## Related Concepts
- HMR Boundaries and Accept Handlers
- Tree Shaking in Vite

## Diagram
```mermaid
flowchart TD
    A[Module references import meta hot] --> B[Vite injects HMR runtime]
    B --> C[accept with no args]
    B --> D[accept with callback]
    B --> E[dispose callback]
    B --> F[data object]
    C --> G[Reexecute in place]
    G --> H[Importer keeps old reference]
    E --> I[Detach listeners and state]
```
