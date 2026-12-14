---
title: "2026-12-12 - Radius Server - Learning Point 144"
tags:
  - learning
  - radius-server
created: 2026-12-12
---

# Why RADIUS Has No Error Report: The Missing NAK

## English

Most protocols have a way to say 'I did not understand that.' TCP has RST. HTTP has 400 Bad Request. ICMP has an entire family of error messages. RADIUS, by design, has none of these for the request path. If a NAS sends a malformed Access-Request — a truncated attribute, an unknown code, a length field that does not match the actual bytes — the server's typical behaviour is to drop the packet silently. The NAS sees nothing, waits for its retransmission timer, sends the same broken packet again, and eventually gives up. From the operator's chair this looks like 'the server is down,' even though the server is running fine and simply refusing to engage.

Why would a protocol choose silence? RADIUS was designed in an era when the server might be handling thousands of requests per second and the NAS might be a cheap switch with a tiny CPU. Sending an error response costs bandwidth and creates a new attack surface: an attacker could flood the server with garbage and force it to emit error packets, which is a reflection and amplification vector. Silence is cheap and safe. It also matches the security posture of the era: revealing why a request was rejected can leak information, so the protocol simply declines to answer.

There is one exception worth knowing: the Message-Authenticator attribute. If a request includes a Message-Authenticator and it fails to verify, the server is expected to silently discard the packet — still no NAK. And if a request lacks a Message-Authenticator when the server requires one (as it must for EAP), it is also discarded. In both cases the wire is quiet. The only place errors surface is in the server's own debug log, which is why operators learn to run the server in debug mode when chasing a mystery.

The practical implication is that debugging a RADIUS problem almost always requires visibility on both sides. On the NAS you see 'no response, retransmitting.' On the server, if you have debug output, you see 'ignoring request from unknown client' or 'invalid Message-Authenticator, dropping packet.' Without that second view you are guessing. This is why good RADIUS deployments enable a debug or detail log on a staging server, and why some shops run a packet capture on the server interface as a matter of routine when a new NAS is being brought online.

A second implication concerns design. Because RADIUS cannot report errors, a NAS has no way to distinguish 'the server rejected my packet as malformed' from 'the server is unreachable' from 'the shared secret is wrong.' All three look identical: timeout, retransmit, timeout, give up. Failover logic on the NAS will happily mark a perfectly healthy server as dead because of a configuration mismatch, and the operator may spend hours suspecting the network. Knowing that RADIUS has no error channel changes how you investigate: you stop asking 'what did the server say' and start asking 'did the server even see the packet.'

## 中文

大多數協定都有辦法說「我不明白」。TCP 有 RST。HTTP 有 400 Bad Request。ICMP 有整整一家族的錯誤訊息。RADIUS 在設計上，對請求路徑完全沒有這些東西。如果 NAS 送出一個格式錯誤的 Access-Request——截斷的屬性、未知的碼、與實際位元組不符的長度欄位——伺服器的典型行為是默默丟棄封包。NAS 什麼都看不到，等待它的重傳計時器，再送出同一個壞掉的封包，最後放棄。從維運人員的角度看，這看起來像「伺服器掛了」，即使伺服器運作正常，只是拒絕理會。

為什麼一個協定會選擇沉默？RADIUS 設計的時代，伺服器可能每秒處理數千個請求，而 NAS 可能是一臺 CPU 很小的便宜交換器。送出錯誤回應會消耗頻寬，並創造新的攻擊面：攻擊者可以用垃圾封包淹沒伺服器，迫使它發出錯誤封包，這是一種反射與放大的攻擊向量。沉默既便宜又安全。它也符合那個時代的安全思維：揭露請求為何被拒可能會洩漏資訊，所以協定乾脆選擇不回答。

有一個值得知道的例外：Message-Authenticator 屬性。如果請求包含 Message-Authenticator 而驗證失敗，伺服器應該默默丟棄封包——仍然沒有 NAK。而如果請求缺少 Message-Authenticator 而伺服器要求必須有（例如 EAP 時必須有），也會被丟棄。這兩種情況下，網路上都是一片安靜。錯誤唯一浮現的地方是伺服器自己的偵錯日誌，這就是為什麼維運人員在追查神秘問題時，會學會以偵錯模式執行伺服器。

實際的含義是：偵錯 RADIUS 問題幾乎總是需要兩邊的可見性。在 NAS 上你看到「沒有回應，重傳中」。在伺服器上，如果你有偵錯輸出，你看到「忽略來自未知客戶端的請求」或「無效的 Message-Authenticator，丟棄封包」。沒有第二個視角，你就是在猜。這就是為什麼好的 RADIUS 部署會在測試伺服器上啟用偵錯或詳細日誌，也是為什麼有些單位在新 NAS 上線時，會例行性地在伺服器介面上做封包擷取。

第二個含義與設計有關。因為 RADIUS 無法回報錯誤，NAS 無法區分「伺服器把我的封包當成格式錯誤而拒絕」、「伺服器不可達」和「共享金鑰錯了」。這三種情況看起來一模一樣：逾時、重傳、逾時、放棄。NAS 上的容錯邏輯會因為一個設定不符，就輕易把一臺完全健康的伺服器標記為死亡，而維運人員可能花好幾個小時懷疑網路。知道 RADIUS 沒有錯誤通道，會改變你調查的方式：你不再問「伺服器說了什麼」，而是開始問「伺服器到底有沒有看到這個封包」。

## Key Takeaway

RADIUS has no error response for malformed or unauthenticated requests — it silently drops them — so every diagnosis must start with proving whether the server saw the packet at all.

## Related Concepts
- Silent packet drop
- Debug logging on the AAA server

## Diagram
```mermaid
flowchart TD
    A[NAS sends Access Request] --> B{Malformed or bad authenticator}
    B -->|Yes| C[Server silently discards]
    B -->|No| D[Server processes request]
    C --> E[NAS sees no reply]
    E --> F[NAS retransmits timer]
    F --> A
    E --> G[NAS gives up]
    C --> H[Error only in server debug log]
```
