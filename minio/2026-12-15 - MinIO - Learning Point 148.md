---
title: "2026-12-15 - MinIO - Learning Point 148"
tags:
  - learning
  - minio
created: 2026-12-15
---

# Reading and Writing the Same Object Concurrently: Last Writer Wins, and Why There Is No Lock

## English

Object stores have no file locks. If two clients PUT to the same key at the same moment, the store does not arbitrate, does not merge, and does not warn — it simply accepts both writes and the last one to complete becomes the visible object. Internally the metadata layer points the key at one specific version (or, with versioning enabled, at a new version while the previous one remains addressable), and whichever write finishes last is the one the pointer lands on. This is a deliberate design choice: locks are expensive, they require coordination across nodes, and they turn a stateless HTTP service into a stateful one that can deadlock.

The consequence is that read-modify-write is unsafe by construction. A pattern like "GET the JSON config, change one field, PUT it back" will silently lose updates under concurrency, because both readers saw the same old value and both wrote back complete documents. There is no partial update operation to save you — S3 has no PATCH and MinIO does not invent one — so every write replaces the entire object. The same applies to counters, append-style logs, and index files. If your workload needs atomic mutation, the object store is the wrong place for the mutable state; keep the coordination in a database or a queue and treat the object as a derived artifact.

There are, however, a few honest tools. Conditional requests using `If-None-Match: *` let a client create an object only if the key does not already exist — a coarse compare-and-set that is enough for "claim this name once" patterns such as idempotency keys or a leader-election marker. When versioning is enabled, each concurrent write produces a distinct version rather than clobbering the other, so nothing is lost, but you still have to decide which version is authoritative. And for genuinely serialised work, the usual answer is external: a database row lock, a distributed lease, or a single-writer design where one process owns the key and everyone else reads.

It is worth separating two different failure modes that people conflate. The first is lost updates, which is a logic problem and happens even on a perfectly healthy cluster. The second is the ambiguity of an interrupted write: a client whose connection drops mid-PUT cannot tell whether the object was committed, so a naive retry may overwrite a newer value written by someone else in the meantime. Idempotency keys, unique object names per attempt, and a manifest object that names the current winner are the standard mitigations. Design your keys so that concurrent writers produce different keys wherever possible — then last-writer-wins stops mattering, because there is no single key to fight over.

## 中文

物件儲存沒有檔案鎖。若兩個用戶端在同一瞬間對同一個鍵執行 PUT，儲存層不會仲裁、不會合併、也不會警告——它只是接受兩次寫入，最後完成的那次成為可見的物件。在內部，中繼資料層把該鍵指向某個特定版本（若啟用版本控制，則指向一個新版本，而舊版本仍可被定址），而最後完成的寫入就是指標落腳之處。這是刻意的設計取捨：鎖很昂貴、需要跨節點協調，而且會把一個無狀態的 HTTP 服務變成可能死結的有狀態服務。

後果是「讀—改—寫」在結構上就不安全。像「GET 一份 JSON 設定、改一個欄位、再 PUT 回去」這種模式，在並發情況下會默默遺失更新，因為兩個讀者都看到同一份舊值，又都寫回完整文件。沒有部分更新操作可以救你——S3 沒有 PATCH，MinIO 也不會自己發明一個——所以每次寫入都是整份物件替換。計數器、追加式日誌、索引檔也一樣。若你的工作負載需要原子性變更，物件儲存就是放可變狀態的錯誤地點；把協調留在資料庫或佇列，並把物件當成衍生產物。

不過仍有幾個誠實可用的工具。使用 `If-None-Match: *` 的條件式請求，讓用戶端只在鍵尚不存在時才建立物件——這是一種粗略的 compare-and-set，對「只認領一次這個名字」的模式（例如冪等鍵或領導者選舉標記）已經足夠。啟用版本控制後，每次並發寫入會產生各自不同的版本，而不是互相覆蓋，所以不會遺失資料，但你仍須決定哪個版本才算權威。至於真正需要序列化的工作，通常答案是外部的：資料庫的資料列鎖、分散式租約，或單一寫入者設計——由一個程序擁有該鍵，其他人只讀。

值得把兩種常被混為一談的失敗模式分開。第一種是遺失更新，這是邏輯問題，即使在完全健康的叢集上也會發生。第二種是中斷寫入的歧義：用戶端在 PUT 途中連線中斷，無法得知物件究竟有沒有提交，因此天真的重試可能覆蓋掉期間由別人寫入的較新值。標準的緩解手段包括冪等鍵、每次嘗試使用唯一的物件名稱，以及一份指明當前勝出者的清單物件。盡可能讓並發寫入者產生不同的鍵——如此一來，最後寫入者勝出就不再重要，因為根本沒有同一個鍵可以爭奪。

## Key Takeaway

Object storage has no locks and no partial updates, so treat every write as a whole-object replacement and design keys so concurrent writers never share one.

## Related Concepts
- The Read-Modify-Write Trap
- Precondition Headers and Optimistic Concurrency

## Diagram
```mermaid
flowchart TD
    A[Client One GET] --> B[Reads Old Value]
    C[Client Two GET] --> D[Reads Old Value]
    B --> E[Client One PUT]
    D --> F[Client Two PUT]
    E --> G[Pointer Lands On Last Write]
    F --> G
    G --> H[Silent Lost Update]
```
