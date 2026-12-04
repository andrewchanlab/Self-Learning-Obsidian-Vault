---
title: "2026-12-05 - Redis - Learning Point 117"
tags:
  - learning
  - redis
created: 2026-12-05
---

# Memory Limits and the Out-of-Memory Error: What Happens When Redis Refuses to Write

## English

Most discussions of Redis memory focus on eviction, but there is a second, harder edge: what happens when Redis simply cannot allocate more memory and refuses to accept a write. Redis tracks its own memory usage and compares it against the maxmemory setting on every command that may add data. When the used memory exceeds the limit and the configured policy is noeviction (the default since Redis 3.0; Redis 2.6 and 2.8 defaulted to volatile-lru), commands that could increase memory usage are rejected with an error that looks like OOM command not allowed when used memory > 'maxmemory'. Crucially, this is not an out-of-memory condition at the operating system level — Redis is healthy, the process is fine, but it has decided to protect itself by refusing writes. Reads still work, DEL still works, and commands that free memory are still allowed, which is exactly what you want: you can still drain queues or delete keys to recover.

The distinction between a soft limit and a hard limit matters here. maxmemory is a soft limit: Redis checks it before executing a command and may briefly exceed it because the check happens before the allocation, not after. If the kernel or cgroup kills the process for using too much RSS, that is a hard limit and it takes the whole server down. This is why production deployments usually set maxmemory somewhat below the container or machine limit — leaving headroom for copy-on-write during forks, client output buffers, and allocator fragmentation. A container with 4 GB of RAM might run Redis with maxmemory at 3 GB, not 4 GB.

The error itself is instructive because it tells you which commands are considered memory-increasing. SET, LPUSH, HSET, SADD, ZADD, and even some read commands that build reply buffers can trip the check. Notably, commands with a conditional element may still fail before Redis discovers that nothing would actually be written — the check is conservative. This is why applications need to handle the OOM error explicitly rather than treating every write as guaranteed to succeed. A common pattern is to catch the error, log it, and either shed load or fall back to a slower path.

Another subtlety: the OOM check interacts with replication. If the primary refuses writes, replicas receive nothing new and stay consistent, but if a replica has a lower maxmemory than the primary it may reject writes that arrive via replication — a situation that should be avoided by keeping memory limits equal across the topology. Similarly, during a full resync a replica may briefly need more memory than steady state, so headroom is not optional.

The practical lesson is that maxmemory is a contract, not a suggestion. Choose an eviction policy that matches your use case (allkeys-lru for pure caches, volatile-* for mixed workloads, noeviction when you must never silently drop data), set the limit with headroom, monitor used_memory versus maxmemory in your dashboards, and make sure your client code treats the OOM error as a real, expected outcome rather than a bug.

## 中文

大部分關於 Redis 記憶體的討論都集中在淘汰策略（eviction），但其實還有另一條更硬的分界線：當 Redis 真的無法再分配記憶體、索性拒絕寫入時會發生什麼事。Redis 會追蹤自己的記憶體用量，並在每一條可能新增資料的命令執行前，把它跟 maxmemory 這個設定值比對。當已用記憶體超過上限，而設定的策略是 noeviction（自 Redis 3.0 起是預設值；Redis 2.6 與 2.8 則預設為 volatile-lru），任何可能增加記憶體的命令都會被拒絕，回傳的錯誤訊息大致長這樣：OOM command not allowed when used memory > 'maxmemory'。關鍵在於，這並不是作業系統層級的記憶體耗盡——Redis 本身健康、行程沒事，只是它決定自我保護、拒絕寫入。讀取照樣可用，DEL 照樣可用，任何能釋放記憶體的命令也照樣允許，這正是你要的效果：你還可以清空佇列或刪除鍵來救回來。

這裡要分清楚軟上限與硬上限。maxmemory 是軟上限：Redis 在執行命令之前檢查，可能在短時間內稍微超過，因為檢查發生在分配之前、而不是之後。若核心或 cgroup 因為 RSS 太高而把行程殺掉，那就是硬上限，整個伺服器直接倒下。這就是為什麼生產環境通常把 maxmemory 設得比容器或機器上限低一些——留出餘裕給 fork 時的 copy-on-write、客戶端輸出緩衝區，以及分配器碎片。一臺 4 GB RAM 的容器，Redis 的 maxmemory 可能設 3 GB，而不是 4 GB。

這個錯誤訊息本身很有啟發性，因為它告訴你哪些命令被視為會增加記憶體。SET、LPUSH、HSET、SADD、ZADD，甚至某些會建立回覆緩衝區的讀取命令，都可能觸發這個檢查。值得注意的是，帶有條件判斷的命令仍可能在 Redis 發現「其實不會寫入任何東西」之前就先失敗——這個檢查是保守的。這就是為什麼應用程式必須明確處理 OOM 錯誤，而不能把每一次寫入都當成保證成功。常見做法是攔截錯誤、記錄下來，然後要嘛降載（shed load）、要嘛改走較慢的路徑。

另一個微妙之處：OOM 檢查與複製（replication）會互相影響。如果主節點拒絕寫入，複本收不到新資料、維持一致；但如果某個複本的 maxmemory 比主節點低，它可能會拒絕透過複製送來的寫入——這種情況應該避免，方法是讓整個拓撲的記憶體上限保持一致。同樣地，在完整重新同步（full resync）期間，複本可能短暫需要比穩態更多的記憶體，所以餘裕不是可有可無的。

實務上的教訓是：maxmemory 是一份契約，不是建議。挑一個符合你使用情境的淘汰策略（純快取用 allkeys-lru，混合工作負載用 volatile-*，絕不能默默丟資料時用 noeviction），設定上限時留出餘裕，在儀錶板上監控 used_memory 對比 maxmemory，並確保你的客戶端程式碼把 OOM 錯誤當成真實且預期會發生的結果，而不是 bug。

## Key Takeaway

maxmemory is a self-imposed soft limit that makes Redis reject writes rather than die, so choose the policy deliberately, leave headroom below the container limit, and handle the OOM error in your client code.

## Related Concepts
- Eviction policies
- Copy-on-write during fork

## Diagram
```mermaid
flowchart TD
    A[Command arrives] --> B[Check maxmemory]
    B --> C{Used over limit}
    C -->|No| D[Execute command]
    C -->|Yes| E{Policy noeviction}
    E -->|No| F[Evict keys then write]
    E -->|Yes| G{Command increases memory}
    G -->|Yes| H[Reject with OOM error]
    G -->|No| D
```
