---
title: "2026-11-19 - Elasticsearch - Learning Point 74"
tags:
  - learning
  - elasticsearch
created: 2026-11-19
---

# The _cat APIs: A Human-Readable Window into the Cluster

## English

Elasticsearch exposes an enormous amount of operational state, but raw JSON responses from endpoints like /_cluster/state or /_nodes/stats are dense and hard to scan with your eyes. The _cat family of APIs exists to solve exactly this problem: it renders the same underlying information as aligned, tabular plain text that you can read in a terminal or pipe into grep, awk, and sort. For example, GET _cat/indices?v returns one line per index with columns for health, status, document count, deleted-document count, primary and total store size, and the number of primary and replica shards. The ?v flag means 'verbose' and adds the header row; without it you get bare values. Because _cat output is plain text with one record per line, it composes naturally with Unix tools — `_cat/shards | grep UNASSIGNED` is a fast way to spot shards that have nowhere to live.

The most useful members of the family map to the questions you ask during an incident. `_cat/health?v` gives a one-line cluster summary: status (green/yellow/red), node count, data node count, active primary shards, active shards, relocating shards, initialising shards, unassigned shards, and pending tasks. `_cat/nodes?v` lists every node with heap percentage, RAM percentage, CPU, load average, and the node's roles — master, data (and the data_content/data_hot/data_warm/data_cold/data_frozen tiers), ingest, coordinating_only and the rest. There is no separate "client" node role; a node that holds no data and does no ingest simply runs as a coordinating-only node. `_cat/allocation?v` shows how many shards and how much disk each node holds, which is how you catch a hot node before it fills up. `_cat/thread_pool?v` reveals queue depths and rejections per pool, and `_cat/pending_tasks?v` shows whether the master is falling behind on cluster-state updates. Each of these is the tabular face of a richer JSON endpoint, so when _cat is not enough you can follow up with the JSON version for full detail.

A subtle but important point: the _cat APIs are meant for humans, not for programmatic monitoring. The output format is not a stable contract in the way the JSON APIs are, columns can be added or reordered between versions, and the text is not machine-parseable with confidence. If you are building dashboards or alerting, query the JSON endpoints (like /_cluster/health or /_nodes/stats) and parse the fields you need. Use _cat for the moment of investigation: you suspect something is wrong, you want to see it quickly, and you do not want to write a jq expression to answer a simple question. Treating _cat as a debugging tool rather than an integration point keeps you honest about what it is for.

You can also narrow the output with query parameters. `_cat/indices?v&h=index,health,pri,rep,docs.count` selects only the columns you care about, which is invaluable on a cluster with dozens of indices. `&s=store.size:desc` sorts by store size descending so the biggest indices float to the top. `&format=json` switches the output to JSON, which is handy when you want a quick structured answer without hunting for the right JSON endpoint. `&help` lists the available columns and their meanings, which is a lifesaver when you forget whether the column is `pri.store.size` or `store.size`. Learning these parameters turns _cat from a curiosity into a precision instrument.

A practical habit: keep a short list of _cat commands you reach for first when something feels off. Health, then nodes, then allocation, then pending tasks, then thread pool. Each one answers a question the previous one raises. Is the cluster yellow? Check _cat/shards for UNASSIGNED and _cat/allocation to see whether a node is out of disk. Are queries slow? Check _cat/thread_pool for search queue depth and rejections. Is the master struggling? Check _cat/pending_tasks for a growing queue. This ordered drill-down, done entirely with plain-text commands, covers most of the common operational surprises without opening a single dashboard.

## 中文

Elasticsearch 暴露了大量營運狀態，但像 /_cluster/state 或 /_nodes/stats 這些端點回傳的原始 JSON 既密集又難以用肉眼掃描。_cat 系列 API 正是為了解決這個問題而存在：它把同一份底層資訊渲染成對齊的純文字表格，讓你可以在終端機裡閱讀，或管線接到 grep、awk、sort。例如 GET _cat/indices?v 會為每個索引回傳一行，欄位包括健康狀態、狀態、文件數、已刪除文件數、主分片與總儲存大小，以及主分片與副本分片的數量。?v 代表 verbose（詳細模式），會加上表頭列；不加就只得到純值。因為 _cat 輸出是每行一筆記錄的純文字，它天生就能和 Unix 工具組合——`_cat/shards | grep UNASSIGNED` 就是快速找出無處可去分片的方法。

這個家族中最有用的成員，對應到你在事故期間會問的問題。`_cat/health?v` 給出一行叢集摘要：狀態（green/yellow/red）、節點數、資料節點數、作用中的主分片、作用中的分片、遷移中的分片、初始化中的分片、未分配的分片，以及待處理任務。`_cat/nodes?v` 列出每個節點，包含堆積記憶體百分比、RAM 百分比、CPU、負載平均值，以及節點的角色 —— master、data（以及 data_content/data_hot/data_warm/data_cold/data_frozen 層）、ingest、coordinating_only 等等。Elasticsearch 並沒有獨立的「client」節點角色；一個既不存資料也不做 ingest 的節點，就是純粹的 coordinating-only 節點。`_cat/allocation?v` 顯示每個節點持有多少分片與多少磁碟，這是你在節點被塞滿前及早發現熱點節點的方法。`_cat/thread_pool?v` 揭露每個執行緒池的佇列深度與拒絕次數，`_cat/pending_tasks?v` 則顯示 master 是否在叢集狀態更新上落後。每一個都是更豐富 JSON 端點的表格化面孔，所以當 _cat 不夠用時，你可以接著查 JSON 版本取得完整細節。

一個微妙但重要的點：_cat API 是給人看的，不是給程式化監控用的。它的輸出格式不像 JSON API 那樣是穩定的契約，欄位可能在不同版本間新增或重排，文字也無法被可靠地機器解析。如果你在建立儀表板或告警，請查詢 JSON 端點（如 /_cluster/health 或 /_nodes/stats），並解析你需要的欄位。把 _cat 用在調查的那一刻：你懷疑有問題、想快速看到、又不想為了回答一個簡單問題而寫 jq 表達式。把 _cat 當成除錯工具而非整合點，能讓你對它的用途保持誠實。

你也可以用查詢參數縮小輸出。`_cat/indices?v&h=index,health,pri,rep,docs.count` 只選取你關心的欄位，這在擁有數十個索引的叢集上極有價值。`&s=store.size:desc` 依儲存大小降冪排序，讓最大的索引浮到最上面。`&format=json` 把輸出切換成 JSON，當你想要快速取得結構化答案又不想尋找正確的 JSON 端點時很方便。`&help` 會列出可用欄位及其意義，當你忘記欄位是 `pri.store.size` 還是 `store.size` 時是救星。學會這些參數，能把 _cat 從新奇玩意變成精密儀器。

一個實用習慣：準備一份當你覺得不對勁時最先使用的 _cat 命令清單。先 health，再 nodes，再 allocation，再 pending tasks，再 thread pool。每一個都回答前一個所引出的問題。叢集是黃色？查 _cat/shards 找 UNASSIGNED，並查 _cat/allocation 看是否有節點磁碟用盡。查詢很慢？查 _cat/thread_pool 看搜尋佇列深度與拒絕次數。master 在掙扎？查 _cat/pending_tasks 看佇列是否增長。這個完全用純文字命令完成的有序下鑽，涵蓋了大多數常見的營運意外，完全不必打開任何儀表板。

## Key Takeaway

The _cat APIs are plain-text, human-oriented views of cluster state that are perfect for fast terminal investigation but should never be parsed as a stable integration contract.

## Related Concepts
- The Cluster API Toolkit: Reading What the Cluster Is Actually Doing
- Cluster Operations: Health, Allocation, and Failure Modes

## Diagram
```mermaid
flowchart TD
    A[Cluster state and stats JSON] --> B[Cat APIs render tables]
    B --> C[Cat indices v]
    B --> D[Cat health v]
    B --> E[Cat nodes v]
    B --> F[Cat allocation v]
    B --> G[Cat shards and thread pool]
    C --> H[Pipe to grep awk sort]
    D --> H
    E --> H
    F --> H
    G --> H
    H --> I[Spot issues fast]
```
