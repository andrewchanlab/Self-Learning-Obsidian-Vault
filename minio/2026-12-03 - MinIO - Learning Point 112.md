---
title: "2026-12-03 - MinIO - Learning Point 112"
tags:
  - learning
  - minio
created: 2026-12-03
---

# Object Size Classes: The Four Regimes That Decide How a Request Travels

## English

A 4 KB thumbnail and a 400 GB database dump both live in MinIO and both use the same PUT verb, but almost nothing else about their journey is the same. It helps to think in four size regimes, because each one stresses a different part of the system and each one has a different failure mode. Knowing which regime your workload sits in tells you what to tune and what to worry about.

The first regime is tiny objects, roughly under 128 KB or so. Here the payload is smaller than the metadata that describes it: the key name, content type, user metadata, checksum, and the erasure-coded shard headers all cost more bytes than the data itself. A PUT of a 1 KB object still touches every drive in its erasure set, still writes a metadata record, and still consumes an inode and some filesystem overhead. Millions of tiny objects turn an object store into a metadata workload wearing a data workload's clothes. This is why workloads like per-event log files or per-frame images often batch small items into larger archives before writing. The second regime is the normal object, from a few hundred kilobytes up to a few gigabytes. Here the data dominates and the mechanics are boring in the best way: one PUT, one set of shards, one metadata record. This is the sweet spot object stores are built for.

The third regime is large objects, from a few gigabytes into the hundreds. These cross the threshold where a single PUT becomes fragile: a network hiccup at 80 percent means starting over, and the client has to hold or stream a lot of bytes. This is where multipart upload earns its keep — the object is split into parts, each part is uploaded and acknowledged independently, and a final CompleteMultipartUpload assembles them. Parts can be retried without resending the whole object, and multiple parts can go in parallel. The trade-off is more requests, more state on the server (an in-progress upload is a real thing that can be listed and must be cleaned up if abandoned), and a completion step that can itself fail.

The fourth regime is enormous objects — hundreds of gigabytes to terabytes — where the dominant cost is not the write but the read and the recovery. Reading such an object means streaming shards from many drives; a single slow drive can bottleneck the whole read. Repairing one after a drive failure means reconstructing a massive amount of data, which competes with foreground traffic. At this scale, how you partition the object matters as much as where you store it: a single 5 TB object is one giant unit of failure and repair, while a hundred 50 GB objects give you finer granularity for retries, parallelism, and partial recovery.

The practical lesson is to measure your workload's size distribution before you tune anything. A cluster serving millions of 2 KB objects needs different attention (metadata throughput, inode pressure, request rate) than one serving a few thousand 50 GB video files (streaming bandwidth, multipart behavior, repair cost). The verb is the same; the physics are not.

## 中文

一張 4 KB 的縮圖和一份 400 GB 的資料庫匯出檔都住在 MinIO 裡，都用同一個 PUT 動詞，但除此之外，它們的旅程幾乎沒有一處相同。用四種大小區間來思考會有幫助，因為每一種區間壓迫的是系統的不同部位，而每一種都有不同的失敗模式。知道你的工作負載落在哪個區間，就告訴你該調什麼、該擔心什麼。

第一個區間是極小的物件，大約在 128 KB 以下。在這裡，酬載比描述它的元資料還小：key 名稱、content type、使用者元資料、校驗和，以及糾刪碼分片的標頭，加起來的位元組數比資料本身還多。PUT 一個 1 KB 的物件，仍然會碰觸它所在糾刪集裡的每一顆磁碟，仍然會寫一筆元資料記錄，仍然會消耗一個 inode 和一些檔案系統的額外開銷。數百萬個小物件，會把物件儲存變成一個穿著資料工作負載外衣的元資料工作負載。這就是為什麼像逐事件日誌檔或逐幀影像這類工作負載，常常先把小專案批次打包成較大的封存檔再寫入。第二個區間是普通物件，從幾百 KB 到幾 GB。在這裡資料佔主導，機制無聊得很——而且是最好的那種無聊：一次 PUT、一組分片、一筆元資料記錄。這是物件儲存天生就擅長的甜蜜點。

第三個區間是大物件，從幾 GB 到幾百 GB。它們跨過了「單次 PUT 開始變得脆弱」的門檻：在 80% 的時候網路打個嗝，就得從頭再來，而客戶端必須持有或串流大量位元組。這正是分段上傳發揮價值的地方——物件被切成多個 part，每個 part 獨立上傳並被確認，最後由 CompleteMultipartUpload 把它們組裝起來。Part 可以重試而不必重送整個物件，多個 part 也可以並行上傳。代價是更多請求、伺服器上更多狀態（一個進行中的上傳是真實存在的東西，可以被列出，若被遺棄則必須清理），以及一個本身也可能失敗的完成步驟。

第四個區間是巨型物件——從幾百 GB 到數 TB——在這裡主要成本不是寫入，而是讀取與復原。讀取這樣一個物件意味著從許多磁碟串流分片；一顆慢磁碟就可能拖住整個讀取。磁碟故障後修復一個這種物件，意味著重建極大量的資料，而這會與前臺流量競爭。在這個尺度上，你如何切分物件，和把它存在哪裡一樣重要：一個 5 TB 的單一物件是一個巨大的失敗與修復單位，而一百個 50 GB 的物件則給你更細的重試、平行與區域性復原粒度。

實用的教訓是：在調整任何東西之前，先量測你的工作負載的大小分佈。一個服務數百萬個 2 KB 物件的叢集，需要的關注點（元資料吞吐量、inode 壓力、請求速率）和一個服務幾千個 50 GB 影片檔的叢集（串流頻寬、分段行為、修復成本）不同。動詞相同；物理不同。

## Key Takeaway

Object size decides which part of MinIO is stressed — tiny objects are a metadata problem, huge objects a streaming and repair problem, and the tuning you need depends on which regime dominates.

## Related Concepts
- Multipart upload
- Metadata overhead

## Diagram
```mermaid
flowchart TD
    A[PUT request] --> B[Size check]
    B --> C[Tiny under 128 KB]
    B --> D[Normal KB to GB]
    B --> E[Large GB to hundreds GB]
    B --> F[Huge beyond hundreds GB]
    C --> G[Metadata dominates batch small items]
    D --> H[Single PUT data dominates]
    E --> I[Multipart upload retry parts]
    F --> J[Split and parallel parts]
```
