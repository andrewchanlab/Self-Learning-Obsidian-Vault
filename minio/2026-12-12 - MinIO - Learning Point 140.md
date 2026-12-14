---
title: "2026-12-12 - MinIO - Learning Point 140"
tags:
  - learning
  - minio
created: 2026-12-12
---

# Tuning the Connection: HTTP Keep-Alive, Concurrency, and the Client Side of Throughput

## English

People tune MinIO by adding drives and then wonder why a single client still gets 200 MB/s on a cluster that should do gigabytes. The answer is almost always on the client side, and it comes down to three settings that interact: connection reuse, concurrency, and the size of each request. Object storage is an HTTP service, and HTTP over TLS has a fixed cost per connection — a TCP handshake, a TLS handshake with key exchange and certificate verification, and then the actual request. For a 4 KB object, the handshake can dominate; for a 4 GB object, it is noise. That is why 'throughput' is not one number but a curve that depends on object size.

Keep-alive is the first lever. An HTTP client that opens a fresh TCP connection for every PUT pays the handshake every time, and worse, it burns server-side file descriptors and TLS CPU. Most SDKs pool connections by default, but pool settings are often too small: a pool of 10 connections caps you at 10 concurrent requests no matter how many threads you spawn. When you see 'the cluster is idle but my job is slow,' check the connection pool before you check the cluster. Raising the pool size and the max-connections-per-host setting is usually the single biggest win available.

Concurrency is the second lever, and it has a sweet spot. Too few parallel requests and you cannot saturate the network; too many and you spend your time in lock contention, TLS overhead, and retry storms. A useful rule of thumb is to start with a concurrency roughly equal to the number of drives in the erasure set times a small factor, measure, and adjust. Crucially, concurrency should be bounded by a semaphore in your application, not left to an unbounded thread pool — otherwise a slow cluster causes your client to spawn thousands of threads and die of its own enthusiasm.

The third lever is request size. Small objects are dominated by per-request overhead; batching them into larger objects (or using a format like Parquet or a tar archive for archival data) can improve throughput by an order of magnitude. Large objects are dominated by streaming, where the win comes from not seeking and from using multipart upload with parts large enough to amortise per-part overhead — typically 16 MB to 64 MB, not the 5 MB minimum. The multipart part size is a tuning parameter, not a constant.

Put together, the mental model is: throughput = (connections in flight) × (bytes per request) ÷ (latency per request), with the caveat that latency itself grows when you overload the server. Measure each of the three terms separately — a simple timing harness against a test bucket will tell you whether you are connection-bound, concurrency-bound, or size-bound. The cluster is rarely the mystery; the client usually is.

## 中文

人們靠加硬碟來調校 MinIO，然後納悶為什麼單一客戶端在一個本該跑出 GB 級頻寬的叢集上仍然只有 200 MB/s。答案幾乎總是在客戶端，而且歸結為三個互相作用的設定：連線重用、並發度，以及每個請求的大小。對象存儲是一個 HTTP 服務，而 HTTPS 每個連線都有固定成本——TCP 握手、含金鑰交換與憑證驗證的 TLS 握手，然後才是真正的請求。對一個 4 KB 的對象，握手可能佔了大半；對一個 4 GB 的對象，它是雜訊。這就是為什麼「吞吐量」不是一個數字，而是一條取決於對象大小的曲線。

Keep-alive 是第一根槓桿。每次 PUT 都開一條新 TCP 連線的客戶端，每次都要付握手成本，更糟的是，它消耗伺服器的檔案描述符與 TLS CPU。多數 SDK 預設會連線池化，但池的設定往往太小：一個 10 條連線的池，不管你開多少執行緒，都把你上限鎖在 10 個並發請求。當你看到「叢集閒著，但我的任務很慢」，先檢查連線池，再檢查叢集。調高池大小與每主機最大連線數，通常是目前最大的一筆收益。

並發度是第二根槓桿，而且它有甜蜜點。平行請求太少，你餵不飽網路；太多，你把時間花在鎖競爭、TLS 開銷與重試風暴上。一個有用的經驗法則是：起始並發度大約等於糾刪集裡的硬碟數乘一個小係數，量測，再調整。關鍵是，並發度應該由你應用程式裡的號誌（semaphore）限制，而不是丟給無界的執行緒池——否則一個慢叢集會讓你的客戶端生出數千條執行緒，然後死於自己的熱情。

第三根槓桿是請求大小。小對象被每請求開銷主導；把它們批次成較大的對象（或對歸檔資料使用 Parquet 之類的格式或 tar 封存）可以把吞吐量提升一個數量級。大對象被串流主導，收益來自不隨機尋址，以及使用分段上傳、分段大到足以攤薄每段開銷——通常是 16 MB 到 64 MB，而不是 5 MB 的下限。分段大小是調校參數，不是常數。

合起來，心智模型是：吞吐量 =（飛行中的連線數）×（每請求位元組數）÷（每請求延遲），但要注意延遲本身會在你壓垮伺服器時變大。分別量測這三項——一個對測試 bucket 跑的簡單計時腳本就會告訴你，你是被連線綁住、被並發綁住，還是被大小綁住。叢集很少是謎團；客戶端通常才是。

## Key Takeaway

Throughput is a client-side equation of connections times request size divided by latency — measure all three before blaming the cluster.

## Related Concepts
- The Cost of a HEAD
- Multipart Upload

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Connection Pool]
    B --> C[TCP TLS Handshake]
    C --> D[HTTP Request]
    D --> E[Server Work]
    E --> F[Response]
    F --> G[Keep Alive Reuse]
    G --> B
    B --> H[Concurrency Limit]
    H --> D
```
