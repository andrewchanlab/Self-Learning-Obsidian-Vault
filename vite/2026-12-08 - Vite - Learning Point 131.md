---
title: "2026-12-08 - Vite - Learning Point 131"
tags:
  - learning
  - vite
created: 2026-12-08
---

# Vite's Default Dev Server Port and Why 5173 Exists

## English

When you run `npm run dev` in a Vite project, the terminal prints something like `Local: http://localhost:5173/`. That number is not random: Vite's default port is 5173, chosen by the team as a deliberately unusual number so it would be unlikely to collide with ports commonly used by other tools (3000 for many Node frameworks, 8080 for proxies, 4200 for Angular's dev server, and 5173 is memorable). Note that 5173 is a registered *user* port, not an ephemeral one: the IANA ephemeral range is 49152–65535, so 5173 does not get reassigned by the kernel the way a high-numbered port would. If 5173 is already taken by another process, Vite does not crash; it silently tries 5174, then 5175, and so on, printing the actual port it settled on. This is convenient but has one sharp edge: any script, browser tab, or external tool that assumes 5173 will now be pointing at the wrong server.

The fix is the `server.strictPort` option in `vite.config.js`. When set to `true`, Vite refuses to fall back to another port and instead exits with an error if the requested port is busy. This is exactly what you want in CI, in Docker containers, or in a team where everyone's bookmarks and OAuth redirect URLs are hard-coded to a specific port. The companion option is `server.port`, which sets the preferred port. A common pattern is to set both: `server: { port: 3000, strictPort: true }` so the dev server behaves like a traditional Node app, and a port collision fails loudly instead of silently shifting.

There is also a `--port` CLI flag (`vite --port 4000`) and a `--strictPort` flag for one-off runs. CLI flags override the config file, which is useful when you need to run two copies of the same project side by side. Note that the port is not the only thing that can shift: `server.host` controls which network interface the server binds to. The default is `localhost`, meaning only your machine can reach it. Setting `host: true` (or `--host`) binds to `0.0.0.0`, exposing the server to your local network; this is handy for testing on a phone but means anyone on the same Wi-Fi can load your dev server, which is a real security consideration for a tool that is not built to be a public server.

A subtle interaction: the HMR WebSocket connection uses the same port as the HTTP server by default. If you change the port, HMR follows automatically, but if you put Vite behind a reverse proxy (say, a Docker setup where you map 5173 inside the container to 8080 outside), the browser may try to open a WebSocket to the wrong host. The `server.ws.clientPort` and `server.ws.host` options tell the client where to actually connect, and getting them wrong produces the classic "HMR connection failed, falling back to full reload" message in the console. (Older configs put these under `server.hmr`; those spellings still work because they are auto-synced, but the WebSocket options under `server.hmr` are deprecated in favour of `server.ws`.) So the port number is not just a cosmetic detail; it is part of the contract between the HTTP server, the WebSocket server, and the browser runtime that Vite injects.

Finally, remember that `vite preview` (which serves the production build) uses a different default port, 4173. This separation is intentional: you can run the dev server and the preview server at the same time without a collision, which is useful when you want to compare behaviour side by side. If you have ever been confused about why your production build "works on 4173 but not 5173", the answer is simply that those two commands are different servers with different defaults.

## 中文

當你在 Vite 專案中執行 `npm run dev`，終端機會印出類似 `Local: http://localhost:5173/` 的訊息。這個數字不是隨機的：Vite 的預設埠號是 5173，團隊刻意選了一個不常見的號碼，避免與其他工具常用的埠號（例如許多 Node 框架的 3000、代理伺服器的 8080、Angular 開發伺服器的 4200）撞在一起。5173 屬於已登記的「使用者埠號」，不是臨時埠號：IANA 的臨時範圍是 49152–65535，所以 5173 不會像高碼位埠號那樣被核心隨機重新指派。如果 5173 已被其他程序佔用，Vite 不會當掉，而是默默嘗試 5174、5175，並印出最後實際使用的埠號。這很方便，但有一個陷阱：任何假設埠號是 5173 的腳本、瀏覽器分頁或外部工具，現在都會指向錯誤的伺服器。

解決方法是 `vite.config.js` 中的 `server.strictPort` 選項。設為 `true` 時，Vite 拒絕退到其他埠號，若指定埠號被佔用就直接報錯結束。這正是 CI、Docker 容器，或團隊中每個人的書籤與 OAuth 重新導向網址都寫死某個埠號時想要的結果。搭配的選項是 `server.port`，用來設定偏好的埠號。常見做法是兩個一起設：`server: { port: 3000, strictPort: true }`，讓開發伺服器像傳統 Node 應用一樣，埠號衝突時大聲失敗而不是默默換號。

另外還有 `--port` 命令列旗標（`vite --port 4000`）與 `--strictPort` 旗標，供單次執行使用。命令列旗標會覆寫設定檔，這在同時執行同一專案的兩份副本時很有用。要注意的是，埠號不是唯一會變動的東西：`server.host` 控制伺服器綁定哪個網路介面。預設是 `localhost`，只有你自己的機器能連。設為 `host: true`（或 `--host`）會綁定到 `0.0.0.0`，把伺服器暴露到區域網路；這對用手機測試很方便，但代表同一個 Wi-Fi 上的任何人都能載入你的開發伺服器，對於一個本來就不是設計成公開伺服器的工具來說，這是實實在在的安全考量。

一個微妙的互動：HMR 的 WebSocket 連線預設使用與 HTTP 伺服器相同的埠號。改變埠號時 HMR 會自動跟隨，但如果你把 Vite 放在反向代理後面（例如 Docker 中把容器內的 5173 對應到外部的 8080），瀏覽器可能會嘗試對錯誤的主機開啟 WebSocket。`server.ws.clientPort` 與 `server.ws.host` 選項就是用來告訴客戶端實際該連到哪裡；設錯就會出現經典的「HMR 連線失敗，退回完整重新載入」訊息。（舊設定把這些選項放在 `server.hmr` 底下；因為會自動同步，那些寫法仍可運作，但 `server.hmr` 底下的 WebSocket 選項已棄用，應改用 `server.ws`。）所以埠號不只是裝飾細節，它是 HTTP 伺服器、WebSocket 伺服器與 Vite 注入的瀏覽器執行環境之間契約的一部分。

最後要記得，`vite preview`（用來提供生產建置結果）使用不同的預設埠號 4173。這個分離是刻意的：你可以同時執行開發伺服器與預覽伺服器而不衝突，方便並排比較行為。如果你曾困惑為何生產建置「在 4173 上正常、在 5173 上不正常」，答案很簡單：那兩個指令是不同伺服器，預設值也不同。

## Key Takeaway

The default port 5173 is a deliberate choice, and strictPort turns silent port-shifting into a loud, predictable failure.

## Related Concepts
- Dev server port negotiation
- HMR WebSocket connection

## Diagram
```mermaid
flowchart TD
    A[Run npm run dev] --> B{Port 5173 free}
    B -->|yes| C[Server starts on 5173]
    B -->|no| D{strictPort true}
    D -->|no| E[Try 5174 then 5175]
    E --> F[Print actual port]
    D -->|yes| G[Exit with error]
    C --> H[Tools assume 5173]
    F --> H
```
