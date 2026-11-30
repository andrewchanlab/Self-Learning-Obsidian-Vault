---
title: "2026-12-01 - MinIO - Learning Point 94"
tags:
  - learning
  - minio
created: 2026-12-01
---

# Reading the Bucket Usage and Data-Usage Endpoints: What MinIO Knows About Your Storage

## English

MinIO tracks per-bucket usage statistics — total object count, total size, and (when versioning is on) version counts — and exposes them through the admin API, which is what `mc admin info` and the Console's bucket view surface. The important mental model is that these numbers are computed by a background scanner, not maintained transactionally on every PUT. That means they are eventually consistent: immediately after a large upload or delete, the reported size can lag reality by a scan interval. If you build a billing or quota-enforcement system that reads these numbers and assumes they are exact, you will occasionally see discrepancies that are not bugs.

The scanner walks objects in the backend and accumulates statistics; on a large deployment this is a real I/O workload, and MinIO throttles it so it does not starve foreground traffic. You can typically tune how aggressively usage scanning runs, and on very large clusters operators sometimes stretch the interval to reduce background load at the cost of staler numbers. The trade-off is explicit: fresher statistics versus less background I/O.

Why does this matter beyond dashboards? Because usage data is the input to capacity decisions and to any soft quota or alerting you build on top. A common pattern is a nightly job that pulls bucket usage, compares against a threshold, and emits a warning when a bucket crosses, say, 80% of an expected budget. That job does not need real-time accuracy — a few hours of lag is fine for a warning — but it does need to know the numbers are approximate, so it should not page anyone over a 1% delta.

There is also a distinction between what MinIO reports and what the filesystem reports. The on-disk footprint of an object is larger than its logical size because of erasure coding parity and metadata overhead, and smaller than naive math suggests because of compression if you enable it. So a bucket showing 1 TiB of logical data might occupy noticeably more raw disk. When reconciling capacity, always compare logical usage against logical budgets and raw disk usage against raw disk capacity — mixing the two leads to confused planning.

Finally, per-bucket statistics are a useful debugging tool. A bucket whose object count is climbing while its size is flat usually means many tiny objects (metadata-heavy, name-lookup-heavy workloads), while a bucket whose size climbs with a flat object count means large objects and probably multipart uploads. Watching both curves together tells you which kind of workload you actually have, which is often different from what you assumed.

## 中文

MinIO 會追蹤每個 bucket 的使用統計——物件總數、總大小，以及（在開啟版本控制時）版本數量——並透過 admin API 對外提供，`mc admin info` 和 Console 的 bucket 檢視畫面顯示的就是這些數字。重要的心智模型是：這些數字是由背景 scanner 計算出來的，而不是在每次 PUT 時以交易方式維護。這意味著它們是最終一致的：在一次大量上傳或刪除之後，回報的大小可能落後於現實一個掃描週期。如果你建立一套計費或配額強制系統，讀取這些數字並假設它們精確無誤，你偶爾會看到並非 bug 的差異。

Scanner 會在後端走訪物件並累加統計；在大型部署上這是實實在在的 I/O 工作量，MinIO 會對它限流，以免餓死前臺流量。你通常可以調整 usage 掃描的積極程度，而在非常大的叢集上，營運者有時會拉長間隔以降低背景負載，代價是數字更陳舊。這個取捨是明確的：更新鮮的統計，對上更少的背景 I/O。

為什麼這在儀錶板之外也重要？因為 usage 資料是容量決策的輸入，也是你建立任何軟性配額或告警的基礎。常見的模式是一個每晚執行的工作：拉取 bucket usage、與門檻比較，當某個 bucket 超過（比如）預期預算的 80% 時發出警告。那個工作不需要即時精確——幾小時的落後對警告來說沒問題——但它必須知道這些數字是近似值，所以不該因為 1% 的差異就呼叫值班人員。

還有一個區別：MinIO 回報的數字，與檔案系統回報的數字並不相同。一個物件在磁碟上的足跡比它的邏輯大小更大，因為有糾刪碼的 parity 與 metadata 開銷；但如果你啟用壓縮，又會比天真的演算法更小。所以一個顯示 1 TiB 邏輯資料的 bucket，可能佔用明顯更多的原始磁碟。對帳容量時，永遠拿邏輯用量對邏輯預算、拿原始磁碟用量對原始磁碟容量——把兩者混在一起只會讓規劃一團亂。

最後，per-bucket 統計是有用的除錯工具。一個物件數在攀升但大小持平的 bucket，通常意味著大量極小的物件（metadata 重、名稱查詢重的負載）；而一個大小攀升但物件數持平的 bucket，則意味著大物件，而且很可能是 multipart 上傳。同時觀察兩條曲線，就能看出你實際擁有的是哪一種負載——而這往往與你原本的假設不同。

## Key Takeaway

Bucket usage numbers come from a throttled background scanner, so treat them as approximate: use them for trends and soft alerts, never for exact accounting.

## Related Concepts
- Background usage scanner
- Logical size vs raw disk footprint

## Diagram
```mermaid
flowchart TD
    A[PUT and DELETE operations] --> B[Backend object data]
    B --> C[Background usage scanner]
    C --> D[Bucket usage statistics]
    D --> E[Admin API endpoint]
    E --> F[mc admin info and Console]
    F --> G[Dashboards alerts quotas]
    C --> H[Scanner throttling and interval tuning]
```
