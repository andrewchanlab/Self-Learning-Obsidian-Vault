---
title: "2026-12-11 - Redis - Learning Point 137"
tags:
  - learning
  - redis
created: 2026-12-11
---

# Redis in a Container: What Changes When the Server Is Not on a Host

## English

Running Redis inside a container — Docker, Kubernetes, or any similar runtime — does not change the server's code, but it changes almost everything around it. The most common surprise is memory: a container is given a memory limit by the orchestrator, and the Linux kernel enforces it by killing the process when the cgroup limit is exceeded. Redis, meanwhile, may be configured with a maxmemory value that is larger than, equal to, or smaller than that cgroup limit. If maxmemory is larger than the container limit, Redis will happily fill memory until the kernel sends SIGKILL, and the process dies with no eviction and no log line explaining why. The rule of thumb is to set maxmemory comfortably below the container limit, leaving room for the allocator's overhead, the RDB fork's copy-on-write pages, and client buffers.

Networking is the second trap. Redis binds to a loopback interface by default in many packaged configurations, which means a container that publishes a port may appear to work from inside but be unreachable from outside, or vice versa depending on which interface the bind directive names. Protected mode, which refuses connections from non-loopback addresses when no password is set, adds another layer that behaves differently depending on the bind address. The safe pattern is to bind explicitly to the interface the container actually uses, set a password or ACL user, and verify reachability from the network you expect clients to arrive on.

Persistence inside containers has its own geometry. An RDB or AOF file written to a path inside the container's writable layer disappears when the container is replaced, which is fine for a pure cache and disastrous for anything you care about. Mounting a volume at the data directory fixes this, but introduces its own questions: is the volume on a network filesystem, where fsync semantics may differ? Is it fast enough to keep up with an AOF rewrite? A container restart with a large RDB on a slow volume can turn a routine deploy into a long outage.

Orchestrated deployments add coordination problems. A Kubernetes pod that restarts gets a new IP address, which matters if other Redis nodes or clients reference it by IP rather than by a stable service name. Cluster mode, which gossips node addresses, is particularly sensitive to this. StatefulSets give stable identities, but the cluster bus still expects nodes to be able to reach each other on the gossip port, and network policies that block that port will produce a cluster that looks healthy from one node and broken from another.

Finally, the container's own resource controls interact with Redis's threading model. CPU limits that pin the container to less than one full core can starve the main thread even though Redis is nominally single-threaded, because background threads for lazy freeing, AOF fsync, and closing files also need CPU. The practical stance is to treat a containerised Redis as a server with a smaller, sharper set of boundaries: explicit memory ceilings, explicit bind addresses, explicit volumes, and explicit CPU reservations, all chosen with the same care you would give a bare-metal deployment.

## 中文

在容器內執行 Redis——Docker、Kubernetes 或任何類似執行環境——並不會改變伺服器的程式碼，但會改變它周圍幾乎所有東西。最常見的意外是記憶體：容器由編排器賦予一個記憶體上限，Linux 核心透過 cgroup 上限來執行它，一旦超出就殺掉行程。與此同時，Redis 可能配置了一個 maxmemory 值，而該值大於、等於或小於 cgroup 上限。如果 maxmemory 大於容器上限，Redis 會樂意填滿記憶體，直到核心送出 SIGKILL，行程就此死亡，既沒有淘汰，也沒有任何日誌解釋原因。經驗法則是：把 maxmemory 設定在容器上限之下，留有餘裕給配置器開銷、RDB fork 的 copy-on-write 頁面，以及客戶端緩衝區。

網絡是第二個陷阱。在許多打包配置中，Redis 預設綁定到 loopback 介面，這意味著一個發佈了 port 的容器，可能從內部看起來正常，但從外部無法連線；或者相反，取決於 bind 指令指名的是哪個介面。Protected mode 在沒有設定密碼時會拒絕來自非 loopback 位址的連線，它會隨 bind 位址而表現不同，再多一層複雜性。安全的做法是：明確綁定到容器實際使用的介面、設定密碼或 ACL 使用者，並從你預期客戶端會來的網絡驗證可達性。

容器內的持久化有其自身的幾何形狀。寫入容器可寫層內某個路徑的 RDB 或 AOF 檔，會在容器被替換時消失——對純快取來說無妨，對任何你在意的資料來說則是災難。在資料目錄掛載一個 volume 可以解決這點，但會帶來自己的問題：這個 volume 是否位於網絡檔案系統上，而那裡的 fsync 語意可能不同？它的速度是否足以跟上 AOF rewrite？在緩慢的 volume 上，帶著大型 RDB 的容器重啟，可以把一次例行部署變成漫長的中斷。

編排式部署會加入協調問題。一個重啟的 Kubernetes pod 會得到新的 IP 位址，如果其他 Redis 節點或客戶端以 IP 而非穩定的 service 名稱來引用它，這就會有影響。Cluster 模式會透過 gossip 傳播節點位址，對此尤其敏感。StatefulSet 提供穩定身分，但 cluster bus 仍然期望節點之間能在 gossip port 上互相連線，而封鎖該 port 的網絡政策，會產生一個從某個節點看似健康、從另一個節點卻看似故障的叢集。

最後，容器自身的資源控制會與 Redis 的執行緒模型互動。把容器限制在不足一個完整核心的 CPU 上限，可以令主執行緒捱餓，即使 Redis 名義上是單執行緒——因為負責 lazy free、AOF fsync 與關閉檔案的背景執行緒也需要 CPU。實務上的立場是：把容器化的 Redis 視為一個邊界更小、更銳利的伺服器——明確的記憶體上限、明確的綁定位址、明確的 volume、明確的 CPU 保留量，全部以對待裸機部署的同等方式謹慎選擇。

## Key Takeaway

Containerising Redis mostly moves the failure modes outward: cgroup memory limits, bind addresses, volume-backed persistence, and pod identity all become first-class design decisions.

## Related Concepts
- maxmemory versus cgroup limits
- Persistence volumes and restart behaviour

## Diagram
```mermaid
flowchart TD
    A[Container memory limit set by orchestrator] --> B[Redis maxmemory compared to limit]
    B --> C[maxmemory larger than limit]
    B --> D[maxmemory below limit]
    C --> E[Redis fills memory until cgroup limit]
    E --> F[Kernel sends SIGKILL no eviction no log]
    D --> G[Room for fork copy on write and client buffers]
    G --> H[Redis evicts safely and stays alive]
```
