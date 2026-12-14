---
title: "2026-12-12 - Vite - Learning Point 145"
tags:
  - learning
  - vite
created: 2026-12-12
---

# The Dev Server's Browser Console: Where Vite's Runtime Errors Actually Appear

## English

When something goes wrong in a Vite app, the error you see is often not the error Vite thinks it produced. There are at least three places a failure can surface: the terminal where `vite` is running, the browser's console, and the error overlay that Vite injects into the page. Learning which one to trust — and which one is lying — is a skill that saves hours. Understanding the split comes down to *when* the failure happened: during a transform on the server, during module evaluation in the browser, or during a request for a module that could not be found.

A transform error is the cleanest kind. Vite tried to read and rewrite a file, and the transformer threw — a syntax error, an unknown import, a plugin hook that raised. Vite responds to the browser with an error payload, the client runtime shows the overlay, and the terminal usually prints the same message. The overlay points at the source file and line, because Vite knows exactly which transform failed. If you dismiss the overlay and look in the browser console, you will see a failed module request — a `Failed to fetch dynamically imported module` or a 500 on the module URL — which is the *symptom*, not the cause.

A runtime error is different. The module transformed fine, was delivered to the browser, and then threw during evaluation — a `ReferenceError`, a `TypeError` from calling something that is `undefined`, a failed `fetch` inside a top-level `await`. Vite has no idea this happened; the error is entirely in the browser. The overlay may still appear because the client runtime listens for `window.onerror` and `unhandledrejection`, but the stack trace will be the browser's, and the source maps (if enabled) are what let you read it. If the overlay does not appear, it is usually because the error was thrown inside a promise that nothing awaited, or inside a worker, or after the page had already hydrated and the overlay's listener had been replaced by your framework's own error handling.

A resolution error is the third kind and the most confusing. Vite tried to resolve an import to a file, could not, and returned a 404 or a transform error for the importing module. The message often names the specifier, not the file you were editing. If you see `Failed to resolve import "./Button" from "src/App.vue"`, the failure is in `App.vue`, not in `Button.vue` — `Button.vue` may not exist, may have the wrong extension, or may be excluded by a resolve condition. The terminal is usually where the full message lives; the browser console shows a truncated version, and the overlay shows the importing file's location, which is technically correct but easy to misread.

A practical habit: when the overlay appears, read the *first* line, not the stack. It tells you the category — transform, resolve, or runtime — and that determines where to look next. Transform and resolve errors are Vite's; runtime errors are yours. If the terminal is silent but the browser is screaming, you are almost certainly looking at a runtime error, and the source map is your only bridge back to the original file. If both are screaming with different messages, trust the terminal for the cause and the browser for the effect.

## 中文

當一個 Vite 應用出事，你見到嘅錯誤往往唔係 Vite 以為自己產生嘅嗰個錯誤。一個失敗至少可以喺三個地方浮現：跑住 `vite` 嘅終端機、瀏覽器 console、同 Vite 注入頁面嘅錯誤覆蓋層（overlay）。學識邊個可信、邊個講大話，係一項可以慳你好幾粒鐘嘅技能。理解呢個分裂，關鍵係睇失敗喺*幾時*發生：喺伺服器上嘅轉換期間、喺瀏覽器嘅模組求值期間、抑或喺請求一個搵唔到嘅模組期間。

轉換錯誤係最乾淨嘅一種。Vite 試圖讀取同改寫一個檔案，而轉換器丟擲咗——語法錯誤、未知 import、某個 plugin hook 拋錯。Vite 會向瀏覽器回應一個錯誤負載，client runtime 顯示覆蓋層，終端機通常會印同一條訊息。覆蓋層會指向原始檔案同行號，因為 Vite 完全知道邊個轉換失敗。如果你關閉覆蓋層再睇瀏覽器 console，你會見到一個失敗嘅模組請求——`Failed to fetch dynamically imported module` 或者模組 URL 上嘅 500——嗰個係*症狀*，唔係病因。

執行期錯誤就唔同。模組轉換得好地地，送到瀏覽器，然後喺求值期間拋錯——`ReferenceError`、呼叫咗 `undefined` 嘢嘅 `TypeError`、top-level `await` 裡面失敗嘅 `fetch`。Vite 對呢件事一無所知；錯誤完全喺瀏覽器度。覆蓋層可能仍然會出現，因為 client runtime 監聽 `window.onerror` 同 `unhandledrejection`，但堆疊追蹤會係瀏覽器嘅，而 source map（如果啟用咗）就係令你讀得明嘅橋樑。如果覆蓋層冇出現，通常係因為錯誤喺一個冇人 await 嘅 promise 裡面丟擲、喺 worker 裡面丟擲、或者喺頁面已經 hydrate 完、覆蓋層嘅監聽器已經被你框架自己嘅錯誤處理取代之後才丟擲。

解析錯誤係第三種，亦係最令人困惑嘅一種。Vite 試圖將一個 import 解析到檔案，失敗咗，然後為*匯入方*模組回傳 404 或轉換錯誤。訊息通常會指名指定符，而唔係你正在編輯嘅檔案。如果你見到 `Failed to resolve import "./Button" from "src/App.vue"`，失敗係喺 `App.vue`，唔係喺 `Button.vue`——`Button.vue` 可能唔存在、可能副檔名錯咗、或者被某個 resolve 條件排除咗。終端機通常係完整訊息所在；瀏覽器 console 顯示截短版，而覆蓋層顯示匯入方檔案嘅位置，技術上正確但好易睇錯。

一個實用習慣：當覆蓋層出現，讀*第一行*，唔好讀堆疊。佢會話你知類別——轉換、解析、定執行期——而呢個決定你下一步去邊度搵。轉換同解析錯誤係 Vite 嘅；執行期錯誤係你嘅。如果終端機靜曬但瀏覽器叫到拆天，你幾乎肯定係睇緊執行期錯誤，而 source map 係你返到原始檔案嘅唯一橋樑。如果兩邊都叫但訊息唔同，信終端機嘅病因，信瀏覽器嘅後果。

## Key Takeaway

Vite errors fall into three categories — transform, resolve, and runtime — and knowing which one you are looking at tells you whether to check the terminal, the overlay, or the source map.

## Related Concepts
- Reading a Vite Error
- Source Maps in Vite

## Diagram
```mermaid
flowchart TD
    A[Failure occurs] --> B{When did it happen}
    B --> C[Transform on server]
    B --> D[Module evaluation in browser]
    B --> E[Module request not found]
    C --> F[Terminal and overlay show real cause]
    C --> G[Console shows failed module request symptom]
    D --> H[Browser stack trace via source maps]
    E --> G
    F --> I[Trust terminal and overlay]
    H --> J[Trust browser console]
```
