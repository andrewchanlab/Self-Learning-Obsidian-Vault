---
title: "2026-12-15 - Radius Server - Learning Point 152"
tags:
  - learning
  - radius-server
created: 2026-12-15
---

# The RADIUS Request That Is Not a Login: Administrative, Disconnect, and CoA-Request Semantics

## English

Most people picture RADIUS as a login protocol: a NAS asks, the server answers, and someone gets onto the network. But the protocol defines a whole second family of messages that are not about admission at all. A Disconnect-Request (code 40) and a CoA-Request (code 43) travel in the opposite direction: the server initiates them toward the NAS, asking it to tear down a session or to change the attributes of one that is already running. They use the same packet structure, the same shared secret, and the same Attribute-Value Pair (AVP) dictionary as an Access-Request, which is why they can be carried by the same UDP socket and parsed by the same code path.

The subtle part is that these messages are addressed to a *session*, not to a user. Because RADIUS has no session identifier of its own, the server must reconstruct the session from the attributes it recorded earlier: typically Calling-Station-Id (the MAC address), NAS-IP-Address or NAS-Identifier, and NAS-Port or NAS-Port-Id. If the NAS has reassigned that port to a different device since the original login, the disconnect lands on the wrong session or on nothing at all. This is why a CoA implementation is only as good as its session bookkeeping, and why the Class attribute — a server-chosen opaque blob echoed back by the NAS in accounting — is often the most reliable handle the server has.

There is also a negotiation layer that surprises newcomers. A CoA-Request can carry a single attribute change, such as a new Filter-Id or a reduced Session-Timeout, and the NAS may answer with a CoA-NAK (code 45) if it cannot honour part of the request — RFC 5176 assigns 44 to CoA-ACK and 45 to CoA-NAK. Some NASes advertise which attributes they can change dynamically through a vendor-specific capability list; others simply accept and silently ignore. Because the server has no way to verify the outcome except by watching subsequent accounting records, dynamic authorization is best understood as a request with a probable effect, not a command.

Operationally, this flips the trust model. Normally the NAS is the client and the server is the listener. For CoA and Disconnect, the server becomes the client and the NAS must be configured to accept inbound requests on the standard port, usually 3799, and to trust the server's source address and shared secret. Firewalls, NAT, and cloud security groups frequently block this direction, which is the single most common reason dynamic authorization appears to work in a lab and fails in production. Finally, these messages carry no user credentials, so they are not authentication events; they should be logged as administrative actions with an actor identity attached, not as logins.

A useful mental model: Access-Request is a question asked at the door, while CoA and Disconnect are notes slipped under the door to someone already inside. The door is the same door, the handwriting is verified the same way, but the recipient and the meaning are different — and if you do not know exactly which room the note is for, it will be read by the wrong person or by nobody.

## 中文

大部分人想像 RADIUS 時，腦海裡浮現的是一個登入協定：NAS 發問、伺服器回答、然後有人成功上網。但這個協定其實還定義了另一整族訊息，它們與「准入」完全無關。Disconnect-Request（程式碼 40）與 CoA-Request（程式碼 43）的流向剛好相反：由伺服器主動發向 NAS，要求它拆掉一條工作階段，或修改一條正在執行的工作階段上的屬性。它們使用相同的封包結構、相同的共享金鑰（shared secret），以及與 Access-Request 相同的屬性值對（Attribute-Value Pair，AVP）字典，所以可以由同一個 UDP socket 承載、由同一段程式碼解析。

微妙之處在於，這些訊息是針對「工作階段」而非「使用者」而發。由於 RADIUS 本身沒有工作階段識別碼，伺服器必須靠先前記錄下來的屬性去重建那條工作階段：通常是 Calling-Station-Id（MAC 位址）、NAS-IP-Address 或 NAS-Identifier，再加上 NAS-Port 或 NAS-Port-Id。如果 NAS 自那次登入之後已把該埠重新分配給另一部裝置，斷線指令就會落在錯誤的工作階段上，或者落空。這就是為何 CoA 實作的成敗取決於它的工作階段帳簿，也解釋了為何 Class 屬性——一個由伺服器自選、NAS 在計費訊息中回傳的不透明資料塊——往往是伺服器手上最可靠的把手。

還有一層協商機制會令新手意外。一個 CoA-Request 可以只帶一項屬性變更，例如新的 Filter-Id 或縮短的 Session-Timeout，而 NAS 若無法履行其中一部分，可以回一個 CoA-NAK（程式碼 45）——RFC 5176 把 44 指定為 CoA-ACK，45 才是 CoA-NAK。有些 NAS 會透過廠商專屬的能力清單，預先宣告自己支援哪些動態變更；有些則照收不誤，然後默默忽略。由於伺服器除了觀察後續的計費紀錄之外，沒有任何方法驗證結果，所以動態授權最好理解為「一個大概會生效的請求」，而不是一道命令。

在運維上，這會翻轉信任模型。平時 NAS 是客戶端、伺服器是監聽方；但在 CoA 與 Disconnect 之中，伺服器變成客戶端，而 NAS 必須被設定成願意接受入站請求（通常使用標準埠 3799），並信任伺服器的來源位址與共享金鑰。防火牆、NAT 與雲端安全群組經常擋住這個方向，這正是動態授權在實驗室裡行得通、在生產環境卻失效的最常見原因。最後，這些訊息不攜帶任何使用者憑證，因此它們不是認證事件；記錄時應視為附有操作者身分的行政動作，而非登入。

一個好用的心智模型：Access-Request 是在門口提出的問題，而 CoA 與 Disconnect 是從門縫塞進去、給已經在裡面的人的紙條。門是同一道門，筆跡也用同樣方式驗證，但收件人與含義都不一樣——而如果你不清楚紙條是給哪一個房間的，它就會被錯的人讀到，或者根本無人閱讀。

## Key Takeaway

CoA and Disconnect-Request reuse the exact same packet machinery as a login but travel server-to-NAS and address a session rather than a user, so their reliability depends entirely on how well the server can reconstruct that session from attributes it stored earlier.

## Related Concepts
- Session identity reconstruction from NAS attributes
- Inbound server-to-NAS trust and firewall direction

## Diagram
```mermaid
flowchart TD
    A[Server records session attributes] --> B[Session bookkeeping]
    B --> C[Server initiates Disconnect or CoA]
    C --> D[NAS matches session by MAC and port]
    D --> E{Port still assigned}
    E -->|Yes| F[NAS tears down or changes session]
    E -->|No| G[Wrong session or no match]
    F --> H[NAS replies with ACK or NAK]
```
