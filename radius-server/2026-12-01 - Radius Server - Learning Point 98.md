---
title: "2026-12-01 - Radius Server - Learning Point 98"
tags:
  - learning
  - radius-server
created: 2026-12-01
---

# The RADIUS Server as a Witness: What the Audit Trail Can and Cannot Prove

## English

A RADIUS server sits at the exact moment a decision is made about who gets on the network, which makes its logs tempting to treat as an authoritative record of history. But the protocol's own design limits what those logs can prove. RADIUS is stateless at the packet level: an Access-Request arrives, the server evaluates it, and a reply goes out. The server only knows a session exists because the NAS tells it — through an Accounting-Request Start, or because the next Access-Request happens to carry the same Calling-Station-Id. If accounting is not configured, or the NAS drops an Accounting-Stop, the server's picture of who was online silently diverges from reality.

Consider a concrete case: a user authenticates at 09:00 and the Access-Accept is logged. At 09:40 the switch port is administratively disabled by an engineer. No RADIUS message is generated, because the NAS has no obligation to tell the server about a local action. The log still says the user was authorised; the network says otherwise. An auditor reading only the RADIUS log would conclude the session lasted until the next Accounting-Stop, which may never arrive. This is the gap between what the protocol records (decisions and reported events) and what actually happened (enforcement actions taken locally).

There is also the question of what a log entry even means. An Access-Accept is a decision, not a connection. The NAS might reject the reply because the VLAN it names does not exist, because the port is in an error-disabled state, or because a downstream policy overrides it. The RADIUS server has no visibility into any of that. Its log faithfully records 'I said yes', which is not the same as 'the user got in'. Treating an Access-Accept as proof of access is one of the most common audit mistakes in NAC deployments.

For genuine evidence you need correlation across three sources: the RADIUS decision log, the NAS's own session table or syslog, and ideally switch port state history. The RADIUS log gives you the 'why' (which policy matched, which identity store answered), the NAS gives you the 'what' (was the port actually enabled, what VLAN was applied), and the two must be joined on a session identifier such as Acct-Session-Id or the Calling-Station-Id plus timestamp. Where the two disagree, that disagreement is often the most interesting security signal you have.

Finally, retention and privacy shape what the trail is good for. RADIUS logs commonly capture User-Name, Calling-Station-Id (a MAC address), NAS-Identifier, and timestamps — enough to reconstruct a person's physical movements through a building. A log kept for twelve months for troubleshooting purposes becomes, in effect, a location history. The design question is not 'should we log?' but 'what is the minimum we must keep, for how long, and who can query it?' Answer that deliberately, because the default answer is usually 'everything, forever, and everyone'.

## 中文

RADIUS 伺服器恰好站在「誰可以上網」這個決定發生的那一刻，所以它的日誌很自然會被當成權威的歷史紀錄。但協定本身的設計限制了這些日誌能證明什麼。RADIUS 在封包層面是無狀態的：一個 Access-Request 進來，伺服器評估它，然後送出回覆。伺服器之所以知道某個 session 存在，純粹是因為 NAS 告訴它——透過 Accounting-Request Start，或者因為下一個 Access-Request 剛好帶著相同的 Calling-Station-Id。如果沒有設定 accounting，或者 NAS 漏掉了一個 Accounting-Stop，伺服器對「誰線上上」的影象就會無聲地與現實脫節。

舉個具體例子：使用者在 09:00 認證成功，Access-Accept 被記錄下來。09:40 時，工程師在交換器上把該埠行政性關閉。整個過程不會產生任何 RADIUS 訊息，因為 NAS 沒有義務把本地動作告知伺服器。日誌仍然寫著該使用者已獲授權；網路的事實卻相反。只看 RADIUS 日誌的稽核員會推論 session 一直持續到下一個 Accounting-Stop，而那個 Stop 可能永遠不會來。這就是協定所記錄的（決定與被回報的事件）與實際發生的（本地執行的強制動作）之間的落差。

還有一個問題：一筆日誌紀錄到底代表什麼？Access-Accept 是一個「決定」，不是一條「連線」。NAS 可能因為回覆裡指定的 VLAN 不存在、因為埠處於 error-disabled 狀態、或因為下游政策覆寫而拒絕這個回覆。RADIUS 伺服器對這些完全沒有可見度。它的日誌忠實記錄了「我說可以」，但這不等於「使用者進來了」。把 Access-Accept 當成存取的證明，是 NAC 部署中最常見的稽核錯誤之一。

要取得真正的證據，你需要關聯三個來源：RADIUS 的決定日誌、NAS 自己的 session 表或 syslog，最好再加上交換器埠狀態的歷史。RADIUS 日誌給你「為什麼」（哪條政策命中、哪個身分來源回答），NAS 給你「實際上發生了什麼」（埠是否真的啟用、套用了哪個 VLAN），兩者必須用 session 識別碼（例如 Acct-Session-Id，或 Calling-Station-Id 加時間戳）串接起來。當兩者不一致時，那個不一致往往正是你手上最有意思的安全訊號。

最後，儲存期限與隱私決定了這條痕跡的用途。RADIUS 日誌通常會捕捉 User-Name、Calling-Station-Id（MAC 位址）、NAS-Identifier 與時間戳——足以重建一個人在建築物內的實體移動軌跡。一份為了排錯而保留十二個月的日誌，實質上就變成了一份位置歷史。設計問題不是「我們該不該記錄？」，而是「我們最少必須保留什麼、保留多久、誰可以查詢？」。請刻意回答這個問題，因為預設答案通常是「全部、永久、所有人」。

## Key Takeaway

A RADIUS log proves what the server decided, not what the network enforced — real evidence requires correlating the decision log with the NAS's own session state.

## Related Concepts
- RADIUS Accounting
- Audit trail correlation

## Diagram
```mermaid
flowchart TD
    A[Access Request arrives] --> B[RADIUS evaluates policy]
    B --> C[Access Accept logged]
    C --> D[NAS receives reply]
    D --> E[NAS may reject reply]
    C --> F[Log says authorized]
    F --> G[No accounting message]
    G --> H[Log diverges from reality]
    E --> H
```
