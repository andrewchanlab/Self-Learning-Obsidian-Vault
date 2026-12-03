---
title: "2026-12-02 - MinIO - Learning Point 110"
tags:
  - learning
  - minio
created: 2026-12-02
---

# Reading the Write Path Backwards: What a Successful PUT Actually Guarantees

## English

When a client sends a PUT and receives `200 OK`, it is tempting to assume the bytes are safely on disk forever. They are not — at least not in the way a filesystem `fsync` would suggest. What the `200 OK` actually means is narrower and more precise: the object's data and metadata have been accepted by the erasure-coded write quorum, meaning enough shards have acknowledged the write to satisfy the parity requirement, and the object is now visible and readable through the S3 API. Whether those bytes have reached the physical platter or flash cell depends on the operating system's page cache, the drive's write cache, and MinIO's own flushing behaviour. This is not a flaw; it is the standard contract of object storage, and understanding it tells you what you can and cannot rely on.

The write path is a pipeline, and each stage has its own failure mode. The client opens a connection and sends headers plus body. MinIO's handler parses the request, checks the signature, evaluates policy, and resolves the target bucket and object. The body is streamed into a hashing and erasure-coding stage: it is split into data and parity shards, checksummed, and written to the drives in the erasure set. Only when enough shards have acknowledged does the handler commit the metadata record and return success. If a drive is slow or a node is down, the write can still succeed as long as quorum is met — that is the whole point of parity. If too many shards fail, the PUT returns an error, and the client must retry.

This is why the `Content-MD5` header and the newer checksum headers matter. They let the server verify that what arrived is what the client intended to send, before it is committed. A corrupted body that passes the signature check but fails the checksum will be rejected, and the client learns immediately rather than discovering silent corruption weeks later during a read. Similarly, the ETag returned in the response is a fingerprint of the stored object — for a simple PUT it is typically the MD5 of the body, for a multipart upload it is a digest of the part digests. Comparing the ETag you expected with the one you got is a cheap end-to-end integrity check.

The subtle part is what happens after the `200 OK`. MinIO may still be flushing data from the page cache to durable media, and a power loss in that window can lose recent writes even though the client was told they succeeded. This is why serious deployments use UPSes, why drives with power-loss protection (capacitors that flush the write cache) are preferred, and why the erasure-coding layout matters: even if one drive loses its most recent writes, the parity shards on other drives can reconstruct them, provided those other drives actually persisted. The durability guarantee is a statistical one built from redundancy, not an absolute one built from a single fsync.

For application developers, the practical rules follow. Do not treat `200 OK` as proof that data has survived a data-centre fire — that is what replication and backups are for. Do verify checksums and ETags when integrity matters. Do handle retries idempotently, because a network timeout after the server committed the object means the client does not know whether the write happened. And do remember that the write path is where most performance problems live: a slow disk, a saturated network link, or an undersized erasure set will show up as slow PUTs long before it shows up as slow GETs, because writes have to touch every shard while reads only need a quorum. Reading the write path backwards — from the response code to the bytes — is how you learn what your storage actually promises.

## 中文

當客戶端發一個 PUT 然後收到 `200 OK`，好容易會假設啲 bytes 已經安全咁永遠喺磁碟上。其實唔係——至少唔係檔案系統 `fsync` 所暗示嗰種程度。`200 OK` 真正代表嘅意思窄得多、亦精確得多：對象嘅數據同 metadata 已經被糾刪碼寫入 quorum 接受，即係有足夠多嘅 shard 確認咗寫入以滿足 parity 要求，而個對象而家可以透過 S3 API 睇到同讀到。啲 bytes 有冇真正到達實體碟片或者 flash cell，就取決於作業系統嘅 page cache、磁碟嘅 write cache，同埋 MinIO 自己嘅 flush 行為。呢個唔係缺陷；呢個係對象存儲嘅標準合約，而明白佢就話你知乜嘢可以依賴、乜嘢唔可以。

寫入路徑係一條管道，每個階段都有自己嘅失敗模式。客戶端開一條連線，送 headers 加 body。MinIO 嘅 handler 解析請求、檢查簽名、評估政策、解析目標 bucket 同對象。Body 會被串流送入雜湊同糾刪碼階段：被切成 data shard 同 parity shard、計 checksum、寫入 erasure set 裡面嘅磁碟。只有當足夠多嘅 shard 確認之後，handler 才提交 metadata 記錄並返回成功。如果一個磁碟慢或者一個節點死咗，只要滿足 quorum，寫入仍然可以成功——呢個正正就係 parity 嘅意義。如果太多 shard 失敗，PUT 就返回錯誤，客戶端必須重試。

呢個就係點解 `Content-MD5` header 同較新嘅 checksum header 咁重要。佢哋俾伺服器喺提交之前核實收到嘅嘢就係客戶端打算送嘅嘢。一個通過簽名檢查但過唔到 checksum 嘅損壞 body 會被拒絕，客戶端即刻知道，而唔係幾星期後讀取時才發現無聲損壞。同樣，回應裡面嘅 ETag 係已儲存對象嘅指紋——對於簡單 PUT 通常係 body 嘅 MD5，對於 multipart upload 就係各 part digest 嘅 digest。將你預期嘅 ETag 同收到嘅比對，係一個便宜嘅端到端完整性檢查。

微妙嘅地方係 `200 OK` 之後發生咩事。MinIO 可能仲喺將數據由 page cache flush 到持久媒體，而喺嗰個窗口斷電可以失去最近嘅寫入，即使客戶端已經被告知成功。呢個就係點解認真嘅部署會用 UPS、點解會偏好有斷電保護（用電容 flush write cache）嘅磁碟，以及點解糾刪碼佈局咁重要：即使一個磁碟失去佢最近嘅寫入，其他磁碟上嘅 parity shard 都可以重建佢哋，前提係嗰啲其他磁碟真係持久化咗。持久性保證係一個由冗餘建立嘅統計保證，而唔係由單一 fsync 建立嘅絕對保證。

對於應用開發者，實用規則就係咁樣。唔好將 `200 OK` 當成數據捱過咗數據中心火災嘅證明——嗰個係 replication 同 backup 嘅工作。當完整性重要時，要核實 checksum 同 ETag。要以冪等方式處理重試，因為伺服器提交咗對象之後嘅網絡超時，代表客戶端唔知寫入有冇發生。仲要記住寫入路徑係大部分效能問題所在：一個慢磁碟、一條飽和嘅網絡鏈路、或者一個太細嘅 erasure set，會喺慢 GET 之前好耐就以慢 PUT 形式出現，因為寫入要掂每一個 shard，而讀取只需要一個 quorum。由回應碼倒推返去 bytes 咁讀寫入路徑，就係你了解你嘅存儲真正承諾咗啲咩嘅方法。

## Key Takeaway

A 200 OK means the write quorum accepted the object and it is now readable — not that every byte has reached durable media.

## Related Concepts
- Write Quorum
- ETag and Checksums

## Diagram
```mermaid
flowchart TD
    A[Client sends PUT] --> B[Handler parses and checks signature]
    B --> C[Body streamed to hash and erasure coding]
    C --> D[Data and parity shards written to drives]
    D --> E{Quorum acknowledged}
    E -->|yes| F[Metadata committed and 200 OK returned]
    E -->|no| G[Error returned client must retry]
    F --> H[Object visible and readable via S3 API]
```
