---
title: "2026-11-26 - Radius Server - Learning Point 95"
tags:
  - learning
  - radius-server
created: 2026-11-26
---

# RADIUS Accounting as a Billing and Capacity Instrument

## English

Most people meet RADIUS through authentication, but the accounting half of the protocol is where a network learns what it actually spent. A NAS sends an Accounting-Request with a status type of Start when a session begins, Interim-Update at a configured interval (often every few minutes), and Stop when the session ends. A Stop record carries the counters such as Acct-Input-Octets, Acct-Output-Octets and Acct-Session-Time plus Acct-Terminate-Cause; an Interim-Update repeats the cumulative counters without Acct-Terminate-Cause; and a Start record carries essentially no counters at all. All three share the stable Acct-Session-Id that ties them together. The server does not merely log these; it can feed them into billing systems, capacity dashboards, and per-user quota engines. Think of authentication as the bouncer checking your ticket and accounting as the turnstile that counts how long you stayed inside.

The subtlety is that accounting is advisory, not authoritative. The NAS is the only party that sees the actual bytes; the RADIUS server just records what it is told. If the NAS reboots, drops a UDP packet, or is misconfigured, a Stop record may never arrive, leaving an orphaned open session in the database. Mature deployments run reconciliation jobs that close sessions whose Interim-Updates have gone silent for longer than twice the update interval. This is why the Interim-Update cadence is a tuning knob: frequent updates give finer billing granularity and faster orphan detection, but they multiply write load on the accounting backend.

Accounting carries the only session-level record of termination cause that is centrally available — though it remains a transcription of what the NAS reported, not an authoritative observation. An Acct-Terminate-Cause of User-Request versus NAS-Reboot versus Idle-Timeout tells an operator very different stories, and troubleshooting a "users keep getting kicked" complaint often begins by grouping Stop records by that attribute. Combined with Called-Station-Id and NAS-Port-Id, you can reconstruct which access point, which SSID, and which physical port hosted each session, which is invaluable for capacity planning and for spotting a flapping switch port that is silently churning sessions.

Finally, accounting is where privacy obligations bite hardest. Octet counters, timestamps, and session identifiers, joined to a User-Name, form a detailed movement profile. A responsible deployment separates the accounting store from the authentication log, applies retention limits, and hashes or pseudonymises identifiers where billing does not strictly need the real name. The protocol does not enforce any of this; the operator must decide what to keep and for how long.

## 中文

大部分人認識 RADIUS 都是從認證（authentication）開始，但協定裡的會計（accounting）那一半，才是網絡真正知道自己花了幾多資源的地方。當一個工作階段（session）開始時，NAS 會送出一個 Accounting-Request，狀態類型是 Start；之後按設定的間隔（通常幾分鐘）送 Interim-Update；工作階段結束時再送 Stop。Stop 記錄帶著 Acct-Input-Octets、Acct-Output-Octets、Acct-Session-Time 這些計數器，以及 Acct-Terminate-Cause；Interim-Update 會重覆累計的計數器，但不含 Acct-Terminate-Cause；而 Start 記錄基本上完全不含計數器。三種記錄都共有一個穩定的 Acct-Session-Id，把它們串起來。伺服器不只是把它們寫進日誌，還可以餵給計費系統、容量儀表板、以及每位使用者的配額引擎。打個比方：認證是門口保安查驗你的門票，會計就是閘機，記錄你在裡面逗留了多久。

微妙之處在於，會計是參考性的，不是權威性的。只有 NAS 真正見得到實際的位元組；RADIUS 伺服器只是記錄別人告訴它的事。如果 NAS 重開機、掉了一個 UDP 封包、或者設定錯了，Stop 記錄可能永遠不會到，資料庫裡就留下一條沒關閉的孤兒工作階段。成熟的部署會跑對帳（reconciliation）工作，把那些 Interim-Update 已經靜默超過兩倍更新間隔的工作階段強制關閉。這正是為何 Interim-Update 的頻率是一個調校旋鈕：更新越頻密，計費粒度越細、孤兒偵測越快，但會計後端的寫入負荷也會成倍增加。

會計承載著唯一可供集中查詢的工作階段終止原因記錄——但它仍只是 NAS 回報內容的轉錄，而非權威觀測。Acct-Terminate-Cause 是 User-Request、NAS-Reboot 還是 Idle-Timeout，對營運者來說是完全不同的故事；處理「用戶不斷被踢下線」這類投訴，通常第一步就是把 Stop 記錄按這個屬性分組。再配合 Called-Station-Id 和 NAS-Port-Id，你就可以重建每個工作階段發生在哪個無線接入點、哪個 SSID、哪個實體埠口，這對容量規劃、以及找出哪個交換器埠口在不停抖動、偷偷製造大量工作階段，都非常有價值。

最後，會計正是私隱責任最沉重的地方。位元組計數、時間戳、工作階段識別碼，一旦與 User-Name 連結起來，就構成一幅詳細的移動軌跡圖。負責任的部署會把會計儲存與認證日誌分開、設定保留期限、並在計費不需要真名的情況下把識別碼雜湊或假名化。協定本身不會強制任何一樣；保留甚麼、保留多久，是營運者自己的決定。

## Key Takeaway

RADIUS accounting turns the network's byte counters into billing, capacity, and termination-cause evidence, but only if the operator handles orphaned sessions and privacy deliberately.

## Related Concepts
- Acct-Session-Id and session correlation
- Interim-Update interval tuning

## Diagram
```mermaid
flowchart TD
    A[NAS Session Begins] --> B[Accounting Start]
    B --> C[Interim Update]
    C --> D{Session Active}
    D -->|Yes| C
    D -->|No| E[Accounting Stop]
    E --> F[RADIUS Server Records]
    F --> G[Billing Quotas Dashboards]
    F --> H[Reconciliation Orphan Check]
```
