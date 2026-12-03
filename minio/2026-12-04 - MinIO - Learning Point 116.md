---
title: "2026-12-04 - MinIO - Learning Point 116"
tags:
  - learning
  - minio
created: 2026-12-04
---

# The Cost Surface of Object Storage: Requests, Egress, and the Bill You Did Not Expect

## English

Object storage looks cheap per gigabyte, but the bill is rarely just about gigabytes. Three separate meters run at once: storage (how many bytes you keep), requests (how many API calls you make), and egress (how many bytes leave the cluster). On a self-hosted MinIO cluster the first two are your own hardware and your own CPU, but the shape of the cost is the same, and understanding it changes how you design applications.

Storage cost is the easy one: bytes times time. MinIO's erasure coding means the raw bytes on disk are more than the logical bytes you stored — with parity, a 1 TB dataset might occupy 1.5 TB of drives. That overhead is the price of durability, and it is invisible at the API level but very visible when you buy disks. Versioning multiplies this: every overwrite keeps the old version unless a lifecycle rule expires it, so a bucket that looks like 100 GB of current data might hold 400 GB of history.

The request meter is the one that surprises people. A single `GET` of a large object is one request; a million `HEAD` calls to check whether objects exist is a million requests. Listing is especially expensive because each `ListObjectsV2` page returns up to 1000 keys, so a bucket with ten million objects needs ten thousand list calls to enumerate. Applications that poll a bucket every second, or that do a HEAD before every GET "just to be safe", burn through CPU and connection slots on the server without moving any useful data. The fix is usually to cache listings, to use notifications instead of polling, and to trust that a GET will return 404 if the object is missing rather than pre-checking with HEAD.

The egress meter matters most in cloud S3, where bytes leaving the region are billed, but it matters in self-hosted MinIO too because egress consumes network bandwidth and CPU for TLS. If your application and your MinIO cluster are in different data centres, every object read pays a network cost. Co-locating them, or using a caching layer in front, is often the single biggest saving. Compression helps too: if you store gzipped JSON instead of raw JSON, you pay for fewer bytes on disk and fewer bytes on the wire, at the cost of CPU on both ends.

The practical lesson is to think of object storage as metered on three axes, not one. Design for few, large requests rather than many small ones. Avoid chatty patterns like HEAD-before-GET or per-object existence checks. Put lifecycle rules on versioned buckets so history does not grow forever. And measure — MinIO exposes per-bucket metrics precisely so you can see which bucket is generating the requests, not just which one is using the disk.

## 中文

對象存儲每 GB 看起來很便宜，但帳單很少只關乎 GB 數。三個獨立的計量錶同時運行：儲存（你保留多少位元組）、請求（你發出多少次 API 呼叫）和出口流量（多少位元組離開叢集）。在自架的 MinIO 叢集上，頭兩項是你自己的硬件和你自己的 CPU，但成本的形狀是一樣的，理解它會改變你設計應用程式的方式。

儲存成本最簡單：位元組乘以時間。MinIO 的糾刪碼意味著磁碟上的原始位元組多於你儲存的邏輯位元組——有校驗位的情況下，1 TB 的數據集可能佔用 1.5 TB 的磁碟。這個開銷是耐用性的代價，在 API 層面看不見，但當你買磁碟時非常明顯。版本控制會把它倍增：每次覆寫都保留舊版本，除非生命週期規則令它過期，所以一個看起來只有 100 GB 當前數據的 bucket，可能藏著 400 GB 的歷史。

請求計量錶才是最令人意外的。一次大型對象的 `GET` 是一個請求；一百萬次檢查對象是否存在的 `HEAD` 呼叫就是一百萬個請求。列出尤其昂貴，因為每次 `ListObjectsV2` 分頁最多返回 1000 個 key，所以一個有一千萬個對象的 bucket 需要一萬次列出呼叫才能枚舉完。每秒輪詢 bucket 的應用程式，或者在每次 GET 之前「穩妥起見」先做一次 HEAD 的應用程式，會在伺服器上耗盡 CPU 和連線槽位，卻沒有搬運任何有用的數據。修正方法通常是快取列表、用通知代替輪詢，並信任 GET 在對象不存在時會返回 404，而不是先用 HEAD 預檢。

出口流量計量錶在雲端 S3 中最重要，離開區域的位元組會被計費，但在自架 MinIO 中也很重要，因為出口流量消耗網絡頻寬和 TLS 的 CPU。如果你的應用程式和 MinIO 叢集位於不同數據中心，每次讀取對象都要付網絡成本。把它們放在一起，或者在前面加一層快取，往往是最顯著的節省。壓縮也有幫助：如果你儲存 gzip 過的 JSON 而不是原始 JSON，你在磁碟和網絡上都付更少的位元組，代價是兩端的 CPU。

實用的教訓是把對象存儲想成在三個軸上計量，而不是一個。設計時追求少量的大請求，而非大量的小請求。避免 HEAD-before-GET 或逐對象存在性檢查這類閒聊式模式。在版本化的 bucket 上設定生命週期規則，令歷史不會無限增長。並且要量度——MinIO 正是為此提供逐 bucket 的指標，讓你能看到哪個 bucket 在產生請求，而不只是哪個在用磁碟。

## Key Takeaway

Object storage is metered on storage, requests, and egress simultaneously, so designs that minimize request count and avoid chatty HEAD/list patterns often save more than designs that minimize bytes.

## Related Concepts
- Request cost
- Lifecycle rules for versions

## Diagram
```mermaid
flowchart TD
    A[Object Storage Bill] --> B[Storage Meter]
    A --> C[Request Meter]
    A --> D[Egress Meter]
    B --> E[Raw Bytes With Parity Plus Versions]
    C --> F[API Calls Like GET HEAD LIST]
    D --> G[Bytes Leaving The Cluster]
    F --> H[Cache Listings Use Notifications Avoid HEAD Polling]
```
