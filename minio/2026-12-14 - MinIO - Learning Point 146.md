---
title: "2026-12-14 - MinIO - Learning Point 146"
tags:
  - learning
  - minio
created: 2026-12-14
---

# When the Bucket Is the Wrong Tool: Recognising Workloads That Belong in a Database or File System

## English

Object storage is a superb default, but it is not a universal one, and the most expensive mistakes are the ones where a team forces a workload into a bucket because the bucket was already there. The clearest signal that you have the wrong tool is a workload that needs to modify part of an object in place. Object stores have no partial update: to change one byte you must read the whole object, modify it, and write it back, which is a read-modify-write cycle that is both slow and racy under concurrency. A counter stored as an object is a classic trap — two writers read 41, both write 42, and one increment vanishes.

The second signal is a workload that needs to enumerate with strong ordering guarantees under concurrent writes. Listing is lexicographic and paginated; it reflects a snapshot-ish view that is not a transaction. If your logic depends on "give me everything created after X, in order, exactly once," you are asking for a database index, not a bucket listing. Similarly, if you need transactional multi-key updates — debit one row, credit another, all or nothing — object storage cannot express that. There is no BEGIN/COMMIT, no isolation level, and no rollback.

The third signal is small, hot, frequently accessed files with low latency requirements. A bucket can serve them, but every access is an HTTP request with signature verification and metadata lookup. A local file system, an in-memory cache, or a database BLOB column will beat it by orders of magnitude for a file that is read hundreds of times per second. Object storage shines when objects are large, accessed a few times, and read sequentially — the opposite profile.

The fourth signal is a workload that needs file semantics: append to an open file, seek, lock a range, rename atomically, watch for changes. Object stores have none of these. Appending means writing a new object that contains old plus new bytes, which is O(size) per append. Renaming means copy-then-delete, which is O(size) and not atomic. If you find yourself building a compatibility layer that emulates these operations on top of a bucket, step back and ask whether a real file system or database would be simpler and cheaper.

None of this means avoid MinIO. It means choose it deliberately. The healthy pattern is a hybrid: a database holds the mutable index, counters, and transactional state; the bucket holds the large immutable payloads that the index points to. The database row says "this document exists, its current version is 7, its bytes live at key `docs/abc/v7.pdf`." The bucket does what it is good at — durable, cheap, replicated storage of big blobs — and the database does what it is good at — fast, transactional, ordered access to small mutable facts. Recognising which is which is most of the design work.

## 中文

物件儲存是極佳的預設選擇，但不是萬能的，而最昂貴的錯誤往往是團隊因為 bucket 已經在那裡，就硬把某種工作負載塞進去。用錯工具最明顯的訊號，是需要就地修改物件某一部分的工作負載。物件儲存沒有部分更新：要改一個位元組，你得讀出整個物件、修改、再寫回，這是一輪既慢又在併發下容易競爭的讀-改-寫循環。把計數器存成物件是經典陷阱——兩個寫入者都讀到 41、都寫入 42，其中一次遞增就消失了。

第二個訊號是需要併發寫入下具有強排序保證的列舉。列舉是按字典序且分頁的；它反映的是近似快照的視圖，不是交易。如果你的邏輯依賴「給我 X 之後建立的所有東西，按順序，恰好一次」，你要的是資料庫索引，不是 bucket 列舉。同樣地，如果你需要跨多鍵的交易式更新——扣一列、加另一列，全有或全無——物件儲存無法表達。沒有 BEGIN/COMMIT、沒有隔離級別、沒有回滾。

第三個訊號是小型、熱門、頻繁存取且低延遲的檔案。Bucket 能提供，但每次存取都是一次帶簽章驗證與元數據查找的 HTTP 請求。對一個每秒被讀數百次的檔案而言，本地檔案系統、記憶體快取或資料庫的 BLOB 欄位會快上好幾個數量級。物件儲存的優勢在於物件大、被存取次數少、順序讀取——正好相反的輪廓。

第四個訊號是需要檔案語意的工作負載：對開啟中的檔案追加、seek、鎖定範圍、原子重命名、監看變更。物件儲存一概沒有。追加等於寫一個包含舊位元組加新位元組的新物件，每次追加都是 O(大小)。重命名等於複製後刪除，是 O(大小) 且非原子。如果你發現自己在 bucket 上蓋一層模擬這些操作的相容層，退一步問問：真正的檔案系統或資料庫是否更簡單、更便宜。

這一切都不是叫你避開 MinIO，而是叫你刻意選擇它。健康的模式是混合：資料庫保存可變的索引、計數器與交易狀態；bucket 保存索引所指向的大型不可變載荷。資料庫那一列說「這份文件存在，目前版本是 7，位元組在鍵 `docs/abc/v7.pdf`」。Bucket 做它擅長的事——大型 blob 的持久、便宜、可複製儲存——資料庫做它擅長的事——對小型可變事實的快速、交易式、有序存取。分辨哪個是哪個，就是設計工作的大半。

## Key Takeaway

Object storage cannot do in-place edits, transactions, or file semantics — pair it with a database that holds the small mutable index, and let the bucket hold the large immutable payloads.

## Related Concepts
- Read-modify-write
- Hybrid storage design

## Diagram
```mermaid
flowchart TD
    A[Workload arrives] --> B{Needs in place partial update}
    B -->|Yes| C[Use database or file system]
    B -->|No| D{Needs ordered enumeration or transactions}
    D -->|Yes| C
    D -->|No| E{Small hot low latency files}
    E -->|Yes| C
    E -->|No| F{Needs file semantics}
    F -->|Yes| C
    F -->|No| G[Use object storage]
```
