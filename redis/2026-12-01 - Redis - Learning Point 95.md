---
title: "2026-12-01 - Redis - Learning Point 95"
tags:
  - learning
  - redis
created: 2026-12-01
---

# Durability Is a Spectrum: What fsync Policy Actually Promises You

## English

People often ask "is Redis durable?" as if it were a yes-or-no question. It is not. With RDB snapshots, you lose everything written since the last snapshot, which could be minutes. With AOF (append-only file), you lose whatever has not been written to disk, and that depends entirely on the appendfsync setting. There are three modes. everysec (the default) flushes the buffer to the operating system every second and lets the OS decide when to actually hit the disk; you can lose up to about one second of writes. always calls fsync after every write command, which is durable but dramatically slower because each command waits for the disk. no lets the OS flush on its own schedule, which is fastest and least safe. Knowing which one you are running is more important than knowing which one is "best."

There is a second layer that surprises people: even with appendfsync always, the write must first reach the OS page cache and then be fsync'd to the physical medium. On a virtualized or networked filesystem, "the disk" may itself be a layer with its own caching and acknowledgement semantics. Redis cannot promise more than the storage stack underneath it. This is why the honest answer to "is my write durable?" is always "relative to what failure?" A process crash is different from a kernel panic, which is different from a power loss, which is different from a disk that lies about fsync completing.

The rewrite problem is the third wrinkle. The AOF grows without bound, so Redis periodically rewrites it into a compact form representing the current dataset. During a rewrite, new commands are appended both to the old file and to an in-memory rewrite buffer; when the child finishes, the buffer is appended to the new file and the files are swapped. If the child fails, the buffer is discarded and the old file continues. This means there is a window where the AOF on disk is not a complete record of recent writes, and a crash during that window can lose the buffer's contents depending on the fsync mode. The aof-rewrite-incremental-fsync setting exists precisely to spread the fsync cost of the rewrite across time rather than stalling on one giant flush.

AOF also has a correctness hazard that RDB largely avoids: a partially written file. If the process dies mid-write, the tail of the AOF may contain a truncated command. Redis detects this on startup and, by default, refuses to start rather than silently discarding data. The aof-load-truncated setting controls whether it tolerates a truncated tail (loading what it can) or aborts. Choosing to tolerate truncation is often right for a cache and wrong for a ledger — but either way, you should know which behaviour your instance is configured for before an incident forces the question.

Finally, durability is not the same as availability, and mixing them up causes bad architecture. A replica that has acknowledged a write is not the same as a write that has been fsync'd on the primary; WAIT can tell you how many replicas have received a write, but it does not make the write durable on disk. If you need strong durability guarantees, the honest design is to treat Redis as a fast layer in front of a system that owns the truth — a relational database, a write-ahead log, or a message broker with its own delivery guarantees — and to use Redis's persistence for fast recovery rather than as your only copy. That is not a weakness of Redis; it is a statement about what an in-memory store is optimised to do.

## 中文

人們常問「Redis 持久嗎？」，好像這是個是非題。其實不是。用 RDB 快照，你會失去上次快照之後寫入的一切，可能是幾分鐘。用 AOF（append-only file，只追加檔案），你會失去尚未寫到磁碟的部分，而這完全取決於 appendfsync 設定。共有三種模式。everysec（預設）每秒把緩衝區刷給作業系統，再由 OS 決定何時真正落盤；你最多可能失去約一秒的寫入。always 在每個寫入命令後呼叫 fsync，持久但慢得多，因為每個命令都要等磁碟。no 讓 OS 自行安排刷新，最快也最不安全。知道你正在跑哪一種，比知道哪一種「最好」更重要。

還有第二層會令人意外：即使 appendfsync always，寫入也必須先到達 OS 的頁快取，再被 fsync 到實體介質。在虛擬化或網路檔案系統上，「磁碟」本身可能又是另一層，有自己的快取與確認語義。Redis 無法承諾超過它底下那套儲存堆疊所能承諾的。這就是為何「我的寫入持久嗎？」的誠實答案永遠是「相對於哪種故障？」進程崩潰不同於內核 panic，內核 panic 不同於斷電，斷電又不同於一塊對 fsync 說謊的磁碟。

第三個麻煩是重寫問題。AOF 會無界增長，所以 Redis 定期把它重寫成代表當前資料集的精簡形式。重寫期間，新命令同時追加到舊檔案和一個記憶體中的重寫緩衝區；子進程完成後，緩衝區被追加到新檔案，然後兩個檔案交換。若子進程失敗，緩衝區被丟棄，舊檔案繼續。這意味著存在一個窗口：磁碟上的 AOF 並非近期寫入的完整記錄，而在該窗口內崩潰可能失去緩衝區內容，具體取決於 fsync 模式。aof-rewrite-incremental-fsync 這個設定正是為了把重寫的 fsync 成本分散到時間上，而不是卡在一次巨大的刷新上。

AOF 還有一個 RDB 大致能避開的正確性風險：寫了一半的檔案。若進程在寫入中途死亡，AOF 尾部可能含有被截斷的命令。Redis 在啟動時會偵測到，並預設拒絕啟動，而不是默默丟棄資料。aof-load-truncated 設定控制它是容忍截斷的尾部（盡量載入）還是中止。選擇容忍截斷對快取往往正確、對帳本往往錯誤——但無論如何，你應該在事故逼你面對這個問題之前，就知道你的實例配置成哪種行為。

最後，持久性不等於可用性，混為一談會導致糟糕的架構。一個已確認寫入的從節點，不等於主節點上已被 fsync 的寫入；WAIT 可以告訴你有多少從節點收到了寫入，但它不會讓寫入在磁碟上持久。如果你需要強持久性保證，誠實的設計是把 Redis 當作一個位於真相擁有者之前的快速層——那個擁有者可以是關聯式資料庫、預寫日誌，或自帶投遞保證的訊息仲介——並把 Redis 的持久化用於快速恢復，而非當作唯一副本。這不是 Redis 的弱點，而是關於一個記憶體內儲存被優化來做什麼的陳述。

## Key Takeaway

Redis durability is a tunable spectrum defined by fsync policy, rewrite windows, and the storage stack beneath it — know your setting and keep the source of truth elsewhere.

## Related Concepts
- appendfsync modes
- Write-ahead logging

## Diagram
```mermaid
flowchart TD
    A[Write command] --> B[Append to AOF buffer]
    B --> C{appendfsync policy}
    C -->|everysec| D[Flush to OS each second]
    C -->|always| E[fsync after every write]
    C -->|no| F[OS flushes on its own]
    D --> G[OS page cache]
    E --> G
    F --> G
    G --> H[Physical disk]
```
