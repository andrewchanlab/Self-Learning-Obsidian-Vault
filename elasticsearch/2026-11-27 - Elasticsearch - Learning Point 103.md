---
title: "2026-11-27 - Elasticsearch - Learning Point 103"
tags:
  - learning
  - elasticsearch
created: 2026-11-27
---

# Running Elasticsearch Locally: Docker Compose, Single-Node Mode, and the JVM Trap

## English

A lot of frustration with Elasticsearch comes before any query is written: the cluster will not start, or it starts and immediately goes yellow, or the container keeps getting killed. Understanding why takes about ten minutes and saves hours. Elasticsearch is a Java application running on the JVM, and its default configuration assumes a production cluster with multiple nodes. Running it locally means deliberately telling it to relax those assumptions.

The simplest reliable setup is Docker Compose with a single node. The image is `docker.elastic.co/elasticsearch/elasticsearch:<version>` — note the `docker.elastic.co` registry, not Docker Hub, which matters because the official images moved there and old Docker Hub tags are stale. Two environment variables do most of the work: `discovery.type=single-node` tells it not to look for other nodes to form a cluster (without this it waits for a quorum that never arrives and refuses to go green), and `xpack.security.enabled=false` disables authentication for local development. A volume mount for `/usr/share/elasticsearch/data` keeps your indices across restarts; without it, `docker compose down` deletes everything.

The JVM trap is memory. Elasticsearch wants a heap sized explicitly via `ES_JAVA_OPTS=-Xms1g -Xmx1g` (both values equal, always — mismatched min and max causes pauses). On Docker Desktop the default VM memory is often 2GB, and a 1GB heap plus off-heap buffers, Lucene's own memory, and the OS page cache will not fit, so the container gets OOM-killed with no obvious error in the logs. Bumping Docker Desktop's memory allocation to 4GB or more, or lowering the heap to 512MB for a toy index, resolves it. The rule of thumb is: heap no more than half of available RAM, and never above roughly 30GB (compressed oops boundary), but locally you are nowhere near that.

Once it is up, verify before building anything. `curl localhost:9200` returns a JSON blob with `version.number`, `cluster_name`, and a `tagline` — if you see that, the node is alive. `curl localhost:9200/_cluster/health?pretty` should show `status: green` on a single node with no replicas. A yellow status on a single node is normal and expected: it means replicas are unassigned because there is only one node to hold them, and it is not a bug. Setting `number_of_replicas: 0` on your indices makes the yellow go away, which is worth doing locally so you stop chasing a non-problem.

Finally, know what you are giving up. A single-node local cluster has no shard allocation decisions to observe, no master election to watch, and no cross-node network behaviour — so it cannot teach you about cluster operations. It is excellent for mapping experiments, query iteration, and testing ingest pipelines, which is exactly what most local development is for. When you need to see real distributed behaviour, move to a multi-node Compose file or a hosted trial cluster; do not try to simulate failure modes on a one-node setup, because there is nothing to fail over to.

## 中文

好多 Elasticsearch 嘅挫折感都出現喺寫任何查詢之前：叢集起唔到、或者起到但即刻變黃、又或者個容器不斷被殺。了解原因大約十分鐘，可以慳返幾個鐘。Elasticsearch 係一個跑喺 JVM 上嘅 Java 應用，而佢預設配置假設你係一個多節點嘅生產叢集。喺本機跑，就係要刻意叫佢放寬呢啲假設。

最簡單可靠嘅做法係用 Docker Compose 跑單一節點。映像係 `docker.elastic.co/elasticsearch/elasticsearch:<version>`——留意係 `docker.elastic.co` registry，唔係 Docker Hub，呢點重要，因為官方映像搬咗去嗰度，Docker Hub 上嘅舊 tag 已經過時。兩個環境變數做咗大部分工作：`discovery.type=single-node` 叫佢唔好去搵其他節點組叢集（冇呢個，佢會等一個永遠唔會嚟嘅 quorum，拒絕變綠），而 `xpack.security.enabled=false` 喺本機開發時關閉認證。為 `/usr/share/elasticsearch/data` 掛一個 volume，重啟之後索引仍然喺度；冇呢個，`docker compose down` 就會刪清光。

JVM 陷阱就係記憶體。Elasticsearch 要你用 `ES_JAVA_OPTS=-Xms1g -Xmx1g` 明確設定 heap 大小（兩個值永遠相等——min 同 max 唔一致會導致停頓）。喺 Docker Desktop 上，預設 VM 記憶體通常係 2GB，1GB heap 加埋 off-heap buffer、Lucene 自己嘅記憶體、同 OS page cache 根本塞唔落，於是個容器被 OOM 殺掉，而日誌又冇明顯錯誤。將 Docker Desktop 嘅記憶體分配調高到 4GB 或以上，或者將 heap 降到 512MB 跑個玩具索引，就解決到。經驗法則係：heap 唔超過可用 RAM 嘅一半，亦永遠唔好超過大約 30GB（compressed oops 邊界），但本機你遠遠未到。

起咗之後，建立任何嘢之前先驗證。`curl localhost:9200` 會回傳一個 JSON，有 `version.number`、`cluster_name` 同 `tagline`——見到就代表節點活住。`curl localhost:9200/_cluster/health?pretty` 喺單節點、冇副本嘅情況下應該顯示 `status: green`。單節點顯示黃色係正常而且預期之內：代表副本未分配，因為得一個節點可以放。喺你嘅索引上設定 `number_of_replicas: 0` 就會令黃色消失，本機值得咁做，免得你追一個唔存在嘅問題。

最後，要知道你放棄咗啲咩。單節點本機叢集冇分片分配決策可以觀察、冇 master 選舉可以睇、冇跨節點網絡行為——所以佢教唔到你叢集運維。佢非常適合做 mapping 實驗、查詢迭代、同測試 ingest pipeline，而呢啲正正係大部分本機開發嘅用途。當你需要睇真正嘅分散式行為，就轉去多節點 Compose 檔或者託管嘅試用叢集；唔好喺單節點設定上模擬故障模式，因為根本冇嘢可以 failover 過去。

## Key Takeaway

A local single-node cluster needs discovery.type=single-node, security disabled, an explicit and equal Xms/Xmx heap, and enough Docker VM memory — and its yellow health is expected, not a bug.

## Related Concepts
- Cluster health and node types
- JVM heap and circuit breakers

## Diagram
```mermaid
flowchart TD
    A[Start Docker Compose] --> B[Use docker.elastic.co image]
    B --> C[Set discovery.type single-node]
    C --> D[Disable xpack security]
    D --> E[Mount data volume]
    E --> F[Set ES JAVA OPTS heap]
    F --> G{Heap fits Docker RAM}
    G -->|yes| H[Container runs green]
    G -->|no| I[OOM killed]
```
