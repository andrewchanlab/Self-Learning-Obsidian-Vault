---
title: "2026-11-19 - Vite - Learning Point 76"
tags:
  - learning
  - vite
created: 2026-11-19
---

# Why Vite Serves Your Source Over HTTP Instead of From Disk: The Security Model of a Local Dev Server

## English

It is tempting to think of the Vite dev server as a fancy file opener: you request a file, it reads it from disk, transforms it, and sends it back. That mental model is close enough to be useful but wrong in an important way, and the gap is exactly where security lives. The dev server is a network service bound to a port, listening for HTTP requests from anything that can reach that port. By default it binds to localhost, which limits reachability, but localhost is not a security boundary the way people assume. Any process on your machine, any browser tab you have open, and any page you visit can potentially send requests to localhost ports. That is why a dev server must validate what it is willing to serve, not merely whether a file exists.

Vite enforces this with a filesystem allow-list. The server exposes your project root and, by default, restricts serving files outside it. This matters because of a class of attacks where a malicious page in your browser requests something like http://localhost:5173/../../etc/passwd or an absolute path outside the project. Without a check, the dev server would happily read that file and hand it back, and the attacking page could exfiltrate it. The server.fs.allow and server.fs.deny settings, along with the related strict mode, control which paths are servable. When you work in a monorepo and need to import from a sibling package, you sometimes have to widen the allow-list — and that widening is a real security decision, not a formality. Similarly, the server.host option decides whether the server listens only on loopback or on all interfaces; binding to 0.0.0.0 makes it reachable from your local network, which is convenient for testing on a phone and dangerous on an untrusted Wi-Fi network.

A second layer is the Host header check. When a browser makes a request, it sends a Host header naming the host it thinks it is talking to. DNS rebinding attacks work by getting a victim's browser to resolve an attacker-controlled domain to a local IP address, so that requests to the attacker's domain actually hit your local dev server. Vite mitigates this by checking the Host header against an allow-list (server.allowedHosts). If the host does not match, the request is rejected. This is why you sometimes see a message about a blocked request when you access the dev server through a tunnel or a custom domain — the server is doing its job, and you need to explicitly add the host you trust. It is a deliberate friction, not a bug.

There is also the question of what the dev server is willing to execute on your behalf. Vite transforms files, and transforms can involve plugins that run code. The trust boundary is your own project and its dependencies: installing a package and adding a plugin means running that package's code in your build process. This is no different from any Node tool, but it is worth stating plainly because the dev server blurs the line between "reading files" and "running a program." A plugin can read files, make network requests, and modify output. Treat your dependency tree and plugin list as code you are choosing to run.

Finally, the most common practical mistake is exposing the dev server to the internet. A tunnel or a port-forward makes your local server reachable from anywhere, and by default it has no authentication. Anyone who finds the URL can request your source files, your environment-derived values that reached the client, and any API the server proxies. For sharing a preview, prefer a build deployed to a static host, or a tunnel with access control. The mental model to keep: the dev server is a local development tool with a deliberately narrow trust boundary, and every option that widens that boundary — host, allowed hosts, filesystem allow — should be widened consciously and temporarily.

## 中文

很容易把 Vite 開發伺服器想成一個花俏的開檔器：你請求一個檔案，它從磁碟讀取、轉換、再送回來。這個心智模型夠接近、也有用，但在一個重要面向上是錯的，而那個落差正是安全所在。開發伺服器是一個繫結到某個埠的網路服務，監聽任何能觸及該埠的東西所發出的 HTTP 請求。預設它繫結 localhost，限制了可達性，但 localhost 並不是人們以為的那種安全邊界。你機器上的任何程式、你開著的任何瀏覽器分頁、你造訪的任何網頁，都可能向 localhost 的埠發出請求。這就是為何開發伺服器必須驗證它願意服務什麼，而不只是檔案是否存在。

Vite 用檔案系統允許清單來落實這一點。伺服器暴露你的專案根目錄，並預設限制服務根目錄以外的檔案。這很重要，因為有一類攻擊是：你瀏覽器裡的惡意頁面請求 http://localhost:5173/../../etc/passwd 或專案外的絕對路徑。若沒有檢查，開發伺服器會欣然讀取該檔並交回去，攻擊頁面就能把它外洩。server.fs.allow 與 server.fs.deny 設定，以及相關的嚴格模式，控制哪些路徑可被服務。當你在 monorepo 中需要從兄弟套件 import 時，有時得放寬允許清單——而那個放寬是真正的安全決策，不是形式。同樣地，server.host 選項決定伺服器只監聽回環位址，還是所有網路介面；繫結到 0.0.0.0 會讓它從你的區域網路可達，這對用手機測試很方便，但在不受信任的 Wi-Fi 上很危險。

第二層是 Host 標頭檢查。瀏覽器發出請求時，會送出 Host 標頭，指明它以為自己在跟哪個主機說話。DNS 重繫結攻擊的手法，是讓受害者的瀏覽器把攻擊者控制的網域解析到本地 IP，於是送往攻擊者網域的請求實際上打到你的本地開發伺服器。Vite 透過把 Host 標頭與允許清單（server.allowedHosts）比對來緩解。若主機不符，請求就被拒絕。這就是為何你偶爾透過通道或自訂網域存取開發伺服器時，會看到請求被阻擋的訊息——伺服器在盡責，你需要明確加入你信任的主機。這是刻意的摩擦，不是錯誤。

還有一個問題：開發伺服器願意代你執行什麼。Vite 會轉換檔案，而轉換可能涉及執行外掛程式的程式碼。信任邊界是你自己的專案與其依賴：安裝一個套件、加入一個外掛，就意味著在建置流程中執行該套件的程式碼。這與任何 Node 工具無異，但值得明說，因為開發伺服器模糊了「讀取檔案」與「執行程式」之間的界線。外掛可以讀檔、發網路請求、修改輸出。請把你的依賴樹與外掛清單當成你選擇要執行的程式碼。

最後，最常見的實務錯誤是把開發伺服器暴露到網際網路。通道或連線埠轉送會讓你的本地伺服器從任何地方可達，而它預設沒有身分驗證。任何找到該網址的人，都能請求你的原始檔、任何已到達客戶端的環境衍生值，以及伺服器代理的任何 API。若要分享預覽，寧可把建置部署到靜態託管，或使用有存取控制的通道。要保留的心智模型是：開發伺服器是本地開發工具，帶著刻意狹窄的信任邊界；每一個拓寬該邊界的選項——host、allowed hosts、檔案系統允許——都應該有意識且暫時地拓寬。

## Key Takeaway

The Vite dev server is a network service with a deliberately narrow trust boundary — filesystem allow-lists and Host header checks exist to stop other pages and processes from reading your files, so widen them only consciously.

## Related Concepts
- DNS rebinding
- Filesystem allow-list

## Diagram
```mermaid
flowchart TD
    A[Browser Request] --> B[Dev Server Port]
    B --> C[Host Header Check]
    C --> D[Filesystem Allow List]
    D --> E{Path Inside Project}
    E -->|Yes| F[Serve Transformed File]
    E -->|No| G[Block Request]
    B --> H[Bind Localhost or All Interfaces]
```
