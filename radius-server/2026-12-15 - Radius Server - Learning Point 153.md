---
title: "2026-12-15 - Radius Server - Learning Point 153"
tags:
  - learning
  - radius-server
created: 2026-12-15
---

# Reading a RADIUS Deployment as a Failure Domain: What Happens When Each Component Dies

## English

A RADIUS deployment is rarely one machine. It is a chain: supplicant, access point or switch, NAS client configuration, network path, RADIUS server process, identity backend, policy store, and the directory or database behind that. Each link has a different failure signature, and the practical skill is learning to recognise which one broke from the outside. A useful exercise is to imagine a single user unable to connect and ask, component by component, what the observable symptom would be.

If the NAS cannot reach any RADIUS server, the user typically experiences a timeout rather than an immediate refusal, because the NAS retransmits and waits before giving up. If the server is reachable but the identity backend is slow, the symptom is the same timeout but the server logs show the request arriving and then stalling at the lookup stage. If the shared secret on one side has been changed, the mismatch surfaces on the *NAS* side, not the server side: the server happily logs a normal Access-Accept, but the NAS computes the Response Authenticator with its own secret, fails to validate what came back, and silently discards the reply — there is no protocol-level way to say 「your secret is wrong」. That silence is one of the most misleading failures in the whole system, and it looks exactly like a dead server from the NAS's point of view.

A second class of failure is semantic rather than transport-level. The server answers Access-Accept, the NAS receives it, and yet the user still cannot pass traffic. This happens when the reply attributes are correct in form but wrong in effect: a VLAN ID the switch does not have, a Filter-Id naming an access control list that was never provisioned, an address pool that is exhausted, or a policy applied to the wrong port type. Because the protocol reports success, every monitoring dashboard stays green while users are stranded. Distinguishing these from transport failures requires looking at the NAS's own logs, not just the AAA server's.

A third class is the stateful one, and it is the hardest. RADIUS servers keep per-conversation state for EAP and challenge flows, keyed by things like the identifier byte, the source address, and the session attributes. If a load balancer spreads the packets of one EAP conversation across two server instances that do not share state, the handshake fails intermittently — sometimes it works, sometimes it does not, depending on which instance received which fragment. Similar symptoms appear when a NAT device rewrites source ports between retransmissions. The tell-tale sign is non-determinism: the same user succeeds on retry, or succeeds from one access point and fails from another.

Finally, consider the failure that is not a failure at all: the deliberate one. When the AAA tier is unreachable, the NAS must choose between fail-open (let the user on without authorization) and fail-closed (deny everyone). That decision is a policy statement about which risk the organisation prefers, and it should be documented and tested, not discovered during an outage. Building a small failure matrix — component, symptom, log signature, blast radius, expected behaviour — turns incident response from guesswork into a checklist, and it is often the single most valuable document a network team can produce about its AAA estate.

## 中文

一個 RADIUS 部署很少只是一臺機器。它是一條鏈：申請端（supplicant）、接入點或交換器、NAS 的客戶端設定、網路路徑、RADIUS 伺服器程式、身分後端、政策儲存，以及背後那層目錄或資料庫。每一環的故障特徵都不一樣，而真正的實務技能，是學會從外部辨認究竟是哪一環壞了。一個很有用的練習是：想像某位使用者無法連線，然後逐個元件地問——如果這一環壞了，外面會看到什麼症狀？

如果 NAS 完全連不到任何 RADIUS 伺服器，使用者通常感受到的是「逾時」而非即時被拒，因為 NAS 會重傳並等待一段時間才放棄。如果伺服器可達但身分後端很慢，症狀同樣是逾時，但伺服器日誌會顯示請求已抵達、然後卡在查詢階段。如果其中一方的共享金鑰被改過，不一致係喺 *NAS* 那一邊浮現，唔係伺服器那邊：伺服器照樣記低一個正常嘅 Access-Accept，但 NAS 用自己嘅金鑰計 Response Authenticator、驗唔過收回嚟嘅嘢，於是默默丟棄咗個回覆——協定本身根本沒有辦法表達「你的金鑰錯了」。這種沉默是整套系統中最容易誤導人的故障之一，從 NAS 的角度看，它與「伺服器已死」完全一模一樣。

第二類故障屬於語意層面，而非傳輸層面。伺服器回了 Access-Accept，NAS 也收到了，但使用者依然過不了流量。這通常發生在回覆屬性「形式正確、效果錯誤」的時候：交換器上根本沒有那個 VLAN ID、Filter-Id 指向一條從未配置的存取控制清單、位址池已耗盡，或者政策套用到了錯誤的埠型別。由於協定回報的是成功，所有監控儀錶板都一片綠燈，使用者卻被困在門外。要把這類故障與傳輸故障區分開來，必須檢視 NAS 自己的日誌，而不只是 AAA 伺服器的日誌。

第三類是與狀態有關的，也是最難處理的。RADIUS 伺服器會為 EAP 與挑戰流程儲存逐次對話的狀態，並以識別碼位元組、來源位址與工作階段屬性等作為索引。如果負載平衡器把同一次 EAP 對話的封包分散到兩個不共享狀態的伺服器例項，握手就會間歇性失敗——有時成功、有時失敗，取決於哪個片段落在哪個例項。當 NAT 裝置在重傳之間改寫來源埠時，也會出現類似症狀。最明顯的線索是「不確定性」：同一位使用者重試就成功，或者從某個接入點成功、從另一個卻失敗。

最後，還要考慮一種「根本不是故障」的故障：刻意造成的。當 AAA 層不可達時，NAS 必須在 fail-open（未經授權也放行）與 fail-closed（全部拒絕）之間抉擇。這個決定本身就是一項關於「組織偏好哪一種風險」的政策宣告，應該被寫下來、被測試，而不是等到停機時才臨時發現。建立一張小小的故障矩陣——元件、症狀、日誌特徵、影響範圍、預期行為——可以把事故應變從猜謎變成清單核對，而這往往是網路團隊能就自家 AAA 資產寫出的、最有價值的一份檔案。

## Key Takeaway

Because RADIUS failures surface as only a handful of indistinguishable symptoms, the practical skill is mapping each component's death to its observable signature — especially the silent discard caused by a mismatched shared secret and the intermittent failures caused by stateful EAP conversations being split across instances.

## Related Concepts
- Fail-open versus fail-closed policy
- Stateful EAP conversation affinity behind load balancers

## Diagram
```mermaid
flowchart TD
    A[User cannot connect] --> B[NAS to RADIUS path]
    B --> C[NAS timeout retransmit]
    B --> D[Server receives request]
    D --> E[Shared secret mismatch silently dropped]
    D --> F[Identity backend slow stalls lookup]
    D --> G[Access Accept returned]
    G --> H[Reply attributes wrong in effect]
    H --> I[Traffic blocked while dashboards stay green]
```
