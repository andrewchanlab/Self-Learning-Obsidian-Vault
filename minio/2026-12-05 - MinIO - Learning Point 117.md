---
title: "2026-12-05 - MinIO - Learning Point 117"
tags:
  - learning
  - minio
created: 2026-12-05
---

# Why Object Stores Cannot Rename: The Immutable Key and the Copy-Delete Dance

## English

In a file system, renaming a file is almost free. The directory entry that maps a name to an inode is rewritten, and the bytes never move. Object storage does not work this way, and understanding why explains a whole class of surprises. In MinIO the object key is not a pointer stored in a mutable directory; it is the address itself. The key is hashed and used to decide which erasure set holds the object, and the metadata record in .minio.sys is keyed by that exact name. There is no indirection layer you can rewrite cheaply, so a rename has to be expressed as: read the object, write it under the new key, then delete the old key. That is a full data copy.

This is why every S3-compatible tool that offers a 'move' operation is lying slightly. The mc mv command, the SDK's copy-then-delete idiom, and the console's rename button all perform a server-side copy followed by a delete. Server-side copy is cheaper than downloading and re-uploading because the bytes stay inside the cluster, but it still consumes read bandwidth on the source shards, write bandwidth on the destination shards, and disk space for the duration of the operation. For a 5 TB object, a 'rename' means the cluster now holds 10 TB temporarily, and if it does not have that headroom the copy fails halfway.

There is a subtler consequence for prefixes. Because prefixes are not directories but just the leading part of a key string, 'moving a folder' means copying every object whose key begins with that prefix, one object at a time, then deleting each one. There is no atomic directory rename, so a move of ten thousand objects is ten thousand independent copy-delete pairs. If the process is interrupted, you are left with some objects at the new prefix, some at the old, and possibly some at both. Any migration script must therefore be idempotent and resumable, and should verify each copy before deleting the source.

The practical lesson is to design keys so you never need to rename. Treat the object key as permanent identity, the way you would treat a database primary key. If a piece of metadata is likely to change — a customer name, an owner, a processing state — put it in object tags or user metadata rather than in the key, because tags can be rewritten in place with a metadata-only copy while the key stays fixed. When you genuinely must restructure, plan it as a batch job with checkpoints, run it during a quiet window, and budget for the doubled storage footprint.

Finally, note that even the 'delete' half is not always what it looks like. On a versioned bucket, deleting the old key writes a delete marker rather than removing bytes, so the rename temporarily costs even more space until lifecycle rules expire the old versions. A rename on a versioned bucket is really a copy plus a tombstone, and the old data lingers until something cleans it up.

## 中文

在檔案系統裡，重新命名一個檔案幾乎不花成本。把名稱對應到 inode 的目錄專案改寫一下就好，位元組完全不用移動。物件儲存不是這樣運作的，而理解這一點，就能解釋一整類令人意外的行為。在 MinIO 裡，object key 不是存放在可變目錄中的指標，它本身就是位址。這個 key 會被雜湊，用來決定物件落在哪一個 erasure set，而 .minio.sys 裡的後設資料記錄正是以這個確切名稱作為鍵。中間沒有一層可以便宜改寫的間接層，所以重新命名只能表達成：讀取物件、用新 key 寫入、再刪除舊 key。這是一次完整的資料複製。

這就是為什麼所有提供「移動」操作的 S3 相容工具，說法都稍微不誠實。mc mv 指令、SDK 的 copy-then-delete 慣用法、主控臺上的重新命名按鈕，做的都是伺服器端複製再加上刪除。伺服器端複製比下載再上傳便宜，因為位元組留在叢集內部，但它仍然消耗來源 shard 的讀取頻寬、目的 shard 的寫入頻寬，而且在操作期間佔用磁碟空間。對一個 5 TB 的物件來說，「重新命名」意味著叢集暫時要容納 10 TB；如果沒有這個餘裕，複製就會中途失敗。

還有一個更微妙的後果，跟 prefix 有關。因為 prefix 不是目錄，只是 key 字串的開頭部分，「移動一個資料夾」就意味著把 key 以該 prefix 開頭的每一個物件逐一複製，然後逐一刪除。沒有原子性的目錄重新命名，所以移動一萬個物件就是一萬組獨立的複製加刪除。如果過程被中斷，你會得到一些物件在新 prefix、一些在舊 prefix，甚至可能兩邊都有。因此任何遷移指令碼都必須是冪等且可續跑的，而且應該在刪除來源之前先驗證每一份複製。

實務上的教訓是：設計 key 的時候就要設法讓自己永遠不需要重新命名。把 object key 當成永久的身份，就像對待資料庫的主鍵一樣。如果某項後設資料很可能會變——客戶名稱、擁有者、處理狀態——就把它放進 object tags 或使用者後設資料，而不是放進 key，因為 tags 可以透過 metadata-only copy 就地改寫，而 key 保持不變。當你真的必須重整結構時，把它規劃成有檢查點的批次工作，在低峰時段執行，並為加倍的儲存佔用編列預算。

最後要注意，連「刪除」那一半也不總是看起來的樣子。在已啟用版本控制的 bucket 上，刪除舊 key 會寫入一個 delete marker，而不是移除位元組，所以重新命名暫時會佔用更多空間，直到生命週期規則讓舊版本過期為止。在已啟用版本控制的 bucket 上做重新命名，實際上是一次複製加上一個墓碑，而舊資料會一直留著，直到有東西把它清掉。

## Key Takeaway

Object keys are immutable addresses, so every rename is really a full copy-then-delete — design keys to never need one.

## Related Concepts
- Metadata-Only Copy and Server-Side Copy
- The Object Key Is Just a String

## Diagram
```mermaid
flowchart TD
    A[Rename Request] --> B[Read Source Object]
    B --> C[Write New Key]
    C --> D[Delete Old Key]
    D --> E[Copy Consumes Bandwidth]
    D --> F[Copy Consumes Disk Space]
    A --> G[Prefix Move]
    G --> H[Per Object Copy Delete]
```
