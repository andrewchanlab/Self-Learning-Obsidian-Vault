---
title: "2026-12-15 - Vite - Learning Point 152"
tags:
  - learning
  - vite
created: 2026-12-15
---

# The Vite Client's Error Overlay: From a Server-Side Exception to a Full-Screen Popup

## English

When a transform fails during development, Vite does not just log to your terminal. The dev server sends a structured error payload over the WebSocket channel, and the injected client script renders a full-screen overlay in the browser. That overlay is a small custom element with a shadow DOM so your own CSS cannot style it, and it contains the message, the file path with line and column, and a stack trace. The important mental model is that the overlay is a *view* of an error that already happened on the server: the transform pipeline threw, the request for that module was answered with an error response, and the client was notified. If you dismiss the overlay and the module is still broken, the next request for that module will fail again.

There is a second kind of overlay for runtime errors. The client installs global handlers for `window.onerror` and `unhandledrejection`, so an exception thrown by your own code in the browser also surfaces as an overlay rather than a single red line in the console. This is genuinely useful because the console is noisy in a dev session, but it also means an overlay can come from your code rather than from Vite's compiler. The distinction matters when you are triaging: a transform error usually points at a syntax or resolution problem in a file, while a runtime error points at code that compiled fine and then failed while executing.

In practice the overlay's stack trace is where most people get confused. In development Vite serves transformed modules over HTTP with source maps, so the browser can map positions back to your original file, and the overlay will show your source location rather than the generated code. But the transform that produced the module may have been performed by a plugin, so a stack frame that points at a line you never wrote is often a sign that a plugin rewrote that region. Reading a Vite error is therefore a two-step exercise: first decide whether it is a resolution error, a transform error, or a runtime error, then decide whether the offending line is yours or a tool's.

A few practical habits follow. Keep the terminal and the browser open side by side, because the server-side message often includes more context (the plugin name, the importer that triggered the request) than the overlay shows. When an overlay will not go away after a fix, it usually means the browser is holding a cached module: a hard reload or clearing the module cache resolves it, and that is a symptom worth remembering rather than a bug. Finally, remember that the overlay is a development-only affordance. Nothing about it exists in a production build, so an error that shows up as a friendly popup locally will be a silent failure in a deployed bundle unless you handle it in code.

## 中文

當開發期間的轉換（transform）失敗時，Vite 不只是把訊息印到終端機。開發伺服器會透過 WebSocket 通道送出結構化的錯誤資料，而注入的客戶端指令碼會在瀏覽器內渲染一個全螢幕的錯誤覆蓋層（overlay）。這個覆蓋層是一個帶有 shadow DOM 的小型自訂元素，因此你自己的 CSS 無法影響它的樣式；它包含錯誤訊息、檔案路徑與行號欄號，以及堆疊追蹤（stack trace）。關鍵的心智模型是：覆蓋層只是「已經在伺服器端發生的錯誤」的一個檢視——轉換管線丟擲例外，該模組的請求以錯誤回應作答，客戶端再被通知。若你關掉覆蓋層而模組仍然壞掉，下一次請求該模組時仍會再次失敗。

還有第二種覆蓋層，處理的是執行期錯誤。客戶端會安裝 `window.onerror` 與 `unhandledrejection` 的全域性處理器，因此你自己程式碼在瀏覽器中丟擲的例外，也會以覆蓋層形式出現，而不是隻在主控臺留下一行紅字。這在吵雜的開發工作階段中確實很有用，但也意味著覆蓋層可能來自你的程式碼而非 Vite 的編譯器。這個區別在排查時很重要：轉換錯誤通常指向某個檔案的語法或解析問題，而執行期錯誤則指向「編譯成功、執行時才失敗」的程式碼。

實務上，最令人困惑的是覆蓋層的堆疊追蹤。開發時 Vite 透過 HTTP 提供已轉換的模組並附帶 source map，所以瀏覽器能把位置對映回你的原始檔案，覆蓋層顯示的是你的原始碼位置而非產生出來的程式碼。但產生該模組的轉換可能由某個外掛（plugin）執行，因此堆疊框指向一行你從未寫過的程式碼，往往代表某個外掛改寫了該區域。閱讀 Vite 錯誤因此是兩步練習：先判斷它是解析錯誤、轉換錯誤，還是執行期錯誤；再判斷出錯的那一行是屬於你，還是屬於某個工具。

由此衍生幾個實務習慣。把終端機與瀏覽器並排開著，因為伺服器端的訊息通常比覆蓋層包含更多脈絡（外掛名稱、觸發請求的匯入者）。修好之後覆蓋層仍不消失，通常表示瀏覽器仍持有快取的模組：強制重新載入或清除模組快取即可解決，這是值得記住的徵狀而非缺陷。最後，請記住覆蓋層只是開發專屬的便利功能。生產建置中完全不存在這些東西，所以一個在本機顯示為友善彈窗的錯誤，在部署後的打包檔中會變成靜默失敗，除非你在程式碼中自行處理。

## Key Takeaway

The error overlay is a browser-side view of a server-side failure, so triage means classifying the error as resolution, transform, or runtime before deciding whose line it is.

## Related Concepts
- Source maps
- WebSocket HMR channel

## Diagram
```mermaid
flowchart TD
    A[Transform Fails] --> B[Dev Server Sends Error Payload]
    B --> C[WebSocket Channel]
    C --> D[Client Script Receives Error]
    D --> E[Shadow DOM Overlay Renders]
    E --> F[Message Path Stack Trace]
    F --> G[User Dismisses Overlay]
    G --> H[Next Request Fails Again]
```
