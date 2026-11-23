---
title: "2026-11-20 - Vite - Learning Point 78"
tags:
  - learning
  - vite
created: 2026-11-20
---

# The Dev Server Is a Local Tool: Why It Is Not Safe to Expose

## English

It is tempting to run `vite --host 0.0.0.0` on a shared machine, or to tunnel the dev server through a public URL so a colleague can look at your work-in-progress. Vite explicitly warns against this, and the warning is not boilerplate. The dev server is designed on the assumption that the client is you, on the same machine, with the same filesystem permissions. Several of its features only make sense under that assumption, and exposing them to the network turns convenience into a vulnerability.

Start with what the server will serve. Vite resolves URLs against the project root, and by default it will serve files from anywhere inside that root, including source files not yet imported by anything and anything a plugin has put there. Two settings govern this: a filesystem allowlist (`server.fs.allow`) that restricts which directories can be read and is by default scoped to the workspace root, and a deny list (`server.fs.deny`) that takes priority over the allowlist. The default deny list blocks `.env` and `.env.*` files, `.npmrc`, `.yarnrc.yml`, `**/.git/**`, and certificate or key patterns such as `*.{crt,pem,key,p12,pfx,cer,der}` — so those are not served unless you change the setting. Still, the allowlist is a convenience guard, not a hardened sandbox. If an attacker can guess a path, and the path is inside the allowed directories and not denied, they can often read it. Source maps, debug endpoints, and the raw source of every module you have ever requested are all reachable.

Then there is the transform pipeline itself. Every request runs through your plugins, and plugins can do arbitrary things: read files, invoke external processes, call APIs with whatever credentials are in your environment. A request for a crafted path can trigger a plugin's `load` hook with attacker-controlled input. Vite has patched specific issues of this shape over time, but the general principle remains: the dev server is not a hardened web application, and it was never audited to be one. Treating it as public infrastructure means betting your security on the absence of any bug in Vite, in every plugin you installed, and in every plugin's dependencies.

There is also the HMR channel. The WebSocket that delivers hot updates is not authenticated. Anyone who can reach the port can subscribe to it and observe the file paths and, depending on configuration, the contents of updates as you save. In a shared office network this is mostly an inconvenience; over the public internet it is a leak. The same applies to the error overlay: detailed stack traces, absolute filesystem paths, and sometimes environment values are pushed to any connected client.

The practical guidance is short. Bind to localhost by default and only widen the host when you understand the trade-off. When you do need remote access, put the dev server behind an authenticated proxy or a VPN rather than exposing the port directly. Never run a dev server on a production machine, and never let it share credentials with production services. If you want a shareable preview, build the app and serve the static output — that output is exactly the thing Vite was designed to make safe to expose.

## 中文

在共用的機器上執行 `vite --host 0.0.0.0`，或把開發伺服器透過公開網址打通，讓同事看看你正在做的東西，這些做法都很誘人。Vite 明確警告不要這麼做，而這個警告不是樣板文字。開發伺服器的設計前提是：客戶端就是你本人、在同一臺機器上、擁有同樣的檔案系統許可權。它有幾項功能只有在這個前提下才說得通，一旦暴露到網路上，便利就變成漏洞。

先從伺服器會供應什麼談起。Vite 會以專案根目錄為基準解析 URL，而預設情況下它會供應根目錄內任何位置的檔案，包括還沒被任何東西 import 的原始碼，以及外掛放進去的任何東西。這裡有兩個設定在管這件事：一個檔案系統允許清單（`server.fs.allow`）限制哪些目錄可被讀取，預設範圍是工作區根目錄；另一個是拒絕清單（`server.fs.deny`），它的優先權高於允許清單。預設的拒絕清單會擋下 `.env` 與 `.env.*` 檔、`.npmrc`、`.yarnrc.yml`、`**/.git/**`，以及 `*.{crt,pem,key,p12,pfx,cer,der}` 之類的憑證或金鑰樣式——所以這些檔案在你改設定之前是不會被供應的。不過允許清單仍舊只是便利性的守門員，不是加固過的沙箱。如果攻擊者能猜到路徑，而該路徑落在允許的目錄內又沒有被拒絕清單擋下，他們往往就能讀到。Source map、除錯端點，以及你曾請求過的每個模組的原始碼，全都搆得到。

再來是轉換管線本身。每個請求都會穿過你的外掛，而外掛可以做任意的事：讀檔、呼叫外部程式、用你環境裡的任何憑證去打 API。一個精心構造的路徑請求，可以帶著攻擊者控制的輸入去觸發外掛的 `load` hook。Vite 過去曾針對這類形狀的具體問題發布修補，但通則不變：開發伺服器不是加固過的網頁應用程式，也從來沒有被當成那樣稽核過。把它當成公開基礎設施，等於把安全性押注在「Vite、你安裝的每個外掛、以及每個外掛的依賴，都不會出現任何 bug」這個假設上。

還有 HMR 通道。傳遞熱更新的 WebSocket 沒有身分驗證。任何能連上該埠的人都可以訂閱它，並觀察檔案路徑，甚至依設定看到你存檔時更新的內容。在共用的辦公室網路裡這多半隻是麻煩；放到公開網際網路上就是洩漏。錯誤覆蓋層也一樣：詳細的堆疊追蹤、絕對檔案系統路徑，有時還有環境變數的值，都會推送給任何連上的客戶端。

實務建議很短。預設繫結 localhost，只有在你理解取捨時才放寬 host。真的需要遠端存取時，把開發伺服器放在有身分驗證的代理或 VPN 後面，而不是直接暴露埠號。永遠不要在生產機器上跑開發伺服器，也永遠不要讓它與生產服務共用憑證。如果你想要一個可分享的預覽，就建置應用程式並供應靜態輸出——那份輸出正是 Vite 設計成可以安全暴露的東西。

## Key Takeaway

The Vite dev server assumes a trusted local client and will serve source files, run plugins on arbitrary input, and broadcast updates without authentication, so it belongs behind localhost or a VPN, never on the open internet.

## Related Concepts
- Dev Server Middleware
- Environment Variables

## Diagram
```mermaid
flowchart TD
    A[Run vite host 0 0 0 0] --> B[Dev server exposed to network]
    B --> C[Filesystem allowlist is convenience guard]
    C --> D[Attacker reads sources and other reachable files]
    B --> E[Requests run through plugins]
    E --> F[Plugins read files and run processes]
    F --> G[Attacker controlled input triggers hooks]
    D --> H[Convenience becomes vulnerability]
    G --> H
```
