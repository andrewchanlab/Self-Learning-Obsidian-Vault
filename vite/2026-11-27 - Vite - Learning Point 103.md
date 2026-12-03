---
title: "2026-11-27 - Vite - Learning Point 103"
tags:
  - learning
  - vite
created: 2026-11-27
---

# The Dev Server's Port Negotiation and StrictPort: What Happens When 5173 Is Taken

## English

Vite's default dev port is 5173. If that port is already in use — because you have another Vite project running, or some unrelated process grabbed it — Vite does not fail. It quietly tries the next available port (5174, 5175, and so on) and prints the actual URL it settled on. This behaviour is convenient but it has a consequence that bites people regularly: the URL in your browser bookmark, your OAuth redirect URI, or your backend's CORS allow-list may no longer match what the server is actually serving.

This is where the `strictPort` option comes in. When set to true in your config, Vite will refuse to start if the requested port is taken, exiting with an error instead of silently choosing another. For most hobby projects the default is fine; for anything with a fixed port in a config file elsewhere — an identity provider's redirect URI, a proxy rule, a mobile app's hard-coded dev URL — strictPort turns a mysterious 'why is my login broken' into an immediate, obvious failure at startup.

The port resolution is not the only thing that can shift. The HMR WebSocket also needs a port, and by default it shares the HTTP server's port, so it moves together. But if you have configured HMR to use a different port, or you are behind a proxy, the client-side HMR script needs to know where to connect. Vite derives this from the server config, and mismatches between what the server thinks its address is and what the browser sees are a classic source of 'connected but no updates' symptoms.

A subtler issue: some tools cache the dev server URL. If you start on 5173, then 5173 is taken and you land on 5174, any script or browser tab that assumed 5173 will silently talk to the wrong server — possibly an older instance of the same project. In monorepos with multiple apps running simultaneously, this is a daily hazard. Pinning ports per app via strictPort and a config-level port makes the layout predictable.

The lesson is not that port negotiation is bad — it is that convenience and predictability are in tension. Vite defaults to convenience because most users benefit from it. When your setup has external dependencies on the URL, you want predictability, and strictPort is the switch that trades one for the other.

## 中文

Vite 預設的 dev 埠是 5173。如果該埠已被佔用——因為你另一個 Vite 專案正在執行，或某個無關的行程搶走了它——Vite 不會失敗。它會默默嘗試下一個可用的埠（5174、5175，如此類推），並印出它實際落腳的 URL。這個行為很方便，但有一個經常咬人的後果：你瀏覽器書籤中的 URL、你的 OAuth 重定向 URI，或你後端的 CORS 白名單，可能不再符合伺服器實際提供的內容。

這就是 `strictPort` 選項的用武之地。在 config 中設為 true 時，若要求的埠已被佔用，Vite 會拒絕啟動，以錯誤結束，而不是默默選另一個。對大多數業餘專案而言預設值沒問題；但對於任何在別處 config 檔案中固定了埠的東西——身分提供者的重定向 URI、代理規則、行動應用程式寫死的 dev URL——strictPort 會把神秘的「為何我的登入壞了」變成啟動時立即、明顯的失敗。

埠的解析不是唯一會變動的東西。HMR WebSocket 也需要一個埠，預設情況下它共用 HTTP 伺服器的埠，所以會一起移動。但如果你把 HMR 設定成使用不同的埠，或你位在代理後面，客戶端的 HMR 指令碼就需要知道該連到哪裡。Vite 從伺服器設定推導這一點，而伺服器認為自己的位址與瀏覽器看到的位址之間的不一致，正是「已連線但沒有更新」症狀的經典來源。

一個更微妙的問題：有些工具會快取 dev server 的 URL。如果你從 5173 開始，然後 5173 被佔用而你落到 5174，任何假設 5173 的指令碼或瀏覽器分頁都會默默跟錯的伺服器說話——可能是同一專案的較舊例項。在同時執行多個應用程式的 monorepo 中，這是日常風險。透過 strictPort 與 config 層級的 port 為每個應用固定埠，能讓佈局可預測。

教訓不是埠協商不好——而是便利與可預測性彼此拉扯。Vite 預設選便利，因為大多數使用者從中受益。當你的設定對 URL 有外部依賴時，你要的是可預測性，而 strictPort 就是把其中一個換成另一個的開關。

## Key Takeaway

Vite silently moves to the next free port by default, which is convenient but breaks anything that assumes a fixed URL; strictPort trades that convenience for predictable, fail-fast startup.

## Related Concepts
- The Dev Server's URL Grammar
- The Client Script Injected Into Your HTML

## Diagram
```mermaid
flowchart TD
    A[Vite starts dev server] --> B{Port 5173 free}
    B -->|yes| C[Server uses 5173]
    B -->|no| D{strictPort true}
    D -->|yes| E[Exit with error]
    D -->|no| F[Try next port 5174]
    F --> G[Server uses new port]
    C --> H[Print actual URL]
    G --> H
    H --> I[Mismatch breaks redirects CORS bookmarks]
```
