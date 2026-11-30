---
title: "2026-11-26 - MinIO - Learning Point 92"
tags:
  - learning
  - minio
created: 2026-11-26
---

# The Read-After-Write Guarantee and Where It Stops Being True

## English

MinIO, like S3, gives you strong read-after-write consistency for individual objects. If a PUT returns success, a subsequent GET for that same key will return the new bytes. This is not eventual consistency with a small window; it is a guarantee. The write completes only after the write quorum of erasure shards has acknowledged, and subsequent reads can reconstruct from any quorum of shards, so the new data is visible immediately. This matters because it lets you build patterns that would be unsafe on an eventually consistent store, like upload-then-fetch pipelines or cache-warming jobs that assume the object exists as soon as the write returns.

The guarantee is per-object and covers subsequent LISTs; what it does not give you is an atomic snapshot spanning multiple paginated LIST calls, or visibility of a write that was still in flight when the LIST began. The moment you move from 'GET this key' to 'LIST this prefix', you are in a different consistency regime. MinIO provides strict read-after-write *and* list-after-write consistency: once a PUT is acknowledged, a subsequent LIST of that prefix will include the object. AWS S3 has been strongly consistent for LIST since December 2020 as well. LIST is still not a single atomic snapshot across paginated pages, and a LIST that started before a write completed will not see that write — but a completed write is always visible to a later LIST. This is not a bug; it is how listing works in object stores, and the same guarantee applies on AWS S3. The practical rule is: never infer existence from a LIST, always HEAD or GET the specific key you care about.

The reason listing behaves this way is architectural. Object stores are not databases with a single ordered log; they are distributed systems where each object's metadata lives on a particular set of drives in a particular erasure set, and listing walks the namespace across all of them. A LIST that starts before a write completes will not see that write, even if the write completes while the LIST is still streaming results back. This is why paginated listing with continuation tokens exists: each page is a consistent view of a slice of the namespace at the time that page was generated, but the pages are not a single atomic snapshot.

Overwrite and delete have their own subtleties. A PUT that overwrites an existing key is read-after-write consistent for the new bytes, but a concurrent reader that already started a GET may still receive the old bytes, because the read is reconstructing from shards that were current when the request began. A DELETE is consistent in the sense that a subsequent GET returns 404, but if versioning is enabled, the delete creates a delete marker rather than removing bytes, and the semantics shift. If you need a strong 'this object definitely does not exist' check, you need to reason about versioning state, not just the absence of a GET result.

The takeaway for application design is simple: trust read-after-write for the specific key you just wrote, do not trust listing to reflect recent writes, and do not build coordination protocols on top of listing. If you need to know that something exists, HEAD it. If you need to enumerate a large set of recently written objects, use an external index or a queue that records writes as they happen, rather than polling LIST. The consistency model is strong where it matters and weak where it would be expensive to make it strong, and knowing which is which is the difference between a system that works and one that fails intermittently under load.

## 中文

MinIO 同 S3 一樣，對個別 object 提供強嘅讀後寫一致性（read-after-write consistency）。如果一個 PUT 回傳成功，之後對同一個 key 嘅 GET 就會回傳新嘅位元組。呢個唔係得個細窗口嘅最終一致性，而係一個保證。寫入要等到糾刪碼分片嘅寫入 quorum 確認之後先完成，而之後嘅讀取可以從任何一個 quorum 嘅分片重建，所以新資料即刻可見。呢點好重要，因為佢俾你建立一啲喺最終一致性儲存上面唔安全嘅模式，例如先上傳後抓取嘅管道，或者一寫完就假設 object 存在嘅快取預熱工作。

呢個保證係逐個 object 計，而且涵蓋之後嘅 LIST——唔係逐個 bucket 咁講。MinIO 提供嚴格嘅讀後寫一致**兼**寫後列表一致：一旦 PUT 被確認，隨後 LIST 嗰個前綴就一定會見到嗰個 object。AWS S3 自 2020 年 12 月起對 LIST 亦都係強一致。不過 LIST 仍然唔係一個橫跨分頁嘅原子快照，而且喺寫入完成之前就開始嘅 LIST 唔會見到嗰次寫入——但已完成嘅寫入，對之後嘅 LIST 一定可見。實用規則係：永遠唔好從 LIST 推斷存在性，永遠對你關心嘅嗰個 key 做 HEAD 或者 GET。

Listing 之所以咁樣，係因為架構。Object store 唔係有單一有序日誌嘅資料庫；佢哋係分散式系統，每個 object 嘅中繼資料住喺某個 erasure set 入面某組特定硬碟，而 listing 要橫跨佢哋全部行一次命名空間。一個喺寫入完成之前開始嘅 LIST 就唔會見到嗰個寫入，即使寫入喺 LIST 仲串流緊結果返嚟嗰陣完成都係咁。呢個就係為何有帶 continuation token 嘅分頁 listing：每一頁都係該頁產生嗰一刻命名空間某一片嘅一致視圖，但啲頁加埋唔係一個單一原子快照。

覆寫同刪除有自己嘅微妙之處。一個覆寫現有 key 嘅 PUT 對新位元組係讀後寫一致，但一個已經開始咗 GET 嘅並發讀者仍然可能收到舊位元組，因為嗰個讀取係從請求開始嗰陣仍然係最新嘅分片重建。DELETE 喺「之後嘅 GET 回傳 404」呢個意義上係一致嘅，但如果啟用咗版本控制，刪除會建立一個 delete marker 而唔係移除位元組，語義就轉咗。如果你需要一個強嘅「呢個 object 肯定唔存在」檢查，你要考慮版本控制狀態，而唔止係 GET 結果嘅缺席。

對應用程式設計嘅結論好簡單：對你啱啱寫入嘅嗰個特定 key，信讀後寫；唔好信 listing 會反映最近嘅寫入；亦唔好喺 listing 上面建立協調協定。如果你需要知道某樣嘢存在，就 HEAD 佢。如果你需要列舉一大堆最近寫入嘅 object，用外部索引或者一條喺寫入發生時記錄落嚟嘅佇列，而唔係輪詢 LIST。一致性模型喺重要嘅地方強，喺要令佢強會好貴嘅地方弱，而分得清邊個係邊個，就係一個系統行得通同行唔通、喺負載下間歇性失敗嘅分別。

## Key Takeaway

Read-after-write is guaranteed for a specific key you just wrote, but LIST is not a snapshot and will not reliably show recent writes, so never infer existence from a listing.

## Related Concepts
- The Consistency Model: Read-After-Write and the Limits of Listing
- Consistency, Listing, and Pagination

## Diagram
```mermaid
flowchart TD
    A[Client PUT object] --> B[Write quorum of erasure shards acknowledges]
    B --> C[PUT returns success]
    C --> D[Subsequent GET same key returns new bytes]
    C --> E[LIST prefix may or may not show object]
    E --> F[LIST is not a transactional snapshot]
    F --> G[Never infer existence from LIST]
    G --> H[Always HEAD or GET specific key]
```
