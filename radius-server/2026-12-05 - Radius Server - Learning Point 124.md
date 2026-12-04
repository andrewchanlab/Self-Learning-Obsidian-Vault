---
title: "2026-12-05 - Radius Server - Learning Point 124"
tags:
  - learning
  - radius-server
created: 2026-12-05
---

# The RADIUS Server as a Bookkeeper of Sessions: How Simultaneous-Use, Session-Timeout, and Accounting Drift Apart

## English

One of the most useful things a RADIUS server can do is answer the question 'is this user already logged in?' — but the answer depends on a bookkeeping system that is less reliable than it looks. Three mechanisms cooperate: the Simultaneous-Use check, the Session-Timeout and Idle-Timeout attributes, and the accounting stream. Each has its own failure mode, and when they disagree, the user experiences it as a login that mysteriously fails.

Simultaneous-Use is not a protocol feature; it is a policy the server enforces by counting. The server queries its accounting database for sessions belonging to the user that have a Start record but no matching Stop record, and compares the count against a configured limit. The weakness is obvious once stated: the count is only as accurate as the accounting stream. If a NAS reboots without sending Accounting-Stop, the session lingers forever. If the Stop packet is lost and never retransmitted successfully, the same thing happens. If the NAS sends Start twice because it retransmitted and the server did not deduplicate, the count is inflated. Every one of these produces a user who is 'already online' when they are not.

Session-Timeout and Idle-Timeout are the server's attempt to bound the problem. Session-Timeout tells the NAS to disconnect the user after a fixed number of seconds regardless of activity; Idle-Timeout tells it to disconnect after a period of silence. When the NAS honours these, the session ends and the Stop record is generated, which cleans up the count. When the NAS ignores them — and some do, or apply them only to certain port types — the session can outlive the policy that created it. This is why the server's timeouts and the NAS's enforcement behaviour have to be verified together, not assumed.

Accounting drift is the slow accumulation of these small errors. Over weeks, the count of 'active' sessions diverges from reality, and the Simultaneous-Use check starts rejecting legitimate logins. The standard remedies are a reaper process that expires sessions older than a configured maximum, a periodic reconciliation against the NAS's own session table (often via SNMP or a vendor API), and accounting Interrupt-Start records that some NASes emit after reboot to signal that their previous sessions are gone. None of these is part of RADIUS itself; they are operational scaffolding built around it.

The deeper lesson is that RADIUS accounting is an event stream, not a database. It tells you what the NAS reported, in the order it reported it, with whatever gaps the network introduced. Treating it as ground truth works until the first lost packet, and then the bookkeeping has to be repaired by policy rather than by protocol.

## 中文

RADIUS 伺服器最有用嘅功能之一，就係回答「呢個使用者係咪已經登入咗？」—— 但答案取決於一套比表面睇落更唔可靠嘅記帳系統。三個機制會合作：Simultaneous-Use 檢查、Session-Timeout 同 Idle-Timeout 屬性，以及會計串流。每個機制都有自己嘅失敗模式，而當佢哋互相矛盾嘅時候，使用者會體驗到一次神秘失敗嘅登入。

Simultaneous-Use 唔係協議功能，而係伺服器透過計數去執行嘅政策。伺服器查詢會計資料庫，搵出屬於該使用者、有 Start 記錄但冇對應 Stop 記錄嘅 session，再同設定上限比較。一講就明嘅弱點係：計數有幾準，完全取決於會計串流。如果 NAS 重啟但冇送 Accounting-Stop，個 session 就會永遠殘留。如果 Stop 封包遺失而且重傳都失敗，結果一樣。如果 NAS 因為重傳而送咗兩次 Start，而伺服器又冇去重，計數就會偏高。以上每一個情況，都會產生一個明明冇上線但被當成「已經線上」嘅使用者。

Session-Timeout 同 Idle-Timeout 就係伺服器嘗試為呢個問題設上限。Session-Timeout 叫 NAS 喺固定秒數之後無論有冇活動都斷線；Idle-Timeout 就叫佢喺靜默一段時間之後斷線。當 NAS 遵守呢啲指示，session 就會結束並產生 Stop 記錄，計數就得以清理。當 NAS 忽略佢哋 —— 有啲真係會，或者只對某些 port type 生效 —— session 就會活得比創造佢嘅政策更長。所以伺服器嘅 timeout 同 NAS 嘅執行行為必須一齊驗證，唔可以假設。

會計漂移就係呢啲小錯誤嘅緩慢累積。幾星期之後，「活躍」session 嘅數目同現實脫節，Simultaneous-Use 檢查就開始拒絕合法登入。標準補救方法包括：一個 reaper 程式，將超過設定上限嘅 session 過期；定期同 NAS 自己嘅 session 表對帳（通常經 SNMP 或廠商 API）；以及部分 NAS 喺重啟之後會發出嘅 Accounting Interrupt-Start 記錄，用嚟表示之前嘅 session 已經消失。呢啲全部都唔屬於 RADIUS 本身，而係圍繞佢搭建嘅運維支架。

更深層嘅教訓係：RADIUS 會計係一條事件串流，唔係一個資料庫。佢話你知 NAS 報告咗啲乜、以咩次序報告、以及網路造成咗咩缺口。將佢當成絕對真相，可以行得通，直到第一個遺失封包出現為止 —— 之後就要靠政策而唔係靠協議去修復記帳。

## Key Takeaway

Simultaneous-Use is only as accurate as the accounting stream beneath it, so timeouts, reapers, and reconciliation are not optional extras — they are what keeps the bookkeeping honest.

## Related Concepts
- Accounting Start/Interim-Update/Stop
- Session-Timeout and Idle-Timeout

## Diagram
```mermaid
flowchart TD
    A[User Login Attempt] --> B[Simultaneous Use Check]
    B --> C[Query Accounting Database]
    C --> D[Count Start Without Stop]
    D --> E[Compare Against Limit]
    E --> F[Allow Or Deny]
    F --> G[Session Timeouts Enforced]
    G --> H[Accounting Stop Record]
    H --> C
```
