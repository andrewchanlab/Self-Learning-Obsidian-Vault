---
title: "2026-12-13 - Vite - Learning Point 146"
tags:
  - learning
  - vite
created: 2026-12-13
---

# The Module Graph's Reverse Edges: How Vite Knows Who Imports You

## English

Most people picture the module graph as a one-way street: a file imports other files, and Vite follows those arrows downward. But for hot updates to work, Vite also needs the reverse view — for any given file, which modules import it? That reverse edge is what turns a single save into a list of affected modules.

Concretely, when you edit `Button.jsx`, Vite does not need to recompile every file in the project. It looks up the importers of `Button.jsx` in the graph, walks upward, and asks at each step: does this importer accept an update for the changed module via `import.meta.hot.accept`? If yes, the walk stops there and only that importer plus its direct dependents get a fresh copy. If no, the walk continues up the tree until it either finds an accepting parent or reaches the HTML entry point — at which point Vite gives up and falls back to a full page reload.

The data structure that makes this cheap is an adjacency map keyed by module id, where each entry stores both its imported modules (forward edges) and its importers (reverse edges). When a file is deleted or a dependency is removed from an import statement, Vite must prune the reverse edge from the old target, otherwise the graph would slowly accumulate phantom links to files that no longer import anything. This is why you sometimes see a stale module still triggering a recompile after you removed its last import — the reverse edge was not cleaned up until the next full invalidation.

The practical consequence is that HMR boundaries are not just a client-side concept. They are a property of the graph shape. A component that is imported by fifty places but accepts its own updates is cheap to hot-update; a utility file imported by fifty places that accepts nothing is expensive, because the walk can only terminate at the entry and forces a reload. Designing your imports with this in mind — keeping pure utilities at the leaves and making components accept their own module — is what makes a large codebase feel snappy in development.

If you ever want to inspect this graph, Vite exposes it on the dev server object returned by `createServer` from the Node API: `server.moduleGraph` has methods to look up a module by id and read its `importers` and `importedModules` sets. That is the same structure HMR uses internally, so reading it is the most direct way to understand why a particular save triggered the update it did.

## 中文

大部分人想像中的模組圖是一條單行道：某個檔案 import 其他檔案，Vite 就沿著這些箭頭往下走。但要讓熱更新運作，Vite 還需要反過來的視角——對任何一個檔案來說，究竟是哪些模組 import 它？這條反向邊就是把「存一次檔」變成「一份受影響模組清單」的關鍵。

具體來說，當你編輯 `Button.jsx`，Vite 不需要把專案裡每個檔案都重新編譯。它會在圖裡查出誰 import 了 `Button.jsx`，沿著反向邊往上走，每一步都問：這個 importer 有沒有透過 `import.meta.hot.accept` 接受被改動模組的更新？如果有，往上走就到這裡為止，只有這個 importer 以及它直接的依賴者會拿到新版本。如果沒有，就往上一層繼續走，直到找到願意接受的父模組，或者走到 HTML 入口點——到那一步 Vite 就放棄，退回整頁重新載入。

讓這件事便宜的資料結構，是一個以模組 id 為 key 的相鄰表（adjacency map），每個條目同時存它 import 的模組（正向邊）和 import 它的模組（反向邊）。當某個檔案被刪除、或某條 import 陳述被移除時，Vite 必須把舊目標身上的反向邊剪掉，否則這張圖會慢慢累積指向「已經沒有任何東西 import 它」的幽靈連結。這就是為什麼你有時會看到某個模組在你拿掉最後一條 import 之後，仍然觸發重新編譯——那條反向邊要等到下一次完整失效（full invalidation）才被清掉。

實務上的後果是：HMR 邊界不只是客戶端的概念，它其實是圖形狀本身的性質。一個被五十個地方 import、但自己接受更新的元件，熱更新起來很便宜；一個被五十個地方 import、卻什麼都不接受的工具檔案就很貴，因為往上走只能終止在入口，逼出一次重新載入。帶著這個觀念設計你的 import——把純工具函式留在葉節點、讓元件接受自己的模組——正是讓大型程式庫在開發時仍然滑順的秘訣。

如果你想親眼看看這張圖，Vite 在 Node API 的 `createServer` 回傳的 dev server 物件上就把它暴露出來了：`server.moduleGraph` 有方法可以依 id 查出模組，並讀取它的 `importers` 和 `importedModules` 集合。那就是 HMR 內部用的同一個結構，所以直接讀它，是理解「為什麼這次存檔會觸發這種更新」最直接的方式。

## Key Takeaway

The module graph stores reverse edges (importers) as well as forward edges, and HMR walks those reverse edges upward until it finds a module that accepts the update or hits the entry point.

## Related Concepts
- Hot Module Replacement
- Module Graph

## Diagram
```mermaid
flowchart TD
    A[Edit Button jsx] --> B[Look up module id]
    B --> C[Find importers via reverse edges]
    C --> D{Importer accepts update}
    D -->|yes| E[Stop walk hot update]
    D -->|no| F[Walk up to parent]
    F --> G{Entry point reached}
    G -->|no| C
    G -->|yes| H[Full page reload]
```
