---
title: "2026-12-03 - Redis - Learning Point 111"
tags:
  - learning
  - redis
created: 2026-12-03
---

# Streams Consumer Groups: Acknowledgements, Pending Lists, and the Meaning of At-Least-Once

## English

A Redis Stream is an append-only log, but the interesting part is what happens when several workers share the reading. XGROUP CREATE builds a consumer group, a named cursor over the stream, and XREADGROUP distributes entries to named consumers inside that group so that two workers do not both process the same entry. Each new entry becomes part of the group's pending entries list (PEL) as soon as it is delivered, and it stays there until the consumer calls XACK. That pending list is the whole mechanism: it is Redis remembering, on your behalf, that someone was handed a message and has not yet said it is done.

The consequence is a delivery guarantee with a sharp edge. Redis promises at-least-once, not exactly-once. If a consumer crashes after XREADGROUP but before XACK, the entry remains pending and can be reclaimed by another consumer, so the work may run twice. This is why the consumer's own work must be idempotent — safe to repeat. A worker that increments a counter is fine; a worker that charges a credit card is not, unless it keys the charge on the entry ID so a repeat attempt is a no-op.

Recovery is where the PEL earns its keep. XAUTOCLAIM (and its older manual cousin XPENDING followed by XCLAIM) lets a healthy consumer take ownership of entries that have sat idle longer than a threshold, measured by the idle time Redis tracks per pending entry. That threshold is your detection window: too short and you steal work from a slow-but-alive consumer, too long and a crashed worker's messages sit unprocessed. XINFO GROUPS and XINFO CONSUMERS show the pending counts and idle times so you can tune it from data rather than guesswork.

Trimming is the other half of the design. A stream grows forever unless you call XADD with MAXLEN or MINID, or run XTRIM periodically. But trimming removes entries from the stream — and a pending entry that gets trimmed is still tracked in the PEL, yet its body may no longer be retrievable, so a reclaim can hand you a dangling reference. In practice you trim generously beyond your worst-case recovery window, or you acknowledge aggressively so the PEL stays small.

A useful mental model: the stream is a shared whiteboard of events, the group is a team reading it, and the PEL is the team's to-do list of things someone took but has not crossed off. Redis keeps the to-do list honest even when a teammate disappears — but it cannot stop the work from being done twice, only make sure it is not silently lost.

## 中文

Redis Stream 是一條只追加的日誌，但真正有趣的是當多個工作者共享讀取時會發生什麼。XGROUP CREATE 建立消費者組（consumer group），也就是在 stream 上的一個具名遊標；XREADGROUP 則在該組內把條目分派給具名消費者，令兩個工作者不會同時處理同一條目。每個新條目一旦被派發，就立即進入該組的待處理條目列表（pending entries list, PEL），並一直留在那裡，直到消費者呼叫 XACK 為止。這個待處理列表就是整個機制所在：它代表 Redis 代你記住「有人收了一條訊息，但還未說已完成」。

後果是一種帶有尖銳邊緣的投遞保證。Redis 承諾的是至少一次（at-least-once），而非恰好一次（exactly-once）。若消費者在 XREADGROUP 之後、XACK 之前崩潰，該條目仍然待處理，可被另一個消費者重新認領，於是工作可能執行兩次。這就是為何消費者本身的工作必須冪等（idempotent）——重複執行也安全。一個只是遞增計數器的工作者沒有問題；一個會扣信用卡的工作者則不然，除非它以條目 ID 作為扣款鍵，令重試變成無操作。

復原正是 PEL 發揮價值之處。XAUTOCLAIM（以及較舊的手動做法 XPENDING 配 XCLAIM）讓健康消費者接管閒置超過某個門檻的條目，該門檻依據 Redis 為每個待處理條目追蹤的閒置時間計算。這個門檻就是你的偵測視窗：太短會從仍存活但較慢的消費者手上搶走工作，太長則崩潰工作者的訊息會一直未被處理。XINFO GROUPS 與 XINFO CONSUMERS 會顯示待處理數量與閒置時間，讓你依據資料而非猜測來調校。

修剪（trimming）是設計的另一半。除非你用 XADD 的 MAXLEN 或 MINID，或定期執行 XTRIM，否則 stream 會無限增長。但修剪會從 stream 移除條目——而被修剪掉的待處理條目仍會記錄在 PEL 中，只是其內容可能已無法取回，於是重新認領時可能交給你一個懸空引用。實務上，你要把修剪的保留範圍設得遠大於最壞情況的復原視窗，或者積極地確認，令 PEL 保持細小。

一個有用的心智模型：stream 是一塊共享的白板，寫滿事件；組是一隊正在閱讀它的團隊；PEL 則是團隊的待辦清單，記錄了某人已取走但未劃掉的事項。即使有隊友消失，Redis 仍會令這份待辦清單保持誠實——但它無法阻止工作被做兩次，只能確保工作不會無聲無息地丟失。

## Key Takeaway

Consumer groups turn a stream into a work queue with an explicit pending list, which buys you at-least-once delivery and crash recovery at the price of requiring idempotent consumers.

## Related Concepts
- Pending Entries List (PEL)
- Idempotent Consumers

## Diagram
```mermaid
flowchart TD
    A[XGROUP CREATE] --> B[XREADGROUP delivers entry]
    B --> C[Entry added to PEL]
    C --> D{Consumer calls XACK}
    D -->|yes| E[Entry removed from PEL]
    D -->|no| F[Entry stays pending]
    F --> G[XAUTOCLAIM reclaims idle entry]
    G --> B
    B --> H[Work may run twice]
```
