---
title: "2026-12-09 - MinIO - Learning Point 129"
tags:
  - learning
  - minio
created: 2026-12-09
---

# The Object Store as a Transactional Outbox: Coordinating State Without a Database

## English

A transactional outbox is a pattern where a service writes an event to a durable log in the same local transaction as the state change, so the event cannot be lost if the process crashes before publishing it. MinIO is not a database and offers no multi-object transactions, so you cannot build a true outbox with it. But it can serve as the durable handoff store in a related pattern: an application writes its state to a database, then writes a manifest object containing the event payload and a unique key. If the process dies between the two writes, you have a visible inconsistency — either the database row exists with no manifest, or a manifest exists with no row. The fix is idempotency plus a reconciler: give every manifest a deterministic key derived from the database row's primary key, so a retry overwrites the same object rather than creating a duplicate, and run a background job that scans for missing manifests and replays them. This is not atomic; it is eventually consistent, and you must design for the window of inconsistency.

The interesting part is why object stores make this hard. A database transaction gives you atomic commit across rows and a rollback on failure. An object store gives you atomic commit for a single object only — a PUT either fully succeeds or fully fails (barring ambiguous network errors, which you must handle by retrying with the same key). There is no way to say 'write this object and that object, or neither.' So the outbox pattern degrades into a sagas-style compensating workflow: write, verify, compensate, reconcile. If you want the manifest to be the source of truth, you must accept that the database can drift from it, and your reconciler must decide which side wins. The usual answer is that the database is authoritative and the object store is a projection, which means the manifest is disposable and can be rebuilt at any time.

A concrete example: an image-processing pipeline. When a user uploads a photo, the API writes a row to Postgres with status 'pending' and then writes a manifest object to a bucket keyed by the row ID. The processing worker reads manifests, processes the image, and writes the result back to a different bucket. If the API crashes after the row but before the manifest, the reconciler finds 'pending' rows with no manifest and writes the manifest. If it crashes after the manifest but before the row, the reconciler finds manifests with no row and deletes them. The key insight is that the manifest is a derived artifact, not a source of truth, and the reconciler is what makes the whole system eventually correct.

This pattern fits object storage well because objects are cheap, immutable, and durable. A manifest is small, so you pay almost nothing for it, and you get erasure-coded durability without maintaining a second database. It also fits because object keys are naturally unique and idempotent — writing the same key twice is a no-op from the reader's perspective, which is exactly what you want for retries. The trade-off is latency: a reconciler runs on a timer, not on commit, so the inconsistency window is bounded by your scan interval, not by a transaction. For workflows that tolerate seconds of delay, this is fine. For workflows that need strict ordering, you need a real message broker or a database with transactional outbox support.

The deeper lesson is that object stores are a different consistency primitive, not a worse database. They give you durable, idempotent, single-object writes with no schema and no transactions. If you design around that — deterministic keys, idempotent retries, a reconciler that treats the store as a projection — you get a system that is simpler to operate than a database-backed outbox and just as correct, as long as you are honest about the inconsistency window and monitor it. If you pretend the object store gives you transactions, you will eventually lose an event and not know it until a customer complains.

## 中文

交易性發件箱（transactional outbox）是一種模式：服務在本地交易中同時寫入狀態變更與事件到持久化日誌，這樣即使進程在發佈事件前崩潰，事件也不會丟失。MinIO 不是資料庫，不提供多對象交易，所以你無法用它建立真正的發件箱。但它可以作為相關模式中的持久化交接儲存：應用程式先寫入資料庫，再寫入一個包含事件負載與唯一鍵的 manifest 對象。如果進程在兩次寫入之間死亡，你會看到明顯的不一致——要麼資料庫有列但沒有 manifest，要麼有 manifest 但沒有列。解法是冪等性加上對帳器（reconciler）：每個 manifest 用資料庫主鍵推導出確定性鍵，重試時覆蓋同一個對象而不是產生重複，並用背景任務掃描缺失的 manifest 並重放。這不是原子操作，而是最終一致，你必須為不一致窗口設計。

有趣的地方在於為何對象儲存讓這件事變難。資料庫交易給你跨列的原子提交與失敗回滾。對象儲存只給你單一對象的原子提交——一個 PUT 要麼完全成功，要麼完全失敗（除了網絡錯誤的模糊性，你必須用相同鍵重試來處理）。你無法說「寫這個對象和那個對象，否則都不寫」。所以發件箱模式退化成 saga 式的補償工作流：寫入、驗證、補償、對帳。如果你要 manifest 成為真相來源，你必須接受資料庫可能與它漂移，而對帳器必須決定哪邊勝出。通常答案是資料庫為權威、對象儲存為投影，這意味著 manifest 是可丟棄的，隨時可以重建。

具體例子：一個圖像處理管道。用戶上傳照片時，API 寫入 Postgres 一列狀態為 'pending'，然後寫入一個以列 ID 為鍵的 manifest 對象到桶中。處理 worker 讀取 manifest、處理圖像、把結果寫到另一個桶。如果 API 在寫入列之後、寫入 manifest 之前崩潰，對帳器找到沒有 manifest 的 'pending' 列並補寫 manifest。如果在 manifest 之後、列之前崩潰，對帳器找到沒有列的 manifest 並刪除它。關鍵洞察是 manifest 是衍生產物而非真相來源，對帳器是讓整個系統最終正確的關鍵。

這個模式適合對象儲存，因為對象便宜、不可變、耐用。manifest 很小，你幾乎不花錢，而且獲得糾刪碼的耐用性而無需維護第二個資料庫。它也適合，因為對象鍵天然唯一且冪等——同一個鍵寫兩次對讀者來說是無操作，這正是重試時想要的。代價是延遲：對帳器按計時器運行而非在提交時運行，所以不一致窗口由掃描間隔決定，而非交易。對於能容忍數秒延遲的工作流，這沒問題。對於需要嚴格順序的工作流，你需要真正的訊息代理或支援交易性發件箱的資料庫。

更深的教訓是：對象儲存是不同的共識原語，不是更差的資料庫。它們給你耐用、冪等、單對象的寫入，沒有 schema、沒有交易。如果你圍繞這一點設計——確定性鍵、冪等重試、把儲存視為投影的對帳器——你會得到比資料庫支援的發件箱更易於運維且同樣正確的系統，只要你誠實面對不一致窗口並監控它。如果你假裝對象儲存給你交易，你最終會丟失一個事件，直到客戶抱怨才知道。

## Key Takeaway

Object stores give you idempotent single-object writes, not transactions — build reconciliation around that, and treat the store as a projection rather than a source of truth.

## Related Concepts
- The Life of a Failed PUT: Retries, Idempotency, and the Ambiguity of Network Errors
- Object Storage and the Database: Choosing What Lives Where

## Diagram
```mermaid
flowchart TD
    A[Write state to database] --> B[Write manifest object to MinIO]
    B --> C[Deterministic key from primary key]
    C --> D[Retry overwrites same object]
    D --> E[Reconciler scans for missing manifests]
    E --> F[Replay events]
    F --> G[Database is authoritative]
    G --> H[Eventually consistent]
```
