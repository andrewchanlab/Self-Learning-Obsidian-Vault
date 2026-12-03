---
title: "2026-11-30 - MinIO - Learning Point 102"
tags:
  - learning
  - minio
created: 2026-11-30
---

# Object Versioning as a Stack of Pointers: How MinIO Keeps Every Version

## English

When you enable versioning on a bucket, MinIO stops treating an object key as a single thing. Instead, the key becomes a pointer to a stack of versions, and every write pushes a new entry onto that stack. A plain PUT to a versioned bucket does not overwrite the old bytes; it creates a new version with a fresh version ID (an opaque string MinIO generates) and marks it as the current one. The previous version stays on disk, fully readable if you ask for it by ID. This is why enabling versioning can make a bucket's disk usage grow in ways that surprise people: the same key can hold hundreds of copies of a 4 GB file, and each copy is a real object with its own erasure-coded shards. The version ID is the handle. A GET without a versionId returns the current version; a GET with versionId returns that exact historical version; a DELETE without a versionId does not delete anything at all — it inserts a delete marker, which is a zero-byte placeholder that becomes the current version and makes the key look absent to normal reads.

The delete marker is the subtle part. It behaves like a tombstone sitting on top of the stack: a plain GET sees the tombstone and returns 404, but the underlying versions are untouched. Remove the delete marker (a DELETE with that marker's version ID) and the previous version becomes current again. This is why accidental deletes on versioned buckets are recoverable but also why people who assume DELETE means delete get confused when their bucket keeps growing. The stack is not infinite in practice: lifecycle rules can expire noncurrent versions after a number of days, and without such a rule, old versions accumulate forever. A common operational mistake is turning on versioning for safety and never adding a noncurrent-version expiration rule, then watching the cluster fill up with data nobody can see in a normal listing.

The listing API reflects this stack directly. A ListObjectVersions call returns entries tagged as either a version or a delete marker, each with its own ID, size, and last-modified time. A normal ListObjects call hides all of this and shows only the current state. That split is the reason a bucket can report a small object count in one tool and a huge one in another: they are asking different questions. If you are auditing storage, you almost always want the versions listing, because that is where the bytes actually live.

A useful mental model is a stack of transparent sheets. Each PUT slides a new sheet on top with the new content written on it. A DELETE slides on a blank sheet. You can always lift sheets off to see what was underneath, but nothing is thrown away unless you explicitly peel a sheet off. The performance implication is real: a versioned bucket with many versions per key makes metadata operations heavier, because the server must track and return more per-key state, and it makes the healing scanner's job larger since every version is an independently healable object.

Finally, versioning interacts with replication and object lock in ways worth knowing. Bucket replication can be configured to replicate delete markers and to replicate existing versions, and object lock only works on versioned buckets because retention is attached to a specific version, not to a key. So versioning is not just an undo button — it is the substrate that several other features stand on. Turn it on deliberately, pair it with a lifecycle rule for noncurrent versions, and treat the version count of a hot key as a metric you actually watch.

## 中文

當你在 bucket 上啟用版本控制，MinIO 就不再將 object key 視為單一物件。key 變成指向一疊版本的指標，每次寫入都會在這一疊上推入新的一層。對已啟用版本控制的 bucket 做普通 PUT，不會覆蓋舊的位元組，而是建立一個帶有新 version ID（由 MinIO 產生的不透明字串）的新版本，並標記為當前版本。先前的版本仍留在磁碟上，只要你用 ID 指名，就能完整讀取。這就是為什麼啟用版本控制會讓 bucket 的磁碟用量以令人意外的方式增長：同一個 key 可以存有數百份 4 GB 檔案的副本，而每份副本都是真實的物件，各自擁有自己的糾刪碼分片。version ID 就是把手。不帶 versionId 的 GET 回傳當前版本；帶 versionId 的 GET 回傳那個確切的歷史版本；不帶 versionId 的 DELETE 其實什麼都沒刪 — 它插入一個 delete marker，也就是一個零位元組的佔位符，成為當前版本，讓這個 key 對普通讀取看起來不存在。

delete marker 是微妙的部分。它就像疊在最上面的一塊墓碑：普通 GET 看到墓碑就回傳 404，但底下的版本原封不動。移除這個墓碑（用該 marker 的 version ID 發 DELETE），先前的版本就又變回當前版本。這就是為什麼版本控制 bucket 上的誤刪可以復原，也是為什麼那些以為 DELETE 就是刪除的人，在看到 bucket 不斷變大時會一頭霧水。這一疊在實務上並非無限：生命週期規則可以讓非當前版本在若干天後過期，而沒有這類規則的話，舊版本會永遠累積。一個常見的運維錯誤是為了安全而開啟版本控制，卻從不加入非當前版本的過期規則，然後看著叢集被正常列表看不到的資料塞滿。

列表 API 直接反映這一疊。ListObjectVersions 呼叫會回傳標記為 version 或 delete marker 的專案，每個都有自己的 ID、大小與最後修改時間。普通的 ListObjects 呼叫則把這些全藏起來，只顯示當前狀態。這個區分正是為什麼同一個 bucket 在某個工具裡回報很小的物件數，在另一個工具裡卻回報巨大的數量：它們問的是不同的問題。如果你在做儲存稽核，你幾乎總會想要版本列表，因為位元組真正住在那裡。

一個有用的心智模型是一疊透明投影片。每次 PUT 就在最上面滑入一張新投影片，寫上新內容。DELETE 則滑入一張空白投影片。你隨時可以把投影片掀起來看下面有什麼，但除非你明確把某張投影片剝掉，否則什麼都不會被丟棄。效能上的影響是真實的：每個 key 有很多版本的版本控制 bucket，會讓中繼資料操作變重，因為伺服器必須追蹤並回傳更多每個 key 的狀態；也讓修復掃描器的工作量變大，因為每個版本都是可獨立修復的物件。

最後，版本控制與複製、物件鎖定的互動值得了解。Bucket 複製可以設定為複製 delete marker 與複製既有版本，而物件鎖定只能在已啟用版本控制的 bucket 上運作，因為保留期是繫結在某個特定版本上，而不是綁在 key 上。所以版本控制不只是復原按鈕 — 它是好幾項其他功能所立足的基底。要有意識地開啟它，搭配一條針對非當前版本的生命週期規則，並把熱門 key 的版本數當成你真正會盯的指標。

## Key Takeaway

Versioning turns an object key into a stack of version IDs, and DELETE only pushes a delete marker rather than removing bytes — so pair it with a noncurrent-version lifecycle rule or your bucket will quietly grow forever.

## Related Concepts
- The Delete Marker: How Deleting an Object Sometimes Does Not Delete Anything
- Object Lock Retention vs. Bucket Versioning: The Two Switches That Must Both Be On

## Diagram
```mermaid
flowchart TD
    A[PUT to versioned bucket] --> B[New version created with fresh version ID]
    B --> C[New version marked current]
    C --> D[Previous version stays on disk readable by ID]
    D --> E[Stack of versions grows per key]
    F[DELETE without versionId] --> G[Delete marker inserted as current]
    G --> H[Plain GET returns 404 but versions untouched]
    E --> I[Lifecycle rule expires noncurrent versions]
```
