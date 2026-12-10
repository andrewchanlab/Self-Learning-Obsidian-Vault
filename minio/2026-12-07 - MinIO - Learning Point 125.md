---
title: "2026-12-07 - MinIO - Learning Point 125"
tags:
  - learning
  - minio
created: 2026-12-07
---

# Reading MinIO's Metrics Without a Monitoring Stack: The Prometheus Text Format and What the Numbers Actually Mean

## English

MinIO exposes a Prometheus-compatible metrics endpoint, and you can read it with nothing more than curl. That is useful in a pinch — on a box where you are not sure what is happening and you do not want to install a whole observability stack. The response is plain text in the Prometheus exposition format: lines of the form metric_name{label="value",...} number, with comment lines starting with #. A few minutes of reading it directly tells you a surprising amount about a cluster's health.

The first thing to understand is that the numbers are cumulative or instantaneous depending on the metric family. Counters (names often ending in _total) only go up; to get a rate you sample twice and divide by the elapsed seconds. Gauges go up and down and represent a current value — free space, number of online drives, in-flight requests. Histograms are the sneaky ones: they come as a set of _bucket lines with a le label, plus _sum and _count, and you have to do arithmetic to get a percentile. A p99 latency is not a number MinIO hands you; it is something you compute from the buckets, and the result is only as precise as the bucket boundaries.

Labels are where the diagnostic power lives. A request counter split by api (GetObject, PutObject, ListObjectsV2) and by status code tells you whether the cluster is serving traffic or failing it. If you see GetObject succeeding but HeadObject spiking, that is a real signal — something is doing existence checks in a loop, which is a classic client bug. If ListObjectsV2 counts are enormous, someone is paginating badly. None of this requires a dashboard; it requires reading the label values and knowing what normal looks like.

Resource metrics are the other half. Disk usage per drive, network bytes in and out, and process-level CPU and memory tell you whether the bottleneck is I/O, network, or the server itself. A useful habit is to compare the sum of drive-level bytes with the number of objects and their average size — if bytes are climbing but object counts are not, you have a few large writers; if object counts climb fast, you have many small objects, which stresses metadata and request throughput rather than raw bandwidth. MinIO also exposes process and Go runtime metrics (goroutines, garbage collection) that are worth glancing at when latency is high but disks look idle.

A word of caution: metrics are a snapshot of what the server thinks, not ground truth about what clients experience. A request that never reaches the server is invisible in these numbers, and a request that is slow because of a proxy or a network path shows up as fast on the server side. Read the metrics alongside client-side observations, not instead of them. And remember that scraping frequently has a cost — a tight interval on a busy cluster adds measurable load, so pick an interval that matches how fast you actually need to react.

## 中文

MinIO 會暴露一個 Prometheus 相容的 metrics 端點，你只要用 curl 就能讀它。這在臨時情況很有用——在一臺你搞不清楚發生什麼事、又不想裝整套可觀測性堆疊的機器上。回應是 Prometheus 曝露格式的純文字：一行行的 metric_name{label="value",...} 數字，註解行則以 # 開頭。直接讀個幾分鐘，就能對叢集健康狀況有出乎意料的理解。

首先要了解的是，數字是累計的還是瞬時的，取決於指標家族。Counter（名稱常以 _total 結尾）只會往上加；要得到速率，你得取樣兩次再除以經過的秒數。Gauge 會上上下下，代表當下的值——可用空間、上線磁碟數、進行中的請求數。Histogram 是最狡猾的：它以一群帶 le 標籤的 _bucket 行出現，再加上 _sum 與 _count，你必須做算術才能得到百分位數。p99 延遲不是 MinIO 直接給你的數字；它是你從 bucket 算出來的，而結果的精確度只跟 bucket 邊界一樣細。

標籤才是診斷能力所在。一個依 api（GetObject、PutObject、ListObjectsV2）與狀態碼切分的請求計數器，能告訴你叢集是在服務流量還是在讓流量失敗。如果你看到 GetObject 成功但 HeadObject 暴增，那是真實訊號——有東西在迴圈裡做存在性檢查，這是經典的客戶端 bug。如果 ListObjectsV2 的計數龐大，那就是有人在很差地分頁。這些都不需要儀錶板；只需要讀標籤值，並知道「正常」長什麼樣子。

資源指標是另一半。每顆磁碟的使用量、網路位元組進出、行程層級的 CPU 與記憶體，能告訴你瓶頸是 I/O、網路，還是伺服器本身。一個有用的習慣是把磁碟層級的位元組加總，與物件數量和平均大小相比——如果位元組在漲但物件數沒漲，你只有少數幾個大型寫入者；如果物件數快速攀升，你有很多小型物件，這會壓迫 metadata 與請求吞吐量，而不是原始頻寬。MinIO 也暴露行程與 Go runtime 指標（goroutine、垃圾回收），當延遲很高但磁碟看起來閒置時，值得瞄一眼。

一句提醒：metrics 是伺服器「以為」的快照，不是客戶端實際體驗的真相。從未到達伺服器的請求在這些數字裡看不見；因為代理或網路路徑而變慢的請求，在伺服器端看起來卻很快。請把 metrics 與客戶端觀察並讀，而不是取代它們。也別忘了抓取本身有成本——在忙碌叢集上用很密的間隔會增加可觀的負載，所以挑一個符合你實際需要反應速度的間隔。

## Key Takeaway

MinIO's Prometheus endpoint is readable by hand and teaches you to distinguish counters from gauges from histograms, and to read labels as the real diagnostic surface.

## Related Concepts
- Metrics, audit logs, and health endpoints
- The mc admin toolchain

## Diagram
```mermaid
flowchart TD
    A[curl metrics endpoint] --> B[Prometheus text response]
    B --> C[Comment lines start with hash]
    B --> D[Metric lines name labels value]
    D --> E[Counters end in total]
    D --> F[Gauges current values]
    D --> G[Histograms bucket sum count]
    E --> H[Sample twice compute rate]
    F --> I[Read free space online drives]
    G --> J[Compute percentiles from buckets]
```
