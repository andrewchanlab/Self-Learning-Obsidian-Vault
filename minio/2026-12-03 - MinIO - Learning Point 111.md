---
title: "2026-12-03 - MinIO - Learning Point 111"
tags:
  - learning
  - minio
created: 2026-12-03
---

# The Read-Modify-Write Trap: Why Object Stores Do Not Do Partial Updates

## English

In a file system, you can open a file, seek to byte 4,096, write ten bytes, and close it. The file now contains your ten new bytes plus everything that was already there. Object storage does not work this way, and understanding why changes how you design applications on top of MinIO. An S3 PUT is a whole-object operation: you send the complete bytes, MinIO writes them as new data (into a new set of erasure-coded shards), and the object's identity — its key plus version — now points at the new content. There is no syscall for 'write at offset'. The only way to change one byte of a 5 GB object is to read all 5 GB, modify it in memory or on disk, and PUT the whole thing back.

This is not an implementation shortcut; it falls out of the design. Objects are immutable by construction. That immutability is precisely what makes erasure coding, versioning, replication, and healing tractable: a shard on disk either matches the checksum recorded when the object was written, or it does not. If objects could be edited in place, every shard would need to be re-verified after every write, and a crash mid-write could leave a torn object that no checksum could describe. Immutability buys you a clean failure model at the cost of a clumsy update model.

The practical consequence is that you must design around whole-object replacement. Small, frequently mutated state — a counter, a cursor, a session record — is a terrible fit for object storage. If you PUT a 200-byte JSON document every time a counter increments, you are paying for a full erasure-coded write, a metadata update, and a version increment (if versioning is on) for each tick. Under load this becomes a write amplification storm. The usual fix is to keep mutable state in a database or a log-structured system and treat the object store as the place where you land the finished result.

For genuinely large objects that need partial updates, the honest answer is either multipart upload (which lets you replace whole parts, not bytes within a part) or a different storage layer entirely. Multipart upload is sometimes mistaken for in-place editing: you can upload a new part and complete the upload, but the result is a brand-new object assembled from the parts you supplied. The old object is untouched until the new one is committed. If you need true random writes — a database file, a virtual machine disk image being actively modified — object storage is the wrong tool, and pretending otherwise leads to designs that rewrite terabytes to change a header.

The mental model that works: an object store is an append-only log of finished artifacts, not a mutable scratchpad. Every design decision downstream — how you chunk data, where you keep indexes, how often you snapshot — follows from accepting that a PUT is a whole new fact, not an edit to an old one.

## 中文

在檔案系統裡，你可以開啟一個檔案，seek 到第 4096 個位元組，寫入十個位元組，然後關閉。檔案現在包含你新寫的十個位元組，加上原本就存在的所有內容。物件儲存不是這樣運作的，而理解這一點會改變你在 MinIO 之上設計應用程式的方式。S3 的 PUT 是整物件操作：你送出完整的位元組，MinIO 把它們當成新資料寫入（寫進一組新的糾刪碼分片），而物件的身分——它的 key 加上版本——現在指向新內容。沒有「在偏移量寫入」這種系統呼叫。要改動一個 5 GB 物件裡的某一個位元組，唯一的方法是讀出全部 5 GB、在記憶體或磁碟上修改、再把整個東西 PUT 回去。

這不是實作上的偷懶；它是設計的必然結果。物件在構造上就是不可變的。正是這種不可變性，讓糾刪碼、版本控制、複製與修復變得可處理：磁碟上的分片，要麼與物件寫入時記錄的校驗和相符，要麼不符。如果物件可以就地編輯，每一個分片在每次寫入後都需要重新驗證，而寫到一半當機可能留下一個沒有任何校驗和能描述的撕裂物件。不可變性用笨拙的更新模型，換來乾淨的失敗模型。

實際的後果是你必須圍繞整物件替換來設計。小型、頻繁變動的狀態——一個計數器、一個遊標、一筆 session 記錄——非常不適合物件儲存。如果每次計數器加一你就 PUT 一份 200 位元組的 JSON 檔案，你等於為每一次跳動付出一次完整的糾刪碼寫入、一次元資料更新，以及（若開啟版本控制）一次版本遞增。在高負載下這會變成寫入放大的風暴。常見的解法是把可變狀態放在資料庫或日誌結構化系統裡，而把物件儲存當成存放最終結果的地方。

對於真正很大、又需要區域性更新的物件，誠實的答案要麼是分段上傳（multipart upload，它讓你替換整個 part，而不是 part 內的位元組），要麼是換一個完全不同的儲存層。分段上傳有時會被誤認為就地編輯：你可以上傳一個新的 part 並完成上傳，但結果是由你提供的 parts 組裝出來的嶄新物件。舊物件在新物件提交之前完全不受影響。如果你需要真正的隨機寫入——一個資料庫檔案、一個正在被修改的虛擬機器磁碟映像——物件儲存就是錯的工具，假裝不是隻會導致為了改一個檔頭而重寫好幾 TB 的設計。

有效的心智模型是：物件儲存是一份已完成產物的僅追加日誌，不是可變的草稿紙。下游的每一個設計決定——你如何切分資料、把索引放在哪裡、多久做一次快照——都源自於接受「一次 PUT 是一個全新的事實，而不是對舊事實的編輯」。

## Key Takeaway

Objects are immutable, so every change is a whole-object rewrite — keep mutable state out of the object store and treat it as an append-only log of finished artifacts.

## Related Concepts
- Multipart upload
- Object immutability

## Diagram
```mermaid
flowchart TD
    A[Open object] --> B[Read all bytes]
    B --> C[Modify in memory]
    C --> D[PUT whole object]
    D --> E[New erasure coded shards]
    E --> F[New version points to content]
    F --> G[Old shards immutable]
    G --> H[Whole object replacement only]
```
