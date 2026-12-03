---
title: "2026-11-27 - Vite - Learning Point 102"
tags:
  - learning
  - vite
created: 2026-11-27
---

# Why Vite's Dev Server Binds to Localhost and What Happens If You Change That

## English

By default, `vite` starts a server that listens only on the loopback interface. In practice this means the process is reachable from `localhost` on the same machine and effectively nowhere else. This is a deliberate safety choice, not a limitation of the tool. The dev server serves your unminified source, exposes the file tree under the project root, and trusts requests to be made by you — assumptions that only hold when the client is you.

When you pass a host flag to expose the server on your LAN — for example to test on a phone — you are changing the trust boundary. Vite has historically warned about this and, in recent versions, restricts which hostnames are allowed to reach the server through a host-check mechanism. The concern is DNS rebinding: a malicious website can point a domain it controls at your machine's IP, tricking your browser into sending requests to your local dev server as if they were same-origin. Without a host check, that page could read your source files, hit internal endpoints, and in some configurations trigger arbitrary code paths in your tooling.

Beyond host checks, several features become risky once the server is reachable from other machines. The file system allow-list controls which directories outside the project root can be served; loosening it means any path under those directories is readable by anyone who can reach the port. The HMR WebSocket inherits the same reachability. And any custom middleware you added — auth shims, mock APIs, debug endpoints — is now exposed to whoever shares your network.

A common mistake is to run `vite --host 0.0.0.0` on a cloud VM or inside a container with a forwarded port, then forget that the port is now reachable from the wider internet. The dev server was never designed to be hardened against hostile clients; it is a local development convenience. If you need to share a running app with someone remotely, a tunnel with authentication, or a deployed preview build, is the right tool, not an exposed dev server.

The practical rule: treat the dev server like a REPL or a debugger. It is a tool for you, on your machine, with your source on disk. The moment you widen its reach, you are no longer using it as designed, and the safety properties you were relying on no longer apply.

## 中文

預設情況下，`vite` 啟動的伺服器只監聽 loopback 介面。實務上這意味著該行程只能從同一部機器的 `localhost` 觸及，其他地方基本上碰不到。這是一個刻意的安全選擇，而不是工具的限制。dev server 會提供你未壓縮的原始碼、暴露專案根目錄下的檔案樹，並假設請求是你發出的——這些假設只有在客戶端就是你本人時才成立。

當你傳入 host 參數把伺服器暴露到區域網路——例如為了用手機測試——你就是在改變信任邊界。Vite 歷來會對此發出警告，較新版本更透過 host 檢查機制限制哪些主機名可以觸及伺服器。這裡的顧慮是 DNS rebinding：一個惡意網站可以把它控制的網域指向你機器的 IP，誘騙你的瀏覽器把請求當成同源請求送到你本地的 dev server。沒有 host 檢查的話，那個頁面就能讀你的原始碼、呼叫內部端點，在某些設定下甚至能在你的工具鏈中觸發任意程式碼路徑。

除了 host 檢查之外，一旦伺服器可從其他機器觸及，幾個功能就會變得有風險。檔案系統白名單控制專案根目錄以外哪些目錄可以被提供；放寬它意味著那些目錄下的任何路徑都能被任何能連上該埠的人讀取。HMR WebSocket 繼承同樣的可觸及性。而你加入的任何自訂 middleware——認證墊片、mock API、除錯端點——現在都暴露給與你同網路的任何人。

一個常見錯誤是在雲端 VM 或容器中執行 `vite --host 0.0.0.0` 並轉發埠，然後忘記該埠現在可從更廣的網際網路觸及。dev server 從未被設計成要抵禦敵意客戶端；它是本機開發的便利工具。如果你需要遠端與人分享執行中的應用，帶認證的通道，或已部署的 preview 建置，才是正確工具，而不是暴露的 dev server。

實用原則：把 dev server 當成 REPL 或除錯器。它是給你在你的機器上、搭配你磁碟上原始碼使用的工具。當你擴大它的觸及範圍那一刻，你就不再以它被設計的方式使用它，而你原本依賴的安全性質也不再適用。

## Key Takeaway

The dev server's localhost-only default is a security boundary, not a limitation; exposing it changes the trust model and removes the protections you were relying on.

## Related Concepts
- Security Boundaries in Vite
- The Dev Server Is a Local Tool

## Diagram
```mermaid
flowchart TD
    A[Default vite dev server] --> B[Binds to loopback only]
    B --> C[Reachable from localhost only]
    C --> D[Serves unminified source and project tree]
    D --> E[Safe because client is you]
    A --> F[Host flag exposes on LAN]
    F --> G[Trust boundary changes]
    G --> H[DNS rebinding and exposure risk]
```
