---
title: "2026-12-10 - Elasticsearch - Learning Point 137"
tags:
  - learning
  - elasticsearch
created: 2026-12-10
---

# The Cardinality of `_id`: Why Document Identity Shapes Routing, Versioning, and Cost

## English

Every document in Elasticsearch has an `_id`, and most users treat it as an afterthought — a UUID, a database primary key, or a hash. But `_id` is not just a label: it is the input to a hash function that decides which shard the document lands on. When you index a document, Elasticsearch computes `hash(_id) % number_of_primary_shards` to pick the target shard. This means the `_id` you choose determines how evenly your data spreads across the cluster. If your IDs are sequential integers from a database, the hash function usually mixes them well enough, but if you have a small number of very hot IDs (say, a tenant ID used as the `_id`), you can create hot shards where one node does far more work than the others. This is the same class of problem as hot partitions in Kafka or DynamoDB, and the fix is the same: choose an `_id` with high entropy, or use a custom routing value to spread the load deliberately.

The `_id` also governs versioning and concurrency. Elasticsearch tracks a `_version` counter per document, incremented on every write, and uses it for optimistic concurrency control: a write with `?version=3` only succeeds if the current version is 3. This is how you prevent two writers from silently overwriting each other. Without a version check, the last write wins, and the loser never knows. The `_id` is the key that ties together the version, the routing, and the physical location of the document on disk — change any of those and you have effectively created a new document.

There is a subtler cost too. When you supply your own `_id`, Elasticsearch must check whether a document with that ID already exists before indexing, which means a lookup in the shard's internal structures. If you let Elasticsearch generate the `_id` (by omitting it), it skips this check entirely, which can meaningfully speed up bulk indexing of append-only data like logs. The trade-off is that you lose the ability to update or delete by ID later without storing the generated ID somewhere. For time-series data that is never updated, auto-generated IDs are often the right choice; for entities that change over time, you want a stable, meaningful ID.

A concrete example: imagine indexing 10 million user events per day, each with a UUID `_id`. The UUIDs are random, so they distribute evenly across shards — good. But the existence check on every write costs something, and you never update these documents, so the check is pure overhead. Switch to auto-generated IDs and you save that cost. Now imagine indexing 1 million customer records keyed by `customer_id`, where you update the record several times a day. Here you need the stable ID, you need versioning to prevent lost updates, and you probably want custom routing by `customer_id` so all versions of a customer's document land on the same shard, making updates cheaper.

The deeper lesson is that `_id` is a design decision, not a default. It determines shard placement, write cost, update semantics, and your ability to reason about where a document lives. Treat it the way you would treat a primary key in a relational database: deliberately, with an eye on distribution and access patterns, not as an arbitrary string you paste in at the last moment.

## 中文

在 Elasticsearch 裡，每份文件都有一個 `_id`，大多數人把它當作事後補上的細節——一個 UUID、一個資料庫主鍵，或者一個雜湊值。但 `_id` 不只是標籤：它是雜湊函式的輸入，決定文件落在哪個分片。當你索引一份文件時，Elasticsearch 會計算 `hash(_id) % number_of_primary_shards` 來挑選目標分片。這代表你選的 `_id` 決定了資料在叢集裡分散得均不均勻。如果你的 ID 是資料庫來的連續整數，雜湊函式通常混得夠好；但如果你有少量非常熱門的 ID（例如拿租戶 ID 當 `_id`），就可能造出熱分片，讓某個節點做遠比別人多的工作。這跟 Kafka 或 DynamoDB 的熱分區問題是同一類，解法也一樣：選一個熵值高的 `_id`，或者用自訂路由值刻意把負載攤開。

`_id` 也掌管版本控制與並行。Elasticsearch 為每份文件維護一個 `_version` 計數器，每次寫入就加一，並用它做樂觀並行控制：帶 `?version=3` 的寫入只有在目前版本是 3 時才會成功。這就是防止兩個寫入者悄悄互相覆蓋的方法。沒有版本檢查，就是最後寫入者贏，輸的人永遠不會知道。`_id` 是把版本、路由、以及文件在磁碟上的實際位置綁在一起的鑰匙——改了其中任何一項，你實際上就等於造了一份新文件。

還有一個更細微的成本。當你自己提供 `_id`，Elasticsearch 必須在索引前檢查該 ID 的文件是否已存在，這意味著要在分片的內部結構裡查一次。如果你讓 Elasticsearch 自動產生 `_id`（省略它），就完全跳過這個檢查，對只附加、不更新的資料（例如日誌）做大量索引時可以明顯加速。代價是你之後若不把產生的 ID 存在某處，就無法用 ID 更新或刪除。對永不更新的時序資料，自動產生的 ID 往往是對的選擇；對會隨時間改變的實體，你要的是穩定、有意義的 ID。

舉個具體例子：假設每天索引一千萬筆使用者事件，每筆都帶 UUID 的 `_id`。UUID 是隨機的，所以均勻分散到各分片——很好。但每次寫入的存在性檢查要花成本，而這些文件你從不更新，所以那個檢查純粹是額外開銷。改成自動產生 ID，你就省下這筆成本。再想像索引一百萬筆客戶紀錄，以 `customer_id` 為鍵，每天更新好幾次。這裡你需要穩定的 ID，需要版本控制防止更新遺失，而且你大概會想用 `customer_id` 做自訂路由，讓同一客戶文件的所有版本都落在同一個分片，使更新更便宜。

更深的教訓是：`_id` 是設計決策，不是預設值。它決定分片落點、寫入成本、更新語意，以及你能否推斷某份文件住在哪裡。把它當成關聯式資料庫裡的主鍵來對待：刻意為之，著眼於分散與存取模式，而不是最後一刻隨便貼上的字串。

## Key Takeaway

Your `_id` is not a label but a routing and versioning decision that determines shard placement, write cost, and update safety.

## Related Concepts
- Custom routing keys
- Optimistic concurrency control

## Diagram
```mermaid
flowchart TD
    A[Document Write] --> B[Take _id]
    B --> C[Hash _id]
    C --> D[Modulo Primary Shards]
    D --> E[Target Shard]
    E --> F[Check _id Exists]
    F --> G[Write And Bump _version]
    H[Custom Routing] --> D
    G --> I[Optimistic Concurrency]
```
