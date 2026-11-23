---
title: "2026-11-22 - Radius Server - Learning Point 84"
tags:
  - learning
  - radius-server
created: 2026-11-22
---

# Stateless by Design: Why RADIUS Servers Keep Their Own Memory of You

## English

The RADIUS protocol itself is stateless in the sense that each Access-Request is a self-contained question and each Access-Accept or Access-Reject is a self-contained answer. Nothing in the packet format requires the server to remember the previous packet from the same client. Yet almost every real deployment depends on the server remembering a great deal: which sessions are currently active, how many simultaneous logins a user already has, whether a challenge was issued moments ago, and whether a CoA (Change of Authorization) should be sent to a particular NAS. This memory is not part of the protocol; it is a layer the server builds on top of it, and understanding that distinction explains many surprising behaviours.

The most visible example is simultaneous-use enforcement. When a user authenticates, the server can consult its accounting records — Session-Start and Interim-Update packets from the NAS — to count how many live sessions already exist for that identity. If the count exceeds a policy limit, the server rejects the new request even though the credentials were perfectly valid. The rejection is a policy decision resting on state that the protocol never asked the server to keep. If accounting packets are lost, delayed, or the NAS forgets to send a Stop record, that state drifts out of sync with reality, and users find themselves locked out or, worse, allowed in twice.

EAP makes the statefulness even more pronounced. A single EAP conversation spans multiple Access-Request/Access-Challenge round trips, and the server must correlate each new request with the in-progress conversation. Because RADIUS has no session identifier for this purpose, servers typically key on a combination of the NAS address, the NAS-Port, and the User-Name or Calling-Station-Id, and they store the EAP state in an in-memory cache with a timeout. If a request arrives at a different server in a load-balanced pool, that server has no matching state and the conversation collapses. This is the practical reason why EAP deployments often pin a client to a server or replicate state across the pool.

A subtler consequence is the second-request anomaly. A retransmitted Access-Request — the same packet arriving again because the reply was lost — may be answered differently the second time if the server's state changed in between. Perhaps the first answer triggered an accounting update that pushed the user over a simultaneous-use limit, or a CoA revoked the session. The protocol's duplicate detection, which uses the Identifier and source, helps but does not fully solve this, because a genuine second request from the user looks identical to a retransmission at the packet level.

For designers, the lesson is to treat server-side state as a first-class architectural concern. Decide where it lives (in-memory, a shared cache, a database), how long it survives, and what happens when it is lost. Document which behaviours depend on it, because those behaviours will differ after a restart, a failover, or a cache eviction. The protocol will keep answering questions; whether the answers are consistent depends entirely on the memory you chose to build around it.

## 中文

RADIUS 協議本身是無狀態的，意思是每個 Access-Request 都是一個自成一體的問題，而每個 Access-Accept 或 Access-Reject 都是一個自成一體的答案。封包格式中沒有任何東西要求伺服器記住來自同一客戶端的前一個封包。然而，幾乎每個真實部署都依賴伺服器記住大量東西：目前哪些工作階段處於活躍狀態、某使用者已有多少個同時登入、剛才是否發出過挑戰，以及是否應向某部 NAS 送出 CoA（Change of Authorization，授權變更）。這份記憶並不屬於協議；它是伺服器在協議之上自行建立的一層，而理解這個區別就能解釋許多令人意外的行為。

最明顯的例子是同時使用（simultaneous-use）的強制執行。當使用者認證時，伺服器可以查閱它的計費記錄——來自 NAS 的 Session-Start 與 Interim-Update 封包——去計算該身分目前已有多少個活躍工作階段。若數目超過政策上限，伺服器就會拒絕新的請求，即使憑證完全有效。這個拒絕是一項基於協議從未要求伺服器保留之狀態的政策決定。若計費封包遺失、延遲，或 NAS 忘記送出 Stop 記錄，這份狀態就會與現實脫節，使用者會發現自己被鎖在外面，或更糟——被允許登入兩次。

EAP 令有狀態性更為明顯。一次 EAP 對話橫跨多個 Access-Request／Access-Challenge 來回，伺服器必須把每個新請求與進行中的對話關聯起來。由於 RADIUS 沒有為此提供工作階段識別碼，伺服器通常以 NAS 位址、NAS-Port，以及 User-Name 或 Calling-Station-Id 的組合為鍵，並把 EAP 狀態存放在一個有逾時設定的記憶體快取中。若請求在負載平衡池中抵達另一部伺服器，該伺服器沒有對應狀態，對話就會崩解。這就是為何 EAP 部署往往把客戶端固定到某部伺服器，或在整個池中複製狀態。

一個更微妙的後果是「第二次請求」的異常。一個重傳的 Access-Request——因為回覆遺失而再次抵達的同一個封包——若伺服器狀態在這段期間改變了，第二次可能會得到不同的答案。也許第一個答案觸發了一次計費更新，令使用者超過同時使用上限，或一次 CoA 撤銷了該工作階段。協議的重複偵測（使用 Identifier 與來源）有幫助，但無法完全解決，因為在封包層面，來自使用者的真正第二個請求與一次重傳看起來一模一樣。

對設計者而言，教訓是把伺服器端狀態視為一等架構議題。決定它存放在哪裡（記憶體、共享快取、資料庫）、存活多久，以及遺失時會發生什麼。記錄哪些行為依賴它，因為那些行為在重新啟動、容錯切換或快取逐出之後都會不同。協議會繼續回答問題；答案是否一致，完全取決於你在它周圍選擇建立的記憶。

## Key Takeaway

RADIUS packets are stateless, but every meaningful policy — simultaneous-use, EAP continuation, CoA targeting — depends on server-side state you must design, replicate, and expire deliberately.

## Related Concepts
- Session Limits and Simultaneous-Use
- Why RADIUS Answers Differently on the Second Try

## Diagram
```mermaid
flowchart TD
    A[Access Request arrives] --> B[Server checks own memory]
    B --> C[Count active sessions]
    B --> D[Match EAP conversation]
    B --> E[Check policy limits]
    C --> E
    D --> E
    E --> F[Access Accept]
    E --> G[Access Reject]
    H[Accounting packets] --> C
```
