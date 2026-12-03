---
title: "2026-11-30 - Radius Server - Learning Point 112"
tags:
  - learning
  - radius-server
created: 2026-11-30
---

# The Intermediate-Response Problem: When Access-Challenge Is the Only Way to Say Maybe

## English

RADIUS has only three terminal answers to an Access-Request: Access-Accept, Access-Reject, and Access-Challenge. The first two are decisions; the third is a conversation opener. Every multi-step authentication flow — EAP, one-time passwords, out-of-band push approval, secondary password prompts — has to be squeezed into this single mechanism, and understanding its constraints explains a lot of strange behaviour in the field.

When a server sends Access-Challenge, it must include a State attribute. The NAS is required to echo that State attribute back verbatim in the next Access-Request, along with the user's response. The State value is opaque to the NAS: it is a cookie the server mints and later verifies. This is how a stateless protocol emulates a stateful conversation. If the NAS drops the State attribute, or a proxy strips it, or the user's client reconnects on a different port, the server has no way to associate the response with the original challenge and will typically reject or restart the flow. This is why a mid-login Wi-Fi roaming event can produce a confusing failure: the supplicant moved to a different access point, the NAS changed, and the State cookie is now orphaned.

The number of challenge rounds is not unlimited. Each round costs a round trip, and the NAS has a timeout (often a few seconds per request, with a small retry count). A flow that needs five challenge-response rounds — common with some EAP methods or with push-based MFA where the user must approve on a phone — can easily exceed the NAS's patience. When the NAS times out, it does not send a polite Abort; it simply gives up and, depending on configuration, may treat the session as failed or retry from scratch. This is a frequent cause of "it works on the wired port but not on Wi-Fi" reports, because different NAS models have different timeouts.

Access-Challenge also carries the burden of prompt text. The Reply-Message attribute can carry a string intended for the user, but how it is displayed is entirely up to the NAS and supplicant, and many ignore it. The Prompt attribute exists in some vendor dictionaries for the same purpose, with equally patchy support. In practice, out-of-band flows rely on the user's phone, not on RADIUS prompt text, to tell them what to do.

Finally, Access-Challenge interacts awkwardly with accounting and CoA. A session does not formally start until an Access-Accept is issued and the NAS sends Accounting-Start, so a long challenge sequence leaves the session in limbo: the port may be physically up, the user is mid-conversation, but no accounting record exists. If the user abandons the flow, the NAS eventually times out and the port returns to unauthorized, but no explicit failure is logged beyond a timeout. Understanding this limbo state is essential when reconciling RADIUS logs against switch port states.

## 中文

RADIUS 對 Access-Request 只有三種終結性答案：Access-Accept、Access-Reject 與 Access-Challenge。前兩者是決定；第三者是對話的開端。所有多步認證流程——EAP、一次性密碼、帶外推送核准、次級密碼提示——都必須塞進這單一機制，理解其限制便能解釋現場許多奇怪的現象。

當伺服器送出 Access-Challenge，它必須包含一個 State 屬性。NAS 被要求在下一個 Access-Request 中，連同使用者的回應，原樣回傳該 State 屬性。State 值對 NAS 而言是不透明的：它是伺服器鑄造、稍後驗證的餅乾（cookie）。這就是無狀態協定模擬有狀態對話的方式。若 NAS 丟棄 State 屬性、代理剝除它，或使用者的使用者端在不同埠重新連線，伺服器便無法把回應與原始挑戰關聯起來，通常會拒絕或重新開始流程。這就是為何登入中途的 Wi-Fi 漫遊事件會產生令人困惑的失敗：supplicant 移至不同的存取點，NAS 變了，而 State 餅乾如今成了孤兒。

挑戰回合的數量並非無限。每一回合都耗費一次往返，而 NAS 有逾時限制（通常每個請求數秒，重試次數不多）。一個需要五個挑戰—回應回合的流程——在某些 EAP 方法或需要使用者用手機核准的推送式 MFA 中很常見——很容易超出 NAS 的耐性。當 NAS 逾時，它不會禮貌地送出 Abort；它只是放棄，並依設定可能把該會話視為失敗或從頭重試。這是「有線埠可行但 Wi-Fi 不行」報告的常見成因，因為不同 NAS 型號的逾時各不相同。

Access-Challenge 也承擔提示文字的負擔。Reply-Message 屬性可攜帶一段給使用者看的字串，但它如何顯示完全取決於 NAS 與 supplicant，而許多會忽略它。某些廠商字典中存在 Prompt 屬性，目的相同，支援程度同樣參差。實務上，帶外流程依靠使用者的手機、而非 RADIUS 提示文字，來告訴他們該做什麼。

最後，Access-Challenge 與計費及 CoA 的互動頗為尷尬。會話要到發出 Access-Accept 且 NAS 送出 Accounting-Start 後才正式開始，因此漫長的挑戰序列讓會話處於懸而未決的狀態：埠可能實體上已啟用，使用者正處於對話中途，但不存在任何計費記錄。若使用者放棄流程，NAS 最終逾時，埠回到未授權狀態，但除了逾時之外並未記錄任何明確的失敗。在把 RADIUS 日誌與交換器埠狀態對帳時，理解這個懸而未決的狀態至關重要。

## Key Takeaway

Access-Challenge is RADIUS's only way to say maybe, and its reliance on an echoed State cookie plus NAS timeouts explains most mid-login failures.

## Related Concepts
- State attribute
- NAS timeout behaviour

## Diagram
```mermaid
flowchart TD
    A[Access Request] --> B[Server Evaluates]
    B --> C{Decision}
    C -->|Accept| D[Access Accept]
    C -->|Reject| E[Access Reject]
    C -->|Maybe| F[Access Challenge with State]
    F --> G[Client Responds]
    G --> H[NAS Echoes State]
    H --> B
```
