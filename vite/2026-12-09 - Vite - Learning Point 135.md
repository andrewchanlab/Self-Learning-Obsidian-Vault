---
title: "2026-12-09 - Vite - Learning Point 135"
tags:
  - learning
  - vite
created: 2026-12-09
---

# The Dev Server as a Compiler That Never Finishes

## English

A traditional build tool is a batch compiler: you give it a whole program, it produces a whole output, and then it stops. Vite's dev server is the opposite shape. It is a long-lived process that holds a partial program in memory and compiles only the fragments the browser asks for, one HTTP request at a time. This is why the mental model of 'build then serve' fails when reasoning about dev behaviour. There is no build. There is a server that answers questions of the form 'give me module X, transformed for this browser', and it answers as many as the page needs, in whatever order the browser discovers them.

Think of it like a librarian who never catalogues the whole library. Instead, when you ask for a book, they fetch that one book, translate it into your language on the spot, and hand it over. If the book references another book, you go back and ask for that one too. The library is never fully translated; only the path you actually walked is. This is why Vite's cold start is fast regardless of project size: the amount of work is proportional to the modules the first page loads, not to the size of the repository. A ten-thousand-file project and a hundred-file project can both boot in roughly the same time if the entry page imports a similar number of modules.

The cost of this design is that the compiler is always running, and it must be correct at every instant. When you save a file, the server must invalidate exactly the right nodes in its in-memory module graph, re-transform them on the next request, and tell the browser which modules to re-fetch. It must also handle the case where a request arrives mid-invalidation, or where two saves race, or where a file is deleted while a request for it is in flight. A batch compiler never has to think about any of this because it never observes the world changing underneath it. This is the hidden complexity that makes a dev server much harder to write than a bundler, and it is why subtle dev-only bugs (stale modules, phantom files, double transforms) exist at all.

The second consequence is that the dev server has no global view. It cannot tree-shake, because tree-shaking requires knowing every module that exists and every export that is used, and the server only knows what has been requested so far. It cannot do whole-program optimisations like constant propagation across files, because those require a closed world. It cannot even reliably tell whether an export is used, because a module it has never served might import it later. Everything the dev server does is local and incremental, which is why the production build exists as a separate, closed-world pass.

This is also why the dev server's output is not a product. It is a stream of answers to questions, and the questions depend on the browser's behaviour: which modules it fetches eagerly, which lazily, in what order, with what caching. Two browsers can walk the same app and produce different request sequences. The build, by contrast, is deterministic: same input, same output, every time. Treating the dev server as a compiler that never finishes is the cleanest way to remember why some things (tree-shaking, minification, chunking) simply cannot happen there, and why you should never judge your bundle size by what the dev server sends.

## 中文

傳統 build 工具係批次編譯器：你俾佢一整個程式，佢產生一整個輸出，然後就停。Vite 嘅 dev server 形狀剛剛相反。佢係一個長壽命嘅 process，喺記憶體裡面持住一個局部嘅程式，只編譯瀏覽器要求嘅碎片，一次一個 HTTP 請求。呢個就係點解用「先 build 再 serve」嘅心智模型去推理 dev 行為會失效。根本冇 build。有的係一個 server，回答「俾我模組 X，為呢個瀏覽器轉換好」呢類問題，而佢會答幾多次，視乎頁面需要幾多，次序就係瀏覽器發現佢哋嘅次序。

想像一個永遠唔會為成間圖書館編目錄嘅圖書館員。你問佢攞一本書，佢就攞嗰一本，即場翻譯成你嘅語言，交俾你。如果本書引用另一本書，你就返去再問嗰本。成間圖書館永遠唔會完整翻譯，只有你真正行過嘅路徑先會被翻譯。呢個就係點解 Vite 嘅冷啟動咁快，同專案大小無關：工作量正比於首頁載入嘅模組數量，唔係 repository 嘅大小。一個一萬個檔案嘅專案同一個一百個檔案嘅專案，只要入口頁 import 嘅模組數量相近，啟動時間可以差唔多。

呢個設計嘅代價，係編譯器永遠喺度運行，而且每一刻都必須正確。當你儲存一個檔案，server 必須喺佢記憶體嘅 module graph 裡面精準咁令正確嘅節點失效，喺下一個請求時重新轉換，再話俾瀏覽器知要重新抓邊啲模組。佢仲要處理請求喺失效過程中到達、兩次儲存互相競爭、檔案喺請求進行中被刪除等等情況。批次編譯器永遠唔需要諗呢啲，因為佢從來唔會見到個世界喺佢腳下變動。呢個就係令 dev server 比 bundler 難寫得多嘅隱藏複雜度，亦係點解會有微妙嘅 dev-only bug（過期模組、幽靈檔案、重複轉換）。

第二個後果，係 dev server 冇全局視野。佢做唔到 tree-shaking，因為 tree-shaking 需要知道所有存在嘅模組同所有被用到嘅 export，而 server 只知道目前為止被請求過嘅嘢。佢做唔到跨檔案常數傳播呢類全程式優化，因為嗰啲需要封閉世界。佢甚至唔能夠可靠咁判斷某個 export 有冇被用到，因為一個佢未 serve 過嘅模組，可能遲啲會 import 佢。dev server 所做嘅一切都係局部同增量式，呢個就係點解生產 build 要作為另一個封閉世界嘅 pass 存在。

呢個亦係點解 dev server 嘅輸出唔係產品。佢係一連串對問題嘅答案，而問題取決於瀏覽器行為：邊啲模組佢會急切抓、邊啲懶抓、咩次序、用咩快取。兩個瀏覽器行同一個 app，可以產生唔同嘅請求序列。相比之下，build 係確定性嘅：同樣輸入，同樣輸出，每次都係。將 dev server 睇成一個永遠唔會完成嘅編譯器，係記住點解有啲嘢（tree-shaking、minification、chunking）根本冇可能喺嗰度發生、以及點解你永遠唔應該用 dev server 送嘅嘢去判斷 bundle 大小嘅最清晰方法。

## Key Takeaway

The dev server is a long-lived incremental compiler that only ever sees the modules the browser has asked for, so it can never tree-shake, minify, or optimise globally—those require the closed world that only the production build provides.

## Related Concepts
- Vite's Dev Server vs the Build
- Tree Shaking in Vite

## Diagram
```mermaid
flowchart TD
    A[Browser requests module X] --> B[Dev server receives request]
    B --> C[Look up X in module graph]
    C --> D[Transform X for browser]
    D --> E[Return transformed module]
    E --> F[Browser discovers imports]
    F --> A
    G[File saved] --> H[Invalidate graph nodes]
    H --> C
```
