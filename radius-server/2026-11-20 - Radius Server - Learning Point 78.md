---
title: "2026-11-20 - Radius Server - Learning Point 78"
tags:
  - learning
  - radius-server
created: 2026-11-20
---

# The Reply That Arrives Too Late: Idempotency and Replay in RADIUS

## English

UDP gives RADIUS no delivery guarantee, so the client retransmits when it does not hear back in time. That is covered elsewhere, but a subtler question remains: what happens when the reply was actually sent, just slow? The server may have already granted access, written an accounting record, or triggered a CoA — and now a duplicate Access-Request from the same client arrives carrying the same Identifier and the same Request Authenticator. The server has to decide whether this is a new login or a retry. Getting that decision wrong is how you end up with two sessions for one user, or a double-charged quota.

The Request Authenticator is the tool that makes this decidable. It is a 16-byte value the client generates, and for a retransmission the client must reuse the exact same Request Authenticator and Identifier. RFC 2865 requires this precisely so the server can recognise a duplicate. A server implementation typically keeps a short-lived cache of recently seen (client, Identifier, Request Authenticator) tuples and, on a match, replays the original reply instead of reprocessing the request. If the tuple differs but the Identifier matches, the server should treat it as a new request — but many implementations only key on Identifier plus source IP, which is why Identifier reuse across a slow network can confuse things.

Idempotency matters most for side effects. An Access-Accept itself is harmless to repeat, but Accounting-Start is not: a duplicate Start can create a phantom session that never stops, inflating Simultaneous-Use counts and skewing billing. CoA requests are worse, because they push configuration to the NAS and a duplicate disconnect can drop a user who had already reconnected. The protocol's answer is the same in each case: make the operation idempotent at the application layer, and use the Request Authenticator as the deduplication key rather than the Identifier alone.

A practical pattern is to give every accounting record a composite identity — Acct-Session-Id plus NAS-IP-Address — and to upsert rather than insert. If the same Acct-Session-Id arrives twice, the second write is a no-op or an update, not a new row. For CoA, the server should record which sessions it has already acted on and skip repeats within a short window. These are application-level fixes for a transport-level problem, and they are the difference between a RADIUS deployment that survives a congested link and one that quietly corrupts its own records.

There is also a security angle. An attacker who can capture a Request Authenticator and replay it might try to force the server to replay an Access-Accept, or to trigger a CoA. The Message-Authenticator attribute (when present) and the shared secret protect integrity, but replay protection depends on the server rejecting stale or duplicate tuples. That is why the deduplication cache should be bounded in time — long enough to cover retransmission windows, short enough that an old capture cannot be replayed hours later. The window is a policy choice, and like all policy choices in RADIUS it should be written down rather than left to defaults.

## 中文

UDP 不給 RADIUS 任何送達保證，所以用戶端在時限內沒收到回應就會重傳。那部分另有章節討論，但還有一個更細微的問題：如果回應其實已經送出，只是慢了，會怎樣？伺服器可能已經授予存取、寫了計費紀錄、或觸發了 CoA——而現在同一個用戶端送來一個重複的 Access-Request，帶著相同的 Identifier 與相同的 Request Authenticator。伺服器必須判斷這是新登入還是重試。判斷錯了，就會出現一個使用者兩條 session，或額度被重複扣款。

Request Authenticator 就是讓這件事可判定的工具。它是用戶端產生的 16 位元組值，而重傳時用戶端必須重用完全相同的 Request Authenticator 與 Identifier。RFC 2865 正是為此要求這樣做，好讓伺服器能認出重複。伺服器實作通常會保留一個短命的快取，記錄最近見過的（用戶端、Identifier、Request Authenticator）三元組，命中時就重播原本的回應，而不是重新處理請求。若三元組不同但 Identifier 相同，伺服器應視為新請求——但許多實作只以 Identifier 加來源 IP 為鍵，這就是為什麼在慢速網路上重用 Identifier 會造成混亂。

冪等性（idempotency）對副作用最為關鍵。Access-Accept 本身重複無害，但 Accounting-Start 不是：重複的 Start 會建立一條永遠不會停止的幽靈 session，膨脹 Simultaneous-Use 計數、扭曲計費。CoA 請求更糟，因為它會推送設定到 NAS，重複的斷線指令可能把一個早已重新連上的使用者踢掉。協定在每種情況下的答案都一樣：在應用層讓操作冪等，並用 Request Authenticator 而非單靠 Identifier 作為去重鍵。

一個實用模式是給每筆計費紀錄一個複合身分——Acct-Session-Id 加 NAS-IP-Address——並用 upsert 而非 insert。同一個 Acct-Session-Id 來兩次，第二次寫入是 no-op 或更新，而不是新的一列。對 CoA 而言，伺服器應記錄它已經對哪些 session 採取過行動，並在短時間窗口內跳過重複。這些都是針對傳輸層問題的應用層修正，也是「能在壅塞鏈路上存活的 RADIUS 部署」與「悄悄弄壞自己紀錄的部署」之間的差別。

還有一個安全角度。能擷取 Request Authenticator 並重播的攻擊者，可能試圖迫使伺服器重播 Access-Accept，或觸發 CoA。Message-Authenticator 屬性（若存在）與共享密鑰保護完整性，但重播防護取決於伺服器拒絕過期或重複的三元組。這就是為什麼去重快取應有時間上限——長到足以涵蓋重傳窗口，短到讓舊的擷取無法在數小時後重播。這個窗口是政策選擇，而一如 RADIUS 裡所有政策選擇，它應該被寫下來，而不是留給預設值。

## Key Takeaway

Retransmission is not just a timeout problem — it is an idempotency problem, and the Request Authenticator is the key that lets the server tell a retry from a new login.

## Related Concepts
- Request Authenticator and duplicate detection
- Idempotent accounting with Acct-Session-Id

## Diagram
```mermaid
flowchart TD
    A[Access Request arrives] --> B[Lookup client Identifier Authenticator]
    B --> C{Cache match}
    C -->|yes| D[Replay original reply]
    C -->|no| E{Identifier matches}
    E -->|yes| F[Treat as new request]
    E -->|no| G[Process request]
    G --> H[Store reply in cache]
    F --> H
```
