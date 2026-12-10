---
title: "2026-12-11 - Vite - Learning Point 140"
tags:
  - learning
  - vite
created: 2026-12-11
---

# The Browser's Module Graph Is Not Vite's Module Graph

## English

When Vite serves your source over HTTP, the browser builds its own module graph by following every import statement it receives. This graph has rules Vite's internal graph does not share: the browser fetches each module exactly once per URL, caches it by that URL string, and refuses to load the same module twice under different specifiers. That is why Vite rewrites your imports into absolute, query-suffixed URLs — every distinct URL becomes a distinct node in the browser's graph, and the browser has no way to know two URLs point at the same file unless the strings match.

This matters most when you have duplicate copies of a module. Suppose a component imports lodash from your app code, and a linked workspace package also imports lodash. If both resolve to the same pre-bundled URL, the browser loads one copy and shares it. If they resolve to different URLs — say, one to /node_modules/.vite/deps/lodash.js and another to a raw source path — the browser loads two copies, and now you have two module instances with separate state. That is how you get the classic 'two copies of the same singleton' bug: two Vue instances, two React contexts, two event buses that cannot hear each other.

Vite's dependency pre-bundling exists largely to prevent this. By collapsing each dependency into a single file with a stable URL, Vite guarantees that every importer in your app points at the same browser URL for that dependency, so the browser shares one instance. The two-tree model (your source in one tree, dependencies in another) is not just a performance trick — it is a correctness mechanism that keeps the browser's module graph aligned with the mental model of 'one package, one instance'.

The browser's graph also has no notion of invalidation. Once a module is loaded, it stays loaded until the page reloads. Vite's HMR works around this by sending the browser a message over the WebSocket channel; the client runtime then re-fetches the updated module URL (with a new version query), evaluates it, and asks the previous module to hand over state via import.meta.hot.accept. If no module in the chain accepts the update, the client falls back to a full page reload — because the browser cannot replace a module in place.

Practical consequences: when debugging 'why is this module loaded twice', open the Network panel and look at the URLs, not the source. Two different URL strings for the same package are two different modules. When a library misbehaves only in dev, suspect a duplicated instance before suspecting Vite itself. And when you write a plugin that rewrites import paths, remember that changing the URL string changes the browser's identity for that module — for better or worse.

## 中文

當 Vite 透過 HTTP 把原始碼送到瀏覽器，瀏覽器會根據收到的每一個 import 語句，自行建立一套模組圖（module graph）。這套圖與 Vite 內部的圖規則不同：瀏覽器對每個 URL 只抓取一次、以該 URL 字串作為快取鍵，並且不會把不同 specifier 指向的同一檔案視為同一個模組。這正是 Vite 要把你的 import 改寫成絕對、帶 query 字尾的 URL 的原因——每個不同的 URL 在瀏覽器的圖裡就是一個不同的節點，除非字串完全相同，瀏覽器無從得知兩個 URL 指向同一個檔案。

最明顯的影響出現在「同一個模組出現多份副本」的時候。假設你的應用程式碼 import lodash，而一個連結的工作區套件也 import lodash。如果兩者都解析到同一個預先打包（pre-bundle）的 URL，瀏覽器只載入一份並共用。如果解析到不同 URL——例如一個是 /node_modules/.vite/deps/lodash.js，另一個是原始碼路徑——瀏覽器就會載入兩份，於是出現兩個各自持有狀態的模組實例。這就是經典的「同一個 singleton 卻有兩份」bug：兩個 Vue 實例、兩個 React context、兩條彼此聽不到的 event bus。

Vite 的依賴預先打包（dependency pre-bundling）很大程度上就是為了避免這種情況。它把每個依賴壓縮成單一檔案、給予穩定 URL，確保應用程式裡所有 importer 都指向同一個瀏覽器 URL，因此瀏覽器只會共用一份實例。所謂的兩棵樹模型（你的原始碼一棵、依賴另一棵）不只是效能技巧，更是正確性機制，讓瀏覽器的模組圖與「一個套件、一個實例」的心智模型保持一致。

瀏覽器的圖也沒有「失效」（invalidation）的概念。模組一旦載入，就會一直留在記憶體中，直到頁面重新載入。Vite 的 HMR 是繞道而行：透過 WebSocket 通道送訊息給瀏覽器，客戶端 runtime 再以新的版本 query 重新抓取更新後的模組 URL、重新求值，並要求舊模組透過 import.meta.hot.accept 交接狀態。如果更新鏈上沒有任何模組接受這次更新，客戶端就退回整頁重新載入——因為瀏覽器無法就地替換模組。

實務上的結論：當你懷疑「為什麼這個模組被載入兩次」，請打開 Network 面板看 URL，而不是看原始碼。同一個套件出現兩個不同 URL 字串，就是兩個不同模組。當某個函式庫只在 dev 環境出錯，先懷疑重複實例，再懷疑 Vite 本身。而當你寫外掛改寫 import 路徑時，請記住：改變 URL 字串就等於改變瀏覽器對該模組的身份認定——可能變好，也可能變壞。

## Key Takeaway

The browser caches modules by URL string, so Vite's URL rewriting is what keeps one package from becoming two separate instances in the browser's module graph.

## Related Concepts
- Dependency Pre-Bundling
- The Client-Side Module Cache

## Diagram
```mermaid
flowchart TD
    A[App source imports lodash] --> B[Vite rewrites to absolute URL]
    C[Linked package imports lodash] --> B
    B --> D[Browser fetches each URL once]
    D --> E{Same URL string}
    E -->|yes| F[One shared instance]
    E -->|no| G[Two separate instances]
    G --> H[Singleton state bug]
    F --> I[Prebundling guarantees one URL]
```
