---
title: "2026-11-21 - Redis - Learning Point 75"
tags:
  - learning
  - redis
created: 2026-11-21
---

# HLL, Bitmaps, and Geo Are Approximations With Contractual Error

## English

When you use a HyperLogLog, you are not storing a set; you are storing a statistical sketch that answers 'roughly how many distinct items did I see?' Redis's PFADD/PFCOUNT implementation uses a fixed 12 KB register array per key and promises a standard error of about 0.81 percent, which is a contractual number you can plan around. That means PFCOUNT on a key that saw ten million unique visitors might return 9,919,000 or 10,081,000, and it will never be exact. The trade is dramatic: a real set of ten million 16-byte member strings costs hundreds of megabytes, while the HLL costs 12 KB no matter what. The catch is that you cannot ask an HLL which members it saw, cannot remove a member, and cannot union two HLLs and expect the result to be exact either — though PFMERGE does combine sketches cheaply, which is how you build daily-rollup unique-visitor counts across shards.

Bitmaps follow a similar philosophy but with exact answers at a different cost. A bitmap in Redis is just a string where you SETBIT and GETBIT at offsets, and the memory cost is proportional to the highest offset you touch, not the number of bits set. Setting bit 1,000,000,000 in an otherwise empty bitmap allocates about 125 MB instantly, because Redis must materialize all the zero bytes in between. So bitmaps are wonderful when your IDs are dense and small (user IDs 1 to 10 million, days of the year, feature flags per user) and terrible when they are sparse or unbounded. BITCOUNT and BITOP (AND/OR/XOR/NOT) let you compute daily-active-user intersections across days by ANDing two day-bitmaps, which is a classic retention query that runs in time proportional to the bitmap length.

Geospatial is a thin veneer over sorted sets. GEOADD stores longitude/latitude by encoding each point into a 52-bit geohash integer and using that as the sorted-set score. That means every geospatial query — GEOSEARCH, GEORADIUS (deprecated in favor of GEOSEARCH), GEODIST — is really a sorted-set range scan over geohash prefixes, followed by a distance filter on the candidates. The precision of the encoding is roughly sub-meter at typical latitudes, but the candidate set is a bounding box, so a radius query may scan more members than it returns. Understanding this explains why GEO queries get slower as the number of points in the same region grows, and why you sometimes shard geo indexes by city or region rather than keeping one global key.

The unifying lesson is that Redis gives you several 'answer shapes' for cardinality and proximity questions, and each shape has a different cost curve and error contract. HLL: fixed tiny memory, ~0.81% error, no membership. Bitmap: memory proportional to max offset, exact, great for dense small IDs. Geo: sorted-set memory, exact point storage, query cost proportional to local density. Choosing among them is a modeling decision, not a tuning decision — you cannot make a bitmap cheap for sparse IDs by tuning, and you cannot make an HLL exact by adding memory.

A practical habit: before reaching for a set, ask whether you need membership or just cardinality. If just cardinality, HLL is almost always the right answer, and the 0.81% error is usually invisible in dashboards. If you need membership and the ID space is dense, a bitmap will beat a set by an order of magnitude. If you need 'who is near whom', the geo commands save you from writing your own spatial index — but only if you accept that they are sorted sets underneath and inherit sorted-set cost curves.

## 中文

當你使用 HyperLogLog 時，你存的並不是一個集合，而是一份統計草圖（sketch），用來回答「我大約見過多少個不同的元素？」Redis 的 PFADD/PFCOUNT 實作，每個鍵使用固定 12 KB 的暫存器陣列，並承諾標準誤差約 0.81%，這是一個你可以據此規劃的合約數字。意思是：一個見過一千萬名獨立訪客的鍵，PFCOUNT 可能回傳 9,919,000 或 10,081,000，永遠不會精確。這個取捨非常劇烈：一個真正存一千萬個 16 位元組成員字串的集合要花數百 MB，而 HLL 不管怎樣都只花 12 KB。代價是你不能問 HLL 它見過哪些成員、不能移除成員，也不能把兩個 HLL 合併後期望精確結果——不過 PFMERGE 可以便宜地合併草圖，這正是你在各分片之間建立每日彙總獨立訪客數的方法。

Bitmap 抱持類似的哲學，但用不同的成本提供精確答案。Redis 裡的 bitmap 其實就是一個字串，你用 SETBIT 和 GETBIT 在偏移量上操作，記憶體成本取決於你碰到的最大偏移量，而不是設定位元的數量。在一個原本空的 bitmap 上設定第 1,000,000,000 位元，會立刻配置約 125 MB，因為 Redis 必須把中間所有零位元組具體化。所以 bitmap 在 ID 密集且範圍小時非常出色（使用者 ID 1 到 1000 萬、一年中的第幾天、每位使用者的功能旗標），在 ID 稀疏或無界時則非常糟糕。BITCOUNT 和 BITOP（AND/OR/XOR/NOT）讓你用兩張日 bitmap 做 AND 來計算每日活躍使用者的交集，這是經典的留存查詢，執行時間與 bitmap 長度成正比。

地理空間（geospatial）其實是排序集合（sorted set）的一層薄薄外衣。GEOADD 把經緯度編碼成 52 位元的 geohash 整數，並用該整數作為排序集合的分數。這意味著每個地理查詢——GEOSEARCH、GEORADIUS（已被 GEOSEARCH 取代）、GEODIST——本質上都是對 geohash 前綴做排序集合的範圍掃描，再對候選者做距離過濾。編碼精度在典型緯度下大約是次公尺級，但候選集是一個邊界框，所以半徑查詢可能掃描的成員比它回傳的還多。這解釋了為什麼同一區域內點數增加時 GEO 查詢會變慢，也解釋了為什麼你有時會按城市或區域分片地理索引，而不是維持單一全域鍵。

統一的教訓是：Redis 針對基數（cardinality）和鄰近性問題提供了幾種「答案形狀」，每種形狀有不同的成本曲線和誤差合約。HLL：固定極小記憶體、約 0.81% 誤差、無成員查詢。Bitmap：記憶體與最大偏移量成正比、精確、適合密集的小 ID。Geo：排序集合記憶體、精確點儲存、查詢成本與局部密度成正比。在它們之間選擇是建模決策，不是調校決策——你不能靠調校讓 bitmap 對稀疏 ID 變便宜，也不能靠加記憶體讓 HLL 變精確。

一個實用習慣：在伸手拿集合之前，先問你需要的是成員資格還是基數。如果只是基數，HLL 幾乎總是正確答案，而 0.81% 的誤差在儀表板上通常看不出來。如果你需要成員資格且 ID 空間密集，bitmap 會比集合快一個數量級。如果你需要「誰靠近誰」，geo 指令讓你不用自己寫空間索引——但前提是你接受它們底下是排序集合，並繼承排序集合的成本曲線。

## Key Takeaway

HyperLogLog, bitmaps, and geospatial indexes each trade exactness or memory in a specific, predictable way — pick the answer shape before you pick the command.

## Related Concepts
- HyperLogLog error bounds
- Geohash encoding in sorted sets

## Diagram
```mermaid
flowchart TD
    A[Client Request] --> B{Choose Structure}
    B --> C[HLL Sketch]
    B --> D[Bitmap String]
    B --> E[Geo Sorted Set]
    C --> F[PFADD PFCOUNT]
    C --> G[PFMERGE Rollup]
    D --> H[SETBIT GETBIT BITCOUNT]
    E --> I[GEOADD Geohash]
    F --> J[Approx Count 0.81 Percent]
    H --> K[Exact At Offset Cost]
    I --> K
```
