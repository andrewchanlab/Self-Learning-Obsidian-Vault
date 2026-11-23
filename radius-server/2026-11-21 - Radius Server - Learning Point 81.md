---
title: "2026-11-21 - Radius Server - Learning Point 81"
tags:
  - learning
  - radius-server
created: 2026-11-21
---

# The Accounting Gap: What RADIUS Knows About a Session and What It Does Not

## English

Accounting in RADIUS is often treated as an afterthought, but it is the only part of the protocol that produces a record of what actually happened. A NAS sends Accounting-Request packets with an Acct-Status-Type of Start when a session begins, Interim-Update while it is running, and Stop when it ends, each carrying Acct-Session-Id, Acct-Session-Time, and octet counters. The server replies with Accounting-Response, and the record is written to a log or database. On paper this looks like a complete lifecycle. In practice it is a best-effort diary, not a ledger.

The first gap is that accounting is optional and unreliable. A NAS that loses connectivity to the server may buffer records and send them later, or may drop them entirely. If the Stop record never arrives, the server has no way to know the session ended; it will only discover the truth when a new Start for the same user appears, or when a stale-session cleanup job runs. This is why production deployments pair accounting with session timeouts and with the Simultaneous-Use check, which counts what the server believes is active. The count can drift from reality, and the drift is invisible until someone is locked out.

The second gap is semantic. Acct-Session-Time is the duration the NAS reports, but it may be measured from the moment the port came up, not from the moment authentication succeeded. Octet counters may include retransmissions, or may wrap at 32 bits on long sessions. The Acct-Terminate-Cause tells you why the session ended in the NAS's own vocabulary, which varies by vendor. None of these are wrong; they are just not the same thing as an authoritative billing record. If you need exact usage, you must reconcile RADIUS accounting with the NAS's own counters and with the switch port statistics.

The third gap is correlation. The Start record carries the same Acct-Session-Id that later appears in the Stop, and often the same NAS-Identifier and NAS-Port. That is the key you use to stitch the lifecycle together. But if the NAS reboots mid-session, or if the session ID is reused, the stitch breaks. A robust pipeline keys on the tuple of NAS, port, session ID, and start time, and flags records that never close. This is exactly the kind of thing a SIEM or a NAC inventory system needs, because an open session with no Stop is a signal that something went wrong, not just a missing row.

Finally, accounting is where privacy concerns bite. The records contain User-Name, calling station ID (often a MAC address), and timestamps that reveal when a person was on the network. Retaining them indefinitely is a liability. The right posture is to keep what you need for operations and audit, aggregate or hash identifiers where possible, and set a retention policy that matches your jurisdiction. Accounting is not glamorous, but it is the closest thing RADIUS has to ground truth, and treating it as such changes how you design the whole AAA tier.

## 中文

RADIUS 的 accounting 常被當成附帶功能，但它其實是協定裡唯一會產生「實際發生了什麼」紀錄的部分。NAS 在連線開始時送出 Acct-Status-Type 為 Start 的 Accounting-Request，連線進行中送 Interim-Update，結束時送 Stop，每個封包都帶著 Acct-Session-Id、Acct-Session-Time 和位元組計數。伺服器回 Accounting-Response，紀錄寫進日誌或資料庫。紙上看起來是完整的生命週期，實務上卻是一本盡力而為的流水帳，不是帳本。

第一個缺口是 accounting 可選且不可靠。與伺服器失聯的 NAS 可能先緩衝紀錄稍後再送，也可能直接丟棄。如果 Stop 紀錄永遠沒到，伺服器無從得知連線已結束；它只會在同一個使用者出現新的 Start 時，或清理過期連線的工作執行時，才發現真相。這就是為什麼生產環境要把 accounting 搭配連線逾時和 Simultaneous-Use 檢查（計算伺服器認為還活著的連線）。計數可能與現實脫節，而這種脫節在使用者被鎖在外面之前是看不見的。

第二個缺口是語意。Acct-Session-Time 是 NAS 回報的時長，但它可能是從埠啟用那一刻起算，而不是從認證成功起算。位元組計數可能包含重傳，或在長連線上於 32 位元處迴繞。Acct-Terminate-Cause 用 NAS 自己的詞彙說明連線為何結束，各廠商不同。這些都沒有錯，只是不等於權威的計費紀錄。如果你需要精確用量，必須把 RADIUS accounting 與 NAS 自己的計數器、交換器埠統計對帳。

第三個缺口是關聯。Start 紀錄帶著的 Acct-Session-Id 之後會出現在 Stop，通常還有相同的 NAS-Identifier 和 NAS-Port。那就是你把生命週期縫合起來的鑰匙。但如果 NAS 在連線中途重開，或 session ID 被重複使用，縫合就斷了。穩健的管線會用 NAS、埠、session ID、開始時間這組 tuple 當鍵，並標記從未關閉的紀錄。這正是 SIEM 或 NAC 資產盤點系統需要的東西，因為一條沒有 Stop 的開啟中連線是「出事了」的訊號，不只是少了一列資料。

最後，accounting 是隱私問題最容易咬人的地方。紀錄裡有 User-Name、calling station ID（通常是 MAC 位址），以及揭露某人何時在網路上的時間戳。無限期保留是負債。正確姿態是只留營運與稽核所需，盡可能聚合或雜湊識別碼，並訂出符合你司法管轄區的保留政策。Accounting 不華麗，但它是 RADIUS 最接近地面真相的東西；把它當成這樣來看待，會改變你設計整個 AAA 層的方式。

## Key Takeaway

Accounting is a best-effort diary, not an authoritative ledger; design for missing Stops, semantic drift, and privacy retention from day one.

## Related Concepts
- Accounting Session Lifecycle
- Simultaneous-Use

## Diagram
```mermaid
flowchart TD
    A[NAS Session Begins] --> B[Accounting Start]
    B --> C[Server Logs Record]
    C --> D[Interim Update]
    D --> C
    D --> E[Accounting Stop]
    E --> C
    C --> F[Simultaneous Use Check]
    F --> G[Stale Session Cleanup]
    G --> H[Reconcile With NAS Counters]
```
