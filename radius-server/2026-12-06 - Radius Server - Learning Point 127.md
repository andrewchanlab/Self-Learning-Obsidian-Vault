---
title: "2026-12-06 - Radius Server - Learning Point 127"
tags:
  - learning
  - radius-server
created: 2026-12-06
---

# The Policy That Lives Outside the Server: Provisioning, Group Membership, and the Side Effects of Access-Accept

## English

A RADIUS server is often described as the decision point, but in most real networks it is only one of several places where the answer is computed. The Access-Accept itself is a small packet: a handful of attributes telling the NAS how to treat the session — a VLAN, a filter, a session timeout, maybe a Class value to echo back in accounting. Everything that had to happen for that packet to exist is invisible in it. The user's group membership may have been resolved from a directory, a role may have been assigned by an external policy engine, and a provisioning system may have been told to register the device. None of that is in the RADIUS reply, and that is precisely why it is easy to get wrong.

Consider VLAN assignment. The RADIUS server returns a Tunnel-Type, Tunnel-Medium-Type, and Tunnel-Private-Group-Id trio that the NAS interprets as "put this port in VLAN N." If VLAN N does not exist on that switch, or the port is not configured for dynamic VLAN assignment, the NAS may ignore the attributes and still send Access-Accept — the user is authenticated but lands in the wrong network. The server has done its job; the enforcement point has not. The lesson is that an authorization decision is a contract between two systems, and the contract has preconditions on the NAS side that the server cannot verify.

Group membership is the other half of the story. Many deployments map directory groups to network roles: staff get one VLAN, contractors another, IoT devices a third. The mapping is usually maintained outside the RADIUS server, in a configuration file, a database table, or the directory itself. When someone changes department, the directory changes immediately but the RADIUS server may still be using a cached group lookup, and the NAS may still have an established session with the old VLAN. The result is a user who is correctly in the new group according to the directory, incorrectly in the old VLAN according to the network, and neither system is lying.

This is why dynamic authorization (CoA) exists, and why it is not optional in a mature deployment. When group membership changes, something must actively tell the NAS to tear down or re-authorize the session; RADIUS accounting alone will not do it, because accounting records what happened, not what should happen. The provisioning side of the equation therefore has to be treated as part of the access control system: a change in the identity store must trigger a change in the network, and the mechanism for that trigger needs to be designed, tested, and monitored just like the authentication path.

A useful mental model is to separate three things that are often conflated: the identity (who you are, proven by authentication), the entitlement (what you are allowed to do, computed from policy and group membership), and the enforcement (what the NAS actually does with the session). RADIUS carries the entitlement to the enforcement point, but it does not create the entitlement, and it cannot guarantee the enforcement. Debugging a "wrong VLAN" complaint therefore starts by asking which of the three failed: was the identity wrong, was the entitlement computed from stale data, or did the NAS ignore a correct instruction?

## 中文

RADIUS 伺服器常被描述為決策點，但在多數真實網路中，它只是算出答案的幾個地方之一。Access-Accept 本身是一個小封包：少數幾個屬性告訴 NAS 如何對待這個 session——一個 VLAN、一個過濾器、一個 session 逾時，也許還有一個 Class 值供 accounting 回傳。為了讓這個封包存在而發生的一切，都不在封包裡。使用者的群組成員資格可能是從目錄解析出來的，角色可能是由外部政策引擎指派的，而某個佈建系統可能已被通知要登記這部裝置。這些都不在 RADIUS 回覆裡，而這正是它容易出錯的原因。

以 VLAN 指派為例。RADIUS 伺服器回傳 Tunnel-Type、Tunnel-Medium-Type、Tunnel-Private-Group-Id 這三個屬性，NAS 將其解讀為「把這個埠放進 VLAN N」。若該交換器上不存在 VLAN N，或該埠未設定動態 VLAN 指派，NAS 可能忽略這些屬性卻仍送出 Access-Accept——使用者透過了認證，卻落在錯誤的網路。伺服器盡了責，執法點卻沒有。教訓是：授權決策是兩個系統之間的契約，而這個契約在 NAS 一側有伺服器無法驗證的前提條件。

群組成員資格是故事的另一半。許多部署把目錄群組對應到網路角色：員工一個 VLAN、承辦商另一個、IoT 裝置第三個。這份對應通常維護在 RADIUS 伺服器之外——設定檔、資料庫表，或目錄本身。當某人轉調部門，目錄立即改變，但 RADIUS 伺服器可能仍使用快取的群組查詢結果，而 NAS 也可能仍保有使用舊 VLAN 的既有 session。結果是：依目錄而言，這位使用者正確地屬於新群組；依網路而言，他錯誤地留在舊 VLAN；而兩個系統都沒有說謊。

這就是動態授權（CoA）存在的原因，也是它在成熟部署中並非可選項的原因。當群組成員資格改變，必須有東西主動告訴 NAS 拆除或重新授權該 session；單靠 RADIUS accounting 做不到，因為 accounting 記錄的是發生了什麼，而不是應該發生什麼。因此佈建這一側必須被視為存取控制系統的一部分：身份儲存中的變更必須觸發網路中的變更，而這個觸發機制必須像認證路徑一樣被設計、測試與監控。

一個有用的心智模型是把經常被混為一談的三件事分開：身分（你是誰，由認證證明）、授權內容（你被允許做什麼，由政策與群組成員資格算出）、執法（NAS 實際對 session 做了什麼）。RADIUS 把授權內容帶到執法點，但它不產生授權內容，也無法保證執法。因此偵錯「VLAN 不對」的抱怨時，第一步是問三者之中哪一個失敗了：是身分錯了、授權內容是從過期資料算出的，還是 NAS 忽略了正確的指示？

## Key Takeaway

An Access-Accept is a contract with preconditions the server cannot check: identity, entitlement, and enforcement are three separate systems, and debugging access problems means finding which one actually failed.

## Related Concepts
- VLAN assignment and the authorization decision
- Why the reply is not the decision

## Diagram
```mermaid
flowchart TD
    A[User Connects] --> B[RADIUS Server]
    B --> C[Directory Group Lookup]
    C --> D[External Policy Engine]
    D --> E[Access Accept Packet]
    E --> F[NAS Enforcement]
    F --> G[VLAN Assignment]
    F --> H[Provisioning System]
    G --> I[Session Established]
```
