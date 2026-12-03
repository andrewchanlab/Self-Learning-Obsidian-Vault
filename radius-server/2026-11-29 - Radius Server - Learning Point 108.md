---
title: "2026-11-29 - Radius Server - Learning Point 108"
tags:
  - learning
  - radius-server
created: 2026-11-29
---

# The Session-Timeout and Idle-Timeout Attributes: Time as an Authorization Parameter

## English

RADIUS does not only answer yes or no; it can also answer 'yes, but only for a while.' Two attributes carry that time dimension. Session-Timeout tells the NAS how many seconds the session may last before the user must re-authenticate. Idle-Timeout tells the NAS how many seconds of inactivity are tolerated before the session is torn down. Both are sent in the Access-Accept, and both are advisory in the sense that the NAS is the one that actually enforces them — a misconfigured or non-compliant NAS can simply ignore them.

Why does time matter so much? Because authorization is a snapshot. The policy that granted access at 09:00 — you are in the finance group, your laptop passed posture, the certificate was valid — may no longer hold at 13:00. Session-Timeout forces a periodic re-evaluation: when the timer expires, the NAS sends a new Access-Request, the server re-runs policy, and if the user has been removed from the group or the certificate has been revoked, the answer becomes an Access-Reject. This is one of the few mechanisms in RADIUS that lets a decision be revisited without the server having to push anything.

A concrete example: a guest Wi-Fi deployment might set Session-Timeout to 3600 seconds (one hour) and Idle-Timeout to 600 seconds (ten minutes). A user who walks away from their laptop stops generating traffic, the idle timer fires, the session ends, and the next person at that desk cannot inherit the connection. Meanwhile the hourly re-authentication limits how long a stolen credential stays useful. Contrast this with a wired port in a data center, where Session-Timeout might be set very high or not at all, because re-authenticating a storage array every hour is operationally painful.

There is an important interaction with accounting. A session that ends due to Session-Timeout produces an Accounting-Stop with a Terminate-Cause value indicating the cause, which lets you distinguish 'user logged out' from 'server forced a re-auth.' If you are building capacity or security reports, that distinction matters: a spike in forced terminations might mean your Session-Timeout is too aggressive, or it might mean policy is correctly expiring stale sessions. Either way, the accounting record is where you find out.

Operators should treat these attributes as part of the policy contract, not decoration. Document what Session-Timeout your server sends for each class of user and device, verify that your NAS vendors actually honour it (some do not, or only on certain port types), and monitor the resulting re-authentication load. A short Session-Timeout multiplied by thousands of users can become a significant load on the AAA tier — a hidden capacity cost that only shows up when you shorten the timer.

## 中文

RADIUS 不只回答是或否，它也能回答「是，但只維持一段時間」。有兩個屬性承載這個時間維度。Session-Timeout 告訴 NAS 這個工作階段最多能持續幾秒，之後使用者必須重新認證。Idle-Timeout 告訴 NAS 容許幾秒的閒置，逾時就把工作階段拆掉。兩者都放在 Access-Accept 裡送出，而且兩者都帶有「建議」性質——真正執行的是 NAS，設定錯誤或不合規的 NAS 可以乾脆忽略它們。

為什麼時間這麼重要？因為授權只是一個快照。09:00 授予存取時所依據的政策——你在財務組、你的筆電透過了姿態檢查、憑證有效——到了 13:00 可能已不成立。Session-Timeout 強制定期重新評估：計時器一到，NAS 送出新的 Access-Request，伺服器重跑政策，若使用者已被移出群組或憑證已被撤銷，答案就變成 Access-Reject。這是 RADIUS 裡少數能讓決策被重新檢視、而伺服器不必主動推送任何東西的機制之一。

具體例子：訪客 Wi-Fi 部署可能把 Session-Timeout 設為 3600 秒（一小時）、Idle-Timeout 設為 600 秒（十分鐘）。使用者離開筆電後不再產生流量，閒置計時器觸發，工作階段結束，下一個坐到那個位子的人無法繼承連線。同時，每小時重新認證限制了被竊憑證能用的時間。對照之下，資料中心的有線埠可能把 Session-Timeout 設得很高或根本不設，因為每小時重新認證一臺儲存陣列在維運上很痛苦。

這裡有個與計費（accounting）的重要互動。因 Session-Timeout 而結束的工作階段會產生一筆 Accounting-Stop，其中 Terminate-Cause 的值會指出原因，讓你分辨「使用者登出」和「伺服器強制重新認證」。如果你在做容量或安全報表，這個區別很重要：強制終止的尖峰可能代表你的 Session-Timeout 太積極，也可能代表政策正確地讓過期工作階段失效。無論哪種，答案都在計費記錄裡。

維運者應把這些屬性當成政策契約的一部分，而非裝飾。記錄你的伺服器對每一類使用者和裝置送出什麼 Session-Timeout，驗證你的 NAS 廠牌是否真的遵守（有些不會，或只在某些埠型別上遵守），並監控隨之而來的重新認證負載。短 Session-Timeout 乘以數千名使用者，可能對 AAA 層造成可觀的負載——這是只有在你縮短計時器時才會浮現的隱藏容量成本。

## Key Takeaway

Session-Timeout and Idle-Timeout turn authorization from a one-time verdict into a periodically renewed lease.

## Related Concepts
- Accounting-Stop
- Access-Accept

## Diagram
```mermaid
flowchart TD
    A[Policy Snapshot at Login] --> B[Access Accept with Timers]
    B --> C[Session Timeout Seconds]
    B --> D[Idle Timeout Seconds]
    C --> E[Timer Expires Reauthenticate]
    D --> F[Inactivity Ends Session]
    E --> G[New Access Request]
    G --> H[Policy Reevaluated]
    H --> I[Accept or Reject]
```
