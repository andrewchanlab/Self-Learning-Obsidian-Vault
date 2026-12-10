---
title: "2026-12-09 - Radius Server - Learning Point 134"
tags:
  - learning
  - radius-server
created: 2026-12-09
---

# The RADIUS Server as a Negotiator: How Accept, Reject, and Challenge Form a Conversation

## English

Most people picture RADIUS as a question-and-answer machine: you ask, it says yes or no. In reality the protocol has three primary reply codes for an Access-Request — Access-Accept, Access-Reject, and Access-Challenge — and the third one turns a single transaction into a multi-round negotiation. An Access-Challenge means "I am not finished with you yet; here is something more I need." The server sends back a challenge payload (often an EAP-Message attribute, or a prompt for a one-time code) together with a State attribute, and the NAS must resend the original request with that State echoed back verbatim so the server can recognise which conversation this is.

The State attribute is the glue. RADIUS itself is stateless at the packet level — every request stands alone — so the server cannot rely on a TCP-like connection to remember where it was. Instead it stashes the conversation context in its own memory, keyed by the opaque State value it handed out, and trusts the NAS to return it. If the NAS drops the State, the server sees a fresh request and the negotiation restarts from the beginning. This is why some clients loop endlessly against a server that keeps issuing challenges: the client is not honouring the contract.

A concrete example: a user connects to Wi-Fi with a password plus a hardware token. The first Access-Request carries the username and password. The server verifies the password, sees the account requires a second factor, and replies Access-Challenge with a prompt. The user types the six-digit code, the NAS sends a new Access-Request containing the code and the State, and only then does the server issue Access-Accept. Three packets, one logical login.

Challenge also underpins EAP, where the entire authentication method (TLS handshake, password exchange, whatever) rides inside a series of Access-Challenge and Access-Request round trips. Each round is a separate UDP exchange, and the EAP-Message attribute carries the fragment of the tunneled conversation. The server is not merely judging credentials; it is running a state machine across many packets.

The practical lesson is that timeouts and retransmissions must be tuned for the whole negotiation, not a single packet. A NAS that gives up after one unanswered request will break any method requiring a challenge, and a server that issues challenges without bounding the number of rounds invites denial-of-service through endless half-finished logins. Treat the reply code as a verb in a dialogue, not a verdict.

## 中文

多數人想像 RADIUS 是一部問答機：你問，它答是或否。實際上，協議對 Access-Request 有三種主要回覆碼——Access-Accept、Access-Reject 和 Access-Challenge——而第三種會把單一次交易變成多回合的協商。Access-Challenge 的意思是「我還沒處理完你；我還需要多一點東西」。伺服器會回傳一個挑戰負載（通常是 EAP-Message 屬性，或要求一次性密碼的提示），並附上一個 State 屬性；NAS 必須把該 State 原封不動地回送，連同原本的請求一併重送，伺服器才能辨認這是哪一段對話。

State 屬性就是黏合劑。RADIUS 在封包層面本身是無狀態的——每個請求各自獨立——所以伺服器不能倚賴像 TCP 連線那樣的東西來記住自己走到哪裡。它改為把對話上下文存在自己的記憶體裡，以它發出的那個不透明 State 值作為索引，並信任 NAS 會把它送回來。如果 NAS 丟掉 State，伺服器看到的是一個全新的請求，協商就從頭開始。這正是為何有些用戶端會對著一部不斷發出挑戰的伺服器無限迴圈：用戶端沒有遵守這份契約。

一個具體例子：使用者用密碼加硬件令牌連接 Wi-Fi。第一個 Access-Request 帶著使用者名稱和密碼。伺服器驗證密碼，發現該帳戶需要第二因素，於是回覆 Access-Challenge 並附上提示。使用者輸入六位數驗證碼，NAS 送出一個包含驗證碼和 State 的新 Access-Request，這時伺服器才發出 Access-Accept。三個封包，一次邏輯登入。

Challenge 也是 EAP 的基礎：整個認證方法（TLS 握手、密碼交換，諸如此類）都藏在連串的 Access-Challenge 與 Access-Request 往返之中。每一回合都是一次獨立的 UDP 交換，而 EAP-Message 屬性則攜帶隧道對話的片段。伺服器不只是判斷憑證，它是在橫跨多個封包之上運行一個狀態機。

實務上的教訓是：逾時與重傳必須針對整個協商來調校，而不是單一封包。一個在單次未獲回應後就放棄的 NAS，會破壞任何需要挑戰的方法；而一個發出挑戰卻不限制回合數的伺服器，則會招來以無盡半完成登入所發動的阻斷服務攻擊。把回覆碼視為對話中的一個動詞，而不是一句判決。

## Key Takeaway

Access-Challenge turns RADIUS from a yes/no oracle into a multi-round negotiation, with the State attribute as the only thread holding the conversation together.

## Related Concepts
- State attribute
- EAP-Message fragmentation

## Diagram
```mermaid
flowchart TD
    A[Access Request] --> B[Server checks credentials]
    B --> C{Password valid}
    C -->|No| D[Access Reject]
    C -->|Yes| E[Access Challenge with State]
    E --> F[NAS resends with State and code]
    F --> G[Server verifies second factor]
    G --> H[Access Accept]
```
