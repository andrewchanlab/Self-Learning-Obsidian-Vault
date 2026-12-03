---
title: "2026-11-28 - Vite - Learning Point 105"
tags:
  - learning
  - vite
created: 2026-11-28
---

# The Dev Server Is a Module Server, Not a File Server: Why Every Request Is a Transform

## English

A traditional static server (like `python -m http.server` or nginx serving a folder) has one job: map a URL to a file on disk and send the bytes. Vite's dev server looks similar from the outside — you type `http://localhost:5173/src/main.js` and get JavaScript back — but the similarity ends there. Every request that hits Vite goes through a pipeline: URL parsing, resolution to an absolute file path, reading from disk, running the transform chain, rewriting import specifiers, and finally sending a response with the right `Content-Type`. The bytes you receive are almost never the bytes on disk.

This is why you cannot simply copy a file from your project into the browser's address bar and expect it to work. A `.vue` file served by Vite becomes JavaScript. A `.scss` file becomes a JavaScript module that injects a `<style>` tag (in dev) or a CSS file (in build). A `.json` file becomes an ES module with named exports. A `.ts` file is stripped of types. The dev server is closer to a compiler with an HTTP front-end than to a file server with a MIME table. The URL is just a key that identifies which module to compile.

The URL grammar itself is part of the design. Vite distinguishes between `/@vite/client` (its own runtime), `/@fs/` (a file outside the project root, gated for security), `/@id/` (a virtual module or a bare specifier that has been resolved), and plain paths under the root. Query suffixes like `?raw` and `?url` are not ignored — they are instructions to the transform pipeline. `?raw` returns the file contents as a string, `?url` returns the resolved URL of the asset. The dev server reads these suffixes and routes the request accordingly, which is why `import text from './file.txt?raw'` works without any plugin.

There is a security dimension to being a module server rather than a file server. A static server that exposes a folder exposes every file in it. Vite deliberately restricts what it will serve: files outside the project root need the `/@fs/` prefix and pass through an allow-list check; the `.env` files are never served; the `node_modules/.vite` cache is served only as pre-bundled dependencies. This is why you sometimes see a 403 when you try to import `../something` from outside the root — the server is refusing to be a general-purpose file server, because being one would be a security hole on a developer machine.

The mental shift this produces is useful. When you debug a Vite app, you are not debugging what is on disk; you are debugging what the transform pipeline produced. Open DevTools, look at the Network tab, and inspect the response body of a request for a `.vue` file: you will see compiled JavaScript, not the original template. If a runtime error points to a line in that compiled output, the source map (served alongside) is what maps it back to your original code. The dev server is a compiler with an HTTP interface, and once you internalise that, most of Vite's quirks stop being quirks.

## 中文

傳統的靜態伺服器（例如 `python -m http.server` 或 nginx 服務一個資料夾）只有一個工作：把 URL 對應到磁碟上的檔案，然後把位元組送出去。Vite 的開發伺服器從外面看起來很像——你輸入 `http://localhost:5173/src/main.js` 就拿到 JavaScript——但相似之處僅止於此。每一個打到 Vite 的請求都會經過一條管線：解析 URL、解析成絕對檔案路徑、從磁碟讀取、跑轉換鏈、改寫 import 指定符，最後送出帶有正確 `Content-Type` 的回應。你收到的位元組幾乎永遠不是磁碟上的位元組。

這就是為什麼你不能直接把專案裡的檔案貼到瀏覽器網址列就期待它能跑。Vite 服務的 `.vue` 檔會變成 JavaScript。`.scss` 檔會變成一個 JavaScript 模組，在開發時注入 `<style>` 標籤、在建置時變成 CSS 檔。`.json` 檔會變成帶具名匯出的 ES 模組。`.ts` 檔會被剝掉型別。開發伺服器更像是「帶 HTTP 前端的編譯器」，而不是「帶 MIME 表的檔案伺服器」。URL 只是一個鍵，用來識別要編譯哪個模組。

URL 語法本身就是設計的一部分。Vite 區分 `/@vite/client`（它自己的執行環境）、`/@fs/`（專案根目錄以外的檔案，有安全檢查）、`/@id/`（虛擬模組或已解析的裸指定符），以及根目錄下的普通路徑。像 `?raw` 與 `?url` 這類查詢後綴不是被忽略——它們是給轉換管線的指令。`?raw` 回傳檔案內容的字串，`?url` 回傳資源解析後的 URL。開發伺服器讀取這些後綴並據此路由請求，這就是為什麼 `import text from './file.txt?raw'` 不需任何插件就能運作。

「是模組伺服器而非檔案伺服器」還有安全層面的意義。一個暴露資料夾的靜態伺服器會暴露裡面每一個檔案。Vite 刻意限制它能服務什麼：專案根目錄以外的檔案需要 `/@fs/` 前綴並通過白名單檢查；`.env` 檔永遠不會被服務；`node_modules/.vite` 快取只作為預先打包的依賴被服務。這就是為什麼你有時會看到 403——當你試著從根目錄外匯入 `../something` 時，伺服器拒絕成為通用檔案伺服器，因為在開發者機器上當通用檔案伺服器就是一個安全漏洞。

這種心智轉變很有用。當你除錯 Vite 應用時，你不是在除錯磁碟上的東西，而是在除錯轉換管線產生的東西。打開 DevTools、看 Network 面板、檢視某個 `.vue` 請求的回應內容：你會看到編譯後的 JavaScript，而不是原始模板。如果執行時錯誤指向那段編譯輸出中的某一行，旁邊提供的 source map 就是把錯誤映射回原始碼的關鍵。開發伺服器就是一個帶 HTTP 介面的編譯器，一旦你內化這點，Vite 大部分的「怪癖」就不再是怪癖。

## Key Takeaway

Vite's dev server compiles on demand and returns transformed code, not files from disk, which is why the URL is a module key rather than a path to bytes.

## Related Concepts
- URL grammar of the dev server
- Query suffixes like ?raw and ?url

## Diagram
```mermaid
flowchart TD
    A[Browser Request URL] --> B[Parse URL and Query]
    B --> C[Resolve to Absolute File Path]
    C --> D[Read File from Disk]
    D --> E[Run Transform Chain]
    E --> F[Rewrite Import Specifiers]
    F --> G[Set Content Type]
    G --> H[Send Compiled Module]
```
