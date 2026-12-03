---
title: "2026-12-03 - Radius Server - Learning Point 118"
tags:
  - learning
  - radius-server
created: 2026-12-03
---

# The Server's Own Clock: How Time, Expiry, and Timers Shape Every RADIUS Decision

## English

A RADIUS server is full of clocks, and most of them are invisible until they misbehave. The obvious one is Session-Timeout: a value the server sends in Access-Accept telling the NAS to disconnect the session after N seconds. The less obvious one is the server's own notion of time — the timestamp it stamps on every accounting record, the expiry it applies to cached credentials, the lifetime it gives a cached authorisation decision, and the idle timer it uses to forget a State token that nobody completed. Each of these behaves differently, and each is a place where a wrong assumption shows up as mysterious behaviour weeks later.

Consider Session-Timeout. It is advisory: the NAS is supposed to honour it, but nothing enforces that. Some NASes count from the moment they receive Access-Accept; others count from session establishment; a few reset the timer on reauthentication in ways that surprise operators. If the server sends Session-Timeout=3600 and the switch reauthenticates every 1800 seconds, the effective session may live much longer than the operator expects, because each reauthentication refreshes the timer. This is why Session-Timeout and reauthentication interval must be reasoned about together, not separately.

Accounting timestamps have a parallel problem. The Acct-Delay-Time attribute records how long the NAS held the record before sending it, and the server should subtract it from its own receipt time to estimate when the event actually happened. A NAS with a broken clock can send records with Acct-Delay-Time of hours or negative values, and a naive server will happily store nonsense. Robust deployments sanity-check the delay and either clamp it or flag it, and they keep the server's own clock disciplined — because accounting records are often the only evidence of when a user was online.

Finally, there is the clock inside the server's cache. If the server caches the result of a directory lookup for 60 seconds to save load, then a password change made in the directory takes up to a minute to take effect — and a user who just reset their password will see 「wrong password」 for a minute. Knowing the cache TTL and the reauthentication interval is often the difference between a support ticket and a five-second explanation. Time is not a detail in RADIUS; it is a parameter of every decision.

## 中文

RADIUS 伺服器裡到處都是時鐘，而大多數時鐘要等到出錯才會被注意到。最明顯的是 Session-Timeout：伺服器在 Access-Accept 裡送出的數值，告訴 NAS 在 N 秒後中斷這個工作階段。比較不明顯的是伺服器自己對時間的認知——它為每一筆計費記錄蓋上的時間戳、它套用在快取憑證上的到期時間、它給快取授權決定的存活期，以及它用來忘掉某個沒人完成的 State 權杖的空閒計時器。每一個的行為都不一樣，而每一個都是「假設錯了、幾週後才以神秘現象浮現」的地方。

以 Session-Timeout 為例。它是建議性的：NAS 應該遵守，但沒有任何機制強制。有些 NAS 從收到 Access-Accept 那一刻開始計時；有些從工作階段建立開始；少數在重新認證時以令維運者意外的方重置時計。如果伺服器送出 Session-Timeout=3600，而交換器每 1800 秒重新認證一次，實際工作階段可能活得遠比維運者預期久，因為每次重新認證都重新整理了計時器。這就是為什麼 Session-Timeout 和重新認證間隔必須一起思考，而不是分開看。

計費時間戳有類似的問題。Acct-Delay-Time 屬性記錄 NAS 在送出前把記錄壓了多久，伺服器應該從自己收到的時間裡扣掉它，以估計事件實際發生的時刻。時鐘壞掉的 NAS 可能送出 Acct-Delay-Time 是好幾小時、甚至是負值的記錄，而天真的伺服器會照單全收、存下一堆垃圾。穩健的部署會對這個延遲做合理性檢查，要嘛夾住、要嘛標記出來，並且讓伺服器自己的時鐘保持紀律——因為計費記錄往往是「使用者當時是否線上」的唯一證據。

最後，是伺服器快取裡的時鐘。如果伺服器為了減輕負載，把目錄查詢結果快取 60 秒，那麼在目錄裡改的密碼最多要一分鐘才生效——而剛重設完密碼的使用者會看到「wrong password」長達一分鐘。知道快取 TTL 和重新認證間隔，往往就是「開一張支援單」和「五秒鐘解釋完」之間的差別。在 RADIUS 裡，時間不是細節；它是每一個決策的引數。

## Key Takeaway

Session-Timeout, accounting delays, and cache TTLs are all clocks that interact — reason about them together, or the system will behave in ways no single log line explains.

## Related Concepts
- Session-Timeout vs reauthentication interval
- Acct-Delay-Time

## Diagram
```mermaid
flowchart TD
    A[Access Request Arrives] --> B[Server Checks Cached Decision]
    B --> C[Clock Applies Cache Lifetime]
    C --> D[Access Accept With Session Timeout]
    D --> E[NAS Counts Timer]
    E --> F[Reauthentication Refreshes Timer]
    F --> G[Accounting Record Sent]
    G --> H[Server Subtracts Delay Time]
    H --> A
```
