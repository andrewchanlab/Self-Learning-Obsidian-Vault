---
title: "2026-11-29 - Radius Server - Learning Point 109"
tags:
  - learning
  - radius-server
created: 2026-11-29
---

# The Class Attribute: The Server's Receipt for a Session

## English

When a RADIUS server sends an Access-Accept, it can include an attribute called Class. On the surface it looks unremarkable — an opaque blob of bytes, up to 253 bytes, with no defined structure. But it plays a specific and underappreciated role: it is the server's way of stamping a session so that later packets about that same session can be matched back to the original decision. The NAS is required to store the Class value and echo it back verbatim in every Accounting-Request for that session.

Why is this necessary? Because RADIUS accounting packets arrive independently of authentication and may be handled by a different process, a different server, or even a different organisation if a proxy is involved. The accounting stream carries User-Name and NAS identifiers, but those are not guaranteed unique — the same user can have several concurrent sessions, and the same NAS-Port can be reused within seconds. The Class attribute gives the server a token it generated itself, so it can correlate a Start, a series of Interim-Updates, and a Stop to the exact authorization event that created the session.

The contents of Class are entirely up to the server. A common pattern is to encode a session identifier, a timestamp, and a policy tag — but the NAS must not interpret it. It is a cookie, not a command. This is a useful design principle to internalise: the NAS is a courier for Class, not a reader. If you ever find yourself trying to parse Class on the network device, something has gone wrong; that logic belongs on the server that generated it.

There is a security dimension too. Because Class is echoed back by the NAS, and because the accounting path may cross trust boundaries (a proxy, a third-party collector), anything you put in Class is effectively visible to anyone who can see accounting traffic. Do not put secrets, credentials, or sensitive personal data in it. Treat it as a public correlation key. If you need confidentiality for session metadata, that is a job for RadSec or for encrypting the accounting stream, not for hiding data inside Class.

In practice, Class is what makes accounting usable at scale. Without it, a busy server receiving thousands of Accounting-Requests per minute would have to guess which Stop belongs to which Start using heuristics like User-Name plus NAS-Identifier plus timestamps — fragile, and prone to merging or splitting sessions incorrectly. With Class, the correlation is exact. When you design a RADIUS deployment, decide deliberately what your server will put in Class, document it, and make sure your accounting pipeline stores it rather than discarding it.

## 中文

當 RADIUS 伺服器送出 Access-Accept 時，它可以附上一個叫做 Class 的屬性。表面上它毫不起眼——一串不透明的位元組，最多 253 位元組，沒有定義任何結構。但它扮演一個特定且常被低估的角色：它是伺服器替某個工作階段蓋章的方式，讓之後關於同一工作階段的封包能被對回當初的決策。NAS 被要求儲存 Class 的值，並在該工作階段的每一筆 Accounting-Request 裡原樣回送。

為什麼需要這樣？因為 RADIUS 計費封包是獨立於認證之外抵達的，可能由不同行程、不同伺服器處理，若涉及代理，甚至可能由不同組織處理。計費流裡帶著 User-Name 和 NAS 識別碼，但那些並不保證唯一——同一個使用者可以同時有多個工作階段，同一個 NAS-Port 也可能在幾秒內被重複使用。Class 屬性給了伺服器一個它自己產生的權杖，讓它能把自己的 Start、一連串 Interim-Update 和 Stop，對應到創造該工作階段的那個確切授權事件。

Class 的內容完全由伺服器決定。常見做法是編入工作階段識別碼、時間戳和政策標籤——但 NAS 絕不能去解讀它。它是一個 cookie，不是一道命令。這是個值得內化的設計原則：NAS 是 Class 的郵差，不是讀者。如果你發現自己試圖在網路裝置上解析 Class，那就是哪裡出錯了；那段邏輯屬於產生它的伺服器。

這裡也有安全面向。因為 Class 會被 NAS 回送，而計費路徑可能跨越信任邊界（一個代理、一個第三方收集器），你放進 Class 的任何東西，實際上對任何看得到計費流量的人都是可見的。不要把金鑰、憑證或敏感個資放進去。把它當成公開的關聯鍵。如果你需要對工作階段中介資料保密，那是 RadSec 或加密計費流的工作，不是把資料藏進 Class 裡。

實務上，Class 是讓計費在大規模下可用的關鍵。沒有它，一臺每分鐘收到數千筆 Accounting-Request 的忙碌伺服器，就得用 User-Name 加 NAS-Identifier 加時間戳之類的啟發法去猜哪個 Stop 屬於哪個 Start——既脆弱，又容易錯誤地合併或拆分工作階段。有了 Class，關聯就是精確的。當你設計 RADIUS 部署時，刻意決定你的伺服器要在 Class 裡放什麼、把它寫成檔案，並確保你的計費管線會儲存它而不是丟掉它。

## Key Takeaway

Class is an opaque server-generated token echoed back in accounting, giving exact session correlation that User-Name and port identifiers cannot provide.

## Related Concepts
- Accounting-Request
- Session Correlation

## Diagram
```mermaid
flowchart TD
    A[Access Request] --> B[Server Decision]
    B --> C[Access Accept with Class]
    C --> D[NAS Stores Class]
    D --> E[Session Starts]
    E --> F[Accounting Request Echoes Class]
    F --> G[Server Matches Session]
    G --> H[Correlated Records]
```
