---
title: "2026-12-11 - MinIO - Learning Point 137"
tags:
  - learning
  - minio
created: 2026-12-11
---

# The Object Store as a Slow, Reliable Queue: When MinIO Beats a Message Broker

## English

Message brokers like Kafka or RabbitMQ are built for low latency and high message rates, but they are not built for durability across months or for messages larger than a few megabytes. MinIO is the opposite: it is slow per operation but extremely durable and effectively unbounded in size. That combination makes object storage a surprisingly good fit for a particular pattern: the durable job queue where each job is a file, jobs are consumed at a modest rate, and losing a job is unacceptable. A worker claims a job by moving it to a 'processing' prefix, does the work, then deletes it or moves it to 'done'. The object store provides the durability and the listing provides the queue.

This pattern has real limits, and understanding them is the point. Listing a prefix in an object store is not a cheap operation the way reading a queue topic is; it is a paginated scan that grows with the number of objects. If you have a million pending jobs, listing them repeatedly is expensive. The usual fix is to shard the queue across many prefixes (for example, one per worker or per hash bucket) so each listing is small, or to keep a small index in a database and use MinIO only for the job payloads. The object store holds the bytes; something else holds the cursor.

The second limit is that claiming a job is not atomic in the way a message broker's acknowledgment is. Two workers listing the same prefix can both see the same job. You need a claim protocol: write a marker object with a conditional create, or use object lock to make a claim immutable for a fixed time, or accept that jobs may be processed twice and make the work idempotent. Idempotency is usually the right answer, because it also protects against the ordinary failure where a worker crashes after doing the work but before deleting the job.

The third limit is latency. A queue built on MinIO will have claim latencies measured in tens or hundreds of milliseconds, not microseconds. That is fine for batch jobs, video transcoding, report generation, and ML training tasks that take minutes. It is not fine for a chat message fan-out or a real-time bidding system. The pattern works when the work itself is slow, so the queue overhead is a rounding error.

The reason this pattern keeps reappearing is that it removes a piece of infrastructure. If you already run MinIO for your data, using it as a durable job store means one fewer system to operate, back up, and secure. The trade is that you must design for idempotency, shard your listings, and accept higher latency. When those trade-offs are acceptable, an object store is a remarkably robust queue. When they are not, a real broker earns its keep.

## 中文

像 Kafka 或 RabbitMQ 這樣的訊息代理是為低延遲和高訊息速率而建，但它們不是為跨月份的耐久性或大於幾 MB 的訊息而建。MinIO 正好相反：每次操作都慢，但極度耐久，而且大小實際上沒有限制。這種組合讓物件儲存意外地適合一種特定模式：耐久的工作佇列，其中每個工作是一個檔案、工作以適中的速率被消費、而遺失一個工作是不可接受的。工作者透過把工作移到「processing」字首來認領它，做完之後刪除它或移到「done」。物件儲存提供耐久性，而列表操作提供佇列。

這個模式有真實的限制，而理解這些限制正是重點。在物件儲存中列出一個字首，不像讀取佇列主題那樣便宜；它是一個分頁掃描，成本隨物件數量成長。如果你有一百萬個待處理工作，反覆列出它們很昂貴。常見的解法是把佇列分片到許多字首（例如每個工作者一個，或每個雜湊桶一個），讓每次列表都很小；或者在資料庫裡維護一個小索引，只用 MinIO 存放工作負載本身。物件儲存持有位元組；別的東西持有遊標。

第二個限制是，認領一個工作不像訊息代理的確認那樣原子。兩個工作者列出同一個字首時，可能都看到同一個工作。你需要一套認領協定：用條件式建立寫入一個標記物件、用物件鎖讓認領在固定時間內不可變，或者接受工作可能被處理兩次，並讓工作本身冪等（idempotent）。冪等通常是正確答案，因為它同時也防範了常見的失敗：工作者做完工作但還沒刪除工作就崩潰了。

第三個限制是延遲。建在 MinIO 上的佇列，認領延遲會是數十或數百毫秒，而不是微秒。這對批次工作、影片轉碼、報表產生，以及需要數分鐘的機器學習訓練任務來說沒問題。但對聊天訊息扇出或即時競價系統來說就不行。當工作本身很慢時，這個模式就行得通，因為佇列開銷只是捨入誤差。

這個模式不斷重現的原因是它移除了一項基礎設施。如果你已經為資料執行 MinIO，把它當作耐久的工作存放區，就少了一個要操作、備份和保護的系統。代價是你必須為冪等性設計、分片你的列表，並接受較高的延遲。當這些取捨可以接受時，物件儲存是一個非常穩健的佇列。當不能接受時，真正的訊息代理就有它存在的價值。

## Key Takeaway

MinIO can serve as a durable job queue when work is slow and idempotent, but you must shard listings and accept claim latency that a real broker would not impose.

## Related Concepts
- Idempotency in distributed workers
- Prefix sharding for listing performance

## Diagram
```mermaid
flowchart TD
    A[Producer writes job file] --> B[Pending prefix in MinIO]
    B --> C[Worker lists pending prefix]
    C --> D[Claim job by moving to processing]
    D --> E[Worker does the work]
    E --> F[Move job to done or delete]
    D --> G[Crash or duplicate claim]
    G --> H[Idempotent retry]
```
