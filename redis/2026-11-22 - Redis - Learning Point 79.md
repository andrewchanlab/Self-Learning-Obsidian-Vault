---
title: "2026-11-22 - Redis - Learning Point 79"
tags:
  - learning
  - redis
created: 2026-11-22
---

# The Redis Benchmark Mindset: Measuring Your Own Workload Instead of Guessing

## English

Almost everyone who meets Redis hears a headline number — a hundred thousand operations per second, sub-millisecond latency — and quietly assumes their application will see the same. It will not, and the gap is not because the headline is a lie; it is because the headline describes a specific, tiny, favorable workload. redis-benchmark, the tool that produces most of those numbers, defaults to a small number of keys (by default 100000 with -n, but the working set size is controlled separately), a single value size (often 3 bytes unless you pass -d), a fixed command mix (PING, SET, GET, INCR, LPUSH, and a few others, each measured in isolation), and one or a few connections. Change any of those knobs — bigger values, more keys than fit in memory, a mix of commands, many connections — and the number moves, sometimes by an order of magnitude.

The first lesson is that throughput and latency trade off against each other, and neither is a single number. A server doing 150,000 SETs per second may still show p99 latency of several milliseconds because of queuing: requests pile up behind a busy event loop, and the tail is what users feel. Redis's own latency monitoring tools — LATENCY LATEST, LATENCY HISTORY, and the slowlog — exist precisely because averages hide the tail. When you benchmark, capture the distribution, not just the mean: run with --csv and look at the percentiles, or measure from the client side with your real client library, since the client's own connection handling, serialization, and thread pool can dominate.

The second lesson is that the benchmark must resemble the workload. If your application stores 5 KB JSON blobs, benchmark with -d 5000, not the default tiny payload; larger values mean more bytes on the wire, more memory per key, and more time in the allocator. If your keyspace is 20 GB and your RAM is 16 GB, benchmark with an eviction policy in place, because eviction is part of the real cost. If your traffic is 90% reads and 10% writes, use -t get,set with a ratio that reflects that, or better, replay a captured production command mix. A benchmark that measures a workload you do not have is worse than no benchmark, because it breeds false confidence.

The third lesson is that the client is part of the system. A single-threaded client issuing one command at a time will never saturate Redis, because each command waits a full network round trip; that is why pipelining and connection pools exist. redis-benchmark has a -P option to pipeline N commands per round trip, and you will typically see throughput rise sharply as you increase it, until you hit the server's CPU or the network. In your own application, the equivalent question is: how many commands are in flight at once? If the answer is one per connection, your bottleneck is latency, not Redis. Measure with your actual client, at your actual concurrency, from a machine on the same network path.

The fourth lesson is to benchmark the failure modes, not just the happy path. What happens to latency when a background save forks, or when an AOF rewrite is in progress, or when a replica is catching up and the primary is busy? These events are rare in a short benchmark but frequent in a long-running system. Run a benchmark for hours, not seconds, and watch memory, fork time, and latency percentiles over the whole run. The goal is not to find the biggest number you can produce; it is to find the point where your workload stops meeting its latency budget, and to know what that point looks like before production finds it for you.

## 中文

幾乎每個接觸 Redis 的人都聽過一個頭條數字——每秒十萬次操作、次毫秒延遲——然後默默假設自己的應用也會看到同樣的表現。事實不會如此，而落差並不是因為頭條在說謊；而是因為頭條描述的是一個特定、微小、條件有利的工作負載。產生大多數這類數字的工具 redis-benchmark，預設只用少量鍵、單一的值大小（除非你傳 -d，否則常常只有 3 位元組）、固定的命令組合（PING、SET、GET、INCR、LPUSH 等，各自獨立測量）、以及一條或少數幾條連線。只要改動任何一個旋鈕——更大的值、超過記憶體能容納的鍵數、混合命令、大量連線——數字就會變動，有時差一個數量級。

第一個教訓是吞吐量與延遲彼此取捨，而且兩者都不是單一數字。一臺每秒做 15 萬次 SET 的伺服器，p99 延遲仍可能達到好幾毫秒，原因是排隊：請求堆在忙碌的事件迴圈後面，而尾巴才是使用者真正感受到的。Redis 自己的延遲監控工具——LATENCY LATEST、LATENCY HISTORY、以及 slowlog——存在的理由正是平均值會掩蓋尾巴。做基準測試時，要捕捉分佈而不只是平均：用 --csv 跑並看百分位數，或從客戶端側用你真實的客戶端程式庫測量，因為客戶端自己的連線處理、序列化、執行緒池都可能主導結果。

第二個教訓是基準測試必須像真實工作負載。如果你的應用儲存 5 KB 的 JSON 物件，就用 -d 5000 測，而不是預設的極小負載；更大的值意味著網路上更多位元組、每個鍵更多記憶體、以及配置器花更多時間。如果你的鍵空間是 20 GB 而 RAM 只有 16 GB，就要在啟用淘汰策略的情況下測，因為淘汰是真實成本的一部分。如果你的流量九成是讀、一成是寫，就用反映這個比例的 -t get,set，或更好的是重放一份擷取的生產命令組合。測量一個你並不擁有的工作負載，比不測還糟，因為它會滋養虛假的信心。

第三個教訓是客戶端也是系統的一部分。單執行緒客戶端一次只發一個命令，永遠餵不飽 Redis，因為每個命令都要等一整個網路往返；這就是管線化與連線池存在的原因。redis-benchmark 有 -P 選項可以每個往返管線化 N 個命令，你通常會看到吞吐量隨之明顯上升，直到撞上伺服器 CPU 或網路。在你自己的應用裡，對應的問題是：同時有多少命令在飛？如果答案是每條連線一個，你的瓶頸就是延遲，不是 Redis。請用你真實的客戶端、真實的並行度、從同一條網路路徑上的機器來測量。

第四個教訓是要測失敗模式，而不只是快樂路徑。當背景儲存 fork 時、當 AOF 重寫進行中時、或當副本正在追趕而主節點很忙時，延遲會怎樣？這些事件在短暫的基準測試裡很罕見，但在長時間執行的系統裡很常見。跑幾小時而不是幾秒，並在整段時間裡觀察記憶體、fork 時間、與延遲百分位數。目標不是找出你能產生的最大數字；而是找出你的工作負載開始達不到延遲預算的那個點，並在生產環境替你發現之前就知道那個點長什麼樣子。

## Key Takeaway

A benchmark only means something if it mirrors your real value sizes, key count, command mix, concurrency, and failure modes — and if you read the latency tail, not the average.

## Related Concepts
- Pipelining: Cutting Round-Trip Latency by Batching Commands
- Monitoring Redis: Reading INFO, Latency, and Slowlog Before Things Break

## Diagram
```mermaid
flowchart TD
    A[Headline Benchmark Number] --> B[Default Tiny Workload]
    B --> C[Small Values Fixed Command Mix Few Connections]
    C --> D[Favorable Result]
    D --> E[Assumed Application Performance]
    A --> F[Your Real Workload]
    F --> G[Bigger Values Command Mix Many Connections]
    G --> H[Measured Distribution With Tail Latency]
    H --> E
```
