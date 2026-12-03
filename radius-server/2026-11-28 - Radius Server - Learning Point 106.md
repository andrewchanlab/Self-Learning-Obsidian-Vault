---
title: "2026-11-28 - Radius Server - Learning Point 106"
tags:
  - learning
  - radius-server
created: 2026-11-28
---

# The Reply Is a Suggestion: Why the NAS Can Ignore an Access-Accept

## English

It is tempting to think that when the RADIUS server returns an Access-Accept, the user is in. That is not quite true. The Access-Accept is an instruction to the network access server, and the NAS is the component that actually enforces it. Between the decision and the enforcement sits a gap where things can go wrong, and understanding that gap explains a whole class of tickets that read "RADIUS says accept but the user still can't connect."

The gap has several sources. The NAS may accept the authentication but fail to apply the authorization attributes: a VLAN ID that does not exist on that switch, a Filter-Id naming an access control list that was never configured, a session timeout value the platform silently clamps or ignores. Vendor implementations differ in which attributes they honour and how they interpret them, so an Access-Accept carrying a perfectly valid VLAN assignment can be quietly dropped if the switch's firmware does not recognise the attribute or the VLAN is not present in its database.

A second source is the post-authentication state machine. After the RADIUS exchange completes, the NAS must still bring the port or session into its authorised state: move the port to the right VLAN, apply the policy, and possibly wait for the supplicant to complete its side of the negotiation. If any of those steps fail, the user is rejected even though RADIUS said yes. This is especially visible with 802.1X, where the RADIUS conversation is only one phase of a longer sequence that includes link negotiation and, for some methods, a final EAP-Success that must reach the supplicant.

A third source is the NAS's own policy overlay. Many switches and wireless controllers have local rules that can override or supplement what RADIUS returns: a port security setting, a MAC filter, an ACL applied at the interface level, a captive portal redirect, or a maximum sessions limit. RADIUS is one input to the NAS's decision, not the only one. The NAS is the judge; RADIUS only advises.

This is why troubleshooting must follow the whole chain, not just the RADIUS log. The RADIUS server can honestly report an Access-Accept while the NAS logs show that it could not apply the VLAN, or that the port failed to transition. A good practice is to capture both sides: the RADIUS reply attributes as sent, and the NAS's own accounting or interface-state logs showing what it did with them. The Access-Accept is a promise the NAS may or may not keep, and the enforcement gap is where the promise quietly dies.

## 中文

人很容易以為，當 RADIUS 伺服器回傳 Access-Accept，使用者就進得去了。這並不完全正確。Access-Accept 是給網路存取伺服器（NAS）的指示，而真正執行的是 NAS 本身。在決定與執行之間存在一道空隙，事情可以在那裡出錯；明白這道空隙，就能解釋一整類寫著「RADIUS 說接受，但使用者仍然連不上」的工單。

空隙有幾個來源。NAS 可能接受了認證，卻未能套用授權屬性：一個在該交換器上不存在的 VLAN ID、一個指向從未設定過的存取控制清單的 Filter-Id、一個平臺會靜靜截斷或忽略的 session timeout 值。不同廠商的實作，對哪些屬性予以理會、如何詮釋，各有差異；因此一個攜帶完全有效 VLAN 指派的 Access-Accept，若交換器韌體不認識該屬性，或該 VLAN 不在其資料庫中，就可能被靜靜丟棄。

第二個來源是認證後的狀態機。RADIUS 交換完成之後，NAS 仍須把連線埠或 session 帶入已授權狀態：把連線埠移到正確的 VLAN、套用政策，並可能等待 supplicant 完成它那一邊的協商。若其中任何一步失敗，即使 RADIUS 說了 yes，使用者仍會被拒絕。這在 802.1X 尤其明顯，因為 RADIUS 對話只是更長序列中的一個階段，該序列還包括鏈路協商，而對某些方法而言，還包括一個必須送達 supplicant 的 EAP-Success。

第三個來源是 NAS 自身的政策疊加。許多交換器和無線控制器都有本地規則，可以覆寫或補充 RADIUS 回傳的內容：port security 設定、MAC 過濾、在介面層套用的 ACL、captive portal 重新導向，或最大 session 數限制。RADIUS 只是 NAS 決定中的一個輸入，而非唯一輸入。NAS 才是法官；RADIUS 只是提供建議。

這就是為何疑難排解必須追蹤整條鏈，而不只是 RADIUS 記錄。RADIUS 伺服器可以誠實地報告 Access-Accept，而 NAS 記錄卻顯示它無法套用 VLAN，或連線埠未能轉換狀態。良好的做法是兩邊都擷取：RADIUS 實際送出的回覆屬性，以及 NAS 自身的 accounting 或介面狀態記錄，顯示它如何處理這些屬性。Access-Accept 是一個承諾，NAS 可能遵守，也可能不遵守；而執行空隙正是承諾悄悄死亡的地方。

## Key Takeaway

An Access-Accept is an instruction the NAS may fail to enforce, so always verify the NAS-side application of attributes, not just the RADIUS decision.

## Related Concepts
- VLAN assignment failures
- NAS local policy overlay

## Diagram
```mermaid
flowchart TD
    A[RADIUS Server] --> B[Access Accept]
    B --> C[NAS Receives Decision]
    C --> D[Apply Authorization Attributes]
    D --> E[Post Authentication State Machine]
    E --> F[NAS Local Policy Overlay]
    F --> G[Enforcement Outcome]
    G --> H[User Connects Or Fails]
```
