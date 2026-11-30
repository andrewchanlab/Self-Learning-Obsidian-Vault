---
title: "2026-11-25 - HSM - Learning Point 94"
tags:
  - learning
  - hsm
created: 2026-11-25
---

# The HSM as a Capacity Planner's Problem: Sizing a Vault You Cannot Scale Horizontally for Free

## English

Most infrastructure scales by adding more copies: more web servers, more database replicas, more cache nodes. An HSM resists this instinct because each additional unit is expensive, must be individually certified and audited, and must be brought into a cluster with careful key synchronisation. You cannot simply spin up ten more HSMs on a Friday afternoon. This makes capacity planning for cryptographic operations a genuinely different discipline from ordinary scaling, and getting it wrong produces two distinct failure modes: a vault that is too slow under peak load, and a vault that is over-provisioned and idle most of the month.

The first step is to understand what you are actually measuring. HSM performance is usually quoted in operations per second for a specific mechanism — RSA-2048 signatures, ECDSA P-256 signatures, AES-GCM encryption at a given block size. These numbers are not interchangeable, and neither is the ratio between them: on AWS CloudHSM `hsm2m.medium`, ECDSA P-256 signing (3,000 ops/s) is *faster* than RSA-2048 signing (2,000 ops/s), while on the older `hsm1.medium` RSA-2048 signing (2,000 ops/s) is faster than ECDSA P-256 signing (500 ops/s). The asymmetry between RSA and ECDSA is therefore device- and generation-specific, not a property of HSMs in general; symmetric throughput is typically much higher than asymmetric, but vendors do not always publish symmetric figures. If your workload is mostly TLS handshakes, you are dominated by asymmetric operations and key agreement; if it is mostly database field encryption, you are dominated by symmetric throughput and connection overhead. Sizing against the wrong benchmark is a classic and expensive mistake.

The second step is to account for the network and session overhead, not just the raw crypto. Each operation involves a round trip to the device, session establishment, and possibly authentication. In practice, the achievable rate is often well below the datasheet figure because of connection pooling limits, per-session serialisation, and the cost of moving data across the boundary. This is why load testing against a realistic client configuration matters more than reading spec sheets. A useful rule of thumb is to assume you will achieve a fraction of the quoted peak — often half or less — under realistic concurrency, and to design headroom accordingly.

The third step is to plan for failure and maintenance, not just steady state. If you run a two-node cluster for redundancy and one node goes down for a firmware update, the surviving node must carry the full load. If your peak already saturates a single node, you have no redundancy in practice, only in theory. Similarly, key rotation ceremonies, backup exports, and audit log retrieval all consume capacity and often happen during maintenance windows that overlap with peak business hours. Capacity planning must include these periodic bursts, not just the average.

Finally, recognise that the HSM is often a shared resource across many applications, and that sharing changes the economics. A single large appliance partitioned into several partitions — separate quorum or authentication domains, key slots, or objects — can serve multiple teams more cheaply than several small appliances, but it also means one team's traffic spike can starve another's. Good practice is to measure per-partition utilisation, set quotas where the platform supports them, and treat the HSM as a finite shared budget rather than an infinite utility. The mental shift is from 'add more capacity when needed' to 'decide in advance who gets how much, and monitor relentlessly.'

## 中文

大多數基礎設施靠增加副本來擴充套件：更多網頁伺服器、更多資料庫副本、更多快取節點。HSM 抗拒這種本能，因為每增加一臺都所費不貲、必須獨立認證與審計，而且必須在仔細同步金鑰的前提下加入叢集。你不能在週五下午隨手多開十臺 HSM。這使得密碼操作的容量規劃成為一門與普通擴充套件截然不同的學問，而做錯會產生兩種不同的失效模式：金庫在尖峰負載下太慢，以及金庫過度配置、大半個月閒置。

第一步是弄清楚你真正在量度什麼。HSM 效能通常以某種特定機制的每秒運算元來標示——RSA-2048 簽署、ECDSA P-256 簽署、特定區塊大小的 AES-GCM 加密。這些數字不能互換，兩者之間的比例關係同樣不能一概而論：在 AWS CloudHSM `hsm2m.medium` 上，ECDSA P-256 簽署（每秒 3,000 次）比 RSA-2048 簽署（每秒 2,000 次）還*快*；而在較舊的 `hsm1.medium` 上則相反，RSA-2048 簽署（每秒 2,000 次）比 ECDSA P-256 簽署（每秒 500 次）快。因此 RSA 與 ECDSA 之間的不對稱是裝置與世代特定的，而不是 HSM 的一般性質；對稱吞吐量通常遠高於非對稱，但廠商不一定會公佈對稱數字。若你的工作負載主要是 TLS 握手，你受制於非對稱操作與金鑰協商；若主要是資料庫欄位加密，你受制於對稱吞吐量與連線開銷。用錯基準來估算容量，是經典而昂貴的錯誤。

第二步是把網路與工作階段開銷計算在內，而不只是原始密碼運算。每次操作都涉及一次到裝置的來回、工作階段建立，可能還有認證。實務上，可達到的速率往往遠低於規格表數字，原因是連線池上限、每個工作階段的序列化，以及把資料搬過邊界的成本。這就是為何在真實客戶端組態下做負載測試，比讀規格表更重要。一個有用的經驗法則是：在真實併發下假設你只能達到標示峰值的幾分之一——往往一半或更少——並據此設計餘裕。

第三步是為故障與維護作規劃，而不只是穩態。若你為冗餘而執行雙節點叢集，其中一個節點因韌體更新而下線，存活的節點必須承擔全部負載。若你的尖峰已經讓單一節點飽和，你在實務上就沒有冗餘，只有理論上的冗餘。同樣，金鑰輪換儀式、備份匯出與審計日誌提取都會消耗容量，而且往往發生在與業務尖峰重疊的維護時段。容量規劃必須納入這些週期性高峰，而不只是平均值。

最後，要認清 HSM 往往是跨多個應用程式共用的資源，而共用會改變經濟帳。一臺大型裝置分割成數個分割區——各自獨立的法定人數或認證領域、金鑰槽或物件——可能比數臺小型裝置更便宜地服務多個團隊，但這也意味著一個團隊的流量尖峰可以餓死另一個團隊。良好做法是量度每個分割區的使用率、在平臺支援時設定配額，並把 HSM 視為有限的共享預算，而不是無限的公用事業。心態上的轉變是：從「需要時再加容量」，變成「事先決定誰分多少，並持續監控」。

## Key Takeaway

Sizing an HSM means benchmarking the right operation mix under realistic concurrency, reserving headroom for failure and maintenance, and treating the vault as a finite shared budget.

## Related Concepts
- Capacity planning
- Benchmarking

## Diagram
```mermaid
flowchart TD
    A[Workload Profile] --> B[Pick Benchmark]
    B --> C[Raw Crypto Rate]
    A --> D[Network Overhead]
    D --> E[Achievable Rate]
    C --> E
    E --> F[Compare Demand]
    F --> G[Too Slow]
    F --> H[Over Provisioned]
```
