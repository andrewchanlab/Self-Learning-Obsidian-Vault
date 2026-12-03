---
title: "2026-12-02 - MinIO - Learning Point 108"
tags:
  - learning
  - minio
created: 2026-12-02
---

# Object Size Classes: Why a 5 MB File and a 5 TB File Travel Different Roads

## English

MinIO (like S3) does not treat every object the same way internally, and the single most important dividing line is size. Small objects — think a few kilobytes up to a few megabytes — are stored as a single part: the whole body is buffered, erasure-coded into shards, and written to disk in one shot. Large objects are expected to arrive in pieces. The S3 protocol has a hard rule that any single PUT request may carry at most 5 GiB of data, so anything bigger must use multipart upload, where the client splits the object into parts (each part, except the last, must be at least 5 MiB) and uploads them independently. MinIO then stores each part separately and stitches them together with a metadata manifest. The practical consequence is that a 200 GB object is not one contiguous blob on disk — it is thousands of part files plus a small index that says how to reassemble them.

This matters because the cost profile flips depending on which class you are in. For tiny objects, the dominant cost is not the bytes but the per-object overhead: metadata records, inode-like bookkeeping, checksums, and one filesystem operation per object. Uploading a million 1 KB files can be far slower and heavier than uploading one 1 GB file, because you pay a fixed tax a million times. For huge objects, the dominant cost is throughput and the risk of a failed transfer: a single 5 TB PUT that dies at 99% wastes everything, which is exactly why multipart exists — you only re-send the failed part, not the whole object.

Multipart upload also gives you parallelism. A well-behaved client opens several connections and uploads parts concurrently, so a single large object can saturate more of the network and more drives than a single stream ever could. This is why tools like `mc cp` and the AWS SDKs tune their part size and concurrency: too-small parts mean excessive per-part overhead and manifest bloat; too-large parts mean less parallelism and more wasted work on retry. A common heuristic is to pick a part size such that you end up with a few thousand parts at most.

There is also a subtle interaction with erasure coding and healing. Because each part is erasure-coded independently across the drive set, a corrupt or missing shard only affects one part, and the healer can reconstruct that part without touching the rest of the object. But it also means that reading a huge object requires reading many part manifests and fetching many shards in the right order — the read path is a small assembly job, not a single seek. Understanding this helps you predict why huge objects sometimes read slower at the tail, and why listing a bucket full of multipart-uploaded objects still returns one logical entry per object.

Finally, remember the abandoned-upload problem: if a multipart upload is started and never completed, the uploaded parts sit on disk consuming space until something cleans them up. That is why lifecycle rules can target incomplete multipart uploads specifically. The mental model to keep: object storage is not a filesystem, and size class determines whether you are paying for bytes, for operations, or for coordination.

## 中文

MinIO（同 S3 一樣）內部並唔會用同一種方式處理每一個對象，而最重要嘅分界線就係大小。細對象——例如幾 KB 到幾 MB——會以單一 part 儲存：整個 body 被緩衝、糾刪碼成 shard，然後一次過寫落磁碟。大對象就預期會分件到達。S3 協議有一條硬性規則：任何單一 PUT 請求最多只可以帶 5 GiB 數據，所以任何更大嘅嘢都必須用 multipart upload，客戶端會將對象切成多個 part（除咗最後一個，每個 part 最少要 5 MiB），然後獨立上傳。MinIO 之後會分開儲存每一個 part，再用一個 metadata manifest 將佢哋縫合埋。實際後果就係：一個 200 GB 嘅對象喺磁碟上唔係一嚿連續嘅 blob——而係幾千個 part 檔案，加一個細細嘅索引話你知點樣重新組裝。

呢點重要，因為成本結構會隨住你身處邊個類別而反轉。對於超細對象，主要成本唔係 bytes，而係每個對象嘅固定開銷：metadata 記錄、類似 inode 嘅簿記、checksum，以及每個對象一次檔案系統操作。上傳一百萬個 1 KB 檔案，可以比上傳一個 1 GB 檔案慢得多、重得多，因為你要繳一百萬次固定稅。對於巨大對象，主要成本係吞吐量同傳輸失敗嘅風險：一個 5 TB 嘅 PUT 喺 99% 死咗就乜都浪費，呢個正正就係 multipart 存在嘅原因——你只需要重送失敗嗰個 part，而唔係整個對象。

Multipart upload 仲俾你並行性。一個寫得好嘅客戶端會開幾條連線同時上傳多個 part，所以單一個大對象可以塞滿更多網絡同更多磁碟，遠勝單一數據流。呢個就係點解 `mc cp` 同 AWS SDK 會調校 part size 同並發度：part 太細意味住每個 part 開銷過多、manifest 膨脹；part 太大就意味住並行度低、重試時浪費更多功夫。一個常見嘅經驗法則係揀一個 part size，令你最終最多只有幾千個 part。

仲有一個同糾刪碼同 healing 嘅微妙互動。因為每個 part 都係獨立咁喺成組磁碟上做糾刪碼，所以一個壞咗或者唔見咗嘅 shard 只會影響一個 part，healer 可以重建嗰個 part 而唔使掂對象其餘部分。但同時亦意味住讀一個巨大對象要讀好多 part manifest，再按正確次序攞好多 shard——讀取路徑係一個小型組裝工作，唔係一次 seek。明白呢點可以幫你預測點解巨大對象有時讀到尾巴會慢啲，以及點解列出一個裝滿 multipart 上傳對象嘅 bucket 時，每個對象仍然只會返回一個邏輯項目。

最後，記住被遺棄上傳嘅問題：如果一個 multipart upload 開始咗但永遠唔完成，已上傳嘅 part 會繼續佔用磁碟空間，直到有嘢清理佢哋。呢個就係點解 lifecycle 規則可以專門針對未完成嘅 multipart upload。要記住嘅心智模型：對象存儲唔係檔案系統，而大小類別決定你係為 bytes、為操作、定係為協調而付費。

## Key Takeaway

Object size decides whether you pay for bytes, for per-object operations, or for coordination — and multipart upload exists precisely because huge objects fail differently from small ones.

## Related Concepts
- Multipart Upload
- Erasure Coding Shards

## Diagram
```mermaid
flowchart TD
    A[Object Arrives] --> B{Size Class}
    B -->|Small| C[Single PUT Buffer]
    B -->|Large| D[Multipart Upload]
    C --> E[Erasure Code Shards]
    E --> F[Write One Shot]
    D --> G[Split Into Parts]
    G --> H[Upload Parts Parallel]
    H --> I[Metadata Manifest]
    F --> J[Stored Object]
    I --> J
```
