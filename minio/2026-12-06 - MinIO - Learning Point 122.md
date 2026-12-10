---
title: "2026-12-06 - MinIO - Learning Point 122"
tags:
  - learning
  - minio
created: 2026-12-06
---

# Reading the Object Store from Outside: What S3 Access Logs and Metrics Do and Do Not Tell You

## English

When something goes wrong in an object store, the first instinct is to look at the server's own logs. But MinIO, like S3, is designed to be observed from two very different vantage points: the server's internal metrics and audit trail, and the external record of what clients actually asked for. Understanding which one answers which question is the difference between a five-minute diagnosis and a day of guessing.

The server-side view is aggregate. Metrics endpoints expose counters like request rate, error rate by status code, bytes in and out, and per-bucket usage. These tell you that something is wrong and roughly where, but they cannot tell you which key was requested by which client at what time. Audit logs fill some of that gap by recording individual API calls with identity and parameters, but audit logs are typically sampled or written to a separate sink, and they are not the same as an access log. The distinction matters: metrics answer 'is the cluster healthy?', audit answers 'who did what?', and neither answers 'which specific GET took 4 seconds?' unless you have request tracing.

The client-side view is the one most teams neglect. If your application logs the request ID returned by MinIO (the x-amz-request-id response header), you can correlate an application error to a server-side event. Without that ID, you are reduced to matching timestamps across two systems with different clocks, which is exactly the kind of debugging that produces false conclusions. A cheap, high-value practice is to log the request ID on every failed S3 call, alongside the key, the operation, and the HTTP status. That single line turns 'it was slow yesterday' into 'this specific PUT to this key at this time returned 503, and here is the server's view of it'.

A second neglected signal is client-side timing. The server measures how long it took to serve a request once it arrived; the client measures how long it took from 'I called putObject' to 'I got a response'. The gap between those two numbers is network, DNS, TLS handshake, retries, and proxy queueing — all invisible to server metrics. If your p99 latency is bad but the server's p99 is fine, the problem is almost certainly in the path between client and server, not in MinIO itself. Instrumenting both sides and comparing them is the only reliable way to localize the problem.

Finally, beware of the metrics that look reassuring but are not. A low error rate can coexist with a high retry rate, because retries that eventually succeed are not errors. A bucket with stable object count can still be growing in bytes, because overwrites and versioning change size without changing count. A cluster with healthy drives can still be slow, because the bottleneck is the network or the metadata layer. The habit worth building is to always ask 'what would this metric look like if the problem were X?' before trusting a green dashboard. Observability is not the presence of graphs; it is the ability to rule things out.

## 中文

當對象存儲出問題時，第一反應是看伺服器自己的日誌。但 MinIO 和 S3 一樣，被設計成要從兩個非常不同的視角來觀察：伺服器內部的指標與審計軌跡，以及客戶端實際請求的外部記錄。理解哪一個能回答哪一個問題，就是五分鐘診斷和猜一整天之間的差別。

伺服器端的視角是聚合的。指標端點暴露請求速率、依狀態碼分類的錯誤率、進出位元組數、每 bucket 用量等計數器。這些告訴你「有東西壞了」以及大致在哪裡，但無法告訴你「哪個 key 在什麼時間被哪個客戶端請求」。審計日誌補上部分缺口，記錄帶有身分和參數的個別 API 呼叫，但審計日誌通常會抽樣或寫到獨立的目的地，而且它和存取日誌不是同一回事。這個區別很重要：指標回答「叢集健康嗎？」，審計回答「誰做了什麼？」，而兩者都無法回答「哪一個具體的 GET 花了 4 秒」，除非你有請求追蹤。

客戶端視角是多數團隊忽略的那一個。如果你的應用記錄 MinIO 回傳的請求 ID（x-amz-request-id 回應標頭），你就能把應用錯誤關聯到伺服器端事件。沒有那個 ID，你就只能拿兩個時鐘不同的系統去比對時間戳，而這正是會產生錯誤結論的那種除錯。一個便宜、高價值的做法是：在每個失敗的 S3 呼叫上記錄請求 ID，連同 key、操作和 HTTP 狀態。那一行就把「昨天很慢」變成「這個 key 在這個時候的這個 PUT 回傳 503，而這是伺服器端的視角」。

第二個被忽略的訊號是客戶端計時。伺服器量的是請求抵達後服務它花了多久；客戶端量的是從「我呼叫 putObject」到「我拿到回應」花了多久。兩個數字之間的差距是網路、DNS、TLS 握手、重試和代理排隊——全都對伺服器指標不可見。如果你的 p99 延遲很差但伺服器的 p99 很好，問題幾乎肯定在客戶端與伺服器之間的路徑上，而不是 MinIO 本身。兩邊都加裝度量並比較，是定位問題唯一可靠的方法。

最後，小心那些看起來令人安心但其實不然的指標。低錯誤率可以和高中重試率並存，因為最終成功的重試不算錯誤。對象數量穩定的 bucket 仍可能在位元組上增長，因為覆寫和版本控制會改變大小卻不改變數量。硬碟健康的叢集仍可能很慢，因為瓶頸在網路或元數據層。值得養成的習慣是：在相信一個綠色儀表板之前，先問「如果問題是 X，這個指標會長什麼樣？」可觀測性不是有圖表，而是有能力排除可能性。

## Key Takeaway

Server metrics tell you whether the cluster is healthy, audit logs tell you who did what, and only client-side logging of the x-amz-request-id plus client-side timing can tell you why one specific request was slow or failed.

## Related Concepts
- Metrics, Audit Logs, and Health Endpoints
- Debugging Slow or Failing Requests

## Diagram
```mermaid
flowchart TD
    A[Problem in object store] --> B[Server side view]
    A --> C[Client side view]
    B --> D[Metrics aggregate health]
    B --> E[Audit who did what]
    D --> F[Know something wrong]
    E --> F
    C --> G[Log request ID key status]
    G --> H[Correlate error to server event]
    F --> H
```
