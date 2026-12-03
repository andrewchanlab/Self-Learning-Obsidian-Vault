---
title: "2026-11-29 - MinIO - Learning Point 99"
tags:
  - learning
  - minio
created: 2026-11-29
---

# Bandwidth Throttling and the Bucket as a Rate-Limit Boundary

## English

MinIO lets you attach a bandwidth limit to a bucket, so that every read and write that touches that bucket is metered against a shared budget. This is not a network-level traffic shaper bolted on by the OS; it is enforced inside the server process, which means it applies uniformly whether the client is `mc`, a Python SDK, or a browser doing a presigned GET. The mental model is a token bucket: the server hands out tokens at a configured rate, each request consumes tokens proportional to its payload, and when the bucket is empty the request waits. Because the limit is expressed per bucket, one noisy tenant cannot starve the others — a backup job streaming terabytes into `backups/` can be capped at, say, 200 MiB/s while an interactive application writing small objects into `app-data/` stays snappy.

The important subtlety is where the throttle sits in the request lifecycle. For a PUT, bytes arrive over the socket and are consumed by the erasure-coding pipeline; the limiter gates how fast the reader drains the socket, which in turn applies TCP backpressure to the client. The client does not get an error — it simply sees a slower upload. For a GET, the limiter gates how fast the response body is written back. This means a throttled transfer is not a failed transfer, and clients with aggressive timeouts may interpret slowness as failure. If you set a limit too low relative to a client's socket timeout, uploads will die with timeouts that look like network faults but are actually policy.

Throttling is often confused with two neighbours: QoS at the switch, and per-connection limits at the reverse proxy. Switch-level shaping is blind to which bucket a flow belongs to, because the flow is just TCP between two IPs. Proxy-level limits are blind to the S3 semantics and typically cap concurrent connections rather than bytes. MinIO's bucket throttle is the only one of the three that knows the request is a `GET /bucket/key` and can therefore be scoped by tenant, by workload, or by cost centre. That is why it is the right tool when the real question is 'how do I stop one team's backup from saturating the cluster?' rather than 'how do I stop one IP from flooding me?'.

Operationally, throttling is a policy you tune, not a switch you flip. Start by measuring the natural rate of each workload with `mc admin trace` or the Prometheus metrics for bytes in and out per bucket, then set the limit above the workload's normal peak so you are only capping the pathological case. Watch for the failure mode where two buckets share a physical NIC and each is individually within its limit but together they saturate the link — the per-bucket limit does not know about the shared pipe. And remember that throttling does not reduce total bytes; it stretches them over time, which changes the shape of your backup window. A 4-hour backup at full speed becomes an 8-hour backup at half speed, and the window may no longer fit.

Finally, throttling interacts with retries in a way worth internalising. A client that times out mid-upload and retries from scratch will, under a tight throttle, repeatedly fail and never make progress — a livelock. Multipart upload is the mitigation: each part is a bounded unit, and a retry only re-sends one part. If you are going to throttle aggressively, make sure the workloads on the throttled bucket use multipart with part sizes small enough that a single part completes well within the client timeout. The throttle and the part size are, in practice, tuned together.

## 中文

MinIO 可以為 bucket 設定頻寬上限，令每一個讀寫該 bucket 的請求都要在同一個共享預算下計量。這不是作業系統層面外加的流量整形；它是在伺服器行程內部執行的，所以無論客戶端是 `mc`、Python SDK，還是瀏覽器發出 presigned GET，限制都一致適用。心智模型是令牌桶（token bucket）：伺服器以設定的速率派發令牌，每個請求按載荷大小消耗令牌，令牌耗盡時請求就要等待。因為限制是按 bucket 表達的，一個吵鬧的租戶無法餓死其他租戶——一個把 TB 級資料灌進 `backups/` 的備份工作可以封頂在比如 200 MiB/s，而另一個寫入細小物件到 `app-data/` 的互動式應用仍然爽快。

關鍵微妙之處在於節流器在請求生命週期中的位置。對於 PUT，位元組經 socket 到達並被糾刪碼管線消費；限流器控制讀取器排空 socket 的速度，從而對客戶端施加 TCP 背壓。客戶端不會收到錯誤——它只是看到上傳變慢。對於 GET，限流器控制回應主體寫回的速度。這意味著被節流的傳輸不是失敗的傳輸，而帶有激進逾時設定的客戶端可能把緩慢解讀為失敗。如果你把限制設得太低，相對於客戶端的 socket 逾時，上傳會因逾時而死，看起來像網路故障，實際上是策略。

節流常與兩個鄰居混淆：交換機上的 QoS，以及反向代理上的每連線限制。交換機層面的整形對流量屬於哪個 bucket 一無所知，因為流量只是兩個 IP 之間的 TCP。代理層面的限制對 S3 語義一無所知，通常封頂的是並發連線而非位元組。MinIO 的 bucket 節流是三種之中唯一知道請求是 `GET /bucket/key` 的，因此可以按租戶、按工作負載、或按成本中心來界定範圍。這就是為什麼當真正的問題是「如何阻止一個團隊的備份飽和整個叢集」而不是「如何阻止一個 IP 淹沒我」時，它是正確的工具。

在運維上，節流是你調校的策略，而不是你撥動的開關。先用 `mc admin trace` 或 Prometheus 的每 bucket 入出位元組指標量度每個工作負載的自然速率，然後把限制設在該工作負載正常峰值之上，這樣你只封頂病態情況。留意一種失敗模式：兩個 bucket 共用一張實體網絡卡，各自都在自己的限制之內，但合起來飽和了鏈路——每 bucket 的限制不知道共享管道。還要記住節流不減少總位元組；它把位元組拉長在時間上，這改變了備份視窗的形狀。全速 4 小時的備份在半速下變成 8 小時，視窗可能不再裝得下。

最後，節流與重試的互動值得內化。一個在上傳中途逾時並從頭重試的客戶端，在嚴格節流下會反覆失敗、永不前進——一種活鎖（livelock）。分段上傳是緩解方法：每一段是有界的單位，重試只重發一段。如果你打算激進節流，確保被節流 bucket 上的工作負載使用分段上傳，且分段大小足夠小，使單段能在客戶端逾時之內完成。節流和分段大小，在實踐中是一起調校的。

## Key Takeaway

Bucket-level bandwidth throttling is enforced inside the server, so it is the only rate limit that knows which bucket a request belongs to — tune it above normal peaks and pair it with multipart so retries do not livelock.

## Related Concepts
- Token bucket rate limiting
- TCP backpressure

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B[Bucket Rate Limiter]
    B --> C{Tokens Available}
    C -->|yes| D[Consume Tokens]
    C -->|no| E[Wait For Tokens]
    E --> B
    D --> F[PUT or GET Path]
    F --> G[Socket Backpressure]
    G --> H[Slower Transfer No Error]
```
