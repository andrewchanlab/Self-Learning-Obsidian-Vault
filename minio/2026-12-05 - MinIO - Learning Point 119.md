---
title: "2026-12-05 - MinIO - Learning Point 119"
tags:
  - learning
  - minio
created: 2026-12-05
---

# The Object Store as a Cold Archive: Retrieval Cost, Restore Latency, and Why 'Just Put It in S3' Is Not Free

## English

Object storage is often described as cheap, and for data you rarely touch it is. But cheap storage and cheap access are different things, and conflating them is how teams get surprised by a bill or by a retrieval that takes hours. In MinIO the storage itself is your own disks, so the cost is capital and rack space rather than a per-gigabyte line item, but the access-cost problem still exists in the form of throughput, latency, and the time it takes to move a large archive back into a working system.

Consider a backup of a hundred million small objects. Writing them is fine; each PUT is a few milliseconds. But restoring means listing and reading them, and object stores are not tuned for enumerating millions of keys quickly. A listing returns a page at a time, each page is a separate request, and the total time scales with the number of keys rather than the number of bytes. A restore that sounds like 'copy the bucket back' can take far longer than the backup did, because the backup was one sequential stream and the restore is millions of round trips. This is why archives are usually packed into large objects — tar, zip, or a columnar file format — before being stored: fewer keys, fewer requests, more sequential throughput.

The second factor is that reading a large object is not the same as reading many small ones even when the total bytes match. A single 100 GB object streams efficiently because MinIO can read shards sequentially and the client can use range requests to parallelize. A million 100 KB objects each carry per-request overhead: connection setup, signature verification, metadata lookup, and a response. The bytes are the same; the request count is a million times larger. Any workload that reads many small objects in a loop should be batched or restructured, or it will be limited by request rate rather than bandwidth.

The third factor is the tiering question. If you keep a hot copy on fast disks and a cold copy on slow, high-capacity disks or on a remote site, the cold copy is cheap to hold but expensive to fetch — not in money, but in time. A restore from a remote site is bounded by the network link, and a 10 TB archive over a 1 Gbps link is roughly a day of continuous transfer even in ideal conditions. That number belongs in your disaster recovery plan, not in a surprise during an incident.

So the design rule is: decide up front whether a dataset is hot, warm, or cold, and shape it accordingly. Hot data stays as individual objects for random access. Cold data gets packed into large archives, gets a documented restore procedure with a measured time, and gets tested — an untested restore is a guess. The storage medium being cheap does not make the retrieval free; it just moves the cost from the invoice to the clock.

## 中文

物件儲存常被形容為便宜，而對於你很少碰的資料，它確實便宜。但便宜的儲存和便宜的存取是兩回事，把兩者混為一談，就是團隊被帳單或一次要花好幾小時的取回嚇到的原因。在 MinIO 裡，儲存本身是你自己的磁碟，所以成本是資本支出和機架空間，而不是逐 GB 的帳目專案，但存取成本的問題依然存在，形式是吞吐量、延遲，以及把大型封存搬回工作系統所需的時間。

想像一份由一億個小物件組成的備份。寫入沒問題；每個 PUT 只要幾毫秒。但還原意味著列出並讀取它們，而物件儲存並不是為了快速列舉數百萬個 key 而調校的。一次 listing 一次回傳一頁，每一頁都是獨立請求，總時間隨 key 的數量而非位元組數成長。一個聽起來像「把 bucket 複製回來」的還原，可能比備份本身花上長得多的時間，因為備份是一條循序串流，而還原是數百萬次來回。這就是為什麼封存通常會先打包成大型物件——tar、zip 或某種 columnar 檔案格式——再存進去：更少的 key、更少的請求、更多的循序吞吐量。

第二個因素是：讀取一個大型物件，跟讀取許多小型物件，即使總位元組數相同，也完全不一樣。單一 100 GB 物件能有效率地串流，因為 MinIO 可以循序讀取 shard，客戶端也可以用 range request 平行化。一百萬個 100 KB 物件則各自帶著每次請求的開銷：連線建立、簽章驗證、後設資料查詢，以及一個回應。位元組一樣，請求數卻多了一百萬倍。任何在迴圈裡讀取許多小型物件的工作負載，都應該批次化或重新設計，否則它會被請求速率而非頻寬限制住。

第三個因素是分層的問題。如果你在快速磁碟上保留熱副本，在慢速、高容量磁碟或遠端站點保留冷副本，冷副本持有起來便宜，取回起來卻昂貴——不是金錢，而是時間。從遠端站點還原受網路鏈路限制，而一份 10 TB 的封存透過 1 Gbps 鏈路，即使在理想狀況下也大約要連續傳輸一整天。這個數字應該寫進你的災難復原計畫，而不是在事故發生時才讓你大吃一驚。

所以設計原則是：一開始就決定一份資料集是熱、溫還是冷，並據此塑形。熱資料保持為個別物件以供隨機存取。冷資料打包成大型封存，配上一份有實測時間的還原程式，並且要測試——未經測試的還原只是猜測。儲存媒介便宜，並不代表取回免費；它只是把成本從帳單轉移到時鐘上。

## Key Takeaway

Cheap storage is not cheap retrieval — pack cold data into large objects and measure your restore time before you need it.

## Related Concepts
- Caching and Tiering
- Object Size Classes: The Four Regimes That Decide How a Request Travels

## Diagram
```mermaid
flowchart TD
    A[Archive Backup] --> B[Many Small Objects]
    A --> C[Few Large Packed Objects]
    B --> D[Restore Lists Millions Keys]
    D --> E[Page Requests Scale With Keys]
    E --> F[Slow Restore Hours]
    C --> G[Sequential Range Reads]
    G --> H[Fast Restore Throughput]
```
