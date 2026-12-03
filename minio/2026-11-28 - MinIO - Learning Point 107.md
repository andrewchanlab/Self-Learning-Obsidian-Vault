---
title: "2026-11-28 - MinIO - Learning Point 107"
tags:
  - learning
  - minio
created: 2026-11-28
---

# The Bucket as a Unit of Observability: Per-Bucket Metrics and Cost Attribution

## English

MinIO exposes cluster-wide metrics, but the bucket is often the most useful aggregation boundary for understanding who is doing what. Because every request carries a bucket name, the server can label metrics and audit events by bucket, and you can use that to answer questions like "which team's bucket is driving egress?" or "which bucket is generating the most 4xx errors?" This is not just curiosity: in a multi-tenant deployment, per-bucket attribution is how you charge back storage and bandwidth costs, and how you spot a runaway workload before it saturates the cluster.

On the metrics side, MinIO's Prometheus endpoint exposes request counters and latency histograms, and many of these can be filtered by bucket when you query them. The exact label set depends on your version, so check the metrics documentation rather than assuming a label exists. What you can rely on is that the S3 API surface is uniform: every operation has a bucket in its path or headers, so any observability system that sits in front of or beside MinIO can derive per-bucket numbers. A reverse proxy access log, for example, gives you bytes in, bytes out, status code, and bucket name for every request, which is often enough to build a chargeback report without touching MinIO's internals.

Storage usage is a different story. The data-usage endpoints report how many bytes and objects a bucket holds, and these numbers come from a background scanner rather than being computed on every request. That means they are approximate and lag behind reality, especially right after a large upload or delete. If you need exact numbers for billing, you should reconcile the scanner's output with your own accounting of what you wrote, or run a periodic inventory job that lists objects and sums their sizes. The scanner is good for capacity planning and trend analysis; it is not a billing-grade meter.

Cost attribution also has to account for replication and lifecycle traffic that does not appear as client requests. If a bucket is replicated to another site, the bytes leaving the cluster are real egress even though no client asked for them. Similarly, lifecycle transitions to a remote tier generate reads and writes that show up as server-side activity. A naive per-bucket report built only from client requests will undercount these. The fix is to include replication and tiering metrics in your model, or to tag buckets by owner and accept that the numbers are directional rather than exact.

Finally, remember that the bucket is a policy boundary as well as an observability boundary. If two teams share a bucket, you lose the ability to attribute usage cleanly, and you also lose the ability to apply different lifecycle rules or quotas per team. The operational advice is simple: one bucket per workload or per team, with a naming convention that encodes the owner. That convention costs nothing at creation time and pays for itself the first time you have to explain an unexpected bill or investigate a spike in errors.

## 中文

MinIO 暴露叢集級指標，但桶往往是最有用的聚合邊界，用來理解誰在做什麼。因為每個請求都帶有桶名，伺服器可以按桶標記指標和審計事件，你可以藉此回答「哪個團隊的桶在推動出口流量？」或「哪個桶產生了最多 4xx 錯誤？」這不只是好奇：在多租戶部署中，按桶歸因是儲存和頻寬成本分攤的依據，也是在某個工作負載飽和叢集之前發現它的方法。

在指標方面，MinIO 的 Prometheus 端點暴露請求計數器和延遲直方圖，其中許多在查詢時可按桶過濾。具體標籤集取決於你的版本，所以請查閱指標文件，而不要假設某個標籤存在。你可以依賴的是 S3 API 介面的一致性：每個操作的路徑或標頭中都有桶，因此任何位於 MinIO 前面或旁邊的可觀測性系統都能推匯出按桶的數字。例如，反向代理的訪問日誌為每個請求提供入位元組、出位元組、狀態碼和桶名，這通常足以構建成本分攤報告，而無需觸及 MinIO 內部。

儲存用量則是另一回事。資料用量端點報告桶持有多少位元組和物件，這些數字來自後臺掃描器，而非在每個請求時計算。這意味著它們是近似值，且落後於現實，尤其是在大量上傳或刪除之後。如果你需要計費級的精確數字，應將掃描器輸出與你自己對寫入內容的記錄對賬，或執行定期清單任務列出物件並匯總大小。掃描器適合容量規劃和趨勢分析，但不是計費級計量器。

成本歸因還必須考慮不出現在客戶端請求中的複製和生命週期流量。如果一個桶被複製到另一個站點，離開叢集的位元組是實實在在的出口流量，即使沒有客戶端要求。同樣，向遠端層的生命週期轉換會產生讀寫，表現為伺服器端活動。僅基於客戶端請求的簡單按桶報告會低估這些。解決辦法是把複製和分層指標納入模型，或按所有者標記桶並接受數字是指向性的而非精確的。

最後，記住桶既是可觀測性邊界也是策略邊界。如果兩個團隊共享一個桶，你既失去了乾淨歸因使用量的能力，也失去了按團隊應用不同生命週期規則或配額的能力。運維建議很簡單：每個工作負載或每個團隊一個桶，用命名約定編碼所有者。這個約定在建立時零成本，卻在你第一次需要解釋意外賬單或調查錯誤激增時回本。

## Key Takeaway

Attribute usage per bucket from the start, but treat scanner-derived numbers as approximate and include replication and tiering traffic in any cost model.

## Related Concepts
- The Bucket as a Unit of Billing and Blame: Why Aggregation Boundaries Matter
- Reading the Bucket Usage and Data-Usage Endpoints: What MinIO Knows About Your Storage

## Diagram
```mermaid
flowchart TD
    A[Every S3 request] --> B[Bucket name in path or headers]
    B --> C[Prometheus metrics]
    B --> D[Reverse proxy access logs]
    B --> E[Audit events]
    C --> F[Per bucket request counters and latency]
    D --> F
    E --> F
    F --> G[Cost attribution and chargeback]
    F --> H[Spot runaway workloads]
```
