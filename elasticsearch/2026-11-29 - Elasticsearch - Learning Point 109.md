---
title: "2026-11-29 - Elasticsearch - Learning Point 109"
tags:
  - learning
  - elasticsearch
created: 2026-11-29
---

# Reading the Cluster API as a Narrative: From `_cluster/health` to `_nodes/stats`

## English

The `_cluster/health` endpoint is where most people start and where most people stop. It returns a status of green, yellow, or red, plus counts of nodes, data nodes, primary shards, active shards, relocating shards, initialising shards, unassigned shards, and pending tasks. Green means all primary and replica shards are allocated. Yellow means all primaries are allocated but some replicas are not. Red means at least one primary is unassigned, so some data is unavailable. That is the whole vocabulary — and it is a summary, not a diagnosis. The next question is always: which shards, and why?

`_cat/shards` answers the which. It lists every shard with its index, shard number, primary/replica flag, state (STARTED, RELOCATING, INITIALIZING, UNASSIGNED), the node it lives on, and — crucially for unassigned shards — a reason. Common reasons include `NODE_LEFT` (the node holding it departed), `ALLOCATION_FAILED` (allocation was attempted and failed, often due to disk watermarks), `CLUSTER_RECOVERED` (waiting for the cluster to finish forming), and `INDEX_CREATED` (a brand-new index still being allocated). Reading the reason is the difference between waiting five minutes and panicking for an hour.

`_cluster/allocation/explain` goes one level deeper. You pass it a specific index and shard (or let it pick the first unassigned one), and it returns a structured explanation: which nodes were considered, why each was rejected (disk watermark exceeded, allocation filtering excluded it, the node already holds a copy of the same shard, the node version is incompatible), and what would need to change for allocation to succeed. This is the single most useful diagnostic in Elasticsearch when something is yellow or red, and it is routinely overlooked.

`_nodes/stats` is the other half of the story — not what is allocated, but what the nodes are doing. It reports JVM heap used and committed, garbage collection counts and times, thread pool queue depths and rejections, disk I/O, network, and per-index search and indexing rates. A node with heap at 85% and a full search thread pool queue is a different problem from a node with heap at 40% and high disk wait. `_nodes/stats/thread_pool` and `_nodes/stats/jvm` are the two sub-paths worth knowing by heart; the first tells you whether requests are being rejected, the second tells you whether the JVM is struggling to keep up with allocation.

The narrative arc is: health tells you whether the cluster is well; `_cat/shards` tells you which shards are not; `_cluster/allocation/explain` tells you why; `_nodes/stats` tells you whether the underlying resources are the cause. Each API answers a different question, and jumping straight from red health to a restart is how small problems become outages. Learn the four in order and you will diagnose most cluster issues in minutes rather than hours.

## 中文

`_cluster/health` 端點是多數人起步的地方，也是多數人停下的地方。它回傳 green、yellow 或 red 狀態，加上節點數、資料節點數、主分片、作用中分片、遷移中分片、初始化中分片、未分配分片，以及待處理任務的計數。Green 表示所有主分片和副本分片都已分配。Yellow 表示所有主分片都已分配，但部分副本未分配。Red 表示至少有一個主分片未分配，因此部分資料不可用。這就是全部的詞彙 — 而它只是摘要，不是診斷。下一個問題永遠是：哪些分片，以及為什麼？

`_cat/shards` 回答「哪些」。它列出每個分片及其索引、分片編號、主/副本旗標、狀態（STARTED、RELOCATING、INITIALIZING、UNASSIGNED）、所在節點，以及 — 對未分配分片至關重要的 — 原因。常見原因包括 `NODE_LEFT`（持有它的節點離開了）、`ALLOCATION_FAILED`（嘗試分配但失敗，通常是磁碟水位）、`CLUSTER_RECOVERED`（等待叢集完成組建）、`INDEX_CREATED`（全新索引尚在分配中）。讀懂原因，就是「等五分鐘」與「恐慌一小時」之間的差別。

`_cluster/allocation/explain` 再深入一層。你給它一個特定索引和分片（或讓它挑第一個未分配的），它回傳結構化的解釋：考慮過哪些節點、每個為何被拒（超出磁碟水位、被分配過濾排除、節點已持有同一分片的副本、節點版本不相容），以及要讓分配成功需要改變什麼。這是 Elasticsearch 裡當東西變黃或變紅時最有用的單一診斷工具，卻經常被忽略。

`_nodes/stats` 是故事的另一半 — 不是什麼被分配了，而是節點在做什麼。它報告 JVM heap 已用與已提交、垃圾回收次數與時間、執行緒池佇列深度與拒絕次數、磁碟 I/O、網路，以及每個索引的搜尋與索引速率。一個 heap 在 85% 且搜尋執行緒池佇列已滿的節點，和一個 heap 在 40% 但磁碟等待很高的節點，是兩種不同的問題。`_nodes/stats/thread_pool` 和 `_nodes/stats/jvm` 是兩個值得背下來的子路徑；前者告訴你請求是否正被拒絕，後者告訴你 JVM 是否在分配上吃力。

敘事弧線是：health 告訴你叢集是否健康；`_cat/shards` 告訴你哪些分片不健康；`_cluster/allocation/explain` 告訴你為什麼；`_nodes/stats` 告訴你底層資源是不是原因。每個 API 回答不同問題，而從 red health 直接跳到重啟，就是小問題變成停機事故的方式。按順序學會這四個，你就能在幾分鐘而非幾小時內診斷大多數叢集問題。

## Key Takeaway

Cluster health is a summary, not a diagnosis — follow it with _cat/shards, _cluster/allocation/explain, and _nodes/stats to get from symptom to cause.

## Related Concepts
- _cluster/allocation/explain
- _nodes/stats thread_pool and jvm

## Diagram
```mermaid
flowchart TD
    A[Cluster Health] --> B{Status}
    B --> C[Green All Allocated]
    B --> D[Yellow Replicas Missing]
    B --> E[Red Primary Missing]
    D --> F[Cat Shards Which]
    E --> F
    F --> G[Shard Reason]
    G --> H[Allocation Explain Why]
    H --> I[Nodes Stats]
```
