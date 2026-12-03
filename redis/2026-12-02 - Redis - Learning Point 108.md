---
title: "2026-12-02 - Redis - Learning Point 108"
tags:
  - learning
  - redis
created: 2026-12-02
---

# The Cluster Bus: How Nodes Gossip, Detect Failure, and Agree on the World

## English

Redis Cluster does not use a separate consensus service like ZooKeeper or etcd. Instead, every node opens a second TCP connection to every other node, on the client port plus 10000 by default, and that channel is called the cluster bus. Over this bus, nodes exchange binary gossip messages that carry a small, fixed-format packet describing the sender's view of the cluster: its own identity, its current epoch numbers, the slots it claims, and a handful of randomly chosen facts about other nodes it believes it knows. Because each message samples only a few peers, information spreads epidemically rather than through a central registry. A new node's existence reaches the whole cluster in a number of gossip rounds proportional to the logarithm of cluster size, which is why clusters of a few dozen nodes converge in well under a second.

The bus also carries failure detection. Each node periodically pings a random subset of peers; if no PONG arrives within the node timeout, the peer is marked PFAIL, meaning "I personally cannot reach this node." PFAIL is only a local opinion. To promote it to FAIL, a quorum of primaries must independently report the same suspicion, and the report must be propagated through gossip. This two-stage design prevents a single node with a broken network link from unilaterally declaring a healthy primary dead and triggering a failover that splits the cluster.

Epochs are the cluster's versioning mechanism. Each node has a config epoch describing when it last took ownership of slots, and the cluster as a whole has a current epoch that increments whenever a failover or configuration change happens. When nodes disagree about who owns a slot, the higher config epoch wins. This is a last-writer-wins rule, not a strong consensus rule, and it is exactly why Redis Cluster is described as eventually consistent: during a partition, two nodes can briefly both believe they own the same slots, and clients may see stale or conflicting answers.

One practical consequence is that cluster bus traffic is invisible to normal monitoring. It does not show up in the command statistics from INFO, it does not pass through ACLs, and it uses its own binary protocol rather than RESP. If you see unexplained bandwidth between nodes, or failovers that never happen despite an obviously dead machine, the cluster bus is where to look. Firewalls that permit only the client port will produce a cluster that looks healthy per node but never converges.

Finally, the gossip design explains a cluster sizing rule of thumb: bus traffic grows with the square of node count because every node talks to every other node. This is fine at tens of nodes and becomes a real cost at hundreds. It is also why cluster nodes must all be able to reach all others directly, and why NAT or asymmetric routing tends to break clusters in confusing ways.

## 中文

Redis Cluster 並無使用 ZooKeeper 或 etcd 之類獨立嘅共識服務。相反，每個節點會向其他所有節點開多一條 TCP 連線，預設係客戶端埠加 10000，呢條通道叫做 cluster bus（叢集匯流排）。喺呢條匯流排上，節點會交換二進位制 gossip 訊息，每個訊息係一個細小、固定格式嘅封包，描述傳送者眼中嘅叢集狀況：自己嘅身份、當前 epoch 編號、佢聲稱擁有嘅 slot，仲有幾個隨機揀出嚟、關於其他節點嘅資料。因為每個訊息只抽樣少數幾個同伴，資訊係以流行病式擴散，而唔係經中央登記處傳播。一個新節點嘅存在，傳遍整個叢集所需嘅 gossip 回合數，同叢集規模嘅對數成正比，所以幾十個節點嘅叢集喺遠低於一秒內就會收斂。

匯流排亦負責故障偵測。每個節點會定期 ping 隨機抽選嘅同伴；如果喺 node timeout 之內收唔到 PONG，就會將對方標記為 PFAIL，意思係「我個人連唔到呢個節點」。PFAIL 只係本地意見。要升級為 FAIL，必須有過半數嘅 primary 各自獨立報告同一個懷疑，並且經 gossip 傳播。呢個兩階段設計，防止單一節點因為網路線路故障，就單方面宣佈一個健康嘅 primary 已死，從而觸發會分裂叢集嘅 failover。

Epoch 係叢集嘅版本機制。每個節點都有一個 config epoch，描述佢上次接管 slot 嘅時間；而整個叢集有一個 current epoch，每當發生 failover 或配置變更就會遞增。當節點對某個 slot 嘅擁有權有分歧，config epoch 較高者勝出。呢個係 last-writer-wins 規則，唔係強共識規則，正正就係點解 Redis Cluster 被形容為最終一致性：喺網路分割槽期間，兩個節點可以短暫同時以為自己擁有同一個 slot，客戶端可能見到過時或者互相矛盾嘅答案。

一個實際後果係：cluster bus 流量喺正常監控之下係隱形嘅。佢唔會出現喺 INFO 嘅命令統計入面，唔會經過 ACL，而且用自己嘅二進位制協議而唔係 RESP。如果你見到節點之間有無法解釋嘅頻寬，或者明明有部機死咗但 failover 永遠唔發生，就要去 cluster bus 度搵原因。防火牆若只放行客戶端埠，就會產生一個每個節點睇落都健康、但永遠唔會收斂嘅叢集。

最後，gossip 設計解釋咗一條叢集規模嘅經驗法則：匯流排流量同節點數目嘅平方成正比，因為每個節點都要同其他所有節點通訊。幾十個節點仲可以接受，去到幾百個就變成真正嘅成本。呢個亦係點解叢集節點必須全部能夠直接互通，而 NAT 或者非對稱路由，往往會以令人困惑嘅方式搞壞叢集。

## Key Takeaway

Redis Cluster keeps itself consistent through an epidemic gossip protocol on a separate cluster bus, using local PFAIL suspicions promoted to FAIL by quorum, with epoch numbers as a last-writer-wins tiebreaker rather than true consensus.

## Related Concepts
- Cluster Topology
- Replication Lag

## Diagram
```mermaid
flowchart TD
    A[Node A] -->|gossip| B[Node B]
    A -->|gossip| C[Node C]
    B -->|gossip| D[Node D]
    C -->|gossip| D
    D -->|ping| E[Random Peer]
    E -->|pong| D
    E -->|timeout| F[PFAIL local]
    F -->|quorum| G[FAIL cluster]
    G -->|epoch| H[Config Epoch wins]
```
