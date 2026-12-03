---
title: "2026-11-28 - Radius Server - Learning Point 105"
tags:
  - learning
  - radius-server
created: 2026-11-28
---

# The Two Kinds of Silent Failure: Wrong Answer vs. No Answer

## English

A RADIUS deployment can fail in two completely different ways, and confusing them is one of the most common operational mistakes. The first is a wrong answer: the server responds promptly, but with an Access-Reject when it should have been an Accept, or vice versa. The second is no answer at all: the request goes out and nothing comes back before the client's retransmission timer fires. These two failures have different causes, different diagnostics, and different blast radii, yet from the user's seat they both look like "I can't get on the Wi-Fi."

A wrong answer is a policy or data problem. The credential may be correct but the account is disabled; the group membership may not have propagated to the cache; a realm routing rule may be sending the request to the wrong backend; an attribute filter may be pruning a required reply attribute. Because the server did respond, the debug log will show a complete request-and-reply cycle, and the diagnosis is a matter of reading what the policy actually decided versus what you expected. Wrong answers tend to be deterministic: the same user fails the same way every time, which makes them reproducible and testable.

No answer is a transport or reachability problem, and it is far more insidious because the protocol is built on UDP. If the request or the reply is dropped by a firewall, lost to a routing loop, or discarded because the shared secret does not match, the client sees only silence. RADIUS clients handle silence by retransmitting, often several times, before finally marking the server dead and failing over. During that window the user experiences a long delay followed by a rejection that has nothing to do with their credentials. Worse, the server may have actually received the request and sent a reply that was dropped on the way back, so the server's logs show a success while the client records a failure.

Shared-secret mismatches deserve special mention because they produce this exact asymmetry. The server computes a response authenticator using its copy of the secret and sends it; the client recomputes it with a different secret, the values disagree, and the client silently discards the packet. No error is logged on the client beyond a generic timeout, and the server believes it answered correctly. This is why a secret mismatch is often misdiagnosed as a network problem for hours.

A practical discipline follows: always determine which class of failure you are in before investigating. Does the server log show the request arriving? Does it show a reply being sent? Does the client log show any response at all? Those three yes/no questions partition the problem space cleanly. Treating a silent timeout as a policy bug, or a policy reject as a network fault, wastes the most valuable resource in an outage: time.

## 中文

RADIUS 部署可以用兩種完全不同的方式失敗，而把兩者混淆是最常見的營運錯誤之一。第一種是錯誤的答案：伺服器迅速回應，但本應是 Access-Accept 卻回了 Access-Reject，或反過來。第二種是完全沒有答案：請求送出後，在使用者端的重傳計時器觸發之前，什麼都沒有回來。這兩種失敗有不同的成因、不同的診斷方法、不同的影響範圍，但從使用者的角度來看，兩者都像「我連不上 Wi-Fi」。

錯誤的答案是政策或資料問題。憑證可能正確但帳戶已停用；群組成員資格可能未傳播到快取；realm 路由規則可能把請求送到錯誤的後端；屬性過濾器可能剪掉了必要的回覆屬性。因為伺服器確實有回應，debug 記錄會顯示完整的請求和回覆週期，診斷就變成閱讀政策實際作了什麼決定，對比你期望的結果。錯誤答案通常是確定性的：同一個使用者每次都以同一方式失敗，因此可重現、可測試。

沒有答案則是傳輸或可達性問題，而且因為協定建基於 UDP，它更加陰險。若請求或回覆被防火牆丟棄、因路由迴圈而迷失，或因共享金鑰不符而被丟棄，使用者端只會見到沉默。RADIUS 使用者端應對沉默的方式是重傳，往往重試數次，最後才把伺服器標記為死亡並切換。在那段視窗內，使用者經歷的是長時間延遲，然後是一個與其憑證毫無關係的拒絕。更糟的是，伺服器可能實際已收到請求並送出回覆，只是回程被丟棄，於是伺服器記錄顯示成功，使用者端卻記錄失敗。

共享金鑰不符值得特別一提，因為它正好產生這種不對稱。伺服器用自己那份金鑰計算回應認證碼並送出；使用者端用另一份金鑰重算，數值不符，於是靜靜丟棄封包。使用者端除了籠統的逾時之外不會記錄任何錯誤，而伺服器相信自己已正確回答。這就是為何金鑰不符往往被誤診為網路問題好幾個小時。

由此可得一套實務紀律：在調查之前，先確定自己身處哪一類失敗。伺服器記錄有顯示請求到達嗎？有顯示回覆送出嗎？使用者端記錄有顯示任何回應嗎？這三個是非題把問題空間乾淨地分割開來。把沉默逾時當成政策錯誤，或把政策拒絕當成網路故障，會浪費停機期間最寶貴的資源：時間。

## Key Takeaway

Separate wrong-answer failures (policy/data, deterministic, visible in logs) from no-answer failures (transport/secret, silent, asymmetric) before investigating, because the diagnostic paths are completely different.

## Related Concepts
- Shared secret mismatch symptoms
- Retransmission and dead-server detection

## Diagram
```mermaid
flowchart TD
    A[Access Request Sent] --> B{Reply Received}
    B -->|Yes| C[Wrong Answer]
    B -->|No| D[No Answer]
    C --> E[Policy or Data Problem]
    C --> F[Deterministic Reproducible]
    D --> G[Transport or Reachability Problem]
    D --> H[Retransmit then Failover]
```
