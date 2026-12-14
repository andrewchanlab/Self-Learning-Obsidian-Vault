---
title: "2026-12-13 - Radius Server - Learning Point 147"
tags:
  - learning
  - radius-server
created: 2026-12-13
---

# The Accounting-On and Accounting-Off Records: When the NAS Announces Itself

## English

Most discussion of RADIUS accounting focuses on Start, Interim-Update, and Stop, which describe a single user session. But the accounting stream also carries two records that describe the NAS itself: Accounting-On and Accounting-Off. RFC 2866 defines them as signals that a NAS has rebooted (Accounting-On) or is shutting down (Accounting-Off), and they carry no session identity because they are not about a session at all. They are the network device telling the accounting server: everything you thought you knew about my sessions may now be wrong.

Why does this matter? Because a NAS that crashes loses its session table while the RADIUS server's accounting database still shows dozens of sessions as open. Those phantom sessions inflate concurrent-use counters, skew capacity reports, and can block users who hit a simultaneous-use limit. A well-behaved NAS sends Accounting-On at boot, and the server responds by closing every session it has on record for that NAS-Identifier. This is a reconciliation event, not a billing event.

In practice many devices do not send Accounting-On reliably, or send it after they have already begun accepting logins, which is worse than not sending it at all. The operational workaround is a staleness sweep: the accounting system treats any session whose last Interim-Update is older than some multiple of the interim interval as dead and closes it. Choosing that multiple is a real trade-off. Too short and you close sessions belonging to devices that are merely slow to report; too long and stale sessions linger and corrupt your counters.

Accounting-Off is even less reliable, because a device that loses power cannot send it. It is genuinely useful only for planned maintenance, where it lets the server cleanly close the books before the device goes down. Treat it as a courtesy, not a guarantee.

The deeper lesson is that accounting is a distributed system with no consensus protocol. The NAS is the only authority on which sessions exist, but it can forget, and the server can only infer. Any system built on top of RADIUS accounting, whether billing, licence counting, or asset inventory, must be designed for a world where the record and the reality drift apart, and where reconciliation is a routine maintenance task rather than an exception.

## 中文

關於 RADIUS 記帳的討論大多集中在 Start、Interim-Update 與 Stop，它們描述的是單一使用者工作階段。但記帳流還攜帶兩種描述 NAS 本身的記錄：Accounting-On 與 Accounting-Off。RFC 2866 把它們定義為 NAS 已重新啟動（Accounting-On）或正在關機（Accounting-Off）的訊號，它們不攜帶工作階段身分，因為它們根本不是關於工作階段。它們是網絡裝置在告訴記帳伺服器：你以為知道的關於我那些工作階段的一切，現在可能都錯了。

為何重要？因為一部當機的 NAS 會丟失它的工作階段表，而 RADIUS 伺服器的記帳資料庫仍顯示幾十個工作階段處於開啟狀態。這些幽靈工作階段會虛增並行使用計數、扭曲容量報告，還可能擋住觸及同時使用上限的使用者。行為良好的 NAS 會在開機時送出 Accounting-On，伺服器便據此關閉它記錄中屬於該 NAS-Identifier 的所有工作階段。這是核對事件，不是計費事件。

實際上很多裝置並不可靠地送出 Accounting-On，或者在已開始接受登入之後才送，那比完全不送更糟。營運上的變通做法是過期清掃：記帳系統把任何最後一次 Interim-Update 早於某個中間更新間隔倍數的工作階段視為已死並關閉。選擇這個倍數是真實的取捨。太短，你會關掉那些只是回報較慢的裝置的工作階段；太長，陳舊工作階段會殘留並汙染你的計數。

Accounting-Off 更不可靠，因為斷電的裝置根本送不出來。它真正有用的場合只有計劃性維護，讓伺服器在裝置下線前乾淨地結帳。把它當作禮貌，而不是保證。

更深一層的教訓是：記帳是一個沒有共識協定的分散式系統。NAS 是哪些工作階段存在的唯一權威，但它會遺忘，而伺服器只能推斷。任何建基於 RADIUS 記帳的系統，不論是計費、授權計數還是資產盤點，都必須為「記錄與現實會漂移」的世界而設計，並把核對視為例行維護而非例外。

## Key Takeaway

Accounting-On and Accounting-Off are the NAS's own lifecycle records, and because they are unreliable, every accounting-based system needs a staleness sweep and a reconciliation habit.

## Related Concepts
- Accounting session lifecycle
- Simultaneous-Use counting

## Diagram
```mermaid
flowchart TD
    A[NAS Boots or Shuts Down] --> B[Send Accounting On or Off]
    B --> C{Record Reaches Server}
    C -->|Yes| D[Close All Sessions for NAS Identifier]
    C -->|No| E[Phantom Sessions Remain Open]
    E --> F[Staleness Sweep Closes Old Sessions]
    D --> G[Counters Reconciled]
    F --> G
    G --> H[Billing and Capacity Reports Correct]
```
