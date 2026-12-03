---
title: "2026-11-30 - Radius Server - Learning Point 111"
tags:
  - learning
  - radius-server
created: 2026-11-30
---

# Why the Server Cannot Answer the Same Question Twice the Same Way

## English

RADIUS is often described as stateless, but that is misleading. The protocol itself carries no session state: every Access-Request is a fresh, self-contained question. The server, however, is anything but stateless. It maintains a session cache, a simultaneous-use counter, a challenge state for EAP conversations, and a replay window keyed by the Request Authenticator. The result is that the same username, password, and NAS can produce different answers on two consecutive attempts, and understanding why is essential for operations.

Consider simultaneous-use enforcement. The first login from a user is accepted; the server records the session in its tracking table. If the same user tries to log in again from a second NAS before the first session is torn down, the server may reject the second attempt, or disconnect the first via CoA, or accept both depending on policy. The credentials were identical; the answer differed because the server remembered something. Similarly, a step-up challenge (Access-Challenge) requires the server to remember the state of the EAP conversation between the challenge and the response. If the server restarts mid-conversation, the response arrives with a State attribute the server no longer recognises, and the login fails silently from the user's perspective.

The replay window is another source of non-determinism. RADIUS uses the Request Authenticator as a nonce to bind the reply to the request and to detect replays. A server that has recently seen a Request Authenticator will reject a duplicate as a replay. If a NAS retransmits a request because the reply was lost, the server must recognise the duplicate and resend the cached reply rather than re-evaluating policy. This means the server keeps a short-lived cache of recent (Request Authenticator, reply) pairs. When that cache is full or the server restarts, a retransmitted request can be re-evaluated from scratch, producing a different answer if any underlying state (like a group membership or a time-of-day rule) has changed in between.

Policy itself is often stateful. A time-of-day rule, a rate-limit counter, a failed-attempt lockout counter, a quarantine flag set by an earlier posture check — all of these live outside the packet. Two identical Access-Requests one second apart can traverse different branches of the policy tree because a counter was incremented in between. This is not a bug; it is the point. The protocol is stateless so that any server can answer any request; the implementation is stateful so that the answer can reflect the real world.

The operational lesson is to treat every login as a query against a mutable world, not as a pure function. When investigating an intermittent reject, do not assume the credentials are wrong; check the session table, the lockout counters, the challenge state, and the replay cache. And when planning for high availability, remember that state must be replicated or made sticky, or a failover mid-session will produce an answer that surprises the user.

## 中文

RADIUS 常被形容為無狀態，但這說法有誤導性。協定本身不攜帶會話狀態：每個 Access-Request 都是嶄新、自成一體的問題。然而伺服器絕非無狀態。它維護會話快取、同時使用計數器、EAP 對話的挑戰狀態，以及以 Request Authenticator 為鍵的重放視窗。結果是，同一使用者名稱、密碼與 NAS，在連續兩次嘗試中可能得到不同答案，理解其原因對營運至關重要。

以同時使用限制為例。使用者的第一次登入被接受；伺服器在追蹤表中記錄該會話。若同一使用者在第一個會話被拆除前，從第二臺 NAS 再次登入，伺服器可能拒絕第二次嘗試、透過 CoA 中斷第一次，或依政策兩者皆接受。憑證完全相同；答案不同，是因為伺服器記住了某些東西。同樣地，升級挑戰（Access-Challenge）要求伺服器在挑戰與回應之間記住 EAP 對話的狀態。若伺服器在對話中途重啟，回應帶著伺服器已不認識的 State 屬性抵達，而從使用者的角度來看，登入便無聲地失敗了。

重放視窗是另一個非確定性來源。RADIUS 以 Request Authenticator 作為一次性隨機值，把回應繫結到請求並偵測重放。最近見過某個 Request Authenticator 的伺服器，會把重複者視為重放而拒絕。若 NAS 因回應遺失而重傳請求，伺服器必須辨識出重複，並重送快取的回應，而非重新評估政策。這意味著伺服器保留一份短期的（Request Authenticator，回應）配對快取。當該快取已滿或伺服器重啟時，重傳的請求可能從頭被重新評估，若期間任何底層狀態（例如群組成員資格或時段規則）已改變，便會產生不同答案。

政策本身也常是有狀態的。時段規則、速率限制計數器、失敗嘗試鎖定計數器、由較早前的姿態檢查所設定的隔離旗標——這些都存在於封包之外。相隔一秒的兩個相同 Access-Request，可能因期間某個計數器被遞增，而走過政策樹的不同分支。這不是缺陷，而是重點所在。協定無狀態，是為了讓任何伺服器都能回答任何請求；實作有狀態，是為了讓答案能反映真實世界。

營運上的教訓是：把每次登入視為對可變世界的查詢，而非純函式。調查間歇性的拒絕時，不要假設憑證有誤；應檢查會話表、鎖定計數器、挑戰狀態與重放快取。規劃高可用性時，也要記得狀態必須被複製或做成黏性，否則會話中途的故障轉移將產生令使用者意外的答案。

## Key Takeaway

The RADIUS protocol is stateless but every real server is stateful, so identical requests can legitimately yield different answers and debugging must include server-side state.

## Related Concepts
- Simultaneous-Use enforcement
- Request Authenticator replay detection

## Diagram
```mermaid
flowchart TD
    A[Access Request Arrives] --> B[Check Request Authenticator Cache]
    B --> C{Duplicate Detected}
    C -->|Yes| D[Resend Cached Reply]
    C -->|No| E[Evaluate Policy]
    E --> F[Check Session Cache]
    F --> G{State Conflict}
    G -->|Yes| H[Reject Or CoA]
    G -->|No| I[Accept And Record Session]
```
