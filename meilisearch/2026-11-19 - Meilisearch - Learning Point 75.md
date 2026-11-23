---
title: "2026-11-19 - Meilisearch - Learning Point 75"
tags:
  - learning
  - meilisearch
created: 2026-11-19
---

# The Metrics Endpoint and Operational Telemetry: Watching the Engine Without Guessing

## English

Once a search engine is in production, the hardest questions stop being about relevance and start being about operations: is the instance healthy, is it keeping up with query load, is memory creeping upward, and did that last import actually finish? Meilisearch has a metrics endpoint that speaks the Prometheus text exposition format, a plain-text convention where each line is a metric name followed by a value, optionally annotated with labels. One caveat before you wire it up: this endpoint is an experimental feature and is disabled by default. You enable it with --experimental-enable-metrics (or MEILI_EXPERIMENTAL_ENABLE_METRICS=true), or at runtime with PATCH /experimental-features {"metrics": true}; until then GET /metrics returns HTTP 400 feature_not_enabled, and because the feature is experimental the metric names and labels may change between versions without a semver bump. Prometheus is an open-source monitoring system that periodically scrapes such endpoints and stores the numbers as time series, and Grafana is the usual companion for drawing them. Because the format is simple text over HTTP, you can also just curl the endpoint and read it by eye, which is a great way to understand what the engine is willing to tell you. When a master key is configured, the request needs that key or an API key scoped with metrics.get over indexes ["*"].

The metrics fall into a few families worth knowing. There are counters and gauges about the HTTP layer: how many requests have been served, how many are currently in flight, and how long they took, usually broken down by route and method so you can separate search traffic from administrative traffic. There are numbers about the task queue: how many tasks are enqueued, how many are processing, and how many have failed, which is the single most useful signal for detecting a stuck or overloaded writer. There are also figures about the indexes themselves, such as the number of documents and the size of the underlying storage. Reading these together tells a story that no single number can: a rising enqueued count with a flat processing count means the writer is falling behind, while a flat queue with rising request latency usually points at query-side pressure.

The key mental shift is that metrics are cheap to collect but expensive to interpret, so you need to decide in advance what you care about. A minimal useful dashboard for a Meilisearch deployment typically tracks four things: search request rate and latency percentiles, the task queue depth, the total database size on disk, and the portion of that size actually in use. Note that the published metric set has no process-resident-memory gauge, so the storage figures you can graph are meilisearch_db_size_bytes and meilisearch_used_db_size_bytes. Latency percentiles matter more than averages because averages hide the slow tail that users actually feel. Queue depth matters because the asynchronous write model means a backlog is invisible to your application unless you look for it. Memory and disk matter because the engine keeps a memory-mapped view of its data and grows as indexes grow, so a slow upward slope is normal but a sudden jump deserves investigation.

There is a subtlety about what metrics cannot tell you. They describe the engine's internal state, not the quality of your results. A perfectly healthy instance with low latency and an empty queue can still be returning irrelevant documents, and no counter will reveal that. Similarly, metrics are sampled at scrape intervals, so a brief spike between scrapes may never appear. For search quality you need a different feedback loop, typically logging queries and click-through signals and evaluating them offline against a judgement set. Metrics and relevance measurement are complementary instruments, not substitutes.

Practically, the pattern is to scrape the endpoint from a monitoring agent running beside the instance, alert on a small number of conditions you genuinely care about, and resist the temptation to graph everything. Good alerts are few and actionable: queue depth above a threshold for more than a few minutes, error rate climbing, database size approaching the disk limit. Everything else belongs on a dashboard for humans to glance at during an incident, not in a pager rotation. The discipline of choosing those few alerts is itself a way of learning how the engine behaves under load.

## 中文

一旦搜尋引擎進入正式環境，最難的問題就不再是相關性，而是營運：例項是否健康、是否跟得上查詢負載、記憶體是否緩慢上升，以及上一次匯入是否真的完成了？Meilisearch 有一個指標端點，講的是 Prometheus 文字曝露格式，這是一種純文字慣例，每一行是一個指標名稱後接一個數值，可選擇性地加上標籤註記。先講一個前提：這個端點是實驗性功能，而且預設關閉。你要用 --experimental-enable-metrics（或 MEILI_EXPERIMENTAL_ENABLE_METRICS=true）開啟它，或在執行期呼叫 PATCH /experimental-features {"metrics": true}；在開啟之前，GET /metrics 會回傳 HTTP 400 feature_not_enabled，而且因為它是實驗性功能，指標名稱與標籤可能在版本之間改變而不走語意化版本。Prometheus 是一套開源監控系統，會定期抓取這類端點並把數字存成時間序列，而 Grafana 則是繪製這些數字時常見的搭檔。因為格式只是透過 HTTP 傳送的簡單文字，你也可以直接用 curl 讀取端點並用眼睛閱讀，這是理解引擎願意告訴你什麼的絕佳方式。若設定了 master key，請求需要該金鑰，或一把在 indexes ["*"] 上帶有 metrics.get 範圍的 API 金鑰。

這些指標可歸為幾類值得認識的家族。有關於 HTTP 層的計數器和量測值：已服務多少請求、目前有多少請求在進行中，以及它們花了多久，通常按路由和方法細分，讓你能把搜尋流量與管理流量分開。有關於任務佇列的數字：多少任務在佇列中、多少在處理中、多少失敗了，這是偵測寫入端卡住或超載最有用的單一訊號。也有關於索引本身的數字，例如檔案數量和底層儲存的大小。把這些一起讀，會說出任何單一數字都說不出的故事：佇列中數量上升而處理中數量持平，意味著寫入端落後了；而佇列持平但請求延遲上升，通常指向查詢端的壓力。

關鍵的心態轉變是：指標收集起來便宜，但解讀起來昂貴，所以你必須事先決定你在意什麼。一個最小可用的 Meilisearch 部署儀錶板通常追蹤四件事：搜尋請求速率與延遲百分位數、任務佇列深度、磁碟上的資料庫總大小，以及其中實際被使用的部分。要注意已公布的指標集裡沒有行程常駐記憶體的量測，所以你能畫出來的儲存數字是 meilisearch_db_size_bytes 與 meilisearch_used_db_size_bytes。延遲百分位數比平均值更重要，因為平均值會掩蓋使用者真正感受到的慢速尾端。佇列深度很重要，因為非同步寫入模型意味著積壓對你的應用程式是不可見的，除非你主動去看。記憶體和磁碟很重要，因為引擎對其資料維持一個記憶體對映的檢視，並隨索引成長而增長，所以緩慢上升的斜率是正常的，但突然的跳升值得調查。

關於指標無法告訴你什麼，有一個微妙之處。它們描述的是引擎的內部狀態，而不是你結果的品質。一個延遲低、佇列空、完全健康的例項，仍然可能回傳不相關的檔案，而沒有任何計數器會揭示這一點。同樣地，指標是在抓取間隔取樣的，所以兩次抓取之間的短暫尖峰可能永遠不會出現。至於搜尋品質，你需要一個不同的回饋迴路，通常是記錄查詢和點選訊號，並離線對照一組判斷集來評估。指標和相關性量測是互補的工具，不是替代品。

在實務上，模式是從與例項並行的監控代理抓取端點，只對少數你真正在意的情況發出告警，並抗拒把所有東西都畫成圖表的誘惑。好的告警很少且可行動：佇列深度超過門檻持續數分鐘以上、錯誤率攀升、資料庫大小接近磁碟上限。其他一切都屬於儀錶板上供人在事故期間瞄一眼的東西，而不是放在待命輪值裡。挑選那少數幾個告警的紀律，本身就是一種學習引擎在負載下如何行為的方式。

## Key Takeaway

The Prometheus-format metrics endpoint turns operational guessing into measurement, but its numbers describe engine health, not result quality, so it must be paired with a separate relevance feedback loop.

## Related Concepts
- Prometheus and Grafana
- Task queue depth as a health signal

## Diagram
```mermaid
flowchart TD
    A[Meilisearch instance] --> B[Metrics endpoint]
    B --> C[Prometheus text format]
    C --> D[Prometheus scrape]
    C --> E[Curl read]
    D --> F[Grafana dashboards]
    C --> G[HTTP counters and latency]
    C --> H[Queue and index gauges]
    G --> I[Operational decisions]
    H --> I
```
